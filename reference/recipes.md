# Receitas — Evolution Go via N8N e via backend puro

Padrões prontos para os dois modos de consumo. Fatos-base (ver [SKILL.md](../SKILL.md)):
- Header **`apikey`**: `GLOBAL_API_KEY` nas rotas de gestão de instância (`AuthAdmin`), ou o **token da
  instância** em todo o resto (`Auth`). Não é `Bearer`.
- Sucesso: `{ "message": "success", "data": … }` (HTTP 200). Erro: `{ "error": "…" }` (string).
- Envelope de webhook (do código): `{ event, data, instanceToken, instanceId, instanceName }`, com
  `data` em **PascalCase do whatsmeow** (`Info`, `Message`, `Sender`). Sem HMAC. Ver [webhooks-events.md](webhooks-events.md).

---

## 1. Provisionar uma instância (as duas etapas)

`create` (admin) **não** conecta nem configura webhook; quem faz isso é o `connect` (token da instância).

```bash
# (1) criar — apikey = GLOBAL_API_KEY. Você escolhe o token (vira a apikey da instância).
curl -X POST {baseUrl}/instance/create -H "apikey: $GLOBAL" -H "Content-Type: application/json" \
  -d '{ "name": "inst-01", "token": "tok_inst01" }'

# (2) conectar — apikey = token da instância. Define webhook + eventos + transportes.
curl -X POST {baseUrl}/instance/connect -H "apikey: tok_inst01" -H "Content-Type: application/json" \
  -d '{ "webhookUrl": "https://meu.app/webhook", "subscribe": ["ALL"] }'

# (3) QR (base64) ou pairing code
curl {baseUrl}/instance/qr   -H "apikey: tok_inst01"
curl -X POST {baseUrl}/instance/pair -H "apikey: tok_inst01" -H "Content-Type: application/json" -d '{"number":"5511999999999"}'
```

---

## 2. Backend puro (Node/TypeScript) — sem N8N

### 2.1 Cliente HTTP mínimo

```ts
// evoGo.ts — um cliente por instância (apikey = token da instância)
export function evoGo(baseUrl: string, apikey: string) {
  async function call(path: string, body?: unknown, method = "POST") {
    const res = await fetch(`${baseUrl}${path}`, {
      method,
      headers: { "Content-Type": "application/json", apikey },
      body: body ? JSON.stringify(body) : undefined,
    });
    const json = await res.json().catch(() => ({}));
    if (!res.ok || json?.error) {
      // erro do Evolution Go é sempre { error: "..." } (string, não array)
      throw new Error(`evo-go ${res.status}: ${json?.error ?? res.statusText}`);
    }
    return json.data ?? json; // rotas normais devolvem { message, data }; algumas devolvem cru
  }
  return {
    sendText: (number: string, text: string, extra: Record<string, unknown> = {}) =>
      call("/send/text", { number, text, ...extra }),
    sendMediaUrl: (number: string, url: string, type: "image"|"video"|"audio"|"document", caption = "") =>
      call("/send/media", { number, url, type, caption }),
    markRead: (number: string, ids: string[]) => call("/message/markread", { number, id: ids }),
    presence: (number: string, presence: "composing"|"recording"|"paused") =>
      call("/message/presence", { number, presence }),
    status: () => call("/instance/status", undefined, "GET"),
  };
}

// uso
const wa = evoGo(process.env.EVO_URL!, "tok_inst01");
await wa.sendText("5511999999999", "Olá do backend 👋", { delay: 1200 });
```

> Dica: gere um cliente **admin** separado (apikey = `GLOBAL_API_KEY`) só para `create`/`all`/`delete`/`info`.

### 2.2 Receber webhook (Express)

O Evolution Go faz **POST** no `webhookUrl` que você passou no `connect`. Sem assinatura — valide por
allowlist de IP / segredo na URL e faça **idempotência por `data.Info.ID`**.

```ts
import express from "express";
const app = express();
app.use(express.json({ limit: "25mb" })); // mídia em base64 pode ser grande (WEBHOOK_FILES=true, sem MinIO)

const seen = new Set<string>(); // troque por Redis/DB em produção

app.post("/webhook", (req, res) => {
  res.sendStatus(200); // responda rápido; não-2xx faz o Evo tentar de novo (5x, 30s)
  const { event, data, instanceName } = req.body ?? {};

  if (event === "Message") {
    const id = data?.Info?.ID;
    if (!id || seen.has(id)) return;        // dedupe
    seen.add(id);
    if (data?.Info?.IsFromMe) return;       // ignora eco das próprias mensagens

    const from = data?.Info?.Chat;          // JID do chat (…@s.whatsapp.net / …@g.us)
    const name = data?.Info?.PushName;
    // texto: Conversation OU ExtendedTextMessage.Text (payload PascalCase do whatsmeow)
    const text = data?.Message?.Conversation ?? data?.Message?.ExtendedTextMessage?.Text ?? "";
    // mídia (com WEBHOOK_FILES=true): data.Message.base64 (sem MinIO) ou data.Message.mediaUrl (com MinIO)
    console.log(`[${instanceName}] ${name} (${from}): ${text}`);
    // …sua lógica / responder via evoGo(...).sendText(from, "...")
  }

  if (event === "Connected" || event === "QR") { /* estado de conexão / novo QR */ }
});
app.listen(3000);
```

