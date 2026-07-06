# Webhooks e Sistema de Eventos (Evolution Go)

Sistema de notificações em tempo real do Evolution Go. O mesmo evento pode sair por **4 transportes** simultâneos: **Webhook** (HTTP POST), **RabbitMQ** (AMQP), **NATS** e **WebSocket**. Todos implementam a mesma interface `Producer`.

Fonte de verdade: `pkg/whatsmeow/service/whatsmeow.go` (mapeamento/emissão dos eventos whatsmeow), `pkg/events/*/` (produtores), `pkg/internal/event_types/event_types.go` (catálogo), `pkg/instance/model/instance_model.go`, `pkg/config/config.go`. A wiki (`docs/wiki/recursos-avancados/events-system.md`) complementa com exemplos. **Onde a wiki divergir do código, vale o código** — divergências registradas no fim.

> ⚠️ **NÃO existe rota `/webhook` dedicada.** A configuração de eventos vive **na instância**: campos `webhook`, `events`, `rabbitmqEnable`, `websocketEnable`, `natsEnable` são gravados no create/connect da instância. Ver [instances.md](instances.md).

---

## Dois níveis de nomenclatura (LEIA PRIMEIRO — pegadinha nº 1)

O sistema tem **categorias** (subscrição) e **eventos individuais** (o que chega no payload). São coisas diferentes:

| Nível | Caixa | Onde aparece | Exemplo |
|-------|-------|--------------|---------|
| **Categoria** | MAIÚSCULA | campo `events`/`subscribe` da instância; `AMQP_GLOBAL_EVENTS`; `NATS_GLOBAL_EVENTS` | `MESSAGE`, `CALL`, `CONNECTION` |
| **Evento individual** | PascalCase | campo `"event"` do payload que você recebe | `Message`, `CallOffer`, `Connected` |
| **Fila / subject / routing key** | minúscula | nome da fila RabbitMQ, subject NATS, `queue` do WebSocket | `message`, `calloffer`, `connected` |

Você **subscreve por categoria** (`events = "MESSAGE,CALL"`), mas **recebe o evento individual** (`"event": "CallOffer"`). O nome da fila/subject é sempre `lowercase(evento individual)`.

---

## Catálogo de categorias — 14 + `ALL`

Constantes em `pkg/internal/event_types/event_types.go`. `IsEventType()` só aceita estas strings **exatas** (case-sensitive) no campo `events`; valores inválidos são **descartados com log** `Message type discarded`.

```
ALL  MESSAGE  SEND_MESSAGE  READ_RECEIPT  PRESENCE  HISTORY_SYNC  CHAT_PRESENCE
CALL  CONNECTION  LABEL  CONTACT  GROUP  NEWSLETTER  QRCODE  BUTTON_CLICK
```

`ALL` = manda tudo (curto-circuita o filtro por categoria).

### Mapa categoria → eventos individuais → fila

Extraído do `switch` de filtragem em `CallWebhook` e do mapeamento em `SendToGlobalQueues`/`CreateGlobalQueues`.

| Categoria (`events`) | Eventos individuais (campo `event`) | Fila/subject (lowercase) |
|----------------------|-------------------------------------|--------------------------|
| `MESSAGE` | `Message` | `message` |
| `SEND_MESSAGE` | `SendMessage` (emitido no **caminho de envio**, não no `myEventHandler`; ver nota abaixo) | `sendmessage` |
| `READ_RECEIPT` | `Receipt` | `receipt` |
| `PRESENCE` | `Presence` | `presence` |
| `HISTORY_SYNC` | `HistorySync` | `historysync` |
| `CHAT_PRESENCE` | `ChatPresence`, `Archive` | `chatpresence`, `archive` |
| `CALL` | `CallOffer`, `CallAccept`, `CallTerminate`, `CallOfferNotice`, `CallRelayLatency` | `calloffer`, `callaccept`, `callterminate`, `calloffernotice`, `callrelaylatency` |
| `CONNECTION` | `Connected`, `PairSuccess`, `TemporaryBan`, `LoggedOut`, `ConnectFailure`, `Disconnected` | `connected`, `pairsuccess`, `temporaryban`, `loggedout`, `connectfailure`, `disconnected` |
| `LABEL` | `LabelEdit`, `LabelAssociationChat`, `LabelAssociationMessage` | `labeledit`, `labelassociationchat`, `labelassociationmessage` |
| `CONTACT` | `Contact`, `PushName` | `contact`, `pushname` |
| `GROUP` | `GroupInfo`, `JoinedGroup` | `groupinfo`, `joinedgroup` |
| `NEWSLETTER` | `NewsletterJoin`, `NewsletterLeave` | `newsletterjoin`, `newsletterleave` |
| `QRCODE` | `QRCode`, `QRTimeout`, `QRSuccess` | `qrcode`, `qrtimeout`, `qrsuccess` |
| `BUTTON_CLICK` | `ButtonClick` | `buttonclick` |

> **Nota `SendMessage` (confirmado no código):** não existe `case *events.SendMessage` no `myEventHandler` — não há tipo desse nome no whatsmeow. O evento é emitido **pelo próprio caminho de envio**: em `pkg/sendMessage/service/send_service.go`, a função `sendService.SendMessage` (após o `client.SendMessage` do whatsmeow) monta `postMap["event"] = "SendMessage"` e despacha com `CallWebhook(instance, queueName, values)` + `SendToGlobalQueues("SendMessage", ...)` — exatamente o mesmo pipeline dos eventos de recebimento. O `data` é `{ "Info": <types.MessageInfo do envio (Chat, Sender, IsFromMe=true, ID, Timestamp, ServerID, Type)>, "Message": <a mensagem waE2E serializada>, "MessageContextInfo": {...} }`; com `WEBHOOKFILES=true` e mídia, injeta `data.Message.base64` (esse caminho **não** usa MinIO/mediaUrl — sempre base64). O `queueName` por instância é `lowercase("<id>.SendMessage")` = `<id>.sendmessage`.

