# Educational Workload and Daily Limits

*Source: thesis §2.2.5.*

The historical thesis uses the term **educational hygiene** (*higiene educacional*) for the effort or burden imposed by activities on the involved teachers and student brigades. This is a scheduling convention, **not a medically validated measure of fatigue**.

## Classification effort values

Each classification of academic activity can have an assigned numeric effort value. The values have **no inherent physical measurement unit**; the planner defines an internal scale, preferably consistently across the institution. For example, a lecture might be weighted `1` and a practical session `2`, but these numbers are illustrative and should not be interpreted as an objective statement about physical or mental demand.

## Daily upper bounds

For each period, the planner may establish daily maximum total effort for individual teachers and brigades. When scheduling a candidate activity, the generator should check whether its effort would exceed either bound, incorporating activities already assigned to the same person or student group.

Conceptually, for resource `r` and day `d`:

`daily_effort(r, d) = sum(effort(classification(activity)) for scheduled activities involving r on d)`

A configured upper limit must be satisfied. This expression is an **English restatement of the historical design**, not a verified SQL function signature.

## Issues for implementation verification

- Does an activity spanning several slots add its configured cost once or per slot?
- Can teacher and brigade scales differ?
- How are inherited HRT interactions handled during effort aggregation?
- Are daily maxima hard constraints, or are exceptions possible?
- Does rescheduling consistently release the old allocation before recomputing totals?

The original source establishes the existence of the configurable effort concept but not every detail of a modern public API. These questions should be answered by reading and testing the implementation rather than inventing behavior.
