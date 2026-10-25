# Academic Planning Workflow

*Source: thesis §§1.2 and 1.4; Chapter 3 use cases.*

## Planning lifecycle

The reference process has three major stages: **collect the planning inputs → construct and adjust timetables → publish timetables**. Once an academic period begins, new information may require revisions. Publication is therefore not a one-time event.

```mermaid
flowchart TD
    A[Define planning purpose and horizon] --> B[Configure academic organization]
    B --> C[Define periods and activity requirements]
    C --> D[Register teachers, places and other resources]
    D --> E[Set availability and constraints]
    E --> F[Assign eligible resources to activities]
    F --> G[Run generator]
    G --> H[Inspect coverage and quality]
    H --> I{Acceptable?}
    I -->|No| J[Manually adjust or revise requirements]
    J --> G
    I -->|Yes| K[Publish timetable]
    K --> L[Handle subsequent changes]
    L --> H
```

## Inputs

A timetable configuration may draw on:

- Curriculum and subjects, with their breakdown into teaching activities.
- Planning start/end dates and recurring periods.
- Daily sessions, start times and time-slot durations.
- Holidays, closures, scheduled external activities and unavailable intervals.
- Participants, candidate teachers, location capacity and available equipment.
- Required groupings for each type of activity.
- Minimum/maximum intervals and sequencing requirements.
- Preference zones and resource priority.

## Design distinction: planning project versus period

A **planning project** describes an intentional set of activities in a date range. Multiple projects may overlap—such as classes, examinations and project presentations—without creating conflicts for shared people and resources. A **period** is a temporal template describing recurring working days and slots. Both concepts must coexist.

## Operational expectations

Users should be able to inspect a timetable before publishing it; lock required assignments; move or exchange assignments if permitted; resume incomplete generation; and re-run analyses when data or preferences change. These are requirements extracted from the historic design, not verified capabilities in the modernized application.

## User roles

- **Planner:** configures academic data, runs generation, modifies schedules and reviews analyses.
- **Administrator:** configures system and user access, roles, permissions and audit traces.
- **General user/guest:** reads published timetables; the historic use case permits unauthenticated guest consultation.

For each operation, the future application should document its explicit authorization and data ownership boundary rather than assume these roles are automatically sufficient.
