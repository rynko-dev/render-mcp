# Rynko Render — MCP Tools Reference

Complete list of tools available on the Rynko Render MCP server (`https://api.rynko.dev/api/mcp-documents`).

---

## Environment Tools

### `list_environments`

List all environments the user has access to. Returns environment names, project names, and your role in each.

**Parameters:** None

**Example call:**

```json
{
  "name": "list_environments",
  "arguments": {}
}
```

**Example response:**

```json
[
  {
    "id": "ws_abc123",
    "name": "Production",
    "description": "Production environment",
    "teamId": "team_xyz",
    "teamName": "Acme Corp",
    "role": "EDITOR",
    "templateCount": 12
  }
]
```

---

### `get_environment`

Get details about a specific environment including template count and project information.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID to get details for |

**Example call:**

```json
{
  "name": "get_environment",
  "arguments": {
    "workspace_id": "ws_abc123"
  }
}
```

**Example response:**

```json
{
  "id": "ws_abc123",
  "name": "Production",
  "description": "Production environment",
  "teamId": "team_xyz",
  "teamName": "Acme Corp",
  "role": "EDITOR",
  "templateCount": 12,
  "memberCount": 5,
  "createdAt": "2025-06-01T00:00:00.000Z",
  "updatedAt": "2026-04-10T12:00:00.000Z"
}
```

---

## Template Tools

### `list_templates`

List templates in an environment. Returns template names, types, and draft/published status.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID to list templates from |
| `format` | string | No | Filter by template format: `pdf` or `excel` |
| `limit` | integer | No | Maximum number of templates to return (1-100, default 50) |

**Example call:**

```json
{
  "name": "list_templates",
  "arguments": {
    "workspace_id": "ws_abc123",
    "format": "pdf",
    "limit": 10
  }
}
```

**Example response:**

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "shortId": "atpl_a1b2c3d4",
    "slug": "invoice-template",
    "name": "Invoice Template",
    "description": "Standard invoice with line items",
    "type": "attachment",
    "isDraft": true,
    "isPublished": true,
    "createdAt": "2025-06-15T10:30:00.000Z",
    "updatedAt": "2026-04-10T14:00:00.000Z",
    "designerUrl": "https://app.rynko.dev/templates/550e.../design/attachment"
  }
]
```

---

### `get_template`

Get full details of a template including schema, variables, and settings.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `template_id` | string | Yes | The template ID (UUID, shortId like `atpl_x9y8z7w6`, or slug) |

**Example call:**

```json
{
  "name": "get_template",
  "arguments": {
    "workspace_id": "ws_abc123",
    "template_id": "invoice-template"
  }
}
```

**Example response:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "shortId": "atpl_a1b2c3d4",
  "slug": "invoice-template",
  "name": "Invoice Template",
  "description": "Standard invoice with line items",
  "type": "attachment",
  "isDraft": true,
  "isPublished": true,
  "schema": { "pages": [{ "id": "page-1", "components": [] }] },
  "variables": [
    { "name": "customerName", "type": "string", "required": true },
    { "name": "lineItems", "type": "array", "itemType": "object" }
  ],
  "constants": {},
  "calculatedVariables": [],
  "outputFormats": ["pdf", "excel"],
  "workspaceId": "ws_abc123",
  "workspaceName": "Production",
  "designerUrl": "https://app.rynko.dev/templates/550e.../design/attachment"
}
```

---

### `create_draft_template`

Create a new draft template. The template is created as a draft and must be published via the webapp for production use.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID to create the template in |
| `name` | string | Yes | Template name |
| `format` | string | Yes | Output format: `pdf` or `excel` |
| `schema` | object | Yes | Template schema defining the document structure |
| `description` | string | No | Template description |
| `variables` | array | No | Variable definitions |
| `output_formats` | string[] | No | Allowed output formats for the template |

**Example call:**

```json
{
  "name": "create_draft_template",
  "arguments": {
    "workspace_id": "ws_abc123",
    "name": "Shipping Label",
    "format": "pdf",
    "schema": {
      "pages": [{
        "id": "page-1",
        "components": [{
          "id": "heading-1",
          "type": "heading",
          "props": { "level": "h1", "text": "Ship To: {{recipientName}}" }
        }]
      }]
    },
    "variables": [
      { "name": "recipientName", "type": "string", "required": true, "defaultValue": "John Doe" }
    ]
  }
}
```

**Example response:**

```json
{
  "success": true,
  "message": "Template created as draft. You must publish it via the webapp to use it in production.",
  "template": {
    "id": "new-uuid",
    "shortId": "atpl_x9y8z7w6",
    "name": "Shipping Label",
    "isDraft": true,
    "isPublished": false,
    "designerUrl": "https://app.rynko.dev/templates/new-uuid/design/attachment"
  }
}
```

---

### `update_draft_template`

Update an existing template draft. Creates or updates the draft version. Published versions cannot be modified via MCP.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `template_id` | string | Yes | The template ID to update |
| `name` | string | No | New template name |
| `description` | string | No | New description |
| `schema` | object | No | Updated schema |
| `variables` | array | No | Updated variables |

