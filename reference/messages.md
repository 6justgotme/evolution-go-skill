# Envio de mensagens padrão (`/send/*`)

Rotas de envio "simples" do Evolution GO: texto, link, mídia, enquete, sticker, localização,
contato e status/stories. Todas são **`POST`**, nível **Auth** (o `apikey` enviado é o **token da
própria instância** — por isso **não há `:instanceId` na URL**), e retornam o envelope padrão
**`{"message":"success","data":{...}}`** com HTTP **200** no sucesso.

Fonte (código = verdade): `pkg/sendMessage/handler/send_handler.go`, `pkg/sendMessage/service/send_service.go`,
`pkg/utils/utils.go`. Complemento: `docs/wiki/guias-api/api-messages.md`.

> ⚠️ **Botões, listas, carrossel e resultados de enquete NÃO estão aqui** — vão para
> [interactive.md](interactive.md). Enquete de **criação** (`/send/poll`) fica **neste arquivo**.

## Autenticação e envelope (recapitulando)

- Header **único**: `apikey: <token-da-instância>`. Falha → **401** `{"error":"not authorized"}`.
- Sucesso: **200** `{"message":"success","data": <MessageSendStruct>}`.
- Erro de validação/handler: **400/500** `{"error":"<mensagem>"}` — **string única**, NÃO array (≠ evolution-api Node).
- Se não houver sessão ativa: erro `no active session found` / `client disconnected` (o serviço tenta
  reconectar automaticamente; texto/link/mídia/enquete têm **retry** interno de até 3 tentativas).

## Campos comuns (quase todas as rotas)

Confirmados nas structs Go (`TextStruct`, `LinkStruct`, `MediaStruct`, `PollStruct`, `StickerStruct`,
`LocationStruct`, `ContactStruct`). **Exceção:** `/send/status/text` e `/send/status/media` só têm
os campos próprios (ver seção Status) — **não** aceitam `number`, `delay`, `quoted`, menções.

| Campo (json tag) | Tipo | Obrig.? | Default | Descrição |
|---|---|---|---|---|
| `number` | string \| string[] | **sim** | — | Destino. O middleware aceita **string OU array de strings**; as structs Go (`TextStruct` etc.) tipam `Number` como `string`, então na prática mande **string única** aqui — o suporte a array vive no middleware, não no handler. Aceita `5511999999999`, `…@s.whatsapp.net`, `…@g.us`, `…@lid`, `…@newsletter`. **Presente e vazio (`""`)** → o middleware `ValidateNumberFieldWithFormatJid` aborta antes do handler com 400 `number is required and cannot be empty`. **Ausente** (chave não enviada) → o middleware ignora e o **handler** responde 400 `phone number is required`. Array vazio → 400 `number array cannot be empty`. |
| `id` | string | não | gerado | ID customizado da mensagem. Se vazio, o servidor gera via `GenerateMessageID()`. |
| `delay` | int32 | não | `0` | ms de presença "digitando/gravando" **antes** de enviar (ver seção Delay). |
| `mentionedJid` | string[] | não | — | JIDs a mencionar (formato `…@s.whatsapp.net`). **Só aplica em grupo.** |
| `mentionAll` | bool | não | `false` | Menciona **todos** os participantes do grupo (busca via `GetGroupInfo`). **Só aplica em grupo.** |
| `formatJid` | bool (ponteiro) | não | `true` | `false` = envia `number` **cru**, sem normalizar/validar JID (ver seção formatJid). |
| `quoted` | object | não | — | Responder/citar. Sub-campos: `messageId`, `participant` (ver seção Quoted). |

> ⚠️ **`mentionedJid` é array de strings** (`["...@s.whatsapp.net"]`), apesar de a wiki mostrar
> um exemplo com string única. No JSON o campo é `[]string` (`json:"mentionedJid"`). No **multipart**
> de `/send/media` aceita `mentionedJid=x&mentionedJid=y` **ou** um único `mentionedJid=x,y` (CSV).

### `quoted` (responder / citar)

