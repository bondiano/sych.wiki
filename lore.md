# Sych lore

Sych's recorded default-branch history runs from 2026-10-26 to the documented 2026-11-12 revision, `00dc7637f89a47ee6fd4713204f8331418428370`. It starts with a substantial implementation, then adds self-review, deployment checks, tours, PostgreSQL, a dashboard and increasingly explicit evidence boundaries. This timeline describes what landed, not unrecorded design motives; see [By the numbers](by-the-numbers) for the measurement rules.

## What the history can establish

The chronology below uses `origin/main`, commit subjects and inspected changes, with dates taken from recorded committer calendar dates. The first commit already contains five crates, model adapters, the review engine, GitHub server code, SQLite migrations, fixtures and evaluation cases. It is therefore the start of the available Git record, **not proof that all of Sych was designed or written that day**.

`docs/adr/0001-execution-outcome-values.md` carries an accepted date of October 25, one day before the first commit. Its distinction between execution outcome, coverage and recommendation survives in `crates/sych-core/src/status.rs`. The document is evidence of a dated decision, not a recoverable pre-repository implementation history.

## Six recorded eras

### 1. October 26: an implementation arrives, not an empty scaffold

The root commit, `252c689` (`chore: initialize Sych`), imports 497 tracked files. The same fixed path rules used for the current inventory identify 41,412 source lines and 14,371 lines in separate test files.

The enduring architecture is already visible: `crates/sych-core/src/plan.rs` and `crates/sych-core/src/reduce.rs` separate planned obligations from evidence-based reduction; `crates/sych-adapters/src/git/` reads pinned repository data; `crates/sych-storage/src/artifacts.rs` keeps content-addressed artifacts. The CLI, server, model routing and pure-core boundary all precede the later web dashboard.

The five package roles remain recognizable at the current revision. The history does not support a story of a later rewrite from another implementation language into Rust.

### 2. October 27–28: self-review, deployment evidence and saved-result readers

`8a1be78` on October 27 adds pinned self-review of this repository. The surviving checks are in `crates/sych-app/src/server/build.rs`; `scripts/wait-sych` waits for the current pull-request head rather than any earlier review. The change discipline is now explicit in `AGENTS.md`.

Several capability families land in quick succession:

| Capability | Dated history | Surviving implementation |
| --- | --- | --- |
| Deployment model and reachable transitions | October 27, `7645e09` | `crates/sych-core/src/deploy.rs` |
| Migration, Terraform and Kubernetes bindings | October 27, `de09d76`, `68db58c`, `c6795db`; extended October 28 | `crates/sych-core/src/migration/`, `crates/sych-core/src/terraform.rs`, `crates/sych-core/src/kubernetes.rs` |
| Targeted checks in an offline Docker container | October 28, `cc2c62f` | `crates/sych-adapters/src/execution.rs` |
| Stored tours, personal reader sessions and follow-up questions | October 27–28, `aa8458b`, `b6ae0f8`, `2d2bdc0`, `76f411e` | `crates/sych-core/src/tour.rs`, `crates/sych-app/src/tour_reader.rs`, `crates/sych-app/src/followup.rs` |
| Selected-finding handoff | October 28, `c0d258e` | `crates/sych-core/src/handoff.rs`, `crates/sych-app/src/handoff.rs` |
| Python semantics and more pinned linters | October 28, `518cff7`, `e3432aa`, `fb9e01a` | `crates/sych-adapters/src/semantic/`, `crates/sych-adapters/src/lint/` |

The same period also refines context budgets, publication retries and generated-file exclusions. These are incremental changes to the existing review pipeline, not evidence that a separate earlier engine was retired.

### 3. October 29–30: evaluation and storage boundaries become more explicit

October 29 adds a verifier search intended to find evidence against an unresolved candidate (`0373ebc`) and an evaluation judge that rescores report meaning (`32c91d6`). The following tests exercise job leases, idempotency, budget boundaries and syntax evidence through real components. Current entry points include `crates/sych-app/src/quality/` and `crates/sych-app/tests/`.

