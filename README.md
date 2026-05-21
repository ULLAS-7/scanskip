# ScanSkip

AI-powered legal contract analysis engine.

## Repository Structure

```
scanskip/
├── backend/                    ← FastAPI server + all subsystems
│   ├── server.py               ← Main FastAPI app (PDF upload, Claude API)
│   ├── schemas.py              ← Pydantic data models
│   ├── ai_orchestration/       ← 5-agent AI pipeline
│   │   ├── pipeline.py         ← Orchestration entry point
│   │   ├── agents/
│   │   │   ├── extractor.py    ← Agent 1: Clause segmentation (pure regex)
│   │   │   ├── risk_scorer.py  ← Agent 2: Risk scoring + attacker/defender
│   │   │   ├── contradiction.py← Agent 3: Z3 + Claude contradiction detection
│   │   │   ├── compliance.py   ← Agent 4: GDPR/Indian law compliance
│   │   │   └── rewriter.py     ← Agent 5: Clause rewriting
│   │   └── tools/
│   │       ├── legal_patterns.py   ← 40+ regex risk patterns
│   │       ├── attacker_defender.py← Power imbalance detection
│   │       ├── z3_checker.py       ← Z3 SMT formal proof
│   │       └── rag_verifier.py     ← In-memory RAG (cosine similarity)
│   ├── logic/                  ← Formal logic validation
│   └── memory/                 ← RAG + citation graph
├── frontend/                   ← Frontend (to be integrated)
│   └── README.md
├── .env.example
├── requirements.txt
└── README.md
```

## Branches

| Branch | Contents |
|--------|----------|
| `main` | Full project (backend + AI orchestration + frontend scaffold) |
| `backend` | FastAPI server, schemas, logic, memory subsystems |
| `ai-orchestration` | 5-agent pipeline, tools, agents |

## Quick Start

```bash
# 1. Copy and configure env
cp .env.example .env
# Edit .env — set ANTHROPIC_API_KEY

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start backend
python backend/server.py
# → http://localhost:8000
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| POST | `/analyse` | Upload PDF or paste text |
| POST | `/analyse/json` | JSON body `{"text": "..."}` |
| GET | `/clauses` | Inspect last analysed clauses |

## No API Key Mode

All agents work without an Anthropic API key using deterministic regex + Z3 analysis.
