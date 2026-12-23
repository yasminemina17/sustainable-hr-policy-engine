# Source Formalism Selection Decision (`source_formalism_decision.md`)

---

## 1. Decision Summary

**Selected Primary Source Formalism:** **`TextX DSL` (Score: 4.85 / 5.00)**  
**Complementary Design Notation (Documentation Only):** **UML Multi-View Strategy** (Class Diagram, 4-Swimlane Activity Diagram, Exception State Machine)  
**Complementary Reference Formalism (Not Primary):** **OMG DMN 1.5** (Decision Requirements Diagrams & Decision Tables)  
**Rejected as Primary Executable Drivers:** **Xtext (4.45 / 5.00)**, **UML/OCL (3.45 / 5.00)**, **BPMN 2.0 (2.35 / 5.00)**

This decision satisfies the Month 1 Gate requirement to recommend one primary source formalism with explicit justification, evidence-based comparison against BPMN, UML, and DMN, and documented limitations before implementing the transformation/execution engine.

---

## 2. Requirements Driving the Formalism Choice

The selected source formalism must natively support:

1. **Two-Scenario Coverage:**
   - **`SC-01` – Leave Request Approval (`FAM-01` to `FAM-04`, `C01`–`C04`):** Workflow sequence, authorization, eligibility decisions, and manager deadline (`Tier 1 HARD` only).
   - **`SC-02` – Sustainable Shift & Workspace Allocation (`FAM-05` to `FAM-08`, `C05`–`C08`):** Minimum daily rest, room capacity, night-shift fitness/duration, and eco-zone consolidation (`Tier 1 HARD` + `Tier 2 SOFT`).
2. **Two-Tier Execution Semantics (`ASM-06`, `REQ-E03`):**
   - **Tier 1 (`HARD` Filter):** Binary `PASS` / `FAIL`. Any failure disqualifies a candidate.
   - **Tier 2 (`SOFT` Ranker):** Weighted scoring (`0.0..1.0`) applied **only** to candidates passing Tier 1. A soft preference must never override a hard constraint.
3. **Static Conflict Validation & Explainability:** Pre-execution contradiction checking (`validate(policy_model) -> ValidationReport`) and human-readable decision traces.
4. **Feasibility within a 6-Month PFE:** Implementable, testable, and maintainable in Python by a two-student team without heavy enterprise middleware.

---

## 3. Weighted 7-Criteria Comparison Summary

| Criterion | Weight | `TextX DSL` (Primary) | `OMG DMN 1.5` | `UML (Subset/OCL)` | `BPMN 2.0` | `Xtext` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Constraint representation | 25% | 5 | 3 | 4 | 2 | 5 |
| Semantic precision | 20% | 5 | 4 | 3 | 2 | 5 |
| Metamodel support | 15% | 5 | 3 | 5 | 2 | 5 |
| Transformation suitability | 15% | 5 | 3 | 3 | 2 | 4 |
| Tool feasibility | 10% | 5 | 3 | 2 | 3 | 3 |
| Literature maturity | 10% | 4 | 4 | 4 | 4 | 5 |
| Ease of maintenance | 5% | 5 | 4 | 2 | 2 | 3 |
| **Weighted Score (/ 5.00)** | **100%** | **4.85** | **3.40** | **3.45** | **2.35** | **4.45** |

*(Detailed matrix and live Excel chart available in `docs/formalism_comparison_matrix.xlsx` and `literature/comparison_matrix.md`.)*

---

## 4. Why `TextX DSL` Is Selected

1. **Direct Two-Tier Semantics:** Easily distinguishes `HARD` rules (`C01`–`C07`) from weighted `SOFT` preferences (`C08`) within one readable, declarative grammar.
2. **Unified Metamodel & Python Runtime:** `TextX` generates the Python metamodel and parser directly from the `.tx` grammar, avoiding separate EMF/Eclipse code-generation steps.
3. **Clean Separation of Policy & Engine:** HR policy rules live in external `.hrpol` models, enabling dynamic policy updates and traceability without modifying the Python interpreter (aligning with the core principle demonstrated by Kotamarthi et al., 2015).
4. **Right-Sized Tooling:** Keeps the stack focused on Python + `TextX` + `pytest`, avoiding premature integration of EMF, Xtext, Drools, and PyEcore simultaneously.

---

## 5. Why Other Candidates Are Not Selected as Primary

- **OMG DMN 1.5 (3.40 / 5.00):** Strong for tabular business decisions, DRDs, hit policies, and `FEEL` expressions (useful as a complementary reference for `C03` leave eligibility). Less natural as a standalone formalism for cross-entity temporal scheduling invariants (`C05`–`C07`) and continuous two-tier eco-zone weighted ranking (`C08`).
- **UML / SysML State Machines & OCL (3.45 / 5.00):** Behavioral diagrams excel at lifecycle states and message ordering—and are well suited to **Team 2's** timed-automata/UPPAAL verification (e.g., Chabbat et al., 2020; Wang et al., 2023; Duangmalai & Dechsupa, 2023). However, UML diagrams alone are ill-suited as primary drivers for stateless multi-criteria weighted scoring.
- **BPMN 2.0 (2.35 / 5.00):** Strong for end-to-end orchestration and handoffs (`SC-01` approval flow), weak for dense arithmetic/capacity invariants and soft preference ranking.
- **Xtext (4.45 / 5.00):** Technically strong and mature, but introduces a heavier JVM/Eclipse workbench footprint and steeper maintenance overhead than `TextX` for a Python-based policy engine prototype.

---

## 6. Role of Complementary UML Views (Chapter 3)

Even though `TextX DSL` is the primary **executable** formalism, UML remains used for **design documentation**:

- **UML Class Diagram:** Domain Metamodel (`PolicyModel`, `HardRule`, `SoftPreference`, `Employee`, `Shift`, `Room`, `LeaveRequest`).
- **UML Activity Diagram (4-Swimlane):** End-to-end execution flow (`HR Policy Author`, `Static Conflict Validator`, `Operations Scheduler`, `Two-Tier Policy Interpreter`).
- **UML State Machine:** Reserved specifically for exception/leave request lifecycles (`Draft` → `Exception_Pending` → `Expired` / `Approved` / `Rejected`).

---

## 7. Known Limitations & Risks of `TextX DSL`

1. **Lighter IDE Ecosystem:** Unlike Xtext/Eclipse, `TextX` offers simpler editor/refactoring support out of the box.
2. **Custom Validation & Execution Logic:** Conflict detection (`validate(policy_model) -> ValidationReport`), two-tier evaluation, and explainable decision traces must be implemented and thoroughly unit-tested in Python.
3. **Readability for Non-Technical HR Staff:** Textual DSL rules require careful grammar design (clear English-like keywords) so HR stakeholders can inspect policies alongside visual documentation.
