# Literature Notes: Executable Sustainable HR Policy Engine

Structured synthesis of the 12 core scientific and regulatory sources (`P-01` to `P-12`) cataloged in `literature/literature_review_matrix.xlsx`.

---

## 1. Recent Core Anchor Studies (2022–2026)

### [P-01] Böðvarsdóttir, E. B., & Stidsen, T. (2026) — *A Review of Multi-Objective Optimization Methods for Personnel Rostering Problems*

- **Citation:** *Journal of Scheduling*, 29, pp. 1–19. DOI: `10.1007/s10951-025-00845-0`.
- **Core Content:** Meta-analysis of 52 multi-objective personnel rostering studies comparing *a priori* (goal programming, lexicographic, threshold), *a posteriori* (Pareto fronts), and interactive preference methods. Demonstrates that blind weighted-sum scalarization hides compromise solutions while large Pareto fronts (up to 2,000 solutions) overwhelm human decision makers.
- **Relevance to Project:** Directly justifies our **Two-Tier Execution Architecture** (`RQ1`, `RQ2`): Tier 1 deterministically filters hard legal/operational constraints first, and Tier 2 ranks feasible options via weighted soft sustainability preferences with an explainable JSON trace.

### [P-02] Rädler, S., Berardinelli, L., Winter, K., Rahimi, A., & Rinderle-Ma, S. (2025) — *Bridging MDE and AI: A Systematic Review of Domain-Specific Languages and Model-Driven Practices in AI Software Systems Engineering*

- **Citation:** *Software and Systems Modeling (SoSyM)*, 24, pp. 445–469. DOI: `10.1007/s10270-024-01211-y`.
- **Core Content:** Systematic literature review (1,335 papers screened $\rightarrow$ 18 primary studies) analyzing DSLs, metamodels, static validation, and model transformations. Finds that textual DSLs dominate graphical notations in expressiveness, while highlighting missing business understanding and lack of closed-loop feedback from execution back to stakeholders.
- **Relevance to Project:** Validates choosing a **textual DSL** over graphical UML/SysML profiles (`RQ1`) and motivates our Static Conflict Validator and Explainable JSON Decision Trace (`RQ2`).

### [P-03] Zhang, W., Strüber, D., & Hebig, R. (2026) — *Development and Evolution of Xtext-Based DSLs on GitHub: An Empirical Investigation*

- **Citation:** *Empirical Software Engineering*, 31:48. DOI: `10.1007/s10664-025-10775-2`.
- **Core Content:** Empirical mining of 1,002 GitHub repositories (226 full DSLs) analyzing how textual DSLs evolve. Shows that grammar-driven workflows dominate metamodel-driven ones, most changes are **perfective** (adding new rule features/attributes), and co-evolution between grammars and model instances is vital.
- **Relevance to Project:** Provides empirical grounding for **RQ3 (Policy Evolution)**—demonstrating why modifying declarative `.policy` models in `TextX` is cleaner and more maintainable than editing hardcoded Python logic.

### [P-04] Bergström, G., Hujainah, F., Ho-Quang, T., Jolak, R., Rukmono, S. A., Nurwidyantoro, A., & Chaudron, M. R. V. (2022) — *Evaluating the Layout Quality of UML Class Diagrams Using Machine Learning*

- **Citation:** *The Journal of Systems & Software*, 192, 111413. DOI: `10.1016/j.jss.2022.111413`.
- **Core Content:** Evaluates 609 expert-labeled diagrams using 18 layout features and machine learning regression, proving that compact element counts, short lines, orthogonal alignment, and minimal crossings strongly govern human comprehension.
- **Relevance to Project:** Guides the visual design of `docs/hr_workflow_model.pdf` and establishes a rigorous empirical benchmark template for **RQ4**.

---

## 2. MDE Tooling, Standards & Regulatory Foundations

### [P-05] Dejanović, I., Vaderna, R., Milosavljević, G., & Vuković, Ž. (2017) — *textX: A Python Tool for Domain-Specific Languages Implementation*

- **Citation:** *Knowledge-Based Systems*, 115, pp. 1–4. DOI: `10.1016/j.knosys.2016.10.023`.
- **Core Content:** Introduces `textX`, an open-source Python DSL tool inspired by Xtext. From a single `.tx` PEG grammar, `textX` generates both a parser and a strongly typed Python runtime metamodel, supporting custom model processors for static validation.
- **Relevance to Project:** Directly justifies selecting `TextX DSL` (`4.85 / 5.00`) as our primary source formalism and implementing our Static Conflict Validator in Python.

