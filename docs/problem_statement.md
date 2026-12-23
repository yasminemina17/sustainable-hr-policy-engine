# Problem Statement: Executable Policy Engine for Sustainable HRM

<<<<<<< HEAD
## 1. Context & Motivation

**Human Resources (HR)** departments must enforce complex operational and regulatory policies governing shift rostering, statutory rest windows, leave exceptions, workspace utilization, and employee well-being. Simultaneously, modern organizations pursue environmental and social sustainability goals—such as minimizing commuter emissions, consolidating off-peak office occupancy to reduce HVAC energy consumption, and distributing undesirable shifts equitably.
=======
## 1. Anchor scenarios

**SC-01 – Leave Request Approval.** An employee submits an annual leave request. It is checked for eligibility, reviewed by the employee's line manager, and the HR Officer records the final decision. The rules concern the order of decisions, who may approve, the eligibility conditions and a decision deadline.
>>>>>>> cf73a00 (Update assumptions register)

**SC-02 – Sustainable Shift & Workspace Allocation.** A Shift Planner proposes assigning employees to shifts and rooms. Mandatory rules protect rest time, night-work health conditions and room capacity. Among the feasible assignments, weighted sustainability preferences, such as consolidating staff in energy-efficient zones, rank the options.

Together the scenarios cover the social dimension (fair, auditable decisions, protected rest and health) and the environmental dimension (energy-aware workspace use) of sustainable HRM. This is a project framing, not a literature claim.

## 2. Operational problem
In many organizations these rules are written in handbooks and emails, or hardcoded in application logic. This causes four problems:
- **Late detection:** violations such as self-approval, a skipped approval, a missed deadline or insufficient rest are found only after the fact.
- **High evolution cost:** a policy change requires a developer to edit, retest and redeploy code.
- **Hidden contradictions and mixed priorities:** conflicting rules go unnoticed, and mandatory rules are mixed with weighted preferences.
- **Opaque decisions:** a rejected, delayed or lower-ranked option does not come with an explanation of which rule applied.

<<<<<<< HEAD
## 2. Core Engineering Problem
=======
## 3. Actors
>>>>>>> cf73a00 (Update assumptions register)

| Actor | Scenario | Role |
| :-- | :-- | :-- |
| Employee | SC-01, SC-02 | Submits leave requests; is the subject of shift assignments. |
| Line Manager | SC-01 | Records the approval or rejection decision. |
| HR Officer | SC-01 | Records the final decision; is notified of overdue requests. |
| Shift Planner | SC-02 | Proposes candidate shift and room assignments and selects from the ranking. |
| Facility Manager (candidate, UQ-08) | SC-02 | Owns room capacity and eco-zone data. |
| HR Policy Author | SC-01, SC-02 | Defines and maintains the policy rules. |
| Policy Engine (system) | SC-01, SC-02 | Validates policies, checks rules, ranks candidates and produces a trace. |

<<<<<<< HEAD
**High Evolution Cost:** Every statutory amendment (e.g., labor law rest thresholds) or organizational sustainability update requires developer intervention, code refactoring, regression testing, and full redeployment.

**Absence of Pre-Execution Validation:** Contradictory rules (e.g., requiring a minimum rest period longer than the interval between consecutive assigned shifts) remain undetected until runtime failures or compliance violations occur.

**Conflation of Hard Compliance and Soft Preferences:** Imperative code struggles to separate non-negotiable legal constraints from weighted soft sustainability preferences without brittle conditional nesting.

**Opaque Decision Making:** When a shift or workspace assignment is rejected or ranked lower, traditional systems fail to produce an auditable, human-readable trace explaining which rules triggered the outcome.

## 3. Proposed Model-Driven Engineering (MDE) Solution

We propose an Executable Sustainable HR Policy Engine built on Model-Driven Engineering principles:

**Declarative Policy DSL:** An external, human-readable textual Domain-Specific Language **(TextX)** allowing HR Policy Authors to specify typed rules across five constraint families **(FAM-01 through FAM-05)**, explicitly distinguishing HARD constraints from weighted SOFT preferences.

**Static Conflict Validator:** A pre-execution model processor that detects contradictory thresholds, duplicate rule identifiers, and invalid weight bounds before any schedule is evaluated.

**Two-Tier Policy Interpreter:** A deterministic execution engine that first filters candidate assignments against Tier 1 HARD statutory/operational rules, then ranks feasible candidates using Tier 2 SOFT sustainability and equity preferences.

**Explainable Decision Trace:** A structured JSON output detailing every evaluated rule ID, pass/fail status, penalty/reward contribution, and final decision rationale.

## 4. Scope & Boundaries

**In Scope:** Policy metamodel and textual grammar design; static rule validation; deterministic two-tier policy evaluation over employee, shift, room, and exception datasets; structured JSON decision trace generation; empirical evaluation of expressiveness, execution speed, and policy evolution effort.

**Out of Scope:** Full enterprise payroll processing, biometric time-clock hardware integration, and large-scale combinatorial metaheuristic solver development (our engine acts as a deterministic policy verification, filtering, and preference-scoring engine).

## 5. Research Questions

**RQ1 (Expressiveness):** How can a declarative Domain-Specific Language (DSL) represent both mandatory statutory HR rules and weighted soft sustainability preferences in a unified, human-readable syntax?

**RQ2 (Static Validation & Execution):** How can an MDE validation and execution pipeline detect contradictory policy rules prior to runtime while producing deterministic, explainable JSON decision traces?

**RQ3 (Policy Evolution):** To what extent does externalizing HR policies into declarative DSL models reduce modification effort and defect risk during regulatory or organizational updates compared to imperative code?

**RQ4 (Empirical Evaluation):** How accurately and efficiently does the proposed engine evaluate realistic multi-constraint HR scheduling and workspace allocation scenarios?
=======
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
>>>>>>> cf73a00 (Update assumptions register)