> **Nota `OfflineSyncCompleted`:** é emitido com `event = "OfflineSyncCompleted"` (`case *events.OfflineSyncCompleted` seta `doWebhook=true`), mas **não há `case` para ele no filtro `CallWebhook`** → cai no `default` e **não é entregue** por instância. Também **não está no `switch` de `SendToGlobalQueues`** (cai no `default`/`globalEventType=""`) → não sai pelas filas globais. Efetivamente **nunca é entregue** por nenhum transporte (confirmado no código; sem categoria correspondente em `event_types.go`).

---

## Envelope do payload (formato comum a TODOS os transportes)

Todo evento vira este JSON (montado em `myEventHandler`, marshaled em `values`):

```json
{
  "event": "Message",
  "data": { /* específico do evento — ver seções abaixo */ },
  "instanceToken": "<token da instância = apikey>",
  "instanceId": "<UUID da instância>",
  "instanceName": "<nome da instância>"
}
```

Campos fixos do envelope:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `event` | string | Evento individual em **PascalCase** (`Message`, `CallOffer`, `QRCode`…) |
| `data` | object | Corpo do evento. Para eventos whatsmeow, é a struct do whatsmeow serializada (chaves em **PascalCase**: `Info`, `Message`, `Chat`…) + campos extras injetados |
| `instanceToken` | string | Token/apikey da instância |
| `instanceId` | string | UUID da instância (é o `userID` interno) |
| `instanceName` | string | Nome da instância |

> ⚠️ **Divergência com a wiki:** a wiki mostra o envelope como `{"event","instance","data"}` com `data.key`/`data.message` em camelCase (estilo Evolution API Node). **O código real** usa `{"event","data","instanceToken","instanceId","instanceName"}` e, dentro de `data`, as chaves são **PascalCase do whatsmeow** (`Info`, `Message`, `Sender`…), não `key`/`message`. Confie no código.

O **nome da fila/queueName** é sempre `strings.ToLower(fmt.Sprintf("%s.%s", instanceId, event))` → ex. `a1b2c3....message`. O produtor Webhook exige que `queueName` tenha ao menos `<algo>.<algo>` (senão ignora silenciosamente).

---

## Fluxo de despacho (como um evento vira 4 entregas)

1. whatsmeow dispara um evento → `myEventHandler` monta `postMap` (`event`+`data`+extras) e seta `doWebhook=true`.
2. `CallWebhook(instance, queueName, jsonData)` **filtra por `instance.events`** (a subscrição por instância). Se a categoria do evento não está subscrita → **descarta** (exceto regra Group/Newsletter, abaixo).
3. Passando o filtro, chama `sendToQueueOrWebhook`, que entrega para **cada transporte habilitado na instância**: RabbitMQ (gate abre se `rabbitmqEnable` ∈ `{enabled, true}`, **mas o producer só publica com `enabled`/`global`** — ver aviso na tabela), NATS (`natsEnable` ∈ `{enabled, true}`; o producer publica em `enabled` **e** `global`), WebSocket (`websocketEnable` ∈ `{enabled, true}`), Webhook (se `webhook` != `""` e != `"disabled"`).
4. **Em paralelo**, se `AMQP_GLOBAL_ENABLED` ou `NATS_GLOBAL_ENABLED`, chama `SendToGlobalQueues` (filas/subjects globais, independentes da subscrição por instância).

Cada entrega roda em `go`-routine (assíncrono).

### Regra especial Group/Newsletter (pegadinha)

Mesmo **sem** subscrever `MESSAGE`, um evento `Message`/`SendMessage`/`Receipt` de um chat `@g.us` é entregue se você subscreveu `GROUP`; de `@newsletter`, se subscreveu `NEWSLETTER`. Ou seja: `events = "GROUP"` já te dá as mensagens **de grupo** sem ligar `MESSAGE`.

### `ButtonClick` também sai com `MESSAGE`

`ButtonClick` é entregue se a instância subscreveu `BUTTON_CLICK` **ou** `MESSAGE`.

---

## Configuração por instância

Os campos que controlam eventos ficam na struct `Instance` (`pkg/instance/model/instance_model.go`), gravados no create/connect:

| Campo (json tag do model) | Tipo | Valores que **ligam** | Descrição |
|---------------------------|------|-----------------------|-----------|
| `webhook` | string | URL != `""` e != `"disabled"` | URL de webhook **específica** desta instância |
| `events` | string | CSV de categorias | Subscrição: `"MESSAGE,CALL,GROUP"` ou `"ALL"`. Inválidos são descartados |
| `rabbitmqEnable` | string | **use `"enabled"`** (ou `"global"`) | Publica em RabbitMQ (fila por instância `<id>.<event>`). ⚠️ **`"true"` abre o gate em `sendToQueueOrWebhook` mas o `rabbitmqProducer.Produce` só publica quando o valor é `"enabled"` ou `"global"`** — com `"true"` nada é publicado. Prefira `"enabled"`. |
| `websocketEnable` | string | `"enabled"` ou `"true"` | Envia para clientes WebSocket daquela instância |
| `natsEnable` | string | **use `"enabled"`** | Publica no subject por instância (`<id>.<event>`). ⚠️ Gate em `sendToQueueOrWebhook` abre com `enabled`/`true`, mas o producer publica só com `enabled`/`global`; e o gate **não** abre com `"global"`. Efeito prático: por instância, use **`"enabled"`** (`"true"` não publica, `"global"` nem chega ao producer por esse caminho). |

