# Platform glossary

**Status: Proposed terminology guide, 2026-12-26.** Audience: every reader of the
platform documentation. Definitions explain the [architecture](ARCHITECTURE.md)
and [decisions](DECISIONS.md); they do not decide pending contracts or create new
limits. Any future numeric example or service target is **Proposed** until approved.

![Proposed map of identity decision and enforcement concepts](diagrams/glossary.svg)

## Identity and authorization

| Term | Meaning and important distinction |
| --- | --- |
| Principal / subject | A person, workload or service with stable identity; a display name is not the identity key |
| Tenant | The deployment isolation boundary; E6 currently fixes one tenant per deployment, not shared-process hosting |
| OIDC | OpenID Connect, the identity protocol used with Rauthy or a qualified external provider; login is not a data grant |
| Token audience | The intended service recipient; a genuine token for another audience is not valid here |
| Token broker | The datopsis-authz role for workload/agent identity tokens; not the catalog STS issuer |
| Live membership | Current authoritative group evidence used for revocation; old token group claims are not a substitute |
| Grant | Explicit permission binding subject/role and resource/action under policy; membership alone need not grant access |
| PDP / decision point | datopsis-authz deciding whether an action is allowed and under which conditions |
| PEP / enforcement point | A service enforcing a decision: catalog, storage credential boundary or engine scan; an allow bit alone is insufficient |
| Decision API | Typed versioned cross-component decision contract; the existing accepted shape is P7, detailed questions remain in PR #3 |
| Obligation | A must-understand condition such as a typed row filter, mask or column denial; unknown semantics deny |
| Policy revision | A revision identifying evaluated policy state; a counter alone does not prove freshness during a partition |
| Decision TTL | Limited reuse lifetime for an authorization result; not token lifetime, key lifetime or offline permission |
| Fail closed | Refuse an action when required identity, decision, state or enforcement evidence is unavailable/invalid; not instantaneous erasure of old keys |

## Catalog, engine and storage

| Term | Meaning and important distinction |
| --- | --- |
| Iceberg REST catalog | Standard table/namespace metadata API; datopsis-catalog owns the target implementation and metadata state |
| Stable resource ID | Table/namespace identity that survives rename; an old name must not grant access after drop/recreate |
| Iceberg field ID | Stable column identity used by obligations; column names and positions are not safe policy keys |
| Snapshot | A specific table state; historical data still uses current authorization policy |
| Metadata pointer | Catalog's atomic reference to current immutable Iceberg metadata; durable object writes precede successful pointer commit |
| Query coordinator | Engine runtime role owning sessions, planning, user tokens, authz calls and work dispatch; not a Cloudroom coordinator thread |
| Worker / executor | Engine execution role with assigned scoped keys and obligations, not user tokens; not a Cloudroom coding agent |
| Scan-time enforcement | Apply policy filters/masks before user expressions, joins, aggregates or observable metadata can leak raw values |
| Scoped storage key | Expiring credential narrowed to the approved table/operation; does not itself implement row or column masking |
| STS | Security Token Service used for temporary storage credentials; distinct from OIDC token issuance |
| Vendor identity | Catalog's privileged storage/STS provisioning authority; never an engine fallback credential |
| Issuance ledger | Durable catalog record of attempted/completed key issuance and conservative possible expiry, including ambiguous outcomes |
| Restrict-first | Record restriction, stop unsafe new issuance, drain old scope, then declare protection effective |
| Pending / draining / effective | Governance activation states; not equivalents of proposed/decided documentation status |
| Residual access | Remaining exposure from already-issued credentials until their effective expiry; service denial does not erase it |
| Enforcing client | Specifically verified engine/client able to honor obligations; a self-asserted label is insufficient |
| Spill | Private temporary query data written under resource limits; part of data protection and cleanup scope, not harmless telemetry |

## Deployment, recovery and evidence

| Term | Meaning and important distinction |
| --- | --- |
| Replica | Another process/copy; replicas on the same host do not establish host or site HA |
| Failure domain | A shared fate boundary such as host or site; the claimed survival scope must name it |
| Quorum | Required agreeing participants for a protocol's safe progress; a healthy minority is not permission to continue writing |
| Fencing | Prevent the former writer/attempt from continuing before transferring ownership; a network timeout alone is not proof |
| RPO | Recovery point objective: permitted loss of acknowledged durable state within an explicitly named failure scope |
| RTO | Recovery time objective: deadline to restore the declared usable service under a stated workload/failure, not just process start |
| HA | Availability design for defined failures; not backup, guaranteed availability or permission to fail open |
| DR | Disaster recovery after a broader failure; async recovery can lose state and cannot imply zero-loss commit durability |
| Home site | Authoritative commit owner for the chosen warehouse/table scope; read replicas are not independent writers |
| Policy staleness | Age of authenticated source evidence used for a local decision; a locally advanced revision/TTL cannot refresh it |
| Crypto profile | Named, versioned validated policy for actual provider/protocol/trust controls; not proof that every hop negotiated it |
| mTLS | Mutual TLS authenticating peers at transport; service role authorization is still required |
| Internal PKI | Deployment certificate/trust issuance and lifecycle system; its keys and ledger need protected recovery |
| Append-only audit | Origin records added without ordinary modification; privileged tampering and export gaps still require controls |
| Tamper-evident | Alteration/gaps can be detected under documented anchor/trust assumptions; not universally tamper-proof |
| OpenTelemetry | Telemetry signal/correlation framework; optional sampled traces do not replace mandatory durable audit |
| Contract pin | Exact contract version plus immutable specification/code identity implemented by a component |
| Conformance | Evidence against an enumerated standard/profile/operation set; basic compatibility is not full conformance |
| Qualification | Tests/review of exact bytes, pins, configuration, host/topology and claims; a fixture pass does not qualify all deployments |
| Supported | Exact published owner-approved support scope and lifetime backed by evidence; not merely available or tested |
| Evaluation artifact | Material retained to test behavior, without product support; P6 makes lakekeeper-authz test-only until catalog parity then deletion |
| J0 | Engine workload/client/operation inventory from which E7's numeric resource/recovery limits are proposed for owner approval |
| Proposed / Decided / Superseded | Documentation decision labels; Decided needs date and provenance link, Superseded points to its replacement |

## Avoid ambiguous claims

Say which coordinator, token, replica, version and failure scope you mean.
“Revoked” must name fresh decisions, new issuance, running execution or old S3
keys. “Encrypted” must name the hop/store and its actual evidence. “Green” must
name the suite and pins; documentation lint is not platform acceptance. “Managed”
does not override E6 or an operator trust assumption.

The [documentation guide #8](https://github.com/datopsis/datopsis-platform/pull/8)
defines publication/status workflow; the
[contract draft #3](https://github.com/datopsis/datopsis-platform/pull/3) owns
proposed field semantics. Historical meanings and decisions stay linked in
[lakehouse-integration](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md),
not moved here. Update definitions alongside an approved contract change; the
glossary must not silently redefine a pinned protocol.

## Decisions for the owner

1. Should these distinctions be the shared documentation vocabulary?
   Recommendation: **Proposed yes**, with contracts authoritative for wire
   semantics and dated owner records authoritative for decisions.
2. Should numeric examples be excluded until their relevant target is approved?
   Recommendation: **Proposed yes for deployment defaults**; label necessary
   historical measurements as evidence and any new example/limit Proposed,
   without turning a glossary into a source of operational defaults.
