# Platform threat model

**Status: Proposed, 2026-12-26.** Audience: security reviewers and component
coordinators. This is a review model for the target platform, not a claim that
all controls or mitigations have passed qualification. New security timing,
retention and capacity targets are **Proposed: TBD** owner decisions.

![Proposed assets and trust boundaries](diagrams/threat-model.svg)

## Assets, actors and assumptions

Protect table data and governed results; stable resource identity; policies,
grants, tags and membership; catalog pointers and metadata; scoped credentials
and signing material; audit/issuance history; availability; and evidence used to
make release claims. Integrity and confidentiality include metadata, statistics,
spill, logs and backups, not just query result rows.

Consider unauthenticated callers, authenticated users exceeding their grants,
malicious workloads, clients on the wrong network, compromised workers/services,
malicious or mistaken operators, supply-chain substitution and partitioned or
stale replicas. A valid user token does not imply policy permission. Workloads
must not inherit administrator identity merely because automation runs them.

Existing [architecture](ARCHITECTURE.md) puts authz, catalog and engine on the
owned Rust security path. The host/runtime, trusted policy administrator,
protected signing authority and deployed enforcing code remain trust assumptions.
Host/root or signing-key compromise can defeat those boundaries; this document
does not promise confidentiality against every operator or malicious executor.
E6 remains one tenant per deployment, not proof of shared-process tenant isolation.

## Trust boundaries

| Boundary | Protected asset | Required enforcement / remaining assumption |
| --- | --- | --- |
| Client to ingress/service | Caller identity and exposed API | Validate issuer/audience/expiry and exact routes; never trust identity headers |
| Service to authz | Current permission and obligations | Authenticated typed contract, current entity evidence, deny unknown semantics |
| Catalog to durable state | Commit pointer, policy-linked issuance and audit | Validated atomic mutation, durable objects before pointer, intent/ledger and recheck |
| Coordinator to worker | Query/tenant scope and enforcement plan | Service mTLS, bounded dispatch, no user token or broad storage credential |
| Worker/client to storage | Object scope and residual access | Per-table/operation expiring keys; private raw-storage paths remain unreachable |
| Runtime to host/secret store | Keys, spill and memory | Least privilege, isolation and managed secrets; trusted host remains a dependency |
| Replica/site boundary | Fresh policy, ledger and writer authority | Ordered evidence, bounded age, fencing and fail-closed promotion/issuance |
| Producer to audit/export | Accountability and tamper evidence | Durable append-only origin, verified ordering/correlation, redaction and protected retention |
| Source/build to release | Executed code and provenance | Immutable reviewed inputs, signatures/provenance, inventories and exact release evidence |

## Attacker cases and verification mapping

The suite references below are verification sources, not new tests implemented
here and not evidence that future catalog/engine components already pass them.

