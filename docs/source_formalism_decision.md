# Source Formalism Selection & Architectural Decision

**Milestone:** Month 1 Gate (Deliverable 9)  
**Team:** Team 1 (M2 GLSD)  
**Companion Artifact:** `docs/formalism_comparison_matrix.xlsx`

---

## 1. Decision Summary

After evaluating five candidate modeling formalisms across seven weighted criteria grounded in our systematic literature review, **Team 1 selects a dedicated external textual Domain-Specific Language built with `textX` (`4.85 / 5.00`)** as the primary executable policy formalism for the Sustainable HR Policy Engine.

## 2. Weighted Comparison Summary

| Evaluation Criterion | Weight | BPMN 2.0 | UML Activity | UML / SysML State Machines | OMG DMN 1.5 (XML/FEEL) | Dedicated Textual DSL (`TextX`) | Evidence & Rationale from Literature |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Rule & Constraint Expressiveness** | **25%** | 2.0 | 2.0 | 2.5 | 4.0 | **5.0** | Rädler et al. (2025) show textual DSLs outperform graphical notations for expressing fine-grained constraints; `TextX` natively expresses all 5 HR families (`FAM-01`–`FAM-05`). |
| **2. Hard vs. Soft Policy Separation** | **20%** | 1.5 | 1.5 | 2.0 | 3.0 | **5.0** | Böðvarsdóttir & Stidsen (2026) highlight the need to separate hard limits from soft preferences; `TextX` encodes `HARD` and `SOFT (weight)` as first-class grammar constructs. |
| **3. Static Validation & Conflict Detection** | **15%** | 2.5 | 2.5 | 3.5 | 4.0 | **4.5** | Rädler et al. (2025) emphasize pre-execution model validation; `TextX` model processors detect contradictory thresholds (e.g., `min_rest > 24h`) before runtime. |
| **4. Explainability & Trace Generation** | **15%** | 2.0 | 2.0 | 2.5 | 4.0 | **5.0** | Each parsed rule object retains its ID, family, severity, and weight, emitting a deterministic JSON decision trace. |
| **5. Ease of Policy Evolution & Git Diffs (RQ3)** | **10%** | 2.0 | 2.0 | 2.0 | 3.5 | **5.0** | Zhang et al. (2026) demonstrate that grammar-driven textual DSLs support clean perfective evolution and version-controlled co-evolution without XML noise. |
| **6. Lightweight Python Integration** | **10%** | 2.0 | 2.0 | 2.0 | 3.0 | **5.0** | Dejanović et al. (2017) show `textX` requires zero JVM/Eclipse overhead and integrates directly with Python and `pytest`. |
| **7. Stakeholder Readability** | **5%** | 4.5 | 4.0 | 3.0 | 4.5 | **4.0** | BPMN/DMN excel visually, while structured English-like `.policy` rules remain readable by HR managers (complemented by `hr_workflow_model.pdf` for process overview). |
| **Weighted Total Score (out of 5.00)** | **100%** | **2.15** | **2.13** | **2.48** | **3.65** | **4.85** | **Selected:** `TextX` Textual DSL (`4.85 / 5.00`). |

---

## 3. Why Candidate Alternatives Were Rejected as Primary Policy Formalisms

- **BPMN 2.0 (`2.15`) & UML Activity Diagrams (`2.13`):** Designed for procedural control flow rather than declarative multi-family constraint rules. Encoding dozens of statutory rest, medical clearance, and soft eco-zone rules into gateway branches produces unreadable diagram spaghetti (violating the visual quality criteria identified by Bergström et al., 2022). BPMN is retained strictly for high-level organizational workflow documentation (`docs/hr_workflow_model.pdf`).
- **UML / SysML State Machines (`2.48`):** Suited for stateful reactive protocols and model checking via UPPAAL (Wang et al., 2023; Duangmalai & Dechsupa, 2023), but ill-suited for multi-attribute HR rule evaluation, weighted soft preference scoring, and business-level JSON trace reporting.
- **OMG DMN 1.5 (`3.65`):** The strongest industry standard baseline. Its decision-table semantics and priority hit policies directly inspired our rule structure. However, standard DMN relies on verbose XML serialization (creating noisy Git diffs during policy evolution) and lacks native support for normalized soft preference scoring without external custom extensions.

---

## 4. Supported vs. Excluded Language Constructs

To keep the DSL concise, analyzable, and strictly aligned with our HR policy domain:

- **Supported Constructs:** Policy header metadata (`policy`, `version`, `effective_date`); typed threshold parameters (`param`); `HARD` rule blocks (`rule <ID> family <FAM> severity HARD when <expr> message <str>`); `SOFT` preference blocks (`rule <ID> family <FAM> severity SOFT weight <float> score <expr> message <str>`); arithmetic/comparison/boolean operators; domain entity property access (`employee.*`, `shift.*`, `room.*`, `exceptions.*`).
- **Explicitly Excluded Constructs:** Arbitrary Turing-complete loops (`while`, `for`), unrestricted imperative variable mutation, external network/database I/O inside `.policy` files, and recursive function definitions. Excluding these guarantees termination and enables deterministic pre-execution static validation.
