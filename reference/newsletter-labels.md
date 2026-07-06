# Newsletters/Canais e Etiquetas (`/newsletter`, `/label`, `/unlabel`)

Dois recursos independentes cobertos aqui:

- **Newsletters (Canais WhatsApp)** — `/newsletter/*`: criar canal, listar inscritos, info, link de convite, inscrever, histórico de mensagens.
- **Labels/Etiquetas (WhatsApp Business)** — `/label/*` e `/unlabel/*`: aplicar/remover etiqueta em chat ou mensagem, criar/editar etiqueta, listar.

**Auth:** todas as rotas aqui são **Auth** (por instância) — envie `apikey: <TOKEN-DA-INSTANCIA>`. NÃO usam `AuthAdmin`. Nenhuma leva `:instanceId` na URL: a instância sai do token. Falha de auth => **401** `{"error":"not authorized"}`.

**Envelope:** sucesso normalmente **200** `{"message":"success","data": {...}}`. **Exceção:** `GET /label/list` devolve o **array cru** (sem `message`/`data`) — ver abaixo. Erro de validação => **400** `{"error":"<msg>"}` (string). Erro de sessão/whatsmeow => **500** `{"error":"<msg>"}`. Fonte: `pkg/newsletter/handler`, `pkg/label/handler`.

> **Pré-condição de sessão (todas as rotas):** o service chama `ensureClientConnected`. Se não há cliente, ele tenta `StartInstance` e **dorme 2 s**; se ainda assim não conectar => **500** `{"error":"no active session found"}` ou `{"error":"client disconnected"}`. Ou seja: a instância precisa estar **conectada (open)**, senão toda rota deste arquivo falha com 500.

---

## Mapa de rotas

| Método | Rota | Auth | Middleware JID | Handler |
|--------|------|------|----------------|---------|
| POST | `/newsletter/create` | Auth | — | CreateNewsletter |
| GET | `/newsletter/list` | Auth | — | ListNewsletter |
| POST | `/newsletter/info` | Auth | `ValidateJIDFields("newsletterId")` ⚠️ | GetNewsletter |
| POST | `/newsletter/link` | Auth | `ValidateJIDFields("newsletterId")` ⚠️ | GetNewsletterInvite |
| POST | `/newsletter/subscribe` | Auth | `ValidateJIDFields("newsletterId")` ⚠️ | SubscribeNewsletter |
| POST | `/newsletter/messages` | Auth | `ValidateJIDFields("newsletterId")` ⚠️ | GetNewsletterMessages |
| POST | `/label/chat` | Auth | `ValidateNumberField` ⚠️ | ChatLabel |
| POST | `/label/message` | Auth | — | MessageLabel |
| POST | `/label/edit` | Auth | — | EditLabel |
| GET | `/label/list` | Auth | — | GetLabels |
| POST | `/unlabel/chat` | Auth | `ValidateNumberField` ⚠️ | ChatUnlabel |
| POST | `/unlabel/message` | Auth | — | MessageUnlabel |

Fonte: `pkg/routes/routes.go` (grupos `/newsletter`, `/label`, `/unlabel`).

> ⚠️ **Middleware de JID é NO-OP nestas rotas.** Os middlewares atuam sobre um campo com nome **exato**: `ValidateJIDFields("newsletterId")` só valida um campo chamado `newsletterId`; `ValidateNumberField` só valida um campo chamado `number`. Mas os handlers leem **`jid`** (ver structs abaixo) — os campos `newsletterId`/`number` **não existem** no body. Como o middleware só age `if fieldName exists`, ele passa direto sem validar nem normalizar nada. **Consequência prática:** o `jid` que você manda NÃO é normalizado pela API — mande já no formato correto (`...@newsletter` para canal, `...@s.whatsapp.net`/`...@g.us` para chat). A única validação real é a checagem de vazio feita no handler (`jid is required`). Fonte: `pkg/middleware/jid_validation_middleware.go` cruzado com as structs dos services.

---

# Newsletters (Canais)

Canais WhatsApp = transmissão **unidirecional** (admins postam, seguidores leem/reagem). Toda operação vai pra lib **whatsmeow** (`client.CreateNewsletter`, `GetSubscribedNewsletters`, `GetNewsletterInfo`, etc.). O objeto de retorno é o `types.NewsletterMetadata` da whatsmeow.

