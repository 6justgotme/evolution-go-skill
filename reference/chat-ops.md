# Operações de mensagem e chat (`/message`, `/chat`, `/call`)

Operações **sobre** mensagens/conversas já existentes (não é envio de mensagem nova — isso está em [messages.md](messages.md)): reagir, presença de digitação, marcar lido, baixar mídia, status de entrega, editar, deletar, e as ops de chat (pin/mute/archive) + history-sync + rejeitar chamada.

Fonte da verdade: `pkg/message/{handler,service,model}`, `pkg/chat/{handler,service}`, `pkg/call/{handler,service}` e `pkg/routes/routes.go`. Onde a wiki (`docs/wiki/guias-api/*`) divergir do código, **vale o código** — está anotado abaixo.

## Auth e base — LEIA ANTES

Todas as rotas deste arquivo são **Auth** (nível instância), **não AuthAdmin**. Ou seja: o header `apikey: <TOKEN>` deve ser o **token da própria instância** (o `token` escolhido no `POST /instance/create`). Por isso **nenhuma** rota aqui tem `:instanceId` na URL — a instância sai do token.

```
apikey: <TOKEN_DA_INSTANCIA>
Content-Type: application/json
```

Falha de auth → **401** `{"error":"not authorized"}` (string, não array).
Sucesso típico → **200** `{"message":"success","data":{...}}`.
Erro de validação/handler → **400/500** `{"error":"<mensagem>"}` (string única).

> ⚠️ **Todas as rotas retornam HTTP 200 no sucesso** (inclusive as de envio, como `react`/`edit`/`delete`) — **não** 201. Isso difere da evolution-api Node, onde envio é 201.

`{baseUrl}` default = `http://localhost:8080`. (Os exemplos da wiki usam `http://localhost:4000`; use a porta do seu deploy.)

## Middleware de JID por rota (do `routes.go`)

| Rota | Auth | Middleware JID | Campo(s) normalizado(s) |
|------|------|----------------|--------------------------|
| `POST /message/react` | Auth | `ValidateJIDFields("number")` | `number` |
| `POST /message/presence` | Auth | `ValidateNumberField` | `number` |
| `POST /message/markread` | Auth | `ValidateNumberField` | `number` |
| `POST /message/downloadmedia` | Auth | **nenhum** | — |
| `POST /message/status` | Auth | **nenhum** | — |
| `POST /message/delete` | Auth | `ValidateNumberField` | `number` |
| `POST /message/edit` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/pin` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/unpin` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/archive` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/unarchive` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/mute` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/unmute` | Auth | `ValidateNumberField` | `number` |
| `POST /chat/history-sync` | Auth | **nenhum** | — |
| `POST /call/reject` | Auth | `ValidateNumberField` | `number` |

> 🐛 **Pegadinha do JID nas rotas de `/chat` (e em `delete`/`edit`):** o `routes.go` aplica `ValidateNumberField()`, mas os handlers/services de chat **leem `data.Chat`** (`BodyStruct{ Chat string json:"chat" }`) — **não** `number`. O `ParseJID` interno é feito sobre `chat`. **Importante:** `ValidateNumberField` só age **se a chave `number` existir no body** (`if value, exists := requestData["number"]; exists`). Como essas rotas mandam só `chat` (sem `number`), o middleware é **no-op** e chama `c.Next()` — ele **NÃO** exige `number` nem reclama de `number is required`. Ou seja: enviar só `chat` funciona (do ponto de vista do middleware). Confirmado no `pkg/middleware/jid_validation_middleware.go`. De qualquer forma essas 6 rotas de `/chat` estão marcadas quebradas (ver aviso abaixo).

---

# `/message` — operações sobre mensagens

## `POST /message/react` — reagir com emoji

