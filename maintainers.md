# Maintainer and contributor map

The default-branch history supports two human Git author identities: **Vassiliy Kuzenkov**, also recorded as **bondiano**, and **Eduard**. This is a source-derived routing aid, not a formal assignment of review authority or a promise of availability.

## Source-derived contacts

| Subsystem | Contributors in default-branch history | Last subsystem activity | Source scope |
| --- | --- | --- | --- |
| Review analysis | Vassiliy Kuzenkov (bondiano), Eduard | 2026-11-12 | `crates/sych-core/src/analysis/`; Eduard's assessment-schema change is recorded in `8795922` |
| Model contracts and routing | Vassiliy Kuzenkov (bondiano), Eduard | 2026-11-11 | `crates/sych-core/src/model/`; Eduard's structured-output change is recorded in `8795922` |
| External adapters | Vassiliy Kuzenkov (bondiano) | 2026-11-12 | `crates/sych-adapters/` |
| Durable storage | Vassiliy Kuzenkov (bondiano) | 2026-11-12 | `crates/sych-storage/` |
| GitHub App and API | Vassiliy Kuzenkov (bondiano) | 2026-11-12 | `crates/sych-app/src/server/` |
| Dashboard | Vassiliy Kuzenkov (bondiano) | 2026-11-08 | `web/` |

Dates are the latest commit dates for each source scope, not a measure of any person's activity or availability.

The repository has **no CODEOWNERS file** at the documented revision. Ownership should therefore be confirmed on the PR, not inferred from directory names, a commit byline or activity volume. Bot identities, email addresses and per-person activity metrics are intentionally omitted; `bondiano` and Vassiliy are not counted as separate people.

The evidence basis is author identity and changed paths from `git log origin/main`, not local wiki-generation history or co-author trailers. See [Crates](crates), [Server](apps--server) and [Models](features--models) for modification entry points and test boundaries.

## Review responsibility

`AGENTS.md` governs agent changes: fresh branch from `origin/main`, `just check` before pushing, a PR to `main`, Sych review of **every pushed head**, and green CI before merge. Real findings and UNKNOWNs require handling; false positives need an explanation rather than code bent to satisfy the reviewer. Missing review or partial coverage must be reported.

This map grants no credential, production access, waiver authority or merge permission. Those are configured separately in `crates/sych-core/src/config/http.rs`, enforced by `crates/sych-app/src/server/caller.rs` and repository hosting policy. Follow [Development workflow](how-to-contribute--development-workflow).
