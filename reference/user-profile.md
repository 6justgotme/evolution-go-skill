# Usuário, contatos, privacidade, bloqueio e perfil (`/user/*`)

Rotas do **próprio dono da instância** (perfil, privacidade, contatos, bloqueio) e de **consulta de terceiros** (info, check, avatar). Fonte da verdade: `pkg/user/handler/user_handler.go` + `pkg/user/service/user_service.go` (código Go). A wiki `docs/wiki/guias-api/api-user.md` complementa com exemplos; onde divergir, **vale o código**.

> **Auth (todas):** nível **Auth** (não AuthAdmin). Header `apikey: <token-da-instância>` — o apikey **é** o token da própria instância; por isso nenhuma rota `/user/*` tem `:instanceId` na URL (a instância sai do token). Falha de auth → **401** `{"error":"not authorized"}`.
>
> **Envelope:** sucesso = HTTP **200** `{"message":"success","data": <...>}`. Erro = `{"error":"<mensagem string>"}` (string única, não array). Veja também [instances.md](instances.md) e o SKILL.md.
>
> **Nota de nomenclatura:** o `data` de várias rotas vem de structs Go com **PascalCase** nas chaves JSON (`Users`, `Jid`, `Found`, `VerifiedName`, `IsInWhatsapp`, `DHash`, `Items`…), porque não têm `json` tag explícita. Já os **bodies de request** usam camelCase (`number`, `formatJid`, `groupAdd`…). Não confunda: request camelCase, várias respostas PascalCase. **Exceção:** o `data` de `/user/avatar` vem de `types.ProfilePictureInfo`, que **tem** `json` tags **minúsculas** (`url`, `id`, `type`, `direct_path`, `hash`) — não é PascalCase.

## Conexão sob demanda (vale para TODAS as rotas)

Toda rota chama `ensureClientConnected(instance.Id)` antes de agir. Se não houver cliente ativo, o serviço tenta **iniciar a instância** e **espera 2s**. Se ainda assim não conectar/logar, retorna **500** com uma destas mensagens:

| Situação | HTTP | `error` |
|---|---|---|
| Sem sessão / não conseguiu subir | 500 | `no active session found` |
| Cliente existe mas caiu | 500 | `client disconnected` |
| (avatar) conectado mas não logado | 500 | `client is not logged in to WhatsApp` |
| (avatar) não conectado | 500 | `client is not connected to WhatsApp` |

Ou seja: uma primeira chamada logo após restart pode demorar ~2s ou falhar; repita.

## Mapa das rotas

| Método + Path | Auth | Middleware JID | Ação |
|---|---|---|---|
| `POST /user/info` | Auth | `ValidateNumberField` | Info detalhada de 1+ números (status, verifiedName, devices, LID) |
| `POST /user/check` | Auth | `ValidateNumberFieldWithFormatJid` | Verifica se número(s) existem no WhatsApp; devolve RemoteJID p/ envio |
| `POST /user/avatar` | Auth | `ValidateNumberField` | Foto de perfil de um número (preview/full) |
| `GET /user/contacts` | Auth | — | Lista todos os contatos salvos na sessão |
| `GET /user/privacy` | Auth | — | Lê as configurações de privacidade da conta |
| `POST /user/privacy` | Auth | — | Define TODAS as 7 configurações de privacidade |
| `POST /user/block` | Auth | `ValidateNumberField` | Bloqueia um número |
| `POST /user/unblock` | Auth | `ValidateNumberField` | Desbloqueia um número |
| `GET /user/blocklist` | Auth | — | Lista os bloqueados |
| `POST /user/profilePicture` | Auth | — | Define a **própria** foto de perfil (via URL) |
| `POST /user/profileName` | Auth | — | Define o **próprio** nome de exibição |
| `POST /user/profileStatus` | Auth | — | Define o **próprio** recado/status |

> **Middleware JID.** `ValidateNumberField` normaliza/valida o campo `number` via `utils.CreateJID` (sempre formata). `ValidateNumberFieldWithFormatJid` só normaliza se `formatJid != false` no body. Campo vazio → **400** `{"error":"number is required and cannot be empty"}`; formato inválido → **400** `{"error":"Invalid number format: ..."}`. Ver [messages.md](messages.md) para o detalhe do middleware.

---

## `POST /user/info` — informações de usuários

