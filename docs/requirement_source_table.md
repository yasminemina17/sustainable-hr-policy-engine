# Requirement-to-Constraint Traceability Matrix

## 1. Traceability Overview
This matrix maps each functional and non-functional project requirement (`REQ-*`) to its corresponding representative constraint ID (`WR-*`, `WS-*`, `AU-*`, `HS-*`, `SU-*`) or core engine architectural requirement (`CORE-*`), ensuring full traceability across `docs/constraint_families.md`, `docs/representative_constraints.md`, and `docs/source_formalism_decision.md`.

---

## 2. Requirements Traceability Table

| Req ID | Representative Constraint ID | Constraint Family | Requirement Description | Grounding Source / Literature |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-WR1** | `WR-01` | `FAM-01` (Work & Rest) | Enforce a minimum consecutive daily rest interval (`>= 11.0 hours`) between two scheduled shifts. | EU Directive 2003/88/EC, Art. 3; Van den Bergh et al. (2013, Table 12) |
| **REQ-WR2** | `WR-02`, `WR-03` | `FAM-01` (Work & Rest) | Enforce mandatory in-shift rest breaks (`>= 30 mins` if shift `> 6h`) and weekly working hour caps (`<= 48.0h`). | EU Directive 2003/88/EC, Arts. 4 & 6 |
| **REQ-WS1** | `WS-01`, `WS-03` | `FAM-02` (Workspace) | Prevent exceeding physical room headcount capacity and forbid double-booking a room/slot. | Van den Bergh et al. (2013, Table 7); Ernst et al. (2004, Sec. 2) |
| **REQ-WS2** | `WS-02` | `FAM-02` (Workspace) | Match employee task and accessibility equipment needs against room equipment attributes (`subset_of`). | Van den Bergh et al. (2013, Table 5) |
| **REQ-AU1** | `AU-01`, `AU-02`, `AU-03` | `FAM-03` (Authorization) | Enforce separation of duties on exception approvals (`approver != requester`) and restrict policy activation to `HR_Policy_Admin`. | Kotamarthi et al. (2015, Sec. 2); Schmidt (2006) |
| **REQ-HS1** | `HS-01`, `HS-02`, `HS-03` | `FAM-04` (Health & Safety) | Cap consecutive night shifts (`< 3`), restrict night-shift duration (`<= 8.0h`), and enforce daily ergonomic load caps (`<= 85 pts`). | EU Directive 2003/88/EC, Arts. 8–9; Van den Bergh et al. (2013, Sec. 3.2) |
| **REQ-SU1** | `SU-01`, `SU-02`, `SU-03` | `FAM-05` (Sustainability & Fairness) | Rank valid candidates using weighted soft preferences for energy-efficient zones (`Grade_A`), active floor consolidation, and shift fairness. | Van den Bergh et al. (2013, Tables 9–11) |
| **REQ-ENG1** | `CORE-01` | Engine Architecture (Static Validation) | Parse `.policy` files via a `TextX` grammar and statically reject contradictory rule thresholds before execution (`RQ1`, `RQ2`). | Dejanović et al. (2016, Sec. 2); Schmidt (2006) |
| **REQ-ENG2** | `CORE-02` | Engine Architecture (Two-Tier Execution & Trace) | Filter candidates strictly by Hard Constraints first, rank survivors by Soft Preferences second, and emit an explainable JSON Decision Trace (`RQ2`). | Ernst et al. (2004); Van den Bergh et al. (2013, Sec. 3.2–3.3) |