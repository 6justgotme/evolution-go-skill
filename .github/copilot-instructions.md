# Evolution Go — instruções para o Copilot

Este repositório inclui uma referência de **Evolution Go** (API REST de WhatsApp em Go + whatsmeow, da
Evolution Foundation) em `reference/*.md`, com o mapa em `SKILL.md`. Ao gerar código que integra Evolution
Go, **consulte o arquivo de `reference/` do domínio** (rotas exatas, json tags e pegadinhas estão lá).

Pegadinhas que evitam a maioria dos erros:
- Projeto **separado** da Evolution API (Node/Baileys) e da WUZAPI — rotas e payloads próprios.
- Auth via header `apikey`: nas rotas de gestão de instância é a `GLOBAL_API_KEY`; no resto **o `apikey` é o token da instância** (essas rotas não têm `:instanceId` na URL).
- Rotas reais: `/send/text`, `/send/media`, `/message/react` (não `/message/sendText/{instance}`).
- Envelope: sucesso `{ "message":"success", "data": … }`; erro `{ "error":"…" }`. Health: `GET /server/ok`. Licença obrigatória (503 até ativar).
- Webhook: `{ event, data, instanceToken, instanceId, instanceName }`; `data` em PascalCase do whatsmeow (`Info`, `Message`); mídia em `data.Message.base64` (ou `mediaUrl` com MinIO).

Cobre a v0.7.3 (inclui passkey/WebAuthn — ver `reference/passkey.md`). **O código-fonte é a verdade.**
Índice completo em `AGENTS.md`.