Auth · `ValidateNumberField`. Struct de body: `CheckUserStruct` (mesma de `/user/check`).

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|---|---|---|---|---|
| `number` | **string[]** | ✅ | — | Array de números/JIDs a consultar. Vazio (`len < 1`) → **400** `{"error":"phone number is required"}` |
| `formatJid` | bool | ❌ | (não usado aqui) | Presente na struct, mas `GetUser` **não** o consulta — ignorado nesta rota |

Internamente faz `client.GetUserInfo(jids)`; cada número passa por `utils.ParseJID` (se inválido → **500** `{"error":"invalid phone number"}`). Enriquece cada usuário com o **LID** consultado no LID Store (`GetLIDForPN`).

**Resposta (`data`)** — struct `UserCollection { Users map[JID]UserInfo }`. A chave do mapa é o JID; cada `UserInfo` tem `VerifiedName` (`*types.VerifiedName` ou null), `Status` (string), `PictureID` (string), `Devices` (`[]JID`), `LID` (string ou null):

```json
{
  "message": "success",
  "data": {
    "Users": {
      "5511999999999@s.whatsapp.net": {
        "VerifiedName": { "Details": { "VerifiedName": "Nome Verificado LTDA" } },
        "Status": "Olá! Estou usando WhatsApp.",
        "PictureID": "abc123",
        "Devices": ["5511999999999.0:1@s.whatsapp.net"],
        "LID": "5555555555555@lid"
      }
    }
  }
}
```

```bash
curl -X POST {baseUrl}/user/info -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": ["5511999999999", "5511888888888"] }'
```

---

## `POST /user/check` — número(s) existem no WhatsApp?

Auth · `ValidateNumberFieldWithFormatJid`. Struct de body: `CheckUserStruct`.

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|---|---|---|---|---|
| `number` | **string[]** | ✅ | — | Array em qualquer formato (`5511...`, `11...`, `+55 11 ...`). Vazio → **400** `{"error":"phone number is required"}` |
| `formatJid` | bool | ❌ | **false** | Se normaliza os números antes de checar. **Default `false` nesta rota** (ao contrário do `PrepareNumbersForWhatsAppCheck`, cujo default isolado é `true`) |

**Lógica de retry (pegadinha útil):** o serviço checa com o `formatJid` pedido; se `formatJid=true` e algum número **não** for achado, ele **re-tenta automaticamente com `formatJid=false`** e faz merge — priorizando o resultado que **achou** o usuário. Ou seja, você quase nunca precisa mandar `formatJid=true`.

Chama `client.IsOnWhatsApp(...)`. Para cada resultado calcula `RemoteJID`: se `IsInWhatsapp=true`, usa o JID retornado pelo WhatsApp; senão usa o `Query` original.

**Resposta (`data`)** — struct `CheckUserCollection { Users []User }`. Cada `User`: `Query`, `IsInWhatsapp` (bool), `JID` (vazio se não existe), `RemoteJID` (**use este para enviar**), `LID` (string/null), `VerifiedName` (string, vazia se não for conta business):

```json
{
  "message": "success",
  "data": { "Users": [
    { "Query": "5511999999999", "IsInWhatsapp": true,
      "JID": "5511999999999@s.whatsapp.net", "RemoteJID": "5511999999999@s.whatsapp.net",
      "LID": "5555555555555@lid", "VerifiedName": "Exemplo LTDA" },
    { "Query": "5511888888888", "IsInWhatsapp": false,
      "JID": "", "RemoteJID": "5511888888888", "LID": null, "VerifiedName": "" }
  ]}
}
```

```bash
curl -X POST {baseUrl}/user/check -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": ["5511999999999", "11888888888"] }'
```