```json
"quoted": { "messageId": "3EB0C5A277F7F9B6C599", "participant": "5511999999999@s.whatsapp.net" }
```
- Sub-campos: **`messageId`** (json `messageId`) e **`participant`** (json `participant`).
- **Regra real do código:** o `ContextInfo` só é aplicado quando **`quoted.messageId` != ""** (`if data.Quoted.MessageID != ""`).
  Ou seja, o que "liga" a citação é **`messageId`**. Se você mandar `participant` **sem** `messageId`, a citação é
  simplesmente **ignorada** (não dá erro). Se mandar `messageId` **sem** `participant`, o `Participant` do
  `ContextInfo` vai como string vazia (sem erro). **Na prática: envie sempre os dois** para a resposta ficar
  corretamente atribuída ao autor citado.
- **Confirmado no código:** as mensagens `missing Participant in ContextInfo` / `missing StanzaId in ContextInfo`
  existem em `validateMessageFields` (send_service.go), mas o fluxo de envio chama
  `validateAndCheckUserExists(data.Number, data.FormatJid, &data.Quoted.MessageID, &data.Quoted.MessageID, instance)`
  passando o **mesmo** ponteiro (`&data.Quoted.MessageID`) para os dois parâmetros `messageID` e `participant` —
  ambos são o endereço de um campo de struct, logo **nunca são `nil`** —, então os checks
  `if messageID != nil { if participant == nil ... }` **jamais disparam** por aqui. Você não verá esses erros no envio.
- Suportado em: texto, link, imagem, vídeo, ptv, áudio, documento, enquete, sticker, localização, contato.

### Menções (mentions)

- Para o "@" aparecer no texto, inclua `@5531999999999` **no `text`** *e* liste o JID em
  `mentionedJid: ["5531999999999@s.whatsapp.net"]`.
- `mentionAll: true` menciona todos do grupo (o servidor busca os participantes sozinho).
- **Menções só funcionam em grupo** (`@g.us`): o preenchimento de `MentionedJID`/`MentionAll` no
  `ContextInfo` está dentro do bloco `if isGroup && !isNewsletter`. Em chat 1:1 os campos são ignorados.

### Delay (presença de "digitando")

- Se `delay > 0`, o serviço envia presença `composing` (digitando), aguarda `delay` ms, depois `paused`,
  e só então envia. Para `AudioMessage` a presença sai como **"gravando áudio"** (media=`audio`).
- Valor em **milissegundos**.

### `formatJid` (enviar número cru)

- Default **`true`**: o `number` passa por `utils.CreateJID` (limpa espaços/`+`/`()`, aplica regras de
  BR/MX/AR, vira `…@s.whatsapp.net`; 18+ dígitos ou hífen+24 vira `…@g.us`).
- `formatJid: false`: usa o `number` exatamente como veio — útil para `@lid`, newsletter, JIDs já prontos.
- **Verificação extra de existência:** se `CHECK_USER_EXISTS` estiver ligado no deploy, o servidor faz
  `IsOnWhatsApp` antes de enviar (pulado para `@g.us`, `@broadcast`, `@newsletter`, `@lid`). Número não
  registrado → erro `number <x> is not registered on WhatsApp`. Se a checagem falhar por rede, o envio segue.

## Resposta de sucesso (formato do `data`)

`data` é o `MessageSendStruct` serializado: `Info` (contém `ID`, `ServerID`, `Timestamp`, `Type`,
`Chat`, `IsFromMe`…), `Message` (o protobuf `waE2E.Message` enviado) e `MessageContextInfo`.
Exemplo enxuto:

```json
{
  "message": "success",
  "data": {
    "Info": {
      "ID": "3EB0C5A277F7F9B6C599",
      "ServerID": 12345,
      "Timestamp": "2026-07-01T10:30:00Z",
      "Type": "ExtendedTextMessage"
    }
  }
}
```
O campo `Info.Type` identifica o tipo do protobuf: `ExtendedTextMessage` (texto/link), `ImageMessage`,
`VideoMessage`, `AudioMessage`, `DocumentMessage`, `PtvMessage`, `PollCreationMessage`, `StickerMessage`,
`LocationMessage`, `ContactMessage`, `StatusTextMessage`.

---

## Mapa de rotas cobertas aqui

