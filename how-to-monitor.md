# Monitoring

Monitor process health, durable work, review coverage, model accounting and publication independently. The server exports Prometheus text and structured log fields, while authenticated API/dashboard views explain individual runs and operator decisions.

## Health checks and scrape access

`crates/sych-app/src/server/mod.rs` implements:

| Endpoint | Success | What it actually tests |
| --- | --- | --- |
| `GET /health/live` | 200, `{"status":"live"}` | The process answers HTTP |
| `GET /health/ready` | 200, `{"status":"ready"}` | Database ping succeeds and the artifact directory accepts a temporary file |
| Readiness failure | 503, `{"status":"not_ready"}` | Either DB access or artifact-directory creation/write check failed |

Neither probe tests GitHub, a model request, queue progress, remote publication or full artifact integrity. All three server roles expose probes; an API-only process can be ready while no worker is running.

The main listener's `GET /metrics` accepts only actual peer IPs in `http.metrics_allow`, defaulting to loopback in `docs/examples/server/sych.yaml`. A disallowed peer gets 403; a storage scrape failure gets 503. Forwarded client headers do not override the peer check.

`SYCH_METRICS_BIND`, for example a deployment-chosen private socket, enables a second listener serving **only** `/metrics`. It has no peer allowlist or API authentication: restrict it with network policy/firewall and never attach public ingress. An invalid or occupied socket fails startup. Unset means no extra listener. See [Deployment](deployment).

## Metric families

The exact renderer is `crates/sych-app/src/server/metrics.rs`; the database queries are `crates/sych-storage/src/api.rs`. Labels are bounded states, coverage, judgment, scopes and rejection reasons, not repository paths, run IDs or user payloads.

### Durable-state gauges

| Metric | Label / meaning |
| --- | --- |
| `sych_runs` | `state`: stored review runs by execution state |
| `sych_runs_by_coverage` | `coverage`: stored review runs with recorded coverage |
| `sych_unknown_obligations` | Sum of recorded unknown obligations for review runs |
| `sych_jobs` | `state`: jobs |
| `sych_queue_oldest_age_seconds` | Queued-job age derived from the earliest `next_attempt_at` |
| `sych_model_attempts` | `state`: ledger attempts |
| `sych_publications` | `state`: publication operations |
| `sych_outbox_lag_seconds` | Age from creation of the oldest `PENDING` publication |
| `sych_uncertain_age_seconds` | Age from creation of the oldest `UNCERTAIN` publication |
| `sych_publication_repairs` | Retained `PUBLICATION_REPAIRED` change-event count |
| `sych_feedback` | `judgement`: stored feedback rows |
| `sych_artifact_bytes` | Sum of stored artifact metadata sizes |
| `sych_artifacts` | Artifact rows |
| `sych_tour_sessions` | `state`: tour sessions |
| `sych_tour_questions` | Stored tour exchanges |
| `sych_digests_undelivered` | Recent weekly sends that failed finally or never reported back |

These are point-in-time **gauges**, even where the value sounds like a cumulative count. State transitions and retention can reduce them. Do not assume they are monotonically increasing event counters. Label rows can be absent when no matching data exists. The queue-age query uses queued jobs' scheduled attempt times, so it is not a measured service latency histogram.

The review-state/coverage/unknown gauges exclude playground runs; jobs, attempts and money include their real resource use. Artifact byte totals describe tracked artifacts, not total volume usage including mirrors, caches, database files or WAL.

### Money and token gauges

| Metric | Meaning |
| --- | --- |
| `sych_model_input_tokens` | Sum of reported input tokens in retained attempts |
| `sych_model_output_tokens` | Sum of reported output tokens in retained attempts |
| `sych_cost_known_micro_usd` | Settled known model charges |
| `sych_reserved_micro_usd` | Held money for `RESERVED` and `UNKNOWN` attempts |
| `sych_superseded_cost_micro_usd` | Recorded charges belonging to superseded runs |
| `sych_budget_spent_micro_usd{scope="daily\|monthly"}` | Highest tenant spend for the UTC day/month, including held reservations |
| `sych_budget_limit_micro_usd{scope="daily\|monthly"}` | Configured tenant cap; absent for an uncapped scope |

Amounts are micro-USD, not dollars. Unknown cost is not zero, and reservations are not the same as settled spend. The budget-spend series is the **highest tenant's** value, not the sum of tenant budgets or a per-repository allocation. See [Models](features--models) for reservation/settlement semantics.

### Process-local counters

| Metric | Labels / behavior |
| --- | --- |
| `sych_webhooks` | `outcome="stored"` or `"duplicate"`; rejected deliveries also have `reason` |
| `sych_reconcile_failures` | Number of repository reads reconciliation could not complete |

Webhook rejection reasons are exactly `BAD_SIGNATURE`, `BODY_TOO_LARGE`, `CONTENT_TYPE`, `INVALID_DELIVERY`, `NOT_FOUND` and `STORAGE_UNAVAILABLE`. These counters start with the process and reset on restart; a split worker does not receive the API process's in-memory webhook counters.

The DB-derived gauges can be identical across API/worker processes sharing storage. Do not sum repeated shared-database series across instances as though each represented disjoint work; process-local counters have a different scope.

## Existing views, not an invented monitoring stack

