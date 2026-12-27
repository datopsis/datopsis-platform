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

## Pending owner decisions

| Topic | Status | Proposal |
| --- | --- | --- |
| Drop lakekeeper-authz as a product | Pending | Keep it only as an evaluation artifact until cutover, never shipped; see [architecture section 8](ARCHITECTURE.md#8-decisions-for-the-owner). |
| Decision API v1 shape | Pending | AuthZEN-style, typed obligations and a versioned contract from v1; see [architecture section 5](ARCHITECTURE.md#5-contracts-between-components). |
