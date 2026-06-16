# Cursor MCP Configuration

This folder configures the [Model Context Protocol](https://modelcontextprotocol.io) servers that Cursor will load when this project is open.

## Servers configured

- **context7** — [`@upstash/context7-mcp`](https://github.com/upstash/context7) — fetches up-to-date library documentation.
- **exa** — [`exa-mcp-server`](https://github.com/exa-labs/exa-mcp-server) — web search via Exa.

## Setup

Both servers read their API keys from environment variables, so secrets are **not** stored in this repo.

### 1. Get API keys

- Context7: <https://context7.com> → account dashboard.
- Exa: <https://dashboard.exa.ai/api-keys>.

> **Rotate any key that has been pasted into a chat, ticket, or shared document.**

### 2. Export the keys before launching Cursor

Add the following to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.):

```bash
export CONTEXT7_API_KEY="your-context7-key"
export EXA_API_KEY="your-exa-key"
```

Then reload the shell and (re)start Cursor so it picks up the variables:

```bash
source ~/.zshrc   # or ~/.bashrc
```

### 3. Verify in Cursor

1. Open this project in Cursor.
2. Go to **Settings → MCP**.
3. You should see `context7` and `exa` listed as enabled.
4. The chat panel will now expose tools like `resolve-library-id`, `get-library-docs` (Context7) and `web_search_exa` (Exa).

## Quick sanity check (outside Cursor)

```bash
# Context7 — search libraries
curl -X GET "https://context7.com/api/v2/libs/search?libraryName=next.js&query=setup+ssr" \
  -H "Authorization: Bearer $CONTEXT7_API_KEY"

# Exa — search
curl -X POST "https://api.exa.ai/search" \
  -H "x-api-key: $EXA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"latest Next.js SSR docs","numResults":3}'
```

## Notes

- `mcp.json` uses `${VAR}` interpolation; Cursor expands these from the environment it was launched in.
- If a server fails to start, check the Cursor logs (Help → Show Logs → MCP) — usually the API key isn't visible to the Cursor process.
- Never commit real keys. If you must use a per-project key file, add it to `.gitignore`.
