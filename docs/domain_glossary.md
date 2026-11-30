# Domain Glossary — Executable Sustainable HR Policy Engine

**Milestone:** Month 1 Gate (Deliverable 3)  
**Team:** Team 1 (M2 GLSD)

---

| Term / Entity | Category | Formal Definition | Key Attributes |
| :--- | :--- | :--- | :--- |
| **Employee** | Core Domain Entity | An individual staff member subject to HR scheduling, statutory labor protections, health clearances, and workspace allocation rules. | `employee_id`, `name`, `role`, `contract_hours_max`, `night_certified`, `commute_mode`, `weekly_hours_assigned` |
| **Shift** | Core Domain Entity | A scheduled work period with defined start/end timestamps, shift classification, and staffing requirements. | `shift_id`, `date`, `start_time`, `end_time`, `duration_hours`, `shift_type` (`DAY`, `EVENING`, `NIGHT`, `WEEKEND`) |
| **Room** | Core Domain Entity | A physical workspace or office zone characterized by seating capacity, equipment, and energy/eco-zone classification. | `room_id`, `zone_name`, `max_capacity`, `current_occupancy`, `eco_tier` (`ECO_CORE`, `STANDARD`) |
| **ExceptionRequest** | Governance Entity | A formally approved deviation record (e.g., medical leave, annual leave, or emergency operational waiver) that modifies rule applicability for a specific employee and time window. | `request_id`, `employee_id`, `exception_type` (`LEAVE`, `MEDICAL`, `EMERGENCY_WAIVER`), `start_date`, `end_date`, `approved_by` |
| **PolicyModel** | MDE Artifact | The root declarative model authored in the HR Policy DSL containing metadata, parameter thresholds, and a collection of rules. | `policy_id`, `version`, `effective_date`, `rules[]` |
| **HardRule** | Policy Construct (Tier 1) | A mandatory statutory, safety, or operational constraint that must be strictly satisfied; any violation immediately disqualifies the candidate assignment. | `rule_id`, `family_id`, `severity = HARD`, `condition_expr`, `violation_message` |
| **SoftPreference** | Policy Construct (Tier 2) | A non-mandatory sustainability, ergonomic, or fairness objective assigned a normalized weight to score and rank feasible assignments. | `rule_id`, `family_id`, `severity = SOFT`, `weight` (`0.0..1.0`), `score_expr` |
| **StaticValidator** | Engine Component | Pre-execution MDE verification component that inspects a parsed `PolicyModel` for duplicate IDs, contradictory thresholds, and out-of-range weights. | `validate(policy_model) -> ValidationReport` |
| **PolicyInterpreter** | Engine Component | Two-tier execution runtime that evaluates candidate assignments against validated `HardRule` and `SoftPreference` definitions. | `evaluate(policy_model, context) -> DecisionTrace` |
| **DecisionTrace** | Output Artifact | A deterministic, human- and machine-readable JSON audit record explaining hard rule pass/fail outcomes, soft preference scores, and the final decision. | `trace_id`, `candidate_id`, `feasible` (`bool`), `hard_results[]`, `soft_scores[]`, `total_score`, `summary` |
