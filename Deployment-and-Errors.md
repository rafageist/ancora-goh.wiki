# Deployment Model and Error Handling

*Source: thesis §§4.4–4.7 and historical Table 5.*

## Original deployment

The system was conceived for standard web clients, a PHP web application server and a PostgreSQL database server. The original technology choices were **PHP 5.x, PostgreSQL 8.4-era features and jQuery/AJAX**. They are historical facts and must not be treated as current installation instructions.

```mermaid
flowchart LR
    U[Browser / client] --> W[Web server and PHP application]
    W --> DB[(PostgreSQL database and timetable routines)]
```

Modern version pinning, containers, production service hardening and SQL migration strategy must be established by approved implementation work.

## Historical error categories

| Problem | Original severity | Expected historical response |
| --- | --- | --- |
| JavaScript disabled | Minor | Detect, inform the user and disable browser features requiring JavaScript |
| AJAX unsupported | Minor | Detect, notify and prevent unsupported interaction |
| Web-server connection lost | Intermediate | Notify and disable the session UI pending recovery |
| Database connection lost | Intermediate | Notify and disable database-dependent features |
| Required application files inaccessible | Severe | Notify, check installation integrity and prevent unsafe operation |
| Database components missing/inaccessible | Severe | Notify, check database integrity and prevent unsafe operation |

The source also proposes keeping error traces in text files. Error handling in the modern version should keep user-visible messages distinct from confidential technical diagnostics.

## Updating the original model safely

Modern browser compatibility has changed: explicit “AJAX unsupported” handling is generally less relevant than correct network error handling, graceful degradation and supported-browser documentation. Altering the actual behavior should be decided through modernization tasks and regression checks, not silently assumed as a change already made.

## Reproducible installation target

A future release should clearly document supported OS, PHP and PostgreSQL versions; package dependencies; complete DB bootstrap; secret configuration; install/migrate/rollback instructions; initial role setup; and a representative sample timetable. At the time of this documentation adaptation, those steps are **not independently validated**.
