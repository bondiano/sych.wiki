# Capabilities

**Active contributors:** Eduard; Vassiliy Kuzenkov (also recorded as bondiano).

Sych combines deterministic obligations, pinned observations and bounded model tasks. These pages separate what the system observes from what it assesses, explains or exports.

## Capability map

| Capability | What it does | Read |
| --- | --- | --- |
| Review | Plans requirements, assesses them, searches for defects, verifies candidates and reduces evidence into a result | [Review](review/index.md) |
| Facts | Collects Git, semantic, syntax, lint, CI and effect observations with provenance and limitations | [Facts](features--facts) |
| Models | Routes structured tasks through configured providers and reserves spend before dispatch | [Models and budgets](features--models) |
| Deployment checks | Reviews declared rollout states, migration plans and head-bound infrastructure reports | [Deployment checks](features--deployment-checks) |
| Reader workflows | Generates saved tours, records private questions and exports deterministic fix packages | [Tours and handoff](features--tours-and-handoff) |

Missing facts do not become model-confirmed safety. A completed execution can have partial coverage, and an explanation or handoff does not alter the saved review's statuses.

## Key source files

| Source | Responsibility |
| --- | --- |
| `crates/sych-app/src/review/mod.rs` | Composes collection, analysis and persistence |
| `crates/sych-core/src/plan.rs` | Deterministic obligations |
| `crates/sych-core/src/reduce.rs` | Evidence-based assessment reduction |
| `crates/sych-core/src/model/gateway.rs` | Accounted model attempts |
| `crates/sych-core/src/deploy.rs` | Declared environment and transition matrix |
| `crates/sych-core/src/tour.rs` | Saved-result tour contract |

## Change entry points

Start in the linked capability page rather than changing orchestration first. New observations belong in adapters plus typed core contracts; routing and budget rules belong in the model core and durable ledger; rollout requirements belong in deployment bindings; reader behavior must preserve immutable results. [Crates](crates) describes the package boundaries, and [Apps](apps) maps user entry points.

## Scope and measurement method

At `00dc763`, the union of the explicitly scoped files in Facts, Models, Deployment checks and Tours and handoff contains **93 source files, 32 test files, a 0.344 test/source file ratio and 2 human author identities**. This is a capability sample, not all review implementation.

Counts use tracked `origin/main` files with extensions `.rs`, `.mjs`, `.ts`, `.tsx`, `.vue`, `.css`, `.mdx`, `.astro` and `.js`; fixture, dependency, build-output and `.d.ts` files are excluded. A test file is under `tests/`, named `test.rs`/`tests.rs`, or contains `.test.`/`.spec.` in its name. Inline unit tests remain part of their source file. Ratios count files, not assertions or coverage.

Contributor bylines and unique-human counts use author history reachable from `origin/main` for each stated scope, exclude bots, and join names that share an author email without publishing addresses. History ties bondiano to Vassiliy Kuzenkov; Eduard is separate. These are recorded contributors, not an ownership or current-availability guarantee.
