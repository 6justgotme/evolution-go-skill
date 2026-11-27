---
name: evolution-go
description: >-
  Referência canônica e exaustiva do Evolution Go — API REST multi-instância para WhatsApp escrita em
  Go (Gin + whatsmeow), da Evolution Foundation, extraída do código-fonte (evolution-foundation/evolution-go)
  + wiki oficial + swagger. É um projeto SEPARADO da Evolution API (Node/Baileys) e da WUZAPI, com rotas e
  auth próprios. Use para QUALQUER integração com WhatsApp via Evolution Go: criar/conectar instância
  (QR code, pairing code), gestão de conexão e estados (quedas, auto-reconnect, saber quando cai, reconectar
  sem perder a instância, CONNECT_ON_STARTUP), advanced settings, enviar mensagens (texto, link, mídia, áudio, enquete,
  sticker, localização, contato, status/stories, botões incl. PIX, listas, carrossel), operações de mensagem/chat
  (react, presença, markread, baixar mídia, editar/deletar, pin/mute/archive, history-sync), usuário/perfil/
  privacidade/bloqueio/contatos, grupos e comunidades, newsletters/canais, etiquetas (labels), rejeitar chamada,
  webhooks e o catálogo COMPLETO de eventos + payloads (MESSAGE, SEND_MESSAGE, CONNECTION, QRCODE, BUTTON_CLICK…),
  transportes (RabbitMQ, NATS, WebSocket), storage de mídia (MinIO/S3), licença/Manager, banco (Postgres/GORM),
  proxy, deploy (docker, env vars) e erros. Triggers: "evolution go", "evolution-go", "evoapicloud/evolution-go",
  "whatsapp go", "whatsmeow", "GLOBAL_API_KEY", "apikey token instancia", "/send/text", "/send/media",
  "/instance/create", "/instance/pair", "/server/ok", "pairing code go", "QR code evolution go", "botao pix whatsapp",
  "estado de conexao", "instancia caiu", "reconectar whatsapp", "/instance/reconnect", "Disconnected", "LoggedOut",
  "CONNECT_ON_STARTUP", "Client outdated", "405 evolution go", "evolution go nao conecta", "blocklist", "auto-reconnect", "manter sessao whatsapp", "passkey", "WebAuthn", "PASSKEY_PUBLIC_URL",
  "passkey-helper", "shortcake", "CRSC", "chave de acesso whatsapp", "EVOLUTION_OPERATOR_EMAIL", "v0.7.2", "v0.7.3", "multi-tenant whatsapp", "uma instancia por cliente",
  "/passkey-ceremony", "/message/markplayed", "/group/settings",
  "BUTTON_CLICK", "newsletter whatsapp", "evolution foundation", "manager evolution go", "licenca evolution go".
---

# Evolution Go — REST API para WhatsApp (Go + whatsmeow)

