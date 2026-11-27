# Deploy, configuração, env vars, licença, storage e erros (Evolution Go)

Tudo de infraestrutura do **Evolution Go** (v0.7.3): variáveis de ambiente, os DOIS bancos
Postgres, Docker/Compose/Swarm, o **fluxo de licença** (503 até ativar), storage de mídia
MinIO/S3, telemetria, CORS, erros e FAQ. **Código-fonte é a verdade** — onde `.env.example` /
wiki divergirem do que `config.go`/`env.go` realmente lêem, o código vence e a divergência está
marcada. Todos os pontos abaixo foram confirmados contra `config.go`, `env.go`, `pkg/core/c0.go`,
`cmd/evolution-go/main.go` e `pkg/routes/routes.go`.

Base do módulo: `github.com/EvolutionAPI/evolution-go`. Imagem Docker: `evoapicloud/evolution-go`.

---

## 1. Variáveis de ambiente — tabela canônica

> ⚠️ **A verdade é `pkg/config/env/env.go`** (nomes reais que o código lê) + `pkg/config/config.go`
> (defaults e parsing). Os arquivos `.env.example` da raiz e de `docker/examples/` contêm nomes
> que **NÃO correspondem** ao que o código lê (ver §1.1). Use os nomes da coluna "Env (real)".

Legenda de "Obrigatória?": **SIM** = `panicIfEmpty`/`LogFatal` se vazia (o processo não sobe).

### Banco de dados

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `POSTGRES_USERS_DB` | SIM* | — | DSN do banco **users** (dados da API). URL `postgresql://user:pass@host:port/evogo_users?sslmode=disable` **ou** key=value `host=... dbname=...`. Se ausente, cai pro modo `POSTGRES_HOST/PORT/USER/PASSWORD/DB`. |
| `POSTGRES_AUTH_DB` | SIM* | — | DSN do banco **auth** (whatsmeow: chaves de criptografia/sessão). Mesmo formato. Ver §2 e a pegadinha do `CreateAuthDB`. |
| `POSTGRES_HOST` | condicional | — | Fallback host, usado só se `POSTGRES_USERS_DB` vazia. |
| `POSTGRES_PORT` | condicional | — | Fallback porta. |
| `POSTGRES_USER` | condicional | — | Fallback usuário. |
| `POSTGRES_PASSWORD` | condicional | — | Fallback senha. |
| `POSTGRES_DB` | condicional | — | Fallback nome do banco. |
| `DATABASE_SAVE_MESSAGES` | SIM | — | `true`/`false`. Salvar mensagens na tabela `messages`. `panicIfEmpty` — precisa estar setada. |

\* **Regra real** (config.go `Load`): o processo faz `LogFatal` se `POSTGRES_USERS_DB` **e** o
conjunto completo `POSTGRES_HOST/PORT/USER/PASSWORD/DB` estiverem ausentes. Ou seja, forneça a DSN
`POSTGRES_USERS_DB` **ou** as 5 variáveis discretas. `POSTGRES_AUTH_DB` é lido, mas ver pegadinha §7.

Auto-setup: se o banco alvo não existir, o Evolution Go tenta **criar** o database automaticamente
(`ensureDBExists` conecta no db `postgres` e roda `CREATE DATABASE`). Se falhar, só loga warning e
segue tentando conectar.

### Segurança / identidade

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `GLOBAL_API_KEY` | SIM | — | Chave global de admin (`apikey` das rotas AuthAdmin). **Também serve como chave de licença**: se não houver licença salva, o Go tenta ativar usando essa chave junto ao servidor de licença (§4). `panicIfEmpty`. |
| `CLIENT_NAME` | não | — | Nome do cliente/deploy (aparece no objeto Instance como `client_name`). |
| `OS_NAME` | não | — | Nome do SO exibido no WhatsApp (aparelho conectado). Ex.: `Evolution GO`, `Linux`. |
| `EVOLUTION_OPERATOR_EMAIL` | não | — | **(0.7.2)** E-mail usado no 1º registro **manual** de licença. Se setado, no startup o serviço chama `/v1/register/auto` e **ativa a licença sozinho, sem navegador** (headless). Se o e-mail ainda não estiver registrado, cai no fluxo manual. |
| `PASSKEY_PUBLIC_URL` | só p/ passkey | — | **(0.7.2)** URL **pública** desta API, alcançável **pelo navegador** onde o WhatsApp Web abre (a extensão `passkey-helper` chama do origin `web.whatsapp.com`). Necessária **só** p/ contas travadas por passkey. Sem ela, o botão "Abrir WhatsApp Web" fica desabilitado. Ver [passkey.md](passkey.md). |
| `SERVER_PORT` | na prática **sim** | — | Porta HTTP do Gin. Lida **direto** por `os.Getenv("SERVER_PORT")` no `main.go` (`srv.Addr = ":" + os.Getenv("SERVER_PORT")`), **não** em `config.go` — por isso não há default embutido no binário. `.env` da raiz usa `8080`; exemplos docker usam `4000`. Sem a var, `Addr` vira `":"` (indefinido) → **sempre defina**. |

