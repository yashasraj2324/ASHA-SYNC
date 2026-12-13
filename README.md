# ASHA Dhwani

**Speak the visit once. The forms fill themselves. Offline, on the phone.**

iQOO Builders Cup, India Edition | Track: HealthTech | Team lead: Yashas Raj

---

## Pitch deck

### Slide 1: The one-line pitch

ASHA Dhwani is an offline, on-device voice assistant that turns a 30-second spoken home-visit report into ready-to-confirm ASHA forms and flags danger signs before the worker leaves the door.

### Slide 2: The problem

- India has over a million ASHA workers, the backbone of community health in villages.
- They record each visit on paper registers, then again in government apps, WhatsApp groups and spreadsheets. One ASHA described in a published report juggles seven apps.
- A study of 81 community health workers and block-level officers found duplicated reporting across WhatsApp and official portals, plus digital fatigue and unequal burden on older or less digitally literate workers.
- Result: hours of data entry replace hours of care, and danger signs can sit unnoticed in a register.

Sources:
- [Newlines: India's digital health push is overworking its front-line women](https://newlinesmag.com/reportage/indias-digital-health-push-is-overworking-its-front-line-women/)
- [MDPI Healthcare: WhatsApp as informal digital infrastructure for community health workers](https://mdpi.com/2227-9032/13/17/2223)

### Slide 3: Who suffers

ASHA workers and the ANMs who supervise them, mostly in low-connectivity villages, working in Kannada, Hindi and mixed speech. Many type very little and already rely on voice messages.

### Slide 4: Why today's tools fall short

- Government and NGO apps add screens; they do not remove the paper register.
- Chatbots answer questions but do not do the data entry.
- Cloud-first tools need signal and send patient data off the phone.

### Slide 5: The solution

1. **Speak** a home visit once, in her own language (about 30 seconds).
2. **Extract**: on-device speech recognition and a small language model turn it into structured fields for ANC, HBNC and CBAC forms.
3. **Check**: a rules layer built from the official HBNC and MCP-card guidelines flags danger signs (for example high blood pressure in pregnancy, or a newborn not feeding) and prompts referral.
4. **Confirm**: one screen shows every filled field. Nothing is submitted until the worker confirms. AI drafts, a human decides.
5. **Export** to the forms she already fills, and queue for sync when signal returns.
6. **Scan** a paper register page with the camera to digitise old records.

### Slide 6: What the phone does (why this belongs on the iQOO 16)

| Phone capability | Use |
|---|---|
| Microphone | On-device speech recognition, no network needed |
| On-device small language model (quantised, Gemma-class) | Field extraction and structured output, patient data stays on the phone |
| Camera | Register scanning and OCR |
| NPU / GPU | Fast local inference |
| Battery, heat, memory | Profiled and budgeted so it lasts a full field day on a mid-range phone |
| Local storage | Offline queue that syncs when signal returns |

### Slide 7: How it works

```
Voice (mic) -> on-device ASR -> small LLM extracts fields (JSON)
                                   |
                                   v
              guideline rules (danger signs, referral prompts)
                                   |
                                   v
          confirm screen -> export to forms / offline queue -> sync
Camera -> OCR of paper register -> same pipeline
```

### Slide 8: Honest positioning

Voice-to-form tools for ASHAs already exist, including open-source hackathon projects and research pilots. We do not claim the problem is unsolved. Our focus:

- Fully offline, on-device operation, with Kannada as a first-class language
- Danger-sign rules grounded in official guidelines, kept separate from the language model so they can be audited
- A measured battery, heat and memory budget on a real phone
- Human confirmation on every record

### Slide 9: Business viability

- Pilots with NGOs and district health missions
- Per-worker licence or grant-funded rollout
- Works by export, so it complements government systems instead of replacing them
- Low cost to deploy: runs on phones workers already carry

### Slide 10: Prototype plan (Dec 16 to 20)

- Voice-to-form for HBNC and ANC on realistic mock forms
- Danger-sign rules engine with test cases
- On-device inference benchmark (latency, battery, heat, memory)
- Demo: speak a visit offline, confirm the filled form, see a danger-sign flag

### Slide 11: Risks and how we handle them

| Risk | Mitigation |
|---|---|
| Speech recognition accuracy on village audio and mixed speech | Test early with noisy samples; confirm screen catches errors; fall back to cloud only when the worker allows |
| No access to real government apps | Mock forms on standard fields; export-based integration |
| Medical safety | Rules separate from the LLM; AI only drafts; worker confirms; not a diagnostic tool |
| Government buyer | Start with NGO and mission pilots |

### Slide 12: Team

Yashas Raj, B.E. Artificial Intelligence and Machine Learning. Builds AI-agent and RAG projects in Python (see [github.com/yashasraj2324](https://github.com/yashasraj2324)).

---

## Status

Idea stage, entered in the iQOO Builders Cup. Prototype to follow if shortlisted.
