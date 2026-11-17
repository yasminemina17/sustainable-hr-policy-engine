# Literature Review Notes: Executable Sustainable HR Policy Engine (Team 1)

## Document 1: Directive 2003/88/EC (Working Time Directive)
* **Authors & Year:** European Parliament & Council (2003)
* **Venue / Source:** Official Journal of the European Union (L 299/9)
* **Core Focus:** Statutory working time, daily/weekly rest intervals, night work health protections, and paid annual leave.
* **Methodology / Approach:** Codifies minimum binding health and safety requirements for work organization across EU Member States.
* **Key Findings:** Establishes clear quantitative thresholds: minimum 11 consecutive hours of daily rest (Art. 3), rest break after 6 hours of work (Art. 4), 24h+11h weekly rest (Art. 5), 48-hour average weekly maximum (Art. 6), 4 weeks paid annual leave (Art. 7), and an 8-hour limit on hazardous/straining night work (Art. 8).
* **Limitations / Research Gap:** Written in natural legal prose with complex sector derogations (Art. 17–22); not directly machine-executable without formalization into a rule engine.
* **Relevance to Our Project (Team 1):** Provides the authoritative legal rules and numeric thresholds for our Hard Constraints in Families 1, 3, and 4 (`WR-01`, `HS-01`, `CA-01`).

## Paper 1: Personnel scheduling: A literature review
* **Authors & Year:** Van den Bergh, J., Beliën, J., De Bruecker, P., Demeulemeester, E., & De Boeck, L. (2013)
* **Venue / Journal:** European Journal of Operational Research (Vol. 226, pp. 367–385)
* **Core Focus:** Comprehensive classification of 291 workforce and personnel scheduling studies.
* **Methodology / Approach:** Systematic multi-perspective taxonomy categorizing contract types, hard vs. soft constraints, mathematical/heuristic solvers, and operational uncertainty.
* **Key Findings:** Demonstrates that real-world HR scheduling requires separating strict Hard Constraints (coverage, mandatory skills, legal rest/hours) from weighted Soft Constraints (workload balance/fairness, employee preferences, ergonomic rotation, and travel/energy costs).
* **Limitations / Research Gap:** Highlights that most mathematical optimization models fail to reach practical enterprise deployment because rules are hardcoded into solvers and lack human-readable explanations.
* **Relevance to Our Project (Team 1):** Directly grounds our two-tier engine semantics (Hard Constraint eligibility filtering followed by Soft Preference weighted ranking) and our 5 constraint families.

## Paper 2: A Framework towards Model Driven Business Process Compliance and Monitoring
* **Authors & Year:** Kotamarthi, K., Wang, X., Grossmann, G., Sheng, Q. Z., & Indrakanti, S. (2015)
* **Venue / Journal:** IEEE 19th International Enterprise Distributed Object Computing Workshop (EDOCW)
* **Core Focus:** Separating business process flow logic from compliance business rules in Model-Driven Engineering.
* **Methodology / Approach:** Models workflows in BPMN and compliance rules in Drools, transforming them via ATL into WS-BPEL processes monitored by a Complex Event Processing (Esper) engine.
* **Key Findings:** Proves that separating business rules from core process logic (Separation of Concerns) enables runtime rule updates without redeploying the underlying application.
* **Limitations / Research Gap:** Relies on a heavyweight enterprise stack (BPMN + ATL + BPEL + SOAP Web Services + Drools + Esper) and lacks support for soft-preference ranking or lightweight JSON decision traces.
* **Relevance to Our Project (Team 1):** Validates our core architectural motivation (decoupling HR policies from application code) while motivating a much lighter Python/TextX interpreter.

## Paper 3: Model-driven engineering: A survey supported by the unified conceptual model
* **Authors & Year:** da Silva, A. R. (2015)
* **Venue / Journal:** Computer Languages, Systems & Structures (Elsevier, Vol. 43, pp. 139–155)
* **Core Focus:** Foundational MDE concepts (System, Model, Metamodel, Abstract/Concrete Syntax, Semantics, M2M/M2T, GPML vs. DSL).
* **Methodology / Approach:** Proposes a unified UML-based conceptual model and compares general-purpose modeling languages (UML, BPMN) against domain-specific languages (DSLs).
* **Key Findings:** Establishes that graphical notations scale poorly and are ill-suited for expressing complex logical rules, whereas textual and tabular DSLs offer superior writability, readability, and direct model interpretation.
* **Limitations / Research Gap:** Conceptual MDE survey; does not provide a concrete domain grammar or policy evaluation engine for HR scheduling.
* **Relevance to Our Project (Team 1):** Provides the theoretical MDE justification for choosing a Controlled Textual DSL (TextX) over graphical UML/BPMN diagrams as our primary rule source.

