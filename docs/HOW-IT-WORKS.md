# How a governed query works

**Status: Proposed explanation of the target platform, 2026-12-26.** Audience:
users, new contributors and reviewers tracing enforcement across components.
The [architecture](ARCHITECTURE.md) and [decision ledger](DECISIONS.md) define
existing decisions. Catalog and engine target flows are not claims of shipped
implementation. New timing, cache and size targets remain **Proposed: TBD**.

![Proposed query sequence](diagrams/how-it-works.svg)

## Login establishes identity, not data access

A person authenticates to Rauthy using OIDC. A workload or agent uses the
approved broker path for a short-lived identity. The client sends its token to
the engine coordinator through the authenticated query interface. The receiving
service validates issuer, audience, signature and expiry; a token for another
service or a user-supplied identity header does not become trusted identity.

Group membership and current grants are checked through authz's qualified live
identity path. A token that still verifies after group removal is not permission
to retain old access. Each service validates its own inputs; an upstream login
success does not remove catalog authorization. Outages fail closed rather than
substituting static identities or old group claims.

## Resolve tables and obtain a decision

The coordinator resolves the query's tables through datopsis-catalog using
stable resource IDs and the requested snapshot. Listings hide resources the
caller may not see. Catalog checks independently call datopsis-authz; unknown
routes, unsupported operations or untrusted enforcing-client identity deny.
The catalog owns metadata and key issuance, not policy authoring.

The coordinator requests typed decisions for the operations and resources in
its plan. Authz evaluates Cedar policies, grants, groups/roles and classification
in PostgreSQL-backed state. The
[Decision API draft #3](https://github.com/datopsis/datopsis-platform/pull/3)
returns a decision, revision, correlation identity, validity and must-understand
typed obligations. Existing P7 accepts the shape; unresolved TTL and audit
questions in that draft remain unresolved here.

A denial stops work. A missing decision, expired validity, unknown obligation or
field/schema mismatch also stops work. Success means the engine must enforce
the returned conditions, not merely observe an `allow` bit. Cache validity binds
the principal, resource, action and policy context; a response for another query
or caller is not interchangeable.

## Issue a scoped storage key

The [catalog plan #2](https://github.com/datopsis/datopsis-catalog/pull/2)
proposes an issuance intent before STS, policy/classification rechecks before
key return, and a durable ledger/audit record. The returned key is scoped to
that principal, table and permitted operation. Failure at any authorization,
clock, audit or durable-ledger step prevents return of usable credentials.
An ambiguous issuance still counts conservatively in the drain ledger.

Storage checks the session's effective role ceiling and narrowing session policy.
The engine does not receive the vendor credential or STS signing key. A denied
caller receives neither broad keys nor a fallback static credential. Protected
tables cannot vend direct keys to clients that cannot enforce their obligations;
restrict-first activation accounts for earlier keys before declaring protection
effective. The
[Phase D plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
defines the existing credential residual and test boundaries.

## Scan with obligations, then return results

The coordinator binds the plan to the current policy, table IDs, Iceberg field
IDs, authorized snapshot and scoped credentials. In a proposed distributed
runtime, only the coordinator holds user tokens and calls authz; workers receive
only assigned scoped keys and obligations over authenticated service links.
[Engine topology #6](https://github.com/datopsis/datopsis-platform/pull/6)
is a separate proposal; the existing engine baseline is bounded single-node.

Row filters, masks and column denial apply at the scan before user expressions,
joins, aggregates, functions or observable metadata/statistics can reveal
unfiltered data. An optimizer cannot push a user predicate beneath a mask to
recover a value through row counts. Snapshot/time-travel reads use current policy;
missing obligation columns deny rather than dropping the condition. Unqualified
write-side obligations must not be treated as implemented read filters.

The engine returns only the governed result, releases resources on completion
or cancellation, and records query lifecycle correlated to the decision and
catalog issuance. Software obligations assume trusted enforcing code: a malicious
worker holding a table-scoped key can still reach bytes in that scope. The
sequence does not promise row isolation from a compromised executor.

## Audit is part of the path

Authz records decisions and policy changes; catalog records metadata changes and
issuance; engine records query lifecycle and enforcement outcome. The
[audit draft in PR #3](https://github.com/datopsis/datopsis-platform/pull/3)
proposes producer identity, append-only ordering and correlation across services.
Do not record tokens, key material, row values or unapproved query text.

**Proposed:** an action requiring durable audit denies if its audit cannot be
recorded. This production durability question is still for the owner. Exporting
later to a SIEM does not turn an in-memory event into a durable pre-action record.
A missing completion record after a crash needs reconciliation; correlation is
not an atomic transaction shared by all services.

## Refresh, revocation and denial

![Proposed refresh denial sequence](diagrams/how-it-works-denial.svg)

A long query or expiring key must reauthorize through the coordinator/catalog;
a worker does not independently renew user permissions. Group removal, changed
classification or an unavailable dependency may deny refresh even while the old
user token is syntactically valid. Cancel work requiring renewed authorization
and discard stale plans/decisions; recover without restart after valid dependencies
return. A retry is a new authorized attempt, not permission to replay an old allow.

Issued STS keys are a separate residual-access window. Service denial and query
cancellation do not instantly invalidate a copied key; existing keys expire under
their original limits. Restrict-first drain conservatively waits for outstanding
scope expiry. Unknown clock/ledger evidence must not shorten that wait. Offline
JWT validation or a local object copy is not permission for partition access;
[multi-site #7](https://github.com/datopsis/datopsis-platform/pull/7) keeps that
tradeoff an explicit owner question.

## Decisions for the owner

1. Should this target query/denial flow be the explanatory baseline?
   Recommendation: **Proposed** adopt it only at the stated design scope and keep
   implementation/evidence links current as each component is qualified.
2. Must missing durable audit block every security-relevant action?
   Recommendation: **Proposed deny in production**, with reviewed recovery and
   reconciliation behavior; do not imply the draft audit question is already decided.
3. What user-facing query, refresh and cancellation deadlines should apply?
   Recommendation: **Proposed TBD from J0 and revocation/credential evidence**,
   not invented by an explanatory walkthrough.
