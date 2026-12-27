# OpenLineage landscape

Checked **2026-12-27**. Scope: event semantics, facets, versioning, the Spark,
Trino, Airflow and dbt producers, Marquez/DataHub/OpenMetadata consumers, and
catalog versus engine emission responsibilities. Primary specifications, tagged
source and official documentation were read; no integration was executed.

The baseline is **OpenLineage release 1.56.0**, whose core event schema is
**2-0-2**. Those are different version numbers. Facets have independent schema
versions, recorded below. This is a verified baseline, not approval to adopt a
library or a claim that every consumer implements every facet.

## Datopsis baseline and comparison labels

“Us today” means evidence in the reviewed repositories, not upstream capability
merely available to an interim component. The platform currently describes
Lakekeeper/gateway and Trino as interim paths; no datopsis OpenLineage emitter or
consumer qualification was established by these inputs. Catalog main
[`2622d90`](https://github.com/datopsis/datopsis-catalog/tree/2622d90fca410e5ceac246295d152d44c16c5ffe)
contains only its initial repository files; its implementation is a plan. Engine main
contains documentation and repository checks, with no engine implementation.
Thus no row claims current Parity or Better. **Gap** includes planned but
unimplemented/unqualified capabilities; **Won't** is a scope proposal awaiting
an owner decision. Planned alignment is not achieved parity.

Internal inputs, all read on 2026-12-27:

- Platform main [`d9a3d66`](https://github.com/datopsis/datopsis-platform/tree/d9a3d66c3957343fb93ad0d815c5cb9059b24ce4):
  [architecture](../ARCHITECTURE.md), [decisions P1–P7](../DECISIONS.md),
  [HA](../HIGH-AVAILABILITY.md), [multi-site](../MULTI-SITE.md) and
  [engine topology](../ENGINE-TOPOLOGY.md). HA/topology/site details remain proposals.
- The `docs/contracts/` tree is not on this main. Its proposed Decision API v1,
  audit v1 and contract index were read in
  [PR #3 at `870cbe2`](https://github.com/datopsis/datopsis-platform/tree/870cbe20d7f857d750001e398b228f39e6cf76b7/docs/contracts).
  P7 accepts the API shape, not every draft detail. Neither audit nor OpenLineage
  grants permission; current authorization remains authoritative.
- [Catalog PR #2, PLAN sections 4, 6.3 and 8](https://github.com/datopsis/datopsis-catalog/blob/6c4d0ab651d0b713fca167dd0389213016cecaff/docs/PLAN.md):
  draft `6c4d0ab`, 2026-12-26; PostgreSQL transactional outbox, at-least-once
  HTTPS, dataset events for catalog changes, access events for key issuance;
  exact lineage contract still to draft. K4 is planned work, not evidence.
- Engine [PLAN](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/PLAN.md)
  and [DECISIONS E1–E8](https://github.com/datopsis/datopsis-engine/blob/b643872ca770e7fb213f54d9ae949200043fc8b4/docs/DECISIONS.md),
  main `b643872`: bounded single-node, Iceberg-first, remote typed decisions,
  engine enforcement, J0-derived limits and owner-gated expansion. Query lineage
  emission below is a recommendation beyond that plan's catalog follow-up.
- Open platform docs PRs [#8](https://github.com/datopsis/datopsis-platform/pull/8)
  (`44ba696`, guide), [#9](https://github.com/datopsis/datopsis-platform/pull/9)
  (`372aecb`, security), [#10](https://github.com/datopsis/datopsis-platform/pull/10)
  (`e65dea1`, upgrades), [#11](https://github.com/datopsis/datopsis-platform/pull/11)
  (`a0ce883`, query flow), [#12](https://github.com/datopsis/datopsis-platform/pull/12)
  (`b56f4c7`, threats), [#13](https://github.com/datopsis/datopsis-platform/pull/13)
  (`941aae1`, governance), [#14](https://github.com/datopsis/datopsis-platform/pull/14)
  (`5efcf69`, qualification), [#15](https://github.com/datopsis/datopsis-platform/pull/15)
  (`a758149`, support), [#16](https://github.com/datopsis/datopsis-platform/pull/16)
  (`d8ef2d4`, compliance), [#17](https://github.com/datopsis/datopsis-platform/pull/17)
  (`5e0dc34`, operations), [#18](https://github.com/datopsis/datopsis-platform/pull/18)
  (`f21b3c7`, glossary), [#19](https://github.com/datopsis/datopsis-platform/pull/19)
  (`7f7441a`, profiles): reviewed as proposals, not implemented security,
  support, sizing, residency or recovery guarantees.

## Events and versioning

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Event envelope and entities | [Core schema](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/OpenLineage.json) defines event time, producer URI and schema URL; jobs/datasets use namespace and name, runs a UUID. | 2026-12-27; release 1.56.0, core 2-0-2 | No verified emitter. | Catalog outbox planned; exact envelope and identity mapping pending. | Gap | Pin the wire schema and emitting component revision; a generic JSON audit record is insufficient. |
| Run lifecycle | [Run cycle](https://openlineage.io/docs/spec/run-cycle/) correlates a run's events by runId; finite batch execution uses START and COMPLETE/FAIL/ABORT. A retry/restart requires a new runId. | 2026-12-27; documentation 1.56.0, core 2-0-2 | No verified query RunEvents. | Proposed later engine query-attempt lifecycle, with catalog operations distinguished. | Gap | Successful key issuance does not establish query completion or observed data access. |
| Static job/dataset events | [Core schema](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/OpenLineage.json) permits JobEvent without run and DatasetEvent without job/run. These describe metadata independently of execution. | 2026-12-27; core 2-0-2 at release 1.56.0 | No verified static events. | Catalog plan explicitly emits dataset events for metadata changes. | Gap | Catalog metadata can be reported without inventing a transformation job or run. |
| Independent schema versions | [Versioning specification](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/Versioning.md) separates schema/library versions and uses MODEL-REVISION-ADDITION semantics in schema IDs. [Facets](https://openlineage.io/docs/spec/facets/) require immutable schema pointers and replace a same-named facet as a whole. | 2026-12-27; release 1.56.0; core 2-0-2 | No lineage contract pin. | Platform contract review and component pins required; lineage contract still pending. | Gap | Pin core and each facet separately, including custom facets; do not use a moving branch URL or assume partial facet merging. |

## Dataset identity and facets

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Identity across producers | [Naming conventions](https://openlineage.io/docs/spec/naming/) distinguish job and dataset namespaces; [symlinks](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/SymlinksDatasetFacet.json) carry alternate dataset identifiers. | 2026-12-27; docs 1.56.0; SymlinksDatasetFacet 1-0-1 | Stable UUIDs are an architecture requirement; no verified OpenLineage mapping. | Preserve table UUIDs through catalog migration; proposed shared name/alias mapping for engine and external producers. | Gap | Trino, catalog and S3 names can otherwise create separate nodes for one table. Do not replace authorization UUIDs with mutable display names. |
| Schema and table versions | [Schema facet](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/SchemaDatasetFacet.json) supports fields/nested fields; [version facet](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/DatasetVersionDatasetFacet.json) carries a datasetVersion string. | 2026-12-27; release 1.56.0; Schema 1-2-0, DatasetVersion 1-0-1 | No verified emitted facets. | Catalog plan includes schema/version; proposed explicit Iceberg snapshot and schema/commit-version mapping. | Gap | Snapshot ID, schema ID and catalog commit version are different identifiers; schema names/ordinals do not encode stable Iceberg field IDs. |
| Rename and lifecycle changes | [Lifecycle facet](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/LifecycleStateChangeDatasetFacet.json) represents CREATE, ALTER, DROP, OVERWRITE, RENAME and TRUNCATE, with previousIdentifier for rename. | 2026-12-27; release 1.56.0; LifecycleStateChange 1-0-1 | No verified lifecycle events. | Catalog plan covers create/schema/commit/rename/drop; exact operation-to-facet mapping pending. | Gap | Rename must retain identity; drop/recreate under the same name must create a distinct table identity. A DROP event does not prove physical deletion. |
| Run context and hierarchy | [ParentRunFacet](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/ParentRunFacet.json) links parent/root jobs and runs; [ProcessingEngineRunFacet](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/ProcessingEngineRunFacet.json) records engine/adapter version. | 2026-12-27; release 1.56.0; ParentRun 1-2-0, ProcessingEngine 1-1-1 | No verified orchestration/query linkage. | Proposed later engine context and validated parent propagation. | Gap | Link an Airflow/dbt task to its actual query attempt; request, decision, query and run IDs need explicit mapping, not accidental equality. |
| Column-level lineage | [ColumnLineageDatasetFacet](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/ColumnLineageDatasetFacet.json) maps output field names to input namespace/name/field references; transformations describe direct/indirect effects and masking, with dataset-wide dependencies separately representable. | 2026-12-27; release 1.56.0; ColumnLineage 1-2-0 | No verified column lineage. | Proposed later engine extraction from resolved plans, including policy filters/masks; catalog emits only facts it observes. | Gap | A metadata commit does not reveal projections, joins, aggregates or filters. Preserve a separate field-ID mapping through renames; masking metadata is descriptive, not enforcement. |
| Explicit edges and evolving representations | [LineageFacet schema](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/facets/LineageFacet.json) and [job-facet semantics](https://openlineage.io/docs/spec/facets/job-facets/lineage/) describe explicit target/source edges and field lineage. [1.56.0 release notes](https://github.com/OpenLineage/OpenLineage/releases/tag/1.56.0) add opt-in conversion between modern and legacy representations. | 2026-12-27; release 1.56.0; LineageFacet 1-0-0, ColumnLineage 1-2-0 | No representation selected or qualified. | Proposed consumer-tested profile; choose modern/legacy/dual emission explicitly. | Gap | Avoid false all-inputs-to-all-outputs edges. When the lineage facet is present, documented semantics give it precedence; consumer behavior still needs tests. |

## Producers

These are available integrations, not a Datopsis client support commitment.

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Spark producer | [Spark integration](https://openlineage.io/docs/integrations/spark/) uses OpenLineageSparkListener; [column extraction](https://openlineage.io/docs/integrations/spark/spark_column_lineage/) traverses logical plans and is enabled by default, with documented JDBC parsing limitations. | 2026-12-27; OpenLineage integration/docs 1.56.0; no Spark runtime tested | No verified configured Spark lineage producer. | Catalog compatibility work is planned; Spark lineage interoperability is proposed, not committed MVP scope. | Gap | An Iceberg catalog connection does not install a Spark listener or prove plan coverage. Qualify actual Spark/adapter versions and dataset identity. |
| Trino producer | [Trino tagged documentation](https://github.com/trinodb/trino/blob/484/docs/src/main/sphinx/admin/event-listeners-openlineage.md) describes its event-listener plugin, HTTP/console transports and configurable query types; default types are DELETE, INSERT, MERGE, UPDATE and ALTER_TABLE_EXECUTE. | 2026-12-27; Trino 484 | Interim Trino is in the plans; listener enablement/delivery not verified. | Retain Trino until engine cutover; proposed interim listener qualification. | Gap | SELECT coverage must be configured and tested separately. Catalog read grants cannot fill missing query events; inspect query-plan/SQL facets for sensitive content. |
| Airflow producer | [Supported classes](https://airflow.apache.org/docs/apache-airflow-providers-openlineage/stable/supported_classes.html) distinguish basic DAG/task metadata from operator/hook dataset extraction. [Provider requirements](https://airflow.apache.org/docs/apache-airflow-providers-openlineage/stable/index.html) require Airflow >=2.11.0. | 2026-12-27; provider 2.21.2, client/integration-common >=1.55.0 | No verified Airflow deployment/integration. | Proposed external producer interoperability if required by workload inventory. | Gap | Task scheduling edges alone are not dataset lineage. Test the actual operator/hook and parent-query propagation. |
| dbt producer | [Tagged integration README](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/integration/dbt/README.md) documents dbt-ol lifecycle/input/output collection and adapter limits; [official guide](https://openlineage.io/docs/integrations/dbt/) distinguishes artifact and structured-log processing. | 2026-12-27; openlineage-dbt 1.56.0; no dbt runtime tested | No verified dbt integration. | Proposed workload-driven compatibility; no dbt adapter adoption approved. | Gap | dbt model dependencies and engine execution are distinct observations. Validate physical aliases, compiled-SQL coverage and run hierarchy; do not promise universal column lineage. |

## Consumers and delivery

| Capability | What they do (with source link) | Verified on (date + version) | Us today | Us planned | Parity / Better / Gap / Won't | Why |
| --- | --- | --- | --- | --- | --- | --- |
| Marquez consumer | [Tagged OpenLineageResource](https://github.com/MarquezProject/marquez/blob/0.50.0/api/src/main/java/marquez/api/OpenLineageResource.java) accepts run, dataset and job events at POST /api/v1/lineage and exposes lineage retrieval. [README](https://github.com/MarquezProject/marquez/blob/0.50.0/README.md) describes the graph UI and warns its HTTP API is unauthenticated by default. | 2026-12-27; Marquez 0.50.0 | No verified sink. | Catalog plans a configurable endpoint; proposed protected Marquez reference fixture. | Gap | The tagged compatibility table still names 0.49.0 as recommended; do not infer a complete 0.50.0 facet matrix or replay behavior. |
| DataHub consumer | [Tagged integration docs](https://github.com/datahub-project/datahub/blob/v1.10.0/docs/lineage/openlineage.md) describe POST /openapi/openlineage/api/v1/lineage, API-key transport and schema/column-lineage configuration. Native Spark/Airflow plugins are separate options. | 2026-12-27; DataHub v1.10.0 | No verified mapping or delivery. | Proposed endpoint fixture after contract approval; not an approved bundled dependency. | Gap | Verify namespace-to-entity mapping and actual stored edges/facets. An available endpoint does not establish static-event or modern-facet support. |
| OpenMetadata consumer | [Tagged HTTP resource](https://github.com/open-metadata/OpenMetadata/blob/2.1.2-release/openmetadata-service/src/main/java/org/openmetadata/service/resources/lineage/OpenLineageResource.java) accepts RunEvents at /api/v1/openlineage/lineage (COMPLETE by default), with unresolved-dataset results. A separate [ingestion source](https://github.com/open-metadata/OpenMetadata/blob/2.1.2-release/ingestion/src/metadata/ingestion/source/pipeline/openlineage/metadata.py) reads Kafka/Kinesis and considers START/RUNNING/COMPLETE. | 2026-12-27; OpenMetadata 2.1.2-release | No verified mapping or delivery. | Proposed HTTP consumer fixture; broker deployment not in the catalog plan. | Gap | HTTP and broker paths have different semantics. Catalog DatasetEvents cannot be assumed accepted; check mapping, unresolved entities and resulting graph. |
| HTTP delivery and replay | [Java HTTP transport](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/client/java/src/main/java/io/openlineage/client/transports/HttpTransport.java) POSTs events with configurable endpoint, authentication and timeouts. The [core envelope](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/OpenLineage.json) has no standard eventId field. | 2026-12-27; client 1.56.0, core 2-0-2 | No verified outbox/worker. | Catalog draft: transactional outbox, at-least-once HTTPS, bounded retry, dedup by event ID; lineage endpoint outage does not block commits. | Gap | Delivery IDs, dedup protocol, ordering, retention, saturation and failover are unresolved. A runId identifies a run, not each event within it. |
| Access context and metadata protection | [Extensibility rules](https://openlineage.io/docs/spec/facets/) allow project-prefixed custom facets with immutable schemas. [Core run states](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/OpenLineage.json) contain no read-grant/write-grant event type. | 2026-12-27; docs 1.56.0, core 2-0-2 | Audit/governance exist as separate requirements; no reviewed lineage export contract. | Catalog draft leaves access event type to contract; proposed minimal correlated operation context, authenticated export and restricted metadata access. | Gap | Define issuance as issuance, never fabricated data movement. No tokens, keys, row values, sensitive SQL/policy literals or unrestricted metadata export. |
| Bundled lineage server/UI | [Marquez tagged README](https://github.com/MarquezProject/marquez/blob/0.50.0/README.md) describes a separate metadata API, graph UI and PostgreSQL-backed service. | 2026-12-27; Marquez 0.50.0 | No bundled lineage service/UI verified. | Proposed external consumer integration only for the first lineage milestone; owner decision 1. | Won't | Proposal: avoid adding another operated server to the catalog MVP. Customers could choose a consumer; this does not propose dropping event emission. |

## Proposed emission contract and acceptance gaps

These are recommendations for the next platform contract PR, **not new accepted
wire fields, implementation authorization or cutover gates**. The catalog and
engine coordinators must review them before owner approval.

- **Catalog facts:** implement the catalog plan's DatasetEvents for create,
  schema change, snapshot commit, rename and drop. Use standard schema, version
  and applicable lifecycle facets from the pinned profile. Emit the committed
  state from the same transaction as the pointer/outbox change; retain previous
  identity on rename. Define versions for empty tables and metadata-only changes
  rather than inventing a snapshot. Preserve table UUID and Iceberg field-ID
  mappings in a reviewed extension or mapping store without changing standard
  name-based facet semantics. Multi-table transactions need shared correlation,
  without implying transformations between every table in the transaction.
- **Catalog access:** record issuance attempts/outcomes in the durable security
  audit/ledger. For OpenLineage, propose a separate catalog-operation RunEvent
  profile with a project-prefixed facet referencing the target, issuance/request
  and decision IDs, scope and outcome. Use standard lifecycle states for the
  operation; do not invent a READ eventType or emit transformation inputs/outputs
  merely because a key was issued. Exact shape and consumer value need owner
  decision 2. Failed or ambiguous issuance remains audit evidence; issuance is
  neither a physical S3-read receipt nor proof a query finished.
- **Later engine facts:** emit START and an honest terminal state per finite
  query attempt, resolved input tables/snapshots and actual committed outputs.
  Use a new runId for an execution retry, preserving parent/query correlation;
  transport retries resend the same event. Include engine version, validated
  parent/root context and only supported column dependencies from the resolved
  plan, including policy-induced filters/masks. For plain SELECT, do not invent
  a persistent output table. Unknown transformations remain explicitly incomplete.
  A crash without a known outcome must not become a fabricated COMPLETE. E4/E5
  still gate cutover on all retained operations; lineage does not expand the MVP
  to federation/distributed execution.
- **One graph, separate observations:** agree canonical dataset identities and
  tested aliases across catalog, engine, Spark, Trino and dbt. Keep catalog
  metadata changes, access grants, orchestrator tasks and query execution as
  distinct observations joined by correlation. Do not double-count engine and
  catalog evidence as two successful writes, or infer data-flow edges from a
  batch of unrelated metadata updates. Choose legacy/modern/dual facet behavior
  only after consumer fixtures prove the intended edges.
- **Durable export:** define an event delivery identifier distinct from runId,
  its schema/location and each consumer's dedup behavior. Persist before export;
  test replay, reorder, duplicate acknowledgement, worker crash after send,
  poison events and endpoint outages. Bounded retries must retain undelivered
  records for repair/replay, not silently exhaust and discard them. Queue
  capacity, retention, lag alerts and full-disk behavior remain Proposed TBD;
  the draft's “outage never blocks commits” cannot imply unlimited buffering or
  guaranteed delivery after durable capacity is exhausted. Define that tradeoff
  in owner decision 4. Required audit durability is a separate question in #3.
- **Security and recovery:** apply reviewed service identity, trust and egress
  policy to the sink; redact and authorize access to table/field names and
  lineage graphs as potentially sensitive metadata. Correlation IDs are not
  bearer authorization. Keep SQL text and sensitive plan/policy expressions out
  by default. Governance labels inferred from lineage stay suggestions under
  #13, never automatic permission. Preserve outbox IDs/state through qualified
  HA/DR replay; multi-site export must obey residency and fenced ownership, with
  no new offline authorization exception or new RPO/RTO promise.
- **Qualification:** schema validation alone is insufficient. Require fixtures
  proving intended stored table/column edges in each supported consumer for the
  exact event/facet/pin set. Test rename/drop/recreate, nested fields, schema and
  snapshot evolution, aliases, joins/aggregates/filter dependencies, masks,
  cancellation/failure and missing column extraction. Test consumer handling of
  DatasetEvent/JobEvent separately from RunEvent and inspect partial-success
  responses. Follow #14's native amd64/arm64 system-evidence boundary later;
  this documentation review ran none of those integrations.

## Unverified / excluded claims

- Existing interim deployments' listener settings, event delivery and historical
  lineage completeness were not verified. No current parity is inferred.
- No consumer's complete facet/version matrix, custom-facet UI, deduplication or
  Datopsis dataset resolution was tested. OpenMetadata HTTP static-event support
  and modern LineageFacet support across all three consumers remain unverified.
- No universal dbt/Spark/Trino column-lineage coverage, physical read accounting,
  automatic tag propagation, production throughput, HA or cross-site export
  guarantee is established. Unverified features are not additional comparison rows.

## Sources

All were checked on 2026-12-27. Tagged links identify the reviewed bytes; official
pages above showed the versions recorded in their rows. These are source reviews,
not certification or integration results.

- Datopsis primary inputs and captured revisions are listed in **Datopsis
  baseline and comparison labels** above; open PRs remain proposals.
- OpenLineage [release 1.56.0](https://github.com/OpenLineage/OpenLineage/releases/tag/1.56.0),
  [core schema 2-0-2](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/OpenLineage.json),
  [schema versioning](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/spec/Versioning.md),
  [facet schemas at the same tag](https://github.com/OpenLineage/OpenLineage/tree/1.56.0/spec/facets),
  [facets/extensibility](https://openlineage.io/docs/spec/facets/),
  [naming](https://openlineage.io/docs/spec/naming/) and
  [run cycle](https://openlineage.io/docs/spec/run-cycle/).
- Producer sources: [Spark](https://openlineage.io/docs/integrations/spark/),
  [Spark column lineage](https://openlineage.io/docs/integrations/spark/spark_column_lineage/),
  [Trino 484](https://github.com/trinodb/trino/blob/484/docs/src/main/sphinx/admin/event-listeners-openlineage.md),
  [Airflow provider 2.21.2 requirements](https://airflow.apache.org/docs/apache-airflow-providers-openlineage/stable/index.html),
  [Airflow extraction coverage](https://airflow.apache.org/docs/apache-airflow-providers-openlineage/stable/supported_classes.html),
  [dbt integration 1.56.0](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/integration/dbt/README.md)
  and [dbt parsing modes](https://openlineage.io/docs/integrations/dbt/).
- Consumer sources: [Marquez 0.50.0 resource](https://github.com/MarquezProject/marquez/blob/0.50.0/api/src/main/java/marquez/api/OpenLineageResource.java)
  and [README](https://github.com/MarquezProject/marquez/blob/0.50.0/README.md),
  [DataHub v1.10.0 integration docs](https://github.com/datahub-project/datahub/blob/v1.10.0/docs/lineage/openlineage.md),
  [OpenMetadata 2.1.2 HTTP resource](https://github.com/open-metadata/OpenMetadata/blob/2.1.2-release/openmetadata-service/src/main/java/org/openmetadata/service/resources/lineage/OpenLineageResource.java)
  and [broker ingestion source](https://github.com/open-metadata/OpenMetadata/blob/2.1.2-release/ingestion/src/metadata/ingestion/source/pipeline/openlineage/metadata.py).
- Delivery/validation sources: [Java HTTP transport 1.56.0](https://github.com/OpenLineage/OpenLineage/blob/1.56.0/client/java/src/main/java/io/openlineage/client/transports/HttpTransport.java),
  [explicit lineage semantics](https://openlineage.io/docs/spec/facets/job-facets/lineage/)
  and [official compatibility-test methodology](https://openlineage.io/docs/integrations/openlineage_compatibility/compatibility_test/),
  which distinguishes syntax from resulting consumer state.

## Owner decisions

1. **Won't proposal — bundled lineage server/UI:** should the first milestone
   emit to an external configurable consumer without bundling Marquez, DataHub,
   OpenMetadata or a new graph UI? Recommendation: yes; qualify a reference
   consumer first and keep product packaging a separate decision. No event
   emission requirement is retired by this proposal.
2. **Access-event meaning:** how should the catalog expose read/write grants?
   Recommendation: retain mandatory audit/ledger records, and review a separate
   catalog-operation RunEvent plus minimal custom facet; never label a grant as
   observed data movement. Approve the schema and required consumer behavior
   through the platform contract process before implementation.
3. **Emission profile and first consumer:** which pinned event/facet set should
   be qualified? Recommendation: core 2-0-2 and the listed standard facets, with
   Marquez 0.50.0 as an initial reference candidate; explicitly test legacy versus
   LineageFacet behavior. Qualify DataHub/OpenMetadata separately before claiming
   interoperability; their product versions are research pins, not adopted dependencies.
4. **Outbox saturation and recovery:** what happens when durable lineage capacity
   is exhausted? Recommendation: approve measured limits, retention, alerting and
   a declared backpressure/loss policy before production; preserve undelivered
   events and prefer refusing new affected mutations over silently losing lineage.
   This would refine the catalog draft's nonblocking-outage rule and needs its
   coordinator's review. Keep audit failure semantics independent.
5. **Later engine lineage:** when should execution/column lineage become a
   requirement? Recommendation: draft it alongside resolved-plan and query-attempt
   contracts after J0, without expanding E1–E8 scope or delaying catalog metadata
   emission. Promote a row to Parity or Better only with pinned output and
   consumer-state evidence; any Better claim must identify the measured advantage.
