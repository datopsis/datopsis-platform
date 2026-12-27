# High availability deployment

**Status: Proposed, 2026-12-26.** Deployment design for owner review, not a
supported production configuration or implementation claim. This document is
separate from [the platform architecture](ARCHITECTURE.md). New target numbers
below are **Proposed** and require the decisions at the end.

![Proposed high availability deployment](diagrams/high-availability.svg)

## Why production requires HA

The platform fails closed. If Rauthy, datopsis-authz, the catalog, or PostgreSQL
is unavailable on a query's dependency path, the query is denied. That is a
security-correct outage, but still an outage. Production therefore requires HA
across the whole dependency path, not just extra engine processes.

The existing owner decision of 2026-11-17 already requires **Rauthy 2+ instances**;
this is not a new proposal. See [historical authorization and revocation
decisions](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md).
A healthy process whose dependencies are unavailable must fail readiness without
turning liveness into a restart loop. Recovery must work without restarting clients.

Fail-closed service admission does not erase credentials already issued. A
worker or external client holding an unexpired STS key can still reach S3 within
that key's scope. Deny new queries, rechecks, refresh and issuance during dependency
outages; cancel governed running queries when reauthorization fails. Do not claim
instant storage revocation, or that storage itself contacts authz on every read.

## Components, state and failover

All counts in this table are **Proposed** small-HA targets (owner question 1),
except the already-decided Rauthy minimum. Place replicas in independent failure
domains; containers on the same host do not establish host HA.

| Component | Replicas and state | Failover and intended surviving failure |
| --- | --- | --- |
| Rauthy | Decided: 2+ instances; Proposed: 2 in small HA. Identity DB, session/cache and cluster state must follow the qualified Rauthy topology. | Route to a healthy instance; qualify login, live groups and internal cluster transport after host loss. Extra HTTP replicas do not prove private-cache HA. |
| datopsis-authz | Proposed: 2 stateless request handlers behind a load balancer. Policies, grants, tags and append-only audit live in PostgreSQL. | Retry a safe decision against a healthy handler. Survive a handler or host failure if the database and Rauthy remain available. Token-broker role also needs redundant placement. |
| datopsis-catalog | Proposed: 2 stateless handlers; table pointers, issuance ledger, audit and lineage outbox in PostgreSQL; metadata objects in S3. | Route to a healthy handler. Retry mutations only with reconciliation/idempotency, never blindly. Survive handler loss without losing an acknowledged commit. |
| datopsis-engine | Proposed: 2 coordinator instances with separate session ownership; worker count comes from J0. Query/session/spill state is not durable catalog state. | Admit new sessions on a healthy coordinator; running queries may fail and require a fresh authorized retry. Session migration is not promised. |
| PostgreSQL | Proposed: primary plus 2 standbys, across 3 failure domains, with a quorum-backed promotion authority. Catalog and authz use separate databases and logins; Rauthy and any filer DB have their own isolated roles/stores. | Fence the old primary before promoting an eligible synchronous standby. Survive a database host loss only while required durable copies and promotion quorum remain. Never promote an arbitrary lagging replica automatically. |
| SeaweedFS masters | Proposed: 3 Raft masters across 3 failure domains; persistent topology metadata. | Majority elects a leader after a master loss. Loss of quorum stops operations needing master agreement. |
| SeaweedFS volumes | Proposed: 3 durable copies across 3 failure domains; replication placement must be verified from actual object locations. | Read a surviving copy after host loss; refuse writes when the configured durable placement cannot be met. Repair before claiming restored redundancy. |
| SeaweedFS filers and S3/STS | Proposed: 2 filers and 2 S3/STS gateways, using a qualified shared HA filer backend and consistently provisioned roles/signing configuration. | Survive a frontend host loss only after cross-gateway session validation and backend failover tests. Independent embedded filer stores are not shared HA state. |
| nginx | Proposed: 2 instances with redundant upstream balancing and redundant ingress routing. Configuration and trust bundles are managed state. | Route around a proxy host loss. A single VIP controller, external load balancer, DNS authority or network path must not remain the hidden failure point. |
| Internal CA | Proposed: offline root with 2 online issuance instances using a consistent protected signing service and issuance ledger. | Existing valid certificates keep working while issuance is unavailable; renewals stop. Never clone unprotected CA private keys or permit conflicting issuers. |

