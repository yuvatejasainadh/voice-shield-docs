# Contributing to CFIC × VoiceShield

## Pull Request Workflow

1. Sync `main` (`git switch main` and `git pull origin main`).
2. Create a feature branch (`git switch -c feat/your-feature-name`).
3. Implement focused changes and run relevant unit/integration tests.
4. Commit reviewed files (`git commit -m "feat: describe your changes"`).
5. Push your branch (`git push -u origin feat/your-feature-name`) and open a Pull Request.

See [Development Workflow & Principles](docs/team/development-workflow.md) for the complete 10-point engineering checklist.

## Documentation & Safety Rules

- **Verify before claiming:** Distinguish verified measurements from unverified production guarantees.
- **No removed services:** Do not reintroduce `model-vmc-south` or `model-aasist-fallback`.
- **Single deepfake detector:** Keep **PellaV2 K12 INT8** documented as the sole acoustic spoof-detection model.
- **Protect secrets & weights:** Never commit `.env` files, API keys, Cloudflare tokens, Hugging Face tokens, private audio, or `.pt`/`.nemo` model binaries.
- **Keep protocols intact:** Do not alter the canonical WebSocket PCM s16le 16 kHz mono contract without coordinated gateway and Android updates.