Auth · `ValidateJIDFields("number")`. Struct `ReactStruct`:

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `number` | string | ✅ | — | JID do chat onde está a mensagem (`5511...`, `...@s.whatsapp.net`, `...@g.us`) |
| `reaction` | string | ✅ | — | emoji unicode da reação (ex.: `🚀`). Ver remoção abaixo |
| `id` | string | ✅ | — | ID da mensagem a reagir (`key.id`) |
| `fromMe` | bool | ❌ | `false` | se a mensagem alvo foi enviada por você |
| `participant` | string | ❌ | — | em grupos: JID do autor da mensagem alvo (vira `Key.Participant`) |

Validação no handler: `number` vazio → 400 `{"error":"phone number is required"}`; `reaction` vazio → 400 `{"error":"message reaction is required"}`. `id` vazio é checado no service → 500 `{"error":"missing id in payload"}`.

**Remover reação:** mande `reaction: "remove"` — o service converte `"remove"` para string vazia internamente (`waE2E.ReactionMessage.Text = ""`), que é o "des-reagir" do WhatsApp. (Diferente da evolution-api Node, onde se manda `""` direto; aqui `""` é bloqueado pela validação "reaction is required", então **use o literal `"remove"`**.)

```bash
curl -X POST {baseUrl}/message/react -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "id": "BAE58DA6CBC941BC",
  "reaction": "🚀",
  "fromMe": false
}'
```
Reagir a msg de um membro em grupo:
```bash
curl -X POST {baseUrl}/message/react -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "120363XXXXXXXXXX@g.us",
  "id": "BAE58DA6CBC941BC",
  "participant": "5531988887777@s.whatsapp.net",
  "reaction": "👍"
}'
```
Resposta (200) — `data` é o `MessageSendStruct` (info da mensagem de reação enviada):
```json
{ "message": "success", "data": { "Info": { "ID": "BAE58DA6CBC941BC", "Type": "ReactionMessage", "..." : "..." }, "Message": { "..." : "..." } } }
```

## `POST /message/presence` — presença (digitando/gravando)

Auth · `ValidateNumberField`. Struct `ChatPresenceStruct`. Handler chama `ChatPresence`, mas é a presença de chat (composing/recording/paused), **não** presença de mensagem.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `number` | string | ✅ | — | JID do chat |
| `state` | string | ✅ | — | estado de presença. **Apenas dois valores válidos no whatsmeow:** `composing` (digitando) e `paused` (parou). Ver aviso sobre `recording` abaixo |
| `isAudio` | bool | ❌ | `false` | quando `true`, o `media` vira `"audio"` (mostra "gravando áudio"). **Só tem efeito com `state:"composing"`** — ver aviso |

Validação: `number` vazio → 400 `{"error":"phone number is required"}`; `state` vazio → 400 `{"error":"state is required"}`.

> ⚠️ **`state` NÃO tem um valor `recording`.** O service faz `types.ChatPresence(data.State)` (cast cru) e passa a `client.SendChatPresence`, que usa o `state` **literalmente como a tag XML** (`content[0].Tag = string(state)`). O tipo `types.ChatPresence` do whatsmeow define **somente** `ChatPresenceComposing = "composing"` e `ChatPresencePaused = "paused"` (em `types/presence.go`) — **não existe `recording`**. Qualquer outro valor (inclusive `recording`) é enviado como uma tag desconhecida e o WhatsApp o ignora.
> **Como mostrar "gravando áudio":** use `state:"composing"` **com** `isAudio:true`. No whatsmeow o atributo `media:"audio"` só é anexado quando `state == ChatPresenceComposing` (`presence.go`: `if state == types.ChatPresenceComposing && len(media) > 0`). Logo, mandar `state:"recording"` + `isAudio:true` **não** funciona — nem gera "gravando", nem aplica o `media:"audio"`.

