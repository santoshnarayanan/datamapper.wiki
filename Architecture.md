# 🏗️ Architecture Deep Dive – DataMapper Engine

---

## 🧭 Overview

This document provides a detailed breakdown of the **system architecture**, internal components, and data flow of the DataMapper Engine.

The architecture is designed around three key principles:

- **Determinism** → Same input + steps = same output
- **Replayability** → Full workflow reconstruction at any point
- **Reliability** → No partial or inconsistent state

---

## 🧱 Architectural Layers

The system is divided into the following layers:

Frontend (React - upcoming)
↓
API Layer (FastAPI)
↓
Workflow Orchestration (Temporal)
↓
Execution Layer (Data Prepare Engine)
↓
Persistence Layer (PostgreSQL)
↓
AI Layer (Pinecone - upcoming)


---

## 🔌 1. API Layer (FastAPI)

### Responsibilities

- Handle client requests
- Validate input data
- Trigger workflows in Temporal
- Return processed results

### Key APIs

- `/upload` → Upload Excel and create workflow
- `/transform` → Apply transformation steps
- `/replay` → Trigger deterministic replay
- `/mapping` → Save and fetch mappings

### Design Notes

- Stateless API layer
- No business logic persistence here
- Acts as an orchestration entry point

---

## 🔄 2. Workflow Orchestration (Temporal)

Temporal is the **core execution engine** of the system.

### Responsibilities

- Execute transformation workflows
- Handle retries and failures
- Maintain execution history
- Ensure deterministic execution

---

### Workflow Example

DataPreparationWorkflow
├── Load Data
├── Apply Step 1
├── Apply Step 2
├── Apply Step N
└── Save Result



---

### Why Temporal?

- Built-in retry mechanisms
- Strong guarantees for execution
- Handles long-running workflows
- Ensures consistency across failures

---

## ⚙️ 3. Execution Layer (Data Prepare Engine)

This is the **core transformation engine**.

### Responsibilities

- Execute transformation steps
- Maintain step sequence
- Ensure deterministic logic

---

### Supported Operations

- `delete_column`
- `remove_rows`
- `make_header`

---

### Design Rules

- Each operation must be:
  - Stateless
  - Pure function
  - Deterministic

---

### Execution Model

Final Output = Apply(Step1 → Step2 → Step3 → ... → StepN)


---

## 🔁 4. Replay Engine

Replay is a **first-class architectural component**.

### How It Works

1. Load original dataset
2. Fetch stored steps
3. Execute steps sequentially
4. Generate final state

---

### Key Principle

State is never stored as truth.
Steps are the source of truth.


---

### Benefits

- Debugging becomes trivial
- Undo is simplified
- Full auditability

---

## 🗄️ 5. Persistence Layer (PostgreSQL)

PostgreSQL is the **single source of truth**.

---

### Data Storage Strategy

- JSONB used for:
  - worksheet data
  - transformation steps
  - snapshots (optional)
  - mappings

---

### Core Entities

- **workflow** → root container
- **worksheet** → raw data
- **dataprepare** → steps + snapshots
- **mappinginfo** → mapping definitions
- **ebatemplate** → target schema

---

### Design Decisions

- Strong relational linkage via `workflow_id`
- Indexed for performance
- Flexible schema using JSONB

---

## 🔐 6. Data Integrity Layer

Ensures system correctness.

### Rules

- Steps saved **only after success**
- Failed steps **never persisted**
- No partial writes allowed
- Replay guarantees consistency

---

### Outcome

- System is resilient to crashes
- No corrupted workflows
- Reliable state reconstruction

---

## 🚨 7. Error Handling Layer

Introduced in Phase 6.1

---

### Error Types

- **TRANSIENT**
  - Temporary issues
  - Retried automatically

- **DATA_ERROR**
  - Invalid user data
  - Execution stops

- **PERMANENT**
  - Logic/system limitation
  - Execution stops

- **SYSTEM_ERROR**
  - Infrastructure issues
  - Retried

---

### Integration with Temporal

- Retry policies configured per error type
- Automatic retry for transient/system failures
- Immediate stop for non-retryable errors

---

## 🤖 8. AI Layer (Upcoming)

This layer enhances mapping intelligence.

---

### Components

- Pinecone (vector database)
- Embeddings for EBA template
- Similarity search engine

---

### Flow

Input Column → Embedding → Vector Search → Suggested Mapping


---

### Output

- Suggested target fields
- Confidence scores

---

### Key Challenge

- Trust and explainability of AI suggestions

---

## 🔄 End-to-End Flow

User Uploads Excel
↓
FastAPI receives request
↓
Workflow created (workflow_id)
↓
Data stored in PostgreSQL
↓
User applies transformations
↓
Steps saved
↓
Temporal executes workflow
↓
Replay engine computes final data
↓
Mapping applied
↓
(Upcoming) AI suggestions enhance mapping


---

## 🧠 Architectural Strengths

### 1. Deterministic by Design
- No hidden mutations
- Fully reproducible outputs

---

### 2. Replay-First System
- Steps define system state
- Easy undo and debugging

---

### 3. Clear Separation of Concerns

| Layer | Responsibility |
|------|--------------|
| API | Request handling |
| Temporal | Execution |
| Engine | Transformation logic |
| DB | Persistence |
| AI | Intelligence |

---

### 4. Failure-Safe Execution
- No partial writes
- Retry-aware workflows

---

### 5. Future-Ready
- AI integration planned
- Scalable architecture

---

## 📌 Summary

The DataMapper architecture is built to ensure:

- Reliability
- Traceability
- Determinism
- Extensibility

It combines:
- Workflow orchestration (Temporal)
- Flexible storage (PostgreSQL JSONB)
- Deterministic execution model
- AI-ready extension layer

---

## ➡️ Next Page

👉 Proceed to: **Data Prepare Engine Deep Dive**





