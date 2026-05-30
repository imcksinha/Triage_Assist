# TriageAssist

AI-powered medical triage agent built on a multi-agent architecture using Anthropic Claude.

## What it does

TriageAssist guides patients through structured symptom analysis and returns a safety-filtered, urgency-classified response. It is a clinical decision-support tool — not a diagnostic engine.

## Agent pipeline

| Agent | Role |
|-------|------|
| Agent 1 | Intake & Symptom Extraction |
| Agent 2 | Follow-Up Questioning (ReAct loop) |
| Agent 3 | Condition Suggestion (NHS API + OpenFDA) |
| Agent 4 | Triage & Urgency Classification (E1–E4) |
| Agent 5 | Response Synthesis & Safety Filter |

## Setup

1. Clone the repo
2. Copy `.env.example` to `.env` and add your Anthropic API key
3. Install dependencies: `pip install -r requirements.txt`
4. Open `notebooks/triage_assist.ipynb` in Jupyter or Google Colab

## Disclaimer

TriageAssist provides general health information only and does not constitute medical advice or a clinical diagnosis. Always consult a qualified healthcare professional for medical concerns.# Triage_Assist
