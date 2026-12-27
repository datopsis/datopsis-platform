# Unity Catalog: commercial and OSS

Checked **2026-12-27** against Databricks' official AWS documentation and
Unity Catalog OSS **v0.8.0** (released 2026-12-10), including tagged documentation
and API definitions. This is a documented capability comparison, not a runtime
test, purchase recommendation or compatibility certification.

**Commercial** means Databricks Unity Catalog and its hosted integrations.
**OSS** means the independently deployable `unitycatalog/unitycatalog` server.
Commercial-only coverage below means verified in commercial documentation only;
where OSS absence could not be established, it is explicitly **unverified**, not
an assertion that the feature cannot exist. Features verified in both are marked
**Both**. Delta Sharing's separate open-source project is not the UC OSS server.

Commercial UC has no single published service version. **Service snapshot** in
the version column means the rolling AWS documentation checked on the stated
date, not an invented release number. Runtime minima and preview labels are
included where material. OSS rows are pinned to v0.8.0, not current website/main.

**Us today** is the interim evaluation stack described by the platform sources:
Cedar/datopsis-authz, Lakekeeper plus gateway, Trino governed reads and SeaweedFS.
It is not a production support claim. **Us planned** names accepted direction or
draft proposals; neither the new catalog nor engine is treated as implemented.
**Parity** is limited to the capability and path named in the row; it does not
mean identical APIs, feature breadth or operational maturity. **Gap** includes
unqualified replacements. No **Better** or **Won't** claim is made here.

