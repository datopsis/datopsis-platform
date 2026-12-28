# Platform operations

**Status: Proposed, 2026-12-26.** Audience: operators, on-call staff and component
coordinators. This is an operating model/runbook proposal, not installed alerts,
a running telemetry backend or a service commitment. All new alert thresholds,
retention, sampling, retry, capacity and response targets are **Proposed: TBD**.

![Proposed telemetry and incident workflow](diagrams/operations.svg)

## Operating invariants and ownership

Start from [architecture](ARCHITECTURE.md) and [owner decisions](DECISIONS.md).
Keep fail-closed authorization, scoped keys, durable catalog state and honest
outstanding-key expiry during incidents. Never disable audit, broaden credentials,
accept stale identity or bypass a required check merely to restore availability.
The operator owns deployment configuration, clocks, secrets, network, storage,
backups and recovery; component coordinators own their repos and report to the
datopsis coordinator. The owner approves irreversible recovery/tradeoff decisions.

Record the active image/contract/profile pins and affected sites/architectures
before diagnosing. Liveness describes process health; readiness describes whether
it can safely serve. A dependency outage should remove readiness rather than
create a restart loop. Recovery is measured by allowed and denied control requests
and consistent state, not just a green process endpoint.

## OpenTelemetry and safe correlation

**Proposed:** each component emits bounded metrics, structured logs and traces
through authenticated collectors. Carry request, trace, query, decision and
issuance correlation identifiers in controlled logs/traces, with explicit
producer identity and revision context. Do not turn per-user, query, table or
request IDs into unbounded metric labels. Trust incoming trace context only as
correlation, never identity or authorization.

| Signal area | Proposed visibility | Boundary |
| --- | --- | --- |
| Identity | Login/token/group lookup errors, dependency health and verifier refresh | No token bodies, credentials or unredacted identity claims |
| Authz | Allow/deny/error category, policy/group freshness, decision latency, audit write health | Denial is not automatically an incident; distinguish expected refusals from dependency failure |
| Catalog | Commit conflicts/unknown outcomes, issuance refusal, ledger/drain state, outbox lag | No key values or sensitive metadata payloads |
| Engine | Admission/queueing, resource reservations, scan/spill/cancellation and orphan attempts | Query text and row values off by default; IDs in restricted traces, not metrics cardinality |
| PostgreSQL | Durability/quorum, eligible standby position, connection pressure, disk and WAL/archive health | Separate database/role health; no logged passwords or SQL carrying sensitive values |
| SeaweedFS | Master quorum, actual placement, volume/filer health, STS refusal/expiry and capacity | Raw role listeners/metrics must not become client bypass paths |
| PKI/network | Peer/profile mismatch, certificate renewal risk, routing and prohibited reachability | Public fingerprints/profile digests are useful; private signing material never collected |
| Audit/backup | Durable append health, export lag/gaps, restore freshness and verification status | Export delivery does not replace origin durability or a proven restore |

Choose sampling and collector buffering from tested load. Trace sampling must
not drop mandatory audit events. Telemetry backpressure must be bounded; an
optional metrics sink failing differs from the required audit store failing.
No observability agent gets data access or signing privileges just to collect health.

## Audit export

