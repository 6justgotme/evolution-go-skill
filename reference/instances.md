# Instâncias e conexão (`/instance`)

Ciclo de vida completo de uma instância Evolution Go: criar, conectar (QR / pairing code),
status, proxy, advanced settings, logout, delete. Fonte da verdade = **código Go** em
`pkg/instance/{handler,service,model,repository}`. Onde a wiki divergir, **vale o código** —
as divergências estão registradas no fim do arquivo.

> **Instância = uma conexão WhatsApp isolada** (sessão, auth, config próprias), sobre o protocolo
> Multi-Device (whatsmeow). Até **4 dispositivos** por número; o Evolution Go conta como 1. Após o
> primeiro pareamento a sessão fica salva no **auth DB** (Postgres) e, com **`CONNECT_ON_STARTUP=true`**,
> reconecta sozinha ao reiniciar o servidor — **não** precisa reescanear QR.
>
> 📡 **Gestão de conexão, quedas e reconexão** — saber na hora que cai, o que se auto-cura, e como
> reconectar **sem perder a instância** (`logout` vs `disconnect`): guia dedicado em
> [connection-states.md](connection-states.md).

## Os dois níveis de auth (LEIA — erro nº 1)

Todas as rotas usam o header **`apikey: <valor>`** (nunca `Bearer`). O que muda é **qual** valor:

| Middleware | Valor do `apikey` | Rotas |
|-----------|-------------------|-------|
| **AuthAdmin** | `GLOBAL_API_KEY` do deploy | create, all, info, delete, proxy (set/delete), forcereconnect, logs |
| **Auth** | **o `token` da própria instância** | connect, status, qr, pair, disconnect, reconnect, logout, advanced-settings (GET/PUT) |

**Consequência crítica:** nas rotas **Auth** a instância sai do **token** — por isso elas **não têm
`:instanceId` na URL**. Exceção: `/instance/:instanceId/advanced-settings` tem `:instanceId` no path
**mas ainda é Auth** (usa o token da instância no header, não a global).

Falha de auth → **HTTP 401** com corpo `{"error":"not authorized"}` (string única, **não** array).

Envelope padrão de sucesso: **HTTP 200** `{"message":"success","data": {...}}`.
Erro de handler/validação: `{"error":"<mensagem>"}` (string). `logs` e `advanced-settings` fogem
desse envelope — ver cada seção.

`{baseUrl}` default = `http://localhost:8080`. `{apikey}` = global ou token, conforme a tabela.

## Mapa de rotas

| Método | Path | Auth | Middleware JID | Ação |
|--------|------|------|----------------|------|
| POST | `/instance/create` | AuthAdmin | — | cria registro (não conecta) |
| GET | `/instance/all` | AuthAdmin | — | lista instâncias do `CLIENT_NAME` |
| GET | `/instance/info/:instanceId` | AuthAdmin | — | detalhe de 1 instância |
| DELETE | `/instance/delete/:instanceId` | AuthAdmin | — | apaga tudo (irreversível) |
| POST | `/instance/proxy/:instanceId` | AuthAdmin | — | define proxy + reconecta |
| DELETE | `/instance/proxy/:instanceId` | AuthAdmin | — | remove proxy + reconecta |
| POST | `/instance/forcereconnect/:instanceId` | AuthAdmin | — | força reconexão por número |
| GET | `/instance/logs/:instanceId` | AuthAdmin | — | lê o arquivo de log |
| POST | `/instance/connect` | Auth | — | inicia cliente / QR |
| GET | `/instance/status` | Auth | — | connected/loggedIn/jid/name |
| GET | `/instance/qr` | Auth | — | QR (base64 + code) |
| POST | `/instance/pair` | Auth | ValidateNumberField | pairing code por número |
| POST | `/instance/disconnect` | Auth | — | desliga, mantém sessão |
| POST | `/instance/reconnect` | Auth | — | reconecta (sem QR) |
| DELETE | `/instance/logout` | Auth | — | remove sessão (pede QR de novo) |
| GET | `/instance/:instanceId/advanced-settings` | Auth | — | lê advanced settings |
| PUT | `/instance/:instanceId/advanced-settings` | Auth | — | grava advanced settings |