## Governance

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Commercial: object grants | [Privilege model](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference) grants privileges to users, service principals and groups; catalog/schema grants inherit to children. | 2026-12-27; service snapshot, Privilege Model 1.0 | Cedar grants, group-to-role mapping and namespace/table isolation in the interim stack [U1, U3]. | Remote Decision API and shared client; stable UUID references [U2, U4]. | Parity | Object-scoped authorization overlaps; this is not parity with UC's complete privilege vocabulary or inheritance model. |
| OSS: native grants | [Tagged auth guide](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/server/auth.md) documents native Casbin grants and ownership; authorization must be enabled. | 2026-12-27; OSS v0.8.0 | Cedar grants control interim catalog access [U1]. | Keep authz as authority, not a second catalog policy store [U2, U4]. | Parity | Narrow overlap is explicit grants and ownership-based access; native UC group/role equivalence is not assumed. |
| Commercial-only verified: ABAC and tags | [ABAC](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac) applies attribute-driven policies; [scope comparison](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/abac-vs-rls-cm) explains tag-matched restrictions that table owners cannot remove. Identity/context attributes and some policy types are Beta. | 2026-12-27; service snapshot, ABAC; Beta subfeatures as documented | G2 defines configurable classifications, an admin floor, tighten-only owners and blocked/pending untagged data; governed reads remain Trino-only [U1, U3]. | Draft governance configuration and typed enforcement across the owned catalog/engine [U2–U4]. | Gap | Similar governance direction does not establish UC-wide tag administration or ABAC feature equivalence. OSS counterpart unverified. |
| Commercial-only verified: row filters and column masks | [Filters and masks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/) apply UDF-based restrictions during queries, either via ABAC or table assignment; support varies by compute/operation. | 2026-12-27; service snapshot; manual protected-table writes require DBR 16.3+ and supported patterns | Trino OPA path enforces row filters and masks; other engines are not qualified for governed reads [U1, U3]. | Typed scan obligations; unknown semantics deny; v1 writes carrying obligations deny [U2, U5]. | Parity | Read-result filtering/masking overlaps on the interim Trino path only. Protected writes and the replacement engine remain gaps. OSS equivalent unverified. |
| OSS: external policy decisions | [OPA provider](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/server/auth.md#opa-authorization) replaces native grant decisions with per-privilege boolean checks; errors fail requests rather than falling back. | 2026-12-27; OSS v0.8.0 | Trino OPA adapter exists; the MVP internal catalog check is not Decision API v1 [U1, U2]. | Versioned, batched typed decisions and must-understand row/mask obligations [U2]. | Gap | The standalone replacement contract/client is not implemented by its draft. UC's OPA hook alone does not demonstrate row/mask obligations. |

## Lineage and audit

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Commercial-only verified: lineage | [Lineage](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage) automatically captures supported Databricks queries down to columns and connects tables with workspace assets; collection has workload requirements. | 2026-12-27; service snapshot; streaming Delta lineage DBR 11.3 LTS+, pipeline column lineage 13.3 LTS+ | No equivalent platform-wide column lineage/graph evidenced in the reviewed sources. | Catalog OpenLineage outbox for commits/schema changes and access grants [U4]. | Gap | Catalog events are not query-derived column transformations, downstream impact analysis or a graph UI. OSS equivalent unverified. |
| Commercial-only verified: queryable audit | [Audit system table](https://docs.databricks.com/aws/en/admin/system-tables/audit-logs) exposes account activity through `system.access.audit`. | 2026-12-27; service snapshot; audit table Public Preview | Authz decision/change audit exists; no equivalent shared SQL audit service evidenced [U1]. | Shared append-only event v1, correlation, JSON Lines/OpenTelemetry export; durability/profile questions remain draft [U2, U3]. | Gap | Current component logs and a proposed shared schema do not supply a cross-platform queryable audit product. |
| OSS: audit records | [Tagged configuration](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/server/configuration.md#audit-records) enables JSON records for credential issuance, permission changes and queued cleanup; off by default. | 2026-12-27; OSS v0.8.0 | Authz audit covers decisions/policy changes; full replacement catalog issuance/change audit is not qualified [U1, U4]. | Transaction-linked catalog audit and durable issuance ledger; export proposed [U2–U4]. | Gap | The reviewed current evidence does not establish coverage of all three OSS record categories across our platform. |

## Sharing and credentials

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Commercial-only verified: Delta Sharing integration | The [Delta Sharing documentation entry](https://docs.databricks.com/aws/en/delta-sharing/) now redirects to OpenSharing. It documents open recipients and Databricks-to-Databricks shares; bearer-token or OIDC recipient authentication; object/format restrictions apply. | 2026-12-27; service snapshot, current OpenSharing terminology; no single protocol version claimed | No external share/provider/recipient service evidenced. | No Delta Sharing/OpenSharing delivery commitment in the catalog or engine MVP [U4, U5]. | Gap | Iceberg REST access and per-table keys are not an inter-organization sharing lifecycle. UC OSS integration unverified; separate sharing OSS is not proof of it. |
| Commercial: scoped table credential vending | [Credential vending](https://docs.databricks.com/aws/en/external-access/credential-vending) returns temporary table/path credentials to authorized external clients using UC REST or Iceberg REST; table/operation eligibility varies. | 2026-12-27; service snapshot, UC REST API 2.1 | Scoped read vending demonstrated on interim Trino path; Trino vended writes and Sail consumption remain blockers [U4]. | Per-principal/table/operation SeaweedFS STS sessions and fresh issuance checks [U2, U4]. | Parity | Narrow overlap is temporary scoped table reads. No claim of all clients, formats, writes, path or volume vending parity. |
| OSS: S3-compatible credential vending | [v0.8.0 release](https://github.com/unitycatalog/unitycatalog/releases/tag/v0.8.0) documents short-lived path-scoped credentials through compatible storage STS; non-STS storage can use engine-held keys. | 2026-12-27; OSS v0.8.0 | SeaweedFS STS table-read isolation on the interim qualified path [U1, U4]. | Catalog-issued per-user sessions, no broad/static fallback; issuance ledger and conservative drain [U4]. | Parity | Common scope is temporary object-storage credentials. Our acceptance of SeaweedFS does not prove UC OSS/SeaweedFS interoperability. |
| Commercial: protected-table raw-key boundary | [Official external-engine example](https://docs.databricks.com/aws/en/voices/data-governance/uc-glue-vended-credentials) distinguishes denied raw-file vending for protected tables from a separate serverless filtered-result path. | 2026-12-27; service snapshot; example includes Glue 6.0 / Iceberg 1.11 | G1 limits protected access to verified Trino enforcement; direct non-enforcing reads blocked [U1, U3]. | Whole-table classification, authenticated engine binding, uncached key decisions and restrict-first drain [U2, U4]. | Parity | Shared principle: raw credentials cannot enforce row/mask policy. Databricks serverless cross-engine filtering is a separate gap; trusted-worker software remains our assumption. |

## Discovery and asset types

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Commercial-only verified: discovery/search | [Discovery](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-discovery) includes catalog inspection, catalog search and curated asset browsing. | 2026-12-27; service snapshot | Authorization-filtered namespace/table listings; no equivalent curated search experience evidenced [U1]. | Filtered REST listings, admin API/CLI; catalog web UI excluded from MVP [U4]. | Gap | Listings are not indexed search, business curation or an end-user discovery UI. OSS search equivalence unverified. |
| OSS: browse without data grants | [BROWSE](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/server/auth.md#discover-objects-with-browse) supports discovery fields via `include_browse=true` without granting file access. | 2026-12-27; OSS v0.8.0 | Listings hide resources callers may not see [U1]. | Batch-authorized listings; direct governed metadata denied unless caller is a verified enforcing engine [U2, U4]. | Gap | No approved equivalent browse-only discovery contract; metadata visibility needs an explicit design rather than relaxing data permissions. |
| Both: volumes | [Commercial volumes](https://docs.databricks.com/aws/en/volumes/) govern non-tabular files; [OSS volumes](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/usage/volumes.md) register non-tabular datasets. | 2026-12-27; commercial service snapshot; OSS v0.8.0 | SeaweedFS stores objects, but no governed volume catalog object evidenced. | Iceberg namespace/table catalog MVP; no volume object commitment [U4]. | Gap | An S3 bucket is not a catalogued volume with its own grants and lifecycle. |
| Both: models | [Commercial model registry](https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/) integrates MLflow; [OSS registry](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/usage/models.md) stores registered models and versions. | 2026-12-27; commercial service snapshot, MLflow 3 documented; OSS v0.8.0 | No governed model registry evidenced. | No model registry in the reviewed catalog/engine plans [U4, U5]. | Gap | Table authorization does not supply model versions, artifact permissions or model lifecycle APIs. |
| Both: catalogued functions | [Commercial SQL/Python UDFs](https://docs.databricks.com/aws/en/udf/unity-catalog) have catalog governance; [OSS functions](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/docs/usage/functions.md) store reusable function definitions. | 2026-12-27; commercial service snapshot, Python UDF classic compute DBR 13.3 LTS+; OSS v0.8.0 | Trino policy expressions are not a platform function registry. | Typed policy expressions; arbitrary UDFs/user extensions outside first engine slice [U2, U5]. | Gap | Governed user functions require execution isolation and separate lifecycle/permission semantics. |

## Federation and system tables

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Commercial-only verified: metastore/catalog federation | [Catalog federation](https://docs.databricks.com/aws/en/query-federation/catalog-federation) exposes external Hive/Glue and other catalogs through foreign catalogs, accessing object storage with UC governance. Authorized paths constrain Hive locations. | 2026-12-27; service snapshot | Interim Trino connectors are not a unified foreign-catalog import/governance service. | Owned Iceberg REST catalog, not external metastore federation [U4]; E4 defers engine federation [U5]. | Gap | Multi-site replicas are also not catalog federation. No UC OSS federation equivalent verified. |
| Commercial-only verified: query federation | [Query federation](https://docs.databricks.com/aws/en/query-federation/database-federation) provides read-only foreign catalogs and remote JDBC pushdown, including other Databricks systems. | 2026-12-27; service snapshot; DBR 13.3 LTS+ or pro/serverless SQL warehouse 2023.40+ | Trino is retained; actual required connector coverage must come from J0 [U5]. | E4: Iceberg only in MVP; inventory-proven federation blockers prevent Trino retirement unless explicitly retired [U5]. | Gap | Keeping Trino temporarily is not delivery of federation in the replacement or UC-like foreign-catalog management. OSS equivalent unverified. |
| Commercial-only verified: system tables | [System catalog](https://docs.databricks.com/aws/en/admin/system-tables/) exposes operational datasets including billing, compute, audit and table/column lineage with dataset-specific visibility and retention. | 2026-12-27; service snapshot; audit Public Preview, table-specific status varies | Component metrics/logs and authz audit; no equivalent analytical `system` catalog evidenced. | OpenTelemetry and audit export proposals, not hosted operational SQL tables [U2, U3]. | Gap | Signals and export are necessary inputs, not a unified historical SQL analytics service. OSS equivalent unverified. |

## Unverified / excluded claims

- OSS v0.8.0 equivalence for governed tags/ABAC, native row filters and column
  masks, automatic column lineage, Delta Sharing integration, indexed search,
  foreign-catalog federation and commercial system tables. The tagged API and
  docs reviewed do not establish these; omission is not proof of absence.
- Commercial cloud/region/edition availability beyond the AWS pages cited,
  customer-specific entitlements and preview access. No cross-cloud parity claim.
- Relative latency, revocation speed, security strength, cost or HA superiority.
  No comparative runtime tests were run. Our historic fresh-decision bounds do
  not revoke issued keys or establish running-query revocation guarantees.

## Sources

Primary competitor sources are linked in every row. Additional version anchors:

- [OSS v0.8.0 release notes](https://github.com/unitycatalog/unitycatalog/releases/tag/v0.8.0),
  [tagged REST schema](https://github.com/unitycatalog/unitycatalog/blob/v0.8.0/api/all.yaml),
  and [current OSS documentation](https://unitycatalog.io/docs/). Current website
  content was used for navigation, not as proof of v0.8.0 features.
- Commercial source revision is the service documentation snapshot checked
  2026-12-27. Most cited pages display 2026-12-23 updates; credential-vending
  reference displays 2026-11-06. The sharing entry redirects to OpenSharing;
  the requested Delta Sharing name is retained for traceability.

Datopsis sources read on 2026-12-27 (planning evidence, not new qualification):

- **U1:** platform main `d9a3d66c3957343fb93ad0d815c5cb9059b24ce4`:
  [architecture](https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/ARCHITECTURE.md),
  [decisions](https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/DECISIONS.md).
- **U2:** [contract PR #3](https://github.com/datopsis/datopsis-platform/pull/3),
  reviewed at `870cbe20d7f857d750001e398b228f39e6cf76b7`: Decision API v1,
  audit-event v1 and contracts index. `docs/contracts/` is not on the reviewed
  main; these remain draft contracts. Cache/hash-mask decisions are additionally
  recorded by [open PR #20](https://github.com/datopsis/datopsis-platform/pull/20).
- **U3:** open platform docs PRs read:
  [#8 guide](https://github.com/datopsis/datopsis-platform/pull/8),
  [#9 security](https://github.com/datopsis/datopsis-platform/pull/9),
  [#10 upgrades](https://github.com/datopsis/datopsis-platform/pull/10),
  [#11 query flow](https://github.com/datopsis/datopsis-platform/pull/11),
  [#12 threats](https://github.com/datopsis/datopsis-platform/pull/12),
  [#13 governance](https://github.com/datopsis/datopsis-platform/pull/13),
  [#14 qualification](https://github.com/datopsis/datopsis-platform/pull/14),
  [#15 support](https://github.com/datopsis/datopsis-platform/pull/15),
  [#16 compliance](https://github.com/datopsis/datopsis-platform/pull/16),
  [#17 operations](https://github.com/datopsis/datopsis-platform/pull/17),
  [#18 glossary](https://github.com/datopsis/datopsis-platform/pull/18),
  [#19 deployment profiles](https://github.com/datopsis/datopsis-platform/pull/19).
  Also main's [HA](../HIGH-AVAILABILITY.md), [multi-site](../MULTI-SITE.md)
  and [engine topology](../ENGINE-TOPOLOGY.md). These propose production shapes;
  no HA/distributed/residency support is inferred.
- **U4:** [catalog plan PR #2](https://github.com/datopsis/datopsis-catalog/pull/2),
  reviewed at `6c4d0ab651d0b713fca167dd0389213016cecaff`: draft plan,
  interim client limitations, issuance ledger, OpenLineage and cutover gates.
- **U5:** engine main `b643872ca770e7fb213f54d9ae949200043fc8b4`:
  [plan](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/PLAN.md),
  [decisions E1–E8](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md).

## Owner decisions

These are recommendations, not approvals or scope retirements. There are no
**Won't** rows; unplanned features remain visible gaps.

1. Which discovery experience is required beyond filtered lists? Recommend
   inventorying search, browse-only metadata and stewardship needs before
   approving a UI or widening metadata disclosure.
2. What lineage is required for initial governance acceptance? Recommend retaining
   the catalog OpenLineage plan while separately specifying query/column lineage,
   impact analysis and consumers; do not call access-grant events query lineage.
3. Is external sharing required? Recommend a recipient/authentication/revocation
   requirements document before choosing Delta Sharing/OpenSharing integration;
   keep direct-key and protected-result paths distinct.
4. Are volumes, models and user functions required in the first product scope?
   Recommend deferring implementation until actual workloads justify their new
   authorization, lifecycle and execution boundaries. This is not a permanent exclusion.
5. Which federation and operational SQL datasets block cutover? Recommend using
   J0 for federation and a concrete audit/operations query inventory for system-table
   requirements; retain Trino where E4/E5 require it and qualify replacements first.