> **Env `CHECK_USER_EXISTS`** (config global do deploy, `pkg/config/config.go`): default **`true`** (quando a env vem vazia vira `"true"`); só desliga com o valor literal `"false"` (`CheckUserExists: checkUserExists != "false"`, config.go:378). Governa se o **envio de mensagens** valida a existência do número no WhatsApp antes de mandar. **Não** afeta esta rota `/user/check` diretamente — mas é o mesmo mecanismo por baixo; documentado aqui por proximidade.
>
> **Efeito exato no fluxo de envio** (`validateAndCheckUserExists`, send_service.go:504): quando `CheckUserExists=false`, o service **pula** a verificação e só roda `validateMessageFields` (parse/formatação do JID). Quando `true`, o service ainda **pula** a checagem para destinos `@g.us`, `@broadcast`, `@newsletter` e `@lid`; para os demais chama `checkSingleUserExists` (`IsOnWhatsApp`/`CheckUser`) com `formatJid=false` e, se não achar, **repete com `formatJid=true`** como fallback. Se mesmo assim não achar, o envio falha com `number %s is not registered on WhatsApp`. Se a checagem der **erro de rede**, faz fail-open: loga warn e envia mesmo assim (cai no `validateMessageFields`).

---

## `POST /user/avatar` — foto de perfil de um número

Auth · `ValidateNumberField`. Struct: `GetAvatarStruct`.

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|---|---|---|---|---|
| `number` | **string** | ✅ | — | Número/JID alvo. Vazio → **400** `{"error":"phone number is required"}` |
| `preview` | bool | ❌ | false | `true` = miniatura (menor resolução); `false` = imagem cheia |

Timeout interno de **80s** (`GetProfilePictureInfo`). Se o usuário não tem foto (ou é privada) → **500** `{"error":"no profile picture found"}`. `number` inválido → **500** `{"error":"invalid phone number"}`.

**Resposta (`data`)** = `types.ProfilePictureInfo` do whatsmeow, que **tem `json` tags minúsculas** (atenção: NÃO é PascalCase como o resto): `url` (string), `id` (string), `type` (string — `"image"` full-res ou `"preview"` thumbnail), `direct_path` (string), `hash` ([]byte):

```json
{ "message": "success",
  "data": { "url": "https://pps.whatsapp.net/v/...", "id": "abc123", "type": "image", "direct_path": "/v/...", "hash": "..." } }
```

```bash
curl -X POST {baseUrl}/user/avatar -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999", "preview": true }'
```

---

## `GET /user/contacts` — todos os contatos da sessão

Auth · sem middleware JID · sem body. Lê `client.Store.Contacts.GetAllContacts()`.

**Resposta (`data`)** = array de `ContactInfo` (json tags **explícitas** e PascalCase): `Jid`, `Found` (bool), `FirstName`, `FullName`, `PushName`, `BusinessName`.

```json
{ "message": "success", "data": [
  { "Jid": "5511999999999@s.whatsapp.net", "Found": true,
    "FirstName": "João", "FullName": "João Silva", "PushName": "João", "BusinessName": "" }
]}
```

```bash
curl {baseUrl}/user/contacts -H "apikey: {apikey}"
```

---

## Privacidade — `GET` / `POST /user/privacy`

Auth · sem middleware JID.

### `GET /user/privacy`
Sem body. Lê `client.GetPrivacySettings()`. **Resposta (`data`)** = `types.PrivacySettings` (PascalCase). A struct do whatsmeow tem **10 campos** (não só os 7 que o `POST` aceita): `GroupAdd`, `LastSeen`, `Status`, `Profile`, `ReadReceipts`, `CallAdd`, `Online`, **`Messages`**, **`Defense`**, **`Stickers`**. Os 3 últimos vêm no `GET` mas **não** são gravados pelo `POST /user/privacy` (que só aplica os 7).

```bash
curl {baseUrl}/user/privacy -H "apikey: {apikey}"
```
```json
{ "message": "success", "data": {
  "GroupAdd": "all", "LastSeen": "contacts", "Status": "contacts",
  "Profile": "all", "ReadReceipts": "all", "CallAdd": "all", "Online": "all",
  "Messages": "all", "Defense": "off", "Stickers": "contacts" } }
```

### `POST /user/privacy`
Struct `PrivacyStruct`. **TODOS os 7 campos são obrigatórios** — o handler valida um a um; vazio (`""`) → **400** com a mensagem específica daquele campo (ex.: `{"error":"call add is required"}`, `group add is required`, `last seen is required`, `online is required`, `profile is required`, `read receipts is required`, `status is required`). Não dá para atualizar só um; envie os 7 (releia com `GET` antes e reenvie o conjunto).