> ⚠️ **`events` é armazenado como string CSV** no banco (`strings.Split(instance.Events, ",")`). Mas **no `connect` você manda um array** (`subscribe []string`): o serviço é quem converte esse array para a coluna CSV `events`. Ou seja: array no body → CSV no banco.

### Body do connect (`ConnectStruct` — confirmado na fonte)

A instância sai do **token no header `apikey`** (não do body). Campos do `ConnectStruct`:

| Campo | Tipo | Efeito |
|-------|------|--------|
| `webhookUrl` | string | URL de webhook desta instância (salva em `instance.webhook`) |
| `subscribe` | string[] | eventos a assinar (vira CSV `events`); vazio → `["MESSAGE"]`; `["ALL"]` → todos os 14 |
| `rabbitmqEnable` | string | liga RabbitMQ por instância — use `"enabled"` (só publica com `enabled`/`global`) |
| `websocketEnable` | string | liga WebSocket por instância — `"enabled"`/`"disabled"` |
| `natsEnable` | string | liga NATS por instância — `"enabled"` |
| `immediate` | bool | Declarado no `ConnectStruct` (`json:"immediate"`), mas **campo morto**: o `Connect` (`instances.Connect`) e o handler **nunca leem `data.Immediate`** — não tem efeito nenhum. |
| `phone` | string | número para pareamento por código já no connect (opcional) |

```bash
curl -X POST {baseUrl}/instance/connect \
  -H "apikey: <token-da-instancia>" \
  -H "Content-Type: application/json" \
  -d '{
    "webhookUrl": "https://meu-servidor.com/webhook",
    "subscribe": ["MESSAGE", "READ_RECEIPT", "GROUP", "CALL"],
    "rabbitmqEnable": "enabled",
    "websocketEnable": "disabled",
    "natsEnable": "enabled"
  }'
```

> ✅ **Nomes confirmados no `ConnectStruct`:** `webhookUrl` + `subscribe` (array → CSV `events`) e
> `rabbitmqEnable`/`websocketEnable`/`natsEnable` — os **mesmos** nomes do model. A wiki escrevia
> `rabbitmqEnabled`/`natsEnabled`, que estão **errados**. O `create` (`CreateStruct`) **não** tem
> webhook/eventos — isso é exclusivo do `connect`. Ver [instances.md](instances.md).

---

## Transporte 1 — Webhook (HTTP POST)

`pkg/events/webhook/webhook_producer.go`.

- Método **POST**, header `Content-Type: application/json`, corpo = o **envelope** (JSON acima).
- **Duas URLs, ambas disparadas** no mesmo `Produce`:
  1. **Global**: `WEBHOOK_URL` (env) — recebe eventos de **todas** as instâncias.
  2. **Por instância**: campo `webhook` da instância — recebe só os dela.
- **Retry**: até **5 tentativas**, **30 s** de intervalo fixo entre elas. Sucesso = qualquer status **2xx**; fora de 2xx conta como falha e re-tenta. Após 5 falhas, loga `webhook failed after maximum retries` e desiste.
- Envio é `go`-routine (não bloqueia). **Não há assinatura/HMAC** no header (apenas `Content-Type`).
- Se `queueName` não tiver ao menos um `.` (formato `<id>.<event>`), o `Produce` retorna sem enviar.

**Exemplo — configurar webhook global (.env do deploy):**
```env
WEBHOOK_URL=https://meu-servidor.com/webhook
```

**Receptor mínimo (Express):**
```javascript
app.post('/webhook', (req, res) => {
  const { event, data, instanceId, instanceName } = req.body;
  if (event === 'Message') {
    console.log(instanceName, data.Info?.Chat, data.Message);
  }
  res.status(200).json({ received: true }); // responda 2xx rápido
});
```

> ⚠️ Retorne **2xx** rápido. Qualquer 4xx/5xx faz o Evolution Go re-tentar o **mesmo** payload por até 5×30 s — implemente **idempotência** (use `data.Info.ID`).

---

## Transporte 2 — RabbitMQ (AMQP)

`pkg/events/rabbitmq/rabbitmq_producer.go`.

- **Exchange**: default (`""`) → publica direto na **fila** cujo nome = **routing key** = `queueName`.
- Filas: `durable=true`, args `x-queue-type: quorum`, `x-ha-policy: all` (quorum queues, alta disponibilidade). Mensagens `DeliveryMode: Persistent`, `ContentType: application/json`.
- **Publisher confirms** habilitados; retry de publish: **3 tentativas** com backoff crescente (`1s,2s,3s`); reconexão automática (heartbeat 30 s) em erro `channel/connection is not open`.

### Env vars

| Env | Descrição |
|-----|-----------|
| `AMQP_URL` | Conexão, ex. `amqp://user:pass@host:5672/`. Só aceita scheme `amqp://`/`amqps://` (validado no boot; formato inválido = `LogFatal`) |
| `AMQP_GLOBAL_ENABLED` | `true` liga as **filas globais** (via `SendToGlobalQueues`) |
| `AMQP_GLOBAL_EVENTS` | CSV de **categorias** (MAIÚSCULO): `MESSAGE,CALL,CONNECTION`. Modo fallback |
| `AMQP_SPECIFIC_EVENTS` | CSV de **eventos individuais em PascalCase**: `Message,SendMessage,Receipt`. **Tem prioridade** sobre `AMQP_GLOBAL_EVENTS`. ⚠️ O match no publish é `utils.Find(AmqpSpecificEvents, eventType)` com `eventType` **PascalCase** e comparação **case-sensitive** — passar minúsculo (`message`) **não casa** e nada é publicado. (O **nome da fila** criada é `strings.ToLower(valor)`, ex. `message`.) |

