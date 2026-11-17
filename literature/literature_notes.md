# Literature Notes: Executable Sustainable HR Policy Engine

Structured synthesis of the 10 core regulatory, scheduling, and MDE sources cataloged in `literature/literature_review_matrix.xlsx`.

---

## 1. Regulatory & Personnel Scheduling Foundations

### [P01] European Parliament & Council (2003) — *Directive 2003/88/EC Concerning Certain Aspects of the Organisation of Working Time*
- **Citation:** Official Journal of the European Union, L 299, pp. 9–19 (2003).
- **Core Content:** Establishes minimum statutory safety and health requirements for working time organization: **Article 3** (minimum 11 consecutive hours of daily rest per 24h), **Article 4** (mandatory rest break when working day exceeds 6 hours), **Article 6** (maximum average weekly working time of 48 hours), and **Articles 8–9** (8-hour cap on night work and medical health assessments).
- **Relevance to Project:** Provides the exact quantitative thresholds for `FAM-01` (`WR-01`, `WR-02`, `WR-03`) and `FAM-04` (`HS-02`).

### [P02] Van den Bergh, J., Beliën, J., De Bruecker, P., Demeulemeester, E., & De Boeck, L. (2013) — *Personnel Scheduling: A Literature Review*
- **Citation:** *European Journal of Operational Research*, 226(3), pp. 367–385.
- **Core Content:** Comprehensive taxonomy of personnel scheduling models across constraint types (Section 3.2, Tables 5–8, Table 12) and multi-objective optimization criteria including travel/energy cost minimization, workload fairness, and employee preferences (Section 3.3, Tables 9–11).
- **Relevance to Project:** Justifies separating mandatory **Hard Constraints** (`FAM-01`–`FAM-04`) from weighted **Soft Preferences** (`FAM-05`: energy efficiency and shift fairness).

### [P03] Ernst, A. T., Jiang, H., Krishnamoorthy, M., & Sier, D. (2004) — *Staff Scheduling and Rostering: A Review of Applications, Methods and Models*
- **Citation:** *European Journal of Operational Research*, 153(1), pp. 3–27.
- **Core Content:** Reviews rostering pipelines from demand modeling to shift assignment, noting that mathematical programming and metaheuristic solvers often operate as complex black boxes for end-users.
- **Relevance to Project:** Motivates our **Explainable JSON Decision Trace** (`RQ2`) and demonstrates why lightweight deterministic rule evaluation is preferable to opaque MILP solvers for interactive HR policy auditing.

---

## 2. Model-Driven Engineering (MDE) & DSL Foundations

### [P04] Schmidt, D. C. (2006) — *Model-Driven Engineering*
- **Citation:** *IEEE Computer*, 39(2), pp. 25–31.
- **Core Content:** Defines MDE principles: combining Domain-Specific Modeling Languages (DSMLs) with transformation/execution engines to decouple domain intent from underlying implementation platforms.
- **Relevance to Project:** Establishes our core architectural premise (`RQ1`, `RQ3`): externalizing HR policies from Python application code into a domain-specific model.

### [P05] da Silva, A. R. (2015) — *Model-Driven Engineering: A Survey Supported by the Unified Conceptual Model*
- **Citation:** *Computer Languages, Systems & Structures*, 43, pp. 139–155.
- **Core Content:** Systematically classifies MDE concepts (metamodels, concrete syntaxes, validation, and model execution), contrasting general-purpose UML/BPMN profiles with dedicated DSMLs.
- **Relevance to Project:** Supports our comparison matrix rationale showing that general graphical notations lack native domain constructs for arithmetic rest thresholds and weighted soft rules.

### [P06] Dejanović, I., Vaderna, R., Milosavljević, G., & Vuković, Ž. (2016) — *TextX: A Python Tool for Domain-Specific Languages Implementation*
- **Citation:** *Knowledge-Based Systems*, 115, pp. 1–4.
- **Core Content:** Introduces `textX`, an open-source Python DSL tool inspired by Xtext. From a single `.tx` grammar, `textX` automatically generates an Arpeggio PEG parser and a strongly typed Python metamodel in memory, with hooks for custom model processors (static validation).
- **Relevance to Project:** Directly justifies selecting `TextX DSL` (`4.85 / 5.00`) as our source formalism and using model processors to implement our Static Conflict Validator.

---

## 3. Business Rules, Transformations & Formalism Comparisons

### [P07] Object Management Group (OMG) — *Decision Model and Notation (DMN) Specification*
- **Citation:** OMG Standard (`formal/2023-03-01` / DMN 1.3–1.4).
- **Core Content:** Standardizes declarative decision tables and the Friendly Enough Expression Language (FEEL) for business rule modeling, serialized in XML.
- **Relevance to Project:** Ranked #2 (`4.00 / 5.00`) in our evaluation; inspired our clean rule condition/threshold structure while highlighting why plain-text `.policy` files are superior to verbose XML for Git diffs and pure-Python execution.

### [P08] Kotamarthi, S., et al. (2015) — *Model-Driven Policy & Business Rule Execution Architectures*
- **Citation:** IEEE / MDE Enterprise Rule Integration Literature (cataloged in `literature_review_matrix.xlsx`).
- **Core Content:** Examines multi-tool MDE pipelines combining graphical workflow models (BPMN) with model-to-model transformations (ATL) and external rule engines (Drools).
- **Relevance to Project:** Demonstrates the integration and JVM deployment overhead of multi-stage BPMN + ATL + Drools stacks, reinforcing our decision to use a single-language Python `textX` pipeline.

### [P09] Götz, S., Tichy, M., & Groner, R. (2021) — *Claimed Advantages and Disadvantages of (Dedicated) Model Transformation Languages: A Systematic Literature Review*
- **Citation:** *Software and Systems Modeling (SoSyM)*, 20, pp. 469–503.
- **Core Content:** Empirical SLR showing that dedicated model transformation languages (e.g., ATL, QVT) often suffer from tooling immaturity, steep learning curves, and debugging difficulties compared to mainstream general-purpose languages (GPLs) like Python.
- **Relevance to Project:** Directly supports Criterion 4 (`Suitability for automatic transformation`) in `formalism_comparison_matrix.xlsx`, justifying direct AST interpretation in Python rather than ATL/QVT transformations.

### [P10] Chabbat, C., et al. (2020) & Wang, Y., et al. (2023) & Duangmalai, P., & Dechsupa, C. (2023) — *Behavioral State Modeling vs. Declarative Policy Validation*
- **Citation:** Cataloged in `literature_review_matrix.xlsx` (Search Groups C & D).
- **Core Content:** Demonstrates that UML/SysML State Machines excel at modeling single-entity lifecycle transitions, whereas declarative rule/constraint models are significantly cleaner for stateless multi-criteria policy evaluation and verification.
- **Relevance to Project:** Grounds our scoring of UML State Machines (`2.95 / 5.00`) in Criterion 2 (`Precision and clarity of semantics`).