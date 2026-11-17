# Formalism Comparison Summary (`docs/formalism_comparison_matrix.xlsx`)

## 1. Evaluation Protocol
Five candidate modeling formalisms were scored (`1.0` to `5.0`) across **7 weighted criteria** (`100%` total weight). Full formulas (`=SUMPRODUCT(...)`) and bar chart visualization are maintained in `docs/formalism_comparison_matrix.xlsx`.

## 2. Weighted Scoring Table

| Criterion | Weight | BPMN 2.0 | UML Activity | UML State Machines | OMG DMN (XML/FEEL) | TextX DSL (Selected) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Constraint Family Coverage (`FAM-01`–`FAM-05`)** | 25% | 2.50 | 2.50 | 2.00 | 4.00 | **5.00** |
| **2. Semantic Precision & Clarity** | 20% | 2.50 | 2.50 | 3.50 | 4.50 | **5.00** |
| **3. Metamodel & Machine-Readability** | 15% | 4.00 | 4.00 | 4.00 | 4.50 | **5.00** |
| **4. Transformation / Execution Suitability** | 15% | 2.50 | 2.50 | 2.50 | 3.50 | **5.00** |
| **5. Tool Support & Python Feasibility** | 10% | 2.50 | 2.50 | 2.00 | 3.00 | **5.00** |
| **6. Literature Maturity & Examples** | 10% | 5.00 | 4.50 | 4.50 | 4.00 | **3.50** |
| **7. Understandability & Git Maintainability** | 5% | 3.50 | 3.00 | 2.50 | 4.00 | **5.00** |
| **Weighted Total Score (out of 5.00)** | **100%** | **3.03** | **2.95** | **2.95** | **4.00** | **4.85** |

## 3. Conclusion
**Dedicated Textual DSL (`TextX`)** achieves the highest weighted score (**4.85 / 5.00**) and is adopted as our executable policy representation. Full architectural justification and Gap Analysis are documented in `docs/source_formalism_decision.md`.