| Ação | Rota | JID middleware | Corpo (struct) |
|---|---|---|---|
| Texto | `POST /send/text` | `ValidateNumberFieldWithFormatJid` | `TextStruct` |
| Link (preview) | `POST /send/link` | `ValidateNumberFieldWithFormatJid` | `LinkStruct` |
| Mídia | `POST /send/media` | `ValidateNumberFieldWithFormatJid` | `MediaStruct` (JSON **ou** multipart) |
| Enquete | `POST /send/poll` | `ValidateNumberFieldWithFormatJid` | `PollStruct` |
| Sticker | `POST /send/sticker` | `ValidateNumberFieldWithFormatJid` | `StickerStruct` |
| Localização | `POST /send/location` | `ValidateNumberFieldWithFormatJid` | `LocationStruct` |
| Contato | `POST /send/contact` | **`ValidateContactFields`** | `ContactStruct` |
| Status texto | `POST /send/status/text` | **nenhum** (status@broadcast) | `StatusTextStruct` |
| Status mídia | `POST /send/status/media` | **nenhum** (status@broadcast) | `StatusMediaStruct` (JSON **ou** multipart) |

---

## `POST /send/text` — texto

Struct `TextStruct`. Obrigatórios: **`number`**, **`text`**.
Erros: `number` vazio → 400 `phone number is required`; `text` vazio → 400 `message body is required`.
Enviado como `ExtendedTextMessage` (não `Conversation`).

| Campo | Tipo | Obrig.? | Descrição |
|---|---|---|---|
| `number` | string | sim | destino |
| `text` | string | sim | corpo da mensagem |
| `id`, `delay`, `mentionedJid`, `mentionAll`, `formatJid`, `quoted` | — | não | comuns (ver acima) |

```bash
curl -X POST {baseUrl}/send/text \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{
    "number": "5511999999999",
    "text": "Olá! Como posso ajudar?",
    "delay": 1000,
    "quoted": { "messageId": "3EB0C5A2...", "participant": "5511999999999@s.whatsapp.net" }
  }'
```
```json
{ "message": "success", "data": { "Info": { "ID": "3EB0C5A277F7F9B6C599", "Type": "ExtendedTextMessage" } } }
```

---

## `POST /send/link` — mensagem com preview de link

Struct `LinkStruct`. Obrigatórios: **`number`**, **`text`** (mesmos erros do `/send/text`).

| Campo | Tipo | Obrig.? | Descrição |
|---|---|---|---|
| `number` | string | sim | destino |
| `text` | string | sim | texto contendo (ou não) a URL |
| `title` | string | não | título do card. **Auto-extraído** se houver URL no `text` |
| `url` | string | não | URL do link |
| `description` | string | não | descrição do card. **Auto-extraída** |
| `imgUrl` | string | não | thumbnail do preview (baixada e embutida como JPEG) |
| comuns | — | não | `id`, `delay`, `mentionedJid`, `mentionAll`, `formatJid`, `quoted` |

> **Auto-preview:** o servidor procura a **primeira URL** dentro de `text` (regex) e, se achar, baixa os
> metadados Open Graph (`fetchLinkMetadata`) e **sobrescreve** `title`/`description`/`imgUrl` com o que
> encontrar. Ou seja: se o `text` tem uma URL, os campos manuais são ignorados. `PreviewType` sai como `VIDEO`.
> Também é enviado como `ExtendedTextMessage`.

```bash
curl -X POST {baseUrl}/send/link \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "text": "Confira: https://exemplo.com/artigo" }'
```

---

## `POST /send/media` — imagem / vídeo / áudio / documento

Struct `MediaStruct`. Aceita **JSON** (URL ou base64) **ou** `multipart/form-data` (upload de arquivo binário).
O handler escolhe o caminho pelo `Content-Type`.

### Campos (json tag / form field)

| Campo JSON | Form field | Tipo | Obrig.? | Descrição |
|---|---|---|---|---|
| `number` | `number` | string | **sim** | destino. Vazio → 400 `phone number is required` |
| `type` | `type` | string | **sim** | `image` \| `video` \| `audio` \| `document` \| `ptv`. Vazio → 400 `media type is required` |
| `url` | — | string | **sim (JSON)** | **URL http(s)** OU **base64 puro** (sem prefixo `data:`). Vazio → 400 `URL is required` |
| — | `file` | binary | **sim (multipart)** | arquivo binário. Ausente → 400 `file is required` |
| `caption` | `caption` | string | não | legenda (imagem/vídeo/documento) |
| `filename` | `filename` | string | não | nome do arquivo — **relevante para `document`** |
| comuns | idem | — | não | `id`, `delay`, `mentionedJid`, `mentionAll`, `formatJid`, `quoted.messageId`, `quoted.participant` |