```bash
curl -X POST {baseUrl}/message/presence -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "state": "composing"
}'
```
"Gravando áudio" (use `state:"composing"` + `isAudio:true`, **não** `recording`):
```bash
curl -X POST {baseUrl}/message/presence -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999", "state": "composing", "isAudio": true
}'
```
Resposta (200):
```json
{ "message": "success", "data": { "timestamp": "0001-01-01 00:00:00 +0000 UTC" } }
```
> ⚠️ O `timestamp` retornado é o zero-value de `time.Time` (nunca preenchido no service). Ignore-o.

## `POST /message/markread` — marcar como lido

Auth · `ValidateNumberField`. Struct `MarkReadStruct`.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `number` | string | ✅ | — | JID do chat |
| `id` | string[] | ✅ | — | **array** de IDs de mensagem a marcar como lidas (mín. 1) |

Validação: `number` vazio → 400 `{"error":"phone number is required"}`; `id` com 0 elementos → 400 `{"error":"id is required"}`. Erro do whatsmeow → 500 `{"error":"error marking message as read"}`.

> 🐛 `id` é **array de strings** (`[]string`), não string. Mandar `"id":"ABC"` (string) falha o bind. Use `"id":["ABC"]`.
> Internamente chama `client.MarkRead(ctx, data.Id, time.Now(), jid, jid)` — passa o **mesmo** JID (o de `number`) como `chat` **e** `sender`. Em 1:1 isso é correto e o whatsmeow **não** anexa `participant` (só o faz para servidor de grupo). Em **grupo** (`...@g.us`) fica errado: o whatsmeow anexa `participant = sender.ToNonAD()` (`receipt.go`, `MarkRead`), que aqui é o **próprio JID do grupo** em vez do participante que enviou a mensagem — ou seja, o recibo de leitura não é creditado ao autor certo. Para marcar leitura de msg de grupo corretamente seria preciso passar o JID do participante como `sender`, o que esta rota **não** expõe (só há um campo `number`).

```bash
curl -X POST {baseUrl}/message/markread -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "id": ["BAE58DA6CBC941BC", "BAE594145F4C59B4"]
}'
```
Resposta (200): `{ "message": "success", "data": { "timestamp": "0001-01-01 00:00:00 +0000 UTC" } }` (timestamp zero-value, ignore).

## `POST /message/downloadmedia` — baixar mídia → base64

Auth · **sem middleware de JID**. Struct `DownloadMediaStruct`.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `message` | object (`waE2E.Message`) | ✅ | — | o **objeto `message` cru** da mensagem recebida (o mesmo protobuf que chega no webhook/evento MESSAGE) |

> 🐛 O body **não** tem `number` nem `id`. Você manda o **objeto `message` inteiro** (protobuf `waE2E.Message`) da mensagem cuja mídia quer baixar. O service inspeciona o `message` procurando `ImageMessage` / `AudioMessage` / `DocumentMessage` / `VideoMessage` / `StickerMessage` (nessa ordem) e baixa a primeira que encontrar. Se **nenhum** desses estiver presente → 500 `{"error":"invalid media type"}`.

Tipos suportados: **image, audio, document, video, sticker**. (Não há suporte a outros tipos como PTV/figurinha animada explícito — cai no genérico se o protobuf tiver `StickerMessage`/`VideoMessage`.)

> ⚠️ **Nome da rota real é `/message/downloadmedia`** (do `routes.go`). O doc-comment Swagger do handler diz `@Router /message/downloadimage` e `DownloadImage` — isso é **stale/errado**; use `downloadmedia`.

```bash
curl -X POST {baseUrl}/message/downloadmedia -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "message": {
    "imageMessage": {
      "url": "https://mmg.whatsapp.net/...",
      "mimetype": "image/jpeg",
      "mediaKey": "...",
      "fileSha256": "...",
      "fileEncSha256": "...",
      "directPath": "/v/t62.../...",
      "fileLength": "12345"
    }
  }
}'
```
Resposta (200) — `base64` é um **data URL** (`data:<mimetype>;base64,<...>`), não base64 puro:
```json
{ "message": "success", "data": { "base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg...", "timestamp": "0001-01-01 00:00:00 +0000 UTC" } }
```
> Passe o bloco `imageMessage`/`audioMessage`/etc. **completo** com `mediaKey`, `directPath`, `fileEncSha256` etc. — são necessários para o whatsmeow descriptografar. Um `message` incompleto falha o download → 500 `Failed to download <tipo> ...`.

