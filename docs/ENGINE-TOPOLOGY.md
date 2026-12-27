# Engine runtime topology

**Status: Proposed, 2026-12-26.** This describes the datopsis-engine runtime,
not Cloudroom agents. It is a deployment proposal separate from
[platform architecture](ARCHITECTURE.md), not an implementation or support claim.
All new counts, limits, deadlines and latency targets are **Proposed** owner decisions.

![Proposed engine coordinator and workers](diagrams/engine-topology.svg)

## Existing decisions and scope

[Engine decisions E1-E8](https://github.com/datopsis/datopsis-engine/blob/main/docs/DECISIONS.md)
remain authoritative: E2 selects Arrow Flight SQL plus bounded HTTP; E3 selects
remote typed authorization with engine enforcement; E6 fixes one tenant per
deployment; E7 derives numerical resource and recovery limits from J0 with owner
approval before MVP work; E8 gates further implementation on owner check-ins.
This document changes none of those decisions.

The [engine plan](https://github.com/datopsis/datopsis-engine/blob/main/docs/PLAN.md)
starts with bounded single-node DataFusion. DataFusion alone is not a distributed
scheduler. **Proposed:** use the same coordinator/executor trust boundaries in a
single process first, then qualify separate worker processes before claiming a
distributed engine. Coordinator/worker RPC, dispatch authorization and lifecycle
messages need platform contract review before dependent code. No new scheduler,
library, dependency or distributed MVP scope is approved by this document.

## Runtime roles

### Query coordinator

The coordinator terminates the authenticated client protocol, owns sessions and
query attempts, validates user tokens, obtains current authz decisions, resolves
stable table IDs/snapshots through the catalog, and produces the physical plan.
Only the coordinator holds user tokens and calls datopsis-authz. User identity
lookup, token refresh and policy refresh are not delegated to workers.

The coordinator requests scoped table credentials from the catalog on the user's
behalf, records the binding between query, principal, tenant, policy revision,
obligations and snapshot, and dispatches bounded fragments. The catalog remains
an independent enforcement point and calls authz itself under the catalog
contract; "only the coordinator calls authz" refers to engine roles, not a bypass
of catalog enforcement.

The coordinator handles admission, placement, cancellation, query audit and
result delivery. It must redact user tokens, credentials, data and sensitive plan
literals from logs, metrics, crash reports and error messages. Query IDs are
correlation identifiers, never bearer authorization.

### Executor / worker

A worker executes an assigned fragment and applies typed obligations at every
scan before data leaves the scan boundary. It receives no user token, refresh
token, catalog vendor identity, STS signing key or broad storage credential.
It receives only the query's table-scoped, operation-scoped expiring storage keys,
the typed obligations, stable field/table IDs, snapshot, resource budget and
attempt deadline. Workers use service identity for coordinator mTLS; they cannot
impersonate a user or ask authz/catalog for wider permissions.

**Proposed:** bind each dispatch to the authorized coordinator, tenant, query,
attempt, assigned worker, immutable plan digest, table/snapshot, policy revision,
obligations and expiries. Require authenticated integrity and reject stale,
replayed, mismatched or unsupported dispatches. This is a new contract to review,
not an assumed field extension to the
[Decision API draft in PR #3](https://github.com/datopsis/datopsis-platform/pull/3).
Unknown obligations, missing fields or unsupported enforcement capability deny
execution; never discard an obligation to make a plan executable.

Workers may exchange intermediate results only over authenticated internal links
for authorized fragments. They do not fetch user tokens from a shared store.
Coordinator-side result delivery rechecks the query's authorization lifecycle;
worker readiness alone is not permission to continue after revocation.

### What worker compromise means

Credential isolation limits a compromised worker to the table prefixes and
operations granted to its assigned queries, until those credentials expire.
It cannot mint broader credentials or use user tokens it never received. It may
still steal all reachable bytes within those prefixes during the residual window.

Typed row filters and masks are software enforcement by the worker. A fully
compromised worker can ignore them and read rows that the same table-scoped key
can reach. Therefore "only what that query was allowed" is true at the granted
storage scope, not a claim of row/column confidentiality against malicious
executor code. **Proposed:** treat workers as trusted enforcement code inside an
isolated deployment, with least privilege, network isolation and query-scoped
credential delivery. If malicious-worker row isolation is required, an enforcing
scan proxy or separately protected data layout needs another design/owner decision;
shipping obligations alone cannot establish it (owner question 3).

## Placement and scaling

**Proposed:** the coordinator schedules fragments using current worker health,
reserved CPU/memory/spill capacity, data locality and enforcement capabilities.
Placement respects tenant and residency boundaries before optimizing latency.
Do not place work on an incompatible worker and rely on a later retry to secure it.

Add workers by enrolling an approved service identity, verifying image/contract
pins and obligation support, then advertising available capacity. Remove workers
by marking them draining, stopping new assignments, waiting for authorized work
or cancelling it at the approved deadline, then revoking service access and
cleaning spill. Autoscaling must preserve admitted query budgets; an empty queue
is not evidence that an in-flight worker can be deleted.

A lost worker invalidates its query attempt. **Proposed:** retry read fragments
only against the same authorized snapshot after rechecking policy and residual
credential lifetime. Fence old attempts and suppress duplicate result delivery.
Mutations require catalog idempotency and commit reconciliation; never replay
unknown-outcome writes merely because a worker timed out. Do not extend query or
key expiry when placing a retry.

**Proposed:** let placement and capacity be inventory-driven rather than assigning
an arbitrary workers-per-coordinator ratio. J0 must supply workload mix,
concurrency, table sizes, scan/egress volume, skew and spill behavior; qualification
must include lost-worker headroom (owner questions 1 and 4).

## Coordinator high availability

**Proposed:** run 2 coordinators for the first HA profile, each owning its sessions
and query attempts, behind a session-aware redundant ingress. This is a proposed
count (owner question 2), not a decided engine implementation. Admission and
per-tenant budgets must not double when traffic moves between coordinators.
Shared admission leases require a reviewed consistency contract or conservative
static partitions; fail closed if ownership cannot be established.

On coordinator failure, another coordinator accepts new sessions after validation.
**Proposed:** fail affected in-flight queries explicitly and require a fresh
authorized retry rather than claiming transparent session migration. Workers
cancel when the coordinator lease expires, discard keys and spill, and never
self-elect a coordinator. A replacement fences old attempts before redispatch.
Lease, drain and fresh-admission recovery deadlines come from J0 (question 5).
Persistent catalog state remains outside the engine; runtime checkpointing is
not permission to replay old grants, plans or credentials.

## Security and outage behavior

- Coordinator-to-worker and worker-to-coordinator links require mTLS, exact peer
  identity and role authorization, with no plaintext alternate path. Protect
  worker exchanges and storage links too. Follow named profiles and the
  [PQ plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PQ-PLAN.md);
  a frontend proxy does not secure internal worker traffic.
- The coordinator reauthorizes before credential refresh, redispatch and policy
  cache expiry; the worker only accepts a refreshed dispatch from that coordinator.
  No worker refreshes its own storage keys. Expiry is absolute across attempts.
- If authz, live identity lookup, catalog, audit durability or clock validation
  is unusable, deny new work and stop work requiring renewed authorization.
  Recover without restarting the engine once validated dependencies return (E7).
- **Proposed:** a worker's authorization lease must not outlive the earliest of
  the decision validity, worker lease, query deadline and key expiry. Choose
  heartbeat/recheck deadlines only after measuring the end-to-end revocation
  budget (question 6); a heartbeat is not a cached allow renewal.
- Short decision TTLs do not revoke an already-issued S3 credential. Historical
  supplied context is grant about 0.05 s, group about 0.4 s and storage keys about
  15 min; these are not new targets. The
  [Phase D plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
  additionally accounts for issuance delay and clock skew in the residual window.
  Preserve restrict-first activation and catalogue drain evidence for protected
  tables; do not give direct credentials to an unqualified enforcing path.
- A failed coordinator cannot instantly erase keys copied by a worker. Report
  cancelled execution separately from residual storage access. Keep private
  spill bounded and inaccessible after cancellation or crash.

## Resource limits under E7

Every number remains **Proposed: TBD from J0, owner approval required**. This
matrix defines what must be measured; it invents no default sizes or limits.
Apply limits at coordinator admission, worker execution and the host runtime.

| Budget | Enforcement and evidence needed | Owner question |
| --- | --- | --- |
| Concurrent queries, queued queries and queue wait | Tenant-wide admission accounting across coordinators; reject overload with bounded queues | 7 |
| Per-query, per-worker and deployment memory | Reservations before placement, host/container memory enforcement, predictable cancellation on pressure | 8 |
| CPU, execution time and fragment parallelism | Scheduler/runtime controls, query deadlines and fairness under skew | 9 |
| Spill bytes, disk quota and cleanup deadline | Private directories, encrypted storage as required by profile, exhaustion and crash-cleanup tests | 10 |
| Scan bytes, result bytes and egress | Enforced metering before unbounded scan/stream amplification; cancel on budget exhaustion | 11 |
| Worker count and coordinator capacity | J0 workload sizing, locality and spare capacity during a failure | 4 |
| Recovery, lease and drain time | Lost-worker/coordinator tests and no-restart dependency recovery | 5 |
| Authz/catalog/dispatch latency | Separate hop measurements and total planning/first-result budget without relaxing security | 12 |

Configured limits must be observable without leaking query data or tokens. Report
queueing, reserved versus used capacity, cancelled attempts, spill cleanup,
decision revision and dependency health. A resource-limit failure is not a
reason to skip a filter, return partial unmarked results or widen storage scope.

## Qualification and supported shape

**Proposed:** retain single-node execution as the first qualification baseline.
Distributed execution remains unsupported until owner-approved spikes prove
scan enforcement through optimizer rewrites and pushdown, replay denial,
credential scoping, cancellation, orphan cleanup and lost-worker recovery.

System tests in lakehouse-integration must run the pinned contract combination
and test revocation during scans, joins, aggregates, exchanges, retries, spill,
result streaming and dependency outages. Test missing/unknown obligations and a
worker advertising false capabilities. Prove exact results against the approved
J0 inventory and enforce limits under saturation on both supported architectures.
No Trino removal follows merely from a successful distributed read demo; E4/E5
still require all retained writes, maintenance and required workloads.

## Decisions for the owner

1. Should separate workers be qualified beyond the single-node baseline?
   Recommendation: **Proposed** preserve the existing bounded single-node scope
   first and require owner-approved distributed spikes and contract review before implementation.
2. What coordinator HA shape should be qualified? Recommendation:
   **Proposed 2 coordinators**, session-aware routing, explicit failure of in-flight
   queries and fresh authorized retry; do not promise transparent migration.
3. What worker-compromise guarantee is required? Recommendation:
   **Proposed** trusted worker enforcement with table-scoped exposure clearly
   documented; require another design if malicious-worker row/column isolation is needed.
4. What worker counts and host sizes should be supported? Recommendation:
   **Proposed TBD from J0**, including failure headroom and locality; no fixed
   worker ratio or hardware size before owner approval.
5. What recovery, coordinator-lease and worker-drain deadlines should apply?
   Recommendation: **Proposed TBD from J0** with bounded orphan work and no-restart
   recovery; approve explicit deadlines before distributed qualification.
6. What reauthorization/cache budget preserves revocation during remote execution?
   Recommendation: **Proposed TBD from measured end-to-end evidence**, preserving
   current qualified bounds and never renewing a lease from cached authorization alone.
7. What concurrency, queue-length and queue-wait limits should be enforced?
   Recommendation: **Proposed TBD from J0**, tenant-wide across coordinators.
8. What query, worker and deployment memory limits should be enforced?
   Recommendation: **Proposed TBD from J0**, with reservations and host enforcement.
9. What CPU, execution-time and fragment-parallelism limits should be enforced?
   Recommendation: **Proposed TBD from J0**, with explicit saturation/fairness tests.
10. What spill capacity and cleanup deadline should be enforced? Recommendation:
    **Proposed TBD from J0**, including full-disk, cancellation and crash evidence.
11. What scan, result and egress sizes should be allowed? Recommendation:
    **Proposed TBD from J0**, metered and enforced before unbounded work.
12. What planning, dependency-hop and first-result latency budgets should apply?
    Recommendation: **Proposed TBD from J0** measurements without weakening authz or audit.
13. Should the runtime dispatch contract be drafted next? Recommendation:
    **Proposed** platform-first review by engine, authz, catalog and datopsis
    coordinators, followed by owner approval; pin it before dependent code.
