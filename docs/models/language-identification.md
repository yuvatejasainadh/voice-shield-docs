# Language Identification — Open-Vakgyata

- **Selected model:** `onecxi/open-vakgyata`
- **Service:** `model-lid` (`cfic-model-lid`)
- **Port:** `8301`

---

## Responsibilities

- Detect the spoken language
- Return language identification results
- Provide language codes for downstream routing (`en`, `te`, `hi`)
- Handle unsupported languages
- Prevent inappropriate ASR selection (unsupported languages must not be silently routed to an unrelated ASR model)

---

## Observed Test Limitation

During the 3-request concurrent inference test, synthetic gTTS Telugu and Hindi samples were misidentified by LID as Gujarati (`gu`). Consequently, ASR was skipped by the unsupported-language guard. Real Telugu and Hindi recordings must be used to validate end-to-end multilingual routing through LID.
