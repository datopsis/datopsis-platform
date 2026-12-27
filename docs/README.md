# Documentation guide

**Status: Proposed, 2026-12-26.** The owner requested this documentation program
on that date. This guide proposes its maintenance process; existing owner decisions
and [repository rules](../AGENTS.md) remain authoritative. Reading a design does
not mean the deployment or feature is implemented, qualified or supported.

![Proposed documentation lifecycle](diagrams/documentation-flow.svg)

## Where to start and who owns what

[ARCHITECTURE.md](ARCHITECTURE.md) explains the platform design and component
responsibilities. It is not a deployment manual. [DECISIONS.md](DECISIONS.md)
records new platform owner decisions. Configuration and explanatory topics each
have a separate document and diagram; the roadmap below is the navigation index.
The repository root is a summary; component repos hold their implementation,
configuration syntax and exact release evidence. This repo describes shared
meaning, requirements and contracts rather than copying every component manual.

The datopsis coordinator is the hub and owns this repository. Component
coordinators review their affected boundaries and report status/blockers to the
hub; they never change another component's repo. The owner approves decisions
and every merge. A merged proposal can still contain open questions: merge
approval is not automatic approval of every recommendation in its prose.

## Status and evidence labels

- **Proposed:** an option or recommendation awaiting owner approval. All new
  replica counts, sizing, latency, freshness, retention, recovery and capacity
  targets carry this label, including `Proposed: TBD, awaiting J0` where needed.
- **Decided — YYYY-MM-DD, linked record:** an explicit owner answer with a dated
  row in DECISIONS.md and a link to its source. Apply this only to the answered
  question and its exact scope, not to an entire draft by association.
- **Superseded — YYYY-MM-DD, linked replacement:** retain the old decision and
  explain which replacement takes precedence. Do not silently rewrite history.
- **Evidence:** measured behavior with immutable pins, topology, architecture,
  configuration, suite and run links. Evidence is not an owner decision or a
  general support promise. Label old results historical when the tested pins differ.

Dates, standard/version names and suite identifiers are identifiers, not newly
proposed service limits. Historical measurements must be identified as evidence,
not recycled as deployment targets. Status in the roadmap is publication state,
independent of decision, implementation, qualification and support state.

## How a proposal becomes a decision

**Proposed process:** finish each topic with a numbered **Decisions for the owner**
section. Each item asks one question and gives one recommendation. State alternatives,
security/availability tradeoffs, affected components and evidence needed for a target.
The owner answers one question at a time; unaddressed items remain Proposed.

Record an accepted answer in a dated owner row in DECISIONS.md, linking the source
approval and affected document section. Update only the answered text to Decided
with the same date/link, remove it from pending lists, and preserve or link any
superseded rule. If approval covers only direction, leave numeric targets open.
Do not infer an answer from silence, a passing test, an estimate or a PR merge.

Historical decisions stay in
[lakehouse-integration/docs/DECISIONS.md](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md).
Link them; never move or duplicate them into a new authoritative history. Do not
invent a source link for an owner answer received in a coordination conversation:
record its provenance honestly and obtain a durable repository reference in review.

## Contracts, versions and pins

A cross-component contract change starts as a PR here. It is reviewed by the
datopsis coordinator and every affected component coordinator, then approved by
the owner. Component implementation follows that review; this guide does not
approve fields, APIs or dependencies by describing a future use case.

