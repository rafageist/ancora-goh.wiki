# Timetable Analysis, Reporting and Publication

*Source: thesis Chapter 3 use cases, §4.4.2, Chapters 1–2.*

## Built-in analysis intentions

The original requirements include more than simply displaying the generated class grid:

| Analysis | Design question |
| --- | --- |
| **Extreme slots** | Which activities are at the first and last sessions of a day? |
| **Occupied time** | How much teaching time is occupied by each teacher, cohort, location or other object? |
| **Time restrictions** | What percentage of the available period is restricted for each planning object? |
| **Common free time** | What slots remain simultaneously free for selected objects? |
| **Timetable quality** | How well organized is the current schedule according to supported criteria? |

Because the source does not prescribe a single metric combining all quality dimensions, the modernization should document each analytical measure separately, including denominator, unit, date scope and treatment of excluded periods.

## Timetable browsing

Schedules should be inspected by relevant object type: by teacher, student group, place, subject, and/or planning period as supported. An activity may require a combination of all these perspectives. Manual edits must trigger appropriate consistency checks and refresh related views.

## Publishing and printing

The 2010 design intended HTML reports and printable timetables directly from the browser. Published information is distinct from privileged editing or full internal data. Guest views should expose only information authorized for publication, not configuration secrets or private user details.

## Historical formats

The original VB6 application supported HTML and Excel-oriented outputs and additional analysis screens. These can inform modernization, but a feature's presence in VB6 does **not** mean it exists in the PHP thesis implementation. Historical capability parity is a separate verification task.

## Recommended output contracts (proposals)

- Clear planning period and revision identifier on every published timetable.
- Explicit unscheduled activity counts rather than silently presenting incomplete schedules as complete.
- Machine-readable exports with stable IDs where useful for external academic systems.
- Consistent and accessible browser-print representation.
- Reports that explain whether metrics refer to individual people, merged cohorts, fixed assignments, or entire planning projects.

The exact new export formats and public API, if added, require separate implementation decisions.
