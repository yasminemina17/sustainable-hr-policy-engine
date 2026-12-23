# Research & Literature Search Log (`docs/research_log.md`)

**Project:** MDE for Sustainable HRM – Executable Policy Rules (Team 1, Master 2 GLSD)  
**Scope:** Two-Scenario Architecture — `SC-01` (Leave Request Approval: `FAM-01`–`FAM-04`, `C01`–`C04`) & `SC-02` (Sustainable Shift & Workspace Allocation: `FAM-05`–`FAM-08`, `C05`–`C08`)  
---

## 1. Reproducible Search Groups (A–E)

| Group | Focus Area | Representative Query Terms | Status |
| :--- | :--- | :--- | :--- |
| **A** | MDE & DSL Foundations | `("model-driven engineering" OR MDE) AND (DSL OR TextX OR Xtext)` | Active — add TextX PDF |
| **B** | HR Scheduling & Legal Grounding | `("personnel scheduling" OR rostering) AND ("working time" OR shift)` | Active — EU Directive checked |
| **C** | Business Rules & Compliance | `("business rules" OR policy engine) AND ("compliance monitoring" OR conflict)` | Active |
| **D** | Model Transformation & Verification | `("model transformation" OR "model-to-model") AND (workflow OR UPPAAL OR timed automata)` | Complete (Team 2 boundary) |
| **E** | Decision Modeling & DMN | `("Decision Model and Notation" OR DMN OR "decision tables") AND ("business rules" OR workflow)` | Pending OMG DMN 1.5 spec check |

---

## 2. Corpus Audit & Deduplication

- **Duplicate Excluded:** `vieraj,+5096.pdf` is an exact duplicate of *Formal Verification of UML MARTE Specifications Based on a True Concurrency Real Time Model* (Chabbat et al., 2020, DOI `10.31577/cai_2020_5_1022`). Excluded from counts; canonical copy retained.
- **Total Unique Core Notebook PDFs:** 10 (plus professor emails and roadmap).
- **Identified Corpus Gaps to Fill in Month 2:** Full-text PDFs for OMG DMN 1.5 specification, TextX paper (`Dejanović et al., 2016/2017`), Sustainable/Green HRM review, and declarative policy conflict-detection papers.

---

## 3. Alignment with `SC-01` & `SC-02` (`C01`–`C08`)

- **`SC-01` (`FAM-01`–`FAM-04`, Tier 1 HARD):** Leave approval sequence (`C01`), authorization (`C02`), eligibility (`C03`), and manager deadline (`C04`). Supported conceptually by BPMN/rule-separation literature (Kotamarthi et al., 2015).
- **`SC-02` (`FAM-05`–`FAM-08`, Tier 1 HARD + Tier 2 SOFT):** Minimum daily rest (`C05`), room capacity (`C06`), night-shift fitness & duration (`C07`), and eco-zone consolidation preference (`C08`). Grounded in personnel scheduling taxonomy (Van den Bergh et al., 2013) and EU Directive 2003/88/EC (`[REG]`, verify Articles 3, 4, 6, 7, 8, 9 on EUR-Lex).

---

## 4. Formalism Decision Summary

- **Primary Executable Formalism:** `TextX DSL` (4.85 / 5.00) — selected for Python ecosystem alignment, custom grammar/metamodel, two-tier `HARD` + `SOFT` execution, and maintainability.
- **Complementary Visual Notation:** UML multi-view documentation for Chapter 3 (Class Metamodel, 4-Swimlane Activity Diagram, State Machine for exception lifecycles).
- **Rejected as Primary:** BPMN 2.0 (2.35 / 5.00), OMG DMN 1.5 (3.40 / 5.00 — complementary decision-table reference), UML/OCL (3.45 / 5.00), Xtext (4.45 / 5.00 — heavier JVM/Eclipse stack).
