# Prems AI (LeadSniper) — Outbound Sales MCP Server

> The outbound agency inside your AI: find buyers asking for what you sell, check lists, draft messages, and book meetings. A person approves and sends — Prems never sends or posts automatically.

- **Endpoint:** `https://prems.ai/mcp` (Remote Streamable HTTP, OAuth 2.1 + PKCE `S256` + DCR/CIMD)
- **Website & Docs:** https://prems.ai/mcp · **Changelog:** https://prems.ai/changelog · **Privacy:** https://prems.ai/privacy · **Terms:** https://prems.ai/terms · **Support:** contact@prems.ai
- **Publisher:** Prems AI Inc., Montréal, Québec, Canada

---

## One-click install

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000)](cursor://anysphere.cursor-deeplink/mcp/install?name=prems&config=eyJ1cmwiOiJodHRwczovL3ByZW1zLmFpL21jcCJ9)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC)](vscode:mcp/install?%7B%22name%22%3A%22prems%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fprems.ai%2Fmcp%22%7D)
[![Add to Replit](https://img.shields.io/badge/Add_to-Replit-F26207)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IlByZW1zIEFJIChMZWFkU25pcGVyKSIsImJhc2VVcmwiOiJodHRwczovL3ByZW1zLmFpL21jcCJ9)

**Goose:** `goose://extension?type=streamable_http&url=https%3A//prems.ai/mcp&id=prems&name=Prems%20AI&description=Outbound%20prospecting%20and%20drafts%20inside%20your%20AI`

---

## Install by client

### Claude Code
```bash
claude mcp add --transport http prems https://prems.ai/mcp
```

### Cursor / Claude Desktop / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "prems": {
      "url": "https://prems.ai/mcp"
    }
  }
}
```

### Codex CLI
```bash
codex mcp add prems --url https://prems.ai/mcp
```

### Gemini CLI
```bash
gemini extensions install https://github.com/Cosolo-ai/prems-mcp
```

---

## Safety & billing guarantee
- **Human-in-the-loop only:** Zero code paths send emails or post replies automatically.
- **Zero destructive tools:** `destructiveHint: false` on all 16 verbs.
- **Human-in-browser payments:** Stripe Checkout and Billing Portal links open in your browser (`who_pays: "human"`).

---

*This repository holds only the public MCP manifest and install documentation. Prems AI (LeadSniper) is proprietary SaaS operated by Prems AI Inc.; no application source code is published here.*
