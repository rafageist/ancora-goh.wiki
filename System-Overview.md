# System Overview

*Source: original thesis, introduction and §§1.2, 1.4, 1.5, 2 and 4.*

## Problem statement

Building academic timetables is a constrained resource-allocation problem. Academic activities require combinations of student groups, instructors, locations, equipment, and time. Constraints can be strict (a room cannot host two incompatible sessions at once) or preference-based (practical sessions are best placed at particular times). Manual scheduling becomes difficult when the volume of information grows or when participants and resources must be shared among multiple plans.

Common failure modes are incomplete or late input, apparently insufficient resources, provisional timetables, late cancellation or rescheduling of activities, and violations of a coherent learning sequence. Áncora GOH aims to organize that information, support coordinated planning, generate feasible timetables, expose scheduling trade-offs, and publish results.

## Scope and principles

The original design identifies two complementary engineering problems:

1. **A flexible information model:** represent educational structures and constraints without fixing assumptions to primary school, secondary school, technical education, or university.
2. **A generation algorithm:** search for acceptable resource/time assignments in a combinatorial space where exhaustive global optimization may be impractical.

The system is not necessarily a complete school ERP or student information system. Its domain is *timetable planning*, including the academic entities needed for that operation. It can integrate with wider institutional systems through explicitly designed interfaces.

## Scheduling invariants

- A student or other indivisible participant must not be assigned to incompatible simultaneous activities.
- A single-capacity location must not host mutually incompatible simultaneous activities.
- A resource cannot be allocated beyond its supported simultaneous capacity.
- The duration of an activity must fit the allowed interval and meet its temporal rules.
- Optional resources, substitutions, precedence, intervals between sessions, and preference levels affect admissibility and/or quality.
- Travel between sites or rooms may consume a cost that should be considered when planning consecutive activities.

The source explicitly extends the simplest people-and-room collision model by accounting for **travel cost** and **transportable educational resources**.

## What makes a good timetable?

The original work rejects a universal definition of one optimal timetable. Each institution chooses the relative importance of coverage, permitted periods, location, instructor distribution, student travel, resource demand, continuity, and educational workload. A generator should therefore distinguish *required validity* from *quality objectives* and should expose the criteria used to prioritize alternatives.

## System boundaries

```mermaid
flowchart LR
    A[Academic data and resources] --> P[Planning configuration]
    C[Restrictions and preferences] --> P
    P --> G[Timetable generator]
    G --> R[Planned assignments]
    R --> I[Inspection and manual adjustment]
    I --> G
    I --> O[Analysis, publication and reports]
```

## Engineering status

This overview expresses the **historical target behavior**. A modernization must verify installed schema, actual executable paths, feature completeness, and reproducible deployment separately. See [[Verification-and-Validation]] and [[Architecture]].
