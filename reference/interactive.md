# Mensagens interativas (`/send/button`, `/send/list`, `/send/carousel`) + resultados de enquete

Botões (reply/copy/url/call/pix), listas single-select, carrossel de cards e o agregado de
votos de enquete. Fonte: `pkg/sendMessage/service/send_service.go` (structs + validação),
`pkg/sendMessage/handler/send_handler.go` (handlers), `pkg/poll/*` (enquete) e a wiki
`docs/wiki/guias-api/api-interactive.md`. **O código Go é a verdade; onde a wiki divergir, vale o código.**

> 🆕 **0.7.2:** suporte adicional a **mídia em mensagens de botão** (header com imagem/vídeo/documento no
> `/send/button`). Detalhe exato dos campos: confirmar no `send_service.go` da 0.7.2 / testar ao vivo.

## Rotas cobertas neste arquivo

| Método | Path | Auth | JID middleware | Handler |
|--------|------|------|----------------|---------|
| POST | `/send/button` | **Auth** (token da instância) | `ValidateNumberFieldWithFormatJid` | `SendButton` |
| POST | `/send/list` | **Auth** | — (nenhum) | `SendList` |
| POST | `/send/carousel` | **Auth** | — (nenhum) | `SendCarousel` |
| GET | `/polls/:pollMessageId/results` | **Auth** | — (nenhum) | `GetPollResults` |

> **Auth = token da própria instância.** Como todas usam `Auth` (não `AuthAdmin`), o `apikey`
> enviado é o **token da instância**, e por isso **não há `:instanceId` na URL** de envio — a
> instância sai do token (ver `SKILL.md`). Falha de auth → **401** `{"error":"not authorized"}`.

> **Sucesso = HTTP 200** com envelope `{"message":"success","data":{...}}` (NÃO 201 como na
> evolution-api Node). Erro de validação → **400** `{"error":"<mensagem>"}` (string única, não array).

---

## `POST /send/button` — botões (reply/copy/url/call/pix)

Auth. Middleware de número: **`ValidateNumberFieldWithFormatJid`** (só esta rota entre as três
tem validação de JID — respeita a flag `formatJid`; quando `false`, o número vai cru).

### Body — `ButtonStruct`

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|--------------|------|-------------|---------|-----------|
| `number` | string | **sim** | — | Destino. Vazio → 400 `phone number is required`. |
| `title` | string | **sim** | — | Cabeçalho (negrito). Vazio → 400 `title is required`. |
| `description` | string | **sim** | — | Corpo da mensagem. Vazio → 400 `description is required`. |
| `footer` | string | **sim** | — | Rodapé. Vazio → 400 `footer is required`. |
| `buttons` | `Button[]` | **sim** | — | Array de botões (ver `Button` + regras). |
| `delay` | int32 | não | 0 | ms de "digitando" antes de enviar. |
| `mentionedJid` | string[] | não | — | No struct, mas **`SendButton` não aplica menções** ao corpo (sem efeito prático). |
| `mentionAll` | bool | não | false | No struct, mas **sem efeito** em `SendButton`. |
| `formatJid` | bool (ptr) | não | true | `false` = não formata/valida o `number` (respeitado por `SendButton`). |
| `quoted` | `QuotedStruct` | não | — | Responder (`messageId` + `participant`); usado no `MessageContextInfo` da resposta. |

> A wiki lista `title`/`footer` como "opcionais", mas o **handler exige `title`, `description`
> e `footer` não-vazios** (4 checks de 400). **Vale o código: os quatro são obrigatórios.**
> Divergência extra: a wiki avisa "não enviar footer vazio" (compat. iOS) — coerente com o check.

### `Button` (item de `buttons[]`)

`type` ∈ `reply` | `copy` | `url` | `call` | `pix` (minúsculo). Campos condicionais por tipo:

