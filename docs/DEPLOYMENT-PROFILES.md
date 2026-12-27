# Deployment profiles and sizing

**Status: Proposed, 2026-12-26.** Audience: deployment owners, engine inventory
reviewers and release coordinators. **All new numeric sizing and service targets
are Proposed: TBD, waiting for the engine J0 inventory and owner approval.**
This is a profile specification template, not an installer, bill of materials,
benchmark or supported capacity promise.

![Proposed inventory-to-profile workflow](diagrams/deployment-profiles.svg)

## Existing decisions versus proposed profiles

[Architecture](ARCHITECTURE.md) and [platform decisions](DECISIONS.md) define owned
security services and deployment boundaries.
[Engine E6/E7](https://github.com/datopsis/datopsis-engine/blob/main/docs/DECISIONS.md)
fix one tenant per deployment and require J0-derived numeric resource/recovery
limits with owner approval before MVP work. Existing historical production
Rauthy 2+ is a decided minimum, not a new size recommendation in this document.
No other replica or hardware count below is approved.

[HA #5](https://github.com/datopsis/datopsis-platform/pull/5),
[topology #6](https://github.com/datopsis/datopsis-platform/pull/6) and
[multi-site #7](https://github.com/datopsis/datopsis-platform/pull/7) propose
failure and runtime shapes. They do not provide approved sizing or establish
support. Proposed numerical examples in those PRs remain owner questions; this
profile template deliberately does not turn them into deployment defaults.

## Profile intent and support status

| Proposed profile | Intended use and shape | Current support/qualification boundary |
| --- | --- | --- |
| Single-node dev/test | Proposed co-located bounded services, explicit persistent state and isolated development network | NOT HA; evaluation only; cannot substantiate production failure-domain claims |
| Small HA | Proposed independent failure domains, redundant identity/authz/catalog/ingress and safe database/storage quorum | Unqualified production target until exact counts, sizing, failure tests and owner approval |
| Large | Proposed horizontal service/worker capacity under the same tenant, security and durable-state invariants | No capacity/support promise; distributed workers need separate contract and qualification |
| Multi-site / edge | Proposed separate site/residency and replication configuration layered on an approved local profile | Experimental/unqualified; offline grace, fencing and site issuance are separate owner decisions |

A profile fixes image/contract/profile pins, native architecture, host/runtime,
roles/listeners, trust and secret sources, failure domains, database identities,
storage placement and effective limits. It must not merely say “large” or “HA”.
Catalog and authz always retain separate PostgreSQL databases and logins. Worker
count is not a substitute for coordinator, identity, database or STS headroom.

## J0 inputs required before numbers

J0 must inventory real SQL/client consumers and retained operations, concurrency
and arrival bursts, table/file distributions, scan/result volume, skew, join and
aggregation behavior, write/maintenance workload, memory/spill pressure, client
protocols, data locality and security-policy complexity. Include failure headroom,
backup/compaction/WAL traffic, credential refresh and audited decisions under
load, not just a warm happy-path query. An empty inventory is blocked, not a
license to choose convenient defaults.

Measure exact-result/security parity on pinned components and both native
architectures. Record host/runtime, configured budgets, peak/reserved/used
capacity and failure behavior. Historical integration fixtures or one platform's
benchmark cannot automatically size another host or production workload.

## Sizing and limit worksheet

Every cell reading TBD means **Proposed: TBD, waiting for J0 and owner approval**.
There are intentionally no invented CPU, RAM, storage, worker or latency defaults.

| Target | Dev/test | Small HA | Large | Required measurement |
| --- | --- | --- | --- | --- |
| Service replicas and failure-domain counts | Proposed TBD | Proposed TBD, preserving existing Rauthy minimum | Proposed TBD | Safe loss of selected domains without unsafe promotion |
| CPU and memory per role/host | Proposed TBD | Proposed TBD | Proposed TBD | Mixed workload, policy cost, coordinator/worker saturation and failure headroom |
| Worker counts / parallelism | Proposed TBD | Proposed TBD | Proposed TBD | J0 execution scope, skew, locality and distributed qualification |
| Query/tenant admission and queue bounds | Proposed TBD | Proposed TBD | Proposed TBD | Burst load, fair accounting across coordinators and bounded queue wait |
| Per-query/worker memory | Proposed TBD | Proposed TBD | Proposed TBD | Reservation, peak use and deterministic cancellation under pressure |
| Spill bytes/disk and cleanup deadline | Proposed TBD | Proposed TBD | Proposed TBD | Full-disk, disconnect/crash cleanup and sensitive-data isolation |
| Scan/result/egress size limits | Proposed TBD | Proposed TBD | Proposed TBD | Approved workloads and bounded amplification |
| Execution / dependency / recovery deadlines | Proposed TBD | Proposed TBD | Proposed TBD | Revocation, outage recovery, retries and orphan attempt limits |
| PostgreSQL storage, WAL and connection capacity | Proposed TBD | Proposed TBD | Proposed TBD | Durable commit/audit rate, safe failover and restore/archive backlog |
| SeaweedFS volume/filer/master capacity and placement | Proposed TBD | Proposed TBD | Proposed TBD | Verified actual object copies, metadata completeness and repair backlog |
| Network / replication / export capacity | Proposed TBD | Proposed TBD | Proposed TBD | Contention during failure, restore, refresh and residency constraints |
| Audit/telemetry/backup capacity and retention | Proposed TBD | Proposed TBD | Proposed TBD | Durable event rate, sink outage, restore needs and policy-approved retention |
| Decision/cache freshness and latency | Proposed TBD | Proposed TBD | Proposed TBD | Full identity/policy/cache/clock budget preserving approved revocation scope |
| RPO/RTO and supported failure envelope | Proposed TBD | Proposed TBD | Proposed TBD | Physical failure and full authenticated recovery evidence |

For each approved cell, record the unit, measurement method, workload/pins,
recommendation, owner answer/date/link, tested ceiling and refusal behavior.
Use conservative admission and deny excess work rather than weakening policy,
truncating obligations or silently returning incomplete results. Host/runtime
limits must actually enforce the budget; an application configuration alone
cannot isolate a hostile workload.

## Configuration packaging and release gate

**Proposed:** publish a nonsecret immutable profile manifest with the tested
combination and secret references, never live credentials. Validate profile and
contract compatibility before readiness; reject unresolved required settings in
a production profile rather than substituting a hidden “auto” size.

A production profile must prove allowed and denied requests, scoped issuance,
scan enforcement, durable audit, no-lost-commit behavior within its stated failure
envelope, complete restore, rolling compatibility and safe key/trust rotation.
Same-host storage process tests do not establish physical durability. Unsupported
engine topology or STS replication must remain visible blockers.

Use [qualification #14](https://github.com/datopsis/datopsis-platform/pull/14)
and [support matrix #15](https://github.com/datopsis/datopsis-platform/pull/15)
for proposed evidence/support gates. A profile is supported only after exact
immutable evidence and an owner-approved support statement; a filled worksheet
or documentation merge is insufficient. Managed operation preserves the E6
boundary until a separate shared-hosting qualification is approved.

## Decisions for the owner

1. Which profile should be sized and qualified first? Recommendation:
   **Proposed small HA as the production target**, keeping single-node dev/test
   non-HA and large/multi-site unqualified; exact counts await J0 and owner approval.
2. What replica, failure-domain and per-role hardware sizes should apply?
   Recommendation: **Proposed TBD, waiting for J0**, preserving existing decided
   Rauthy HA and measuring failure headroom before proposing exact numbers.
3. What admission, queueing and execution/parallelism limits should apply?
   Recommendation: **Proposed TBD, waiting for J0 and E7 owner approval**.
4. What query/worker memory and spill/cleanup limits should apply?
   Recommendation: **Proposed TBD, waiting for J0 and pressure/crash evidence**.
5. What scan, result and egress size limits should apply? Recommendation:
   **Proposed TBD, waiting for J0**, with explicit refusal and exact-result behavior.
6. What database/storage/network capacities and placement rules should apply?
   Recommendation: **Proposed TBD, waiting for J0**, durable-state, repair and
   restore evidence; no physical failure claim inferred from logical replicas.
7. What audit, telemetry and backup retention/capacity limits should apply?
   Recommendation: **Proposed TBD, waiting for J0 plus operating/retention requirements**.
8. What decision freshness, latency and recovery targets should apply?
   Recommendation: **Proposed TBD, waiting for J0 and complete revocation/failure evidence**,
   without converting historical observations into new SLOs.
9. Should unresolved production sizing block profile publication?
   Recommendation: **Proposed yes**, requiring explicit owner-linked values,
   qualification and a support statement before advertising capacity or production support.