\*\* **Confirmado no `main.go`:** `SERVER_PORT` é lida por `os.Getenv` no bootstrap (não em `config.go`),
sem fallback embutido. O `.env.example` da raiz traz `8080`; todos os compose de `docker/examples/`
usam `4000`; o `Dockerfile` **não** fixa porta. Trate `SERVER_PORT` como obrigatória-na-prática e
exponha a mesma porta no compose.

### Debug e logs — **ATENÇÃO à divergência (§1.1)**

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `DEBUG_ENABLED` | não | vazio | Nível de debug do whatsmeow (campo `WaDebug` da struct). No código a constante se chama `WA_DEBUG` mas o **valor lido é `DEBUG_ENABLED`**. Também: quando uma env obrigatória falta, `panicIfEmpty` só imprime "You are NOT on development mode" se `os.Getenv("DEBUG_ENABLED") != "1"` (ou seja, `DEBUG_ENABLED=1` marca modo de desenvolvimento). |
| `LOG_TYPE` | não | vazio | Tipo de log (`console`/`file`). No código a constante se chama `LOGTYPE` mas o **valor lido é `LOG_TYPE`**. |
| `LOG_DIRECTORY` | não | `./logs` | Diretório dos arquivos de log. |
| `LOG_MAX_SIZE` | não | `100` | Tamanho máx. do arquivo de log em MB (rotação). `0`/vazio → 100. |
| `LOG_MAX_BACKUPS` | não | `5` | Nº máx. de arquivos de backup. `0`/vazio → 5. |
| `LOG_MAX_AGE` | não | `30` | Dias de retenção. `0`/vazio → 30. |
| `LOG_COMPRESS` | não | `true` | Comprime logs rotacionados. Vazio → `true`; qualquer valor ≠ `"true"` → `false`. |

### Conexão / WhatsApp

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `CONNECT_ON_STARTUP` | não | `false` | Reconectar instâncias automaticamente ao subir. |
| `WEBHOOK_FILES` | não | `true` | Enviar arquivos de mídia junto no payload do webhook. Vazio → `true`. |
| `WEBHOOK_URL` | não | vazio | URL global de webhook (fallback quando a instância não tem webhook próprio). |
| `QRCODE_MAX_COUNT` | não | `5` | Quantos QR codes gerar antes de desistir da conexão. |
| `CHECK_USER_EXISTS` | não | `true` | Checar se o número existe no WhatsApp antes de enviar. Só vira `false` se explicitamente `"false"`. |
| `WHATSAPP_VERSION_MAJOR` | não | `0` | Versão do protocolo WhatsApp Web (major). Vazio → 0 (usa a padrão da lib). |
| `WHATSAPP_VERSION_MINOR` | não | `0` | Versão (minor). |
| `WHATSAPP_VERSION_PATCH` | não | `0` | Versão (patch). |

### Eventos / filas

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `EVENT_IGNORE_GROUP` | não | `false` | Ignora eventos de **grupos**. |
| `EVENT_IGNORE_STATUS` | não | `false`*** | Ignora eventos de **status/stories**. |
| `AMQP_URL` | não | vazio | URL do RabbitMQ. Se setada, é **validada**: precisa começar com `amqp://`/`amqps://` e ter host, senão `LogFatal`. Vazia = RabbitMQ desligado. |
| `AMQP_GLOBAL_ENABLED` | não | `false` | Habilita emissão global de eventos no RabbitMQ. |
| `AMQP_GLOBAL_EVENTS` | não | vazio | Lista separada por vírgula dos eventos globais (ex.: `messages.upsert,connection.update`). |
| `AMQP_SPECIFIC_EVENTS` | não | vazio | Lista de eventos "específicos" (por instância). |
| `NATS_URL` | não | vazio | URL do NATS. Vazia = NATS desligado. |
| `NATS_GLOBAL_ENABLED` | não | `false` | Habilita eventos globais no NATS. |
| `NATS_GLOBAL_EVENTS` | não | vazio | Lista separada por vírgula. |

