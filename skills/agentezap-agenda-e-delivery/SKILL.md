---
name: agentezap-agenda-e-delivery
description: Consulta o Caixa e gerencia agendamentos, catálogo de produtos e pedidos do Delivery no AgenteZap via MCP.
version: "1.1.1"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# AgenteZap — Agenda, Catálogo e Delivery

Use esta Skill para operar rotina diária de serviços (clínica, barbearia, salão, consultório) e comércio/delivery.

## Agenda

1. Consulte compromissos do período com `list_appointments` e configurações (horários por dia da semana, fuso horário, Google Agenda, lembretes) com `get_scheduling_config` / `update_scheduling_config`.
2. Antes de marcar qualquer horário, chame `get_available_slots` para a data desejada.
3. Só chame `create_appointment` em horário confirmado como livre e com nome + telefone do cliente.
4. Para cancelamento, confirme antes com o usuário e registre o motivo em `cancel_appointment`.

## Catálogo, Delivery 3.0 e Caixa

1. Consulte preços/estoque em `list_products`, crie ou edite itens com `upsert_product` e marque **Disponível / Esgotado** em 1 clique com `toggle_delivery_item_availability`.
2. Acompanhe pedidos do dia em `list_delivery_orders`, detalhes em `get_delivery_order` e atualize status ou ritmo de pico (`normal` / `busy` / `peak`) com `update_delivery_order_status`.
3. Consulte o **Fluxo de Caixa** (lançamentos gravados, sem projeções de Agenda ou Delivery — bruto das vendas, taxas, líquido, estornos e saldo) com `get_cashflow_summary` (aceita filtros `startDate`, `endDate`, `platform`, `category`, `externalId`, `conversationId`).
   - O resumo exige `delivery` e aceita somente leitura. As três ferramentas abaixo exigem `crm`. Só registre vendas ou estornos com escrita e confirmação.
   - Para lançar vendas externas com deduplicação (`externalId`), taxas e vínculo com a conversa, use `record_financial_sale`; para estornos/reembolsos vinculados, use `record_financial_refund`; para conferir por ID externo, use `get_financial_transaction_by_external_id`.
4. Entregue resumos em tabela limpa com: número do pedido/horário, cliente, status, valor e pendências.


## Conectar WhatsApp quando solicitado
Confira get_connection_status. Se já estiver conectado, preserve a sessão. No computador, chame get_whatsapp_qr_code e exiba a imagem original, sem recriar ou compartilhar. No celular, use request_whatsapp_pairing_code com o número informado pelo usuário. Se não souber o dispositivo, pergunte. Inclua sempre o link setupUrl completo retornado na chamada, sem remover a conexão, inclusive no Gemini, Hermes e OpenClaw. Em aplicativos sem imagem, use esse link para abrir o QR no navegador. Nunca peça chaves ou códigos de aprovação no chat. Confirme o status depois.
