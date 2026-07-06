# Grupos e comunidades (`/group/*`, `/community/*`)

Gerência de grupos e comunidades do WhatsApp. Tudo aqui roda em cima da lib **whatsmeow**
(`go.mau.fi/whatsmeow`); o Evolution Go só faz o parse do body, valida JID/número via middleware e
chama o método correspondente do `whatsmeow.Client`.

Fontes (o código Go é a verdade final): `pkg/group/handler/group_handler.go`,
`pkg/group/service/group_service.go`, `pkg/community/handler/community_handler.go`,
`pkg/community/service/community_service.go`, enum `ParticipantChange` em `whatsmeow/group.go`.

## Regras gerais (LEIA PRIMEIRO)

- **Auth = por instância.** Todas as rotas de grupo/comunidade usam o middleware **Auth** (não
  AuthAdmin). O `apikey` enviado **É o token da própria instância** — por isso **não há `:instanceId`
  na URL**; a instância sai do token. Ver [instances.md](instances.md) e a seção **Autenticação** do [SKILL.md](../SKILL.md).
- **Envelope:** sucesso = **200** `{"message":"success"}` (algumas rotas anexam `"data": ...`).
  Erro = HTTP 400/500 com `{"error":"<string única>"}` (string, **não** array).
- **`groupJid`** é sempre o JID completo do grupo terminando em **`@g.us`**
  (ex.: `120363XXXXXXXXXX@g.us`). Comunidade também usa o formato `@g.us` (é um grupo "pai").
- O client precisa estar **conectado**. Se a sessão não estiver ativa, o service tenta subir a
  instância (`StartInstance` + espera 2s) e, se falhar, retorna **500** `no active session found`
  ou `client disconnected`.
- **Atenção ao nome do campo JSON:** ora é `groupJid` (json tag `groupJid`), sempre em camelCase com
  **J minúsculo no meio** exceto o "J" — literalmente `groupJid`. O handler valida com a mensagem
  `groupJID is required` (maiúsculo no texto do erro), mas o **campo do body é `groupJid`**.

## Tabela de rotas

