# Multi-site deployment

**Status: Proposed, 2026-12-26.** Deployment configurations for owner review,
separate from [platform architecture](ARCHITECTURE.md). No multi-site production
profile, offline permission or new numerical target is approved here. New
latency, freshness, recovery and sizing targets are **Proposed** owner decisions.

![Proposed multi-site ownership and edge enforcement](diagrams/multi-site.svg)

## Scope and existing constraints

[ARCH 1 and historical platform decisions](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md)
require self-hosted first with managed operation possible later.
[Engine E6](https://github.com/datopsis/datopsis-engine/blob/main/docs/DECISIONS.md)
still means one tenant per deployment. Sites may belong to the same deployment;
multiple sites are not permission to share processes, stores or secrets between
tenants. This is a proposed future deployment shape, not a claim that today's
components implement policy replication or cross-site query scheduling.

The [catalog plan, PR #2](https://github.com/datopsis/datopsis-catalog/pull/2)
and [Decision API/audit draft, PR #3](https://github.com/datopsis/datopsis-platform/pull/3)
are drafts. Per-site policy replicas, revision watermarks, writer fencing,
replication manifests and forwarding need written platform contracts and affected
coordinator review before implementation. Draft `policy_revision` is necessary
but alone does not establish freshness, identity validity or safe writer ownership.

## Topologies

| Topology | Proposed ownership and traffic | Partition behavior | Support boundary |
| --- | --- | --- | --- |
| Active/passive DR | Home site owns writes and issuance; recovery site holds verified backups/replicas and stays fenced until promotion. | Home continues only with its required quorum; passive does not self-promote on timeout. | Proposed first multi-site profile; not qualified or supported yet. |
| Active/active reads | Sites admit local reads from a complete authorized snapshot; all writes go to the home owner. | Default fail closed for authorization freshness; cached table snapshots never imply cached permission. | Proposed later profile, gated on measured replication/authorization freshness. |
| Edge compute near local data | Site-local coordinator/workers, read-only authz replica, token broker and catalog STS path, restricted to resident data. | Deny by default; optional bounded local authorization is a separate owner decision. | Proposed experimental profile; no offline access guarantee. |

Active/active reads does not mean multi-writer catalog or multi-writer policies.
No topology is a shortcut around the single authoritative commit point.

## Catalog ownership and consistency

**Proposed:** choose one home site per warehouse initially (owner question 1).
Other sites either serve a pinned complete read snapshot or forward writes to
that home's catalog. Per-table homes are a later granularity option; they add
routing, atomicity and residency complexity and are not silently mixed into the
initial profile. A caller must know whether it requested a current read or an
explicitly stale snapshot; never label a stale read current.

The home catalog validates Iceberg requirements and atomically advances the
PostgreSQL metadata pointer after required object durability. Remote read replicas
publish a readable snapshot only after metadata, manifests, referenced data and
deletes are available and verified locally. Replaying a catalog pointer before
its objects arrive produces broken reads and is forbidden. Never merge diverging
metadata pointers or use last-writer-wins to resolve concurrent Iceberg commits.

**Proposed:** forward a mutation with its original authenticated context over a
reviewed trusted path; the home catalog authorizes it, enforces idempotency and
returns the authoritative outcome. A timeout is an unknown outcome to reconcile,
not permission to commit locally. Do not forward bearer tokens through workers.
During home loss, refuse writes until a promotion authority fences the old home,
verifies database/storage durability positions and transfers the writer epoch.
If fencing cannot be proven during a partition, there is no promotion.

An acknowledged commit survives only the failures covered by its durability
policy. Synchronous remote database flush plus durable referenced objects can
support a no-lost-acknowledged-commit site-loss promise; asynchronous copying
cannot. **Proposed:** accept asynchronous DR only with an explicit loss budget
and a recovery report; do not advertise it as catalog zero-loss (questions 3-6).

## Storage replication, locality and residency

SeaweedFS placement and cross-site replication must cover volume bytes, master
topology, filer namespace state and S3/STS configuration. Copying object bytes
alone does not create a consistent Iceberg read site. Map each catalog snapshot
to a replication-completeness watermark and retain referenced versions until all
required readers and recovery points are safe to retire them.

**Proposed:** use asynchronous cross-site data replication for DR and local read
caches first, with one authoritative writer and an explicit lag budget; synchronous
site-loss durability is a separate owner choice. No SeaweedFS replication flag is
selected by this document. Validate the exact pinned version's placement,
write acknowledgement, delete propagation and backlog recovery before choosing
configuration. The [SeaweedFS evidence](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STORAGE.md)
proves same-host logical-rack replication, not WAN or physical site survival.
[Cold backup evidence](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/BACKUP-RESTORE.md)
is not cross-site replication evidence either.

**Proposed:** policy labels select allowed storage, compute, backup and audit-export
sites, including metadata and spill. Scheduling and replication enforce residency
before optimization. Prefer local authorized objects; if data is missing, either
fetch from a permitted site or deny. Never silently read a remote forbidden copy
to meet a latency target. Disallow local writes in disconnected read-only sites;
residency changes require a migration/drain plan, not merely a changed label.

## Identity and authorization at the edge

### Normal connected operation

The coordinator validates tokens locally against pinned issuer/audience rules,
expiry and trusted verification keys. Offline signature validation establishes
who issued a token, not current group membership or grant validity. Live identity
checks still govern under the current fail-closed decision; cached keys cannot
turn an IdP outage into an approved offline identity mode.

**Proposed:** each site has a read-only authz replica fed by the authoritative
policy stream. It exposes the applied `policy_revision`, an authenticated source
freshness watermark, clock health and replication status. A revision counter
without proof of recent contact is not a staleness clock. Policies, grants,
classification state, revocations and necessary identity/group evidence must
arrive in a coherent ordered snapshot; gaps, rollback or unknown versions deny.
Policy mutation remains at the authoritative home, never a conflict-resolved merge.

**Proposed:** include policy, group/entity and classification freshness in every
local admission/refresh decision. The decision's expiry is bounded by the earliest
of local cache TTL, remaining permitted source-staleness window, token expiry and
clock evidence validity. A disconnected replica must not reset freshness by
issuing another decision from the same stale state. Changing home ownership or
restoring backups must not reset that timer either.

The draft Decision API supplies `policy_revision` and a decision TTL, but does not
complete this replica/identity freshness protocol. Until that contract is approved,
local offline decisions remain disabled. A proposed 250 ms cache in PR #3 is not
proof that the historical about-0.05 s grant observation holds across a WAN.

### Partition behavior and the owner tradeoff

The current rule is fail closed when authz/live identity is unreachable. **Proposed
default: no offline grace (0 s)** (owner question 7). A site can continue connected
reads only while it proves current authorization dependencies are usable; storage
locality or a locally verifiable JWT does not waive those checks.

Alternative, **Proposed and not authorized**: a site-local read-only authz replica
may decide locally during a partition only within an owner-approved combined
policy/identity staleness bound, then denies. This deliberately trades revocation
speed for availability. The owner must approve an exact positive bound and its
failure scope before enablement; this document supplies none. Group removal,
account disablement, signing-key distrust and policy restrictions all count.

Any permitted local decision must remain auditable. **Proposed:** use a site-local
durable append-only audit store and replay/export with producer identity and gap
detection; if durable audit cannot be written, deny. No indefinite in-memory audit
buffer is an offline availability feature. Disallow offline policy/admin mutation
and writes in the initial read-only edge proposal (question 8).

### Token broker and STS issuance

An edge site needs a local token broker and a site-local catalog credential
issuance role, plus a local qualified S3/STS endpoint; otherwise it is not an
independent edge path. Existing supplied context is keys valid for about
15 min: with a remote-only issuer, refresh stops during a partition and those
keys expire. Treat that duration as a credential fact, not a promise that offline
access is permitted until then. The
[Phase D plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
accounts separately for issuance delay, key lifetime and clock skew.

Local services are necessary but not sufficient. A token broker cannot create
fresh trusted identity evidence when its authority is unreachable unless a
separate delegation contract permits it. A local catalog must hold authoritative
or safely replicated table/classification/issuance state and qualified issuing
authority. **Proposed:** deny broker renewal or STS issuance when any required
identity, policy, audit, clock or ledger evidence exceeds its allowed bound.
Never mint keys whose residual exposure would exceed an approved offline budget.

Site issuers need isolated scoped vendor authority, shared-expiry drain semantics,
policy revision checks before key return and an issuance ledger that accounts for
all outstanding credentials across sites. If the home cannot obtain fresh drain
input from a partitioned issuer, keep restrictions pending/draining using a
conservative maximum outstanding expiry; never mark protected data effective
while a remote key might still expose it. Separate site signing domains, session
validation and cross-gateway compatibility require qualification, not secret copying.

## Latency, freshness and revocation budgets

All new numerical budgets are **Proposed** and remain unapproved.

| Budget | Proposed recommendation | Owner question |
| --- | --- | --- |
| Offline authorization grace | Proposed 0 s by default; no positive bound without owner approval | 7 |
| Policy/group replication freshness while connected | Proposed TBD from measurements and the approved revocation objective | 9 |
| Snapshot/data read lag | Proposed explicitly pinned snapshots; maximum lag TBD by workload | 10 |
| Local decision, catalogue lookup and first-result latency | Proposed TBD from local J0 workload and dependency measurements | 11 |
| WAN write-forwarding latency and timeout | Proposed TBD from measured round trips and synchronous durability policy | 12 |
| DR loss/recovery | Proposed RPO 15 min and RTO 4 h for asynchronous site-loss recovery | 3 and 4 |
| Synchronous site-loss loss/recovery | Proposed RPO 0 for acknowledged commits; RTO TBD from fencing/promotion exercises | 5 and 6 |
| Site counts, replicas and storage/network sizes | Proposed TBD from failure-domain, workload and replication-backlog inventory | 13 |

For an online revocation bound, account conservatively for policy/identity
replication age + local cache lifetime + in-flight check/cancellation delay +
clock uncertainty. Define separate measured bounds for grant, group, new STS
issuance and already-issued storage access. Historical grant about 0.05 s and
group about 0.4 s are local observations supplied to this design, not WAN SLOs.
A staleness allowance can exceed those observations and therefore needs explicit
owner acceptance rather than a claim that the old guarantee is unchanged.

An existing STS key may remain useful until expiry even after all services deny.
Use the issuance ledger and restrict-first drain to bound that residual; neither
an authz revision nor query cancellation revokes an S3 key instantly. During a
partition, report authorization age, replication lag, outstanding-key expiry and
denial reason separately. Do not hide a stale policy behind a green process check.

## Recovery, qualification and managed operation

On reconnection, freeze new work until identity keys, policy/group revisions,
clock health, catalog ownership and local ledger/audit are reconciled. Discard
expired decisions and fragments, reauthorize credentials, and verify replicated
snapshots before reopening traffic. Rejoin a former home read-only until fenced
ownership is settled. Do not reintroduce rolled-back grants from an old database.

**Proposed:** qualify active/passive DR first, then active/active reads and edge.
Test partitions in both directions, asymmetric reachability, delayed policy/group
updates, clock uncertainty, missing data files, key expiry/refresh, writer fencing,
backlog replay, residency denial and audit-store failure. Use the pinned
lakehouse-integration contract combination on both supported architectures.
A restored process is not recovery evidence until allowed reads and revoked-user
denials pass and commit/object/ledger consistency is verified.

Managed readiness means stable deployment/site IDs, per-deployment credentials,
audited management APIs and per-site observability. A future control plane may
orchestrate isolated tenant deployments; it is not in the query authorization
path and must not inject broad fallback credentials. Keep E6 intact. Follow
named crypto profiles and the [PQ plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PQ-PLAN.md)
for every WAN hop and trust transition, including replication and backup links.

## Decisions for the owner

1. What granularity should own catalog commits? Recommendation:
   **Proposed one home site per warehouse** initially; remote reads or forwarded
   writes, fenced promotion, no automatic conflict merge; defer per-table homes.
2. Which topology should be qualified first? Recommendation:
   **Proposed active/passive DR**, followed by active/active reads and experimental
   edge only after their freshness and issuance contracts are approved.
3. What loss budget should asynchronous site-loss DR allow? Recommendation:
   **Proposed RPO 15 min**, explicitly excluding a site-wide zero-loss claim.
4. What asynchronous DR recovery deadline should apply? Recommendation:
   **Proposed RTO 4 h**, proven by complete authenticated restoration.
5. Must acknowledged commits survive complete home-site loss without loss?
   Recommendation: **Proposed RPO 0 only with synchronous remote database and
   object durability**, otherwise use the explicit asynchronous DR loss budget.
6. What synchronous site-loss recovery deadline should apply? Recommendation:
   **Proposed TBD from fenced promotion exercises**, without unsafe promotion to
   satisfy a deadline.
7. Is offline authorization grace permitted during a partition? Recommendation:
   **Proposed 0 s, fail closed**; enable any positive policy/identity staleness bound
   only after a separate explicit owner decision accepting slower revocation.
8. What actions may an approved offline edge perform? Recommendation:
   **Proposed read-only**, with durable local audit, fresh-enough identity/policy,
   locally authorized broker/STS services and a globally conservative key-drain ledger;
   no policy/admin changes or catalog writes.
9. What connected replication/cache freshness budget preserves revocation?
   Recommendation: **Proposed TBD from measured WAN policy/group age, TTL,
   cancellation and clock uncertainty**, with explicit per-action revocation bounds.
10. How stale may a local read snapshot be? Recommendation:
    **Proposed explicit snapshot pinning with maximum lag TBD by workload**, rejecting
    incomplete replicas and never calling a stale snapshot current.
11. What local decision, catalog and first-result latency budgets should apply?
    Recommendation: **Proposed TBD from J0 and site measurements**, without weakening checks.
12. What write-forwarding latency and timeout budgets should apply?
    Recommendation: **Proposed TBD from WAN measurements and durability choice**,
    reconciling unknown commit outcomes rather than committing at the edge.
13. What site counts, replicas and storage/network sizes should be supported?
    Recommendation: **Proposed TBD from workload and failure-domain inventory**;
    no multi-site capacity claim before measured backlog recovery and failure tests.
14. Which sites may hold data, metadata, backups, spill and audit exports?
    Recommendation: **Proposed explicit per-dataset residency allowlists**, enforced
    for replication, placement and fallback reads before optimizing locality.
15. Should site policy/identity freshness, ownership and issuance contracts be drafted next?
    Recommendation: **Proposed platform-first review** with authz, catalog, engine,
    storage and datopsis coordinators and owner approval before dependent implementation.