| `type` | Campos usados | Obrigatórios | Observação |
|--------|---------------|--------------|------------|
| `reply` | `displayText`, `id` | ambos | resposta rápida; `id` volta no `BUTTON_CLICK`. |
| `copy` | `displayText`, `copyCode` | ambos | `copyCode` = texto copiado p/ área de transferência. |
| `url` | `displayText`, `url` | ambos | abre link (vai como `url` + `merchant_url`). |
| `call` | `displayText`, `phoneNumber` | ambos | disca `phoneNumber` (E.164). |
| `pix` | `currency`, `name`, `keyType`, `key` | os 4 | `displayText` é **ignorado** no pix. |

Campos JSON exatos do `Button`: `type`, `displayText`, `id`, `copyCode`, `url`, `phoneNumber`,
`currency`, `name`, `keyType`, `key`.

`keyType` (pix) ∈ `phone` | `email` | `cpf` | `cnpj` | `random`. O servidor mapeia para o
protocolo via `mapKeyType`: `phone→PHONE`, `email→EMAIL`, `cpf→CPF`, `cnpj→CNPJ`, **`random→EVP`**.

> **PEGADINHA — `keyType` é minúsculo.** `mapKeyType` só reconhece os valores **em minúsculo**;
> qualquer outra coisa (ex.: `"CNPJ"`, `"CPF"` como nos exemplos da wiki) cai no `default` e é
> enviada **crua** ao WhatsApp — o pix pode não renderizar. **Vale o código: use `cnpj`, `cpf`,
> `random`… em minúsculo.** (A wiki mostra `"keyType": "CNPJ"` — divergência; ignore.)

### Regras de validação DO SERVIDOR (retornam 500 com a mensagem no `error`)

1. **Até 3 `reply`** por mensagem. Acima → `máximo de 3 botões do tipo 'reply' permitidos`.
2. **`reply` não mistura com outros tipos.** Se houver `reply` + qualquer `copy`/`url`/`call`/`pix`
   → `botões do tipo 'reply' não podem ser misturados com outros tipos`.
3. **`pix` deve ser o ÚNICO botão.** Se `pix` + qualquer outro (`len(buttons) > 1`) →
   `botão do tipo 'pix' não pode ser combinado com outros botões`.

> Estes 3 erros voltam com **HTTP 500** (`SendButton` do service devolve `error`, e o handler
> mapeia **qualquer** erro do service para `http.StatusInternalServerError`) — não 400. Confirmado
> em `send_handler.go`: só os checks feitos no próprio handler (número/campo vazio) retornam 400;
> tudo que vem do service (incluindo estas regras de botão) vira 500. Se quiser tratá-los como
> validação (400) no seu lado, filtre pela string do `error`.

### PEGADINHA de renderização (NÃO validada no servidor)

O servidor **permite** misturar `reply` com CTA? Não — a regra 2 já barra. Mas **misturar CTAs
entre si é permitido pelo servidor** e, mesmo assim, há um limite prático do WhatsApp Web:

- **Misturar `reply` com CTA (`copy`/`url`/`call`) deixa a mensagem INVISÍVEL no WhatsApp Web.**
  (Aqui a regra 2 do servidor já impede — mas o mesmo vale no carrossel, onde NÃO é barrado.)
- **Combinações seguras:** só-`reply` (até 3) **OU** CTAs agrupados (`copy` + `url` + `call`).

### Exemplos curl

**Só reply (até 3):**
```bash
curl -X POST {baseUrl}/send/button -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "title": "Escolha uma opção",
  "description": "Selecione uma opção abaixo:",
  "footer": "Evolution GO",
  "buttons": [
    {"type": "reply", "displayText": "Opção 1", "id": "opcao_1"},
    {"type": "reply", "displayText": "Opção 2", "id": "opcao_2"},
    {"type": "reply", "displayText": "Opção 3", "id": "opcao_3"}
  ]
}'
```