| Método | Rota | Auth | Middleware JID | Body → struct |
|--------|------|------|----------------|---------------|
| GET | `/group/list` | Auth | — | — |
| POST | `/group/info` | Auth | `ValidateNumberField` | `GetGroupInfoStruct` |
| POST | `/group/invitelink` | Auth | `ValidateNumberField` | `GetGroupInviteLinkStruct` |
| POST | `/group/photo` | Auth | `ValidateNumberField` | `SetGroupPhotoStruct` |
| POST | `/group/name` | Auth | `ValidateNumberField` | `SetGroupNameStruct` |
| POST | `/group/description` | Auth | `ValidateNumberField` | `SetGroupDescriptionStruct` |
| POST | `/group/create` | Auth | `ValidateMultipleNumbers("participants")` | `CreateGroupStruct` |
| POST | `/group/participant` | Auth | `ValidateJIDFields("number","participants")` | `AddParticipantStruct` |
| GET | `/group/myall` | Auth | — | — **(// TODO: not working)** |
| POST | `/group/join` | Auth | — | `JoinGroupStruct` |
| POST | `/group/leave` | Auth | `ValidateNumberField` | `LeaveGroupStruct` |
| POST | `/community/create` | Auth | — | `CreateCommunityStruct` |
| POST | `/community/add` | Auth | `ValidateJIDFields("number","communityId")` | `AddParticipantStruct` (community) |
| POST | `/community/remove` | Auth | `ValidateJIDFields("number","communityId")` | `AddParticipantStruct` (community) |

> **Pegadinha do middleware JID:** os validadores nomeiam campos (`number`, `participants`,
> `communityId`) que **não batem** 1:1 com as json tags dos structs (que usam `groupJid`,
> `communityJid`, `groupJid[]`). **Confirmado no código** (`pkg/middleware/jid_validation_middleware.go`,
> `ValidateJIDFields`): o loop faz `if value, exists := requestData[fieldName]; exists` — ou seja, o
> middleware **só age no campo se ele existir no body**. Se o campo não existir (caso do `communityId`,
> que no struct é `communityJid`), ele é **silenciosamente ignorado** (não dá erro). Se existir como
> string vazia → 400 `"<campo> is required and cannot be empty"`; se existir com formato inválido → 400
> `"Invalid <campo> format: ..."`. A validação de negócio de verdade acontece **no handler** (checa
> `groupJid`/`groupName`/etc. vazio) e no service (`utils.ParseJID`). Ou seja: mandar o JID no campo
> certo do struct é o que importa; o middleware é uma camada extra que só age nos campos homônimos
> presentes — **nesta versão ele NÃO exige `number`/`communityId` literalmente**.

---

## `GET /group/list` — grupos que participo

Lista **todos** os grupos em que a instância está. Sem body.

```bash
curl {baseUrl}/group/list -H "apikey: {apikey}"
```

Resposta (200) — `data` é um array de `types.GroupInfo` (whatsmeow), campos em **PascalCase**:

```json
{
  "message": "success",
  "data": [
    {
      "JID": "120363XXXXXXXXXX@g.us",
      "OwnerJID": "5511999999999@s.whatsapp.net",
      "GroupName": { "Name": "Grupo de Exemplo", "NameSetAt": "2025-01-15T10:30:00Z", "NameSetBy": "5511999999999@s.whatsapp.net" },
      "GroupTopic": { "Topic": "Tópico de exemplo", "TopicID": "abc123", "TopicSetAt": "2025-01-15T10:35:00Z", "TopicSetBy": "5511999999999@s.whatsapp.net" },
      "GroupCreated": "2025-01-15T10:00:00Z",
      "Participants": [
        { "JID": "5511999999999@s.whatsapp.net", "IsAdmin": true, "IsSuperAdmin": true },
        { "JID": "5511888888888@s.whatsapp.net", "IsAdmin": false, "IsSuperAdmin": false }
      ],
      "ParticipantVersionID": "abc123"
    }
  ]
}
```

> Nota de implementação: o service monta um `SimpleGroupInfo{jid, groupName}` internamente mas
> **descarta** e retorna o `resp` cru do whatsmeow — ou seja, você recebe o objeto completo
> `types.GroupInfo`, não a versão simplificada.

---

## `POST /group/info` — info de um grupo

`GetGroupInfoStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `groupJid` | string | **sim** | JID do grupo (`...@g.us`) |

Handler rejeita vazio com **400** `{"error":"groupJID is required"}`. JID malformado → **500**
`{"error":"invalid group jid"}` (vem do `utils.ParseJID`).

```bash
curl -X POST {baseUrl}/group/info -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us" }'
```

Resposta (200): `data` = um `types.GroupInfo` único (mesmos campos do `/group/list`).

---

## `POST /group/invitelink` — link de convite (com opção de reset)

`GetGroupInviteLinkStruct`:

| json tag | tipo | obrigatório | default | descrição |
|----------|------|-------------|---------|-----------|
| `groupJid` | string | **sim** | — | JID do grupo |
| `reset` | bool | não | `false` | `true` gera link novo e **invalida o anterior** |

Chama `client.GetGroupInviteLink(ctx, jid, reset)`. Só **admin** obtém/reseta o link.

```bash
curl -X POST {baseUrl}/group/invitelink -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us", "reset": false }'
```

Resposta (200): `data` é a **string** do link.

```json
{ "message": "success", "data": "https://chat.whatsapp.com/ABCDEFGHIJKLMNOP" }
```

---

## `POST /group/photo` — definir foto

`SetGroupPhotoStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `groupJid` | string | **sim** | JID do grupo |
| `image` | string | **sim** | URL (`http://`/`https://`) **ou** data-URL base64 |

**Formato do `image`** (o service é estrito):
- URL começando com `http://` ou `https://` (baixa e envia), **ou**
- data-URL: **precisa do prefixo** `data:image/jpeg;base64,...` **ou** `data:image/png;base64,...`.
  base64 "puro" (sem o prefixo `data:`) é **rejeitado** com
  `image data should be a valid URL or start with "data:image/jpeg;base64,"`.

Handler rejeita `image` vazio com **400** `{"error":"image is required"}`. Só **admin**.

```bash
curl -X POST {baseUrl}/group/photo -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us", "image": "https://exemplo.com/logo.jpg" }'
```

Resposta (200): `data` = **ID da nova foto** (string, ex.: `"abc123"`).

---

## `POST /group/name` — alterar nome

`SetGroupNameStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `groupJid` | string | **sim** | JID do grupo |
| `name` | string | **sim** | novo nome (limite WhatsApp: **25 caracteres**) |

Handler rejeita `name` vazio com **400** `{"error":"name is required"}`. Só **admin**.

> **409 conflict:** o WhatsApp devolve 409 em rate-limit, conteúdo duplicado (mesmo nome atual) ou
> falta de permissão. O service loga um warn específico e propaga o erro como **500**.

```bash
curl -X POST {baseUrl}/group/name -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us", "name": "Equipe Marketing 2025" }'
```

Resposta (200): `{"message":"success"}` (sem `data`).

---

## `POST /group/description` — alterar descrição

`SetGroupDescriptionStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `groupJid` | string | **sim** | JID do grupo |
| `description` | string | não | nova descrição; **string vazia limpa a descrição** (limite ~512 chars) |

O handler comenta explicitamente que **`description` pode ser vazia** para limpar a descrição — não
há validação nesse campo. Internamente usa `client.SetGroupTopic(ctx, jid, "", "", description)`
(os IDs `previousID`/`newID` vazios são preenchidos pela lib). Mesma pegadinha do **409 conflict**
que o `/group/name`. Só **admin**.

```bash
curl -X POST {baseUrl}/group/description -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us", "description": "Descrição do grupo" }'
```

Resposta (200): `{"message":"success"}`.

---

## `POST /group/create` — criar grupo

Middleware `ValidateMultipleNumbers("participants")` normaliza cada número do array.

`CreateGroupStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `groupName` | string | **sim** | nome do grupo |
| `participants` | string[] | **sim** (mín. 1) | números/JIDs dos membros iniciais |

Handler: `groupName` vazio → **400** `groupName is required`; `len(participants) < 1` → **400**
`participants are required`. Cada participante passa por `utils.ParseJID`; número inválido → **500**
`invalid phone number`.

```bash
curl -X POST {baseUrl}/group/create -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupName": "Meu Grupo", "participants": ["5511999999999", "5511888888888"] }'
```

Resposta (200) — objeto **montado pelo handler** (não é o `GroupInfo` cru):

```json
{
  "message": "success",
  "data": {
    "jid": "120363XXXXXXXXXX@g.us",
    "name": "Meu Grupo",
    "owner": "5511999999999@s.whatsapp.net",
    "added":  ["5511999999999@s.whatsapp.net", "5511888888888@s.whatsapp.net"],
    "failed": ["5511777777777@s.whatsapp.net"]
  }
}
```

- `added` vem de um **segundo** `GetGroupInfo` após criar (participantes efetivamente no grupo).
- `failed` = participantes cujo `participant.Error != 0` na resposta do create (número inexistente,
  bloqueado, privacidade). É **normal** ter falhas parciais.

---

## `POST /group/participant` — add/remove/promote/demote

Middleware `ValidateJIDFields("number","participants")`.

`AddParticipantStruct` (grupo — **não confundir** com o de comunidade, mesmo nome, campos diferentes):

| json tag | tipo Go | obrigatório | descrição |
|----------|---------|-------------|-----------|
| `groupJid` | `types.JID` | **sim** | JID do grupo (parseado direto pelo binder do whatsmeow) |
| `participants` | string[] | **sim** (mín. 1) | números/JIDs alvo |
| `action` | `whatsmeow.ParticipantChange` (string) | **sim** | `add` \| `remove` \| `promote` \| `demote` |

**Enum `ParticipantChange` — valores EXATOS** (de `whatsmeow/group.go`):

| Constante Go | Valor JSON | Efeito |
|--------------|-----------|--------|
| `ParticipantChangeAdd` | `"add"` | adiciona ao grupo |
| `ParticipantChangeRemove` | `"remove"` | remove do grupo |
| `ParticipantChangePromote` | `"promote"` | promove a admin |
| `ParticipantChangeDemote` | `"demote"` | rebaixa (tira admin) |

Handler: `groupJid` vazio → **400** `groupJid is required`; `action` vazia → **400**
`action is required`; `participants` vazio → **400** `participants are required`. Todas as ações
exigem **admin**. Chama `client.UpdateGroupParticipants(ctx, groupJid, participants, action)`.

> **Valor de `action` inválido:** o handler só checa se está **vazio**, não valida contra o enum. Um
> valor tipo `"kick"` passa pelo handler e vira uma ação vazia/no-op no whatsmeow — o resultado é
> silencioso, não um 400. Use **exatamente** um dos quatro valores acima.

```bash
# adicionar
curl -X POST {baseUrl}/group/participant -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us", "action": "add", "participants": ["5511999999999"] }'

# promover a admin
curl -X POST {baseUrl}/group/participant -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us", "action": "promote", "participants": ["5511888888888"] }'
```

Resposta (200): `{"message":"success"}` (o handler **descarta** o `[]GroupParticipant` retornado;
não há `data` com o resultado por participante). Erro (ex.: sem permissão) → **500**
`{"error":"<erro cru do whatsmeow>"}`. **Atenção:** o service **loga** `error create group: ...`
(prefixo genérico, herdado por copy-paste do `CreateGroup`), mas o corpo da resposta traz o erro
**cru** do whatsmeow via `err.Error()` — o prefixo "create group" **não** aparece no JSON de resposta,
só no log.

---

## `GET /group/myall` — meus grupos (só onde sou dono)

> **⚠️ AVISO — marcado `// TODO: not working` no código-fonte.** Trate como **não confiável**. Está
> registrado no router mas o próprio repo sinaliza que não funciona.

Intenção: listar só grupos onde a instância é **owner**. Implementação: pega todos os grupos
(`GetJoinedGroups`), lê o JID do próprio device (`client.Store.ID`), limpa o sufixo e filtra
`group.OwnerJID == meuJID`. Sem body.

```bash
curl {baseUrl}/group/myall -H "apikey: {apikey}"
```

Resposta (200): `data` = array de `types.GroupInfo` (só os que você criou). **Não confie enquanto o
TODO estiver aberto** — prefira `/group/list` e filtre por `OwnerJID` no seu lado.

---

## `POST /group/join` — entrar por link/código

Sem middleware de JID. `JoinGroupStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `code` | string | **sim** | código do convite **ou** URL completa `https://chat.whatsapp.com/...` |

Handler: `code` vazio → **400** `code is required`. Chama `client.JoinGroupWithLink(ctx, code)`.
O campo aceita tanto o código puro (`ABCDEFGHIJKLMNOP`) quanto a URL inteira.

```bash
curl -X POST {baseUrl}/group/join -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "code": "https://chat.whatsapp.com/ABCDEFGHIJKLMNOP" }'
```

Resposta (200): `{"message":"success"}`. Erros comuns (viram **500** com a mensagem do WhatsApp):
`404 not found` (link inválido/expirado), `403 forbidden` (banido/removido), `406 not acceptable`
(grupo cheio).

---

## `POST /group/leave` — sair do grupo

Middleware `ValidateNumberField`. `LeaveGroupStruct`:

| json tag | tipo Go | obrigatório | descrição |
|----------|---------|-------------|-----------|
| `groupJid` | `types.JID` | **sim** | JID do grupo |

Handler: `groupJid` vazio (`.String() == ""`) → **400** `groupJid is required`. Chama
`client.LeaveGroup(ctx, groupJid)`.

```bash
curl -X POST {baseUrl}/group/leave -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupJid": "120363XXXXXXXXXX@g.us" }'
```

Resposta (200): `{"message":"success"}`.

---

# Comunidades (`/community/*`)

**Comunidade = grupo "pai"** (`GroupParent.IsParent = true`). Internamente é criada com o mesmo
`client.CreateGroup` de grupo comum, só que setando `IsParent`. Grupos são **vinculados**
(`LinkGroup`) ou **desvinculados** (`UnlinkGroup`) da comunidade — vincular/desvincular **não cria
nem deleta** os grupos. O JID de comunidade também termina em `@g.us`.

## `POST /community/create` — criar comunidade

`CreateCommunityStruct`:

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `communityName` | string | **sim** | nome da comunidade |

Handler: vazio → **400** `community name is required`. Chama `CreateGroup` com
`GroupParent{IsParent: true}`.

```bash
curl -X POST {baseUrl}/community/create -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "communityName": "Condomínio Residencial" }'
```

Resposta (200): `data` = `types.GroupInfo` da comunidade, com `GroupParent.IsParent: true`.

```json
{
  "message": "success",
  "data": {
    "JID": "120363XXXXXXXXXX@g.us",
    "OwnerJID": "5511999999999@s.whatsapp.net",
    "GroupName": { "Name": "Condomínio Residencial", "NameSetAt": "2025-11-11T10:30:00Z", "NameSetBy": "5511999999999@s.whatsapp.net" },
    "GroupCreated": "2025-11-11T10:30:00Z",
    "GroupParent": { "IsParent": true }
  }
}
```

## `POST /community/add` — vincular grupos à comunidade

Middleware `ValidateJIDFields("number","communityId")`. `AddParticipantStruct` (**versão
comunidade** — pacote `community_service`, campos diferentes do struct de grupo):

| json tag | tipo | obrigatório | descrição |
|----------|------|-------------|-----------|
| `communityJid` | string | **sim** | JID da comunidade (grupo pai) |
| `groupJid` | string[] | **sim** (mín. 1) | **array** de JIDs de grupos a vincular |

> **Note bem:** aqui `groupJid` é **array de strings**, ao contrário do `groupJid` string única das
> rotas `/group/*`. Handler: `communityJid` vazio → **400** `community jid is required`;
> `groupJid` vazio → **400** `group jid is required`. Chama `client.LinkGroup(ctx, community, group)`
> por item. Você precisa ser **admin** da comunidade **e** de cada grupo.

```bash
curl -X POST {baseUrl}/community/add -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "communityJid": "120363XXXXXXXXXX@g.us", "groupJid": ["120363YYYYYYYYYY@g.us"] }'
```

Resposta (200):

```json
{ "message": "success", "data": { "success": ["120363YYYYYYYYYY@g.us"], "failed": [] } }
```

> **⚠️ BUG no código-fonte (`CommunityAdd`/`CommunityRemove`):** o service faz
> `successList = append(failedList, groupJID.String())` — ou seja, **acrescenta ao `failedList`** e
> reatribui a `successList`. O resultado é que os arrays `success`/`failed` da resposta **não são
> confiáveis** (um grupo que falhou pode aparecer em `success`, e `successList` cresce a partir de
> `failedList`). **Não decida sucesso/falha pela resposta** — confirme com `/group/info` ou
> `/group/list` da comunidade. Codigo vence doc: a wiki mostra os arrays "bonitinhos", mas a
> implementação atual está bugada.

## `POST /community/remove` — desvincular grupos

Mesmo struct e middleware do `/community/add`. Chama `client.UnlinkGroup(ctx, community, group)` por
item. **Desvincular não deleta o grupo** — só remove da comunidade.

```bash
curl -X POST {baseUrl}/community/remove -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "communityJid": "120363XXXXXXXXXX@g.us", "groupJid": ["120363YYYYYYYYYY@g.us"] }'
```

Resposta (200): mesmo formato `{"data":{"success":[...],"failed":[...]}}` — **e o mesmo bug de
`append` acima se aplica.** Trate `success`/`failed` como não confiáveis.

---

## Fluxo típico: comunidade + grupos

```bash
# 1) criar a comunidade → guarde data.JID
COMM=$(curl -s -X POST {baseUrl}/community/create -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "communityName": "Escola Municipal" }' | jq -r '.data.JID')

# 2) criar os grupos → guarde cada data.jid
G1=$(curl -s -X POST {baseUrl}/group/create -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "groupName": "1º Ano A", "participants": ["5511999999999"] }' | jq -r '.data.jid')

# 3) vincular os grupos à comunidade
curl -X POST {baseUrl}/community/add -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d "{ \"communityJid\": \"$COMM\", \"groupJid\": [\"$G1\"] }"
```

---

## Pegadinhas (resumo)

- **`/group/myall` está marcado `// TODO: not working`.** Não use; filtre `/group/list` por `OwnerJID`.
- **Bug de `append` em `/community/add` e `/community/remove`:** os arrays `success`/`failed` da
  resposta são não confiáveis. Verifique o estado real por outro endpoint.
- **`AddParticipantStruct` existe em DOIS pacotes** com campos diferentes: em grupo tem
  `groupJid`(JID)+`participants`+`action`; em comunidade tem `communityJid`+`groupJid`(**array**).
- **`groupJid` do `/community/add` é ARRAY**; nas rotas `/group/*` é string única.
- **`image` do `/group/photo`** exige URL ou data-URL **com prefixo** `data:image/jpeg;base64,` /
  `data:image/png;base64,` — base64 puro é rejeitado.
- **`action` do `/group/participant`** só é checada por "vazio", não contra o enum; use exatamente
  `add`/`remove`/`promote`/`demote`.
- **`description` pode ser vazia** para limpar; os demais campos `*Jid`/`name`/`groupName`/`code`/
  `communityName` são obrigatórios e rejeitados vazios com 400.
- **409 conflict** ao setar nome/descrição = rate-limit, conteúdo duplicado ou falta de admin.
- Respostas de grupo vêm em **PascalCase** (`JID`, `OwnerJID`, `GroupName.Name`), mas o body de
  entrada usa **camelCase** (`groupJid`). Não misture.
- Limites do WhatsApp (da wiki, não do código): ~1024 membros/grupo, até 50 grupos/comunidade, nome
  ~25 chars, descrição ~512 chars.

## Ver também

- [instances.md](instances.md) — auth por token da instância, ciclo de vida.
- [messages.md](messages.md) — enviar mensagem para `...@g.us`.
- [user-profile.md](user-profile.md) — checar número (`/user/check`) antes de adicionar ao grupo.
- [SKILL.md](../SKILL.md) — formatos de JID e normalização (`utils.CreateJID`/`ParseJID`).
