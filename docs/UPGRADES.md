# Upgrades and rollback

**Status: Proposed, 2026-12-26.** Audience: release operators and component
coordinators. This describes a safe upgrade process, not a tested installer or
release promise. All new overlap, drain, retry and recovery durations are
**Proposed: TBD, owner approval required**.

![Proposed compatibility-gated upgrade workflow](diagrams/upgrades.svg)

## Compatibility is a property of the tested combination

Start from [platform architecture](ARCHITECTURE.md),
[owner decisions](DECISIONS.md) and each component's immutable release evidence.
A newer component is not automatically compatible with an older deployment.
Record image digests, architecture, contract major version and full specification
commit, database schema/migration state, Iceberg/storage behavior, crypto profile
and trust bundle digests, client versions and the integration evidence for that set.
Never deploy moving tags or resolve a contract pin at startup.

The [Decision API/audit draft #3](https://github.com/datopsis/datopsis-platform/pull/3)
uses compatible additive evolution within a major version; breaking behavior needs
a new major version. Unknown must-understand obligations deny. A consumer that
cannot enforce a new obligation must not be given a workload requiring it.
Version syntax alone does not prove semantic or database compatibility.

**Proposed:** maintain an upgrade manifest naming the source and destination pin
sets, mixed-version combinations, forward-only transitions, rollback checkpoints,
release approver and evidence. Qualification must include old/new combinations
actually present during rollout and supported clients, on native amd64 and arm64.
No compatibility window or release-lifetime number is set here.

## Order follows dependencies

| Stage | Proposed action | Gate before proceeding |
| --- | --- | --- |
| Inventory and rehearsal | Freeze pins/configuration; rehearse restore and failure at each transition | Exact source/destination and mixed-set evidence, approved maintenance/availability expectations |
| Trust and protocol compatibility | Make peers accept the explicitly approved old/new profiles and contracts | Negative identity/profile cases still deny; no silent downgrade |
| Durable infrastructure | Upgrade PostgreSQL/storage prerequisites according to their native qualified sequence | Required durable copies/quorum remain; restore evidence and old-writer fencing available |
| Expand schemas | Run reviewed non-destructive migrations with a separate migration identity | Old and new binaries can operate safely against expanded state |
| Service providers | Introduce compatible authz/catalog endpoints and any explicit parallel major version | Old consumers still enforce correctly; audit and issuance ledger remain complete |
| Consumers and engines | Move catalog/engine/client pins in the tested dependency order | Typed obligations, live revocation, scoped keys and exact query results pass |
| Observe and contract | Retire old endpoints/schema only after no approved consumer needs them | Approved overlap/drain completed, old credentials accounted for and rollback restriction documented |

This is not a universal “database then authz then engine” recipe. If a provider
cannot support both consumers, introduce a parallel endpoint or use an explicit
maintenance transition; do not guess an order. PostgreSQL major upgrades, filer
backend changes and storage formats need their owning repo's migration/rollback
procedure. Never run DDL under an ordinary service identity.

## Rolling behavior and state invariants

Drain a replica before replacement; do not remove required quorum or object copies
to achieve faster rollout. Readiness requires validated dependencies and current
schema/contracts; liveness must not restart healthy processes because a dependency
is temporarily unavailable. Keep existing Rauthy HA requirements intact.

Catalog success must still mean durable referenced objects and an atomic validated
pointer update. Preserve issuance intent/completion rows, conservative drain
expiry, append-only audit and monotonic policy/classification revisions. A
retry after an unknown commit outcome must reconcile, not duplicate the mutation.
Reauthorization applies to fresh attempts and refreshed keys; a rollback does
not justify replaying an old cached allow.

Engine coordinator/worker upgrades require reviewed dispatch compatibility.
Cancel or drain incompatible fragments rather than dropping obligations, moving
user tokens to workers or accepting a broad key. The single-node engine baseline
is not evidence that distributed mixed-version scheduling works.

## Rollback has explicit boundaries

**Proposed:** stop rollout at the first failed invariant, fence unsafe writers and
choose a previously qualified pin/configuration set only if its schema, protocol,
trust and stored data remain readable. A binary downgrade cannot undo an
incompatible schema or object-format migration. Mark forward-only steps before
running them and require a separately approved restore or forward-fix plan.

Do not restore old policy/grant state into a live service: that can resurrect
revoked access. A backup-based recovery must reconcile current policy, outstanding
keys, ledger, audit and catalog/object consistency before serving. Do not delete
referenced files or audit evidence to make a rollback appear clean. Document
which acknowledged writes would be lost and obtain explicit owner direction for
that recovery choice; an async backup cannot promise zero loss.

Trust rollback must use an explicit previously qualified profile without
reintroducing compromised keys. SeaweedFS signing-key rotation is disruptive and
not automatically reversible for active sessions; see
[STS documentation](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STS.md).
Client refresh and query retry after recovery need reauthorization.

## Evidence, observability and ownership

Record effective pins, migration start/result, readiness transitions, request and
decision correlation, denied credential refresh, quorum state, replication lag,
unknown commit reconciliation and rollback choice. Do not record tokens, secret
values or row data. Confirm canary success with allowed and revoked-user controls,
not just a health endpoint. Promotion must preserve denial, audit and durability.

Cross-component compatibility changes start as a platform PR reviewed by the
datopsis coordinator and affected coordinators, then approved by the owner.
Component teams implement only their repos. The
[HA proposal #5](https://github.com/datopsis/datopsis-platform/pull/5) and
[security configuration #9](https://github.com/datopsis/datopsis-platform/pull/9)
provide related proposals, not approved deployment procedures.

## Decisions for the owner

1. Which exact upgrade and mixed-version combinations should be supported?
   Recommendation: **Proposed explicit pin matrix**, qualified before release;
   no compatibility inferred from a matching major version alone.
2. What old/new contract overlap should be allowed? Recommendation:
   **Proposed TBD from consumer inventory and migration tests**, with named
   endpoints and refusal of unsupported must-understand obligations.
3. What drain and rollout observation deadlines should apply? Recommendation:
   **Proposed TBD from workload and outstanding credential lifetimes**, preserving
   quorum, revocation and no-lost-commit invariants.
4. Which transitions may require downtime or be forward-only? Recommendation:
   **Proposed explicit per-release declaration**, approved before irreversible
   schema, format or trust changes; no blanket zero-downtime promise.
5. What rollback/restore recovery and loss budgets should apply? Recommendation:
   **Proposed TBD from rehearsals and the chosen durability profile**, never
   silently restoring revoked grants or hiding lost acknowledged writes.
