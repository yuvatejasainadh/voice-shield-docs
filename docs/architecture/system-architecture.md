# System Architecture & Docker Services

CFIC follows a decoupled microservices architecture deployed using Docker Compose.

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

## Architectural Layers

| Layer | Component | Responsibility |
|---|---|---|
| Client | VoiceShield Android | Real-time audio capture and streaming |
| Edge | Cloudflare | Public HTTPS/WSS ingress |
| Gateway | FastAPI API Gateway | Authentication, WebSocket and request management |
| Audio processing | Streaming Audio Buffer | Audio normalization and chunk reconstruction |
| Orchestration | Cloud Inference Orchestrator | Model coordination and routing |
| Acoustic intelligence | PellaV2 K12 INT8 | Synthetic speech detection |
| Language intelligence | Open-Vakgyata | Language identification |
| Speech intelligence | Whisper / IndicConformer | Speech recognition |
| Conversational intelligence | Gemma RIAS | Conversational risk assessment |
| Decision intelligence | CFIC aggregation | Structured evidence aggregation |

---

## Current Docker Services

The current deployment contains **eight CFIC application services** and **one Cloudflare Tunnel service**.

| Service | Container | Internal Port |
|---|---|---:|
| API Gateway | `cfic-api-gateway` | 8000 |
| Inference Orchestrator | `cfic-inference-orchestrator` | 8200 |
| Language Identification | `cfic-model-lid` | 8301 |
| English ASR | `cfic-model-asr-en` | 8311 |
| Telugu ASR | `cfic-model-asr-te` | 8312 |
| Hindi ASR | `cfic-model-asr-hi` | 8313 |
| PellaV2 K12 INT8 | `cfic-model-pellav2` | 8321 |
| Gemma RIAS | `cfic-model-rias-gemma` | 8331 |
| Cloudflare Tunnel | `cfic-cloudflared` | Outbound tunnel |

### Removed Services

- `model-vmc-south`
- `model-aasist-fallback`

Their Docker Compose definitions, active routing configurations, model directories, and running containers have been removed. There is **no VMC or AASIST fallback** in the current deepfake detection pipeline.
