# Domain Glossary: Executable Sustainable HR Policy Engine (Team 1)

## 1. Core Policy Engine Concepts
* **Policy Rule:** A formal statement expressed in the Domain-Specific Language (DSL) that governs operational HR decisions without modifying application code.
* **Hard Constraint:** A strict, mandatory condition that must be satisfied for an assignment or schedule to be valid (e.g., minimum rest period, maximum room capacity). It can never be overridden by a soft preference.
* **Soft Preference:** A configurable optimization goal used to rank or select among valid options (e.g., choosing a workspace with lower estimated energy use).
* **Decision Trace:** A structured JSON output produced by the engine explaining which rules were triggered, why a candidate was accepted or rejected, and how options were ranked.

## 2. Family A: Work and Rest Concepts
* **Employee Availability:** Time windows during which an employee is eligible to be scheduled for work.
* **Shift Duration:** The total length of a scheduled work period (in hours).
* **Previous Shift End Time:** The timestamp marking when an employee completed their last work shift, used to calculate elapsed rest.
* **Required Rest Interval:** The mandatory minimum rest duration (in hours) required between two consecutive shifts.

## 3. Family B: Workspace Assignment Concepts
* **Workspace Capacity:** The maximum number of employees allowed in a specific room or workspace simultaneously.
* **Current Occupancy:** The number of employees currently assigned to a workspace during a given time slot.
* **Workspace Equipment:** Technical or physical resources available in a workspace (e.g., dual monitors, videoconferencing setup, ergonomic desk).
* **Employee Equipment Needs:** Specific hardware or workspace features required by an employee to perform their shift tasks.

## 4. Family C: Sustainability Concepts
* **Estimated Energy Use:** A measurable proxy indicator representing the energy consumption rate of a workspace (e.g., kWh per hour or efficiency tier).
* **Space Utilization Ratio:** The proportion of occupied seats relative to total workspace capacity, used to avoid powering large rooms for very few people.