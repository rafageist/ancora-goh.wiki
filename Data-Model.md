# Database and Data Model

*Source: thesis §4.6 (logical and physical models, Figures 27–38), Chapter 2 entities; repository SQL is the authority for actual table signatures.*

## Logical areas

| Area | Principal concepts |
| --- | --- |
| Planning | Project/plan, periods and periodicity |
| Educational organization | Specialty, academic level, brigade, grouping per activity classification |
| Activity configuration | Subject, breakdown, activity templates and scheduled activities |
| Resources | Teacher, place, other resource, resource group, eligibility and priority |
| Time and restrictions | Direct time restrictions, inherited restrictions, exceptions, conditional restrictions |
| Optimization | Zone priority, education workload, placement candidates, location travel cost |
| Access control | Users, roles, permissions, audit traces and historical host rules |

## Conceptual relational flow

```mermaid
flowchart TB
    PLAN[Planning project] --> PER[Periods and periodicities]
    SPEC[Specialty] --> LEVEL[Academic levels]
    LEVEL --> BRIG[Brigades]
    BRIG --> GROUP[Groups per classification]
    SPEC --> SUB[Subjects]
    SUB --> BREAK[Breakdowns]
    BREAK --> TEMPLATE[Activity templates]
    TEMPLATE --> ALLOC[Scheduled activities]
    GROUP --> ALLOC
    T[Teachers] --> ELIG[Eligible resources]
    P[Places] --> ELIG
    R[Other resources] --> ELIG
    ELIG --> TEMPLATE
    PER --> RESTR[Restrictions and inheritance]
    RESTR --> ALLOC
```

This intentionally avoids asserting a precise FK direction or cardinality where the thesis only provides figures. The actual installation must reconcile this conceptual map with `dev/sql/tabla.sql` and the remaining files under `dev/sql/`.

## Original diagram collection

The 2010 work includes separate logical diagrams for the full domain, student organization, resources, restrictions, activities, and time; physical diagrams cover schema dependencies, time, restrictions, students, resources, and activities. The original figures are available as historical reference in [[Historical-Diagrams]].

## Recommended review method

1. Recover an actual **schema manifest** from the repository rather than relying only on a prose table count.
2. Trace every function called by the generator and identify required schema initialization ordering.
3. Map all activity templates, groups, and eligible resources to their persistence model.
4. Review transactions, consistency rules and cleanup of partially placed or canceled activities.
5. Identify storage of normalized restrictions, inherited restrictions, actual occupancy and derived possible starts.
6. Test foreign keys, defaults and cascading actions with representative datasets.
7. Establish database migrations only after reproducible installation from an empty database succeeds.

## Data integrity requirements

Concurrent planning changes must never cause a person, place or exclusive resource to be double-booked. A stored activity must refer to valid templates, configured time positions and valid eligible resources. Versioned or parallel planning scenarios may need to coexist, but must not unintentionally reserve the same real-world resources outside their intended planning scope.

## Scope note

The original source includes a relational diagram and a PostgreSQL 8.x design. It does **not** establish a supported modern SQL API or a complete PostgREST contract. A future API-oriented backend is separate from the first priority: make this historical web implementation functionally complete and maintainable.