**CTAs agrupados (url + call + copy):**
```bash
curl -X POST {baseUrl}/send/button -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "title": "Ações de exemplo",
  "description": "Selecione uma ação:",
  "footer": "Evolution GO",
  "buttons": [
    {"type": "url",  "displayText": "Abrir site", "url": "https://exemplo.com"},
    {"type": "call", "displayText": "Ligar",        "phoneNumber": "+5511999999999"},
    {"type": "copy", "displayText": "Copiar código",  "copyCode": "CODIGO123"}
  ]
}'
```

**PIX (sozinho, `keyType` minúsculo):**
```bash
curl -X POST {baseUrl}/send/button -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "title": "Pagamento PIX",
  "description": "Realize o pagamento via PIX:",
  "footer": "Evolution GO",
  "buttons": [
    {"type": "pix", "currency": "BRL", "name": "Exemplo LTDA", "keyType": "cnpj", "key": "12345678000199"}
  ]
}'
```

### Resposta (200)
```json
{
  "message": "success",
  "data": {
    "Info": {
      "ID": "3EB034D434158AD2CC0B9A",
      "Chat": "5511999999999@s.whatsapp.net",
      "Type": "ButtonMessage",
      "Timestamp": "2026-04-01T17:54:09Z"
    }
  }
}
```
(O `data` é um `MessageSendStruct` — struct com exatamente 3 campos: `Info types.MessageInfo`,
`Message *waE2E.Message` e `MessageContextInfo *waE2E.ContextInfo`. Na resposta JSON, `Message` e
`MessageContextInfo` costumam vir `null` no envio; o útil é o `Info` do whatsmeow, como no exemplo.)

---

## `POST /send/list` — lista single-select (ListMessage legado)

Auth. **Sem middleware de JID** (o `number` NÃO passa por `ValidateNumberFieldWithFormatJid`).
O service `SendList` formata o número **internamente** (via `validateAndCheckUserExists`, default
formatar = true). **ATENÇÃO:** `SendList` só repassa `number` e `delay` ao envio interno — os campos
`formatJid`, `quoted`, `mentionedJid` e `mentionAll` do `ListStruct` **existem no struct mas são
IGNORADOS** por esta rota (não são forwardados). Ou seja: em `/send/list` você não consegue
desligar a formatação, nem responder (quote), nem mencionar. (Já em `/send/carousel` o `quoted`
funciona.)

Renderiza como menu single-select via **`ListMessage` legado** (sem wrapper `ViewOnceMessage`),
compatível com iOS, Android e WhatsApp Web.

### Body — `ListStruct`

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|--------------|------|-------------|---------|-----------|
| `number` | string | **sim** | — | Destino. Vazio → 400 `phone number is required`. |
| `title` | string | **sim** | — | Cabeçalho. Vazio → 400 `title is required`. |
| `description` | string | **sim** | — | Corpo. Vazio → 400 `description is required`. |
| `footerText` | string | **sim** | — | Rodapé. Vazio → 400 `footer is required`. |
| `buttonText` | string | **sim** | `"Ver Menu"` | Rótulo do botão que abre a lista. Vazio → 400 `button text is required`. |
| `sections` | `Section[]` | **sim** | — | Seções com rows (ver abaixo). |
| `delay` | int32 | não | 0 | ms de "digitando". |
| `mentionedJid` | string[] | não | — | **IGNORADO** por `SendList` (não forwardado). |
| `mentionAll` | bool | não | false | **IGNORADO** por `SendList` (não forwardado). |
| `formatJid` | bool (ptr) | não | true | Presente no struct mas **IGNORADO** por `SendList`; o service sempre formata internamente. |
| `quoted` | `QuotedStruct` | não | — | **IGNORADO** por `SendList` (não forwardado; use carrossel se precisar responder). |

> **`buttonText` — divergência handler × service.** O **handler** rejeita `buttonText` vazio
> com 400 (`button text is required`). O **service** teria um fallback para `"Ver Menu"` quando
> vazio, mas o handler barra antes. **Na prática: `buttonText` é obrigatório** (o fallback só
> valeria se o handler não checasse). **Vale o código do handler.**

