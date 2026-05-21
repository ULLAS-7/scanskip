# ScanSkip Frontend

> **Status: Placeholder** — Frontend to be integrated.

This folder will contain the frontend application for ScanSkip.

## Integration Points

The frontend connects to the backend via these endpoints:

### Base URL
```
http://localhost:8000
```

### Endpoints

#### `GET /health`
Returns backend status and model info.

```json
{
  "status": "ok",
  "model": "claude-sonnet-4-20250514",
  "api_key_set": true,
  "pipeline": "ai_orchestration"
}
```

#### `POST /analyse`
Upload a PDF or paste contract text.

- **Form field `file`**: PDF file upload
- **Form field `text`**: Raw contract text string

#### `POST /analyse/json`
JSON body alternative.

```json
{ "text": "...contract text..." }
```

#### `GET /clauses`
Returns extracted and scored clauses from the last analysed contract.

### Response Shape

```json
{
  "score": 72,
  "verdict": "High Risk",
  "summary": "...",
  "red_flags": [...],
  "loophole_logs": [...],
  "logic_conflicts": [...],
  "auto_fixes": [...],
  "clauses": [...],
  "violations": [...],
  "jurisdiction": "India",
  "contract_completeness": 80,
  "party_bias": 65,
  "party_bias_label": "Favors Vendor"
}
```

## Getting Started (once frontend is added)

```bash
# Install frontend dependencies
npm install   # or pip install, depending on framework

# Start frontend
npm run dev   # or streamlit run app.py

# Make sure backend is running first:
# python backend/server.py
```
