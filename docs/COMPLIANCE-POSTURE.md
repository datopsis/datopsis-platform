# Compliance posture and claim boundaries

**Status: Proposed, 2026-12-26.** Audience: security, procurement and release
reviewers. This is a technical evidence/claims policy proposal, not legal advice,
a compliance attestation, certification or authorization to operate. New evidence
retention, review intervals and remediation targets are **Proposed: TBD**.

![Proposed evidence and claims review](diagrams/compliance-posture.svg)

## What this platform can describe

[Architecture](ARCHITECTURE.md) and [owner decisions](DECISIONS.md) describe the
design: owned security services, least-privilege authorization, scoped storage,
typed enforcement, fail-closed behavior and audit. A design control is not the
same as an implemented control, a passing exact test, a supported release or an
independently assessed compliance claim. Describe each at its actual maturity.

**Proposed:** every external security/compliance statement must name its scope,
claim owner, exact immutable product/configuration, evidence and limitations.
For an unimplemented requirement, say target or Proposed. For a measured result,
name the fixture and run. For a formal validation, require the actual applicable
record and operating conditions rather than inferring it from an algorithm name.

## Claims we do not make without applicable evidence

| Tempting inference | Required boundary / acceptable wording |
| --- | --- |
| “Uses UBI, so the platform is vendor-supported or compliant” | Identify only the actual base/input and its evidence; third-party applications and assembled platform support are separate |
| “Host FIPS mode or a crypto provider makes this FIPS validated” | No FIPS claim without applicable module validation, exact boundary, approved mode/configuration and evidence that the deployed application uses it correctly |
| “SCAP or scanner results make the deployment STIG compliant” | Describe the exact assessed controls, scope, version, exceptions and unresolved findings; do not claim blanket STIG compliance or certification from an image scan |
| “Hybrid TLS means end-to-end post-quantum protection” | Name measured hop/direction, negotiated profile and residuals; identity signatures, at-rest keys and backups are separate |
| “Encryption enabled means all data is encrypted” | Inventory transport, storage, spill, backups, logs and key protection individually; leave untested areas unclaimed |
| “Append-only audit means tamper-proof or legal compliance” | Describe protected write roles, ordering/anchors, export and retention evidence; privileged rewrite and missing events remain threats |
| “CVE scan clean means secure” | State scanner/database time, shipped scope, inventories, exceptions and unresolved findings; scans do not prove absence of vulnerabilities |
| “Apache-2.0 means all inputs are cleared” | The repository license does not substitute for dependency/artifact licenses, notices or distribution review |
| “Tests pass on both architectures, so all runtimes are authorized” | Name actual native images, hosts, runtimes, profiles and test coverage; customer environment approval is separate |
| “A topology diagram proves residency or regulated-data eligibility” | Show enforced data/metadata/backup/export placement and applicable assessment; design intent alone is not evidence |

The [PQ plan](https://github.com/datopsis/lakehouse-integration/blob/main/docs/PQ-PLAN.md)
and [SeaweedFS support contract](https://github.com/datopsis/seaweedfs-ubi/blob/main/docs/SUPPORT.md)
already preserve these kinds of scope limitations. This document does not change
crypto selections, weaken release gates or assert that a particular validation
is currently held by the platform.

## Evidence package and review

**Proposed:** maintain a claim register containing exact wording, audience,
control or standard reference when applicable, implementation/pin manifest,
assessment method, dated result, artifacts, residual risk, approval and renewal
triggers. Keep SBOM, provenance, signatures and vulnerability inventories separate
from runtime enforcement and control-assessment results; they answer different
questions. Record not assessed and failed checks, not just favorable evidence.

Evidence must exclude tokens, private keys, raw sensitive rows and unapproved
query text. Protect supporting artifacts and access logs under a reviewed policy.
Public reports may need a redacted view; redaction must not conceal that a control
failed or remains unassessed. Do not fabricate certificate IDs, assessor names,
customer approvals or validation records.

The component coordinator verifies the component facts; the datopsis coordinator
reconciles cross-component scope; the owner approves platform wording. Obtain
appropriate independent or customer assessment where the requested claim requires
it. A docs PR approval alone is not such an assessment.

## Deployment and customer responsibilities

The operator owns host/runtime security, actual identity/trust material, network
policy, clocks, secret delivery, persistent storage, backups and incident response.
The platform must document the required configuration and qualified boundary;
it cannot assume those controls exist in every customer deployment.

E6's one-tenant deployment does not automatically prove jurisdictional residency,
data minimization or administrator separation. A managed control plane adds
operator/process obligations and new trust boundaries; it cannot inherit a
self-hosted customer's assessment by analogy. Stronger requirements must be
mapped to evidence for the actual service and environment.

**Proposed:** withdraw or qualify a claim whenever a material image, provider,
profile, contract, host, topology or assessment scope changes without renewed
evidence. Track expired evidence and open exceptions visibly. Do not use an
availability target to justify a silent fallback outside the approved security
profile. See [qualification #14](https://github.com/datopsis/datopsis-platform/pull/14)
and [support matrix #15](https://github.com/datopsis/datopsis-platform/pull/15)
for separate proposed evidence and support definitions.

## Decisions for the owner

1. Should every external claim require a scoped claim register and owner approval?
   Recommendation: **Proposed yes**, distinguishing target, implementation,
   test result, support statement and independently evidenced validation.
2. Which compliance regimes or customer assessments should be prioritized?
   Recommendation: **Proposed requirements gathering first**, with no FIPS/STIG
   or other formal claim until exact applicability and evidence are established.
3. What evidence retention and claim-review intervals should apply?
   Recommendation: **Proposed TBD by assessment/release needs**, plus renewal
   after every material affected configuration or boundary change.
4. What remediation/exception deadlines should apply to assessed findings?
   Recommendation: **Proposed TBD by approved risk and release policy**, keeping
   failures and unsupported claims visible rather than inventing an SLA here.