## Paper 4: Formal Verification of UML MARTE Specifications Based on a True Concurrency Real Time Model
* **Authors & Year:** Chabbat, N., Saidouni, D. E., Boukharrou, R., & Ghanemi, S. (2020)
* **Venue / Journal:** Computing and Informatics (Vol. 39, pp. 1022–1060)
* **Core Focus:** Formal verification of real-time UML Sequence Diagrams annotated with the MARTE profile.
* **Methodology / Approach:** Defines inductive translation rules mapping MARTE sequence diagrams to Time Petri Nets with Action Duration (DTPN) and Durational Action Timed Automata (daTA).
* **Key Findings:** Captures true concurrency and action durations while mitigating clock explosion during model checking.
* **Limitations / Research Gap:** Heavy mathematical formalisms geared toward embedded real-time hardware/software systems; overly complex for HR managers and lacks soft multi-criteria optimization.
* **Relevance to Our Project (Team 1):** Demonstrates why UML Sequence Diagrams + MARTE are unsuitable as a primary authoring formalism for HR assignment policies.

## Paper 5: Claimed advantages and disadvantages of (dedicated) model transformation languages: a systematic literature review
* **Authors & Year:** Götz, S., Tichy, M., & Groner, R. (2021)
* **Venue / Journal:** Software and Systems Modeling (SoSyM, Springer, Vol. 20, pp. 469–503)
* **Core Focus:** Empirical evaluation of dedicated Model Transformation Languages (MTLs like ATL, QVT) vs. General-Purpose Languages (GPLs).
* **Methodology / Approach:** Systematic Literature Review (SLR) of 58 publications analyzing 127 claims across 15 quality categories.
* **Key Findings:** Reveals that ~77% of MTL superiority claims lack empirical backing, and dedicated MTLs suffer from poor debugging support, steep learning curves, and immature tooling compared to host GPLs.
* **Limitations / Research Gap:** Focuses on M2M transformation tools rather than domain-specific policy engines.
* **Relevance to Our Project (Team 1):** Justifies avoiding complex external M2M transformation chains (ATL/QVT) in favor of direct AST interpretation in Python using TextX.

## Paper 6: A Tool for Transforming SysML State Machine into Uppaal Automatically
* **Authors & Year:** Wang, S., Shi, J., Huang, Y., & Yang, Y. (2023)
* **Venue / Journal:** IEEE International Conference on Systems, Man, and Cybernetics (SMC 2023)
* **Core Focus:** Automated transformation of SysML State Machines into UPPAAL Timed Automata for temporal verification.
* **Methodology / Approach:** Builds an ATL-based transformation tool (STMTU) mapping state machine regions, states, and relative/absolute time triggers into UPPAAL templates.
* **Key Findings:** Enables early formal verification of safety and temporal reachability properties using TCTL.
* **Limitations / Research Gap:** Designed for single-entity state lifecycles and requires manual template instantiation; cannot express multi-attribute HR filtering or weighted sustainability preferences.
* **Relevance to Our Project (Team 1):** Supports our comparative evaluation showing why State Machines rank lower (3.03/5.00) for declarative HR rule specification.

## Paper 7: Transforming of the Sequence Diagram into Time-Automata Network
* **Authors & Year:** Duangmalai, S., & Dechsupa, C. (2023)
* **Venue / Journal:** Proceedings of the International MultiConference of Engineers and Computer Scientists (IMECS 2023)
* **Core Focus:** Automated mapping of UML Sequence Diagrams into UPPAAL Timed Automata networks.
* **Methodology / Approach:** Extracts sequence diagram elements from Draw.io XML and applies 11 mapping rules to verify message ordering and deadlock freedom.
* **Key Findings:** Detects unreachable branches and message-order violations in interaction models.
* **Limitations / Research Gap:** Authors explicitly conclude that standard Sequence Diagrams lack native time semantics and require manual post-transformation clock adjustments.
* **Relevance to Our Project (Team 1):** Reinforces our decision to reject UML Sequence Diagrams as the primary source formalism for time-constrained HR rules.

## Paper 8: textX: A Python tool for Domain-Specific Languages Implementation
- **Authors & Year:** Dejanović, I., Vaderna, R., Milosavljević, G., & Vuković, Ž. (2016)
- **Venue / Journal:** Knowledge-Based Systems (Elsevier)
- **Core Focus:** Lightweight external DSL implementation in Python using an Arpeggio PEG parser and runtime metamodel inference.
- **Key Findings:** Generates both a parser and a typed Python metamodel from a single `.tx` grammar without heavy Java/IDE dependencies (like Xtext or Eclipse MPS).
- **Limitations / Research Gap:** Provides the DSL parsing infrastructure only; domain-specific static conflict detection, hard/soft ranking, and JSON decision traces must be built on top of it.
- **Relevance to Our Project (Team 1):** Selected as our primary source formalism (`4.85/5.00` in our comparison matrix) to parse HR policies and run custom Python validation.

## Document 2: OMG Standard for Decision Model and Notation (DMN)
- **Authors & Year:** Object Management Group (OMG, 2016 / Spec 1.5–1.7)
- **Venue / Source:** OMG Official Standard & Specification (`omg.org/dmn`)
- **Core Focus:** Separating organizational decision logic from business processes using Decision Requirements Diagrams (DRDs), Decision Tables, and FEEL expressions.
- **Key Findings:** Demonstrates how tabular rules and hit policies make business logic transparent and readable for non-developers.
- **Limitations / Research Gap:** Uses verbose XML serialization (noisy Git diffs) and relies mostly on JVM tooling rather than native Python.
- **Relevance to Our Project (Team 1):** Scored second (`4.00/5.00`); inspired our structured rule-table logic inside a cleaner `textX` syntax.