# Repository Structure

```text
CFIC-VoiceShield-HackVersion/
│
├── api-gateway/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── middleware/
│   │   ├── orchestration/
│   │   ├── schemas/
│   │   └── services/
│   │
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── contracts/
│   │
│   └── Dockerfile
│
├── cloud-inference/
│   ├── orchestrator/
│   │   ├── app/
│   │   │   ├── api/
│   │   │   ├── core/
│   │   │   ├── routing/
│   │   │   ├── schemas/
│   │   │   └── services/
│   │   └── tests/
│   │
│   ├── models/
│   │   ├── lid/
│   │   ├── asr/
│   │   │   └── indicconformer/
│   │   │       ├── telugu/
│   │   │       └── hindi/
│   │   ├── pellav2/
│   │   │   ├── app/
│   │   │   ├── config/
│   │   │   ├── weights/
│   │   │   └── Dockerfile
│   │   └── rias/
│   │
│   └── shared/
│
├── docs/
│   ├── WEBSOCKET_STREAMING.md
│   ├── AUDIO_FORMAT_SUPPORT.md
│   └── architecture/
│
├── infrastructure/
│   ├── monitoring/
│   ├── postgres/
│   └── redis/
│
├── scripts/
│
├── docker-compose.yml
├── .env.example
├── requirements-dev.txt
└── README.md
```

> This is a conceptual repository layout. Refer to the actual repository (`https://github.com/yuvatejasainadh/cfic-for-voice-shield-hwa`) for the exact current file structure.

### Removed Directories

```text
cloud-inference/models/vmc-south/
cloud-inference/models/aasist-fallback/
```

These directories are no longer part of the active architecture.
