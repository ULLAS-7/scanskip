# Branch: backend

This branch contains the **FastAPI backend server** and supporting subsystems.

## Contents

```
backend/
├── server.py        ← FastAPI app — PDF upload, Claude API, JSON response
├── schemas.py       ← Pydantic models (Clause, AnalysisResult, etc.)
├── logic/           ← Formal logic validation (Z3-based clause validator)
│   ├── patterns.py
│   └── validator.py
└── memory/          ← RAG store + citation graph
    ├── bridge.py
    ├── citation_graph.py
    └── rag.py
```

## What's NOT here

The `ai_orchestration/` pipeline lives in the `ai-orchestration` branch.
The `backend/server.py` imports from it — both branches are needed for full operation.

## Running the backend

```bash
pip install -r requirements.txt
cp .env.example .env
# Set ANTHROPIC_API_KEY in .env
python backend/server.py
```

## API

- `GET  /health`
- `POST /analyse`       — multipart: `file` (PDF) or `text` (string)
- `POST /analyse/json`  — JSON body: `{"text": "..."}`
- `GET  /clauses`       — last analysed contract clauses
