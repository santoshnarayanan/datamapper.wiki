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