### Por instância vs global

- **Por instância**: o `sendToQueueOrWebhook` passa o `queueName` cru = `lowercase("<instanceId>.<event>")`, então a fila por instância **inclui o UUID** (ex. `abc123.message`). ⚠️ **Só publica com `rabbitmqEnable == "enabled"`** (ou `"global"`): o gate abre também com `"true"`, mas o `Produce` só declara/publica quando o valor é `enabled`/`global` (ver aviso na tabela de config). Confirmado no código.
- **Global** (`SendToGlobalQueues`): a fila é **só** `lowercase(event)` (ex. `message`), sem o UUID. É esta que os consumidores globais leem.

### Seleção de filas globais (regra exata)

Em `SendToGlobalQueues`, se `AMQP_GLOBAL_ENABLED`:
- **Se `AMQP_SPECIFIC_EVENTS` está setada** → só envia se `event ∈ AMQP_SPECIFIC_EVENTS` (comparação **case-sensitive** via `utils.Find`, com `event` em **PascalCase**, ex. `Message`); a **fila** publicada = `strings.ToLower(event)` (ex. `message`).
- **Senão** → mapeia `event → categoria` e envia se a **categoria** (MAIÚSCULA, ex. `MESSAGE`) ∈ `AMQP_GLOBAL_EVENTS`; fila = `lowercase(event)`.

No **boot**, `CreateGlobalQueues` pré-declara as filas: se `AMQP_SPECIFIC_EVENTS` existe, cria uma fila por evento com nome `strings.ToLower(valor)`; senão, para cada categoria em `AMQP_GLOBAL_EVENTS`, cria as filas do `eventMap` (ex. `CALL`→`calloffer,callaccept,callterminate,calloffernotice,callrelaylatency`).

> ⚠️ **Pegadinha case-sensitive:** o mesmo valor de `AMQP_SPECIFIC_EVENTS` é usado (a) **cru/PascalCase** no match de envio (`Find`) e (b) **lowercased** como nome da fila no boot. Portanto o valor correto é o nome PascalCase do evento (`Message`, `CallOffer`), que casa no envio e vira `message`/`calloffer` como fila.

**Consumidor (Python/pika):**
```python
channel.basic_consume(queue='message', on_message_callback=cb, auto_ack=True)
```

---

## Transporte 3 — NATS

`pkg/events/nats/nats_producer.go`.

- **Subject** publicado = o `queueName` recebido, **sem transformação** (`conn.Publish(queueName, ...)`):
  - **Global** (via `SendToGlobalQueues`): `queueName = strings.ToLower(event)` → subject = `message`, `calloffer`, etc.
  - **Por instância** (via `sendToQueueOrWebhook`): `queueName = lowercase("<instanceId>.<event>")` → subject = `<id>.message`. (O producer não remove o prefixo do id.)
- O producer publica se o 3º arg (`natsEnable`) for `"global"` **ou** `"enabled"` (duas chamadas `conn.Publish` idênticas). Se a conexão falhou no boot, `conn` fica `nil` e tudo é no-op (só loga warn).
- Sem persistência por padrão (pub/sub puro). Sem `CreateGlobalQueues` (subjects são dinâmicos).

### Env vars

| Env | Descrição |
|-----|-----------|
| `NATS_URL` | Ex. `nats://host:4222` |
| `NATS_GLOBAL_ENABLED` | `true` liga o envio global via `SendToGlobalQueues` |
| `NATS_GLOBAL_EVENTS` | CSV de **categorias** (MAIÚSCULO). Só há modo por-categoria (não há `NATS_SPECIFIC_EVENTS`) |

> ⚠️ **Subject real vs wiki:** o **código** publica no subject global = `lowercase(event)`, ex. `message` (sem prefixo `evolution.`), e no subject por instância = `<id>.<event>`. A **wiki** afirma o formato `evolution.{instance}.{event_type}` (ex. `evolution.minha-inst.message`). **Vale o código:** não há prefixo `evolution.` em lugar nenhum do `nats_producer`/`SendToGlobalQueues`. O padrão `evolution.*.message` da wiki **não corresponde** ao que o produtor publica.

**Consumidor (Go):**
```go
nc.Subscribe("message", func(m *nats.Msg) { fmt.Println(string(m.Data)) })
```

---

## Transporte 4 — WebSocket

`pkg/events/websocket/websocket_producer.go`.

- Habilitado por instância via `websocketEnable ∈ {enabled, true}`.
- **Formato do frame** (diferente dos outros! não é o envelope cru):
  ```json
  { "queue": "<lowercase(event)>", "payload": "<envelope JSON como STRING>" }
  ```
  O `payload` é o envelope inteiro **serializado como string** — você precisa dar `JSON.parse(data.payload)` de novo.
- **Dois modos** de conexão:
  - **Específica** (por instância): recebe só eventos daquela instância.
  - **Broadcast**: recebe eventos de **todas** as instâncias (conexão sem `instanceId`).
- `CheckOrigin` retorna `true` (aceita qualquer origem). Conexão morta é detectada no `ReadMessage` e removida.

### URL de conexão (`GET /ws` — confirmado no `main.go`)

O `token` da query tem que ser **SEMPRE a `GLOBAL_API_KEY`** (o código faz `if token != config.GlobalApiKey`);
a instância é escolhida pelo `instanceId`. `instanceId` vazio = **broadcast** (todas as instâncias).

```
# específica de uma instância
ws://{host}/ws?token=<GLOBAL_API_KEY>&instanceId=<UUID_da_instancia>

# broadcast (todas as instâncias)
ws://{host}/ws?token=<GLOBAL_API_KEY>
```

