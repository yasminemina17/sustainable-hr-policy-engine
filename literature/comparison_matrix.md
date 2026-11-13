# Literature Comparison Matrix (Team 1)

| Study / Source | Policy Decoupling (DSL / MDE) | Hard vs. Soft Constraints | Work, Competency & Health Rules | Sustainability & Ergonomic Proxies | Explainability (JSON Decision Trace) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EU Directive 2003/88/EC (2003)** | No (Legal Text) | Hard Statutory Limits Only | Yes (Work/Rest, Night Health, Leave) | Partial (Worker Health Protection) | No |
| **Van den Bergh et al. (2013)** | No (OR / Math Formulations) | Yes (Hard vs. Soft Taxonomies) | Yes (Comprehensive HR Survey) | Yes (Balance, Travel, Ergonomics) | No |
| **Kotamarthi et al. (2015)** | Yes (BPMN + Drools + ATL) | Functional vs. Non-Functional KPIs | Partial (Generic Business Processes) | No | Partial (CEP Dashboard) |
| **da Silva (2015)** | Yes (MDE / DSL Conceptual Model) | Structural vs. Operational Semantics | No (Domain-Independent Survey) | No | No |
| **Chabbat et al. (2020)** | Yes (UML MARTE $\rightarrow$ DTPN/daTA) | Hard Real-Time Bounds Only | Partial (Resource Usage Duration) | No | No (Zone/Region Graphs) |
| **Götz et al. (2021)** | Yes (SLR on MTLs vs. GPLs) | No (Transformation Meta-Study) | No | No | No |
| **Wang et al. (2023)** | Yes (SysML STM $\rightarrow$ UPPAAL) | Hard Temporal Guards Only | No | No | No (TCTL Counter-Examples) |
| **Duangmalai & Dechsupa (2023)** | Yes (UML SD $\rightarrow$ UPPAAL) | Hard Guard Conditions Only | No | No | No (CTL Verification) |
| **Our Proposed Engine (Team 1)** | **Yes (Python / TextX DSL)** | **Yes (Strict 2-Tier Hierarchy)** | **Yes (5 HR Families Covered)** | **Yes (Energy, Commute & Fairness)** | **Yes (Structured JSON Trace)** |

## Summary of the Research Gap
While existing studies address either mathematical workforce scheduling (Van den Bergh et al., 2013), statutory working-time regulations (Directive 2003/88/EC), or heavyweight behavioral verification via M2M transformations (Chabbat et al., 2020; Wang et al., 2023; Duangmalai & Dechsupa, 2023), they either hardcode rules into complex solvers or rely on heavy toolchains (Kotamarthi et al., 2015; Götz et al., 2021) that lack integrated sustainability scoring and human-readable decision traces. Guided by MDE language design principles (da Silva, 2015), our proposed **TextX-based Sustainable HR Policy Engine** bridges this gap by unifying all five HR constraint families under a lightweight, directly interpretable DSL that enforces hard legal/operational boundaries first and ranks feasible assignments by weighted sustainability preferences with full JSON explainability.