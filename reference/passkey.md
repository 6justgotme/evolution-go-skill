# Pareamento por Passkey / WebAuthn (v0.7.2+)

Como conectar uma instância quando a conta WhatsApp está **travada atrás de passkey** — a etapa de
segurança que a Meta passou a exigir em **algumas** contas ao vincular um novo dispositivo (protocolo
**Shortcake** no web / **CRSC** no telefone). Fonte: `docs/wiki/guias-api/passkey-pairing.md` +
`pkg/passkey/{handler,ceremony}` + `pkg/whatsmeow/service` (v0.7.2, whatsmeow oficial `go.mau.fi/whatsmeow`).

> **TL;DR** — Não muda o fluxo normal: **QR/pairing continua igual pra ~99% das conexões**. O passkey só
> entra quando o servidor do WhatsApp tranca uma conta específica (decisão **server-side, por conta**,
> bucket A/B + a conta ter passkey + sinal de risco). Quando entra, **exige desktop + a extensão
> `passkey-helper` + o autenticador do dono da conta** (Touch ID / Windows Hello / passkey). **Não roda
> headless nem no celular.** É um caminho de **exceção**.

## 1. Quando dispara (e por que às vezes NÃO tem QR)

Numa conta travada, o servidor responde ao pareamento com `retry-with-method: shortcake-with-passkeys`
e **frequentemente omite o `qr-code`** → **pode não existir QR pra escanear**. O passkey também pode vir
**depois** de um QR escaneado ou depois de um pairing code. Por isso o Evolution Go trata o pedido de
passkey **independente do QR**.

Você não controla se cai nesse fluxo — nenhuma flag/capability/versão de client desvia. Sinais de que a
conta precisa: (a) o QR não completa mesmo escaneado, (b) não aparece QR nenhum, (c) o app reclama de
"chave de acesso" / "não foi possível conectar o dispositivo".

## 2. As 3 rotas públicas da cerimônia (`pkg/passkey/handler`)

**Registradas no `main.go`** (`passkey_handler.RegisterRoutes`), logo após as de licença — **públicas
(sem `apikey`)** e **isentas do gate de licença**. A segurança está no **token de cerimônia** (32 bytes
aleatórios hex, uso único, **TTL 5 min**). `{base}` = `PASSKEY_PUBLIC_URL`.

### `GET {base}/passkey-ceremony/{token}` — estado da cerimônia
```json
{ "stage": "challenge",
  "publicKey": { "challenge": "<b64url>", "timeout": 60000, "rpId": "whatsapp.com",
    "allowCredentials": [ { "type": "public-key", "id": "<b64url>", "transports": ["internal"] } ],
    "userVerification": "required" },
  "skipHandoffUX": false, "code": "", "error": "" }
```
`400` token vazio · `404` token desconhecido/expirado · `503` store indisponível.

**Estágios (`stage`)** — a extensão faz `switch` nesses literais:

| stage | significado |
|-------|-------------|
| `challenge` | desafio (`publicKey`) disponível; a extensão roda `navigator.credentials.get()` |
| `awaiting_confirmation` | assinatura enviada; aguardando o código do servidor |
| `confirmation` | código disponível (`code`); usuário confere e confirma |
| `confirmed` | confirmação enviada; pareamento concluindo |
| `error` | falhou (ver `error`) |

### `POST {base}/passkey-ceremony/{token}/response` — envia a assinatura WebAuthn
Body = o objeto do `navigator.credentials.get()` (base64url **sem padding**), formato `types.WebAuthnResponse`:
```json
{ "id": "<credential id>", "rawId": "<b64url>", "type": "public-key",
  "response": { "clientDataJSON": "<b64url>", "authenticatorData": "<b64url>",
    "signature": "<b64url>", "userHandle": "<b64url|opcional>" } }
```
→ `200 {"ok": true}`. Internamente chama `client.SendPasskeyResponse`; o servidor valida e emite
`PairPasskeyConfirmation` (código) ou `PairPasskeyError`.

### `POST {base}/passkey-ceremony/{token}/confirm` — confirma o código
→ `200 {"ok": true}`. Chama `client.SendPasskeyConfirmation`; o pareamento completa com `PairSuccess`/`Connected`.

