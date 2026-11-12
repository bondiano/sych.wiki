# Sych

Sych reviews code changes with a deterministic Rust engine and bounded model calls. It records what was checked, the evidence behind each finding, and what remains unknown. This wiki documents revision `00dc7637f89a47ee6fd4713204f8331418428370` of the 0.2.0 codebase.

## Start here

| Goal | Read |
| --- | --- |
| Run a first local review | [Getting started](overview--getting-started) |
| Understand the system | [Architecture](overview--architecture) |
| Follow a review through the engine | [Review](features--review) |
| Run the GitHub App | [Server](apps--server) |
| Work on the browser dashboard | [Dashboard](apps--dashboard) |
| Find a Rust package | [Crates](crates) |
| Make a change safely | [Contributing](how-to-contribute) |
| Look up configuration or documents | [Reference](reference) |

## What the reviewer does

The pipeline in `crates/sych-app/src/review/mod.rs` captures Git positions, reads trusted policy, gathers facts, plans obligations, runs model passes, reduces the evidence and saves a result. The pure planner in `crates/sych-core/src/plan.rs` fixes obligations before discovery; an empty model answer does not make an unassessed requirement pass.

The reducer in `crates/sych-core/src/reduce.rs` checks evidence rather than accepting a model verdict. `SUPPORTED` needs complete evidence of an acceptable kind that does not rest solely on author claims. Missing evidence stays `UNKNOWN`.

## Ways to use it

- **Local CLI:** `crates/sych-app/bin/sych.rs` dispatches review, saved-result readers, tours, questions, handoff, configuration, storage and evaluation commands.
- **GitHub App and API:** `crates/sych-app/src/server/mod.rs` serves webhooks and HTTP endpoints, with combined or split API/worker roles.
- **Dashboard:** `web/src/app/router.ts` exposes review, finding, policy, queue, analytics and administration routes.
- **Documentation website:** `site/package.json` builds an Astro Starlight site from the guides in `docs/`.

The project purpose, installation channels and pre-1.0 compatibility policy are described in `README.md`. See the [glossary](overview--glossary) for the distinctions between a snapshot, obligation, finding, result and publication.