The [audit draft in PR #3](https://github.com/datopsis/datopsis-platform/pull/3)
proposes append-only producer records, correlation and export. **Proposed:** write
required origin audit durably before the governed effect, then export through a
bounded authenticated delivery/outbox path. Keep producer sequence/instance identity
and detect duplicate, gap, replay and restart discontinuity; consumers must not
silently discard a missing range. Correlation is not a global transaction.

Protect export credentials, customer/site routing and residency. Restrict query
text, secrets and row values; retention/deletion and access to audit are audited
administrative policy choices. A hash-linked store is tamper-evident only under
its protected anchoring/access assumptions, not universally tamper-proof.

Export outage may queue within the approved durable capacity without erasing
origin records. If required durable audit is unavailable, deny actions under the
proposed production rule and alert; do not create an indefinite memory-only buffer.
Whether that rule applies to every profile remains an owner question in the draft.

## Alerts and runbooks

**Proposed:** alert on actionable violated invariants, imminent loss of safe
capacity and sustained dependency failure. Every alert names its component/site,
active pins, impact, denial reason, owner and runbook. Suppress duplicate symptoms
without hiding the first failed dependency or its duration. All numeric thresholds
and escalation times remain owner-gated, not copied from a development fixture.

| Trigger | Safe diagnostic and recovery sequence | Never do |
| --- | --- | --- |
| Identity unavailable / group evidence stale | Confirm issuer/group path and trust; route to qualified healthy instance; verify current membership and old-token denial after recovery | Use stale token groups or static shared identities |
| Authz unavailable | Check service readiness, database/Rauthy/audit health and exact revision; restore valid dependencies and verify allow/deny controls | Treat decision cache as an unapproved offline mode |
| Catalog commit outcome unknown | Record request/transaction identity; inspect through approved read-only diagnostics; reconcile pointer/object state before retry | Blindly replay a mutation or overwrite metadata |
| PostgreSQL primary/quorum failure | Stop unsafe writers, inspect eligible durable copies, fence old primary and use reviewed promotion procedure | Promote a lagging copy or alter production DB without approval |
| Storage/filer/master failure or full disk | Inspect actual placement/quorum and referenced object health; deny unsafe writes; repair under component procedure | Delete referenced objects, audit or spill evidence indiscriminately to free space |
| Drain never becomes effective | Inspect conservative outstanding expiries, ledger intents, issuer reachability and clock evidence | Shorten drain or pretend an ambiguous key was never minted |
| Clock/trust/profile failure | Stop unsafe issuance; restore validated time/trust through approved profile; recheck expiry and denial controls | Disable certificate checks, extend credentials or silently select classical fallback |
| Worker/coordinator loss | Fence/cancel old attempts, clean bounded private spill and reauthorize new attempts | Replay old plans/keys or promise transparent session migration |
| Audit origin/export problem | Distinguish origin durability from sink lag; preserve records, capacity and gap evidence; restore authenticated delivery | Drop required records or log secrets for easier diagnosis |
| Suspected credential compromise | Contain scoped identity/routes, preserve nonsecret evidence, invoke approved revocation/rotation and notify responsible coordinator | Publicly disclose secrets, post upstream or assume session cancellation revokes S3 keys |

[Phase D](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
and [STS docs](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STS.md)
retain the emergency disruptive signing-key behavior and residual-access boundary.
Commands for promotion, key replacement and restore must come from the owning
component's tested procedure and require the appropriate operational approval;
this docs task does not authorize touching production state.

## Routine care and readiness to operate

**Proposed:** verify backups by restore, monitor WAL/replication and object
completeness, rehearse outages/recovery, rotate trust under a tested overlap plan,
review access and effective configuration drift, and check release/contract pins
against the support statement. Record changes and recovery results with nonsecret
provenance. A backup file and a persistent volume are not a completed restore test.

Use [HA #5](https://github.com/datopsis/datopsis-platform/pull/5),
[multi-site #7](https://github.com/datopsis/datopsis-platform/pull/7),
[security #9](https://github.com/datopsis/datopsis-platform/pull/9) and
[upgrades #10](https://github.com/datopsis/datopsis-platform/pull/10) as related
proposals, not already-approved runbooks. Capacity, response staffing and training
must be qualified before offering a service commitment. A managed control plane
must use scoped management APIs and never become a broad authorization fallback.

## Decisions for the owner

1. Which telemetry and audit destinations should the first profile support?
   Recommendation: **Proposed authenticated OpenTelemetry plus durable audit
   export**, with explicit residency and per-deployment access controls.
2. What telemetry retention, sampling and buffering limits should apply?
   Recommendation: **Proposed TBD from workload/privacy and saturation evidence**,
   keeping mandatory audit independent of trace sampling.
3. What audit retention, export-lag and durable queue capacities should apply?
   Recommendation: **Proposed TBD from customer/recovery requirements**, with
   gaps visible and no silent record deletion to preserve availability.
4. What alert thresholds and escalation/response times should be offered?
   Recommendation: **Proposed TBD from approved service budgets and staffing**;
   prioritize violated security/durability invariants without inventing an SLA.
5. What rehearsal and access-review cadence should operators follow?
   Recommendation: **Proposed TBD by release/incident needs**, plus affected
   checks after material changes and verified full restore before production claims.
6. Should these runbook invariants gate operational readiness?
   Recommendation: **Proposed yes**, requiring tested component procedures,
   named owners and approved irreversible recovery actions before support.
