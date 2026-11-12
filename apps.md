# Applications and entry points

**Active contributors:** Vassiliy Kuzenkov (also recorded as bondiano).

One Rust executable exposes local commands and combined or split server roles. The dashboard and public documentation are separate browser projects with different build tools and purposes.

| Entry point | Source | Responsibility |
| --- | --- | --- |
| [CLI](apps--cli) | `crates/sych-app/bin/sych.rs` | Local review, saved readers, configuration, diagnostics, storage and evaluation |
| [Server](server/index.md) | `crates/sych-app/src/server/mod.rs` | GitHub admission, API, scheduling, workers and publication |
| [Dashboard](dashboard/index.md) | `web/src/app/router.ts` | Authenticated operator/reviewer UI over server API |
| [Docs site](apps--docs-site) | `site/astro.config.mjs` | Static Astro Starlight publication of `docs/` |

## Runtime split

`sych serve` composes API, scheduler, worker and publisher. `sych api` runs the API half without claiming work; `sych worker` runs scheduler/worker/publisher with health and metrics. They use shared durable storage rather than separate review implementations.

The Vue dashboard builds under `web/` with pnpm and can be served by the Rust server at `/ui`. The documentation site builds under `site/` with npm for GitHub Pages at `/sych/`; it is not an API client or another dashboard instance.

## Key source files

| Source | Change entry point |
| --- | --- |
| `crates/sych-app/bin/sych.rs` | Command dispatch and logging |
| `crates/sych-app/src/args.rs` | Public command/flag declarations |
| `crates/sych-app/src/server/mod.rs` | HTTP and process-role composition |
| `web/src/app/router.ts` | Dashboard routes |
| `site/pages.mjs` | Published documentation/navigation |

When adding a command, update clap arguments, dispatch, its command implementation and CLI tests together. For a server/API or dashboard change, use the linked domain page; keep [review internals](features--review) in the capability layer rather than duplicating them in an entry point.

## Scope and tests

At `00dc763`, `crates/sych-app/bin/`, `crates/sych-app/src/`, `crates/sych-app/tests/`, `web/src/` and `site/` contain **257 source files and 66 test files**, a **0.257 test/source file ratio**, with **1 unique human author identity** in their `origin/main` history.

Counts include tracked `.rs`, `.mjs`, `.ts`, `.tsx`, `.vue`, `.css`, `.mdx`, `.astro` and `.js`; exclude fixtures, dependencies, build output and `.d.ts`; classify `tests/`, `test.rs`/`tests.rs` and `.test.`/`.spec.` files as tests. Inline tests remain source. Authors exclude bots and join names sharing an author email without publishing addresses; bondiano and Vassiliy Kuzenkov are one recorded identity. This is history, not ownership, test-case count or coverage.

See [Testing](how-to-contribute--testing) for each application's checks and [Crates](crates) for Rust package boundaries.
