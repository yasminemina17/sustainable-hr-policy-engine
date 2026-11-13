# HR Policy Constraint Families: Classification and Justification

## 1. Overview
In alignment with the Model-Driven Engineering (MDE) separation of concerns principle (da Silva, 2015; Kotamarthi et al., 2015), our HR assignment and scheduling scenario separates operational domain logic into distinct, modular policy families. Based on European labor regulations (Directive 2003/88/EC) and established personnel scheduling taxonomies (Van den Bergh et al., 2013), we structure our domain into five complementary constraint families that distinguish between non-negotiable legal/operational boundaries (**Hard Constraints**) and optimization/sustainability objectives (**Soft Preferences**).

## 2. The Five Constraint Families

### Family 1: Work & Rest Time Regulations (WR)
* **Scope:** Governs daily and weekly working time limits, minimum consecutive rest intervals between shifts, mandatory in-shift breaks, and maximum consecutive working days.
* **Nature:** Primarily **Hard Constraints** (legal and regulatory compliance), with optional soft buffers.
* **Scientific & Legal Justification:** Grounded in Articles 3, 4, 5, and 6 of the EU Working Time Directive (2003/88/EC), which mandate a minimum of 11 consecutive hours of daily rest and a 48-hour maximum average working week to prevent acute and chronic worker fatigue. In scheduling literature, Van den Bergh et al. (2013) classify these under core time-related constraints (Table 12).

### Family 2: Competencies, Qualifications & Workspace Equipment (CQ)
* **Scope:** Ensures that an employee assigned to a specific task, shift, or physical workspace possesses the required technical skills, valid certifications, hierarchical grade, and compatible workspace equipment.
* **Nature:** Primarily **Hard Constraints** (task eligibility and workspace capacity), with **Soft Constraints** when hierarchical skill substitution or downgrading is permitted at a penalty cost.
* **Scientific Justification:** Van den Bergh et al. (2013) demonstrate that over 75% of real-world personnel scheduling models enforce hard coverage and skill-matching constraints (Tables 5, 7, and 8) to guarantee operational continuity and service quality.

### Family 3: Health, Safety & Medical Aptitudes (HS)
* **Scope:** Enforces medical restrictions, night-work health assessments, ergonomic job rotation limits, and physical energy capacity thresholds to protect vulnerable workers or employees with documented medical restrictions.
* **Nature:** **Hard Constraints** (medical prohibitions and hazardous night-work limits) and **Soft Constraints** (ergonomic rotation and fatigue minimization).
* **Scientific & Legal Justification:** Supported by Articles 8 and 9 of Directive 2003/88/EC (limiting hazardous/straining night work to 8 hours per 24-hour period and mandating transfer to day work upon health issues) and by ergonomic scheduling models reviewed in Van den Bergh et al. (2013), such as Asensio-Cuesta et al. (2012) and Yaoyuenyong & Nanthavanij (2005).

### Family 4: Contractual Rules, Availability & Leave (CA)
* **Scope:** Respects employment contract types (full-time, part-time, casual), contracted weekly hour targets, approved paid annual leave, and declared unavailability windows.
* **Nature:** **Hard Constraints** (contractual bounds and approved leave) and **Soft Constraints** (employee requests for specific days/shifts off).
* **Scientific & Legal Justification:** Grounded in Article 7 of Directive 2003/88/EC (minimum 4 weeks paid annual leave) and Van den Bergh et al. (2013) Table 2 (contract types) and Table 12 (days/shifts on/off).

### Family 5: Sustainability & Ergonomic Soft Preferences (SE)
* **Scope:** Optimizes resource and energy efficiency (e.g., workspace zone consolidation to reduce HVAC/lighting energy overhead, minimizing employee commuting distance/emissions) alongside social sustainability (fairness and workload balance across staff).
* **Nature:** **Soft Preferences** (weighted scoring and candidate ranking among feasible assignments).
* **Scientific Justification:** Van den Bergh et al. (2013) highlight travel distance/cost minimization (Table 9), workload fairness/balance (Table 10), and employee preferences (Table 11) as critical multi-objective criteria that differentiate modern, sustainable human-centric scheduling from purely cost-driven allocation.