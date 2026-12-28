# Platform support matrix

**Status: Proposed support taxonomy and matrix, 2026-12-26.** Audience: users,
operators and release/support owners. This is not a new product support statement.
Current design/evaluation boundaries below reference [owner decisions](DECISIONS.md)
and [architecture](ARCHITECTURE.md); release claims require exact evidence.
New support periods, response times and capacity targets are **Proposed: TBD**.

![Proposed support classification workflow](diagrams/support-matrix.svg)

## Terms and scope

- **Supported:** a published owner-approved support statement names the exact
  immutable image, architecture, role/configuration, host/runtime, profile,
  client/contract pins, limits and maintenance period, backed by release evidence.
- **Evaluation / unqualified:** a development artifact, tested fixture, future
  design or partially measured combination. It is not a production commitment.
- **Unsupported:** explicitly outside the approved product/profile boundary.
  It may exist upstream without being qualified or maintained by this platform.
- **Not assessed:** no adequate current evidence was reviewed for the requested
  combination. Absence never implies support or compatibility.

A requirement to support something later is not current support. Compatible in a
limited test is not supported. UBI does not grant vendor support to third-party
applications or to this assembled platform. This document confers no new support
period or SLA and does not override owning component release statements.

## Components and access paths

| Component / path | Current platform classification | Boundary / promotion evidence |
| --- | --- | --- |
| Rauthy / rauthy-ubi | Integration-evaluated identity; exact release support must be checked separately | Existing production HA requirement is not qualification of every cluster/runtime; OIDC, live groups and failure recovery need named evidence |
| datopsis-authz standalone service | Owned product direction; evaluated MVP paths, not a blanket release support claim | Policies, audit, token broker, decision API and enforcing-client combination must be qualified at immutable pins |
| datopsis-catalog | Target design / unqualified until component acceptance | [Plan #2](https://github.com/datopsis/datopsis-catalog/pull/2) requires equivalent system, concurrency, crash and client compatibility evidence |
| datopsis-engine | Target design/spikes; distributed execution unqualified | [E1-E8](https://github.com/datopsis/datopsis-engine/blob/main/docs/DECISIONS.md) gate single-node baseline, J0 limits and cutover parity |
| SeaweedFS / seaweedfs-ubi | Development/evaluation under its own [support contract](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/SUPPORT.md) | No production release is established by this matrix; multi-host, WAN and multi-gateway STS need separate evidence |
| PostgreSQL / postgresql-ubi | Evaluated metadata dependency at pinned configurations | Separate catalog/authz databases/logins; physical failover, backup and runtime support must be named explicitly |
| nginx / nginx-ubi | Evaluated TLS ingress dependency | Per-hop TLS/identity and isolated backend path; ingress evidence does not qualify outbound/private transports |
| Lakekeeper / lakekeeper-ubi | Interim/evaluation path pending catalog cutover | Future support only over standard Iceberg REST as decided; no new custom build commitment |
| lakekeeper-authz custom Cedar build | Unsupported as a product; test artifact only | Existing P6: retain acceptance fixture until datopsis-catalog passes the same tests, then delete it; never publish/release it as product |
| Trino / trino-ubi | Interim evaluated query engine; existing governed-read path until a replacement qualifies | Exact OPA, rows/masks, client and recovery limitations apply; engine replacement requires owner cutover approval |
| Sail / sail-ubi | Evaluation/interim; protected-table use blocked pending qualified enforcement/credentials | Do not generalize unprotected reads into governed support; follow exact Phase D evidence and owner decisions |
| PyIceberg/direct object clients | Evaluated client cases only; direct governed row/mask path unsupported | A table-scoped key cannot enforce row/column obligations; protected tables require verified enforcing clients |
| datopsis-deploy | Planned, not a shipped distribution | Packaging, install/upgrade, backup and operations evidence remains future work |
| lakehouse-integration | System proof and historical decisions, not a production runtime | Passing fixtures have bounded claims; documentation CI is not system qualification |

These entries are a snapshot of architectural/evaluation scope, not an exhaustive
inventory of all upstream versions. Resolve any new combination against the owning
repo's current immutable statement before making a customer commitment.

## Deployment and runtime profiles

| Profile / environment | Classification | Required boundary |
| --- | --- | --- |
| Single-node dev/test | Evaluation; NOT HA; unsupported for production HA claims | Fixture results do not establish host-loss durability or uninterrupted availability |
| Small HA | Proposed / unqualified | [HA #5](https://github.com/datopsis/datopsis-platform/pull/5): counts, durability, physical failure, restore and rotation remain owner/evidence gated |
| Large deployment | Proposed / unqualified | J0-derived limits and workload-specific qualification; no arbitrary size promise |
| Active/passive DR | Proposed / unqualified | Writer fencing, recovery/loss budgets, complete object/policy/ledger restore |
| Active/active reads / edge | Proposed / unqualified | [Multi-site #7](https://github.com/datopsis/datopsis-platform/pull/7): freshness, residency, broker/STS and partition contract required |
| Engine distributed workers | Proposed / unqualified | [Topology #6](https://github.com/datopsis/datopsis-platform/pull/6): dispatch, obligations, orphan work and resource proof |
| Native amd64 / arm64 integration fixtures | Evaluation evidence for named pins/runner/topology | Does not qualify every host OS, container runtime or release architecture combination |
| Shared-process multi-tenant deployment | Unsupported in the current boundary | E6 fixes one tenant per deployment; later shared hosting requires separate qualification |
| Anonymous or broad-key governed access | Unsupported | Must not bypass identity, catalog or obligations to meet availability goals |
| Unlisted runtime, architecture or client version | Not assessed | No support by omission; obtain exact compatibility/release evidence |

## Publishing or changing a support claim

**Proposed:** require a claim record with component/image and contract pins,
architecture and host/runtime, role/listener set, profile and trust configuration,
client operations, retention/maintenance boundary, tests and known residuals.
Describe unsupported operations and failure scopes as clearly as successful ones.
Publish no mutable “latest is supported” statement without immutable backing.

Use [qualification #14](https://github.com/datopsis/datopsis-platform/pull/14) for
proposed evidence rules and [upgrade #10](https://github.com/datopsis/datopsis-platform/pull/10)
for mixed-version boundaries. A new support claim or retirement requires owner
approval after component/datopsis coordinator review. Updating this matrix does
not itself authorize a release, sale, upstream post or deployment.

## Decisions for the owner

1. Should this evidence-based support taxonomy govern platform statements?
   Recommendation: **Proposed yes**, separating supported, evaluation, unsupported
   and not-assessed combinations without promoting a test fixture to a release.
2. Which exact component/profile combination should be qualified for initial support?
   Recommendation: **Proposed choose an immutable self-hosted single-tenant set**
   after catalogue/engine and HA evidence; no unsupported target is promoted here.
3. What maintenance and support lifetimes should be offered? Recommendation:
   **Proposed TBD from release policy and upstream maintenance constraints**,
   stated per immutable supported release.
4. What incident response/service commitments should accompany support?
   Recommendation: **Proposed TBD from an approved operating model**; no SLA or
   guaranteed response time is created by a roadmap or green CI.
