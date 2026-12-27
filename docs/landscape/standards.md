# Standards landscape

Checked **2026-12-27** for the owner's 2026-12-26 landscape review. Scope:
identity, data interfaces, security/control frameworks, delivery, telemetry and
HA/DR. Each row compares a named primary-source edition with the documented
platform baseline, not with an assumed implementation. Specifications, legal
requirements, assessment frameworks and operational guidance have different
scopes; an AWS DR pattern is guidance, not a universal standard.

Read the [architecture][architecture], [decisions][decisions],
[HA proposal][ha], [multi-site proposal][sites], [engine topology][topology],
the contracts proposed in [PR #3][contracts], documentation PRs #8–#19,
[catalog plan PR #2][catalog] and [engine plan][engine] / [E1–E8][engine-decisions].
Immutable review revisions are recorded under Sources. `docs/contracts/` is
proposed in PR #3, not present on this main baseline. PR #20 additionally records
owner cache/hash-key decisions; those do not establish implementation or prove
the revocation budget. Unmerged explanatory PRs remain proposals.

**Reading the columns:** “Adopted” means documented use for the stated subset;
“Planned” distinguishes accepted direction from an unapproved proposal; “Gap”
means evidence or scope is missing in the reviewed inputs, not proof that every
component lacks the feature. “Not applicable” requires a stated boundary, not
an exemption inferred from silence. Parity is limited to the expressly named
adopted seam. A planned implementation remains Gap until qualified. Better would
require a concrete, evidenced improvement; none is asserted. No certification,
module validation, accreditation or complete standards conformance is claimed.
No Won't disposition is proposed in this review.

Versions below identify what was checked, not an automatic dependency upgrade or
a claim that the edition is the newest. Living references identify their dated
edition or retrieval snapshot explicitly. Full ISO texts were not available;
only the public scope descriptions are assessed. Recommendations in “Why” are
new proposals, not additions to approved component scope.

## Identity and access

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| OpenID Connect | [Core](https://openid.net/specs/openid-connect-core-1_0.html) layers end-user authentication and ID-token validation on OAuth; an ID token is not a resource permission. | 2026-12-27; Core 1.0, errata set 2 (2023-12-15) | Adopted identity seam: Rauthy/OIDC in the MVP; qualified external-provider scope must be named [architecture][architecture]. | Accepted: retain standard OIDC and validate issuer, audience and expiry in each service. | Parity | Protocol choice aligns. This is identity-seam parity, not an OpenID certification or a claim that arbitrary customer IdPs pass. |
| OAuth 2.0 | [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749.html) defines authorization grants, token endpoints, client roles and scopes. | 2026-12-27; RFC 6749 (2012-10) | Adopted through identity/broker paths; no complete grant/client conformance matrix reviewed [architecture][architecture]. | Accepted: short-lived workload tokens via authz's broker; catalog STS remains separate [engine][engine]. | Gap | Inventory enabled grants, clients, audiences and refresh behavior; “uses OAuth” is narrower than interoperable support for every grant. |
| OAuth security baseline | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) updates OAuth security practice, including redirect, token replay and grant restrictions. | 2026-12-27; RFC 9700 / BCP 240 (2025-01) | Gap: no platform-wide BCP mapping reviewed. | No explicit RFC 9700 adoption in reviewed plans; wrong-audience/expiry checks and rotation are planned [security][security]. | Gap | Propose a client-profile review covering PKCE, redirects, refresh-token protection and disabled obsolete grants before customer federation. |
| Token exchange / delegation | [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) defines the token-exchange grant, subject/actor tokens, target audience/resource and delegation semantics. | 2026-12-27; RFC 8693 (2020-01) | Broker exists in the MVP description; RFC 8693 wire behavior is not established [architecture][architecture]. | Broker retained; no explicit exchange profile approved. | Gap | Refreshing an outbound token does not prove token exchange. Propose an explicit delegation/audience policy and negative tests if on-behalf-of workflows need exchange. |
| JWT access-token profile | [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068) specifies access-token claims, `at+jwt` typing and resource-server validation. | 2026-12-27; RFC 9068 (2021-10) | JWT validation is documented; RFC 9068 issuance/acceptance is not established. | Accepted: per-service verification through shared client code; no explicit RFC 9068 contract [architecture][architecture]. | Gap | Pin access-token types/claims and reject ID-token substitution; validating a signature alone does not establish this profile. |
| SCIM provisioning | [RFC 7643](https://www.rfc-editor.org/rfc/rfc7643.html) defines user/group schemas; [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644.html) defines the HTTP provisioning protocol. | 2026-12-27; SCIM 2.0, RFCs 7643/7644 (2015-09) | Gap: no SCIM endpoint or lifecycle qualification found in reviewed inputs. Live group lookup is a separate mechanism. | No SCIM commitment; Rauthy or a customer IdP remains identity authority. | Gap | Decide who owns enterprise provisioning and deprovisioning. SCIM delivery delay must not silently replace the live membership/revocation contract. |
| OpenID AuthZEN | [Authorization API](https://openid.net/specs/authorization-api-1_0.html) specifies PDP/PEP evaluation, batch evaluation, search and metadata interfaces. | 2026-12-27; Authorization API 1.0 Final (2026-01-11) | MVP internal decision shape and Trino OPA adapter; no demonstrated AuthZEN conformance [contracts][contracts]. | Accepted P7: AuthZEN-style decisions with typed must-understand obligations; PR #3 still needs final-spec reconciliation. | Gap | Draft token-shaped subjects omit the required standard subject `id`; paths, batch semantics, discovery and optional features need a documented profile/adapter. Typed obligations add enforcement semantics but do not by themselves prove compatibility. |
| WebAuthn | [W3C Recommendation](https://www.w3.org/TR/2021/REC-webauthn-2-20210408/) defines relying-party-scoped public-key credentials, challenge/origin checks and authenticator interaction. | 2026-12-27; Level 2 Recommendation (2021-04-08) | Not assessed: chosen IdP does not prove configured WebAuthn or safe account recovery. | No platform enrollment/recovery policy in reviewed plans. | Gap | Propose IdP-owned administrator authentication/recovery requirements and actual login tests. SQL clients should consume OIDC tokens rather than implement browser authentication themselves. |

## Data and client interfaces

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Iceberg REST | [Tagged OpenAPI](https://raw.githubusercontent.com/apache/iceberg/apache-iceberg-1.10.0/open-api/rest-catalog-open-api.yaml) defines config, namespace/table operations, commit requirements, errors and credential endpoints. | 2026-12-27; apache-iceberg-1.10.0, API info version 0.0.1 | Adopted interim Lakekeeper/gateway with pinned client cases; not complete REST conformance [catalog][catalog]. | Accepted own catalog direction; proposed endpoint/error profile, validated atomic commits and compatibility suite; views/scan planning excluded from draft MVP. | Gap | Pin the actual REST revision and supported operation set. The API info version does not identify the whole source revision; denied governance paths must be documented as restrictions. |
| Arrow Flight SQL | [Protocol](https://arrow.apache.org/docs/format/FlightSql.html) defines Arrow/Flight SQL commands, metadata and prepared-statement interactions. | 2026-12-27; Arrow documentation v27.0.0, Flight SQL specification | Gap: no datopsis-engine protocol implementation qualified in reviewed plan. | E2 accepted: Flight SQL plus bounded HTTP; actual-client streaming/cancellation/resource tests in spikes [engine][engine]. | Gap | Qualify required command/type/authentication behavior with real clients. Selecting Flight SQL does not provide Trino HTTP/JDBC compatibility. |
| ADBC | [API overview](https://arrow.apache.org/adbc/current/format/specification.html) and canonical [header reference](https://arrow.apache.org/adbc/25/cpp/api/adbc_8h.html) define database/connection/statement interfaces exchanging Arrow data. | 2026-12-27; docs release 25, API revision 1.1.0 | Gap: no ADBC client matrix reviewed. | Flight SQL client spike is planned; no dedicated ADBC driver commitment [engine][engine]. | Gap | Test an existing Flight SQL ADBC driver first. ADBC is a client API, not another server wire protocol or an automatic requirement to write our own driver. |
| S3 + STS scoped credentials | [S3 REST](https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html) and [AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) provide object access and temporary credentials whose session policy narrows the role's permissions. | 2026-12-27; S3 API 2006-03-01; STS API 2011-06-15 (reference published 2026-12-02) | Adopted SeaweedFS S3/STS seam in Phase D fixtures; scope/expiry evidence is bounded to those cases [catalog][catalog]. | Accepted: keep SeaweedFS; proposed catalog per-principal/table/operation sessions, ledger and refresh checks. | Parity | Parity only for temporary scoped access as documented. Not all AWS behavior: SeaweedFS has no per-session revocation; multi-gateway STS and seamless signing-key rotation remain unqualified [ha][ha]. |
| OpenLineage | [Object model](https://openlineage.io/docs/spec/object-model/) defines job/run/dataset events and extensible facets. | 2026-12-27; docs 1.56.0 | Gap: no platform lineage implementation demonstrated in reviewed inputs. | Accepted catalog lineage direction; proposed transactional outbox and at-least-once export [catalog][catalog]. | Gap | Specify schema/facet pins, stable dataset identities, event mapping, deduplication and redaction. A read credential grant is not proof of an executed read or a standard access-event type. |
| ODCS | [Definition](https://bitol-io.github.io/open-data-contract-standard/v3.1.0/) and [fundamentals](https://bitol-io.github.io/open-data-contract-standard/v3.1.0/fundamentals/) define YAML data-product contracts with versioned identity, schema, quality and service information. | 2026-12-27; Open Data Contract Standard v3.1.0 | Gap: governance tags and API contracts do not establish ODCS support. | No ODCS import/export or validation commitment [governance][governance]. | Gap | Propose an inventory-driven interchange spike. ODCS dataset promises differ from Decision API wire contracts; imported tags must never lower the admin policy floor. |

## Security, privacy and assurance

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| NIST SP 800-53 | [Control catalog](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) covers security/privacy safeguards; control selection and organizational parameters depend on the system. | 2026-12-27; Rev. 5, Dec. 2020 update; publisher notes release 5.2.0 (2025-08-27) | Adopted as an existing control input per owner; full platform applicability, assessment and exception inventory not reviewed. | Proposed scoped claim/evidence register and operator responsibility boundaries [compliance][compliance]. | Gap | Preserve existing use; map selected controls to exact component/configuration evidence and inherited responsibilities. Neither an image scan nor this comparison establishes system compliance. |
| Zero trust | [SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) removes implicit trust based on network location and separates authentication/authorization before resource access. | 2026-12-27; SP 800-207 (2020-08) | Partial alignment: central authorization, live membership and scoped keys in MVP description. | Accepted owned enforcement path; proposed per-role mTLS, deny-by-default zones and rotation [security][security]. | Gap | A private worker network is not authorization. Verify device/service identity, each resource boundary and compromised-worker assumptions; the architecture alone is not a completed zero-trust assessment. |
| FIPS 140-3 | [Standard](https://csrc.nist.gov/pubs/fips/140-3/final) defines cryptographic-module security requirements, boundaries and operating conditions. | 2026-12-27; FIPS 140-3 (2019-03-22) | Not assessed: UBI, host FIPS mode and provider names do not establish applicable module evidence. | Proposed exact module/boundary/mode evidence before any claim [compliance][compliance]. | Gap | Inventory each application's actual provider and approved operating environment, including internal links and backup tooling. No platform validation claim follows from choosing an approved algorithm. |
| CNSA 2.0 | NSA's [FAQ](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf) describes NSS algorithm selections, transition and use constraints. | 2026-12-27; FAQ v2.1, December 2024 (edition printed in PDF) | Gap: hybrid-PQ direction is not CNSA 2.0 qualification. | Existing decisions reserve optional `cnsa2` later; hop-specific negotiated evidence required [engine-decisions][engine-decisions]. | Gap | Default X25519MLKEM768 is not the FAQ's ML-KEM-1024 selection. Inventory signatures, transport and key protection separately; decide deployment applicability before implementing a strict profile. |
| SOC 2 | AICPA's [Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022) support assessment of security, availability, processing integrity, confidentiality and privacy controls within a defined service scope. | 2026-12-27; 2017 TSC, revised points of focus 2022; public description only | Gap: no organizational examination evidence reviewed. | Proposed technical evidence/claim register; managed operation later [compliance][compliance]. | Gap | Define service boundary, control owners and applicable criteria before an examination. Product tests do not establish service-organization operating effectiveness. No report or certification claimed. |
| ISO/IEC 27001 | ISO's [public description](https://www.iso.org/standard/27001) covers establishing, maintaining and continually improving an information security management system. | 2026-12-27; ISO/IEC 27001:2022, edition 3; public scope only | Gap: no organization-wide ISMS evidence reviewed. | No certification program approved; technical evidence policy proposed [compliance][compliance]. | Gap | Organization/process scope extends beyond Rust services. Obtain applicable text and define risk ownership/scope before a clause-level mapping; amendments are not assessed here. |
| CIS Benchmarks | CIS's [catalog](https://www.cisecurity.org/cis-benchmarks) provides technology-specific configuration recommendations and publishes separate product/version editions. | 2026-12-27; catalog lists RHEL 9 benchmark 3.0.1; overview/version inventory only | Gap: hardened UBI delivery is not a completed host/runtime benchmark assessment. | Hardened native images later; no explicit CIS benchmark selection [engine][engine]. | Gap | Select benchmarks for the actual host/runtime/database versions; distinguish image controls from host controls and record exceptions. Individual benchmark text/settings were not reviewed. |
| GDPR erasure | [EDPB rights guidance](https://www.edpb.europa.eu/sme/be-compliant/respect-individuals-rights_en) explains erasure grounds and exceptions under Article 17. | 2026-12-27; Regulation (EU) 2016/679, Art. 17; regulator guidance snapshot | Gap: no end-to-end subject-erasure procedure reviewed. Access denial/masking does not erase stored personal data. | E5 requires used mutations/maintenance at cutover; erasure workflow not explicitly specified [engine][engine]. | Gap | Propose subject-to-dataset discovery, authorized deletion, verification and exception handling across history, replicas, exports, spill and backups. Applicability and retention exceptions need deployment-specific review. |
| CCPA deletion | California [Civil Code §1798.105](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.105.) addresses verifiable deletion requests, downstream notification/cooperation and exceptions. | 2026-12-27; §1798.105 current official text snapshot (CCPA as amended) | Gap: no request verification, downstream deletion or completion-evidence process reviewed. | No explicit CCPA process; governance/audit proposals alone do not supply one. | Gap | Define business/service-provider responsibilities and retention exceptions. Coordinate with erasure operations without treating an append-only audit or backup retention rule as a blanket exemption. |
| Iceberg physical erasure | [Maintenance](https://iceberg.apache.org/docs/1.10.0/maintenance/) explains snapshot retention, expiration, old metadata and orphan-file cleanup; referenced files survive while snapshots need them. | 2026-12-27; Apache Iceberg 1.10.0 | Existing integration maintenance evidence is referenced by E5; no full privacy-erasure proof reviewed. | E5 preserves required delete/maintenance workloads; catalog MVP does not auto-delete orphan metadata [catalog][catalog]. | Gap | A logical DELETE is insufficient evidence of physical removal. Propose tests for rewritten data, all retained refs/snapshots, metadata, object versions/replicas and backup restoration that must not resurrect erased data. |
| Residency and international transfers | [EDPB transfer guidance](https://www.edpb.europa.eu/sme/be-compliant/international-data-transfers_en) explains GDPR Chapter V conditions for transfers outside the EEA; this is not a universal EU-only storage mandate. | 2026-12-27; Regulation (EU) 2016/679, Chapter V; regulator guidance snapshot | Gap: one tenant per deployment does not establish permitted geographic placement. | Proposed dataset/site allowlists covering data, metadata, compute/spill, backups and audit export [sites][sites]. | Gap | Enforce placement before failover/locality optimization; separately inventory remote administration and sub-processors. Residency alone does not satisfy transfer safeguards or all GDPR duties. |

## Software supply chain and packaging

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| SLSA | [Build track](https://slsa.dev/spec/v1.2/build-track-basics) distinguishes provenance, signed hosted-build provenance and hardened-build guarantees. | 2026-12-27; SLSA v1.2, Build track | Existing dependency/security gates are documented; no platform SLSA level evidence reviewed. | Proposed immutable release/evidence manifests and strict provenance in catalog delivery [catalog][catalog]. | Gap | Choose a track/level and verify builder, inputs, artifact digest and consumer policy. A signature alone does not establish a SLSA level. |
| SPDX SBOM | [SPDX](https://spdx.github.io/spdx-spec/v2.3.1/introduction/) provides a common software package/license information exchange format. | 2026-12-27; SPDX 2.3.1 | Gap: no platform-wide SBOM format/version/completeness evidence reviewed. | Proposed inventories, SBOM and provenance kept distinct from runtime control evidence [compliance][compliance]. | Gap | Define coverage of shipped OS packages, Rust crates, embedded libraries and per-architecture images; bind inventories to digests and distribution notices. A schema-valid SBOM can still omit shipped components. |
| CycloneDX SBOM | [JSON schema](https://cyclonedx.org/docs/1.6/json/) describes versioned BOMs, components and dependency/security information. | 2026-12-27; CycloneDX 1.6 / ECMA-424 first edition | Gap: no cross-component CycloneDX deliverable established in reviewed inputs. | No format choice approved. | Gap | Pick a primary interchange format from consumer needs and prove mappings if both SPDX and CycloneDX are emitted. Do not require duplicate pipelines without a use case. |
| Sigstore / cosign | [Tagged cosign documentation](https://raw.githubusercontent.com/sigstore/cosign/v3.0.2/README.md) describes artifact signing and verification using an expected key or certificate identity/issuer, including offline bundles. | 2026-12-27; cosign v3.0.2 | Gap: exact assembled-platform signature verification policy not established. | Proposed immutable image pins and provenance gates [upgrades][upgrades]; no new signer service approved. | Gap | Require expected signer/workflow identity and digest binding at consumption. Specify air-gapped trust/bundle distribution; merely finding any valid signature is insufficient release authorization. |
| OpenSSF Scorecard | [Tagged checks](https://raw.githubusercontent.com/ossf/scorecard/v5.2.1/docs/checks.md) assess repository practices such as review, protected branches, pinned dependencies and token permissions. | 2026-12-27; Scorecard v5.2.1 | Protected-main/check/attribution rules exist; no platform Scorecard result reviewed. | No explicit Scorecard adoption; existing gates remain. | Gap | Propose advisory results with dated per-check findings first. Aggregate scores neither replace dependency review nor prove runtime security. |
| OCI images | [Image spec](https://raw.githubusercontent.com/opencontainers/image-spec/v1.1.1/spec.md) defines manifests, optional indexes, layers and configuration for interoperable image artifacts. | 2026-12-27; OCI Image Specification v1.1.1 | Existing component images; no assembled-platform image-spec conformance record reviewed. | Accepted native amd64/arm64 hardened rootless UBI delivery later; immutable pins [engine][engine]. | Gap | Validate manifests/index platform selection, digests and signatures for each architecture. OCI image format does not establish runtime hardening or vendor support. |

## Observability

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| OpenTelemetry | [Specification](https://opentelemetry.io/docs/specs/otel/) defines telemetry APIs/SDK behavior and data/protocol interfaces for traces, metrics and logs. | 2026-12-27; specification 1.64.0 | Gap: platform-wide telemetry explicitly listed as missing in architecture. | Accepted direction; proposed bounded authenticated collectors, redaction, cardinality limits and export [operations][operations]. | Gap | Pin signal/semantic-convention/OTLP versions and test cross-service correlation/backpressure. Optional sampled traces must not replace mandatory durable audit. |
| W3C Trace Context | [Recommendation](https://www.w3.org/TR/2021/REC-trace-context-1-20211123/) specifies `traceparent` and `tracestate` interoperability and privacy/security considerations. | 2026-12-27; Trace Context Level 1 Recommendation (2021-11-23) | Gap: no end-to-end propagation evidence reviewed. | Draft audit correlation and Decision API context; operational proposal treats context as correlation only [contracts][contracts]. | Gap | Test HTTP and Flight/gRPC propagation, malformed input and trust-boundary handling. Draft `trace_parent` JSON is not evidence of standard header propagation; trace IDs never authorize access. |

## High availability and disaster recovery

These comparisons concern **platform** recovery, including identity, policy,
ledger, audit, metadata and referenced objects. Component restart/persistent-volume
tests do not prove physical host/site survival. AWS tier descriptions below are
used as vocabulary only; no AWS dependency or provider-specific RPO/RTO is adopted.

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| RPO and RTO definitions | [SP 800-34 §3.2 / glossary](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf) distinguishes recovery point (recoverable data time) from recovery time and business maximum tolerable downtime. | 2026-12-27; SP 800-34 Rev. 1 (2010), §3.2 | Gap: no qualified platform recovery objectives in reviewed evidence. | HA proposes local acknowledged-state RPO 0, API RTO 60 s/storage 5 min; site DR RPO 15 min/RTO 4 h [ha][ha]. All remain proposals. | Gap | Define start/end measurement, workload, failure envelope and consistency criteria. Async site DR cannot inherit local zero-loss claims; recovered authorization must still deny revoked users. |
| Contingency planning | [SP 800-34](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) describes impact analysis, preventive controls, recovery strategy, plan development, exercises and maintenance. | 2026-12-27; Rev. 1, updated 2010-11-11 | Gap: component recovery procedures do not establish a platform business-impact analysis or rehearsed plan. | Proposed full-state backup/recovery and component runbooks [ha][ha], [operations][operations]. | Gap | Assign recovery roles, dependencies, communication, activation and return-to-service gates. Add critical external dependencies such as DNS, clocks, secrets and certificate issuance to the inventory. |
| Business continuity | ISO's [public scope](https://www.iso.org/standard/22301) describes a documented continuity management system for preparing for and recovering from disruption. | 2026-12-27; ISO 22301:2019, edition 2; public scope only | Gap: technical HA does not establish an organizational continuity system. | No BCMS program approved; operator ownership and incident process proposed [operations][operations]. | Gap | Include people, supplier failure and recovery authority alongside technology. Full clauses/amendments and any certification scope require separate review. |
| Backup / restore tier | [AWS DR options](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) describes restoring backed-up state and rebuilding service after a disaster. | 2026-12-27; AWS DR whitepaper, history revision 2022-04-01 | Adopted component cold-restore procedure is referenced; no complete platform restore demonstrated [ha][ha]. | Proposed WAL/base backups, off-site protected copies, compatible recovery points, isolated full restore. | Gap | Include catalog/authz/identity/filer state, objects, ledger, audit, pins and separately protected secrets. Replication alone copies corruption/deletion; backup artifacts alone prove no usable recovery. |
| Pilot-light tier | [AWS DR options](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) keeps core replicated data/services running while other serving resources must be activated. | 2026-12-27; AWS DR whitepaper, history revision 2022-04-01 | Gap: no qualified pilot-light profile. | Active/passive DR proposed, but no explicit pilot-light resource inventory [sites][sites]. | Gap | Propose evaluating activation dependencies and restore/scale time before selecting this tier. “Passive” alone does not identify which services are alive or ready. |
| Warm-standby tier | [AWS DR options](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) keeps a reduced-capacity functional copy running, scaled for recovery. | 2026-12-27; AWS DR whitepaper, history revision 2022-04-01 | Gap: no qualified warm standby. | Active/passive direction and J0-derived sizing proposed; no approved warm capacity [profiles][profiles]. | Gap | Measure recovery under failure load, identity/STS readiness, backlog and scale-up. Do not infer full capacity from a successful idle health check. |
| Active/active tier | [AWS DR options](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) has multiple sites serving traffic, with routing and data-consistency considerations. | 2026-12-27; AWS DR whitepaper, history revision 2022-04-01 | Gap: no qualified active/active platform. | Proposed later active/active reads with one home writer per warehouse; offline access remains owner-gated [sites][sites]. | Gap | This is narrower than independent multi-writer service. Prove freshness, complete snapshots, writer fencing, ledger reconciliation and residency before failover; availability must not depend on stale permission. |
| Restore testing | [SP 800-34 §3.5 / recovery validation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf) calls for exercising recovery capabilities and validating recovered systems. | 2026-12-27; SP 800-34 Rev. 1 (2010) | Gap: cold component restore does not establish coordinated platform recovery. | Proposed monthly full restore in HA; material-change requalification and exact evidence register [qualification][qualification]. Cadence not approved. | Gap | Measure actual RPO/RTO through authenticated allowed/denied queries, referenced-object completeness, audit verification and outstanding-key reconciliation. Include failed/partial restores and erasure preservation. |
| Chaos / fault testing | [Principles of Chaos Engineering](https://principlesofchaos.org/) defines steady-state hypotheses, realistic faults, controlled experiments and minimizing blast radius; guidance, not a certification standard. | 2026-12-27; published revision March 2019 | Existing outage tests referenced; no full host/site fault campaign established. | Catalog crash/concurrency suites; proposed partition, asymmetric reachability, stale-policy, lost-worker and recovery qualification [catalog][catalog], [sites][sites]. | Gap | Propose bounded non-production experiments with stop conditions first. Test security/durability invariants as well as uptime; production experiments need separate operational authorization. |

## Unverified or limited coverage

- **DISA SRG/STIG:** existing use is an owner-supplied baseline, not a new
  adoption proposal. The official [SRG/STIG library](https://www.cyber.mil/stigs/compilations/)
  and [FAQ](https://www.cyber.mil/stigs/faqs/) were checked on 2026-12-27, but a
  versioned applicable control package could not be verified from readable
  primary text. Therefore no normative DISA comparison row is counted. Obtain
  the exact SRG/STIG version/release, applicability, findings, exceptions and
  deployed assessment evidence; an image scan cannot establish blanket status.
- **GDPR:** EUR-Lex full-text retrieval was blocked. Rows use the EDPB's official
  guidance for the explicitly named rights/transfer topics. Full legal
  applicability, jurisdiction, exceptions and contractual duties are unverified;
  the CCPA row covers only the cited section, not the whole statute.
- **Assurance:** ISO rows are public-scope comparisons, not clause audits. The
  SOC row uses AICPA's public description, not an examined service report.
  CIS coverage verifies the catalog/edition, not individual benchmark controls.
- **CNSA:** the reviewed NSA PDF labels itself v2.1 (December 2024), despite
  its hosting path. A newer FAQ v2.2 is linked by NSA's resource page but was
  inaccessible; its detailed requirements are not inferred here.
- **Implementation:** SCIM, WebAuthn configuration, RFC 8693/9068 conformance,
  complete SBOM/signature coverage, physical HA/site recovery and erasure were
  not newly tested. Missing reviewed evidence is not a component audit finding.

## Sources

All accessed 2026-12-27. Normative/official links are in each row. Additional
edition evidence: [AWS DR document history](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/document-revisions.html)
(2022-04-01), [STS reference publication](https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html)
(2026-12-02), [NSA resource index](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cybersecurity-Resources/),
and [CIS benchmark catalog](https://www.cisecurity.org/cis-benchmarks).

Repository review register (these are documentation snapshots, not runtime pins):

- Platform main `d9a3d66c3957343fb93ad0d815c5cb9059b24ce4`:
  [ARCHITECTURE.md][architecture], [DECISIONS.md][decisions],
  [HIGH-AVAILABILITY.md][ha], [MULTI-SITE.md][sites],
  [ENGINE-TOPOLOGY.md][topology].
- [Contract PR #3][contracts], `870cbe20d7f857d750001e398b228f39e6cf76b7`:
  proposed contract index, Decision API v1 and audit-event v1.
- [Documentation lifecycle PR #8](https://github.com/datopsis/datopsis-platform/pull/8),
  `44ba6969e9bbeaec11202619a2bd1d1918c3625f`.
- [Security configuration PR #9][security], `372aecb71caca9a4945f45fc50b6cf86edcaecab`;
  [upgrades PR #10][upgrades], `e65dea137a1ee12c5222c891687f48dbaefae9e0`;
  [query flow PR #11](https://github.com/datopsis/datopsis-platform/pull/11),
  `a0ce8836fd073acbc86906acb85c13823b90de75`.
- [Threat model PR #12](https://github.com/datopsis/datopsis-platform/pull/12),
  `b56f4c7d50f07ee9d5d7f3dbc7146f86e609a326`;
  [governance PR #13][governance], `941aae128c3c28430102afada936b586050e1f9d`;
  [qualification PR #14][qualification], `5efcf699e29c6cdc3a81540db6e89e53843cbef1`.
- [Support PR #15](https://github.com/datopsis/datopsis-platform/pull/15),
  `a7581495154bbf84bc40c956719f9c82c46a4c7c`;
  [compliance PR #16][compliance], `d8ef2d4e4034044ef9b218428948b8c80624ccb4`;
  [operations PR #17][operations], `5e0dc3419f56ebc008fa8699df937fa1b6d01295`.
- [Glossary PR #18](https://github.com/datopsis/datopsis-platform/pull/18),
  `f21b3c756ba153286f9e86e54f7fd9d3161b8701`;
  [deployment profiles PR #19][profiles], `7f7441a6c24daa1cb696e4309317102760cf0a5b`.
- [Cache/hash decision record PR #20](https://github.com/datopsis/datopsis-platform/pull/20),
  `8b1ad322b183fa7e643cd2fe70d27a1df096215d`. Draft cache text and older HA
  observations must be reconciled by end-to-end measurements; this review does
  not silently resolve their different stated revocation bounds.
- [datopsis-catalog PR #2][catalog], `6c4d0ab651d0b713fca167dd0389213016cecaff`:
  PLAN.md and DECISIONS.md; implementation remains gated by its draft decisions.
- datopsis-engine main `b643872ca770e7fb213f54d9ae949200043fc8b4`:
  [PLAN.md][engine] and [DECISIONS.md][engine-decisions], including E1–E8.

[architecture]: https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/ARCHITECTURE.md
[decisions]: https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/DECISIONS.md
[ha]: https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/HIGH-AVAILABILITY.md
[sites]: https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/MULTI-SITE.md
[topology]: https://github.com/datopsis/datopsis-platform/blob/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4/docs/ENGINE-TOPOLOGY.md
[contracts]: https://github.com/datopsis/datopsis-platform/pull/3
[catalog]: https://github.com/datopsis/datopsis-catalog/pull/2
[engine]: https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/PLAN.md
[engine-decisions]: https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md
[security]: https://github.com/datopsis/datopsis-platform/pull/9
[upgrades]: https://github.com/datopsis/datopsis-platform/pull/10
[governance]: https://github.com/datopsis/datopsis-platform/pull/13
[qualification]: https://github.com/datopsis/datopsis-platform/pull/14
[compliance]: https://github.com/datopsis/datopsis-platform/pull/16
[operations]: https://github.com/datopsis/datopsis-platform/pull/17
[profiles]: https://github.com/datopsis/datopsis-platform/pull/19

## Owner decisions

No capability is marked Won't. All recommendations below remain proposals;
accepting this document alone does not approve implementation or new dependencies.

1. **Standards claims/profile:** recommend enumerated operation/version profiles
   and conformance evidence for OIDC/OAuth, token audiences, Iceberg, Flight SQL,
   STS and AuthZEN before release claims. Reconcile PR #3 against AuthZEN Final
   and the full measured revocation budget with the affected coordinators.
2. **Enterprise identity scope:** recommend inventorying customer provisioning,
   administrator WebAuthn/recovery and delegated workload needs before choosing
   SCIM or RFC 8693/9068 implementation work. Keep live group authority explicit.
3. **Erasure and residency:** recommend a cross-component deletion/retention and
   placement contract covering history, replicas, spill, exports and backups,
   with operator/legal responsibilities and evidence that restore preserves
   deletions. Do not present row masking as erasure.
4. **First production recovery profile:** recommend qualifying local small HA
   and active/passive site DR before active/active reads. Approve failure scope,
   RPO/RTO and recovery capacity from J0 and exercises; the existing 15 min/4 h
   DR and other HA numbers remain proposed, not guarantees.
5. **Recovery exercises:** recommend full isolated restore plus bounded fault
   testing as release evidence, including revoked-user denial, writer fencing,
   object completeness, audit and issuance reconciliation. Choose cadence from
   risk/change frequency; monthly in the HA proposal is not yet approved.
6. **Evidence and applicability:** recommend preserving existing NIST/DISA work,
   obtaining exact applicable SRG/STIG revisions, selecting supply-chain
   formats/verification policy and assigning organizational control owners.
   Keep FIPS/CNSA and SOC/ISO assurance claims blocked pending applicable evidence;
   absence of a certification project is not a decision to abandon those markets.