> **`footerText` (json tag real), não `footer`.** No `/send/button` o campo é `footer`; aqui é
> **`footerText`**. Não troque. É obrigatório (handler barra vazio).

### `Section` e `Row`

**`Section`**: `title` (string, opcional — separador de grupo), `rows` (`Row[]`, obrigatório).

**`Row`**:

| Campo (json) | Tipo | Obrigatório | Descrição |
|--------------|------|-------------|-----------|
| `title` | string | sim | Rótulo principal da opção. |
| `description` | string | não | Linha secundária abaixo do título. |
| `rowId` | string | não | Payload retornado no clique. **Se vazio, o servidor gera fallback** `row_<i>_<n>`. |

> A wiki marca `rowId` como obrigatório, mas o **código gera um fallback** quando vazio. No caminho
> realmente usado (`SendList`, formato `ListMessage` legado) o fallback é
> `fmt.Sprintf("row_%d_%d", i, len(rows))` → ex.: `row_0_0`, `row_0_1` (índice da seção + posição
> na seção). Não é obrigatório no servidor — mas **forneça sempre** para rastrear o clique de forma
> previsível (o fallback é posicional e muda se você reordenar as rows/seções).

### Exemplo curl
```bash
curl -X POST {baseUrl}/send/list -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "title": "Menu de exemplo",
  "description": "Escolha um item:",
  "buttonText": "Ver opções",
  "footerText": "Rodapé de exemplo",
  "sections": [
    { "title": "Seção 1", "rows": [
      {"title": "Item 1", "description": "Descrição do item 1", "rowId": "item_1"},
      {"title": "Item 2", "description": "Descrição do item 2", "rowId": "item_2"}
    ]},
    { "title": "Seção 2", "rows": [
      {"title": "Item 3", "description": "Descrição do item 3", "rowId": "item_3"},
      {"title": "Item 4", "description": "Descrição do item 4", "rowId": "item_4"}
    ]}
  ]
}'
```

### Resposta (200)
```json
{
  "message": "success",
  "data": {
    "Info": {
      "ID": "3EB0C5A277F7F9B6C599",
      "Chat": "5511999999999@s.whatsapp.net",
      "Type": "ListMessage",
      "Timestamp": "2026-04-01T18:00:00Z"
    }
  }
}
```

---

## `POST /send/carousel` — carrossel de cards deslizáveis

Auth. **Sem middleware de JID** no `number`.

Cards deslizáveis, cada um com mídia (imagem/vídeo), corpo, rodapé e botões próprios. Bom para
catálogos, planos e portfólios.

### Body — `CarouselStruct`

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|--------------|------|-------------|---------|-----------|
| `number` | string | **sim** | — | Destino. Vazio → 400 `phone number is required`. |
| `cards` | `CarouselCardStruct[]` | **sim** | — | ≥1 card. Vazio → 400 `at least one card is required`. |
| `body` | string | não | — | Texto acima dos cards. |
| `footer` | string | não | — | Rodapé geral abaixo dos cards. |
| `delay` | int32 | não | 0 | ms de "digitando". |
| `formatJid` | bool (ptr) | não | true | `false` = não formata o `number`. |
| `quoted` | `QuotedStruct` | não | — | Responder. |

> **Servidor exige ≥1 card** (`len(cards) == 0` → 400). A **wiki** diz "mínimo 2 cards" (compat.
> WhatsApp) e "todos os cards devem ter `imageUrl`". **Vale o código para o mínimo (1); a wiki é
> boa prática para renderização universal — use ≥2 cards com imagem.**

### `CarouselCardStruct`

| Campo (json) | Tipo | Obrigatório | Descrição |
|--------------|------|-------------|-----------|
| `header` | `CarouselCardHeaderStruct` | sim | Mídia + títulos do card. |
| `body` | `CarouselCardBodyStruct` | sim | Texto do card (`{"text": "..."}`). |
| `footer` | string | não | Rodapé do card. |
| `buttons` | `CarouselButtonStruct[]` | não | Botões do card. |

