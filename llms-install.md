# Install Prems AI (LeadSniper) MCP

Prems AI is a hosted remote MCP server over Streamable HTTP with OAuth 2.1 browser sign-in. No API key or local install is required.

- **Endpoint:** `https://prems.ai/mcp`
- **Transport:** Streamable HTTP (`http`)
- **Authentication:** OAuth 2.1 + PKCE `S256`

## Claude Code
```bash
claude mcp add --transport http prems https://prems.ai/mcp
```

## Cursor / VS Code / Windsurf / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "prems": {
      "url": "https://prems.ai/mcp"
    }
  }
}
```

## Verify setup
After connecting and signing in via the browser prompt, call `prems_explain` to inspect platforms, safety rules, and plans.
