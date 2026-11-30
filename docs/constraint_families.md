# Sustainable HR Policy Constraint Families

**Milestone:** Month 1 Gate (Deliverable 4)  
**Team:** Team 1 (M2 GLSD)

---

## 1. Taxonomy Overview

To ensure broad domain coverage across statutory compliance, operational safety, and organizational sustainability, HR policies in our engine are organized into **five orthogonal constraint families** (`FAM-01` to `FAM-05`). Following Van den Bergh et al. (2013) and Böðvarsdóttir & Stidsen (2026), each family maps cleanly to Tier 1 (`HARD` compliance) and/or Tier 2 (`SOFT` sustainability and fairness scoring).

| Family ID | Family Name | Primary Domain Focus | Default Evaluation Tier | Regulatory / Literature Grounding |
| :--- | :--- | :--- | :--- | :--- |
| **FAM-01** | **Work & Rest Time** | Daily rest intervals, maximum weekly hours, and consecutive working days. | **Tier 1 (Hard)** | EU Directive 2003/88/EC (Articles 3, 5, 6); Van den Bergh et al. (2013) |
| **FAM-02** | **Leave & Exception Handling** | Annual/medical leave protection and authorized emergency operational waivers. | **Tier 1 (Hard / Conditional)** | National Labor Codes; Kotamarthi et al. (2015) |
| **FAM-03** | **Workspace & Eco-Efficiency** | Room occupancy caps and off-peak eco-zone consolidation to cut HVAC/lighting energy. | **Tier 1 (Hard) & Tier 2 (Soft)** | Corporate ESG / Green IT & Smart Building Policies |
| **FAM-04** | **Occupational Health & Safety** | Night-shift duration limits, medical fitness certifications, and hazardous role guards. | **Tier 1 (Hard)** | EU Directive 2003/88/EC (Articles 8, 9) |
| **FAM-05** | **Workload Equity & Commute Sustainability** | Fair distribution of weekend/night shift ratios and low-emission / remote work prioritization. | **Tier 2 (Soft)** | Böðvarsdóttir & Stidsen (2026); Van den Bergh et al. (2013) |

---

## 2. Detailed Family Descriptions

### FAM-01: Work & Rest Time

Governs temporal boundaries on employee scheduling to prevent fatigue and ensure legal compliance. Rules enforce minimum uninterrupted rest between consecutive shifts (e.g., $\ge 11$ hours) and maximum cumulative working hours per 7-day rolling window (e.g., $\le 48$ hours).

### FAM-02: Leave & Exception Handling

Governs employee availability states and formal override governance. Employees on approved annual, parental, or sick leave cannot be scheduled unless an explicit, supervisor-signed `ExceptionRequest` with valid scope and timestamps overrides a non-statutory operational rule.

### FAM-03: Workspace & Eco-Efficiency

Combines physical safety capacity limits with environmental sustainability targets. Hard rules prohibit assigning more employees to a room than its certified `max_capacity`. Soft preferences reward consolidating staff into designated `ECO_CORE` zones during low-occupancy days so unoccupied building wings can enter energy-saving standby mode.

### FAM-04: Occupational Health & Safety

Enforces mandatory health preconditions and high-risk shift protections. Employees assigned to night shifts (`22:00–06:00`) must hold a valid `night_certified` medical clearance and cannot exceed 8 working hours within any 24-hour night-work period.

### FAM-05: Workload Equity & Commute Sustainability

Captures multi-objective organizational fairness and green HR goals. Soft weighted rules penalize assigning an employee significantly more weekend or night shifts than the team average, and reward remote-work or public-transit assignments that reduce Scope 3 employee commuting emissions.