> **⚠️ Shape real do `NewsletterMetadata` (CONFIRMADO em `whatsmeow/types/newsletter.go`).** A struct tem json tags **explícitos em snake_case minúsculo** — NÃO é PascalCase de struct Go. Os campos de topo são apenas quatro:
> - `id` (JID `...@newsletter`)
> - `state` — objeto `{"type": "active"}` (valores minúsculos: `active`/`suspended`/`geosuspended`)
> - `thread_metadata` — objeto que carrega o grosso dos dados: `name` e `description` são **objetos** `{"text","id","update_time"}` (tipo `NewsletterText`), `subscribers_count` (**string**, ex.: `"1523"`), `verification` (`verified`/`unverified`), `creation_time`, `invite` (código do convite), `picture`, `preview`, `settings.reaction_codes.value`.
> - `viewer_metadata` — objeto `{"mute": "on|off", "role": "subscriber|guest|admin|owner"}` (pode vir `null`).
>
> Ou seja: **não existe** `Name`, `SubscriberCount`, `State` (string), `VerificationState` nem `Role` no topo. `Name`/`Description`/`SubscriberCount`/`VerificationState` ficam em `thread_metadata`; `Role` fica em `viewer_metadata.role`. Todos os enums vêm **minúsculos** (`active`, `verified`, `subscriber`).

Para **enviar** mensagens num canal, você NÃO usa `/newsletter/*`: use as rotas normais de envio (`/send/text`, `/send/media`, ...) passando o JID `...@newsletter` no campo de destino.

## POST /newsletter/create — criar canal

**Auth.** Sem middleware de JID. Body (`CreateNewsletterStruct`):

| json | Tipo | Obrig.? | Default | Descrição |
|------|------|---------|---------|-----------|
| `name` | string | **sim** | — | Nome do canal. Vazio => 400 `{"error":"name is required"}` |
| `description` | string | não | `""` | Descrição do canal |

```bash
curl -X POST {baseUrl}/newsletter/create -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "name": "Canal de Exemplo",
  "description": "Descrição do canal"
}'
```

Resposta 200 (`NewsletterMetadata` da whatsmeow — json tags snake_case reais):
```json
{
  "message": "success",
  "data": {
    "id": "120363XXXXXXXXXX@newsletter",
    "state": { "type": "active" },
    "thread_metadata": {
      "creation_time": "1699000000",
      "invite": "ABC123XYZ",
      "name": { "text": "Canal de Exemplo", "id": "...", "update_time": "..." },
      "description": { "text": "Descrição do canal", "id": "...", "update_time": "..." },
      "subscribers_count": "0",
      "verification": "unverified",
      "settings": { "reaction_codes": { "value": "all" } }
    },
    "viewer_metadata": { "mute": "off", "role": "owner" }
  }
}
```
> `name`/`description` são **objetos** `NewsletterText` (`{text,id,update_time}`), não strings soltas. `subscribers_count` é **string**. Enums minúsculos.

## GET /newsletter/list — canais inscritos

**Auth.** Sem body. Lista os canais que a instância **segue** (`GetSubscribedNewsletters`) e, para **cada** um, chama `GetNewsletterInfo` para trazer o `SubscriberCount` cheio.

> **Custo/latência:** é 1 chamada por canal (N+1). Se um canal falhar no `GetNewsletterInfo`, o service faz fallback pro metadata básico (log `warn`) e segue — não quebra a lista.

```bash
curl {baseUrl}/newsletter/list -H "apikey: {apikey}"
```
```json
{ "message": "success", "data": [
  { "id": "120363XXXX@newsletter",
    "state": { "type": "active" },
    "thread_metadata": { "name": { "text": "Canal de Exemplo" }, "subscribers_count": "1523", "verification": "verified" },
    "viewer_metadata": { "mute": "off", "role": "subscriber" } }
]}
```
O papel do usuário na `list`/`info` vem em `viewer_metadata.role` (`subscriber`/`guest`/`admin`/`owner`), minúsculo.

## POST /newsletter/info — info de um canal

**Auth.** Middleware `ValidateJIDFields("newsletterId")` (⚠️ no-op — ver aviso). Body (`GetNewsletterStruct`):

