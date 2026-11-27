# Gestão de conexão e estados (quedas, reconexão sem perder a instância)

Como o Evolution Go gerencia o ciclo de vida da conexão de cada instância: quais estados existem,
**como saber na hora que cai**, o que reconecta sozinho, o que **não** reconecta, e como reconectar
**sem perder a instância**. Fonte da verdade: `pkg/whatsmeow/service/whatsmeow.go` (event handler +
`StartClient`/`StartInstance`/`ReconnectClient`/`ConnectOnStartup`) e `pkg/instance/service/instance_service.go`.

> **TL;DR operacional**
> - A sessão (device/credenciais) vive no **auth DB** (`POSTGRES_AUTH_DB`), não em memória. **Faça backup dele.**
> - **Queda transitória (`Disconnected`) se auto-cura** — a app chama `ReconnectClient` sozinha. Você não faz nada.
> - **`ConnectFailure` NÃO reconecta sozinho** → chame `POST /instance/reconnect`.
> - **`LoggedOut` = sessão morta pelo WhatsApp** → precisa **re-parear (QR/pairing novo)**. A instância (registro) sobrevive.
> - **Para NÃO perder a instância: nunca chame `DELETE /instance/logout` nem `DELETE /instance/delete`.** Eles destroem a sessão.
> - No boot, **`CONNECT_ON_STARTUP=true`** religa todas as instâncias **sem QR**.

## 1. Os dois estados reais (whatsmeow)

Cada instância tem dois booleanos independentes, checados ao vivo no cliente:

| Estado | Método | Significado |
|--------|--------|-------------|
| **Connected** | `client.IsConnected()` | O **websocket** está aberto (transporte no ar). |
| **LoggedIn** | `client.IsLoggedIn()` | Há **sessão válida** (device pareado; `Store.ID != nil`). |

Combinações:
- `IsConnected=false` → sem websocket (caiu, ou nunca subiu).
- `IsConnected=true, IsLoggedIn=false` → conectado mas **sem sessão** → está esperando **QR/pairing**.
- `IsConnected=true, IsLoggedIn=true` → **operacional** (pode enviar/receber).

No banco (`users` DB, tabela `instances`) há dois campos persistidos pelo event handler a cada transição:
`connected` (bool) e `disconnect_reason` (string — o motivo humano da última queda). **Atenção:**
`GET /instance/status`, `/all` e `/info` recomputam `connected` **ao vivo** (`IsLoggedIn`) — pode divergir
do valor persistido no banco entre um evento e o `UpdateConnected`.

## 2. Auto-reconnect: como REALMENTE funciona (leia — é contraintuitivo)

- **O auto-reconnect embutido do whatsmeow está DESLIGADO:** `client.EnableAutoReconnect = false`
  (whatsmeow.go). O loop de auto-reconnect próprio da app também foi removido
  (`// Removed auto-reconnect logic to prevent infinite loops`).
- **A reconexão é dirigida por EVENTO**, não por polling. O único gatilho automático é o evento
  **`Disconnected`** (websocket fechado pelo servidor): o handler dispara, em goroutine,
  `ReconnectClient(instanceId)` → **"simular restart"**: desconecta o cliente, remove o event handler,
  manda kill, limpa `clientPointer`/`myClientPointer`/`killChannel`, marca `connected=false` +
  `disconnect_reason="Reconnecting"`, **espera 2s** e chama `StartInstance` do zero. A sessão é
  **preservada** (vem do auth DB), então volta **sem QR**.
- **`ConnectFailure` NÃO dispara reconexão** — só marca `connected=false` + `disconnect_reason`. Fica
  parado até alguém chamar `reconnect`/`forcereconnect` (ou reiniciar o processo).
- Na 1ª conexão, o `client.Connect()` tem **retry embutido**: erro `EOF` → espera **5s** e tenta de novo
  1×; falha de auth de proxy → tenta **sem proxy**.

> ⚠️ **Consequência prática:** quedas "limpas" (servidor fecha o socket → `Disconnected`) se recuperam
> sozinhas. Mas falhas de handshake/credencial (`ConnectFailure`), banimento, ou o processo cair, **não**
> — aí você precisa de reconexão manual (ou `CONNECT_ON_STARTUP` no restart).

## 3. Catálogo de eventos de conexão (o que chega no webhook)

Assine a categoria **`CONNECTION`** (ou `ALL`) no `connect`. Eventos individuais da família:

| Evento (`event`) | Quando dispara | `connected` vira | Ação automática da app |
|------------------|----------------|:---:|------------------------|
| **`QRCode`** | Novo QR gerado (aguardando leitura) | — | `data`: `qrcode` (base64), `code`, `count`, `maxCount` |
| **`QRTimeout`** | QR expirou / atingiu `QRCODE_MAX_COUNT` | false | Desiste; `disconnect_reason="QR code limit reached (N)"`; kill |
| **`PairSuccess`** | QR/pairing lido com sucesso | **true** | `data.status="open"`, `jid`, `pushName` |
| **`Connected`** | Websocket subiu e logou | **true** | `disconnect_reason=""`; `data.status="open"`, `jid` |
| **`Disconnected`** | Websocket fechado pelo servidor | false | **AUTO: `ReconnectClient` (self-heal, mantém sessão)** |
| **`ConnectFailure`** | Falha de conexão/handshake | false | `disconnect_reason=evt.Reason`. **NÃO reconecta** |
| **`LoggedOut`** | Sessão invalidada pelo WhatsApp (deslogado do celular, banido, muitos devices) | false | `disconnect_reason=evt.Reason`; emite webhook; **kill** → volta **esperando QR novo** |
| **`TemporaryBan`** | Ban temporário | — | `data.reason`, `data.expire` |

**Não são entregues ao webhook** (ficam só no log): **`StreamReplaced`** (outra sessão do mesmo device
assumiu — só loga e `return`), e os eventos whatsmeow `KeepAliveTimeout`/`KeepAliveRestored`/`ClientOutdated`/
`AppStateSyncComplete` (não têm `case` no handler). Ou seja: **não confie em keepalive-timeout via webhook** —
o sinal de queda que você recebe é o `Disconnected`.

> Formato do envelope e demais campos: [webhooks-events.md](webhooks-events.md).

## 4. Como SABER que caiu (as 3 formas)

1. **Webhook (recomendado — tempo real):** assine `CONNECTION` e reaja a `Disconnected` /
   `ConnectFailure` / `LoggedOut` / `TemporaryBan`. `LoggedOut` é o único que **exige ação sua**
   (re-parear). `Disconnected` é informativo (já está se recuperando).
2. **Polling `GET /instance/status`** (apikey = token da instância): retorna
   `{ "Connected": bool, "LoggedIn": bool, "Name": "<pushName>" }`. Bom para health-check periódico.
   ⚠️ `status` chama `ensureClientConnected` antes: se não houver cliente ativo, ele **tenta subir** e
   espera 2s (pode demorar/retornar 500 `no active session found` logo após um restart).
3. **`GET /instance/all` (admin, GLOBAL_API_KEY)** ou **`GET /instance/info/:id`**: cada instância traz
   `connected` = `IsLoggedIn()` ao vivo + o `disconnect_reason` persistido (motivo da última queda).

Health-check sugerido: assine o webhook para reação imediata **e** faça um polling de segurança em
`/instance/status` a cada ~30–60s (o webhook pode falhar/atrasar; não há keepalive-timeout no webhook).

## 5. As rotas de conexão — mantém ou PERDE a sessão?

Todas exigem `apikey` = **token da instância** (nível `Auth`), exceto `forcereconnect`/`delete` (admin).

| Rota | Método | O que faz | Sessão? |
|------|:---:|-----------|:---:|
| `/instance/connect` | POST | Grava webhook/eventos/transportes no registro; se já rodando, só atualiza settings; senão sobe `StartClient`. Retorna `{jid, webhookUrl, eventString}`. | ✅ mantém |
| `/instance/reconnect` | POST | `ensureClientConnected` **+** `ReconnectClient` (simular restart: derruba e sobe de novo). | ✅ mantém |
| `/instance/forcereconnect/:id` | POST | **Recusa se já conectado+logado** (`"client already connected"`). Reata o JID (`ForceUpdateJid(number)`), mata o cliente e sobe fresh; valida em 2s. Body precisa de `number`. | ✅ mantém |
| `/instance/disconnect` | POST | Manda **kill** + **zera `events`** (`instance.Events=""`). Derruba o websocket **sem** `Logout`. | ✅ mantém |
| `/instance/logout` | DELETE | **`client.Logout()` — invalida a sessão no WhatsApp (desloga o device).** Instância (registro) sobrevive, mas volta **esperando QR novo**. | ❌ **PERDE** |
| `/instance/delete/:id` | DELETE | `logout` + `disconnect` + apaga o registro da instância. | ❌ **apaga tudo** |

> ⚠️ **Pegadinha do `disconnect`:** além de derrubar, ele faz `instance.Events = ""` no banco — ou seja,
> **zera a assinatura de eventos**. Depois de um `disconnect`, o próximo `connect` precisa reenviar
> `subscribe` senão a instância volta só com `MESSAGE` (default). Se você só quer "reiniciar a conexão",
> prefira **`reconnect`** (não mexe em `events`).

> ⚠️ **`logout` ≠ `disconnect`.** `disconnect`/`reconnect`/`forcereconnect` mantêm o device pareado (a
> credencial continua no auth DB). **Só `logout`/`delete` apagam o pareamento** → exige QR/pairing de novo.

