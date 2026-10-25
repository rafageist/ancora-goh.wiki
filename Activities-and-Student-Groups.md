# Activities, Subjects and Student Groups

*Source: thesis §§2.2.2–2.2.3, Figures 9–10.*

## Subjects and academic organization

A **specialty** identifies an educational program or field. An **academic level** identifies a stage within the program (grade, year, or comparable stage). A **brigade** is the smallest explicitly represented administrative student cohort.

A **subject** is associated with a specialty and level in the original model. It describes a field of study that will be delivered through distinct teaching activities. The system should not assume one subject always implies one teacher, classroom, activity length or meeting pattern.

## Activity classification

Classifications are user-defined categories, such as lecture, laboratory, seminar, practical class, workshop, or examination. In the design, a classification includes the consecutive-slot duration, a configurable effort cost, and possible slot preference zones. Changing a classification may affect multiple activity templates.

## Activity breakdowns and templates

A subject is decomposed into the activities required during a period. The breakdown records rules including:

- Minimum and maximum number of days between related activities.
- Whether the relative order of activities must be preserved.
- Whether more than one activity of a given breakdown can occur on the same day.

Each *activity template* identifies a concrete planned session and its classification. At generation time it becomes one or more scheduled assignments for the relevant student group(s).

## Dynamic cohort grouping

The same brigades need not attend every activity together. Consider the brigades `B1`, `B2`, `B3`, `B4`:

| Classification | Group configuration |
| --- | --- |
| Lecture | `B1 + B2`; `B3 + B4` |
| Laboratory | `B1`; `B2`; `B3 + B4` |
| Joint seminar | `B1 + B2 + B3 + B4` |

This is a core generality of the model; replacing it with one fixed cohort-to-class relationship would destroy historical functionality.

## Consequences for the scheduler

- Activities for a composite group must satisfy restrictions for every participating brigade.
- Two distinct groups that overlap in members cannot be scheduled as independently available groups in the same slot.
- Candidate locations must fit the combined student population and relevant prohibitions.
- Scheduling quality may depend on concentration of related activities, prerequisite spacing, and available teacher days.

## Historical verification question

The 2010 thesis documents this model, but exact implementation behavior for student regrouping and activity-order constraints must be checked in the PHP and PL/pgSQL sources. The reference VB6 code may clarify features that were only partially moved to the web application.