| json | Tipo | Obrig.? | Descrição |
|------|------|---------|-----------|
| `jid` | string (JID) | **sim** | JID do canal `...@newsletter`. Vazio => 400 `{"error":"jid is required"}` |

Chama `GetNewsletterInfo`. **Atenção:** o campo é `jid`, **não** `newsletterId`.
```bash
curl -X POST {baseUrl}/newsletter/info -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "120363XXXXXXXXXX@newsletter"
}'
```
```json
{ "message": "success", "data": {
  "id": "120363XXXX@newsletter",
  "state": { "type": "active" },
  "thread_metadata": { "name": { "text": "Canal de Exemplo" }, "subscribers_count": "1523", "verification": "verified" },
  "viewer_metadata": { "mute": "off", "role": "subscriber" }
}}
```

## POST /newsletter/link — info por link de convite

**Auth.** Middleware `ValidateJIDFields("newsletterId")` (⚠️ no-op). Body (`GetNewsletterInviteStruct`):

| json | Tipo | Obrig.? | Descrição |
|------|------|---------|-----------|
| `key` | string | **sim** | Código do convite = parte após `https://whatsapp.com/channel/`. Vazio => 400 `{"error":"key is required"}` |

Chama `GetNewsletterInfoWithInvite(key)`. Devolve a mesma forma de `info`, incluindo o `ID` do canal — use esse `ID` depois no `/subscribe`.
```bash
curl -X POST {baseUrl}/newsletter/link -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "key": "ABC123XYZ"
}'
```
> Este endpoint recebe `key` (não JID). O middleware `newsletterId` aqui é duplamente inócuo — não há nem JID nem campo `newsletterId` no body.

## POST /newsletter/subscribe — seguir canal

**Auth.** Middleware `ValidateJIDFields("newsletterId")` (⚠️ no-op). Body (`GetNewsletterStruct`, mesmo de `info`):

| json | Tipo | Obrig.? | Descrição |
|------|------|---------|-----------|
| `jid` | string (JID) | **sim** | JID do canal. Vazio => 400 `{"error":"jid is required"}` |

Chama `NewsletterSubscribeLiveUpdates(jid)`. Fluxo típico: `/newsletter/link` (com `key`) → pega `ID` → `/newsletter/subscribe` (com `jid=ID`).
```bash
curl -X POST {baseUrl}/newsletter/subscribe -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "120363XXXXXXXXXX@newsletter"
}'
```
Resposta 200: `{"message":"success"}` (**sem** `data`).

> **Semântica exata (CONFIRMADA no código whatsmeow):** o service chama `NewsletterSubscribeLiveUpdates(ctx, jid)`, cujo próprio doc-comment diz: *"subscribes to receive live updates from a WhatsApp channel **temporarily** (for the duration returned)"*. Ele envia um IQ `live_updates` e **retorna um `time.Duration`** (o tempo pelo qual a assinatura vale). **Não é follow permanente** — é uma janela temporária de live updates. Pior: o service **descarta** essa duração (`_, err = client.NewsletterSubscribeLiveUpdates(...)`), então você nem sabe quanto tempo dura, e a resposta HTTP é só `{"message":"success"}`. Para *seguir* permanentemente um canal (que aparece no `/newsletter/list` via `GetSubscribedNewsletters`), este endpoint **não** é o método certo — ele só liga o stream de eventos por um período. Fonte: `whatsmeow/newsletter.go` (`NewsletterSubscribeLiveUpdates`).

## POST /newsletter/messages — histórico do canal

**Auth.** Middleware `ValidateJIDFields("newsletterId")` (⚠️ no-op). Body (`GetNewsletterMessagesStruct`):

| json | Tipo | Obrig.? | Default | Descrição |
|------|------|---------|---------|-----------|
| `jid` | string (JID) | **sim** | — | JID do canal. Vazio => 400 `{"error":"jid is required"}` |
| `count` | int | não | `0` | Quantidade de mensagens. **O default do código é 0** (não 20) — passe explicitamente. |
| `before_id` | int | não | `0` | Paginação: ID da mensagem-âncora; `0` = mais recentes |