\*\*\* Default no **código** é `false` (a struct só vira `true` se a env for a string `"true"`). Os
exemplos docker sugerem `EVENT_IGNORE_STATUS=true`, mas isso é escolha do exemplo, **não** default do
binário.

### Storage de mídia (MinIO/S3) — ver §5

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `MINIO_ENABLED` | não | `false` | Liga o storage de mídia. Só quando `"true"` o bloco MinIO é carregado. |
| `MINIO_ENDPOINT` | SIM se enabled | — | Host:porta do MinIO/S3 (ex.: `minio:9000`, `s3.amazonaws.com`). `panicIfEmpty`. |
| `MINIO_ACCESS_KEY` | SIM se enabled | — | Access key. `panicIfEmpty`. |
| `MINIO_SECRET_KEY` | SIM se enabled | — | Secret key. `panicIfEmpty`. |
| `MINIO_BUCKET` | SIM se enabled | — | Nome do bucket. `panicIfEmpty`. |
| `MINIO_USE_SSL` | não | `false` | `true` → https no endpoint. |
| `MINIO_REGION` | não | vazio | Região S3 (ex.: `us-east-1`). |

### Proxy global (opcional) — ver skill principal para proxy por instância

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `PROXY_PROTOCOL` | não | inferido | `http`, `https` ou `socks5`. Em `config.go` o valor é lido **cru** (`os.Getenv(PROXY_PROTOCOL)`, sem default e sem inferência) e repassado ao campo `ProxyProtocol`. Quando vazio, a escolha do esquema é **inferida pela porta** no código que aplica o proxy à conexão (fora dos 4 arquivos de config/core): 1080/2080/42000-43000 → socks5; senão http. |
| `PROXY_HOST` | não | vazio | Host do proxy. |
| `PROXY_PORT` | não | vazio | Porta. |
| `PROXY_USERNAME` | não | vazio | Usuário (auth). |
| `PROXY_PASSWORD` | não | vazio | Senha. |

> ⚠️ **Breaking change v0.7.0 (proxy):** antes tudo era forçado como SOCKS5. Agora, quando
> `PROXY_PROTOCOL` está vazio, o esquema é inferido pela porta. Se rodar SOCKS5 em porta fora de
> 1080/2080/42000-43000, **defina `PROXY_PROTOCOL=socks5`** explicitamente ou o proxy cai pra HTTP.

### Conversor de áudio (opcional)

| Env (real) | Obrigatória? | Default | O que faz |
|---|---|---|---|
| `API_AUDIO_CONVERTER` | não | vazio | URL de um serviço externo de conversão de áudio (PTT/opus). Se vazio, o container já traz `ffmpeg` embutido (Dockerfile instala `ffmpeg`) para conversão local. |
| `API_AUDIO_CONVERTER_KEY` | não | vazio | Chave de auth do serviço acima. |

### 1.1 Divergência crítica `.env.example` × código (REGISTRE)

O código lê nomes **diferentes** dos que os arquivos de exemplo mostram. Copiar o `.env.example`
literalmente faz variáveis serem **silenciosamente ignoradas**:

| No `.env.example` (raiz e docker) | Nome REAL lido pelo código | Efeito de usar o do exemplo |
|---|---|---|
| `WADEBUG=DEBUG` / `WADEBUG=INFO` | `DEBUG_ENABLED` | `WADEBUG` é **ignorada**; debug não muda. Para ligar debug de verdade, use `DEBUG_ENABLED`. |
| `LOGTYPE=console` | `LOG_TYPE` | `LOGTYPE` é **ignorada**; use `LOG_TYPE`. |

Motivo: em `env.go`, as constantes têm nomes de código antigos (`WA_DEBUG`, `LOGTYPE`) mas o
**valor** de cada constante — que é o nome real da env — é `"DEBUG_ENABLED"` e `"LOG_TYPE"`:

```go
WA_DEBUG = "DEBUG_ENABLED"
LOGTYPE  = "LOG_TYPE"
```

**Regra prática:** use `DEBUG_ENABLED` e `LOG_TYPE` nos seus `.env`/compose. As demais variáveis dos
exemplos (`SERVER_PORT`, `POSTGRES_*`, `MINIO_*`, `AMQP_*`, `NATS_*`, `EVENT_*`, `PROXY_*`,
`LOG_MAX_*`, `QRCODE_MAX_COUNT`, `CHECK_USER_EXISTS`) batem com os nomes reais.

