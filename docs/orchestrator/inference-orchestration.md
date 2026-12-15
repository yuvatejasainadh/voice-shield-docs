# Cloud Inference Orchestrator

The **Cloud Inference Orchestrator** (`cfic-inference-orchestrator`, Port `8200`) coordinates the individual AI model microservices.

---

## 1. Acoustic Detection Flow

```mermaid
flowchart TD
    A["Incoming Audio Window"] --> B["Audio Normalization"]
    B --> C["PellaV2 K12 INT8"]
    C --> D["Acoustic Prediction"]
    D --> E["Confidence and Segment Result"]
    E --> F["Global Aggregation"]
```

The acoustic detection pipeline exclusively uses **PellaV2 K12 INT8**.

> If PellaV2 is unavailable, the inference pipeline must report an explicit failure rather than silently switching to another model or returning a mock prediction.

---

## 2. Conversational Risk Assessment Flow

```mermaid
flowchart TD
    A["Incoming Audio"] --> B["Language Identification"]
    B --> C{"Detected Language"}

    C -->|en| D["English ASR"]
    C -->|te| E["Telugu ASR"]
    C -->|hi| F["Hindi ASR"]

    C -->|Unsupported| G["Unsupported Language Handling"]

    D --> H["Recognized Transcript"]
    E --> H
    F --> H

    H --> I["Gemma RIAS"]
    I --> J["Conversational Risk Assessment"]
```

---

## 3. Language Routing

| Language | Language Code | Model | Service |
|---|---|---|---|
| English | `en` | Whisper Base English | `model-asr-en` |
| Telugu | `te` | IndicConformer Telugu | `model-asr-te` |
| Hindi | `hi` | IndicConformer Hindi | `model-asr-hi` |

Unsupported languages are handled through the orchestrator's language-routing policy. They must not be silently routed to an unrelated ASR model.

---

## 4. Combined Analysis

The combined analysis coordinates:
1. Acoustic deepfake detection through **PellaV2**
2. Language identification through **LID**
3. Language-specific speech recognition
4. Conversational risk assessment through **RIAS**
5. Aggregation of the available inference results

Acoustic authenticity and conversational intent are separate signals — a genuine-sounding voice can still participate in a fraudulent conversation.