> **snake_case aqui:** os json tags são `count` e **`before_id`** (não `beforeId`). Chama `GetNewsletterMessages(jid, {Count, Before})`.
> **`count: 0`:** como o default é zero, omitir `count` faz a whatsmeow **não enviar** o atributo `count` no IQ (`if params.Count != 0 { attrs["count"] = ... }`) — o WhatsApp então decide a quantidade (comportamento não determinístico do lado do cliente). Sempre envie um `count > 0`.
> **Teto de `count`:** **não há clamp no código.** Nem o service do evolution-go nem `whatsmeow.GetNewsletterMessages` limitam `count` — o valor vai cru no atributo `count` do IQ enviado ao servidor WhatsApp. Se existe um máximo (ex.: 100), quem o aplica é o **servidor do WhatsApp**, não este código. Fonte: `whatsmeow/newsletter.go` (`GetNewsletterMessages`/`GetNewsletterMessagesParams`).

```bash
curl -X POST {baseUrl}/newsletter/messages -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "120363XXXXXXXXXX@newsletter",
  "count": 20,
  "before_id": 0
}'
```
Aqui o retorno é `[]*types.NewsletterMessage`, e essa struct **não tem json tags** — então serializa em **PascalCase** (ao contrário do `NewsletterMetadata`). Campos reais: `MessageServerID`, `MessageID`, `Type`, `Timestamp`, `ViewsCount`, `ReactionCounts`, `Message` (o `Message` só vem no fetch, não em live updates).
```json
{ "message": "success", "data": [
  { "MessageServerID": 12345, "MessageID": "3EB0...", "Type": "text",
    "Timestamp": "2026-01-01T12:00:00Z", "ViewsCount": 1234,
    "ReactionCounts": { "👍": 45, "❤️": 89 },
    "Message": { "conversation": "Bem-vindos!" } }
]}
```
Paginação: use o `MessageServerID` da última mensagem como próximo `before_id`.

---

# Labels/Etiquetas

Recurso do **WhatsApp Business**. Diferente de newsletters, labels **não** consultam a whatsmeow para leitura: elas são gravadas localmente e sincronizadas via **app state** (protocolo Multi-Device). Todo write (`/label/chat`, `/label/message`, `/label/edit`, e os `/unlabel/*`) é enviado como `client.SendAppState(...)` — **não há resposta com o objeto**; sucesso é só `{"message":"success"}`. A leitura (`/label/list`) vem do **banco local** (GORM), populado pela sincronização de app state.

> **Assíncrono / eventual:** como é app state, aplicar/editar uma label **não** aparece instantaneamente no `/label/list`. O banco só reflete depois que o WhatsApp sincroniza de volta o estado. Não espere ler imediatamente o que acabou de escrever.

## Modelo `Label` (banco local)

Struct `pkg/label/model/label_model.go`. Estes são os json tags **REAIS** que o `/label/list` devolve:

| json | Tipo | Descrição |
|------|------|-----------|
| `id` | string (uuid) | PK interna (uuid gerado no `BeforeCreate`) |
| `instance_id` | string (uuid) | Instância dona da label |
| `label_id` | string | ID da label **no WhatsApp** (é este que vai nos requests como `labelId`) |
| `label_name` | string | Nome |
| `label_color` | string | Cor (**string** no banco) |
| `predefined_id` | string | ID de label pré-definida (WhatsApp Business) |

## POST /label/chat — aplica etiqueta a um chat

**Auth.** Middleware `ValidateNumberField` (⚠️ no-op — o handler lê `jid`, não `number`). Body (`ChatLabelStruct`):

| json | Tipo | Obrig.? | Descrição |
|------|------|---------|-----------|
| `jid` | string | **sim** | JID do chat (contato `...@s.whatsapp.net` ou grupo `...@g.us`). Vazio => 400 `{"error":"jid is required"}` |
| `labelId` | string | **sim** | `label_id` do WhatsApp. Vazio => 400 `{"error":"label id is required"}` |

Internamente: `ParseJID(jid)` (falha => 500 `{"error":"error parse community jid"}`) → `SendAppState(BuildLabelChat(jid, labelId, true))`. O `true` = "aplicar".
```bash
curl -X POST {baseUrl}/label/chat -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "5511999999999@s.whatsapp.net",
  "labelId": "1"
}'
```
Resposta 200: `{"message":"success"}`.

