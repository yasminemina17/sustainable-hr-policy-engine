# Representative Baseline Constraints (10-Element Specification)

**Milestone:** Month 1 Gate (Deliverable 5)  
**Team:** Team 1 (M2 GLSD)  
**Note:** Per the Month 1 baseline protocol, one canonical constraint is specified per family (`FAM-01` to `FAM-05`) using the standardized 10-element template. In Month 2, each family will expand to 3 rules (15 executable rules total) in the `TextX` DSL.

---

## 1. Constraint `CON-01` — Minimum Daily Rest Period (`FAM-01`)

1. **Constraint ID:** `CON-01`
2. **Constraint Name:** Minimum Consecutive Daily Rest
3. **Family:** `FAM-01` (Work & Rest Time)
4. **Tier & Severity:** Tier 1 — `HARD`
5. **Natural-Language Policy Statement:** Every employee must receive at least 11 consecutive hours of rest between the end of one shift and the start of the next shift.
6. **Involved Domain Entities & Attributes:** `Employee.employee_id`, `Shift.end_time` (previous shift), `Shift.start_time` (candidate shift).
7. **Formal Logical Condition:** $\text{rest\_hours}(\text{prev\_shift}, \text{next\_shift}) \ge 11.0$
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
7. **Formal Logical Condition:** $\neg \exists r \in \text{Exceptions}: (r.\text{type} = \text{LEAVE} \land \text{Shift.date} \in [r.\text{start}, r.\text{end}]) \lor \exists w \in \text{Exceptions}: (w.\text{type} = \text{EMERGENCY\_WAIVER})$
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
7. **Formal Logical Condition:** $\text{score}(\text{CON-03}) = w_{\text{eco}} \times \mathbb{I}(\text{Room.eco\_tier} == \text{"ECO\_CORE"})$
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
7. **Formal Logical Condition:** $(\text{Shift.shift\_type} \neq \text{"NIGHT"}) \lor (\text{Employee.night\_certified} == \text{True} \land \text{Shift.duration\_hours} \le 8.0)$
8. **Parameters & Thresholds:** `max_night_shift_hours = 8.0` (Source: EU Directive 2003/88/EC, Art. 8).
9. **Exception / Override Policy:** Non-overridable occupational health rule (`overridable = false`).
10. **Trace Output on Violation:** `{"rule_id": "CON-04", "status": "FAIL", "reason": "Employee lacks valid night_certified medical clearance."}`

---

## 5. Constraint `CON-05` — Equitable Weekend Shift Distribution (`FAM-05`)

1. **Constraint ID:** `CON-05`
2. **Constraint Name:** Weekend Shift Fairness Preference
3. **Family:** `FAM-05` (Workload Equity & Commute Sustainability)
4. **Tier & Severity:** Tier 2 — `SOFT`
5. **Natural-Language Policy Statement:** Weekend shifts should be preferentially assigned to eligible employees whose cumulative monthly weekend shift count is at or below the team median.
6. **Involved Domain Entities & Attributes:** `Employee.employee_id`, `Shift.shift_type`, `Employee.monthly_weekend_shifts`, `Team.median_weekend_shifts`.
7. **Formal Logical Condition:** $\text{score}(\text{CON-05}) = w_{\text{fair}} \times \max(0, 1 - \frac{\max(0, \text{emp\_wknd} - \text{team\_median})}{\text{max\_tolerance}})$
8. **Parameters & Thresholds:** `weight = 0.40`, `max_tolerance = 2`.
9. **Exception / Override Policy:** Soft preference; yields to all Tier 1 hard staffing requirements.
10. **Trace Output on Evaluation:** `{"rule_id": "CON-05", "status": "SCORED", "score": 0.40, "reason": "Employee weekend count (1) is below team median (2)."}`
