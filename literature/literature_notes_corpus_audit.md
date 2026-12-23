# Literature Notes & Corpus Audit (`literature/literature_notes.md`)

**Project:** MDE for Sustainable HRM – Executable Policy Rules (Team 1, Master 2 GLSD)  
**Updated:** December 23, 2026

---

## 1. Search Groups Overview (A–E)

| Group | Theme | Core References / Status |
| :--- | :--- | :--- |
| **Group A** | MDE & DSL Foundations | `da Silva (2015)`, `Götz et al. (2021)`, `Dejanović et al. (2016/2017)` (`textX` — PDF to verify/add) |
| **Group B** | HR Scheduling & Legal Grounding | `Van den Bergh et al. (2013)`, `EU Directive 2003/88/EC` (`[REG]` — verify Arts. 3, 4, 6, 7, 8, 9 on EUR-Lex) |
| **Group C** | Business Rules & Compliance Monitoring | `Kotamarthi et al. (2015)` (MDBPCM process/rule separation) |
| **Group D** | Model Transformation & Formal Verification | `Chabbat et al. (2020)`, `Wang et al. (2023)`, `Duangmalai & Dechsupa (2023)` *(Team 2 context / TA boundary)* |
| **Group E** | Decision Modeling & DMN | `OMG DMN 1.5` (`https://www.omg.org/dmn/` — full spec check pending) |

---

## 2. Deduplication Note

- **Duplicate Identified & Excluded:** `vieraj,+5096.pdf` is an exact duplicate of *Formal Verification of UML MARTE Specifications Based on a True Concurrency Real Time Model* (Chabbat et al., 2020, *Computing and Informatics*, Vol. 39, No. 5, pp. 1022–1060, DOI: `10.31577/cai_2020_5_1022`).
- **Action:** Retain only the canonical entry in `bibliography.bib` and `literature_review_matrix.xlsx`; exclude `vieraj,+5096.pdf` from all literature counts.

---

## 3. Research Synthesis & Identified Gaps

1. **Fragmented HR Policy Encoding:** Comparable systems split operational rules across prose, spreadsheets, and imperative code. Our `TextX DSL` unifies all eight constraint families (`FAM-01`–`FAM-08`, `C01`–`C08`) in a single typed policy model.
2. **Hard vs. Soft Semantics:** Personnel scheduling literature (Van den Bergh et al., 2013) distinguishes feasibility rules from quality objectives, yet MDE/workflow notations rarely enforce this strictly. Our two-tier engine guarantees Tier 1 `HARD` constraints filter candidates before Tier 2 `SOFT` preferences (`C08`) rank them.
3. **Pre-Execution Conflict Detection & Explainability:** External MTLs suffer from debugging overhead (Götz et al., 2021). Direct Python AST validation (`validate(policy_model) -> ValidationReport`) and deterministic `DecisionTrace` JSON output solve both defects.
4. **Remaining Corpus Gaps (Month 2):** Add verified full-text PDFs for `textX`, OMG DMN 1.5, Sustainable/Green HRM, and declarative policy conflict detection.