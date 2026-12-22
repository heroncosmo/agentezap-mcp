# AgenteZap — IA de Atendimento no WhatsApp (MCP Server & Skills Pack)

Servidor **MCP remoto oficial** (Streamable HTTP) e pacote de **6 Agent Skills (`SKILL.md`)** da [AgenteZap](https://agentezap.online/mcp-whatsapp) — plataforma completa de **IA de Atendimento no WhatsApp**, CRM/Kanban, Relatórios Executivos, Coleta de Documentos/Mídias, Agenda, Delivery 3.0 e Calibração com Testes IA Cliente vs IA Agente.

Official remote **Model Context Protocol (MCP)** server and **Agent Skills (`SKILL.md`)** for **AgenteZap WhatsApp AI Customer Service (Atendimento WhatsApp)**.

- **Remote MCP Endpoint (Streamable HTTP):** `https://agentezap.online/mcp`
- **OAuth 2.1 Metadata:** `https://agentezap.online/.well-known/oauth-authorization-server`
- **Protected Resource Metadata:** `https://agentezap.online/.well-known/oauth-protected-resource`
- **Skills Manifest (`agentskills.io/v1`):** `https://agentezap.online/mcp/.well-known/skills`
- **Download All Skills (`.zip`):** `https://agentezap.online/api/mcp/skills-bundle.zip`
- **Docs & Setup:** `https://agentezap.online/mcp-whatsapp`
- **Manage Keys & Scopes:** `https://agentezap.online/mcp`

## O que você faz no Atendimento WhatsApp via MCP (v1.1.0)

- **Relatórios executivos inteligentes (`get_whatsapp_executive_report`, `analyze_lost_and_stalled_leads`, `audit_whatsapp_ai_health`, `find_customer_by_name_or_phone`):** resumo de vendas, leads quentes/parados, conversas pausadas, agendamentos e alertas em 1 chamada.
- **Documentos e mídias por cliente:** lista e baixa PDFs, fotos, comprovantes e áudios recebidos no WhatsApp organizados por nome de pasta seguro.
- **Calibração segura e testes IA Cliente vs IA Agente:** lê e edita o prompt com backup automático em `prompt_versions`, rollback imediato, simulação rápida e testes multi-turno assíncronos.
- **CRM/Kanban, Agenda, Delivery 3.0 e Revenda Multi-Empresa.**

## Supported AI Clients

- **Claude** (Claude.ai OAuth 2.1, Claude Desktop, Claude Code)
- **ChatGPT** (Remote MCP / Custom Connectors with OAuth 2.1)
- **Gemini** (Gemini CLI Streamable HTTP)
- **Hermes Agent** (Nous Research — MCP + `SKILL.md`)
- **OpenClaw** (Gateway MCP + ClawHub `SKILL.md`)
- **Cursor** & **VS Code**