> ✅ **Confirmado:** `r.GET("/ws")` está registrado no `main.go`; ele lê `token`/`instanceId` da query,
> valida `token == GLOBAL_API_KEY` (senão **401** `{"error":"Token inválido"}`) e chama `ServeWs` com o
> `instanceId`. Requer `websocketEnable` ligado na instância. ⚠️ **Não** use o token da instância aqui — é a **chave global**.

**Cliente JS:**
```javascript
const ws = new WebSocket('ws://localhost:8080/ws?token=GLOBAL_API_KEY');
ws.onmessage = (e) => {
  const frame = JSON.parse(e.data);      // { queue, payload }
  const envelope = JSON.parse(frame.payload); // { event, data, instanceId... }
  if (frame.queue === 'message') console.log(envelope.data);
};
```

---

## Filtros globais (env) — ignorar grupos/status

Aplicados **antes** de montar o payload, no `case *events.Message` e `*events.Receipt`:

| Env / campo | Efeito |
|-------------|--------|
| `EVENT_IGNORE_GROUP` (`true`) **ou** `instance.ignoreGroups` | Descarta eventos de chats `@g.us` (Message e Receipt) |
| `EVENT_IGNORE_STATUS` (`true`) **ou** `instance.ignoreStatus` | Descarta mensagens de `@broadcast` (status/stories) |

Também: `WEBHOOK_FILES` (`WEBHOOKFILES`, default **true**) — quando ligado, anexa a mídia no payload (base64 ou URL S3; ver `Message` abaixo).

---

## Formato dos payloads por evento

Abaixo, o conteúdo de `data` para cada evento individual. Chaves das structs whatsmeow saem em **PascalCase**. Campos **injetados pelo código** estão marcados. Regra geral: no `myEventHandler`, `postMap["data"] = rawEvt` (a struct crua) é o padrão — só é sobrescrito quando o `case` monta um `dataMap` à mão. Portanto, para os eventos que **não** injetam nada (ChatPresence, Call*, Label*, Contact, PushName, GroupInfo, JoinedGroup, Newsletter*, HistorySync), o `data` é **a struct whatsmeow serializada tal como definida no fork** (campos citados abaixo a partir de `types/events/*.go`).

### `Message` (categoria `MESSAGE`)
Dispara ao **receber** mensagem. `data` = `events.Message` serializado (contém `Info`, `Message`, `IsEphemeral`, etc.) + injeções:

- Antes de montar, o código faz **swap LID↔número**: se `Info.Sender` é `@lid` e `Info.SenderAlt` é `@s.whatsapp.net`, ele **inverte** (Sender/Chat viram o `@s.whatsapp.net`, SenderAlt vira o `@lid`). Sempre limpa os IDs.
- Descarta (return, sem webhook) se: tipo `ignore`/`unknown_protocol_*`; ou grupo com ignoreGroups; ou broadcast com ignoreStatus.
- Remove `RawMessage` do `data`; remove `JPEGThumbnail` de `imageMessage`/`videoMessage`/`documentMessage`.
- **Citação** (se houver `ContextInfo.QuotedMessage`): injeta em `data.quoted` = `{ "stanzaID": "...", "quotedMessage": {...} }` e `data.isQuoted = true`.
- **Grupo**: se chat `@g.us`, injeta `data.groupData` (resultado de `GetGroupInfo`).
- **Mídia** (só se `WEBHOOK_FILES=true` e a msg for image/audio/document/video/sticker): baixa o arquivo e injeta em `data.Message`:
  - com **MinIO/S3** (`MINIO_ENABLED=true`): `data.Message.mediaUrl` (URL) + `data.Message.mimetype`.
  - sem MinIO: `data.Message.base64` (conteúdo em base64, **sem** prefixo `data:`).

Esqueleto (`data` = `events.Message` serializado; `Info` = `types.MessageInfo`, que embute `types.MessageSource`: `Chat`, `Sender`, `IsFromMe`, `IsGroup`, `SenderAlt`, `AddressingMode`… + `ID`, `Type`, `PushName`, `Timestamp`, `ServerID`, `Category`, `Multicast`, `MediaType`, `Edit`):
```json
{
  "event": "Message",
  "data": {
    "Info": { "ID": "3EB0...", "Chat": "5511999999999@s.whatsapp.net",
              "Sender": "5511999999999@s.whatsapp.net", "PushName": "João",
              "Timestamp": "2026-07-01T12:00:00Z", "IsFromMe": false, "Type": "text" },
    "Message": { "conversation": "Olá!" },
    "quoted": { "stanzaID": "BAE5...", "quotedMessage": { "conversation": "msg original" } },
    "isQuoted": true,
    "groupData": { /* só em grupo */ }
  },
  "instanceToken": "...", "instanceId": "...", "instanceName": "..."
}
```

### `ButtonClick` (categoria `BUTTON_CLICK`, também entregue com `MESSAGE`)
Emitido **junto** com um `Message` quando a mensagem é um clique de botão/lista. É um **evento separado** (`event = "ButtonClick"`), despachado à parte, na fila `<id>.buttonclick`. Detecta 4 formatos: `ButtonsResponseMessage` (legacy), `InteractiveResponseMessage`/NativeFlow, `TemplateButtonReplyMessage`, `ListResponseMessage`.

