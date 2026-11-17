# Constraint Families

## Context and Selection Logic
In his Month 1 guidelines, Dr. Hariche suggested four initial candidate categories to investigate: *Workflow and sequence*, *Authorization*, *Business and decision*, and *Temporal constraints*. Instead of copying those labels blindly, we adapted and justified our constraint families based on the actual HR scheduling and workspace allocation scenarios of our prototype.

Our engine evaluates candidate shift and room assignments against five main policy families:

## 1. Work and Rest Scheduling (`FAM-01`)
* **What it covers:** Shift durations, weekly hour limits, and mandatory rest periods between shifts (temporal and business constraints).
* **Why we need it:** Any valid employee schedule must respect labor regulations (such as EU Directive 2003/88/EC) and prevent overwork.
* **Initial representative constraint:** `WR-01` (Minimum Daily Rest Between Shifts).

## 2. Workspace and Resource Assignment (`FAM-02`)
* **What it covers:** Room capacity limits, equipment matching (e.g., accessible desks or dual monitors), and single-room occupancy per time slot (business and structural constraints).
* **Why we need it:** Scheduling an employee to a shift is useless if there is no valid physical desk or required equipment available for them.
* **Initial representative constraint:** `WS-01` (Maximum Room Capacity).

## 3. Authorization and Role Governance (`FAM-03`)
* **What it covers:** Who is allowed to create, modify, or approve schedule exceptions and policy overrides (authorization and workflow sequence constraints).
* **Why we need it:** Operational policies require clear role boundaries so regular employees cannot self-approve overtime or rule exceptions.
* **Initial representative constraint:** `AU-01` (No Self-Approval of Exceptions).

## 4. Health, Ergonomics, and Safety (`FAM-04`)
* **What it covers:** Night-shift limits, consecutive night rotations, and ergonomic workstation requirements (temporal and safety constraints).
* **Why we need it:** Long-term HR planning must protect worker health and fatigue levels, as highlighted in personnel scheduling literature (Van den Bergh et al., 2012).
* **Initial representative constraint:** `HS-01` (Maximum Consecutive Night Shifts).

## 5. Sustainability and Fairness Preferences (`FAM-05`)
* **What it covers:** Soft preferences for energy-efficient rooms (e.g., daylight zones, consolidated floor usage) and fair distribution of undesirable shifts.
* **Why we need it:** Unlike hard rules that reject a schedule, soft rules let the engine rank valid options according to ecological and fairness goals.
* **Initial representative constraint:** `SU-01` (Prefer High-Efficiency Workspace Zone).