| Campo (json) | Tipo | Obrig. | Valores válidos (whatsmeow) | Controla |
|---|---|---|---|---|
| `groupAdd` | string | ✅ | `all`, `contacts`, `contact_blacklist`, `none` | Quem me adiciona em grupos |
| `lastSeen` | string | ✅ | `all`, `contacts`, `contact_blacklist`, `none` | Quem vê "visto por último" |
| `status` | string | ✅ | `all`, `contacts`, `contact_blacklist`, `none` | Quem vê meu recado/status |
| `profile` | string | ✅ | `all`, `contacts`, `contact_blacklist`, `none` | Quem vê minha foto de perfil |
| `readReceipts` | string | ✅ | `all`, `none` | Confirmações de leitura (só liga/desliga) |
| `callAdd` | string | ✅ | `all`, `known` | Quem pode me ligar |
| `online` | string | ✅ | `all`, `match_last_seen` | Quem vê quando estou online |

> **Divergência doc × código.** A wiki lista os valores permitidos como um conjunto único `all, contacts, contact_blacklist, none, match_last_seen` para todos os campos. **Errado por campo**: pelas constantes do whatsmeow (`types.PrivacySettingType*`), cada tipo aceita só um subconjunto — `readReceipts` só aceita `all`/`none`; `online` só `all`/`match_last_seen`; `callAdd` só `all`/`known`. Enviar um valor fora do subconjunto tende a falhar no `SetPrivacySetting` → **500** com o erro do whatsmeow. Use a tabela acima.

O `SetPrivacy` aplica os 7 em sequência; se **qualquer** um falhar, aborta com **500** (os anteriores já foram aplicados — **não é atômico**). No sucesso, relê e devolve o `PrivacySettings` atual (mesmo shape do `GET`).

```bash
curl -X POST {baseUrl}/user/privacy -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{
  "groupAdd": "contacts", "lastSeen": "contacts", "status": "contacts",
  "profile": "all", "readReceipts": "all", "callAdd": "all", "online": "all" }'
```

---

## Bloqueio — `block` / `unblock` / `blocklist`

Auth. `block`/`unblock` usam struct `BlockStruct` `{ number: string }` (só `number`, obrigatório; vazio → **400** `phone number is required`; inválido → **500** `invalid phone number`). Chamam `client.UpdateBlocklist(jid, Block|Unblock)`. `blocklist` é `GET` sem body → `client.GetBlocklist()`.

**Resposta (`data`)** dos três = `types.Blocklist` (PascalCase, **sem json tags**).

> ⚠️ **Mudou na 0.7.3 (breaking).** Com o whatsmeow novo a struct passou a ser
> `{ AddressingMode, DHash, Items: [ { LID, PN, Active } ] }`. **`JIDs` foi removido** — leia `Items[].PN`
> (número) e/ou `Items[].LID`. Bloquear um número que **não tem LID** no WhatsApp agora **retorna erro**.
> Até a 0.7.2 era `{ DHash, JIDs: [] }`. Em ambas, `block`/`unblock` devolvem a lista COMPLETA atualizada (não um diff);
> não existe `PrevDHash` nem `Modifications[]` na resposta.

```bash
# bloquear
curl -X POST {baseUrl}/user/block   -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{ "number": "5511999999999" }'
# desbloquear
curl -X POST {baseUrl}/user/unblock -H "apikey: {apikey}" -H "Content-Type: application/json" -d '{ "number": "5511999999999" }'
# listar
curl {baseUrl}/user/blocklist -H "apikey: {apikey}"
```
```json
// 0.7.3+
{ "message": "success", "data": {
  "AddressingMode": "lid",
  "DHash": "abc123",
  "Items": [ { "LID": "123456789@lid", "PN": "5511999999999@s.whatsapp.net", "Active": true } ] } }
// 0.7.2 e antes: { "DHash": "abc123", "JIDs": [ "5511999999999@s.whatsapp.net" ] }
```

> **Pegadinha de nome.** O handler `UnblockContact` chama `userService.UnlockContact` (nome do método no serviço é **`UnlockContact`**, não `UnblockContact`). É só o nome interno; a rota HTTP é `/user/unblock` e o comportamento é desbloquear. Não afeta o consumidor.

---

## Perfil próprio — `profilePicture` / `profileName` / `profileStatus`

Auth · sem middleware JID. Alteram o perfil **da própria conta** conectada. Cada handler valida o campo obrigatório e, em falha da lib, retorna **500**.

