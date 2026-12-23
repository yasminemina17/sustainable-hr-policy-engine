# Representative Constraints — One per Family (SC-01 and SC-02)

<<<<<<< HEAD
=======
Scenarios: **SC-01** Leave Request Approval (C01–C04), **SC-02** Sustainable Shift & Workspace Allocation (C05–C08).
Source labels: **[SUP]** = supervisor's Month 1 guidance (example of the family). **[HYP]** = explicitly labelled hypothetical assumption (see `assumptions_register.md`). **[REG]** = regulatory reference, to be verified against the official text (see `legal_grounding_note.md`).
Tiers: **HARD** = Tier 1, must hold. **SOFT** = Tier 2, weighted preference used only to rank feasible candidates.

>>>>>>> cf73a00 (Update assumptions register)
## 1. Constraint `CON-01` — Minimum Daily Rest Period (`FAM-01`)

1. **Constraint ID:** `CON-01`
2. **Constraint Name:** Minimum Consecutive Daily Rest
3. **Family:** `FAM-01` (Work & Rest Time)
4. **Tier & Severity:** Tier 1 — `HARD`
5. **Natural-Language Policy Statement:** Every employee must receive at least 11 consecutive hours of rest between the end of one shift and the start of the next shift.
6. **Involved Domain Entities & Attributes:** `Employee.employee_id`, `Shift.end_time` (previous shift), `Shift.start_time` (candidate shift).
7. **Formal Logical Condition:** 
```latex
\[
\text{rest\_hours}(\text{prev\_shift}, \text{next\_shift}) \ge 11.0
\]
```

8. **Parameters & Thresholds:** `min_daily_rest_hours = 11.0` (Source: EU Directive 2003/88/EC, Art. 3).
9. **Exception / Override Policy:** Non-overridable statutory hard rule (`overridable = false`).
10. **Trace Output on Violation:** `{"rule_id": "CON-01", "status": "FAIL", "reason": "Rest interval 9.5h is below mandatory 11.0h threshold."}`

---

## 2. Constraint `CON-02` — Approved Leave Protection (`FAM-02`)

1. **Constraint ID:** `CON-02`
2. **Constraint Name:** Active Leave Assignment Block
3. **Family:** `FAM-02` (Leave & Exception Handling)
4. **Tier & Severity:** Tier 1 — `HARD` (Conditional on `ExceptionRequest`)
5. **Natural-Language Policy Statement:** An employee with an approved leave record covering a shift date must not be assigned to work unless an approved `EMERGENCY_WAIVER` exception exists.
6. **Involved Domain Entities & Attributes:** `Employee.employee_id`, `Shift.date`, `ExceptionRequest.exception_type`, `ExceptionRequest.start_date`, `ExceptionRequest.end_date`, `ExceptionRequest.approved_by`.
7. **Formal Logical Condition:** 
```latex
\[
\neg \exists r \in \text{Exceptions}:
\left(
(r.\text{type} = \text{LEAVE}
\land
\text{Shift.date} \in [r.\text{start}, r.\text{end}])
\lor
\exists w \in \text{Exceptions}:
(w.\text{type} = \text{EMERGENCY\_WAIVER})
\right)
\]
```

8. **Parameters & Thresholds:** `blocking_types = ["LEAVE", "MEDICAL"]`, `waiver_type = "EMERGENCY_WAIVER"`.
9. **Exception / Override Policy:** Overridable only for non-medical `LEAVE` via an authenticated `EMERGENCY_WAIVER`.
10. **Trace Output on Violation:** `{"rule_id": "CON-02", "status": "FAIL", "reason": "Employee has approved LEAVE on 2026-11-18 with no active waiver."}`

---

## 3. Constraint `CON-03` — Eco-Zone Workspace Consolidation (`FAM-03`)

1. **Constraint ID:** `CON-03`
2. **Constraint Name:** Off-Peak Eco-Zone Consolidation Preference
3. **Family:** `FAM-03` (Workspace & Eco-Efficiency)
4. **Tier & Severity:** Tier 2 — `SOFT`
5. **Natural-Language Policy Statement:** When overall building occupancy is below 50%, workspace assignments should prioritize rooms in `ECO_CORE` zones to allow secondary wings to power down HVAC and lighting.
6. **Involved Domain Entities & Attributes:** `Room.room_id`, `Room.eco_tier`, `Room.current_occupancy`, `Room.max_capacity`.
7. **Formal Logical Condition:** 
```latex
\[
\text{score}(\text{CON-03}) =
w_{\text{eco}} \times
\mathbb{I}(\text{Room.eco\_tier} = \text{"ECO\_CORE"})
\]
```

8. **Parameters & Thresholds:** `weight = 0.35`, `building_occupancy_trigger = 0.50`.
9. **Exception / Override Policy:** Soft preference; bypassed automatically if `ECO_CORE` rooms reach `max_capacity`.
10. **Trace Output on Evaluation:** `{"rule_id": "CON-03", "status": "SCORED", "score": 0.35, "reason": "Assigned to ECO_CORE room R-102 during low-occupancy window."}`

