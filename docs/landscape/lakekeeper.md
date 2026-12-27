# Lakekeeper OSS and Lakekeeper Plus

Checked **2026-12-27**: Lakekeeper's official release notes, versioned
`docs.lakekeeper.io/docs/0.15.x/` documentation and tagged event source. Latest
published releases checked: [OSS v0.15.3][oss-release] and [Plus v0.15.3][plus-release],
both dated 2026-12-11. Plus's notes explicitly say its 0.15.3 is based on
**OSS 0.15.2**; equal edition version numbers do not establish identical builds.
Datopsis's interim baseline is Lakekeeper **0.15.3**, not Lakekeeper Plus.
Scope here is authorization, storage access, administration, events and operations.
This is a documentation/source comparison, not a new runtime qualification.
Versioned documentation can change within a release line; rows identify that
evidence as **0.15.x docs** rather than claiming a patch-specific binary test.

“Us today” describes the documented evaluation stack, not a supported production
release. [P6](../DECISIONS.md) makes our custom Cedar/Lakekeeper build a test
artifact only, deleted after the replacement passes the same acceptance suites.
“Us planned” follows [architecture](../ARCHITECTURE.md), the draft
[catalog plan #2][catalog-plan] and [engine E1–E8][engine-decisions]. The concrete
[Decision API/audit v1 contract #3][contracts] is still a draft; its accepted shape
does not establish implementation. The open [cache/key decision record #20][cache]
was also checked because it updates questions described as open in older docs.

**Parity** means comparable capability at the stated scope, not API compatibility
or complete qualification. **Better** below names a specific platform extension
and its remaining proof. **Gap** includes capability lost at catalog replacement
even when upstream supplies it today. **Won't** means a proposal requiring an
explicit owner answer below; it is not a retirement decision made by this file.

## Authorization

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Object authorization / OSS OpenFGA | OSS uses [OpenFGA][openfga] for relationship-based permissions and hierarchical inheritance; it is an additional service. | 2026-12-27; OSS 0.15.x docs, baseline 0.15.3 | Cedar-backed datopsis-authz and the interim adapter/gateway evaluate object permissions; we do not use OpenFGA as our policy authority. | Catalog and engine call the same authz service through the shared client and versioned Decision API. | Parity | Comparable object/action checks, with a different policy backend. No OpenFGA API or permission-model compatibility claim. |
| Policy authorization / Plus Cedar | [Plus embeds Cedar][cedar], supports RBAC/ABAC and policies using resource properties/tags; it needs no separate policy service. OSS OpenFGA is a separate option. | 2026-12-27; Plus 0.15.x docs, latest Plus 0.15.3 | Our own Cedar model, grants, audit and Trino OPA path exist in the evaluation stack; the custom Lakekeeper adapter is not the Plus implementation. | Keep Cedar in datopsis-authz, with stable resource IDs, admin classification floor and tighten-only owner delegation. | Parity | Policy-based authorization is comparable. Separating the decision service is an architecture choice, not evidence of superior latency or security. |
| Row filters and column masks | The [authorization comparison][authorization] explicitly says neither OpenFGA nor Cedar authorizers enforce row filters or column masks inside an object. | 2026-12-27; OSS/Plus 0.15.x docs | Governed reads use the qualified Trino/OPA path only; direct table keys cannot enforce rows or masks. | E3 and draft v1 add typed, must-understand filters/masks/column denies, enforced at engine scans before user expressions; new engine qualification remains required. | Better | Concrete platform extension: return only permitted rows and masked columns through an enforcing engine, beyond catalog-level object permission. This is not a Lakekeeper catalog feature or an already-qualified datopsis-engine advantage; trusted executor code remains an assumption. |

## Credential vending and signing

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Temporary, scoped storage access | Shared storage access supports [table-scoped credentials][storage]; S3 vending uses [STS with a table policy][s3]. Read-only versus read/write access follows privileges. | 2026-12-27; OSS/Plus 0.15.x docs | SeaweedFS STS is the chosen path. Catalog plan records Trino 484 vended reads passing but vended writes blocked, and Sail 0.7.3 not consuming its vended keys. This is not full client parity. | Per-user/per-table read or read/write sessions, proposed 900 s lifetime, issuance intent/ledger and a fresh decision before return/refresh; qualify every issuance route and client before cutover. | Gap | The catalog must reproduce functioning issuance and client consumption, not just return credentials. Unexpired copied keys retain residual access; policy denial is not instant storage revocation. |
| S3 remote signing | Shared core can [authorize and sign individual S3/STACKIT requests][storage]. OSS [0.15.2 notes][oss-releases] document object-tag opt-in and refusal of copy-object requests. | 2026-12-27; OSS 0.15.2–0.15.3 notes, OSS/Plus 0.15.x docs | Disabled for the SeaweedFS isolation boundary under ARCH 5; no fallback from failed vending. | Catalog draft excludes signing entirely. | Won't | Proposal: retain the exclusion for this storage profile, not a claim that remote signing is universally unsafe. Owner decision 1 confirms the comparison's scope. |

## Projects, warehouses and administration

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Shared-instance project tenancy | Shared core has a [server/project/warehouse hierarchy][concepts] for multi-tenant setups; a single project is the recommended single-company default. | 2026-12-27; OSS/Plus 0.15.x docs | E6 restricts us to one tenant per deployment. Having upstream project objects does not qualify shared platform tenancy. | Isolated tenant deployments; shared-process hosting requires later qualification. | Won't | Proposal: do not copy shared-project tenant hosting into the MVP. This preserves E6; owner decision 2 concerns deferral, not permission to weaken isolation. |
| Warehouse and namespace organization | [Projects contain multiple warehouses][concepts], each with its own storage profile/location; warehouses contain nested namespaces. Distinct warehouse locations avoid credential leakage. | 2026-12-27; OSS/Plus 0.15.x docs | Interim catalog supplies these objects. Their availability is distinct from qualifying every multi-warehouse client combination. | Draft catalog provisions warehouses from reviewed configuration and supports namespace/table APIs with stable UUIDs and disjoint roots. | Parity | Retain logical warehouse/namespace organization within a single tenant. New implementation and migration evidence still gate replacement. |
| Management API | Shared core exposes a [separate management API][concepts] for non-Iceberg entities and permissions, alongside the catalog API. Plus adds Cedar policy/schema administration through its [documented interface][cedar]. | 2026-12-27; OSS/Plus 0.15.x docs | Test harness uses Lakekeeper bootstrap, warehouse, whoami and role management endpoints. | Catalog draft omits Lakekeeper's API in favor of static warehouse configuration/admin CLI; authz owns users/grants. Provisioning choice remains an open catalog-plan decision. | Gap | Standard Iceberg REST does not replace bootstrap, roles or warehouse lifecycle automation. Define a reviewed replacement for harness/operator workflows; no management API compatibility is promised. |

## Events and hooks

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Change events / CloudEvents | OSS [tagged publisher][publisher] converts domain changes to CloudEvents; shared-core [configuration][configuration] exposes NATS, Kafka and optional event logging. | 2026-12-27; OSS v0.15.3 source; OSS/Plus 0.15.x docs | Upstream mechanism exists in the interim baseline. Platform sink configuration/delivery evidence was not established by the reviewed plans. | Draft catalog replaces streaming with a transactional OpenLineage outbox and at-least-once HTTPS delivery; lineage contract still needs review/pinning. | Gap | OpenLineage is not CloudEvents wire compatibility or a Kafka/NATS replacement. Inventory consumers and required change coverage before cutover; no exactly-once or durable upstream delivery claim is inferred here. |
| In-process listeners and veto hooks | Shared-core [extension documentation][customize] offers typed event listeners and contract-verification hooks that can veto changes. The OSS [v0.15.3 dispatcher][dispatcher] defines the listener extension. | 2026-12-27; OSS v0.15.3 source; OSS/Plus 0.15.x docs | Our custom authorizer is the interim integration; reviewed sources do not establish a deployed general data-contract hook integration. | Own the Rust catalog and its enforcement path. No compatible listener/plugin or external data-contract veto interface is specified in the MVP plan. | Gap | Mandatory authz checks do not substitute for data-contract validation. Capture any real veto/integration requirements separately; P1 rules out carrying our code inside upstream servers as the product design. |

## Availability and storage

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| HA catalog deployment | Shared-core [production checklist][production] recommends multiple instances on different nodes, external HA PostgreSQL, backups and reverse-proxy failover; database-dependent health is available. OpenFGA adds its own dependency when selected. | 2026-12-27; OSS/Plus 0.15.x docs | No end-to-end physical-host HA qualification is established in platform docs. Same-host process/storage tests and a health endpoint do not prove it. | [HA](../HIGH-AVAILABILITY.md) proposes stateless catalog replicas plus durable pointer/ledger/audit state, fenced DB promotion and redundant storage/STS/ingress. Counts and RPO/RTO need owner approval and evidence. | Gap | The target follows the usual replica/external-state pattern but remains unqualified. Include identity/authz, storage and credential refresh; [multi-site](../MULTI-SITE.md) and [engine topology](../ENGINE-TOPOLOGY.md) remain proposals, not extra HA guarantees. |
| S3-compatible storage | Shared core supports [AWS and S3-compatible services][s3], including endpoint configuration; vending requires the provider's STS support. | 2026-12-27; OSS/Plus 0.15.x docs | SeaweedFS supplies the platform's S3/STS path at the documented evaluation pins. | Keep SeaweedFS and an S3-only catalog initially, qualify policy scope/expiry and client behavior. | Parity | Same protocol family for our chosen backend; not a promise of compatibility with every S3 vendor or every Lakekeeper storage setting. |
| Other storage profiles | Shared-core [storage matrix][storage] lists STACKIT (STS/signing), ADLS Gen2 (SAS), OneLake (delegated SAS) and GCS (downscoped STS); ADLS/OneLake/GCS have no remote signing. | 2026-12-27; OSS/Plus 0.15.x docs | Upstream advertises these profiles; our reviewed stack qualifies neither their platform governance nor delivery. | Catalog MVP deliberately compiles only S3 support; Azure/GCS are draft non-goals and separate STACKIT/OneLake profiles are not planned. | Gap | A narrower storage scope reduces integration surface but does not achieve multi-cloud feature parity. Keep the gap visible; no permanent retirement of a customer requirement is approved here. |

## Unverified / not scored

- Actual Plus binaries, commercial support terms, SLA and performance were not
  evaluated. Public Plus documentation is the authority for edition distinctions,
  not evidence that Datopsis ran Plus.
- Exhaustive patch-level equivalence of mutable 0.15.x documentation, every client,
  storage vendor, webhook delivery/retry ordering and deployed event sinks was not
  established. No generic HTTP webhook capability is assumed from Rust hooks.
- Neither this comparison nor docs CI establishes full Iceberg REST conformance,
  new catalog acceptance, cross-gateway STS, host/site survival or support status.
  Lakekeeper removal still requires C1–C8, T-series and Phase D equivalents on both
  native architectures plus concurrency, crash, compatibility and migration proof.

## Sources

All external sources above were checked 2026-12-27. Release notes and tagged source
anchor exact versions; the documentation links intentionally select 0.15.x.

- Releases: [OSS 0.15.3][oss-release], [OSS release history][oss-releases],
  [Plus release history][plus-release].
- Authorization: [edition/authorizer comparison][authorization],
  [OpenFGA][openfga], [Plus Cedar][cedar].
- Catalog operations: [concepts and entity hierarchy][concepts],
  [production checklist][production], [storage matrix][storage], [S3][s3].
- Integrations: [configuration][configuration], [extension points][customize],
  OSS v0.15.3 [publisher][publisher] and [dispatcher][dispatcher] source.
- Datopsis baseline: platform main `d9a3d66c3957343fb93ad0d815c5cb9059b24ce4`,
  [architecture](../ARCHITECTURE.md), [decisions](../DECISIONS.md),
  [HA](../HIGH-AVAILABILITY.md), [multi-site](../MULTI-SITE.md) and
  [engine topology](../ENGINE-TOPOLOGY.md). Catalog [PR #2][catalog-plan],
  head `6c4d0ab651d0b713fca167dd0389213016cecaff`, especially sections 2, 5–9
  and 13, supplies current client limitations and draft replacement scope.
- Contract drafts: [platform PR #3][contracts], head
  `870cbe20d7f857d750001e398b228f39e6cf76b7`; [PR #20][cache], head
  `8b1ad322b183fa7e643cd2fe70d27a1df096215d`. Do not infer approval of every
  field or timing guarantee from accepted API shape or a decision-record PR.
- Engine [plan][engine-plan] and [E1–E8][engine-decisions], main captured at
  `b643872ca770e7fb213f54d9ae949200043fc8b4`: planned engine, E3 remote typed
  authorization, E5 cutover operation parity, E6 tenant isolation, E7/J0 limits
  and E8 owner gates.
- Open platform docs reviewed as proposals: [#8 guide](https://github.com/datopsis/datopsis-platform/pull/8),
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
  [#19 profiles](https://github.com/datopsis/datopsis-platform/pull/19).
  Their recurring distinction between design, evidence and support applies here;
  their proposed targets are not new implemented capabilities.

## Owner decisions

1. **Remote signing — proposed Won't:** confirm exclusion from the catalog MVP
   for the SeaweedFS profile, consistent with existing ARCH 5. Recommendation:
   retain table-scoped STS only and no signing fallback. Any other storage profile
   needs separate isolation evidence and an explicit new decision; do not turn a
   SeaweedFS constraint into a universal judgment about upstream signing.
2. **Shared-project tenancy — proposed Won't:** confirm deferring shared-process
   multi-tenant hosting rather than copying Lakekeeper's project model into the
   MVP. Recommendation: retain E6's one tenant per deployment and require a later
   isolation/resource/operations qualification before a shared managed offer.
3. **Management gap:** approve the draft static-config/admin-CLI provisioning
   replacement, or require an audited management API before cutover?
   Recommendation: first inventory every harness/operator lifecycle operation,
   then approve the smallest complete replacement through catalog-plan review.
4. **Event/hook gaps:** which existing CloudEvents consumers or contract vetoes
   must survive replacement? Recommendation: inventory them before approving
   lineage contract scope; keep compatibility absent until explicitly specified
   and tested. An OpenLineage outbox alone does not close these gaps.
5. **Storage gap:** should any non-S3 profile block the first release?
   Recommendation: keep the proposed S3-only MVP if the workload inventory shows
   no required consumer; leave later storage requirements open rather than declare
   permanent exclusions. HA and numeric limits remain with their existing owner
   questions and J0/evidence gates.

[oss-release]: https://github.com/lakekeeper/lakekeeper/releases/tag/v0.15.3
[oss-releases]: https://github.com/lakekeeper/lakekeeper/releases
[plus-release]: https://docs.lakekeeper.io/about/enterprise-release-notes/
[authorization]: https://docs.lakekeeper.io/docs/0.15.x/authorization/
[openfga]: https://docs.lakekeeper.io/docs/0.15.x/authorization-openfga/
[cedar]: https://docs.lakekeeper.io/docs/0.15.x/authorization-cedar/
[concepts]: https://docs.lakekeeper.io/docs/0.15.x/concepts/
[storage]: https://docs.lakekeeper.io/docs/0.15.x/storage/
[s3]: https://docs.lakekeeper.io/docs/0.15.x/storage-s3/
[production]: https://docs.lakekeeper.io/docs/0.15.x/production/
[configuration]: https://docs.lakekeeper.io/docs/0.15.x/configuration/
[customize]: https://docs.lakekeeper.io/docs/0.15.x/customize/
[publisher]: https://github.com/lakekeeper/lakekeeper/blob/v0.15.3/crates/lakekeeper/src/service/events/publisher.rs
[dispatcher]: https://github.com/lakekeeper/lakekeeper/blob/v0.15.3/crates/lakekeeper/src/service/events/dispatch.rs
[catalog-plan]: https://github.com/datopsis/datopsis-catalog/pull/2
[contracts]: https://github.com/datopsis/datopsis-platform/pull/3
[cache]: https://github.com/datopsis/datopsis-platform/pull/20
[engine-plan]: https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/PLAN.md
[engine-decisions]: https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md
