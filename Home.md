# Áncora GOH — Engineering Documentation

**Academic timetabling, resource allocation, and schedule generation.**

Áncora GOH models academic activities, their participants and required resources, their time restrictions, and the process of producing usable timetables. It is intended to be adaptable to multiple levels of education rather than embedding the policies of any one educational system.

This wiki is an **English engineering adaptation** of the original *Áncora GOH 2.0 — Generación y Organización de Horarios Docentes* work (2010), informed by its historical VB6 predecessor and the PHP/PostgreSQL codebase. It is not a literal page-by-page translation. The original research and design intent are preserved where possible; historical institutions, approval forms, country-specific deployment arguments, financial assumptions, and thesis formalities have been separated from the technical specification.

> **Documentation status:** reconstructed historical design specification. Statements about intended behavior do **not** certify that every feature works in the current PHP repository. The ongoing modernization project must reconcile these pages with code and tests before a release can claim implementation conformance.

## Start here

| Area | Pages |
| --- | --- |
| Foundations | [[System-Overview]] · [[Academic-Planning-Workflow]] · [[Glossary]] |
| Domain | [[Domain-Model]] · [[Time-and-Periodicity]] · [[Activities-and-Student-Groups]] · [[Resources-and-Assignments]] |
| Rules | [[Constraints-and-Inheritance]] · [[Educational-Workload]] |
| System | [[Functional-Requirements]] · [[Use-Cases]] · [[Architecture]] · [[Data-Model]] |
| Algorithms | [[Generation-Algorithm]] · [[MPI-and-Placement]] · [[Prioriza-in-Timetabling]] |
| Delivery | [[Analytics-and-Reporting]] · [[Security-and-Operations]] · [[Deployment-and-Errors]] · [[Verification-and-Validation]] |
| Historical reference | [[Historical-Research-and-References]] · [[Historical-Diagrams]] · [[Feasibility-and-Research-Metrics]] · [[Source-to-Wiki-Map]] · [[Documentation-Maintenance]] |

## Historical code and project tracking

- [Áncora GOH — PHP/PostgreSQL](https://github.com/rafageist/ancora-goh): web version whose modernization is in progress.
- [Áncora — VB6](https://github.com/rafageist/ancora-vb6): earlier desktop implementation, valuable for understanding original behavior and regression scenarios.
- [Modernization epic](https://github.com/rafageist/ancora-goh/issues/1): implementation planning and change tracking.
- Prioriza is a distinct decision-prioritization research method; this wiki documents its **use within the timetable generator**, not a complete specification of its independent discrete and continuous variants.

## Reader convention

- **Historical design** means the behavior specified in the 2010 source.
- **Implementation status unknown** means the wiki has not independently established a tested modern implementation.
- **Proposed verification** describes tests to add, not results already achieved.
- Page references such as *Thesis §2.2.4* identify provenance, not GitHub code line numbers.