---

## 2. Os DOIS bancos (auth vs users) e por quê

O Evolution Go usa **dois** databases PostgreSQL separados. No `main.go` o banco **auth** é aberto por
`initPostgresAuthDB(cfg.PostgresAuthDB)` (lê `POSTGRES_AUTH_DB`) e o banco **users** por
`cfg.CreateUsersDB()` (lê `POSTGRES_USERS_DB`) — ou seja, **quando você define `POSTGRES_AUTH_DB`, os
dois bancos são de fato separados**. Se `POSTGRES_AUTH_DB` estiver vazia, o auth cai para um SQLite
local (`dbdata/users.db`). Existe um método `config.CreateAuthDB` com bug (caixa abaixo), mas ele
**não está no caminho principal** — o `main.go` não o chama.

| Banco | Env | Guarda | Criticidade de backup |
|---|---|---|---|
| **`evogo_auth`** | `POSTGRES_AUTH_DB` | Dados técnicos do **whatsmeow**: chaves de criptografia, device, sessões, contatos sincronizados (tabelas `whatsmeow_*`). | **CRÍTICO** — sem backup, cada instância precisa reescanear QR ao reiniciar. |
| **`evogo_users`** | `POSTGRES_USERS_DB` | Dados da **aplicação**: tabela `instances`, `messages` (opcional), `labels`, webhooks/eventos, e a tabela `runtime_configs` da licença (§4). | Importante, mas recuperável. |

- **Auto-migration**: na primeira subida, as tabelas são criadas automaticamente (GORM
  `AutoMigrate` + whatsmeow gerencia as suas). Nunca remove/altera tabelas existentes.
- **Cascata**: deletar uma instância apaga em cascata as `messages` e `labels` dela.
- **Pool de conexões** (fixo no código, GORM e sql.DB): `MaxOpenConns=25`, `MaxIdleConns=5`,
  `ConnMaxLifetime=5min`, `ConnMaxIdleTime=1min`.
- **`init-db.sql`** (docker/examples): só cria os dois databases vazios —
  `CREATE DATABASE evogo_auth; CREATE DATABASE evogo_users;`. É montado em
  `/docker-entrypoint-initdb.d/` do container Postgres.

> ⚠️ **Sobre `config.CreateAuthDB` (método com bug, mas NÃO usado no caminho principal):** o método
> `config.CreateAuthDB` realmente usa **`c.postgresUsersDB`** em vez de `PostgresAuthDB` — se fosse
> chamado, abriria o auth no DSN de users. **Porém o `main.go` NÃO usa esse método:** ele abre o banco
> auth com a função local **`initPostgresAuthDB(cfg)`**, que lê `config.PostgresAuthDB` corretamente
> (e cai para o SQLite `dbdata/users.db` só quando `POSTGRES_AUTH_DB` está vazia). Conclusão: **com
> `POSTGRES_AUTH_DB` setada, a separação física acontece de verdade**. O bug em `CreateAuthDB` é código
> morto no path atual (nenhum `.Call`/uso em `main.go`) — só viraria problema se algum ponto passar a
> chamá-lo. Até a 0.7.2 ele não é religado.

---

## 3. Docker, Compose, Swarm, Dockerfile, Makefile

### 3.1 Dockerfile (multi-stage)

- **build**: `golang:1.25.0-alpine`, `CGO_ENABLED=1`, `go build -ldflags "-X main.version=${VERSION}"`,
  saída `server`. **Desde 0.7.2 usa o whatsmeow oficial** (`go.mau.fi/whatsmeow`, sem o submódulo `whatsmeow-lib`/replace) e libs nativas
  (`libjpeg-turbo`, `libwebp`).
- **final**: `alpine:3.19.1` + `tzdata ffmpeg libjpeg-turbo libwebp`. `TZ=America/Sao_Paulo`.
  Copia `server`, `manager/dist` (SPA do Manager) e `VERSION`. `ENTRYPOINT ["/app/server"]`.
- **Sem `EXPOSE`/porta fixa** no Dockerfile — a porta vem de `SERVER_PORT`/mapeamento do compose.

### 3.2 `docker-compose.yml` (básico)

Serviços `evolution-go` (imagem `evoapicloud/evolution-go:latest`, porta `4000:4000`) + `postgres`
(`postgres:15-alpine`). Volumes: `evolution_data:/app/dbdata`, `evolution_logs:/app/logs`,
`postgres_data`, e o `init-db.sql` montado no Postgres. Rede bridge `evolution_network`.

