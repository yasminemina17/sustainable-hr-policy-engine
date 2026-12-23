# Formalism Comparison Matrix (`literature/comparison_matrix.md`)

**Project:** MDE for Sustainable HRM – Executable Policy Rules (Team 1, Master 2 GLSD)  
**Scope:** Two-Scenario Architecture (`SC-01` Leave Request Approval + `SC-02` Sustainable Shift & Workspace Allocation)  
**Constraint Baseline:** `FAM-01`–`FAM-08`, `C01`–`C08` (Tier 1 `HARD` Filter + Tier 2 `SOFT` Ranker)  
**Updated:** December 23, 2026

---

## 1. Evaluation Criteria & Weights

The seven weighted criteria evaluate each candidate modeling formalism for specifying, validating, and executing HR assignment and leave-approval policies:

1. **Constraint representation (25%):** Expressiveness for temporal, authorization, capacity, and weighted soft-scoring rules (`C01`–`C08`).
2. **Semantic precision (20%):** Unambiguous separation of Tier 1 `HARD` filtering vs. Tier 2 `SOFT` ranking.
3. **Metamodel support (15%):** Ease of defining typed entities (`PolicyModel`, `HardRule`, `SoftPreference`, `Employee`, `Shift`, `Room`, `LeaveRequest`).
4. **Transformation suitability (15%):** Clean AST/object-graph mapping to the Python validator, interpreter, and optional TA research bridge.
5. **Tool feasibility (10%):** Practical setup, debugging, and maintenance within a 6-month Master 2 PFE using Python.
6. **Literature maturity (10%):** Evidence base in MDE, DSL, business rules, and modeling literature.
7. **Ease of maintenance (5%):** Readability, Git diffability, and low effort when HR rules evolve.

---

## 2. Weighted Scoring Table (`1–5` Scale)

| Criterion (Weight) | `TextX DSL` (Primary) | `Xtext` | `UML (Subset/OCL)` | `OMG DMN 1.5` | `BPMN 2.0` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Constraint representation (25%) | 5 | 5 | 4 | 3 | 2 |
| Semantic precision (20%) | 5 | 5 | 3 | 4 | 2 |
| Metamodel support (15%) | 5 | 5 | 5 | 3 | 2 |
| Transformation suitability (15%) | 5 | 4 | 3 | 3 | 2 |
| Tool feasibility (10%) | 5 | 3 | 2 | 3 | 3 |
| Literature maturity (10%) | 4 | 5 | 4 | 4 | 4 |
| Ease of maintenance (5%) | 5 | 3 | 2 | 4 | 2 |
| **Weighted Score (/ 5.00)** | **4.85** | **4.45** | **3.45** | **3.40** | **2.35** |
| **Rank** | **#1 (Selected)** | #2 | #3 | #4 | #5 |

> *Note:* Team evaluation scores align with `docs/formalism_comparison_matrix.xlsx`. Exact OMG DMN 1.5 release metadata and `FEEL` details should be cross-checked against the official OMG specification before final thesis submission.

---

## 3. Decision Summary & Role of Each Formalism

- **Primary Executable Source Formalism:** **`TextX DSL` (4.85 / 5.00)** — Selected for native Python integration, concise human-readable `.hrpol` models, automatic metamodel inference from a `.tx` grammar, and straightforward two-tier (`HARD` / `SOFT`) execution with explainable `DecisionTrace` JSON output.
- **Rejected as Primary (JVM Overhead):** **`Xtext` (4.45 / 5.00)** — Strong IDE tooling, but introduces heavy Eclipse/JVM/EMF dependencies disproportionate to a 6-month Python-based PFE.
- **Complementary Visual Design:** **`UML Multi-View` (3.45 / 5.00)** — Retained strictly for **Chapter 3** architectural documentation (Class Metamodel, 4-Swimlane Activity Diagram, Exception State Machine).
- **Complementary Decision-Table Reference:** **`OMG DMN 1.5` (3.40 / 5.00)** — Provides conceptual inspiration for decision tables and hit policies, but verbose XML serialization and weak native support for continuous two-tier weighted ranking (`C08`) make it unsuitable as the primary engine driver.
- **Rejected as Primary (Process Only):** **`BPMN 2.0` (2.35 / 5.00)** — Suitable for high-level orchestration (`SC-01`), unsuitable for dense arithmetic invariants and multi-criteria ranking.
