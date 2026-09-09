# Rynko Render MCP Server

Remote MCP server for deterministic PDF and Excel document generation.

> Turn JSON into pixel-perfect PDFs and native Excel files through natural conversation with your AI assistant. Built on the Yoga Layout Engine and PDFKit — no headless Chromium, no Puppeteer.

## Quick Start

Rynko Render is a **remote MCP server**. No installation required.

**MCP Endpoint:**

```
https://api.rynko.dev/api/mcp-documents
```

**Authentication:** OAuth 2.0 with PKCE and Dynamic Client Registration. Your client handles the flow automatically.

### Claude.ai

1. Go to **Settings** → **Integrations** → **Add Integration**
2. Select **MCP Server**
3. Paste the endpoint URL above
4. Claude handles OAuth automatically — authorize when prompted

### Claude Desktop

1. Open **Settings** → **MCP Servers** → **Add Server**
2. Enter name: `Rynko Render`
3. Enter URL: `https://api.rynko.dev/api/mcp-documents`
4. Click **Add** — OAuth flow starts automatically

### Cursor

1. Open **Settings** → **MCP** → **Add new MCP Server**
2. Select **Type: HTTP**
3. Enter name: `rynko-render`
4. Enter URL: `https://api.rynko.dev/api/mcp-documents`
5. Click **Save** — authorize via OAuth when prompted

### Windsurf / VS Code / Other MCP Clients

Use the endpoint URL above with your client's MCP server configuration. All clients that support remote HTTP MCP servers work with Rynko.

## What Can Agents Do?

Try these prompts with your AI assistant:

- "Generate an invoice PDF for order #1234 with these line items: 250 laptops at $485 each"
- "Create a shipping label template with a QR code and address block"
- "List all my templates and preview the invoice template with sample data"
- "Generate an Excel report from the quarterly-summary template"

## Features

- **Deterministic**: Identical JSON → identical PDF output, every time
- **Fast**: fast generation, low memory footprint
- **Unified templates**: one template produces both PDF and native Excel (with formulas)
- **Visual designer**: 28 component types including tables, charts, QR codes, conditionals
- **Signed URLs**: delivery via signed download URLs (1-hour TTL, auto-refreshed within retention period)
- **Webhooks**: HMAC-SHA256 signed delivery notifications

## Tools

See [tools.md](./tools.md) for the full list.

## Pricing

Free tier available: 50 documents/month and 1 reporting agent. Paid plans bundle more documents and agents, with credit packs and Render Packs for extra throughput. See [rynko.dev/pricing](https://rynko.dev/pricing) for details.

## Documentation

- Setup guide: https://rynko.dev/docs
- API reference: https://rynko.dev/docs/api
- Blog: https://blog.rynko.dev

## Support

- Email: support@rynko.dev

## Legal

- [Privacy Policy](https://rynko.dev/privacy)
- [Terms of Service](https://rynko.dev/terms)

Rynko is operated by Delivstat Technology Solutions LLP.
