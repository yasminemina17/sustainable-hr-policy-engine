# Source Formalism Decision & Gap Analysis

## 1. Selected Formalism
After evaluating five candidate modeling formalisms against the 7 weighted criteria in `formalism_comparison_matrix.xlsx`, **Team 1 selected a Dedicated Textual DSL implemented with TextX (`4.85 / 5.00`)** as the primary source representation for our HR policy engine.

* **Primary Source Formalism:** Controlled Textual DSL (`.tx` grammar + `.policy` rule files).
* **Complementary Workflow Notation:** High-level BPMN/workflow diagram (`hr_workflow_model.pdf`) used strictly to document the overall execution pipeline, not as an executable input.
* **Target Execution Engine:** Pure Python 3 static validator and deterministic two-tier policy interpreter (`pytest`-verified).

---

## 2. Why TextX DSL Was Selected Over Alternatives
1. **Full Coverage of All 15 Expanded Constraints (`25%` weight):** Unlike BPMN or UML Activity diagrams (which model control flow well but struggle with arithmetic thresholds and weighted soft preferences; da Silva, 2015), a dedicated `textX` grammar directly represents all 5 constraint families (`FAM-01` to `FAM-05`) across 15 concrete rules.
2. **Unambiguous Semantics & Typing (`20%` + `15%` weights):** From a single `.tx` grammar, `textX` automatically generates an Arpeggio PEG parser and a strongly typed Python metamodel in memory (Dejanović et al., 2016).
3. **Direct Python Execution Without Heavy M2M Chains (`15%` + `10%` weights):** Empirical research shows that dedicated model transformation languages (like ATL or QVT) suffer from steep learning curves and debugging overhead compared to host GPLs (Götz et al., 2021). Similarly, multi-tool stacks like BPMN + ATL + Drools (Kotamarthi et al., 2015) are too heavy for a lightweight prototype. `textX` lets us validate and interpret the AST directly in Python.
4. **Git-Friendly Maintainability (`5%` weight):** Plain-text `.policy` files produce clean, line-by-line Git diffs when HR rules evolve (`RQ3`), unlike verbose OMG DMN or UML XMI files.

### Why Other Candidates Were Not Selected
* **OMG DMN (`4.00 / 5.00`):** Very strong for tabular eligibility rules and FEEL expressions, and we borrow its decision-table clarity. However, its XML interchange format is verbose for manual editing/Git diffs, and FEEL engines are primarily Java-based rather than native Python.
* **UML State Machines (`2.95 / 5.00`):** Useful for modeling single-entity state lifecycles (Wang et al., 2023), but awkward for stateless candidate evaluation and weighted sustainability ranking.
* **BPMN 2.0 (`3.03 / 5.00`) & UML Activity Diagrams (`2.95 / 5.00`):** Good for high-level workflow sequence, but graphical diagrams become cluttered when expressing 15 detailed temporal, safety, and multi-criteria preference rules.

---

## 3. Supported vs. Excluded Constructs
To keep our engine simple, reliable, and aligned with Month 1 scope:
* **Supported Constructs:** Typed policy declarations (`HARD` vs. `SOFT`), numeric thresholds and units (`hours`, `minutes`, `points`), comparison operators (`<=`, `>=`, `==`, `!=`), role/capability set checks (`in`), soft preference weights (`0.0` to `1.0`), and cross-references between employees, shifts, and rooms.
* **Excluded Constructs:** General-purpose programming loops, arbitrary recursion, external database queries inside rules, stochastic probability distributions, and NP-hard global solver variables.

---

## 4. Gap Analysis Around the Selected Formalism (`TextX DSL`)
Following Dr. Hariche's methodology, once `TextX DSL` was selected and validated against our 15 expanded constraints (3 per family), we conducted a focused Gap Analysis to identify what `textX` provides out of the box versus what our M2 project must engineer on top of it:

| Dimension | What Exists in Literature / `textX` Out-of-the-Box | Identified Gap | How Our Engine Addresses the Gap |
| :--- | :--- | :--- | :--- |
| **1. Domain Metamodel & Vocabulary** | `textX` is a general-purpose DSL tool (Dejanović et al., 2016) with no built-in HR concepts. | Lack of a compact, typed metamodel uniting work/rest rules, workspace capacities, and energy ratings. | Design `hr_policy.tx` defining typed entities (`Policy`, `HardRule`, `SoftRule`, `Shift`, `Room`) mapped to our 5 families (`RQ1`). |
| **2. Semantic & Conflict Validation** | `textX` checks syntax and reference existence, but does not detect logical contradictions between rules. | A syntactically valid `.policy` file could still contain contradictory thresholds (e.g., `min_rest > 24h` or `max_weekly_hours < max_daily_hours`). | Implement a Python **Static Validator** (using `textX` model processors) that detects domain contradictions before execution (`RQ2`, `RQ4`). |
| **3. Hard vs. Soft Evaluation Semantics** | OR solvers (Van den Bergh et al., 2013) support hard/soft constraints in math equations, whereas `textX` only builds an AST. | No built-in execution engine in `textX` to filter hard violations first and score soft sustainability weights second. | Build a deterministic **Two-Tier Python Interpreter**: Tier 1 filters hard constraints; Tier 2 ranks valid candidates by soft weights (`RQ2`). |
| **4. Explainable Decision Trace** | Traditional scheduling algorithms act as opaque black boxes (Ernst et al., 2004), and `textX` only reports parse errors. | HR officers need human-readable explanations of why a shift/room assignment was rejected or ranked lower. | Emit a structured **JSON Decision Trace** logging every rule check, pass/fail status, and soft score breakdown (`RQ2`). |