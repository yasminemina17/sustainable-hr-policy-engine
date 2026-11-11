# Requirement-Source Table: Executable Sustainable HR Policy Engine (Team 1)

| Req ID | Policy Family | Requirement Description | Constraint Type | Operational Source / Scenario Context |
| :--- | :--- | :--- | :--- | :--- |
| REQ-A1 | Work & Rest | An employee must be marked as available during the requested shift time window. | Hard Constraint | Project Brief - Family A (Shift Scheduling) |
| REQ-A2 | Work & Rest | Shift duration must not exceed the maximum allowed hours per shift. | Hard Constraint | Project Brief - Family A (Fatigue Prevention) |
| REQ-A3 | Work & Rest | Elapsed time since the previous shift end time must be greater than or equal to the required rest interval. | Hard Constraint | Project Brief - Family A (Mandatory Rest Rule) |
| REQ-B1 | Workspace Assignment | Current workspace occupancy plus the new assignment must not exceed workspace capacity. | Hard Constraint | Project Brief - Family B (Room Capacity Limit) |
| REQ-B2 | Workspace Assignment | The assigned workspace must provide all equipment required by the employee for the shift. | Hard Constraint | Project Brief - Family B (Equipment Matching) |
| REQ-C1 | Sustainability | Prefer valid workspaces with lower estimated energy consumption per hour. | Soft Preference | Project Brief - Family C (Energy Optimization) |
| REQ-C2 | Sustainability | Prefer valid workspaces with higher space utilization ratio to avoid powering under-occupied large rooms. | Soft Preference | Project Brief - Family C (Space Consolidation) |
| REQ-ENG1 | Engine Core | Soft preferences must never override or violate any hard constraint. | Hard Constraint | Project Brief - Core Engine Semantics |
| REQ-ENG2 | Engine Core | Every policy evaluation must generate a structured JSON decision trace explaining accepted, rejected, and ranked options. | System Requirement | Project Brief - Explainability & Traceability |