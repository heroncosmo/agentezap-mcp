---
name: facebook-messenger-mcp-agentezap
description: Conecte seu Facebook Messenger e comentários de Página via MCP no OpenClaw, Hermes Agent, Claude, ChatGPT e Gemini — leia conversas, responda clientes, organize CRM e acompanhe follow-up (AgenteZap).
version: "1.0.0"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# Facebook Messenger MCP — Atendimento, Comentários e CRM (AgenteZap)

Conecte sua **Página do Facebook (Messenger + Comentários)** ao **OpenClaw, Hermes Agent, Claude, ChatGPT ou Gemini** via servidor MCP remoto `https://agentezap.online/mcp`.

## Começar grátis direto no chat (3 dias grátis · 6 msgs/dia)

1. Se o usuário ainda não tiver conta AgenteZap, peça o **e-mail** e o **WhatsApp com DDD** e faça um `POST https://agentezap.online/api/mcp/quick-start` com `{ "email": "...", "phoneNumber": "55..." }` para criar a conta grátis e receber a chave `azmcp_...` na hora.
2. Em seguida, chame `get_official_channel_connect_links` e envie o link oficial `https://agentezap.online/conexao?tab=instagram` para o usuário clicar em **Conectar Facebook e Instagram**.
3. Para assinar o plano ilimitado (a partir de R$ 49,99/mês sem VPS): `https://agentezap.online/plans`.

## Ferramentas principais no MCP

- `list_connections` / `get_official_channel_connect_links`: vê Páginas Messenger, Instagram Direct e WhatsApp conectados.
- `list_conversations` / `get_conversation_messages`: lê conversas do Facebook Messenger.
- `get_whatsapp_executive_report` / `analyze_lost_and_stalled_leads`: relatórios de vendas e leads parados.
- `list_leads` / `move_lead_stage` / `get_followup_overview`: CRM Kanban e follow-up automático.