`data` (montado à mão — camelCase aqui, exceção à regra):
```json
{
  "event": "ButtonClick",
  "data": {
    "buttonId": "btn_confirmar",
    "buttonText": "Confirmar",
    "type": "buttons_response",
    "phone": null,
    "jid": null,
    "pushName": null,
    "messageId": null,
    "chat": null,
    "fromMe": null,
    "timestamp": 1699999999,
    "extraData": { "buttonId": "...", "buttonText": "...", "type": "...",
                   "name": "...", "paramsJSON": "..." }
  },
  "instanceToken": "...", "instanceId": "...", "instanceName": "..."
}
```
> 🐞 **Bug real (confirmado no código):** `phone`, `jid`, `pushName`, `messageId`, `chat` e `fromMe` **saem sempre `null`**. O código monta esses campos lendo `dataMap["Sender"]`, `dataMap["PushName"]`, `dataMap["ID"]`, `dataMap["Chat"]`, `dataMap["FromMe"]` no **topo** de `dataMap` — mas `dataMap` é o `events.Message` serializado, onde esses valores vivem **aninhados sob `Info`** (`dataMap["Info"]["Sender"]`, `dataMap["Info"]["ID"]`…), não no topo. Como as chaves de topo não existem, o resultado é `nil`/`null`. Só `buttonId`, `buttonText`, `type`, `timestamp` (via `evt.Info.Timestamp.Unix()`) e `extraData` vêm preenchidos. **Para pegar o remetente/ID de fato, use o `Message` que é despachado em paralelo** (mesmo momento), lendo `data.Info.Sender`/`data.Info.ID`.
- `type` ∈ `buttons_response` | `native_flow_response` | `template_button_reply` | `list_response`.
- NativeFlow: `extraData` traz `name` e `paramsJSON` (o `buttonId`/`buttonText` são extraídos do `paramsJSON`: chaves `id`/`display_text`).
- ListResponse: `extraData` traz `description`; `buttonId` = rowId selecionado, `buttonText` = título.

### `Receipt` (categoria `READ_RECEIPT`)
Confirmação de entrega/leitura. Injeta `data.state`:

| `state` | Quando |
|---------|--------|
| `"Delivered"` | `ReceiptTypeDelivered` |
| `"Read"` | `ReceiptTypeRead` (lido pelo destinatário) |
| `"ReadSelf"` | `ReceiptTypeReadSelf` (lido em outro device seu) |

Outros tipos de receipt são ignorados (return). `data` = `events.Receipt` serializado (`Chat`, `Sender`, `MessageIDs`, `Timestamp`, `Type`) + `state`. Deduplicação interna por `<id>_<msgID>_<state>` (janela 30 min) para Read/Delivered.

### `Presence` (categoria `PRESENCE`)
Online/offline de um contato. Injeta `data.state` = `"online"` ou `"offline"`. `data` = `events.Presence` (`From`, `Unavailable`, `LastSeen`) + `state`.

### `ChatPresence` (categoria `CHAT_PRESENCE`)
"Digitando"/"gravando áudio". `data` = `events.ChatPresence` serializado (struct crua, sem injeções). Campos: embute `types.MessageSource` (`Chat`, `Sender`, `IsFromMe`, `IsGroup`, `SenderAlt`, `AddressingMode`…) + `State` (`"composing"` \| `"paused"`) + `Media` (`""` p/ texto, `"audio"` p/ gravação de áudio).

### `Archive` (categoria `CHAT_PRESENCE`)
Chat arquivado/desarquivado. Injeta: `data.JID`, `data.Timestamp`, `data.Action`, `data.FromFullSync`.

### `HistorySync` (categoria `HISTORY_SYNC`)
Sincronização de histórico do telefone. `data` = `events.HistorySync` serializado (struct crua). A struct tem **um único campo**: `Data *waHistorySync.HistorySync` (o protobuf de history-sync). Dentro dele vem `SyncType`, `Conversations`, `Pushnames`, `StatusV3Messages`, `ChunkOrder`, `Progress`, etc. — payload potencialmente **grande**.

### `OfflineSyncCompleted`
Emitido (`case *events.OfflineSyncCompleted` → `doWebhook=true`), mas **sem `case` no filtro `CallWebhook` nem no `SendToGlobalQueues`** → nunca é entregue (ver nota no catálogo). Confirmado no código.

### Eventos de conexão (categoria `CONNECTION`)

**`Connected`** — instância conectou. `data` = `events.Connected` serializado + injeções: `data.status = "open"`, `data.jid` (JID da conta), `data.pushName`. Só dispara se `Store.PushName` já existe.

**`PairSuccess`** — QR pareado com sucesso. `data` = `events.PairSuccess` + `data.status = "open"`, `data.jid`, `data.pushName` (se houver). Atualiza o JID da instância no banco.

**`TemporaryBan`** — ban temporário. Injeta `data.reason` (código do ban) e `data.expire`.

**`LoggedOut`** — logout (por outra sessão/WhatsApp). Injeta `data.reason` (motivo). **Despachado antes de matar o canal.** Também emitido no kill-channel com `data.reason = "Logged out"`.

**`ConnectFailure`** — falha de conexão. `data` = `events.ConnectFailure` (`Reason`) serializado. Marca instância desconectada.

**`Disconnected`** — websocket fechado pelo servidor. `data` = `events.Disconnected` serializado. Dispara **reconnect automático** da instância.

### Eventos de QR Code (categoria `QRCODE`)

**`QRCode`** — novo QR gerado. `data`:
```json
{ "qrcode": "data:image/png;base64,iVBOR...", "code": "<string do QR>",
  "count": 1, "maxCount": 5 }
```
`qrcode` = PNG em base64 (data URI); `code` = string bruta do QR; `count`/`maxCount` = contagem vs limite (`QRCODE_MAX_COUNT`, default **5**).

**`QRTimeout`** — QR expirou. `data` normalmente `{}`; na variante de **limite atingido**: `{ "reason": "Maximum QR code count (5) reached", "qrcount": N, "maxCount": 5, "forceLogout": true }`.

