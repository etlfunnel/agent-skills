# Coming from the legacy `client/` folder

In a legacy job the user's code lives in a generated `client/` folder next to a `collection.json` and a `job.json`. A `run` request has no folder: everything the folder holds is sent inside the request itself. This page maps each legacy artifact to its place in the request, so code written for one is moved to the other mechanically. It assumes you have read [hooks.md](hooks.md) (what each hook does), [connectors.md](connectors.md) (the read and write hooks) and [models.md](models.md) (every type).

## The legacy layout

```
client/
  connectors/connector_<id>/iso_entity_<id>/connector.go   a source or destination bridge
  transformers/transformer_<id>/transformer.go             Transformer
  checkpoints/checkpoint_<id>/checkpoint.go                Checkpoint
  backlogs/backlog_<id>/backlog.go                         Backlog
  destinationwrites/destinationwrite_<id>/destinationwrite.go   DestinationWriteRule
  terminates/terminate_<id>/terminate.go                   TerminateRule
  pipelines/flow_<id>/.../bridge.go                        generated wiring, not user code
  userlibraries/userlibrary_<id>.go                        shared helpers
connectors.go                                              generated registration, not user code
collection.json                                            flows, sources, destinations, pipelines
job.json                                                   execution mode, logging, retry, schedule
```