## `POST /message/status` — status de entrega/leitura de uma msg

Auth · **sem middleware de JID**. Struct `MessageStatusStruct`.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `id` | string | ✅ | — | `MessageID` da mensagem (o ID do WhatsApp, não o uuid interno) |

Validação: `id` vazio → 400 `{"error":"id is required"}`.

> Consulta o **banco local** (`message_repository.GetMessageByID`), não pergunta ao WhatsApp em tempo real. Os registros só existem se `DatabaseSaveMessages` estiver ligado — a instância persiste a linha quando **recebe recibos** (evento `*events.Receipt`) das mensagens que ela mesma enviou. Se a mensagem **não** foi encontrada, `GetMessageByID` retorna `nil, nil` (**sem erro**), então o handler responde **200** com `data.result = null` (não 500). Só há 500 se ocorrer um erro real de banco.

Retorna o registro `Message` (model, tabela local `messages`):

| campo | json | descrição |
|-------|------|-----------|
| Id | `id` | uuid interno (PK, gerado no `BeforeCreate`) |
| MessageID | `message_id` | ID do WhatsApp (coluna `unique`) |
| Timestamp | `timestamp` | string no formato `2006-01-02 15:04:05` (do `evt.Timestamp` do recibo) |
| Status | `status` | **valor exato**: apenas `"Delivered"` ou `"Read"` (strings hard-coded no handler de recibos em `whatsmeow.go`: `message.Status = "Delivered"` / `"Read"`). **Não** é `DELIVERY_ACK`/`READ` crus do whatsmeow. `ReadSelf` **não** é persistido (só vai pro webhook) |
| Source | `source` | `evt.Chat.ToNonAD().User` — a **parte "user" (só dígitos)** do JID do chat, sem `@server` (ex.: `5511999999999`) |

```bash
curl -X POST {baseUrl}/message/status -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "id": "BAE58DA6CBC941BC"
}'
```
Resposta (200):
```json
{ "message": "success", "data": { "result": { "id": "a1b2...", "message_id": "BAE58DA6CBC941BC", "timestamp": "2026-07-01 10:00:00", "status": "Read", "source": "5511999999999" }, "timestamp": "0001-01-01 00:00:00 +0000 UTC" } }
```

## `POST /message/delete` — deletar para todos (revoke)

Auth · `ValidateNumberField`. Struct `MessageStruct`. É **delete for everyone** (revoke), não "apagar para mim".

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `chat` | string | ✅ | — | JID do chat onde está a mensagem |
| `messageId` | string | ✅ | — | ID da mensagem a revogar |

Validação: `chat` vazio → 400 `{"error":"chat is required"}`; `messageId` vazio → 400 `{"error":"messageId is required"}`.

> 🐛 **Campos são `chat` + `messageId`, NÃO `number` + `id`.** O middleware `ValidateNumberField` só valida a chave `number` **se ela existir** no body; como aqui você manda só `chat`/`messageId` (sem `number`), o middleware é no-op — **não** precisa enviar `number` extra. (Confirmado no `jid_validation_middleware.go`.)
> Internamente: `client.SendMessage(chat, client.BuildRevoke(chat, types.EmptyJID, messageId))`. Passar `EmptyJID` como `sender` é, por design do whatsmeow, **"revogar suas próprias mensagens"**: o `BuildRevoke`→`BuildMessageKey` monta a key com `FromMe=true` e **não** define `Participant` quando o sender é vazio. Portanto esta rota **só revoga mensagens SUAS** — em grupo ela **não** consegue apagar mensagem de outra pessoa (isso exigiria passar o JID do autor como `sender`, algo que a rota não expõe). Revogar msg alheia em grupo (mesmo sendo admin) não é possível por aqui.

