# Security configuration

**Status: Proposed, 2026-12-26.** Audience: security reviewers, deployment owners
and component coordinators. This is a target configuration design, not deployed
configuration or a claim that every control is implemented. New limits and
lifetimes are **Proposed: TBD, owner approval required**.

![Proposed security configuration boundaries](diagrams/security-configuration.svg)

## Authority and scope

[Platform architecture](ARCHITECTURE.md) requires identity, authorization and
least-privilege enforcement across catalog, storage and engine. Existing crypto
agility decisions are recorded in the
[historical decisions](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md)
and the [PQ plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PQ-PLAN.md).
Their named-profile direction is decided; this document does not certify current
negotiation, choose new algorithms or grant blanket production support.

The configuration inventory must identify each listener, client direction,
service identity, profile name/version/digest, trust source, secret source and
owning repo. Validate the selected profile against the actual library/provider
before readiness. Refuse unknown profiles, unsupported controls and contradictory
bounds; never silently use a library default as a fallback.

## Crypto profiles and internal PKI

Preserve the existing `hybrid-pq` direction and its TLS 1.3 requirement as an
existing decision, not a new measured claim. Inventory every hop independently:
a hybrid ingress does not prove a hybrid database, storage or private cluster
connection. A strict profile remains unavailable wherever a peer cannot implement
it. Report classical residuals explicitly using the PQ plan's evidence boundaries.
Algorithm names and a host's FIPS mode do not establish a validated module boundary.

**Proposed:** maintain an offline root, protected online issuers, an auditable
issuance ledger and scoped trust for service roles. Separate server and client
identity authorization; a chain to a trusted CA alone is insufficient to assign
catalog, worker or administration privileges. Enforce exact peer names, intended
usage, expiry and profile compatibility. Separate tenant deployment trust and
privileged administrative issuance from ordinary workload enrollment.

Deliver private keys through the deployment's secret store with least-privilege
mounts and audited access. Never put keys, tokens or live credentials in Git,
diagrams, telemetry, support bundles or backup manifests. Back up recovery key
material under controls separate from data backups. CA recovery must reconcile
the issuance ledger and distrust compromised identities before reopening traffic.

**Proposed rotation:** distribute new trust first; validate old/new peer
compatibility; issue and activate replacement leaves; recycle pooled connections
or drain replicas; observe actual identities/profile digests; retire old trust
only after the approved overlap. Renewal lead time, certificate lifetime and
trust/JWKS overlap are Proposed TBD in owner questions 1-3. An overlap is not
permission to accept a known compromised key.

SeaweedFS [STS signing-key rotation](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STS.md#rotating-the-sts-signing-key)
currently accepts a single signing key and invalidates outstanding sessions on
rotation; no transparent overlap is qualified. Keep emergency invalidation
explicitly disruptive until a routine compatible path is proven. OIDC key
rotation likewise requires tested verifier refresh, bounded overlap and live
membership/revocation checks, not just successful JWT signature validation.

## Network zones and allowed flows

**Proposed:** default deny between zones and enumerate allowed endpoint identities
and operations. This table defines logical flows, not production port numbers or
ready firewall rules. Exact listeners and per-hop enforcement belong in component
configuration and the deployment's reviewed flow inventory.

| Source zone | Destination | Allowed purpose / restriction |
| --- | --- | --- |
| User/client | Redundant edge and identity endpoints | Login and authenticated query/catalog APIs only; no direct admin/backend access |
| Edge | Engine coordinator or catalog | Authenticated routes with protected original identity context; no spoofable user headers |
| Coordinator | Authz, catalog and identity endpoints | Token validation, live groups, typed decisions and scoped credentials; no database administration |
| Catalog | Authz, PostgreSQL and S3/STS | Independent authorization, validated pointer/ledger changes and scoped key issuance |
| Worker | Assigned coordinator and scoped storage | mTLS dispatch/results and assigned table-scope S3 only; no user tokens, authz admin or vendor keys |
| Authz | Identity and its PostgreSQL database | Live membership, policies/grants/tags and append-only audit; no catalog database superuser |
| Storage roles | Explicit peer roles and filer store | Qualified internal RPC identity and protected metadata access; never expose raw volume/filer reads to clients |
| Application services | Telemetry/audit collectors | Authenticated bounded export with redaction; collectors cannot mint user access |
| Administrative zone | Approved management and PKI endpoints | Audited privileged actions through scoped identities; no unrestricted client-network route |
| Backup/replication zone | Approved stores/sites | Consistent recovery/replication only within residency and secret-control policy |

PostgreSQL catalog/authz stores use separate databases and logins. Separate runtime
and migration privileges; do not let an application identity perform DDL or read
another service's secrets. Private health/metrics listeners are not implicitly
safe because they are not public ingress routes.

Preserve only explicitly qualified loopback exceptions within a shared isolation
boundary from the PQ plan; a plaintext bridge-network connection is not loopback.
Unencrypted alternate listeners, direct SeaweedFS HTTP reads and legacy catalogs
can bypass the intended security path if reachable. Prove negative reachability
from client and worker networks, not merely that intended connections succeed.

## Configuration change and evidence

**Proposed:** version a nonsecret deployment manifest with image/contract pins,
profile digests, listener inventory, trust fingerprints and secret references.
Validate it before traffic, record effective configuration, and detect drift
without collecting secret values. Roll out permissive compatibility only when
explicitly approved; fail closed on missing trust, unknown profile or stale clock
health. A time source is a security dependency for token/key expiry and drain bounds.

Qualify successful and refused peer identities, expiry, wrong issuer/audience,
wrong CA/name, unavailable profile, untrusted client route and post-recreation
isolation on the pinned combination and both native architectures. The
[Phase D plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
remains authoritative for credential paths. New cross-component trust/configuration
contracts start here for affected coordinator review before owner approval.

Related proposals: [HA #5](https://github.com/datopsis/datopsis-platform/pull/5),
[engine topology #6](https://github.com/datopsis/datopsis-platform/pull/6),
[multi-site #7](https://github.com/datopsis/datopsis-platform/pull/7) and
[documentation guide #8](https://github.com/datopsis/datopsis-platform/pull/8).
They are not required merged-text dependencies of this proposal.

## Decisions for the owner

1. What certificate and workload-identity lifetimes should be deployed?
   Recommendation: **Proposed TBD from endpoint inventory and recovery tests**;
   approve explicit profile-specific values before production.
2. What renewal lead time should issuers enforce? Recommendation:
   **Proposed TBD from issuance outage/recovery evidence**, with alerting before
   the approved renewal budget is exhausted.
3. What trust and JWKS overlap windows should apply? Recommendation:
   **Proposed TBD from peer/token/connection inventory**, with immediate incident
   handling for compromised material rather than an automatic overlap exception.
4. Should the proposed zone/flow inventory be the deployment baseline?
   Recommendation: **Proposed default deny**, scoped per-role identities, separate
   database privileges and tested denial of alternate raw-storage/backend paths.
5. What configuration drift and clock-freshness bounds should apply?
   Recommendation: **Proposed TBD from the qualified revocation/expiry budget**;
   deny issuance and unsafe operation when evidence is unknown or expired.
6. Is disruptive STS signing-key invalidation acceptable pending routine rotation support?
   Recommendation: **Proposed explicit emergency procedure**, without claiming
   seamless signing-key rotation or extending old credentials.
