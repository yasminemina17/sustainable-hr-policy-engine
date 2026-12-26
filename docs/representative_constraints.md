# Representative Constraints — One per Family (SC-01 and SC-02)

Scenarios: **SC-01** Leave Request Approval (`C01`–`C04`), **SC-02** Sustainable Shift & Workspace Allocation (`C05`–`C08`).
Source labels: **[SUP]** = supervisor's Month 1 guidance (example of the family). **[HYP]** = explicitly labelled hypothetical assumption (see `assumptions_register.md`). **[REG]** = regulatory reference, to be verified against the official text (see `legal_grounding_note.md`).
Tiers: **HARD** = Tier 1, must hold. **SOFT** = Tier 2, weighted preference used only to rank feasible candidates.
Notation: `r` = leave request, `e` = employee, `m` = manager decision, `f` = final decision.

---

## C01 — Approval Before Final Decision (FAM-01)

1. **Constraint ID and name:** C01 – Approval Before Final Decision
2. **Family:** FAM-01 Workflow & Sequence (Tier 1, HARD)
3. **HR scenario:** SC-01, step "HR Officer records the final decision".
4. **Informal business description:** The HR Officer may record the final decision on a leave request only after the line manager's decision on that request has been recorded.
5. **Actors and relevant data:** Actors: Line Manager, HR Officer. Data: `ManagerDecision.decided_at`, `FinalDecision.recorded_at`, `LeaveRequest.request_id`.
6. **Preconditions:** The request exists and has been submitted.
7. **Expected behavior or outcome:** A final decision is accepted only if a manager decision for the same request exists and was recorded earlier. Otherwise the final decision is blocked and the violation is logged.
8. **Invalid or exceptional case:** The HR Officer records a final decision while the request is still waiting for the manager (no manager decision), or with a timestamp earlier than the manager decision.
9. **Classification:** Functional (sequence); Tier 1 HARD.
10. **Source or justification:** [SUP] example "an approval must occur before the HR officer records the final decision."

**Formal condition:** for every request `r` with a final decision `f`: there exists `m` in `ManagerDecisions(r)` such that `m.decided_at < f.recorded_at`.

**Violation detection:** Compare the event log of each request: a `FinalDecision` with no earlier `ManagerDecision`, or with an earlier timestamp, is a violation.

---

## C02 — Approval Authorization (FAM-02)

1. **Constraint ID and name:** C02 – Approval Authorization
2. **Family:** FAM-02 Authorization (Tier 1, HARD)
3. **HR scenario:** SC-01, step "Line Manager records the decision".
4. **Informal business description:** An employee cannot approve or reject their own leave request. The decision must be made by the requester's line manager.
5. **Actors and relevant data:** Actors: Employee (requester), Line Manager. Data: `ManagerDecision.approver_id`, `LeaveRequest.employee_id`, `Employee.manager_id`.
6. **Preconditions:** The requester has a line manager recorded (ASM-03); the request is waiting for a manager decision.
7. **Expected behavior or outcome:** A manager decision is accepted only if the approver is not the requester and is the requester's line manager. Otherwise the decision is rejected by the engine and the violation is logged.
8. **Invalid or exceptional case:** Self-approval; approval by a colleague who is not the line manager; a manager's own leave request, which is decided by that manager's own line manager (the same rule applies). A requester with no line manager cannot satisfy the rule (see UQ-03).
9. **Classification:** Authorization; Tier 1 HARD.
10. **Source or justification:** [SUP] example "an employee cannot approve their own leave request; approval must be by an authorized manager." The line-manager rule is [HYP] (ASM-03).

**Formal condition:** for every manager decision `m` on request `r`: `m.approver_id ≠ r.employee_id` and `m.approver_id = employee(r.employee_id).manager_id`.

**Violation detection:** Check the approver identity of each decision against the requester and the requester's `manager_id`.

---

## C03 — Leave Eligibility Decision (FAM-03)

1. **Constraint ID and name:** C03 – Leave Eligibility Decision
2. **Family:** FAM-03 Business & Decision (Tier 1, HARD)
3. **HR scenario:** SC-01, step "Request is checked for eligibility".
4. **Informal business description:** A leave request is accepted for review only if all eligibility conditions hold: valid dates, enough leave balance, and no overlap with the employee's other approved leave.
5. **Actors and relevant data:** Actors: Employee, Policy Engine. Data: `LeaveRequest.start_date`, `end_date`, `leave_type`, `Employee.leave_balance_days`, approved leave periods of the employee.
6. **Preconditions:** Leave type is `ANNUAL` (ASM-05); the balance and the employee's approved leave are available (ASM-04).
7. **Expected behavior or outcome:** If all conditions hold, the request is routed to the line manager. If any condition fails, the request is rejected with the failed condition named in the trace.
8. **Invalid or exceptional case:** End date before start date; requested days exceed the balance; the period overlaps an approved leave of the same employee.
9. **Classification:** Decision-oriented (can be written as a decision table); Tier 1 HARD.
10. **Source or justification:** [SUP] example "a leave request is accepted only when eligibility conditions are satisfied." The three concrete conditions and the day counting are [HYP] (ASM-05, ASM-07).

**Formal condition:** `eligible(r)` holds if and only if `r.start_date ≤ r.end_date`, `days(r) ≤ e.leave_balance_days`, and no other approved request `r'` of `e` has a period intersecting `[r.start_date, r.end_date]`.

**Violation detection:** Evaluate the three conditions on the request data at submission. Any false condition means the request must not reach the manager. A request that reached the manager while a condition was false is a violation.

---

## C04 — Manager Decision Deadline (FAM-04)

