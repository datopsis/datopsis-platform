# datopsis platform architecture

Draft for owner review, 2026-12-26. ACCEPTED by the owner 2026-12-26: the principle
"libraries, not other people's servers" and the component map (section 4). It binds the decisions already made (ARCH 1-5, E1-E8,
G1/G2, PQ, RustSec and delivery rules) into one platform design, and proposes what is
still open. Nothing here is approved until the owner says so.

![Target architecture](diagrams/platform-architecture.svg)

## 1. What we are building

A self-hosted, secure lakehouse platform, designed to run later as a managed service.
Users and AI agents query Iceberg tables. Every access is identified, authorized,
audited and limited to exactly the data allowed, whatever engine runs the query.

## 2. Why the design changes now

Most of the restrictions we kept hitting came from **putting our code inside programs we
do not own**:

- Our authorization was compiled into Lakekeeper, so we shipped Lakekeeper's
  dependencies (quick-xml, SQLite, parquet, thrift), its Rust version, its sqlx fork,
  and rewrote the adapter on every upgrade (14 new methods for 0.15.3).
- Engines that cannot carry a user's identity (Sail, Trino after an IdP outage) forced
  workarounds: one Sail per team, restarts, Trino-only governed reads.

The rule that fixes this: **we depend on libraries, not on other people's servers.**
Where a component is on the security path, we own the program and embed proven
libraries (Cedar, Apache Iceberg Rust, Apache DataFusion, Arrow). Third-party servers
we keep (Rauthy, SeaweedFS, PostgreSQL, nginx) talk to us only over standard protocols.

## 3. Design principles

1. **Standards at every seam.** OpenID Connect, Iceberg REST, S3 + STS, Arrow Flight
   SQL, OpenTelemetry, OpenLineage, and an AuthZEN-style decision API. Any part can be
   replaced without touching the others.
2. **One decision point, enforcement everywhere.** One service decides; the catalog,
   the storage keys and the engine each enforce. A buggy engine still cannot read a
   table the catalog never gave it keys for.
3. **Fail closed, revoke fast, audit everything.** Revocation within seconds (current
   bounds: grant ~0.05 s, group ~0.4 s, keys expire within ~15 min). Every decision and
   every key issued is in an append-only audit log.
4. **We own the security-critical path.** Authorization, catalog and engine are ours,
   in Rust. Small, reviewed dependency sets; the existing gates stay exactly as they are.
5. **Identity by reference, never by copy.** Tables, users and groups are tracked by
   stable IDs, never names, so renames cannot leak data.
6. **Crypto agility.** Named profiles, nothing hardcoded, hybrid post-quantum TLS 1.3 by
   default (PQ decision 2026-12-14).
7. **Self-hosted first, managed-ready.** One tenant per deployment (E6); nothing that
   blocks a later managed control plane.
8. **Every component proves itself alone, and the platform proves itself together.**
   Contract tests per repo; system tests in lakehouse-integration on amd64 and arm64.

## 4. Components

| Layer | Component | Ours? | Repo |
| --- | --- | --- | --- |
| Identity | Rauthy (OIDC) | upstream, hardened image | rauthy-ubi |
| Authorization | datopsis-authz | ours | datopsis-authz |
| Catalog | datopsis-catalog | ours (NEW) | datopsis-catalog (NEW) |
| Engine | datopsis-engine | ours | datopsis-engine |
| Storage | SeaweedFS | upstream, hardened image | seaweedfs-ubi (+ storage-evaluation) |
| Metadata DB | PostgreSQL | upstream, hardened image | postgresql-ubi |
| Edge | nginx (TLS ingress) | upstream, hardened image | nginx-ubi |
| Interim | Lakekeeper, Trino, Sail | upstream, retired at cutover | lakekeeper-ubi, trino-ubi, sail-ubi |
| Delivery | distribution and deployment | ours (NEW, later) | datopsis-deploy (NEW) |
| Proof | system tests, decisions | ours | lakehouse-integration |

### 4.1 Identity (keep Rauthy)

Answers "who are you?". Decided 2026-12-14: keep Rauthy, Keycloak as tested fallback,
standard OIDC only so customers can bring their own IdP.

- People log in to Rauthy. Workloads and AI agents get short-lived tokens from the
  **token broker** (a datopsis-authz role, accepted 2026-12-20).
- Every service validates tokens itself (issuer, audience per service, expiry).
- Group membership is looked up live with a short cache and fails closed (2026-11-17).
- Production runs 2+ Rauthy instances.

### 4.2 datopsis-authz: the decision service

Answers "may this caller do this, and under which conditions?". It is the product's core.

**Owns**