On October 30, `d9c65a7` adds PostgreSQL server history and SQLite import. Its inspected change spans the connection layer, transactions, job/outbox consumers, import code, migrations and contract tests: 56 files, 4,182 added lines and 599 deleted lines in Git's diff statistics, including tests and other supporting files.

This is a supported example of a broad storage refactor: an originally SQLite-only store becomes dual-backend, with explicit import support. It is **not** a removal of SQLite. Both `migrations/sqlite/` and `migrations/postgres/`, plus `crates/sych-storage/src/connection.rs` and `crates/sych-storage/src/import.rs`, survive at the documented revision.

### 4. November 1–3: the browser and public distribution arrive

November 1 adds dashboard-oriented reads (`76a387f`), GitHub sign-in with repository roles and audit logging (`f4ae02c`), the Vue scaffold (`680a07b`) and its first screens (`8e92b5d`). The implementation remains in `web/src/`, with API/auth orchestration in `crates/sych-app/src/server/views.rs`, `crates/sych-app/src/server/auth.rs` and `crates/sych-app/src/server/ui.rs`.

November 2–3 extends the interface with waivers, audit actions, queues, connection diagnostics, effective policy, analytics, exports, multi-server navigation and rule suggestions. These features add operator and reader workflows around the existing reviewer; they do not replace the local CLI.

`1d760be` on November 2 introduces Apache-2.0 licensing, the Starlight documentation site, an installation guide and release-build automation. `site/scripts/sync-docs.mjs` still publishes the guides from `docs/`, while `.github/workflows/release.yml` provides the release-build workflow. A workflow landing is not evidence that a particular release asset was successfully published.

### 5. November 4–8: operations, traceability and a separated playground

November 4 adds slot-deduplicated weekly digest delivery to Slack/email (`f7c9d2c`). November 5–6 adds richer verifier-answer retention, replay evaluation, overlapping-finding preservation, moved-effect evidence, fixture-path filtering and explicit partial-review explanations. Current homes include `crates/sych-app/src/server/digest.rs`, `crates/sych-core/src/analysis/verify.rs`, `crates/sych-app/src/quality/replay.rs` and `crates/sych-core/src/publication/summary.rs`.

November 7 adds a signed, scoped read-only Slack command (`f6e2b8f`) and separate playground run accounting (`2cf5e1e`); November 8 exposes the playground in the API/dashboard (`acaf4a3`). This survives in `crates/sych-app/src/server/slack.rs`, `crates/sych-app/src/server/playground.rs` and `web/src/modules/Playground/`.

`ec4b2ac` on November 8 changes the workspace and installation examples from 0.1.0 to **0.2.0**. That commit also changes the README's “first public release” label from 0.1.0 to 0.2.0. The safe historical claim is that the version and documentation changed; Git alone does not establish that two public releases were actually distributed.

### 6. November 9–12: searches name their limits, sides and moved code

The latest sequence concentrates on what the reviewer can legitimately infer from the source it sees:

- November 9, `7f7f9f0`: bounded surrounding context for search evidence, implemented in `crates/sych-core/src/analysis/search_context.rs`.
- November 11, `316426d`: clearer reporting of exhausted provider limits.
- November 11, `122b952`: pinned Easement architecture checks and language indexers, in `crates/sych-adapters/src/lint/easement/` and `crates/sych-adapters/src/tools/indexers.json`.
- November 11, `a108d0f`: discard blank or repeated model questions, needs and limitations.
- November 12, `2821a5e`: a search answer identifies its source side and summarizes the other side, rather than allowing absence on BASE to imply absence on HEAD.
- November 12, `00dc763`: deterministic moved-code facts keep moved tests and other code from being presented only as removals. The new implementation is `crates/sych-core/src/analysis/context/moves.rs`, with cases in `crates/sych-core/tests/analysis/moves.rs`.

