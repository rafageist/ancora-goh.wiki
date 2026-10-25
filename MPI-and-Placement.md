# Possible-Start Matrix (MPI) and Placement Strategies

*Source: thesis §§4.2.4–4.2.6; historical VB6/PHP generator materials.*

## MPI concept

**MPI — Matriz de Posibles Inicios** (*Possible-Start Matrix*) records positions where an activity may begin, given its duration, eligible resources and currently effective restrictions. In a discrete timetable it can be visualized as a grid indexed by day and time slot.

Example (illustrative, not a real dataset):

| Activity of two slots | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
| --- | --- | --- | --- | --- |
| Monday | Allowed | Blocked | Allowed | Blocked |
| Tuesday | Blocked | Allowed | Allowed | Blocked |

A start at the last slot may be blocked because the activity does not fit in the day, even if the start slot itself is not explicitly restricted.

## Feasibility dimensions

The historical design evaluates constraints for each candidate start: the period, activity classification and subject; each participating brigade or group; teachers; eligible places; other necessary resources; room capacity; and restrictions or inherited conditions. It may additionally apply educational workload and priority-zone policies during placement.

**Important:** the feasibility of a *start time* and the feasibility of a *particular resource combination* are related but not identical decisions. At least one eligible teacher and place must remain for any activity that requires them.

## Combining group availability

If an activity requires several student brigades simultaneously, each brigade must be available at the selected slot. The conceptual intersection is:

`MPI(group) = MPI(brigade 1) AND MPI(brigade 2) AND ...`

When alternative eligible resources or choices are possible, their admissible starts can be combined as alternatives (an OR-like operation). These are explanations of the MPI model; verify exact function signatures and implementations in the historical code.

## Placement by direction

The source describes a method that scans potential positions sequentially, alternating the search direction or order between iterations. It is fast and simple but can leave avoidable gaps and can be sensitive to ordering.

## Placement by priority

The alternative ranks groups or activities by their remaining opportunities and schedules the more constrained one first. By recomputing after every assignment, it may avoid closing a uniquely valuable position for a participant with very few options.

A simplified example:

- Cohort A can use slots `S1` or `S2`.
- Cohort B can only use `S2`.
- Reserving `S2` for A first can make B impossible.
- Prioritizing B for `S2` and placing A in `S1` preserves both.

This is illustrative of the source's rationale, **not a claim** that all cases reduce to the minimum-remaining-values rule.

## Historical trade-offs

| Strategy | Advantage | Potential disadvantage |
| --- | --- | --- |
| Directional scan | Speed and simple iteration | Unnecessary timetable gaps |
| Priority-based scan | More useful under restrictive conditions; gap reduction | More calculations and slower generation |

## Required diagnostic information

A usable modernization should expose why a candidate start fails, including restrictions, teacher or room shortage, student collisions, insufficient capacity and missing essential equipment. This diagnostic reporting is a proposed improvement grounded in the constraint model; do not assume the current web application already provides all explanations.

## Algorithm research boundary

MPI is a historical artifact worth preserving and benchmarking. Substituting a CP-SAT or other global solver is a separate future research experiment, not a precondition for finishing the PHP/PostgreSQL Áncora GOH version.
