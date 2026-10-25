# Verification, Validation and Benchmarking

*Derived from the thesis's domain, requirements, algorithm chapters and the presence of historical sample datasets. This page is a **proposed engineering verification plan**, not an executed test report.*

## Validation strategy

The initial objective is not to prove that Áncora GOH is globally optimal. It is to establish **behavioral correctness, historical fidelity, functional completeness and reproducibility** before introducing new algorithms.

## Layers of tests

| Layer | What to validate |
| --- | --- |
| Schema | Empty-database installation, relationships, constraints, functions and migrations |
| Domain | Correct entities, time periods, grouping and activity eligibility |
| Restrictions | Effective availability, HRT, exceptions, conditional restrictions and workload |
| MPI | Possible starts and reasons for rejected positions |
| Allocation | Collision-free teacher, student, place and equipment assignment |
| Generator | Coverage, interruption/resume, fixed activities and deterministic seeded scenarios if applicable |
| Use cases | Planner workflows, administrative privileges and guest publication |
| UI/reporting | Readability, edit safety, accessible navigation, printable results |
| Performance | Runtime/memory across comparable dataset sizes and difficulty levels |

## Core regression scenarios

1. Two activities competing for one instructor and one slot.
2. Combined brigades attending a shared activity classification.
3. The same cohorts split for another classification.
4. A room with capacity below, equal to and above group enrollment.
5. A multi-slot activity at the end of the day.
6. Odd/even period scheduling with inherited restrictions.
7. HRT directionality, non-transitivity, overlap and specific exception slots.
8. Placement-triggered conditional restriction (RCT).
9. Teacher and brigade daily educational workload maxima.
10. Optional teacher/place and required grouped portable resources.
11. Teacher/location preference and asymmetric travel cost.
12. Fixed manual assignment with generator continuation.
13. A conflicting plan that cannot schedule all activities; count unplaced work accurately.
14. Concurrent edits or generation against shared resources.
15. Guest cannot access unauthorized schedule drafts or administrative data.

## Dataset provenance

The VB6 repository contains `.anc` example planning files for primary and higher education. They may be useful for behavioral comparison, **subject to privacy and licensing review**. Any public test fixture should replace identifying details of actual students, teachers and institutions unless appropriate rights have been confirmed.

## Comparative measurements

For each dataset, capture at least:

- Input scale: distinct activities, brigades, teachers, places, time slots, equipment and restrictions.
- Feasibility coverage: activity count placed, unplaced count and hard constraint violations.
- Quality: explicit, separately defined metrics such as timetable gaps, travel cost, teacher working days and zone preferences.
- Resource use: wall-clock time, CPU/memory, database load, cancellation/continuation state.
- Reproducibility: application version, database version, dataset checksum, configuration and random seed if present.

Always distinguish an **observed feasible solution** from a **proven optimum**. Comparisons with third-party optimizers belong to a later research phase and must operate on equivalent problem models and scoring rules.

## Acceptance for a complete modernization

A release can claim completion of the original application only when its core use cases are executable end-to-end from documented installation and verified on reproducible sample data. Features not present should be listed as limitations, not hidden inside an attractive new interface.
