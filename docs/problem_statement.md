# Problem Statement: Executable Policy Engine for Sustainable HRM

## 1. Anchor scenarios

**SC-01 – Leave Request Approval.** An employee submits an annual leave request. It is checked for eligibility, reviewed by the employee's line manager, and the HR Officer records the final decision. The rules concern the order of decisions, who may approve, the eligibility conditions and a decision deadline.

**SC-02 – Sustainable Shift & Workspace Allocation.** A Shift Planner proposes assigning employees to shifts and rooms. Mandatory rules protect rest time, night-work health conditions and room capacity. Among the feasible assignments, weighted sustainability preferences, such as consolidating staff in energy-efficient zones, rank the options.

Together the scenarios cover the social dimension (fair, auditable decisions, protected rest and health) and the environmental dimension (energy-aware workspace use) of sustainable HRM. This is a project framing, not a literature claim.

## 2. Operational problem

In many organizations these rules are written in handbooks and emails, or hardcoded in application logic. This causes four problems:

- **Late detection:** violations such as self-approval, a skipped approval, a missed deadline or insufficient rest are found only after the fact.
- **High evolution cost:** a policy change requires a developer to edit, retest and redeploy code.
- **Hidden contradictions and mixed priorities:** conflicting rules go unnoticed, and mandatory rules are mixed with weighted preferences.
- **Opaque decisions:** a rejected, delayed or lower-ranked option does not come with an explanation of which rule applied.

## 3. Actors

| Actor | Scenario | Role |
| :-- | :-- | :-- |
| Employee | SC-01, SC-02 | Submits leave requests; is the subject of shift assignments. |
| Line Manager | SC-01 | Records the approval or rejection decision. |
| HR Officer | SC-01 | Records the final decision; is notified of overdue requests. |
| Shift Planner | SC-02 | Proposes candidate shift and room assignments and selects from the ranking. |
| Facility Manager (candidate, UQ-08) | SC-02 | Owns room capacity and eco-zone data. |
| HR Policy Author | SC-01, SC-02 | Defines and maintains the policy rules. |
| Policy Engine (system) | SC-01, SC-02 | Validates policies, checks rules, ranks candidates and produces a trace. |

## 4. Proposed approach

Express the HR policy rules as an executable, machine-readable policy model, check it statically for contradictions, execute it on scenario data in two tiers (hard rules filter, soft preferences rank), and produce a structured decision trace naming each rule applied. The choice of the source representation is decided in `source_formalism_decision.md` from the literature evidence, not assumed here.

## 5. Scope

- **In scope:** eight constraint families across SC-01 and SC-02; policy representation; static validation; two-tier execution; decision trace; evaluation on realistic cases.
- **Out of scope:** payroll, real HRIS integration, full roster generation or optimization solvers (the engine evaluates and ranks candidate assignments, it does not build a full schedule), and timed-automata and UPPAAL verification (Team 2 per the supervisor's Team 1 document).

## 6. Research questions

- **RQ1:** How can a declarative representation express hard rules and weighted soft preferences across the eight families in one readable form?
- **RQ2:** How can contradictions be detected before execution while producing explainable decision traces?
- **RQ3:** How much does externalizing the rules reduce the effort of a policy change compared with hardcoded logic?
- **RQ4:** How accurately and efficiently does the engine evaluate realistic SC-01 and SC-02 cases?
