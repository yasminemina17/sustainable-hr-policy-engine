# Formalism Comparison Matrix (`literature/formalism_comparison_matrix.md`)

**Project:** MDE for Sustainable HRM – Executable Policy Rules (Team 1, Master 2 GLSD)
**Scope:** `SC-01` + `SC-02`, `FAM-01`–`FAM-08`, `C01`–`C08` (Tier 1 `HARD` filter + Tier 2 `SOFT` ranker)

## 1. Criteria and weights

1. **Constraint representation (25%):** expressiveness for sequence, authorization, decision, temporal, capacity and weighted soft rules (`C01`–`C08`).
2. **Semantic precision (20%):** clear separation of Tier 1 filtering and Tier 2 ranking.
3. **Metamodel support (15%):** ease of defining typed entities (`PolicyModel`, `HardRule`, `SoftPreference`, `Employee`, `Shift`, `Room`, `LeaveRequest`).
4. **Transformation suitability (15%):** mapping to the Python validator and interpreter.
5. **Tool feasibility (10%):** setup, debugging and maintenance in a 6-month Python PFE.
6. **Literature maturity (10%):** evidence base in MDE, DSL, business-rule and modelling literature.
7. **Ease of maintenance (5%):** readability, Git diffs, effort when HR rules change.

## 2. Weighted scores (1–5 scale, team judgments)

| Criterion (weight) | `TextX DSL` | `Xtext` | `UML (Subset/OCL)` | `OMG DMN 1.5` | `BPMN 2.0` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Constraint representation (25%) | 5 | 5 | 4 | 3 | 2 |
| Semantic precision (20%) | 5 | 5 | 3 | 4 | 2 |
| Metamodel support (15%) | 5 | 5 | 5 | 3 | 2 |
| Transformation suitability (15%) | 5 | 4 | 3 | 3 | 2 |
| Tool feasibility (10%) | 5 | 3 | 2 | 3 | 3 |
| Literature maturity (10%) | 4 | 5 | 4 | 4 | 4 |
| Ease of maintenance (5%) | 5 | 3 | 2 | 4 | 2 |
| **Weighted score (/ 5.00)** | **4.90** | **4.55** | **3.50** | **3.35** | **2.30** |
| **Rank** | #1 | #2 | #3 | #4 | #5 |

Scores match the live formulas in `docs/formalism_comparison_matrix.xlsx`.

## 3. Roles and explicit limitations

- **`TextX DSL` (primary):** native Python integration and a grammar-derived metamodel. *Limitations:* semantics, validator, interpreter and editor support must be built and tested by the team; the evidence base is one four-page tool paper. A custom grammar can express any rule by construction, so a 5 on representation reflects design freedom, not existing standard support.
- **`Xtext`:** mature language workbench with strong IDE tooling; heavier JVM/Eclipse toolchain than a Python prototype needs (team judgment).
- **`UML / OCL`:** useful for Chapter 3 design documentation; not chosen as the executable source for weighted scoring.
- **`OMG DMN 1.5` (formal/24-01-01):** decision tables, DRDs and FEEL suit `C03`. Its fit for `C05`–`C08` (temporal and capacity rules, weighted ranking) is **to be tested by modelling them**, not assumed. OMG now lists DMN 1.6 as a formal version.
- **`BPMN 2.0`:** suited to process orchestration (`SC-01`); arithmetic invariants and ranking are not its purpose.

## 4. Caveat

Scores are judgments by the team, with no external benchmark. Evidence for each score and the DMN modelling test belong in the final decision report.
