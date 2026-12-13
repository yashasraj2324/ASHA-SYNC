# ASHA Dhwani

**Speak the visit once. The forms fill themselves. Offline, on the phone.**

An offline, on-device voice assistant for ASHA workers. She speaks a 30-second home-visit report in her own language. ASHA Dhwani turns it into ready-to-confirm forms and flags danger signs before she leaves the door.

`iQOO Builders Cup, India Edition` · `Track: HealthTech` · `Team lead: Yashas Raj` · `Status: idea stage`

---

## The problem

India has over a million ASHA workers, the backbone of community health in villages. They record each visit on a paper register, then again in government apps, WhatsApp groups and spreadsheets. One ASHA described in a published report juggles seven apps.

A study of 81 community health workers and block-level officers found duplicated reporting across WhatsApp and official portals, digital fatigue, and an unequal burden on older or less digitally literate workers.

The result: hours of data entry replace hours of care, and danger signs can sit unnoticed in a register.

**Who it affects:** ASHA workers and the ANMs who supervise them, mostly in low-connectivity villages, working in Kannada, Hindi and mixed speech.

**Why today's tools fall short:**

| Tool type | Gap |
|---|---|
| Government and NGO apps | Add screens; the paper register stays |
| Chatbots | Answer questions but do not do the data entry |
| Cloud-first tools | Need signal and send patient data off the phone |

## How it works

1. **Speak** a home visit once, in her own language (about 30 seconds).
2. **Extract.** On-device speech recognition and a small language model turn it into structured fields for ANC, HBNC and CBAC forms.
3. **Check.** A rules layer built from the official HBNC and MCP-card guidelines flags danger signs (for example high blood pressure in pregnancy, or a newborn not feeding) and prompts referral.
4. **Confirm.** One screen shows every filled field. Nothing is submitted until the worker confirms. AI drafts, a human decides.
5. **Export** to the forms she already fills, and queue for sync when signal returns.
6. **Scan** a paper register page with the camera to digitise old records.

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

The danger-sign rules sit apart from the language model, so they can be audited.

## What the phone does

| Capability | Use |
|---|---|
| Microphone | On-device speech recognition, no network needed |
| Small language model (quantised, Gemma-class) | Field extraction and structured output; patient data stays on the phone |
| Camera | Register scanning and OCR |
| NPU / GPU | Fast local inference |
| Battery, heat, memory | Profiled and budgeted to last a full field day on a mid-range phone |
| Local storage | Offline queue that syncs when signal returns |

## Honest positioning

Voice-to-form tools for ASHAs already exist, including open-source hackathon projects and research pilots. We do not claim the problem is unsolved. Our focus:

- **Fully offline, on-device**, with Kannada as a first-class language
- **Auditable danger-sign rules** grounded in official guidelines, kept separate from the language model
- **A measured battery, heat and memory budget** on a real phone
- **Human confirmation** on every record

## Business viability

- Pilots with NGOs and district health missions
- Per-worker licence or grant-funded rollout
- Works by export, so it complements government systems instead of replacing them
- Low cost to deploy: runs on phones workers already carry

## Prototype plan (Dec 16 to 20)

- [ ] Voice-to-form for HBNC and ANC on realistic mock forms
- [ ] Danger-sign rules engine with test cases
- [ ] On-device inference benchmark (latency, battery, heat, memory)
- [ ] Demo: speak a visit offline, confirm the filled form, see a danger-sign flag

## Risks

| Risk | Mitigation |
|---|---|
| Speech accuracy on village audio and mixed speech | Test early with noisy samples; the confirm screen catches errors; cloud fallback only if the worker allows it |
| No access to real government apps | Mock forms on standard fields; export-based integration |
| Medical safety | Rules separate from the LLM; AI only drafts; worker confirms; not a diagnostic tool |
| Government as buyer | Start with NGO and mission pilots |

## Team

**Yashas Raj**, B.E. Artificial Intelligence and Machine Learning. Builds AI-agent and RAG projects in Python. [github.com/yashasraj2324](https://github.com/yashasraj2324)

## Sources

- [Newlines: India's digital health push is overworking its front-line women](https://newlinesmag.com/reportage/indias-digital-health-push-is-overworking-its-front-line-women/)
- [MDPI Healthcare: WhatsApp as informal digital infrastructure for community health workers](https://mdpi.com/2227-9032/13/17/2223)

---

*ASHA Dhwani is a drafting aid, not a diagnostic tool. A worker confirms every record.*
