# Mathieu Le Roux

**I take enterprise AI from pilot to production, and I build the evals and tooling that prove it worked.**

Principal Customer Success Manager at LinkedIn, in Paris. I deploy AI products with large enterprises across EMEA, from the first pilot to the renewal. For more than ten years I have worked where customers meet AI: conversational AI at iAdvize, a speech-to-text feedback pipeline at Google, a Voice of Customer program built from zero at Qonto. I build what I need to do that job well. This is where the public part lives.

<p align="center">
<a href="https://github.com/mathieu-le-roux/ai-deployment-success-lab"><img src="https://raw.githubusercontent.com/mathieu-le-roux/ai-deployment-success-lab/main/docs/02-eval-bench.png" alt="Evaluation bench: five models compared against gates fixed before the runs, verdict NO GO for all" width="100%"></a><br>
<sub>From the lab: five models, 40 cases, gates fixed before the first run. No model clears the gate, so the verdict is NO GO.</sub>
</p>

---

## Selected work

> **What is fictional.** These are demos I built to test Mistral models and APIs on imagined use cases. I do not work in manufacturing, and no real customer, employer or data appears in them. The CSM OS case study below is the one real system.

### [ai-deployment-success-lab](https://github.com/mathieu-le-roux/ai-deployment-success-lab) · what happens after the AI demo works

A triage assistant for non-conformance reports at an imagined naval and aerospace manufacturer (a scenario I made up to test the models), built for closed, air-gapped sites. Plus everything a customer needs after go-live.

- **Evaluation bench.** 5 models, 3 of them from Mistral, on 40 cases. The go/no-go gates were written before the first run, with 95% Wilson intervals. On draft labels, no model clears the critical-recall gate (95% minimum; best result 87.5%). The verdict is NO-GO, and the lab says so.
- **Update gate.** A computed go/no-go before any model change reaches production.
- **Adoption cockpit and handover pack.** Health, value and adoption views. Model fingerprints, a rollback plan, and a telemetry charter that ships counts only: never photos, names or part numbers.
- **Air-gap ready.** Swap the Mistral API for any local OpenAI-compatible server by changing one variable.

`Python` `RAG` `vision + embeddings` `JSON schema` `React`

### [voice-of-customer-pipeline](https://github.com/mathieu-le-roux/voice-of-customer-pipeline) · a spoken interview, turned into a signal a team can trust

Audio → local Whisper transcript → speaker turns → prosody hints → a JSON signal with a closed taxonomy → digest and ticket payloads.

- **Quote guardrail.** Every quote must appear word for word in the customer's own speech. If not, the model retries once, then the clip is flagged for review.
- **Measured, not claimed.** On 24 synthetic clips, one run of Mistral Small lifts theme accuracy from 75% to 95.8% and feature-request accuracy from 85% to 100% over a rules baseline. It does no better on sentiment. Both results are in the table, with the limits.
- **Swappable providers.** Rules, Mistral or OpenAI behind one interface. Open models run locally.

`faster-whisper` `diarization` `prosody` `guardrails` `evaluation`

### [birdsong-lab](https://github.com/mathieu-le-roux/birdsong-lab) · open bird detectors, evaluated honestly

BirdNET 3.0 and Perch 2.0 on openly licensed recordings, with a human deciding on each detection.

- **Honest numbers.** Held-out split by observer, calibration and bootstrap confidence intervals. Perch and BirdNET 3.0 are statistically indistinguishable on this sample, and the README says so.
- **Listening triage.** On 5 hours of synthetic streams, listening to 20% of the minutes finds 92% of the target ones.

`BirdNET` `Perch` `calibration` `bootstrap` `triage`

### CSM OS · an AI-native operating system for customer success (case study)

Built in about three months, around my own book of enterprise accounts. Every weekday at 08:00 it reads 14 types of sources, rebuilds one dated context per account and prepares the day: briefs, drafts and decks. Routines, roles and skills, not one big prompt.

- **The model writes, the code counts.** A fact gate checks every number, link and name against the run's facts. On its first pass it refused 4 rewrites out of 20; once fixed, 20 out of 20 went through.
- **Read wide, write narrow.** It reads everything but writes only drafts and its own records. Sending to customers, writing to systems of record and estimating are out by design.
- **Built like a product.** A React and TypeScript console (about 42,000 lines, 454 tests), a Python engine (about 13,000 lines) and a spec of nearly 20,000 lines.

The code stays private because it runs on company data. The build story is [on LinkedIn](https://www.linkedin.com/in/mathieuleroux/recent-activity/all/).

---

## How I work

- **Fix the gates before the run.** Success criteria are written before any model call. A model that misses them does not ship.
- **The model writes, the code counts.** Numbers, rankings and citations are checked by code, not by the model.
- **Report what failed next to what worked.** When I change a metric, I write down why and keep the old one on record.
- **Keep a human where the stakes are real.** The system drafts and cites. A person decides.

## Background

- **LinkedIn** · Principal CSM, enterprise AI deployment across EMEA · member of the Global AI Council · earlier, launched Talent Insights in France and Africa
- **Qonto** · built the Voice of Customer program from zero, reporting to the COO, from Series C to Series D
- **Google** · speech-to-text feedback pipeline, Voice of Customer for EMEA
- **iAdvize** · conversational AI insights; shipped an automatic conversation-quality score to 300+ customers
- Earlier at **Amazon**

## Get in touch

[LinkedIn](https://www.linkedin.com/in/mathieuleroux) · Paris, France · English and French
