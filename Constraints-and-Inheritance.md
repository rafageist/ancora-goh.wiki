# Restrictions, Conditional Constraints and HRT

*Source: thesis §§2.2.4 and 4.2, original Figures 7–8.*

## Direct time restrictions

A time restriction marks a period/day/slot in which a planning object or activity cannot participate. Examples include holidays, staff unavailability, a closed room, a prohibited activity time, or a subject/classification unavailable in a selected period.

For discrete-slot scheduling, time restriction evaluation must be carried out for **every slot occupied by an activity**, not just its proposed start time.

## Time-restriction inheritance (HRT)

**HRT** lets one planning object (the **child**) inherit restrictions from another (the **parent**). The source specifies three important properties:

1. **Inclusive:** inherited restrictions combine with those of the child rather than replacing them.
2. **Non-transitive:** if A inherits from B and B from C, A does **not** automatically inherit from C.
3. **Directional:** if A inherits from B, B does not inherit A's *direct restrictions*.

An additional interaction is crucial: the **scheduled activities** of the child can restrict the parent, even though the child's direct restrictions do not propagate back. Likewise the parent's scheduled activities restrict the child. Do not simplify HRT into ordinary one-way permission inheritance.

### Conceptual example

```mermaid
flowchart LR
    P[Parent time restrictions] --> C[Child effective restrictions]
    PA[Parent scheduled activities] --> C
    CA[Child scheduled activities] --> PR[Parent availability blocked]
    CR[Child direct restrictions] -. no propagation .-> P
```

The source figures distinguish *restrictions* from *already assigned activities*. These must be modeled and evaluated independently.

## HRT exceptions

A child may inherit only selected restrictions. Explicit exceptions can be defined for individual periods, days and slots. An exception should be applied to the inheritance relationship and **must not** silently remove the child's own direct restrictions or otherwise binding reservations.

## Conditional time restrictions (RCT)

A **conditional time restriction** consists of a cause and an effect. It becomes relevant because the cause may depend on a **dynamically placed activity**. For example:

> When object A has a lecture at a designated slot in the odd-week period, object B is disallowed at another designated slot in the even-week period.

A static rule such as “if object A is unavailable at fixed time X, then object B is unavailable at fixed time Y” can often be represented by two fixed restrictions instead. The design reserves conditional restrictions for dynamic placement-dependent behavior.

## Precedence, intervals and prohibitions

Other domain restrictions include minimum/maximum days between activities, respecting lesson sequence, allowed multiple occurrences per day, fixed activities, location/group incompatibilities and resource allocation exclusions.

## Engineering implications

- Preserve HRT's **non-transitivity** as a deliberate historical rule unless explicitly changed.
- Detect or prevent contradictory inheritance relationships through supported checks.
- Clarify whether conditional restrictions operate at placement time, during candidate generation, or after adjustment.
- Explain why each start position is rejected; otherwise users cannot diagnose impossible plans.
- Record separately whether a restriction is **hard** (invalidating) or a **soft preference** (affecting ranking).

See [[MPI-and-Placement]] for how constraints shape the possible-start matrix.
