# mnid

## Cursor MCP setup

This workspace includes project-level MCP configuration for:

- Context7 (`@upstash/context7-mcp`)
- Exa (`exa-mcp-server`)

The committed config lives in `.cursor/mcp.json` and loads API keys from a
local `.env` file. Do not commit real API keys.

### 1. Add your local API keys

Copy the example file:

```bash
cp .env.example .env
```

Then fill in the real values:

```dotenv
CONTEXT7_API_KEY=your_context7_api_key
EXA_API_KEY=your_exa_api_key
```

### 2. Restart Cursor

Restart Cursor after editing `.env` so it reloads the MCP servers.

### 3. Optional Context7 API check

You can verify the Context7 key with:

```bash
curl -X GET "https://context7.com/api/v2/libs/search?libraryName=next.js&query=setup+ssr" \
  -H "Authorization: Bearer $CONTEXT7_API_KEY"
```