---

## O objeto `Instance`

Struct `instance_model.Instance` (json tags exatos). É o que `info` retorna e a base de `all`.

| Campo (json) | Tipo | Descrição |
|--------------|------|-----------|
| `id` | string (uuid) | PK, gerado no create se vier vazio |
| `name` | string | nome único da instância |
| `token` | string | **é a apikey por instância** (coluna `unique`); o caller escolhe no create |
| `webhook` | string | URL de webhook (setada no `connect` via `webhookUrl`) |
| `rabbitmqEnable` | string | `"true"`/`"false"` — habilita RabbitMQ (é **string**, não bool) |
| `websocketEnable` | string | idem WebSocket (**string**) |
| `natsEnable` | string | idem NATS (**string**) |
| `jid` | string | JID do número após conectar (`...@s.whatsapp.net`); vazio antes |
| `qrcode` | string | QR bruto no formato `base64|code` (dois campos separados por `|`) |
| `connected` | bool | recalculado em runtime = `client.IsLoggedIn()` (não é o valor cru do banco) |
| `expiration` | int64 | campo reservado/morto: existe no struct (`json:"expiration"`) mas **nenhum código o escreve** (grep em todo o fonte só acha a declaração no model); sai sempre `0` |
| `disconnect_reason` | string | motivo da última desconexão |
| `events` | string | eventos assinados, CSV (`"MESSAGE,CALL"`); `"ALL"` expande p/ todos |
| `os_name` | string | vem de `OS_NAME` do config |
| `proxy` | string | JSON do proxy; **zerado (`""`) nas respostas de `all` e `info`** por segurança |
| `client_name` | string | vem de `CLIENT_NAME` do config; particiona as instâncias |
| `createdAt` | time | autoCreateTime |
| `alwaysOnline` | bool | advanced (default false) |
| `rejectCall` | bool | advanced (default false) |
| `msgRejectCall` | string | advanced (default `""`) |
| `readMessages` | bool | advanced (default false) |
| `ignoreGroups` | bool | advanced (default false) |
| `ignoreStatus` | bool | advanced (default false) |

> **`connected` é derivado, não persistido cru.** Em `all`/`info` o service sobrescreve `connected`
> com `client.IsLoggedIn()` se houver cliente ativo em memória, senão `false`. Ou seja: reflete o
> runtime atual do processo, não a coluna do banco.

---

## Criar — `POST /instance/create` (AuthAdmin)

Body = `CreateStruct`. **Só cria o registro; não conecta.**

