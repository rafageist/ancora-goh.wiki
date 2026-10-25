# Use-Case Catalogue

*Source: thesis §3.7, the twenty documented use-case descriptions; original Table 1 (actors).* 

## Roles and access

The original actor model identifies **Planner**, **Administrator** and **General user / Guest**. A guest can consult published timetables without authentication. Administration and planning operations assume an authenticated session.

## Administration use cases

| Use case | Actor | Historical outcome |
| --- | --- | --- |
| Authenticate | General user | Credentials (including historical host access conditions) validated; authorized session opened or denied |
| Manage permissions | Administrator | Role-to-permission assignments updated |
| Manage roles | Administrator | Roles created, edited and removed |
| Manage user accounts | Administrator | User accounts created, edited and removed |
| Configure system | Administrator | General system settings updated |
| Manage audit traces | Administrator | Audit traces inspected/deleted and their retention behavior configured |

## Planning and authoring use cases

| Use case | Actor | Historical outcome |
| --- | --- | --- |
| Configure time | Planner | Planning projects, periods and recurrence/periodicity maintained |
| Manage student organization | Planner | Specialties, levels, brigades and classification-specific groups maintained |
| Configure activities | Planner | Subjects and activity breakdowns/templates maintained |
| Manage resources | Planner | Teachers, places and other resources maintained |
| Manage restrictions | Planner | Time restrictions, HRT relationships and conditional restrictions maintained |
| Assign resources | Planner | Eligible resources and resource priorities configured for activity templates |
| Generate timetables | Planner | The generator creates and/or updates scheduled activities |
| Manage timetables | Planner | Activities added, edited, swapped, locked, removed; avoidable gaps addressed |
| Consult timetables | General user / Guest | View published timetables without planner privileges |

## Analysis use cases

| Use case | Actor | Question answered |
| --- | --- | --- |
| Analyze extreme slots | Planner | What is scheduled at the beginning/end of each working day? |
| Analyze occupied time | Planner | How much time is occupied by different planning objects? |
| Analyze time restrictions | Planner | What proportion of possible time is restricted for each planning object? |
| Analyze common free slots | Planner | When are selected objects simultaneously free? |
| Analyze timetables | Planner | How well are the current schedules organized under the chosen criteria? |

## Selected use-case contracts

### Authenticate

**Precondition:** a session is not open. **Action:** submit account credentials; the source additionally describes a check of whether login from the current computer is permitted. **Postcondition:** a valid session is opened or access is denied. Any modern replacement of host-based login restrictions should be an explicitly justified security decision.

### Generate timetable

**Precondition:** an authorized planner with required planning inputs. **Action:** select the desired scope and request automatic generation. **Outcome:** planned assignments are created/updated to the extent feasible. The historical generator may stop and later continue; actual cancellation and partial results must be tested.

### Manage timetable

**Precondition:** authorized planner. **Action:** add, edit, move/exchange, mark fixed or remove activities; attempt gap reduction. **Outcome:** a valid, updated timetable, with locked assignments respected. The underlying invariant checks remain authoritative even for manual operations.

### Consult published timetable

**Precondition:** a public schedule has been made available. **Action:** guest/general user requests a timetable view. **Outcome:** a read-only view of eligible published activities without privileged planning data.

### Assign activity resources

**Precondition:** activity template exists. **Action:** choose candidate teachers, places, other-resource groups and priorities. **Outcome:** stored eligibility rules; actual resource allocation occurs during scheduling.

## Integration tests derived from the use cases

A realistic end-to-end test should create an authorized planner, configure time and subjects, register cohort groupings and resources, define availability and priorities, generate a timetable, inspect resource collisions, make a manual fixed placement, rerun the generator and publish a guest-readable schedule. This is a **proposed validation scenario**, not a claim the current code passes it.