| Legacy artifact | In a request | Notes |
|---|---|---|
| `connectors/.../connector.go` for a source | `props.hooks.sourceQuery` of each pipeline (read modes) or the capture props and hooks (change modes) | One method of the bridge becomes one hook. See [the source bridge](#the-source-bridge-connectorgo-for-a-source). |
| `connectors/.../connector.go` for a destination | `props.hooks.destinationQuery` and `destinationOptions` | See [the destination bridge](#the-destination-bridge-connectorgo-for-a-destination). |
| `transformers/...` | `props.hooks.transform` (one source, or an array run in order) | Same function name; the signature's return type changed — see below. |
| `checkpoints/...` | `props.hooks.checkpoint` | Same. |
| `backlogs/...` | `props.hooks.backlog` | Same. |
| `destinationwrites/...` | `props.hooks.destinationWrite` | Same. |
| `terminates/...` | `props.hooks.terminate` | Same. |
| Setup and teardown fixtures | the **flow's** `props.hooks.setupFixture` and `teardownFixture` | See [hooks.md](hooks.md#fixtures). Legacy also allows a fixture on a pipeline and on the job; a request has them on the flow only. |
| Flow and pipeline orchestrators | the request's `hooks.flowOrchestrator`; the flow's `props.hooks.pipelineOrchestrator` | See [hooks.md](hooks.md#orchestrators). |
| `pipelines/flow_<id>/.../bridge.go` | nothing: the request's `flows[].pipelines[]` replaces it | It only wires the functions above into the pipeline runner. |
| `connectors.go` | nothing | It registers connector types; every connector is registered in the shipped engine. |
| `userlibraries/...` | **not available** | See [User libraries](#user-libraries). |
| `collection.json` | the `run` request | See [collection.json](#collectionjson). |
| `job.json` | the request's `features` and the engine flags | See [job.json](#jobjson). |

## Porting a hook

Four of the five pipeline hooks keep their function name and signature as is; `Transformer` keeps its name but its return type changed from one record to a slice (see below). A legacy file

```go
package client_transformer_16

import (
	"fmt"
	"maps"

	ulib "etlfunnel/execution/client/userlibraries"
	"etlfunnel/execution/models"
)

func Transformer(param *models.TransformerProps) (*models.Record, error) {
	...
}
```

becomes the string value of `transform` (the package name does not matter) once four things are checked:

1. **Imports.** Only the packages in [hooks.md](hooks.md#packages-a-hook-can-import) exist. `etlfunnel/execution/client/userlibraries` does not: copy the helpers the hook uses into the same source.
2. **Go features.** The interpreter does not support everything the compiler does: the `maps` package, `min`, `max`, `clear`, range over an integer or a function, most of `slices` ([hooks.md](hooks.md#writing-go-that-runs-in-a-hook)). The legacy sample above imports `maps` and needs `maps.Copy` replaced by a loop.
3. **Values.** `Record.Data` holds the Go types in [hooks.md](hooks.md#values-in-recorddata). They are the same ones a legacy hook sees from the same connector.
4. **Return type.** `Transformer` now returns `[]*models.Record` instead of `*models.Record` ([hooks.md](hooks.md#transform)): wrap a kept record as `[]*models.Record{param.Record}` (or the new record); `nil, nil` still drops it and a non-nil error still fails it, unchanged.

## The source bridge (`connector.go` for a source)

A legacy source bridge is a struct that implements the connector's whole `coreinterface.IClientDB<X>Source` interface: one `Generate...` method per capture method and `FetchRecords`. The methods the flow does not use panic with `unimplemented`. The job's `captureMethod` (a number) picks the method that runs.

```go
func (d *IUseConnector) GenerateQuery(param *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {
	return &models.PostgresSourceQueryOptions{Query: "SELECT id, name FROM orders"}, nil
}
func (d *IUseConnector) GenerateWAL(param *models.PostgresSourceWAL) (*models.PostgresSourceWALOptions, error) {
	panic("unimplemented")
}
```

In a request the capture method is the flow's `capture` name (absent means the query mode), and the method's body becomes either a hook or props:

- **Query modes** (the first row of each connector below) become `props.hooks.sourceQuery`, whose entry function and types are those of the bridge method. The body is copied; the receiver and the `panic` stubs are dropped.
- **Change modes** take the options struct's plain fields as **props** of the pipeline, and its function-valued field (`ParseFn`) as the `parse` hook. The legacy method returns the whole struct, props and function together.
- **User-defined** becomes `props.hooks.fetch` with the entry function `FetchRecords`.

Per connector, with the legacy `captureMethod` number:

| Connector | Legacy `captureMethod` | Legacy method | In a request |
|---|---|---|---|
| PostgreSQL (3) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 notification | `GenerateNotification` | `"capture": "notification"` ([connectors.md](connectors.md#postgresql-change-capture-notifications)) |
| | 3 WAL | `GenerateWAL` | `"capture": "wal"` ([connectors.md](connectors.md#postgresql-change-capture-wal)) |
| | 4 user defined | `FetchRecords` | `"capture": "userDefined"` |
| MySQL (1), MariaDB (2) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 binlog | `GenerateBinLog` | `"capture": "binlog"` ([connectors.md](connectors.md#mysql-and-mariadb-change-capture-binlog)) |
| | 3 user defined | `FetchRecords` | `"capture": "userDefined"` |
| SQL Server (4) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 service broker | `GenerateServiceBroker` | `"capture": "serviceBroker"` ([connectors.md](connectors.md#sql-server-change-capture-service-broker)) |
| | 3 CDC | `GenerateCDC` | `"capture": "cdc"` ([connectors.md](connectors.md#sql-server-change-capture-cdc)) |
| | 4 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Oracle (5) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 CDC | `GenerateCDC` | `"capture": "cdc"` ([connectors.md](connectors.md#oracle-change-capture-cdc-logminer)) |
| | 3 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Redis (6) | 1 keys | `GenerateKeys` | `sourceQuery` |
| | 2 streams | `GenerateStreams` | `"capture": "streams"` ([connectors.md](connectors.md#redis-change-capture-streams)) |
| | 3 keyspace | `GenerateKeyspace` | `"capture": "keyspace"` ([connectors.md](connectors.md#redis-change-capture-keyspace-notifications)) |
| | 4 user defined | `FetchRecords` | `"capture": "userDefined"` |
| RabbitMQ (7) | 1 queue | `GenerateQueue` | `sourceQuery` |
| | 2 exchange | `GenerateExchange` | `"capture": "exchange"` ([connectors.md](connectors.md#rabbitmq-change-capture-exchanges)) |
| | 3 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Kafka (8) | 1 topic subscription | `GenerateSubscription` | `sourceQuery` |
| | 2 partition assignment | `GenerateAssignment` | `"capture": "assignment"` ([connectors.md](connectors.md#kafka-change-capture-partition-assignment)) |
| | 3 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Elasticsearch (9) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Qdrant (25) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| GraphQL (26) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| SOAP (27) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| MongoDB (10) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 change stream | `GenerateStream` | `"capture": "changeStream"` ([connectors.md](connectors.md#mongodb-change-capture-change-streams-and-oplog)) |
| | 3 oplog trailing | `GenerateOplogTrailing` | `"capture": "oplog"` |
| | 4 user defined | `FetchRecords` | `"capture": "userDefined"` |
| REST API (11) | 1 pagination | `GeneratePaginateRequest` | `sourceQuery` |
| | 2 webhook | `GenerateWebhookRequest` | `"capture": "webhook"` ([connectors.md](connectors.md#rest-change-capture-webhook-and-cursor)) |
| | 3 cursor | `GenerateCursorRequest` | `"capture": "cursor"` |
| | 4 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Cassandra (12) | 1 query | `GenerateCQLQuery` | `sourceQuery` |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| CSV, JSON, Excel, Parquet, Avro, fixed-width (13 to 18) | 1 full scan | `GenerateScan` | `sourceQuery` |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| Snowflake (20) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 stream | `GenerateStream` | `"capture": "stream"` ([connectors.md](connectors.md#snowflake-change-capture-streams)) |
| | 2 user defined | `FetchRecords` | `"capture": "userDefined"` |
| BigQuery (21) | 1 query | `GenerateQuery` | `sourceQuery` |
| | 2 storage read | `GenerateStorageRead` | `"capture": "storage"` ([connectors.md](connectors.md#google-bigquery-21)) |
| | 3 user defined | `FetchRecords` | `"capture": "userDefined"` |

The change-mode props use the camelCase of the option field (`ChannelName` is `channelName`, `StartFile` is `startFile`); the exact list per mode, what is required and what is rejected is in [connectors.md](connectors.md). Where the options struct holds a value JSON cannot express, the prop takes an extended-JSON form (for example a Mongo timestamp, [connectors.md](connectors.md#mongodb-change-capture-change-streams-and-oplog)).

## The destination bridge (`connector.go` for a destination)

A legacy destination bridge implements `coreinterface.IClientDB<X>Dest`: `GenerateQuery(param *models.<X>DestQuery) ([]*models.<X>DestQueryPayload, error)` and `GenerateOptions(param *models.<X>DestQuery) (*models.<X>DestOptions, error)`. In a request they are `props.hooks.destinationQuery` and `props.hooks.destinationOptions`, with the same entry names and types ([connectors.md](connectors.md#writing-destinations)). The flow names the destination with `"destination": "<registered name>"`.

## `collection.json`

| Legacy field | In a request |
|---|---|
| `flowDefinition[].flow.name` | `flows[].name` |
| `flowDefinition[].source` (`name`, `connectionParams`, `type`, `captureMethod`) | `flows[].source` names a registered connection; its `config` is `connectionParams` and its `type` is `type` (set by `register`, [protocol.md](protocol.md)); `captureMethod` is `flows[].capture` |
| `flowDefinition[].destination` | `flows[].destination` (a registered name); absent means the agent destination, which streams rows to the client |
| `flowDefinition[].auxiliaryHub` | `flows[].auxiliary` (a registered name); one per flow, as in legacy |
| `flowDefinition[].pipelines[]` | `flows[].pipelines[]` with `name` and `props` |
| a pipeline's `transformers`, `checkpoint`, `backlog`, `terminate`, `destinationWrite` | the matching keys of the pipeline's `props.hooks` |
| a pipeline's `sourceIsolationEntity`, `destinationIsolationEntity` | not available: a pipeline reads from the flow's one source and writes to its one destination |
| a pipeline's own `setupFixture` and `teardownFixture` | not available: fixtures sit on the flow |
| `flowDefinition[].setupFixture`, `teardownFixture` | the flow's `props.hooks.setupFixture` and `teardownFixture` |
| `flowDefinition[].pipelineOrchestratorDefinition` | the flow's `props.hooks.pipelineOrchestrator` |
| `flowOrchestratorDefinition` | the request's `hooks.flowOrchestrator` |
| the collection's own `setupFixture` and `teardownFixture` | not available: use the flow-level fixtures |
| `props` on a pipeline or a flow | the same `props` object |

The connection configs are the same objects as in `connectionParams` (JSON text in `collection.json`, an object in `register`); see [connectors.md](connectors.md) for every field of each type.

## `job.json`

| Legacy field | In a request |
|---|---|
| `pipelinesExecutionMode` (`1` sequential, `2` optimal parallel, `3` all parallel) | `features.execution.mode` (`sequential`, `optimal_parallel`, `all_parallel`); default `all_parallel` |
| `loggingLevel`, `logSink`, `metricLogDisabled` | `features.logs.run`, `features.logs.level`, `features.logs.metric`; the sink is always the event stream |
| `emitRowMeta` | `features.meta` |
| `retryPolicy`, `executionConfigJSON` (schedule), `runConfigJSON`, `tracing`, `tags`, `purpose` | not available: a request is one run, started by the client, with no retry, schedule or trace file |
| the job's setup and teardown fixtures | not available: use the flow-level fixtures |

## User libraries

`client/userlibraries` is a package of helpers shared by the hooks of a job. A hook cannot import it, and hooks cannot import each other. The helpers a hook uses have to be copied into its source. If several hooks of one pipeline need the same helper, each carries its own copy; this is deliberate, so each hook is a self-contained string.

Helpers that held state across hooks (for example a watermark kept in a package-level variable) do not share it: each hook of each pipeline has its own interpreter. Keep shared state in the **auxiliary connection**, as the legacy hooks do for checkpoints and backlogs, or in a file.

## What has no equivalent

- Scheduling, retries and run history: each `run` is one execution.
- Tracing output.
- Per-pipeline connection isolation, per-pipeline fixtures, job-level and collection-level fixtures.
- The `userlibraries` import.
- Reaching several destinations from one flow: a flow has one `destination`; use several flows.

Everything else a legacy `client/` folder can hold is expressible in a request: every read mode of every connector, every write, and all of the hooks.