- Cedar policies, grants, groups-to-roles, classification tags (G2: admin floor, owners
  only tighten, untagged = blocked/pending).
- Row filters and column masks as **typed obligations** (an expression tree, never a SQL
  string), so every engine applies the same rule the same way.
- Append-only audit of every decision and every policy change (who, when, old, new, why).
- Admin API and CLI (web UI later, separate project).
- Token broker for workloads and agents.

**Interfaces**

- **Decision API v1** (new, the most important contract): typed and versioned; batch
  checks; response carries decision, obligations, policy revision, decision ID and a
  cache lifetime. Shape follows OpenID AuthZEN so it is not a private protocol.
- **OPA endpoint** for Trino, until Trino is retired (already built and qualified).
- **Client library** (`authz-client` crate): token validation, batching, short cache,
  fail-closed behaviour, typed obligations. Used by the catalog and the engine, so
  nobody re-implements enforcement.

**Does not own:** identity, catalog metadata, storage keys, query execution.

**Reused from today's MVP:** Cedar model, store, audit, Trino endpoint, token broker,
adversarial tests, C1-C8 suite. **Dropped:** the Lakekeeper adapter and the
`lakekeeper-authz` image (kept only as an evaluation artifact until cutover, never
shipped).

### 4.3 datopsis-catalog: our Iceberg REST catalog (NEW)

Answers "which tables exist, what is their current state, and how do I reach the data?".
Replaces Lakekeeper (ARCH 4) and is the main choke point.

**Owns**

- Iceberg REST catalog API (standard spec): warehouses, namespaces, tables, views later.
- Commits that are **atomic and never lose data**: optimistic concurrency on the metadata
  pointer in PostgreSQL, server-side validation of every requirement and update.
- Authorization on every call through `authz-client`: hide what you may not see in
  listings, refuse unknown routes, check by table ID.
- **Storage key issuance**: per user, per table, read or read/write, ~15-minute STS
  session keys from SeaweedFS. No shared keys and no write keys on create unless
  granted (fixes the D1 findings).
- **OpenLineage** events for every commit and read grant (ARCH 4).
- Audit of every catalog change and every key issued.

**Builds on:** Apache Iceberg Rust (metadata model, update application), PostgreSQL.
S3 only at first; no Azure or Google code compiled in.

**Proof before cutover:** the same suites Lakekeeper passes today (C1-C8, T-series,
Phase D credential tests) plus concurrency, crash and compatibility tests with Trino,
PyIceberg, Sail and datopsis-engine.

### 4.4 datopsis-engine: our query engine

