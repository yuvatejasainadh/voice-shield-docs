# Audio Format & 5-Second Windowing

## Canonical Audio Format

The streaming pipeline uses a canonical audio representation:

| Property | Value |
|---|---|
| Encoding | PCM signed 16-bit little-endian |
| Sample rate | 16,000 Hz |
| Channels | Mono |
| Sample width | 16 bits |
| Transport | Binary WebSocket frames |
| Default inference window | 5 seconds |

Incoming audio chunks are reconstructed into inference windows by the server. Network chunk boundaries do not have to align with inference-window boundaries.

---

## Five-Second Audio Windowing

At 16 kHz mono PCM s16le:

```text
16,000 samples/second
× 2 bytes/sample
× 5 seconds

= 160,000 bytes
```

| Audio Duration | PCM Payload | Inference Windows |
|---|---:|---|
| 5 seconds | 160,000 bytes | 1 complete |
| 7 seconds | 224,000 bytes | 1 complete + 1 partial |
| 10 seconds | 320,000 bytes | 2 complete |
| 12 seconds | 384,000 bytes | 2 complete + 1 partial |

Partial windows are handled according to the existing streaming finalization logic.
