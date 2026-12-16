# Current Architecture Status & Limitations

## Implementation Matrix

| Component | Status |
|---|---|
| CFIC microservices architecture | Implemented |
| FastAPI API Gateway | Implemented |
| Cloud Inference Orchestrator | Implemented |
| Public Cloudflare Tunnel | Deployed and health-verified |
| PellaV2 K12 INT8 | Integrated |
| Exclusive PellaV2 spoof routing | Implemented and regression-tested |
| Open-Vakgyata LID | Integrated |
| English ASR | Integrated |
| Telugu IndicConformer ASR | Real model integrated and sample-tested |
| Hindi IndicConformer ASR | Real model integrated and sample-tested |
| Gemma RIAS | Integrated |
| Unified WebSocket streaming | Implemented |
| Five-second audio chunking | Implemented and tested |
| Partial audio-window handling | Implemented and tested |
| Authentication and session isolation | Integration-tested |
| Concurrent inference | Initial 3-request test passed |
| Sustained production load | Requires further verification |
| Real multilingual end-to-end accuracy | Requires dedicated evaluation |

---

## Important Limitations

- The primary Android integration uses real-time WebSocket streaming (there is no audio recording or file-upload workflow in the streaming integration).
- WebSocket audio processing uses **PCM s16le at 16 kHz mono**.
- Language routing depends on LID prediction quality.
- Unsupported languages are handled explicitly rather than silently routed to an unrelated ASR model.
- Acoustic and conversational predictions are separate signals — a genuine-sounding voice can still participate in a fraudulent conversation.
- Full production performance depends on host CPU, RAM, model initialization, and concurrency.
- A successful short concurrent test does not establish unlimited concurrency or production readiness.
