# JobIntel

Job posting & resume intelligence platform — classical ML classification
+ RAG/agent layer + FastAPI service, built over a 14-day sprint.

## Structure

- `data/` — raw and processed datasets (CSVs gitignored, see `.gitignore`)
- `notebooks/` — exploratory work only; logic graduates into `src/jobintel/`
- `src/jobintel/` — application code
  - `data/` — loading, joins, preprocessing
  - `models/` — classical ML training, evaluation, tuning
  - `rag/` — embeddings, vector store, retrieval+generation, resume matching
  - `agent/` — intent router
  - `api/` — FastAPI app, routes, schemas
- `tests/` — pytest suite, mirrors `src/jobintel/` structure
- `scripts/` — utility scripts (data download, etc.)
- `docs/` — architecture notes, metrics reports
- `.github/workflows/` — CI

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # or: pip install -e .
cp .env.example .env               # fill in API keys
bash scripts/download_data.sh
```

## Run

```bash
uvicorn src.jobintel.api.main:app --reload
```

See `docs/architecture.md` for the system design write-up.