These are intended failure envelopes, not qualification evidence. The
[SeaweedFS storage evidence](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STORAGE.md)
proves same-host process-loss behavior, not physical host or zone durability.
[STS evidence](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STS.md)
does not qualify multiple gateways. The
[PQ plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PQ-PLAN.md)
identifies unqualified Rauthy cluster transports. Each is a release blocker for
its corresponding production claim.

## Failure modes

"Kept" below means denial at the service boundary and honest residual-key
accounting, not availability. No failover may restore older grants or extend a
cached allow result's validity.

| Component down | User impact | Recovery | Revocation guarantee kept? |
| --- | --- | --- | --- |
| Rauthy instance / all Rauthy | Healthy replica serves; otherwise live membership checks, refresh and new queries deny. | Restore issuer/group reachability and validate current membership; no static group fallback. | Yes by denial; previously issued keys still expire normally. |
| authz instance / all authz | Healthy replica serves; otherwise decisions, new queries and key issuance deny. | Reconnect to current database and Rauthy; discard stale caches. | Yes by denial; online measured bounds cannot be advertised during outage. |
| catalog instance / all catalog | Healthy replica serves; otherwise table resolution, commits and STS refresh fail. | Restore pointer/ledger store and reconcile ambiguous transactions. | Yes for new issuance; existing keys retain their original residual lifetime. |
| engine coordinator or worker | Affected running queries fail; healthy capacity can accept fresh queries. | Cancel fragments, clean spill, fence old attempts; reauthorize retries. | Yes if orphan work is bounded by expiry and cancellation; physical access with issued keys remains residual. |
| PostgreSQL primary / quorum | Pause dependent decisions, issuance and commits until safe promotion; no safe quorum means deny. | Fence old writer, promote eligible durable copy, reconnect and reconcile. | Only if acknowledged policy, ledger and audit state is not rolled back. Async promotion cannot claim this. |
| SeaweedFS master quorum | Allocation and topology changes stop; do not assume cached reads remain available. | Restore majority and verify object placement. | Scoped keys remain scoped; unavailable storage cannot grant broader access. |
| SeaweedFS volume | Missing replicas may degrade reads or block writes. | Route to verified copy, replace and repair; validate metadata objects too. | Yes; never fall back to broad credentials or expose direct volume HTTP. |
| filer / S3/STS gateways | Namespace operations, data access or credential issuance fail when no healthy path remains. | Restore consistent filer metadata and gateway key configuration. | Only if ledger, policy and expiry survive; no extra lifetime on retry. |
| nginx / ingress route | Clients cannot reach otherwise healthy services. | Switch ingress path and reestablish authenticated connections. | Yes; do not expose plaintext or unauthenticated alternate routes. |
| CA issuance service | Existing mutually authenticated connections may continue; renewal/new certificate issuance fails. | Restore issuer and ledger before certificate expiry; expired peers are refused. | Yes if expiry and peer verification remain enforced. No fail-open trust mode. |
| entire site | Local profile unavailable. | Fence old writers and restore in the recovery site with consistent data, policy and ledger. | Only after reconciliation; no stale-policy recovery access. |

## Durability and recovery tiers

RPO measures acknowledged state lost; RTO measures restored authenticated service
under a declared workload and failure scope, not merely process startup. All
numeric targets below are **Proposed**, not SLAs or current evidence.

| Tier | State | Proposed RPO | Proposed RTO | Owner question |
| --- | --- | --- | --- | --- |
| Security and catalog | Policies, grants, audit, catalog pointers, issuance ledger and required metadata objects | 0 for acknowledged changes under the declared HA failure envelope | 60 s after a supported component/host failure | 3 and 4 |
| Committed table data | Referenced Iceberg metadata and data objects, filer metadata and durable storage copies | 0 for acknowledged catalog commits under the declared HA failure envelope | 5 min after a supported storage-host failure | 5 and 6 |
| Query runtime | Sessions, fragments, caches and spill | No replay guarantee for in-flight queries; no durable business state belongs here | 60 s for fresh query admission after a supported runtime-host failure | 7 |
| Backup disaster recovery | Whole-site restore including policy, catalog, storage and secrets | 15 min | 4 h | 8 and 9 |