| Case | Expected denial/control | Existing suite or evidence source |
| --- | --- | --- |
| Forged, expired, wrong-audience token or changed identity header | No metadata, decision or key based on spoofed identity | C7 and T13 adversarial cases in [authz plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/AUTHZ-PLATFORM-PLAN.md) |
| Group removed while token still valid | Fresh membership path revokes; no stale JWT-group fallback | C3/C4 in [authz evaluation](https://github.com/datopsis/lakehouse-integration/blob/main/docs/AUTHZ-EVALUATION.md) and [revocation decision](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md) |
| Namespace/table enumeration or renamed resource confusion | Hide unauthorized listings; stable IDs prevent old-name binding reuse | C1/C2 and existing authz adversarial review findings in historical decisions |
| Cross-client credential reuse or direct backend route | Deny identity/scope mismatch; client networks cannot reach backend APIs | C5/C7 and [T13](https://github.com/datopsis/lakehouse-integration/blob/main/docs/T13.md) |
| Create/register escape or table-location substitution | Enforce location ownership and every issuance route | D1 findings and D2 cases in [Phase D](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md) |
| Stolen scoped key, changed session policy or expired key | Scope cannot broaden; expiry denies; known residual remains until expiry | D04-D06 / D2 and [STS negative cases](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STS.md) |
| Filter/mask bypass via predicate pushdown, joins, time travel or metadata | Apply obligations at scan; no ungoverned statistics; missing field semantics deny | [Decision API draft #3](https://github.com/datopsis/datopsis-platform/pull/3) and [engine plan](https://github.com/datopsis/datopsis-engine/blob/main/docs/PLAN.md); future engine proof required |
| Worker steals token or dispatch is replayed | Never send user tokens; bind/fence attempts and expire work | [Topology proposal #6](https://github.com/datopsis/datopsis-platform/pull/6); dispatch contract and tests still required |
| Authz/identity/audit outage or stale policy replica | Deny rather than use stale allow; local offline grace needs owner decision | C7, Phase D outage cases and [multi-site proposal #7](https://github.com/datopsis/datopsis-platform/pull/7) |
| DB failover resurrects grant or loses issued-key ledger | Promote only eligible durable copy; reconcile monotonic state and outstanding expiry | Catalog plan plus [HA proposal #5](https://github.com/datopsis/datopsis-platform/pull/5); physical-failure proof still required |
| Raw filer/volume HTTP bypasses S3 | Network isolation must prevent access even with known object identity | [SeaweedFS threat model](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/THREAT-MODEL.md) and qualified negative reachability scope |
| Logs, metrics, backups or support bundle reveal secrets/data | Redaction, least-privilege stores and controlled export | T13/Phase D secret checks and component evidence; full-platform export review still required |
| Resource exhaustion blocks decisions or cleanup | Bound admission, expression complexity, memory/spill and retry work | Authz adversarial findings and engine E7/J0; new limits remain owner-gated |

## Residual risks and limits

A table-scoped S3 key exposes all bytes reachable in that scope to its holder.
Row filters and masks require trusted enforcing code; they do not protect against
a fully compromised worker that ignores them. Stop claiming a query-level row
confidentiality boundary where only table-prefix storage scope exists. A separate
protected scan boundary or data layout would require a new design.

Service denial does not revoke a copied STS session instantly. Restrict-first
drain, issuance history and measured clock health bound residual exposure. An
unreachable site with outstanding keys prevents optimistic early protection.
Likewise, an append-only/hash-linked log is not proof against an administrator
able to rewrite the whole store and every anchor; protected independent evidence
and recovery controls remain necessary.

Availability attacks may correctly cause denial. HA cannot recover security by
turning off audit, accepting stale policy or broadening credentials. Same-host
process tests do not prove host/site survival. Encryption in transit alone does
not establish at-rest/backup confidentiality, memory isolation or compliance.

## Maintenance and release use

**Proposed:** each material contract, topology, trust, storage or policy change
updates the relevant case and its owning test/evidence link. Classify findings
with affected pins, scope, exploit preconditions, current mitigation and owner;
keep sensitive reproduction details in the approved private process. This is
not authorization to post upstream or disclose vulnerabilities publicly.

Record untested mitigations explicitly and require the applicable negative test
to remain intact. No weakening an adversarial assertion to obtain green CI.
A release reviewer must reconcile unresolved high-impact cases with exact
qualification evidence and owner-approved scope before making support claims.

## Decisions for the owner

1. What compromise boundary should the first release promise?
   Recommendation: **Proposed trusted host and enforcing service code**, with
   explicit table-key residual exposure; no malicious-worker row-isolation claim.
2. Which threat cases must block production qualification? Recommendation:
   **Proposed every applicable identity, scope, obligations, audit and stale-state
   denial invariant**, with future topology cases unqualified until tested.
3. What threat-review cadence and incident evidence retention should apply?
   Recommendation: **Proposed TBD by release/incident policy**, plus review on
   every material boundary change; do not invent a service commitment here.
4. Is additional separation needed against privileged operator compromise?
   Recommendation: **Proposed protected independent audit/recovery evidence and
   scoped administration**, with a separate reviewed design for stronger guarantees.