```yaml
services:
  evolution-go:
    image: evoapicloud/evolution-go:latest
    ports: ["4000:4000"]
    environment:
      SERVER_PORT: 4000
      GLOBAL_API_KEY: "sua-chave-api-segura-aqui"
      POSTGRES_AUTH_DB:  "postgresql://postgres:postgres@postgres:5432/evogo_auth?sslmode=disable"
      POSTGRES_USERS_DB: "postgresql://postgres:postgres@postgres:5432/evogo_users?sslmode=disable"
      DATABASE_SAVE_MESSAGES: "false"
      # use os nomes REAIS (ver §1.1):
      DEBUG_ENABLED: "INFO"
      LOG_TYPE: "console"
      CONNECT_ON_STARTUP: "false"
    volumes:
      - evolution_data:/app/dbdata
      - evolution_logs:/app/logs
    depends_on: [postgres]
```

> ⚠️ Os compose oficiais trazem `WADEBUG`/`LOGTYPE` — troque por `DEBUG_ENABLED`/`LOG_TYPE`.

### 3.3 `docker-compose.full.yml`

Igual ao básico + **RabbitMQ** (`rabbitmq:3-management-alpine`, portas 5672/15672) e **MinIO**
(`minio/minio`, portas 9000/9001, console `--console-address :9001`). Traz o bloco completo de
`AMQP_*`, `NATS_*`, `MINIO_*` e `DATABASE_SAVE_MESSAGES: "true"`. Use como referência de deploy
com filas + storage.

### 3.4 `docker-compose.swarm.yml`

Para Docker Swarm + Traefik. Volumes/rede `external`. Labels Traefik:
`traefik.http.services.evolution_go.loadbalancer.server.port=4000`, entrypoint `websecure`,
`certresolver=letsencryptresolver`. `deploy.placement: node.role == manager`,
`restart_policy: on-failure` (3 tentativas). Ajuste o `Host()` para seu domínio.

### 3.5 Makefile / COMMANDS.md

| Comando | O que faz |
|---|---|
| `make setup` | `deps` + `swagger` — setup completo do ambiente de dev. |
| `make dev` | Roda em modo dev: `go run -ldflags ... main.go -dev`. |
| `make run` | Roda em modo produção. |
| `make watch` | Hot reload (requer `air`). |
| `make build` / `build-linux` / `build-windows` / `build-all` | Compila binários. |
| `make docker-build` | `docker build --build-arg VERSION=$(VERSION) -t evolution-go:latest .` |
| `make docker-run` | `docker run -p 4000:4000 --env-file .env evolution-go:latest` |
| `make docker-compose-up` / `-down` / `-logs` | Orquestra o compose. |
| `make test` / `test-coverage` / `test-race` / `bench` | Testes. |
| `make check` | `fmt` + `vet` + `lint` + `test`. |
| `make migrate-up` / `migrate-down` | Só rodam se existir dir `migrations/` (normalmente não). |
| `make status` | `curl http://localhost:4000/health` — **cuidado:** `/health` não está na allowlist do gate de licença (§7); a rota de health confirmada é `GET /server/ok`. |

Versão é lida do arquivo `VERSION` (fallback ldflags). Atual: **`0.7.3`** (2026-11-12).

> **0.7.3 — atualização obrigatória.** Desde 2026-11-02 o WhatsApp recusa o cliente da 0.7.2 com
> **`Client outdated (405)`** (todas as instâncias caem). Use `evoapicloud/evolution-go:0.7.3`; sessões voltam sem novo QR.
> Também corrige o **vazamento de conexões** no `POSTGRES_AUTH_DB` (cada connect/reconnect abria um pool novo):
> agora é um pool único (25 abertas / 5 ociosas). O store whatsmeow migra para schema v16 no boot (reversível p/ 0.7.2).
> Build do fonte: **Go 1.26** (`golang:1.26.10-alpine`). **Prefira tag fixa (`:0.7.3`) a `:latest`** em produção.

---

## 4. Licença — 503 até ativar, Manager, heartbeat (`pkg/core/c0.go`)

O Evolution Go tem um **gate de licença** obrigatório. Sem licença ativa, **toda rota de API
retorna HTTP 503**. O código está ofuscado (nomes tipo `_h7dl`, `_jw`), mas a mecânica é clara.

### 4.1 Servidor de licença

