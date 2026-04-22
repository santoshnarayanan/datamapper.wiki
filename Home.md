Welcome to the datamapper wiki!
# DataMapper Engine

An intelligent Excel data transformation and mapping engine with:

- Step-based transformations
- Deterministic replay
- Undo functionality
- Temporal-based workflow orchestration
- AI-assisted data mapping

---

## Key Features

- Upload Excel → store in JSONB
- Apply transformations (delete column, remove rows, etc.)
- Snapshot + replay engine
- Retry + error classification (Phase 6)
- AI-powered mapping suggestions (Pinecone)

---

## Tech Stack

- Backend: FastAPI
- Database: PostgreSQL (JSONB)
- Workflow: Temporal
- AI: LangChain + Pinecone
- Frontend: React (planned)

---

## Current Phase

Phase 6 — Production Hardening  
✔ Retry + Error Classification implemented