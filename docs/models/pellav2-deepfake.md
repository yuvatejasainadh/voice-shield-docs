# Acoustic Intelligence — PellaV2 K12 INT8

**PellaV2** (`cfic-model-pellav2`, Port `8321`) is the only acoustic deepfake detection model in the current CFIC architecture. It uses a K12 INT8 quantized checkpoint to reduce CPU memory consumption and support inference in a constrained Docker environment.

---

## Model Information

| Parameter | Value |
|---|---|
| Model | PellaV2 |
| Variant | K12 |
| Quantization | INT8 |
| Runtime | PyTorch CPU |
| Checkpoint | `pellav2_k12_int8_final.pt` |
| Input sample rate | 16 kHz |
| Default threshold | 0.50 |

---

## Model Source & Integrity

- **Hugging Face:** https://huggingface.co/varunpadavala/cfic-pellav2-k12-int8
- **Pinned revision:** `7e07beb19629efd2edd959112d2cebf57cbcfb91`
- **Checkpoint SHA-256:** `41c14cd6252fd3e94475b3277eb13b6f8fc463d5edf5b741b521f14bcfda0f98`

---

## Model Directory

```text
cloud-inference/
└── models/
    └── pellav2/
        ├── app/
        │   ├── config.py
        │   ├── model.py
        │   └── main.py
        ├── config/
        │   ├── w2v_bert_config.json
        │   └── k12_calibration.json
        ├── weights/
        │   └── pellav2_k12_int8_final.pt
        └── Dockerfile
```

---

## Runtime Configuration

```env
PELLAV2_USE_MOCK=false
PELLAV2_CHECKPOINT_FORMAT=int8
PELLAV2_MODEL_PATH=/app/weights/pellav2_k12_int8_final.pt
PELLAV2_CONFIG_PATH=/app/config/w2v_bert_config.json
PELLAV2_CALIBRATION_PATH=/app/config/k12_calibration.json
PELLAV2_THRESHOLD=0.50
```

---

## Readiness Verification

```powershell
curl.exe -i http://localhost:8321/ready
```

The readiness endpoint should indicate that the model has loaded successfully. A healthy container alone is not proof of successful inference — always validate actual model predictions using audio samples.