---

## 4. Constraint `CON-04` — Night Shift Medical Fitness & Cap (`FAM-04`)

1. **Constraint ID:** `CON-04`
2. **Constraint Name:** Night Work Certification & 8-Hour Limit
3. **Family:** `FAM-04` (Occupational Health & Safety)
4. **Tier & Severity:** Tier 1 — `HARD`
5. **Natural-Language Policy Statement:** Only employees holding a valid night-work medical clearance may be assigned to `NIGHT` shifts, and shift duration must not exceed 8.0 hours.
6. **Involved Domain Entities & Attributes:** `Employee.night_certified`, `Shift.shift_type`, `Shift.duration_hours`.
7. **Formal Logical Condition:** 
```latex
\[
(\text{Shift.shift\_type} \neq \text{"NIGHT"})
\lor
(\text{Employee.night\_certified} = \text{True}
\land
\text{Shift.duration} \ldots)
\]
```

8. **Parameters & Thresholds:** `max_night_shift_hours = 8.0` (Source: EU Directive 2003/88/EC, Art. 8).
9. **Exception / Override Policy:** Non-overridable occupational health rule (`overridable = false`).
10. **Trace Output on Violation:** `{"rule_id": "CON-04", "status": "FAIL", "reason": "Employee lacks valid night_certified medical clearance."}`

---
---

## C05 — Minimum Daily Rest (FAM-05)

<<<<<<< HEAD
1. **Constraint ID:** `CON-05`
2. **Constraint Name:** Weekend Shift Fairness Preference
3. **Family:** `FAM-05` (Workload Equity & Commute Sustainability)
4. **Tier & Severity:** Tier 2 — `SOFT`
5. **Natural-Language Policy Statement:** Weekend shifts should be preferentially assigned to eligible employees whose cumulative monthly weekend shift count is at or below the team median.
6. **Involved Domain Entities & Attributes:** `Employee.employee_id`, `Shift.shift_type`, `Employee.monthly_weekend_shifts`, `Team.median_weekend_shifts`.
7. **Formal Logical Condition:** 
```latex
\[
\text{score}(\text{CON-05}) =
w_{\text{fair}} \times
\max\left(0,\,
1 -
\frac{\max(0, \text{emp\_wknd} - \text{team\_median})}
{\text{max\_tolerance}}
\right)
\]
```

8. **Parameters & Thresholds:** `weight = 0.40`, `max_tolerance = 2`.
9. **Exception / Override Policy:** Soft preference; yields to all Tier 1 hard staffing requirements.
10. **Trace Output on Evaluation:** `{"rule_id": "CON-05", "status": "SCORED", "score": 0.40, "reason": "Employee weekend count (1) is below team median (2)."}`
=======
1. **Constraint ID and name:** C05 – Minimum Daily Rest
2. **Family:** FAM-05 Work & Rest Time (Tier 1, HARD)
3. **HR scenario:** SC-02, step "engine checks a proposed shift assignment".
4. **Informal business description:** An employee assigned to a new shift must have rested for at least the minimum number of consecutive hours since the end of their previous shift.
5. **Actors and relevant data:** Actors: Shift Planner, Employee, Policy Engine. Data: `Shift.end_time` (previous shift), `Shift.start_time` (proposed shift), parameter `min_rest_hours`.
6. **Preconditions:** The employee has a previous shift in the scheduling horizon; times are discrete hours (ASM-02).
7. **Expected behavior or outcome:** The assignment is feasible only if the rest interval is at least `min_rest_hours`. Otherwise the candidate is rejected and the trace names the measured interval.
8. **Invalid or exceptional case:** Rest of 9.5 hours between two shifts; overlapping shifts (negative rest); no previous shift (rule trivially satisfied).
9. **Classification:** Temporal (interval) and decision-oriented; Tier 1 HARD.
10. **Source or justification:** [REG] Directive 2003/88/EC Art. 3 sets 11 consecutive hours of daily rest per 24-hour period (verify on EUR-Lex). Applying it between two consecutive shifts and `min_rest_hours = 11` as a project parameter are [HYP] (ASM-01, ASM-09).

**Formal condition:** rest(prev, next) = next.start_time − prev.end_time ≥ min_rest_hours.

**Violation detection:** Compute the gap between each assignment and the employee's previous shift. A gap below the threshold is a violation.

---

## C06 — Room Capacity Limit (FAM-06)

