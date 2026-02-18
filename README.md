# ai-interview-platform

AI hiring platform built at Brudite. The goal was to replace the first two rounds of engineering interviews entirely — resume screening, initial technical interview, and candidate evaluation — with an automated system that's actually good enough to trust.

It worked. Reduced hiring time by 80% and eliminated ₹15-20L/year in recruiting costs.

---

## What it does

The flow is:

**Resume → OCR → Dynamic Interview → Adaptive Questioning + Cheating Detection → Report**

A candidate uploads their resume. The system parses it via OCR, extracts their claimed skills and experience, and uses that to generate a personalized interview. The questions aren't static — they adapt in real time based on how the candidate is answering. Strong answer to a Python question? The next one gets harder. Weak answer? It probes the gap before moving on.

At the end the recruiter gets a structured report with confidence scores, skill assessments, and flags from the cheating detection system.

---

## The avatar

The interviewer is a 3D avatar — modelled in Blender, rendered in Three.js in the browser. When it speaks, its mouth moves in sync with the audio. Not a simple open/close animation — actual lip shapes driven by viseme mapping.

Azure Cognitive Services TTS returns not just audio but a stream of viseme events alongside it. Each viseme corresponds to a mouth shape for a specific phoneme. There are 21 visemes total, each mapped to a blend shape on the 3D model designed in Blender specifically for this. As the TTS audio plays, the viseme events fire in sequence and drive the corresponding blend shapes in real time.

The hard part was latency — viseme events and audio need to land in sync or it looks uncanny. Solved with a buffer and offset calibration so blend shape transitions hit exactly on the right phoneme.

---

## Backend and infrastructure

The interview engine runs on FastAPI microservices. Core intelligence is a fine-tuned Mixtral 8x7B (52B parameters) using QLoRA 4-bit quantization — this generates questions and evaluates responses. Hybrid RAG with Pinecone pulls relevant domain knowledge into context per question.

Cheating detection runs as a parallel service throughout the interview — monitors tab switching, copy-paste events, response timing anomalies, and unusual mouse behaviour.

Hosted on AWS with Route 53 for DNS, EC2 for compute, and bare metal Kubernetes for autoscaling. CI/CD via GitHub Actions with MLflow tracking experiments and automated A/B testing baked in.

Numbers: 2,000+ interviews served, 99.7% uptime, 400+ concurrent WebSocket sessions at sub-200ms latency.

---

## Stack

**AI** — Mixtral 8x7B fine-tuned with QLoRA 4-bit, Hybrid RAG with Pinecone  
**Avatar** — Three.js, Blender (21 viseme blend shapes), Azure Cognitive Services TTS  
**Backend** — FastAPI, WebSocket, Python  
**Infrastructure** — AWS (Route 53, EC2, ECS), bare metal Kubernetes, GitHub Actions  
**MLOps** — MLflow, automated A/B testing  

---

## Structure

```
ai-interview-platform/
├── frontend/
│   ├── src/
│   │   ├── avatar/
│   │   │   ├── AvatarRenderer.js
│   │   │   ├── VisemeSync.js
│   │   │   ├── blendshapes.js
│   │   │   └── models/          # .glb files (not tracked)
│   │   ├── interview/
│   │   │   ├── SessionManager.js
│   │   │   ├── QuestionDisplay.jsx
│   │   │   └── Timer.jsx
│   │   └── ws_client.js
│   └── public/
│
├── backend/
│   ├── main.py
│   ├── routers/
│   │   ├── session.py
│   │   └── report.py
│   ├── engine/
│   │   ├── interviewer.py
│   │   ├── difficulty.py
│   │   └── prompts/
│   │       ├── base.txt
│   │       └── followup.txt
│   ├── resume/
│   │   ├── ocr.py
│   │   └── parser.py
│   ├── proctoring/
│   │   └── monitor.py
│   └── rag/
│       ├── ingest.py
│       └── retrieve.py
│
├── ml/
│   ├── train_mixtral.py
│   ├── prep_dataset.py
│   └── lora_config.yaml
│
└── infra/
    ├── k8s/
    └── .github/
        └── workflows/
            └── deploy.yml
```

---

Built by [Chirag Saraswat](https://github.com/chin-cyber21)