API REST **multi-instância** para WhatsApp escrita em **Go** (build exige **Go 1.26** desde 0.7.3; framework **Gin**), sobre a lib
[whatsmeow](https://github.com/tulir/whatsmeow) (WhatsApp multi-device). Mantida pela **Evolution
Foundation**. Cada conexão = uma **instância**, identificada por `name` e protegida por um `token`
(que É a `apikey` daquela instância — veja Autenticação).

> ⚠️ **NÃO confundir com os projetos irmãos.** Evolution Go é distinto de:
> - **Evolution API** (Node/TypeScript, Baileys) → skill `evolution-api`. Rotas e payloads DIFERENTES
>   (lá é `/message/sendText/{instance}`; aqui é `/send/text` sem instância na URL).
> - **WUZAPI** (Go/whatsmeow também, mas outra API) → skill `wuzapi`.
>
> Onde a doc oficial/README divergir do código-fonte, **vale o que está aqui** (extraído dos
> handlers/DTOs/routes do repo). O conteúdo foi confirmado direto no código-fonte Go; quando um
> ponto não puder ser determinado a partir das fontes disponíveis, o arquivo de reference diz
> explicitamente **"não exposto no código-fonte"** com o motivo, em vez de deixar a afirmação vaga.

- **Repo:** https://github.com/evolution-foundation/evolution-go · módulo Go `github.com/evolution-foundation/evolution-go` (renomeado de `EvolutionAPI/*` em 0.7.2)
- **Docs:** https://docs.evolutionfoundation.com.br/evolution-go · **Wiki no repo:** `docs/wiki/`
- **Imagem Docker:** `evoapicloud/evolution-go` · **Versão de referência desta skill:** **v0.7.3** (arquivo `VERSION`, lançada 2026-11-12). Desde 0.7.2 usa o **whatsmeow oficial** (`go.mau.fi/whatsmeow`), sem fork.
- **Rotas/DTOs não mudaram de 0.7.2 → 0.7.3** (`routes.go` idêntico). A 0.7.3 é correção crítica + 1 mudança de resposta (blocklist) — ver "Novidades 0.7.3" abaixo.
- **Base URL** = host do deploy na porta `SERVER_PORT` (default **8080**). Rotas na raiz, ex.: `POST {baseUrl}/send/text`.
- **Swagger UI:** `{baseUrl}/swagger/index.html` · **Manager (painel React):** `{baseUrl}/manager`.

## Autenticação (LEIA PRIMEIRO — pegadinha nº 1)

**Header único, sempre:** `apikey: <valor>` (o CORS também expõe `ApiKey`, mas o código lê `apikey`).
**NÃO** é `Authorization`/`Bearer`. Há **dois níveis**, decididos pela rota:

| Nível | Middleware | O que envia em `apikey` | Acessa |
|------|-----------|------------------------|--------|
| **Admin/global** | `AuthAdmin` | a **`GLOBAL_API_KEY`** do deploy | Gestão de instâncias: create, all, info, delete, proxy, forcereconnect, logs |
| **Instância** | `Auth` | o **`token` daquela instância** | Todo o resto (send, message, chat, group, user, …) |

> 🔑 **O `apikey` no nível Instância É o token da instância.** O guard faz
> `GetInstanceByToken(apikey)` → resolve a instância a partir do próprio token. **Por isso as rotas de
> instância NÃO levam `:instanceId` na URL** (a instância sai do header). Você define esse `token` no
> `POST /instance/create` (campo `token`, obrigatório). Exceção de rota: `/instance/:instanceId/advanced-settings`
> carrega `:instanceId` no path mas ainda é `Auth`.

Falha de auth → **HTTP 401** com corpo **`{"error":"not authorized"}`** (string única).

```bash
# Admin: listar todas as instâncias (precisa da GLOBAL_API_KEY)
curl {baseUrl}/instance/all -H "apikey: GLOBAL_API_KEY"

# Instância: enviar texto (apikey = token da instância)
curl -X POST {baseUrl}/send/text -H "apikey: TOKEN_DA_INSTANCIA" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "text": "olá mundo" }'
```

## Envelope de resposta (pegadinha nº 2)

- **Sucesso** típico: `200 { "message": "success", "data": { … } }`.
- **Erro**: `{ "error": "<mensagem>" }` — **string única**, NÃO um array como na Evolution API Node.
- Envio/criação costuma responder **200** (não 201). Sempre cheque o HTTP status e o campo `error`.

## Formato do número / JID (pegadinha nº 3)

| Uso | Formato |
|-----|---------|
| Contato individual | `5511999999999` ou `5511999999999@s.whatsapp.net` |
| Grupo | `120363XXXXXXXXXXXX@g.us` |
| LID (privacidade) | `XXXXXXXX@lid` — chega em eventos; ao **enviar** prefira o número real |
| Newsletter / canal | `XXXXXXXXXX@newsletter` |
| Status / stories | `status@broadcast` (usado por `/send/status/*`) |

O campo se chama **`number`** (aceita **string OU array de strings**). Um middleware normaliza via
`utils.CreateJID`. Nas rotas `/send/*` existe o flag **`formatJid`** (default `true`): mande
`"formatJid": false` para enviar o número **cru**, sem normalização/validação. Campo vazio → 400
`{"error":"number is required and cannot be empty"}`.

## Saúde / Licença / Manager

- **Health:** `GET /server/ok` → `{ "status": "ok" }` (público, sem apikey). *(Não há payload de versão em `/` como na Node.)*
- **Licença obrigatória:** ao subir pela 1ª vez, os endpoints retornam **503** até você ativar a licença
  pelo **Manager** (`{baseUrl}/manager/login`): informe a API URL + `GLOBAL_API_KEY` e conclua o registro.
  Estado persiste no banco (`runtime_configs`); heartbeats mantêm ativo. Detalhes em [deploy-config.md](reference/deploy-config.md).
- **`Client outdated (405)` = versão velha.** Desde **2026-11-02** o WhatsApp recusa a versão de cliente que a 0.7.2
  manda: TODA instância cai e não reconecta. Correção: subir para **`evoapicloud/evolution-go:0.7.3`** (ou build próprio
  com whatsmeow `54038813c47f`+). Sessões pareadas voltam **sem novo QR**. Se ver 405 nos logs, atualize a imagem antes de mexer em qualquer outra coisa.
- **Conexão / quedas / reconexão:** o auto-reconnect do whatsmeow é **desligado**; quedas transitórias
  (`Disconnected`) **se auto-curam**, mas `ConnectFailure`/`LoggedOut` não. A sessão vive no **auth DB** —
  nunca use `logout`/`delete` se quer manter a instância. Guia completo: [connection-states.md](reference/connection-states.md).

## Mapa de rotas (do `pkg/routes/routes.go` — fonte da verdade)

Legenda de auth: **[A]** = `AuthAdmin` (GLOBAL_API_KEY) · **[I]** = `Auth` (token da instância).

| Grupo | Rotas | Auth | Reference |
|-------|-------|:---:|-----------|
| **Instância — gestão** | `POST /instance/create` · `GET /instance/all` · `GET /instance/info/:id` · `DELETE /instance/delete/:id` · `POST\|DELETE /instance/proxy/:id` · `POST /instance/forcereconnect/:id` · `GET /instance/logs/:id` | [A] | [instances.md](reference/instances.md) |
| **Instância — conexão** | `POST /instance/connect` · `GET /instance/status` · `GET /instance/qr` · `POST /instance/pair` · `POST /instance/disconnect` · `POST /instance/reconnect` · `DELETE /instance/logout` · `GET\|PUT /instance/:id/advanced-settings` | [I] | [instances.md](reference/instances.md) |
| **Estados de conexão** | quedas & auto-reconnect, saber quando cai (webhook + polling), reconectar **sem perder a instância**, `logout` vs `disconnect`, `CONNECT_ON_STARTUP` | [I] | [connection-states.md](reference/connection-states.md) |
| **Passkey (WebAuthn)** | pareamento de contas travadas por passkey (Shortcake/CRSC) — caminho de exceção; exige desktop + extensão | público | [passkey.md](reference/passkey.md) |
| **Envio padrão** | `POST /send/text` · `/send/link` · `/send/media` · `/send/poll` · `/send/sticker` · `/send/location` · `/send/contact` · `/send/status/text` · `/send/status/media` | [I] | [messages.md](reference/messages.md) |
| **Interativos** | `POST /send/button` · `/send/list` · `/send/carousel` · `GET /polls/:pollMessageId/results` | [I] | [interactive.md](reference/interactive.md) |
| **Mensagem/Chat** | `POST /message/react` · `/presence` · `/markread` · `/markplayed` · `/downloadmedia` · `/status` · `/delete` · `/edit` · `POST /chat/pin·unpin·archive·unarchive·mute·unmute` **(TODO: not working)** · `/chat/history-sync` · `POST /call/reject` | [I] | [chat-ops.md](reference/chat-ops.md) |
| **Usuário/Perfil** | `POST /user/info·check·avatar·block·unblock·profilePicture·profileName·profileStatus` · `GET /user/contacts·blocklist` · `GET\|POST /user/privacy` | [I] | [user-profile.md](reference/user-profile.md) |
| **Grupos/Comunidades** | `GET /group/list·myall` · `POST /group/info·invitelink·photo·name·description·create·participant·settings·join·leave` · `POST /community/create·add·remove` | [I] | [groups.md](reference/groups.md) |
| **Newsletter/Labels** | `POST /newsletter/create·info·link·subscribe·messages` · `GET /newsletter/list` · `POST /label/chat·message·edit` · `GET /label/list` · `POST /unlabel/chat·message` | [I] | [newsletter-labels.md](reference/newsletter-labels.md) |
| **Eventos/Webhooks** | Config por instância (`webhook`, `rabbitmqEnable`, `websocketEnable`, `natsEnable`, `events`) + transportes | — | [webhooks-events.md](reference/webhooks-events.md) |
| **Infra/Deploy** | env vars, docker, licença/Manager, MinIO/S3, Postgres, erros | — | [deploy-config.md](reference/deploy-config.md) |
| **Receitas** | integração via N8N (HTTP Request + trigger de webhook) e via backend puro (fetch/axios) | — | [recipes.md](reference/recipes.md) |

### Rotas fora do `routes.go` (registradas no `main.go`/`pkg/core`)

- **`GET /ws`** — WebSocket de eventos. Auth pela **querystring**: `?token=<GLOBAL_API_KEY>&instanceId=<id>`
  (o `token` tem que ser a chave global; `apikey` header não vale aqui). Entrega `{ queue, payload }` com
  `payload` = envelope inteiro serializado como **string** (duplo `JSON.parse`). Requer `websocketEnable` na instância.
- **`/license/register` · `/license/activate` · `/license/status`** + **gate de licença** — `core.GateMiddleware`
  roda antes de tudo e responde **503** em qualquer rota de negócio até a licença ser ativada (allowlist:
  `/server/ok`, `/license/*`, `/manager`, `/assets`, `/swagger*`, `/ws`, favicon). Ver [deploy-config.md](reference/deploy-config.md).
- **`GET /passkey-ceremony/:token` · `POST .../response` · `POST .../confirm`** (0.7.2) — cerimônia de
  pareamento por **passkey/WebAuthn**. **Públicas** (sem `apikey`; segurança pelo token de cerimônia opaco,
  TTL 5min) e isentas do gate. Só entram quando a conta está travada por passkey. Ver [passkey.md](reference/passkey.md).

## Objeto `Instance` (de `pkg/instance/model`)

`id` (uuid) · `name` · `token` (único; = apikey da instância) · `webhook` · `rabbitmqEnable` ·
`websocketEnable` · `natsEnable` · `jid` · `qrcode` · `connected` (bool) · `expiration` · `disconnect_reason`
· `events` · `os_name` · `proxy` · `client_name` · `createdAt`. **Advanced settings:** `alwaysOnline`,
`rejectCall`, `msgRejectCall`, `readMessages`, `ignoreGroups`, `ignoreStatus`.

## Eventos (catálogo — de `pkg/internal/event_types`)

14 tipos + `ALL`: `MESSAGE`, `SEND_MESSAGE`, `READ_RECEIPT`, `PRESENCE`, `HISTORY_SYNC`, `CHAT_PRESENCE`,
`CALL`, `CONNECTION`, `LABEL`, `CONTACT`, `GROUP`, `NEWSLETTER`, `QRCODE`, `BUTTON_CLICK`.
Os eventos que a instância recebe são escolhidos no **`connect`** (campo `subscribe`); o destino é o
`webhookUrl`/transportes daquela instância. Formato dos payloads e transportes
(Webhook/RabbitMQ/NATS/WebSocket): [webhooks-events.md](reference/webhooks-events.md).

> ⚠️ **Envelope real do webhook** (do código, NÃO o da doc): `{ event, data, instanceToken, instanceId,
> instanceName }`, e dentro de `data` as chaves são **PascalCase do whatsmeow** (`Info`, `Message`, `Sender`),
> não `key`/`message`. Sem HMAC/assinatura; faça idempotência por `data.Info.ID`. Detalhes e payload por
> evento: [webhooks-events.md](reference/webhooks-events.md).

## Receita mínima — do zero ao "olá mundo"

```bash
# 1. Criar instância (Admin). VOCÊ escolhe o token → ele vira a apikey desta instância.
#    CreateStruct = { instanceId?, name*, token*, proxy?, advancedSettings? }. NÃO conecta; NÃO tem webhook/eventos.
curl -X POST {baseUrl}/instance/create -H "apikey: GLOBAL_API_KEY" -H "Content-Type: application/json" \
  -d '{ "name": "minha-inst", "token": "MEU_TOKEN_SECRETO" }'

# 2. Conectar a instância (Auth = token). É AQUI que se define webhook + eventos + transportes.
#    ConnectStruct = { webhookUrl?, subscribe?[], immediate?, phone?, rabbitmqEnable?, websocketEnable?, natsEnable? }
#    subscribe: vazio → ["MESSAGE"]; ["ALL"] → todos os 14 tipos. Retorna { jid, webhookUrl, eventString }.
curl -X POST {baseUrl}/instance/connect -H "apikey: MEU_TOKEN_SECRETO" -H "Content-Type: application/json" \
  -d '{ "webhookUrl": "https://meu.app/webhook", "subscribe": ["ALL"] }'

# 3a. Pegar o QR (base64 do PNG) — ou escute o evento QRCODE no webhook
curl {baseUrl}/instance/qr -H "apikey: MEU_TOKEN_SECRETO"
# 3b. OU pareamento por código (em vez de QR):
curl -X POST {baseUrl}/instance/pair -H "apikey: MEU_TOKEN_SECRETO" -H "Content-Type: application/json" \
  -d '{ "phone": "5511999999999" }'   # campo é "phone" (PairStruct), NÃO "number". Rode connect ANTES.
# Resposta: { "data": { "PairingCode": "ABCD1234" } }  (P maiúsculo). Vazio = falha → retry.

# 4. Conferir estado → data = { Connected, LoggedIn, Name } (PascalCase)
curl {baseUrl}/instance/status -H "apikey: MEU_TOKEN_SECRETO"

# 5. Enviar texto
curl -X POST {baseUrl}/send/text -H "apikey: MEU_TOKEN_SECRETO" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "text": "olá mundo" }'
```

## Novidades 0.7.3 (2026-11-12) — o que muda para quem integra

- **Fix `Client outdated (405)`** (ver Saúde acima): obrigatório atualizar; sem mudança de config.
- **Fim do vazamento de conexões Postgres:** até 0.7.2 cada connect/reconnect abria um pool novo no
  `POSTGRES_AUTH_DB` e nunca fechava (instância que cai e volta muito esgotava o banco). 0.7.3 usa um único
  auth container (pool 25 abertas / 5 ociosas). Um `CONNECTION LIMIT` posto no role do banco pode ficar.
- **Upgrade do auth store com prazo de 60s** (não trava mais todo `StartClient` atrás de um banco que aceita TCP e não responde).
- **⚠️ BREAKING — blocklist:** `data` de `POST /user/block`, `POST /user/unblock` e `GET /user/blocklist` agora é
  `{ AddressingMode, DHash, Items: [ { LID, PN, Active } ] }` — **`JIDs` não existe mais**. Bloquear número sem LID no
  WhatsApp agora **retorna erro**. Detalhe em [user-profile.md](reference/user-profile.md).
- Migração do store whatsmeow para schema v16 (2 colunas novas) no boot — compatível para voltar à 0.7.2.
- Build do fonte exige **Go 1.26** (Docker usa `golang:1.26.10-alpine`).

## Padrão multi-cliente (uma instância por cliente)

Receita comum para SaaS que dá um WhatsApp para cada cliente:
1. `POST /instance/create` (GLOBAL_API_KEY) com `advancedSettings: { ignoreGroups: true, ignoreStatus: true, alwaysOnline: false, rejectCall: false }` quando o bot só atende conversas individuais.
2. `POST /instance/connect` (token da instância) com o `webhookUrl` **daquele cliente** + `subscribe: ["MESSAGE","CONNECTION","QRCODE"]` — o webhook é **por instância**, definido no connect (não precisa de webhook global).
3. QR via `GET /instance/qr` (PNG base64 **cru**; no webhook QRCODE vem como **data URI**) ou `POST /instance/pair` com `{ phone }`.
4. Estado: `GET /instance/status` → `data.Connected` / `data.LoggedIn`. Envio: `/send/text`, `/send/media` (`type: "image"`, `url`, `caption`). Mídia recebida: `POST /message/downloadmedia` → `data.base64`.
5. Cancelamento: `DELETE /instance/logout` (apaga a sessão).

- Separe a Evolution do seu próprio número (prospecção/vendas) da Evolution dos clientes: uma queda ou ban não derruba a outra.
- Guarde `GLOBAL_API_KEY` e tokens em variáveis de ambiente, nunca no código nem em skills.
- Antes de atualizar a imagem: backup do banco, anote a tag atual para rollback, use tag fixa.

## Convenções desta skill

- `{baseUrl}` = URL do servidor Evolution Go (default `http://localhost:8080`); `apikey` = GLOBAL_API_KEY (admin) **ou** token da instância.
- Request/response em **camelCase**. Envelope de sucesso `{ "message": "success", "data": … }`; erro `{ "error": "…" }`.
- Campos comuns de envio (`/send/*`): `id`, `delay` (ms de "digitando"), `mentionedJid[]`, `mentionAll`, `formatJid`, `quoted{ messageId, participant }`.
- **Rotas marcadas `// TODO: not working` no fonte** (todas as de `/chat/*` exceto `history-sync`, e `GET /group/myall`) estão documentadas mas **podem não funcionar** — os arquivos de reference avisam em negrito.
- Quando precisar do detalhe de um grupo de rotas, **leia o arquivo de reference correspondente** antes de montar o payload — os campos exatos (json tags), regras (ex.: botão PIX tem que vir sozinho) e pegadinhas estão lá.
