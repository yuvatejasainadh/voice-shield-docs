# Public API & Cloudflare Deployment

The public application entry point is:

```text
https://cfic-api.yuvatejasainadh.me
```

Cloudflare Tunnel (`cfic-cloudflared`) forwards external HTTPS and WebSocket traffic to the API Gateway (`:8000`).

---

## Production & Local Endpoints

| Interface | URL |
|---|---|
| Public API base | `https://cfic-api.yuvatejasainadh.me` |
| Public WebSocket | `wss://cfic-api.yuvatejasainadh.me/ws/analyze` |
| Health check | `https://cfic-api.yuvatejasainadh.me/health` |
| Local API Gateway | `http://localhost:8000` |
| Local API documentation | `http://localhost:8000/docs` |

---

## Traffic Flow

```mermaid
flowchart LR
    A["VoiceShield Android"] --> B["Cloudflare Edge"]
    B --> C["Cloudflare Tunnel"]
    C --> D["API Gateway :8000"]
    D --> E["Private Docker Network"]
    E --> F["Inference Orchestrator :8200"]
    F --> G["Model Microservices"]
```

---

## Health Verification

Public API:

```powershell
curl.exe -i https://cfic-api.yuvatejasainadh.me/health
```

Local API:

```powershell
curl.exe -i http://localhost:8000/health
```

Orchestrator:

```powershell
curl.exe -i http://localhost:8200/health
```

The orchestrator health response reports the configured downstream services. Individual model readiness should also be checked before running inference.
