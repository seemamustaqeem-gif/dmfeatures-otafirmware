# dmfeatures-otafirmware

OTA firmware discovery materials for Trimble device management.

## Discovery Hub

Open the static Modus-styled hub in a browser (no build step):

```bash
# from the repo root
start docs/ota-discovery-hub.html
# or open the file directly: docs/ota-discovery-hub.html
```

The page loads Trimble Modus 2.0 Web Components from the jsDelivr CDN (`@trimble-oss/moduswebcomponents@1.24.0`). An internet connection is required the first time so the CDN scripts and styles can load.

## Modus Docs MCP (optional for Cursor)

Project config: `.cursor/mcp.json` registers the `modus-docs` MCP server via `@trimble-oss/moduswebcomponents-mcp`.
