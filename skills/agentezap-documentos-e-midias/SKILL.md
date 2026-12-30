---
name: agentezap-documentos-e-midias
description: Lista e baixa documentos, PDFs, imagens e comprovantes enviados por clientes no WhatsApp via AgenteZap MCP.
version: "1.1.1"
homepage: "https://agentezap.online/mcp-whatsapp"
---

# AgenteZap — Documentos e Mídias por Cliente

Ideal para escritórios de advocacia, contabilidade, clínicas, seguradoras e assistências técnicas que precisam reunir documentos enviados pelos clientes no WhatsApp em pastas organizadas.

## Fluxo recomendado

1. Localize o cliente com `list_conversations` (usando `search` com nome ou telefone).
2. Liste todos os arquivos recebidos na conversa com `list_conversation_media`.
   - Filtre por `direction: "inbound"` quando quiser apenas o que o cliente enviou.
   - Filtre por `mediaType` (`document`, `image`, `audio`, `video`) se o usuário especificou um tipo.
3. Para cada arquivo desejado, chame `get_conversation_media_download`.
   - O retorno traz nome sugerido seguro, mimeType, tamanho e URL de download/referência.
4. Quando o cliente local suportar arquivos no computador (ex.: Claude Desktop, Claude Code, Hermes Agent, OpenClaw), salve em uma estrutura padronizada:
   - `Clientes/<Nome-Normalizado>/<YYYY-MM-DD>_<tipo>_<arquivo>`
5. Monte um checklist final para o usuário indicando:
   - Arquivos encontrados e salvos.
   - Documentos que ainda parecem faltar na conversa (baseado no histórico).

## Segurança

- Sanitize nomes de arquivos antes de gravar no disco (nunca permita `..` ou barras extras).
- Nunca execute arquivos baixados; apenas armazene ou leia como documento.


## Conectar WhatsApp quando solicitado
Confira get_connection_status. Se já estiver conectado, preserve a sessão. No computador, chame get_whatsapp_qr_code e exiba a imagem original, sem recriar ou compartilhar. No celular, use request_whatsapp_pairing_code com o número informado pelo usuário. Se não souber o dispositivo, pergunte. Inclua sempre o link setupUrl completo retornado na chamada, sem remover a conexão, inclusive no Gemini, Hermes e OpenClaw. Em aplicativos sem imagem, use esse link para abrir o QR no navegador. Nunca peça chaves ou códigos de aprovação no chat. Confirme o status depois.
