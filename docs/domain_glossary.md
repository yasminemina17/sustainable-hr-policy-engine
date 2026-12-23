# Domain Glossary — Executable Sustainable HR Policy Engine (SC-01 & SC-02)

<<<<<<< HEAD
=======
Single reference vocabulary covering **SC-01 (Leave Request Approval, C01–C04)**, **SC-02 (Sustainable Shift & Workspace Allocation, C05–C08)**, and the **Two-Tier MDE Policy Engine**.

>>>>>>> cf73a00 (Update assumptions register)
| Term / Entity | Category | Formal Definition | Key Attributes |
| :--- | :--- | :--- | :--- |
| **Employee** | Actor / Core Entity | A staff member who submits leave requests (SC-01) and is the subject of shift and workspace assignments (SC-02). | `employee_id`, `name`, `role`, `manager_id`, `leave_balance_days`, `night_certified`, `night_cert_valid_until` |
| **Line Manager** | Actor (SC-01) | The employee's direct manager authorized to approve or reject a leave request (C02). | `employee_id` (as `approver_id`) |
| **HR Officer** | Actor (SC-01) | Records the final leave decision after the manager's decision (C01) and is notified of overdue requests (C04). | `employee_id`, `role = HR_OFFICER` |
| **Shift Planner** | Actor (SC-02) | Proposes candidate shift and room assignments and selects the final assignment from the ranked list. | `planner_id` |
| **Facility Manager** | Actor (candidate, UQ-08) | Owns room capacity and eco-zone classification data for SC-02; role to be confirmed. | none |
| **HR Policy Author** | Actor (SC-01, SC-02) | Defines, updates, and maintains the declarative policy rules. | none |
| **Leave Request** | Core Entity (SC-01) | A formal request submitted by an employee for a period of annual leave. | `request_id`, `employee_id`, `leave_type`, `start_date`, `end_date`, `submitted_at`, `status` |
| **Leave Type** | Value (SC-01) | Category of requested leave. Only `ANNUAL` is covered in the current scope (ASM-05). | `ANNUAL` |
| **Leave Balance** | Data (SC-01) | Number of annual leave days remaining for an employee (C03). | `leave_balance_days` |
| **Manager Decision** | Governance Entity (SC-01) | The line manager's approve or reject decision recorded for a leave request (C01, C02). | `request_id`, `approver_id`, `decision`, `decided_at` |
| **Final Decision** | Governance Entity (SC-01) | The final outcome recorded by the HR Officer after an earlier manager decision (C01). | `request_id`, `outcome`, `recorded_by`, `recorded_at` |
| **Request Status** | Value (SC-01) | Life-cycle state of a leave request. | `PENDING_MANAGER`, `OVERDUE`, `APPROVED`, `REJECTED` |
| **Deadline** | Parameter (SC-01) | Maximum elapsed calendar days allowed for a line manager's decision before escalation (C04, hypothetical). | `deadline_days = 5` |
| **Shift** | Core Entity (SC-02) | A scheduled work period with defined timestamps, duration, and shift classification. | `shift_id`, `date`, `start_time`, `end_time`, `duration_hours`, `shift_type` (`DAY`, `EVENING`, `NIGHT`) |
| **Room** | Core Entity (SC-02) | A physical workspace or office zone characterized by seating capacity and energy/eco classification. | `room_id`, `max_capacity`, `eco_tier` (`ECO_CORE`, `STANDARD`) |
| **Candidate Assignment** | Core Entity (SC-02) | A proposed pairing of an employee with a shift and a room submitted by the Shift Planner. | `employee_id`, `shift_id`, `room_id` |
| **Night Certification** | Data (SC-02) | Occupational health clearance authorizing an employee to work `NIGHT` shifts (C07). | `night_certified`, `night_cert_valid_until` |
| **Building Occupancy** | Data (SC-02) | Estimated share of building capacity in use; static pre-estimated proxy used to trigger C08 (ASM-10). | `occupancy_rate` |
| **ExceptionRequest** | Cross-Scenario Ref (UQ-06) | Reference entity from the former `CON-02` shift/leave link (`LEAVE`, `MEDICAL`, `EMERGENCY_WAIVER`). Pending UQ-06. | `request_id`, `employee_id`, `exception_type`, `start_date`, `end_date`, `approved_by` |
| **Constraint** | Concept | A policy condition that a request, decision, or candidate assignment must satisfy or be scored against. | `constraint_id`, `family_id`, `severity` |
| **Constraint Family** | Concept | A cohesive group of constraints triggered by a scenario step (`FAM-01` to `FAM-08`). | `family_id`, `name`, `scenario` |
| **Tier 1 (HARD)** | Policy Construct | Mandatory constraints that must hold; any failure disqualifies the candidate assignment. | `rule_id`, `family_id`, `severity = HARD`, `condition_expr`, `violation_message` |
| **Tier 2 (SOFT)** | Policy Construct | Weighted preferences that never reject a candidate and only rank feasible candidates from Tier 1 (ASM-06). | `rule_id`, `family_id`, `severity = SOFT`, `weight` (`0.0..1.0`), `score_expr` |
| **Weight** | Parameter | Relative importance of a Tier 2 soft preference, normalized between `0.0` and `1.0`. | `weight` |
| **Score** | Output | Numeric value awarded to a feasible candidate by a soft preference rule (C08). | `score` |
| **Feasible Candidate** | Concept | A candidate assignment that satisfies all applicable Tier 1 (`HARD`) constraints. | none |
| **PolicyModel** | MDE Artifact | Root declarative policy model containing metadata, parameter thresholds, and policy rules. | `policy_id`, `version`, `effective_date`, `rules[]` |
| **StaticValidator** | Engine Component | Pre-execution verifier checking a `PolicyModel` for duplicate IDs, contradictory thresholds, and invalid weights. | `validate(policy_model) -> ValidationReport` |
| **PolicyInterpreter** | Engine Component | Two-tier execution runtime evaluating scenario data against validated `HARD` and `SOFT` rules. | `evaluate(policy_model, context) -> DecisionTrace` |
| **DecisionTrace** | Output Artifact | Deterministic JSON audit record explaining hard rule pass/fail results, soft scores, and the final decision. | `trace_id`, `candidate_id`, `feasible`, `hard_results[]`, `soft_scores[]`, `total_score`, `summary` |
| **Hypothetical Assumption** | Method | A parameter, rule condition, or threshold without a confirmed real policy source, explicitly labeled `[HYP]`. | `ASM-xx` |