| Campo (json) | Tipo | Obrigatório | Default | Descrição |
|--------------|------|-------------|---------|-----------|
| `name` | string | **sim** | — | nome único; se já existir → 500 `instance already exists` |
| `token` | string | **sim** | — | vira a apikey da instância (deve ser único) |
| `instanceId` | string | não | uuid gerado | permite fixar o id |
| `proxy` | object | não | env `PROXY_*` se houver | ver tabela abaixo |
| `advancedSettings` | object | não | tudo false / `""` | ver [Advanced settings](#advanced-settings) |

**`proxy` (ProxyConfig)** — se enviado, `host`, `port`, `username`, `password` são **todos
obrigatórios** (validados no handler; faltando qualquer um → 400). `protocol` é opcional
(normalizado a partir da porta). Se `proxy` for omitido **e** o deploy tiver `PROXY_HOST/PORT/
USERNAME/PASSWORD` setados, o proxy do ambiente é aplicado automaticamente.

| Campo (json) | Tipo | Obrigatório | Descrição |
|--------------|------|-------------|-----------|
| `host` | string | sim (se proxy) | host do proxy |
| `port` | string | sim (se proxy) | porta (string, não int) |
| `username` | string | sim (se proxy) | usuário |
| `password` | string | sim (se proxy) | senha |
| `protocol` | string | não | `http`/`socks5`… (normalizado por `NormalizeProxyProtocol`) |

Validação (ordem no handler): `name` → `token` → (se `proxy`) `port` → `password` → `username` →
`host`. Erros → 400 `{"error":"<campo> is required"}` (ex.: `"name is required"`, `"proxy port is
required"`).

```bash
curl -X POST {baseUrl}/instance/create \
  -H "apikey: GLOBAL_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "name": "minha-inst",
    "token": "MEU_TOKEN",
    "advancedSettings": { "rejectCall": true, "ignoreStatus": true }
  }'
```

Resposta **200** (envelope + objeto `Instance` recém-criado):
```json
{ "message": "success", "data": {
  "id": "3f2a…-uuid", "name": "minha-inst", "token": "MEU_TOKEN",
  "connected": false, "os_name": "…", "client_name": "…", "createdAt": "2026-07-01T10:30:00Z",
  "rejectCall": true, "ignoreStatus": true
}}
```

---

## Conectar — `POST /instance/connect` (Auth)

Header `apikey` = **token da instância**. Inicia o cliente whatsmeow (goroutine) e prepara o QR.
Body = `ConnectStruct` (**pode ser `{}`**):

| Campo (json) | Tipo | Default | Descrição |
|--------------|------|---------|-----------|
| `webhookUrl` | string | `""` | URL de webhook — salva em `instance.webhook` |
| `subscribe` | string[] | `["MESSAGE"]` | eventos a assinar; `["ALL"]` = todos os 14 tipos |
| `phone` | string | `""` | número; se preenchido, habilita fluxo de pairing code no start |
| `immediate` | bool | false | **campo morto**: existe no `ConnectStruct` (`json:"immediate"`) mas o service `Connect` **nunca o lê** — ignore |
| `rabbitmqEnable` | string | `""` | `"true"`/`"false"` |
| `websocketEnable` | string | `""` | `"true"`/`"false"` |
| `natsEnable` | string | `""` | `"true"`/`"false"` |

Regra de `subscribe`: vazio → `["MESSAGE"]`; `["ALL"]` → todos; senão filtra pelos tipos válidos
(itens inválidos são **descartados com warning**, não dão erro). Eventos válidos (14 + `ALL`):
`MESSAGE, SEND_MESSAGE, READ_RECEIPT, PRESENCE, HISTORY_SYNC, CHAT_PRESENCE, CALL, CONNECTION,
LABEL, CONTACT, GROUP, NEWSLETTER, QRCODE, BUTTON_CLICK`.

> **A conexão é assíncrona.** O `connect` retorna imediatamente (o cliente sobe em background). O
> `jid` só existe após pareamento — **no primeiro connect ele volta vazio**. Chame `GET
> /instance/qr` alguns segundos depois para pegar o QR.

```bash
curl -X POST {baseUrl}/instance/connect \
  -H "apikey: MEU_TOKEN" -H "Content-Type: application/json" \
  -d '{ "webhookUrl": "https://meusite.com/webhook", "subscribe": ["MESSAGE","CONNECTION","QRCODE"] }'
```

Resposta **200** (formato **próprio**, não é o objeto Instance):
```json
{ "message": "success", "data": {
  "jid": "5511999999999@s.whatsapp.net",
  "webhookUrl": "https://meusite.com/webhook",
  "eventString": "MESSAGE,CONNECTION,QRCODE"
}}
```
`jid` vem de `instance.Jid` (vazio antes de pareado); `eventString` é o CSV dos eventos aplicados.

---

## QR Code — `GET /instance/qr` (Auth)

Header `apikey` = token. Se não houver cliente (ou já estiver logado), o service **inicia uma nova
instância** e aguarda ~3s pela geração do QR; se ainda vazio, espera +2s. O QR é lido da coluna
`qrcode` no banco, no formato `base64|code`, e devolvido dividido em dois campos.

Resposta **200**:
```json
{ "message": "success", "data": { "Qrcode": "iVBORw0KGgoAAAANSUhEUg…", "Code": "2@ABC123,DEF456,…" } }
```
- `Qrcode` = **PNG em base64** (renderize como `data:image/png;base64,<Qrcode>`).
- `Code` = texto bruto do QR (`2@ref,pubkey,secret,adv`) para gerar o QR do seu lado.

> **Campos com inicial maiúscula.** `QrcodeStruct` **não tem json tags** (`Qrcode`, `Code`), então o
> JSON sai **`"Qrcode"`/`"Code"`** — diferente do `qrcode`/`code` minúsculo que a wiki mostra.
> **(codigo vence)**

> 🔑 **Passkey (0.7.2).** Quando a conta está travada por passkey, este mesmo `GET /instance/qr` passa a
> retornar (além de `Qrcode`/`Code`, que podem vir **vazios** — às vezes não há QR) os campos
> **`passkeyStage`**, **`passkeyOpenUrl`** e **`passkeyCode`**. Detecte `passkeyStage` no seu polling e
> mostre o botão "Abrir WhatsApp Web" (`passkeyOpenUrl`). Fluxo completo em [passkey.md](passkey.md).

Erros (400): `session already logged in` (instância já conectada), `failed to start instance: …`,
`invalid QR code format` (coluna sem o separador `|`), `no QR code available. Please wait a moment
and try again`. QR expira em ~40s; o whatsmeow gera um novo automaticamente (até ~5 tentativas).

---

## Pairing code — `POST /instance/pair` (Auth, ValidateNumberField)

Alternativa ao QR: gera um **código** para digitar no celular (Aparelhos conectados → Conectar com
número). Passa pelo middleware **ValidateNumberField** (normaliza campos de número).

Body = `PairStruct`:

| Campo (json) | Tipo | Obrigatório | Descrição |
|--------------|------|-------------|-----------|
| `phone` | string | **sim** | número com DDI; vazio → 400 `phone is required` |
| `subscribe` | string[] | não | **ignorado**: existe no `PairStruct` (`json:"subscribe"`) mas o service `Pair` **não o usa** — os eventos vêm do `connect` anterior |

Internamente chama `client.PairPhone(ctx, phone, true, whatsmeow.PairClientChrome, "Chrome (Linux)")`.

```bash
curl -X POST {baseUrl}/instance/pair \
  -H "apikey: MEU_TOKEN" -H "Content-Type: application/json" \
  -d '{ "phone": "5511999999999" }'
```

Resposta **200**:
```json
{ "message": "success", "data": { "PairingCode": "ABCD1234" } }
```

> **Campo `PairingCode` (maiúsculo).** `PairReturnStruct` **não tem json tag**, então o JSON é
> **`"PairingCode"`** — não `code`/`pairingCode` como a wiki sugere. **(codigo vence)**
>
> ✅ **Corrigido em 0.7.2 (#21).** Antes, o handler **engolia o erro** do `PairPhone` e retornava 200
> com `PairingCode` **vazio** (e o cliente nem estava conectado/aguardando-auth antes do `PairPhone`).
> Agora ele **sobe a instância, espera o websocket e retorna erros reais**. Em versões **< 0.7.2**,
> trate `PairingCode` vazio como falha e tenha retry.
>
> ⚠️ **Precisa de cliente já ativo:** `Pair` faz `i.clientPointer[instance.Id].PairPhone(...)`
> **sem checar nil** (confirmado no service). Se a instância nunca foi conectada (não há cliente em
> memória), o índice devolve `nil` e o `.PairPhone` causa **nil-pointer dereference → panic/HTTP 500**.
> Sempre rode `connect` antes do `pair`.

---

## Status — `GET /instance/status` (Auth)

Garante o cliente conectado (sobe se preciso) e devolve o estado atual.

Resposta **200**:
```json
{ "message": "success", "data": { "Connected": true, "LoggedIn": true, "Name": "João Silva" } }
```

| Campo | Origem | Descrição |
|-------|--------|-----------|
| `Connected` | `client.IsConnected()` | socket aberto com o WhatsApp |
| `LoggedIn` | `client.IsLoggedIn()` | sessão pareada e válida |
| `Name` | `client.Store.PushName` | só preenchido se logado |

> **`myJid` NÃO sai no JSON.** O `StatusStruct` tem o campo `myJid` **não exportado** (minúsculo) →
> Go não serializa. A wiki mostra `myJid` na resposta, mas o código **não o expõe**. Campos: apenas
> `Connected`, `LoggedIn`, `Name` (todos maiúsculos, sem json tag). Para o JID use `info`/`connect`.
> **(codigo vence)**

Estados (combinações de `Connected`/`LoggedIn`):

| Connected | LoggedIn | Significado |
|-----------|----------|-------------|
| false | false | criada, nunca conectada / sessão perdida |
| true | false | conectando — aguardando escanear QR |
| true | true | **conectado e ativo** |
| false | true | sessão válida, desconectada temporariamente |

Se não houver **nenhum** cliente e não conseguir subir → 400 `no active session found` / `client disconnected`.

> ✅ **Corrigido em 0.7.2 (#20).** Antes, após um **disconnect manual** o `/instance/status` retornava
> **400** até reiniciar o container. Agora retorna **200** com o status desconectado correto
> (`Connected:false`), então o polling detecta a queda certinho em vez de tratar 400 como erro de rede.

---

## Reconnect / Disconnect / Logout (Auth)

Header `apikey` = token, body `{}`. Diferenças:

| Ação | Rota | Mantém sessão? | Precisa QR depois? | Uso |
|------|------|----------------|--------------------|-----|
| **Reconnect** | POST `/instance/reconnect` | sim | não | após restart / queda de conexão |
| **Disconnect** | POST `/instance/disconnect` | sim | não | manutenção / pausa temporária |
| **Logout** | DELETE `/instance/logout` | **não** | **sim** | trocar de número / resetar sessão |

- **Reconnect:** passa por `ensureClientConnected` (se não houver cliente em memória, **tenta subir
  um novo** via `StartInstance` e espera 2s; se falhar → 500 `no active session found`), depois
  reconecta o socket. Não gera QR novo.
- **Disconnect:** só age se o cliente estiver `IsConnected() && IsLoggedIn()` — aí manda `kill` no
  cliente e **zera `instance.events`** no banco. Se não estava conectado/logado, loga warn e retorna
  200 **sem** zerar events. Também passa por `ensureClientConnected` antes; se não conseguir um
  cliente ativo → **500** (`no active session found` / `client disconnected`).
- **Logout:** chama `client.Logout()` no WhatsApp, marca `connected=false`, remove cliente e
  killChannel da memória. **Após logout é preciso escanear QR de novo.** Se não estava conectado →
  **400** `ignoring logout as it was not connected`. (Se estava conectado mas não logado, apenas
  desconecta e retorna 200.)

> **Códigos de erro divergem por rota.** `reconnect`/`disconnect` devolvem **500** em falha (inclusive
> quando `ensureClientConnected` não acha sessão), enquanto `logout`/`status`/`qr` devolvem **400**.

Caminho feliz → **200** `{"message":"success"}`.

```bash
curl -X POST   {baseUrl}/instance/reconnect  -H "apikey: MEU_TOKEN" -d '{}'
curl -X POST   {baseUrl}/instance/disconnect -H "apikey: MEU_TOKEN" -d '{}'
curl -X DELETE {baseUrl}/instance/logout     -H "apikey: MEU_TOKEN" -d '{}'
```

---

## Listar — `GET /instance/all` (AuthAdmin)

Header `apikey` = **global**. Lista só as instâncias do `CLIENT_NAME` do deploy. Para cada uma:
`connected` é recalculado (runtime) e **`proxy` é zerado (`""`)**.

```bash
curl {baseUrl}/instance/all -H "apikey: GLOBAL_API_KEY"
```
```json
{ "message": "success", "data": [
  { "id": "abc…", "name": "minha-inst",  "connected": true,  "jid": "5511999999999@s.whatsapp.net", "proxy": "" },
  { "id": "def…", "name": "suporte", "connected": false, "jid": "", "proxy": "" }
]}
```

## Info — `GET /instance/info/:instanceId` (AuthAdmin)

Header `apikey` = **global**. `:instanceId` é o **UUID** (`id`) — validado como UUID no repositório;
formato inválido → 500 `invalid UUID format: …`. Retorna o objeto `Instance` completo (com
`connected` recalculado e `proxy` zerado).

```bash
curl {baseUrl}/instance/info/3f2a…-uuid -H "apikey: GLOBAL_API_KEY"
```

> **`:instanceId` aqui é o UUID `id`, não o `name`.** A wiki usa `.../info/minha-inst` (nome), mas o
> repositório faz `uuid.Parse(instanceId)` e busca por `id`. Passar o nome → erro de UUID.
> **(codigo vence)** Vale para `delete`, `proxy`, `forcereconnect`, `logs`, `advanced-settings`.

## Delete — `DELETE /instance/delete/:instanceId` (AuthAdmin)

Header `apikey` = **global**. **Irreversível.** Faz logout+disconnect se ativo, limpa cliente/
killChannel/cache e, numa transação, apaga **labels**, **mensagens** (`source = id`) e a própria
instância.

```bash
curl -X DELETE {baseUrl}/instance/delete/3f2a…-uuid -H "apikey: GLOBAL_API_KEY"
```
→ **200** `{"message":"success"}`.

---

## Proxy (AuthAdmin)

### Definir — `POST /instance/proxy/:instanceId`
Body = `SetProxyStruct`:

| Campo (json) | Tipo | Obrigatório | Descrição |
|--------------|------|-------------|-----------|
| `host` | string | **sim** | host do proxy (vazio → 400 `host is required`) |
| `port` | string | **sim** | porta string (vazio → 400 `port is required`) |
| `username` | string | não | usuário |
| `password` | string | não | senha |
| `protocol` | string | não | normalizado por `NormalizeProxyProtocol(protocol, port)` |

Grava o proxy (JSON) na instância e **dispara `Reconnect` em background** para aplicar.

```bash
curl -X POST {baseUrl}/instance/proxy/3f2a…-uuid \
  -H "apikey: GLOBAL_API_KEY" -H "Content-Type: application/json" \
  -d '{ "host": "proxy.exemplo.com", "port": "8080", "username": "u", "password": "p" }'
```
```json
{ "message": "success", "data": {
  "protocol": "http", "host": "proxy.exemplo.com", "port": "8080", "hasAuth": true
}}
```
`hasAuth` = `username != "" && password != ""`. **Não** ecoa a senha.

### Remover — `DELETE /instance/proxy/:instanceId`
Zera `instance.proxy` e reconecta em background. → **200** `{"message":"success"}`.
```bash
curl -X DELETE {baseUrl}/instance/proxy/3f2a…-uuid -H "apikey: GLOBAL_API_KEY"
```

---

## Force reconnect — `POST /instance/forcereconnect/:instanceId` (AuthAdmin)

Recurso de recuperação: força a atualização do JID por número e reinicia o cliente. Body =
`ForceReconnectStruct`:

| Campo (json) | Tipo | Obrigatório | Descrição |
|--------------|------|-------------|-----------|
| `number` | string | **sim** | número a fixar no JID; vazio → 400 `number is required` |

Se a instância **já estiver conectada e logada** → erro `client already connected`. Senão:
`ForceUpdateJid` → reinicia cliente (aplica proxy se houver) → espera 2s → valida conexão/login
(`failed to connect` / `failed to login` se falhar).

```bash
curl -X POST {baseUrl}/instance/forcereconnect/3f2a…-uuid \
  -H "apikey: GLOBAL_API_KEY" -H "Content-Type: application/json" \
  -d '{ "number": "5511999999999" }'
```
→ **200** `{"message":"success"}`.

> ⚠️ **Confirmado no service:** a primeira linha de `ForceReconnect` faz
> `i.clientPointer[instanceId].IsConnected() && i.clientPointer[instanceId].IsLoggedIn()` **sem
> checar nil**. Se não houver cliente em memória, o índice devolve `nil` e isso causa **nil-pointer
> dereference → panic/HTTP 500**. (Curioso: mais adiante, ao reiniciar, o mesmo código já testa
> `!= nil` — só a checagem inicial está desprotegida.)

---

## Logs — `GET /instance/logs/:instanceId` (AuthAdmin)

Lê o arquivo `LOG_DIRECTORY/<instanceId>/instance.log` (JSON por linha), filtra e ordena por
timestamp **decrescente**. Query params:

| Param | Tipo | Default | Descrição |
|-------|------|---------|-----------|
| `start_date` | string `YYYY-MM-DD` | 7 dias atrás | início (parse inválido → default) |
| `end_date` | string `YYYY-MM-DD` | hoje | fim (ajustado p/ 23:59:59 UTC do dia) |
| `level` | string | todos | CSV; válidos: `INFO,ERROR,WARN,DEBUG` (case-insensitive). Inválido → 500 `nível de log inválido: …` |
| `limit` | int | 100 | máximo de registros |

> **Resposta é um array cru, sem envelope.** `logs` retorna **`[...]`** direto (não
> `{"message":"success","data":[...]}`). Se o arquivo não existir → `[]` (não erro).

```bash
curl "{baseUrl}/instance/logs/3f2a…-uuid?level=ERROR&limit=50&start_date=2026-06-01" \
  -H "apikey: GLOBAL_API_KEY"
```
```json
[ { "timestamp": "2026-07-01T10:30:00Z", "level": "INFO",
    "instance_id": "3f2a…-uuid", "message": "Instance connected successfully" } ]
```
Campos exatos do `LogEntry` (struct em `pkg/logger/logger.go`, json tags reais): `timestamp`
(time), `level` (string), `instance_id` (string), `message` (string) e `metadata`
(`json.RawMessage`, tag `metadata,omitempty` — só aparece quando não-vazio, e o logger atual nunca
o preenche). Os 4 primeiros saem sempre.

---

## Advanced settings

Struct `AdvancedSettings` (json tags exatos):

| Campo (json) | Tipo | Default | Efeito |
|--------------|------|---------|--------|
| `alwaysOnline` | bool | false | aparece sempre "online" |
| `rejectCall` | bool | false | rejeita chamadas de voz/vídeo automaticamente |
| `msgRejectCall` | string | `""` | mensagem enviada ao rejeitar chamada |
| `readMessages` | bool | false | marca mensagens recebidas como lidas |
| `ignoreGroups` | bool | false | ignora eventos de grupo |
| `ignoreStatus` | bool | false | ignora status/stories |

Aplicadas **em runtime** sem reconectar (o service sincroniza via
`UpdateInstanceAdvancedSettings`). Também podem ser passadas no `create` (campo `advancedSettings`).

### Ler — `GET /instance/:instanceId/advanced-settings` (Auth)
Header `apikey` = **token da instância** (é Auth, apesar do `:instanceId` no path). Resposta **sem
envelope** — o objeto direto:
```json
{ "alwaysOnline": false, "rejectCall": true, "msgRejectCall": "Não atendo chamadas",
  "readMessages": false, "ignoreGroups": true, "ignoreStatus": false }
```

### Gravar — `PUT /instance/:instanceId/advanced-settings` (Auth)
Body = `AdvancedSettings` (mesmos campos). Resposta **200** com formato próprio:
```json
{ "message": "Advanced settings updated successfully", "settings": { …os campos enviados… } }
```

> **É um PUT que sobrescreve tudo.** O update grava **todos** os 6 campos (mapa fixo); campos
> omitidos no body assumem o zero-value (bool→false, string→`""`). Envie o objeto **completo** para
> não zerar acidentalmente (ex.: mandar só `{"alwaysOnline":true}` apaga `msgRejectCall`).

```bash
curl -X PUT {baseUrl}/instance/3f2a…-uuid/advanced-settings \
  -H "apikey: MEU_TOKEN" -H "Content-Type: application/json" \
  -d '{ "alwaysOnline": true, "rejectCall": true, "msgRejectCall": "Envie mensagem",
        "readMessages": false, "ignoreGroups": true, "ignoreStatus": true }'
```

---

## Receita mínima — do zero ao "conectado"

```bash
# 1. Criar (global) — escolhe o token que vira a apikey da instância
curl -X POST {baseUrl}/instance/create -H "apikey: GLOBAL_API_KEY" -H "Content-Type: application/json" \
  -d '{ "name": "minha-inst", "token": "MEU_TOKEN" }'

# 2. Conectar (token) — sobe o cliente em background
curl -X POST {baseUrl}/instance/connect -H "apikey: MEU_TOKEN" -H "Content-Type: application/json" \
  -d '{ "subscribe": ["MESSAGE","CONNECTION","QRCODE"] }'

# 3. Aguardar ~3s e pegar o QR (campo Qrcode = PNG base64)
curl {baseUrl}/instance/qr -H "apikey: MEU_TOKEN"

# 4. Escanear no WhatsApp → Aparelhos conectados → Conectar um aparelho

# 5. Conferir estado até Connected+LoggedIn = true
curl {baseUrl}/instance/status -H "apikey: MEU_TOKEN"
```

---

## Pegadinhas (resumo)

- **Auth vs AuthAdmin:** rotas de operação usam o **token** no `apikey`; rotas de gestão usam a
  **global**. Errar isso → 401 `{"error":"not authorized"}` (string, não array).
- **Rotas Auth não têm `:instanceId`** — a instância sai do token. Única exceção com path:
  `advanced-settings` (ainda Auth).
- **`:instanceId` = UUID (`id`), não `name`.** O repositório faz `uuid.Parse`; passar o nome →
  `invalid UUID format`. Pegue o `id` no `create`/`all`.
- **QR e Pair devolvem campos com inicial MAIÚSCULA** (`Qrcode`/`Code`, `PairingCode`) — as structs
  não têm json tag. **Não** é `qrcode`/`code`/`pairingCode` como a wiki mostra.
- **`status` não expõe `myJid`** (campo não exportado). Use `info`/`connect` para o JID.
- **`pair` falha silenciosa:** erro de `PairPhone` vira 200 com `PairingCode` vazio.
- **`connect` é assíncrono:** `jid` volta vazio no primeiro connect; QR chega segundos depois.
- **`logs` e `advanced-settings` não usam o envelope** `{"message","data"}` — retornam o array/
  objeto cru.
- **PUT advanced-settings sobrescreve os 6 campos** — sempre envie o objeto completo.
- **`rabbitmqEnable`/`websocketEnable`/`natsEnable` são STRINGS** (`"true"`/`"false"`), não bool.
- **`proxy` é ocultado** (`""`) nas respostas de `all`/`info`.
- **`connected` é derivado do runtime** (`IsLoggedIn`), não da coluna crua do banco.
- **`logout` em instância desconectada → 400** (`disconnect` no mesmo caso → 200).

## Divergências doc-vs-código (código vence)

- Wiki usa porta **4000**; o default real é **8080**.
- Wiki no `create` cita `webhook`/`webhookEvents` no body — o `CreateStruct` **não tem** esses
  campos. Webhook e eventos são setados no **`connect`** (`webhookUrl` + `subscribe`).
- Wiki `disconnect`/`reconnect` como `POST` — confere; wiki às vezes escreve `POST /instance/logout`
  mas a rota real é **`DELETE /instance/logout`**.
- Wiki mostra `qr` → `{"qrcode","code"}` e `pair` → `{"pairingCode"}`/`{"code"}`; o código retorna
  **`Qrcode`/`Code`** e **`PairingCode`**.
- Wiki mostra `status` com `myJid`/`jid`; o código **não serializa** o JID no `status`.
- Wiki de advanced-settings lista campos da **Evolution API Node** (`msgCall`, `groupsIgnore`,
  `readStatus`, `syncFullHistory`) — o Go usa `msgRejectCall`, `ignoreGroups`, `ignoreStatus`
  (sem `readStatus`/`syncFullHistory`).
- Wiki chama `info`/`delete` por `name`; o código exige o **UUID `id`**.

## Ver também

- [SKILL.md](../SKILL.md) — auth, envelope, JID, health, licença, eventos.
- [messages.md](messages.md) — envio de mensagens (`/send/*`, `formatJid`).
- webhooks/eventos — catálogo dos 14 tipos e payloads.
