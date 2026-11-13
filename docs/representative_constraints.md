# Representative HR Constraints Specification (9-Element Deep-Dive)

In accordance with Month 1 Gate requirements, this document specifies **one representative constraint per family** using the standardized 9-element specification template.

---

## 1. Family 1: Work & Rest Time Regulations (WR)

1. **Constraint ID & Name:** `WR-01: Minimum Daily Rest Interval`
2. **Family:** Family 1 — Work & Rest Time Regulations
3. **Type:** **Hard Constraint** (Strict Eligibility Filter)
4. **Natural-Language Statement:** An employee shall not be assigned to a new shift unless at least 11 consecutive hours of rest have elapsed since the end time of their immediately preceding assigned shift within any 24-hour period.
5. **Required Input Attributes:**
   * `Employee.last_shift_end` (Timestamp / Hour in 24h format)
   * `Shift.start_time` (Timestamp / Hour in 24h format)
   * `Policy.min_daily_rest_hours` (Numeric constant, default = `11.0`)
6. **Expected Decision Impact:** If `Shift.start_time - Employee.last_shift_end < 11.0`, the candidate assignment is immediately rejected (`status = INELIGIBLE`), preventing the candidate from entering the soft-preference ranking phase.
7. **Concrete Example:**
   * *Input:* Employee `E_101` finished a late shift on Monday at `22:00`. A new morning shift `S_Tue_Morning` starts on Tuesday at `07:00`.
   * *Calculation:* Rest interval = `07:00 (Tuesday) - 22:00 (Monday) = 9.0 hours`.
   * *Decision:* `9.0 < 11.0` $\rightarrow$ Assignment **Rejected**.
8. **Violation / Score Explanation:** Generates a hard violation trace: `"VIOLATION [WR-01]: Employee E_101 has only 9.0h rest since previous shift end (minimum required: 11.0h)."`. Score is set to `0` (disqualified).
9. **Bibliographic Source:** European Parliament & Council **Directive 2003/88/EC**, Chapter 2, Article 3 (*Daily rest*: 11 consecutive hours per 24-hour period); **Van den Bergh et al. (2013)**, Section 3, Table 12 (*Time between assignments*).

---

## 2. Family 2: Competencies, Qualifications & Workspace Equipment (CQ)

1. **Constraint ID & Name:** `CQ-01: Mandatory Role Competency & Workspace Equipment Match`
2. **Family:** Family 2 — Competencies, Qualifications & Workspace Equipment
3. **Type:** **Hard Constraint** (Strict Eligibility Filter)
4. **Natural-Language Statement:** An employee can only be assigned to a task/shift and workspace if their active skill set contains all mandatory skills required by the task AND the target workspace provides the required technical equipment while remaining below maximum occupancy capacity.
5. **Required Input Attributes:**
   * `Employee.skills` (Set of strings, e.g., `{"Python", "Safety_Level_2"}`)
   * `Task.required_skills` (Set of strings)
   * `Workspace.equipment` (Set of strings) & `Task.required_equipment` (Set of strings)
   * `Workspace.current_occupancy` (Integer) & `Workspace.max_capacity` (Integer)
6. **Expected Decision Impact:** Filters out any `(Employee, Task, Workspace)` tuple where `Task.required_skills` $\not\subseteq$ `Employee.skills`, `Task.required_equipment` $\not\subseteq$ `Workspace.equipment`, or `Workspace.current_occupancy >= Workspace.max_capacity`.
7. **Concrete Example:**
   * *Input:* Task `T_Lab_Audit` requires skill `"Safety_Level_2"` and equipment `"Bio_Hood"`. Employee `E_102` has skills `{"General_Lab"}` (missing `"Safety_Level_2"`).
   * *Decision:* Skill mismatch $\rightarrow$ Assignment **Rejected**.
8. **Violation / Score Explanation:** Generates a hard violation trace: `"VIOLATION [CQ-01]: Employee E_102 lacks mandatory skill 'Safety_Level_2' required for Task T_Lab_Audit."`.
9. **Bibliographic Source:** **Van den Bergh et al. (2013)**, Section 2 & 3, Table 2 (*Skills*), Table 7 (*Hard Skills*), and Table 12 (*Resource-related constraints*).

---

## 3. Family 3: Health, Safety & Medical Aptitudes (HS)

1. **Constraint ID & Name:** `HS-01: Night Work Hazard & Medical Restriction Limit`
2. **Family:** Family 3 — Health, Safety & Medical Aptitudes
3. **Type:** **Hard Constraint** (Safety & Medical Protection)
4. **Natural-Language Statement:** An employee with a documented night-work medical contra-indication shall not be assigned to any night shift (overlapping 00:00–05:00); furthermore, for medically cleared night workers performing tasks involving special hazards or heavy physical/mental strain, shift duration shall not exceed 8.0 hours in any 24-hour period.
5. **Required Input Attributes:**
   * `Employee.medical_night_aptitude` (Boolean: `True` / `False`)
   * `Shift.is_night_shift` (Boolean: `True` if interval intersects `00:00–05:00`)
   * `Shift.duration_hours` (Float)
   * `Task.is_hazardous_or_heavy_strain` (Boolean)
6. **Expected Decision Impact:** Immediately blocks assignment of medically restricted staff to night shifts, and blocks assignments exceeding `8.0` hours for hazardous night tasks.
7. **Concrete Example:**
   * *Input:* Employee `E_103` (`medical_night_aptitude = True`) is considered for a night maintenance shift `S_Night_Maint` (`22:00–07:30`, `duration_hours = 9.5`, `is_hazardous_or_heavy_strain = True`).
   * *Decision:* `9.5 > 8.0` for hazardous night work $\rightarrow$ Assignment **Rejected**.
