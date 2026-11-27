# AGENTS.md — Evolution Go (referência para agentes de IA)

> Arquivo lido automaticamente por vários assistentes de código (OpenAI Codex, Cursor, Windsurf, Zed,
> Aider, Jules, …). Ele **roteia** o agente para a base de conhecimento em `reference/*.md`.

Este repositório é uma **skill / pacote de conhecimento** sobre a **Evolution Go** — API REST
multi-instância de WhatsApp escrita em **Go (Gin + whatsmeow)**, da Evolution Foundation
([`evolution-foundation/evolution-go`](https://github.com/evolution-foundation/evolution-go)). Cobre a
**v0.7.3** (inclui pareamento por **passkey/WebAuthn**). Conteúdo extraído do **código-fonte** — quando a
doc oficial diverge do código, vale o código.

## Como usar esta referência
Ao trabalhar com Evolution Go, **abra o arquivo de `reference/` correspondente** antes de montar payloads
(os campos exatos, json tags e pegadinhas estão lá). Comece por [`SKILL.md`](SKILL.md) (mapa mestre) e
aprofunde no arquivo certo:

| Assunto | Arquivo |
|--------|---------|
| Instâncias, QR, pairing code, proxy, advanced settings | [reference/instances.md](reference/instances.md) |
| Estados de conexão, quedas, reconexão sem perder a instância | [reference/connection-states.md](reference/connection-states.md) |
| Pareamento por **passkey/WebAuthn** (v0.7.2+) | [reference/passkey.md](reference/passkey.md) |
| Envio: texto, link, mídia, áudio, enquete, sticker, localização, contato, status | [reference/messages.md](reference/messages.md) |
| Interativos: botões (incl. PIX), listas, carrossel, resultado de enquete | [reference/interactive.md](reference/interactive.md) |
| Operações de mensagem/chat (react, presença, markread, editar, deletar…) | [reference/chat-ops.md](reference/chat-ops.md) |
| Usuário, contatos, privacidade, bloqueio, perfil | [reference/user-profile.md](reference/user-profile.md) |
| Grupos e comunidades | [reference/groups.md](reference/groups.md) |
| Newsletters/canais e etiquetas (labels) | [reference/newsletter-labels.md](reference/newsletter-labels.md) |
| Webhooks + catálogo de eventos + payloads + transportes | [reference/webhooks-events.md](reference/webhooks-events.md) |
| Deploy, env vars, licença/Manager, MinIO/S3, Postgres | [reference/deploy-config.md](reference/deploy-config.md) |
| Receitas (integração via N8N e via backend) | [reference/recipes.md](reference/recipes.md) |

## Pegadinhas que evitam 90% dos erros (leia antes)
- **É um projeto SEPARADO** da Evolution API (Node/Baileys) e da WUZAPI — rotas e payloads próprios.
- **Auth:** header `apikey`. Nas rotas de gestão de instância é a `GLOBAL_API_KEY`; em **todo o resto o
  `apikey` É o token da instância** → essas rotas **não** levam `:instanceId` na URL.
- **Rotas reais:** `/send/text`, `/send/media`, `/message/react` (NÃO `/message/sendText/{instance}` como na versão Node).
- **Envelope:** sucesso `{ "message":"success", "data": … }`; erro `{ "error":"…" }` (string). Health: `GET /server/ok`.
- **Webhook:** envelope `{ event, data, instanceToken, instanceId, instanceName }`, com `data` em PascalCase do whatsmeow (`Info`, `Message`). Mídia em `data.Message.base64` (ou `mediaUrl` com MinIO).
- **Licença obrigatória:** endpoints respondem **503** até ativar (Manager `/manager/login`, ou `EVOLUTION_OPERATOR_EMAIL` headless).
- **Passkey** só aparece em contas travadas pelo servidor (exceção; exige desktop + extensão). Ver [reference/passkey.md](reference/passkey.md).

> ⚠️ **Não oficial** — pacote da comunidade, sem afiliação com a Evolution Foundation. Ver `NOTICE`.