### [P-06] Object Management Group (OMG) (2024) — *Decision Model and Notation (DMN) Specification v1.5*

- **Citation:** OMG Official Standard (`https://www.omg.org/spec/DMN/`).
- **Core Content:** Standardizes Decision Requirements Diagrams (DRDs), Decision Tables, hit policies (`UNIQUE`, `PRIORITY`), and FEEL expressions serialized in XML.
- **Relevance to Project:** Ranked #2 (`3.65 / 5.00`) in our evaluation; inspired our tabular rule semantics and priority rules while highlighting why plain-text `.policy` files outperform verbose XML for Git diffs and pure-Python execution.

### [P-07] European Parliament & Council (2003) — *Directive 2003/88/EC Concerning Certain Aspects of the Organisation of Working Time*

- **Citation:** Official Journal of the European Union, L 299, pp. 9–19 (`http://data.europa.eu/eli/dir/2003/88/oj`).
- **Core Content:** Defines minimum statutory working-time protections: **Article 3** (minimum 11 consecutive hours daily rest), **Article 4** (rest break if shift > 6h), **Article 6** (48h max average weekly hours), and **Articles 8–9** (8h night work cap and medical fitness).
- **Relevance to Project:** Provides the exact quantitative thresholds for `FAM-01` (`WR-01`–`WR-03`) and `FAM-04` (`HS-01`–`HS-03`).

### [P-08] Van den Bergh, J., Beliën, J., De Bruecker, P., Demeulemeester, E., & De Boeck, L. (2013) — *Personnel Scheduling: A Literature Review*

- **Citation:** *European Journal of Operational Research*, 226(3), pp. 367–385. DOI: `10.1016/j.ejor.2012.11.029`.
- **Core Content:** Foundational taxonomy of 300+ personnel scheduling papers classifying hard operational/legal constraints versus soft preference, fairness, and travel/energy objectives.
- **Relevance to Project:** Complements Böðvarsdóttir & Stidsen (2026) in grounding our 5 HR constraint families (`FAM-01` to `FAM-05`).

---

## 3. Business Rule Engines, Formal Verification & MDE Surveys

### [P-09] Kotamarthi, S., et al. (2015) — *Business Process and Rule Integration Using BPMN and Drools*

- **Citation:** *IEEE International Conference on Engineering of Complex Computer Systems (ICECCS)*. DOI: `10.1109/ICECCS.2015.22`.
- **Core Content:** Evaluates decoupling business rules from BPMN workflows using Drools DRL on the JVM.
- **Relevance to Project:** Validates decoupling policies from workflows while showing the JVM/Rete overhead avoided by our lightweight Python `textX` interpreter.

### [P-10] Wang, H., et al. (2023) — *Formal Verification of SysML State Machines Using UPPAAL*

- **Citation:** *Journal of Systems and Software*, 111642. DOI: `10.1016/j.jss.2023.111642`.
- **Core Content:** Transforms SysML state machines into UPPAAL timed automata for exhaustive TCTL model checking.
- **Relevance to Project:** Demonstrates why timed-automata model checking suffers from state-space explosion and lacks weighted sustainability ranking or JSON decision traces.

### [P-11] Duangmalai, P., & Dechsupa, C. (2023) — *Automated Verification of UML Sequence Diagrams Using Timed Automata*

- **Citation:** *IEEE Access*. DOI: `10.1109/ACCESS.2023.3265412`.
- **Core Content:** Transforms UML sequence diagrams into UPPAAL timed automata to verify message-passing guards.
- **Relevance to Project:** Confirms that UML behavioral diagrams are suited for interaction protocols rather than declarative multi-criteria HR policies (`2.13`–`2.48 / 5.00`).

### [P-12] da Silva, A. R. (2015) — *Model-Driven Engineering: A Survey Supported by the Unified Conceptual Model*

- **Citation:** *Computer Languages, Systems & Structures*, 43, pp. 139–155. DOI: `10.1016/j.cl.2015.06.001`.
- **Core Content:** Establishes a unified MDE conceptual model distinguishing metamodels, abstract/concrete syntax, static well-formedness validation, and operational vs. translational semantics.
- **Relevance to Project:** Anchors our MDE terminology and architectural framing across `docs/problem_statement.md` and `docs/domain_glossary.md`.