## 3. Integração com o painel — via o poll do `/instance/qr` (LEIA — é a chave)

**Não há endpoint dedicado no painel.** O endpoint **autenticado** `GET /instance/qr` (header `apikey` =
token da instância) reaproveita o poll do QR e, quando há uma cerimônia ativa, retorna:
```json
{ "message": "success", "data": {
    "qrcode": "", "code": "",
    "passkeyStage": "challenge",
    "passkeyOpenUrl": "https://web.whatsapp.com/#wapk=...",
    "passkeyCode": "" } }
```
Ou seja: **o mesmo polling que você já faz pro QR entrega o estado do passkey.** Detecte
`data.passkeyStage` e mostre o painel de passkey. **Use `data.passkeyOpenUrl` direto** — o backend já o
monta pra você (não precisa construir a URL). `data.passkeyCode` aparece quando o servidor devolve o código.

> O `#wapk=<payload>` é `base64({ "t": "<token da cerimônia>", "b": "<PASSKEY_PUBLIC_URL>" }")` — mas
> **quem monta é o backend**; consuma `passkeyOpenUrl` cru. (Se `PASSKEY_PUBLIC_URL` não estiver setado,
> a URL sai com o placeholder `<SET_PASSKEY_PUBLIC_URL>` → deixe o botão desabilitado.)

## 4. Sequência ponta a ponta

1. Cria a instância e conecta. **Conta normal:** QR aparece, escaneia, conecta — passkey nunca aparece.
2. **Conta travada:** o whatsmeow emite `PairPasskeyRequest` → o backend gera o token de cerimônia (TTL 5 min),
   guarda o desafio, e expõe `passkeyStage`/`passkeyOpenUrl` no poll do `/instance/qr`.
3. Painel detecta `passkeyStage` → mostra **"Abrir WhatsApp Web"** (→ `passkeyOpenUrl`).
4. A **extensão** (na aba `web.whatsapp.com`) lê o payload, busca o desafio (`GET /passkey-ceremony/{token}`),
   roda `navigator.credentials.get()` (biometria/PIN) e **POSTa a assinatura** (`/response`).
5. Backend chama `SendPasskeyResponse` → servidor valida → devolve **código** → stage vira `confirmation`.
6. A extensão mostra o código; usuário confere e confirma → `/confirm` → `SendPasskeyConfirmation`.
7. `PairSuccess`/`Connected`. Backend limpa a cerimônia. Seu poll de `/instance/status` vê `open`.

> **NUNCA auto-confirme.** O backend força `skipHandoffUX=false` — a confirmação é **sempre manual**
> (o usuário confere o código). Auto-confirmar dessincroniza o pareamento e dispara o anti-abuso do WhatsApp.

## 5. A extensão `passkey-helper` (o único componente no origin `web.whatsapp.com`)

- Pasta **`passkey-helper/`** do repo público (Manifest V3, Chromium — **Chrome/Edge**). Roda **só** em
  `https://web.whatsapp.com/*`. Instalar uma vez por navegador: `chrome://extensions` → Modo desenvolvedor
  → Carregar sem compactação → pasta `passkey-helper`.
- Por que precisa: `navigator.credentials.get()` **só funciona numa página cujo domínio bate com o `rpId`
  da credencial** (`whatsapp.com`). A extensão é o "palco" com o origin certo pra biometria. Não interage
  com o login do WhatsApp Web nem coleta dados.
- O navegador precisa estar logado na mesma conta (Google/iCloud) onde a passkey do WhatsApp está salva,
  **ou** ter o celular do dono por perto pra biometria.

## 6. Configuração

**`PASSKEY_PUBLIC_URL`** (env) = URL **pública** desta API, **alcançável pelo navegador** onde o WhatsApp
Web abre (a extensão faz CORS `web.whatsapp.com` → essa URL). Produção: o domínio público da API. Dev: um
túnel (ngrok/cloudflared) ou o IP de LAN — **nunca `localhost`** se o navegador está em outra máquina. Se
faltar, o botão "Abrir WhatsApp Web" fica desabilitado. O CORS do Evolution Go já é `*` (cobre a extensão).

## 7. Integrar num painel/cliente próprio — o mínimo necessário

