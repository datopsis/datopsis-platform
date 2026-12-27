# Platform decisions

This repository records new platform decisions. Historical decisions remain in
[lakehouse-integration/docs/DECISIONS.md](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md)
and are linked, never moved. See the [platform architecture](ARCHITECTURE.md)
for the design, component map, contracts and roadmap.

## Accepted decisions

| ID | Date | Decision maker | Status | Decision |
| --- | --- | --- | --- | --- |
| P1 | 2026-12-26 | Owner | Accepted | **Libraries, not other people's servers.** We own the security path in Rust: authorization, catalog and engine. Embed Cedar, iceberg-rust, DataFusion and Arrow. Upstream servers Rauthy, SeaweedFS, PostgreSQL and nginx communicate only over standard protocols. No more of our code is compiled into third-party servers. |
| P2 | 2026-12-26 | Owner | Accepted | **Component map.** Accept the map in [architecture section 4](ARCHITECTURE.md#4-components): Rauthy identity; datopsis-authz authorization; datopsis-catalog catalog; datopsis-engine query engine; SeaweedFS storage; PostgreSQL metadata; nginx edge; Lakekeeper, Trino and Sail interim; datopsis-deploy delivery later; lakehouse-integration system proof. |
| P3 | 2026-12-26 | Owner | Accepted | **Coordination.** One Cloudroom project per repo. The datopsis coordinator is the hub and owns datopsis-platform. Component coordinators report to the datopsis coordinator and never change another component's repo. |
| P4 | 2026-12-26 | Owner | Accepted | **Architecture home.** The new public datopsis-platform repo holds architecture, cross-component contract specifications, platform roadmap and new platform decisions. Old decisions stay in [lakehouse-integration](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md), linked here and never moved. |
| P5 | 2026-12-26 | Owner | Accepted | **Create datopsis-catalog now.** Create a dedicated repo for our Rust Iceberg REST catalog, as described in [architecture section 4.3](ARCHITECTURE.md#43-datopsis-catalog-our-iceberg-rest-catalog-new). |
| P6 | 2026-12-26 | Owner | Accepted | **lakekeeper-authz is NOT a product.** Lakekeeper compiled with our Cedar adapter is only a test artifact used by the acceptance suites until datopsis-catalog passes the same tests, then it is deleted. Future Lakekeeper support is via standard Iceberg REST only, with no custom build. Asking Lakekeeper upstream to accept an external decision service is deferred until customers ask for it. This supersedes the same-day upstream-only rule for quick-xml. See [datopsis-authz PR #25](https://github.com/datopsis/datopsis-authz/pull/25), `docs/decisions/2026-12-26-lakekeeper-authz-not-a-product.md`. |
| P7 | 2026-12-26 | Owner | Accepted | **Decision API v1 shape.** AuthZEN-style single and batch evaluations; fail closed; resources by UUID and columns by Iceberg field ID; typed, must-understand obligations; additive-only changes within v1, breaking changes as v2. Cache caps, the hash-mask key and audit details remain open questions in [contract PR #3](https://github.com/datopsis/datopsis-platform/pull/3). See [architecture section 8](ARCHITECTURE.md#8-decisions-for-the-owner). |
| P8 | 2026-12-26 | Owner | Accepted | **Decision cache defaults.** 250 ms for data actions, 1 s for listings and describes; storage-key actions are never cached (0). See [contract PR #3](https://github.com/datopsis/datopsis-platform/pull/3) section 7. |
| P9 | 2026-12-26 | Owner | Accepted | **Configurable cache caps.** The admin sets caps in datopsis-authz only and authz-client obeys the response. Lowering is always allowed; raising is an audited admin action with a startup warning; hard ceilings are 5 s for data and 30 s for listings and describes; key actions stay 0 and are not configurable. The active caps are shown on the info endpoint, and the docs state each setting's revocation effect. |
| P10 | 2026-12-26 | Owner | Accepted | **Hash-mask keys.** `hash` masks use a key per table by default, which prevents cross-table joins on hashed values. An audited admin opt-in may share one key across named table sets when pseudonymous joins are intended. |

## Pending owner decisions

None at the moment. Contract-level questions are listed in each contract PR.
