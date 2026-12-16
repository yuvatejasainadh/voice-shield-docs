# Security & Reliability

## 1. API Security

The API Gateway provides configuration for:
- API-key authentication
- Request validation
- WebSocket authentication
- Structured error handling
- Request management
- Payload limits

---

## 2. Infrastructure Security

- Keep model-serving endpoints private.
- Expose only the API Gateway through Cloudflare Tunnel.
- Store credentials outside Git.
- Never expose model-service ports publicly.
- Avoid logging sensitive audio or authentication information.
- Validate incoming WebSocket control messages.
- Apply appropriate request and inference timeouts.

---

## 3. Reliability

The architecture supports:
- Independent model containers
- Model readiness checks
- Health checks
- Bounded WebSocket processing queues
- Audio buffer limits
- Session cleanup
- Downstream error handling
- Explicit model inference failures

> A healthy container does not automatically indicate successful model inference. Validate model readiness and actual predictions independently.
