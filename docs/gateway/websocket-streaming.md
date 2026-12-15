# WebSocket Streaming Protocol

The primary VoiceShield Android integration uses real-time WebSocket streaming.

- **Public WebSocket endpoint:** `wss://cfic-api.yuvatejasainadh.me/ws/analyze`
- **Local WebSocket endpoint:** `ws://localhost:8000/ws/analyze`

The WebSocket implementation supports real-time audio delivery, chunk buffering, and incremental inference. There is no audio recording or file-upload workflow in the VoiceShield streaming integration.

---

## Streaming Architecture

```mermaid
flowchart TD
    A["Android Microphone"] --> B["Real-Time Audio Capture"]
    B --> C["Audio Chunking"]
    C --> D["WebSocket Client"]

    D --> E["API Gateway"]
    E --> F["Streaming Session Manager"]

    F --> G["Audio Window Buffer"]
    G --> H["Bounded Processing Queue"]

    H --> I["Inference Worker"]
    I --> J["Cloud Inference Orchestrator"]

    J --> K["PellaV2 / LID / ASR / RIAS"]

    K --> L["Inference Results"]
    L --> M["Progress and Prediction Events"]
    M --> D
```

---

## Analysis Modes

| Mode | Function |
|---|---|
| `deepfake_detection` | Acoustic deepfake detection using PellaV2 *(Android default)* |
| `risk_assessment` | Language identification, ASR, and RIAS |
| `combined` | Combined acoustic and conversational analysis |

Users can change the analysis mode through the Android application settings.

---

## Streaming Safeguards

The implementation includes:
- Independent streaming sessions
- Authentication
- Five-second audio-window reconstruction
- Partial audio-window processing
- Bounded processing queues
- Backpressure handling
- Maximum payload handling
- Session cleanup
- Disconnect handling
- Partial failure handling
- Incremental inference results

> **Important:** Preserve the existing WebSocket protocol and chunking implementation when modifying the gateway or Android application. See [Audio Format & 5-Second Windowing](audio-format-and-windowing.md) for byte-level framing details.
