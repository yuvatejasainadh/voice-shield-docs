# Conversational Intelligence — RIAS Gemma

**RIAS** (Risk Intelligence Assessment System) analyzes recognized speech to identify suspicious conversational behavior.

- **Service:** `model-rias-gemma` (`cfic-model-rias-gemma`)
- **Port:** `8331`

RIAS operates independently of PellaV2.

---

## Responsibilities

- Analyze recognized transcripts
- Identify potentially fraudulent conversational intent
- Detect artificial urgency
- Identify financial manipulation
- Detect impersonation attempts
- Identify threatening or coercive language
- Recognize social-engineering patterns
- Return structured risk-assessment results

---

## Processing Flow

```mermaid
flowchart TD
    A["Recognized Transcript"] --> B["RIAS Input"]
    B --> C["Gemma Inference"]
    C --> D["Risk Classification"]
    D --> E["Structured Assessment"]
    E --> F["Orchestrator"]
```

The RIAS service is invoked through the orchestrator's conversational risk-assessment pipeline. Model readiness and successful inference should be checked independently.
