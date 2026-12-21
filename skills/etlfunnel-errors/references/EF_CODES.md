# ETLFunnel — EF Code Reference

> Structured event codes for `metric.log`. Every metric event carries a `code` field so events can be filtered, alerted on, and documented unambiguously.
>
> Format: `EF-{category}{number}`
> - `M` — metric/lifecycle events (emitted to `metric.log`)
> - `E` — error codes (run.log, to be added incrementally — see [Planned: EF-E codes](#planned-ef-e-codes))
>
> The string value (`"EF-E101"`, etc.) never changes — it's what's queried in Grafana/Loki dashboards. The Go identifier is
> what changes here: every code has a named constant in [`errorcodes`](../errorcodes), `errorcodes.SourceProducerFailed`
> rather than a bare string, the same way `net/http` names `http.StatusNotFound` instead of a bare `404`. `errorcodes/public.go`
> holds the codes a hook could plausibly recognize or stamp onto its own error (per-stage, per-connector); `internal.go` holds
> the rest (orchestration, process-lifecycle, metric/telemetry) and is engine-only, never synced to the studio's `execution/` SDK.

---

## EF-M: Metric Events

### Pipeline Lifecycle

| Code | Go name | `msg` | `end_reason` | Emitted by | Description |
|---|---|---|---|---|---|
| `EF-M001` | `errorcodes.PipelineStarted` | `pipeline started` | — | `bridge.go` | Pipeline has initialised and is about to begin processing records. |
| `EF-M002` | `errorcodes.PipelineCompletedSuccess` | `pipeline complete` | `success` | `bridge.go` | Pipeline finished cleanly — source exhausted, no errors. |
| `EF-M003` | `errorcodes.PipelineCompletedFailure` | `pipeline complete` | `failure` | `bridge.go` | Pipeline stopped due to an unrecoverable error (connection error, etc.). |
| `EF-M004` | `errorcodes.PipelineCompletedTerminated` | `pipeline complete` | `terminated` | `bridge.go` | Pipeline was stopped early by a terminate rule (e.g. idle timeout, row limit). |
| `EF-M005` | `errorcodes.PipelineCompletedWithErrors` | `pipeline complete` | `completed_with_errors` | `bridge.go` | Pipeline ran to the end and nothing failed, but the destination rejected one or more records. |

**Fields on `EF-M001`:** `job_pid`

**Fields on `EF-M002/003/004/005`:** `rows_source_read`, `rows_dest_committed`, `rows_transform_failed`, `rows_backlog_count`, `uptime_ms`, `end_reason`

---

### Pipeline Stats

| Code | Go name | `msg` | Emitted by | Description |
|---|---|---|---|---|
| `EF-M010` | `errorcodes.PipelineStatsSnapshot` | `pipeline stats` | `bridge.go` | Periodic snapshot (every 60 s) of counters while pipeline is running. |

**Fields:** `rows_source_read`, `rows_dest_committed`, `rows_transform_failed`, `rows_backlog_count`, `uptime_ms`

---

### Flow Lifecycle

| Code | Go name | `msg` | `event` | Emitted by | Description |
|---|---|---|---|---|---|
| `EF-M020` | `errorcodes.FlowStarted` | `pipeline event` | `flow_started` | _(not yet wired)_ | Flow has started execution. |
| `EF-M021` | `errorcodes.FlowStopped` | `pipeline event` | `flow_stopped` | _(not yet wired)_ | Flow has completed or been cancelled. |

---

### Rule Events

| Code | Go name | `msg` | `event` | Emitted by | Description |
|---|---|---|---|---|---|
| `EF-M030` | `errorcodes.TerminateRuleTriggered` | `pipeline event` | `terminate_rule_triggered` | `bridge.go` | A termination rule evaluated to true and stopped the pipeline. |
| `EF-M031` | `errorcodes.DestinationRuleChanged` | `pipeline event` | `dest_rule_change` | `bridge.go` (`processRecords`) | Destination write rule changed the batch size mid-run. Only fires when the new size actually differs from the current one. |
| `EF-M032` | `errorcodes.BacklogTriggered` | `pipeline event` | `backlog_triggered` | `bridge.go` (`handleBacklog`) | A record was queued to the backlog handler instead of failing the pipeline. |
| `EF-M033` | `errorcodes.CheckpointTriggered` | `pipeline event` | `checkpoint_triggered` | `bridge.go` (`handleCheckpoint`) | checkpointFunc ran. Rate-limited to at most once per `checkpointMetricInterval` (60s) per pipeline -- checkpointFunc itself has no internal rate limiting and can run on every committed batch, so this throttle is on the metric emission only, not on checkpointing itself. |

**Fields on `EF-M030`:** `rule`, `reason`

**Fields on `EF-M031`:** `dest_rule` (`increase` \| `decrease`), `old_batch_size`, `new_batch_size`

**Fields on `EF-M032`:** `backlog_action` (`transform` \| `destination` \| `none` -- the `FailureStage` that triggered it)

**Fields on `EF-M033`:** `checkpoint` (`continue` \| `stop`)

---

### Network / Connection

| Code | Go name | `msg` | `event` | Emitted by | Description |
|---|---|---|---|---|---|
| `EF-M040` | `errorcodes.NetworkErrorDetected` | `pipeline event` | `network_error` | `contexts/pipeline.go` | A connection error was detected; pipeline context is cancelled and failure handling begins. |

**Fields:** `error`

---

### Control Flow

| Code | Go name | `msg` | `event` | Emitted by | Description |
|---|---|---|---|---|---|
| `EF-M050` | `errorcodes.PipelineRetried` | `pipeline event` | `retry` | `contexts/collection.go` | Pipeline is being retried after a failure. Exponential back-off may apply. |

**Fields:** `attempt`

---

### Alerts

| Code | Go name | `msg` | Emitted by | Description |
|---|---|---|---|---|
| `EF-M060` | `errorcodes.PipelineAlert` | `pipeline alert` | `logger/logger.go` (`emitAlert`) | Emitted automatically on every `.Error()` call across system, collection, flow, and pipeline loggers. The `code` field carries the caller's own EF code (e.g. `EF-E608`) when the triggering `.Error()` call included one via `zap.String("code", ...)`; `EF-M060` is used as the `code` value only as a fallback, for the rare `.Error()` call that passes no code. |

**Fields:** `code` (the propagated `EF-Exxx`/`EF-Mxxx` code, or `EF-M060` if the caller passed none), `scope` (`system` \| `collection` \| `flow` \| `pipeline`), `error`

---

## EF-E: Error Codes (run.log)

### EF-E1xx — Source errors

| Code | Go name | `message` | Emitted by |
|---|---|---|---|
| `EF-E101` | `errorcodes.SourceProducerFailed` | Source producer failed to produce records | `bridge.go` |
| `EF-E102` | `errorcodes.SourceProducerNilReader` | Source producer returned nil reader | `bridge.go` |
| `EF-E103` | `errorcodes.SourceCleanupFailed` | Source cleanup failed | `bridge.go` |

---

### EF-E2xx — Destination errors

| Code | Go name | `message` | Emitted by |
|---|---|---|---|
| `EF-E201` | `errorcodes.DestinationConsumeFailed` | Failed to consume record at destination | `bridge.go` (`consumeRecord`) |
| `EF-E202` | `errorcodes.DestinationFlushFailed` | Destination flush failed | `bridge.go` (`flushPipeline`) |
| `EF-E203` | `errorcodes.BacklogHandlerFailed` | Backlog handler failed | `bridge.go` (`handleBacklog`) |
| `EF-E204` | `errorcodes.CheckpointHandlerFailed` | Checkpoint handler failed | `bridge.go` (`handleCheckpoint`); stops the pipeline, ends `failure` |
| `EF-E205` | `errorcodes.DestinationRejectedRecords` | Destination rejected records (per-record results, no call-level error); fields `rejected`, `first_cause` | `bridge.go` (`logRejected`) |

---

### EF-E3xx — Connection / network errors

| Code | Go name | `message` | Emitted by |
|---|---|---|---|
| `EF-E301` | `errorcodes.FlowOrchestrationSourceConnectFailed` | Failed to connect to source for flow orchestration | `manager/orchestration.go` |
| `EF-E302` | `errorcodes.FlowOrchestrationDestinationConnectFailed` | Failed to connect to destination for flow orchestration | `manager/orchestration.go` |
| `EF-E303` | `errorcodes.FlowOrchestrationAuxiliaryConnectFailed` | Failed to connect to auxiliary hub for flow orchestration | `manager/orchestration.go` (Warn) |
| `EF-E304` | `errorcodes.PipelineOrchestrationSourceConnectFailed` | Failed to connect to source for pipeline orchestration | `manager/orchestration.go` |
| `EF-E305` | `errorcodes.PipelineOrchestrationDestinationConnectFailed` | Failed to connect to destination for pipeline orchestration | `manager/orchestration.go` |
| `EF-E306` | `errorcodes.PipelineOrchestrationAuxiliaryConnectFailed` | Failed to connect to auxiliary hub for pipeline orchestration | `manager/orchestration.go` |
| `EF-E307` | `errorcodes.FlowFixtureSourceConnectFailed` | Failed to connect to source for flow fixture | `manager/fixture.go` |
| `EF-E308` | `errorcodes.FlowFixtureDestinationConnectFailed` | Failed to connect to destination for flow fixture | `manager/fixture.go` |
| `EF-E309` | `errorcodes.FlowFixtureAuxiliaryConnectFailed` | Failed to connect to auxiliary hub for flow fixture | `manager/fixture.go` (Warn) |

---

### EF-E4xx — Transform / logic errors

| Code | Go name | `message` | Emitted by |
|---|---|---|---|
| `EF-E401` | `errorcodes.TransformFailed` | Record transformation failed | `bridge.go` (`processRecords`) |
| `EF-E402` | `errorcodes.TerminateCheckFailed` | Custom termination check failed | `contexts/common.go` |

---

### EF-E5xx — System / setup errors

| Code | Go name | `message` | Emitted by | Notes |
|---|---|---|---|---|
| `EF-E501` | `errorcodes.PipelineInitFailed` | Pipeline initialization failed | `bridge.go` | Source or destination Init() failed |
| `EF-E502` | `errorcodes.TerminateRuleRegisterFailed` | Failed to register termination rule | `bridge.go` | |
| `EF-E503` | `errorcodes.BatchTuneRegisterFailed` | Failed to register batch tune | `bridge.go` | |
| `EF-E510` | `errorcodes.PipelineOrchestrationConfigInvalid` | Invalid pipeline orchestration config | `manager/orchestration.go` | Missing entityBaseName |
| `EF-E511` | `errorcodes.CollectionDefinitionCopyFailed` | Failed to copy collection definition | `manager/collection_manager.go` | Deep copy error |
| `EF-E512` | `errorcodes.WorkingDirectoryUnavailable` | Failed to get current directory | `manager/collection_loader.go`, `manager/shutdown_manager.go`, `manager/job_manager.go` | |
| `EF-E513` | `errorcodes.CollectionDefinitionReadFailed` | Failed to read collection definition JSON file | `manager/collection_loader.go` | |
| `EF-E514` | `errorcodes.ExecutablePathUnavailable` | Failed to get executable path | `manager/collection_loader.go`, `manager/shutdown_manager.go`, `manager/job_manager.go` | |
| `EF-E515` | `errorcodes.CollectionDefinitionNotFound` | Failed to read collection definition from either directory | `manager/collection_loader.go` | Both cwd and exe dir tried |
| `EF-E516` | `errorcodes.ShutdownFilePathNotFound` | Failed to find shutdown file path | `main.go` | |
| `EF-E517` | `errorcodes.DecryptionKeyInvalid` | Invalid decryption key | `main.go` | `--decryption-key` argument failed to validate |
| `EF-E518` | `errorcodes.ConnectionParamsDecryptFailed` | Failed to decrypt connection params; process cannot continue | `manager/connect.go` | Unrecoverable, process exits |
| `EF-E519` | `errorcodes.JobDefinitionReadFailed` | Failed to read job definition JSON file | `manager/job_manager.go` | |
| `EF-E520` | `errorcodes.FlowFixtureFailed` | Flow fixture failed | `manager/fixture.go` | Setup or teardown fixture |
| `EF-E521` | `errorcodes.JobDefinitionNotFound` | Failed to read job definition from either directory | `manager/job_manager.go` | Both cwd and exe dir tried |
| `EF-E530` | `errorcodes.UncaughtPanic` | Uncaught panic | `logger/logger.go` (`HandlePanic`) | Process will exit |
| `EF-E531` | `errorcodes.PipelineConnectFailed` | Pipeline connection could not be established | `manager/flow.go` | Pipeline reports `failure` |
| `EF-E532` | `errorcodes.PipelineConnectionLost` | Connection lost during a pipeline run | `core/pipelinerunner/pipelinerunner.go` | Pipeline reports `failure` |
| `EF-E540` | `errorcodes.ShutdownTimedOut` | Graceful shutdown timed out | `shutdown/signal.go` (Warn) | Forced exit after 30 s |
| `EF-E550` | `errorcodes.FlowOrchestrationFailed` | Flow orchestration failed | `manager/orchestration.go` | Flow orchestrator hook returned an error or panicked; the run fails |
| `EF-E551` | `errorcodes.FlowRetriesExceeded` | Flow exceeded max retries | `contexts/collection.go` (Warn), `manager/orchestration.go` | Message text currently varies by call site — see note below |
| `EF-E560` | `errorcodes.PipelineRetriesExceeded` | Pipeline exceeded max retries | `contexts/collection.go` (Warn) | |

> **Note on `EF-E551`:** this table previously listed it as unused; it's
> actually live, but its three call sites use three different message
> strings for what's nominally the same code (`"Flow exceeded max
> retries"`, `"Flow exceeded max retries during orchestration"`, and a
> much longer System-scope message in `manager/orchestration.go`). That's
> a code-granularity question — whether these are really the same event or
> need separate codes — not a text-formatting one, so it's left as-is here
> rather than folded into this pass.

---

### EF-E6xx — Source connector errors

Per-connector, per-category codes (not per log line — see [Adding a new code](#adding-a-new-code)). Each connector gets 2-6 codes grouped by failure kind (dispatch/config, capture/read, decode/parse, protocol/CDC), covering every `.Error()`/`.Warn()` call in that connector's `executor.go` and `implementation.go`.

| Code | Go name | Connector | Category | Emitted by |
|---|---|---|---|---|
| `EF-E601` | `errorcodes.AvroDispatchError` | Avro | Dispatch/config error | `core/source/avro/executor.go` |
| `EF-E602` | `errorcodes.AvroReadError` | Avro | Read/decode error | `core/source/avro/implementation.go` |
| `EF-E603` | `errorcodes.CassandraDispatchError` | Cassandra | Dispatch/config error | `core/source/cassandra/executor.go` |
| `EF-E604` | `errorcodes.CassandraReadError` | Cassandra | Read/iterate error | `core/source/cassandra/implementation.go`; a non-connection error (for example a missing table) fails the pipeline |
| `EF-E605` | `errorcodes.CSVDispatchError` | CSV | Dispatch/config error | `core/source/csv/executor.go` |
| `EF-E606` | `errorcodes.CSVReadError` | CSV | Read/decode error | `core/source/csv/implementation.go` |
| `EF-E607` | `errorcodes.ElasticDispatchError` | Elasticsearch | Dispatch/config error | `core/source/elastic/executor.go`, `implementation.go` |
| `EF-E608` | `errorcodes.ElasticRequestError` | Elasticsearch | Request execution error | `core/source/elastic/executor.go`, `implementation.go` |
| `EF-E609` | `errorcodes.ElasticDecodeError` | Elasticsearch | Decode/response error | `core/source/elastic/implementation.go` |
| `EF-E610` | `errorcodes.ExcelDispatchError` | Excel | Dispatch/config error | `core/source/excel/executor.go` |
| `EF-E611` | `errorcodes.ExcelReadError` | Excel | Read/decode error | `core/source/excel/implementation.go` |
| `EF-E612` | `errorcodes.FixedWidthDispatchError` | FixedWidth | Dispatch/config error | `core/source/fixedwidth/executor.go` |
| `EF-E613` | `errorcodes.FixedWidthReadError` | FixedWidth | Read/decode error | `core/source/fixedwidth/implementation.go` |
| `EF-E614` | `errorcodes.JSONDispatchError` | JSON | Dispatch/config error | `core/source/json/executor.go` |
| `EF-E615` | `errorcodes.JSONReadError` | JSON | Read/decode error | `core/source/json/implementation.go` |
| `EF-E616` | `errorcodes.KafkaDispatchError` | Kafka | Dispatch/config error | `core/source/kafka/executor.go` |
| `EF-E617` | `errorcodes.KafkaConsumeError` | Kafka | Consume/capture error | `core/source/kafka/implementation.go` (Warn) |
| `EF-E618` | `errorcodes.MariaDispatchError` | Maria | Dispatch error | `core/source/maria/executor.go` |
| `EF-E619` | `errorcodes.MariaReadError` | Maria | Query read error | `core/source/maria/executor.go`, `implementation.go` |
| `EF-E620` | `errorcodes.MariaCDCError` | Maria | Binlog/CDC error | `core/source/maria/executor.go`, `implementation.go` |
| `EF-E621` | `errorcodes.MongoDispatchError` | MongoDB | Dispatch error | `core/source/mongodb/executor.go` |
| `EF-E622` | `errorcodes.MongoQueryBuildError` | MongoDB | Query-build error | `core/source/mongodb/executor.go` |
| `EF-E623` | `errorcodes.MongoReadError` | MongoDB | Capture/read error | `core/source/mongodb/implementation.go` |
| `EF-E624` | `errorcodes.MongoDecodeError` | MongoDB | Decode error | `core/source/mongodb/implementation.go` |
| `EF-E625` | `errorcodes.MicrosoftServerDispatchError` | MSSQL | Dispatch error | `core/source/mssql/executor.go` |
| `EF-E626` | `errorcodes.MicrosoftServerReadError` | MSSQL | Query read error | `core/source/mssql/executor.go`, `implementation.go` |
| `EF-E627` | `errorcodes.MicrosoftServerServiceBrokerError` | MSSQL | Service broker error | `core/source/mssql/executor.go`, `implementation.go` |
| `EF-E628` | `errorcodes.MicrosoftServerCDCError` | MSSQL | CDC/LSN error | `core/source/mssql/executor.go`, `implementation.go` |
| `EF-E629` | `errorcodes.MySQLDispatchError` | MySQL | Dispatch error | `core/source/mysql/executor.go` |
| `EF-E630` | `errorcodes.MySQLReadError` | MySQL | Query read error | `core/source/mysql/executor.go`, `implementation.go` |
| `EF-E631` | `errorcodes.MySQLCDCError` | MySQL | Binlog/CDC error | `core/source/mysql/executor.go`, `implementation.go` |
| `EF-E632` | `errorcodes.OracleDispatchError` | Oracle | Dispatch error | `core/source/oracle/executor.go` |
| `EF-E633` | `errorcodes.OracleReadError` | Oracle | Query read error | `core/source/oracle/executor.go`, `implementation.go` |
| `EF-E634` | `errorcodes.OracleCDCError` | Oracle | CDC error | `core/source/oracle/executor.go`, `implementation.go` |
| `EF-E635` | `errorcodes.ParquetDispatchError` | Parquet | Dispatch/config error | `core/source/parquet/executor.go` |
| `EF-E636` | `errorcodes.ParquetReadError` | Parquet | Read/decode error | `core/source/parquet/implementation.go` |
| `EF-E637` | `errorcodes.PostgresDispatchError` | Postgres | Dispatch error | `core/source/postgres/executor.go` |
| `EF-E638` | `errorcodes.PostgresReadError` | Postgres | Query read error | `core/source/postgres/executor.go`, `implementation.go` |
| `EF-E639` | `errorcodes.PostgresNotifyError` | Postgres | NOTIFY-based CDC error | `core/source/postgres/implementation.go` |
| `EF-E640` | `errorcodes.PostgresReplicationError` | Postgres | Logical replication protocol error | `core/source/postgres/implementation.go` |
| `EF-E641` | `errorcodes.PostgresWALDecodeError` | Postgres | WAL decode error | `core/source/postgres/implementation.go` |
| `EF-E642` | `errorcodes.RabbitMQDispatchError` | RabbitMQ | Dispatch error | `core/source/rabbitmq/executor.go` |
| `EF-E643` | `errorcodes.RabbitMQExecuteError` | RabbitMQ | Execute error | `core/source/rabbitmq/executor.go` |
| `EF-E644` | `errorcodes.RabbitMQAckError` | RabbitMQ | Ack/protocol error | `core/source/rabbitmq/implementation.go` |
| `EF-E645` | `errorcodes.RabbitMQParseError` | RabbitMQ | Parse error | `core/source/rabbitmq/implementation.go` (Warn) |
| `EF-E646` | `errorcodes.RedisDispatchError` | Redis | Dispatch error | `core/source/redis/executor.go` |
| `EF-E647` | `errorcodes.RedisExecuteError` | Redis | Execute error | `core/source/redis/executor.go` |
| `EF-E648` | `errorcodes.RedisReadError` | Redis | Key/pubsub/scan read error | `core/source/redis/implementation.go` |
| `EF-E649` | `errorcodes.RedisStreamError` | Redis | Stream/consumer-group error | `core/source/redis/implementation.go` |
| `EF-E650` | `errorcodes.RESTAPIDispatchError` | REST API | Dispatch error | `core/source/restapi/executor.go` |
| `EF-E651` | `errorcodes.RESTAPIRequestBuildError` | REST API | Request-build error | `core/source/restapi/executor.go` |
| `EF-E652` | `errorcodes.RESTAPIRequestExecuteError` | REST API | Request-execute error | `core/source/restapi/implementation.go` |
| `EF-E653` | `errorcodes.RESTAPIExtractError` | REST API | Extract/decode error | `core/source/restapi/implementation.go` |
| `EF-E654` | `errorcodes.RESTAPIWebhookError` | REST API | Webhook server error | `core/source/restapi/implementation.go` (Warn on shutdown) |
| `EF-E664` | `errorcodes.AdhocSourceBridgeError` | Ad-hoc | **Dead code — see note below.** Constant still declared, but the `adhoc/` package it belonged to was deleted along with `dfshell`/yaegi on 2026-12-03 and nothing emits this code anymore. | — (`adhoc/adhoc.go`, deleted) |
| `EF-E665` | `errorcodes.AdhocConnectivityTestFailed` | Ad-hoc | **Dead code — see note below.** Same removal; zero emission sites remain in the engine. | — (`adhoc/test.go`, deleted) |
| `EF-E666` | `errorcodes.QdrantDispatchError` | Qdrant | Dispatch/config error (unknown capture method, unsupported query type, invalid filter) | `core/source/qdrant/executor.go`, `implementation.go` |
| `EF-E667` | `errorcodes.QdrantRequestError` | Qdrant | Request execution error (scroll, get or search failed, for example a missing collection) | `core/source/qdrant/executor.go`, `implementation.go` |
| `EF-E668` | `errorcodes.GraphQLDispatchError` | GraphQL | Dispatch/config error (unknown capture method, the query hook failed) | `core/source/graphql/executor.go` |
| `EF-E669` | `errorcodes.GraphQLRequestError` | GraphQL | Request execution error (the endpoint was unreachable or answered with an HTTP error and no GraphQL errors) | `core/source/graphql/implementation.go` |
| `EF-E670` | `errorcodes.GraphQLResponseError` | GraphQL | Response error: the response carried a non-empty `errors` array, or the rows could not be extracted at DataPath (path missing, not a list or connection, or no `pageInfo` when paging) | `core/source/graphql/implementation.go` |
| `EF-E671` | `errorcodes.SOAPDispatchError` | SOAP | Dispatch/config error (unknown capture method, the query hook failed) | `core/source/soap/executor.go` |
| `EF-E672` | `errorcodes.SOAPRequestError` | SOAP | Request execution error (the endpoint was unreachable, answered with an HTTP error and no Fault, or did not answer with XML) | `core/source/soap/implementation.go` |
| `EF-E673` | `errorcodes.SOAPResponseError` | SOAP | Response error: the response carried a SOAP Fault, or the rows could not be extracted at DataPath | `core/source/soap/implementation.go` |
| `EF-E674` | `errorcodes.RawFileDispatchError` | RawFile | Dispatch/config error | `core/source/rawfile/executor.go` |
| `EF-E675` | `errorcodes.RawFileReadError` | RawFile | Read/decode error | `core/source/rawfile/implementation.go` |
| `EF-E676` | `errorcodes.ADLSDispatchError` | ADLS | Dispatch/config error | `core/source/adls/executor.go` |
| `EF-E677` | `errorcodes.ADLSReadError` | ADLS | List/read error | `core/source/adls/implementation.go` |
| `EF-E723` | `errorcodes.SynapseReadError` | Synapse | Dispatch/config error (unknown capture method) or read/query error | `core/source/synapse/executor.go`, `implementation.go` |
| `EF-E678` | `errorcodes.ActiveMQDispatchError` | ActiveMQ | Dispatch/config error | `core/source/activemq/executor.go`, `implementation.go` |
| `EF-E679` | `errorcodes.ActiveMQConsumeError` | ActiveMQ | Consume/receive error | `core/source/activemq/implementation.go` |
| `EF-E680` | `errorcodes.ActiveMQAckError` | ActiveMQ | Disposition/ack error | `core/source/activemq/implementation.go` |
| `EF-E681` | `errorcodes.ActiveMQParseError` | ActiveMQ | Parse error | `core/source/activemq/implementation.go` |
| `EF-E682` | `errorcodes.IcebergDispatchError` | Iceberg | Dispatch/config error (unknown capture method) | `core/source/iceberg/executor.go` |
| `EF-E683` | `errorcodes.IcebergReadError` | Iceberg | Read/scan error (full scan or CDC) | `core/source/iceberg/implementation.go` |
| `EF-E684` | `errorcodes.DeltaReadError` | Delta Lake | Dispatch/config error or read/scan error (full scan or CDC) | `core/source/delta/executor.go`, `implementation.go` |
| `EF-E685` | `errorcodes.InfluxDBReadError` | InfluxDB | Query/connection error | `core/source/influxdb/implementation.go` |
| `EF-E686` | `errorcodes.DuckDBReadError` | DuckDB | Dispatch/config error or query/read error | `core/source/duckdb/executor.go`, `implementation.go` |
| `EF-E687` | `errorcodes.InfluxDB2ReadError` | InfluxDB 2.x | Dispatch/config error or query/read error | `core/source/influxdb2/executor.go`, `implementation.go` |
| `EF-E688` | `errorcodes.InfluxDB3ReadError` | InfluxDB 3.x | Dispatch/config error or query/read error | `core/source/influxdb3/executor.go`, `implementation.go` |

> **Note on `EF-E664`/`EF-E665`:** these constants are still declared in `errorcodes/public.go`, but the `adhoc/` package they belonged to (the standalone `dfshell`/yaegi hook-interpreter tool) was deleted from the engine on 2026-12-03, and nothing in the current codebase emits either code — confirmed by a repo-wide search with zero hits outside the constant declarations themselves. A hook that fails to compile today fails the **build** of the generated project, not a running pipeline, and carries no EF code at all — it surfaces as an ordinary Go build error. Don't expect to see `EF-E664`/`EF-E665` in a current log; see [etlfunnel-hooks](../../etlfunnel-hooks/references/client-folder.md) for how a hook is actually validated now.

---

### EF-E7xx — Destination connector errors

Same per-connector, per-category convention as EF-E6xx, for the SQL-family destinations that log their own write errors (other destinations propagate errors up to `bridge.go`, which already logs them under `EF-E201`/`EF-E202`).

| Code | Go name | Connector | Category | Emitted by |
|---|---|---|---|---|
| `EF-E701` | `errorcodes.OracleCommitError` | Oracle | Commit/transaction error | `core/destination/oracle/implementation.go` |
| `EF-E702` | `errorcodes.OracleWriteError` | Oracle | Write/execute error | `core/destination/oracle/implementation.go` |
| `EF-E703` | `errorcodes.PostgresCommitError` | Postgres | Commit/transaction error | `core/destination/postgres/implementation.go` |
| `EF-E704` | `errorcodes.PostgresWriteError` | Postgres | Write/execute error | `core/destination/postgres/implementation.go` |
| `EF-E705` | `errorcodes.MySQLCommitError` | MySQL | Commit/transaction error | `core/destination/mysql/implementation.go` |
| `EF-E706` | `errorcodes.MySQLWriteError` | MySQL | Write/execute error | `core/destination/mysql/implementation.go` |
| `EF-E707` | `errorcodes.MariaCommitError` | Maria | Commit/transaction error | `core/destination/maria/implementation.go` |
| `EF-E708` | `errorcodes.MariaWriteError` | Maria | Write/execute error | `core/destination/maria/implementation.go` |
| `EF-E709` | `errorcodes.MicrosoftServerCommitError` | MSSQL | Commit/transaction error | `core/destination/mssql/implementation.go` |
| `EF-E710` | `errorcodes.MicrosoftServerWriteError` | MSSQL | Write/execute error | `core/destination/mssql/implementation.go` |
| `EF-E719` | `errorcodes.AgentWriteError` | Agent | Row sink write/flush error, or a failure reporting the pipeline's own outcome back | `core/destination/agent/entry.go`, `core/pipelinerunner/pipelinerunner.go`, `manager/flow.go` |
| `EF-E720` | `errorcodes.GraphQLMutationError` | GraphQL | Mutation error (the request failed, the response carried a non-empty `errors` array, or the payload had no Mutation); the batch stops at that record | `core/destination/graphql/implementation.go` |
| `EF-E721` | `errorcodes.SOAPWriteError` | SOAP | Request error (the request failed, the response carried a SOAP Fault, or the payload had no Body); the batch stops at that record | `core/destination/soap/implementation.go` |
| `EF-E722` | `errorcodes.ADLSUploadError` | ADLS | Upload error | `core/destination/adls/implementation.go` |
| `EF-E724` | `errorcodes.SynapseCommitError` | Synapse | Commit/transaction error | `core/destination/synapse/implementation.go` |
| `EF-E725` | `errorcodes.SynapseWriteError` | Synapse | Write/execute error | `core/destination/synapse/implementation.go` |
| `EF-E726` | `errorcodes.ActiveMQExecuteError` | ActiveMQ | Send error | `core/destination/activemq/implementation.go` |
| `EF-E731` | `errorcodes.InfluxDBWriteError` | InfluxDB | Write/connection error | `core/destination/influxdb/implementation.go` |
| `EF-E732` | `errorcodes.DuckDBCommitError` | DuckDB | Commit/transaction error | `core/destination/duckdb/implementation.go` |
| `EF-E733` | `errorcodes.DuckDBWriteError` | DuckDB | Write/execute error | `core/destination/duckdb/implementation.go` |
| `EF-E734` | `errorcodes.InfluxDB2WriteError` | InfluxDB 2.x | Write error | `core/destination/influxdb2/implementation.go` |
| `EF-E735` | `errorcodes.InfluxDB3WriteError` | InfluxDB 3.x | Write error | `core/destination/influxdb3/implementation.go` |

---

## How to query by code

**Grafana / Loki** — filter `metric.log` stream by code:
```
{job="metric"} | json | code="EF-M003"
```

**jq** — parse `metric.log` locally:
```bash
jq 'select(.code == "EF-M003")' logs/metric/metric.log
```

**grep** — quick scan:
```bash
grep "EF-M040" logs/metric/metric.log
```

**Prometheus** — per-code alert counts (via `docker-tools/loki`'s `metrics-exporter`):
```
sum by (code) (pipeline_error_code_total)
```

---

## Adding a new code

1. Add a constant to [`errorcodes/public.go`](../errorcodes/public.go) (a code a hook could plausibly recognize or stamp onto its own error — a per-stage or per-connector code) or [`errorcodes/internal.go`](../errorcodes/internal.go) (orchestration, process-lifecycle, metric/telemetry — never something a hook triggers or inspects), named for what it means (`SourceProducerFailed`, not the code itself), following the existing per-section naming pattern. Only `public.go` is synced to the studio's `execution/` SDK.
2. Add `zap.String("code", errorcodes.YourName)` to the emission site.
3. Add a row to this file under the appropriate section, with both the code and the Go name.
