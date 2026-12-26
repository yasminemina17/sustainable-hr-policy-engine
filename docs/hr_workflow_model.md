# HR Workflow Models — SC-01 and SC-02

## Part A – SC-01 Leave Request Approval

### A.1 Workflow card

- **Actors:** Employee, Line Manager, HR Officer, Policy Engine.
- **Trigger event:** The employee submits a leave request.
- **Inputs:** leave type, start date, end date, employee data (balance, line manager).
- **Preconditions:** The employee exists with a line manager (ASM-03) and the balance data is available (ASM-04).
- **Expected outcome:** A final decision (APPROVED or REJECTED) is recorded and the employee is notified, with every rule check logged.
- **Output:** final decision, notification, decision trace.

### A.2 Diagram

```mermaid
flowchart TD
    subgraph EMP["Employee"]
        S(["Start"]) --> A1["Submit leave request<br/>type, start, end"]
        N1["Receive notification"] --> E1(["End"])
    end
    subgraph SYS["Policy Engine"]
        D1{"C03: eligibility<br/>conditions satisfied?"}
        R1["Reject request<br/>log failed condition"]
        P1["Status PENDING_MANAGER<br/>5-day deadline starts (C04)"]
        T1{"C04: deadline exceeded<br/>without manager decision?"}
        O1["Flag OVERDUE<br/>notify HR Officer"]
        D2{"C02: approver is the line manager<br/>and not the requester?"}
        X3["Block decision<br/>log violation"]
        D4{"C01: manager decision<br/>recorded before final decision?"}
        X4["Block final decision<br/>log violation"]
    end
    subgraph MGR["Line Manager"]
        M1["Review request and<br/>record approve or reject"]
    end
    subgraph HR["HR Officer"]
        H1["Verify and record<br/>final decision"]
    end
    A1 --> D1
    D1 -- No --> R1 --> N1
    D1 -- Yes --> P1 --> M1
    P1 -.-> T1
    T1 -- Yes --> O1
    T1 -- No --> M1
    M1 --> D2
    D2 -- No --> X3 --> M1
    D2 -- Yes --> D4
    D4 -- No --> X4
    D4 -- Yes --> H1 --> N1
```

### A.3 Steps, decisions and exceptions

| Step | Activity | Actor | Rule checked | Exception handling |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Submit leave request | Employee | none | none |
| 2 | Check eligibility | Policy Engine | C03 | Ineligible: reject, log the failed condition, notify employee |
| 3 | Start pending status and deadline | Policy Engine | C04 | Deadline exceeded: flag OVERDUE, notify HR Officer (manager still decides) |
| 4 | Review and record decision | Line Manager | C02 | Unauthorized approver or self-approval: block and log |
| 5 | Verify and record final decision | HR Officer | C01 | No earlier manager decision: block and log |
| 6 | Notify employee | Policy Engine | none | none |

---

## Part B – SC-02 Sustainable Shift & Workspace Allocation

### B.1 Workflow card

- **Actors:** Shift Planner, Employee, Policy Engine (Facility Manager is a candidate data owner, UQ-08).
- **Trigger event:** The Shift Planner submits candidate assignments (employee, shift, room).
- **Inputs:** employee data (previous shift, night certification), shift data (time, type, duration), room data (capacity, eco tier), building occupancy, policy parameters.
- **Preconditions:** Data is available and structured (ASM-04); parameters are defined (ASM-09).
- **Expected outcome:** Infeasible candidates are rejected with reasons; feasible candidates are ranked by soft score; the Planner selects one; a decision trace is produced.
- **Output:** ranked list, selected assignment, decision trace.

### B.2 Diagram

```mermaid
flowchart TD
    subgraph PL["Shift Planner"]
        S(["Start"]) --> P1["Submit candidate assignments<br/>employee, shift, room"]
        P5["Select assignment<br/>from ranked list"] --> E1(["End"])
        P6["Adjust candidates<br/>or request policy review"] --> P1
    end
    subgraph ENG["Policy Engine"]
        T1{"C05: rest >= min_rest_hours?"}
        T2{"C07: night shift requires valid<br/>certificate and duration <= max?"}
        T3{"C06: room count + 1 <= capacity?"}
        RJ["Reject candidate<br/>log failed rule and reason"]
        F{"Any feasible<br/>candidate left?"}
        SC["Tier 2: compute C08 score<br/>rank feasible candidates"]
        TR["Produce decision trace"]
    end
    P1 --> T1
    T1 -- No --> RJ
    T1 -- Yes --> T2
    T2 -- No --> RJ
    T2 -- Yes --> T3
    T3 -- No --> RJ
    T3 -- Yes --> F
    RJ --> F
    F -- No --> TR --> P6
    F -- Yes --> SC --> TR --> P5
```

### B.3 Steps, decisions and exceptions

| Step | Activity | Actor | Rule checked | Exception handling |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Submit candidate assignments | Shift Planner | none | none |
| 2 | Check minimum rest | Policy Engine | C05 (Tier 1) | Rest too short: reject candidate, log interval |
| 3 | Check night eligibility | Policy Engine | C07 (Tier 1) | No valid certificate or duration too long: reject, log condition |
| 4 | Check room capacity | Policy Engine | C06 (Tier 1) | Room full: reject, log room and count |
| 5 | Rank feasible candidates | Policy Engine | C08 (Tier 2) | No ECO_CORE room available: all scores 0, preference bypassed |
| 6 | Produce trace and present ranking | Policy Engine | none | No feasible candidate: report to the Planner, who adjusts candidates or requests a policy review |
| 7 | Select assignment | Shift Planner | none | none |

**Candidate exception, not yet confirmed:** an employee becomes unavailable after an approved leave from SC-01 (UQ-06).
