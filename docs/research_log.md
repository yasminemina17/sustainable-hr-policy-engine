# Research Log - Team 1: Executable Sustainable HR Policy Engine

## Week 1: Project Setup and Problem Framing
- **Repository Setup:** Created the GitHub repository `sustainable-hr-policy-engine` following the required folder structure (`docs/`, `literature/`, `grammar/`, `models/`, `src/`, `scenarios/`, `tests/`, `benchmarks/`, `results/`, `paper/`).
- **Development Environment:** Configured Python, VS Code, and installed `pytest` and `textX`.
- **Smoke Testing:** Implemented and executed a basic smoke test (`tests/test_smoke.py`) verifying that `pytest` runs successfully in a clean clone environment.
- **Problem Framing:** Drafted the one-page problem statement (`docs/problem_statement.md`) outlining the separation of HR policies from hardcoded application logic using Model-Driven Engineering (MDE).

## Week 2: Operational Domain Discovery & Constraint Structuring
- **Domain Glossary:** Created `docs/domain_glossary.md` defining core engine concepts and domain entities across Work & Rest, Workspace Assignment, and Sustainability.
- **Assumptions Register:** Documented operational assumptions and system boundaries in `docs/assumptions_register.md`.
- **Constraint Families Justification:** Established and justified five complementary HR constraint families in `docs/constraint_families.md` (Work & Rest, Competencies & Workspace Equipment, Health/Safety/Medical Aptitudes, Contractual/Availability/Leave, and Sustainability/Ergonomic Soft Preferences).
- **Representative Constraints (9-Element Deep-Dive):** Specified one representative constraint per family (`WR-01`, `CQ-01`, `HS-01`, `CA-01`, `SE-01`) in `docs/representative_constraints.md` and updated `docs/requirement_source_table.md` grounded in **EU Directive 2003/88/EC** and **Van den Bergh et al. (2013)**.

## Weeks 3 & 4: Literature Review, Formalism Selection & Month 1 Gate Completion
- **Reproducible Literature Search:** Documented the search protocol across five search groups (SG-A to SG-E) in `literature/literature_search_log.xlsx`.
- **Literature Review & Gap Analysis (15-Column Matrix):** Critically analyzed the scientific and regulatory corpus (**Directive 2003/88/EC**, **Van den Bergh et al. 2013**, **Kotamarthi et al. 2015**, **da Silva 2015**, **Chabbat et al. 2020**, **Götz et al. 2021**, **Wang et al. 2023**, and **Duangmalai & Dechsupa 2023**) in `literature/literature_review_matrix.xlsx`.
- **Weighted Formalism Comparison:** Evaluated five candidate formalisms (**BPMN 2.0**, **UML Activity/Sequence**, **UML/SysML State Machines**, **DMN Decision Tables**, and **Controlled Textual DSL - TextX**) across the 7 weighted criteria in `docs/formalism_comparison_matrix.xlsx`.
- **Source Formalism Decision:** Documented the architectural decision in `docs/source_formalism_decision.md`, selecting a **DMN-inspired Controlled Textual DSL (Python/TextX)** (scoring **4.85 / 5.00**) as the primary executable rule formalism, complemented by high-level BPMN for workflow context.
- **Month 1 Gate Consolidation:** Compiled the HR workflow model and all Month 1 Gate deliverables into `docs/month01_progress_report.pdf`.
- **Next Steps (Pending Month 1 Gate Approval):** Proceed to Month 2 (Metamodel design, TextX grammar specification, and semantic validation rules) after supervisor review.