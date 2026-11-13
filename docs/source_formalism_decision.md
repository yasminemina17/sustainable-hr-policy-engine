# Source Formalism Evaluation and Architectural Decision Record

## 1. Executive Summary
To establish a rigorous Model-Driven Engineering (MDE) pipeline for the **Executable Sustainable HR Policy Engine**, we evaluated five candidate modeling formalisms against the seven weighted criteria defined in the Month 1 Gate specification:
1. **BPMN 2.0** (Business Process Model and Notation)
2. **UML Activity Diagrams** (with MARTE/Sequence extensions)
3. **UML / SysML State Machines**
4. **DMN / Decision Tables** (Decision Model and Notation)
5. **Controlled Textual Rule DSL** (implemented via Python/TextX, inspired by DMN logic)

Based on theoretical foundations in MDE (da Silva, 2015), empirical evidence on transformation languages (Götz et al., 2021), and formal verification studies (Chabbat et al., 2020; Wang et al., 2023; Duangmalai & Dechsupa, 2023), we select a **Hybrid DMN-Inspired Controlled Textual DSL (TextX)** as our primary executable source formalism, complemented by a high-level **BPMN** diagram solely for contextualizing the overall HR workflow.

---

## 2. Weighted Formalism Comparison Matrix

Scores are assigned on a scale from **1 (Very Poor)** to **5 (Excellent)**. Weighted totals are computed out of **5.00**.

| Evaluation Criterion | Weight | 1. BPMN 2.0 | 2. UML Activity / Sequence (MARTE) | 3. UML / SysML State Machine | 4. DMN / Decision Tables | 5. Controlled Textual Rule DSL (TextX) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Expressiveness for HR assignment rules** | **20%** | 2 (0.40) | 2 (0.40) | 2 (0.40) | 4 (0.80) | **5 (1.00)** |
| **2. Readability for HR / non-programmer users** | **15%** | 4 (0.60) | 3 (0.45) | 2 (0.30) | **5 (0.75)** | 4 (0.60) |
| **3. Ease of formalization / metamodeling** | **15%** | 3 (0.45) | 3 (0.45) | 4 (0.60) | 4 (0.60) | **5 (0.75)** |
| **4. Ease of automatic transformation to executable rules** | **20%** | 2 (0.40) | 2 (0.40) | 3 (0.60) | 4 (0.80) | **5 (1.00)** |
| **5. Support for both hard and soft constraints** | **10%** | 1 (0.10) | 1 (0.10) | 1 (0.10) | 3 (0.30) | **5 (0.50)** |
| **6. Tool availability / openness / file format simplicity** | **10%** | 3 (0.30) | 2 (0.20) | 2 (0.20) | 4 (0.40) | **5 (0.50)** |
| **7. Suitability for generating explanation traces** | **10%** | 2 (0.20) | 2 (0.20) | 2 (0.20) | 4 (0.40) | **5 (0.50)** |
| **Weighted Total Score (out of 5.00)** | **100%** | **2.45 / 5.00** | **2.20 / 5.00** | **2.40 / 5.00** | **4.05 / 5.00** | **4.85 / 5.00** |

---

## 3. Evidence-Based Critique of Candidate Formalisms

### 3.1 Why Process & Behavioral Diagrams (BPMN, UML Activity/Sequence, State Machines) Are Insufficient as Primary Rule Sources
1. **Inability to Express Multi-Attribute Decision Logic Concisely:** As established by **da Silva (2015, Section 3.2)**, graphical notations are effective for illustrating spatial or temporal control flows, but they scale poorly for large models and are *"poorly applicable to write or visualize logical expressions or complex actions; for such, textual or tabular notations tend to be more appropriate."*
2. **Separation of Flow Logic and Business Rules:** **Kotamarthi et al. (2015)** demonstrate that embedding business compliance rules inside BPMN/BPEL process flows causes severe maintenance rigidity; their MDBPCM framework explicitly separates BPMN flow models from a dedicated rule modeller (Drools) to achieve runtime adaptability (RQ1 & RQ2).
3. **Heavyweight Formal Verification Overhead:** Studies translating behavioral UML/SysML diagrams into formal verification engines—such as **Chabbat et al. (2020)** (translating UML MARTE Sequence Diagrams to DTPN and daTA), **Wang et al. (2023)** (transforming SysML State Machines to UPPAAL via ATL), and **Duangmalai & Dechsupa (2023)** (mapping Sequence Diagrams to UPPAAL)—focus on real-time concurrency, message ordering, and deadlock detection. However, they suffer from state-space/clock explosion (Chabbat et al., 2020), lack native time/preference constructs in standard diagrams (Duangmalai & Dechsupa, 2023), and cannot natively compute weighted multi-objective soft scores for HR sustainability.

### 3.2 Why Dedicated M2M Transformation Chains (e.g., ATL/QVT) Are Avoided
In their Systematic Literature Review of 58 publications, **Götz, Tichy, & Groner (2021)** reveal that external Model-to-Model (M2M) transformation languages (such as ATL and QVT) suffer from severe limitations in **debugging support**, **tool maturity**, **steep learning curves**, and **ecosystem maintainability**, with empirical studies (e.g., Hebig et al., 2018) showing no statistically significant productivity advantage over modern host languages.

### 3.3 Justification of Our Selected Architecture: Controlled Textual DSL (TextX) + DMN Decision Semantics
By adopting a **Controlled Textual DSL implemented in Python/TextX** with **DMN-inspired hit policies and priority semantics**:
* **Direct Metamodel-to-AST Parsing:** TextX automatically constructs the metamodel (Abstract Syntax) and parses policy files directly into Python objects without fragile XMI/ATL intermediate transformations (da Silva, 2015; Götz et al., 2021).
* **Native Hard vs. Soft Hierarchy:** Unlike standard DMN tables—which struggle with multi-entity optimization unless extended—our DSL explicitly separates `hard_constraint` blocks (eligibility filtering) from `soft_preference` blocks (weighted sustainability scoring), directly addressing the multi-objective requirements identified by **Van den Bergh et al. (2013)**.
* **Human-Readable Explainability:** Every rule evaluation directly emits a structured JSON Decision Trace explaining exact attribute values, violated legal articles, or soft-score contributions.

## 4. Acknowledged Limitations of the Selected Formalism
1. **Authoring Curve for Non-Technical Users:** While the controlled textual syntax uses natural keywords (`rule`, `when`, `require`, `prefer`, `weight`), non-programmer HR managers may still prefer a tabular view. We mitigate this by keeping our DSL one-to-one mappable to a DMN decision table representation.
2. **Scope Bound to Deterministic Evaluation & Heuristic Ranking:** Our interpreter evaluates and ranks candidate assignments deterministically rather than solving large-scale NP-hard combinatorial rosters across thousands of employees (which would require MILP/Branch-and-Price solvers as reviewed in Van den Bergh et al., 2013).