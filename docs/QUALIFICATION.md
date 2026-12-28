# Platform qualification and evidence

**Status: Proposed qualification guide, 2026-12-26.** Audience: release reviewers,
component coordinators and maintainers assessing claims. Existing suite IDs and
historical assertions are references, not newly proposed numerical targets.
New acceptance thresholds, repetition counts and budgets are **Proposed: TBD**.

![Proposed evidence-to-claim workflow](diagrams/qualification.svg)

## A pass has a bounded meaning

[Architecture](ARCHITECTURE.md) requires components to prove themselves alone and
the platform together. Component contract/unit tests do not replace system tests;
platform tests do not replace each component's release gates. Record the exact
image digests, source and contract commits, profile/configuration digests, native
architecture, host/runtime, topology, workload, suite revision, result and immutable
run/artifact links. A branch name or a green badge is not a complete evidence record.

A passing fixture proves the observed assertions in that fixture. It does not
establish untested HA, region survival, compatibility, capacity, compliance or
support. An expected failure or deferred profile remains visibly limited; never
count a skipped or weakened assertion as a pass. Preserve adversarial assertions
and investigate failures before rerunning.

## Suite map

| Suite / family | What its applicable pass proves | What it does not prove alone |
| --- | --- | --- |
| C1 | Exact namespace/table read and denied write/enumeration behavior for the tested grants | All routes, clients or storage scopes |
| C2 | Namespace inheritance and single-table isolation without sibling exposure | All schema evolution and governance combinations |
| C3 | Explicit authoritative group mapping and removal behavior, not raw token-group trust | A production membership reconciler or WAN freshness bound |
| C4 | Measured fresh-access grant revocation against the suite's historical assertion | A newly approved service latency target or residual-key revocation |
| C5 | Per-client least privilege and exact allowed/denied behavior for named clients | Every client version, federation or SQL feature |
| C6 | Denied loads do not return keys, with the tested vending profile recorded | Fine-grained STS scope when the fixture has STS disabled |
| C7 | Tested spoofing, wrong/expired identity, backend isolation, outage denial and recovery | Every token library or every network boundary |
| C8 | Tested persistent authorization state and repeatable migrations | Physical DB loss, HA promotion, backup or site DR |
| T-series | Exact cross-component interoperability cases named in the integration inventory | Blanket standards conformance or coverage of future components |
| T13 | Hardened authz image/system paths, clients, enforcement, revocation and adversarial checks in its pinned topology | All optional long profiles, production sizing or engine replacement |
| Phase D | Specific D-profile issuance, scope, expiry, refresh, drain, broker and negative cases | Immediate invalidation of outstanding keys or unqualified engines/sites |
| Standards conformance | Listed normative operations, versions, errors and client cases under a named conformance suite | “Full OIDC/S3/Iceberg/Flight SQL compliance” without complete evidence |
| Physical failure / recovery | Tested process/host/storage/site failure envelope and restoration under named load | Larger or different failure scopes, indefinite durability or untested RPO/RTO |

C1-C8 definitions and historical backend distinctions are in the
[authz evaluation](https://github.com/datopsis/lakehouse-integration/blob/main/docs/AUTHZ-EVALUATION.md)
and [authz plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/AUTHZ-PLATFORM-PLAN.md).
T-series are enumerated by the
[integration repository](https://github.com/datopsis/lakehouse-integration/blob/main/README.md)
and [T13](https://github.com/datopsis/lakehouse-integration/blob/main/docs/T13.md).
The suite IDs must stay stable; do not confuse them with development phase names
that reuse similar letters/numbers. Numeric assertions in those sources remain
historical/current suite requirements, not new SLOs created here.

## Credentials, obligations and crypto need distinct proof

[Phase D](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PHASE-D-PLAN.md)
separates evaluation findings, gateway/issuance qualification, client consumption
and token broker behavior. Preserve every issuance route, identity forgery,
expiry, refresh, clock, refusal/audit and cross-table scope negative case.
Report known Sail/Trino limitations using the exact profile/pins; a broker pass
cannot imply an engine's unresolved credential or recovery path is fixed.

New catalog and engine paths must pass equivalent system assertions plus their
own concurrency, crash and compatibility tests before cutover. The
[catalog plan #2](https://github.com/datopsis/datopsis-catalog/pull/2) and
[engine E1-E8](https://github.com/datopsis/datopsis-engine/blob/main/docs/DECISIONS.md)
are scope/planning inputs, not acceptance results. Obligation tests must cover
optimizer rewrites, joins, metadata/statistics, time travel, unknown expressions,
refresh, spill and cancellation; exact query results alone do not detect bypass.

The [PQ plan/evidence](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PQ-PLAN.md)
requires effective negotiated behavior for each hop/direction, including negative
profile and identity cases. Configured algorithms, provider presence or an
upgraded runtime are not handshake evidence. Keep transport, identity signatures,
at-rest encryption and compliance claims distinct.

## Native architectures, topology and recovery

Qualify the supported native amd64 and arm64 combinations separately. Emulation,
cross-compilation or unit-only execution is not native system evidence. Record
any architecture-specific result without hiding it behind a combined green job.
Exact host/runtime and security policy also matter; a runner result does not
qualify every production Linux/container environment.

A process restart with surviving volumes is not a disk/host-loss test. The
[SeaweedFS storage evidence](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/STORAGE.md)
explicitly limits same-host logical-rack replication results. Its
[cold restore procedure](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/BACKUP-RESTORE.md)
does not establish live backup or site DR. Test referenced objects, metadata
pointers, policy, ledger, audit and revoked-user denial after recovery; health
checks alone do not prove a consistent restore.

## Release decision and regression process

**Proposed:** maintain a claim-to-evidence record per candidate, with passing,
failed, unsupported and not-run cases; pins; known residuals; source/destination
upgrade combinations; evidence expiry/change triggers; and owner approval.
Requalify affected paths after contract, identity, profile, schema, storage,
compiler/runtime or topology changes. Do not transfer evidence automatically.

The docs repository's `lint`, `test` and `no-agent-attribution` checks validate
documentation and repository enforcement, not the platform. Lightweight local
checks suffice here; expensive platform suites run in their owning public CI.
No new test implementation, required-check change or release is authorized by
this guide. Component coordinators report evidence to the datopsis coordinator,
who presents bounded claims for owner review.

## Decisions for the owner

1. Should the claim-to-evidence record gate platform releases?
   Recommendation: **Proposed yes**, naming exact pins, native architectures,
   topology, negative cases, residuals and explicit owner approval.
2. What new performance and recovery acceptance thresholds should be required?
   Recommendation: **Proposed TBD from J0 and failure/restore evidence**, separate
   from historical suite constants and measured observations.
3. What repetition and soak requirements should apply? Recommendation:
   **Proposed TBD by failure mode and workload**, with independent runs and
   visible failures rather than rerunning until green.
4. When does evidence require renewal? Recommendation: **Proposed on every
   material affected pin/configuration/boundary change**, with any calendar
   validity interval TBD for owner approval.
5. Which standards and operation sets should the initial release claim?
   Recommendation: **Proposed only explicitly enumerated tested profiles**,
   leaving incomplete conformance unsupported rather than implying full compliance.