8. **Violation / Score Explanation:** Generates a hard violation trace: `"VIOLATION [HS-01]: Hazardous night shift S_Night_Maint duration (9.5h) exceeds legal 8.0h limit in a 24h period."`.
9. **Bibliographic Source:** **Directive 2003/88/EC**, Chapter 1 Article 2(3) (*Night time definition*) & Chapter 3 Articles 8(b) and 9 (*Length of night work for special hazards* and *Health assessment/transfer to day work*); **Van den Bergh et al. (2013)**, Section 2 (*Ergonomic/injury constraints*, Asensio-Cuesta et al., 2012).

---

## 4. Family 4: Contractual Rules, Availability & Leave (CA)

1. **Constraint ID & Name:** `CA-01: Weekly Contractual Hours Cap & Approved Leave Protection`
2. **Family:** Family 4 — Contractual Rules, Availability & Leave
3. **Type:** **Hard Constraint** (Contractual & Leave Compliance)
4. **Natural-Language Statement:** An employee shall not be assigned to a shift if the shift date falls within an approved annual/sick leave period, or if adding the shift duration causes the employee's cumulative weekly working hours to exceed their contractual maximum (and never exceeding the 48-hour statutory cap including overtime).
5. **Required Input Attributes:**
   * `Employee.approved_leave_dates` (Set of Dates)
   * `Employee.contract_max_weekly_hours` (Float, e.g., `35.0` for part-time, `40.0` for full-time, capped at `48.0`)
   * `Employee.current_weekly_hours` (Float)
   * `Shift.date` (Date) & `Shift.duration_hours` (Float)
6. **Expected Decision Impact:** Disqualifies the employee if `Shift.date` $\in$ `Employee.approved_leave_dates` or if `Employee.current_weekly_hours + Shift.duration_hours > min(Employee.contract_max_weekly_hours, 48.0)`.
7. **Concrete Example:**
   * *Input:* Part-time employee `E_104` has `contract_max_weekly_hours = 30.0` and `current_weekly_hours = 24.0`. A candidate shift `S_Fri` has `duration_hours = 8.0` on a working day.
   * *Calculation:* `24.0 + 8.0 = 32.0 > 30.0`.
   * *Decision:* Exceeds contractual weekly cap $\rightarrow$ Assignment **Rejected**.
8. **Violation / Score Explanation:** Generates a hard violation trace: `"VIOLATION [CA-01]: Assignment increases E_104 weekly hours to 32.0h, exceeding contractual limit of 30.0h."`.
9. **Bibliographic Source:** **Directive 2003/88/EC**, Article 6 (*Maximum weekly working time: 48 hours*) and Article 7 (*Annual leave*); **Van den Bergh et al. (2013)**, Table 2 (*Full-time/Part-time contracts*) and Table 12 (*Max # hours & overtime*, *Days/shifts on/off*).

---

## 5. Family 5: Sustainability & Ergonomic Soft Preferences (SE)

1. **Constraint ID & Name:** `SE-01: Eco-Zone Workspace Consolidation & Workload Fairness Score`
2. **Family:** Family 5 — Sustainability & Ergonomic Soft Preferences
3. **Type:** **Soft Preference** (Multi-Criteria Optimization & Ranking Rule)
4. **Natural-Language Statement:** Among all candidates and workspaces that satisfy all hard constraints (`WR-01`, `CQ-01`, `HS-01`, `CA-01`), the policy engine shall prioritize assignments that: (a) allocate the employee to an already active low-energy building zone (to avoid powering up an idle HVAC/lighting zone), (b) minimize employee commuting distance, and (c) balance cumulative shift workload fairly across eligible team members.
5. **Required Input Attributes:**
   * `Workspace.zone_is_active` (Boolean) & `Workspace.estimated_energy_kwh_per_hour` (Float)
   * `Employee.commute_distance_km` (Float)
   * `Employee.monthly_assigned_hours` (Float) vs. `Team.avg_monthly_hours` (Float)
   * `Policy.weights` (`w_energy = 0.4`, `w_commute = 0.3`, `w_fairness = 0.3`)
6. **Expected Decision Impact:** Does not reject candidates; instead, computes a normalized composite sustainability score $S \in [0, 100]$ for each feasible `(Employee, Workspace)` pair and ranks them in descending order.
7. **Concrete Example:**
   * *Input:* Both `E_105` (Zone A: active, 2.0 kWh, 5 km commute, 110h monthly load) and `E_106` (Zone B: inactive/requires HVAC startup, 6.5 kWh, 22 km commute, 145h monthly load) pass all hard constraints.
   * *Calculation:* `E_105` in Zone A achieves $S = 88.5 / 100$ (+40 energy consolidation bonus, +26 commute score, +22.5 fairness bonus), whereas `E_106` in Zone B scores $S = 34.0 / 100$.
   * *Decision:* `E_105` in Zone A is **Selected (Rank #1)**.
8. **Violation / Score Explanation:** Generates an explainable scoring breakdown in the JSON decision trace: `"RANKING [SE-01]: Candidate E_105 (Zone A) ranked #1 with Soft Score = 88.5 (Energy: +40.0, Commute: +26.0, Fairness: +22.5) > Candidate E_106 (Score = 34.0)."`.
9. **Bibliographic Source:** **Van den Bergh et al. (2013)**, Section 3, Table 9 (*Travel cost*), Table 10 (*Balance / Fairness*), Table 11 (*Preferences*), and **Yaoyuenyong & Nanthavanij (2005)** (*Energy-based workforce scheduling*).