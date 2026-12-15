# Concurrent Execution & Resource Verification

The full CFIC stack has undergone an initial concurrent startup and inference verification on Windows using Docker Desktop and WSL2.

---

## 1. Tested Environment

| Resource | Measured Value |
|---|---:|
| Windows physical RAM | 15.65 GiB |
| Available Windows RAM at baseline | 3.23 GiB |
| Logical CPUs | 12 |
| Docker / WSL2 CPUs | 12 |
| Docker / WSL2 memory limit | 7.583 GiB |

---

## 2. Service Verification

| Service | Container | Reported Status |
|---|---|---|
| API Gateway | `cfic-api-gateway` | Healthy |
| Inference Orchestrator | `cfic-inference-orchestrator` | Healthy |
| Language Identification | `cfic-model-lid` | Healthy |
| English ASR | `cfic-model-asr-en` | Healthy |
| Telugu ASR | `cfic-model-asr-te` | Healthy |
| Hindi ASR | `cfic-model-asr-hi` | Healthy |
| PellaV2 | `cfic-model-pellav2` | Healthy |
| RIAS Gemma | `cfic-model-rias-gemma` | Healthy |
| Cloudflare Tunnel | `cfic-cloudflared` | Running |

---

## 3. Observed Memory Consumption

| Service | Observed RAM |
|---|---:|
| Telugu ASR | 1.311 GiB |
| Hindi ASR | 1.311 GiB |
| PellaV2 | 1.043 GiB |
| RIAS Gemma | 1.049 GiB |
| LID | 350.6 MiB |
| English ASR | 312.8 MiB |
| Orchestrator | 45.77 MiB |
| API Gateway | 43.97 MiB |

*These are observed measurements from the reported test, not fixed resource requirements.*

---

## 4. Concurrent Inference Test

Three concurrent inference requests (Telugu, Hindi, English) were submitted through the Cloud Inference Orchestrator:

| Metric | Result |
|---|---:|
| Concurrent requests | 3 |
| Successful requests | 3 |
| Failed requests | 0 |
| Average reported latency | 22,719.5 ms |
| OOM kills | 0 |

PellaV2 spoof inference succeeded for all three requests.

> **Important Test Limitation:** The synthetic gTTS Telugu and Hindi samples were incorrectly identified by LID as Gujarati (`gu`). Consequently, ASR was skipped by the unsupported-language guard. This test verified concurrent request handling and the guard behavior, **not** successful Telugu and Hindi end-to-end ASR through LID. Real Telugu and Hindi recordings must be used for a valid multilingual end-to-end test.

---

## 5. Before & After Architecture Cleanup

| Measurement | Before removal | After removal |
|---|---:|---:|
| Docker memory usage | ~6.10 GiB | ~5.99 GiB |
| WSL2 memory limit | 7.583 GiB | 7.583 GiB |
| OOM kills | 0 | 0 |
| Container restarts | 0 | 0 |

Removing VMC South and AASIST yielded an observed memory reduction of approximately `0.11 GiB` while simplifying the architecture.

---

## 6. Current Verification Verdict: **PASS WITH LIMITATIONS**

**Verified:**
- Remaining services started and became healthy
- PellaV2 is the only deepfake detection model
- Orchestrator regression tests passed
- Three concurrent inference requests completed without OOM
- No container restarts were reported

**Still requiring further verification:**
- Sustained concurrent inference
- Full real-audio Telugu and Hindi end-to-end routing
- Multiple simultaneous WebSocket sessions under load
- REST and WebSocket coexistence under sustained load
- Peak memory during sustained RIAS and PellaV2 inference
