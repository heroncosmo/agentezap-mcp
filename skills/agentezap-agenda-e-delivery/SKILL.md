---
name: agentezap-agenda-e-delivery
description: Consulta e gerencia agendamentos, catálogo de produtos e pedidos do Delivery no AgenteZap via MCP.
version: "1.0.0"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# AgenteZap — Agenda, Catálogo e Delivery

Use esta Skill para operar rotina diária de serviços (clínica, barbearia, salão, consultório) e comércio/delivery.

## Agenda

1. Consulte compromissos do período com `list_appointments`.
2. Antes de marcar qualquer horário, chame `get_available_slots` para a data desejada.
3. Só chame `create_appointment` em horário confirmado como livre e com nome + telefone do cliente.
4. Para cancelamento, confirme antes com o usuário e registre o motivo em `cancel_appointment`.

## Catálogo e Delivery

1. Consulte preços, estoque e descrições em `list_products`.
2. Acompanhe pedidos do dia em `list_delivery_orders` e detalhes em `get_delivery_order`.
3. Entregue resumos em tabela limpa com: número do pedido/horário, cliente, status, valor e pendências.
