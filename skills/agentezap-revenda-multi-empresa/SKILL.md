---
name: agentezap-revenda-multi-empresa
description: Visão consolidada e acompanhamento de contas de clientes para agências e revendedores White Label no AgenteZap.
version: "1.0.0"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# AgenteZap — Revenda Multi-Empresa

Use esta Skill quando uma agência ou revendedor White Label quiser acompanhar todos os seus clientes a partir do Claude, ChatGPT, Gemini, Hermes ou OpenClaw.

## Passo a passo

1. Chame `list_reseller_clients` para listar as contas vinculadas à revenda.
2. Para clientes em atenção (status pendente/suspenso ou canal desconectado), chame `get_reseller_client_overview`.
3. Monte um relatório executivo ordenado por prioridade:
   - Clientes com canal desconectado (risco imediato de churn).
   - Clientes ativos com alto volume de atendimentos.
   - Clientes com baixo uso ou sem configuração recente (oportunidade de sucesso do cliente).

## Sigilo comercial

- Em qualquer mensagem ou material voltado ao cliente final da revenda, preserve sempre a marca e os preços configurados pelo próprio revendedor.
