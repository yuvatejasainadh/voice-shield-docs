<div align="center">

# CloudForge Intelligence Core (CFIC) × VoiceShield

**Building Intelligence. Securing Voices.**

**Team Prompt Pirates** · SAI Labs · HackWithAditya 2026

![Architecture](https://img.shields.io/badge/Architecture-Microservices%20%7C%20Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Gateway](https://img.shields.io/badge/Gateway-FastAPI%20%7C%20WebSocket-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Detector](https://img.shields.io/badge/Deepfake%20Model-PellaV2%20K12%20INT8-FF6F00?style=for-the-badge&logo=pytorch&logoColor=white)
![Languages](https://img.shields.io/badge/ASR-English%20%7C%20Telugu%20%7C%20Hindi-6C63FF?style=for-the-badge)
![Tunnel](https://img.shields.io/badge/Ingress-Cloudflare%20Tunnel-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

</div>

---

**CFIC (CloudForge Intelligence Core)** is a distributed AI inference and orchestration platform powering **VoiceShield**, a real-time voice security system designed to detect AI-generated speech, manipulated audio, voice impersonation, and conversational fraud.

CFIC combines acoustic deepfake detection (**PellaV2 K12 INT8**), language identification (**Open-Vakgyata**), multilingual automatic speech recognition (**Whisper Base EN**, **IndicConformer TE/HI**), and conversational risk assessment (**Gemma RIAS**) through independently deployable microservices using Docker Compose, FastAPI, an inference orchestrator, and Cloudflare Tunnel.

---

## High-Level Architecture

```mermaid
flowchart TD
    A["VoiceShield Android Application"] --> B["Cloudflare Edge"]
    B --> C["Cloudflare Tunnel"]
    C --> D["API Gateway :8000"]

    D --> E["WebSocket Streaming"]
    E --> F["Audio Buffer and Chunk Processor"]

    F --> G["Cloud Inference Orchestrator :8200"]

    G --> H["PellaV2 K12 INT8 :8321"]
    G --> I["Language Identification :8301"]

    I --> J{"Language Router"}

    J -->|English| K["English ASR :8311"]
    J -->|Telugu| L["Telugu IndicConformer :8312"]
    J -->|Hindi| M["Hindi IndicConformer :8313"]

    K --> N["Transcript"]
    L --> N
    M --> N

    N --> O["Gemma RIAS :8331"]

    H --> P["Acoustic Evidence"]
    O --> Q["Conversational Evidence"]

    P --> R["CFIC Result Aggregation"]
    Q --> R

    R --> S["Analysis Response"]
    S --> A
```

---

## Quick Endpoints & Stack Summary

| Interface / Service | Endpoint / Port | Role |
|---|---|---|
| Public API & Health | `https://cfic-api.yuvatejasainadh.me/health` | Public HTTPS ingress via Cloudflare Tunnel |
| Public WebSocket | `wss://cfic-api.yuvatejasainadh.me/ws/analyze` | Real-time Android PCM s16le audio streaming |
| Local API Gateway | `http://localhost:8000` (`ws://localhost:8000/ws/analyze`) | Auth, WebSocket sessions, audio buffering |
| Inference Orchestrator | `:8200` | Routing & evidence aggregation |
| Language ID (`Open-Vakgyata`) | `:8301` | Spoken language identification |
| ASR (`EN` / `TE` / `HI`) | `:8311` / `:8312` / `:8313` | Whisper Base EN & IndicConformer TE/HI |
| Deepfake Detector (`PellaV2 K12 INT8`) | `:8321` | Sole acoustic spoof detector |
| Conversational Risk (`RIAS Gemma`) | `:8331` | Transcript fraud & social-engineering scoring |

> [!IMPORTANT]
> **PellaV2 K12 INT8** is the sole deepfake detection model in the current architecture. `model-vmc-south` and `model-aasist-fallback` have been completely removed.

---

## Documentation Index (By Project Workstream)

### Overview & Project Status
- [Project Overview & Identity](docs/overview/project-overview.md) — Acoustic & conversational intelligence, core objectives, project identity
- [Current Status & Limitations](docs/overview/status-and-limitations.md) — Implemented components matrix and known limitations
- [Roadmap](docs/overview/roadmap.md) — Completed milestones and pending verification tasks

### System & Repository Architecture
- [System Architecture & Docker Services](docs/architecture/system-architecture.md) — Layered architecture, 8 CFIC containers + `cfic-cloudflared`, removed services
- [Repository Structure](docs/architecture/repository-structure.md) — Monorepo directory layout, removed folders, companion repositories

### API Gateway, Streaming & Edge Workstream
- [WebSocket Streaming Protocol](docs/gateway/websocket-streaming.md) — Real-time `/ws/analyze`, streaming architecture, analysis modes, safeguards
- [Audio Format & 5-Second Windowing](docs/gateway/audio-format-and-windowing.md) — Canonical PCM s16le 16 kHz mono format, 160,000-byte windows, partial chunks
- [Public API & Cloudflare Deployment](docs/gateway/public-api-and-cloudflare.md) — Cloudflare Tunnel routing, production/local URLs, health checks

### Inference Orchestration Workstream
- [Cloud Inference Orchestrator](docs/orchestrator/inference-orchestration.md) — Acoustic flow, conversational flow, language routing, combined analysis, failure policy

### AI Model Microservices Workstream
- [Acoustic Intelligence — PellaV2 K12 INT8](docs/models/pellav2-deepfake.md) — Model specs, Hugging Face revision, SHA-256 checksum, runtime config, `/ready`
- [Language Identification — Open-Vakgyata](docs/models/language-identification.md) — LID service (`:8301`), unsupported-language guard, observed LID limitation
- [Multilingual ASR — Whisper & IndicConformer](docs/models/asr-services.md) — English Whisper Base, Telugu & Hindi IndicConformer `.nemo` checkpoints, sample benchmarks
- [Conversational Intelligence — RIAS Gemma](docs/models/rias-gemma.md) — Risk Intelligence Assessment System (`:8331`) flow and threat detection scope

### Android Client Workstream
- [Android Streaming Integration](docs/android/android-streaming-client.md) — Microphone capture, WebSocket frames, default `deepfake_detection` mode

### Deployment, Configuration & Verification Workstream
- [Installation & Docker Deployment](docs/deployment/installation-and-docker.md) — Prerequisites, clone, weights setup, `docker compose` lifecycle
- [Environment Variables](docs/deployment/environment-variables.md) — Gateway, Cloudflare Tunnel, and PellaV2 `.env` configuration
- [Concurrent Execution & Resource Verification](docs/deployment/resource-and-concurrency-verification.md) — Windows/WSL2 specs, RAM usage per container, 3-request test, cleanup comparison, `PASS WITH LIMITATIONS` verdict

### Testing & Security Workstream
- [Testing & Real-Audio Evaluation](docs/testing/testing-and-evaluation.md) — Orchestrator (`18/18`), WebSocket (`16/16`), ASR (`2/2` each) tests, and evaluation metrics
- [Security & Reliability](docs/security/security-and-reliability.md) — Auth, network isolation, bounded queues, readiness vs. inference validation

### Team & Engineering Workflow
- [Team — Prompt Pirates](docs/team/team-prompt-pirates.md) — Contributors, roles, and ownership areas
- [Development Workflow & Principles](docs/team/development-workflow.md) — Git branching workflow and 10 core engineering rules
- [Contributing Guide](CONTRIBUTING.md) — PR and documentation standards

---

## Quick Start

```powershell
git clone https://github.com/yuvatejasainadh/cfic-for-voice-shield-hwa.git
cd cfic-for-voice-shield-hwa
Copy-Item .env.example .env
docker compose config
docker compose build
docker compose up -d
docker compose ps
```

See [Installation & Docker Deployment](docs/deployment/installation-and-docker.md) for model checkpoint preparation and log inspection commands.

<div align="center">

**Prompt Pirates** · SAI Labs · HackWithAditya 2026  
*Building Intelligence. Securing Voices.*

</div>