The backup DR RPO is a separate proposed loss budget for site destruction, not an
exception hidden inside "no lost commits". If the no-lost-acknowledged-commit
promise must cover whole-site loss, the owner must require synchronous durable
copies outside that site (question 10); asynchronous backups cannot provide it.

### No lost acknowledged catalog commits

The [catalog plan in PR #2](https://github.com/datopsis/datopsis-catalog/pull/2)
makes PostgreSQL the commit point: write immutable metadata objects first, then
atomically update the validated pointer. Local synchronous commit alone does
not prove replication durability across primary loss.

**Proposed:** acknowledge only after the metadata/data objects are durable in
the selected storage failure domains and the PostgreSQL transaction is flushed
to an eligible synchronous failover copy. Promotion must enforce that durability
position and fence the old writer. When required copies disappear, stop
acknowledging writes rather than silently switching to asynchronous durability.
Reconcile an unknown commit outcome by stable request identity; do not duplicate
it. Preserve referenced objects during recovery and garbage collection.

**Proposed:** apply the same durable-before-allow rule to authz audit and policy
transactions (question 2). Independent stores require correlated records and
reconciliation; do not pretend a cross-service transaction exists. Audit export
to a SIEM is not the durable commit acknowledgement.

### Revocation and caches

Authz is stateless per request and scales horizontally; state lives in PostgreSQL.
Historical observations supplied for this design are grant revocation about
0.05 s, group revocation about 0.4 s, group cache about 250 ms and STS lifetime
about 15 min. These are existing evidence/context, **not newly approved HA targets**.
They hold only while the authorization dependencies are reachable. During an
authz outage deny; do not use a cached allow to create an offline mode.

The [Decision API draft, PR #3](https://github.com/datopsis/datopsis-platform/pull/3)
proposes cache TTL caps. Its proposed 250 ms data/key cache does not itself prove
a 0.05 s grant bound: cache time, replication freshness, membership lookup and
request time must be budgeted together. **Proposed:** preserve current qualified
bounds, with invalidation or shorter TTLs where required; approve numerical caps
only after end-to-end measurement (question 11). Do not reset TTL on retry or
replica failover. Old STS sessions remain a separate residual-access budget.

## Backup, restore and disaster recovery

**Proposed:** continuous PostgreSQL WAL archiving with consistent base backups,
encrypted off-site copies and audited recovery access. Capture the catalog,
authz, identity and filer stores, storage topology, immutable objects, issuance
ledger, configuration and image/contract pins. Keep runtime secrets and CA
recovery material in a separately controlled secret backup.

Restore into an isolated environment. Fence old issuers/writers; restore policy,
ledger and storage to compatible recovery points; verify every referenced object
exists before serving a catalog pointer. Reconcile key expiry and restrict-first
drains; unknown clock health or lost ledger means no issuance. Verify denied
users stay denied, acknowledged commits remain readable, audit chains remain
verifiable, and token issuance works before switching traffic.

The [qualified SeaweedFS backup](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/BACKUP-RESTORE.md)
is a coordinated cold backup of master, volume and embedded filer state. It
interrupts S3. It does not prove live backup, PITR, external-filer backup or DR.
**Proposed:** qualify an online backup path before promising production backup
without downtime. Proposed retention: 30 days; Proposed restore rehearsal:
monthly (questions 12 and 13). Replication is not protection against deletion,
operator error or a copied corrupt state.

## Rolling upgrades and rotation

**Proposed:** drain each replica before replacement, keep compatible contract
versions during overlap, and gate readiness on current schema and dependencies.
Use expand/contract database migrations with a distinct migration identity;
postpone destructive schema removal until rollback is no longer required.
Maintain quorum and required storage copies throughout database/master upgrades.
Pause if safe redundancy is unavailable; "rolling" does not justify weaker durability.

**Proposed:** publish old and new CA trust before switching leaf certificates,
verify both directions of mTLS, reload or drain processes safely, then retire old
trust after all peers have moved. Rotate OIDC signing keys with bounded verified
JWKS overlap and maintain revocation checks. Select overlap and renewal deadlines
from the longest accepted credential/connection lifetime (question 14), not an
invented universal duration. Preserve the named crypto profiles and hop-specific
qualification in the PQ plan; a proxy does not secure private cluster links.

**Important constraint:** SeaweedFS currently accepts a single STS signing key;
[rotation has no overlap window](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STS.md#rotating-the-sts-signing-key)
and invalidates existing sessions. Routine STS signing-key rotation without
interruption is therefore unqualified. **Proposed:** keep emergency invalidation
disruptive and explicit; block a blanket zero-downtime key-rotation claim until
a compatible rotation/refresh path is proven (question 15). Never extend old key
validity just to hide an outage.

## Deployment profiles and support boundary

| Profile | Proposed shape | Support status |
| --- | --- | --- |
| Single-node | Proposed: 1 host, singleton services and storage; bounded engine | Dev/test only, NOT HA and not production supported by this proposal. Existing component test evidence applies only to its exact fixture. |
| Small HA | Proposed: 3 failure domains; counts in the component table | Proposed first production profile; unsupported until owner approval and physical failure, restore, STS and rolling-upgrade qualification. |
| Large | Proposed: same quorum/durability rules, horizontally scaled handlers and workers; sizes from measured workload inventory | Design direction only; not a supported profile or capacity promise. Require workload-specific owner-approved sizing. |

All profiles retain separate PostgreSQL databases/logins and the existing tenant
boundary. Replica counts are not sizing evidence. Prove load headroom while a
failure domain is absent before accepting the small-HA profile.

## Decisions for the owner

1. Which profile and replica matrix should be qualified first? Recommendation:
   **Proposed** small HA across 3 independent failure domains, with 2 Rauthy,
   authz, catalog, engine coordinators, filers, S3/STS gateways, nginx and online
   CA issuers; PostgreSQL primary plus 2 standbys; 3 masters and 3 durable object
   copies; worker sizes from J0. Keep the decided Rauthy 2+ minimum, single-node
   at Proposed 1 host for dev/test only, and large unsupported pending sizing.
2. Must audit survive supported failover without losing any acknowledged entry?
   Recommendation: **Proposed** synchronous audit durability before allow, deny
   when durability is unavailable, and qualify the draft audit contract.
3. What security/catalog RPO should the HA profile promise? Recommendation:
   **Proposed RPO 0** for acknowledged policy, audit, pointer, ledger and required
   metadata changes within the declared failure envelope.
4. What security/catalog recovery target should be accepted? Recommendation:
   **Proposed RTO 60 s** after a qualified component/host failure, measured at the
   authenticated API boundary.
5. What committed-table-data RPO should be accepted? Recommendation:
   **Proposed RPO 0** within the declared HA failure envelope, including referenced
   objects and filer metadata.
6. What storage recovery target should be accepted? Recommendation:
   **Proposed RTO 5 min** after a qualified storage-host failure.
7. What runtime recovery promise should be offered? Recommendation:
   **Proposed RTO 60 s** for fresh query admission; fail in-flight queries safely
   without promising transparent session/query replay.
8. What backup DR loss budget should apply to whole-site destruction?
   Recommendation: **Proposed RPO 15 min**, explicitly separate from local HA.
9. What backup DR restoration budget should apply? Recommendation:
   **Proposed RTO 4 h**, verified by a full isolated restore exercise.
10. Must the no-lost-commit guarantee cover whole-site loss? Recommendation:
    **Proposed** require synchronous cross-site database and object durability
    before claiming that scope; otherwise state the narrower guarantee and DR loss budget.
11. What decision/group cache and revocation targets apply across failover?
    Recommendation: **Proposed** retain existing qualified bounds, measure their
    complete cache/freshness budget, and reject draft TTLs that cannot preserve them.
12. How long should recovery backups be retained? Recommendation:
    **Proposed 30 days**, with separately approved legal/audit retention.
13. How often must a full restore be rehearsed? Recommendation:
    **Proposed monthly**, and after material storage/schema changes.
14. What certificate/JWKS overlap and renewal deadlines should be used?
    Recommendation: **Proposed** derive explicit deadlines from qualified peer
    lifetimes before production; do not assign numbers without that inventory.
15. Is disruptive STS signing-key rotation acceptable until overlap is supported?
    Recommendation: **Proposed** reserve it for explicit emergency invalidation;
    qualify a routine refresh/rotation path before promising rotation without downtime.