```bash
curl -X POST {baseUrl}/message/delete -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "chat": "5511999999999@s.whatsapp.net",
  "messageId": "BAE58DA6CBC941BC"
}'
```
Resposta (200):
```json
{ "message": "success", "data": { "messageId": "3EB0...", "timestamp": "0001-01-01 00:00:00 +0000 UTC" } }
```

## `POST /message/edit` — editar mensagem de texto

Auth · `ValidateNumberField`. Struct `EditMessageStruct`.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `chat` | string | ✅ | — | JID do chat onde está a mensagem |
| `message` | string | ✅ | — | novo texto |
| `messageId` | string | ✅ | — | ID da mensagem a editar |

Validação: `chat` vazio → 400 `{"error":"chat is required"}`; `message` vazio → 400 `{"error":"message is required"}`; `messageId` vazio → 400 `{"error":"messageId is required"}`.

> ⚠️ **AVISO — só edita TEXTO.** A rota está marcada `// TODO: edit MediaMessage too` no `routes.go`. O service **sempre** monta `client.BuildEdit(chat, messageId, &waE2E.Message{ ExtendedTextMessage: { Text: &data.Message } })` — ou seja, o conteúdo editado é **fixo** como um `ExtendedTextMessage` de texto puro. Não há caminho no código para editar `caption` de mídia nem para preservar o tipo original: se você "editar" uma mídia por aqui, o `BuildEdit` envia uma edição que **substitui** o conteúdo por texto (não corrompe o servidor — é um edit válido do whatsmeow — mas o resultado não é o que se espera de uma legenda). Além disso, o whatsmeow só aceita edições dentro da janela `EditWindow = 20 minutos` após o envio original; passado esse tempo o edit é recusado.
> 🐛 De novo: campos `chat`/`message`/`messageId`, não `number`/`text`/`id`. O `ValidateNumberField` só valida `number` se a chave existir — como não existe aqui, é no-op; não precisa enviar `number` extra.

```bash
curl -X POST {baseUrl}/message/edit -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "chat": "5511999999999@s.whatsapp.net",
  "messageId": "BAE58DA6CBC941BC",
  "message": "texto corrigido"
}'
```
Resposta (200) — aqui o `timestamp` **é real** (vem do `resp.Timestamp`, diferente das outras rotas):
```json
{ "message": "success", "data": { "messageId": "3EB0...", "timestamp": "2026-07-01 10:30:00 +0000 UTC" } }
```

---

# `/chat` — operações de conversa

> 🛑 **AVISO GRANDE — pin/unpin/archive/unarchive/mute/unmute ESTÃO QUEBRADAS.**
> As **seis** rotas abaixo estão explicitamente marcadas **`// TODO: not working`** no `pkg/routes/routes.go`. Estão documentadas aqui por completude, mas **não confie que funcionem**. A wiki (`api-chats.md`) as apresenta como funcionais e **omite** esse aviso — **o código vence**: trate-as como não confiáveis/quebradas. `/chat/history-sync` **não** tem esse marcador (é a única do grupo `/chat` sem `// TODO: not working`).

Todas as 6 usam Auth · `ValidateNumberField` · struct `BodyStruct`:

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `chat` | string | ✅ | — | JID do chat (individual `...@s.whatsapp.net` ou grupo `...@g.us`) |

Validação comum: `chat` vazio → 400 `{"error":"chat is required"}`; JID inválido → 500 `{"error":"invalid phone number"}`. Erro do whatsmeow → 500 com a msg do erro.

Todas retornam (200): `{ "message": "success", "data": { "timestamp": "0001-01-01 00:00:00 +0000 UTC" } }` (timestamp zero-value).

Mecânica interna (via `client.SendAppState`, sincronização de app state — daí a fragilidade):

