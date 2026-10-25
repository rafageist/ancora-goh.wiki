# Timetable Generation Algorithm

*Source: thesis §§4.2.1–4.2.6, including Table 4; historical implementation principally in PL/pgSQL.*

## The scheduling question

The original design asks: **What changes when an activity is placed at one possible slot rather than another?** Differences include restrictions, number and eligibility of teachers, places and portable resources, and how the placement affects each teacher's existing daily activity distribution.

The generator progressively places activities rather than enumerating all global timetable combinations. It uses **PriorizA** to select activities that need attention and then searches valid positions with a preference-driven placement strategy.

## Scope of one generation request

Generation is initiated for a **specialty, academic level and period** after required academic data, resources and constraints have been defined.

## Main historical workflow

1. Identify subjects associated with the selected specialty, level and period.
2. Order subjects by descending number of required activities.
3. Construct a stepped or layered list of activity templates.
4. Traverse the list and activity classifications using one of two supported traversal orders.
5. At each iteration, use the discrete PriorizA ranking to select an activity for placement.
6. Iterate over time-slot **priority zones** for the activity classification.
7. For each zone, try either **directional placement** or **priority-based placement**, as selected by the planner.
8. Prefer a day that already contains more work for the candidate instructor(s), where feasible, to reduce distinct working days.
9. Select places and movable resources with preferences for keeping groups in existing rooms and minimizing movement.
10. Update occupancy, restrictions and schedule results; continue until no more available activities can be placed.

```mermaid
flowchart TD
    A[Select specialty, level, period] --> B[Build and order activity lists]
    B --> C[Choose traversal of activity/classification]
    C --> D[Rank candidate activities with PriorizA]
    D --> E[Try classification priority zones]
    E --> F[Compute feasible starts and eligible resources]
    F --> G{Any feasible placement?}
    G -->|Yes| H[Choose slot, teacher, place, equipment]
    H --> I[Store assignment and update availability]
    I --> J{More activities?}
    G -->|No| J
    J -->|Yes| D
    J -->|No| K[Report placements and unplaced work]
```

## Two traversal orders

1. Traverse from the earliest activity to the last, and within each pass traverse classifications according to classification priority.
2. Traverse classifications first in their priority order, and within each pass traverse the activities from first to last.

These can produce different placements even with the same inputs. They are not equivalent to reversing weekdays or slots.

## Original PriorizA criteria (Table 4)

| Measured parameter | Leveling preference |
| --- | --- |
| Number of candidate teachers assigned | Prefer fewer |
| Number of restrictions on candidate teachers | Prefer more |
| Number of candidate places assigned | Prefer fewer |
| Number of restrictions on candidate places | Prefer more |
| Number of activities in the subject | Prefer more |
| Number of indispensable other resources | Prefer more |
| Number of other resources assigned | Prefer fewer |
| Number of subject time restrictions | Prefer more |

These **eight listed parameter rows** are transcribed as engineering meaning from the source table. The implementation should be inspected for any further ranking inputs or different actual defaults; the table does not establish numeric weights for production.

## Stopping and continuing

The thesis identifies an ability to stop generation without placing all activities and later restart to place remaining activities. This property is historically associated with the name *Áncora* (anchor). A modern implementation must test the actual consistency and cancellation mechanism; the narrative does not prove it is safe under concurrent execution.

## Limits of the claim

The described procedure is heuristic and can produce useful feasible schedules, but there is no proof in this thesis that it always finds a solution where one exists or that it finds a global optimum. See [[Verification-and-Validation]] for how to test coverage, quality and performance without overstating optimality.