**Example call:**

```json
{
  "name": "update_draft_template",
  "arguments": {
    "workspace_id": "ws_abc123",
    "template_id": "atpl_x9y8z7w6",
    "name": "Shipping Label v2",
    "variables": [
      { "name": "recipientName", "type": "string", "required": true, "defaultValue": "John Doe" },
      { "name": "trackingNumber", "type": "string", "required": true, "defaultValue": "TRK-000" }
    ]
  }
}
```

---

### `validate_schema`

Validate a template schema without creating a template. Returns validation errors if any.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `schema` | object | Yes | The template schema to validate |
| `format` | string | Yes | The intended output format: `pdf` or `excel` |

**Example call:**

```json
{
  "name": "validate_schema",
  "arguments": {
    "schema": { "pages": [{ "id": "page-1", "components": [] }] },
    "format": "pdf"
  }
}
```

**Example response:**

```json
{
  "valid": true,
  "message": "Schema is valid."
}
```

---

### `get_schema_reference`

Get the complete Rynko template schema reference documentation. Returns comprehensive documentation including all component types with examples, variable definitions, styling properties, Excel-specific features, validation rules, and a complete invoice template example. Essential reading before creating or updating templates.

**Parameters:** None

**Example call:**

```json
{
  "name": "get_schema_reference",
  "arguments": {}
}
```

---

## Generation Tools

### `preview_template`

Generate a free preview of a document and return a download URL (valid for 5 minutes). Does not consume credits. Use for testing templates before generation.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `template_id` | string | Yes | The template ID to preview |
| `variables` | object | Yes | Variable values to use for the preview |
| `format` | string | No | Preview output format: `pdf` (default) or `excel` |
| `version` | string | No | Which version to preview: `draft` (default) or `published` |

**Example call:**

```json
{
  "name": "preview_template",
  "arguments": {
    "workspace_id": "ws_abc123",
    "template_id": "invoice-template",
    "variables": {
      "customerName": "Acme Corp",
      "lineItems": [
        { "description": "Widget", "quantity": 10, "price": 25.00 }
      ]
    },
    "format": "pdf"
  }
}
```

**Example response:**

```json
{
  "success": true,
  "message": "Preview generated successfully! The PDF is ready to download. Note: This URL is only valid for 5 minutes.",
  "template": {
    "id": "550e8400-...",
    "shortId": "atpl_a1b2c3d4",
    "name": "Invoice Template"
  },
  "preview": {
    "format": "pdf",
    "sizeKB": 142,
    "variablesUsed": 2,
    "url": "https://storage.rynko.dev/previews/...?X-Amz-Expires=300",
    "expiresIn": "5 minutes"
  }
}
```

---

### `generate_document`

Generate a production document. Consumes document credits from your account. Returns a job ID that can be used to check status and get the download URL. Use `preview_template` first to test.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `template_id` | string | Yes | The template ID to generate from |
| `variables` | object | Yes | Variable values for the document |
| `format` | string | No | Output format: `pdf` (default) or `excel` |
| `filename` | string | No | Custom filename for the generated document (without extension) |
| `use_draft` | boolean | No | Use draft version instead of published (default: false) |
| `use_credits` | boolean | No | Use premium credits to generate without watermark (default: false) |
| `metadata` | object | No | Custom key-value metadata attached to the document job. Included in webhook payloads. Values must be strings, numbers, booleans, or null. |

**Example call:**

```json
{
  "name": "generate_document",
  "arguments": {
    "workspace_id": "ws_abc123",
    "template_id": "invoice-template",
    "variables": {
      "customerName": "Acme Corp",
      "invoiceNumber": "INV-2026-042",
      "lineItems": [
        { "description": "Enterprise License", "quantity": 1, "price": 4999.00 }
      ]
    },
    "format": "pdf",
    "filename": "INV-2026-042",
    "metadata": {
      "orderId": "order_789",
      "source": "automation"
    }
  }
}
```

**Example response:**

```json
{
  "success": true,
  "message": "Document generation job queued successfully",
  "job": {
    "jobId": "doc_a1b2c3d4",
    "status": "queued",
    "statusUrl": "https://api.rynko.dev/api/documents/jobs/doc_a1b2c3d4",
    "estimatedWaitSeconds": 3
  },
  "next_step": "Use get_job_status with job_id \"doc_a1b2c3d4\" to check progress and get download URL when complete."
}
```

---

### `get_job_status`

Check the status of a document generation job. Returns status, progress, and download URL when complete.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `job_id` | string | Yes | The job ID to check (format: `doc_xxxxxxxx`) |

**Example call:**

```json
{
  "name": "get_job_status",
  "arguments": {
    "job_id": "doc_a1b2c3d4"
  }
}
```

**Example response (completed):**

```json
{
  "job_id": "doc_a1b2c3d4",
  "status": "completed",
  "download_url": "https://api.rynko.dev/api/d/doc_a1b2c3d4",
  "download_url_expires_at": "2026-04-15T14:00:00.000Z",
  "created_at": "2026-04-14T14:00:00.000Z",
  "processing_at": "2026-04-14T14:00:01.000Z",
  "completed_at": "2026-04-14T14:00:03.000Z",
  "file_size": 145920,
  "filename": "INV-2026-042.pdf",
  "next_step": "Document is ready! Download from: https://api.rynko.dev/api/d/doc_a1b2c3d4"
}
```