The final two are dated November 12 in their recorded `+07:00` commit offset. They fall on November 11 if normalized to UTC, which is why this wiki states its date convention.

## What changed or disappeared, and what did not

| Historical component or shape | Supported transition | How to read it now |
| --- | --- | --- |
| SQLite-only persistence | PostgreSQL and SQLite import added October 30 in `d9c65a7` | SQLite remains supported; this is backend expansion/refactoring, not deprecation |
| [crates/sych-core/tests/config.rs](https://github.com/bondiano/sych/blob/4c8441413d93a652e9b8e3e1f6e231057dcf66f6/crates/sych-core/tests/config.rs) | Renamed/split into `crates/sych-core/tests/config/main.rs` and `crates/sych-core/tests/config/models.rs` on October 29 in `d49e2a7` | A file deletion in a no-renames churn report does not mean those tests were abandoned |
| [crates/sych-adapters/tests/git_snapshot.rs](https://github.com/bondiano/sych/blob/8e92b5d8c6cd72e2f606cecf487cda0fd62d1348/crates/sych-adapters/tests/git_snapshot.rs) | Moved into `crates/sych-adapters/tests/git_snapshot/main.rs`, with `crates/sych-adapters/tests/git_snapshot/generated.rs` added November 1 in `e0f88ee` | A directory-based test suite replaces the old file layout |
| Internal specification and roadmap documents | [docs/SYCH_SPEC.md](https://github.com/bondiano/sych/blob/8bd7310909d2e6196aad573bd3e981de957d0e0c/docs/SYCH_SPEC.md) and [docs/SYCH_ROADMAP.md](https://github.com/bondiano/sych/blob/8bd7310909d2e6196aad573bd3e981de957d0e0c/docs/SYCH_ROADMAP.md) removed October 28 in `0334dd4`; the roadmap was reintroduced that day by `6462ca3` and removed again November 1 by `1401c4a` | Historical planning documents are not current public contracts |
| Archived model probes, review examples and evaluation reports | Removed November 1 in `1401c4a` | Removing recorded outputs does not show that their model providers were removed |
| Long milestone-oriented README | Rewritten October 28 in `0334dd4`; installation and release-oriented content added November 2 in `1d760be` | `README.md` and `docs/README.md` are the current navigation, not the deleted plan |

The inspected history supports the storage refactor, test-file reorganizations and documentation rewrite above. It does **not** establish a wholesale review-engine rewrite, retirement of the five-crate architecture or replacement of Rust with another language. The enduring planner/reducer, snapshot and evidence contracts are described in [Architecture](overview--architecture).

## Dated growth trajectory

These checkpoints use the latest default-branch commit on or before each recorded calendar date. Source/test classifications are held fixed across snapshots so generated report churn and vendored UI components do not masquerade as implementation growth.

| Date | Commit | Tracked files, all buckets | Source files | Source lines | Separate test lines |
| --- | --- | ---: | ---: | ---: | ---: |
| 2026-10-26 | `252c689` | 497 | 201 | 41,412 | 14,371 |
| 2026-10-28 | `868463c` | 616 | 238 | 49,608 | 17,693 |
| 2026-10-30 | `d9c65a7` | 651 | 243 | 51,710 | 20,471 |
| 2026-11-01 | `2057ac8` | 751 | 314 | 56,950 | 22,348 |
| 2026-11-03 | `5f2dd90` | 854 | 385 | 63,159 | 23,860 |
| 2026-11-08 | `5f420a7` | 908 | 419 | 67,121 | 25,819 |
| 2026-11-12 | `00dc763` | 926 | 426 | 68,712 | 27,393 |

From the initial recorded snapshot to the documented head, owned source physical lines grow approximately **65.9%** and separate-test lines **90.6%**. These include comments and blanks, leave inline tests inside source files, and cover only the recorded 18-day calendar span. They are not development-speed, adoption or quality measurements.