Como o manager expõe tudo pelo `/instance/qr`, um backend já existente precisa de **pouca mudança**:

- **Backend/watchdog:** no polling que já lê `/instance/qr`, além de `qrcode`/`code`, ler
  `passkeyStage` / `passkeyOpenUrl` / `passkeyCode`. Se `passkeyStage` presente → retornar algo tipo
  `{ passkeyRequired: true, openUrl, code, stage }` em vez de tratar como falha. **Não** é o seu backend
  que chama `/passkey-ceremony/*` — quem faz isso é a **extensão** na máquina do usuário final (CORS direto).
- **UI:** novo estado "Chave de acesso" no diálogo de nova conexão, com o botão **Abrir WhatsApp Web**
  (`openUrl`), instruções (instalar a extensão + precisa ser desktop), e o `code` pra conferência quando `stage === "confirmation"`.
- **Deploy:** Evolution Go **0.7.2** + `PASSKEY_PUBLIC_URL` = URL pública do Evolution Go.

> ⚠️ **Se o seu público usa majoritariamente celular:** contas normais conectam igual (passkey nem aparece).
> Contas travadas **só** conectam de um **computador**, com a extensão instalada, e com o usuário tendo o
> **passkey/autenticador daquela conta**. Num painel mobile, o melhor UX é detectar `passkeyStage` e instruir:
> "essa conexão exige um computador — abra o painel no PC e siga o passo do WhatsApp Web". É caminho de exceção.
> Lembrando: passkey é **exclusivo do Evolution Go** (a WUZAPI, por exemplo, não tem).

## 8. Regras que o backend do Evolution Go segue (por que o QR/socket muda em 0.7.2)

- **Não usa mais `GetQRChannel`** durante o pareamento — consome `events.QR` direto (`handleQRCodes`),
  porque o `qrChannel` auto-confirmava passkey em `SkipHandoffUX` e derrubava o socket quando os QRs
  acabavam (ambos quebram a cerimônia). Agora o **socket fica vivo durante todo o pareamento** (QR ou passkey).
- **A rotação de QR PAUSA durante uma cerimônia de passkey** (`ceremony.Store.HasActiveByInstance()`), pra
  não derrubar o cliente enquanto o humano completa a cerimônia no navegador (pode demorar mais que a janela de QR).
- `EnableAutoReconnect = false` (a reconexão é da aplicação — ver [connection-states.md](connection-states.md)).

## 9. Troubleshooting

| Sintoma | Causa / correção |
|--------|------------------|
| Botão "Abrir WhatsApp Web" desabilitado | `PASSKEY_PUBLIC_URL` não configurado. Setar no `.env` e reiniciar. |
| Aba `web.whatsapp.com` não mostra o painel | Extensão não instalada / não é a aba de `web.whatsapp.com`. Instalar e recarregar. |
| `ceremony not found or expired` (404) | Token expirou (TTL 5 min). Gerar novo QR/reiniciar a cerimônia. |
| Extensão falha ao buscar o desafio (CORS/rede) | `PASSKEY_PUBLIC_URL` não é alcançável pelo navegador. Túnel/IP de LAN. |
| "Não foi possível conectar o dispositivo" | Confirmação automática indevida. O backend força `skipHandoffUX=false` — confirme manual. |

## 10. Limites (imutáveis)
- **Sem bypass headless** — vincular exige a assertion do **autenticador do dono** (challenge fresco, sem replay; assinaturas forjadas são rejeitadas).
- **Web-only** — companion android é rejeitado (`463 account_reachout_restricted`). Só roda num companion web.
- **Decisão do servidor** — bucket A/B por conta; nenhum client desvia.

## Ver também
- [instances.md](instances.md) — `/instance/qr` (agora expõe `passkeyStage`/`passkeyOpenUrl`/`passkeyCode`), `/instance/pair` e `/status` (corrigidos em 0.7.2).
- [connection-states.md](connection-states.md) — QR pausa na cerimônia; socket vivo durante o pareamento.
- [deploy-config.md](deploy-config.md) — `PASSKEY_PUBLIC_URL`, `EVOLUTION_OPERATOR_EMAIL`, imagem `0.7.2`.
