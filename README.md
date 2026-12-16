<div align="center">

# TARS

**Threat Analysis and Response System**

An autonomous security agent that detects anomalous network traffic, chooses a proportionate response, explains its reasoning in plain English, and verifies that the response worked.

![Python](https://img.shields.io/badge/Python_3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Celery](https://img.shields.io/badge/Celery_+_Redis-37814A?logo=celery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_14-000000?logo=nextdotjs&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_LLM-F55036)
![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)

**[Live demo](https://tars-threat-analysis-response-syste.vercel.app)** ·
[War Games](https://tars-threat-analysis-response-syste.vercel.app/war-games) ·
[Deployment guide](DEPLOYMENT.md)

<img src="docs/wargames.gif" alt="War Games: a brute-force simulation streams events that TARS scores and blocks" width="900">

</div>

> **About the hosted demo.** The Vercel deployment serves the frontend only. *War Games* simulates traffic in the browser, so it works without a backend. *Mission Control* needs the FastAPI backend, Redis and Celery; run the stack locally (see [Getting started](#getting-started)) to see live detections there.

---

## Contents

- [Overview](#overview)
- [System architecture](#system-architecture)
- [The agent loop](#the-agent-loop)
- [Safety model](#safety-model)
- [Mission Control](#mission-control)
- [Technology](#technology)
- [Getting started](#getting-started)
- [Protecting an Express app](#protecting-an-express-app)
- [Project structure](#project-structure)

## Overview

Most intrusion-detection tools stop at an alert, and the analyst is left to decide what to do. TARS closes the loop: it scores each event, reasons about the attacker's history and kill-chain stage, picks the least severe action that will work, and then checks the outcome. Every decision is recorded with a written explanation, and every automated action can be shadowed, queued for approval or rolled back.

## System architecture

```mermaid
flowchart LR
    subgraph Sources["Traffic sources"]
        SDK["tars-sdk-node<br/>Express middleware"]
        REST["REST ingestion"]
        SIM["Traffic simulator<br/>and War Games"]
    end

    subgraph Backend["FastAPI backend"]
        GW["API gateway<br/>REST, SSE, WebSocket"]
        BUS[("Redis<br/>event bus and broker")]
        subgraph Workers["Celery worker and beat"]
            DETECT["Detection<br/>Isolation Forest + One-Class SVM,<br/>sequence detector"]
            REASON["Reasoning<br/>IP history, kill-chain stage"]
            DECIDE["Decision<br/>action scoring"]
            GATE["Execution gate<br/>shadow, approval, rollback"]
        end
        LLM["Explainer<br/>Groq LLaMA, rule-based fallback"]
        PG[("PostgreSQL")]
    end

    UI["Next.js Mission Control"]

    SDK --> GW
    REST --> GW
    SIM --> GW
    GW --> BUS --> DETECT --> REASON --> DECIDE --> GATE
    REASON --> LLM
    GATE --> PG
    DETECT --> PG
    PG --> GW
    GW -- "live updates via SSE / WebSocket" --> UI
```

## The agent loop

Every batch of traffic goes through seven steps: **Observe, Analyze, Reason, Decide, Act, Learn, Validate**.

```mermaid
flowchart LR
    O["Observe"] --> A["Analyze"] --> R["Reason"] --> D["Decide"] --> X["Act"] --> V["Validate"]
    V --> L["Learn"]
    L -. "thresholds and retrained models" .-> A
```

| Step | Implementation |
|---|---|
| **Observe** | Events arrive over the REST API or from the Express middleware in [`tars-sdk-node`](tars-sdk-node). |
| **Analyze** | An ensemble of **Isolation Forest** and **One-Class SVM** (scikit-learn) scores each event; a sequence detector catches multi-step patterns (`backend/app/ml`). |
| **Reason** | The reasoning engine combines the score with IP history, time of day and **kill-chain stage** (reconnaissance, exploitation, persistence). A Groq-hosted LLaMA model writes the explanation, with a rule-based fallback when no key is configured. |
| **Decide** | Five actions are scored by severity, reversibility and escalation cost: monitor, alert, rate-limit, block IP and port close. Low confidence penalises severe actions and favours reversible ones, and the engine will not jump straight to a block without prior escalation unless the risk is critical. |
| **Act** | The execution gate applies or downgrades the action (see below). |
| **Validate** | After acting, TARS checks whether the attack actually stopped before closing the incident. Actions roll back automatically after a set time. |
| **Learn** | False-positive feedback adjusts thresholds with an exponential moving average. After 500 pieces of analyst feedback the models retrain and are swapped in atomically. |

## Safety model

An autonomous system that can block traffic needs firm limits. Every proposed action passes through the execution gate in `backend/app/safety/execution_gate.py`, which applies these rules in order:

```mermaid
flowchart TD
    P["Proposed action"] --> T{"Source IP on<br/>the trusted list?"}
    T -- yes --> N1["Do nothing"]
    T -- no --> S{"Shadow mode on?"}
    S -- yes --> N2["Record what TARS<br/>would have done"]
    S -- no --> H{"Approval mode on and<br/>action is block or rate-limit?"}
    H -- yes --> Q["Queue for a human<br/>(expires after 24 h)"]
    H -- no --> C{"Confidence"}
    C -- "0.8 or higher" --> E["Execute autonomously"]
    C -- "0.5 to 0.8" --> AL["Downgrade to alert"]
    C -- "below 0.5" --> M["Downgrade to monitor"]
```

Shadow mode makes it possible to run TARS against production traffic for days and review its would-be decisions before giving it any authority.

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/landing.png" alt="TARS landing page"><br><sub><b>Landing</b></sub></td>
<td width="50%"><img src="docs/wargames-live.png" alt="War Games during a simulated brute-force attack"><br><sub><b>War Games</b>: events scored and blocked in real time</sub></td>
</tr>
<tr>
<td><img src="docs/mission.png" alt="Mission Control overview"><br><sub><b>Mission Control</b>: threat feed, agent actions, safety controls</sub></td>
<td><img src="docs/killchain.png" alt="Kill chain tracker"><br><sub><b>Kill Chain Tracker</b>: the stage each attacker has reached</sub></td>
</tr>
</table>

<sub>Mission Control screenshots are from the hosted demo with no backend attached, which is why counters read zero.</sub>

## Mission Control

| Page | Purpose |
|---|---|
| Overview | Live threat feed, autonomous actions, agent status |
| Live Threat Feed | Every scored event with its risk level |
| Kill Chain Tracker | Active attackers and the stage each one has reached |
| IP Intelligence | History and reputation per source IP |
| Approval Queue | Actions waiting for a human decision |
| Action Logs and Replay | What TARS did, and why |
| Metrics and Proof | Attack-reduction and efficacy metrics |
| Safety Controls | Shadow mode, approval mode, confidence thresholds |
| SDK Integration | How to connect an Express application |

## Technology

| Layer | Choice |
|---|---|
| API | FastAPI, SQLAlchemy, Alembic migrations |
| Background work | Celery worker and beat, Redis as broker and event bus |
| Detection | scikit-learn: Isolation Forest, One-Class SVM; custom sequence detector |
| Explanations | Groq-hosted LLaMA with a deterministic fallback |
| Storage | PostgreSQL (SQLite for development) |
| Frontend | Next.js 14, live updates over SSE and WebSocket |
| Integration | `tars-sdk-node` Express middleware |
| Training data | CICIDS2017 and UNSW-NB15 |

## Getting started

### Docker (recommended)

```bash
git clone https://github.com/KaavyaGala546/TARS---Threat-Analysis-Response-System.git
cd TARS---Threat-Analysis-Response-System
cp .env.example .env              # add GROQ_API_KEY for LLM explanations (optional)
docker-compose up -d --build
docker-compose exec backend alembic upgrade head
open http://localhost:3000/mission-control
```

### Without Docker

Requires Python 3.12, Node 18 or later, PostgreSQL (or SQLite for development) and Redis. Create `backend/venv`, install `backend/requirements.txt`, install the frontend, then:

```bash
./launch_tars.sh     # API :8000, Celery worker + beat, frontend :3000
./stop_tars.sh
```

### Training the models

The CICIDS2017 and UNSW-NB15 datasets are not included because of their size. See [`data/README.md`](data/README.md) for download instructions, then:

```bash
python scripts/dataset_loader.py --dataset cicids --mode train --sample 50000
python scripts/war_games_report.py --duration 3600     # 60-minute stress-test report
```

Without trained models, detection falls back to a synthetic scorer.

### Tests

```bash
cd backend && pytest
```

The suite has 20 tests covering kill-chain classification, metrics and the safety layer.

## Protecting an Express app

The SDK lives in [`tars-sdk-node`](tars-sdk-node) and is not yet published to npm:

```bash
npm install ./tars-sdk-node
```

```js
const { TarsMiddleware } = require("tars-sdk-node");
const tars = new TarsMiddleware({ serverUrl: "http://localhost:8000", mode: "monitoring" });
app.use(tars.analyzeTraffic());
```

## Project structure

```
backend/
  app/api/            REST and WebSocket endpoints (threats, kill chain, safety, metrics, SDK)
  app/ml/             detection ensemble, sequence detector, adaptive thresholds
  app/intelligence/   reasoning engine, LLM and fallback explainers
  app/safety/         execution gate, approvals, false-positive mitigation, rollback
  app/kill_chain/     attacker stage tracking
  app/tasks/          Celery tasks: detection, response, agent loop
  tests/              pytest suite
frontend/             Next.js 14 Mission Control and War Games
tars-sdk-node/        Express middleware
scripts/              dataset loader, traffic simulator, war-games report
```

## License

MIT. See [LICENSE](LICENSE).

---

<div align="center">
<sub>Designed and built by <a href="https://github.com/KaavyaGala546">Kaavya Gala</a></sub>
</div>