## 6. Reconectar SEM perder a instância — o playbook

**Onde a sessão mora:** as credenciais do device (chaves whatsmeow) ficam no **auth DB**
(`POSTGRES_AUTH_DB`), indexadas pelo JID. O registro da instância (nome, token, webhook, eventos) fica no
**users DB**. Enquanto o auth DB estiver intacto e você **não** chamar `logout`, o pareamento sobrevive a
quedas e restarts.

| Situação | O que fazer |
|----------|-------------|
| **Queda transitória** (`Disconnected`) | **Nada.** A app chama `ReconnectClient` sozinha e volta sem QR. Opcional: confirmar via `/instance/status`. |
| **Travou / `ConnectFailure` / não volta** | `POST /instance/reconnect`. Se persistir, `POST /instance/forcereconnect/:id` com o `number`. |
| **Processo/servidor reiniciou** | Suba com **`CONNECT_ON_STARTUP=true`** → `ConnectOnStartup(CLIENT_NAME)` religa todas as instâncias cujo `connected` era `true`, **sem QR**. Ou chame `POST /instance/connect` por instância. |
| **`LoggedOut`** (deslogado no celular / ban / limite de devices) | Inevitável re-parear: `POST /instance/connect` → `GET /instance/qr` (ou `POST /instance/pair`) e reescanear. O registro/token da instância continua o mesmo. |
| **Migrar de servidor** | Migre **os dois** bancos (auth + users). Só o users = perde todas as sessões (todas re-pareiam). |

**Regras de ouro para não perder instância:**
1. **Backup do `POSTGRES_AUTH_DB`.** Perdê-lo = todas as instâncias re-pareiam (novo QR em cada uma).
2. **`CONNECT_ON_STARTUP=true`** em produção — restart não deixa instância offline.
3. **Nunca** exponha `logout`/`delete` a fluxo automático. São ações destrutivas de sessão.
4. Trate **`LoggedOut`** no seu webhook como alerta operacional ("device X precisa reescanear"), não como falha transitória.

## 7. Mecânica interna (para depurar)

- **`StartClient`** (1 goroutine por instância): seta `EnableAutoReconnect=false`, registra o event handler,
  conecta (se `Store.ID != nil` → direto; senão → fluxo de QR), e entra num `for/select` bloqueado no
  **`killChannel`**. Ao receber kill: `Disconnect()`, limpa ponteiros, marca `connected=false`, **emite um
  webhook `LoggedOut`** e **reinicia** via `StartClient` (o kill = "reiniciar este cliente").
- **`ReconnectClient`**: derruba + remove handler + kill + limpa maps + `disconnect_reason="Reconnecting"`
  + espera 2s + `StartInstance`. É o caminho do self-heal do `Disconnected` e do `reconnect`.
- **`StartInstance`**: lê a instância do banco, aplica proxy global se houver, monta a lista de eventos
  (CSV `events` → válidos; vazio → `MESSAGE`), cria o `killChannel` e dispara `go StartClient(...)`.
- **`ensureClientConnected`**: se não há cliente em memória → `StartInstance` + espera 2s; se há mas
  `!IsConnected()` → erro `client disconnected`. É chamado por quase toda rota (status/send/etc.), então a
  **primeira chamada após um restart pode custar ~2s ou falhar** — basta repetir.
- **Limite de QR:** `QRCODE_MAX_COUNT` (default 5) regenerações sem leitura → desiste (`QRTimeout`, kill).
- **`Client outdated (405)` (2026-11-02+):** se TODAS as instâncias caem juntas e não voltam, com 405 nos logs,
  não é problema de sessão: a versão do cliente ficou velha. Suba a imagem para **0.7.3+**; não faça logout/novo QR.
- **Pareamento em 0.7.2:** o QR passou a consumir `events.QR` direto (não `GetQRChannel`), então o
  **socket fica vivo durante todo o pareamento**; a **rotação de QR pausa** enquanto há uma cerimônia de
  **passkey** ativa (`ceremony.Store.HasActiveByInstance()`), pra não derrubar o cliente no meio. Também:
  `GET /instance/status` agora retorna **200** (não 400) após disconnect manual → o watchdog detecta a
  queda sem tratar 400 como erro de rede. Passkey (contas travadas): ver [passkey.md](passkey.md).

## Ver também
- [instances.md](instances.md) — payloads exatos de `connect`/`status`/`qr`/`pair`/`reconnect`/`forcereconnect`/`logout` e o objeto `Instance`.
- [webhooks-events.md](webhooks-events.md) — envelope e formato de `data` de cada evento de conexão.
- [deploy-config.md](deploy-config.md) — `CONNECT_ON_STARTUP`, os dois bancos (auth vs users), backup.
