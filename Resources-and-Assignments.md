# Resources and Assignment Policies

*Source: thesis §§2.2.3, 2.2.6 and 4.2.6.*

## Resource categories

| Category | Examples | Important properties |
| --- | --- | --- |
| Human resources | Instructors, tutors | Eligible activities/groups, schedule availability, optionality and workload |
| Places | Classroom, laboratory, workshop, playing field | Capacity, prohibitions, location and occupancy |
| Other resources | Computers, portable projectors, learning equipment | Transportability, number available, concurrency and availability |

A **non-movable resource** can be treated as a property of its place. A reliably available item used for only one activity need not become a separately contested planning resource.

## Eligibility is different from assignment

Each activity template can declare candidate teachers and places, including **priority levels**. The generator chooses from these eligible candidates only when building the actual assignment.

Example: the second Literature lecture might prefer Teachers A/B to Teacher C and Room 201 to Rooms 202/203. These preferences belong to this specific activity template; they are not necessarily global preferences for the entire subject or type of class.

## Other-resource bundles

The thesis distinguishes other resources from the simpler teacher/place lists. Transportable equipment is organized in *resource groups*; a group can require a minimum number of resources and may be marked essential. This supports alternatives and minimum quantity constraints, rather than treating every item as a separate unconditional requirement.

## Capacity and non-collision

A classroom should not be considered eligible if its capacity is below the combined membership of the activity group. Resource assignments must respect simultaneous use and prohibition rules. A feasible start is not necessarily sufficient if selecting one candidate resource prevents another planned activity: the assignment strategy also matters.

## Travel-cost optimization

Moving people or equipment can have a measurable cost. Importantly, travel cost need not be symmetric: going from A to B may differ from B to A. The algorithm described in the thesis attempts to:

- Keep students in the same location when possible.
- Otherwise prefer a frequently used or nearby location.
- Prefer nearby portable resources for the selected place.
- Concentrate instructor activities on fewer days when permitted.

These are **heuristic policies**, not proofs of globally optimal assignment.

## Proposed tests

Test one resource available to two activities at the same time, essential resource bundle thresholds, capacity boundaries, location bans, different priority levels, and asymmetric travel costs.