The [dashboard](apps--dashboard) has Overview, Queue, Changes/Runs, Analytics, Audit and Admin screens. It is a shipped application reader/operator UI, not a preinstalled Grafana dashboard.

| Need | Existing API / guide |
| --- | --- |
| Current jobs and unresolved publication decisions | `/v1/jobs`, `/v1/publications`; [Operations and policy](apps--dashboard--operations-and-policy) |
| Run state, result, pinned snapshots and attempts | `/v1/runs/:id`, `/result`, `/snapshots`, `/attempts`; [Review reader](apps--dashboard--review-reader) |
| Feedback usefulness and settled finding outcomes | `/v1/analytics/quality` |
| Execution outcomes, coverage gaps and unknown reasons | `/v1/analytics/honesty` |
| Known cost, unknown-cost calls and tenant budget context | `/v1/analytics/cost` |
| Latency sample count, median and p90 | `/v1/analytics/latency` |
| Last-seven-day report | `/v1/reports/weekly` |
| Connection pin, webhook receipts and redacted startup config | `/v1/admin/connections`, `/v1/admin/deliveries`, `/v1/admin/config` |
| Weekly notification outcomes | `/v1/admin/digests` |

These are authorized, repository-scoped views with role restrictions; an admin endpoint is not public because its path is listed here. Follow [Operator capabilities and auth](apps--server--operator-capabilities-and-auth).

Latency analytics distinguish creation-to-delivery, run duration and queue wait. They are not Prometheus histogram families or promised SLOs, and retention/available sample counts matter. Feedback analytics are user judgments, not independently measured model precision; the [quality evaluation](how-to-contribute--testing#real-model-methodology) is separate.

For policy tuning, follow [Findings and policy](apps--server--findings-and-policy). The implementation in `crates/sych-core/src/suggest.rs` requires **at least five adverse judgments** (`FALSE_POSITIVE` or `WONT_FIX`) and a 60% adverse share for a directory exception, not merely five total judgments. Demotion needs a required rule with at least ten judgments and 50% false positives. These are suggestion rules, not monitoring alert thresholds, and never automatically edit policy.

## Logs and durable investigation records

`crates/sych-app/bin/sych.rs` initializes a formatted stderr subscriber. Default filter:

```text
warn,sych_app=info,sych_adapters=info,sych_storage=info
```

`SYCH_LOG` overrides the filter. The formatter suppresses its own timestamps and target names and uses terminal-aware ANSI. The repository does not configure log shipping, log retention, OpenTelemetry spans or a distributed tracing collector.

Useful messages in `crates/sych-app/src/server/worker.rs` include job claim/run/epoch, waiting for evidence, lease loss, delayed retry and analysis failure. `crates/sych-app/src/server/engine.rs` reports scheduler/reconciliation/maintenance errors and prune counts. Preserve relevant run/change/generation identifiers without copying credentials, source payloads, prompts or raw model responses into logs.

Durable change events, publication operations, model attempts and `audit_events` complement ephemeral process logs. They have different retention policies; audit and run rows are not removed by the implemented age pruning, while jobs, settled attempts and change events may disappear. See [Storage](crates--storage) and [Deployment retention](deployment#retention-and-cleanup).

HTTP failures use `error.code`, `message`, `retryable`, `correlation_id` and `details` rather than returning stack traces or secret material. Use the code/correlation ID in an investigation and consult [Debugging](how-to-contribute--debugging).

## Respond by layer

1. **Readiness fails:** verify DB reachability/current schema and artifact permissions/free space. A metrics failure can also be storage-related; liveness alone is insufficient.
2. **Queue grows:** confirm an actual worker role, claim/retry state, evidence wait and configured deadlines. Do not mistake an intentional CI wait for completed analysis.
3. **Coverage degrades:** inspect honesty reasons, CI binding, semantic/tool support, source exclusions, context bounds and model budgets. An empty findings list is not evidence of complete coverage.
4. **Reservations/unknown charges persist:** inspect the ledger and provider outcome before retrying. Do not zero or release an unknown charge just to unblock a cap.
5. **Publication lags or is uncertain:** inspect the operation and [publication reconciler](apps--server--workers-and-publication). Unknown remote outcome is not a safe CREATE retry.
6. **Reconciliation fails:** inspect App installation/repository permissions, credentials, rate limits and SCM failures. Accepted webhooks do not prove periodic reads still work.
7. **Weekly digest is undelivered:** inspect the restricted digest endpoint and notification configuration. Its transport outcome does not change the underlying review result.

`docs/examples/server/alerts.yaml` contains **example** Prometheus alert rules, explicitly described as tunable starting points, not SLAs. Review their expressions against these gauge/counter semantics and your deployment before installing them. This wiki supplies no new alert thresholds, availability targets, scrape interval, Grafana files or paging configuration.

## Source and validation boundary

Key sources: `crates/sych-app/src/server/mod.rs`, `crates/sych-app/src/server/metrics.rs`, `crates/sych-storage/src/api.rs`, `crates/sych-app/src/server/analytics.rs`, `crates/sych-app/bin/sych.rs`, `docs/SERVER.md`, `docs/examples/server/alerts.yaml`.

This page describes inspected implementation, not a live deployment verification. No health probe, scrape, alert, paid model request or notification delivery was executed during this wiki-writing run.
