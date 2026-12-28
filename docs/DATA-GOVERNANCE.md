# Data governance configuration

**Status: Proposed, 2026-12-26.** Audience: platform administrators, data owners
and authz/catalog/engine reviewers. Existing governance decisions are identified
below; new settings, delays, sizes and retention targets remain **Proposed: TBD**.
This document does not qualify a new enforcement engine.

![Proposed governance and restrict-first activation](diagrams/data-governance.svg)

## Existing governance boundary: G1 and G2

The [2026-12-20 governance decisions](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md)
and [architecture](ARCHITECTURE.md) establish these boundaries:

- **G1 — governed reads:** tags, row filters and masks apply only through a
  verified enforcing engine. Existing accepted governed reads are Trino-only
  until another engine is qualified. A client reading Parquet directly bypasses
  software row/column enforcement and must receive no direct key for protected data.
- **G2 — administration:** the platform admin sets tag vocabulary, inheritance
  and the untagged default. The default ships blocked/pending; opening it is an
  explicit logged admin action with a startup warning. Team/namespace owners may
  tighten within the admin floor and never loosen it. Tags live in the authz
  store, changes go to append-only audit, CLI/admin API come first and a web UI
  is later as a separate project.

These are governance labels, not gateway adversarial findings also called G1/G2.
Do not treat a later proposed datopsis-engine capability as an already-qualified
replacement for the current Trino boundary. The owner must explicitly approve
cutover after applicable enforcement evidence.

## Policy ownership and stable identity

Authz owns tag/classification policy, grants and the effective obligations.
Catalog owns table identity, metadata, credential issuance and the ledger; the
engine owns enforcement in plans/scans. Use stable table/namespace IDs and Iceberg
field IDs. Rename, drop/recreate, schema evolution and time travel must not transfer
an old permission to unrelated data or make an obligation disappear silently.

**Proposed:** version governance configuration with vocabulary, allowed values,
inheritance rules, admin floor, owner delegation, provenance and effective policy
revision. An owner cannot override a tighter ancestor/admin rule by setting a
local open tag. Unknown tags, unresolved field IDs or incomplete classification
must deny or remain pending, never default to public access.

Automatic classifiers and lineage-derived tags are proposals, not authoritative
facts. A classifier suggestion cannot loosen the admin floor. Any approval flow
for derived labels must preserve source restrictions and audit who accepted a
change. No automatic classifier, separate tag service or web UI is authorized here.

## Restrict-first activation

The [Phase D plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
and [catalog plan #2](https://github.com/datopsis/datopsis-catalog/pull/2)
define the target separation between policy classification and outstanding key
accounting. The [Decision API draft #3](https://github.com/datopsis/datopsis-platform/pull/3)
proposes typed obligations and a revision-aware issuance recheck.

| State | Meaning | Required behavior |
| --- | --- | --- |
| Pending | Restriction is recorded but safe protection is not yet established | Stop new non-enforcing/direct issuance for the affected scope; no public fallback |
| Draining | Previously issued sessions may still expose old scope | Authz obtains conservative latest expiry from the catalog ledger; maintain denial of unsafe new issuance |
| Effective | All old unsafe scope has expired and enforcing paths are qualified | Admit only current-policy verified enforcing reads; continue checking every refresh |

A restriction increments policy/classification state before checking the drain.
Catalog records issuance intent before calling STS, rechecks before returning a
key and counts ambiguous issuance conservatively. Failed delivery does not prove
no session was minted. No key leaves without the required durable ledger/audit
record. Unknown ledger/clock health or an unreachable site must never shorten
the drain or mark protection effective early.

Existing session expiry is not instantaneous revocation. Exact residual bounds
come from the qualified Phase D configuration, including issuance delay and
clock uncertainty; this document creates no shorter promise. Proposed future
distributed issuers require a shared conservative drain contract before use.

## Typed enforcement and bypass paths

The engine must apply filters/masks at scans before user expressions can observe
raw values, including joins, aggregates, metadata/statistics and old snapshots.
Missing/unknown obligations or obligation columns deny. Do not replace expression
trees with untrusted SQL strings. Do not send a protected table's key to a client
merely because that client claims to enforce obligations.

Govern every route that can expose metadata or credentials: load, credential
refresh, create/register, rename, commit, list, views when supported, management
and alternate backend endpoints. Restrict locations to owned storage roots and
keep raw storage role APIs unreachable. A broad static key bypasses the governance
path even if catalog listings look correct.

Table-scoped keys do not enforce row filters against compromised worker code.
[Topology #6](https://github.com/datopsis/datopsis-platform/pull/6) and
[threat model #12](https://github.com/datopsis/datopsis-platform/pull/12) explicitly
retain trusted-engine assumptions. Protected-data claims must name the enforcing
client, contract pins and exact qualified configuration.

## Administration, evidence and change review

**Proposed:** admin/owner changes include actor, reason, old/new values, scope,
revision and effective state in durable append-only audit. Show pending/draining
rather than a misleading “secured” indicator. Restriction rollbacks and deliberate
opening are privileged audited changes, not ordinary retry behavior.

Test owner attempts to loosen the floor, untagged/default handling, inheritance,
renames/recreation, schema changes, concurrent issuance/restriction, expired keys,
wrong enforcing-client identity, missing obligations and outages. Reuse C1-C8,
Phase D and qualified Trino negative cases; new engine/catalog paths must prove
equivalence before cutover. New cross-component meanings start as a platform
contract PR, with affected coordinators and owner approval.

## Decisions for the owner

1. Which vocabulary and inheritance configuration should the first deployment expose?
   Recommendation: **Proposed explicit versioned vocabulary and admin floor**,
   retaining the already-decided blocked/pending default and tighten-only owner delegation.
2. What activation/drain freshness and observation bounds should apply?
   Recommendation: **Proposed TBD from qualified issuance/clock evidence**;
   never shorten outstanding-key expiry to meet a proposed availability target.
3. What classification/audit retention and configuration size limits should apply?
   Recommendation: **Proposed TBD from governance workload and retention needs**,
   with bounded validation and no silent truncation of obligations.
4. Should automatic or lineage-derived classification be enabled initially?
   Recommendation: **Proposed suggestions only**, requiring explicit approval
   and preserving all existing source/admin restrictions.
5. What evidence permits another engine to replace the Trino-only governed boundary?
   Recommendation: **Proposed exact-result and adversarial enforcement parity**
   on pinned contracts and both architectures, followed by explicit owner cutover approval.
