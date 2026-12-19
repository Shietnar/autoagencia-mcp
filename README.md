# AutoAgency (AutoAgencia) — MCP connector

[AutoAgency](https://autoagencia.io/?lng=en) is one AI system for marketing, sales and management: 100 specialized AI agents. This connector lets an AI assistant work in an AutoAgency workspace: CRM pipeline, ad results (Google, Meta, TikTok), customer conversations, Brazilian tax invoices, and approvals.

- **Server (remote, Streamable HTTP):** `https://autoagencia.io/api/public/mcp`
- **Sign-in:** OAuth with your AutoAgency account (the owner picks the permissions), or an API key created in Integrations.
- **Tools and safety bands (read-only / writes / only with the owner's yes):** https://autoagencia.io/developers · [Português](https://autoagencia.io/desenvolvedores) · [Español](https://autoagencia.io/es/desarrolladores)
- **Official MCP Registry:** `io.autoagencia/autoagencia`
- **Requires** an AutoAgency account. Support: suporte@autoagencia.io · [Privacy](https://autoagencia.io/privacidade?lng=en)

## Install

**Claude** — Settings › Connectors › Add custom connector › `https://autoagencia.io/api/public/mcp`

**Claude Code**
```
claude mcp add --transport http autoagencia https://autoagencia.io/api/public/mcp
```

**Gemini CLI**
```
gemini extensions install https://github.com/Shietnar/autoagencia-mcp
```

**Antigravity**
```
agy plugin install https://github.com/Shietnar/autoagencia-mcp
```
Then open the plugin and sign in with your AutoAgency account when asked.

**Cursor** — add to `.cursor/mcp.json`:
```json
{ "mcpServers": { "autoagencia": { "url": "https://autoagencia.io/api/public/mcp" } } }
```

**ChatGPT** — Settings › Apps › Advanced › Developer mode › add the URL above as a custom MCP connection.

This repository only holds connection settings; the server is hosted by AutoAgency.