> ⚠️ **O campo do JSON é `url`, não `media`** (≠ evolution-api Node, que usa `media`+`mediatype`).
> Aqui: `type` (não `mediatype`) e `url` (não `media`).

### URL vs base64 vs multipart (como o servidor decide)

- **JSON com `url` começando por `http://`/`https://`** → baixa a mídia e faz upload (`SendMediaUrl`).
- **JSON com `url` que NÃO começa por http** → trata como **base64** e decodifica (`SendMediaFile`).
  Base64 inválido → 400 `invalid base64 encoding`.
- **`multipart/form-data`** → lê `file` binário e faz upload (`SendMediaFile`).

### Regras de formato por `type` (validadas via MIME real do arquivo)

| `type` | Formatos aceitos | Observações |
|---|---|---|
| `image` | `image/jpeg`, `image/png`, `image/webp` | WebP é reetiquetado como `image/jpeg`. Outro MIME → erro `Invalid file format: '<mime>'. Only 'image/jpeg', 'image/png' and 'image/webp' are accepted` |
| `video` | `video/mp4` | Só MP4. Por URL: `.mp4` no fim força `video/mp4` |
| `audio` | qualquer | **Convertido para Opus/OGG automaticamente** e enviado como **PTT** (bolinha de voz). Ver abaixo |
| `document` | qualquer | Se tiver `caption`, é embrulhado como `DocumentWithCaptionMessage`. `filename` recomendado |
| `ptv` | `video/mp4` | Vídeo redondo (PTV). MIME MP4 obrigatório. **Só funciona via `url` http(s)** — ver aviso abaixo |

> ⚠️ **`ptv` só por URL http(s).** No caminho de **URL** (`SendMediaUrl`) o `switch` de validação tem
> `case "video", "ptv"`. Mas no caminho de **base64/multipart** (`SendMediaFile`) o `switch` de validação **não
> tem `case "ptv"`** → cai no `default` e retorna erro **`invalid media type`**. Portanto: para PTV, use
> `url` com um `.mp4` público; base64/arquivo **não** funciona.

> **Áudio → sempre PTT.** Ao usar `type: "audio"`, o servidor transcodifica para `audio/ogg; codecs=opus`
> (via **ffmpeg** local, ou API externa se `API_AUDIO_CONVERTER`/`API_AUDIO_CONVERTER_KEY` estiverem
> configurados) e marca `PTT: true`. **Não existe rota `/send/audio` separada nem flag `ptt`** — mande
> por `/send/media` com `type: "audio"`. A duração é medida na conversão.

> ⚠️ **Newsletter/canal (`@newsletter`):** upload sai **sem criptografia** (`UploadNewsletter`) e usa
> `MediaHandle`. **`document` NÃO é suportado em canal** → erro `documentos não são suportados em canais
> do WhatsApp. Use imagem, vídeo, áudio ou enquete`.

```bash
# JSON por URL
curl -X POST {baseUrl}/send/media \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "type": "image",
        "url": "https://exemplo.com/imagem.jpg", "caption": "Legenda de exemplo" }'

# multipart (arquivo binário)
curl -X POST {baseUrl}/send/media \
  -H "apikey: {apikey}" \
  -F "number=5511999999999" -F "type=image" -F "caption=Foto" \
  -F "file=@/caminho/imagem.jpg"

# áudio PTT (vira bolinha de voz)
curl -X POST {baseUrl}/send/media \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "type": "audio", "url": "https://exemplo.com/voz.mp3" }'

# documento com nome
curl -X POST {baseUrl}/send/media \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "type": "document",
        "url": "https://exemplo.com/nota.pdf", "filename": "nota-fiscal.pdf", "caption": "Segue" }'
```
```json
{ "message": "success", "data": { "Info": { "ID": "3EB0C5A2...", "Type": "ImageMessage" } } }
```

---

## `POST /send/poll` — enquete (criação)

Struct `PollStruct`. Obrigatórios: **`number`**, **`question`**, **`options`** (≥ 2).
Erros: `number` vazio → `phone number is required`; `question` vazio → `question is required`;
menos de 2 opções → `minimum 2 options are required`.

