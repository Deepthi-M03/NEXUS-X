# NEXUS-X

### Explainable Temporal Criminal Network Intelligence & Hypothesis Engine

**Smart India Hackathon 2026 — SIH26189 · AI-Powered Criminal Network Analysis System**

Ministry of Home Affairs · National Crime Records Bureau (NCRB), Women Safety Division

**Category:** Software · **Theme:** Blockchain & Cybersecurity

---

## 🌐 Live Deployment

**[🚀 Launch NEXUS-X — Live Application](https://nexus-x-jo24.onrender.com/)**

Explore the deployed NEXUS-X Criminal Network Intelligence & Hypothesis Engine.

### Demo Credentials

| Field | Credentials |
|---|---|
| Email | `investigator@nexusx.demo` |
| Password | `demo123` |

> **Note:** NEXUS-X is a research prototype using entirely synthetic, fictional investigation data. It is not a production law-enforcement system.

---

> *"Don't just show investigators what is known. Show what relationships may be missing, why the system suspects them, what evidence supports or contradicts them, how the network evolved, and what additional evidence would best test the hypothesis."*

---

## Problem

Investigators working complex, multi-entity cases (financial fraud rings, trafficking networks, coordinated harassment/stalking cases) must manually cross-reference FIRs, call records, financial transactions, and surveillance reports to find relationships that were never explicitly documented anywhere.

This is slow, error-prone, and entirely dependent on individual investigator intuition.

## Proposed Solution

NEXUS-X ingests fragmented case records into a single explainable temporal knowledge graph, then layers six analytical engines on top of it:

- Hidden-link hypothesis generation
- Entity resolution
- Contradiction detection
- Network role discovery
- Counterfactual simulation
- Anomaly detection

Every AI output is labeled, scored, explained, and requires human review before it can be treated as fact.

See `docs/INNOVATION.md` for a full breakdown of what makes this different from a conventional link-analysis dashboard.

---

## What's Actually Running

This prototype intentionally deviates from the originally-scoped Next.js/TypeScript/shadcn frontend.

It ships as a dependency-free vanilla JS single-page application (Cytoscape.js + Chart.js via CDN) talking to a Python FastAPI backend.

This was a deliberate reliability tradeoff for hackathon demo conditions:

- Zero `npm install` / build-step failure surface.
- Works on any machine with Python 3 installed.
- Boots in seconds.

See **Limitations** below for the full list of scope decisions.

Everything else in this document describes what is genuinely implemented and tested, not aspirational.

---

## Architecture

```text
nexus-x/
├── backend/
│   ├── main.py            # FastAPI app — all REST endpoints
│   ├── graph_engine.py    # NetworkX-based analytics (the "AI" layer)
│   ├── copilot.py         # Deterministic NL query parser
│   ├── reports.py         # HTML report generator
│   ├── data_gen.py        # Synthetic dataset generator
│   ├── requirements.txt
│   ├── Dockerfile
│   └── tests/
│       └── test_graph_engine.py
├── data/
│   └── dataset.json       # Generated synthetic dataset (git-ignored recommended)
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/                # api.js, graph.js, hypotheses.js, copilot.js, ...
├── docs/
│   ├── architecture.md    # Mermaid diagrams
│   ├── SIH_DEMO.md        # 3-minute demo script
│   ├── INNOVATION.md
│   └── JUDGES_QA.md
├── scripts/run.sh
├── docker-compose.yml
├── .env.example
└── README.md
```

See `docs/architecture.md` for Mermaid diagrams of the system, ingestion pipeline, AI pipeline, knowledge graph pipeline, hypothesis engine scoring, and evidence provenance chain.

---

## Features

The following features are implemented and functional:

- **Multi-source ingestion:** Sample documents + file upload with deterministic entity extraction and investigator accept/reject/confirm flow.
- **Entity resolution:** Fuzzy name + phone/address overlap with merge decisions.
- **Interactive knowledge graph:** Cytoscape.js visualization with 7 node types, 11 relationship types, confidence filtering, search, and path finder.
- **Hidden-link hypothesis engine:** 6-feature transparent weighted scoring (common neighbors, temporal overlap, shared locations, communication correlation, financial correlation, source reliability), with visible score breakdown.
- **Contradiction detection:** Identification of conflicting location/time records.
- **Network role discovery:** Degree/betweenness centrality, PageRank, greedy modularity communities, with plain-English explanations.
- **Counterfactual network simulator:** Non-destructive node removal, before/after component count, density, fragmentation percentage, and new bridge candidate.
- **Temporal network reconstruction:** Draggable/playable month slider with automatic structural-event detection.
- **Anomaly detection:** Statistical outlier transactions and communication spikes.
- **Investigation Copilot:** Deterministic natural-language query parser answering from the live graph only.
- **Investigation Story Mode:** 10-step guided reconstruction using real computed data.
- **HTML investigation reports:** Report generation with mandatory AI disclaimer.
- **Audit logging:** Immutable-style audit log of every action.
- **Human-in-the-loop review:** Confirm / Reject / Review status on every AI output.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla JS SPA, Cytoscape.js, Chart.js, plain CSS |
| Backend | Python 3.12, FastAPI, Pydantic |
| Graph Analytics | NetworkX |
| Entity Resolution | RapidFuzz + rule-based scoring |
| Data | In-memory DataStore over generated synthetic `dataset.json` |
| Testing | Pytest |

No paid APIs are required anywhere in the core demo.

An optional LLM integration point exists in `copilot.py` / `.env.example` for translating free-text questions into supported intents, but it is never required and never allowed to invent graph facts.

---

## Installation & Running

### Prerequisites

- Python 3.10+
- Optional: Docker, if you prefer `docker-compose up`

### Quick Start (Recommended)

```bash
cd nexus-x
bash scripts/run.sh
```

This installs backend dependencies, regenerates the synthetic dataset, runs the backend test suite, then starts both servers.

### Manual Start

**Terminal 1 — Backend**

```bash
cd nexus-x/backend

pip install -r requirements.txt --break-system-packages
# Omit the flag if using a virtual environment.

python data_gen.py

python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

**Terminal 2 — Frontend**

```bash
cd nexus-x/frontend

python -m http.server 5173
```

Then open the following URLs:

- Frontend: [http://localhost:5173](http://localhost:5173/)
- Backend API: [http://localhost:8000](http://localhost:8000/)
- Interactive API Documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

### Docker

```bash
docker-compose up --build
```

### Environment Variables

See `.env.example`.

Every variable is optional — the full demo runs with none of them set.

---

## Demo Login

```text
Email:    investigator@nexusx.demo
Password: demo123
```

This is clearly labeled in-app as a prototype/demo authentication system, not production-grade security.

---

## Demo Walkthrough

See `docs/SIH_DEMO.md` for the exact 3-minute judge-facing sequence.

**Short version:**

1. Login
2. Overview
3. Intelligence Graph
4. Story Mode
5. Hypotheses (score breakdown)
6. Analytics (contradiction + counterfactual simulation)
7. AI Copilot
8. Reports

---

## API Documentation

Full interactive OpenAPI documentation is auto-generated by FastAPI at:

`http://localhost:8000/docs`

### Key API Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/login` | Demo authentication |
| GET | `/cases`, `/cases/{id}` | Case management |
| GET | `/overview` | Dashboard statistics |
| GET | `/graph/{case_id}` | Full graph (nodes + confirmed edges + hypotheses) |
| GET | `/entities/{id}` | Entity details, neighbors, network role |
| POST | `/analysis/entity-resolution` | Duplicate-identity candidates |
| POST | `/analysis/hidden-links` | Hidden-link hypotheses |
| POST | `/analysis/contradictions` | Contradiction detection |
| GET | `/analysis/network-roles` | Centrality-based role labels |
| GET | `/analysis/communities/{case_id}` | Community detection |
| POST | `/analysis/counterfactual` | Node-removal simulation |
| GET | `/analysis/anomalies` | Anomaly feed |
| GET | `/analysis/path` | Path finder |
| GET | `/timeline/{case_id}` | Timeline snapshot |
| GET | `/timeline/{case_id}/events` | Structural event detection |
| POST | `/hypotheses/{id}/review` | Human-in-the-loop review |
| POST | `/documents/upload`, `/documents/confirm` | Ingestion pipeline |
| GET | `/evidence/{id}` | Evidence provenance lookup |
| POST | `/copilot/query` | Investigation Copilot |
| GET | `/reports/{case_id}` | HTML investigation report |
| GET | `/audit` | Audit log |
| GET | `/story/{case_id}` | Story Mode script |

---

## Testing

Run the backend test suite:

```bash
cd backend

python -m pytest tests/ -v
```

11 tests cover:

- Entity resolution
- Hidden-link scoring bounds and explainability
- Contradiction detection
- Network-role coverage
- Counterfactual non-destructiveness
- Community partitioning
- Path-hop limits
- Anomaly detection
- Timeline monotonicity

All passing at time of writing.

---

## Limitations

- **Frontend stack deviation:** Vanilla JS instead of Next.js/TypeScript/shadcn/Framer Motion, for zero-build-step demo reliability.
- **In-memory data store:** The backend loads `dataset.json` into memory on startup; there is no persistent PostgreSQL/SQLite-backed case database in this prototype. Restarting the backend resets review decisions, merges, and the audit log. The underlying synthetic dataset itself is regenerated deterministically from a fixed seed.
- **No spaCy/sentence-transformers models loaded:** Entity extraction uses a deterministic regex + dictionary-lookup pipeline against the known synthetic entity list, chosen for zero-dependency reliability rather than a general-purpose NLP model. This is documented as a fallback, not passed off as a trained model.
- **No PDF ingestion:** TXT/CSV/JSON sample and upload flows are implemented; PDF parsing was descoped for time.
- **No production authentication:** There is no multi-user/role-based access control beyond the single demo account.
- **Community detection:** Uses NetworkX's greedy modularity algorithm on a person-to-person projection of the graph; it is not tuned against any real-world criminal network topology (impossible to validate without real data, by design).
- **LLM integration point:** Exists but is unused by default — see `copilot.py` and `.env.example`.

---

## Ethical Safeguards

- 100% synthetic, fictional data — no real individuals, phone numbers, or locations.
- No facial recognition, anywhere.
- Never infers race, religion, political ideology, sexual orientation, health status, or other protected characteristics.
- Never labels an entity "criminal" — uses "entity," "person of interest," "analytical hypothesis," and "network role" throughout.
- Every AI-generated relationship is explicitly labeled CONFIRMED / INFERRED / HYPOTHESIS / CONTRADICTED / UNVERIFIED and requires investigator review.
- Counterfactual simulation output is a structural observation only — never an operational recommendation.

---

## Future Scope

- Neo4j + Graph Data Science backend for production scale.
- Live NCRB/CCTNS ingestion integration.
- RBAC and multi-investigator collaboration.
- Hash-chained/blockchain-backed audit log integrity.
- Full Next.js/TypeScript frontend rebuild.
- Dynamic (not month-snapshot) community tracking.

---

## Project Links

- 🌐 **Live Application:** [https://nexus-x-jo24.onrender.com/](https://nexus-x-jo24.onrender.com/)
- 💻 **GitHub Repository:** [NEXUS-X](https://github.com/Deepthi-M03/NEXUS-X)

---

**Built for Smart India Hackathon 2026.**

*Explainable intelligence. Transparent hypotheses. Human-led investigations.*