**`QRSuccess`** — listado no filtro `CallWebhook` e nos mapeamentos globais (categoria `QRCODE`), mas **nenhum `postMap["event"] = "QRSuccess"` existe no handler** → nunca é emitido/entregue. Confirmado no código (só há emissão de `QRCode` e `QRTimeout`).

### Eventos de chamada (categoria `CALL`)
`CallOffer` (chamada recebida — se `rejectCall` da instância, é **auto-rejeitada** e o evento **não** é enviado, opcionalmente mandando `msgRejectCall`), `CallAccept`, `CallTerminate`, `CallOfferNotice`, `CallRelayLatency`. `data` = a struct whatsmeow correspondente serializada (struct crua). Todas embutem `types.BasicCallMeta`: `From`, `Timestamp`, `CallCreator`, `CallCreatorAlt`, `CallID`, `GroupJID`; e um campo `Data` (`*waBinary.Node`, a stanza XML crua). Extras por tipo: `CallOffer`/`CallAccept` também embutem `types.CallRemoteMeta` (`RemotePlatform`, `RemoteVersion`); `CallOfferNotice` adiciona `Media` (`"audio"`/`"video"`) e `Type` (`"group"` p/ chamada em grupo); `CallTerminate` adiciona `Reason`.

### Eventos de label (categoria `LABEL`)
`LabelEdit` (cria/edita/deleta label; persiste no banco), `LabelAssociationChat`, `LabelAssociationMessage`. `data` = struct whatsmeow serializada (struct crua). Campos por tipo:
- `LabelEdit`: `Timestamp`, `LabelID` (string), `FromFullSync` (bool) e `Action` (`*LabelEditAction`, com `Name`, `Color`, `PredefinedID`, `Deleted` — o evolution-go lê `evt.Action.Name`/`.Color`/`.PredefinedID` para persistir a label).
- `LabelAssociationChat`: `JID`, `Timestamp`, `LabelID`, `FromFullSync` + `Action` (`*LabelAssociationAction`, campo `Labeled` bool).
- `LabelAssociationMessage`: idem + `MessageID` (string).

### Eventos de contato (categoria `CONTACT`)
`Contact` (info de contato atualizada), `PushName` (nome exibido mudou). `data` = struct whatsmeow serializada (struct crua). Campos:
- `Contact`: `JID`, `Timestamp`, `Action` (`*ContactAction`, com `FullName`, `FirstName`…), `FromFullSync` (bool).
- `PushName`: `JID`, `JIDAlt`, `Message` (`*types.MessageInfo` — a mensagem onde a mudança foi notada), `OldPushName`, `NewPushName`.

### Eventos de grupo (categoria `GROUP`)
`GroupInfo` (nome/descrição/participantes mudaram), `JoinedGroup` (bot entrou num grupo). `data` = struct whatsmeow serializada (struct crua). Campos:
- `GroupInfo`: `JID` (grupo), `Notify`, `Sender`/`SenderPN` (quem mudou), `Timestamp`, e os deltas (todos ponteiros/nil se não mudou): `Name`, `Topic`, `Locked`, `Announce`, `Ephemeral`, `MembershipApprovalMode`, `Delete`, `Link`/`Unlink`, `NewInviteLink`; mais `Join`/`Leave` (`[]JID` de entrantes/saídas), `Promote`/`Demote` (`[]JID`), `Suspended`/`Unsuspended` (bool), `JoinReason`, `PrevParticipantVersionID`/`ParticipantVersionID`.
- `JoinedGroup`: `Reason` (`"invite"` se via link), `Type` (`"new"` se recém-criado), `CreateKey`, `Sender`/`SenderPN`, `Notify` + embute `types.GroupInfo` completo (metadados do grupo: `JID`, `Name`, `Topic`, `Participants`, `OwnerJID`, `GroupCreated`…).

### Eventos de newsletter (categoria `NEWSLETTER`)
`NewsletterJoin`, `NewsletterLeave`. `data` = struct whatsmeow serializada (struct crua). ⚠️ **Exceção à regra PascalCase:** as structs de newsletter têm **json tags snake_case explícitas**, então saem em snake_case:
- `NewsletterJoin`: embute `types.NewsletterMetadata` → `id`, `state`, `thread_metadata` (com `name`, `description`, `subscribers_count`…), `viewer_metadata` (`mute`, `role`).
- `NewsletterLeave`: `id` (JID do canal), `role` (`subscriber`/`guest`/`admin`/`owner`).

---

## Interface `Producer` (contrato comum)

`pkg/events/interfaces/producer.go`:
```go
type Producer interface {
    Produce(queueName string, payload []byte, webhookUrl string, userID string) error
    CreateGlobalQueues() error
}
```
O 3º argumento (`webhookUrl` na assinatura) tem **semântica diferente por transporte**:

| Transporte | 3º arg recebe | Uso |
|-----------|---------------|-----|
| Webhook | `instance.Webhook` (URL) | URL por-instância (soma-se ao `WEBHOOK_URL` global) |
| RabbitMQ | `instance.RabbitmqEnable` (`enabled`/`global`) | Só publica se `global`/`enabled` |
| NATS | `instance.NatsEnable` (`enabled`/`global`) | Só publica se `enabled`/`global` |
| WebSocket | `instance.Id` (instanceID) | Roteia p/ cliente específico; 4º arg = token |

`CreateGlobalQueues()` só faz algo no **RabbitMQ** (pré-declara filas no boot); nos demais é no-op.

---

## Exemplo end-to-end

