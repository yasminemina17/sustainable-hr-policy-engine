# Architectural Decision Record: Source Formalism & Gap Analysis

## 1. Decision Summary
After evaluating five candidate modeling formalisms against the 7 weighted criteria in `docs/formalism_comparison_matrix.xlsx`, **Team 1 selected a Dedicated Textual DSL implemented with `TextX` (`4.85 / 5.00`)** as the primary source representation for the Executable Sustainable HR Policy Engine.

- **Primary Source Formalism:** Controlled Textual DSL (`.tx` grammar + `.policy` rule files).
- **Complementary Workflow Notation:** High-level BPMN-style process diagram (`docs/hr_workflow_model.pdf`) used strictly to document the end-to-end execution pipeline, not as an executable input.
- **Target Execution Engine:** Pure Python 3 static conflict validator and deterministic two-tier policy interpreter (`pytest`-verified).

---

## 2. Weighted Comparison Summary (`formalism_comparison_matrix.xlsx`)

| Candidate Formalism | Weighted Score (`/5.00`) | Decision & Rationale |
| :--- | :---: | :--- |
| **Dedicated Textual DSL (`textX`)** | **4.85** | **Selected:** Generates parser and typed Python metamodel directly from a single `.tx` grammar; covers all 15 Hard/Soft rules; clean Git diffs. |
| **OMG DMN (XML / FEEL)** | **4.00** | Strong decision-table semantics, but verbose XML interchange format and heavy JVM/Java runtime dependencies. |
| **BPMN 2.0** | **3.03** | Effective for high-level control flow (retained for overview diagram), but awkward for arithmetic thresholds and weighted soft scoring. |
| **UML Activity Diagrams** | **2.95** | Lacks concise textual syntax and native constructs for weighted multi-criteria candidate ranking (da Silva, 2015). |
| **UML State Machines** | **2.95** | Well-suited for object lifecycles (Chabbat et al., 2020; Wang et al., 2023), but ill-suited for stateless candidate filtering and ranking. |

---

## 3. Technical Justification
1. **Complete Coverage of All 15 Expanded Rules (`25%` weight):** Unlike graphical control-flow notations (BPMN, UML Activity), a custom `textX` grammar natively expresses both binary hard constraints (`FAM-01` to `FAM-04`) and weighted soft sustainability/fairness preferences (`FAM-05`).
2. **Single-Source Metamodel & Typing (`20%` + `15%` weights):** From a single `.tx` grammar file, `textX` generates an Arpeggio PEG parser and instantiates a strongly typed Python object graph in memory (Dejanović et al., 2016, Section 2).
3. **Direct Python Execution Without Heavy M2M Chains (`15%` + `10%` weights):** Empirical MDE studies show that dedicated transformation languages such as ATL or QVT introduce steep learning curves and debugging overhead compared to general-purpose host languages (Götz et al., 2021, Section 4). Similarly, multi-tool stacks like BPMN + ATL + Drools (Kotamarthi et al., 2015) add unnecessary deployment complexity for a lightweight prototype. `textX` lets us validate and interpret the AST directly in Python.
4. **Git-Friendly Policy Evolution (`5%` weight):** Plain-text `.policy` files yield human-readable, line-by-line Git diffs when HR rules evolve (`RQ3`), avoiding noisy XML merge conflicts.

---

## 4. Supported vs. Excluded DSL Constructs
- **Supported:** Typed `HARD` and `SOFT` rule declarations, numeric thresholds with explicit units (`hours`, `minutes`, `points`), relational operators (`<=`, `>=`, `==`, `!=`), set membership (`in`, `subset_of`), soft preference weights (`0.0` to `1.0`), and cross-references between `Employee`, `Shift`, `Room`, and `ExceptionRequest`.
- **Excluded:** Imperative loops, recursion, external SQL/HTTP calls inside rules, stochastic solvers, and NP-hard global optimization variables.

---

## 5. Gap Analysis Around the Selected Formalism (`TextX DSL`)
Once `TextX DSL` was selected and validated against our 15 expanded rules, we conducted a focused Gap Analysis to distinguish what `textX` provides out of the box versus what our M2 prototype must engineer on top of it:

| Dimension | Existing Capability (`textX` / Literature) | Identified Gap | Engine Engineering Solution |
| :--- | :--- | :--- | :--- |
| **1. Domain Metamodel** | `textX` is a domain-agnostic DSL workbench (Dejanović et al., 2016). | No built-in vocabulary for HR shifts, rest intervals, room capacities, or energy ratings. | Author `grammar/hr_policy.tx` defining typed domain entities mapped to `FAM-01`–`FAM-05` (`RQ1`). |
| **2. Semantic Conflict Detection** | `textX` verifies syntax and cross-references, not logical consistency. | A syntactically valid `.policy` file can contain contradictory thresholds (e.g., `min_rest > 24h` or `weekly_cap < daily_cap`). | Implement a Python **Static Validator** (via `textX` model processors) that rejects contradictory rules pre-execution (`RQ2`). |
| **3. Two-Tier Hard/Soft Semantics** | OR solvers handle hard/soft rules in math models (Van den Bergh et al., 2013), whereas `textX` only builds an AST. | `textX` has no built-in execution engine to filter hard violations first and rank valid candidates by soft weights second. | Build a deterministic **Two-Tier Python Interpreter**: Tier 1 eliminates hard violations; Tier 2 ranks survivors by weighted soft scores (`RQ2`). |
| **4. Explainable Decision Trace** | Traditional scheduling algorithms behave as opaque black boxes (Ernst et al., 2004). | HR officers need auditable explanations of why an assignment was rejected or ranked lower. | Emit a structured **JSON Decision Trace** logging every rule check, violation reason, and soft score contribution (`RQ2`). |