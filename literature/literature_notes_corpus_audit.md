# Literature Notes & Corpus Audit (`literature/literature_notes_corpus_audit.md`)

**Project:** MDE for Sustainable HRM – Executable Policy Rules (Team 1, Master 2 GLSD)
**Updated:** December 26, 2026

## 1. Search Groups Overview (A–E)

| Group | Theme | Core References / Status |
| :--- | :--- | :--- |
| **A** | MDE & DSL Foundations | da Silva (2015), Götz et al. (2021), Dejanović et al. (2017) — verified |
| **B** | HR Scheduling & Legal Grounding | Van den Bergh et al. (2013), Directive 2003/88/EC [REG] — verified |
| **C** | Business Rules & Compliance Monitoring | Kotamarthi et al. (2015) — verified |
| **D** | Model Transformation & Formal Verification | Chabbat et al. (2020), Wang et al. (2023), Duangmalai & Dechsupa (2023) — Team 2 context |
| **E** | Decision Modeling & DMN | OMG DMN 1.5 (formal/24-01-01) — full specification study pending |

## 2. Deduplication Note

`vieraj,+5096.pdf` is an exact duplicate of Chabbat et al. (2020, *Computing and Informatics* 39(5), pp. 1022–1060, DOI `10.31577/cai_2020_5_1022`). Only the canonical entry is retained and counted.

## 3. Research Synthesis and Open Gaps

1. **Rules split across artifacts:** the project hypothesis is that HR rules are spread across prose, spreadsheets and code; the literature reviewed so far does not yet document this for HR, so it stays a hypothesis until a source is found.
2. **Hard vs. soft rules:** personnel-scheduling research (Van den Bergh et al., 2013) is the starting point for separating feasibility rules from preferences (confirm the exact section). The two-tier engine is the team's design choice, to be evaluated in Month 2–5.
3. **Dedicated transformation languages:** Götz et al. (2021) report that many claimed advantages and disadvantages lack evidence. This calls for testing the planned validator and trace output, not assuming them.
4. **Open gaps (Month 2):** textX full text; full DMN specification study with a modelling test of `C03` and `C08`; Sustainable/Green HRM review; policy-conflict detection; recent papers (2019–2026) on business rules with BPMN or UML activity diagrams; Scopus/Web of Science/SNDL searches; snowballing.
