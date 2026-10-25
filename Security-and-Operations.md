# Security, Authorization and Operations

*Source: thesis §§3.2, 3.6, 4.3–4.5, plus historical SQL security design.*

## Roles and responsibilities

The historical requirements distinguish planner, administrator and general/guest user. They describe authentication, access permissions, roles, user-account maintenance, audit logs and controlled publication.

An administrator must not be equated with the unauthenticated public timetable viewer. Planner access should be authorized for the relevant management operations and data; visitor access should remain read-only and limited to published timetables.

## Historical host restrictions

The original authentication use case includes a check that the person is allowed to access the system **from the specific computer/host**. This requirement belongs to the historical security design and should be reviewed for modern compatibility, usability, proxy security and deployment assumptions. It is **not** a substitute for contemporary session, CSRF, authentication and authorization controls.

## Audit trace handling

A use case explicitly permits an administrator to inspect and configure management of system traces. A modern implementation should define separately:

- Audit events (who changed what and when).
- Operational logs (runtime and infrastructural errors).
- Sensitive personal information and retention.
- Authorized access and tamper resistance.

Do not assume the historical schema already enforces immutable audit semantics.

## Baseline modern security checks (proposed)

- Safe credential storage and appropriate session-cookie and password-reset handling.
- Proper authorization on every data mutation and every published endpoint.
- Prepared queries or equivalent parameterization; no untrusted SQL string interpolation.
- CSRF/XSS safeguards and restricted file/system access.
- Secrets excluded from repository and client-visible responses.
- Dependencies checked for maintained releases and redistribution rights.
- Least-privilege DB roles; deployment behind TLS; reliable backups and tested restores.

These are modernization review requirements, not statements of already implemented controls.

## Operational requirements

Define initial installation, schema migration, bootstrapping of the first administrator, service start/stop, cancellation or recovery of lengthy generation, schedule backups and restoration, and observability for failures.

The thesis aspires to portability, high availability, low response times and reliability but provides no verified contemporary service levels. Such claims must await benchmarking and operational validation.