1. **Constraint ID and name:** C04 – Manager Decision Deadline
2. **Family:** FAM-04 Temporal (Tier 1, HARD)
3. **HR scenario:** SC-01, step "Request waits for the manager's decision".
4. **Informal business description:** The line manager must decide within a fixed deadline after submission. If the deadline passes without a decision, the request is flagged `OVERDUE` and the HR Officer is notified.
5. **Actors and relevant data:** Actors: Line Manager, HR Officer, Policy Engine. Data: `LeaveRequest.submitted_at`, `status`, current date, parameter `deadline_days`.
6. **Preconditions:** The request passed C03 and has status `PENDING_MANAGER`.
7. **Expected behavior or outcome:** When the elapsed time since submission exceeds `deadline_days` and no manager decision exists, the request is flagged `OVERDUE` and the HR Officer is notified. The manager's decision is still required (C01, C02).
8. **Invalid or exceptional case:** A request stays `PENDING_MANAGER` beyond the deadline with no `OVERDUE` flag or notification. What happens if the manager never decides is an open question (UQ-02).
9. **Classification:** Temporal, with a functional escalation effect; Tier 1 HARD.
10. **Source or justification:** [SUP] example "a request must be processed within a specified deadline." `deadline_days = 5` calendar days is [HYP] (ASM-05).

**Formal condition:** for every request `r` with status `PENDING_MANAGER` and no manager decision: if `(now − r.submitted_at) > deadline_days` then `r.overdue = true` and the HR Officer is notified.

**Violation detection:** Periodic check of all pending requests: elapsed time above `deadline_days` without the `OVERDUE` flag and notification is a violation.

---

## C05 — Minimum Daily Rest (FAM-05)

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

**Formal condition:** `rest(prev, next) = next.start_time − prev.end_time ≥ min_rest_hours`.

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

**Formal condition:** `count(assignments(room, slot)) + 1 ≤ room.max_capacity`.

**Violation detection:** Count the assignments per room and slot. A count above `max_capacity` is a violation.

---

## C07 — Night Shift Fitness and Duration (FAM-07)

1. **Constraint ID and name:** C07 – Night Shift Fitness and Duration
2. **Family:** FAM-07 Occupational Health & Safety (Tier 1, HARD)
3. **HR scenario:** SC-02, step "engine checks night-shift eligibility".
4. **Informal business description:** Only employees with a valid night-work health clearance may be assigned to a night shift, and a night shift must not exceed the maximum duration.
5. **Actors and relevant data:** Actors: Shift Planner, Employee, Policy Engine. Data: `Employee.night_certified`, `Employee.night_cert_valid_until`, `Shift.shift_type`, `Shift.duration_hours`, parameter `max_night_shift_hours`.
6. **Preconditions:** A shift is of type `NIGHT` (22:00–06:00, hypothetical, ASM-09); certification data is available (ASM-04).
7. **Expected behavior or outcome:** A `NIGHT` assignment is feasible only if the employee is certified and the certificate is valid on the shift date, and the duration does not exceed the maximum. Otherwise the candidate is rejected and the trace names the failed condition.
8. **Invalid or exceptional case:** Uncertified employee; expired certificate; a 10-hour night shift. Non-night shifts are not subject to this rule.
9. **Classification:** Decision-oriented (eligibility plus threshold); Tier 1 HARD.
10. **Source or justification:** [REG] Directive 2003/88/EC Art. 8 (average night-work limit; absolute 8-hour limit for hazardous or strenuous night work) and Art. 9(1)(a) (right to a free health assessment); wording checked on EUR-Lex. Requiring a valid night-work clearance before assignment, and applying 8 hours per shift to all night shifts, are project policies [HYP] (ASM-01, ASM-09).

**Formal condition:** `shift.shift_type ≠ NIGHT`, or (`employee.night_certified = true` and `employee.night_cert_valid_until ≥ shift.date` and `shift.duration_hours ≤ max_night_shift_hours`).

**Violation detection:** For each `NIGHT` assignment, check the certificate status on the shift date and the shift duration.

---

## C08 — Eco-Zone Consolidation Preference (FAM-08)

1. **Constraint ID and name:** C08 – Eco-Zone Consolidation Preference
2. **Family:** FAM-08 Sustainability & Fairness (Tier 2, SOFT)
3. **HR scenario:** SC-02, step "engine ranks the feasible candidates".
4. **Informal business description:** When building occupancy is low, among candidates that already passed all hard rules, prefer assignments in `ECO_CORE` rooms, so unused wings can reduce heating and lighting.
5. **Actors and relevant data:** Actors: Shift Planner, Policy Engine. Data: `Room.eco_tier` (`ECO_CORE` or `STANDARD`), building occupancy rate, parameters `weight` and `occupancy_trigger`.
6. **Preconditions:** The candidate passed Tier 1 (ASM-06); occupancy and eco-tier data are static estimates (ASM-10).
7. **Expected behavior or outcome:** A candidate gets a score of `weight` if its room is `ECO_CORE` and occupancy is below the trigger, otherwise 0. Candidates are ranked by score. No candidate is rejected because of this rule.
8. **Invalid or exceptional case:** `ECO_CORE` rooms are full (C06), so the preference is bypassed; all feasible candidates score 0; occupancy at or above the trigger.
9. **Classification:** Decision-oriented, soft (weighted ranking); Tier 2 SOFT.
10. **Source or justification:** [HYP] `weight = 0.35`, `occupancy_trigger = 0.50` and the eco-tier concept are project assumptions (ASM-09, ASM-10). Section 02 should look for supporting literature.

**Formal condition:** `score(C08) = weight × [room.eco_tier = ECO_CORE and building_occupancy < occupancy_trigger]`.

**Violation detection:** A soft rule cannot be violated, only unsatisfied. Detection compares the ranking against the scores: a feasible candidate with a higher score must never be ranked below one with a lower score, and every score is visible in the trace.
