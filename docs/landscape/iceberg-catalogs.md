# Iceberg REST catalogs

Checked **2026-12-27**. Scope: the tagged Apache Iceberg REST OpenAPI,
Apache Polaris, Apache Gravitino, Project Nessie, AWS Glue, Amazon S3 Tables,
and Snowflake Open Catalog. This is a documentation comparison, not an
interoperability test or a recommendation to replace the accepted architecture.
The baseline is [Iceberg 1.12.0][rest12], released
[2026-09-29][releases]. Common features also cite the checked 1.11.0 tag;
newer entries below identify additions or changes between those two tags.
Release numbers identify source snapshots, not a claim that each is the newest
release. The OpenAPI's internal `info.version: 0.0.1` is not the Iceberg release
or table format version. Managed services do not expose an immutable server
version in the cited pages; their entries explicitly identify a rolling docs
snapshot instead.

## Datopsis baseline and rating rules

**Us today:** the owned catalog is a plan, not a qualified implementation.
The interim path is Lakekeeper 0.15.3 behind the datopsis-authz gateway, with
Trino 484, PyIceberg 0.12.0 and Sail 0.7.3, as inventoried in
[catalog PR #2, section 2.1][plan]. A route existing upstream is not proof
that our gateway allows it. Unless a cell names an observed interim path,
“unqualified” means no owned-product evidence in the reviewed inputs, not an
assertion that upstream Lakekeeper lacks the feature.

**Us planned:** references are to [catalog PR #2][plan] at
`6c4d0ab651d0b713fca167dd0389213016cecaff` (draft, 2026-12-26), especially
sections 2.2, 2.3, 4, 5, 6 and 8. **MVP** means expressly included there;
**deferred** means expressly excluded initially; **unspecified** means the plan
does not establish the relevant wire behavior. Conditional promises stay
conditional. Its Iceberg REST profile is still to be drafted and pinned.

Ratings assess the **owned replacement today**, not projected implementation:
**Parity** requires evidence for the scoped behavior, **Better** requires a
concrete proven improvement, **Gap** includes planned but unqualified work, and
**Won't** is a proposed exclusion requiring the numbered owner decision below.
Consequently this snapshot claims no achieved Parity or Better. Some gaps are
intentional MVP deferrals; none implies every other catalog implements them.

Also checked: [architecture](../ARCHITECTURE.md),
[platform decisions](../DECISIONS.md), [HA](../HIGH-AVAILABILITY.md),
[multi-site](../MULTI-SITE.md), [engine topology](../ENGINE-TOPOLOGY.md),
[Decision API and audit draft #3][contract], platform docs PRs
[#8](https://github.com/datopsis/datopsis-platform/pull/8),
[#9](https://github.com/datopsis/datopsis-platform/pull/9),
[#10](https://github.com/datopsis/datopsis-platform/pull/10),
[#11](https://github.com/datopsis/datopsis-platform/pull/11),
[#12](https://github.com/datopsis/datopsis-platform/pull/12),
[#13](https://github.com/datopsis/datopsis-platform/pull/13),
[#14](https://github.com/datopsis/datopsis-platform/pull/14),
[#15](https://github.com/datopsis/datopsis-platform/pull/15),
[#16](https://github.com/datopsis/datopsis-platform/pull/16),
[#17](https://github.com/datopsis/datopsis-platform/pull/17),
[#18](https://github.com/datopsis/datopsis-platform/pull/18),
[#19](https://github.com/datopsis/datopsis-platform/pull/19), and the
[engine plan][engine-plan] and [E1–E8][engine-decisions].
These proposals do not establish production HA, site failover, support,
compliance, or catalog/engine qualification. E3 keeps policy decisions in authz
and enforcement in the engine; E4/E5 require retained workloads and writes at
cutover; E6 keeps one tenant per deployment; E7/E8 gate sizing and further work.

## REST discovery and metadata

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Configuration | [Defaults, overrides, endpoint discovery][rest11]. | 2026-12-27; Iceberg 1.11.0 | Interim config used; owned catalog unqualified. | MVP: prefix and safe defaults; endpoint advertisement unspecified (§2.2). | Gap | Pin the profile and advertise only implemented routes. |
| Namespaces | [List/create/get/HEAD/drop; properties][rest11]. | 2026-12-27; Iceberg 1.11.0 | Interim namespace operations inventoried; owned catalog unqualified. | MVP: all listed routes, batch-filtered listings (§2.2). | Gap | UUID-based permission checks and namespace encoding need contract evidence. |
| Table lifecycle | [List/create/load/HEAD/drop/rename/register][rest11]. | 2026-12-27; Iceberg 1.11.0 | Interim client calls inventoried; owned catalog unqualified. | MVP: lifecycle, same-warehouse rename; register admin-only (§2.2). | Gap | Client compatibility and migration are gates, not completed tests. |
| Staged create | [Atomic staged-create workflow][rest11]. | 2026-12-27; Iceberg 1.11.0 | Unqualified. | Create/commit included; `stage-create` behavior unspecified. | Gap | A create endpoint alone does not establish atomic CTAS. |
| Commit validation | [Requirements, updates, conflict/unknown outcomes][rest11]. | 2026-12-27; Iceberg 1.11.0 | Interim writes exist; owned commit path unqualified. | MVP: PostgreSQL CAS, validate every requirement/update, unknown types refused (§4). | Gap | Preserve crash and concurrent-write assertions before replacement. |
| Multi-table transactions | [Atomic transaction commit][rest11]. | 2026-12-27; Iceberg 1.11.0 | Owned path unqualified; interim behavior not established here. | MVP: one PostgreSQL transaction, ordered UUID updates, rollback all on conflict (§4.2). | Gap | Must prove all-or-nothing under conflict and crash, not just sequential commits. |
| Views | [Lifecycle plus register][rest11]. | 2026-12-27; Iceberg 1.11.0 | Trino probes views before tables; no owned view implementation. | Deferred: clean load 404; refuse create (§2.2). | Gap | Compatibility for the probe is not view support. |
| Pagination | [Opaque tokens and page-size negotiation][rest11]. | 2026-12-27; Iceberg 1.11.0 | Unqualified. | Batch checks per listing page mentioned (§6.1); wire contract unspecified. | Gap | Define token boundaries and filtering without hidden-resource leakage; no silent truncation. |
| Snapshot selection and table refs | [Snapshots all/refs; snapshot references][rest11]. | 2026-12-27; Iceberg 1.11.0 | Trino `snapshots=` forms inventoried. | Load/commit included; exact ref and query-parameter coverage needs profile. | Gap | Table refs must not be confused with Nessie's catalog-wide branches. |
| Statistics | [Statistics and partition-statistics updates][rest11]. | 2026-12-27; Iceberg 1.11.0 | No owned implementation. | MVP: metadata pass-through via Iceberg Rust (§2.3); library coverage remains a risk (§11). | Gap | Do not infer generation/analysis jobs from metadata pass-through; governed exposure must deny. |
| Metrics | [Scan/commit report ingestion][rest11]. | 2026-12-27; Iceberg 1.11.0 | PyIceberg metrics calls inventoried. | MVP: 204, forward to telemetry; not audit (§2.2). | Gap | Telemetry acceptance and durable security audit are distinct. |

## REST delegation, planning and newer wire features

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Credential vending and refresh | [Delegation; prefix-scoped credentials; refresh][rest11]. | 2026-12-27; Iceberg 1.11.0 | Interim vended reads; Trino writes and Sail consumption have known blockers in PR #2. | MVP: fresh per-user/table 900 s STS sessions, load/create/credentials routes, ledger/recheck (§5). | Gap | Require real-client refresh, denied refresh and cross-table negatives. |
| Remote signing | [Table-scoped signing endpoint][rest11]. | 2026-12-27; Iceberg 1.11.0 | Disabled for SeaweedFS isolation. | Never route signing (§2.2); newer signer configuration also excluded. | Won't | Proposal to retain that restriction in the REST profile; owner decision 1. |
| Server-side scan planning | [Submit, poll, cancel, fetch tasks][rest11]. | 2026-12-27; Iceberg 1.11.0 | Owned catalog unqualified. | Deferred; revisit if engine needs it (§2.2). | Gap | Client-side planning remains the first scope; catalog planning needs separate authorization/lifecycle proof. |
| Idempotency | [UUIDv7 retry keys and advertised lifetime][rest11]. | 2026-12-27; Iceberg 1.11.0 | Owned path unqualified. | Conditional MVP: honor if pinned spec has it; commit log retains 24 h (§4.2). | Gap | Resolve the condition in the profile and cover every supported mutation, not just commits. |
| Conditional loads | [ETag / If-None-Match][rest11]. | 2026-12-27; Iceberg 1.11.0 | Unqualified. | Unspecified; safe response configuration/no-store are not an ETag design. | Gap | Any cache/304 path still needs current authorization. |
| Namespace separator and view context | [Configurable separator; referenced-by][rest11]. | 2026-12-27; Iceberg 1.11.0 | Unqualified. | Canonical path handling planned; alternate separator/view-chain semantics unspecified. | Gap | Keep path validation compatible; do not treat supplied view context as identity. |
| Metadata evolution | [Encryption-key and schema/spec removal updates][rest11]. | 2026-12-27; Iceberg 1.11.0 | Owned path unqualified. | Validate supported Iceberg Rust updates; reject unsupported types (§4, §11). | Gap | Library-version alignment with engine is still an approval item. |
| Catalog token endpoint | [Deprecated for removal][rest11]. | 2026-12-27; Iceberg 1.11.0 | Rauthy supplies identity tokens. | Exclude `/v1/oauth/tokens` (§2.2). | Won't | Proposal to retain external token issuance; owner decision 2. |
| Function discovery | [List/load functions][rest12]. | 2026-12-27; Iceberg 1.12.0 | Unqualified. | Unspecified; unknown routes refused. | Gap | New since checked 1.11.0; arbitrary UDFs are outside the first engine slice. |
| Explicit unregister | [Unregister returns final metadata][rest12]. | 2026-12-27; Iceberg 1.12.0 | Unqualified. | Register/drop planned; unregister unspecified. | Gap | New since checked 1.11.0; align migration/fencing semantics before exposing it. |
| Register overwrite | [Optional overwrite on registration][rest12]. | 2026-12-27; Iceberg 1.12.0 | Unqualified. | Admin register exists in plan; overwrite unspecified. | Gap | Review UUID/grant preservation and root containment before replacement imports. |
| Read restrictions | [Row filters and column projections][rest12]. | 2026-12-27; Iceberg 1.12.0 | Governed reads remain Trino-only; no owned REST mapping. | Typed Decision API obligations planned; REST `read-restrictions` mapping unspecified. | Gap | New since checked 1.11.0. Review semantics and client enforcement; internal obligations are not wire parity. |
| Labels | [Object and field labels][rest12]. | 2026-12-27; Iceberg 1.12.0 | Unqualified. | Authz owns classification; REST labels mapping unspecified. | Gap | New since checked 1.11.0. Optional labels cannot replace mandatory enforcement. |
| Delegation encoding and signer config | [Array delegation; remote-signing-config][rest12]. | 2026-12-27; Iceberg 1.12.0 | Unqualified parser; signing disabled. | Vending planned; updated header parsing unspecified; signer excluded. | Gap | New wire details since checked 1.11.0; test multi-value delegation without enabling signing. |
| Expression evolution | [References and function application expressions][rest12]. | 2026-12-27; Iceberg 1.12.0 | No owned mapping. | Decision API has its own bounded typed tree; translation unspecified. | Gap | Newer expression forms require explicit translation or denial, not SQL concatenation. |
| Catalog change events | [No events route in this tag][rest12]. | 2026-12-27; Iceberg 1.12.0 | No owned change feed. | OpenLineage outbox (§6.3), not an Iceberg event-consumer API. | Gap | Our lineage implementation remains missing; do not describe an untagged events proposal as required REST parity. |

## Apache Polaris

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Namespace/table/view objects | [Hierarchical namespaces, tables and Iceberg views][polaris-entities]. | 2026-12-27; Polaris 1.10.0 docs | No owned catalog. | Namespaces/tables MVP; views deferred. | Gap | Smaller first scope is explicit; third-party server adoption is not proposed. |
| Storage delegation | [Scoped STS, Azure SAS, GCS tokens; refresh][polaris-credentials]. | 2026-12-27; Polaris 1.10.0 docs | Interim S3 credential client limitations remain. | S3 only; per-user/table sessions and fresh authorization on refresh. | Gap | Credential vending is established practice, not a distinctive advantage by itself. |
| Revocation residual | [Deny new vending; old keys last to expiry][polaris-credentials]. | 2026-12-27; Polaris 1.10.0 docs | Existing STS residual window. | 900 s sessions, conservative ledger/drain; ≤910 s bound conditional on issuance/clock evidence (§5.4). | Gap | No instant-revocation or universally faster-than-Polaris claim; lifetimes are configuration-dependent. |
| Events versus durable audit | [Best-effort async listeners; denials/auth failures excluded][polaris-events]. | 2026-12-27; Polaris 1.10.0 docs | No owned outbox/audit implementation. | Same-transaction commit audit/outbox and at-least-once lineage; shared audit draft. | Gap | Potential concrete improvement: committed events survive process loss and replay. Prove it before rating Better; no global cross-service atomicity. |

## Apache Gravitino

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| REST scope and views | [Iceberg 1.10 APIs; JDBC V1 views; no register-view][gravitino]. | 2026-12-27; Gravitino 1.2.0 docs | No owned catalog. | Table/namespace MVP; views deferred. | Gap | Avoid assuming backend-independent view support upstream or in our MVP. |
| Transactions and pagination limits | [Neither multi-table transactions nor pagination implemented][gravitino]. | 2026-12-27; Gravitino 1.2.0 docs | Owned implementation absent. | Atomic multi-table MVP; pagination wire semantics unspecified. | Gap | Implemented atomic transactions could exceed this documented scope; a plan is not Better. |
| Delegation and authorization | [S3/GCS/OSS/ADLS vending; authorization in auxiliary mode only][gravitino]. | 2026-12-27; Gravitino 1.2.0 docs | Interim S3 path only. | S3 only; authz-client on every route; deny unsupported routes. | Gap | Upstream deployment mode changes its boundary; no blanket security ranking follows. |
| Events and metrics | [Event listener, audit log, pluggable metrics store][gravitino]. | 2026-12-27; Gravitino 1.2.0 docs | No owned implementation. | OpenLineage outbox plus separate audit; metrics forwarded, not audit. | Gap | Compare delivery and retention contracts before substituting one event mechanism for another. |

## Project Nessie

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Catalog branches and tags | [Create/assign/use branches and tags, merge branches, inspect history][nessie-cli]. | 2026-12-27; Nessie 0.110.1 docs | No owned catalog-wide versioning. | Unspecified; multi-table atomic commit is planned. | Gap | Catalog versioning is more than table snapshot refs or an atomic multi-table request. |
| Object-store delegation | [S3 signing and client IAM/STS configuration][nessie-config]. | 2026-12-27; Nessie 0.110.1 docs | Signing disabled; interim STS path. | STS only; signing remains excluded under owner decision 1. | Gap | A peer offering both mechanisms does not make signing suitable for our storage isolation. |

## AWS Glue and Amazon S3 Tables

These are different endpoints. AWS catalog request authentication (including
SigV4) is not the Iceberg remote signing of object-store requests.

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Glue catalog and identity | [REST operations; IAM/Lake Formation; SigV4 or OAuth bearer][glue]. | 2026-12-27; Glue rolling REST `/iceberg/v1` docs; server version undisclosed | No owned catalog; Rauthy/gateway interim. | Standard REST, OIDC and external Cedar decision service. | Gap | AWS authentication/governance integration is a different deployment contract, not a reason to copy IAM. |
| Glue staged create | [Staging explicitly unsupported][glue]. | 2026-12-27; Glue rolling REST `/iceberg/v1` docs; server version undisclosed | Owned staged create unqualified. | Create/commit planned; staged workflow unspecified. | Gap | Do not infer atomic CTAS compatibility from CRUD in either implementation. |
| Glue extension planning | [Capability-gated planning, async transactions, staging credentials][glue]. | 2026-12-27; Glue rolling `/extensions/v1` docs; server version undisclosed | No owned extension implementation. | Scan planning deferred; standard atomic transaction planned. | Gap | AWS extensions are not evidence for standard `/plan` or `/transactions/commit` support. |
| S3 Tables direct endpoint | [Table-bucket REST CRUD/rename/HEAD; SigV4][s3tables]. | 2026-12-27; S3 Tables rolling REST `/iceberg/v1` docs; server version undisclosed | SeaweedFS, not S3 table buckets. | Owned catalog plus SeaweedFS S3/STS. | Gap | Similar client surface does not imply S3 Tables storage/API compatibility. |
| S3 Tables endpoint coverage | [Published operation list omits views, register, transactions, planning and credentials routes][s3tables]. | 2026-12-27; S3 Tables rolling REST `/iceberg/v1` docs; server version undisclosed | No owned endpoint conformance evidence. | Admin register, atomic transactions and credentials refresh MVP; views/planning deferred. | Gap | Omission means not documented in this endpoint list, not a claim about every AWS access path. |

## Snowflake Open Catalog

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Catalog and namespace management | [Managed Polaris service; nested namespaces; internal read/write and external synced read-only catalogs][snowflake]. | 2026-12-27; Open Catalog GA rolling docs; server/Polaris version undisclosed | No owned catalog or external-catalog sync. | Self-hosted first; namespaces/tables MVP; federation/sync unspecified. | Gap | Managed Polaris does not establish exact upstream Polaris feature/version parity. |
| Credential vending | [Internal enabled by default; external opt-in; disjoint storage locations required][snowflake-vending]. | 2026-12-27; Open Catalog GA rolling docs; server version undisclosed | Interim issuance path, no owned issuer. | Per-user/table sessions; disjoint roots checked at create/register (§4.3). | Gap | Location containment is a normal requirement, not a novel security claim. |
| Service availability boundary | [First-account signup unavailable; existing customers can continue][snowflake]. | 2026-12-27; Open Catalog GA rolling docs; server version undisclosed | No managed catalog offer. | Self-hosted first, managed later; E6 single-tenant boundary retained. | Gap | Relevant to evaluating adoption; no inference about Horizon Catalog's feature matrix. |

## Unverified and deliberately unscored

- Nessie's [unversioned REST guide][nessie-rest] describes URI reference/warehouse
  selection and labels REST experimental. Those statements are not assigned a
  release version or scored without matching versioned evidence.
- Full per-endpoint conformance for every peer: the cited product summaries are
  not test reports. In particular Polaris/Nessie multi-table transaction and
  pagination behavior, peer idempotency/error replay, statistics mutation
  coverage, standard scan-planning lifecycle, and 1.12.0 function/labels/read-
  restrictions support need versioned implementation or conformance evidence.
- Gravitino's metadata/scan-plan caches do not alone prove full standard planning
  endpoint semantics; no such parity is assigned here.
- Glue credential refresh and views, and differences between direct S3 Tables,
  Glue-integrated S3 Tables and Lake Formation vending need a separate pinned
  client/operation investigation. No cross-endpoint inheritance is assumed.
- A tagged Iceberg events endpoint after 1.12.0 was not verified. The
  [upstream events PR #12584][events-proposal] is a proposal, not this baseline.
  There is no assertion that later releases do or do not contain it.
- REST conformance of the owned catalog, client acceptance runs and production
  HA/multi-site properties have no completed evidence in these inputs.
- Managed-service server versions cannot be recovered from these docs snapshots;
  obtain provider release/build evidence before claiming reproducible parity.

## Main implications

The proposed MVP follows the common namespace/table/commit/vending pattern.
Its largest unplanned standards integration gap is the **1.12.0 read-restrictions
mapping**: reconcile it with Decision API v1 and client capability checks without
weakening the existing governed-table denial. Function discovery, unregister,
labels, staged create, pagination and conditional loads also need explicit
profile decisions. Atomic multi-table commits, crash safety and credential
refresh are already planned, but still need proof. Views and planning are
visible deferrals. Nessie-style catalog branching and managed federation are
additional product scope, not prerequisites implied by basic REST compatibility.

## Sources

All external entries are primary project/provider sources, checked 2026-12-27.
Local planning versions above are inputs, not implementation evidence.

- [Iceberg 1.12.0 tagged OpenAPI][rest12] and [1.11.0 tagged OpenAPI][rest11];
  [official release record][releases]; [events proposal][events-proposal].
- Polaris 1.10.0 [entities][polaris-entities], [vended credentials][polaris-credentials],
  [events and delivery limits][polaris-events].
- Gravitino 1.2.0 [REST service capabilities and deployment limits][gravitino].
- Nessie 0.110.1 [CLI reference][nessie-cli], [server configuration][nessie-config];
  [unversioned Iceberg REST guide][nessie-rest] (context only, unscored).
- AWS [Glue REST/extension specifications][glue] and
  [direct S3 Tables endpoint operation list][s3tables].
- Snowflake [Open Catalog overview][snowflake] and
  [external credential vending][snowflake-vending].
- [Catalog PR #2 pinned plan][plan] and
  [decision record][catalog-decisions]; [contract PR #3][contract]
  read at `870cbe20d7f857d750001e398b228f39e6cf76b7`; engine
  [plan][engine-plan] and [decisions][engine-decisions]; platform baseline
  `d9a3d66c3957343fb93ad0d815c5cb9059b24ce4` and open proposal links above.

## Owner decisions

All recommendations here are proposals. This landscape file approves no new
scope, dependency, implementation or retirement.

1. **Won't: remote signing.** Recommend preserving the existing SeaweedFS
   isolation restriction in the catalog REST profile, including the table-scoped
   signing route and newer signer configuration. This is consistent with the
   [catalog decision record][catalog-decisions], not a proposal to reopen unsafe
   signing. Owner confirmation is required for this matrix's exclusion/profile.
2. **Won't: catalog-local OAuth token issuance.** Recommend retaining Rauthy
   issuance and explicitly excluding the deprecated catalog token endpoint, as
   proposed in PR #2. Confirm client configuration against the chosen profile.
3. **Which tagged profile and newer features?** Recommend a reviewed 1.12.0
   capability inventory before code: resolve read-restrictions/Decision API
   translation first, then staged create, pagination, conditional loads,
   register overwrite, unregister, labels and function discovery. Do not
   silently enlarge the MVP or claim full 1.12.0 conformance.
4. **Views and server planning deferral?** Recommend retaining PR #2's MVP
   deferrals, with explicit endpoint advertisement and Trino probe behavior;
   revisit from E4/E5/J0 workload evidence before retiring any required workflow.
5. **Catalog-wide branches/tags and federation?** Recommend leaving them as
   visible scope gaps pending a concrete workload. Atomic multi-table commits
   do not fulfill Nessie branching. Any exclusion needs a separate owner answer;
   none is silently classified Won't here.
6. **When can ratings improve?** Recommend promoting planned gaps only with
   pinned conformance/client/crash evidence on both native architectures and
   owner-approved cutover. For event durability, demonstrate committed outbox
   replay after process loss and retain denial/audit coverage before a Better claim.

[rest11]: https://github.com/apache/iceberg/blob/apache-iceberg-1.11.0/open-api/rest-catalog-open-api.yaml
[rest12]: https://github.com/apache/iceberg/blob/apache-iceberg-1.12.0/open-api/rest-catalog-open-api.yaml
[releases]: https://iceberg.apache.org/releases/
[events-proposal]: https://github.com/apache/iceberg/pull/12584
[polaris-entities]: https://polaris.apache.org/releases/1.10.0/entities/
[polaris-credentials]: https://polaris.apache.org/releases/1.10.0/vended-credentials/
[polaris-events]: https://polaris.apache.org/releases/1.10.0/events/
[gravitino]: https://gravitino.apache.org/docs/1.2.0/iceberg-rest-service/
[nessie-cli]: https://projectnessie.org/nessie-0-110-1/cli/
[nessie-config]: https://projectnessie.org/nessie-0-110-1/configuration/
[nessie-rest]: https://projectnessie.org/guides/iceberg-rest/
[glue]: https://docs.aws.amazon.com/glue/latest/dg/iceberg-rest-apis.html
[s3tables]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integrating-open-source.html
[snowflake]: https://docs.snowflake.com/en/user-guide/opencatalog/overview
[snowflake-vending]: https://docs.snowflake.com/en/user-guide/opencatalog/enable-credential-vending-external-catalog
[plan]: https://github.com/datopsis/datopsis-catalog/blob/6c4d0ab651d0b713fca167dd0389213016cecaff/docs/PLAN.md
[catalog-decisions]: https://github.com/datopsis/datopsis-catalog/blob/6c4d0ab651d0b713fca167dd0389213016cecaff/docs/DECISIONS.md
[contract]: https://github.com/datopsis/datopsis-platform/pull/3
[engine-plan]: https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/PLAN.md
[engine-decisions]: https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md