1. **Constraint ID and name:** C06 – Room Capacity Limit
2. **Family:** FAM-06 Workspace Capacity (Tier 1, HARD)
3. **HR scenario:** SC-02, step "engine checks the proposed room".
4. **Informal business description:** The number of employees assigned to a room in a time slot must never exceed the room's maximum capacity.
5. **Actors and relevant data:** Actors: Shift Planner, Policy Engine; Facility Manager is a candidate data owner (UQ-08). Data: `Room.max_capacity`, assignments already made for the room and slot.
6. **Preconditions:** Room capacities are defined and assignments for the slot are known (ASM-04).
7. **Expected behavior or outcome:** The assignment is feasible only if the number of already assigned employees plus one does not exceed `max_capacity`. Otherwise the candidate is rejected and the trace names the room and its count.
8. **Invalid or exceptional case:** The room is already full; a room with capacity 0 (closed); the same employee assigned twice to the same room and slot.
9. **Classification:** Decision-oriented (resource limit); Tier 1 HARD.
10. **Source or justification:** [HYP] The capacity limit is a project assumption based on physical safety. No external source is cited yet; Section 02 should search for one.

**Formal condition:** count(assignments(room, slot)) + 1 ≤ room.max_capacity.

**Violation detection:** Count the assignments per room and slot. A count above `max_capacity` is a violation.

---

## C07 — Night Shift Fitness and Duration (FAM-07)

1. **Constraint ID and name:** C07 – Night Shift Fitness and Duration
2. **Family:** FAM-07 Occupational Health & Safety (Tier 1, HARD)
3. **HR scenario:** SC-02, step "engine checks night-shift eligibility".
4. **Informal business description:** Only employees with a valid night-work health clearance may be assigned to a night shift, and a night shift must not exceed the maximum duration.
5. **Actors and relevant data:** Actors: Shift Planner, Employee, Policy Engine. Data: `Employee.night_certified`, `Employee.night_cert_valid_until`, `Shift.shift_type`, `Shift.duration_hours`, parameter `max_night_shift_hours`.
6. **Preconditions:** A shift is of type NIGHT (22:00–06:00, hypothetical, ASM-09); certification data is available (ASM-04).
7. **Expected behavior or outcome:** A NIGHT assignment is feasible only if the employee is certified and the certificate is valid on the shift date, and the duration does not exceed the maximum. Otherwise the candidate is rejected and the trace names the failed condition.
8. **Invalid or exceptional case:** Uncertified employee; expired certificate; a 10-hour night shift. Non-night shifts are not subject to this rule.
9. **Classification:** Decision-oriented (eligibility plus threshold); Tier 1 HARD.
10. **Source or justification:** [REG] Directive 2003/88/EC Art. 8 (average night-work limit) and Art. 9 (health assessment of night workers); verify on EUR-Lex. Turning the averaged limit into a per-shift limit of 8 hours is a simplification and is [HYP] (ASM-01, ASM-09).

**Formal condition:** shift.shift_type ≠ NIGHT, or (employee.night_certified = true and employee.night_cert_valid_until ≥ shift.date and shift.duration_hours ≤ max_night_shift_hours).

**Violation detection:** For each NIGHT assignment, check the certificate status on the shift date and the shift duration.

---

## C08 — Eco-Zone Consolidation Preference (FAM-08)

1. **Constraint ID and name:** C08 – Eco-Zone Consolidation Preference
2. **Family:** FAM-08 Sustainability & Fairness (Tier 2, SOFT)
3. **HR scenario:** SC-02, step "engine ranks the feasible candidates".
4. **Informal business description:** When building occupancy is low, among candidates that already passed all hard rules, prefer assignments in ECO_CORE rooms, so unused wings can reduce heating and lighting.
5. **Actors and relevant data:** Actors: Shift Planner, Policy Engine. Data: `Room.eco_tier` (ECO_CORE or STANDARD), building occupancy rate, parameters `weight` and `occupancy_trigger`.
6. **Preconditions:** The candidate passed Tier 1 (ASM-06); occupancy and eco-tier data are static estimates (ASM-10).
7. **Expected behavior or outcome:** A candidate gets a score of `weight` if its room is ECO_CORE and occupancy is below the trigger, otherwise 0. Candidates are ranked by score. No candidate is rejected because of this rule.
8. **Invalid or exceptional case:** ECO_CORE rooms are full (C06), so the preference is bypassed; all feasible candidates score 0; occupancy at or above the trigger.
9. **Classification:** Decision-oriented, soft (weighted ranking); Tier 2 SOFT.
10. **Source or justification:** [HYP] `weight = 0.35`, `occupancy_trigger = 0.50` and the eco-tier concept are project assumptions (ASM-09, ASM-10). Section 02 should look for supporting literature.

**Formal condition:** score(C08) = weight × [room.eco_tier = ECO_CORE and building_occupancy < occupancy_trigger].

**Violation detection:** A soft rule cannot be violated, only unsatisfied. Detection compares the ranking against the scores: a feasible candidate with a higher score must never be ranked below one with a lower score, and every score is visible in the trace.
>>>>>>> cf73a00 (Update assumptions register)