---

## Data Tools

### `parse_data_file`

Parse an Excel or CSV file and return structured JSON data. Use this to extract data from spreadsheets for document generation.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file_base64` | string | Yes | Base64-encoded file content |
| `file_type` | string | Yes | File type: `xlsx`, `xls`, or `csv` |
| `sheet_name` | string | No | Sheet name to parse (for Excel files, defaults to first sheet) |

**Example call:**

```json
{
  "name": "parse_data_file",
  "arguments": {
    "file_base64": "UEsDBBQAAAAI...",
    "file_type": "xlsx",
    "sheet_name": "Orders"
  }
}
```

**Example response:**

```json
{
  "columns": ["OrderID", "Customer", "Amount"],
  "rows": [
    { "OrderID": "ORD-001", "Customer": "Acme Corp", "Amount": 1500 },
    { "OrderID": "ORD-002", "Customer": "Globex", "Amount": 2300 }
  ],
  "sample": [
    { "OrderID": "ORD-001", "Customer": "Acme Corp", "Amount": 1500 }
  ],
  "totalRows": 2,
  "sheets": ["Orders", "Summary"]
}
```

---

### `map_variables`

Auto-map data columns to template variables based on name similarity. Returns suggested mappings with confidence scores.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `template_id` | string | Yes | The template ID to map variables for |
| `sample_data` | object | Yes | Sample data object with column names as keys |

**Example call:**

```json
{
  "name": "map_variables",
  "arguments": {
    "workspace_id": "ws_abc123",
    "template_id": "invoice-template",
    "sample_data": {
      "Customer Name": "Acme Corp",
      "Invoice No": "INV-001",
      "Total Amount": 1500
    }
  }
}
```

**Example response:**

```json
{
  "mappings": [
    { "column": "Customer Name", "variable": "customerName", "confidence": 0.85 },
    { "column": "Invoice No", "variable": "invoiceNumber", "confidence": 0.72 }
  ],
  "unmapped_columns": ["Total Amount"],
  "unmapped_variables": ["lineItems", "dueDate"]
}
```

---

## Asset Tools

### `list_assets`

List image assets in your asset library. Returns assets with their `assets://{id}` references for use in templates.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `search` | string | No | Search by asset name |
| `limit` | integer | No | Max results to return (1-50, default 20) |

**Example call:**

```json
{
  "name": "list_assets",
  "arguments": {
    "workspace_id": "ws_abc123",
    "search": "logo"
  }
}
```

**Example response:**

```json
{
  "assets": [
    {
      "id": "asset_123",
      "name": "Company Logo",
      "mimeType": "image/png",
      "width": 512,
      "height": 512,
      "assetReference": "assets://asset_123"
    }
  ],
  "total": 1,
  "storageUsage": {
    "usedGb": 0.15,
    "limitGb": 5,
    "percentUsed": 3.0
  }
}
```

---

### `upload_asset`

Upload an image to the asset library. Accepts base64 image data or a public HTTPS URL. SVGs are sanitized and converted to PNG. Returns an `assets://{id}` reference for use in templates. Deduplicates by content hash.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspace_id` | string | Yes | The environment ID |
| `name` | string | Yes | Descriptive name (e.g., "Company Logo") |
| `image_base64` | string | No | Image as base64 (PNG, JPEG, GIF, WebP, SVG). Max 10 MB. |
| `image_url` | string | No | Public HTTPS URL to download image from |

> Provide exactly one of `image_base64` or `image_url`.

**Example call (base64):**

```json
{
  "name": "upload_asset",
  "arguments": {
    "workspace_id": "ws_abc123",
    "name": "Company Logo",
    "image_base64": "iVBORw0KGgoAAAANSUhEUgAA..."
  }
}
```

**Example call (URL):**

```json
{
  "name": "upload_asset",
  "arguments": {
    "workspace_id": "ws_abc123",
    "name": "Partner Logo",
    "image_url": "https://example.com/logo.png"
  }
}
```

**Example response:**

```json
{
  "id": "asset_456",
  "name": "Company Logo",
  "assetReference": "assets://asset_456",
  "mimeType": "image/png",
  "width": 512,
  "height": 512,
  "fileSizeBytes": 24576,
  "storageUsage": {
    "usedGb": 0.15,
    "limitGb": 5,
    "percentUsed": 3.0
  }
}
```

---

## Integration Tools

### `get_sdk_examples`

Get SDK code examples and documentation for programmatic Rynko integration. Call this when you want to write code that generates documents, integrate Rynko into an application, or learn about SDKs and libraries. Returns install instructions, code examples, and API reference for Node.js, Python, Java, or REST API.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `language` | string | No | Filter to a specific language: `nodejs`, `python`, `java`, `rest`, or `all` (default) |

**Example call:**

```json
{
  "name": "get_sdk_examples",
  "arguments": {
    "language": "nodejs"
  }
}
```
