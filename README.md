# mnid

## MCP setup (Context7 + Exa)

This repo is configured with project-level MCP servers in:

`/.cursor/mcp.json`

Set your API keys in your shell before launching Cursor:

```bash
export CONTEXT7_API_KEY="your_context7_api_key"
export EXA_API_KEY="your_exa_api_key"
```

Then restart Cursor (or reload MCP servers) so both servers are picked up.
