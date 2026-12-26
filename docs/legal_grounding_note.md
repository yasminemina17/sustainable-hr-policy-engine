# Legal Grounding Note and Corrections to Earlier Drafts

## 1. Role of the Directive

Directive 2003/88/EC is used as a reference point for thresholds in FAM-05 (C05) and FAM-07 (C07), which are active in SC-02. Under ASM-01 the project rules are illustrative organizational policies, not statutory compliance rules. Check every article wording below against the official EUR-Lex text before citing it in the thesis.

## 2. Corrected wording

| Earlier wording | Corrected wording |
| :-- | :-- |
| Art. 3: "11 hours between shifts" | Art. 3: minimum daily rest of 11 consecutive hours per 24-hour period. Applying it between consecutive shifts is a project operationalization (ASM-09). |
| Art. 6: "48 h cap per 7-day rolling window" | Art. 6: average weekly working time, including overtime, not exceeding 48 hours. The averaging is over a reference period (see Art. 16), so it is not a fixed cap on each single week. Not used by a representative constraint. |
| Art. 8: "night shift must not exceed 8 h" | Art. 8(1): normal hours of night workers must not exceed an average of 8 hours per 24-hour period. Art. 8(2): for night workers whose work involves special hazards or heavy physical or mental strain, 8 hours in any 24-hour period during which they perform night work is an absolute limit. C07 applies 8 hours per shift as a project simplification (ASM-09). |
| Art. 9 (not cited before) | Art. 9(1)(a): night workers are entitled to a free health assessment before assignment and thereafter at regular intervals. This is a right of the worker; requiring a valid clearance before a night assignment is an organizational policy [HYP], not a Directive requirement. |
| Art. 4: "30-minute break if shift > 6 h" | Art. 4: a rest break where the working day exceeds six hours. Duration and terms are set by collective agreements or national law, so the 30 minutes was a project assumption. Not used by a representative constraint. |
| Art. 7 (not used) | Art. 7: at least four weeks of paid annual leave. Context for the leave balance in C03, not a rule the engine enforces. |

## 3. Corrected formulation of the former CON-02 (leave protection in shift scheduling)

Earlier formula: not exists a leave r covering the shift date, OR exists any waiver w. The error: the waiver was not tied to the same employee, date range or leave type, and the medical exclusion was ignored.

Corrected: for an employee e assigned to shift s, for every leave r of e with s.date in [r.start, r.end], the assignment is allowed only if r.type = LEAVE (not MEDICAL) and there exists a waiver w of e with type EMERGENCY_WAIVER, with w.approved_by not empty and different from e, and s.date in [w.start, w.end].

**Status:** The former CON-02 is kept as a reference. It is not one of the eight representative constraints. It is a candidate cross-scenario link (approved leave from SC-01 making an employee unavailable in SC-02) pending UQ-06.
