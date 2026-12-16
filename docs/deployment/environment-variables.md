# Environment Variables

Create `.env` from `.env.example` and configure all required variables according to `docker-compose.yml`. Never commit real credentials, API keys, Hugging Face tokens, or private configuration files.

---

## Gateway & Tunnel Variables

| Variable | Purpose | Example |
|---|---|---|
| `CFIC_API_KEY` | API-key authentication for gateway & WebSocket sessions | `your-local-api-key` |
| `CLOUDFLARE_TUNNEL_TOKEN` | Cloudflare Tunnel token for public HTTPS/WSS ingress | `your-cloudflare-tunnel-token` |

Set all required model service URLs and application configuration according to `docker-compose.yml`.

---

## PellaV2 Runtime Configuration

```env
PELLAV2_USE_MOCK=false
PELLAV2_CHECKPOINT_FORMAT=int8
PELLAV2_MODEL_PATH=/app/weights/pellav2_k12_int8_final.pt
PELLAV2_CONFIG_PATH=/app/config/w2v_bert_config.json
PELLAV2_CALIBRATION_PATH=/app/config/k12_calibration.json
PELLAV2_THRESHOLD=0.50
```