## POST /label/message — aplica etiqueta a uma mensagem

**Auth.** **Sem middleware de JID.** Body (`MessageLabelStruct`):

| json | Tipo | Obrig.? | Descrição |
|------|------|---------|-----------|
| `jid` | string | **sim** | JID do chat onde a msg está. Vazio => 400 `{"error":"jid is required"}` |
| `labelId` | string | **sim** | `label_id`. Vazio => 400 `{"error":"label id is required"}` |
| `messageId` | string | **sim** | ID da mensagem. Vazio => 400 `{"error":"message id is required"}` |

Internamente: `SendAppState(BuildLabelMessage(jid, labelId, messageId, true))`.
```bash
curl -X POST {baseUrl}/label/message -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "5511999999999@s.whatsapp.net",
  "labelId": "2",
  "messageId": "3EB0C5A277F7F9B6C599"
}'
```

## POST /label/edit — cria/edita/deleta etiqueta

**Auth.** Sem middleware de JID. Body (`EditLabelStruct`):

| json | Tipo | Obrig.? | Default | Descrição |
|------|------|---------|---------|-----------|
| `labelId` | string | **sim** | — | ID da label. Vazio => 400 `{"error":"label id is required"}` |
| `name` | string | **sim** | — | Nome. Vazio => 400 `{"error":"name is required"}` |
| `color` | int | não | `0` | Código de cor (int; convertido pra `int32`). Faixa aprox. 0–19 |
| `deleted` | bool | não | `false` | `true` marca a label como deletada |

> **`deleted` existe no código** (não aparecia no escopo original). É o mecanismo de "deletar label": mande `deleted: true` num edit. Não há rota `DELETE` de label.
> **Criar vs editar:** o WhatsApp trata `edit` como upsert por `labelId` — mandar um `labelId` novo com `name` cria a label; mandar um existente edita. O range válido de `labelId` **não é exposto no código-fonte** (não há validação de faixa em `BuildLabelEdit`/service; o `labelId` vai cru pro app state). A atribuição/limite de IDs é decidida pelo lado do WhatsApp Business, fora do escopo do evolution-go.

Internamente: `SendAppState(BuildLabelEdit(labelId, name, int32(color), deleted))`.
```bash
# renomear/recolorir
curl -X POST {baseUrl}/label/edit -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "labelId": "1", "name": "Clientes VIP", "color": 3
}'
# deletar
curl -X POST {baseUrl}/label/edit -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "labelId": "1", "name": "Label antiga", "deleted": true
}'
```

## GET /label/list — lista as etiquetas (do banco local)

**Auth.** Sem body. **⚠️ ENVELOPE DIFERENTE:** o handler faz `ctx.JSON(200, labels)` — devolve o **array cru**, SEM o wrapper `{"message":"success","data":[...]}`. Os objetos são o modelo `Label` (json tags `id`, `label_id`, `label_name`, `label_color`, `predefined_id`, `instance_id`).

```bash
curl {baseUrl}/label/list -H "apikey: {apikey}"
```
Resposta 200 (array direto):
```json
[
  { "id": "a1b2...", "instance_id": "c3d4...", "label_id": "1",
    "label_name": "Clientes VIP", "label_color": "3", "predefined_id": "" }
]
```
> **A rota é `GET /label/list`** (grupo `/label` + `/list`), **não** `GET /label`. Vem do banco (GORM `GetAllLabelsByInstanceID`), então reflete o estado sincronizado, não necessariamente edições recém-enviadas.

## POST /unlabel/chat — remove etiqueta do chat

**Auth.** Middleware `ValidateNumberField` (⚠️ no-op). Body idêntico a `/label/chat` (mesma struct `ChatLabelStruct`: `jid`, `labelId`; ambos obrigatórios). Internamente: `SendAppState(BuildLabelChat(jid, labelId, false))` — o `false` = "remover".
```bash
curl -X POST {baseUrl}/unlabel/chat -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "5511999999999@s.whatsapp.net", "labelId": "1"
}'
```

## POST /unlabel/message — remove etiqueta da mensagem

