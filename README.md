# CarePilot

A health triage and referral backend for patients in Kurnool district, Andhra Pradesh. You describe your symptoms in English text or Telugu speech, and it tells you one of three things: how to look after yourself at home, which named facility to visit, or to get emergency care now.

It is a triage aid, not a diagnostic tool. It never names a condition.

## Problem

Someone in a rural area often can't reach a doctor quickly and may not read English. The first question they need answered is "is this self-care, a clinic visit, or an emergency?" Telling a person with an emergency to rest at home is the worst mistake this system can make, so every step is built to raise the level of care when unsure, never to lower it.

## How it works

`POST /assess` runs four steps in order:

1. **Intake** (`app/agents/intake.py`): cleans the input and scans it for red-flag terms such as "chest pain". A match goes straight to emergency, before any model is called.
2. **Triage** (`app/agents/triage.py`): an LLM (Anthropic or Groq) proposes self-care, clinic, urgent or emergency. With no API key, a rule-based fallback answers "urgent" and marks the case for a physician to confirm.
3. **Guideline check** (`app/agents/verify.py`): TF-IDF search over a small guideline set. It can raise the level, never lower it.
4. **Referral** (`app/agents/referral.py`): turns the level into self-care steps, a facility from a sourced Kurnool list, or an emergency message.

`POST /assess/voice` takes Telugu audio through Bhashini, the government speech and translation API. Without Bhashini credentials it falls back to offline English speech recognition.

## Stack

Python 3.13, FastAPI, Pydantic, scikit-learn, Anthropic and Groq APIs, Tesseract OCR, pytest, Docker. A small plain-JavaScript web page is served at `/ui`.

## Run it

```bash
python3.13 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

```bash
curl -X POST http://127.0.0.1:8000/assess \
  -H "Content-Type: application/json" \
  -d '{"symptom_text": "chest pain since this morning", "age": 45, "duration_days": 0}'
# {"level":"emergency", ...}
```

This works with no API key. Set `ANTHROPIC_API_KEY` or `GROQ_API_KEY` to get model-based triage for cases without a red flag.

Tests: `pytest` (about 380 tests). The OCR and speech tests need `tesseract-ocr` and `espeak-ng` installed. The image-model tests need `torch`, which is in `requirements.txt`.

## Status and limits

- **Not deployed.** The Docker image builds and runs locally. Steps for a free host are in `DEPLOY.md`.
- **Guidelines are a starter set** written for this repo, not taken from ICMR or WHO documents. Two of the three facilities come from government listings; the third is a placeholder.
- **Evaluation is small.** `data/evaluation/test_cases.json` has 11 cases, 5 of them emergencies. Without an API key only 4 can be scored (the emergencies that contain a red-flag phrase), and all 4 are caught. The fifth emergency is reworded with no red-flag phrase and needs a model to score. Run it with `python -m app.evaluation`.
- **Bhashini** is tested against a fake backend only, not with live credentials.
- **The image classifier** (PyTorch) is written and tested on synthetic images, but not trained on real data and not used by `/assess`.
- **Second track:** `/case-intake*`, the physician console and the ABDM endpoints were started for Smart India Hackathon problem SIH26047. They sit outside the triage pipeline above.
- Health data used for testing must be public or de-identified. The DPDP Act 2023 would apply to real patient data.

## My role

I chose the problem and the scope (Kurnool district, Telugu voice input, escalate-only safety rules), directed the build, and reviewed and tested each change. Most of the code was written with Claude Code as a pair programmer, and the commit history shows that.

## More detail

- `docs/INTERVIEW_NOTES.md`: why each design decision was made, and the bugs found and fixed
- `docs/BUILD_LOG.md`: day-by-day progress
- `docs/DAILY_LOG.md`: short daily summaries
- `docs/DEPLOYMENT_NOTES.md`: Docker image details and Hugging Face Spaces steps