| Campo | Tipo | Obrig.? | Descrição |
|---|---|---|---|
| `number` | string | sim | destino |
| `question` | string | sim | pergunta |
| `options` | string[] | sim (≥2) | opções da enquete |
| `maxAnswer` | int | não | quantas opções o usuário pode marcar (1 = escolha única) |
| comuns | — | não | `id`, `delay`, `mentionedJid`, `mentionAll`, `formatJid`, `quoted` |

> ⚠️ O campo do JSON é **`options`** (array) e **`maxAnswer`** (int) — não confundir com o
> `values`/`selectableCount` da evolution-api Node. Enviado como `PollCreationMessage`.

```bash
curl -X POST {baseUrl}/send/poll \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "question": "Qual opção você prefere?",
        "maxAnswer": 1, "options": ["Opção A", "Opção B", "Opção C"] }'
```

---

## `POST /send/sticker` — figurinha

Struct `StickerStruct`. Obrigatórios: **`number`**, **`sticker`**.
Erros: `number` vazio → `phone number is required`; `sticker` vazio → `sticker is required`.

| Campo | Tipo | Obrig.? | Descrição |
|---|---|---|---|
| `number` | string | sim | destino |
| `sticker` | string | sim | **URL http(s)** de imagem (convertida para WebP no servidor) |
| comuns | — | não | `id`, `delay`, `mentionedJid`, `mentionAll`, `formatJid`, `quoted` |

> ⚠️ **`sticker` só aceita URL** (`http…`). O código exige `strings.HasPrefix(data.Sticker, "http")`;
> qualquer outra coisa (inclusive base64) → erro **`invalid sticker URL`**. A imagem é baixada e
> convertida para WebP (qualidade 80). Diferente de `/send/media`, o sticker **não** tem retry interno.

```bash
curl -X POST {baseUrl}/send/sticker \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "sticker": "https://exemplo.com/figurinha.png" }'
```

---

## `POST /send/location` — localização

Struct `LocationStruct`. Obrigatórios: **`number`**, **`latitude`**, **`longitude`**, **`address`**, **`name`**.

| Campo | Tipo | Obrig.? | Descrição |
|---|---|---|---|
| `number` | string | sim | destino |
| `latitude` | float64 | sim | latitude. **`0` é tratado como ausente** → 400 `latitude is required` |
| `longitude` | float64 | sim | longitude. **`0` → 400 `longitude is required`** |
| `address` | string | sim | endereço. Vazio → 400 `address is required` |
| `name` | string | sim | nome do local. Vazio → 400 `name is required` |
| comuns | — | não | `id`, `delay`, `mentionedJid`, `mentionAll`, `formatJid`, `quoted` |

> ⚠️ **Latitude/longitude `0` = inválido.** A validação é `data.Latitude == 0` / `== 0`, então o
> ponto exato `(0,0)` não pode ser enviado (limitação da fonte). Enviado como `LocationMessage`.

```bash
curl -X POST {baseUrl}/send/location \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "name": "Teatro Municipal",
        "address": "Praça Ramos de Azevedo, São Paulo",
        "latitude": -23.5454614, "longitude": -46.6369813 }'
```

---

## `POST /send/contact` — cartão de contato (vCard)

Struct `ContactStruct`. Middleware de JID = **`ValidateContactFields`** (diferente das demais).
Obrigatórios: **`number`**, **`vcard.phone`**, **`vcard.fullName`**.
Erros: `number` vazio → `phone number is required`; `vcard.phone` vazio → `contact phone number is required`;
`vcard.fullName` vazio → `contact full name is required`.

O `vcard` é a struct `utils.VCardStruct` (só **3 campos**):

| Campo | json tag | Tipo | Obrig.? | Descrição |
|---|---|---|---|---|
| Nome completo | `vcard.fullName` | string | sim | nome exibido / `FN` do vCard |
| Telefone | `vcard.phone` | string | sim | número; vira `TEL;waid=<phone>:<phone>` |
| Organização | `vcard.organization` | string | não | `ORG` do vCard |

> ⚠️ **Só existem esses 3 campos no vCard** (`fullName`, `phone`, `organization`). Campos como `email`,
> `url`, `wuid` da evolution-api Node **não existem aqui** e são ignorados. O contato é **único** (não é
> array — ≠ Node, onde `contact` é lista). vCard gerado (`GenerateVC`):
> ```
> BEGIN:VCARD
> VERSION:3.0
> FN:<fullName>
> ORG:<organization>;
> TEL;type=CELL;type=VOICE;waid=<phone>:<phone>
> END:VCARD
> ```