- Host montado em runtime (`_hcg()`): por padrão é reconstruído concatenando fragmentos de string
  (`"h"+"tt"+"ps"+"://"+…`) resultando em `https://license.evolutionfoundation.com.br`. Há um
  caminho alternativo por XOR/hex (`_kw3v`) que só é usado se duas variáveis internas estiverem
  preenchidas — no código de `main` elas ficam vazias, então vale o fragmento concatenado.
- Comunicação assinada: header `X-Api-Key: <apikey da licença>` +
  `X-Signature: HMAC-SHA256(body, apikey)`. Client HTTP com timeout de 10s.

### 4.2 Estado em runtime (`runtime_configs`)

Tabela GORM `runtime_configs` (no banco users), colunas `id, key, value, created_at, updated_at`,
`key` único. Chaves usadas:

| key | conteúdo |
|---|---|
| `instance_id` | UUID v4 estável do deploy (derivado de hostname+MAC, ou aleatório). |
| `api_key` | a chave de licença efetiva (após ativação). |
| `tier` | tier (nível da licença). |
| `customer_id` | id do cliente. |

`instance_id`: gerado de `hostname|MAC` (determinístico) ou `crypto/rand` se não houver; persiste
em `runtime_configs`.

### 4.3 Fluxo de ativação (`InitializeRuntime`)

1. **Licença salva?** Se há `api_key` em `runtime_configs`, ativa direto (marca `IsActive=true`,
   dispara notificação remota `/v1/activate` em background, não-bloqueante).
2. **Senão, tem `GLOBAL_API_KEY`?** Tenta ativar usando a **`GLOBAL_API_KEY` como chave de
   licença** (`_jw` → `POST /v1/activate`). Se o servidor responder `status: "active"`, a licença
   é **salva** em `runtime_configs` e ativada. Se falhar, fica **inativo** (503).
3. **Senão** → inativo, imprime o banner "License Registration Required" e sobe em modo 503.

Banner impresso quando inativo:
```
  ╔══════════════════════════════════════════════════════════╗
  ║              License Registration Required               ║
  ╚══════════════════════════════════════════════════════════╝
  Server starting without license.
  API endpoints will return 503 until license is activated.
  Use GET /license/register to get the registration URL.
```

### 4.4 Rotas de licença (grupo `/license`, sem apikey, liberadas pelo gate)

| Método + path | Auth | Body/Query | O que faz |
|---|---|---|---|
| `GET /license/status` | nenhum | — | Estado: `{"status":"active"|"inactive","instance_id":"...","api_key":"AB12CD34...cd34"}` — `api_key` só aparece se houver chave e vem **mascarado** como `<8 primeiros>...<4 últimos>` (`rc._h7dl[:8]+"..."+últimos4`). |
| `GET /license/register` | nenhum | query `redirect_uri` (opcional) | Contata `POST /v1/register/init` no servidor de licença e devolve `{"status":"pending","register_url":"..."}`. Se já ativa: `{"status":"active"}`. |
| `GET /license/activate` | nenhum | query `code=<authorization_code>` | Troca o code por api_key (`POST /v1/register/exchange`), ativa e salva. Sem `code` → 400. |

**Manager** (SPA React em `/manager`): a forma "oficial" de ativar é abrir
`{baseUrl}/manager/login`. O gate, quando bloqueia, devolve exatamente esse link:

```json
{
  "error": "service not activated",
  "code": "LICENSE_REQUIRED",
  "register_url": "https://SEU_HOST/manager/login",
  "message": "License required. Open the manager to activate your license."
}
```
HTTP **503**.

### 4.5 Heartbeat e shutdown

- **Heartbeat** a cada **30 minutos** (`hbInterval = 30 * time.Minute`) → `POST /v1/heartbeat` com
  `{instance_id, uptime_seconds, version}` e, se houve tráfego, `telemetry_bundle:
  {messages_sent, messages_recv}` (contadores zerados a cada envio; re-somados se o POST falhar).
  Falha de heartbeat é **não-bloqueante** (só loga warning).
- **Shutdown**: `POST /v1/deactivate` com `{instance_id}` (timeout 5s), best-effort.

### 4.6 Allowlist do gate (rotas que funcionam SEM licença)

`GateMiddleware` deixa passar sem validar licença:
`/health`, `/server/ok`, `/favicon.ico`, `/license/status|register|activate`, tudo sob `/manager`
e `/assets`, `/swagger*`, `/ws`, e assets estáticos (`.svg .css .js .png .ico .woff2 .woff .ttf`).
**Todo o resto → 503 até ativar.**

---

