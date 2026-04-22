# 📘 DataMapper Engine – Wiki

---

## 🧭 Overview

**DataMapper Engine** is an Excel-based data transformation and mapping platform designed to:

- Transform raw spreadsheet data
- Maintain **deterministic, replayable pipelines**
- Enable **AI-assisted column mapping (upcoming)**
- Provide **auditability and reliability for enterprise workflows**

The system is inspired by tools like Excel Power Query but built with:
- backend determinism
- workflow orchestration
- AI extensibility

---

## 🎯 Core Goals

1. Deterministic data transformation (no hidden mutations)
2. Replayable workflows for audit and debugging
3. Fail-safe execution (no partial corruption)
4. AI-assisted mapping with confidence scoring (planned)
5. Scalable architecture using Temporal + PostgreSQL

---

## 🏗️ High-Level Architecture

Frontend (React - upcoming)
↓
FastAPI Backend
↓
Temporal Workflows (Execution Engine)
↓
PostgreSQL (Source of Truth - JSONB)
↓
Pinecone (AI Mapping - upcoming)


---

## 🧱 Tech Stack

### Backend
- FastAPI
- PostgreSQL (JSONB)
- Temporal (workflow orchestration)

### AI Layer (Planned)
- Pinecone (vector database)
- LangChain (mapping intelligence)

### Frontend (Planned)
- React
- Material UI

---

## 🔁 Core Concept: Workflow

Everything in the system revolves around a **workflow_id**.

A workflow represents:
- One Excel upload session
- All transformation steps applied
- Mapping configuration
- Execution history

---

## 🗄️ Database Design

### Core Tables

- **workflow** → root entity (user session)
- **worksheet** → stores Excel data as JSONB
- **dataprepare** → transformation steps + snapshots
- **mappinginfo** → final mapping configuration
- **ebatemplate** → target schema definition

### Key Characteristics

- JSONB-based flexible schema
- Indexed for performance
- Strong relational integrity via workflow_id

---

## 🔄 System Flow

### 1. Upload
- User uploads Excel file
- Data parsed and stored as JSONB
- workflow_id created

### 2. Data Preparation
User applies transformations:
- delete_column
- remove_rows
- make_header

System:
- stores steps in sequence
- optionally stores snapshots

---

### 3. Replay Engine

- Steps executed via Temporal workflows
- Always recomputed from source + steps
- No direct mutation stored

---

### 4. Data Mapping

- Source columns mapped to EBA template
- Mapping stored in database

---

### 5. AI Mapping (Upcoming)

- Suggest mappings using embeddings
- Confidence scores stored
- Pinecone used for similarity search

---

## ⚙️ Deterministic Engine (Core Design)

### Principle

Output = Function(Input + Steps)

NOT:

Output = Mutated State


### Benefits

- Predictable outputs
- Easy debugging
- Full reproducibility

---

## 🔁 Replay Mechanism

- Steps executed sequentially
- Each step is deterministic
- Failures stop execution immediately

### Advantages

- Full audit trail
- Re-run on new datasets
- Simplified debugging

---

## ↩️ Undo Strategy

Undo is implemented using **replay**, not reverse logic.

- Remove last step
- Replay remaining steps

### Why this works

- No inverse logic needed
- Guarantees correctness
- Keeps system simple

---

## 🚨 Error Handling (Phase 6.1)

### Error Types

- TRANSIENT → retry
- DATA_ERROR → stop
- PERMANENT → stop
- SYSTEM_ERROR → retry

### Behavior

- Retry handled via Temporal
- Non-retryable errors stop execution
- No failed steps persisted

---

## 🧪 Testing

- Pytest implemented
- Covers transformation logic
- Ensures deterministic behavior

---

## 📊 Data Prepare Engine

Supported operations:

- delete_column
- remove_rows
- make_header

Each operation is:
- stateless
- deterministic
- replayable

---

## 🔐 Data Integrity Guarantees

- Steps saved **only after success**
- Failed steps **not persisted**
- No partial state corruption
- Replay is the single source of truth

---

## 🤖 AI Mapping (Future Scope)

Planned features:

- Column similarity detection
- Auto-suggestions for mapping
- Confidence scoring
- Learning from user corrections

---

## 📈 Project Phases

### ✅ Completed

#### Phase 1
- Backend setup
- PostgreSQL schema

#### Phase 2
- Excel upload
- JSONB storage

#### Phase 3
- Temporal integration

#### Phase 4
- DataPrepare engine
- Replay system

#### Phase 5
- Safe persistence
- Undo via replay

#### Phase 6.1
- Error classification
- Retry logic
- Pytest coverage

---

### 🔜 Upcoming

#### Phase 6.2
- Observability (logging, metrics)

#### Phase 7
- Frontend UI
- End-to-end flow

---

## 🧠 Key Design Decisions

### Why JSONB?
- Handles dynamic Excel structures
- Flexible schema evolution

### Why Temporal?
- Reliable workflow execution
- Built-in retries and orchestration

### Why Replay-Based Design?
- Determinism
- Auditability
- Debug simplicity

---

## 🚀 Summary

DataMapper Engine is built as a:

- Deterministic data processing system
- Replay-first architecture
- Workflow-driven transformation engine
- AI-extendable mapping platform

---

## 📌 Next Steps

Planned Wiki Pages:

- Architecture Deep Dive
- Data Prepare Engine
- Replay & Determinism
- Error Handling Strategy
- AI Mapping Design
- Temporal Workflows Explained








