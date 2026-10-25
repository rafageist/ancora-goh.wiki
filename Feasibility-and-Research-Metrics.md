# Feasibility and Research Metrics

*Source: thesis Chapter 5. This page retains the historical estimation method as an archival engineering record; its numeric results are **not** a current development budget, quote or release forecast.*

## A separate question from scheduling feasibility

The thesis evaluated the **feasibility of developing and introducing software**, using use-case-based effort estimation and descriptions of potential tangible and intangible benefits. That is not equivalent to proving that a particular timetable instance is mathematically feasible or that the heuristic solver is optimal.

## Original use-case-point method

The original research catalogued twenty use cases with transaction counts and complexity weights. It then applied adjustments for technical/environmental factors and an hours-per-point multiplier to derive an effort estimate.

Historical intermediate values stated by the source include a use-case weighting subtotal of **180**, a technical adjustment factor of **1.08**, an environmental adjustment of **0.845**, and an adjusted use-case-point calculation of **164.268**. It then cited **3,285.36 person-hours** as an effort estimate with a factor of 20 hours per point. These estimates describe a 2010 scope and resource model and must not be copied into modern planning estimates.

**Source-quality note:** the original Chapter 5 contains formula/number inconsistencies (for example, some stated use-case-point subtotal and intermediate value lines do not match the immediately surrounding arithmetic). This wiki intentionally does not silently correct those historical calculations. Any research publication reusing them must audit the source tables and calculation method.

## Qualitative benefits identified in the source

- Reduce time and repetitive labor spent manually drafting and repeatedly modifying schedules.
- Improve consistency and make it easier to share information among planners.
- Reduce avoidable postponements and scheduling conflicts.
- Better use people, rooms and material resources.
- Support clearer publication and consultation of timetables.

The thesis did not establish a rigorous contemporary cost-benefit dataset transferable to institutions worldwide. Country-specific salary and deployment comparisons have therefore been excluded from this technical adaptation.

## Future evaluation design

For a modern feasibility study, distinguish:

1. **Engineering effort** — migration, data recovery, functional completion and UI redesign.
2. **Operational viability** — installation complexity, compute/memory demand, support and maintenance.
3. **Scheduling impact** — effort saved, activities placed, collision avoidance, usability and user acceptance.
4. **Scientific merit** — reproducible benchmarks and sensitivity to different constraint mixes.

Use representative international datasets and state uncertainty explicitly rather than presenting a historical 2010 calculation as a current result.
