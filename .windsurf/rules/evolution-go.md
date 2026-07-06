---
trigger: model_decision
description: Evolution Go — REST API de WhatsApp em Go (Gin + whatsmeow). Use ao integrar/depurar Evolution Go: rotas, auth, envio, webhooks/eventos, passkey, conexão, deploy.
---

# Evolution Go — referência

Ao trabalhar com **Evolution Go** (`evolution-foundation/evolution-go`), consulte `reference/*.md` (mapa em
`SKILL.md`; índice em `AGENTS.md`). Abra o arquivo do domínio antes de montar payloads.

Essencial:
- Projeto **separado** da Evolution API (Node) e da WUZAPI.
- Auth: header `apikey` = `GLOBAL_API_KEY` (gestão de instância) ou **token da instância** (resto; sem `:instanceId` na URL).
- Rotas: `/send/text`, `/send/media`, `/message/react`. Envelope: `{message:"success", data}` / `{error}`. Health `GET /server/ok`. Licença: 503 até ativar.
- Webhook: `{event, data, instanceToken, instanceId, instanceName}`, `data` PascalCase whatsmeow, mídia em `data.Message.base64` (ou `mediaUrl` com MinIO).
- v0.7.2 (passkey/WebAuthn: `reference/passkey.md`). Código-fonte é a verdade.
