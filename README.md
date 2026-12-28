# datopsis-platform

Architecture and coordination home for the datopsis secure lakehouse platform.
This public Apache-2.0 repository holds architecture, cross-component contract
specifications (Decision API and audit schema), the platform roadmap, and new
platform decisions.

- [Documentation guide and topic roadmap](docs/README.md)
- [Platform architecture and roadmap](docs/ARCHITECTURE.md)
- [Platform decisions](docs/DECISIONS.md)
- [Repository and contract-change rules](AGENTS.md)

The datopsis coordinator (@thread:thr_wi7daqhj3b) owns this repository and serves
as the hub for component coordinators. The owner approves every merge.
Cross-component contract changes start here, with review by the datopsis
coordinator and every affected component coordinator before owner approval.
Component repos pin their implemented contract versions; system tests in
`lakehouse-integration` prove the pins work together.

Historical decisions remain in
[lakehouse-integration/docs/DECISIONS.md](https://github.com/datopsis/lakehouse-integration/blob/main/docs/DECISIONS.md).
They are linked here, never moved.
