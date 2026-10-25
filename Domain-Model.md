# Domain Model

*Source: thesis Chapter 2, §§2.2.1–2.2.6, and Figures 6–10.*

## Domain structure

The domain is constructed from **time**, **activities**, **people/groups**, **locations**, **other resources**, and **restrictions**. A timetable is not merely a set of pairs (teacher, room); the same cohort may join or split depending on the educational activity, and several overlapping planning projects may share resources.

```mermaid
classDiagram
    class PlanningProject { purpose; startDate; endDate }
    class Period { days; slots; dayStart; slotMinutes }
    class Specialty { name }
    class AcademicLevel { name }
    class Brigade { membersCount }
    class ActivityGroup { classification }
    class Subject { name }
    class ActivityBreakdown { minInterval; maxInterval; preserveOrder }
    class ActivityTemplate { classification; duration }
    class ScheduledActivity { day; slot; fixed }
    class Teacher { availability }
    class Place { capacity }
    class OtherResource { availability }
    PlanningProject --> Period
    Specialty --> AcademicLevel
    AcademicLevel --> Brigade
    Brigade --> ActivityGroup
    Subject --> ActivityBreakdown
    ActivityBreakdown --> ActivityTemplate
    ActivityTemplate --> ScheduledActivity
    ActivityGroup --> ScheduledActivity
    Teacher --> ScheduledActivity
    Place --> ScheduledActivity
    OtherResource --> ScheduledActivity
```

The diagram is a **conceptual reconstruction**, not a literal representation of the relational schema and not a complete cardinality specification. See [[Data-Model]] for the original ER diagrams.

## Important non-obvious rules

**Overlapping planning projects:** the same interval can contain several planning purposes. Shared objects create collision checks across those projects rather than force all activities into a single project.

**Dynamic group composition:** brigades may be merged for a lecture but split for laboratory or workshop activities. The grouping is a function of *activity classification*, not a once-and-for-all student hierarchy.

**Activity definition versus placement:** a subject defines activity breakdowns and templates before generation. A scheduled activity is the realization of a template at a specific location/time with resources selected.

**Optional resource classes:** some activities do not require a teacher; an activity can also express that it does not require advance selection of a location. A resource permanently embedded in a room is modeled through the room's characteristics rather than double-counted as movable equipment.

**Non-discrete objective values:** some quality variables (travel cost, educational workload) are not hard availability constraints; they influence the chosen placement when the required feasibility conditions hold.

## Model extension rules

1. Preserve a clear distinction between *definition*, *eligibility*, *availability*, and *actual allocation*.
2. Preserve stable IDs for planning objects across overlapping planning projects.
3. Avoid inserting school-level assumptions into the core model.
4. Document how cross-project time collisions and inherited restrictions interact.
5. Make activity classification user-configurable rather than a fixed enum of lecture/lab/exam.

**Implementation caution:** do not infer database naming, foreign keys, cardinalities, or referential behavior exclusively from this conceptual model. Verify them against schema SQL during Phase 0.
