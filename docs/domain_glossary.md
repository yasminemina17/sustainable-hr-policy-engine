# Domain Glossary: Executable Sustainable HR Policy Engine

## 1. Core Policy Engine & MDE Concepts
- **Policy Rule:** A formal statement expressed in the Domain-Specific Language (`TextX` DSL) that governs operational HR decisions without modifying application code.
- **Metamodel (`.tx` Grammar):** The formal grammar defining valid entities (`Policy`, `HardRule`, `SoftRule`, `Shift`, `Room`) and syntax rules for HR policies.
- **Static Validator:** A pre-execution verification module that checks parsed policy models for domain invariants and logical contradictions before runtime evaluation.
- **Hard Constraint:** A strict, mandatory condition that must be satisfied for an assignment or schedule to be valid (e.g., minimum rest period, maximum room capacity). It can never be overridden by a soft preference.
- **Soft Preference:** A weighted optimization goal (`0.0` to `1.0`) used to rank or select among valid candidates (e.g., choosing a workspace with higher energy efficiency).
- **Decision Trace:** A structured JSON output produced by the engine explaining which rules were triggered, why a candidate was accepted or rejected, and how valid options were ranked.

## 2. Work and Rest Concepts (`FAM-01`)
- **Employee Availability:** Time windows during which an employee is eligible to be scheduled for work.
- **Shift Duration:** The total length of a scheduled work period (in hours).
- **Previous Shift End Time:** The timestamp marking when an employee completed their last work shift, used to calculate elapsed rest.
- **Required Rest Interval:** The mandatory minimum rest duration (in hours) required between two consecutive shifts.

## 3. Workspace Assignment Concepts (`FAM-02`)
- **Workspace Capacity:** The maximum number of employees allowed in a specific room or workspace simultaneously.
- **Current Occupancy:** The number of employees currently assigned to a workspace during a given time slot.
- **Workspace Equipment:** Technical or physical resources available in a workspace (e.g., dual monitors, wheelchair access, ergonomic desk).
- **Employee Equipment Needs:** Specific hardware or accessibility features required by an employee to perform their shift tasks.

## 4. Authorization and Role Governance Concepts (`FAM-03`)
- **Exception Request:** A formal request to override a standard scheduling threshold, which requires approval from an authorized role (`Manager` or `HR_Officer`) distinct from the requester.
- **Policy Author / Admin:** A privileged role (`HR_Policy_Admin`) authorized to publish or activate new `.policy` rule sets.

## 5. Health, Ergonomics, and Safety Concepts (`FAM-04`)
- **Consecutive Night Block:** A sequence of back-to-back night shifts subject to fatigue caps and mandatory recovery windows.
- **Ergonomic Load Threshold:** The maximum daily physical or cognitive workload points allowed for an employee.

## 6. Sustainability and Fairness Concepts (`FAM-05`)
- **Estimated Energy Rating:** A measurable proxy indicator representing the energy efficiency tier of a workspace zone (e.g., Grade A/B/C or kWh/h).
- **Zone Consolidation (Space Utilization):** Preferring active workspace zones over opening empty floors to reduce HVAC and lighting overhead.
- **Shift Fairness Balance:** Equitable distribution of undesirable shifts (nights/weekends) across eligible team members.