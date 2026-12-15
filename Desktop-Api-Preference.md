# API reference

July's [local API server](Desktop-Api-Server) exposes an OpenAI-compatible REST API at `http://127.0.0.1:1337` by default. Use it in any application that can talk to an OpenAI-compatible endpoint. Replace `YOUR_API_KEY` with the key you set in the server settings, and `YOUR_MODEL_ID` with a model's ID from `GET /v1/models`.

## Endpoints

All paths start with the **API Prefix** (`/v1` by default).

| Method and path | What it does |
|---|---|
| `GET /v1/models` | Lists the models available in July |
| `POST /v1/chat/completions` | OpenAI-compatible chat completions |
| `POST /v1/completions` | OpenAI-compatible text completions |
| `POST /v1/embeddings` | OpenAI-compatible embeddings |
| `POST /v1/messages` | Anthropic-compatible messages |
| `POST /v1/messages/count_tokens` | Anthropic-compatible token counting |

### List models

```bash
curl http://127.0.0.1:1337/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Chat completions

```bash
curl http://127.0.0.1:1337/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "YOUR_MODEL_ID",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Messages (Anthropic format)

Clients that use the Anthropic API can point at the same server.

```bash
curl http://127.0.0.1:1337/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "model": "YOUR_MODEL_ID",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

> **Note**
>
> The server also has an `/orchestrations` endpoint. It runs MCP tools without asking you for each call, so July serves it only when **Execute tools on server** is on in [Local API Server](Desktop-Api-Server#execute-tools-on-server).

## Use it from the OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:1337/v1", api_key="YOUR_API_KEY")

response = client.chat.completions.create(
    model="YOUR_MODEL_ID",
    messages=[{"role": "user", "content": "Hello!"}],
)
```

```typescript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://127.0.0.1:1337/v1",
  apiKey: "YOUR_API_KEY",
});
```

## Integrations

- [Claude Code](Desktop-Integrations-Claude-Code): use July's models as the backend for Claude Code.
