# Contributing

Start with the boundary you want to change, add a deterministic contract for the behavior, and run the full check before proposing it. Sych reviews its own pull requests, so reporting reviewer mistakes and incomplete coverage is part of contributing, not an exception to the workflow.

## Contributor guide

| Goal | Guide |
| --- | --- |
| Prepare a branch, checks and self-review | [Development workflow](how-to-contribute--development-workflow) |
| Choose tests, fixtures or a quality evaluation | [Testing](how-to-contribute--testing) |
| Investigate a local result or server failure | [Debugging](how-to-contribute--debugging) |
| Find build, generation and performance commands | [Tooling](how-to-contribute--tooling) |
| Follow code and evidence conventions | [Patterns and conventions](how-to-contribute--patterns-and-conventions) |
| Operate a deployed server | [Deployment](deployment), [Monitoring](how-to-monitor) |

For initial setup, follow [Getting started](overview--getting-started). The pinned prerequisites are in `rust-toolchain.toml`, `web/package.json` and `.github/workflows/ci.yml`; the command definitions are in `justfile`.

## Find the right implementation

| Change | Start here |
| --- | --- |
| Obligations, evidence acceptance, context or model passes | [Review analysis](features--review) |
| Git, language servers, syntax, linters or CI reports | [Facts](features--facts), [Adapters](crates--adapters) |
| Providers, routing, cost or reservations | [Models](features--models) |
| GitHub admission, jobs, publication, auth or operator APIs | [Server](apps--server) |
| Migrations, artifacts, import, retention or ledger persistence | [Storage](crates--storage) |
| Commands and rendering | [CLI](apps--cli) |
| Vue routes, queries and components | [Dashboard](apps--dashboard) |
| Published guides and site assets | [Documentation website](apps--docs-site) |

The crate dependency direction is described in [Workspace crates](crates). Keep pure decisions in core, external integrations in adapters/storage and composition in app. A new route or DTO often needs changes across Rust contracts, generated OpenAPI and the dashboard client, not only one handler.

## Minimum change checklist

1. Follow the branch and pull-request rules in `AGENTS.md`. Do not overwrite unrelated local changes.
2. Preserve snapshot/source-side identity, trust classes and separate execution/coverage/publication states. An unavailable check stays a gap.
3. Add a focused regression near the owning boundary. Use fixture labels as expected behavior, not as claims about production quality.
4. Regenerate contracts when needed, then run `just check`. This includes the dashboard, not only Rust. PostgreSQL and documentation-site checks are separate where applicable.
5. For a pushed code change, wait for Sych's review of the current head and resolve or explain every finding and `UNKNOWN`; green CI alone is insufficient.

These pages describe the contribution process. This wiki-writing run did not execute a push, open a PR, run a paid review or perform the self-review cycle.

## Key source files

| Source | Authority |
| --- | --- |
| `AGENTS.md` | Mandatory agent branch, check and current-head self-review rules |
| `README.md` | Project contribution guidance and Conventional Commits |
| `justfile` | Exact local check recipes |
| `.github/workflows/ci.yml` | Required Rust/dashboard and PostgreSQL jobs, CI evidence |
| `crates/sych-core/tests/contracts.rs` | Versioned documents and generated schema/OpenAPI contracts |
| `scripts/wait-sych` | Finite wait for the bot summary matching the PR head |
