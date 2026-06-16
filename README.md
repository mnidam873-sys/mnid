# MCP Servers for Cursor

This project ships a `.cursor/mcp.json` that registers two Model Context Protocol (MCP) servers for use inside Cursor:

- **Context7** (`@upstash/context7-mcp`) — pulls up-to-date, version-specific library documentation and code examples directly into the model's context.
- **Exa** (`exa-mcp-server`) — gives the model real-time web search powered by Exa.

## Setup

1. Make sure you have Node.js 18+ installed so `npx` can fetch the MCP packages.
2. Open `.cursor/mcp.json` and replace the placeholder values with your real API keys:
   - `YOUR_CONTEXT7_API_KEY_HERE` → your [Context7](https://context7.com/dashboard) API key.
   - `YOUR_EXA_API_KEY_HERE` → your [Exa](https://dashboard.exa.ai/api-keys) API key.
3. Reload Cursor (or open `Settings → MCP`) and toggle each server on. They should report a green "running" status.

## Notes

- Context7 works without a key but rate limits are much higher with one.
- Exa requires a key to function.
- This file is project-scoped. To enable the same servers globally instead, copy the same JSON into `~/.cursor/mcp.json`.
- Do not commit real API keys. Treat `mcp.json` like any other secret-bearing config in shared repos; consider adding it to `.gitignore` once you fill in real keys.
