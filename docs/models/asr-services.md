# Multilingual ASR Services — Whisper & IndicConformer

## 1. English ASR

- **Service:** `model-asr-en` (`cfic-model-asr-en`)
- **Port:** `8311`
- **Model:** `Whisper Base English`
- **Responsibilities:** Convert English speech into text and supply recognized text to the RIAS pipeline.

---

## 2. Telugu ASR

- **Service:** `model-asr-te` (`cfic-model-asr-te`)
- **Port:** `8312`
- **Official Hugging Face model:** `ai4bharat/indicconformer_stt_te_hybrid_rnnt_large`
- **Checkpoint:**
  ```text
  cloud-inference/models/asr/indicconformer/telugu/weights/
  indicconformer_stt_te_hybrid_rnnt_large.nemo
  ```

---

## 3. Hindi ASR

- **Service:** `model-asr-hi` (`cfic-model-asr-hi`)
- **Port:** `8313`
- **Official Hugging Face model:** `ai4bharat/indicconformer_stt_hi_hybrid_rnnt_large`
- **Checkpoint:**
  ```text
  cloud-inference/models/asr/indicconformer/hindi/weights/
  indicconformer_stt_hi_hybrid_rnnt_large.nemo
  ```

---

## 4. IndicConformer Implementation

The Telugu and Hindi ASR services use real NeMo model loading with the **AI4Bharat NeMo fork**:
- CPU-based PyTorch inference
- 16 kHz audio processing
- Language-specific model configuration
- Audio decoding and resampling
- Real checkpoint loading and model readiness checks
- No mock fallback when real inference is required

Model weights are maintained outside Git and must not be committed.

---

## 5. ASR Validation Results

Previously verified sample outputs *(individual sample measurements, not guaranteed production latency)*:

| Language | Example Transcription | Reported Latency |
|---|---|---:|
| Telugu | నమస్కారం మీ బ్యాంక్ ఖాతా వివరాలు తనిఖీ చేయండి | 612.77 ms |
| Hindi | नमस्ते कृपया अपने बैंक खाते की जाँच करें | 556.58 ms |
