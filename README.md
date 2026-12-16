<div align="center">

# TARS

**Threat Analysis & Response System**
An AI agent that detects anomalous network traffic, decides how to respond, explains its reasoning in plain English, and checks whether the response worked.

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

> **About the hosted demo.** The Vercel deployment runs the frontend only. *War Games* runs its traffic simulation in the browser, so it works without a backend. *Mission Control* needs the FastAPI backend, Redis and Celery, so run the stack locally (below) to see live detections there.

---

## How it works

TARS runs a seven-step loop on every batch of traffic: **Observe → Analyze → Reason → Decide → Act → Learn → Validate**.

| Step | Implementation |
|---|---|
| **Observe** | Logs arrive over the REST API or the Express middleware in [`tars-sdk-node`](tars-sdk-node). |
| **Analyze** | An ensemble of **Isolation Forest** and **One-Class SVM** (scikit-learn) scores each event, plus a sequence detector for multi-step patterns (`backend/app/ml`). |
| **Reason** | A reasoning engine weighs the score with IP history and **kill-chain stage** (Recon → Exploit → Persistence). A Groq-hosted LLaMA model writes a plain-English explanation, with a rule-based fallback when no key is set. |
| **Decide** | A decision engine maps confidence to an action: block, rate-limit, queue for human approval, or log only. |
| **Act** | An execution gate applies the action. **Shadow mode** records what TARS *would* do without doing it, and trusted IPs and CIDRs are never blocked. |
| **Learn** | False-positive feedback adjusts thresholds with an EMA. Once enough feedback builds up, models retrain and are swapped in atomically. |
| **Validate** | After acting, TARS checks whether the attack actually stopped before closing the incident. Actions auto-roll back after a set time. |

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/landing.png" alt="TARS landing page"><br><sub><b>Landing</b></sub></td>
<td width="50%"><img src="docs/wargames-live.png" alt="War Games during a simulated brute-force attack"><br><sub><b>War Games</b>: events scored and blocked in real time</sub></td>
</tr>
<tr>
<td><img src="docs/mission.png" alt="Mission Control overview"><br><sub><b>Mission Control</b>: threat feed, agent actions, safety controls</sub></td>
<td><img src="docs/killchain.png" alt="Kill chain tracker"><br><sub><b>Kill Chain Tracker</b>: which stage each attacker has reached</sub></td>
</tr>
</table>

<sub>Mission Control screenshots are from the hosted demo with no backend attached, which is why counters read zero.</sub>

## Architecture

```
 Traffic ──► tars-sdk-node (Express middleware) ──► FastAPI gateway ──► PostgreSQL
                                                         │
                                          Redis ◄────────┤ event bus (pub/sub, SSE)
                                            │            │
                              Celery worker + beat:  detection → reasoning → decision
                                            │                         │
                         ML ensemble (IF + OC-SVM)        Execution gate: shadow mode,
                         sequence detector                approvals, rollback, trusted IPs
                                            │                         │
                                  Groq LLM explainer ◄────────────────┘
                                            │
                              Next.js Mission Control (live via SSE / WebSocket)
```

## Mission Control

| Page | What it shows |
|---|---|
| Overview | Live threat feed, autonomous actions, agent status |
| Live Threat Feed | Every scored event with risk level |
| Kill Chain Tracker | Active attackers and the stage each one has reached |
| IP Intelligence | History and reputation per source IP |
| Approval Queue | Medium-confidence actions waiting for a human |
| Action Logs / Replay | What TARS did, and why |
| Metrics & Proof | Attack-reduction and efficacy metrics |
| Safety Controls | Shadow mode, approval mode, confidence thresholds |
| SDK Integration | How to connect an Express app |

## Run it locally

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

Needs Python 3.12, Node 18+, PostgreSQL (or SQLite for development) and Redis. Create `backend/venv`, install `backend/requirements.txt`, install the frontend, then:

```bash
./launch_tars.sh     # API :8000, Celery worker + beat, frontend :3000
./stop_tars.sh
```

### Train the models

The CICIDS2017 and UNSW-NB15 datasets are not included because of their size. See [`data/README.md`](data/README.md) for downloads, then:

```bash
python scripts/dataset_loader.py --dataset cicids --mode train --sample 50000
python scripts/war_games_report.py --duration 3600     # 60-minute stress test report
```

Without trained models, detection uses a synthetic fallback scorer.

### Tests

```bash
cd backend && pytest     # kill chain, metrics and safety layer
```

## Protect an Express app

The SDK lives in [`tars-sdk-node`](tars-sdk-node) (not published to npm yet):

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
  app/api/          REST + WebSocket endpoints (threats, kill chain, safety, metrics, SDK)
  app/ml/           Isolation Forest + One-Class SVM ensemble, sequence detector, adaptive thresholds
  app/intelligence/ reasoning engine, LLM + fallback explainers
  app/safety/       execution gate, approvals, false-positive mitigation, rollback
  app/kill_chain/   attacker stage tracking
  app/tasks/        Celery tasks: detection, response, agent loop
  tests/            pytest suite
frontend/           Next.js 14 Mission Control and War Games
tars-sdk-node/      Express middleware
scripts/            dataset loader, traffic simulator, war-games report
```

## License

MIT, see [LICENSE](LICENSE).

---

<div align="center">
Built by <a href="https://github.com/KaavyaGala546">Kaavya Gala</a>
</div>
