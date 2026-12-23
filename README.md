# WhatsApp MCP — Atendimento, Follow-up, CRM e Agenda (AgenteZap)

[![AgenteZap MCP connector](https://glama.ai/mcp/connectors/online.agentezap/whatsapp-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/online.agentezap/whatsapp-mcp)

Conecte seu **WhatsApp** direto no **Claude, ChatGPT, Gemini, Hermes Agent, OpenClaw, Cursor, VS Code** ou no seu próprio sistema — **sem VPS, sem API Key à parte e sem servidor para manter**, usando ou não a **IA de Atendimento no WhatsApp** do AgenteZap.

Official remote **Model Context Protocol (MCP)** server, **Claude Plugin (`.claude-plugin`)**, and **6 Agent Skills (`SKILL.md`)** for **AgenteZap WhatsApp (Atendimento WhatsApp, Follow-up, CRM, Agenda & Delivery)**.

- **Remote MCP Endpoint (Streamable HTTP):** `https://agentezap.online/mcp`
- **Claude Plugin (`.zip` upload):** `https://agentezap.online/api/mcp/claude-plugin.zip`
- **Claude Marketplace (GitHub):** `https://github.com/heroncosmo/agentezap-mcp`
- **OAuth 2.1 Metadata:** `https://agentezap.online/.well-known/oauth-authorization-server`
- **Protected Resource Metadata:** `https://agentezap.online/.well-known/oauth-protected-resource`
- **Skills Manifest (`agentskills.io/v1`):** `https://agentezap.online/mcp/.well-known/skills`
- **Download All Skills (`.zip`):** `https://agentezap.online/api/mcp/skills-bundle.zip`
- **Docs & Setup:** `https://agentezap.online/mcp-whatsapp`
- **Manage Keys & Scopes:** `https://agentezap.online/mcp`

## Instalar no Claude.ai em 1 minuto

1. **Plugin completo (Conector + 6 Skills):** em **Claude.ai → Plugins → Adicionar → Adicionar marketplace → Adicionar de um repositório**, cole `https://github.com/heroncosmo/agentezap-mcp` (ou baixe `agentezap-claude-plugin.zip` em **Fazer upload de plugin**).
2. **Ou só o Conector MCP:** em **Claude.ai → Plugins → Adicionar → Adicionar conector personalizado**, cole `https://agentezap.online/mcp`.
3. Clique em **Vincular** e autorize sua conta AgenteZap via **OAuth 2.1**.

## O que você faz no WhatsApp via MCP (v1.1.1)

- **Conexão de WhatsApp pronta (com ou sem IA do AgenteZap):** leia conversas, envie mensagens controladas, liste contatos e baixe documentos/mídias direto do Claude, ChatGPT, Gemini ou do seu sistema.
- **Relatórios executivos e follow-up (`get_whatsapp_executive_report`, `analyze_lost_and_stalled_leads`, `audit_whatsapp_ai_health`, `find_customer_by_name_or_phone`):** resumo de vendas, leads quentes/parados, conversas pausadas, agendamentos e alertas em 1 chamada.
- **Documentos e mídias por cliente:** lista e baixa PDFs, fotos, comprovantes e áudios recebidos no WhatsApp organizados por pasta.
- **CRM/Kanban, Follow-up automático, Agenda, Delivery 3.0, Testes IA vs IA e Revenda Multi-Empresa.**

## Instalar no Gemini CLI / Google Antigravity em 1 comando

```bash
gemini extensions install https://github.com/heroncosmo/agentezap-mcp
```

## Instalar no OpenClaw / Hermes Agent (ClawHub)

```bash
clawhub install whatsapp-mcp-agentezap
# ou no Hermes Agent:
hermes mcp add agentezap --url https://agentezap.online/mcp
hermes skills install whatsapp-mcp-agentezap
```

## Supported AI Clients

- **Claude** (Claude.ai Plugin/Marketplace/OAuth 2.1, Claude Desktop, Claude Code)
- **ChatGPT** (Remote MCP / Custom Connectors with OAuth 2.1)
- **Gemini** (Gemini CLI Streamable HTTP)
- **Hermes Agent** (Nous Research — MCP + `SKILL.md`)
- **OpenClaw** (Gateway MCP + ClawHub `SKILL.md`)
- **Cursor** & **VS Code**
