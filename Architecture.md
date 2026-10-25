# Historical System Architecture

*Source: thesis §§3.4, 4.3–4.4 and 4.7, original Figures 11, 26 and 39; cross-referenced to historical PHP repository organization.*

## Separation of concerns

The 2010 application was designed as a PHP web system using a **Model–View–Controller (MVC)** separation. A browser-facing view presents a desktop-like window metaphor, controllers process events and session context, and the model provides data access and calls to PostgreSQL routines. The scheduling generator resides predominantly in database-side functions, not only in PHP classes.

```mermaid
flowchart TB
    B[Web browser: desktop/window UI] --> C[PHP controller and application events]
    C --> V[Server-rendered UI templates / AJAX payloads]
    C --> M[PHP model, collections and services]
    M --> PG[(PostgreSQL: domain data and functions)]
    PG --> G[Generator and matrix routines]
    V --> B
```

This diagram documents the **historical design**, not a prescribed replacement architecture.

## Model package roles

| Historic role | Responsibility |
| --- | --- |
| `PartModel` | Shared model/database connection and query behavior |
| `EntityModel` | Data access operations for entities |
| `Entity` | Object-oriented wrapper for stored entity data |
| `EntityCollection` | Load and manage sets of entities |
| `Service` | Higher-level data services for controllers |
| `Views` | Database-view interaction |
| `Functions` | Database function/procedure invocation |
| `Generator` | Timetable construction operations |

The thesis separates these roles conceptually; the source repository may implement particular names and relationships differently.

## Controller and client roles

- `AncoraApplication` is the principal application/session controller.
- Events interpret browser requests and produce responses.
- GUI templates represent server-provided presentation structures.
- Desktop/window managers, forms and browsers compose the client-side navigation model.
- Entity-side JavaScript and an `AncoraServer` abstraction issue asynchronous requests.

The historic interface sought to combine desktop-style interaction with web deployment. The implementation used PHP 5, PostgreSQL 8.4-era capabilities, jQuery and AJAX; these versions describe **2010 technology choices**, not supported targets for the modernization.

## Repository-oriented implementation map

The legacy PHP repository includes these major directories:

| Path | Historical responsibility |
| --- | --- |
| `www/` | Public web entry points, JavaScript and assets |
| `control/` | Application request handling; add/set/del and custom commands |
| `model/` | PHP entities, collections, data services and generator adapters |
| `view/` | Browser UI templates and fragments |
| `dev/sql/` | PostgreSQL schema, functions, triggers, generator, matrix and security logic |
| `lib/` | Shared and third-party helpers |
| `bin/` | Command-line utilities and configuration |

These are **source locations**, not quality assessments or a guarantee of live functionality.

## Deployment topology

The original deployment design specifies **web client → web server → PostgreSQL database server**. The web and DB components may be separate machines, but the conceptual diagram does not establish a modern container, high-availability, TLS or distributed compute design.

## Modernization boundary

Preserve the domain and behavioral contracts while upgrading runtimes and progressively isolating deprecated libraries. Changes to MVC framework or HTTP interface should follow evidence of actual coupling; the original thesis is not an instruction to preserve every obsolete UI mechanism unchanged.
