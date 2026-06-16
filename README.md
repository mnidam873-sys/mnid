# mnid

## MCP servers (Cursor)

This repo ships a project-level Cursor MCP config at `.cursor/mcp.json` with two servers:

- **Context7** (`@upstash/context7-mcp`) — injects up-to-date, version-specific library docs into the agent. Prompt with "use context7".
- **Exa** (`exa-mcp-server`) — neural/semantic web search and content retrieval.

### Setup

1. Install [Node.js](https://nodejs.org/) >= 18 (needed for `npx`).
2. Set your Exa API key in your environment so it is picked up by `${env:EXA_API_KEY}` (get one at [exa.ai](https://exa.ai)):

   ```bash
   export EXA_API_KEY="your-exa-api-key"
   ```

   On Windows (PowerShell): `setx EXA_API_KEY "your-exa-api-key"`.
3. Open this project in Cursor, then go to `Settings → Cursor Settings → Tools & MCP` and confirm both `context7` and `exa` show up. Toggle them on / reload Cursor if needed.

The API key is referenced via `${env:EXA_API_KEY}` rather than hard-coded, so no secrets are committed to the repo.
