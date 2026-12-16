# Flowforge wiki

Flowforge is a web platform to register services (local or remote), assemble them into typed workflows, and run them. The reference documentation lives in the repository:

- [README](https://github.com/galleon/flowforge#readme): what Flowforge is, quick start, using the UI
- [Administrator guide](https://github.com/galleon/flowforge/blob/main/docs/admin-guide.md): installation, configuration, models, production
- [Service contract](https://github.com/galleon/flowforge/blob/main/docs/service-contract.md): writing services, adapters (REST/OpenAPI, MCP), data mapping

## Demos, step by step

- [Supplier invoice to Odoo](Demo-Supplier-invoice-to-Odoo): a PDF invoice arrives on a webhook, its fields are extracted against a schema (Docling + gemma4), the vendor is checked in Odoo through MCP, then a draft vendor bill is created, or an LLM drafts an exception alert for Finance.
- [Coworker assistant](Demo-Coworker-assistant): an assistant in Chat for a company's employees. It answers from the handbook (PDFs, a scan, Word, English and Arabic; Docling and EmbeddingGemma) with citations, and from each employee's own time off in Odoo, scoped to the signed-in person by the platform; it requests time off once they confirm.
- [Customer service assistant](Demo-Customer-service-assistant): customer messages on a webhook; an agent reads their Odoo orders and the policy, acts in Odoo (returns, credit notes, delivery dates) with each write waiting for a person's approval, and drafts the reply, which a person reviews before Odoo sends it. The same assistant as a chat for a website.
