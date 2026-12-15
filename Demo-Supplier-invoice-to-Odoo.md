This guide builds, step by step in the Flowforge UI, a workflow that takes a supplier invoice (PDF), reads it, checks the vendor in an Odoo ERP, and then either **drafts the vendor bill in Odoo** or has an LLM **write an exception alert for Finance**.

Everything it uses in Flowforge is generic: the `extract` service, the `mcp` adapter, `when` conditions and webhook triggers. Nothing in Flowforge is specific to invoices or to Odoo. The demo's files are in [`demos/invoice-to-odoo`](https://github.com/galleon/flowforge/tree/main/demos/invoice-to-odoo) in the repository. Its README is the short run sheet; this page explains how the workflow is built.

```
            ┌──────────── Flowforge ───────────────────────────────────────────────────┐
 invoice ──▶│ webhook ─▶ read ─▶ vendor ─┬─▶ dup ─▶ bill ─▶ note                       │
  (PDF)     │          (extract:  (approved?) │  (already   (create    (chatter)          │
            │           Docling +             │   booked?)   draft bill)                  │
            │           gemma4)               └─▶ known ─▶ alert (gemma4) ─▶ run outputs  │
            └──────────────────────────────┬──────────────────────────────────────────────┘
                                           │ MCP over HTTP (Bearer token)
                         ┌─────────────────▼── Linux laptop ────────┐
                         │ mcp-gateway ─▶ odoo-mcp ─▶ Odoo 19 ─▶ db │
                         └──────────────────────────────────────────┘
```

**Contents**

