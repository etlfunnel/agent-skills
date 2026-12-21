# Connectors

Every readable system has a numeric **type** you give to a connector when you create it, a **config** that describes the server, and a **source hook** that describes one read. The config is the connector's own fields; every config field with its JSON name, Go type and whether it is required is listed in [models.md](models.md#connection-configs-the-config-object-of-register). The hook is a `connector_entity` wired as the pipeline's `sourceIsolationEntity` — a method on a `type IUseConnector struct{}` you declare, in a package named `client_connector_<connectorPid>_iso_entity_<pid>` (see [client-folder.md](../../etlfunnel-hooks/references/client-folder.md#connector-entity-hooks-source-and-destination) in the `etlfunnel-hooks` skill for how that's written and wired). The read parameters named in this page (`query`, `topics`, `files`, ...) are the fields of the options that method returns.

**A note on every code snippet below.** For brevity, every per-connector example on this page (after the one under [Reading: the source hook](#reading-the-source-hook)) is shown as `package hook` with a bare function — the shorthand this page used before the per-entity mechanism existed. The function body and logic in each snippet is still accurate; the package line and the function's not being a method are not. The real required form for a source or destination hook is `package client_connector_<connectorPid>_iso_entity_<pid>`, with the function declared as a method on `type IUseConnector struct{}` — see [client-folder.md](../../etlfunnel-hooks/references/client-folder.md#connector-entity-hooks-source-and-destination) in the `etlfunnel-hooks` skill for the exact shape and a full worked example.

Only these 36 types can be read. Type `24` is the engine's internal output channel and cannot be registered as a source.

| Type | System | Required read parameters | Optional read parameters |
|---|---|---|---|
| 1 | [MySQL](#mysql-1-and-mariadb-2) | `query` | none |
| 2 | [MariaDB](#mysql-1-and-mariadb-2) | `query` | none |
| 3 | [PostgreSQL](#postgresql-3) | `query` | none |
| 4 | [SQL Server](#sql-server-4) | `query` | none |
| 5 | [Oracle](#oracle-5) | `query` | `recordsPerBatch`, `prefetchSize` |
| 6 | [Redis](#redis-6) | `keyPatterns` and/or `keys` | `scanCount` |
| 7 | [RabbitMQ](#rabbitmq-7) | `queueName` | `prefetchCount` |
| 8 | [Kafka](#kafka-8) | `topics` | `groupId` |
| 9 | [Elasticsearch](#elasticsearch-9) | `index` | `queryType`, `body`, `documentId` |
| 10 | [MongoDB](#mongodb-10) | `collection` | `sort`, `projection`, `limit` |
| 11 | [REST API](#rest-api-11) | `path` | `method`, `headers`, `queryParams`, `body` |
| 12 | [Cassandra](#cassandra-12) | `cql` | `parameters`, `pageSize` |
| 13 | [CSV](#file-sources-13-to-18) | `files` | `delimiter`, `hasHeader`, `rowLimit` |
| 14 | [JSON](#file-sources-13-to-18) | `files` | `lines`, `rootPath`, `rowLimit` |
| 15 | [Excel](#file-sources-13-to-18) | `files` | `sheetName`, `sheetIndex`, `hasHeader`, `rowLimit` |
| 16 | [Parquet](#file-sources-13-to-18) | `files` | `rowLimit` |
| 17 | [Avro](#file-sources-13-to-18) | `files` | `rowLimit` |
| 18 | [Fixed-width](#file-sources-13-to-18) | `files`, `fields` | `trimOnRead`, `rowLimit` |
| 19 | [Amazon Redshift](#amazon-redshift-19) | `query` | none |
| 20 | [Snowflake](#snowflake-20) | `query` | none |
| 21 | [Google BigQuery](#google-bigquery-21) | `query` | none |
| 22 | [Amazon S3](#amazon-s3-22) | `bucket` | `prefix`, `maxKeys` |
| 23 | [Google Cloud Storage](#google-cloud-storage-23) | `bucket` | `prefix`, `maxResults` |
| 25 | [Qdrant](#qdrant-25) | `collection`, `queryType` | `match`, `filter`, `omitPayload`, `withVectors`, `pageSize`, `limit`, `pointIDs`, `vector`, `vectorName`, `scoreThreshold` |
| 26 | [GraphQL](#graphql-26) | `query`, `dataPath` | `operationName`, `variables`, `headers`, `cursorVariable`, `maxPages` |
| 27 | [SOAP](#soap-27) | `body`, `dataPath` | `action`, `headerXML`, `headers`, `cursorPlaceholder`, `cursorPath`, `initialCursor`, `maxPages` |
| 28 | [Raw File](#raw-file-28) | `files` | `startAfterPart` |
| 29 | [Azure Data Lake Storage](#azure-data-lake-storage-29) | `container` | `prefix`, `maxResults` |
| 30 | [Azure Synapse Analytics](#azure-synapse-analytics-30) | `query` | none |
| 31 | [ActiveMQ](#activemq-31) | `address` | `routingType`, `durableSubscription`, `credit`, `drainToEmpty` |
| 32 | [Iceberg](#iceberg-32) | `table` | `snapshotID` (full scan), `fromSnapshotID`/`toSnapshotID` (CDC) |
| 33 | [Delta Lake](#delta-lake-33) | `tablePath` | `version` (full scan), `fromVersion`/`toVersion` (CDC) |
| 34 | [InfluxDB](#influxdb-34) | `query` | none |
| 35 | [DuckDB](#duckdb-35) | `query` | none |
| 36 | [InfluxDB 2.x](#influxdb-2x-36) | `query` (Flux) | none |
| 37 | [InfluxDB 3.x](#influxdb-3x-37) | `query` | `language` (`sql` default, or `influxql`) |

## Reading: the source hook

A pipeline says what to read with a Go method on its source connector entity's `IUseConnector` — compiled normally (standard library, the engine's `models` package and the driver packages listed under [auxiliary connections](#using-an-auxiliary-connection-in-a-hook) are available), not run by an interpreter. The method returns the connector's read options. Its name and types are those of the connector's own bridge interface, listed below. It is required: a pipeline's source connector entity must implement the method its capture mode needs. Every field of every options type, with the source's own comments, is in [models.md](models.md).

```go
package client_connector_1_iso_entity_101

import "etlfunnel/execution/models"

type IUseConnector struct{}

func (d *IUseConnector) GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {
	return &models.PostgresSourceQueryOptions{Query: "SELECT id, name FROM orders ORDER BY id"}, nil
}
```

| Type | Name | Entry function | Input type | Options type | Fields |
|---|---|---|---|---|---|
| 1 | MySQL | `GenerateQuery` | `*models.MySQLSourceQuery` | `*models.MySQLSourceQueryOptions` | `Query` |
| 2 | MariaDB | `GenerateQuery` | `*models.MariaSourceQuery` | `*models.MariaSourceQueryOptions` | `Query` |
| 3 | PostgreSQL | `GenerateQuery` | `*models.PostgresSourceQuery` | `*models.PostgresSourceQueryOptions` | `Query` |
| 4 | SQL Server | `GenerateQuery` | `*models.MicrosoftServerSourceQuery` | `*models.MicrosoftServerSourceQueryOptions` | `Query` |
| 5 | Oracle | `GenerateQuery` | `*models.OracleSourceQuery` | `*models.OracleSourceQueryOptions` | `Query`, `RecordsPerBatch`, `PrefetchSize` |
| 6 | Redis | `GenerateKeys` | `*models.RedisSourceKeys` | `*models.RedisSourceKeysOptions` | `KeyPatterns`, `SpecificKeyList`, `ScanCount` |
| 7 | RabbitMQ | `GenerateQueue` | `*models.RabbitMQSourceQueue` | `*models.RabbitMQSourceQueueOptions` | `QueueName`, `PrefetchCount`, `DrainToEmpty`, `Ack`, `ConsumerTag` |
| 8 | Kafka | `GenerateSubscription` | `*models.KafkaSourceSubscribe` | `*models.KafkaSourceSubscriptionOptions` | `Topics`, `GroupID`, `InitialOffset`, `DrainToEnd` |
| 9 | Elasticsearch | `GenerateQuery` | `*models.ElasticSourceQuery` | `*models.ElasticQueryOptions` | `Index`, `QueryType`, `Body`, `DocumentID`, `ResponseType`, `ScrollTimeout` |
| 10 | MongoDB | `GenerateQuery` | `*models.MongoSourceQuery` | `*models.MongoSourceQueryOptions` | `CommandDoc` (a `bson.D` `find` command) |
| 11 | REST API | `GeneratePaginateRequest` | `*models.RESTAPISourceFetch` | `*models.RESTAPISourcePaginateOptions` | `Path`, `Method`, `Headers`, `QueryParams`, `Body`, `MaxPages` |
| 12 | Cassandra | `GenerateCQLQuery` | `*models.CassandraSourceQuery` | `*models.CassandraSourceQueryOptions` | `CQL`, `Parameters`, `PageSize` |
| 13 | CSV | `GenerateScan` | `*models.CSVSourceScan` | `*models.CSVSourceScanOptions` | `Files`, `Delimiter`, `HasHeader` (`*bool`), `RowLimit` |
| 14 | JSON | `GenerateScan` | `*models.JSONSourceScan` | `*models.JSONSourceScanOptions` | `Files`, `Lines` (`*bool`), `RootPath`, `RowLimit` |
| 15 | Excel | `GenerateScan` | `*models.ExcelSourceScan` | `*models.ExcelSourceScanOptions` | `Files`, `SheetName`, `SheetIndex`, `HasHeader` (`*bool`), `RowLimit` |
| 16 | Parquet | `GenerateScan` | `*models.ParquetSourceScan` | `*models.ParquetSourceScanOptions` | `Files`, `RowLimit` |
| 17 | Avro | `GenerateScan` | `*models.AvroSourceScan` | `*models.AvroSourceScanOptions` | `Files`, `RowLimit` |
| 18 | Fixed-width | `GenerateScan` | `*models.FixedWidthSourceScan` | `*models.FixedWidthSourceScanOptions` | `Files`, `Fields` (`models.FixedWidthField{Name, Start, Length}`), `TrimOnRead` (`*bool`), `RowLimit` |
| 19 | Redshift | `GenerateQuery` | `*models.RedshiftSourceQuery` | `*models.RedshiftSourceQueryOptions` | `Query` |
| 20 | Snowflake | `GenerateQuery` | `*models.SnowflakeSourceQuery` | `*models.SnowflakeSourceQueryOptions` | `Query` |
| 21 | BigQuery | `GenerateQuery` | `*models.BigQuerySourceQuery` | `*models.BigQuerySourceQueryOptions` | `Query` |
| 22 | S3 | `GeneratePrefixScan` | `*models.S3SourcePrefixScan` | `*models.S3SourcePrefixOptions` | `Bucket`, `Prefix`, `MaxKeys` |
| 23 | GCS | `GeneratePrefixScan` | `*models.GCSSourcePrefixScan` | `*models.GCSSourcePrefixOptions` | `Bucket`, `Prefix`, `MaxResults` |
| 25 | Qdrant | `GenerateQuery` | `*models.QdrantSourceQuery` | `*models.QdrantQueryOptions` | `Collection`, `QueryType`, `Match`, `Filter`, `OmitPayload`, `WithVectors`, `PageSize`, `Limit`, `PointIDs`, `Vector`, `VectorName`, `ScoreThreshold` |
| 26 | GraphQL | `GenerateQuery` | `*models.GraphQLSourceQuery` | `*models.GraphQLQueryOptions` | `Query`, `DataPath`, `OperationName`, `Variables`, `Headers`, `CursorVariable`, `MaxPages` |
| 27 | SOAP | `GenerateQuery` | `*models.SOAPSourceQuery` | `*models.SOAPQueryOptions` | `Body`, `DataPath`, `Action`, `HeaderXML`, `Headers`, `CursorPlaceholder`, `CursorPath`, `InitialCursor`, `MaxPages` |
| 28 | Raw File | `GenerateScan` | `*models.RawFileSourceScan` | `*models.RawFileSourceScanOptions` | `Files`, `StartAfterPart` |
| 29 | ADLS | `GeneratePrefixScan` | `*models.ADLSSourcePrefixScan` | `*models.ADLSSourcePrefixOptions` | `Container`, `Prefix`, `MaxResults` |
| 30 | Synapse | `GenerateQuery` | `*models.SynapseSourceQuery` | `*models.SynapseSourceQueryOptions` | `Query` |
| 32 | Iceberg | `GenerateQuery` (full scan), `GenerateCDC` (CDC) | `*models.IcebergSourceScan` / `*models.IcebergSourceCDC` | `*models.IcebergSourceScanOptions` / `*models.IcebergSourceCDCOptions` | `Table`, `SnapshotID` / `Table`, `FromSnapshotID`, `ToSnapshotID` |
| 33 | Delta Lake | `GenerateQuery` (full scan), `GenerateCDC` (CDC) | `*models.DeltaSourceScan` / `*models.DeltaSourceCDC` | `*models.DeltaSourceScanOptions` / `*models.DeltaSourceCDCOptions` | `TablePath`, `Version` / `TablePath`, `FromVersion`, `ToVersion` |
| 34 | InfluxDB | `GenerateQuery` | `*models.InfluxSourceQuery` | `*models.InfluxSourceQueryOptions` | `Query` (InfluxQL) |
| 35 | DuckDB | `GenerateQuery` | `*models.DuckDBSourceQuery` | `*models.DuckDBSourceQueryOptions` | `Query` (SQL) |
| 36 | InfluxDB 2.x | `GenerateQuery` | `*models.InfluxDB2SourceQuery` | `*models.InfluxDB2SourceQueryOptions` | `Query` (Flux) |
| 37 | InfluxDB 3.x | `GenerateQuery` | `*models.InfluxDB3SourceQuery` | `*models.InfluxDB3SourceQueryOptions` | `Query`, `Language` (SQL or InfluxQL) |

Rows 32–37 confirmed against `core/coreinterface/{iceberg,delta,influxdb2,influxdb3,duckdb}_bridge.go`: note the full-scan method on Iceberg and Delta is `GenerateQuery`, not `GenerateScan`, even though its parameter type is named `...SourceScan` — the type name and the method name don't match for these two.

**Reading the rest of this page.** Each section below describes the read parameters under their old names (`query`, `keyPatterns`, `topics`, ...). A parameter is the field of the same name with a capital letter (`keyPatterns` is `KeyPatterns`), with these exceptions: `keys` is `SpecificKeyList`, `groupId` is `GroupID`, `documentId` is `DocumentID`, `cql` is `CQL`, and for MongoDB `collection`, `filter`, `sort`, `projection` and `limit` are the keys of the `find` command in `CommandDoc`. Text values become the models' constants: `ack` is `models.RabbitMQAckNone`, `AfterCommit` or `Auto`; `queryType` is `models.ElasticQueryTypeSearch`, `Scroll`, `Get`, `MGet` or `SQL`; `responseType` is `models.ElasticResponseTypeHits` or `Aggregations`; `scrollTimeout` is a `time.Duration`.

**The engine defaults nothing except the row parser.** The hook returns what it wants, so a field you leave out has Go's zero value, and some defaults the earlier props supplied are now yours to set:

| Connector | Set this |
|---|---|
| Kafka | `InitialOffset: sarama.OffsetOldest` (the zero value is a literal offset 0), `DrainToEnd: true` (without it the read never ends), and a `GroupID` (a fresh one per read avoids disturbing other consumers) |
| RabbitMQ | `DrainToEmpty: true` (without it the read never ends) and **`Ack: models.RabbitMQAckNone`**. The zero value of `Ack` is `models.RabbitMQAckAfterCommit`, which deletes every message it reads |
| REST API | `MaxPages: 1`. The zero value means unlimited pages, and a hook that sets no `NextPageToken` ends after the first page anyway |
| Elasticsearch | `Body` (for `SEARCH` and `SCROLL` use `map[string]any{"query": map[string]any{"match_all": map[string]any{}}}` to read everything), `ScrollTimeout` (for `SCROLL`, for example `time.Minute`), and `QueryType` |
| MongoDB | the `find` command with `find` as the first key, for example `bson.D{{Key: "find", Value: "orders"}, {Key: "filter", Value: bson.M{}}}`, since a Mongo command document needs its command name first |
| Files | `RowLimit` if you want a cap. The zero value is no limit |

The rows keep the shapes documented in each section, because the engine supplies the standard row parser when the hook does not set `ParseFn`. A hook that sets its own `ParseFn` decides the row shape itself.

**Hooks and bounded reads.** The engine does not judge a hook. A read that never ends (a Kafka or RabbitMQ hook without the flags above) runs until you cancel it or a terminate hook stops it.

## Rules that apply to every connector

- **Config fields marked required are not validated by `register` or at submit time.** They are what the connection needs. A missing or misspelled one surfaces as a connection error from the driver when a run starts (for example a PostgreSQL config without `port` fails with `invalid port (outside range)`).
- **A hook that does not compile, or has no method of the right name or signature on `IUseConnector`, fails at build time** — hooks are compiled into the generated project before a run starts, so this never shows up as a running pipeline's error event; see [client-folder.md](../../etlfunnel-hooks/references/client-folder.md) in `etlfunnel-hooks`. A hook that panics at run time does fail its pipeline. The hook is Go, so a wrong field type is a compile error, not a silently ignored value.
- **Options that miss something the read needs** fail the pipeline with `EF-E101` "source producer failed to produce records" (plus the connector's own error) and a `detail` such as `sourceQuery hook: GenerateQuery returned options without Query`. The checked fields are `Query` (the SQL types), `CQL`, `Index`, `Collection` (Qdrant), `CommandDoc`, `KeyPatterns` or `SpecificKeyList`, `Topics`, `QueueName`, and `Files` (also `Fields` for fixed-width). A hook that returns `nil` options fails the same way (`returned no options`).
- Field names are the Go names in the table above and are case-sensitive; the lower-case names used in the sections below (`query`, `topics`, ...) are the same parameters.
- **Each read is finite when the hook asks for it.** Kafka and RabbitMQ read what is there and stop only if the hook sets `DrainToEnd` or `DrainToEmpty`; see [Reading: the source hook](#reading-the-source-hook) and their sections.
- Each pipeline opens its own connection (and for most systems closes it at the end).
- **A read-only credential is your only guard.** SQL text, CQL, Elasticsearch bodies and Mongo filters are passed through as given.

## Value mapping cheat sheet

How each system's values appear in `data`. "Verified" means observed in a real run of this build; the [sections below](#postgresql-3) give the full detail and the systems not marked verified are described from the source code.

| System | Numbers | Text | Dates and times | Binary | NULL | Notable |
|---|---|---|---|---|---|---|
| PostgreSQL (verified) | JSON numbers; `numeric` keeps every digit | strings | `date`/`timestamp` `"...Z"`, `timestamptz` with offset, `time` and `interval` are **objects** | base64 | `null` | `uuid` is an **array of 16 integers**; `NaN`/`Infinity` become `"NaN"`/`"+Inf"`; cast exotic types to `text` |
| MySQL, MariaDB (verified) | integers and floats are numbers; `DECIMAL` is a string | strings | strings exactly as the server prints them (`"2026-01-02 03:04:05"`) | base64 | `null` | `JSON` is a string of the document text; `BIT` is a number; `ENUM`/`SET` are strings; `BLOB`, `BINARY` and `VARBINARY` (binary charset) stay binary |
| SQL Server (verified) | int, bigint, float numbers; `decimal`, `numeric`, `money` and `smallmoney` are strings | strings | `date`/`datetime2` `"...Z"`, `datetimeoffset` with offset, `time` is `"03:04:05"` | base64 | `null` | `uniqueidentifier` is a canonical GUID string |
| Oracle (verified) | **strings** (`"1"`, `"2.5"`, exact for big numbers) | strings | `"...Z"` (UTC) | base64 | **`""`** (empty string) | Unquoted column names are UPPERCASE; `NULL` is indistinguishable from an empty string |
| Amazon Redshift (verified) | integers and floats are numbers; `DECIMAL` is a **string** (every digit kept) | strings (`CHAR(n)` keeps its space padding) | `date`, `timestamp` and `timestamptz` `"...Z"` timestamps, `time` is a year-0000 timestamp, `timetz` is a string such as `"10:20:30+05:30"`, `interval` is a string such as `"1 year 2 mons"` | `VARBYTE` is a string of its **hex text** (`"616263"`) | `null` | `SUPER` is a string of its JSON text. The driver returns `DECIMAL`, `SUPER` and `VARBYTE` as raw bytes; the engine turns those bytes into a string of the same bytes and changes nothing else |
| Google BigQuery (verified) | `INT64` and `FLOAT64` are numbers; `NUMERIC` and `BIGNUMERIC` are exact `*big.Rat` values | strings | `TIMESTAMP` is a `time.Time`; `DATE`, `DATETIME` and `TIME` are `cloud.google.com/go/civil` values | `[]byte` | `null` | `STRUCT` is a map keyed by field name; `ARRAY` is a list; `JSON` is a string of the document text |
| Snowflake | not exercised; follows the Go driver (`NUMBER` commonly arrives as text) | | | | | Column names are UPPERCASE unless quoted |
| Azure Synapse Analytics (verified against the Docker TDS stand-in) | int, bigint, float numbers; `decimal`/`numeric` is a **string** (every digit kept) | strings | `datetime2` is a `time.Time` (`"...Z"` in `data`) | `varbinary` stays raw bytes (base64 in `data`) | `null` regardless of column type | `bit` is a bool; `uniqueidentifier` reformats to a canonical lowercase dashed-hex string — shares SQL Server's TDS driver and column conversion, so the mapping is the same |
| MongoDB (verified) | int32/int64/double numbers, `Decimal128` string | strings | `Date` `"...Z"` | `{"Subtype":0,"Data":"<base64>"}` | `null` | `ObjectId` is a 24-char hex string; nested documents preserved |
| Cassandra (verified) | numbers; `decimal` string | strings | `timestamp` `"...Z"`; `date` `"2026-01-02T00:00:00Z"` | base64 | `null` | `uuid` and `inet` are strings; `list`/`set` arrays, `map` object |
| Redis (verified) | n/a | strings | n/a | n/a | n/a | Value shape depends on the key's type |
| Elasticsearch (verified) | JSON as stored | as stored | as stored | | `null` | Row is the document's `_source` plus its `_id`; `_index`, `_score`, `_version` are in `meta` (see `features.meta`) |
| Qdrant (verified) | JSON as stored: integers and floats are numbers | as stored | no date type; whatever string was stored | | `null` | Row is the payload fields plus `_id`; `_score` for `SEARCH`; `_vector`/`_vectors` with `WithVectors` |
| SOAP | strings: every value is the element text, nothing is typed | as returned | whatever string the service returns | | empty string | Row is the element at `DataPath`: child elements by name (a repeated name becomes a list), attributes as `@name`, text beside attributes as `#text` |
| GraphQL | JSON as the endpoint returns it: numbers are floats, nested objects and lists stay nested | as returned | whatever string the schema returns | | `null` | Row is the node object at `DataPath`, with the fields the query selected |
| Kafka (verified) | | | | | | `value` is parsed JSON if it parses, else text; `key` is text |
| RabbitMQ (verified) | | | | | | `body` is text |
| REST API (verified) | as in the JSON response | | | | | Array response, one row per element |
| CSV, Excel, fixed-width (verified) | **always strings** | strings | strings | | `""` | No type inference |
| JSON files (verified) | float64: integers above 2^53 lose precision | | | | `null` | |
| Parquet (verified) | numbers | strings | timestamps are **integers** in the column's unit; not converted | strings | `null` | |
| Avro (verified) | numbers | strings | logical timestamps become RFC 3339 strings | base64 | `null` (null unions) | |

**General guidance for unknown types.** Read a small sample first (see [playbook.md](playbook.md)). When a column is awkward, cast it in the query itself: `col::text` (PostgreSQL), `CAST(col AS CHAR)` or `CAST(col AS SIGNED)` (MySQL), `CAST(col AS VARCHAR(4000))` (SQL Server), `TO_CHAR(col)` (Oracle). Text is always safe to read.

---

## Connectivity test

`test` (see [protocol.md](protocol.md#test)) checks a registered source without reading data. What each connector does:

| Connector | The check | Notes |
|---|---|---|
| PostgreSQL, MySQL, MariaDB | Protocol ping on the open connection | Login happens when the connection opens, so a wrong password fails here |
| SQL Server, Oracle | Ping, which makes the first real round trip | These open their connection lazily, so this is where a bad login shows |
| Amazon Redshift | Ping on the open connection | A wrong password fails here and is not treated as a connection error |
| Google BigQuery | Runs `SELECT 1` | A bad project or credentials fails here |
| Google Cloud Storage | Reads the metadata of `props.bucket` (needs `storage.buckets.get`, which `Storage Object Admin` alone does not grant); without it, only the client is checked | A missing bucket is a 404 and bad credentials a 403; neither is a connection error |
| Amazon S3 | `HeadBucket` of `props.bucket`; without it, a bucket listing, which credentials that cannot list buckets pass with a note | A missing bucket is a 404 and bad credentials a 403; neither is a connection error |
| Azure Data Lake Storage | Lists containers (one page) | Proves the credentials were accepted; does not check a particular container |
| Snowflake | Ping, which logs in | Can start a suspended warehouse; about a second over the internet |
| Azure Synapse Analytics | Ping with a 15 s timeout, after acquiring an AAD token when using service principal or managed identity | A wrong password fails here and is not treated as a connection error |
| Redis, MongoDB | `PING` | |
| Cassandra | Reads `system.local` | |
| RabbitMQ | Opens and closes a channel | |
| Kafka | Asks the controller broker for metadata, no topics | Does not create a topic |
| Elasticsearch | Cluster info request | A 401 or 403 fails |
| Qdrant | gRPC health check | A wrong API key or an unreachable server fails; no collection is touched (verified: `ok` true in 14 ms) |
| GraphQL | The query `{ __typename }` | An unreachable endpoint, an HTTP error status or a response carrying `errors` fails; the root type name is returned as the detail |
| SOAP | `GET` of the endpoint | 401 and 403 fail; any other HTTP status passes, since SOAP has no standard probe, and the status is returned as the detail |
| REST API | `GET` of the base URL | 401 and 403 fail; any other HTTP status passes, and the note says which |
| CSV, JSON, Excel, Parquet, Avro, Fixed-width, Raw File | The directory is readable; with `props.files`, each listed file exists | |

A check proves the source answers and accepts the credentials. It does not prove a particular table, topic, queue or index exists, or that a query will work.

## MySQL (1) and MariaDB (2)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `username` | yes | User. |
| `password` | no | Password. |
| `host` | yes | Host name or address. |
| `port` | yes | Usually `3306`. |
| `database` | yes | Default database for the connection. |
| `serverID` | yes | A numeric replication server id (used only by change capture, which is not available here). Any positive integer works, e.g. `101`. Use a distinct value per source to be safe. |

There is no TLS setting. The connection is made with the default client options.

**Props**: `query` (required). The SQL text, sent as written. Trailing semicolon: not needed.

**Behaviour.** The result set is streamed row by row. One statement per pipeline.

**Row shape.** One key per column, converted by the column's declared type. The server sends most values as text bytes; the engine maps them back to their types and leaves genuinely binary columns alone.

| Column type | JSON value |
|---|---|
| integers, `FLOAT`, `DOUBLE` | number |
| `VARCHAR`, `CHAR`, `TEXT`, `ENUM`, `SET` | string |
| `DECIMAL` | string (`"12.50"`), so no digits are lost |
| `DATE`, `DATETIME`, `TIMESTAMP`, `TIME` | string exactly as the server prints it (`"2026-01-02 03:04:05"`), not RFC 3339 |
| `YEAR`, `BIT` | number |
| `JSON` | string holding the JSON text (MySQL normalises it, `{"a": 1}`; MariaDB keeps it as stored) |
| `BLOB`, `BINARY`, `VARBINARY`, `GEOMETRY` | base64 (the bytes) |
| `NULL` | `null` |

Text versus binary is decided by the column's character set: a column with the `binary` character set stays binary, including `VARBINARY` and `VARCHAR ... CHARACTER SET binary`. Verified example, table `(id INT, v VARCHAR(20), t TEXT, d DECIMAL(10,2), dt DATETIME, j JSON, b BLOB, e ENUM('a','b'), f FLOAT, bi BIGINT UNSIGNED, bit1 BIT(1))`:

```json
{"b":"YWJj","bi":18446744073709551615,"bit1":1,"d":"12.50","dt":"2026-01-02 03:04:05","e":"b","f":1.5,"id":1,"j":"{\"a\": 1}","t":"long","v":"hello"}
```

**Discovery.**

```sql
SELECT TABLE_NAME FROM information_schema.tables WHERE table_schema = DATABASE();
SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE FROM information_schema.columns WHERE table_schema = DATABASE() AND table_name = 'orders' ORDER BY ORDINAL_POSITION;
```

(Remember the returned strings are base64.)

**Errors.** `EF-E630` (MySQL) / `EF-E619` (MariaDB) "query read error" with the server's message in `detail`.

### MySQL and MariaDB change capture: binlog

Set `"capture": "binlog"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `startFile` | yes | Binlog file to read from, such as `mysql-bin.000003`. |
| `startPosition` | yes | Byte offset in `startFile`, a non-negative integer. |

The registration needs a positive `serverID` that is unique among the server's replicas, and a user with `REPLICATION SLAVE` and `REPLICATION CLIENT`; otherwise the run is refused with `SH001`. The server needs `log_bin` on, `binlog_format=ROW` and a full row image. Read the current position with `SHOW MASTER STATUS` (`SHOW BINARY LOG STATUS` on newer MySQL). The engine reads and creates nothing on the server. A `startFile` the server does not have ends the run `failure` with an `error` event whose `stage` is `source`.

The hook takes `models.MySQLChangeEvent` (MySQL) or `models.MariaChangeEvent` (MariaDB):

```go
package hook

import (
	"fmt"

	"etlfunnel/execution/models"
)

func Parse(e models.MySQLChangeEvent) (map[string]any, error) {
	if e.Table != "orders" {
		return nil, fmt.Errorf("other table")
	}
	return map[string]any{"op": string(e.Operation), "id": e.After["0"], "position": e.Position}, nil
}
```

`Before` and `After` are keyed by column index as a string (`"0"`, `"1"`, ...), not by column name. `Parse` is called for every change on the server, including other tables and DDL; a returned error drops that event and the run continues. `Position` is `file:offset`. MariaDB row events carry offset `0`; only the transaction's own event has the real offset. With `features.meta` true each row's `meta` carries the position as `_mysql_binlog_file` and `_mysql_binlog_pos` (MariaDB: `_maria_binlog_file`, `_maria_binlog_pos`), directly usable as the next run's `startFile` and `startPosition`. The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input.

---

## PostgreSQL (3)

**Config (both)**

| Field | Required | Meaning |
|---|---|---|
| `username` | yes | User. |
| `password` | no | Password. |
| `host` | yes | Host name or address. |
| `port` | yes | `5432` typically. |
| `database` | yes | Database name. |
| `sslMode` | yes | Standard libpq values: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`. |
| `connectToReplica` | PostgreSQL only | Boolean. Relevant only to change capture. Send `false`. |

The connection string is assembled by simple concatenation (`user=... password=... host=... port=... dbname=... sslmode=...`), so values containing spaces or quote characters will corrupt it. Avoid them in these fields.

**Props**: `query` (required). Exactly **one statement**. A second statement fails with `cannot insert multiple commands into a prepared statement`. No parameter placeholders are supported: write literals into the SQL text.

**Behaviour.** Streamed row by row. `SELECT` returns rows. A non-`SELECT` statement is executed if the user is allowed to (and returns no rows): use a read-only role.

**Value mapping (verified).**

| PostgreSQL type | JSON value |
|---|---|
| `smallint`, `integer`, `bigint` | number (`9223372036854775807` exact) |
| `real`, `double precision` | number |
| `numeric(p,s)` | number written with every digit (`123.456`, `12345678901234567890.123456789`, `1.0`). A consumer that parses JSON numbers as floats loses precision: parse as decimal, or `::text`. |
| `NaN`, `Infinity` | strings `"NaN"`, `"+Inf"` |
| `text`, `varchar`, `char(n)`, `name` | string (`char(3)` keeps padding: `"c  "`) |
| `boolean` | `true` / `false` |
| `NULL` | `null` |
| `bytea` | base64 string |
| `uuid` | **array of 16 integers** (`[85,14,132,0,...]`). Use `uuid::text` to get `"550e8400-e29b-41d4-a716-446655440000"`. |
| `json`, `jsonb` | the parsed value (object or array) |
| arrays | JSON array; a multi-dimensional array is **flattened** (`{{1,2},{3,4}}` becomes `[1,2,3,4]`); empty is `[]` |
| `date` | `"2026-01-02T00:00:00Z"` |
| `timestamp` | `"2026-01-02T03:04:05Z"` (wall clock, the `Z` is not a real zone) |
| `timestamptz` | RFC 3339 with the engine process's offset (`"2026-01-02T08:34:05+05:30"`; `Z` in the image) |
| `time` | **object** `{"Microseconds":11045000000,"Valid":true}` (microseconds since midnight). Use `time::text`. |
| `timetz` | string `"03:04:05+05:30"` |
| `interval` | **object** `{"Microseconds":7384000000,"Days":1,"Months":0,"Valid":true}`. Use `interval::text`. |
| `inet` | string with mask `"192.168.0.1/32"` |
| `point` | string `"(1,2)"` |
| `money` | string `"$1.50"` |
| `bit(n)` | object `{"Bytes":"oA==","Len":3,"Valid":true}` |
| ranges (`int4range`) | object `{"Lower":1,"Upper":5,"LowerType":105,"UpperType":101,"Valid":true}`. Use `range::text`. |
| `oid` | number |

**Column names.** Result keys are the column names or aliases. Use `AS` to control them. Duplicate names collapse to one key (the last).

**Discovery.**

```sql
SELECT table_schema, table_name FROM information_schema.tables WHERE table_schema NOT IN ('pg_catalog','information_schema') ORDER BY 1,2;
SELECT column_name, data_type, is_nullable FROM information_schema.columns WHERE table_schema='public' AND table_name='orders' ORDER BY ordinal_position;
```

**Errors.** `EF-E638` with `detail` such as `ERROR: relation "no_such_table" does not exist (SQLSTATE 42P01)`. Connection failures give an error with **empty** `code`, message "failed to connect to source database", and a `detail` such as `password authentication failed for user "test" (SQLSTATE 28P01)`, `database "nodb" does not exist (SQLSTATE 3D000)` or `dial error: ... connection refused`.

### PostgreSQL change capture: notifications

Set `"capture": "notification"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `channelName` | yes | The channel to `LISTEN` on. |

```go
package hook

import "etlfunnel/execution/models"

func Parse(n models.PostgresRawNotification) (map[string]any, error) {
	return map[string]any{"channel": n.Channel, "payload": n.Payload}, nil
}
```

The run does not end by itself. End it with a `terminate` hook, `cancel`, or end of input; a run ended by a terminate hook reports `terminated`. A `Parse` error drops that notification and the run continues. The engine only listens; it creates nothing on the server.

### PostgreSQL change capture: WAL

Set `"capture": "wal"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `slotName` | yes | An existing logical replication slot using the `pgoutput` plugin. |
| `publicationName` | yes | An existing publication the slot streams from. |
| `streaming` | no | `true` selects protocol version 2 streaming. Default `false`. |
| `startLSN` | no | Resume position such as `0/16B3748`. Default: the server's current position. |

The source must be registered with `connectToReplica: true`; otherwise the run is refused with `SH001`. The slot, the publication and `wal_level=logical` belong to the operator; the engine creates and drops nothing. A missing slot ends the run `failure` with an `error` event whose `stage` is `source`.

```go
package hook

import "etlfunnel/execution/models"

func Parse(e models.PostgresChangeEvent) (map[string]any, error) {
	return map[string]any{"op": string(e.Operation), "table": e.Table, "lsn": e.Position}, nil
}
```

`pgoutput` delivers column values as `[]byte`. With `features.meta` true each row's `meta` carries the position as `_pg_wal_lsn`. The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input.

---

## SQL Server (4)

**Config**: `username` (yes), `password`, `host` (yes), `port` (yes, usually `1433`), `database` (yes). The connection string is `server=...;user id=...;password=...;port=...;database=...`, so a `;` in a value breaks it.

**Props**: `query` (required). One batch of T-SQL, sent as written.

**Value mapping (verified, SQL Server 2022).**

| Type | JSON value |
|---|---|
| `int`, `bigint` (exact), `float` | number |
| `bit` | `true`/`false` |
| `nvarchar`, `varchar` | string |
| `xml` | string (`<` and `>` escaped as `<`, `>` in the line; decoded by any JSON parser) |
| `decimal(p,s)`, `numeric`, `money`, `smallmoney` | string (`"2.50"`, `"12.3400"`), so no digits are lost |
| `date`, `datetime2`, `datetime` | `"2026-01-02T00:00:00Z"`, `"2026-01-02T03:04:05Z"` |
| `datetimeoffset` | RFC 3339 with the stored offset (`"2026-01-02T03:04:05+05:30"`) |
| `time` | `"03:04:05"` (fractional seconds kept: `"03:04:05.123"`) |
| `binary`, `varbinary` | base64 |
| `uniqueidentifier` | canonical lower-case GUID string (`"550e8400-e29b-41d4-a716-446655440000"`) |
| `NULL` | `null` |

**Discovery.**

```sql
SELECT table_schema, table_name FROM information_schema.tables;
SELECT column_name, data_type, is_nullable FROM information_schema.columns WHERE table_name = 'orders' ORDER BY ordinal_position;
```

**Errors.** `EF-E626` (query read error).

### SQL Server change capture: CDC

Set `"capture": "cdc"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `instanceName` | yes | The capture instance, such as `dbo_orders`. Letters, digits and underscores only. |
| `queryType` | yes | `all` (every change) or `net` (one net change per row). |
| `rowFilter` | yes | For `all`: `all` or `all update old`. For `net`: `all`, `all with mask` or `all with merge`. |
| `useMinMaxLSN` | one range prop | `true` reads from the instance's minimum LSN to the current maximum. |
| `fromLSN`, `toLSN` | one range prop | A `0x`-prefixed 10-byte hex LSN. `toLSN` is optional and defaults to the current maximum. |
| `startTime`, `endTime` | one range prop | RFC 3339 timestamps. `endTime` is optional and defaults to the current maximum. |

Exactly one of `useMinMaxLSN`, `fromLSN` or `startTime` selects the range. CDC enabled on the database and the table, and the SQL Server Agent running, belong to the operator; the engine enables nothing. The capture job fills the change tables on a delay of a few seconds, so a change made a moment ago may not be readable yet.

```go
package hook

import "etlfunnel/execution/models"

func Parse(e models.MicrosoftServerChangeEvent) (map[string]any, error) {
	return map[string]any{"op": string(e.Operation), "after": e.After, "lsn": e.Position}, nil
}
```

Unlike the other change captures this read is bounded: it returns the changes in the range and the flow ends `success`. `Position` is `0x` plus the hex start LSN, usable as the next run's `fromLSN`. An update is two events, the old image (`Before`) then the new image (`After`). `Before` and `After` are keyed by column name. With `features.meta` true each row's `meta` carries the start LSN as `_mssql_lsn`. A missing capture instance ends the run `failure` with an `error` event whose `stage` is `source`.

### SQL Server change capture: Service Broker

Set `"capture": "serviceBroker"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `queueName` | yes | The queue to receive from. Letters, digits and underscores only. |
| `schemaName` | yes | The queue's schema, such as `dbo`. Letters, digits and underscores only. |
| `timeout` | yes | Milliseconds each `RECEIVE` waits for a message, an integer. A negative value waits without limit. |

The queue, its service, contract and message types, and `ENABLE_BROKER` on the database belong to the operator; the engine creates nothing. The read runs `WAITFOR (RECEIVE ...)` in a loop, so **each message is removed from the queue as it is read**. With a non-negative `timeout` the read ends `success` the first time a wait finds no message; with a negative one it does not end by itself and needs a `terminate` hook, `cancel`, or end of input. `EndDialog` and `Error` messages are delivered as rows and then end their conversation.

```go
package hook

import "etlfunnel/execution/models"

func Parse(m models.MicrosoftServerServiceBrokerRawMessage) (map[string]any, error) {
	return map[string]any{"body": string(m.Body), "type": m.MessageTypeName, "conversation": m.ConversationHandle}, nil
}
```

A queue that does not exist ends the run `failure` with an `error` event whose `stage` is `source` (`EF-E627`).

---

## Oracle (5)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `username` | yes | User. |
| `password` | no | Password. |
| `host` | yes | Host. |
| `port` | yes | Usually `1521`. |
| `database` | yes | The **service name** (for example `FREEPDB1` for Oracle Free), not a SID. The connect string is `host:port/database`. |

The session time zone is set to UTC. The Oracle Instant Client library is included in the image; the tarball has it in `bin/libDir/oracle/instantclient` next to the engine, and `libaio` must be installed.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `query` | yes | SQL text. A trailing `;` is tolerated. No PL/SQL blocks. |
| `recordsPerBatch` | no | Integer; `0`/absent for the driver default. |
| `prefetchSize` | no | Integer; `0`/absent for the driver default. |

**Value mapping (verified, Oracle Free 23).** With `SELECT 1 a, 2.5 b, 'x' c, TO_DATE(...) d, TO_TIMESTAMP(...) e, NULL f, TO_CLOB('cl') g, HEXTORAW('DEADBEEF') h, CAST(12345678901234567890 AS NUMBER(38)) i, 'x' "Mixed" FROM dual`:

```json
{"A":"1","B":"2.5","C":"x","D":"2026-01-02T03:04:05Z","E":"2026-01-02T03:04:05Z","F":"","G":"cl","H":"3q2+7w==","I":"12345678901234567890","Mixed":"x"}
```

- **Every number is a string** (`"1"`), exact at any precision.
- **`NULL` is `""`**, not `null`.
- `DATE` and `TIMESTAMP` are RFC 3339 with `Z` (UTC). `CLOB` is text. `RAW`/`BLOB` is base64.
- **Unquoted aliases and column names are upper-cased** (`A`, `B`). Quote an alias (`AS "id"`) to control case.

**Discovery.**

```sql
SELECT table_name FROM user_tables ORDER BY table_name;
SELECT column_name, data_type, nullable FROM user_tab_columns WHERE table_name = 'ORDERS' ORDER BY column_id;
```

**Errors.** `EF-E633`. A missing Oracle client library gives `ORA-00000: DPI-1047: Cannot locate a 64-bit Oracle Client library`.

### Oracle change capture: CDC (LogMiner)

Set `"capture": "cdc"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `extractionMode` | yes | `hotlog` mines the current redo logs and keeps polling; `archive` mines archived logs and ends the flow when a poll finds nothing. |
| `pollingInterval` | yes | A positive Go duration such as `2s`, the time between LogMiner polls. |
| `scnType` | yes | `current` starts at the current SCN, `number` at `startSCN`, `timestamp` at `startTime`. |
| `startSCN` | with `scnType: number` | A positive integer. |
| `startTime` | with `scnType: timestamp` | An RFC 3339 timestamp; its clock reading is converted to an SCN without regard to the zone. |
| `sourceTables` | no | A list of `OWNER.TABLE` names in upper case. Default: every table. |
| `includeOperations` | no | A list of `INSERT`, `UPDATE`, `DELETE`, `DDL`. Default: all. |
| `batchSize` | no | Positive integer; caps the rows per poll in `archive` mode. |

The database needs `ARCHIVELOG` mode and supplemental logging, and the user needs the `LOGMINING` privilege and `SELECT` on `V_$DATABASE` and `V_$LOGMNR_CONTENTS`; these belong to the operator. `ONLINE` extraction is not offered.

```go
package hook

import "etlfunnel/execution/models"

func Parse(e models.OracleChangeEvent) (map[string]any, error) {
	return map[string]any{"op": string(e.Operation), "table": e.Table, "scn": e.Position, "redo": e.RedoSQL}, nil
}
```

Oracle gives the change as SQL, not as column values: `RedoSQL` and `UndoSQL` hold the statements, and `Before` and `After` are not filled. `Position` is the SCN, usable as the next run's `startSCN`. With `features.meta` true each row's `meta` carries the SCN as `_oracle_scn`. In `hotlog` mode the run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input. A start time the database no longer maps to an SCN ends the run `failure` with an `error` event whose `stage` is `source`. A failing poll after the start (for example LogMiner refusing to start) is logged and retried each interval, not reported as a failure.

---

## Redis (6)

**Config**: `host` (yes), `port` (yes), `username`, `password`, `databaseIndex` (integer, default `0`).

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `keyPatterns` | one of the two | Array of glob patterns (`user:*`), scanned with the Redis `SCAN` command. |
| `keys` | one of the two | Array of exact key names. |
| `scanCount` | no | Integer hint for `SCAN` page size. |

The hook must set at least one of `KeyPatterns` and `SpecificKeyList` (the earlier `keyPatterns` and `keys`), else `EF-E101` with `detail` `sourceQuery hook: GenerateKeys returned options without KeyPatterns or SpecificKeyList`.

**Behaviour and gotchas (verified).**

- One row per key. **Keys that do not exist are skipped silently.** Keys of types other than string, list, set, zset and hash (streams, module types) are **skipped silently**: a stream key matched by a pattern produces no row and no error.
- The whole value of a key is loaded at once, so a huge list or hash is one huge row.
- `keyPatterns: ["*"]` scans the entire keyspace. Use narrow patterns on large databases.
- Set member order is not defined.

**Row shape**: `{"key":..., "dataType":..., "ttlSeconds":..., "value":...}`.

| `dataType` | `value` |
|---|---|
| `string` | string |
| `list` | array of strings, in list order |
| `set` | array of strings |
| `zset` | array of `{"Member":"m1","Score":1}` objects, ascending score |
| `hash` | object of field to string |

`ttlSeconds` is the remaining time to live in seconds (a number, for example `3552`). A key **without** an expiry has `ttlSeconds` `-1e-9` (that is, "no TTL").

```json
{"dataType":"hash","key":"h:1","ttlSeconds":-1e-9,"value":{"f1":"v1","f2":"v2"}}
{"dataType":"string","key":"user:2","ttlSeconds":3552,"value":"bob"}
```

**Errors.** `EF-E647` (execute), `EF-E648` (read).

### Redis change capture: keyspace notifications

Set `"capture": "keyspace"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `subscriptionMode` | yes | `keyspace` (one channel per key pattern), `keyevent` (one channel per event name) or `both`. |
| `database` | yes | The database index the notifications belong to, a non-negative integer. |
| `keyPatterns` | yes | A non-empty list of key patterns. They name the keyspace channels and filter every event by key. |
| `notificationTypes` | with `keyevent` or `both` | A list of event names such as `set`, `del`, `expired`. Not allowed with `keyspace`. |

The server must have `notify-keyspace-events` set to include the events wanted (`KEA` for all); that belongs to the operator, and the engine changes no server setting.

```go
package hook

import "etlfunnel/execution/models"

func Parse(e models.RedisRawKeySpaceEvent) (map[string]any, error) {
	return map[string]any{"key": e.Key, "event": e.Event}, nil
}
```

The map `Parse` returns must contain a string `key` that matches one of `keyPatterns`; an event whose map has no such `key` is dropped without an error. For a keyspace channel `Key` is the key and `Event` the event name; for a keyevent channel `Key` is the key and `Event` the event name from the channel. Pub/sub keeps no history, so only events after the subscription starts are seen. With `features.meta` true `meta` carries `_redis_channel`. The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input.

### Redis change capture: streams

Set `"capture": "streams"` on the flow. The engine emits the stream entry as the row, so a pipeline needs no hooks of its own (a `terminate` hook is still allowed). Props:

| Prop | Required | Meaning |
|---|---|---|
| `streamNames` | yes | A non-empty list of stream keys. |
| `startFrom` | yes | `$` for entries added from now on, or an entry ID such as `0` to read from that point. |
| `batchSize` | yes | A positive integer, the `COUNT` of each read. |
| `blockTime` | yes | Milliseconds to wait for new entries, a non-negative integer. `0` does not block. |
| `consumerGroup` | no | Reads through a consumer group. The group is created if missing. |
| `consumerName` | with `consumerGroup` | The consumer's name in the group. |
| `claimMinIdle` | no, with `consumerGroup` | A positive number of milliseconds; also claims pending entries idle that long. |

A row is `{"values": {<field>: <value>, ...}, "timestamp": <time from the entry ID>}`; with `features.meta` true, `meta` holds `_redis_stream_name` and `_redis_stream_message_id`. With a `consumerGroup`, entries are acknowledged (`XACK`) once the destination has confirmed them, which is the same behaviour as in a pipeline run. Without one there is nothing to acknowledge. Without a group, a read from an entry ID returns what exists, and if that first read finds nothing the run ends `success`; otherwise it keeps following the stream. Group reads and `$` reads do not end by themselves; end the run with a `terminate` hook, `cancel`, or end of input.

---

## RabbitMQ (7)

**Config**: `username` (yes), `password` (yes), `host` (yes), `vhost` (yes; use `/` for the default), `port` (yes, `5672`), `useTLS` (boolean; TLS on if true).

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `queueName` | yes | The queue. It must already exist. |
| `prefetchCount` | no | Integer. Ignored with `Ack: models.RabbitMQAckNone`: that mode never acknowledges, so a prefetch window would fill with unacknowledged messages and the read would stall after `prefetchCount` of them. |
| `ack` (`Ack`) | set it | `models.RabbitMQAckNone`, `AfterCommit` or `Auto`. **Always set it explicitly: the zero value is `AfterCommit`, which deletes the messages it reads.** |

**Behaviour. With `Ack: models.RabbitMQAckNone` the read leaves the messages in the queue.** The read ends only if the hook sets `DrainToEmpty: true`.

- It first checks the queue (it must already exist). It counts the messages waiting at that moment, reads exactly that many, and ends. Messages that arrive later are not read. An empty queue ends immediately with no rows and success.
- `ack` decides what happens to the messages (verified with `rabbitmqctl list_queues`, three messages, two reads each):

  | `ack` | Queue after the read | A second read |
  |---|---|---|
  | `none` | unchanged, 3 ready | 3 rows again |
  | `after_commit` | empty; each message is acknowledged once its row has been delivered | 0 rows |
  | `auto` | empty; acknowledged on delivery | 0 rows |

  With `after_commit` or `auto` RabbitMQ **deletes** what was read. Use them only on a queue whose messages you can lose.
- A queue that does not exist makes the pipeline fail with an `error` event: `EF-E643`, message `RabbitMQ source setup failed`, and a `detail` that names the queue (verified, no run logging needed). `flow_done` shows `endReason: "failure"`.

**Row shape** (verified): `{"body":..., "contentType":..., "exchange":..., "routingKey":..., "headers":...}`. `body` is text (the payload interpreted as a string). `headers` is an object of the message headers.

```json
{"body":"msg1","contentType":"text/plain","exchange":"","headers":{"h":"v"},"routingKey":"docq"}
```

Reading from an exchange is not supported.

**Errors.** `EF-E643` (execute), `EF-E644` (ack), `EF-E645` (parse, warn).

### RabbitMQ change capture: exchanges

Set `"capture": "exchange"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `exchangeName` | yes | The exchange to consume from. |
| `exchangeType` | yes | `direct`, `topic`, `fanout` or `headers`. |
| `queueName` | yes | The queue that receives the messages. |
| `routingKeys` | for `direct` and `topic` | A list of routing keys (or topic patterns) to bind the queue with. |
| `prefetchCount` | no | A positive integer. |

The read declares the exchange and the queue as durable if they do not exist, and binds the queue with each routing key. A declaration that disagrees with an existing object, for example another `exchangeType`, ends the run `failure` with `EF-E643` and the broker's `PRECONDITION_FAILED` in `detail`. Messages are acknowledged once the destination has confirmed them, as in a pipeline run; the queue keeps collecting messages after the run ends.

```go
package hook

import "etlfunnel/execution/models"

func Parse(m models.AMQPRawMessage) (map[string]any, error) {
	return map[string]any{"body": string(m.Body), "routingKey": m.RoutingKey, "exchange": m.Exchange}, nil
}
```

The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input.

---

## Kafka (8)

**Config**: `brokers` (yes; array of `host:port`), `clientID`, `saslMechanism` (`PLAIN`, `SCRAM-SHA-256` or `SCRAM-SHA-512`; enables SASL when set), `saslUsername`, `saslPassword`, `tlsEnabled` (boolean), `tlsSkipVerify` (boolean, only with `tlsEnabled`), `kafkaVersion` (for example `"3.6.0"`; when empty it uses a compatibility default of 2.8.0).

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `topics` | yes | Array of topic names. |
| `groupId` (`GroupID`) | set it | Consumer group id. Use a fresh one per read (for example `fmt.Sprintf("adhoc-%d", time.Now().UnixNano())`) so reads never share or disturb offsets. A reused id resumes after the last committed offset. |

**Behaviour.**

- With `InitialOffset: sarama.OffsetOldest` and `DrainToEnd: true` it starts at the **oldest available offset** and ends when every partition it was assigned has reached the end offset that existed when reading began. New messages arriving during the read are not chased.
- **A Kafka read ends a few seconds after the last row.** Verified on Kafka 3.9 on 2026-10-01: a 3-message topic gave `firstRowMs` 3126, `streamMs` 1513, `durationMs` 6155; a topic that does not exist gave `durationMs` 3368 and no rows. A partition whose last offset is a transaction commit marker also ends (a transactional topic with 3 messages gave `durationMs` 6657): after a partition goes quiet for about 2 seconds the engine checks the broker for anything left to read and ends the partition only if nothing is.
- A topic that does not exist, or is empty, ends with success and no rows (verified). Nothing tells you the topic was missing.
- Offsets are marked as each message is delivered and committed to the broker at most once a second and again when the read ends (a commit per message stalled a 1000-message read for about 30 seconds). After a crash, up to a second of delivered messages can be read again. With a generated group id this is harmless (the group is never reused). **If you supply a `groupId` and reuse it, the next read resumes after the last committed offset** instead of starting from the oldest. Omit `groupId` unless you want that.
- To read explicit partitions without a group, see the partition assignment capture below.

**Row shape** (verified): `{"topic":..., "partition":..., "offset":..., "key":..., "value":..., "headers":...}`.

- `key` is text (empty string when the message has no key).
- `value` is the **decoded JSON when the payload is valid JSON** (so `{"a":1}` becomes an object, `123` becomes a number, `true` a boolean, `"abc"` with quotes a string), and the payload as text otherwise.
- `headers` is an object of header name to text.

```json
{"headers":{},"key":"k1","offset":0,"partition":1,"topic":"doc.t1","value":{"a":1}}
{"headers":{},"key":"k2","offset":1,"partition":1,"topic":"doc.t1","value":"plain text"}
```

**Errors.** `EF-E617` (consume, warn). Broker connection problems surface as a connection error.

### Kafka change capture: partition assignment

Set `"capture": "assignment"` on the flow. Every pipeline then takes `hooks.parse` instead of `hooks.sourceQuery`, and this prop:

| Prop | Required | Meaning |
|---|---|---|
| `partitions` | yes | A non-empty list of `{"topic": ..., "partition": <integer>, "offset": ...}`. `offset` is `"oldest"`, `"newest"` or a non-negative integer. |

The read consumes the listed partitions directly, with no consumer group, so it commits no offsets. The topic and partition must exist; one that does not ends the run `failure` with an `error` event whose `stage` is `source`.

```go
package hook

import "etlfunnel/execution/models"

func Parse(m models.KafkaRawMessage) (map[string]any, error) {
	return map[string]any{"value": string(m.Value), "partition": m.Partition, "offset": m.Offset}, nil
}
```

The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input.

---

## Elasticsearch (9)

**Config**: `url` (yes, for example `http://localhost:9200`), `username` + `password` (basic auth, both needed), `apiKey` (takes priority over username/password), `cloudId` (Elastic Cloud; replaces `url`), `insecureSkip` (boolean, skips TLS verification). The connection is pinged on connect and fails if the cluster is unreachable.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `index` | yes | Index name. Required for **every** query type, including `SQL` (where it is not otherwise used). |
| `queryType` (`QueryType`) | set it | `models.ElasticQueryTypeSearch`, `Scroll`, `Get`, `MGet` or `SQL` (the strings `SEARCH`, `SCROLL`, `GET`, `MGET`, `SQL`). No default is applied. |
| `body` (`Body`) | depends | The request body, a `map[string]any`. For `SEARCH` and `SCROLL` no default is applied: set `{"query":{"match_all":{}}}` to read everything. |
| `scrollTimeout` | no | Scroll keep-alive for `SCROLL`, a `time.Duration` such as `30 * time.Second`. No default is applied: set it for `SCROLL` (for example `time.Minute`). A value that is not a positive duration fails the pipeline with `EF-E608` and `EF-E101` naming the value (verified with `"soon"`). |
| `documentId` | for `GET` | The document id. |
| `responseType` (`ResponseType`) | set it | `models.ElasticResponseTypeHits` or `Aggregations`. Only valid with `SEARCH`; any other value, or `aggregations` with another `queryType`, fails the pipeline. |

**What each type does (verified against Elasticsearch 8.10).**

| `queryType` | Sends | `body` | Rows |
|---|---|---|---|
| `SEARCH` | `_search` on the index | Set it (`match_all` reads everything). | One row per hit: the hit's `_source` with the hit's `_id` added. |
| `GET` | `GET /index/_doc/<documentId>` | not used | One row: the `_source` with `_id` added. |
| `MGET` | `_mget` | `{"ids":["1","2"]}` | One row per requested id. A missing id yields a row holding only its `_id`, `{"_id":"nope"}`, with `found: false` in `meta`. |
| `SQL` | `_sql` | `{"query":"SELECT name, age FROM idx"}` | One row per result row, keys are the column names. |
| `SCROLL` | scroll search with the `scrollTimeout` keep-alive | Set it (`match_all` reads everything). | One row per hit across all scroll pages. Verified: 25 documents with `size:4` (seven pages) returned 25 distinct rows, and with no `body` returned all 25. |

Behaviours that matter:

- **`SEARCH` returns a single page.** Elasticsearch's default is **10 hits**. Set `size` in the body (up to 10,000) to get more (verified: `size:100` returned all 15 documents; the default returned 10). There is no deep paging. To page, run repeated requests with `from` or `search_after` in your own logic, or use `SQL`.
- **`SQL` returns a single response page**, at most `fetch_size` rows (default 1000). Verified: `fetch_size:4` returned 4 rows and the cursor was not followed.
- **The row is the `_source` plus `_id`.** `_id` is added to the row for `SEARCH`, `SCROLL`, `GET` and `MGET` (Elasticsearch does not allow an `_id` field inside a document, so it cannot collide). `_index`, `_score`, `_version`, `found` and the other envelope fields are not in the row; with `features.meta` they arrive in `meta` (verified, see [protocol.md](protocol.md#row)). `SQL` rows have only the selected columns.
- **Aggregations need `ResponseType: models.ElasticResponseTypeAggregations`.** `Hits` returns the hits; the `aggregations` object then arrives only in each row's `meta` (with `features.meta` true), and a search with only `aggs` (`size:0`) succeeds with zero rows. With `Aggregations` the hits are ignored and **one row** is returned whose data is the response's `aggregations` object (for example `{"by_status":{"buckets":[...]}}`); the rest of the envelope (`took` and so on) is in `meta`. A response with no `aggregations` yields no row and a warning (`EF-E609`). Aggregate with `SQL` (`SELECT COUNT(*) AS c, AVG(age) AS a FROM idx` returns `{"a":8,"c":15}`).
- An error from Elasticsearch (unknown index, bad body) is reported as `EF-E608` "Elasticsearch returned error". `detail` is the HTTP status followed by Elasticsearch's own error body, cut at 2048 characters, for example `404 Not Found: {"error":{"root_cause":[{"type":"index_not_found_exception","reason":"no such index [x]"...` (verified for an unknown index and an unknown query clause).

**Discovery** (Elasticsearch SQL, verified):

```json
{"name":"tables","props":{"index":"x","queryType":"SQL","body":{"query":"SHOW TABLES"}}}
{"name":"cols","props":{"index":"x","queryType":"SQL","body":{"query":"DESCRIBE myindex"}}}
```

`SHOW TABLES` rows: `{"catalog":"docker-cluster","kind":"INDEX","name":"docidx","type":"TABLE"}`. `DESCRIBE` rows: `{"column":"age","mapping":"long","type":"BIGINT"}`.

**Errors.** `EF-E607` (config), `EF-E608` (request), `EF-E609` (decode).

---

## Qdrant (25)

**Config**: `host` (yes), `port` (the **gRPC** port, default `6334` when `0` or omitted; the REST port `6333` is not used), `apiKey` (sent with every request), `useTLS` (boolean), `insecureSkip` (boolean, skips certificate verification, only meaningful with `useTLS`). The connection is health-checked on connect and fails if the server is unreachable. The config names the server only: which collection a read or write uses is not part of the connection.

**Read hook.** `GenerateQuery` returns `*models.QdrantQueryOptions`.

| Field | Required | Meaning |
|---|---|---|
| `Collection` | yes | The collection to read. |
| `QueryType` | yes | `models.QdrantQueryTypeScroll`, `Get` or `Search` (the strings `SCROLL`, `GET`, `SEARCH`). No default is applied: an empty or unknown value fails the pipeline with `EF-E666` and `detail` `unsupported QdrantQueryOptions.QueryType ""`. |
| `Match` | no | `map[string]any` of equality conditions on payload fields, all of which must hold. Values are string, bool or an integer type; anything else fails the pipeline with `EF-E666`. |
| `Filter` | no | A `*qdrant.Filter` for conditions `Match` cannot express. Combined with `Match` when both are set. |
| `OmitPayload` | no | `true` leaves the payload out of the row. |
| `WithVectors` | no | `true` adds the vectors to the row. |
| `PageSize` | no | `SCROLL`: points per request, `0` means 256. |
| `Limit` | no | `SCROLL`: stop after this many points, `0` reads them all. `SEARCH`: how many nearest points, `0` means 10. |
| `PointIDs` | for `GET` | The ids to fetch: unsigned integers or UUID strings. |
| `Vector` | for `SEARCH` | The query vector. |
| `VectorName` | no | `SEARCH`: the named vector to search against. Empty uses the collection's unnamed vector. |
| `ScoreThreshold` | no | `SEARCH`: a `*float32`; points scoring worse are dropped. |

**What each type does (verified against Qdrant 1.12).**

| `QueryType` | Sends | Rows |
|---|---|---|
| `SCROLL` | paged `Scroll`, ordered by point id | One row per point, across all pages. Verified: 1000 points with the default page size (four pages) returned 1000 rows, and `Limit: 2` returned 2. |
| `GET` | `Get` of `PointIDs` | One row per point that exists, in the order Qdrant returns them. An id that does not exist is skipped, not an error (verified: ids `2`, `4` and `99` returned two rows). |
| `SEARCH` | `Query` with `Vector` | The `Limit` nearest points, best first, each with its `_score`. |

Behaviours that matter:

- **The row is the point's payload fields plus `_id`.** `_id` is the point id: a number for an integer id, a string for a UUID id. `SEARCH` adds `_score`. With `WithVectors`, an unnamed vector arrives as `_vector` (a list of numbers) and named vectors as `_vectors`, a map from name to a list; a sparse vector is `{"indices":[...],"values":[...]}`. A payload field named `_id`, `_score`, `_vector` or `_vectors` is overwritten. Verified row: `{"_id":1,"active":false,"id":1,"name":"item-1","note":"note-1","price":1.25,"qty":1}`; with `WithVectors`, `"_vector":[1,0,0,0]` is added.
- **Payload values keep their JSON type.** Integers are numbers, floats are numbers, strings are strings, a stored `null` is `null` (verified). A point with no payload has only `_id`.
- **With `features.meta`, `meta` holds `_qdrant_collection` and `_qdrant_point_id`.**
- **A vector may be normalised by the collection.** A collection created with the `Cosine` distance stores vectors normalised to length 1, so `[1,1,0,0]` reads back as `[0.7071,0.7071,0,0]`.
- **A missing collection** fails the read with `EF-E667` "Qdrant request failed"; `detail` is the server's reply, for example `ScrollAndOffset() failed: nope_nope: rpc error: code = NotFound desc = Not found: Collection `nope_nope` doesn't exist!` (verified).
- **Cancelling ends the read.** The channel closes after the current page (verified); a scroll is offset-based, so nothing stays open on the server.

**Discovery.** A `SCROLL` with `Limit: 5` shows the payload fields; `WithVectors: true` shows the vector shape.

**Change capture.** Qdrant has no change feed, so the only modes are the default query read and [user-defined capture](#user-defined-capture-every-connector).

**Errors.** `EF-E666` (config: unsupported `QueryType`, an unusable `Match` or `Filter`), `EF-E667` (request).

---

## GraphQL (26)

**Config**: `endpoint` (yes, the full URL of the GraphQL endpoint), `authType` (`bearer`, `apiKey`, `basic`, `oauth2` for client credentials, `oauth2Refresh` for a refresh token, or `custom`; empty sends no credentials), then the fields of that type: `token`; `apiKey` and `apiKeyHeader` (default `X-API-Key`); `username` and `password`; `clientID`, `clientSecret`, `tokenURL` and `scopes` (oauth2), or `clientID`, `clientSecret`, `tokenURL` and `refreshToken` (oauth2Refresh); `customAuth` (`tokenURL`, `method`, `headers`, `body`, `tokenPath`, `expiryPath`, `tokenPrefix`). `tlsSkipVerify` (boolean) skips certificate verification. Authentication behaves as for [REST API](#rest-api-11). The connection sends `query { __typename }` on connect and fails when the endpoint is unreachable, answers with an HTTP error status or returns `errors`. Which query a read sends is not part of the connection.

**Read hook.** `GenerateQuery` returns `*models.GraphQLQueryOptions`.

| Field | Required | Meaning |
|---|---|---|
| `Query` | yes | The query document. |
| `DataPath` | yes, unless `ParseFn` is set | Dotted path from the response's `data` object to the list or connection to read, for example `repository.issues`. A leading `data.` is accepted. |
| `OperationName` | no | Which operation of the document to run when it holds more than one. |
| `Variables` | no | Variables sent with every request. |
| `Headers` | no | Extra headers sent with every request, on top of the connection's auth. |
| `CursorVariable` | no | The variable that receives `pageInfo.endCursor` on the next request. Empty means a single request. |
| `MaxPages` | no | Stop after this many pages. `0` means all pages. |
| `ParseFn` | no | `func(models.GraphQLRawResponse) ([]map[string]any, error)`: turns the raw response (`Headers`, `Body` bytes, `StatusCode`) into the rows, in place of `DataPath`. A response with `errors` still fails before it is called. |
| `NextPageToken` | with `ParseFn` and `CursorVariable` | `func(body []byte, headers http.Header) (string, bool)`: returns the next cursor, `false` ends the read. Replaces `pageInfo`; with it set, `DataPath` may point at a plain list. |

**What becomes a row.**

| Value at `DataPath` | Rows |
|---|---|
| A connection with `nodes` | One row per node. |
| A connection with `edges` | One row per `edges[].node`. |
| A plain list of objects | One row per element. Not allowed with `CursorVariable`. |
| An object with neither `nodes` nor `edges` | One row, the object. Not allowed with `CursorVariable`. |

- **Paging.** With `CursorVariable` set, the read sends the previous page's `pageInfo.endCursor` in that variable until `pageInfo.hasNextPage` is false or `endCursor` is empty, or `MaxPages` is reached. The query must select `pageInfo { hasNextPage endCursor }`; a connection without `pageInfo` fails the read with `EF-E670`.
- **Errors.** A response whose `errors` array is not empty fails the run with `EF-E670`, even on HTTP 200 and even when it also carries `data`; no row of that response is delivered. An unreachable endpoint, or an HTTP error status with no GraphQL `errors` body, fails it with `EF-E669`.
- **A path that does not resolve** (a missing key, `null`, or a value that is neither a list nor an object) fails the read with `EF-E670` and the key in `detail`.
- **Retries.** The engine does not retry a request and does not read rate-limit or cost information from the response.
- **With `features.meta`, `meta` holds `_graphql_cursor`**: the cursor that fetched the row's page, empty for the first page.

**Change capture.** GraphQL has no change feed, so the only modes are the default query read and [user-defined capture](#user-defined-capture-every-connector).

## SOAP (27)

**Config**: `endpoint` (yes, the full URL of the service), `soapVersion` (`1.1` or `1.2`; empty means `1.1`), `authType` and the auth fields exactly as for [GraphQL](#graphql-26) and [REST API](#rest-api-11) (`bearer`, `apiKey`, `basic`, `oauth2`, `custom`; `tlsSkipVerify`). The connection sends a `GET` to the endpoint on connect and fails when it is unreachable or answers 401 or 403. Which operation a read calls is not part of the connection.

**Read hook.** `GenerateQuery` returns `*models.SOAPQueryOptions`.

| Field | Required | Meaning |
|---|---|---|
| `Body` | yes | The XML of the operation element, without the Envelope or Body wrapper; the engine adds them. |
| `DataPath` | yes, unless `ParseFn` is set | Dotted path of element names, without namespace prefixes, from the response's Body to the repeating element to read, for example `GetOrdersResponse.Orders.Order`. A leading `Body.` is accepted. |
| `Action` | no | The SOAPAction. On 1.1 it is sent as the quoted `SOAPAction` header; on 1.2 as the `action` parameter of the `Content-Type`. |
| `HeaderXML` | no | XML placed inside the Envelope's Header. |
| `Headers` | no | Extra HTTP headers sent with every request, on top of the connection's auth. |
| `CursorPlaceholder` | no | A token inside `Body` that is replaced by the cursor on each request. Empty means a single request. |
| `CursorPath` | with `CursorPlaceholder`, unless `NextPageToken` is set | Dotted path from the response's Body to the element whose text is the next cursor. |
| `InitialCursor` | no | The cursor sent on the first request. |
| `MaxPages` | no | Stop after this many pages. `0` means all pages. |
| `ParseFn` | no | `func(models.SOAPRawResponse) ([]map[string]any, error)`: turns the raw response (`Headers`, Envelope `Body` bytes, `StatusCode`) into the rows, in place of `DataPath`. A Fault still fails before it is called. |
| `NextPageToken` | no | `func(body []byte, headers http.Header) (string, bool)`: returns the next cursor, `false` or an empty token ends the read. Replaces `CursorPath`; `CursorPlaceholder` still marks where it goes in `Body`. |

**What becomes a row.** Every element `DataPath` matches is one row, a map of its child elements by local name; a name that repeats becomes a list, attributes appear as `@name`, and the text of an element that also has attributes appears as `#text`. An element with only text becomes `{name: text}`. All values are strings. If the parent of the last path element exists but has no children (an empty list), the read returns no rows and does not fail.

- **Paging.** With `CursorPlaceholder` set, the read replaces the token in `Body` with the cursor (XML-escaped) and sends it; the text at `CursorPath` becomes the next cursor. It stops when that element is missing or empty, equals the cursor just sent, or `MaxPages` is reached.
- **Faults.** A SOAP Fault fails the run with `EF-E673`, on HTTP 200 and on the HTTP 500 that SOAP 1.1 uses, for both 1.1 (`faultcode`, `faultstring`, `detail`) and 1.2 (`Code/Value`, `Reason/Text`, `Detail`). An unreachable endpoint, an HTTP error status without a Fault, or a body that is not XML fails it with `EF-E672`. A path that does not resolve fails it with `EF-E673`.
- **Not covered.** WS-Security headers are not generated (put them in `HeaderXML`), attachments (MTOM) are not handled, and the WSDL is not read: the body is the XML you write. The engine does not retry a request.
- **With `features.meta`, `meta` holds `_soap_cursor`**: the cursor that fetched the row's page, empty for the first page unless `InitialCursor` is set.

**Change capture.** SOAP has no change feed, so the only modes are the default query read and [user-defined capture](#user-defined-capture-every-connector).

## MongoDB (10)

**Config**: `host` (yes), `port` (yes), `database` (yes), `isAtlas` (boolean; `true` means `host` is a `mongodb+srv` DNS name and `port` is ignored), `username`, `password`. When both username and password are given, authentication uses the `admin` database. Credentials are placed in the connection URI unescaped, so characters such as `@`, `:` or `/` in a password will break it. The connection is pinged on connect.

**Read hook.** `CommandDoc` is the `find` command as a `bson.D`, with `find` as its first key (a Mongo command document needs its command name first, and a `bson.D` keeps key order). The parameters the earlier props named are keys of that command:

| Key | Required | Meaning |
|---|---|---|
| `find` | yes | Collection name in the config's `database`. |
| `filter` | no | A `bson.M` filter. `bson.M{}` means all documents. |
| `sort` | no | A `bson.D` whose key order is the priority order: `bson.D{{Key: "ts", Value: -1}, {Key: "n", Value: 1}}`. |
| `projection` | no | A `bson.M` such as `bson.M{"n": 1}` (`_id` is included unless you exclude it). |
| `limit` | no | An `int64`. `0`/absent means unlimited. |

Only the `find` command is issued. Aggregation pipelines, `distinct`, `count` and listing collections are not available. **There is no way to list collection names**; you need to know them.

```go
&models.MongoSourceQueryOptions{CommandDoc: bson.D{
	{Key: "find", Value: "orders"},
	{Key: "filter", Value: bson.M{"status": "open"}},
	{Key: "sort", Value: bson.D{{Key: "status", Value: 1}, {Key: "n", Value: -1}}},
	{Key: "projection", Value: bson.M{"n": 1}},
	{Key: "limit", Value: int64(100)},
}}
```

**Row shape** (verified). The document, as JSON:

```json
{"_id":1,"arr":[1,"a"],"big":9007199254740993,"bin":{"Subtype":0,"Data":"eHk="},"d":"2026-01-02T03:04:05Z","dec":"1.25","n":5,"nul":null,"oid":"650000000000000000000001","status":"open","sub":{"x":1}}
```

- `ObjectId` values are 24-character hex strings. `Date` is RFC 3339 UTC. `Decimal128` is a string. `int64` is an exact integer. Binary is `{"Subtype":n,"Data":"<base64>"}`. Sub-documents and arrays are preserved.
- Documents of one collection can have different keys; a row has only the keys that document has.
- A collection that does not exist returns zero rows and success.

**Errors.** `EF-E623` (read/command), `EF-E624` (decode).

### MongoDB change capture: change streams and oplog

Neither mode takes a `parse` hook: the engine emits the server's document as the row, so a pipeline needs no hooks of its own (a `terminate` hook is still allowed). Props that hold documents are written as extended JSON, so a BSON type that JSON lacks is written as `{"$timestamp": {"t": 1, "i": 1}}`, `{"$oid": "..."}` or `{"$date": "2026-01-02T03:04:05Z"}`. Sub-documents keep their key order.

**Change streams**: `"capture": "changeStream"`. The server must be a replica set or sharded cluster.

| Prop | Required | Meaning |
|---|---|---|
| `collection` | no | The collection to watch. Absent: the whole `database` of the registration. |
| `pipeline` | no | A list of aggregation stages applied to the stream, such as `[{"$match": {"operationType": "insert"}}]`. |
| `fullDocument` | no | `updateLookup`, `whenAvailable`, `required` or `default`. Without it an update carries only the changed fields. |
| `resumeAfter` | no | A resume token document, such as `{"_data": "826..."}`. |
| `startAfter` | no | Like `resumeAfter`, but also valid after an invalidating event. Not together with `resumeAfter`. |

A row is the change document: `operationType`, `ns`, `documentKey`, `fullDocument` where available, and `_id`, which is the resume token for the next run's `resumeAfter`. The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input. With `features.meta` true each row's `meta` carries `_mongo_resume_token` and `_mongo_cluster_time`. A pipeline the server rejects ends the run `failure` with an `error` event whose `stage` is `source`.

**Oplog trailing**: `"capture": "oplog"`. The source must be registered with `database` set to `local`, and the user needs read access to it; otherwise the run is refused with `SH001`.

| Prop | Required | Meaning |
|---|---|---|
| `collection` | yes | The oplog collection, `oplog.rs` on a replica set. |
| `filter` | no | A filter document, such as `{"ns": "app.orders", "op": "i"}`. Absent: every entry. |
| `limit` | no | A positive integer cap on the entries read. |
| `follow` | no | `true` keeps the cursor open and delivers new entries as they arrive; the run then needs a `terminate` hook. Default `false`: a bounded read that ends `success`. |

A row is the oplog entry (`ts`, `op`, `ns`, `o`, ...); with `features.meta` true `meta` carries `_mongo_oplog_ts`. The engine reads only; it creates nothing on the server.

---

## REST API (11)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `baseURL` | yes | Base URL, for example `https://api.example.com/v1`. The read `path` is **appended by plain concatenation**. |
| `authType` | no | `""` (none), `bearer`, `apiKey`, `basic`, `oauth2`, `oauth2Refresh` or `custom`. |
| `token` | bearer | Sent as `Authorization: Bearer <token>`. (For `apiKey` it is used if `apiKey` is empty.) |
| `apiKey`, `apiKeyHeader` | apiKey | Sent in the header named by `apiKeyHeader`; default header `X-API-Key`. |
| `username`, `password` | basic | HTTP Basic. |
| `clientID`, `clientSecret`, `tokenURL`, `scopes` (array) | oauth2 | OAuth 2.0 client-credentials flow. |
| `clientID`, `clientSecret`, `tokenURL`, `refreshToken` | oauth2Refresh | OAuth 2.0 refresh-token flow: the refresh token is exchanged for an access token on the first request and again when the access token expires, and no scope is sent. `tokenURL`, `clientID` and `refreshToken` are required. A provider that issues a new refresh token on every use (a rotating refresh token) invalidates the one in the connection after its first use; the engine does not store the new one. |
| `customAuth` | custom | Object: `tokenURL` (yes), `tokenPath` (yes, a JSON path like `$.data.accessToken`), `method` (default `POST`), `headers` (object), `body` (raw string), `expiryPath`, `tokenPrefix` (default `Bearer`). |
| `tlsSkipVerify` | no | Boolean; skip TLS verification. |

On connect, each pipeline makes one extra `GET` to `baseURL` (any HTTP status counts as reachable; only a network failure aborts). Requests time out after 30 seconds.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `path` | yes | Appended to `baseURL` as-is: include the leading `/` (`"path":"/users"`). Without it you get a malformed URL error (`EF-E652`, `invalid port ":8099arr" after host`). |
| `method` (`Method`) | set it | HTTP method, `GET` for a read. |
| `headers` | no | Object of string to string, added to the request. |
| `queryParams` | no | Object of string to string. Values must be strings. |
| `body` | no | A JSON object, sent as the request body with `Content-Type: application/json`. |

**Behaviour** (verified).

- **Exactly one request is made** per pipeline. No pagination is followed.
- The response must be JSON with a 2xx status. Non-2xx gives `EF-E653` with `detail` `HTTP 404: {"error": "nope"}` (body truncated to 512 characters). Invalid JSON gives `EF-E653` too.
- A JSON **array** response becomes one row per element; an element that is an object is the row, any other element is wrapped as `{"value": <element>}`. A JSON **object** response is one row. Any other JSON (a number, a string) is one row `{"value": ...}`.
- To reach a nested array inside an object response there is no `rootPath`: the object comes back as a single row and you pick the array out of it yourself.

**Errors.** `EF-E651` (request build, e.g. no `path`), `EF-E652` (request execute), `EF-E653` (extract/decode). Unreachable base URL: an error with empty `code` and `detail` `cannot reach REST API at <url>: ...`.

### REST change capture: webhook and cursor

**Webhook**: `"capture": "webhook"`. The engine opens an HTTP listener and turns each `POST` into rows. Every pipeline takes `hooks.parse` and these props:

| Prop | Required | Meaning |
|---|---|---|
| `listenAddr` | yes | The address to bind, such as `127.0.0.1:8081`. Anything but a loopback address is reachable from the network. |
| `path` | yes | The endpoint path, starting with `/`. |
| `secret` | no | Requests must carry `X-Hub-Signature-256: sha256=<hex HMAC-SHA256 of the body>`; others get 401. Absent: unsigned requests are accepted. |
| `recordBufferSize` | no | Non-negative integer buffer for received rows. Default `0` (unbuffered). |

```go
package hook

import (
	"encoding/json"

	"etlfunnel/execution/models"
)

func Parse(r models.RESTAPIRawResponse) ([]map[string]any, error) {
	var rows []map[string]any
	if err := json.Unmarshal(r.Body, &rows); err != nil {
		return nil, err
	}
	return rows, nil
}
```

Only `POST` is accepted (other methods get 405). A `Parse` error fails the whole run with `EF-E653`, and the sender gets 500. A listener that cannot start, for example a port in use, ends the run `failure` with an `error` event whose `stage` is `source` (`EF-E654`). The registration's `baseURL` is still checked for reachability at start. The run does not end by itself; end it with a `terminate` hook, `cancel`, or end of input.

**Cursor**: `"capture": "cursor"`. The engine sends `GET` requests, carrying the cursor in a query parameter, and follows the cursor until the server says there is no more. Every pipeline takes two hooks, `hooks.parse` and `hooks.nextPageToken`, and these props:

| Prop | Required | Meaning |
|---|---|---|
| `path` | yes | Appended to `baseURL`, starting with `/`. |
| `cursorParam` | yes | The query parameter that carries the cursor, such as `after`. |
| `cursorValue` | yes | The first cursor value. Use `""` to start without one. |

`Parse` has the signature above and also receives non-2xx responses (`StatusCode`), so it decides whether they are errors; a returned error ends the run `failure` with `EF-E653`. `NextPageToken` reads the response and returns the next cursor and whether there is one:

```go
package hook

import (
	"encoding/json"
	"net/http"
)

func NextPageToken(body []byte, headers http.Header) (string, bool) {
	var page struct{ Next string }
	if json.Unmarshal(body, &page) != nil {
		return "", false
	}
	return page.Next, page.Next != ""
}
```

The read is bounded: it ends `success` when `NextPageToken` returns `false`. A panic in `NextPageToken` also ends the paging. A failed request ends the run `failure` with `EF-E652`.

---

## Cassandra (12)

**Config**: `hosts` (yes; array of hosts), `keyspace` (yes), `port` (yes, `9042`), `username`, `password`, `consistency` (`any`, `one`, `two`, `three`, `all`, `local_quorum`, `each_quorum`, `local_one`; anything else, or empty, is `quorum`), `dataCenter` (enables DC-aware routing), `tlsEnabled`, `tlsSkipVerify`. Connect and request timeouts are 10 seconds.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `cql` | yes | CQL text. |
| `parameters` | no | Array of bind values for `?` placeholders. |
| `pageSize` | no | Integer; driver page size. |

**Bind parameters are not converted.** The values in `Parameters` are handed to the driver as the Go values your hook puts there, and the driver decides whether they fit the column; a mismatch is reported as `EF-E604`. The engine does not guess a type, because a whole number could be meant for an `int` or a `double` column. Give the Go type the column needs, or write the literal into the CQL.

**Row shape** (verified). One key per selected column:

```json
{"b":"3q2+7w==","big":9223372036854775807,"dec":"1.25","dt":"2026-01-02T00:00:00Z","id":1,"ip":"10.0.0.1","m":{"k":1},"name":"ann","score":1.5,"st":[1,2],"tags":["a","b"],"ts":"2026-01-02T03:04:05Z","u":"550e8400-e29b-41d4-a716-446655440000"}
```

- `uuid` and `inet` are strings; `timestamp` RFC 3339 UTC; `date` is midnight UTC; `decimal` a string; `blob` base64; `list`/`set` arrays; `map` an object.
- **Null cells come back as `null`**, and a stored `0`, `""`, `false` or empty blob keeps its value (verified: a row with only its key gave `null` for every other column; a row with stored zeros gave `0`, `""`, `false` and `""` for the blob). Cassandra does not distinguish an empty collection from a missing one, so an empty or unset `list`, `set` or `map` is `null`.

**Discovery** (verified):

```sql
SELECT table_name FROM system_schema.tables WHERE keyspace_name = 'ks'
SELECT column_name, type FROM system_schema.columns WHERE keyspace_name = 'ks' AND table_name = 't'
```

**Errors.** `EF-E604` with the driver message (`table nope does not exist`).

---

## File sources (13 to 18)

CSV (13), JSON (14), Excel (15), Parquet (16), Avro (17) and fixed-width (18) read local files. All six share the same config and the same handling of `files`.

**Config**: `directory` (yes). A folder the engine can read. In a container, mount the folder and give the path **inside the container**.

**Props common to all**

| Prop | Required | Meaning |
|---|---|---|
| `files` | yes | A non-empty array of file names, **relative to `directory`** (`["a.csv","sub/b.csv"]`). The engine joins `directory` and the name; the joined path is not confined to `directory`, so mount only what you are willing to expose. |
| `rowLimit` | no | Integer. Stop after this many rows in total, across all listed files. `0`/absent means no limit. |

Files are read one after another in the order listed, rows in file order. There is no file glob: list every file. A missing or unreadable file fails the pipeline (`EF-E606` for CSV and so on) with `detail` like `open /data/nope.csv: no such file or directory`; rows delivered from earlier files stay delivered.

### CSV (13)

| Prop | Meaning |
|---|---|
| `delimiter` | One character; default `,`. Only the first character is used. |
| `hasHeader` | Boolean, default `true`. |

- With a header, the first line **of every file** is taken as that file's header and is not emitted. Two files with different layouts (one with a header, one without) will misbehave: the second file's first data line becomes its header (verified).
- Without a header (`hasHeader:false`) keys are `col0`, `col1`, ...
- Every value is a **string**, including numbers; an empty field is `""`. Quoted fields with embedded delimiters/newlines are handled.
- Every data line must have the same number of fields as the first line, else `EF-E606` `record on line N: wrong number of fields`. A wrong `delimiter` typically produces this error.

```json
{"id":"1","name":"ann","score":"1.5"}
{"col0":"1","col1":"ann"}
```

### JSON (14)

| Prop | Meaning |
|---|---|
| `lines` | Boolean, default `false`. `true` for JSON Lines (one object per line, blank lines skipped). |
| `rootPath` | Dot-separated keys leading to the array of rows inside a document whose root is not an array, e.g. `data.items`. |

- Without `lines` and `rootPath`, the file must be a top-level array of objects. Every element must be an object; a scalar element fails with `EF-E615`.
- **The whole file is read and parsed before the first row is emitted.**
- Numbers are parsed as double-precision floats: integers above 2^53 lose precision (verified: `12345678901234567890` arrived as `12345678901234567000`). Nested objects and arrays are preserved; `null` stays `null`.
- Wrong mode gives `EF-E615` with the parser message, e.g. reading an array file with `lines:true`: `json: cannot unmarshal array into Go value of type map[string]interface {}`.

### Excel (15)

| Prop | Meaning |
|---|---|
| `sheetName` | Sheet to read. Takes priority over `sheetIndex`. |
| `sheetIndex` | 0-based sheet position; `0`/absent is the first sheet. An index past the last sheet falls back to the first sheet, silently. |
| `hasHeader` | Boolean, default `true`. The first row supplies the keys. |

- `.xlsx` workbooks. Values are **strings as displayed** (`"1.5"`, `"10"`, `"2026-01-02"`), never numbers.
- A row shorter than the header has only the keys for the cells present (trailing empty cells are omitted).
- The whole sheet is loaded before rows are emitted.
- With `hasHeader:false` keys are `col0`, `col1`, ... and the first row is emitted as data (verified).

### Parquet (16)

No extra props.

- Keys are the column names. Integers and floats are numbers, booleans booleans, optional nulls are `null`, list columns are arrays.
- **Timestamp columns arrive as integers** in the column's own unit (a `timestamp(millisecond)` column gave `1767323045000`), not as date strings. Convert using the column's unit.
- `BYTE_ARRAY` columns arrive as text, so binary content is not preserved reliably.

### Avro (17)

No extra props.

- Object container files (`.avro` with an embedded schema) only.
- Longs are exact numbers, doubles numbers, `null` unions are `null` or the plain value (no wrapper), arrays and maps are preserved, `bytes` are base64, and `timestamp-millis` logical types arrive as RFC 3339 UTC strings (`"2026-01-02T03:04:05Z"`).

### Fixed-width (18)

| Prop | Required | Meaning |
|---|---|---|
| `fields` | yes | Non-empty array of `{"name":..., "start":..., "length":...}`. `start` is a **0-based byte offset**, `length` in bytes. Every entry needs a non-empty `name`. |
| `trimOnRead` | no | Boolean, default `true`: trims surrounding whitespace from each field. |

- Every line of the file is a row; there is no header handling. If a line is too short to contain a field completely, **that field is `""`** (verified: a line `short` gave `""` for a field at offsets 6-9); an empty or too-short line yields a row of empty strings rather than being skipped.
- All values are strings.

```json
{"props":{"files":["fw.txt"],"fields":[{"name":"name","start":0,"length":6},{"name":"n","start":6,"length":4}]}}
```

**Discovery for files**: read a sample with `rowLimit`: `{"files":["x.csv"],"rowLimit":5}`. The first rows show the keys and value shapes. There is no directory listing; ask the caller for file names.

---

## Raw File (28)

Reads local files the same way CSV/JSON/etc. do (same `directory` config, same `files` resolution and missing-file behavior), but never parses a row: **one whole file is one record.**

**Config**: `directory` (yes), same as every other file type.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `files` | yes | A non-empty array of file names, relative to `directory`. Same join/confinement caveat as every other file type. |
| `startAfterPart` | no | Integer, the 0-based index in `files` to resume from; earlier files are skipped. `0`/absent starts from the first file. |

There is **no `rowLimit`**, unlike every other file type — a whole file is already one record, so there is nothing to cap or skip within it.

- A row is `{"name": <the file's name, exactly as given in files>, "body": []byte, the file's raw bytes, untouched}`.
- With `features.meta` true, `meta` carries only `_file_part` (the 0-based index into `files`) — there is no `_file_row`, since nothing resets within a file.
- A missing or unreadable file fails the pipeline (`EF-E675`) the same way CSV's `EF-E606` does; rows delivered from earlier files stay delivered.

```json
{"name":"run.log","body":"<base64>"}
```

---

## Snowflake (20)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `account` | yes | Account identifier (for example `myorg-myaccount`, or a legacy locator such as `xy12345.eu-west-1`). |
| `username` | yes | User. |
| `database` | yes | Default database. |
| `schema` | yes | Default schema. |
| `warehouse` | yes | Warehouse used to run the query. |
| `role` | no | Role to use. |
| `password` | one auth | Password authentication. |
| `privateKey` | one auth | Key-pair authentication: the **base64 encoding of a PEM-encoded PKCS#8 RSA private key** (base64 of the whole PEM text, including the `-----BEGIN ...-----` lines). |
| `oAuthToken` | one auth | OAuth access token. |

Authentication precedence when several are set: `privateKey`, then `oAuthToken`, then `password`.

**Props**: `query` (required), SQL text. Snowflake streams are not available.

**Row shape.** One key per column, taken straight from the Go Snowflake driver. Unquoted identifiers are upper case (`ID`, `NAME`); alias with quotes for lower case. This connector was not exercised against a live account while writing this manual, so the value types are not verified: assume `NUMBER` values may arrive as text and check a sample row.

**Discovery.** `SELECT table_name FROM information_schema.tables WHERE table_schema = CURRENT_SCHEMA()` and `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'ORDERS'`.

**Errors.** `EF-E660`.

### Snowflake change capture: streams

Set `"capture": "stream"` on the flow. The engine emits the stream's rows as they are, so a pipeline needs no hooks of its own. Props:

| Prop | Required | Meaning |
|---|---|---|
| `streamName` | yes | An existing stream, unquoted, optionally qualified (`schema.name` or `database.schema.name`). |
| `consumeTable` | yes | An existing table the engine inserts one row into, in the same transaction, to advance the stream. Same name rules. Its single column must accept a number (the count of rows read). |

The stream, its source table and the consume table belong to the operator; the engine creates nothing. A row has the source table's columns by their Snowflake names (upper case unless quoted) plus the stream's `METADATA$ACTION`, `METADATA$ISUPDATE` and `METADATA$ROW_ID`. The read is bounded and runs in one transaction: the stream's offset advances only after the destination has confirmed every row read, so a run that fails or is cancelled first leaves the rows in the stream for the next read. After a successful read the stream is empty and a second read returns no rows. A stream that does not exist ends the run `failure` with an `error` event whose `stage` is `source` (`EF-E661`). Verified against a live Snowflake account on 2026-10-01.

---

## Amazon Redshift (19)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `host` | yes | Endpoint host name of the cluster or serverless workgroup, without the port. |
| `port` | yes | TCP port, usually 5439. |
| `username` | yes | Database user. |
| `password` | no | Password for that user. |
| `database` | yes | Database to connect to. |
| `sslMode` | yes | `disable`, `require`, `verify-ca` or `verify-full`. Redshift endpoints expect `require` or stricter. |

The connection is a plain PostgreSQL-protocol login (no Data API, no IAM database authentication), so the server must be reachable on its port from where the engine runs.

**Props**: `query` (required), exactly one SQL statement with literals instead of placeholders.

**Row shape.** One key per column. Verified against a real Redshift Serverless workgroup:

| Redshift type | Arrives as |
|---|---|
| `SMALLINT`, `INTEGER`, `BIGINT` | JSON number |
| `REAL`, `DOUBLE PRECISION` | JSON number |
| `DECIMAL`/`NUMERIC` | **string** with every digit (`"12345678901234567890.1234567890"`). The driver returns it as raw bytes and the engine converts those bytes to a string; the value is not changed |
| `BOOLEAN` | `true` / `false` |
| `CHAR`, `VARCHAR` | string; `CHAR(n)` keeps its space padding |
| `DATE`, `TIMESTAMP`, `TIMESTAMPTZ` | `"...Z"` timestamps |
| `TIME` | a timestamp in year 0000. The engine does not reshape it; use a transformer hook |
| `TIMETZ` | a string such as `"10:20:30+05:30"`, with the offset as the server returns it |
| `INTERVAL YEAR TO MONTH` | string such as `"1 year 2 mons"` |
| `SUPER` | **string** of the value's JSON text (`"{\"a\":1}"`), converted from raw bytes as for `DECIMAL`; parse it in a transformer hook if you need the structure |
| `VARBYTE` | **string** of Redshift's hex text (`"616263"`), not decoded to bytes |
| NULL | `null` |

**Discovery.** `SELECT table_name FROM information_schema.tables WHERE table_schema = 'public'` and `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'orders'`.

**Errors.** `EF-E659` for a read failure.

---

## Amazon S3 (22)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `region` | yes | AWS region of the buckets, for example `ap-south-1`. |
| `accessKeyID`, `secretAccessKey` | one auth | A key pair. |
| `useInstanceRole` | one auth | Resolve credentials from the AWS default chain (environment, shared profile, instance or task role). |
| `roleARN` | no | A role to assume with the resolved credentials. |
| `endpoint` | no | Base URL of an S3-compatible service such as MinIO. Setting it switches to path-style addressing. |

A connection with neither a key pair nor `useInstanceRole` is refused at connect time.

**Props**: `bucket` (required), `prefix` (optional; empty lists the whole bucket), `maxKeys` (optional page size; it is not a limit, every object under the prefix is returned).

**Row shape.** One row per object, and the object's contents are not read: `bucket`, `key`, `size` (bytes, an integer) and `last_modified` (UTC, `"2026-01-02T03:04:05Z"`). Only keys that begin with the prefix are listed, so `logs/2026` does not include `logs/2026-archive/`. A bucket that cannot be listed (missing, or no `s3:ListBucket`) ends the run failure, stage source, `EF-E656`.

**Discovery.** List with an empty `prefix` and a small `maxKeys`, then narrow the prefix.

**Errors.** `EF-E656`.

---

## Google BigQuery (21)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `projectID` | yes | Google Cloud project that runs the jobs and is billed for them. |
| `dataset` | yes | Dataset the connector writes to by default. |
| `location` | no | Location of query and load jobs, such as `US` or `asia-south1`. Empty lets BigQuery pick it from the tables a query names. |
| `credentialsJSON`, `useADC` | one auth | The text of a service account key, or Application Default Credentials. |
| `endpoint` | no | Base URL of an alternative endpoint such as an emulator. |

Streaming inserts (the default write) need a project with billing enabled; the BigQuery sandbox rejects them.

**Props**: `query` (required), one standard SQL statement sent as written.

**Row shape.** One key per column. The values reach hooks as Go values: `INT64` as `int64` (the maximum survives intact), `FLOAT64` as `float64`, `NUMERIC` and `BIGNUMERIC` as exact `*big.Rat`, `TIMESTAMP` as `time.Time` with microseconds, `DATE`, `DATETIME` and `TIME` as `civil.Date`, `civil.DateTime` and `civil.Time`, `BYTES` as `[]byte`, `JSON` as a string, a `STRUCT` as a map keyed by field name and an `ARRAY` as a list. NULL is `null`.

**Read modes.** The query read (the default), `"capture": "storage"` and `userDefined`.

**Storage read** (`"capture": "storage"`) reads a table through the BigQuery Storage Read API instead of a query job. No hook is needed. Props:

| Prop | Required | Meaning |
|---|---|---|
| `tableID` | yes | `table` (in the connection's dataset), `dataset.table` or `project.dataset.table`. |
| `selectedFields` | no | Columns to read, a non-empty list. Omit it to read every column. |
| `rowRestriction` | no | A SQL filter on the table's columns, evaluated by BigQuery, such as `id > 100`. Omit it to read every row. |

The rows have the same value types as the query read. One stream reads the table, so the order is the table's storage order and is not guaranteed. The credentials need the `bigquery.readsessions.create` permission on the project (the BigQuery Read Session User role); the query read does not. A table that does not exist, a missing permission or a restriction BigQuery rejects fails the run before any row is read, stage source, `EF-E663`. It never falls back to the query read.

**Errors.** A query that fails (syntax error, missing table, no permission) ends the run failure, stage source, `EF-E662`, and is not treated as a connection error.

**Discovery.** `SELECT table_name FROM `project.dataset.INFORMATION_SCHEMA.TABLES`` and `SELECT column_name, data_type FROM `project.dataset.INFORMATION_SCHEMA.COLUMNS` WHERE table_name = 'orders'`.

---

## Google Cloud Storage (23)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `credentialsJSON`, `useADC` | one auth | The text of a service account key, or Application Default Credentials. |
| `endpoint` | no | Base URL of an alternative endpoint such as fake-gcs-server. |

A connection with neither `credentialsJSON` nor `useADC` is refused at connect time.

**Props**: `bucket` (required), `prefix` (optional; empty lists the whole bucket), `maxResults` (optional; stops the listing after that many objects, 0 lists all).

**Row shape.** One row per object, and the object's contents are not read: `bucket`, `name`, `size` (bytes, an integer) and `updated` (UTC, `"2026-01-02T03:04:05Z"`). A prefix ending in `/` lists only that folder, so `logs/2026/` does not include `logs/2026-archive/`. A bucket that cannot be listed (missing, or no permission) ends the run failure, stage source, `EF-E658`, and is not treated as a connection error.

**Discovery.** List with an empty `prefix` and a small `maxResults`, then narrow the prefix.

**Errors.** `EF-E658`.

---

## Azure Data Lake Storage (29)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `accountName` | yes | Storage account to reach. |
| `accountKey` | one auth | Shared key. |
| `sasToken` | one auth | A SAS token (with or without a leading `?`). |
| `tenantID`, `clientID`, `clientSecret` | one auth (all three) | A service principal. |
| `useManagedIdentity` | one auth | Resolve credentials from the hosting environment's managed identity; `clientID` then optionally selects a user-assigned identity by client ID instead of the system-assigned one. |
| `endpoint` | no | Base URL of an emulator such as Azurite. Setting it switches to path-style addressing (`<endpoint>/<accountName>`). |

A connection with none of `accountKey`, `sasToken`, the service-principal trio or `useManagedIdentity` is refused at connect time. Flat Blob API only: no Gen2/hierarchical-namespace-only operations.

**Props**: `container` (required), `prefix` (optional; empty lists the whole container), `maxResults` (optional; stops the listing after that many blobs, 0 lists all).

**Row shape.** One row per blob, and the blob's contents are not read: `container`, `name`, `size` (bytes, an integer) and `lastModified` (UTC, `"2026-01-02T03:04:05Z"`). A prefix ending in `/` lists only that virtual folder, so `logs/2026/` does not include `logs/2026-archive/`. A container that cannot be listed (missing, or no permission) ends the run failure, stage source, `EF-E677`, and is not treated as a connection error.

**Discovery.** List with an empty `prefix` and a small `maxResults`, then narrow the prefix.

**Errors.** `EF-E676` (dispatch/config), `EF-E677` (list/read).

---

## Azure Synapse Analytics (30)

**Config**

| Field | Required | Meaning |
|---|---|---|
| `host` | yes | Dedicated SQL pool endpoint, for example `myworkspace.sql.azuresynapse.net`. |
| `port` | yes | TCP port, usually 1433. |
| `database` | yes | Database to connect to. |
| `username`, `password` | one auth | SQL authentication. |
| `tenantId`, `clientId`, `clientSecret` | one auth (all three) | A service principal (Azure AD). |
| `useManagedIdentity` | one auth | Resolve credentials from the hosting environment's managed identity; `clientId` then optionally selects a user-assigned identity by client ID instead of the system-assigned one. |
| `trustServerCertificate` | no | Skips TLS certificate-chain validation. Must stay `false` against a real Synapse endpoint (CA-signed); it exists only to reach a self-signed test stand-in. |

Authentication precedence when several are set: `useManagedIdentity`, then the `tenantId`/`clientId`/`clientSecret` trio, then `username`/`password`. A connection with none of them is refused at connect time. Synapse dedicated SQL pools speak the same TDS wire protocol as SQL Server, so the driver and column conversion are shared with the SQL Server (4) connector.

**Props**: `query` (required), exactly one SQL statement.

**Row shape.** One key per column, converted the same way as SQL Server (4): `decimal`/`numeric` as a string with every digit, `datetime2` as a `"...Z"` timestamp, `varbinary` as base64, `bit` as a bool, `uniqueidentifier` reformatted to a canonical lowercase dashed-hex string, NULL as `null` regardless of column type. Verified against the Docker mssql stand-in (Synapse dedicated pools reject the multi-row `VALUES (...),(...)` table constructor that stand-in accepts — one `INSERT` per row when seeding fixtures).

**Discovery.** `SELECT table_name FROM information_schema.tables` and `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'orders'`.

**Errors.** `EF-E723` for a dispatch/config or read/query error.

---

## ActiveMQ (31)

AMQP 1.0 (ActiveMQ Classic's AMQP acceptor, or Artemis). A different wire
protocol from RabbitMQ (7), which speaks AMQP 0-9-1 — the two connectors are
not interchangeable against each other's broker.

**Config**

| Field | Required | Meaning |
|---|---|---|
| `host` | yes | Broker host. |
| `port` | yes | AMQP 1.0 acceptor port, usually `5672` (ActiveMQ Classic 5.16+ ships this acceptor by default; Artemis speaks AMQP 1.0 on its normal acceptor). |
| `username`, `password` | no | Omit both for anonymous login (Artemis's default dev config allows it). |
| `useTLS` | no | Boolean; connects over `amqps` when true. |

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `address` (`Address`) | yes | The AMQP 1.0 address to read from. One address model covers both a queue and a topic — there is no separate exchange/binding layer like RabbitMQ's. |
| `routingType` (`RoutingType`) | no | `models.ActiveMQRoutingTypeQueue` or `Topic`. Only affects auto-create of an address that doesn't exist yet (Artemis infers ANYCAST vs MULTICAST from a `queue://`/`topic://` address prefix); leave empty to use the address as-is. |
| `durableSubscription` (`DurableSubscription`) | no | Names a durable subscription for a topic read; leave empty for a plain queue read or a non-durable topic read. |
| `credit` (`Credit`) | no | AMQP 1.0 link credit, RabbitMQ `PrefetchCount`'s analog. `<= 0` defaults to 50 — a credit of 1 was found to stall after the first message in steady state against Artemis. |
| `drainToEmpty` (`DrainToEmpty`) | no | Ends the read once the messages ready when the consumer started have been delivered, instead of waiting for more. **Not exercised against Artemis**: its AMQP 1.0 acceptor did not respond to a drain request within a reasonable deadline during connector development; spec-correct for a peer that does honor drain. |
| `ack` (`Ack`) | set it | `models.ActiveMQAckAfterCommit`, `None` or `Auto`. **Always set it explicitly: the zero value is `AfterCommit`.** |

**Behaviour.**

- **A plain address with no receiver ever attached has no backing queue and silently drops a published message** (MULTICAST-by-default auto-create). Make sure a consumer (this read, or another one) has attached to the address before anything publishes to it.
- Manual acknowledgement (`ack: after_commit` or `none`) is spec-correct but **has no observable settlement effect against Artemis's AMQP 1.0 acceptor**: it only offers `ReceiverSettleModeFirst` (auto-settle on delivery) and rejects an explicit "second" (manual) mode at link-attach time. The connector does not force the mode — `AcceptMessage`/`RejectMessage` calls are harmless no-ops here and take effect automatically against a broker/acceptor that does support mode "second".
- `auto` is the only mode with an observable effect against this broker: messages are settled by the broker itself on delivery.

**Row shape** (`ActiveMQRawMessage`): `{"body":..., "applicationProperties":..., "contentType":..., "address":...}`. `body` is the raw bytes; `applicationProperties` is an object (AMQP 1.0's application-properties section, the analog of RabbitMQ's `headers`).

**Errors.** `EF-E678` (dispatch/config), `EF-E679` (consume/receive), `EF-E680` (ack/disposition), `EF-E681` (parse, warn).

### Writing

`ActiveMQDestQueryPayload`: `Address` (per-record target — one connector instance can fan out across many queues/topics in the same batch), `RoutingType`, `Body`, `ApplicationProperties`, `ContentType`, `Durable`. As with reading, attach a consumer to an address before writing to it, or the first message is silently dropped.

---

## Iceberg (32)

A table format with a REST catalog server, over data/metadata files in S3. Unlike Delta Lake (33), a table is resolved by name through the catalog, not by a direct storage path — the connection carries the catalog endpoint, its auth, and one coarse namespace; the table name itself is per pipeline.

**Config**

| Field | Required | Meaning |
|---|---|---|
| `catalogURI` | yes | REST catalog endpoint. |
| `namespace` | yes | Must already exist on the catalog — resolves/lists tables within it. |
| `authToken` | one auth (or none) | Bearer token. |
| `clientID`, `clientSecret` | one auth (or none) | OAuth2 client-credentials, exchanged at `authURI` if set, else the catalog's own default token endpoint. |
| `authURI` | no | Only meaningful with `clientID`/`clientSecret`. |
| `region` | yes | AWS region, for the S3 `FileIO` the catalog's `FileIO` resolves to. |
| `accessKeyID`, `secretAccessKey` | one auth | Static S3 credentials. |
| `useInstanceRole` | one auth | Use the EC2/ECS instance role instead. |
| `roleARN` | no | Assumed on top of either S3 credential above. |
| `endpoint` | no | S3-compatible storage (MinIO, etc.); switches to path-style addressing. |

Leaving `authToken`/`clientID`/`clientSecret` all empty is valid for an anonymous/no-auth catalog. Catalog auth precedence: `authToken`, then the client-credentials pair. S3 credential precedence: static keys, else the instance role; `roleARN` is then assumed on top of whichever was used.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `table` (`IcebergSourceScanOptions.Table` / `IcebergSourceCDCOptions.Table`) | yes | The table name, resolved within the connection's `namespace`. |
| `snapshotID` (full scan) | no | Reads that historical snapshot (Iceberg's time-travel read) instead of the table's current one. |
| `fromSnapshotID`/`toSnapshotID` (CDC) | `fromSnapshotID` yes | Replays snapshots after `fromSnapshotID` up to `toSnapshotID` (or the table's current snapshot if nil). Append-only in v1. |

**Row shape.** One key per column, taken from the table's Parquet data files — whatever schema the table was created with (see [Iceberg destination options](#iceberg-destination-options)); nothing is inferred from row content on read.

**Resuming CDC.** Every record read via CDC carries the snapshot ID it came from on `Record.Meta["_iceberg_snapshot_id"]`. A checkpoint hook persists the highest value seen and feeds it back as the next run's `fromSnapshotID` — the same externalized-checkpoint contract Delta Lake's `_delta_version` uses.

**Discovery.** The catalog itself: list tables in the connection's `namespace` through the catalog's own REST API, or via the connector's own library (`apache/iceberg-go`) to inspect a table's current schema.

**Errors.** `EF-E682` (catalog/dispatch), `EF-E683` (scan/read).

---

## Delta Lake (33)

A table format over plain object storage — no catalog server, no metastore. The connection is physical S3 access only; which table to read or write is named per pipeline (`tablePath`, an S3 URI), the same split as Amazon S3 (22).

**Config**

| Field | Required | Meaning |
|---|---|---|
| `region` | yes | AWS region. |
| `accessKeyID`, `secretAccessKey` | one auth | Static credentials. |
| `useInstanceRole` | one auth | Use the EC2/ECS instance role instead. |
| `roleARN` | no | Assumed on top of either credential above. |
| `endpoint` | no | S3-compatible storage (MinIO, etc.); switches to path-style addressing. |

Credential precedence: static keys, else the instance role; `roleARN` is then assumed on top of whichever was used.

**Props**

| Prop | Required | Meaning |
|---|---|---|
| `tablePath` (`DeltaSourceScanOptions.TablePath` / `DeltaSourceCDCOptions.TablePath`) | yes | An `s3://bucket/key/prefix` URI naming the Delta table's root. |
| `version` (full scan) | no | Reads that historical version (Delta's time-travel read) instead of the table's latest. |
| `fromVersion`/`toVersion` (CDC) | `fromVersion` yes | Replays Delta log versions `fromVersion+1 .. toVersion` (or the table's latest if `toVersion` is nil). Append-only in v1: a `Remove` action in that range is logged and skipped, not surfaced as a delete. |

**Row shape.** One key per column, taken from the table's Parquet data files — whatever schema the table was created with (see [Delta Lake destination options](#delta-lake-destination-options)); nothing is inferred from row content on read.

**Resuming CDC.** Every record read via CDC carries the Delta log version it came from on `Record.Meta["_delta_version"]`. A checkpoint hook persists the highest value seen and feeds it back as the next run's `fromVersion` — the same externalized-checkpoint contract used elsewhere (compare Postgres WAL's `_pg_wal_lsn`).

**Discovery.** There is no catalog to query; list `s3://bucket/prefix/_delta_log/` objects directly, or `tbl.Load(nil)` via the connector's own library (`rivian/delta-go`, forked as `github.com/etlfunnel/delta-go`) to inspect `State.CurrentMetadata.Schema`.

**Errors.** `EF-E684` (read error, source).

Verified against live MinIO on 2026-12-09: full scan, CDC with a `fromVersion` resume, and table creation via `destinationOptions` all passed.

---

## InfluxDB (34)

InfluxDB 1.x only, over InfluxQL (not 2.x/3.x Flux). The connection is physical addressing only (host, port, database, TLS); which measurement to read or write is named in the query text (source) or per record (destination), the same split every other connector follows.

**Config**

| Field | Required | Meaning |
|---|---|---|
| `host`, `port` | yes | InfluxDB server address. |
| `database` | yes | The database to query or write into. |
| `username`, `password` | no | Basic auth, if the server requires it. |
| `useTLS` | no | Connect over HTTPS instead of HTTP. |

**Capture methods.** `1` By Query (`hooks.sourceQuery`, `GenerateQuery(p *models.InfluxSourceQuery) (*models.InfluxSourceQueryOptions, error)` returning `{Query string}` — raw InfluxQL text, not parsed or validated by the engine) and `2` By Custom Function (`FetchRecords`).

**Parallel range reads.** There are no split/range fields on `InfluxSourceQueryOptions` — a client that wants parallel reads runs multiple pipeline replicas (the engine's replica orchestrator), each replica's `GenerateQuery` building its own bounded InfluxQL text from that replica's own state, the same way a client-authored orchestrator would do for any other query-text source (Redshift, Synapse).

**Row shape.** One key per InfluxQL result column — `SELECT *` returns `time` plus every tag and field column of the measurement (tags included, not just fields). Every numeric cell is normalized to a plain `int64` or `float64` before the record is emitted (the client library decodes numbers as `json.Number` internally; the connector converts them so hook code never has to special-case that type).

**Errors.** `EF-E685` (read error, source).

**Destination.** `destinationQuery` returns `{Measurement, Tags, Fields, Timestamp}` payloads (see the [destination table](#writing-destinations)); `destinationOptions` returns `{RetentionPolicy, Precision}` — both flat, applied once per `client.Write` call for the whole flush (same role as Elasticsearch's flat `RefreshPolicy`), not per measurement. All points in a flush are written in a single `client.Write` call: on success every payload in that flush gets `Success`, on failure every payload gets `Failed` with the same underlying error — InfluxDB 1.x's write API has no per-point response, the same situation the transactional SQL destinations are already in.

**Errors.** `EF-E731` (write error, destination).

Verified against a live InfluxDB 1.8 container on 2026-12-10: seeded reads (including the `json.Number` conversion), an empty-measurement read, an invalid-query failure, and destination writes (single-flush, batch-flush, remaining-items flush) all passed.

---

## DuckDB (35)

An in-process embedded engine, not a client-server database — "physical addressing" here means picking where the database file/catalog lives, not a host/port pair. Added 2026-12 (confirmed merged to `main` in `etlfunnel-execution`); **not yet live-verified against a running build** — the fields and signatures below come from `models/connection_model.go` and `models/datawarehouse_model.go` directly, and the per-connector behavioral notes the rest of this page gives (bounded reads, row-shape quirks, error codes) have not been written up yet for this one.

**Config**

| Field | Required | Meaning |
|---|---|---|
| `mode` | yes | `memory`, `file`, or `motherduck`. |
| `filePath` | when `mode: file` | Path to the database file. |
| `motherDuckDatabase`, `motherDuckToken` | when `mode: motherduck` | MotherDuck cloud database name and auth token. |
| `s3Region`, `s3AccessKeyID`, `s3SecretAccessKey`, `s3RoleARN`, `s3Endpoint`, `s3UseInstanceRole` | no | Configures DuckDB's bundled `httpfs` extension so SQL text can reference `s3://` Parquet/CSV URLs directly — storage auth for a second physical service DuckDB reads over the network, not the database connection itself. |

**Capture methods.** `1` By Query (`hooks.sourceQuery`, `GenerateQuery(p *models.DuckDBSourceQuery) (*models.DuckDBSourceQueryOptions, error)` returning `{Query string}` — a plain SQL string) and a user-defined `FetchRecords(p *models.DuckDBSourceFetch) <-chan *models.Record`.

**Destination.** `destinationQuery` returns `[]*models.DuckDBDestQueryPayload{Query, Value}` (parameterized SQL, the same shape as the other SQL destinations); `destinationOptions` returns `models.DuckDBDestOptions{}` (empty — no destination-level tuning).

No DuckDB-specific error code found in `EF_CODES.md`; a read or write failure likely surfaces as the generic source/destination error code every connector can raise.

---

## InfluxDB 2.x (36)

A different connector from InfluxDB 1.x (34), not a mode on it — 2.x changed auth (API token instead of username/password), addressing (organization + bucket instead of database + retention policy) and query language (Flux, not InfluxQL) enough that the official client libraries don't overlap. Added 2026-12 (confirmed merged to `main`); **not yet live-verified** — see the DuckDB note above, which applies here too.

**Config**

| Field | Required | Meaning |
|---|---|---|
| `host`, `port` | yes | InfluxDB 2.x server address. |
| `token` | yes | API token (no username/password auth in 2.x). |
| `org` | yes | The organization — the coarse namespace needed to construct any read/write handle. Not the bucket: that's per-record (destination) or per-query (source). |
| `useTLS` | no | Connect over HTTPS instead of HTTP. |

**Capture methods.** `1` By Query (`GenerateQuery(p *models.InfluxDB2SourceQuery) (*models.InfluxDB2SourceQueryOptions, error)` returning `{Query string}` — Flux text, the 2.x client's native query interface, not InfluxQL) and a user-defined `FetchRecords(p *models.InfluxDB2SourceFetch) <-chan *models.Record`.

**Destination.** `destinationQuery` returns `[]*models.InfluxDB2DestQueryPayload{Bucket, Measurement, Tags, Fields, Timestamp}` — `Bucket` is the per-record logical target, since a 2.x write handle is scoped to one bucket (the same shape MongoDB's per-record `Collection` already has). `destinationOptions` returns `models.InfluxDB2DestOptions{Precision time.Duration}` — fixed once for the whole flush, since the 2.x client sets write precision at client construction, not per point.

No InfluxDB-2.x-specific error code found in `EF_CODES.md`.

---

## InfluxDB 3.x (37)

A full engine rewrite from both 1.x and 2.x — IOx, Arrow/Parquet-backed, queried over Arrow Flight RPC rather than plain HTTP. Auth is token-based like 2.x, but addressing goes back to **database + table** (closer to 1.x's naming than 2.x's org/bucket). Query language is SQL (or InfluxQL again) over Arrow Flight; Flux is not supported. Added 2026-12 (confirmed merged to `main`); **not yet live-verified** — see the DuckDB note above.

**Config**

| Field | Required | Meaning |
|---|---|---|
| `host`, `port` | yes | InfluxDB 3.x server address. |
| `token` | yes | API token. |
| `database` | yes | The coarse namespace needed to construct a handle at all (3.x's rename of 1.x's `database`). The per-record logical target is `Table` (destination) or named in the query text (source). |
| `useTLS` | no | Connect over HTTPS instead of HTTP. |

**Capture methods.** `1` By Query (`GenerateQuery(p *models.InfluxDB3SourceQuery) (*models.InfluxDB3SourceQueryOptions, error)` returning `{Query string, Language InfluxDB3QueryLanguage}` — `Language` is `"sql"` (the default if empty) or `"influxql"`, a call parameter the v3 client's query method takes, not row data) and a user-defined `FetchRecords(p *models.InfluxDB3SourceFetch) <-chan *models.Record`.

**Destination.** `destinationQuery` returns `[]*models.InfluxDB3DestQueryPayload{Table, Tags, Fields, Timestamp}`. `destinationOptions` returns `models.InfluxDB3DestOptions{NoSync bool}` — trades persistence confirmation for write speed (self-managed Core/Enterprise only), one flat run-fixed knob.

No InfluxDB-3.x-specific error code found in `EF_CODES.md`.

---

## Writing: destinations

A flow writes into a registered connection instead of streaming rows when it sets `destination` (see [concepts.md](concepts.md#destination-optional)). **Every one of the 36 connector types can be a destination** (type IDs 1–23 and 25–37; 24 is an unused gap in the enum — confirmed against `luenum/db_enum.go` in the studio repo, December 2026). A destination is registered exactly like a source: same `register` request, same config fields. The connection names the server (or the folder, for file types); what to write and where is yours to say in the hook.

**Hooks.** Go methods on the destination connector entity's `IUseConnector` (standard library plus the engine's `models` package; `time` and `fmt` are the usual imports), compiled normally — see the note above [Reading: the source hook](#reading-the-source-hook). Each destination has the same two methods, with `<Name>` taken from the table below:

| Prop | Required | Entry function |
|---|---|---|
| `hooks.destinationQuery` | yes, on every pipeline of a flow with a `destination` | `func GenerateQuery(p *models.<Name>DestQuery) ([]*models.<Name>DestQueryPayload, error)` |
| `hooks.destinationOptions` | no (needed by fixed-width); see [Destination options](#destination-options-hooksdestinationoptions) | `func GenerateOptions(p *models.<Name>DestQuery) (*models.<Name>DestOptions, error)` |

For the file types the payload type is `models.<Name>DestWritePayload` instead of `...DestQueryPayload`. `p.Records` is the batch of records to write, each with `Data` (the same object a `row` event would carry). Return one payload per statement, message, object or document, or for a file type one payload holding all the rows. A panic in a hook becomes an error.

**A hook runs once per batch, not once per run.** The engine calls `destinationQuery` each time it flushes a batch of records, so it can run many times in one pipeline, and a hook with side effects must be safe to repeat. A hook that consumes something on each call (for example a RabbitMQ `Get` with auto-ack) will find it gone on the second batch.

| Type | Name | `<Name>` | A payload is | Notes |
|---|---|---|---|---|
| 1 | MySQL | `MySQL` | `{Query, Value []any}` | placeholders `?` |
| 2 | MariaDB | `Maria` | `{Query, Value []any}` | placeholders `?` |
| 3 | PostgreSQL | `Postgres` | `{Query, Value []any}` | placeholders `$1`, `$2` |
| 4 | SQL Server | `MicrosoftServer` | `{Query, Value []any}` | placeholders `@p1`, `@p2` |
| 5 | Oracle | `Oracle` | `{Query, Value []any}` | placeholders `:1`, `:2`; no trailing `;` |
| 6 | Redis | `Redis` | `{Operation, Key, Value, Expiration, MaxLen, Approx}` | `Operation` is `models.RedisDestOpSet`, `HSet`, `SAdd`, `LPush`, `RPush`, `ZAdd`, `Incr`, `Decr`, `Expire` or `XAdd` |
| 7 | RabbitMQ | `RabbitMQ` | `{QueueName or ExchangeName+RoutingKey, Body []byte, ContentType, Headers, ...}` | the queue must already exist |
| 8 | Kafka | `Kafka` | `{Topic, Key []byte, Value []byte, Headers}` | the topic is created by the broker if it allows auto-creation |
| 9 | Elasticsearch | `Elastic` | `{Index, DocID, Operation, Document, Upsert, ScriptParams}` | `Operation` is `models.ElasticWriteIndex`, `Create`, `Update` or `Delete`; documents are searchable after the index refreshes |
| 10 | MongoDB | `Mongo` | `{Collection, Operation, Payload, Query, Upsert, ...}` | `Operation` is `models.MongoWriteInsertOne`, `InsertMany`, `UpdateOne`, `UpdateMany`, `ReplaceOne`, `DeleteOne`, `DeleteMany` or `BulkWrite`; `Collection` is required |
| 11 | REST API | `RESTAPI` | `{Method, Path, Headers, Body map[string]any}` | one request per payload; `Path` is appended to `baseURL` and needs its leading `/` |
| 12 | Cassandra | `Cassandra` | `{Operation, CQL, Parameters, PartitionKey, TTL, Timestamp}` | `Operation` is `models.CassandraDestOpInsert`, `Update`, `Delete` or `Batch`; `PartitionKey` is required unless `Batch` |
| 13 to 18 | CSV, JSON, Excel, Parquet, Avro, fixed-width | `CSV`, `JSON`, `Excel`, `Parquet`, `Avro`, `FixedWidth` | `{Rows []map[string]any}` | the file is written into the connection's `directory` as `part-00000.<ext>` (`.csv`, `.json`, `.xlsx`, `.parquet`, `.avro`, `.dat`), a new part when a part fills; fixed-width needs a `destinationOptions` hook returning `Fields` |
| 19 | Redshift | `Redshift` | `{Query, Value []any}` | placeholders `$1`, `$2`, ...; a batch runs in one transaction, DDL and `COPY` included, so a failing payload rolls the whole batch back; `COPY ... FROM 's3://...' IAM_ROLE ...` is just another payload |
| 20 | Snowflake | `Snowflake` | `{Query, Value []any}` | placeholders `?`; each payload is a separate round trip, so 100 single-row inserts took about 90 s in testing; put many rows in one multi-row `INSERT` |
| 21 | BigQuery | `BigQuery` | `{TableID, Row map[string]any, InsertID}` | rows are grouped by `TableID`, one streaming insert per table, into a table that must already exist; one invalid row rejects the whole call (that row fails with its reason, the others with reason `stopped`) unless `destinationOptions` sets `SkipInvalidRows`, which commits the valid rows; a `*big.Rat` in `Row` is written as an exact decimal; `WriteMode: "load-job"` loads Cloud Storage objects with the `destinationLoadOptions` hook instead |
| 22 | S3 | `S3` | `{Bucket, Key, Body []byte}` | one object per payload, uploaded in order and each committed on its own: a failing payload leaves the earlier objects written and the later ones not attempted; an existing key is overwritten |
| 23 | GCS | `GCS` | `{Bucket, Key, Body []byte}` | one object per payload, uploaded in order and each committed on its own: a failing payload leaves the earlier objects written and the later ones not attempted; an existing name is overwritten |
| 25 | Qdrant | `Qdrant` | `{Collection, Operation, PointID, Vector, Vectors, SparseVectors, Payload, PayloadKeys}` | `Operation` is `models.QdrantWriteUpsert`, `Delete`, `SetPayload`, `OverwritePayload` or `DeletePayload`; `Collection` and `PointID` are required on every payload and the collection must already exist; vectors are written as given, nothing is embedded; an upsert replaces a point with the same id; see [Qdrant destination](#qdrant-destination) |
| 26 | GraphQL | `GraphQL` | `{Mutation, OperationName, Variables, Headers}` | `Mutation` is required on every payload and can differ record to record; one request per payload, in payload order; a response with a non-empty `errors` array fails that record even on HTTP 200 and the records after it in the batch are not attempted; see [GraphQL destination](#graphql-destination) |
| 27 | SOAP | `SOAP` | `{Action, Body, HeaderXML, Headers}` | `Body` is required on every payload and can differ record to record; one request per payload, in payload order; a SOAP Fault fails that record even on HTTP 200 and the records after it in the batch are not attempted; see [SOAP destination](#soap-destination) |
| 28 | Raw File | `RawFile` | `{Body []byte}` | nothing is parsed; one payload is one record's raw bytes, verbatim. No `Name` field in either shape: `ArchiveFormat` "" (default) writes one file per payload, named `part-00000.<Extension>` same as the other file types; `"zip"` batches payloads as entries inside one `part-00000.zip`, rolling over once `MaxRecordsPerPart` or `MaxBytesPerPart` is reached — see [Raw File destination](#raw-file-destination-options) |
| 29 | ADLS | `ADLS` | `{Container, Key, Body []byte}` | one blob per payload, uploaded in order and each committed on its own: a failing payload leaves the earlier blobs written and the later ones not attempted; an existing name is overwritten |
| 30 | Synapse | `Synapse` | `{Query, Value []any}` | placeholders `@p1`, `@p2`, ...; a batch runs in one transaction, so a failing payload rolls the whole batch back |
| 32 | Iceberg | `Iceberg` | `{Table, Row map[string]any}` | rows are grouped by `Table`, one Parquet data file plus one catalog commit per table per flush; append-only, no update/delete/upsert in v1; `destinationOptions` sets whether to create the table and its schema — see [Iceberg destination options](#iceberg-destination-options) |
| 33 | Delta Lake | `Delta` | `{TablePath, Row map[string]any}` | `TablePath` is an S3 URI (`s3://bucket/key/prefix`); rows are grouped by `TablePath`, one Parquet data file plus one Delta log commit per table per flush; append-only, no update/delete/upsert in v1; `destinationOptions` sets whether to create the table and its schema — see [Delta Lake destination options](#delta-lake-destination-options) |
| 34 | InfluxDB | `Influx` | `{Measurement, Tags map[string]string, Fields map[string]any, Timestamp}` | `Measurement` is the per-record logical target (one connector instance can fan out across many measurements in the same flush); all payloads in a flush are written in one `client.Write` call — the client has no per-point response, so every payload in that flush shares the one outcome (all `Success` or all `Failed`); see [InfluxDB](#influxdb-34) |

**Example** (PostgreSQL; the other SQL types differ only in the placeholders and the type names):

```go
package hook

import "etlfunnel/execution/models"

func GenerateQuery(p *models.PostgresDestQuery) ([]*models.PostgresDestQueryPayload, error) {
	var out []*models.PostgresDestQueryPayload
	for _, r := range p.Records {
		out = append(out, &models.PostgresDestQueryPayload{
			Query: "INSERT INTO sales_copy(id, name) VALUES ($1, $2)",
			Value: []any{r.Data["id"], r.Data["name"]},
		})
	}
	return out, nil
}
```

**What a run returns.** No `row` events. `error` events for failures, then `flow_done` per pipeline and `done`. `rows` counts committed records and `rowsRejected` counts records the destination refused (a failed statement rejects the whole batch it was in). Check [output-and-timing.md](output-and-timing.md#flow_done).

**Behaviour to know.**

- Records are written in batches. A failed batch is rejected as a whole and counted in `rowsRejected`; the engine does not retry it and does not undo batches that were committed before it, so a run that fails partway leaves those earlier batches in the destination.
- The hook receives each record's `Data` as the read produced it, so the value types follow the cheat sheet above. [examples.md](examples.md#16-writing-into-a-destination) inserts a `bigint` and a `numeric` straight from `r.Data`. When a destination column needs a specific type, cast in the source query or in the statement.
- The destination connection is opened for every pipeline, like the source one.
- Every connector was checked end to end as both a source and a destination.

### Destination options (`hooks.destinationOptions`)

`GenerateOptions` returns settings that apply to the whole write, not to one batch; it is called once per pipeline, before the first write. Its input is `*models.<Name>DestQuery` (with `State` only) and its result is `*models.<Name>DestOptions`. Returning `nil, nil` or leaving the hook out keeps every default. The destinations with no settings today have an empty options struct and need no hook: **MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, Redis, RabbitMQ, Kafka, REST API and Snowflake**. Every field below is also in [models.md](models.md).

**File destinations** (types 13 to 18) write numbered part files into the connection's `directory`. The name is `<prefix>-<5 digits>.<ext>`, with the default prefix `part`: `part-00000.csv`. The extensions are `.csv`, `.json` (one JSON object per line, always), `.xlsx`, `.parquet`, `.avro` and `.dat` (fixed-width). These fields exist on all six:

| Field | Default | Meaning |
|---|---|---|
| `MaxRecordsPerPart` | `0`: one part per run | A positive number starts the next part file after that many records. |
| `WriteMode` | `""` (`models.WriteModeAppend`) | `""` keeps the files already there and numbers the new parts after the highest existing one; `models.WriteModeOverwrite` (`"overwrite"`) first deletes the existing parts that have **the same prefix and extension**, then starts again at `00000`. Files with another prefix are left alone. |
| `FilePrefix` | `""`, which means `part` | The file name prefix. |

Verified with a CSV run: two runs with defaults gave `part-00000.csv` then `part-00001.csv`; a third with `WriteMode: overwrite`, `FilePrefix: "out"`, `MaxRecordsPerPart: 2` over 5 records gave `out-00000.csv`, `out-00001.csv` (2 rows each) and `out-00002.csv` (1 row), and left both `part-*` files in place.

Per type:

| Type | Further fields |
|---|---|
| CSV | `Delimiter` (a string; its first character is used; default `,`), `HasHeader` (`*bool`; `nil` means a header row is written; the header lists the keys of the first row, in alphabetical order) |
| JSON | none |
| Excel | `SheetName`, `SheetIndex` (0-based, used when `SheetName` is empty; `0` means unset), `HasHeader` (`*bool`, default true) |
| Parquet | `CompressionCodec`: `""` or `"none"` (default), `snappy`, `gzip`, `zstd`, `lz4` or `brotli`, case-insensitive; any other value fails the pipeline at start. The schema is inferred from the first row: integers become int64, floats double, bools boolean, anything else string, and every column is nullable |
| Avro | `SchemaPath` (path to an `.avsc` file, read once and used verbatim; absent: the schema is inferred from the first row: integers become `long`, floats `double`, bools `boolean`, anything else `string`, and every field is a nullable union), `CompressionCodec`: `""` or `"null"` (default), `deflate`, `snappy` or `zstandard`; any other value fails the pipeline at start |
| Fixed-width | `Fields []models.FixedWidthField{Name, Start, Length}` (required), `PadChar` (a string; default a space) |

**Elasticsearch**: `RefreshPolicy` is passed as the bulk request's `refresh` parameter (`"true"`, `"wait_for"` or `"false"`; the empty default adds none, so the documents become searchable after the index's own refresh).

**MongoDB**: `Default` and `PerCollection` (a map from collection name to settings) hold `models.MongoBulkCallSettings`. A write to a collection uses its `PerCollection` entry if there is one, otherwise `Default`; the two are **not merged**. The fields are `Ordered` (the zero value `false` is applied literally, unlike the driver's own default of `true`), `BypassValidation` (zero value `false`), `WriteConcern` (`*writeconcern.WriteConcern`; a hook cannot import the `writeconcern` package, so it can only leave it `nil`, which keeps the collection's own write concern), and `Comment` and `Let` (`any`, set on the call only when non-nil).

**Qdrant**: `Async` (`false` by default: each write waits until Qdrant has applied it, so a committed record is already readable; `true` returns as soon as Qdrant accepts it) and `Ordering` (`models.QdrantOrderingWeak`, `Medium` or `Strong`; empty keeps Qdrant's default, weak). Qdrant takes both once per write call, so they are not per-payload.

**Cassandra**: `MaxBatchStatements` (the most payloads that share a `PartitionKey` folded into one CQL `BATCH`; default 32 when 0 or less) and `Concurrency` (how many `PartitionKey` groups are written in parallel within one flush; default 1, sequential).

### Iceberg destination options

`Default` and `PerTable` (a map from table name to settings) hold `models.IcebergTableSettings`, the same target-keyed shape as MongoDB's and Delta Lake's below. Fields: `FileFormat`/`CompressionCodec` (`"parquet"`/`""` only in v1 — the fields exist for forward compatibility, not because anything else is supported), `TargetDataFileSizeBytes` (unused in v1), `CreateTableIfNotExists` (`bool`), `Schema` (`*iceberg.Schema` from `github.com/apache/iceberg-go`, required whenever `CreateTableIfNotExists` is true) and `PartitionSpec` (`*iceberg.PartitionSpec`; `nil` creates an unpartitioned table). Returning `nil, nil` or leaving the hook out fails any write to a table that doesn't already exist.

```go
package hook

import (
	iceberg "github.com/apache/iceberg-go"
	"etlfunnel/execution/models"
)

func GenerateOptions(p *models.IcebergDestQuery) (*models.IcebergDestOptions, error) {
	return &models.IcebergDestOptions{
		Default: models.IcebergTableSettings{
			CreateTableIfNotExists: true,
			Schema: iceberg.NewSchema(0,
				iceberg.NestedField{ID: 1, Name: "id", Type: iceberg.PrimitiveTypes.Int32, Required: true},
				iceberg.NestedField{ID: 2, Name: "name", Type: iceberg.PrimitiveTypes.String, Required: false},
			),
		},
	}, nil
}
```

### Delta Lake destination options

`Default` and `PerTable` (a map from `TablePath` to settings) hold `models.DeltaTableSettings`, the same target-keyed shape as MongoDB's above — a write to a table uses its `PerTable` entry if there is one, otherwise `Default`, and the two are not merged. Fields: `CreateTableIfNotExists` (`bool`; the table is created, unpartitioned, on the first write when true and it doesn't yet exist) and `Schema` (`delta.SchemaTypeStruct` from `github.com/rivian/delta-go`, required whenever `CreateTableIfNotExists` is true — the connector never infers a schema from a record's untyped row data). Returning `nil, nil` or leaving the hook out fails any write to a table that doesn't already exist.

```go
package hook

import (
	delta "github.com/rivian/delta-go"
	"etlfunnel/execution/models"
)

func GenerateOptions(p *models.DeltaDestQuery) (*models.DeltaDestOptions, error) {
	return &models.DeltaDestOptions{
		Default: models.DeltaTableSettings{
			CreateTableIfNotExists: true,
			Schema: delta.SchemaTypeStruct{
				Type: "struct",
				Fields: []delta.SchemaField{
					{Name: "id", Type: delta.Integer, Nullable: false, Metadata: map[string]any{}},
					{Name: "name", Type: delta.String, Nullable: true, Metadata: map[string]any{}},
				},
			},
		},
	}, nil
}
```

**`Metadata` must be a non-nil, even if empty, map on every `SchemaField`.** `rivian/delta-go`'s `SchemaField.UnmarshalJSON` treats a JSON `null` metadata value — which is exactly what `json.Marshal` produces for a nil Go map — as a parse error ("missing metadata"), not as "no metadata". Always set `Metadata: map[string]any{}` explicitly.

### Raw File destination options

Unlike every other file destination, Raw File (28) never parses a row, so it has no `Delimiter`/`HasHeader`/etc. — and it has no extension of its own to default to, unlike `.csv`/`.json`/`.xlsx`/`.parquet`/`.avro`/`.dat`, which are hardcoded per type.

| Field | Default | Meaning |
|---|---|---|
| `Extension` | `""` (extensionless output names) | Applied to every output file or zip entry name. A value missing its leading dot (`"bin"`) is normalized to `.bin`. |
| `ArchiveFormat` | `""` (one record, one file) | `"zip"` batches records as entries inside one zip part instead. |
| `MaxRecordsPerPart` | `0`: unlimited | `ArchiveFormat: "zip"` only: rolls over to a new zip part after this many entries. |
| `MaxBytesPerPart` | `0`: unlimited | `ArchiveFormat: "zip"` only: rolls over to a new zip part once the accumulated entry bytes would exceed this, checked alongside `MaxRecordsPerPart` — whichever is reached first rolls over. |

`WriteMode` and `FilePrefix` behave exactly as they do for the other six file types (see the table above) in both modes — `"overwrite"` clears existing files/zip parts with the same prefix and extension before the run starts.

Naming is never caller-supplied in either mode: the output file (Mode A), the zip container (Mode B), and each entry inside it (Mode B) are all named by the same `<prefix>-00000<ext>` sequence. An original filename (an API artifact, an offloaded log) does not survive as the output name; if it must, it has to travel inside `Body` itself or alongside it.

```go
package hook

import "etlfunnel/execution/models"

func GenerateOptions(p *models.CSVDestQuery) (*models.CSVDestOptions, error) {
	header := false
	return &models.CSVDestOptions{Delimiter: ";", HasHeader: &header, MaxRecordsPerPart: 100000, FilePrefix: "orders"}, nil
}
```

### Qdrant destination

A payload is one change to one point. Payloads are applied in the order they arrive, per collection: one `UpdateBatch` call carries a collection's whole flush, so an upsert, a delete and a second upsert of the same id leave the second upsert's data (verified). Adjacent upserts, and adjacent deletes, share one operation inside that call.

| `Operation` | Fields it uses | Does |
|---|---|---|
| `UPSERT` | `PointID`, one of `Vector` or `Vectors`/`SparseVectors`, optional `Payload` | Writes the point, replacing a point with the same id. |
| `DELETE` | `PointID` | Removes the point. |
| `SET_PAYLOAD` | `PointID`, `Payload` | Merges `Payload` into the point's payload. |
| `OVERWRITE_PAYLOAD` | `PointID`, `Payload` | Replaces the point's whole payload. |
| `DELETE_PAYLOAD` | `PointID`, `PayloadKeys` | Removes those payload fields. |

- `PointID` is an unsigned integer or a UUID string. A negative or fractional number, an empty string or any other type is refused.
- `Vector` is the collection's unnamed dense vector; `Vectors` holds named dense vectors and `SparseVectors` named sparse ones (`{Indices, Values}`). Setting `Vector` together with `Vectors`/`SparseVectors`, or the same name in both maps, is refused.
- **A payload the engine can see is wrong is refused before anything is written.** The whole batch is then rejected with the reason (for example `QdrantDestQueryPayload[3].Collection must not be empty`), and no point is written (verified for each of: no collection, no id, negative id, no vector, both vector kinds, unknown operation).
- **A collection that does not exist fails that collection's payloads.** If it is the first collection in the batch, the batch is rejected. If an earlier collection already succeeded, those payloads stay committed, the failing ones are marked failed and the rest not attempted (verified). An upsert or delete repeated on retry is safe.

### GraphQL destination

A payload is one request: `Mutation` (required, the mutation document), `OperationName`, `Variables` and `Headers`. Payloads are sent one request each, in the order they arrive, and the batch stops at the first failure.

- **A response with a non-empty `errors` array fails that record**, even on HTTP 200 and even when it also carries `data`. An HTTP error status with no GraphQL `errors` body fails it too. The earlier records of the batch stay committed, the failing one is marked failed with the server's message, and the rest are not attempted. The failure is logged with `EF-E720`.
- **An empty `Mutation` fails the record** before anything is sent.
- **`Variables` and `Headers` are per record**, so one pipeline can send different mutations and different variables record to record. The destination has no write-wide settings; `GenerateOptions` is not needed.
- **Nothing is retried or batched into one request.**

### SOAP destination

A payload is one request: `Body` (required, the operation element's XML), `Action`, `HeaderXML` and `Headers`. Payloads are sent one request each, in the order they arrive, and the batch stops at the first failure.

- **A SOAP Fault fails that record**, on HTTP 200 and on HTTP 500. An HTTP error status without a Fault fails it too. The earlier records stay committed, the failing one is marked failed with the fault code and reason, and the rest are not attempted. The failure is logged with `EF-E721`.
- **An empty `Body` fails the record** before anything is sent.
- **Every field is per record**, so one pipeline can call different operations record to record. The destination has no write-wide settings; `GenerateOptions` is not needed.
- **The response is not read** beyond the Fault check; nothing is retried or batched into one request.

## Using an auxiliary connection in a hook

A flow's `auxiliary` connection reaches a hook as `p.AuxiliaryDBConnMap["<name>"]` (the props of every hook whose `models` type has that field, for example the destination query `p`). Turn it into the connector's client with the `cast` helper for its type, imported from `etlfunnel/execution/cast/<package>`:

| Type | Package | Function | Gives (`conn.Client` unless noted) |
|---|---|---|---|
| 1 MySQL | `mysql` | `CastAsMySQLConnection` | `*client.Conn` (go-mysql) |
| 2 MariaDB | `maria` | `CastAsMariaConnection` | `*client.Conn` (go-mysql) |
| 3 PostgreSQL | `postgres` | `CastAsPostgresConnection` | `*pgx.Conn` |
| 4 SQL Server | `mssql` | `CastAsMicrosoftServerConnection` | `*sql.DB` |
| 5 Oracle | `oracle` | `CastAsOracleConnection` | `*sql.DB` |
| 6 Redis | `redis` | `CastAsRedisConnection` | `*redis.Client` (go-redis v9) |
| 7 RabbitMQ | `rabbitmq` | `CastAsRabbitMQConnection` | `*amqp.Connection` |
| 8 Kafka | `kafka` | `CastAsKafkaConnection` | `sarama.Client` |
| 9 Elasticsearch | `elastic` | `CastAsElasticsearchConnection` | `*elasticsearch.Client` |
| 10 MongoDB | `mongodb` | `CastAsMongoConnection` | `*mongo.Client` |
| 11 REST API | `restapi` | `CastAsRESTAPIConnection` | `models.APIConnector`: `Client *http.Client` (auth already applied) and `BaseURL` |
| 12 Cassandra | `cassandra` | `CastAsCassandraConnection` | `*gocql.Session` |
| 13 to 18 files | `csv`, `json`, `excel`, `parquet`, `avro`, `fixedwidth` | `CastAsCSVConnection` and so on | `models.FileConnector`: `Directory` |
| 19 Redshift | `redshift` | `CastAsRedshiftConnection` | `*sql.DB` |
| 20 Snowflake | `snowflake` | `CastAsSnowflakeConnection` | `*sql.DB` |
| 21 BigQuery | `bigquery` | `CastAsBigQueryConnection` | `*bigquery.Client` |
| 22 S3 | `s3` | `CastAsS3Connection` | `*s3.Client` |
| 23 GCS | `gcs` | `CastAsGCSConnection` | `*storage.Client` |
| 25 Qdrant | `qdrant` | `CastAsQdrantConnection` | `*qdrant.Client` |
| 26 GraphQL | `graphql` | `CastAsGraphQLConnection` | `models.APIConnector` (`Client` is an `*http.Client` that adds the connection's auth to every request, `BaseURL` is the endpoint) |
| 27 SOAP | `soap` | `CastAsSOAPConnection` | `models.APIConnector` (`Client` is an `*http.Client` that adds the connection's auth to every request, `BaseURL` is the endpoint) |
| 30 Synapse | `synapse` | `CastAsSynapseConnection` | `*sql.DB` |
| 32 Iceberg | `iceberg` | `CastAsIcebergConnection` | `*rest.Catalog` (`github.com/apache/iceberg-go/catalog/rest`) |
| 33 Delta Lake | `delta` | `CastAsDeltaConnection` | `*s3.Client` |

The driver packages a hook needs (`pgx`, go-mysql `client` and `mysql`, `mongo`, `bson` and `mongo/options`, `gocql`, go-redis, `sarama`, `amqp091-go`, `go-elasticsearch` and `esapi`, `github.com/qdrant/go-client/qdrant`, `cloud.google.com/go/bigquery` and `cloud.google.com/go/storage` with `google.golang.org/api/iterator` for their `iterator.Done`) and the standard library are available to hooks. The file connectors give only the directory; reading a Parquet, Avro or Excel file from a hook needs those formats' libraries, which are not provided. Do not close the client: the engine owns it. A destination hook runs once per batch (see above), so a lookup through the client should be safe to repeat.

Every connector was checked with a hook that reads three seeded values through its auxiliary client and writes them to PostgreSQL, except Iceberg and Delta Lake: `CastAsIcebergConnection`/`CastAsDeltaConnection` were added alongside the connectors themselves but not yet exercised through an auxiliary-connection hook.

## User-defined capture (every connector)

Set `"capture": "userDefined"` on the flow. Every pipeline then takes `hooks.fetch`: Go source with `FetchRecords`, which receives the connector's own fetch parameter, holding the **live client connection**, and returns a channel of records that it closes when it has no more.

```go
package hook

import (
	"context"
	"etlfunnel/execution/models"
)

func FetchRecords(p *models.PostgresSourceFetch) <-chan *models.Record {
	out := make(chan *models.Record)
	go func() {
		defer close(out)
		rows, err := p.SourceDBConn.Query(context.Background(), "SELECT id FROM orders")
		if err != nil {
			return
		}
		defer rows.Close()
		for rows.Next() {
			var id int64
			if rows.Scan(&id) != nil {
				return
			}
			out <- &models.Record{Data: map[string]any{"id": id}}
		}
	}()
	return out
}
```

| Connector | Parameter type | `SourceDBConn` |
|---|---|---|
| MySQL, MariaDB | `*models.MySQLSourceFetch`, `*models.MariaSourceFetch` | `*client.Conn` |
| PostgreSQL | `*models.PostgresSourceFetch` | `*pgx.Conn` |
| SQL Server, Oracle, Redshift, Snowflake, Synapse | `*models.MicrosoftServerSourceFetch`, `OracleSourceFetch`, `RedshiftSourceFetch`, `SnowflakeSourceFetch`, `SynapseSourceFetch` | `*sql.DB` |
| S3 | `*models.S3SourceFetch` | `*s3.Client` |
| BigQuery | `*models.BigQuerySourceFetch` | `*bigquery.Client` |
| GCS | `*models.GCSSourceFetch` | `*storage.Client` |
| Redis, RabbitMQ, MongoDB | `RedisSourceFetch`, `RabbitMQSourceFetch`, `MongoSourceFetch` | `*redis.Client`, `*amqp.Connection`, `*mongo.Client` |
| Elasticsearch, Kafka, Cassandra, REST API | `ElasticSourceFetch`, `KafkaSourceFetch`, `CassandraSourceFetch`, `RESTAPISourceFetch` | `*elasticsearch.Client`, `sarama.Client`, `*gocql.Session`, `*http.Client` |
| Qdrant | `QdrantSourceFetch` | `*qdrant.Client` |
| GraphQL, SOAP | `GraphQLSourceFetch`, `SOAPSourceFetch` | `*http.Client` |
| CSV, JSON | `CSVSourceFetch`, `JSONSourceFetch` | `*os.File` |
| Excel, Parquet, Avro | `ExcelSourceFetch`, `ParquetSourceFetch`, `AvroSourceFetch` | `*excelize.File`, `*parquet.File`, `*ocf.Decoder` |
| Fixed-width | `FixedWidthSourceFetch` | see the type in `models/bridge_model.go` |

The file connectors still call their scan hook before `FetchRecords`, so for those you send `hooks.sourceQuery` as well, with the usual `GenerateScan`. Every other connector needs only `hooks.fetch`.

A panic in `FetchRecords` ends the read with no records and no error event. Handle errors inside the hook.
