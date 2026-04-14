# Changelog

## 1.0.0 — 2026-04-14

Initial release of the Rynko Render MCP metadata repository.

### Tools

- `list_environments` — List accessible environments with project and role info
- `get_environment` — Get environment details including template count
- `list_templates` — List templates with draft/published status
- `get_template` — Get full template details including schema and variables
- `create_draft_template` — Create a new draft template with schema and variables
- `update_draft_template` — Update an existing template draft
- `validate_schema` — Validate a template schema without creating a template
- `get_schema_reference` — Get the complete template schema reference documentation
- `preview_template` — Generate a free preview with a signed download URL
- `generate_document` — Generate a production document (consumes credits)
- `get_job_status` — Check document generation job status and get download URL
- `parse_data_file` — Parse Excel/CSV files into structured JSON
- `map_variables` — Auto-map data columns to template variables
- `list_assets` — List image assets with asset references
- `upload_asset` — Upload an image (base64 or URL) to the asset library
- `get_sdk_examples` — Get SDK code examples for Node.js, Python, Java, or REST
