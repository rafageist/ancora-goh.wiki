# Source-to-Wiki Transformation Map

This map describes how the **technical/scientific substance** of the 2010 thesis was reorganized into the new English engineering wiki. It is an editorial adaptation, **not a complete line-by-line translation**.

| Original thesis area | English wiki destination | Treatment |
| --- | --- | --- |
| Introduction | [[System-Overview]], [[Academic-Planning-Workflow]] | Generalized problem, objectives and scope |
| Chapter 1: planning process and differences across educational levels | [[Academic-Planning-Workflow]], [[Domain-Model]], [[System-Overview]] | Converted to technology-neutral process and domain requirements |
| Chapter 1: timetabling problem and state of the art | [[System-Overview]], [[Historical-Research-and-References]] | Original mathematical motivation kept; 2010 comparisons identified as historical |
| Chapter 1: PHP, PostgreSQL and jQuery selection | [[Architecture]], [[Deployment-and-Errors]] | Listed as legacy implementation context, not modern defaults |
| Chapter 2: time and planning projects | [[Time-and-Periodicity]] | Definition of plans, periods and time slots preserved |
| Chapter 2: activity breakdown and groups | [[Activities-and-Student-Groups]] | Dynamic grouping and sequencing preserved |
| Chapter 2: resources and assignment | [[Resources-and-Assignments]] | Eligibility, resource priority, capacity and movement preserved |
| Chapter 2: time restrictions, HRT, conditional restrictions | [[Constraints-and-Inheritance]] | Detailed directional/non-transitive semantics preserved |
| Chapter 2: educational hygiene | [[Educational-Workload]] | Explained as planner-configured effort proxy |
| Chapter 3: actors, use cases, functional requirements | [[Functional-Requirements]], [[Use-Cases]] | Role and use-case catalogue reconstructed |
| Chapter 3: non-functional requirements | [[Functional-Requirements]], [[Security-and-Operations]] | Historical qualitative targets separated from proposed testable criteria |
| Chapter 4: algorithm and activity placement | [[Generation-Algorithm]], [[MPI-and-Placement]] | Core heuristic and selection trade-offs reconstructed |
| Chapter 4: PriorizA within generator | [[PriorizA-in-Timetabling]] | Discrete method, mathematics and original timetabling role preserved |
| Chapter 4: design classes/packages, data and deployment diagrams | [[Architecture]], [[Data-Model]], [[Historical-Diagrams]] | English descriptions with original technical figures archived |
| Chapter 4: UI, help, error handling | [[Analytics-and-Reporting]], [[Deployment-and-Errors]] | Converted from 2010-specific presentation to behavior and operational considerations |
| Chapter 5: feasibility | [[Feasibility-and-Research-Metrics]] | Historical estimate separated from current planning; contradictions flagged |
| Conclusions and recommendations | [[System-Overview]], [[Verification-and-Validation]] | Recast as goals and validation requirements, not product claims |
| Original bibliography | [[Historical-Research-and-References]] | Selected research references and context retained |
| Appendix 1–2: old products and algorithms | [[Historical-Research-and-References]] | Treated as a historic snapshot, not current competitor research |
| Appendix 3–4: old screenshots and signed endorsements | **Not republished** | Excluded from public documentation for relevance/privacy reasons |
| Appendix 5: individual transaction tables | [[Use-Cases]] | Use cases summarized into current English contracts; not a verbatim appendix translation |

## Important limits

- The 2010 thesis documents a **proposed design**; this is not an audit of today's code.
- The old illustrations retain their original labels where archived; textual specifications are English.
- Detailed original annexes, personal acknowledgments, signatures, and local financial context have not been reproduced.
- Before release, maintainers should link each specification to actual code, a verified test case or an explicitly identified missing feature.

## Suggested next revision

If strict archival completeness is required, commission a separate **annotated English translation of the complete 2010 thesis**, retaining original pagination. It should not replace the concise maintainable engineering documentation used by the software project.
