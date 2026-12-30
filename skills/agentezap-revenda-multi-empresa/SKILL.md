---
name: agentezap-revenda-multi-empresa
description: Visão consolidada e acompanhamento de contas de clientes para agências e revendedores White Label no AgenteZap.
version: "1.1.1"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# AgenteZap — Revenda Multi-Empresa

Use esta Skill quando uma agência ou revendedor White Label quiser acompanhar todos os seus clientes a partir do Claude, ChatGPT, Gemini, Hermes ou OpenClaw.

## Passo a passo

1. **Listar e monitorar clientes:** chame `list_reseller_clients` e `get_reseller_client_overview` para identificar canais desconectados, queda de atendimento ou oportunidades de melhoria.
2. **Diagnosticar conversas reais do cliente:** use `reseller_list_client_conversations` e `reseller_get_client_conversation_messages` passando o `clientUserId` do cliente da revenda.
3. **Calibrar prompt do cliente com segurança (trava obrigatória de teste):**
   - Leia o prompt atual e versões com `reseller_get_client_agent_config`.
   - **OBRIGATÓRIO testar antes de salvar:** rode `reseller_simulate_client_reply` (1 turno rápido) ou `reseller_start_client_ai_vs_ai_test` (simulação completa IA Cliente vs IA Agente, consultando `get_mcp_job_status`) passando o novo rascunho em `overridePrompt`.
   - Após validar, salve com backup automático via `reseller_save_client_prompt_version`.
   - Se precisar voltar atrás em 1 segundo, use `reseller_restore_client_prompt_version`.
4. **Configurar tudo do cliente da revenda (passando `clientUserId`):** todas as tools de configurações avançadas (`update_agent_settings`, `create_channel_agent`, `update_channel_agent`, `bind_agent_to_channel`, `list_flows`, `save_flow_definition`, `update_followup_config`, `manage_exclusion_number`, `update_audio_config`, `update_scheduling_config`, `upsert_product`, `toggle_delivery_item_availability`, `get_cashflow_summary`, `record_financial_sale`, `record_financial_refund`, `get_financial_transaction_by_external_id`, `list_sectors_and_team`) aceitam `clientUserId` para o revendedor gerenciar seus clientes com isolamento total.
   - No Caixa, confirme o cliente antes de lançar. Além de `reseller`, use `delivery` para o resumo ou `crm` para consultar por ID, vender e estornar. Chave restrita por linha não opera outra conta.
5. Monte relatórios executivos ordenados por prioridade (canais desconectados primeiro, depois ajustes de atendimento).

## Sigilo comercial

- Em qualquer mensagem ou material voltado ao cliente final da revenda, preserve sempre a marca e os preços configurados pelo próprio revendedor.


## Conectar WhatsApp quando solicitado
Confira get_connection_status. Se já estiver conectado, preserve a sessão. No computador, chame get_whatsapp_qr_code e exiba a imagem original, sem recriar ou compartilhar. No celular, use request_whatsapp_pairing_code com o número informado pelo usuário. Se não souber o dispositivo, pergunte. Inclua sempre o link setupUrl completo retornado na chamada, sem remover a conexão, inclusive no Gemini, Hermes e OpenClaw. Em aplicativos sem imagem, use esse link para abrir o QR no navegador. Nunca peça chaves ou códigos de aprovação no chat. Confirme o status depois.
