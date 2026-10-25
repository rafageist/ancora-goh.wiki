# PriorizA in the Timetable Generator

*Source: thesis §4.2.3, especially the terminology, leveling method, weighted level matrix and resource-allocation variants.*

## Purpose and project boundary

**PriorizA** is a multi-criterion decision prioritization method developed as a distinct line of research. It has variants for **discrete** and **continuous** decision variables; the historical Áncora GOH generator uses the **discrete** approach. This page reconstructs the parts explained in the 2010 timetable thesis and should not be treated as the full modern PriorizA research specification.

## Basic concepts

- **Element:** candidate item to be prioritized (for Áncora GOH, frequently an activity).
- **Parameter:** measured aspect used to evaluate an element.
- **Value:** measurement of one element under one parameter.
- **Level:** ordinal priority assigned to a value; **1 is the highest priority**, and higher integers indicate lower relative priority. Equal values may share a level; the method is not necessarily a strict total ordering.
- **Weight:** importance factor associated with a parameter.
- **Leveling function:** maps values to levels according to a criterion such as lowest value first, highest first, closest to a target, or farthest from a target.

The source emphasizes that for ranking, some measurement errors are harmless if they **do not change order or equality relations**; errors that reverse an inequality or create/remove ties can change the decision.

## Leveling example

For values `20, 30, 20, 40, 30` and criterion “smaller is more important,” the resulting levels are `1, 2, 1, 3, 2`.

## Mathematical model documented in 2010

Let there be `n` elements and `m` parameters. The raw values form matrix \(V=[v_{ij}]\). A leveling function gives a level for each value:

$$
l_{ij}=Fn(v_{ij})
$$

The priority-level matrix is \(L=[l_{ij}]\). Let \(p_j\) be the weight for parameter \(j\). The weighted level matrix is:

$$
w_{ij}=l_{ij}\,p_j
$$

For each element, accumulate weighted levels:

$$
s_i=\sum_{j=1}^{m}w_{ij}
$$

The overall priority level is obtained by leveling the sums:

$$
e_i=Fn(s_i)
$$

An element \(k\) at the highest priority satisfies \(e_k=1\). This is the mathematical description in the historical source; exact domain restrictions and normalization assumptions should be verified against the independent PriorizA specification before treating this as a general public library contract.

## Important caveat about leveling and weights

A simple weighted sum does **not** automatically implement lexicographic dominance. A candidate may rank better overall despite being worse on a nominally more important single parameter because differences in the other parameter levels can prevail. The thesis discusses this deliberately, rather than promising that the highest-weight criterion always wins.

The source also illustrates a tie-breaking example containing arithmetic/wording inconsistencies. This wiki preserves the **principle** of weighted leveling but does not silently resolve contradictory examples. Such examples should be checked against the original document and the independent method before being published as formal test vectors.

## Resource-allocation orientation

The source discusses four qualitative approaches using **need** and **possibility**:

| Family | Historical variant | Relative priority pattern | Research intention |
| --- | --- | --- | --- |
| Internally oriented | Survival | Most in need, with the fewest options | Favor feasible solutions for all elements |
| Internally oriented | Quality | Most in need, with more options | Explore extra resources needed for higher-quality allocations |
| Externally oriented | Strongest | Least in need, with the most options | Evaluate ability to supply demand outside the system |
| Externally oriented | Exporter | Least in need, with fewer options | Explore which resources may be released while maintaining internal solutions |

These labels describe research variants, **not independent products or an implemented external service**.

## Dynamic ranking during assignment

After choosing an element at priority level 1 and assigning resources, the element leaves the candidate set. If the allocation changes the options for remaining elements, recompute the value table, levels and overall rankings. Repeat until resources are assigned as far as possible.

The source adds a subtle rule: if A has two equally good ways to satisfy its needs and B has only one, choose A's allocation that does **not unnecessarily destroy B's unique best option**. It describes leveling candidate *solutions* to reduce such interference.

## Áncora-specific use

The generator applies this discrete method to order activity placement. Its input criteria include numbers of eligible teachers and places, how restricted those resources are, subject activity counts and equipment necessity. See [[Generation-Algorithm]] for the source's complete Table 4 transcription.

## Future scientific verification

- Define exactly how ties and changes in the candidate population affect priority levels.
- Establish whether weights represent ordinal, interval or ratio meaning in each variant.
- Confirm which leveling function is used for the final score and its sense of optimization.
- Publish standalone test vectors for PriorizA outside the timetabling system.
- Compare its placement decisions with objective alternatives on controlled problem instances.