### `POST /user/profilePicture` — foto própria
Struct `SetProfilePictureStruct` `{ image: string }`. `image` obrigatório (vazio → **400** `{"error":"image is required"}`).

> **A imagem é sempre uma URL, NÃO base64.** O serviço faz `http.Get(data.Image)`, baixa os bytes e envia. Um base64 puro **não** funciona aqui (diferente de `/message/sendMedia`). A URL precisa ser acessível pelo servidor (HTTP/HTTPS), JPG/PNG, recomendado 640×640. Falha ao baixar → **500** `failed to fetch image from URL: ...`.

Internamente usa `client.SetGroupPhoto(types.EmptyJID, ...)` (JID vazio = **perfil próprio**). Sucesso devolve `{"image": "<url enviada>"}`.

```bash
curl -X POST {baseUrl}/user/profilePicture -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "image": "https://exemplo.com/logo.jpg" }'
```

### `POST /user/profileName` — nome de exibição
Struct `SetProfileNameStruct` `{ name: string }`. `name` obrigatório (vazio → **400** `{"error":"name is required"}`). Usa `client.SetGroupName(types.EmptyJID, name)` (JID vazio = perfil próprio). Sucesso devolve `{"name": "<novo nome>"}`.

```bash
curl -X POST {baseUrl}/user/profileName -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "name": "Nome de Exemplo" }'
```

### `POST /user/profileStatus` — recado/status
Struct `SetProfileStatusStruct` `{ status: string }`. `status` obrigatório (vazio → **400** `{"error":"name is required"}` — sim, a **mensagem diz "name"**, é um bug de copy-paste no handler; o campo correto é `status`). Usa `client.SetStatusMessage(status)`. Sucesso devolve `{"status": "<novo recado>"}`.

```bash
curl -X POST {baseUrl}/user/profileStatus -H "apikey: {apikey}" -H "Content-Type: application/json" \
  -d '{ "status": "Olá! Estou usando o WhatsApp." }'
```

> **Mensagens de erro copiadas errado (todas do trio de perfil).** Em falha da lib, `profilePicture`, `profileName` **e** `profileStatus` retornam **500** `{"error":"failed to set profile picture"}` — o texto fala "profile picture" mesmo quando você alterou nome ou status. Não confie na string; olhe o HTTP 500.

---

## Pegadinhas (resumo)

- **`data` em PascalCase** na maioria das respostas (`Users`, `Jid`, `IsInWhatsapp`, `DHash`, `Items`, `GroupAdd`…). Request é camelCase. Não faça `data.users` no cliente — é `data.Users`. **Exceção:** `/user/avatar` (`types.ProfilePictureInfo`) vem em minúsculas (`url`, `id`, `type`, `direct_path`, `hash`).
- **`block`/`unblock`/`blocklist` devolvem `types.Blocklist` = `{ DHash, JIDs[] }`** — a lista completa de bloqueados, NÃO um diff (`Modifications`/`Action`/`PrevDHash` não existem).
- **`/user/info` e `/user/check` recebem `number` como ARRAY**; `/user/avatar`, `/user/block`, `/user/unblock` recebem `number` como **string**.
- **`/user/check` faz retry automático** com `formatJid=false` quando `true` não acha — prefira o `RemoteJID` da resposta para enviar.
- **`/user/privacy POST` exige os 7 campos** e **não é atômico** (aplica em sequência; falha no meio deixa parcial).
- **Valores de privacidade são por-campo** (whatsmeow), não um enum único; `readReceipts`∈{all,none}, `online`∈{all,match_last_seen}, `callAdd`∈{all,known}. A wiki generaliza errado.
- **`/user/profilePicture` só aceita URL** (baixada server-side), não base64.
- **Mensagens de erro do trio de perfil estão trocadas**: `profileStatus` vazio diz "name is required"; qualquer falha de set diz "failed to set profile picture".
- Primeira chamada após restart pode falhar com `no active session found`/`client disconnected` (sobe a instância + espera 2s). Repita.

## Ver também
- [messages.md](messages.md) — detalhe do middleware JID (`ValidateNumberField` / `ValidateNumberFieldWithFormatJid`) e `formatJid`.
- [instances.md](instances.md) — objeto Instance, auth por token, advanced settings de privacidade da instância.
- [chat-ops.md](chat-ops.md) — operações sobre conversas/mensagens já recebidas.