The [Decision API and audit draft, PR #3](https://github.com/datopsis/datopsis-platform/pull/3)
contains the proposed concrete contracts. Existing decision P7 accepts the Decision
API shape; its cache caps and other contract questions remain open as recorded in
[DECISIONS.md](DECISIONS.md). Within a major version, only compatible additive
changes are permitted; breaking semantics require a new major version. Unknown
must-understand obligations deny. Version names alone do not identify exact bytes.

Component repos pin the contract version and immutable full commit/digest they
implement. Shared Rust code currently lives in datopsis-authz and is pinned by
full commit. lakehouse-integration records the tested pin combination and proves
the components work together. Keep old/new versions in parallel only within a
reviewed compatibility and migration plan; never silently reinterpret an old pin.

## Diagram and link rules

**Proposed:** each topic document, including this guide, has an SVG in
`docs/diagrams/`, embedded with a relative link. Use readable labels, a title and
a description; identify target/proposed topology rather than implying implementation.
HOW-IT-WORKS also needs sequence diagrams for the normal path and a denied/refresh path.
Keep diagrams and prose consistent in the same PR. Diagrams must be well-formed
XML; avoid embedded scripts, remote assets, secrets and invented performance labels.

Ledgers and contract documents also link an SVG in `docs/diagrams/`: use a
decision lifecycle or contract-boundary diagram rather than duplicating a
topology for each decision row. A document without a topology uses a workflow,
scope or concept diagram. Existing missing companion links/assets are follow-up
documentation debt; this guide does not silently exempt them from the rule.

Link existing local docs relatively. Link an unmerged topic through its PR rather
than introducing a broken relative link or requiring its text to merge first.
Once a topic lands, replace the roadmap's PR link with the local document and mark
it written. Future plans in the table are not permissions to begin implementation.

## Documentation roadmap

The status snapshot is maintained by the guide PR while the topic PRs open.
“Written” means present on main, not fully decided or production supported.

| Document | Purpose and audience | Status / location |
| --- | --- | --- |
| ARCHITECTURE | Platform design and component boundaries; all coordinators and reviewers | written — [architecture](ARCHITECTURE.md) |
| DECISIONS | New dated owner decisions and provenance; owner and coordinators | written — [decision ledger](DECISIONS.md) |
| README (this guide) | Navigation and documentation lifecycle; every contributor | in PR — [#8](https://github.com/datopsis/datopsis-platform/pull/8) |
| HIGH-AVAILABILITY | Failure envelopes, durability, recovery and rotation; operators and component coordinators | in PR — [#5](https://github.com/datopsis/datopsis-platform/pull/5) |
| ENGINE-TOPOLOGY | Runtime coordinator/workers and enforcement boundaries; engine/authz reviewers | in PR — [#6](https://github.com/datopsis/datopsis-platform/pull/6) |
| MULTI-SITE | Ownership, replication, partitions and residency; platform/storage operators | in PR — [#7](https://github.com/datopsis/datopsis-platform/pull/7) |
| SECURITY-CONFIGURATION | Crypto profiles, internal PKI, rotation, zones and allowed flows; security and deployment reviewers | in PR — [#9](https://github.com/datopsis/datopsis-platform/pull/9) |
| UPGRADES | Contract compatibility, upgrade order and rollback; release operators | in PR — [#10](https://github.com/datopsis/datopsis-platform/pull/10) |
| HOW-IT-WORKS | End-to-end query and denial walkthroughs with sequence diagrams; users and new contributors | in PR — [#11](https://github.com/datopsis/datopsis-platform/pull/11) |
| THREAT-MODEL | Assets, trust boundaries and attacker cases linked to adversarial suites; security reviewers | in PR — [#12](https://github.com/datopsis/datopsis-platform/pull/12) |
| DATA-GOVERNANCE | Tags, classification, restrict-first activation and G1/G2; data/platform owners | in PR — [#13](https://github.com/datopsis/datopsis-platform/pull/13) |
| QUALIFICATION | C1-C8, T-series, Phase D, conformance and native architecture evidence; release reviewers | in PR — [#14](https://github.com/datopsis/datopsis-platform/pull/14) |
| SUPPORT-MATRIX | Supported, unsupported and evaluation combinations; users and support/release owners | in PR — [#15](https://github.com/datopsis/datopsis-platform/pull/15) |
| COMPLIANCE-POSTURE | Bounded claims, evidence and nonclaims including FIPS/STIG; security and procurement reviewers | in PR — [#16](https://github.com/datopsis/datopsis-platform/pull/16) |
| OPERATIONS | OpenTelemetry, audit export, alerting and runbooks; operators/on-call staff | in PR — [#17](https://github.com/datopsis/datopsis-platform/pull/17) |
| GLOSSARY | Shared terms and distinctions; every reader | in PR — [#18](https://github.com/datopsis/datopsis-platform/pull/18) |
| DEPLOYMENT-PROFILES | Profile sizing and inventory-gated targets; deployment owners | in PR — [#19](https://github.com/datopsis/datopsis-platform/pull/19) — Proposed numbers await J0 |
| contracts/decision-api/v1 | Typed decisions and obligations; authz/catalog/engine implementers | in PR — [#3](https://github.com/datopsis/datopsis-platform/pull/3) |
| contracts/audit-event/v1 | Shared audit event semantics and delivery; producers and operators | in PR — [#3](https://github.com/datopsis/datopsis-platform/pull/3) |
| BACKUP-RESTORE | Reproducible full-platform restore and consistency checkpoints; operators | planned — suggested follow-up, expand beyond HA overview |
| INCIDENT-RESPONSE | Revocation, containment, evidence preservation and recovery; security/on-call owners | planned — suggested follow-up |
| CONTRACT-COMPATIBILITY | Exact contract/implementation pin matrix and migration evidence; component coordinators | planned — suggested follow-up, complements UPGRADES |
| CLIENT-COMPATIBILITY | Client authentication, SQL/API coverage and migration constraints; client integrators | planned — suggested follow-up |
| DATA-LIFECYCLE | Retention, deletion, garbage collection and snapshot/backup dependencies; data and storage owners | planned — suggested follow-up |

## How to propose a change

Start from current main on a work branch, enable `.githooks`, and keep one topic
per docs PR. Read AGENTS.md and the relevant decisions/contracts first. Explain
the problem, audience and current evidence; label the proposal and its unknowns.
Add/update its SVG and numbered owner questions without modifying ARCHITECTURE.md
to absorb configuration details. Update the roadmap through the guide PR if open,
or a focused follow-up after merge; do not edit another topic branch incidentally.

Run lightweight LF, YAML, SVG XML and whitespace checks; the required `lint`,
`test` and `no-agent-attribution` checks must pass on an up-to-date branch. Preserve
all no-attribution rules in commits, PRs, comments and docs. Obtain affected
coordinator review and owner approval. Do not merge or publish implementation
changes merely because documentation was requested.

## Decisions for the owner

1. Should this publication and decision workflow be the documentation standard?
   Recommendation: **Proposed** approve per-topic documents, per-question owner
   answers, dated linked decision rows, SVGs and explicit evidence/support boundaries.
2. Which suggested gaps should follow the requested topic sequence?
   Recommendation: **Proposed** prioritize BACKUP-RESTORE and INCIDENT-RESPONSE,
   then CONTRACT-COMPATIBILITY, CLIENT-COMPATIBILITY and DATA-LIFECYCLE; each remains
   a separate future docs PR, with no implementation authorization.