Runs SQL on Iceberg tables. Plan and decisions E1-E8 exist ([datopsis-engine
docs/PLAN.md](https://github.com/datopsis/datopsis-engine/blob/main/docs/PLAN.md)). In this architecture:

- Arrow Flight SQL plus bounded HTTP (E2).
- Calls datopsis-authz through `authz-client` and applies the typed row filters and
  masks inside the query plan (E3).
- Gets tables and storage keys only from datopsis-catalog.
- Recovers from IdP outages without restart (J2 criterion).
- Replaces Trino after the J-phase qualification (E4, E5).

### 4.5 Storage (keep SeaweedFS)

S3 API with STS session policies (supported in seaweedfs-ubi since 4.57). Engines never
hold long-lived keys. The storage evaluation repo continues the deep dive; switching
storage is a separate decision.

### 4.6 What is missing today

- **datopsis-deploy (later):** an installable self-hosted distribution (Compose first,
  Kubernetes later), upgrades, backups, certificate and key rotation.
- **Observability:** OpenTelemetry metrics, logs and traces from every component;
  audit export to the customer's SIEM.
- **Internal PKI:** one internal CA with rotation, feeding the crypto profiles.

## 5. Contracts between components

| Contract | Between | Standard | Owner repo |
| --- | --- | --- | --- |
| Tokens | everyone and Rauthy | OIDC / JWT | rauthy-ubi config, validated in authz-client |
| Decision API v1 | catalog, engine, gateways and authz | AuthZEN-style, versioned | datopsis-authz |
| Trino policy | Trino and authz | OPA | datopsis-authz |
| Catalog | engines and catalog | Iceberg REST | datopsis-catalog |
| Storage keys | catalog and SeaweedFS | S3 STS AssumeRole + session policy | datopsis-catalog |
| Data | engines and SeaweedFS | S3 | seaweedfs-ubi |
| Query | clients and engine | Arrow Flight SQL | datopsis-engine |
| Audit event | authz, catalog, engine | one shared schema, append-only | datopsis-authz |
| Lineage | catalog | OpenLineage | datopsis-catalog |
| Telemetry | all | OpenTelemetry | each repo |

Each contract gets a written spec and a contract test suite before the code that
depends on it.

## 6. Repositories

**Keep**

- `datopsis-authz`: decision service, token broker, Trino endpoint, interim Sail
  gateway, `authz-client` crate, audit schema.
- `datopsis-engine`: query engine (plan approved).
- `lakehouse-integration`: platform system tests and [DECISIONS.md](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md).
- `*-ubi` image repos for upstream servers; `storage-evaluation`; `container-hardening`
  (reference).

**New**

- `datopsis-platform` (now): this architecture, cross-component contract specs
  (Decision API, audit schema), platform roadmap and new platform decisions.
- `datopsis-catalog` (now): Iceberg REST catalog.
- `datopsis-deploy` (later): self-hosted distribution.

**Retire at cutover:** `lakekeeper-ubi`, `postgresql-lakekeeper-ubi`, `trino-ubi`;
`sail-ubi` by separate decision.

**Outside this platform:** `clickhouse-ubi`, `clickhouse-production-stack`, `neo4j-ubi`,
`openresty-ubi`, `aws-infrastructure`.

Shared Rust code (the `authz-client` crate, audit types) lives in `datopsis-authz` and is
consumed by the catalog and engine pinned to a full commit, until a crate registry is
justified.

### 6.1 Cloudroom projects and coordination (proposed)

One Cloudroom project per repo, as today. Each component project has its own
coordinator thread and cloud workers. The **datopsis coordinator** is the hub: it
owns the platform repo, keeps every project on this architecture, and routes any change
to a cross-component contract.

| Repo | Cloudroom project | Coordinator |
| --- | --- | --- |
| datopsis-platform (NEW) | NEW | datopsis coordinator |
| datopsis-authz | proj_fzhpqhrsk2 (exists) | datopsis-authz coordinator |
| datopsis-catalog (NEW) | NEW | NEW catalog coordinator |
| datopsis-engine | proj_kpvnmfun68 (exists) | engine coordinator |
| storage-evaluation | proj_3h5cyqyjav (exists) | storage coordinator |
| datopsis-deploy (later) | later | later |

Rules:

- A contract change (section 5) starts as a PR in datopsis-platform, reviewed by the
  datopsis coordinator and every affected component coordinator, then the owner.
- Component repos pin the contract version they implement; system tests in
  lakehouse-integration prove the pins work together.
- Component coordinators report status and blockers to the datopsis coordinator, never
  directly change another component's repo.

## 7. Phases

| Phase | Outcome | Gate to finish |
| --- | --- | --- |
| P0 Architecture | This document, Decision API v1 spec, audit schema, catalog plan | Owner approval |
| P1 Authz v1 | datopsis-authz on main as a standalone service: decision API, Trino endpoint, token broker, client crate; no Lakekeeper code shipped | C1-C8 + adversarial suites on both arches |
| P2 Catalog MVP | datopsis-catalog passes the Lakekeeper test suites plus concurrency, crash and compatibility tests | Owner check-in, then cutover plan |
| P3 Engine | Engine J0, spikes and MVP per its plan, against the new catalog and decision API | E8 check-ins |
| P4 Cutover | Lakekeeper removed; Trino removed after the J-phases; Sail decided | Qualified cutover per component |
| Parallel | Observability, internal PKI, datopsis-deploy | Per item |

P1 and P2 run in parallel once the Decision API v1 spec is approved. P3 is already
planned and starts against the same contracts.

## 8. Decisions for the owner

1. DECIDED 2026-12-26: principle and component map accepted.
2. DECIDED 2026-12-26: create `datopsis-catalog` as a new repo now.
3. DECIDED 2026-12-26: `lakekeeper-authz` (Lakekeeper compiled with our Cedar adapter)
   is NOT a product. It is a test artifact used by the acceptance suites until
   `datopsis-catalog` passes the same tests, then it is deleted. Future Lakekeeper
   support is via standard Iceberg REST only, with no custom build. Asking Lakekeeper
   upstream to accept an external decision service is deferred until customers ask
   for it. This supersedes the same-day upstream-only rule for quick-xml. See
   [datopsis-authz PR #25](https://github.com/datopsis/datopsis-authz/pull/25)
   (`docs/decisions/2026-12-26-lakekeeper-authz-not-a-product.md`).
4. DECIDED 2026-12-26: Decision API v1 is AuthZEN-style (single and batch), fail closed,
   UUID and field-ID references, typed must-understand obligations, additive-only v1 and
   breaking changes as v2 (DECISIONS.md P7).
5. DECIDED 2026-12-26: this document lives in the new public repo `datopsis-platform`.
