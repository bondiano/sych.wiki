# Glossary

These terms distinguish what Sych reviewed, what it can prove, and what it published. They follow the domain contracts in `crates/sych-core/src/`.

| Term | Meaning | Source |
| --- | --- | --- |
| Source snapshot | Immutable identity of repository, target tip, diff base, head and manifests | `crates/sych-core/src/snapshot.rs` |
| Target tip | Target ref position that normally supplies the trusted repository policy | `crates/sych-app/src/review/mod.rs` |
| Diff base | Merge base or explicitly selected comparison commit, distinct from target tip | `crates/sych-core/src/snapshot.rs` |
| Head | Commit being reviewed, not the current working-tree contents | `crates/sych-core/src/snapshot.rs` |
| CodeRef | Snapshot-bound side, path, blob, inclusive line span and content hash | `crates/sych-core/src/snapshot.rs` |
| Policy snapshot | Trusted policy identity, configuration and rule hashes | `crates/sych-core/src/policy.rs` |
| Obligation | A requirement the planner says must be assessed for the change | `crates/sych-core/src/obligation.rs` |
| Applicability | Whether a rule applies, does not apply, or cannot yet be determined | `crates/sych-core/src/obligation.rs` |
| Evidence | A recorded observation with provenance, validity, trust and completeness | `crates/sych-core/src/evidence.rs` |
| ContextBroker | Builds bounded evidence packets and exposes typed source operations | `crates/sych-core/src/broker/mod.rs` |
| Candidate | Proposed defect, not yet an accepted finding | `crates/sych-core/src/finding.rs` |
| Finding | A defect that passed the verification contract | `crates/sych-core/src/finding.rs` |
| UNKNOWN | An obligation whose status cannot be established, with a reason and needed evidence | `crates/sych-core/src/obligation.rs` |
| Coverage | Complete for declared scope, partial, or unavailable, independently of recommendation | `crates/sych-core/src/status.rs` |
| Recommendation | Reducer output, not a model verdict or GitHub approval | `crates/sych-core/src/status.rs` |
| Execution outcome | How the run reached finalization, not whether its code is safe | `crates/sych-core/src/status.rs` |
| ModelGateway | Routes bounded model requests and accounts for their cost | `crates/sych-core/src/model/gateway.rs` |
| Fence | Ownership guard that prevents stale workers from committing protected work | `crates/sych-storage/src/jobs.rs` |
| Outbox | Durable publication intents whose delivery is reconciled separately | `crates/sych-storage/src/outbox.rs` |
| Relevance | Whether an immutable result still describes the current revision | `crates/sych-core/src/status.rs` |
| Waiver | Scoped risk acceptance that does not rewrite the underlying assessment | `crates/sych-core/src/finding.rs` |
| Tour | Guided explanation of a saved result with private reader progress | `crates/sych-core/src/tour.rs` |
| Handoff | Deterministic package of selected saved findings for a separate fix workflow | `crates/sych-core/src/handoff.rs` |

See [Review](features--review) for the analysis lifecycle and [Data models](reference--data-models) for document relationships.
