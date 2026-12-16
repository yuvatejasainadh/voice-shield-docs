# Project Overview & Identity

**CloudForge Intelligence Core (CFIC) × VoiceShield**

- **Team:** Prompt Pirates
- **Organization:** SAI Labs
- **Event:** HackWithAditya 2026
- **Tagline:** *Building Intelligence. Securing Voices.*

CFIC (CloudForge Intelligence Core) is a distributed AI inference and orchestration platform powering **VoiceShield**, a real-time voice security system designed to detect AI-generated speech, manipulated audio, voice impersonation, and conversational fraud.

CFIC combines acoustic deepfake detection, language identification, multilingual automatic speech recognition, and conversational risk assessment through independently deployable AI microservices using Docker Compose, FastAPI, an inference orchestrator, and Cloudflare Tunnel for secure public API access.

VoiceShield's Android client communicates with the platform through real-time WebSocket audio streaming and chunk-based inference.

---

## 1. Acoustic Intelligence

Determines whether incoming audio contains genuine human speech or potentially synthetic/manipulated speech.

- PellaV2 K12 INT8 acoustic detection
- Five-second audio inference windows
- Segment-level predictions
- Confidence-based classification
- Global prediction aggregation
- Partial audio-window processing

**PellaV2 K12 INT8 is the sole deepfake detection model in the current architecture.**

---

## 2. Conversational Intelligence

Evaluates recognized speech to identify suspicious or potentially fraudulent conversational behavior.

- Automatic language identification
- Language-specific speech recognition
- English, Telugu, and Hindi ASR
- Gemma-powered RIAS conversational assessment
- Fraud, impersonation, threats, urgency, and social-engineering analysis

---

## 3. Core Objectives

- Detect AI-generated and manipulated speech
- Identify supported spoken languages
- Transcribe multilingual speech
- Detect suspicious conversational intent
- Combine acoustic and conversational evidence
- Return structured inference results
- Support real-time streaming and chunk-based processing
- Maintain independently deployable model services
- Operate within constrained CPU and memory environments

By combining acoustic authenticity detection with multilingual conversational risk assessment, VoiceShield aims to make voice interactions safer, more transparent, and more resistant to AI-powered impersonation and fraud.
