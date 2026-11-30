# Research Log — Executable Sustainable HR Policy Engine

## Week 1: Project Setup and Problem Framing

- **Repository Setup:** Created the GitHub repository `sustainable-hr-policy-engine` following the required folder structure (`docs/`, `literature/`, `grammar/`, `models/`, `src/`, `scenarios/`, `tests/`, `benchmarks/`, `results/`, `paper/`).
- **Development Environment:** Configured Python and VS Code, and installed `pytest` and `textX`.
- **Smoke Testing:** Implemented and executed a basic smoke test (`tests/test_smoke.py`) verifying that `pytest` runs successfully in a clean clone environment.
- **Problem Framing:** Drafted the one-page problem statement (`docs/problem_statement.md`) and operational workflow diagram (`docs/hr_workflow_model.pdf`) outlining the separation of HR policies from hardcoded application logic using Model-Driven Engineering (MDE).

## Week 2: Operational Domain Discovery & Initial Constraint Structuring

- **Domain Glossary:** Created `docs/domain_glossary.md` defining core engine concepts and domain entities across Work & Rest, Workspace Assignment, Authorization, Health/Safety, and Sustainability.
- **Assumptions Register:** Documented operational assumptions and system boundaries in `docs/assumptions_register.md`.
- **Constraint Families Justification:** Established and justified five complementary HR constraint families in `docs/constraint_families.md` (`FAM-01`: Work & Rest Scheduling, `FAM-02`: Workspace & Resource Assignment, `FAM-03`: Authorization & Role Governance, `FAM-04`: Health, Ergonomics & Safety, and `FAM-05`: Sustainability & Fairness Preferences).
- **Stage 1 Representative Constraints (10-Element Deep-Dive):** Specified one baseline representative constraint per family (`WR-01`, `WS-01`, `AU-01`, `HS-01`, `SU-01`) in `docs/representative_constraints.md` prior to formalism selection, grounded in EU Directive 2003/88/EC and Van den Bergh et al. (2013).

## Weeks 3 & 4: Literature Review, Formalism Selection, Expansion & Gap Analysis

- **Reproducible Literature Search:** Documented the search protocol across five search groups (`SRCH-01` to `SRCH-05`) in `literature/literature_search_log.xlsx`.
- **Literature Review Matrix (15-Column Matrix):** Critically analyzed 12 foundational and recent scientific/regulatory references (`Böðvarsdóttir & Stidsen 2026`, `Rädler et al. 2025`, `Zhang et al. 2026`, `Bergström et al. 2022`, `Dejanović et al. 2017 (textX)`, `OMG DMN 1.5 (2024)`, `Directive 2003/88/EC`, `Van den Bergh et al. 2013`, `Kotamarthi et al. 2015`, `Wang et al. 2023`, `Duangmalai & Dechsupa 2023`, and `da Silva 2015`) in `literature/literature_review_matrix.xlsx`.
- **Weighted Formalism Comparison:** Evaluated five candidate formalisms (`BPMN 2.0`, `UML Activity Diagrams`, `UML / SysML State Machines`, `OMG DMN 1.5`, and `Dedicated Textual DSL - TextX`) across the 7 weighted criteria in `docs/formalism_comparison_matrix.xlsx`.
- **Stage 2 Constraint Expansion & Gap Analysis:** Selected `TextX DSL` (`4.85 / 5.00`) as the primary source formalism, expanded each constraint family from 1 to 3 rules (15 constraints total) in `docs/representative_constraints.md`, and documented the decision and focused Gap Analysis in `docs/source_formalism_decision.md`.
- **Month 1 Gate Consolidation:** Compiled the HR workflow model and all Month 1 Gate deliverables into `docs/month01_progress_report.pdf`.
- **Next Steps (Pending Month 1 Gate Approval):** Proceed to Month 2 (Metamodel design, `TextX` `.tx` grammar specification, static conflict validator, and deterministic interpreter) after supervisor review.