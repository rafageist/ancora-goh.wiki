# Time Configuration and Periodicity

*Source: thesis §§1.4 and 2.2.1; original Figures 3–6.*

## Planning horizons

A **planning project** has a purpose and a start/end date. It can coexist with overlapping projects. For example, a semester can have separate class, examination and project-presentation plans. The historical design requires such projects to respect shared resources across their overlaps.

A **period** is a repeating interval of days and working slots. The reference implementation models a period through: number of days, number of slots in its daily working schedule, starting time, and slot duration in minutes. Periodicity patterns indicate which recurring periods apply.

## Temporal representations considered in the original research

The historical analysis presents three types of day structure:

1. **Equal-length slots:** each session starts in one of a predefined set of homogeneous intervals.
2. **Unequal-length slots:** the set of slot positions is fixed, but successive slots can have different lengths.
3. **Continuous-time interval:** only a workday range is given, and an activity is placed according to its own duration.

The thesis's **implemented design proposal** selects periods based on predefined slots; the other two descriptions should not automatically be counted as delivered functionality. Any modernization that supports arbitrary start times would be a distinct, explicit feature.

## Multiple week patterns

Period models can represent typical/regular and atypical schedules. A common case is alternating odd and even weeks, using distinct periods or templates. A lesson required every week differs from one required only in a particular period. The same resources may be shared between patterns.

## Placement requirements

For an activity of duration `d` consecutive slots, candidate start `s` must fit within the period's valid bounds. All occupied slots `s ... s+d-1` must satisfy the relevant period, classification, subject, cohort, teacher, location, and resource restrictions. Other rules can additionally limit the time between consecutive subject activities.

## Tests to preserve

- Separate recurring odd/even weeks and their inherited restrictions.
- Verify activity duration and end-of-day boundaries.
- Support the same person or location shared by overlapping planning projects.
- Distinguish unavailable slots from slots that are allowed but carry low priority.
- Ensure dates and slots are interpreted consistently when moving between time periods.
