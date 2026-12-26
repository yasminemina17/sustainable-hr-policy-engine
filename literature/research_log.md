# Research & Literature Search Log (`literature/research_log.md`)

**Project:** MDE for Sustainable HRM – Executable Policy Rules (Team 1, Master 2 GLSD)
**Scope:** Two-Scenario Architecture — `SC-01` (Leave Request Approval: `FAM-01`–`FAM-04`, `C01`–`C04`) & `SC-02` (Sustainable Shift & Workspace Allocation: `FAM-05`–`FAM-08`, `C05`–`C08`)
**Updated:** December 26, 2026

---

## 1. Reproducible Search Groups (A–E)

| Group | Focus Area | Representative Query Terms | Status |
| :--- | :--- | :--- | :--- |
| **A** | MDE & DSL Foundations | `("model-driven engineering" OR MDE) AND (DSL OR TextX OR Xtext)` | Active — add TextX PDF |
| **B** | HR Scheduling & Legal Grounding | `("personnel scheduling" OR rostering) AND ("working time" OR shift)` | Active — EU Directive checked |
| **C** | Business Rules & Compliance | `("business rules" OR "policy engine") AND ("compliance monitoring" OR conflict)` | Active |
| **D** | Model Transformation & Verification | `("model transformation" OR "model-to-model") AND (workflow OR UPPAAL OR "timed automata")` | Complete (Team 2 boundary) |
| **E** | Decision Modeling & DMN | `("Decision Model and Notation" OR DMN OR "decision tables") AND ("business rules" OR workflow)` | Pending OMG DMN 1.5 spec check |

---

## 2. Corpus Audit & Deduplication

- **Duplicate Excluded:** `vieraj,+5096.pdf` is an exact duplicate of *Formal Verification of UML MARTE Specifications Based on a True Concurrency Real Time Model* (Chabbat et al., 2020, DOI `10.31577/cai_2020_5_1022`). Excluded from counts; canonical copy retained.
- **Total Unique Core Notebook PDFs:** 10 (plus professor emails and roadmap).
- **Identified Corpus Gaps to Fill in Month 2:** textX full text, DMN 1.5 full specification, a Sustainable/Green HRM review, declarative policy-conflict detection papers, and recent papers (2019–2026) on business rules with BPMN or UML activity diagrams.

---

## 3. Alignment with `SC-01` & `SC-02` (`C01`–`C08`)

- **`SC-01` (`FAM-01`–`FAM-04`, Tier 1 HARD):** Leave approval sequence (`C01`), authorization (`C02`), eligibility (`C03`), and manager deadline (`C04`). Supported conceptually by BPMN/rule-separation literature (Kotamarthi et al., 2015).
- **`SC-02` (`FAM-05`–`FAM-08`, Tier 1 HARD + Tier 2 SOFT):** Minimum daily rest (`C05`), room capacity (`C06`), night-shift fitness & duration (`C07`), and eco-zone consolidation preference (`C08`). Grounded in personnel scheduling taxonomy (Van den Bergh et al., 2013) and EU Directive 2003/88/EC (`[REG]`, Articles 3, 4, 6, 7, 8, and 9 checked on EUR-Lex).

---

## 4. Formalism Decision Summary

- **Primary executable formalism:** `TextX DSL` (4.90 / 5.00) — Python alignment, custom grammar and metamodel, two-tier `HARD` + `SOFT` execution, maintainability.
- **Complementary visual notation:** UML multi-view documentation for Chapter 3 (class metamodel, 4-swimlane activity diagram, exception state machine).
- **Not selected as primary:** Xtext (4.55 / 5.00, heavier JVM/Eclipse stack), UML/OCL (3.50 / 5.00), OMG DMN 1.5 (3.35 / 5.00, complementary decision-table reference; fit for `C05`–`C08` to be tested), BPMN 2.0 (2.30 / 5.00).
- Scores are team judgments and match `docs/formalism_comparison_matrix.xlsx`.