> ⚠️ **`@lid` ↔ número:** em `Message`, o Evolution Go já faz o swap `@lid`→`@s.whatsapp.net` quando tem o
> `SenderAlt`. Ainda assim, trate os dois formatos ao casar contatos. Payload exato por `event`: [webhooks-events.md](webhooks-events.md).

---

## 3. N8N

### 3.1 Enviar (nó **HTTP Request**)

- **Method:** `POST` · **URL:** `={{ $env.EVO_URL }}/send/text` (ou o endpoint desejado)
- **Authentication:** *None* → em **Headers**, adicione `apikey` = token da instância (use um **Header Auth
  credential** para não repetir).
- **Body:** `JSON` →
  ```json
  { "number": "={{ $json.numero }}", "text": "={{ $json.mensagem }}" }
  ```
- A resposta útil está em `{{ $json.data }}` (ou trate `{{ $json.error }}` num nó IF).

Provisionar no N8N = mesma coisa com dois HTTP Request em sequência: `POST /instance/create` (header
`apikey` = `GLOBAL_API_KEY`) → `POST /instance/connect` (header `apikey` = token; body com `webhookUrl`
apontando para o **Webhook node** do próprio N8N + `subscribe`).

### 3.2 Receber (nó **Webhook** trigger)

1. Crie um **Webhook** node (método `POST`), copie a **Production URL**.
2. Ponha essa URL no `webhookUrl` do `connect` da instância.
3. O corpo chega em `{{ $json.body }}` com o envelope `{ event, data, instanceToken, instanceId, instanceName }`.

Exemplo de nó **Function/Code** para extrair o essencial de um `Message`:

```js
const b = $json.body;
if (b.event !== 'Message' || b.data?.Info?.IsFromMe) return []; // ignora não-mensagem e eco
const d = b.data;
return [{
  json: {
    instancia: b.instanceName,
    id:      d.Info?.ID,                 // use como dedupe key
    de:      d.Info?.Chat,              // JID do chat
    nome:    d.Info?.PushName,
    texto:   d.Message?.Conversation ?? d.Message?.ExtendedTextMessage?.Text ?? '',
    isGrupo: d.Info?.IsGroup === true,
  }
}];
```

> Responda o webhook rápido (nó **Respond to Webhook** com 200) e faça o processamento pesado depois —
> respostas não-2xx disparam retry do Evolution Go (5×, 30s de intervalo).

### 3.3 Alternativa: RabbitMQ / NATS em vez de webhook

Para alto volume, ligue `rabbitmqEnable: "enabled"` (ou `natsEnable`) no `connect` e consuma com o nó
**RabbitMQ Trigger** / **AMQP** do N8N. Nomes de fila: global = `lowercase(event)` (ex. `message`); por
instância = `lowercase("<instanceId>.<event>")`. Detalhes de exchange/subject: [webhooks-events.md](webhooks-events.md).

---

## 4. Erros comuns (nos dois modos)

| Sintoma | Causa provável |
|--------|----------------|
| `401 {"error":"not authorized"}` | `apikey` errado: usou token onde precisa da `GLOBAL_API_KEY` (rotas `/instance/create·all·info·delete·proxy·forcereconnect·logs`) ou vice-versa. |
| `503` em toda rota | Licença não ativada — abra `{baseUrl}/manager/login`. Ver [deploy-config.md](deploy-config.md). |
| `400 {"error":"number is required and cannot be empty"}` | `number` vazio; ou mande `formatJid:false` se o número não deve ser normalizado. |
| Botões não aparecem no WhatsApp Web | Misturou `reply` com CTA (copy/url/call); PIX tem que ir **sozinho**. Ver [interactive.md](interactive.md). |
| Webhook duplicando | Falta idempotência — dedupe por `data.Info.ID`. |
| `/chat/pin·mute·archive` sem efeito | Marcadas `// TODO: not working` no fonte. Ver [chat-ops.md](chat-ops.md). |