| Rota | ⚠️ | AppState builder | Efeito |
|------|-----|------------------|--------|
| `POST /chat/pin` | **not working** | `appstate.BuildPin(jid, true)` | fixa no topo |
| `POST /chat/unpin` | **not working** | `appstate.BuildPin(jid, false)` | desafixa |
| `POST /chat/archive` | **not working** | `appstate.BuildArchive(jid, true, ...)` | arquiva |
| `POST /chat/unarchive` | **not working** | `appstate.BuildArchive(jid, false, ...)` | desarquiva |
| `POST /chat/mute` | **not working** | `appstate.BuildMute(jid, true, 1h)` | silencia — **fixo em 1 hora** (hard-coded `1*time.Hour`) |
| `POST /chat/unmute` | **not working** | `appstate.BuildMute(jid, false, 0)` | dessilencia |

> 🐛 **Duas pegadinhas mesmo se um dia funcionarem:** (1) o body é `chat` (não `number`); o middleware `ValidateNumberField` é no-op porque a chave `number` não existe — mande só `chat` (ver aviso de JID no topo); (2) o `mute` é **sempre 1 hora**, sem campo para configurar duração.

```bash
# ⚠️ marcado not-working no fonte — documentado, mas não confie
curl -X POST {baseUrl}/chat/pin -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "chat": "5511999999999@s.whatsapp.net"
}'
```

## `POST /chat/history-sync` — sincronizar histórico

Auth · **sem middleware de JID** (esta **não** está marcada como quebrada). Struct `HistorySyncRequestStruct`. Solicita ao WhatsApp o envio de mensagens **antigas** (multi-device history sync), a partir de uma mensagem de referência.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `messageInfo` | object (`types.MessageInfo`) | ✅ | — | mensagem de referência (ponto de partida da sync) |
| `count` | int | ✅ | — | quantas mensagens sincronizar (a partir da referência, para trás) |

Campos de `messageInfo` efetivamente usados pelo service (os demais são ignorados):

| json | tipo | obrigatório | descrição |
|------|------|-------------|-----------|
| `Chat` | string (JID) | ✅ | JID do chat de referência |
| `IsFromMe` | bool | ✅ | se a msg de referência é sua |
| `IsGroup` | bool | ✅ | se é grupo |
| `ID` | string | ✅ | ID da msg de referência |
| `Timestamp` | string (RFC3339) | ✅ | timestamp da msg de referência |

> 🐛 **`messageInfo` usa chaves com Inicial Maiúscula** (`Chat`, `IsFromMe`, `IsGroup`, `ID`, `Timestamp`) — são os campos exportados da struct `types.MessageInfo` do whatsmeow, sem json tags custom, então o bind espera PascalCase. Não é `chat`/`id` minúsculo como no resto da API.
> Internamente monta `client.BuildHistorySyncRequest(&info, count)` e envia com `SendRequestExtra{Peer: true}` (mensagem peer). O histórico chega **depois**, de forma assíncrona, via evento **HISTORY_SYNC** no webhook — a resposta HTTP só confirma que o pedido foi enviado.

```bash
curl -X POST {baseUrl}/chat/history-sync -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "messageInfo": {
    "Chat": "5511999999999@s.whatsapp.net",
    "IsFromMe": false,
    "IsGroup": false,
    "ID": "3EB0C5A277F7F9B6C599",
    "Timestamp": "2026-07-01T10:00:00Z"
  },
  "count": 50
}'
```
Resposta (200) — `data` é o `whatsmeow.SendResponse` do pedido peer:
```json
{ "message": "success", "data": { "Timestamp": "2026-07-01T10:30:00Z", "ID": "abc123", "ServerID": 12345, "Sender": {"...":"..."} } }
```
> A doc da wiki recomenda no máx ~100 msgs por vez e aguardar a resposta antes de repetir.

---

# `/call` — chamadas