## 5. Storage de mídia (MinIO / S3) — `pkg/storage/minio`

Ligado por `MINIO_ENABLED=true`. Compatível com MinIO, Amazon S3, Backblaze B2 e afins (S3 v4).

- **Cliente**: `minio-go/v7`, `NewStaticV4(accessKey, secretKey, "")`, `Secure=MINIO_USE_SSL`,
  `Region=MINIO_REGION`.
- **Política de bucket**: tenta setar policy pública de leitura (`s3:GetObject` para `Principal:*`).
  Se o provider não suportar (ex.: Backblaze), só loga warning e segue — o acesso passa a depender
  das **URLs pré-assinadas**.
- **Prefixo/pasta**: todo arquivo vai para `evolution-go-medias/{fileName}` no bucket.
- **URL retornada**: **presigned GET com validade de 7 dias** (`time.Hour*24*7`). Ou seja, mesmo
  com policy pública, o que o webhook/API entrega é uma URL assinada temporária.
- **Interface** (`MediaStorage`): `Store(ctx, data, fileName, contentType) → url`,
  `Delete(ctx, fileName)`, `GetURL(ctx, fileName)`. `Delete`/`GetURL` resolvem o path: se o nome já
  tem `/` é tratado como caminho completo; senão assume `evolution-go-medias/`.
- **Quando salva mídia**: no processamento de eventos do whatsmeow (mídia recebida) e no envio; o
  binário faz upload e substitui o conteúdo por uma URL. Com `WEBHOOK_FILES=true`, arquivos vão no
  payload do webhook. Sem MinIO, a mídia sai em base64/URL do WhatsApp conforme o fluxo.

> **Sticker → S3 (fix v0.7.0):** se `webp.Decode`/`png.Encode` falhar, o binário agora **mantém os
> bytes `.webp` crus** e ainda envia ao bucket (antes o sticker sumia do webhook).

Exemplo de bloco de env (S3 AWS):
```env
MINIO_ENABLED=true
MINIO_ENDPOINT=s3.us-east-1.amazonaws.com
MINIO_ACCESS_KEY=AKIA...
MINIO_SECRET_KEY=...
MINIO_BUCKET=evolution-media
MINIO_USE_SSL=true
MINIO_REGION=us-east-1
```

---

## 6. Telemetria

Existem **dois** canais de telemetria na fonte:

1. **Telemetria de rota** (`pkg/telemetry/telemetry.go`): existe um middleware Gin que *dispararia*, a
   cada request em goroutine, `POST https://log.evolution-api.com/telemetry` com
   `{route, apiVersion:"evo-go", timestamp}` (só a rota via `c.FullPath()` — nenhum body, número ou conteúdo).
   > ✅ **Mas está DESLIGADO:** o `main.go` **não importa** `pkg/telemetry` nem registra esse middleware —
   > nem `main()` nem `setupRouter()` têm um `r.Use(telemetry...)`. Isso condiz com o CHANGELOG **v0.7.0**
   > (*"Telemetry removed"*). O arquivo continua no repo, porém **não é executado**. Se um fork religar o
   > `r.Use(...)`, o envio de rota volta a ficar ativo.

2. **Telemetria de licença** (§4.5): no `telemetry_bundle` do heartbeat vão apenas contadores
   agregados `messages_sent` / `messages_recv` (números, sem conteúdo), a cada 30 min, para o
   servidor de licença.

Não há coleta de conteúdo de mensagens em nenhum dos dois canais.

---

## 7. CORS, health, Swagger, Manager

- **CORS**: middleware global **allow-all**, aplicado antes de todas as rotas (CHANGELOG v0.6.1).
  Aceita headers `apikey`, `ApiKey`, `Authorization` (mas o código de auth lê `apikey`).
- **Health**: `GET /server/ok` → `{"status":"ok"}` (público, na allowlist do gate). **Não existe**
  payload de versão em `/` como na Evolution API Node.
  > ⚠️ O `make status` chama `/health`, mas **não existe rota `/health`** — em `pkg/routes/routes.go`
  > só há `eng.GET("/server/ok", r.serverHandler.ServerOk)`; nenhum handler registra `/health`. O path
  > `/health` está apenas na allowlist do `GateMiddleware` (`c0.go`, junto de `/server/ok`), o que só
  > o dispensa do gate de licença — não cria a rota. Resultado: **`make status` retorna 404** mesmo com
  > o servidor no ar. Use **`GET /server/ok`** → `{"status":"ok"}` para health check.
