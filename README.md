# Finder World MCP — Public Information Hub

Public, read-only **MCP server** for [Finder World](https://finderworld.org/) — a Korean directory hub of 19 categories (18 portals) covering dental clinics, wedding venues, academies, travel, interior, public institutions, K-beauty, pet care and more.

- **Endpoint:** `https://finderworld.org/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0) — stateless
- **Auth:** none (public, read-only)
- **Protocol:** MCP `2025-06-18` (also accepts `2025-03-26`, `2024-11-05`)
- **Tools:** 6 (see below)

## Connect

```bash
# Claude Code
claude mcp add --transport http finderworld https://finderworld.org/mcp

# Any MCP client that supports Streamable HTTP: add the URL above.
```

Raw JSON-RPC example:

```bash
curl -s https://finderworld.org/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

## Tools

| Tool | What it returns |
| --- | --- |
| `list_categories` | 19 categories (18 portals + category 19 open registration) with code, name, URL and live visit statistics summary |
| `get_hub_stats` | Live hub statistics: total and today visits, today 6 visitor groups, per-portal breakdown, MCP call counts |
| `get_portal_summary` | One portal: official URL, `llms.txt`, `sitemap.xml`, free check link and live visit statistics |
| `search_dental` | Public Dental Finder clinic search (19,664 Korean dental clinics) by name, station, district or conditions (Saturday, night, parking, specialist) |
| `get_dental_clinic` | Public facts for one dental clinic (hours, closed days, parking, specialists, equipment, homepage, URL) |
| `get_mcp_directory_status` | The 18 external MCP directories and current registration status |

All tools are annotated `readOnlyHint: true`. Only public facts are returned — no private data, no scores that require a clinic member login.

## What is Finder World?

Finder World (https://finderworld.org/) collects public information about businesses and institutions that meet each category's criteria and publishes it as standard JSON data cards so that AI can retrieve accurate information. People see the same source as HTML.

- Hub: https://finderworld.org/
- `llms.txt`: https://finderworld.org/llms.txt
- Categories: https://finderworld.org/#categories
- Live statistics: https://finderworld.org/api/hub-stats

## Files in this repository

- `server.json` — Official MCP Registry metadata (domain-verified namespace `org.finderworld`; proof at https://finderworld.org/.well-known/mcp-registry-auth)
- `README.md` — this file

## Copyright

© 2026 파인더월드 (Finder World) — https://finderworld.org/
