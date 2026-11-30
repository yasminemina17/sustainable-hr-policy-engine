# Formalism Comparison Summary (`docs/formalism_comparison_matrix.xlsx`)

## 1. Evaluation Protocol

Five candidate modeling formalisms were scored (`1.0` to `5.0`) across **7 weighted criteria** (`100%` total weight). Live `=SUMPRODUCT(...)` formulas and the summary bar chart are maintained in `docs/formalism_comparison_matrix.xlsx`.

## 2. Weighted Scoring Table

| Evaluation Criterion | Weight | BPMN 2.0 | UML Activity | UML / SysML State Machines | OMG DMN 1.5 (XML/FEEL) | Dedicated Textual DSL (`TextX`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Rule & Constraint Expressiveness** | 25% | 2.00 | 2.00 | 2.50 | 4.00 | **5.00** |
| **2. Hard vs. Soft Policy Separation** | 20% | 1.50 | 1.50 | 2.00 | 3.00 | **5.00** |
| **3. Static Validation & Conflict Detection** | 15% | 2.50 | 2.50 | 3.50 | 4.00 | **4.50** |
| **4. Explainability & Trace Generation** | 15% | 2.00 | 2.00 | 2.50 | 4.00 | **5.00** |
| **5. Ease of Policy Evolution & Git Diffs (RQ3)** | 10% | 2.00 | 2.00 | 2.00 | 3.50 | **5.00** |
| **6. Lightweight Python Integration** | 10% | 2.00 | 2.00 | 2.00 | 3.00 | **5.00** |
| **7. Stakeholder Readability** | 5% | 4.50 | 4.00 | 3.00 | 4.50 | **4.00** |
| **Weighted Total Score (out of 5.00)** | **100%** | **2.15** | **2.13** | **2.48** | **3.65** | **4.85** |

## 3. Conclusion

**Dedicated Textual DSL (`TextX`)** achieves the highest weighted score (**4.85 / 5.00**) and is adopted as our primary executable policy representation, supported by recent MDE and DSL evolution findings (Rädler et al., 2025; Zhang et al., 2026; Dejanović et al., 2017). Full architectural justification and Gap Analysis are documented in `docs/source_formalism_decision.md`.