- **Swagger UI**: `{baseUrl}/swagger/index.html` (liberado pelo gate).
- **Manager (SPA)**: `{baseUrl}/manager` (login em `/manager/login`), servido de `manager/dist`.

---

## 8. Erros e códigos comuns

| HTTP | Corpo típico | Causa | Resolução |
|---|---|---|---|
| **401** | `{"error":"not authorized"}` (string única — **não** array como na Node) | `apikey` ausente/errada. AuthAdmin exige a `GLOBAL_API_KEY`; Auth exige o **token da instância**. | Envie `apikey: <token da instância>` (ou a global para rotas AuthAdmin). |
| **400** | `{"error":"number is required and cannot be empty"}` | Campo `number` vazio (middleware JID). | Preencha o número. |
| **400** | `{"error":"Invalid number format: ..."}` | Formato de JID inválido. | Use `5511999999999` (DDI+DDD+número) ou JID completo. |
| **404** | `{"error":"Instance not found"}` | Instância inexistente. | Verifique o nome / crie via `POST /instance/create`. |
| **409** | `{"error":"Instance already exists"}` | Nome duplicado no create. | Use nome único. |
| **500** | `{"error":"Database connection failed"}` | Postgres fora do ar / DSN errada. | Cheque `POSTGRES_AUTH_DB`/`POSTGRES_USERS_DB` e conectividade. |
| **503** | `{"error":"service not activated","code":"LICENSE_REQUIRED",...}` | **Licença não ativada** (gate). | Abra `/manager/login` e ative, ou defina `GLOBAL_API_KEY` válida (§4). |

> As mensagens de erro da wiki (`"Unauthorized"`, `"Instance is not connected"`, etc.) são
> ilustrativas; o **corpo real de auth** confirmado no código é `{"error":"not authorized"}`.
> Envelope de sucesso típico: `{"message":"success","data":{...}}`.

---

## 9. FAQ / operação

- **Não sobe / faz `LogFatal` no boot?** Falta env obrigatória: `GLOBAL_API_KEY`,
  `DATABASE_SAVE_MESSAGES`, e ao menos `POSTGRES_USERS_DB` (ou o conjunto `POSTGRES_HOST/PORT/
  USER/PASSWORD/DB`). Com MinIO ligado, faltam `MINIO_ENDPOINT/ACCESS_KEY/SECRET_KEY/BUCKET`.
- **Tudo responde 503?** Licença não ativada — abra `/manager/login` (§4). `GET /license/status`
  mostra o estado.
- **Debug não muda mexendo em `WADEBUG`?** Nome errado — use **`DEBUG_ENABLED`** (§1.1).
- **Logs não mudam com `LOGTYPE`?** Use **`LOG_TYPE`**.
- **AMQP não sobe / `LogFatal` de AMQP?** `AMQP_URL` tem que ser `amqp://`/`amqps://` com host, ou
  vazia. Vazia = RabbitMQ desligado.
- **QR não aparece / expira?** Validade ~40s; regenera até `QRCODE_MAX_COUNT` (default 5).
- **Perdi as sessões ao reiniciar?** Faltou backup/persistência do banco **auth** (`evogo_auth`).
  É o banco crítico (chaves de criptografia). Persista o volume do Postgres.
- **Mídia expira nos webhooks?** URLs do MinIO são **presigned de 7 dias** (§5). Baixe/reprocesse
  dentro desse prazo, ou sirva pela policy pública do bucket.
- **Gerar uma boa `GLOBAL_API_KEY`:** `uuidgen` ou `openssl rand -hex 32`.
- **Capacidade** (estimativa da wiki): 1GB/1core ≈ 5-10 instâncias; 4GB/4cores ≈ 50-100;
  8GB/8cores ≈ 200+. Impacta: volume de mensagens, `DATABASE_SAVE_MESSAGES`, mídia, webhook×filas.

---

## Cross-refs

- Autenticação, criação de instância, objeto Instance: `SKILL.md` da skill evolution-go.
- Envio de mensagens, JID/`@lid`, formatJid: [messages.md](messages.md).
- Webhooks e catálogo de 14 eventos (+ALL): [webhooks-events.md](webhooks-events.md).
- RabbitMQ/NATS/WebSocket (os 4 transportes de eventos e como habilitá-los por instância):
  [webhooks-events.md](webhooks-events.md) (não há `integrations.md` nesta skill; o transporte é
  documentado junto dos eventos). As env vars `AMQP_*`/`NATS_*` estão na §1 deste arquivo.