## `POST /call/reject` — rejeitar chamada recebida

Auth · `ValidateNumberField`. Struct `RejectCallStruct`. Só é possível **rejeitar** chamadas via API — o WhatsApp multi-device **não** permite aceitar.

| json | tipo | obrigatório | default | descrição |
|------|------|-------------|---------|-----------|
| `callId` | string | ✅ | — | ID da chamada (vem no evento CALL do webhook, campo `id`) |
| `callCreator` | string (JID) | ✅ | — | JID de quem ligou (vem no evento CALL, campo `from`) |

> Não há validação explícita no handler além do bind — corpo inválido → 400 `{"error":"..."}`; erro ao rejeitar → 500 `{"error":"error reject call"}` (ou msg do whatsmeow). `callCreator` é tipado como `types.JID` na struct Go; envie o JID em string (`...@s.whatsapp.net`) que o bind converte.
> Fluxo: você **recebe** o evento CALL no webhook → captura `id`+`from` → chama `/call/reject` com `callId`+`callCreator`. Rejeite rápido (< ~2s) senão a chamada cai antes.

```bash
curl -X POST {baseUrl}/call/reject -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "callId": "ABC123XYZ",
  "callCreator": "5511999999999@s.whatsapp.net"
}'
```
Resposta (200) — **formato próprio, sem `data`**:
```json
{ "message": "success" }
```

---

## Pegadinhas (resumo)

- **Sucesso é sempre HTTP 200** (nunca 201), mesmo em react/edit/delete. 401 = string `{"error":"not authorized"}`, não array.
- **`apikey` = token da instância** (Auth). Nenhuma rota aqui tem `:instanceId` na URL.
- **`/chat` pin/unpin/archive/unarchive/mute/unmute → `// TODO: not working`** no fonte. Documentadas, mas quebradas. A wiki mente sobre isso; o código vence.
- **`/message/edit` só edita texto** (`// TODO: edit MediaMessage too`). Não edita legenda de mídia.
- **Campos "invertidos":** `delete` e `edit` usam **`chat`+`messageId`** (não `number`+`id`); `history-sync` usa **`messageInfo` PascalCase**; `react`/`markread` usam `number`+`id`. `markread.id` é **array**. `call/reject` usa `callId`+`callCreator`.
- **`ValidateNumberField` é no-op quando não há `number` no body:** o middleware só valida/normaliza a chave `number` **se ela existir** (`if _, exists := requestData["number"]`). Por isso as rotas de `chat`/`delete`/`edit` (que mandam só `chat`) passam sem erro — **não** exigem um `number` extra e **não** disparam `number is required`.
- **`downloadmedia`** recebe o **objeto `message` cru** (protobuf `waE2E.Message`) completo, não `number`/`id`; devolve **data URL** (`data:...;base64,...`), não base64 puro.
- **`message/status`** lê do **banco local**, não consulta o WhatsApp ao vivo.
- **`chat/mute`** é sempre **1 hora** (hard-coded), sem campo de duração.
- **Nome real das rotas** (routes.go) vence o Swagger: `downloadmedia` (não `downloadimage`), `history-sync` (não `history-sync-request`).
- **Timestamps zero-value:** react/presence/markread/download/status/delete e todas as de `/chat` retornam `timestamp` = `0001-01-01 00:00:00 +0000 UTC` (nunca preenchido). Só `edit` e `history-sync` trazem timestamp real.
- **Remover reação:** mande `reaction: "remove"` (o service converte para `""`); mandar `""` direto é barrado pela validação.

## Cross-refs

- Enviar mensagens novas (sendText/sendMedia/sendReaction etc.): [messages.md](messages.md).
- Auth, envelope, JID, eventos (MESSAGE, CALL, HISTORY_SYNC): [SKILL.md](../SKILL.md).
- Configurar webhook para receber eventos CALL/HISTORY_SYNC: [webhooks-events.md](webhooks-events.md).