```bash
curl -X POST {baseUrl}/send/contact \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999",
        "vcard": { "fullName": "Maria Santos", "phone": "5511777777777", "organization": "Exemplo LTDA" } }'
```

---

## Status / stories (`status@broadcast`)

Ambas as rotas **não têm** middleware de JID (o destino é fixo `status@broadcast`, gerado internamente
via `types.NewJID("status","broadcast")`). **Não aceitam** `number`, `delay`, `quoted` nem menções.

### `POST /send/status/text` — status de texto

Struct `StatusTextStruct`. **Único campo obrigatório: `text`.**
Erro: `text` vazio → 400 `text is required`.

| Campo | Tipo | Obrig.? | Descrição |
|---|---|---|---|
| `text` | string | **sim** | conteúdo do status (enviado como `ExtendedTextMessage`) |
| `id` | string | não | ID customizado; se vazio, gerado |

> ⚠️ **Só `text` e `id`.** **Não existem** `backgroundColor`, `font`, `allContacts`, `statusJidList`
> aqui (≠ evolution-api Node). É status de texto simples, sem cor de fundo nem fonte configurável.
> Dispara webhook interno de status (`type=text`). `Info.Type` = `StatusTextMessage`.

```bash
curl -X POST {baseUrl}/send/status/text \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "text": "Meu status de hoje!" }'
```

### `POST /send/status/media` — status de imagem/vídeo

Struct `StatusMediaStruct`. Aceita **JSON (URL)** ou **`multipart/form-data` (arquivo)**.
Obrigatórios: **`type`** (`image`|`video`) e **`url`** (no modo JSON) ou **`file`** (no modo multipart).

| Campo JSON | Form field | Tipo | Obrig.? | Descrição |
|---|---|---|---|---|
| `type` | `type` | string | **sim** | `image` **ou** `video`. Outro valor → 400 `type must be 'image' or 'video'` |
| `url` | — | string | **sim (JSON)** | URL http(s) da mídia. Vazio → 400 `url is required` |
| — | `file` | binary | **sim (multipart)** | arquivo. Ausente → 400 `file is required` |
| `caption` | `caption` | string | não | legenda |
| `id` | `id` | string | não | ID customizado |

> ⚠️ **Status de mídia aceita SÓ `image` e `video`** (não áudio, não documento) — apesar de o comentário
> Swagger citar "image or video". Formatos: imagem `jpeg/png/webp` (webp→jpeg), vídeo `mp4`. Mesmos
> erros de formato do `/send/media`.

```bash
# JSON por URL
curl -X POST {baseUrl}/send/status/media \
  -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "type": "image", "url": "https://exemplo.com/foto.jpg", "caption": "Novidade!" }'

# multipart (arquivo)
curl -X POST {baseUrl}/send/status/media \
  -H "apikey: {apikey}" \
  -F "type=video" -F "caption=Bastidores" -F "file=@/caminho/video.mp4"
```

---

## Pegadinhas (resumo)

- **`apikey` = token da instância**, não a global. Rotas de envio **não** têm `:instanceId` na URL.
- Sucesso é **HTTP 200** (não 201). Erro é **string** em `{"error":"..."}`, nunca array.
- Mídia usa **`type`** + **`url`** (não `mediatype`/`media`). `url` sem `http` = **base64**.
- **Áudio vira PTT** obrigatoriamente (`type:"audio"`); não há rota de áudio nem flag `ptt`.
- **Sticker só por URL** — base64 → `invalid sticker URL`.
- **Localização `(0,0)` é impossível** (lat/long `0` são tratados como ausentes).
- **Contato:** vCard com só 3 campos (`fullName`/`phone`/`organization`); é **objeto único**, não array.
- **Status texto** não tem cor/fonte/lista de contatos; **status mídia** só image/video.
- **`quoted`:** enviar `messageId` e `participant` **juntos** (um sem o outro → erro).
- **Menções só em grupo** (`@g.us`).
- **Newsletter:** `document` bloqueado; upload sem criptografia + `MediaHandle`.
