# Installation & Docker Deployment

## 1. Prerequisites

- Windows 10/11, Linux, or macOS
- Docker Desktop or Docker Engine with Docker Compose V2
- Git
- Python 3.10 or later for local development
- Sufficient available RAM and CPU resources
- Required model checkpoints
- Cloudflare Tunnel token for public deployment

---

## 2. Clone the Repository

```powershell
git clone https://github.com/yuvatejasainadh/cfic-for-voice-shield-hwa.git
cd cfic-for-voice-shield-hwa
```

---

## 3. Configure Environment Variables

```powershell
Copy-Item .env.example .env
```

Set all required model service URLs, `CFIC_API_KEY`, `CLOUDFLARE_TUNNEL_TOKEN`, and application configuration according to `docker-compose.yml`. See [Environment Variables](environment-variables.md).

Never commit real credentials, API keys, Hugging Face tokens, or private configuration files.

---

## 4. Prepare Model Checkpoints

Ensure all required model checkpoints are available in their configured directories (kept outside Git):

- **PellaV2:** `cloud-inference/models/pellav2/weights/`
- **Telugu ASR:** `cloud-inference/models/asr/indicconformer/telugu/weights/`
- **Hindi ASR:** `cloud-inference/models/asr/indicconformer/hindi/weights/`
- **English ASR:** Configured English ASR model directory
- **LID:** Configured Open-Vakgyata model directory
- **RIAS:** Configured Gemma model directory

Telugu and Hindi model downloads require appropriate Hugging Face access.

---

## 5. Validate, Build & Start Services

```powershell
# Validate Docker Compose configuration
docker compose config

# Build services
docker compose build

# Start the complete stack
docker compose up -d

# Check container status
docker compose ps
```

Expected application services:

```text
cfic-api-gateway
cfic-inference-orchestrator
cfic-model-lid
cfic-model-asr-en
cfic-model-asr-te
cfic-model-asr-hi
cfic-model-pellav2
cfic-model-rias-gemma
cfic-cloudflared
```

---

## 6. Inspect Logs & Stop Services

```powershell
docker compose logs -f
docker compose logs -f api-gateway
docker compose logs -f cloud-inference-orchestrator
docker compose logs -f model-pellav2
docker compose logs -f model-rias-gemma
```

Stop services (avoid deleting named volumes or model caches unless intentionally required):

```powershell
docker compose down
```
