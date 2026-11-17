# Representative Constraints

## Methodology Note (Progressive 1-to-3 Approach)
Following Dr. Hariche's guidelines, we divide our constraint specification into two stages:
1. **Stage 1 (Initial Scope — 1 Constraint per Family):** Before selecting a modeling formalism, we specify one core representative constraint for each of our five families (`WR-01`, `WS-01`, `AU-01`, `HS-01`, `SU-01`) using the 10-point structure.
2. **Stage 2 (Post-Formalism Expansion — 3 Constraints per Family):** Once we select the most suitable source formalism (`TextX DSL`), we expand each family to three constraints (15 constraints total) to verify grammar expressiveness.

---

## Stage 1: Initial Representative Constraints (1 per Family)

### 1. `WR-01` — Minimum Daily Rest Between Shifts
* **Constraint ID and Name:** `WR-01` — Minimum Daily Rest Between Shifts
* **Constraint Family:** `FAM-01` (Work and Rest Scheduling)
* **HR Scenario:** Daily shift assignment and roster validation for full-time and part-time staff.
* **Informal Business Description:** An employee must receive at least 11 consecutive hours of rest between the end of one shift and the start of the next shift.
* **Actors and Relevant Data:** Employee (`employee_id`), Previous Shift (`end_time`), Candidate Shift (`start_time`), Policy Parameter (`min_rest_hours = 11`).
* **Preconditions:** The employee has a completed or scheduled shift ending within 24 hours before the candidate shift starts.
* **Expected Behavior or Outcome:** If `(candidate_shift.start_time - previous_shift.end_time) >= 11 hours`, the assignment passes this check.
* **Invalid or Exceptional Case (Violation Detection):** An employee finishes a late shift at 22:00 and is assigned a morning shift at 07:00 the next day (9 hours rest). The engine detects `9 < 11`, rejects the assignment, and logs a hard violation on `WR-01`.
* **Constraint Nature:** Temporal and functional hard constraint.
* **Source / Justification:** EU Working Time Directive 2003/88/EC (Article 3) and Van den Bergh et al. (2012, Table 12: *Time between assignments*).

---

### 2. `WS-01` — Maximum Room Capacity
* **Constraint ID and Name:** `WS-01` — Maximum Room Capacity
* **Constraint Family:** `FAM-02` (Workspace and Resource Assignment)
* **HR Scenario:** Assigning on-site employees to office rooms or shared workspaces during a given time slot.
* **Informal Business Description:** The number of employees assigned to a room during overlapping shift hours cannot exceed the room's maximum workstation capacity.
* **Actors and Relevant Data:** Workspace (`room_id`, `max_capacity`), Active Assignments (`assigned_employees`), Time Slot (`start_time`, `end_time`).
* **Preconditions:** A candidate employee is being allocated to a physical room for a specific shift interval.
* **Expected Behavior or Outcome:** If `(current_occupants + 1) <= room.max_capacity`, the room assignment is valid.
* **Invalid or Exceptional Case (Violation Detection):** Room R-102 has `max_capacity = 4` and already has 4 employees scheduled between 09:00 and 13:00. Assigning a 5th employee triggers a hard rejection (`5 > 4`) with a capacity overflow message.
* **Constraint Nature:** Functional and resource-capacity hard constraint.
* **Source / Justification:** Van den Bergh et al. (2012, Section 3: *Resource-related desk limits*, citing Zhu & Sherali, 2009).

---

### 3. `AU-01` — No Self-Approval of Policy Exceptions
* **Constraint ID and Name:** `AU-01` — No Self-Approval of Policy Exceptions
* **Constraint Family:** `FAM-03` (Authorization and Role Governance)
* **HR Scenario:** Requesting and approving an exception to standard scheduling or workspace rules (e.g., overtime override).
* **Informal Business Description:** An employee cannot approve their own exception request; approval must be recorded by a distinct user holding a `Manager` or `HR_Officer` role.
* **Actors and Relevant Data:** Requester (`requester_id`), Approver (`approver_id`, `approver_role`), Exception Request (`request_id`, `status`).
* **Preconditions:** An exception request is submitted and awaits an approval decision before schedule finalization.
* **Expected Behavior or Outcome:** If `approver_id != requester_id` AND `approver_role in {"Manager", "HR_Officer"}`, the approval is accepted.
* **Invalid or Exceptional Case (Violation Detection):** A team lead (`emp_04`) submits an overtime exception for themselves and attempts to approve it (`approver_id == requester_id`). The static/runtime governance check blocks the transition and flags an authorization conflict.
* **Constraint Nature:** Authorization-related and workflow-sequence hard constraint.
* **Source / Justification:** Dr. Hariche's Gate 01 Specification (`C01 – Approval Authorization` benchmark example).

---

### 4. `HS-01` — Maximum Consecutive Night Shifts
* **Constraint ID and Name:** `HS-01` — Maximum Consecutive Night Shifts
* **Constraint Family:** `FAM-04` (Health, Ergonomics, and Safety)
* **HR Scenario:** Multi-day rotating shift planning for 24/7 operations or support teams.
* **Informal Business Description:** An employee cannot be scheduled for more than 3 consecutive night shifts without a rest day or non-night rotation.
* **Actors and Relevant Data:** Employee (`employee_id`), Shift History (`consecutive_night_count`), Candidate Shift (`shift_type == "NIGHT"`).
* **Preconditions:** The employee is being evaluated for a `NIGHT` shift immediately following previous working days.
* **Expected Behavior or Outcome:** If `consecutive_night_count < 3`, assigning another night shift is permitted.
* **Invalid or Exceptional Case (Violation Detection):** An employee has already worked night shifts on Monday, Tuesday, and Wednesday (`consecutive_night_count == 3`) and is proposed for Thursday night. The engine rejects the assignment (`3 + 1 > 3`) to prevent fatigue.
* **Constraint Nature:** Temporal and health/safety hard constraint.
* **Source / Justification:** EU Working Time Directive 2003/88/EC (Article 8: *Length of night work*) and Van den Bergh et al. (2012, Table 12: *Max consecutive shifts*).

---

### 5. `SU-01` — Prefer High-Efficiency Workspace Zone
* **Constraint ID and Name:** `SU-01` — Prefer High-Efficiency Workspace Zone
* **Constraint Family:** `FAM-05` (Sustainability and Fairness Preferences)
* **HR Scenario:** Ranking multiple valid room assignments for an employee when more than one room passes all hard constraints.
* **Informal Business Description:** When multiple valid rooms are available, the engine should prefer rooms in high-efficiency energy zones (e.g., Grade A natural-lighting zones) to reduce HVAC and lighting consumption.
* **Actors and Relevant Data:** Candidate Workspace (`room_id`, `energy_rating`), Soft Rule Weight (`weight = 0.40`).
* **Preconditions:** At least two candidate rooms have already satisfied all hard constraints (`WR`, `WS`, `AU`, `HS`).
* **Expected Behavior or Outcome:** Rooms with `energy_rating == "A"` receive the full preference score (`+40` points), `"B"` receives `+20`, and `"C"` receives `0`, influencing the final candidate ranking without rejecting valid rooms.
* **Invalid or Exceptional Case (Violation Detection):** Since this is a soft constraint, assigning a `"C"`-rated room does not fail the schedule; instead, the decision trace logs a `0` sustainability bonus and explains why an `"A"`-rated room ranked higher.
* **Constraint Nature:** Decision-oriented soft preference constraint.
* **Source / Justification:** Project sustainability objective and multi-criteria soft objective modeling in Ernst et al. (2004) & Van den Bergh et al. (2012).