**`CarouselCardHeaderStruct`**: `title` (opc.), `subtitle` (opc.), `imageUrl` (URL pública — baixada,
subida ao WhatsApp e usada como mídia), `videoUrl` (usado só quando `imageUrl` vazio; **imagem tem
precedência** quando ambos vêm).

**`CarouselCardBodyStruct`**: `text` (string, texto principal do card).

### `CarouselButtonStruct` — DIFERENTE do `Button` de `/send/button`

`type` ∈ `REPLY` (default) | `URL` | `CALL` | `COPY` — **case-insensitive** (o servidor
uppercase internamente; `reply`/`url`/… também funcionam). **`PIX` NÃO é suportado em card de
carrossel** — use `/send/button` para pix.

| Campo (json) | Tipo | Uso |
|--------------|------|-----|
| `type` | string | `REPLY`/`URL`/`CALL`/`COPY`. |
| `displayText` | string | Rótulo visível (obrigatório). |
| `id` | string | Payload/valor dependente do tipo (ver abaixo). |
| `copyCode` | string | Código copiado quando `type=COPY`. |

> **PEGADINHA — não há campo `url` nem `phoneNumber` aqui.** No carrossel:
> - `URL`: coloque o link no campo **`id`** (não em `url`).
> - `CALL`: coloque o telefone no campo **`id`** (não em `phoneNumber`).
> - `COPY`: use `copyCode`.
> - `REPLY`: coloque o payload/callback em `id`.
>
> É o oposto do `/send/button`, onde `url`/`phoneNumber` são campos dedicados.

> **PEGADINHA de renderização (mesma do button, mas NÃO validada no carrossel):** misturar
> `REPLY` com CTA (`URL`/`CALL`/`COPY`) **no mesmo card** faz o card não renderizar no WhatsApp
> Web. O servidor **não barra** essa mistura no carrossel (só barra em `/send/button`). Por card,
> use **só REPLY** ou **só CTAs agrupados**. A wiki, porém, afirma que "todos os tipos (exceto
> PIX) podem ser combinados no card" — **isso contradiz o aviso do próprio código; siga o código.**

### Exemplo curl
```bash
curl -X POST {baseUrl}/send/carousel -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "number": "5511999999999",
  "body": "Exemplo de carrossel:",
  "footer": "Rodapé de exemplo",
  "cards": [
    {
      "header": { "title": "Card 1", "imageUrl": "https://placehold.co/600x400?text=Card+1" },
      "body": { "text": "Descrição do primeiro card." },
      "footer": "Rodapé do card 1",
      "buttons": [
        {"type": "REPLY", "displayText": "Selecionar",     "id": "card_1"},
        {"type": "URL",   "displayText": "Abrir link", "id": "https://exemplo.com/1"}
      ]
    },
    {
      "header": { "title": "Card 2", "imageUrl": "https://placehold.co/600x400?text=Card+2" },
      "body": { "text": "Descrição do segundo card." },
      "footer": "Rodapé do card 2",
      "buttons": [
        {"type": "REPLY", "displayText": "Selecionar",       "id": "card_2"},
        {"type": "CALL",  "displayText": "Ligar","id": "+5511999999999"}
      ]
    }
  ]
}'
```

> ⚠️ No exemplo, o `body` do card é um objeto `{"text": "..."}` (conforme o struct Go
> `CarouselCardBodyStruct`). A **wiki mostra `"body": "texto"` (string)** — **divergência: o
> código espera OBJETO com `text`.** Siga o struct: `"body": { "text": "..." }`.

### Resposta (200)
```json
{
  "message": "success",
  "data": {
    "Info": {
      "ID": "3EB0C5A277F7F9B6C599",
      "Chat": "5511999999999@s.whatsapp.net",
      "Type": "InteractiveMessage",
      "Timestamp": "2026-04-01T18:30:00Z"
    }
  }
}
```

