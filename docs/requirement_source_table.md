# Requirement-to-Constraint Traceability Matrix (SC-01 and SC-02)

All entries are candidates until they are formalized as FR-xx in `functional_requirements.md`.

| Req ID | Constraint | Family | Requirement description | Source or justification | Violation detection | Status |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| REQ-C01 | C01 | FAM-01 | A final decision is accepted only after an earlier manager decision on the same request. | [SUP] example; ASM-08 | Event order and timestamps | Candidate |
| REQ-C02 | C02 | FAM-02 | The approver must be the requester's line manager and not the requester. | [SUP] example; ASM-03 | Approver identity check | Candidate |
| REQ-C03 | C03 | FAM-03 | A request reaches the manager only if dates are valid, the balance suffices and no approved leave overlaps. | [SUP] example; ASM-05, ASM-07 | Evaluate three conditions on submission | Candidate |
| REQ-C04 | C04 | FAM-04 | A request pending beyond `deadline_days` is flagged OVERDUE and the HR Officer is notified. | [SUP] example; ASM-05 | Periodic elapsed-time check | Candidate |
| REQ-C05 | C05 | FAM-05 | A shift assignment is feasible only if rest since the previous shift is at least `min_rest_hours`. | [REG] Directive 2003/88/EC Art. 3 (to verify); ASM-09 | Gap between consecutive shifts | Candidate |
| REQ-C06 | C06 | FAM-06 | A room assignment is feasible only if the room's capacity is not exceeded in the slot. | [HYP]; ASM-04 | Count assignments per room and slot | Candidate |
| REQ-C07 | C07 | FAM-07 | A NIGHT assignment requires a valid health certificate and a duration within `max_night_shift_hours`. | [REG] Directive Art. 8, 9(1)(a) (checked); certificate-before-assignment rule is [HYP]; ASM-09 | Certificate and duration check | Candidate |
| REQ-C08 | C08 | FAM-08 | Among feasible candidates, ECO_CORE rooms are preferred when occupancy is below the trigger, using a weighted score. | [HYP]; ASM-09, ASM-10 | Score and ranking visible in the trace | Candidate |
| REQ-E01 | none | Engine | The policy model is validated statically for contradictions and duplicate rule IDs before execution. | Problem statement, RQ2 | Validation report | Candidate |
| REQ-E02 | none | Engine | Every evaluation produces a decision trace listing each rule, its result and the reason. | Problem statement, RQ2 | Trace inspection | Candidate |
| REQ-E03 | none | Engine | Evaluation runs in two tiers: Tier 1 HARD rules filter candidates, then Tier 2 SOFT preferences rank the feasible ones. | Problem statement, ASM-06 | Trace shows tier order | Candidate |
