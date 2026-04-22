📘 DataMapper Engine – GitHub Wiki
🧭 Overview

DataMapper Engine is an Excel-based data transformation and mapping platform designed to:

Transform raw spreadsheet data
Maintain deterministic replayable pipelines
Enable AI-assisted column mapping
Provide auditability and reliability for enterprise workflows

It is inspired by tools like Power Query but built with:

backend determinism
workflow orchestration
AI augmentation
🎯 Core Goals
Deterministic data transformation (no hidden mutations)
Replayable workflows (critical for audit/debug)
Fail-safe execution (no partial corruption)
AI-assisted mapping with confidence scoring (future)
Scalable architecture using Temporal + PostgreSQL
🏗️ High-Level Architecture
Frontend (React - upcoming)
        ↓
FastAPI Backend
        ↓
Temporal Workflows (Execution Engine)
        ↓
PostgreSQL (Source of Truth - JSONB)
        ↓
Pinecone (AI Mapping - upcoming)
🧱 Tech Stack
Backend
FastAPI
PostgreSQL (JSONB-heavy design)
Temporal (workflow orchestration)
AI Layer (Planned)
Pinecone (vector DB)
LangChain (mapping intelligence)
Frontend (Planned)
React + Material UI
🔁 Core Concept: Workflow

Everything revolves around workflow_id

A workflow represents:

One Excel upload
All transformations applied
Mapping configuration
Execution history
🗄️ Database Design

Defined in schema:

Key Tables
1. workflow
Root entity
Tracks user session
2. worksheet
Stores Excel data as JSONB
Linked to workflow
3. dataprepare
Stores:
transformation steps
snapshots (optional)
Enables replay
4. mappinginfo
Stores final mappings
5. ebatemplate
Target schema definition
🔄 System Flow

Based on user story:

Step 1: Upload
User uploads Excel
Parsed and stored as JSONB
workflow_id generated
Step 2: Data Preparation

User performs transformations:

delete_column
remove_rows
make_header

System:

stores steps
optionally stores snapshots
ensures sequence ordering
Step 3: Replay Engine
Steps replayed via Temporal
Ensures deterministic output
Step 4: Mapping
Source → Target (EBA template)
Stored in mappinginfo
Step 5 (Future): AI Suggestions
Pinecone provides:
mapping suggestions
confidence scores
⚙️ Deterministic Engine (Core Innovation)
Key Principle:

Output = Function(Input + Steps)

NOT:

Output = Mutated State

Implementation:
Steps stored in sequence
Replay always recomputes state
No direct mutation stored
🔁 Replay Mechanism

Implemented in Phase 4:

Steps executed in order
Each step is pure + deterministic
Failures stop execution
Benefits:
Debugging becomes trivial
Undo = replay without last step
Re-run on new dataset possible
↩️ Undo Strategy

Instead of "reverse operations":

System replays steps excluding last step

Advantages:

No need to write inverse logic
Guaranteed correctness
🚨 Error Handling (Phase 6.1)

Error classification implemented:

TRANSIENT → retry
DATA_ERROR → stop
PERMANENT → stop
SYSTEM_ERROR → retry
Temporal Integration:
Retry policies applied automatically
Non-retryable errors halt workflow
🧪 Testing
Pytest implemented
All transformation logic covered
Ensures:
deterministic outputs
stable replay behavior
📊 Data Prepare Engine

Operations implemented:

delete_column
remove_rows
make_header

Each operation:

stateless
deterministic
replayable
🔐 Data Integrity Rules

Phase 5 introduced critical guarantees:

Steps saved ONLY after success
Failed steps NOT persisted
No partial state corruption
Replay is always source of truth
🤖 AI Mapping (Upcoming)

Planned architecture:

EBA template embeddings stored in Pinecone
Input columns → vectorized
Matching based on similarity

Outputs:

suggested mappings
confidence scores

Challenge identified:

trust + explainability of AI decisions
📈 Project Phases

Defined in plan:

✅ Completed
Phase 1
Backend setup
DB schema
Phase 2
Excel upload
JSONB storage
Phase 3
Temporal integration
Phase 4
DataPrepare engine
Replay system
Phase 5
Safe persistence
Undo via replay
Phase 6.1
Error classification
Retry policies
Pytest coverage
🔜 Upcoming
Phase 6.2
Observability
Metrics
Logging improvements
Phase 7
Frontend UI
Full user flow
🧠 Key Design Decisions
Why JSONB?
Flexible schema
Handles dynamic Excel structures
Why Temporal?
Guarantees execution reliability
Built-in retries + orchestration
Why Replay Instead of State Mutation?
Determinism
Debuggability
Auditability
🚀 What Makes This System Strong
Deterministic by design
Replay-first architecture
Clear separation of:
data
steps
execution
Future-ready for AI integration