---

## `GET /polls/:pollMessageId/results` — resultados agregados de enquete

Auth. Sem middleware de JID. Retorna o agregado de votos de UMA enquete, filtrado pela instância
do token. Não envia enquete — para **criar** a enquete use `POST /send/poll` (ver `messages.md`).

- `:pollMessageId` = o `ID` (whatsmeow) da mensagem de enquete original. Vazio → 400
  `{"error":"pollMessageId is required"}`.
- Os votos são persistidos automaticamente na tabela **`poll_votes`** conforme chegam os eventos
  de voto (auto-migração cria a tabela; unique `(poll_message_id, voter_jid)` → cada votante conta
  1×, revoto sobrescreve). Só há resultado se já houver votos gravados.

### Respostas

**200 — há votos (`PollResults`):**
```json
{
  "pollMessageId": "3EB0FF...",
  "pollChatJid": "5511999999999@s.whatsapp.net",
  "totalVotes": 2,
  "votes": [
    {
      "id": "uuid",
      "companyId": "...",
      "instanceId": "uuid-da-instancia",
      "pollMessageId": "3EB0FF...",
      "pollChatJid": "5511999999999@s.whatsapp.net",
      "voteMessageId": "3EB0AB...",
      "voterJid": "5511988887777@s.whatsapp.net",
      "voterPhone": "5511988887777",
      "voterName": "João",
      "selectedOptions": ["a1b2c3..."],
      "votedAt": "2026-04-01T18:00:00Z",
      "receivedAt": "2026-04-01T18:00:01Z"
    }
  ],
  "optionCounts": { "a1b2c3...": 2 },
  "voters": [
    { "jid": "5511988887777@s.whatsapp.net", "phone": "5511988887777",
      "name": "João", "selectedOptions": ["a1b2c3..."], "votedAt": "2026-04-01T18:00:00Z" }
  ]
}
```

Campos do `PollResults` (json exatos): `pollMessageId`, `pollChatJid`, `totalVotes` (int),
`votes` (`PollVote[]`), `optionCounts` (`map[string]int`), `voters` (`VoterInfo[]`).

`PollVote`: `id`, `companyId`, `instanceId`, `pollMessageId`, `pollChatJid`, `voteMessageId`,
`voterJid`, `voterPhone` (omitempty), `voterName` (omitempty), `selectedOptions` (string[]),
`votedAt`, `receivedAt`.

`VoterInfo`: `jid`, `phone` (omitempty), `name` (omitempty), `selectedOptions` (string[]), `votedAt`.

> **PEGADINHA — `selectedOptions` e as chaves de `optionCounts` são HASHES SHA-256 (hex), não os
> textos das opções.** O WhatsApp entrega no voto apenas o hash SHA-256 de cada opção selecionada.
> Para saber a qual texto cada hash corresponde, **calcule você mesmo** `SHA-256(texto_da_opção)`
> das opções originais (as `values` do `sendPoll`) e case pelo hash. A API não desfaz o hash.

> **PEGADINHA — enquete sem votos retorna 404, não 200 vazio.** Se `totalVotes == 0` o handler
> devolve **404** `{"error":"No votes found for this poll","message":"This poll has no votes yet, or the pollMessageId is incorrect"}`.
> Ou seja: 404 aqui NÃO significa necessariamente "poll inexistente" — pode ser "poll sem votos ainda".

**400 — falta `pollMessageId`:** `{"error":"pollMessageId is required"}`.
**404 — sem votos:** ver acima.
**500 — erro de banco:** `{"error":"Failed to fetch poll results"}`.

### Exemplo curl
```bash
curl {baseUrl}/polls/3EB0FF00112233445566/results -H "apikey: {apikey}"
```

---

## Evento `BUTTON_CLICK` — retorno do clique

