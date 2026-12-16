# Testing & Real-Audio Evaluation

CFIC includes unit tests and integration tests for model routing, inference orchestration, WebSocket streaming, and audio processing.

---

## 1. Orchestrator Tests

```powershell
cd cloud-inference/orchestrator
pytest tests -v
```

Previously verified after removal of VMC South and AASIST: **18/18 tests passed**.

Coverage includes:
- Language routing
- PellaV2 integration
- RIAS integration
- Unsupported language handling
- Orchestrator inference behavior

---

## 2. WebSocket Integration Tests

```powershell
pytest api-gateway/tests/integration/test_ws_unified.py -v
```

Previously verified result: **16/16 tests passed**.

Coverage includes:
- Authentication
- Analysis mode isolation
- Audio chunking
- Maximum payload handling
- Session cleanup
- Partial failure handling

---

## 3. Telugu & Hindi ASR Tests

Run the relevant ASR test suites using the project's configured Python environment.

Previously verified:
- **Telugu ASR:** 2/2 passed
- **Hindi ASR:** 2/2 passed

Both services successfully loaded real IndicConformer checkpoints and produced sample transcriptions.

---

## 4. Real Audio Evaluation

Use appropriately labeled and consented audio samples. Synthetic test fixtures should not be treated as proof of real-world detection accuracy.

### Recommended Evaluation Categories
- Genuine human speech
- AI-generated speech
- Voice-cloned speech
- Partially manipulated speech
- English recordings
- Telugu recordings
- Hindi recordings

### Metrics to Measure
- Accuracy, Precision, Recall, F1-score
- Equal Error Rate (EER)
- False Acceptance Rate (FAR)
- False Rejection Rate (FRR)
- Segment-level confidence
- Inference latency
- Peak memory consumption
