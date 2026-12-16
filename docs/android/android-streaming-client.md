# Android Streaming Integration

VoiceShield's Android client communicates with the CFIC platform through **real-time WebSocket audio streaming** and chunk-based inference.

---

## Streaming Connection

- **Public endpoint:** `wss://cfic-api.yuvatejasainadh.me/ws/analyze`
- **Local endpoint:** `ws://localhost:8000/ws/analyze`
- **Default streaming mode:** `deepfake_detection` (users can switch to `risk_assessment` or `combined` in application settings)

---

## Audio Capture & Transmission

1. **Real-time capture** from the Android microphone in canonical **PCM signed 16-bit little-endian (`s16le`), 16,000 Hz, mono (16-bit)** format.
2. **Binary WebSocket frames** transmit audio chunks continuously to the API Gateway.
3. Network chunk boundaries do not need to align with the server's **5-second (160,000-byte)** inference windows; the gateway reconstructs windows and handles partial trailing windows on finalization.
4. The gateway returns incremental progress and prediction events back to the Android client.

> There is no audio recording or file-upload workflow in the VoiceShield streaming integration. Preserve the existing WebSocket protocol and chunking implementation when modifying the gateway or Android application.
