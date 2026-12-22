# AgenteZap MCP Server & Skills Pack

Official remote **Model Context Protocol (MCP)** server and **Agent Skills (`SKILL.md`)** for [AgenteZap](https://agentezap.online/mcp-whatsapp) — WhatsApp AI, CRM/Kanban, Document/Media retrieval, Scheduling, Delivery, Prompt Calibration, and Agent-vs-Client Testing.

- **Remote MCP Endpoint (Streamable HTTP):** `https://agentezap.online/mcp`
- **OAuth 2.1 Metadata:** `https://agentezap.online/.well-known/oauth-authorization-server`
- **Protected Resource Metadata:** `https://agentezap.online/.well-known/oauth-protected-resource`
- **Skills Manifest (`agentskills.io/v1`):** `https://agentezap.online/mcp/.well-known/skills`
- **Download All Skills (`.zip`):** `https://agentezap.online/api/mcp/skills-bundle.zip`
- **Docs & Setup:** `https://agentezap.online/mcp-whatsapp`
- **Manage Keys & Scopes:** `https://agentezap.online/mcp`

## Supported AI Clients

- **Claude** (Claude.ai Web/Desktop OAuth 2.1, Claude Desktop `mcp-remote`, Claude Code)
- **ChatGPT** (Remote MCP / Custom Connectors with OAuth 2.1)
- **Gemini** (Gemini CLI Streamable HTTP)
- **Hermes Agent** (Nous Research — MCP + `SKILL.md`)
- **OpenClaw** (Gateway MCP + ClawHub `SKILL.md`)
- **Cursor** & **VS Code**

## Security Model

- OAuth 2.1 with PKCE (`S256`) and Dynamic Client Registration + scoped account-level API keys (`azmcp_...`, SHA-256 hashed).
- Strict tenant isolation and optional per-connection allowlist.
- Indirect prompt-injection boundary markers on inbound customer messages.
- Blocked destructive operations (disconnect/reset WhatsApp, bulk blasts, groups, billing/Pix, key mutation).
- Automatic `prompt_versions` backup on every prompt edit with one-step rollback.
