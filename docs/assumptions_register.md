# Assumptions Register and Open Questions (SC-01 and SC-02)

| ID | Category | Assumption | Impact |
| :-- | :-- | :-- | :-- |
| ASM-01 | Legal | The rules are illustrative organizational policies, not statutory compliance rules. National labor law is not modelled. | Keeps the focus on policy modelling and executable representation. |
| ASM-02 | Time | SC-01 uses calendar days. SC-02 uses discrete hours within a simplified scheduling horizon, without time zones. | Simplifies C01, C04, C05, C07. |
| ASM-03 | Organization | Every employee has exactly one line manager (`manager_id`). | Needed by C02. |
| ASM-04 | Data | Request, employee, shift, room and certification data are available and structured before evaluation. | Data collection (HRIS) is out of scope. |
| ASM-05 | SC-01 parameters | `deadline_days = 5`, leave type ANNUAL only, balance counted in days. These values are hypothetical. | Used by C03 and C04. To be confirmed. |
| ASM-06 | Constraint hierarchy | Tier 1 HARD constraints take absolute precedence. Tier 2 SOFT preferences only rank candidates that passed Tier 1. SC-01 uses only HARD constraints; SC-02 uses both tiers. | Guarantees validity before optimizing. Replaces the earlier "HARD only" version. |
| ASM-07 | Day counting | `days(r)` counts calendar days inclusive of start and end; public holidays and weekends are ignored. | Simplifies C03. |
| ASM-08 | Final decision | The HR Officer records the final decision after the manager's decision; no override is modelled. | Pending UQ-01. |
| ASM-09 | SC-02 parameters | `min_rest_hours = 11`, `max_night_shift_hours = 8`, NIGHT = 22:00–06:00, eco `weight = 0.35`, `occupancy_trigger = 0.50`. These values are hypothetical. | Used by C05, C07, C08. To be confirmed. |
| ASM-10 | Sustainability data | Eco tier and building occupancy are static, pre-estimated proxies, not real-time sensor data. | Allows deterministic ranking. |
| ASM-11 | SC-02 scope | The engine evaluates and ranks candidate assignments proposed by the Planner. It does not generate a full roster. | Avoids building an optimization solver. |

## Unresolved questions

| ID | Question | Affects |
| :-- | :-- | :-- |
| UQ-01 | Can the HR Officer override the manager's decision? | C01, ASM-08 |
| UQ-02 | What happens if the manager never decides, beyond the OVERDUE flag? | C04 |
| UQ-03 | How is a request approved when the employee has no line manager? | C02, ASM-03 |
| UQ-04 | **Resolved on 2026-12-23:** two-scenario scope (SC-01 and SC-02). Confirm with the supervisor at the next meeting. | Scope |
| UQ-05 | Do the hypothetical parameters (ASM-05, ASM-09) match a real or supervisor-provided policy? | C03, C04, C05, C07, C08 |
| UQ-06 | Does an approved leave in SC-01 make the employee unavailable in SC-02 (corrected former CON-02)? | Cross-scenario link |
| UQ-07 | Should FAM-08 use eco-zone consolidation (current C08), weekend-shift fairness, or both? | C08 |
| UQ-08 | Who owns room capacity and eco-zone data (a Facility Manager actor)? | C06, C08 |