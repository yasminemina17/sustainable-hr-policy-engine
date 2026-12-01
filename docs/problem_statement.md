# Problem Statement: Executable Sustainable HR Policy Engine

## 1. Context & Motivation

**Human Resources (HR)** departments must enforce complex operational and regulatory policies governing shift rostering, statutory rest windows, leave exceptions, workspace utilization, and employee well-being. Simultaneously, modern organizations pursue environmental and social sustainability goals—such as minimizing commuter emissions, consolidating off-peak office occupancy to reduce HVAC energy consumption, and distributing undesirable shifts equitably.

In conventional enterprise software, these policies are either:

Scattered across natural-language PDF handbooks, requiring manual human enforcement that is slow and error-prone; or

Hardcoded inside imperative application logic (if/else conditionals tangled with database queries and user-interface controllers).

## 2. Core Engineering Problem

Hardcoding HR and sustainability rules inside general-purpose source code creates four acute engineering bottlenecks:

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