```bash
# .env do deploy
WEBHOOK_URL=https://api.exemplo.com/webhook-global
AMQP_URL=amqp://admin:senha@rabbitmq:5672/
AMQP_GLOBAL_ENABLED=true
AMQP_SPECIFIC_EVENTS=Message,Receipt,Connected   # PascalCase! (case-sensitive no match)
NATS_URL=nats://nats:4222
NATS_GLOBAL_ENABLED=true
NATS_GLOBAL_EVENTS=MESSAGE,CALL
EVENT_IGNORE_STATUS=true
WEBHOOKFILES=true
```

```bash
# conectar instância pedindo webhook próprio + rabbit + nats
curl -X POST {baseUrl}/instance/connect \
  -H "apikey: <token-da-instancia>" -H "Content-Type: application/json" \
  -d '{ "webhookUrl": "https://api.exemplo.com/webhook",
        "subscribe": ["MESSAGE","CALL","GROUP"],
        "rabbitmqEnabled": "enabled", "natsEnabled": "enabled",
        "websocketEnable": "disabled" }'
```
Ao chegar 1 mensagem, o evento `Message` sai por: webhook global, webhook da instância, fila RabbitMQ `message` (global) + fila `<id>.message` (instância), subject NATS `message`.

---

## Pegadinhas (resumo)

- **Não há rota `/webhook`.** Config de eventos vive na instância (`webhook`/`events`/`*Enable`).
- **Envelope real** = `{event, data, instanceToken, instanceId, instanceName}` — **não** `{event, instance, data}` da wiki. Dentro de `data`, chaves em **PascalCase** whatsmeow (`Info`, `Message`), não `key`/`message`.
- **WebSocket** manda `{queue, payload}` com `payload` = envelope **como string** (duplo parse).
- **NATS subject** = só `lowercase(event)` (ex. `message`), **não** `evolution.<inst>.message` como diz a wiki.
- **RabbitMQ**: fila global = `lowercase(event)`; fila por instância inclui o UUID (`<id>.<event>`). `AMQP_SPECIFIC_EVENTS` (minúsculo) **tem prioridade** sobre `AMQP_GLOBAL_EVENTS` (MAIÚSCULO).
- **`events` é CSV** de categorias, não array. Categoria inválida é silenciosamente descartada.
- **`GROUP`/`NEWSLETTER`** recebem mensagens de grupo/newsletter mesmo sem `MESSAGE`. **`ButtonClick`** sai com `BUTTON_CLICK` **ou** `MESSAGE`.
- **`SendMessage`/`SEND_MESSAGE`**: **é emitido**, mas **não** no `myEventHandler` — é despachado pelo próprio `sendService.SendMessage` (`send_service.go`) logo após enviar a mensagem, com o mesmo pipeline `CallWebhook`+`SendToGlobalQueues`. `data` = `{Info, Message, MessageContextInfo}` (mídia só em base64, nunca mediaUrl). Confirmado no código.
- **`OfflineSyncCompleted`** (emitido, mas sem `case` no filtro nem no `SendToGlobalQueues`) e **`QRSuccess`** (no filtro/mapa, mas **nunca emitido**): efetivamente **não são entregues** por nenhum transporte. Confirmado no código.
- **Webhook**: 5 retries × 30 s em qualquer não-2xx → **implemente idempotência** (chave: `data.Info.ID`). Sem HMAC.
- **`webhook = "disabled"`** ou vazio desliga o webhook por instância. Para NATS/WebSocket use `"enabled"` ou `"true"`. **Para RabbitMQ use `"enabled"`** (`"true"` abre o gate mas **não publica** — o producer só publica em `enabled`/`global`).
- **`AMQP_SPECIFIC_EVENTS` é case-sensitive e PascalCase** (`Message,Receipt`), NÃO minúsculo — o match usa `Find` com igualdade exata contra o `event` PascalCase. `AMQP_GLOBAL_EVENTS`/`NATS_GLOBAL_EVENTS` são **categorias MAIÚSCULAS** (`MESSAGE,CALL`).
- **Auto-reject de chamada**: com `rejectCall=true`, o `CallOffer` **não** é entregue (a chamada é rejeitada antes).
- **Mídia**: sem MinIO vem em `data.Message.base64`; com MinIO vem `data.Message.mediaUrl` + `mimetype`. `JPEGThumbnail` é sempre removido.

---

## Divergências doc ↔ código (registro)

1. **Envelope**: wiki = `{event, instance, data}` com `data.key`/`data.message` camelCase. Código = `{event, data, instanceToken, instanceId, instanceName}` com `data.Info`/`data.Message` PascalCase. **Código vence.**
2. **NATS subject**: wiki = `evolution.{instance}.{event}`. Código = `lowercase(event)` puro. **Código vence.**
3. **Nomes de campo do connect (DTO confirmado)**: o body é o `ConnectStruct` (`instance/service`), com json tags `webhookUrl`, `subscribe` (array → CSV `events`), `rabbitmqEnable`, `websocketEnable`, `natsEnable`, `immediate` (bool, **campo morto/nunca lido**) e `phone`. A wiki escrevia `rabbitmqEnabled`/`natsEnabled` (com "d") — **errado**. **Código vence.**
4. **Porta base**: a wiki usa `4000`; o `.env.example` da raiz usa `8080`. Não há default embutido no binário (ver [deploy-config.md](deploy-config.md)) — use o `SERVER_PORT`/porta do seu deploy.
5. **`GROUP_UPDATE`/`CALL`** como nomes de `event` na wiki não correspondem aos eventos reais (`GroupInfo`/`JoinedGroup`, `CallOffer`…). **Código vence.**

Ver também: [instances.md](instances.md) (create/connect e advanced settings), [messages.md](messages.md) (envio, botões/PIX que geram `ButtonClick`), [deploy-config.md](deploy-config.md) (MinIO/S3 e base64).