Quando o usuário **toca** um botão `reply`, seleciona um item de lista, ou clica num botão de card
de carrossel, a instância dispara o evento **`BUTTON_CLICK`** para todos os canais configurados
(webhook, WebSocket, RabbitMQ, NATS). A instância precisa ter `BUTTON_CLICK` **ou** `MESSAGE`
habilitado nos `events`.

> Botões CTA "puros" (`url`/`call`/`copy`/`pix`) executam ação local no aparelho do usuário
> (abrir link, discar, copiar, pagar) e **não geram** necessariamente um retorno; o `BUTTON_CLICK`
> confiável é o do `reply`/seleção de lista/reply de carrossel.

### Payload (canônico da wiki)
```json
{
  "event": "ButtonClick",
  "data": {
    "buttonId": "suporte",
    "buttonText": "Suporte Técnico",
    "type": "native_flow_response",
    "phone": "5511999999999",
    "jid": "5511999999999@s.whatsapp.net",
    "pushName": "João Silva",
    "messageId": "3EB034D434158AD2CC0B9A",
    "chat": "5511999999999@s.whatsapp.net",
    "fromMe": false,
    "timestamp": 1711990500,
    "extraData": {}
  },
  "instanceToken": "token_da_instancia",
  "instanceId": "uuid-da-instancia",
  "instanceName": "nome_da_instancia"
}
```

`data.buttonId` = o `id` do botão reply / o `rowId` do item de lista.

### `data.type` por origem

| `type` | Origem |
|--------|--------|
| `native_flow_response` | botão de `/send/button` ou `/send/carousel` |
| `list_response` | seleção de item em `/send/list` |
| `buttons_response` | botões legados (ButtonsMessage) |
| `template_button_reply` | template buttons |

Campos de `data`: `buttonId`, `buttonText`, `type`, `phone`, `jid`, `pushName`, `messageId`,
`chat`, `fromMe` (bool), `timestamp` (int64 unix), `extraData` (opcional). Envelope externo:
`event`, `data`, `instanceToken`, `instanceId`, `instanceName`.

---

## Resumo de botões por endpoint

| Tipo | `/send/button` | `/send/carousel` | Onde vai o valor |
|------|----------------|------------------|------------------|
| Reply | `reply` | `REPLY` (default) | `displayText` + `id` |
| URL | `url` | `URL` | button: `url` · carousel: **`id`** |
| Call | `call` | `CALL` | button: `phoneNumber` · carousel: **`id`** |
| Copy | `copy` | `COPY` | `displayText` + `copyCode` |
| PIX | `pix` | **N/A** | `currency`+`name`+`keyType`+`key` |

**Combinações seguras (WhatsApp Web):** só-reply (≤3) OU CTAs agrupados. Nunca reply + CTA no
mesmo card/mensagem (invisível no Web). PIX sempre sozinho.

## Pegadinhas rápidas

- **`keyType` do pix em minúsculo** (`cnpj`/`cpf`/`phone`/`email`/`random`); maiúsculo cai no
  default e quebra. `random` mapeia para `EVP`.
- **Carrossel: `url`/`phone` vão no `id`**, não em campos dedicados; `body` do card é objeto
  `{"text": "..."}`.
- **Lista: campo é `footerText`** (não `footer`); todos os textos (title/description/footerText/
  buttonText) são obrigatórios pelo handler.
- **Resultados de enquete: opções são hashes SHA-256** e poll sem votos retorna **404**.
- **Sucesso = 200** com `{"message":"success","data":{...}}`; erros de regra de botão voltam 500,
  erros de campo obrigatório voltam 400 — sempre `{"error":"..."}` (string).

## Ver também
- [messages.md](messages.md) — `sendPoll` (criar a enquete), sendText/sendMedia e campos comuns.
- [instances.md](instances.md) — Auth por token da instância, `events`, criação da instância.
- [webhooks-events.md](webhooks-events.md) — configurar webhook e habilitar `BUTTON_CLICK`.
