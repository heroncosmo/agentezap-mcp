---
name: agentezap-crm-e-vendas
description: Gerencia leads, Kanban, etiquetas, memória comercial e follow-up no AgenteZap via MCP.
version: "1.0.0"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# AgenteZap — CRM, Kanban e Recuperação de Vendas

Use esta Skill para transformar as conversas do WhatsApp em gestão comercial diária.

## Passo a passo

1. Consulte as etapas disponíveis com `list_kanban_stages` e etiquetas com `list_tags`.
2. Busque oportunidades com `list_leads` (filtrando por temperatura: `Ouro`, `Quente`, `Morno`, `Frio`, `Fechado`) ou `get_followup_overview`.
3. Antes de sugerir abordagem ou mover um lead, leia o contexto real com `get_contact_memory` e `get_conversation_messages`.
4. Atualizações permitidas (com confirmação quando em lote):
   - `update_lead_stage` para mover o card no Kanban.
   - `update_lead_notes` para atualizar memória comercial e temperatura.
   - `set_conversation_tag` para aplicar ou remover etiquetas.
   - `toggle_conversation_followup` para ligar ou pausar retomada automática.
5. Caso o usuário peça para responder diretamente a um lead e o escopo `write` esteja ativo, **mostre primeiro o rascunho da mensagem** e aguarde confirmação antes de chamar `send_whatsapp_text`.

## Boas práticas

- Priorize leads que já pediram preço, data ou pagamento nas últimas 48 horas.
- Respeite opt-out e nunca reative follow-up em atendimento encerrado ou já pago.
