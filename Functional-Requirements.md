# Functional and Quality Requirements

*Source: thesis Chapter 3 (§§3.2–3.7); original requirements converted into technology-neutral engineering language. Original requirements are historical goals, not modern implementation certification.*

## Historical functional requirements

The 2010 source defines six top-level requirements:

| ID | Requirement (English adaptation) | Verification target |
| --- | --- | --- |
| FR-01 | Deliver the application through a web client | Browser workflows can access supported features |
| FR-02 | Authenticate users | Valid credentials open an authorized session; invalid ones do not |
| FR-03 | Generate academic timetables | The generator places permitted activities and explains remaining unplaced work |
| FR-04 | Define time restrictions for teachers, groups, places, subjects and specialties | Restrictions influence possible placements consistently |
| FR-05 | Produce statistical analyses of academic planning | Analyses report expected values from reproducible datasets |
| FR-06 | Publish timetables through the web | Authorized/guest users can consult eligible published schedules |

The use-case catalogue adds concrete responsibilities for configuring periods, activities, groups, resources, role permissions, audit traces, manual editing and analysis. See [[Use-Cases]].

## Functional domains

**Administration** — users, roles, permissions, configuration and audit traces.

**Academic organization** — specialties/programs, levels, brigades and dynamic groups per classification.

**Time organization** — planning projects, time periods, recurring patterns and restrictions.

**Activity organization** — subjects, breakdowns, templates, classifications, precedence and gaps.

**Resources** — teachers, places, portable equipment and eligibility/priorities per activity template.

**Planning** — generate, inspect, modify, exchange, fix or delete allocations, and resolve unwanted empty periods.

**Analysis and publication** — resource occupancy, restrictions, common free time, extreme first/last slots, quality and readable timetables.

## Historical non-functional requirements

The source demands legibility, ease of use, interactivity, short response times, high availability/efficiency, accuracy, effective resource utilization, supportability, portability, confidentiality, integrity, reliability and fault recovery. These are **qualitative aspirations**: the source does not establish quantitative SLOs, supported current browsers, audited security properties or modern accessibility levels.

### Modern engineering acceptance targets (proposals; not thesis claims)

- Specify observable latency and memory budgets for representative datasets.
- Adopt accessible keyboard and screen-reader behavior for critical controls.
- Prevent unauthorized reading, modification and publication of schedules.
- Verify restore-from-backup and schema upgrade procedures.
- Validate consistent results after canceled/restarted generation.
- Provide complete licensing and supply-chain inventory before public release.

These targets require separate approval and measurable tests. They should not be presented as implemented historical features.

## Requirements traceability

For each feature, link the original requirement or use case, domain concept, implementation files, tests and release status. This distinction is especially important during preservation-oriented modernization: absence from an old interface is not evidence that the requirement never existed, and its appearance in the thesis does not prove the PHP implementation is complete.
