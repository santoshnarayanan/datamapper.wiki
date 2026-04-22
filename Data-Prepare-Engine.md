# ⚙️ Data Prepare Engine – Deep Dive

---

## 🧭 Overview

The **Data Prepare Engine** is the core transformation component of the DataMapper Engine.

It enables users to:
- Clean and reshape Excel data
- Apply step-by-step transformations
- Maintain a fully **deterministic and replayable pipeline**

---

## 🎯 Design Principles

The engine is built on the following principles:

### 1. Determinism
Same input + same steps = same output

---

### 2. Replayability
All transformations can be re-executed from scratch at any time

---

### 3. Stateless Operations
Each transformation does not depend on hidden state

---

### 4. Ordered Execution
Steps are executed strictly in sequence

---

## 🧱 Core Components

`User Actions
↓
Transformation Steps (JSON)
↓
Data Prepare Engine
↓
Replay Engine
↓
Final Dataset`


---

## 🔄 Transformation Model

### Key Concept

The system does **not mutate data directly**.

Instead, it stores:

- Original dataset
- Sequence of transformation steps

---

### Execution Model

Final Output = Apply(Step1 → Step2 → Step3 → ... → StepN)


---

## 📦 Supported Operations

Currently implemented operations:

---

### 1. delete_column

Removes a column from the dataset.

**Example:**
- Input columns: `A, B, C`
- Operation: delete_column(C)
- Output: `A, B`

---

### 2. remove_rows

Removes selected rows based on index or condition.

**Example:**
- Remove rows: `[2, 5, 7]`

---

### 3. make_header

Promotes the first row as column headers.

**Example:**

`Before:
Row1: Name | Age
Row2: John | 30

After:
Columns: Name, Age
Data: John, 30`


---

## 🧾 Step Storage Model

Steps are stored in PostgreSQL as JSON.

### Example Structure

```json
[
  {
    "step": "delete_column",
    "column": "C"
  },
  {
    "step": "make_header"
  },
  {
    "step": "remove_rows",
    "rows": [2, 5]
  }
]

Key Characteristics
Ordered list (sequence matters)
Stored per workflow_id
Stored only after successful execution
📸 Snapshot Strategy (Optional)

Snapshots store intermediate states of data.

Why Snapshots?
Faster replay (optional optimization)
Debugging visibility
Undo support (optional path)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Approach | Pros | Cons
-- | -- | --
Steps Only | Lightweight | Slower replay
Steps + Snapshots | Faster replay | More storage

</body></html><!--EndFragment-->
</body>
</html>

🔁 Replay Engine Integration

Replay is tightly coupled with Data Prepare Engine.

**Replay Process**
Load original dataset
Fetch steps from database
Apply steps sequentially
Return final dataset

**Key Guarantee**

Replay ALWAYS produces the same output
``` id="dp-replay-guarantee"

---

## ↩️ Undo Mechanism

Undo is implemented via replay.

---

### How It Works

- Remove last step from step list
- Replay remaining steps

---

### Why This Approach?

- No need for reverse logic
- Always correct
- Simplifies implementation

---

## 🚨 Failure Handling

---

### Rules

- If a step fails:
  - Execution stops immediately
  - Step is NOT saved
  - Previous state remains intact

---

### Example

Step1 → Success
Step2 → Success
Step3 → Fails ❌

Result:

Only Step1 and Step2 are stored
Step3 is discarded


---

## 🔐 Data Integrity Guarantees

The engine enforces strict integrity rules:

- No partial step persistence
- No corrupted intermediate states
- Replay is the only source of truth

---

## ⚙️ Deterministic Function Design

Each transformation function must follow:

---

### Rules

1. Input → Output only (no side effects)
2. No randomness
3. No external dependency
4. Same input always produces same output

---

### Example (Pseudo-code)

```python
def delete_column(data, column_name):
    return [remove_column(row, column_name) for row in data]