**Auth.** **Sem middleware de JID.** Body idêntico a `/label/message` (`MessageLabelStruct`: `jid`, `labelId`, `messageId`; todos obrigatórios). Internamente: `SendAppState(BuildLabelMessage(jid, labelId, messageId, false))`.
```bash
curl -X POST {baseUrl}/unlabel/message -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "jid": "5511999999999@s.whatsapp.net", "labelId": "2", "messageId": "3EB0C5A277F7F9B6C599"
}'
```

---

## Pegadinhas (leia antes de integrar)

- **Middleware de JID é no-op em quase tudo aqui.** `ValidateJIDFields("newsletterId")` e `ValidateNumberField` procuram `newsletterId`/`number`, mas os bodies usam `jid`. Nada é validado/normalizado pelo middleware — mande o JID já no formato final. A única validação é o `jid is required` do handler.
- **`/label/list` quebra o envelope.** É array cru, sem `{message,data}`. Todo o resto usa o envelope padrão. Não faça `resp.data` — itere direto.
- **Rota é `/label/list`, não `/label`.** A doc-wiki (e Swagger `@Router /label [get]`) diz `GET /label`; o código registra `GET /label/list`. **Código vence.**
- **Campos do `Label` divergem da doc.** A doc-wiki mostra `ID`/`LabelID`/`Name`/`Color`/`Deleted`/`PredefinedID`. O código serializa `id`/`label_id`/`label_name`/`label_color`/`predefined_id`/`instance_id`. Não existe `Deleted` na resposta do list. `label_color` é **string**, não int.
- **`color` no edit é int; `label_color` no list é string.** Você envia `color: 3` (int) mas lê de volta `"label_color": "3"` (string).
- **Label é assíncrona (app state).** Escrever não reflete no `/label/list` na hora. Não há confirmação do WhatsApp no corpo — 200 só diz que o app state foi enviado.
- **`deleted: true` é a forma de apagar label.** Não há `DELETE /label`.
- **Response do newsletter é snake_case aninhado, NÃO PascalCase de topo.** `NewsletterMetadata` (create/list/info/link) tem json tags reais: `id`, `state.type`, `thread_metadata.{name,description,subscribers_count,verification,settings}`, `viewer_metadata.{mute,role}`. Não existe `Name`/`SubscriberCount`/`Role` no topo, e `name`/`description` são objetos `{text,id,update_time}`. Enums vêm minúsculos (`active`, `verified`, `subscriber`). Já `/newsletter/messages` retorna `NewsletterMessage` **sem json tags** → aí sim PascalCase (`MessageServerID`, `ViewsCount`, ...).
- **`newsletter/messages` usa `before_id` (snake_case) e `count` default 0.** Sempre envie `count > 0` (com 0, o atributo `count` nem é enviado no IQ). **Sem teto no código** — nenhum clamp; o valor vai cru ao servidor WhatsApp.
- **`/newsletter/subscribe` é live-updates TEMPORÁRIO, não follow permanente.** Chama `NewsletterSubscribeLiveUpdates`, que assina eventos por uma duração (descartada pela API). Não confunda com "seguir" o canal.
- **Sessão obrigatória.** Qualquer rota com instância desconectada => 500 (`no active session found` / `client disconnected`) após um retry de 2 s embutido no service.
- **Enviar no canal ≠ `/newsletter/*`.** Publique via `/send/*` com o JID `...@newsletter`.
- **`error parse community jid`:** mensagem de erro genérica (copy-paste do módulo community) que aparece nas rotas de label quando `ParseJID(jid)` falha — leia como "jid inválido".

## Divergências doc-wiki × código (código vence)

| Assunto | Doc-wiki diz | Código faz |
|---------|--------------|-----------|
| Rota de listar labels | `GET /label` | `GET /label/list` |
| Envelope do list | `[...]` (array) — aqui a doc acerta | array cru (confere) |
| Campos do Label | `ID`,`LabelID`,`Name`,`Color`,`Deleted`,`PredefinedID` | `id`,`instance_id`,`label_id`,`label_name`,`label_color`,`predefined_id` |
| `color`/cor no list | int | string (`label_color`) |
| `count` default (messages) | "padrão 20" | `0` (zero) |
| Porta nos exemplos | `:4000` | placeholder `{baseUrl}` (default `:8080`) |
| Middleware JID | doc não menciona | presente mas **no-op** (nome de campo não bate) |
