# mnid

## Cursor MCP setup

This project includes project-level Cursor MCP configuration in `.cursor/mcp.json` for:

- Context7 (`@upstash/context7-mcp`)
- Exa (`exa-mcp-server`)

Create a local `.env` file from `.env.example` and add your real API keys:

```bash
cp .env.example .env
```

```env
CONTEXT7_API_KEY=your_context7_api_key
EXA_API_KEY=your_exa_api_key
```

Then restart Cursor and enable the MCP servers from Cursor Settings > MCP.

Example Context7 API check:

```bash
curl -X GET "https://context7.com/api/v2/libs/search?libraryName=next.js&query=setup+ssr" \
  -H "Authorization: Bearer $CONTEXT7_API_KEY"
```
