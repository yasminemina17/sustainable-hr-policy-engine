# Constraint Families — Two-Scenario Scope (SC-01 and SC-02)

<<<<<<< HEAD
## 1. Taxonomy Overview
=======
## 1. Basis
The families are derived from the steps of two anchor scenarios documented in `hr_workflow_model.md`:
- **SC-01 – Leave Request Approval** (workflow, authorization, eligibility, deadline).
- **SC-02 – Sustainable Shift & Workspace Allocation** (work and rest time, workspace capacity, health and safety, sustainability and fairness).

Each family is kept only because a concrete scenario step triggers it. They are candidate categories, not a mandatory final taxonomy. This file is the single reference for family names and numbering; earlier drafts with conflicting numbering are superseded.
>>>>>>> cf73a00 (Update assumptions register)

## 2. Families

| Family ID | Family name | Scenario | Step that triggers it | Representative constraint | Tier | Classification |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| FAM-01 | Workflow & Sequence | SC-01 | HR Officer records the final decision | C01 – Approval Before Final Decision | 1 HARD | Functional (sequence) |
| FAM-02 | Authorization | SC-01 | Line manager records the decision | C02 – Approval Authorization | 1 HARD | Authorization |
| FAM-03 | Business & Decision | SC-01 | Request is checked for eligibility | C03 – Leave Eligibility Decision | 1 HARD | Decision-oriented |
| FAM-04 | Temporal | SC-01 | Request waits for the manager's decision | C04 – Manager Decision Deadline | 1 HARD | Temporal (with escalation effect) |
| FAM-05 | Work & Rest Time | SC-02 | Engine checks a proposed shift assignment | C05 – Minimum Daily Rest | 1 HARD | Temporal and decision-oriented |
| FAM-06 | Workspace Capacity | SC-02 | Engine checks the proposed room | C06 – Room Capacity Limit | 1 HARD | Decision-oriented (resource limit) |
| FAM-07 | Occupational Health & Safety | SC-02 | Engine checks night-shift eligibility | C07 – Night Shift Fitness and Duration | 1 HARD | Decision-oriented (eligibility and threshold) |
| FAM-08 | Sustainability & Fairness | SC-02 | Engine ranks the feasible candidates | C08 – Eco-Zone Consolidation Preference | 2 SOFT | Decision-oriented (weighted ranking) |

## 3. Two-tier principle
Tier 1 HARD constraints must hold for a candidate to be feasible. Tier 2 SOFT preferences only rank candidates that passed Tier 1 (ASM-06). SC-01 uses Tier 1 only.

## 4. Link to sustainable HRM
- **Social dimension:** fair, auditable leave handling (SC-01) and protection of rest and health (FAM-05, FAM-07).
- **Environmental dimension:** workspace consolidation to reduce energy use (FAM-08).
This is a project framing, not a literature claim. Evidence for it belongs in Section 02.

## 5. Candidate families not selected for now
Workload equity (weekend and night shift distribution) and commute sustainability may become a second FAM-08 example later, if the literature review and prototype show it is needed (see UQ-07).