1. [What you need](#1-what-you-need)
2. [Odoo on the laptop](#2-odoo-on-the-laptop)
3. [Declare the model](#3-declare-the-model)
4. [Register the services](#4-register-the-services)
5. [Build the workflow](#5-build-the-workflow)
6. [Instance and webhook](#6-instance-and-webhook)
7. [Send the invoices](#7-send-the-invoices)
8. [What to show](#8-what-to-show)
9. [Variations and troubleshooting](#9-variations-and-troubleshooting)

## 1. What you need

| Machine | Runs | Needs |
|---|---|---|
| Flowforge host (here a DGX Spark) | Flowforge with the `docling` and `gemma4` profiles | See the [administrator guide](https://github.com/galleon/flowforge/blob/main/docs/admin-guide.md) |
| A Linux laptop on the same LAN (here a ThinkPad P14s) | Odoo 19, the Odoo MCP server and a token gateway | Docker with the Compose plugin, Python 3, ~4 GB of RAM |

The Flowforge host must reach the laptop on ports 8069 (Odoo) and 8070 (MCP gateway).

> **Tip:** use the laptop's IPv4 address. If its name also resolves to stale IPv6 addresses, connections to it (`ssh`, the MCP calls) hang until they time out. `ssh -4` forces IPv4.

## 2. Odoo on the laptop

Copy `demos/invoice-to-odoo/` to the laptop, then:

```bash
cd invoice-to-odoo/odoo
cp .env.example .env
# edit .env: every password, MCP_TOKEN, and ODOO_PUBLIC_URL=http://<laptop-ip>:8069
docker compose up -d
python3 ../seed/seed_odoo.py           # ~1 min: database, Invoicing + French accounting, demo data
docker compose restart odoo-mcp        # the MCP server connects to the database created just now
```

The stack has four containers:

- **Odoo 19** and its **PostgreSQL** database.
- **mcp-server-odoo**: exposes Odoo's models as MCP tools (`search_records`, `create_record`, `post_message`…). It runs in "YOLO" mode, which talks XML-RPC as the admin user and needs no Odoo module.
- **Caddy**: the only published port for MCP (8070). It lets a request through only when it carries `Authorization: Bearer <MCP_TOKEN>`, because the MCP server itself has no authentication.

The seed script creates:

- the company that receives the invoices, **Northwind Robotics SAS**;
- three vendors tagged **Approved Supplier**;
- **QuickParts Trading SARL**, tagged **Supplier - Pending Review**;
- the products;
- 20 % VAT as the default tax of the purchases account.

Sign in at `http://<laptop-ip>:8069` as `admin`, using `ODOO_ADMIN_PASSWORD` from the `.env`:

![Odoo contacts: three approved suppliers, one pending review](images/invoice-to-odoo/12-odoo-vendors.png)

Check from the Flowforge host that the gateway is up and refuses calls without the token:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://<laptop-ip>:8070/mcp    # 401
```

## 3. Declare the model

Both the extraction and the alert use **gemma4**, served by vLLM on the Flowforge host (the `gemma4` compose profile). An admin declares it on the **Models** page with the *gemma4* preset. It must show as healthy:

![Models page with gemma4 and embedgemma2 declared](images/invoice-to-odoo/01-models.png)

## 4. Register the services

### 4.1 Native services: `extract` and `llm`

**Services → Register service → From URL**. Register `http://extract:8000`, then `http://llm:8000`.

![Register a service by URL](images/invoice-to-odoo/02-register-url.png)

- **`extract`** turns a document into JSON that matches a schema you set on the node:
  1. Docling converts the PDF to Markdown.
  2. The chat model answers with constrained decoding against the schema (`response_format: json_schema`, strict).
  3. The answer is validated. If it doesn't match, the model is asked again with the validation errors.
- **`llm`** sends a prompt to Claude or to a declared chat model.

### 4.2 Odoo's tools, through MCP

**Register service → From MCP server**:

- **MCP endpoint URL:** `http://<laptop-ip>:8070/mcp`
- **Bearer token:** the `MCP_TOKEN` from the laptop's `.env`. It is stored encrypted and never shown again.
- **List tools**, then set the **Name prefix** to `odoo`.
- Click **None**, tick `search_records`, `create_record` and `post_message`, and click **Register 3 tools**.

![Importing the Odoo MCP server's tools](images/invoice-to-odoo/03-register-mcp.png)

Each tool becomes a service: `odoo.search_records`, `odoo.create_record` and `odoo.post_message`. Their inputs come from the tool's `inputSchema`. Tools marked **typed** declare an `outputSchema`, so their outputs are typed too, and the editor can map fields such as `nodes.vendor.outputs.records[0].id`.

![The services the demo uses](images/invoice-to-odoo/04-services.png)

## 5. Build the workflow

**Workflows → New workflow**: title *Supplier invoice to Odoo*, name `invoice-to-odoo`.

![New workflow dialog](images/invoice-to-odoo/05-new-workflow.png)

The finished graph has seven nodes: drag services from the left onto the canvas, connect them, and click a node to map its inputs in the right panel.

![The finished workflow in the editor](images/invoice-to-odoo/06-editor.png)

**How to read the expressions below.** Mappings are JMESPath expressions:

- `'text'` is a string literal; `` `0` `` is a number or JSON literal.
- `params.<name>` is a run parameter.
- `nodes.<id>.outputs.<field>` is an upstream node's output.

A field switched to **Text** is a Jinja template instead, such as `{{ nodes.read.outputs.data.total }}`.

### 5.1 Run parameter

In the right panel with no node selected, under **Run parameters**, add `invoice`: type **file**, required. A file sent to the workflow, from the Run dialog or the webhook, becomes this parameter: Flowforge stores it, and nodes receive it as a file.

### 5.2 `read`: extract the invoice fields

Service **extract**:

| Field | Value |
|---|---|
| input `file` | `params.invoice` |
| config **Chat Model** | `gemma4` |
| config **Output Schema** | the content of [`flowforge/invoice_schema.json`](https://github.com/galleon/flowforge/blob/main/demos/invoice-to-odoo/flowforge/invoice_schema.json) |
| config **Retries** | `2` |
| config **Max Tokens** | `6000` |

![The read node](images/invoice-to-odoo/07-node-read.png)

The schema defines what the model must return:

- vendor name, VAT number, email and IBAN;
- invoice number, dates, purchase order, currency;
- the lines (description, product code, quantity, unit price);
- subtotal, VAT and total;
- any printed note.

Each property has a `description` telling the model where to find it ("the seller, never the Bill to customer"). Every field is required and nullable, with `additionalProperties: false`, so the answer always has the same shape.

The editor reads this schema too. Downstream nodes see `nodes.read.outputs.data.vendor.vat` and the other fields as typed paths, because the output declares `x-schema-from-config`.

### 5.3 `vendor`: is it an approved supplier?

Service **odoo.search_records**, connected after `read`:

| Input | Expression |
|---|---|
| `model` | `'res.partner'` |
| `domain` | `[['category_id.name', '=', 'Approved Supplier'], '\|', ['vat', '=', nodes.read.outputs.data.vendor.vat \|\| 'none'], ['name', 'ilike', nodes.read.outputs.data.vendor.name]]` |
| `fields` | `['name', 'vat', 'email']` |
| `limit` | `` `1` `` |

This is an Odoo search domain built from the extracted data: partners tagged *Approved Supplier* whose VAT number **or** name matches the invoice. `|| 'none'` keeps the domain valid when the invoice has no VAT number. The tool returns `records` and `total`.

![The vendor node and its mappings](images/invoice-to-odoo/07-node-vendor.png)

### 5.4 The branch: `dup` or `known`

Two nodes follow `vendor`, each with a **Run only when** condition under **Control**. A node whose condition is false is *skipped*, and so are the nodes after it.

| Node | Service | Run only when | Purpose |
|---|---|---|---|
| `dup` | odoo.search_records | `` nodes.vendor.outputs.total > `0` `` | Approved: is this invoice already booked? |
| `known` | odoo.search_records | `` !(nodes.vendor.outputs.total > `0`) `` | Not approved: what does Odoo know about this vendor? |

`dup` looks for a vendor bill with the same vendor and reference:

| Input | Expression |
|---|---|
| `model` | `'account.move'` |
| `domain` | `[['move_type', '=', 'in_invoice'], ['state', '!=', 'cancel'], ['partner_id', '=', nodes.vendor.outputs.records[0].id], ['ref', '=', nodes.read.outputs.data.invoice_number]]` |
| `fields` | `['name', 'state', 'amount_total']` |
| `limit` | `` `1` `` |

`known` gives the alert some context: is the vendor unknown, or known but not approved?

| Input | Expression |
|---|---|
| `model` | `'res.partner'` |
| `domain` | `['\|', ['vat', '=', nodes.read.outputs.data.vendor.vat \|\| 'none'], ['name', 'ilike', nodes.read.outputs.data.vendor.name]]` |
| `fields` | `['name', 'vat', 'email', 'category_id']` |
| `limit` | `` `3` `` |

### 5.5 `bill`: the draft vendor bill (happy path)

Service **odoo.create_record**, after `dup`. Set **Run only when** to `` nodes.dup.outputs.total == `0` ``, and **Retries** to `0` so a failure doesn't create a second bill.

| Input | Expression |
|---|---|
| `model` | `'account.move'` |
| `values` | see below |

```
{move_type: 'in_invoice',
 partner_id: nodes.vendor.outputs.records[0].id,
 ref: nodes.read.outputs.data.invoice_number,
 invoice_date: nodes.read.outputs.data.invoice_date,
 invoice_date_due: nodes.read.outputs.data.due_date || nodes.read.outputs.data.invoice_date,
 invoice_origin: nodes.read.outputs.data.purchase_order || '',
 invoice_line_ids: nodes.read.outputs.data.lines[*].[`0`, `0`, {
     name: join(' ', [product_code || '', description]),
     quantity: quantity,
     price_unit: unit_price}]}
```

`invoice_line_ids` turns each extracted line into Odoo's "create" command `[0, 0, {…}]`, so the bill is created with all its lines in a single call. Odoo leaves the bill in **Draft**, for a person to check and confirm.

![The bill node: values and its condition](images/invoice-to-odoo/07-node-bill.png)

### 5.6 `note`: a message in the bill's chatter

Service **odoo.post_message**, after `bill`:

- `model`: `'account.move'`
- `record_id`: `nodes.bill.outputs.record.id`
- `body`, switched to **Text**:

```
Draft created by Flowforge from the supplier's invoice: {{ nodes.read.outputs.data.vendor.name }},
invoice {{ nodes.read.outputs.data.invoice_number }}, {{ nodes.read.outputs.data.lines | length }} line(s),
total {{ nodes.read.outputs.data.total }} {{ nodes.read.outputs.data.currency }} incl. VAT as printed.
Check the amounts, then confirm.
```

### 5.7 `alert`: the exception for Finance

Service **llm**, after `known`. Set the config **Chat Model** to `gemma4` and **Max Tokens** to `4000`.

`system`, as **Text**:

```
You are the accounts-payable assistant of {{ nodes.read.outputs.data.customer_name }}. You write short,
precise exception alerts for the Finance team: plain text, no Markdown tables, under 220 words. Start with a
one-line subject ("Subject: ..."). Say what was received, why it was stopped, the risk, and the concrete next
steps. Never tell Finance to pay. Quote amounts with their currency.
```

`prompt`, as **Text**:

```
An incoming supplier invoice was stopped: its vendor is not an approved supplier in the ERP, so no vendor
bill was created.

The invoice, as read from the document:
{{ nodes.read.outputs.data | tojson(indent=2) }}

Vendors in the ERP matching that name or VAT number (with their tag ids):
{{ nodes.known.outputs.records | tojson(indent=2) }}
(Empty: the vendor is unknown to the ERP. The tag 'Approved Supplier' is missing on every match.)

Write the alert for the Finance team.
```

![The alert node](images/invoice-to-odoo/07-node-alert.png)

### 5.8 Workflow outputs, then publish

In the right panel with no node selected, under **Workflow outputs**, add these. They are what a run returns, including to the webhook caller:

| Output | Expression |
|---|---|
| `outcome` | ``!(nodes.vendor.outputs.total > `0`) && 'exception_raised' \|\| (nodes.dup.outputs.total > `0` && 'duplicate_ignored' \|\| 'draft_bill_created')`` |
| `vendor` | `nodes.read.outputs.data.vendor.name` |
| `invoice_number` | `nodes.read.outputs.data.invoice_number` |
| `total` | `nodes.read.outputs.data.total` |
| `currency` | `nodes.read.outputs.data.currency` |
| `bill_id` | `nodes.bill.outputs.record.id \|\| nodes.dup.outputs.records[0].id` |
| `bill_url` | `nodes.bill.outputs.url` |
| `alert` | `nodes.alert.outputs.text` |

When the header shows **valid**, click **Publish**.

> **Shortcut:** `demos/invoice-to-odoo/flowforge/setup_flowforge.py --mcp-url http://<laptop-ip>:8070/mcp` does all of section 4 and section 5, plus the instance and webhook of section 6, through the API. Run it again when the laptop's address changes.

## 6. Instance and webhook

**Instances → New instance** for `invoice-to-odoo`, named `demo`. An instance keeps a workflow's run settings.

![The demo instance](images/invoice-to-odoo/08-instance.png)

The warning *"parameters 'invoice' is a required property"* is expected: the invoice comes with each run.

Under **Node settings**, each node runs with the workflow's settings unless you open it and override a field for this instance.

In **Webhook**, click **Turn on**. Copy the URL straight away: it is a secret, only its hash is stored, and it is shown only this once.

![The webhook, just created (URL blurred)](images/invoice-to-odoo/09-webhook.png)

Anyone who has the URL can start runs, as the instance owner. Use **New URL** to replace it, and **Turn off** to remove it.

## 7. Send the invoices

The demo comes with two invoices (and `invoices/make_invoices.py` to redraw them from `data/demo.json`):

- **Acme, INV-2026-1187**: an approved supplier; 4 lines, 1,360.80 € including VAT.
- **QuickParts, QP-55021**: pending review; the invoice says the bank details have changed and asks for payment to a new (Lithuanian) IBAN within 7 days.

Each one is a single multipart POST. `?wait=` holds the answer until the run ends:

```bash
curl -X POST "$WEBHOOK?wait=300" -F "invoice=@invoices/invoice-acme-INV-2026-1187.pdf;type=application/pdf"
```

`send_invoice.sh` does this and prints the outcome:

```
$ ./send_invoice.sh invoices/invoice-acme-INV-2026-1187.pdf
run 98d65fd9-…: succeeded
  outcome: draft_bill_created
  vendor: Acme Industrial Supplies SARL
  invoice_number: INV-2026-1187
  total: 1360.8
  currency: EUR
  bill_id: 3
  bill_url: http://192.168.1.71:8069/odoo/account.move/3

$ ./send_invoice.sh invoices/invoice-quickparts-QP-55021.pdf
run 5b0dfffe-…: succeeded
  outcome: exception_raised
  …
--- alert for Finance ---
Subject: Exception Alert: Unapproved Vendor - QuickParts Trading SARL
…

$ ./send_invoice.sh invoices/invoice-acme-INV-2026-1187.pdf
  outcome: duplicate_ignored
```

Each run takes about 20 s on a DGX Spark: about 18 s to read the document (Docling and gemma4), and well under a second for each Odoo call.

## 8. What to show

### Happy path: Acme

The run page shows the graph live. Here `known` and `alert` are skipped, and every other node succeeded:

![Run of the Acme invoice](images/invoice-to-odoo/10-run-acme.png)

Click `read` to see what was extracted from the PDF. The file is the input, and the JSON matching the schema is the output:

![The extracted invoice](images/invoice-to-odoo/11-run-acme-read.png)

Click `bill` to see the exact values sent to Odoo and the record that came back:

![The create_record call](images/invoice-to-odoo/11-run-acme-bill.png)

In Odoo, **Invoicing → Vendors → Bills** now lists the draft:

![Odoo vendor bills](images/invoice-to-odoo/13-odoo-bills.png)

The draft has 4 lines, 1,134.00 € excluding VAT, 226.80 € VAT and 1,360.80 € in total, all as printed on the PDF, plus Flowforge's note in the chatter:

![The draft vendor bill in Odoo](images/invoice-to-odoo/14-odoo-bill.png)

### Exception path: QuickParts

`vendor` finds no approved supplier, so the `dup → bill → note` branch is skipped, and `known` and `alert` run instead:

![Run of the QuickParts invoice](images/invoice-to-odoo/10-run-quickparts.png)

![The alert node's prompt and answer](images/invoice-to-odoo/11-run-quickparts-alert.png)

The alert, as written by gemma4. Note that the payment-redirection risk was not in the prompt: the model found it in the invoice's note.

```
Subject: Exception Alert: Unapproved Vendor - QuickParts Trading SARL

We received invoice QP-55021 from QuickParts Trading SARL for a total amount of 1,329.60 EUR.

The invoice has been stopped because the vendor is not registered as an approved supplier in our ERP.
While a vendor profile exists with ID 9, it lacks the required "Approved Supplier" tag.

This presents a high risk of unauthorized procurement and potential fraud, particularly as the invoice
contains a note claiming a change in bank details.

Next steps:
1. Procurement must verify if QuickParts Trading SARL should be added to the approved vendor list.
2. Finance must validate the new banking information via a secondary channel before any vendor profile
   updates are finalized.
3. Once approval is granted and the vendor is tagged, the invoice can be reprocessed.
```

## 9. Variations and troubleshooting

**Variations that show nothing is hard-coded**

- In Odoo, tag QuickParts *Approved Supplier* and send its invoice again: it gets booked.
- Add a field to the output schema of `read` (the payment terms, say) and publish. The new field is a typed path for every downstream node at once.
- Edit `data/demo.json` (another vendor, more lines), run `invoices/make_invoices.py`, and send the new PDF.
- Send the alert somewhere instead of returning it: import another MCP server (mail, chat) and add a node after `alert`.

**Troubleshooting**

| Symptom | Cause, fix |
|---|---|
| Registering the MCP server fails with 401 | Wrong or missing bearer token: use `MCP_TOKEN` from the laptop's `.env`. |
| Odoo nodes fail with "database does not exist" | The MCP server started before the seed created the database: `docker compose restart odoo-mcp`. |
| Calls to the laptop hang | IPv6: use the laptop's IPv4 address in the MCP URL (section 1). |
| `read` waits, then fails | gemma4 is down or still loading: check the **Models** page and the `vllm-gemma4` logs. |
| `bill_url` points to `http://odoo:8069` | Set `ODOO_PUBLIC_URL` in the laptop's `.env` and run `docker compose up -d`. |
| The bill has no VAT | The seed sets 20 % on the purchases account; run `seed_odoo.py` again. |
| Start again from scratch | `python3 seed/seed_odoo.py --reset`, then `docker compose restart odoo-mcp`. |

**Security**

- The MCP server runs with the Odoo admin's rights, and the token gateway is its only protection. Keep it on a demo LAN.
- For anything else, install Odoo's `mcp_server` module, use a dedicated Odoo user with limited rights, and put TLS in front.
