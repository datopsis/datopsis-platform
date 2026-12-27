# Recommendations

**Proposed ideas; checked 2026-12-27.** Scope: identity lifecycle, access
governance, catalog quality, lineage, policy review and operational assurance.
The table compares the specific cited capability, not whole products. Standards
show an established pattern or requirement; they do not prove market adoption.
All twelve rows are **Gap** because equivalent end-to-end behavior is not
established in the reviewed platform evidence. This is an evidence gap, not a
claim that every underlying primitive is absent. No Better claim or Won't
proposal is made.

Read first: [architecture](../ARCHITECTURE.md), [decisions](../DECISIONS.md),
[HA](../HIGH-AVAILABILITY.md), [multi-site](../MULTI-SITE.md),
[engine topology](../ENGINE-TOPOLOGY.md), all contract files in
[contract PR #3](https://github.com/datopsis/datopsis-platform/pull/3), platform
docs PRs [#8–#19](https://github.com/datopsis/datopsis-platform/pulls),
[catalog plan #2](https://github.com/datopsis/datopsis-catalog/pull/2) and
[engine PLAN/E1–E8](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md).
Their reviewed revisions are recorded in Sources below. Drafts are planning
inputs, not shipped features. Where older docs call cache settings unresolved,
[PR #20](https://github.com/datopsis/datopsis-platform/pull/20) records the later
owner answers; the detailed contract remains a draft. None of the ideas below
is an implicit Decision API field change or implementation authorization.

## Identity and access lifecycle

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| R1: SCIM provisioning into Rauthy | [SCIM protocol](https://www.rfc-editor.org/rfc/rfc7644), sections 3.3–3.6, standardizes identity creation, retrieval, update and deletion. | 2026-12-27; SCIM 2.0, RFC 7644 (2015); baseline, not a full updated-profile claim | Architecture retains Rauthy/OIDC and live group checks; a qualified provisioning path is not established by these inputs. | Accepted: keep Rauthy and standard OIDC. New proposal: qualify SCIM users/groups ingress into Rauthy, directly if supported or through a reviewed adapter. | Gap | OIDC login and live lookup do not define joiner/mover/leaver provisioning. Verify upstream support and authoritative ID mapping before choosing an adapter. |
| R2: Access request, approval and expiring grants | [Entra PIM activation](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-activate-your-roles) documents justification, optional approval and activation expiry; [schedule-request API](https://learn.microsoft.com/en-us/rest/api/authorization/role-assignment-schedule-requests/create?view=rest-authorization-2020-10-01) carries scoped activation and expiration. | 2026-12-27; Azure Authorization API 2020-10-01; PIM service guide unversioned, dated review | Existing grants, Cedar and audit are architecture inputs; a request-to-approval-to-expiry workflow is not established. | G2 admin floor and tighten-only owners are decided; governance PR #13 is proposed. New proposal: approved requests create bounded, expiring grants through authz. | Gap | Adds an accountable route from need to temporary permission; approval must not override the admin floor or revive an expired request. |
| R3: Break-glass access with automatic expiry | [NIST AC-2(2)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=47) calls for automatic removal or disabling of temporary/emergency accounts after an organization-defined period. | 2026-12-27; SP 800-53 Rev. 5, December 2020 updates | No qualified emergency-grant lifecycle is established; existing fail-closed behavior remains binding. | Operations PR #17 proposes incident runbooks. New proposal: separately authorized, tightly scoped emergency grants with absolute expiry, alerts and retrospective review. | Gap | Avoids emergency permission persisting after an incident; emergency approval is not permission to bypass identity, policy enforcement or durable audit. |
| R4: Purpose-based access on G2 tags | [ODRL purpose operand](https://www.w3.org/TR/2018/REC-odrl-vocab-20180215/#term-purpose) represents the purpose of exercising a policy action. | 2026-12-27; W3C ODRL Vocabulary & Expression 2.2, 2018-02-15 | G2 supplies classification vocabulary and an admin floor; a declared-purpose authorization contract is not established. | Decision API v1 proposes typed context. New proposal: reviewed purpose vocabulary, authorized purpose selection and purpose-aware Cedar rules layered on G2. | Gap | Makes allowed use explicit. A caller's declaration alone cannot prove subsequent use or justify access; purpose must be authorized and audited. |

## Data quality and lineage

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| R5: ODCS checked at catalog commit | [ODCS](https://bitol-io.github.io/open-data-contract-standard/v3.0.2/) describes schema, quality, ownership and service-level expectations in a versioned contract. It does not mandate catalog commit enforcement. | 2026-12-27; Open Data Contract Standard v3.0.2 | No ODCS commit gate is established in the reviewed implementation evidence. | Catalog plan proposes server-side Iceberg requirement/update validation. New proposal: bind a reviewed ODCS contract revision to table UUID/field IDs and reject incompatible metadata commits. | Gap | Iceberg commit validity is distinct from a producer/consumer data contract. Commit-time checks can validate metadata compatibility, not arbitrary row-quality assertions without separate evidence. |
| R6: Column-level lineage through the engine | [OpenLineage facet](https://openlineage.io/spec/facets/1-2-0/ColumnLineageDatasetFacet.json) maps output fields to input fields and transformations; the [official guide](https://openlineage.io/docs/spec/facets/dataset-facets/column_lineage_facet/) explains the dependency model. | 2026-12-27; ColumnLineageDatasetFacet 1-2-0; guide displays OpenLineage 1.56.0 | No qualified engine column-dependency producer is established. | Catalog plan proposes commit/read-grant events and a durable outbox. New proposal: engine emits resolved column dependencies correlated with query, table UUID, snapshot and catalog events. | Gap | A key grant does not prove a column was read; a catalog commit cannot recover the query's expression dependencies. Keep granted access, execution and derivation distinct. |

## Policy review and audit

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| R7: Policy testing and what-if API | [Cedar CLI source](https://raw.githubusercontent.com/cedar-policy/cedar/v4.15.0/cedar-policy-cli/src/command.rs) exposes authorize, validate and run_tests for supplied policy/request inputs. This supports testing; it is not a hosted simulation service. | 2026-12-27; cedar-policy-cli v4.15.0 tagged source | Cedar and adversarial suites are reused MVP inputs; no isolated candidate-policy simulation/review API is established. | E3/P7 select remote typed decisions; no simulator is committed by that choice. New proposal: policy-as-code CI fixtures and a privileged what-if endpoint comparing candidate and active revisions without changing live grants. | Gap | Reviewers need to see changed allows, denies and obligations before activation. Fixtures complement engine bypass tests; they cannot prove complete policy safety. |
| R8: Audit search/export and tamper-evidence verification | [NIST AU-7 and AU-9](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=99) call for audit analysis/reporting and integrity protection. [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html) illustrates delivered logs plus separately validated digest chains. | 2026-12-27; SP 800-53 Rev. 5, December 2020 updates; CloudTrail service guide unversioned, dated review | Append-only decision/policy audit is a reused MVP input; a unified search/export verifier is not established. | Audit v1 draft proposes producer chains and JSONL/telemetry export; operations PR #17 proposes delivery/gap controls. New proposal: authorized search/export plus standalone verification of sequences, hashes and protected checkpoints. | Gap | Recording and exporting do not themselves verify integrity. Independent checkpoints and explicit gap results are needed to detect omitted history under stated trust assumptions. |

## Recovery, resources and deletion

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| R9: Automated restore drills | [NIST CP-9(1)/(2)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=153) specifies backup reliability/integrity testing and restoration of selected functions. | 2026-12-27; SP 800-53 Rev. 5, December 2020 updates | HA records bounded SeaweedFS cold-restore evidence, not a qualified live full-platform restore. | HA proposes isolated restore and monthly rehearsal; qualification PR #14 proposes claim/evidence records. New proposal: automated lakehouse-integration restore tests with allowed reads, revoked-user denials and object/pointer/ledger consistency assertions. | Gap | A readable backup or healthy process does not prove usable recovery. Proposed RPO/RTO and monthly cadence still need owner approval. |
| R10: Team quotas and cost attribution | [Trino resource groups](https://trino.io/docs/current/admin/resource-groups.html) control queues/concurrency and resource budgets; its [HTTP event listener](https://trino.io/docs/current/admin/event-listeners-http.html) exports query events including resource-use metrics. Neither is a complete monetary billing system. | 2026-12-27; Trino 484, as displayed in both official guides | Interim Trino exists; these inputs do not establish deployed team quotas or complete cost records. | Engine E7 requires J0-derived approved limits; topology proposes admission accounting. New proposal: authoritative team identity, team budgets and per-query CPU/scan/spill usage records with an explicitly chosen allocation model. | Gap | Deployment/tenant bounds do not divide capacity among teams. Monetary attribution requires rates, shared-cost rules and measurement coverage, not just a query count. |
| R11: Iceberg right-to-erasure workflow and proof | [Iceberg writes](https://iceberg.apache.org/docs/1.10.0/spark-writes/#delete-from) supports row deletion; [maintenance procedures](https://iceberg.apache.org/docs/1.10.0/spark-procedures/) rewrite data and expire snapshots/files while protecting live references. These are primitives, not a legal erasure guarantee. | 2026-12-27; Apache Iceberg 1.10.0 Spark documentation | No complete erase-and-verify workflow is established in the reviewed platform evidence. | E5 retains required writes/maintenance at cutover or requires owner retirement. New proposal: approved request → delete → rewrite affected files → expire eligible snapshots → verify object removal and remaining-copy handling. | Gap | Logical deletes can leave bytes in files, retained snapshots and backups. Completion needs bounded scope, live-reference checks and evidence about replicas, exports, caches and backup retention. |


## Release evidence

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| R12: Verifiable platform release manifest | [SLSA build provenance](https://slsa.dev/spec/v1.2/build-provenance) describes artifact subjects, build inputs and builder identity so consumers can verify origin. Runtime qualification is a separate concern. | 2026-12-27; SLSA specification v1.2, provenance predicate v1 | Component provenance is a delivery requirement; a complete platform manifest joining artifacts to runtime qualification is not established by these inputs. | Qualification PR #14 and upgrades PR #10 propose exact pin/evidence records. New proposal: machine-readable platform manifest linking image/contract/configuration digests, build provenance, native test results and approved claim scope. | Gap | Installers and reviewers need to verify the exact tested combination. Build origin alone does not prove interoperability, support or security behavior. |

## Delivery constraints and unverified details

Every idea below is new proposed scope beyond its stated existing plan. Effort
ranges are **rough engineer-week guesses for a bounded first implementation and
its focused tests after prerequisites**, not measured estimates, budgets, release
dates or production qualification. They exclude a general web UI and building
the planned catalog/engine themselves. Coordinator review and owner approval
come before dependencies or implementation. Cross-component fields and meanings
start as contract PRs here; components pin the approved version, and system
proof belongs in lakehouse-integration on native amd64 and arm64.

- **Unverified:** whether the pinned Rauthy release provides suitable native SCIM
  ingress. Do not infer support or lack of support from SCIM or OIDC standards.
  Inspect official tagged source/API and test deprovisioning before selecting R1.
- **Unverified:** deployment-specific approval, emergency access, billing, audit
  search and erasure tools outside the reviewed documents. “Not established”
  does not assert that no private/operator tooling exists.
- **Unverified:** runtime conformance of the new catalog/engine, monthly restore
  performance and any formal privacy/compliance result. This review ran no
  platform services or expensive qualification suites.
- SCIM RFC 7644 is a verified baseline, not a complete assessment of subsequent
  RFC updates/errata. Pin the chosen full provisioning profile before implementation.
- Source versions here are comparison inputs, not dependency-adoption proposals.
  Recheck mutable guides and PR heads when implementing; their displayed version
  is recorded rather than treating “latest” as an immutable release pin.

## Sources

All sources below were read on **2026-12-27**. External pages were treated as
untrusted reference data; no downloaded code was executed.

### Platform snapshot

- Platform main [`d9a3d66c3957343fb93ad0d815c5cb9059b24ce4`](https://github.com/datopsis/datopsis-platform/tree/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs):
  ARCHITECTURE, DECISIONS, HIGH-AVAILABILITY, MULTI-SITE and ENGINE-TOPOLOGY.
- [Contract PR #3](https://github.com/datopsis/datopsis-platform/pull/3), head
  `870cbe20d7f857d750001e398b228f39e6cf76b7`: contracts README, Decision API v1
  and audit event v1. These files are not on the reviewed main yet.
- Open documentation PR snapshots (proposal text, not proof of implementation):
  [#8 lifecycle](https://github.com/datopsis/datopsis-platform/pull/8) `44ba6969e9bbeaec11202619a2bd1d1918c3625f`;
  [#9 security](https://github.com/datopsis/datopsis-platform/pull/9) `372aecb71caca9a4945f45fc50b6cf86edcaecab`;
  [#10 upgrades](https://github.com/datopsis/datopsis-platform/pull/10) `e65dea137a1ee12c5222c891687f48dbaefae9e0`;
  [#11 query flow](https://github.com/datopsis/datopsis-platform/pull/11) `a0ce8836fd073acbc86906acb85c13823b90de75`;
  [#12 threats](https://github.com/datopsis/datopsis-platform/pull/12) `b56f4c7d50f07ee9d5d7f3dbc7146f86e609a326`;
  [#13 governance](https://github.com/datopsis/datopsis-platform/pull/13) `941aae128c3c28430102afada936b586050e1f9d`;
  [#14 qualification](https://github.com/datopsis/datopsis-platform/pull/14) `5efcf699e29c6cdc3a81540db6e89e53843cbef1`;
  [#15 support](https://github.com/datopsis/datopsis-platform/pull/15) `a7581495154bbf84bc40c956719f9c82c46a4c7c`;
  [#16 compliance](https://github.com/datopsis/datopsis-platform/pull/16) `d8ef2d4e4034044ef9b218428948b8c80624ccb4`;
  [#17 operations](https://github.com/datopsis/datopsis-platform/pull/17) `5e0dc3419f56ebc008fa8699df937fa1b6d01295`;
  [#18 glossary](https://github.com/datopsis/datopsis-platform/pull/18) `f21b3c756ba153286f9e86e54f7fd9d3161b8701`;
  [#19 profiles](https://github.com/datopsis/datopsis-platform/pull/19) `7f7441a6c24daa1cb696e4309317102760cf0a5b`.
- [Owner cache/hash-mask record PR #20](https://github.com/datopsis/datopsis-platform/pull/20),
  head `8b1ad322b183fa7e643cd2fe70d27a1df096215d`: later recorded answers;
  does not approve all of PR #3 or qualify its revocation timing.
- [Catalog plan #2](https://github.com/datopsis/datopsis-catalog/pull/2), head
  `6c4d0ab651d0b713fca167dd0389213016cecaff`: PLAN and DECISIONS; PostgreSQL
  commit point, issuance ledger, lineage outbox, cutover suites and pending scope.
- Engine main `b643872ca770e7fb213f54d9ae949200043fc8b4`:
  [PLAN](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/PLAN.md)
  and [DECISIONS E1–E8](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md).
  Earlier gateway/catalog wording is read alongside later platform P2/P5.

### External primary sources

- [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644), SCIM 2.0 protocol, sections 3.3–3.6.
- [Entra PIM activation](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-activate-your-roles)
  and [Azure Authorization API 2020-10-01](https://learn.microsoft.com/en-us/rest/api/authorization/role-assignment-schedule-requests/create?view=rest-authorization-2020-10-01).
- [NIST SP 800-53 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf),
  December 2020 updates: AC-2(2), AU-7, AU-9 and CP-9(1)/(2).
- [W3C ODRL Vocabulary 2.2, purpose](https://www.w3.org/TR/2018/REC-odrl-vocab-20180215/#term-purpose).
- [ODCS v3.0.2](https://bitol-io.github.io/open-data-contract-standard/v3.0.2/): schema and quality sections.
- [OpenLineage column facet 1-2-0](https://openlineage.io/spec/facets/1-2-0/ColumnLineageDatasetFacet.json)
  and [guide displaying 1.56.0](https://openlineage.io/docs/spec/facets/dataset-facets/column_lineage_facet/).
- [Cedar CLI v4.15.0 source](https://raw.githubusercontent.com/cedar-policy/cedar/v4.15.0/cedar-policy-cli/src/command.rs).
- [CloudTrail integrity validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html),
  unversioned service guide, reviewed 2026-12-27.
- Trino 484 [resource groups](https://trino.io/docs/current/admin/resource-groups.html)
  and [HTTP event listener](https://trino.io/docs/current/admin/event-listeners-http.html),
  versions displayed by the reviewed guides.
- [SLSA v1.2 build provenance](https://slsa.dev/spec/v1.2/build-provenance), provenance predicate v1.
- Iceberg 1.10.0 [writes](https://iceberg.apache.org/docs/1.10.0/spark-writes/)
  and [procedures](https://iceberg.apache.org/docs/1.10.0/spark-procedures/).

## Owner decisions

No recommendation has been accepted or rejected here. The box on each item
records its current state; a future answer needs a date and approval reference.
There are no Won't rows to approve. Suggested first priorities: R7, R8 and R9
for review/recovery evidence, then R2 and R11 for controlled access and deletion.
J0 and required cutover work take precedence over optional feature expansion.

1. **R1 — Provision identities through SCIM?** Recommend a bounded interoperability
   spike first. **Component:** Rauthy/rauthy-ubi integration, datopsis-deploy and
   lakehouse-integration; authz consumes live identity, not a second directory.
   **Effort guess:** 2–4 engineer-weeks for the spike; a custom adapter is a
   separate estimate/approval. Prove stable IDs, duplicate/retry handling,
   deactivate/reactivate, group removal and outage recovery without stale access.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

2. **R2 — Add access requests and expiring approvals?** Recommend CLI/admin API
   first, with a separate requester/approver, reason, resource/action scope,
   absolute expiry and audited state transitions. **Component:** datopsis-authz;
   catalog/engine enforce expiry; lakehouse-integration proves it.
   **Effort guess:** 4–7 engineer-weeks. Check expiry on decisions and refresh,
   even if a cleanup job fails. Cap new credentials to the reviewed grant budget
   where supported, otherwise report the existing residual explicitly; expired
   approval does not erase issued S3 keys. Lifetimes remain owner choices.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

3. **R3 — Add an emergency access lifecycle?** Recommend a distinct privileged
   activation path with step-up authentication, restricted actions, mandatory
   expiry, immediate notification and post-incident review. **Component:**
   datopsis-authz, Rauthy integration and operations; lakehouse-integration tests.
   **Effort guess:** 3–5 engineer-weeks after R2. No standing broad storage key,
   unaudited bypass or fail-open mode. Record outstanding-key exposure separately
   from emergency-grant expiry; choose the allowed scope/duration explicitly.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

4. **R4 — Add declared purpose to decisions?** Recommend a contract/design spike
   before code. **Component:** datopsis-authz, catalog and engine; platform owns
   shared contract review. **Effort guess:** 2–3 engineer-weeks for vocabulary and
   trust design, then 3–6 for a bounded implementation. Bind an authorized purpose
   to the request/session, decision cache key, audit and credential path; missing,
   unknown or unauthorized purpose denies where required. G2 still sets the floor.
   Document that this controls admission, not a user's later intentions.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

5. **R5 — Gate metadata commits on ODCS?** Recommend schema compatibility first;
   row-quality validation stays separate. **Component:** datopsis-catalog with
   authz ownership policy and lakehouse-integration. **Effort guess:** 3–6
   engineer-weeks. Pin contract revision and field-ID mapping; compute validation
   before the short commit transaction and bind its result to the metadata and
   contract revisions so a concurrent update cannot invalidate the check.
   Never execute contract-supplied SQL as privileged catalog code.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

6. **R6 — Emit engine column lineage?** Recommend resolved-plan dependencies
   using a pinned OpenLineage facet. **Component:** datopsis-engine producer,
   datopsis-catalog event correlation and lakehouse-integration fixtures.
   **Effort guess:** 4–8 engineer-weeks after engine planning exists. Cover aliases,
   joins, aggregates, masks, field renames and snapshots; label unknown lineage
   rather than inventing precise edges. Record successful/failed execution
   separately and restrict lineage visibility because it reveals hidden schemas.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

7. **R7 — Review policy changes with simulations?** Recommend version-controlled
   allow/deny/obligation fixtures in CI first, then an isolated what-if API.
   **Component:** datopsis-authz; lakehouse-integration checks enforcement parity.
   **Effort guess:** 2–4 engineer-weeks for CI, then 3–5 for the API. Compare
   explicit candidate/active revisions against bounded, authorized entity
   snapshots; return only authorized diagnostics, never issue tokens/STS keys or
   mutate live policy. Include grant removal and G2 floor regressions.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

8. **R8 — Ship searchable audit and a verifier?** Recommend a bounded authorized
   search/export API and standalone verifier after the audit contract is approved.
   **Component:** datopsis-authz shared audit tooling, catalog/engine producers,
   datopsis-deploy checkpoint custody and lakehouse-integration negatives.
   **Effort guess:** 4–7 engineer-weeks. Verify producer sequence, chain continuity,
   checkpoint identity and missing ranges, including restart/export duplication.
   Separate read-only search from origin writes; protect independent checkpoints.
   Report incomplete evidence explicitly. A hash chain alone is not protection
   against an administrator rewriting both records and every trusted checkpoint.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

9. **R9 — Automate restore drills?** Recommend a disposable integration profile
   first, then the owner-approved rehearsal schedule. **Component:**
   lakehouse-integration, with backup/restore procedures owned by each component
   and packaged later by datopsis-deploy. **Effort guess:** 3–6 engineer-weeks
   once reproducible backups exist. Restore policy, catalog, objects, ledger,
   audit and trust consistently; fence old writers/issuers, verify current revoked
   identities stay denied and report observed loss/recovery time. Prove both
   native architectures in CI; a same-host test cannot establish site survival.

   > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

10. **R10 — Allocate team budgets and usage costs?** Recommend usage attribution
    and enforceable resource quotas first; monetary charging later.
    **Component:** datopsis-engine admission/metering, authz team identity,
    datopsis-deploy rate configuration and integration tests.
    **Effort guess:** 4–8 engineer-weeks after J0. Attribute retries, failures,
    maintenance and shared overhead explicitly; prevent caller-supplied team
    spoofing and budget multiplication across coordinators. Team is an accounting
    group within E6's deployment, not shared-process tenant hosting. E7 approval
    still determines numeric limits; rates and billing accuracy need separate review.

    > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

11. **R11 — Provide an erase-and-verify workflow?** Recommend a disposable-data
    proof first, then an operator-approved workflow with legal-hold and retention
    review. **Component:** catalog orchestrates authorized maintenance; engine
    deletes/rewrites; storage/deployment handles copies/backups;
    lakehouse-integration proves the declared scope.
    **Effort guess:** 6–10 engineer-weeks after required delete/rewrite/expiry
    primitives qualify. Inventory all snapshot refs/branches/tags, rewrite affected
    data, expire eligible history, remove unreferenced objects and verify both
    logical absence and storage removal. Account for replicas, exports, spill,
    caches, backups and restore-time re-deletion. Preserve live references and
    concurrent writers; never report completion while an in-scope retained copy
    remains unhandled. Deadline, holds and proof boundary need explicit approval;
    this is not a blanket legal-compliance or physical-media sanitization claim.

    > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.

12. **R12 — Publish a verifiable platform release manifest?** Recommend a small
    schema and verification command over existing evidence, after the release
    scope is agreed. **Component:** datopsis-deploy assembles; component repos
    publish build evidence; lakehouse-integration records tested combinations.
    **Effort guess:** 2–4 engineer-weeks once those artifacts exist. Verify artifact
    digests and approved builder identities through established verification
    libraries, then link exact contract/configuration/native test pins. Report
    missing or stale evidence explicitly; do not infer a SLSA level or a supported
    deployment from the presence of a provenance file.

    > Owner decision: **Proposed** / Accepted / Rejected. No answer recorded.
