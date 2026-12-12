# Models and helpers reference

Generated from the source of the `models` package and the `cast` packages by `go run ./scripts/gen-models-doc`; do not edit by hand.

Hook code imports `etlfunnel/execution/models` and, to turn a connection into a driver client, a `cast` package. Every declaration below is available to a hook under those import paths. Comments are the source's own. Prose about how the engine uses these types is in [hooks.md](hooks.md) and [connectors.md](connectors.md).

## Contents

- [Package models](#package-models)
  - Pipeline state and connections (`pipeline_model.go`)
  - Records and shared types (`common_model.go`)
  - Transform hook (`transformer_model.go`)
  - Destination write rule hook (`dest_write_model.go`)
  - Checkpoint hook (`checkpoint_model.go`)
  - Backlog hook (`backlog_model.go`)
  - Terminate hook (`terminate_model.go`)
  - Fixture hooks (`fixture_model.go`)
  - Orchestrator hooks (`orchestrator_model.go`)
  - Source bridge inputs and options (read hooks and capture modes) (`bridge_model.go`)
  - SQL connectors: change events, source and destination options (`sql_model.go`)
  - NoSQL and messaging connectors: source and destination options (`nosql_model.go`)
  - Warehouse connectors: source and destination options (`datawarehouse_model.go`)
  - REST API connector: options and payloads (`restapi_model.go`)
  - File connectors (`file_model.go`)
  - Directories (`directory_model.go`)
  - Record.Meta keys (`meta_keys.go`)
  - Per-record write results (`record_result_model.go`)
  - Record push statuses (`record_status_model.go`)
  - Source read results (`source_read_model.go`)
  - Connection configs (the config object of register) (`connection_model.go`)
  - API connector (`api_connector_model.go`)
  - Capture methods (`capture_model.go`)
  - Collection definitions (`collection_model.go`)
  - Connector interfaces (`connector_model.go`)
  - Contracts (`contract_model.go`)
  - data_keys (`data_keys.go`)
  - Connector capabilities (`db_connector_capability_model.go`)
  - Destination write handles (`dest_write_handle_model.go`)
  - Engine (`engine_model.go`)
  - Flow definitions (`flow_model.go`)
  - graphql_model (`graphql_model.go`)
  - Job definitions (`job_model.go`)
  - machine_model (`machine_model.go`)
  - Optional time (`optional_time_model.go`)
  - rawfile_model (`rawfile_model.go`)
  - soap_model (`soap_model.go`)
  - Version (`version.go`)
- [Package cast](#package-cast)

## Package models

### Pipeline state and connections

Source: `models/pipeline_model.go`

```go
type PipelineDBConnectors struct {
	Source       IDatabaseEngine
	Destination  IDatabaseEngine
	AuxiliaryHub map[string]IDatabaseEngine
	// AuxiliaryHubInfo is the read-only view of AuxiliaryHub, computed once in
	// InitConnection. Client-facing code should read this instead of calling
	// NarrowAuxMap(AuxiliaryHub) itself — AuxiliaryHub never changes after
	// InitConnection, so re-narrowing on every query/flush call is wasted
	// work.
	AuxiliaryHubInfo map[string]IDatabaseConnInfo
	CaptureMethod    int
}
```

### Records and shared types

Source: `models/common_model.go`

```go
type IConnectionConfig any
```

```go
type Record struct {
	Data          map[string]any     // User-facing data that goes through transformations
	Meta          map[string]any     // Internal metadata preserved throughout pipeline
	OutcomeError  error              // Set only by the framework, after this record has exited the transform or destination stage — nil until then; never meaningful to read or write from a transformer or GenerateQuery function
	OutcomeStatus RecordResultStatus // Set only by the framework alongside OutcomeError — RecordResultUnset (the zero value) until then, so an untouched record never misreads as Committed
}
```

```go
type IDatabaseConnInfo interface {
	GetName() string
	IsConnectionError(err error) bool
}
```

```go
type PipelineAction int
```

```go
const (
	ActionContinue PipelineAction = iota
	ActionStop
)
```

```go
type FailureStage int
```

```go
const (
	FailureStageNone FailureStage = iota
	FailureStageTransform
	FailureStageDestination
)
```

```go
func (fs FailureStage) String() string
```

### Transform hook

Source: `models/transformer_model.go`

```go
type TransformerProps struct {
	State              IPipelineRuntimeState
	Record             *Record
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

### Destination write rule hook

Source: `models/dest_write_model.go`

```go
type DestinationWriteProps struct {
	State              IPipelineRuntimeState
	Logger             ILoggerContract
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type DestinationWriteTune struct {
	UserDefinedCheckFunc func(*CustomDestinationWriteCheckProps) (*DestinationWriteActionTune, error)
	RecordsPerBatch      int
	CheckInterval        time.Duration
}
```

```go
type DestinationWriteActionTune struct {
	NewBatchSize *int // nil = no change
}
```

```go
type CustomDestinationWriteCheckProps struct {
	State              IPipelineRuntimeState
	Logger             ILoggerContract
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	TotalMessages      uint64
	SinceLastMessage   time.Duration
}
```

### Checkpoint hook

Source: `models/checkpoint_model.go`

```go
type CheckpointProps struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type CheckpointTune struct {
	Action PipelineAction
}
```

```go
const CheckpointMetricInterval = 60 * time.Second
```

### Backlog hook

Source: `models/backlog_model.go`

```go
type BacklogProps struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
	FailureStage       FailureStage
}
```

```go
type BacklogTune struct {
	Action PipelineAction
}
```

### Terminate hook

Source: `models/terminate_model.go`

```go
// Built-in termination rule name constants — emitted by the platform's
// built-in checks (MaxRecords, IdleTimeout, MaxPipelineTime) and available
// for user terminate implementations to reference or compose with.
const (
	TerminateRuleMaxRecords      = "MAX_RECORDS"
	TerminateRuleIdleTimeout     = "IDLE_TIMEOUT"
	TerminateRuleMaxPipelineTime = "MAX_PIPELINE_TIME"
)
```

```go
type TerminateRuleProps struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type CustomTerminateRuleCheckProps struct {
	LastMessageAt      time.Time
	StartTime          time.Time
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	TotalMessages      uint64
}
```

```go
type TerminateRuleActionTune struct {
	RuleName string
	Reason   string
	Action   PipelineAction
}
```

```go
type TerminateRuleTune struct {
	MaxRecords           *uint64
	IdleTimeout          *time.Duration
	MaxPipelineTime      *time.Duration
	UserDefinedCheckFunc func(*CustomTerminateRuleCheckProps) (*TerminateRuleActionTune, error)
	CheckInterval        time.Duration
}
```

### Fixture hooks

Source: `models/fixture_model.go`

```go
type FixtureProps struct {
	SourceDBConn       IDatabaseConnInfo
	DestDBConn         IDatabaseConnInfo
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	FlowReplicaProps   map[string]any
	FlowName           string
	// Machine is this machine's portion of a distributed run; nil for a normal run.
	Machine *MachinePartition
}
```

### Orchestrator hooks

Source: `models/orchestrator_model.go`

```go
type FlowOrchestratorItemProps struct {
	SourceDBConn       IDatabaseConnInfo
	DestDBConn         IDatabaseConnInfo
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Name               string
}
```

```go
type PipelineOrchestratorItemProps struct {
	SourceDBConn       IDatabaseConnInfo
	DestDBConn         IDatabaseConnInfo
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Name               string
	EntityBaseName     string
}
```

```go
type PipelineOrchestratorProps struct {
	// Machine is this machine's portion of a distributed run; nil for a normal run.
	Machine          *MachinePartition
	FlowReplicaProps map[string]any
	FlowName         string
	Pipelines        []PipelineOrchestratorItemProps
}
```

```go
type FlowOrchestratorProps struct {
	// Machine is this machine's portion of a distributed run; nil for a normal run.
	Machine *MachinePartition
	Flows   []FlowOrchestratorItemProps
}
```

```go
type FlowOrchestratorTune struct {
	ReplicaProps map[string]any
	ParentName   string
	ReplicaName  string
}
```

```go
type PipelineOrchestratorTune struct {
	ReplicaProps map[string]any
	ParentName   string
	ReplicaName  string
}
```

### Source bridge inputs and options (read hooks and capture modes)

Source: `models/bridge_model.go`

```go
// Models related to parameter to be passed to each core connector type for client connector
// Destination
type PostgresDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type MySQLDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type MariaDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type MicrosoftServerDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type OracleDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type RedisDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type RabbitMQDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type ElasticDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type QdrantDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type MongoDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type SnowflakeDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
// Source
type MySQLSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *client.Conn
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MySQLSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MySQLSourceBinlog struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MariaSourceBinlog struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MariaSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *client.Conn
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MariaSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type PostgresSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *pgx.Conn
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type PostgresSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type PostgresSourceNotification struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type PostgresSourceWAL struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type SnowflakeSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *sql.DB
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type SnowflakeSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type SnowflakeSourceStream struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MicrosoftServerSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *sql.DB
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MicrosoftServerSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MicrosoftServerSourceCDC struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MicrosoftServerSourceServiceBroker struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type OracleSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *sql.DB
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type OracleSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type OracleSourceCDC struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RedisSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *redis.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RabbitMQSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *amqp.Connection
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MongoSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *mongo.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MongoSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MongoSourceStreams struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type MongoSourceOplog struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
// MongoSourceQueryOptions.CommandDoc has no default — required, run as-is via
// RunCommand.
type MongoSourceQueryOptions struct {
	CommandDoc bson.D
}
```

```go
// MongoStreamsOptions fields have no default logic — Collection,
// ChangeStreamOptions and Pipeline are passed directly to Watch.
type MongoStreamsOptions struct {
	Collection          string
	ChangeStreamOptions options.ChangeStreamOptionsBuilder
	Pipeline            []bson.M
}
```

```go
type MongoWriteOperationType string
```

```go
const (
	MongoWriteInsertOne  MongoWriteOperationType = "INSERT_ONE"
	MongoWriteInsertMany MongoWriteOperationType = "INSERT_MANY"
	MongoWriteUpdateOne  MongoWriteOperationType = "UPDATE_ONE"
	MongoWriteUpdateMany MongoWriteOperationType = "UPDATE_MANY"
	MongoWriteReplaceOne MongoWriteOperationType = "REPLACE_ONE"
	MongoWriteDeleteOne  MongoWriteOperationType = "DELETE_ONE"
	MongoWriteDeleteMany MongoWriteOperationType = "DELETE_MANY"
	MongoWriteBulkWrite  MongoWriteOperationType = "BULK_WRITE"
)
```

```go
// MongoSourceOplogOptions fields have no default logic — Collection, Filter
// and Options are passed directly to Find.
type MongoSourceOplogOptions struct {
	Collection string
	Filter     bson.M
	Options    options.FindOptionsBuilder
}
```

```go
type RedisSourceKeys struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RedisSourceKeyspace struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RedisSourceStreams struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type ElasticSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type ElasticSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *elasticsearch.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type QdrantSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type QdrantSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *qdrant.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type QdrantQueryType string
```

```go
const (
	QdrantQueryTypeScroll QdrantQueryType = "SCROLL"
	QdrantQueryTypeGet    QdrantQueryType = "GET"
	QdrantQueryTypeSearch QdrantQueryType = "SEARCH"
)
```

```go
type QdrantWriteOrdering string
```

```go
const (
	QdrantOrderingDefault QdrantWriteOrdering = ""
	QdrantOrderingWeak    QdrantWriteOrdering = "WEAK"
	QdrantOrderingMedium  QdrantWriteOrdering = "MEDIUM"
	QdrantOrderingStrong  QdrantWriteOrdering = "STRONG"
)
```

```go
type QdrantWriteOperationType string
```

```go
const (
	QdrantWriteUpsert           QdrantWriteOperationType = "UPSERT"
	QdrantWriteDelete           QdrantWriteOperationType = "DELETE"
	QdrantWriteSetPayload       QdrantWriteOperationType = "SET_PAYLOAD"
	QdrantWriteOverwritePayload QdrantWriteOperationType = "OVERWRITE_PAYLOAD"
	QdrantWriteDeletePayload    QdrantWriteOperationType = "DELETE_PAYLOAD"
)
```

```go
type ElasticQueryType string
```

```go
const (
	ElasticQueryTypeSearch   ElasticQueryType = "SEARCH"
	ElasticQueryTypeScroll   ElasticQueryType = "SCROLL"
	ElasticQueryTypeGet      ElasticQueryType = "GET"
	ElasticQueryTypeMultiGet ElasticQueryType = "MGET"
	ElasticQueryTypeSQL      ElasticQueryType = "SQL"
)
```

```go
type ElasticResponseType string
```

```go
const (
	ElasticResponseTypeHits         ElasticResponseType = "hits"
	ElasticResponseTypeAggregations ElasticResponseType = "aggregations"
)
```

```go
type ElasticWriteOperationType string
```

```go
const (
	ElasticWriteIndex  ElasticWriteOperationType = "INDEX"
	ElasticWriteCreate ElasticWriteOperationType = "CREATE"
	ElasticWriteUpdate ElasticWriteOperationType = "UPDATE"
	ElasticWriteDelete ElasticWriteOperationType = "DELETE"
)
```

```go
type PostgresCDCOutputPluginType string
```

```go
const (
	PostgresCDCTypePGOutput PostgresCDCOutputPluginType = "PG_OUTPUT"
	PostgresCDCTypeWAL2JSON PostgresCDCOutputPluginType = "WAL2JSON"
)
```

```go
type MicrosoftServerCDCQueryType string
```

```go
const (
	MicrosoftServerCDCTypeAllChanges MicrosoftServerCDCQueryType = "ALL_CHANGES"
	MicrosoftServerCDCTypeNetChanges MicrosoftServerCDCQueryType = "NET_CHANGES"
)
```

```go
type RabbitMQSourceQueue struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RabbitMQSourceExchange struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type KafkaSourceSubscribe struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type KafkaSourceAssign struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type KafkaSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       sarama.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type KafkaDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type RESTAPISourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *http.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RESTAPIDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type CassandraSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type CassandraSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *gocql.Session
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type CassandraDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type CSVSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type CSVSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *os.File
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type CSVDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type RawFileSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RawFileSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *os.File
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type RawFileDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type JSONSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type JSONSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *os.File
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type JSONDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type ExcelSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type ExcelSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *excelize.File
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type ExcelDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type ParquetSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type ParquetSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *parquet.File
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type ParquetDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type AvroSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type AvroSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *ocf.Decoder
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type AvroDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type FixedWidthSourceScan struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type FixedWidthSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *os.File
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type FixedWidthDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

### SQL connectors: change events, source and destination options

Source: `models/sql_model.go`

```go
type ChangeEventOperation string
```

```go
const (
	ChangeEventOpInsert ChangeEventOperation = "INSERT"
	ChangeEventOpUpdate ChangeEventOperation = "UPDATE"
	ChangeEventOpDelete ChangeEventOperation = "DELETE"
	ChangeEventOpDDL    ChangeEventOperation = "DDL"
)
```

```go
type MySQLChangeEvent struct {
	Before    map[string]any
	After     map[string]any
	Operation ChangeEventOperation
	Database  string
	Table     string
	Position  string // LSN / GTID / SCN represented as string
	Query     string // DDL/QueryEvent text
	XID       string // transaction id (XIDEvent)
}
```

```go
type MariaChangeEvent struct {
	Before    map[string]any
	After     map[string]any
	Operation ChangeEventOperation
	Database  string
	Table     string
	Position  string // LSN / GTID / SCN represented as string
	Query     string // DDL/QueryEvent text
	XID       string // transaction id (XIDEvent)
	GTID      string // global transaction id (MariadbGTIDEvent)
	Timestamp uint32 // binlog event header timestamp (row events)
}
```

```go
type OracleChangeEvent struct {
	Timestamp time.Time
	Before    map[string]any
	After     map[string]any
	Operation ChangeEventOperation
	Database  string
	Table     string
	Position  string // SCN represented as string
	RedoSQL   string
	UndoSQL   string
	SCN       uint64
}
```

```go
type PostgresChangeEvent struct {
	Before      map[string]any
	After       map[string]any
	Operation   ChangeEventOperation
	Database    string
	Table       string
	Position    string // LSN represented as string
	RelationOID uint32 // relation OID from the replication protocol
}
```

```go
type MicrosoftServerChangeEvent struct {
	Before    map[string]any
	After     map[string]any
	Meta      map[string]any
	Operation ChangeEventOperation
	Database  string
	Table     string
	Position  string // LSN represented as string
}
```

```go
type PostgresRawNotification struct {
	Channel string
	Payload string
	PID     int // backend PID that sent the notification
}
```

```go
type MicrosoftServerServiceBrokerRawMessage struct {
	MessageTypeName    string
	ConversationHandle string
	ServiceName        string
	Body               []byte
}
```

```go
type MySQLDestOptions struct{}
```

```go
type MariaDestOptions struct{}
```

```go
type PostgresDestOptions struct{}
```

```go
type OracleDestOptions struct{}
```

```go
type MicrosoftServerDestOptions struct{}
```

```go
type PostgresSourceWALOptions struct {
	ParseFn         func(PostgresChangeEvent) (map[string]any, error)
	SlotName        string
	OutputPlugin    PostgresCDCOutputPluginType
	PublicationName string
	StartLSN        string
	Streaming       bool
}
```

```go
type MySQLDestQueryPayload struct {
	Query string
	Value []any
}
```

```go
type MariaDestQueryPayload struct {
	Query string
	Value []any
}
```

```go
type PostgresDestQueryPayload struct {
	Query string
	Value []any
}
```

```go
type OracleDestQueryPayload struct {
	Query string
	Value []any
}
```

```go
type MicrosoftServerDestQueryPayload struct {
	Query string
	Value []any
}
```

```go
type MySQLSourceQueryOptions struct {
	Query string
}
```

```go
type MicrosoftServerSourceQueryOptions struct {
	Query string
}
```

```go
type OracleSourceQueryOptions struct {
	Query           string
	RecordsPerBatch int
	PrefetchSize    int
}
```

```go
type MariaSourceQueryOptions struct {
	Query string
}
```

```go
type PostgresSourceQueryOptions struct {
	Query string
}
```

```go
type PostgresSourceNotificationOptions struct {
	ParseFn     func(PostgresRawNotification) (map[string]any, error)
	ChannelName string
}
```

```go
type MySQLSourceBinlogOptions struct {
	ParseFn       func(MySQLChangeEvent) (map[string]any, error)
	StartFile     string
	StartPosition uint32
}
```

```go
type MariaSourceBinlogOptions struct {
	ParseFn       func(MariaChangeEvent) (map[string]any, error)
	StartFile     string
	StartPosition uint32
}
```

```go
type MySQLConnImpl struct {
	Conn     *client.Conn
	Syncer   *replication.BinlogSyncer
	Streamer *replication.BinlogStreamer
}
```

```go
type MariaConnImpl struct {
	Conn     *client.Conn
	Syncer   *replication.BinlogSyncer
	Streamer *replication.BinlogStreamer
}
```

```go
// OracleSCNType selects how OracleSourceCDCOptions.StartSCN is resolved.
type OracleSCNType string
```

```go
const (
	OracleSCNTypeNumber    OracleSCNType = "number"
	OracleSCNTypeTimestamp OracleSCNType = "timestamp"
)
```

```go
type OracleExtractionMode string
```

```go
const (
	OracleExtractionModeHotlog  OracleExtractionMode = "HOTLOG"
	OracleExtractionModeArchive OracleExtractionMode = "ARCHIVE"
)
```

```go
type OracleOperation string
```

```go
const (
	OracleOperationInsert OracleOperation = "INSERT"
	OracleOperationUpdate OracleOperation = "UPDATE"
	OracleOperationDelete OracleOperation = "DELETE"
	OracleOperationDDL    OracleOperation = "DDL"
)
```

```go
type OracleSourceCDCOptions struct {
	StartTime         time.Time
	ParseFn           func(OracleChangeEvent) (map[string]any, error)
	SCNType           OracleSCNType
	ExtractionMode    OracleExtractionMode
	SourceTables      []string
	IncludeOperations []OracleOperation
	PollingInterval   time.Duration
	StartSCN          uint64
	BatchSize         int
}
```

```go
type MicrosoftServerServiceBrokerOptions struct {
	ParseFn    func(MicrosoftServerServiceBrokerRawMessage) (map[string]any, error)
	QueueName  string
	SchemaName string
	Timeout    int
}
```

```go
type MicrosoftServerSourceCDCOptions struct {
	ParseFn      func(MicrosoftServerChangeEvent) (map[string]any, error)
	StartTime    time.Time
	EndTime      time.Time
	FromLSN      string
	ToLSN        string
	QueryType    MicrosoftServerCDCQueryType
	InstanceName string
	RowFilter    string
	UseMinMaxLSN bool
}
```

### NoSQL and messaging connectors: source and destination options

Source: `models/nosql_model.go`

```go
type CassandraDestOperation string
```

```go
const (
	CassandraDestOpInsert CassandraDestOperation = "INSERT"
	CassandraDestOpUpdate CassandraDestOperation = "UPDATE"
	CassandraDestOpDelete CassandraDestOperation = "DELETE"
	CassandraDestOpBatch  CassandraDestOperation = "BATCH"
)
```

```go
type CassandraDestOptions struct {
	// MaxBatchStatements caps how many payloads sharing a PartitionKey are
	// folded into one physical CQL BATCH. Defaults to 32 (DSBulk's default)
	// when <= 0.
	MaxBatchStatements int
	// Concurrency caps how many distinct PartitionKey groups ExecuteQuery
	// dispatches in parallel within one flush. Defaults to 1 (sequential)
	// when <= 0.
	Concurrency int
}
```

```go
type CassandraSourceQueryOptions struct {
	CQL string
	// Parameters and CQL have no default — required, used directly in Query(...).
	Parameters []any
	// PageState is only applied when non-empty; empty starts from the first page.
	PageState []byte
	// PageSize is only applied when > 0 (query.PageSize(PageSize)); <= 0 falls
	// through to gocql's own internal default page size.
	PageSize int
}
```

```go
type CassandraDestQueryPayload struct {
	// PartitionKey is required when Operation != BATCH. Payloads sharing the
	// same PartitionKey value are safe to fold into one physical CQL BATCH
	// (same partition key => same replica set, regardless of table), which is
	// what ExecuteQuery groups by. Payloads with Operation == BATCH are
	// already a fully-formed atomic unit via BatchStatements and don't need it.
	PartitionKey    any
	CQL             string
	Operation       CassandraDestOperation
	Parameters      []any
	BatchStatements []*CassandraDestQueryPayload // populated when Operation == BATCH
	TTL             int                          // USING TTL <seconds>; 0 means no TTL
	Timestamp       int64                        // USING TIMESTAMP <microseconds>; 0 means wall clock
	// Logged: false (the zero value) maps to gocql.UnloggedBatch, true to
	// gocql.LoggedBatch — despite the "default" wording below, the Go zero
	// value here actually selects UNLOGGED, not LOGGED.
	Logged bool
}
```

```go
type RedisDataType string
```

```go
const (
	RedisDataTypeString RedisDataType = "string"
	RedisDataTypeHash   RedisDataType = "hash"
	RedisDataTypeList   RedisDataType = "list"
	RedisDataTypeSet    RedisDataType = "set"
	RedisDataTypeZSet   RedisDataType = "zset"
)
```

```go
type RedisSubscriptionMode string
```

```go
const (
	RedisSubscriptionModeKeyspace RedisSubscriptionMode = "keyspace"
	RedisSubscriptionModeKeyevent RedisSubscriptionMode = "keyevent"
	RedisSubscriptionModeBoth     RedisSubscriptionMode = "both"
)
```

```go
type RedisRawValue struct {
	Value    any
	Key      string
	DataType RedisDataType
	TTL      time.Duration
}
```

```go
type RedisZSetEntry struct {
	Member string
	Score  float64
}
```

```go
type RedisRawKeySpaceEvent struct {
	Pattern string
	Channel string
	Event   string
	Key     string
}
```

```go
type RedisDestOptions struct{}
```

```go
type RedisSourceKeysOptions struct {
	ParseFn         func(RedisRawValue) (map[string]any, error)
	SpecificKeyList []string
	KeyPatterns     []string
	// ScanCount has no app-level default; passed straight through as the SCAN
	// COUNT hint. 0 lets the Redis server apply its own default COUNT.
	ScanCount int
}
```

```go
// RedisSourceStreamsOptions: when ConsumerGroup is set, messages are only
// XAck'd via ReadByImpl.CommitHook, once the destination has confirmed a
// batch durably written — never inline at delivery — Without a consumer group there is
// no PEL and nothing to ack.
type RedisSourceStreamsOptions struct {
	ConsumerGroup string
	ConsumerName  string
	// StartFrom: "$" means "only new entries" (isHistoricalRead == false); any
	// other value, including "" (the zero value), is treated as a historical
	// read start ID.
	StartFrom   string
	StreamNames []string
	// BatchSize has no default; used as-is for XREAD COUNT.
	BatchSize int
	// BlockTime has no default; used as-is (milliseconds) for XREAD BLOCK. 0
	// means non-blocking (no BLOCK option sent).
	BlockTime int
	// ClaimMinIdle <= 0 skips the pending-message-claim step entirely; > 0
	// enables claiming messages idle for at least this many milliseconds.
	ClaimMinIdle int
}
```

```go
// RedisSourceKeySpacesOptions fields have no default logic — Database,
// KeyPatterns, NotificationTypes and SubscriptionMode are all used verbatim
// when building the keyspace-notification subscription channels.
type RedisSourceKeySpacesOptions struct {
	ParseFn           func(RedisRawKeySpaceEvent) (map[string]any, error)
	SubscriptionMode  RedisSubscriptionMode
	NotificationTypes []string
	KeyPatterns       []string
	Database          int
}
```

```go
type RedisDestOperation string
```

```go
const (
	RedisDestOpSet    RedisDestOperation = "SET"
	RedisDestOpHSet   RedisDestOperation = "HSET"
	RedisDestOpSAdd   RedisDestOperation = "SADD"
	RedisDestOpLPush  RedisDestOperation = "LPUSH"
	RedisDestOpRPush  RedisDestOperation = "RPUSH"
	RedisDestOpZAdd   RedisDestOperation = "ZADD"
	RedisDestOpIncr   RedisDestOperation = "INCR"
	RedisDestOpDecr   RedisDestOperation = "DECR"
	RedisDestOpExpire RedisDestOperation = "EXPIRE"
	RedisDestOpXAdd   RedisDestOperation = "XADD"
)
```

```go
type RedisDestQueryPayload struct {
	Value      any
	Operation  RedisDestOperation
	Key        string
	Expiration time.Duration
	MaxLen     int64
	Approx     bool
}
```

```go
type MongoBulkCallSettings struct {
	// Comment and Let are only set on the call when non-nil.
	Comment any
	Let     any
	// WriteConcern is only applied when non-nil; nil (the zero value) means
	// the collection's inherited write concern is used.
	WriteConcern *writeconcern.WriteConcern
	// Ordered is always applied explicitly via opts.SetOrdered(Ordered), so the
	// Go zero value false is used literally — note this differs from the
	// MongoDB driver's own BulkWrite default of true, since this app always
	// sets it rather than leaving it unset.
	Ordered bool
	// BypassValidation is always applied explicitly via
	// opts.SetBypassDocumentValidation(BypassValidation); zero value false.
	BypassValidation bool
}
```

```go
type MongoDestOptions struct {
	PerCollection map[string]MongoBulkCallSettings
	Default       MongoBulkCallSettings
}
```

```go
func (o *MongoDestOptions) SettingsFor(collection string) MongoBulkCallSettings
```

```go
type MongoDestQueryPayload struct {
	Query   any
	Payload any
	// Hint, Sort, ArrayFilters, Upsert and Collation have no default logic —
	// only applied to the driver call when set/non-nil/non-zero.
	Hint      any
	Sort      any
	Collation *options.Collation
	// Collection has no default — required; ExecuteQuery errors if empty.
	Collection   string
	Operation    MongoWriteOperationType
	ArrayFilters []any
	Upsert       bool
}
```

```go
type ElasticQueryOptions struct {
	Body       any
	QueryType  ElasticQueryType
	Index      string
	DocumentID string
	// ResponseType "aggregations" emits the response's aggregations object as
	// one record instead of one record per hit. Empty means hits.
	ResponseType ElasticResponseType
	// ScrollTimeout has no default; passed directly as Scroll: ScrollTimeout.
	// Zero value sends no scroll duration to the ES client.
	ScrollTimeout time.Duration
}
```

```go
type ElasticDestOptions struct {
	// RefreshPolicy is only overwritten when non-empty; "" (the zero value) is
	// passed to Bulk.WithRefresh(""), which Elasticsearch treats as no-refresh
	// — not an app-set default.
	RefreshPolicy string
}
```

```go
type ElasticDestQueryPayload struct {
	Document     map[string]any
	Upsert       map[string]any
	ScriptParams map[string]any
	Index        string
	DocID        string
	Operation    ElasticWriteOperationType
	Script       string
}
```

```go
type KafkaTopicPartition struct {
	Topic     string
	Partition int32
	Offset    int64 // sarama.OffsetNewest (-1), sarama.OffsetOldest (-2), or a specific offset
}
```

```go
type KafkaHeader struct {
	Key   string
	Value []byte
}
```

```go
type KafkaRawMessage struct {
	Headers   map[string][]byte
	Topic     string
	Value     []byte
	Key       []byte
	Offset    int64
	Partition int32
}
```

```go
type KafkaDestOptions struct{}
```

```go
type KafkaSourceSubscriptionOptions struct {
	ParseFn func(KafkaRawMessage) (map[string]any, error)
	GroupID string
	Topics  []string
	// InitialOffset has no default — set unconditionally regardless of value
	// (cfg.Consumer.Offsets.Initial = InitialOffset), so the zero value 0 is
	// used as a literal offset, NOT sarama's own default of OffsetNewest.
	InitialOffset int64
	// MaxWaitTime <= 0 leaves sarama's built-in default (250ms); only
	// overridden when > 0.
	MaxWaitTime time.Duration
	// SessionTimeout <= 0 leaves sarama's built-in default (10s); only
	// overridden when > 0.
	SessionTimeout time.Duration
	// HeartbeatInterval <= 0 leaves sarama's built-in default (3s); only
	// overridden when > 0.
	HeartbeatInterval time.Duration
	// RebalanceTimeout <= 0 leaves sarama's built-in default (60s); only
	// overridden when > 0. Also bounds (at 80%) how long Cleanup will wait
	// for a forced destination flush before a partition revocation — see
	// core/source/kafka's kafkaGroupHandler.Cleanup.
	RebalanceTimeout time.Duration
	// FetchMaxBytes <= 0 leaves sarama's built-in default (unlimited, 0); only
	// overridden when > 0.
	FetchMaxBytes int32
	// DrainToEnd ends the read once every assigned partition has delivered
	// up to the end offset it had when the subscription started, instead of
	// waiting for more.
	DrainToEnd bool
}
```

```go
type KafkaSourceAssignmentOptions struct {
	ParseFn    func(KafkaRawMessage) (map[string]any, error)
	Partitions []KafkaTopicPartition
}
```

```go
type KafkaDestQueryPayload struct {
	Headers []KafkaHeader
	Topic   string
	Key     []byte
	Value   []byte
}
```

```go
type AMQPRawMessage struct {
	Headers     map[string]any
	Exchange    string
	RoutingKey  string
	ContentType string
	Body        []byte
}
```

```go
type RabbitMQDestOptions struct{}
```

```go
// RabbitMQSourceQueueOptions consumers are always manual-ack: a message is
// only acked once the destination has confirmed it durably written, via
// CommitHook
type RabbitMQSourceQueueOptions struct {
	ParseFn     func(AMQPRawMessage) (map[string]any, error)
	QueueName   string
	ConsumerTag string
	// PrefetchCount: QoS is only set when > 0 (ch.Qos(PrefetchCount, 0, false));
	// <= 0 leaves channel QoS unset (effectively unlimited).
	PrefetchCount int
	// DrainToEmpty ends the read once the messages that were ready when the
	// consumer started have been delivered, instead of waiting for more.
	DrainToEmpty bool
	Ack          RabbitMQAckMode
}
```

```go
type RabbitMQAckMode int
```

```go
const (
	RabbitMQAckAfterCommit RabbitMQAckMode = iota
	RabbitMQAckNone
	RabbitMQAckAuto
)
```

```go
// RabbitMQSourceExchangeOptions: see RabbitMQSourceQueueOptions — always
// manual-ack.
type RabbitMQSourceExchangeOptions struct {
	ParseFn      func(AMQPRawMessage) (map[string]any, error)
	ExchangeName string
	ExchangeType string
	QueueName    string
	RoutingKeys  []string
	// PrefetchCount: see RabbitMQSourceQueueOptions.PrefetchCount.
	PrefetchCount int
}
```

```go
type RabbitMQDestQueryPayload struct {
	Headers      map[string]any
	ExchangeName string
	// RoutingKey/QueueName: if QueueName != "" and ExchangeName == "",
	// QueueName is used as the routing key; otherwise ExchangeName/RoutingKey
	// are used as given.
	RoutingKey  string
	QueueName   string
	ContentType string
	Expiration  string
	Body        []byte
	Mandatory   bool
	Immediate   bool
	// DeliveryMode has no app default; forwarded as-is. 0 is AMQP's own
	// "non-persistent" value per protocol, not an app-set default.
	DeliveryMode uint8
	Priority     uint8
}
```

```go
type QdrantSparseVector struct {
	Indices []uint32
	Values  []float32
}
```

```go
type QdrantDestOptions struct {
	Async    bool
	Ordering QdrantWriteOrdering
}
```

```go
type QdrantDestQueryPayload struct {
	Collection    string
	Operation     QdrantWriteOperationType
	PointID       any
	Vector        []float32
	Vectors       map[string][]float32
	SparseVectors map[string]QdrantSparseVector
	Payload       map[string]any
	PayloadKeys   []string
}
```

```go
type QdrantQueryOptions struct {
	Collection     string
	QueryType      QdrantQueryType
	Match          map[string]any
	Filter         *qdrant.Filter
	OmitPayload    bool
	WithVectors    bool
	PageSize       uint32
	Limit          uint64
	PointIDs       []any
	Vector         []float32
	VectorName     string
	ScoreThreshold *float32
}
```

### Warehouse connectors: source and destination options

Source: `models/datawarehouse_model.go`

```go
type SnowflakeDestOptions struct{}
```

```go
type SnowflakeDestQueryPayload struct {
	Query string
	Value []any
}
```

```go
type SnowflakeSourceQueryOptions struct {
	Query string
}
```

```go
type SnowflakeSourceStreamOptions struct {
	StreamName   string
	ConsumeTable string
}
```

### REST API connector: options and payloads

Source: `models/restapi_model.go`

```go
type RESTAPIRawResponse struct {
	Headers    http.Header
	Body       []byte
	StatusCode int
}
```

```go
type RESTAPISourcePaginateOptions struct {
	// Headers, QueryParams and Body have no default logic — nil/empty means no
	// extra headers/query params/body are added to the request.
	Headers     map[string]string
	QueryParams map[string]string
	Body        map[string]any // for POST-based pagination
	// ParseFn and NextPageToken are both required; the source errors if either is nil.
	ParseFn       func(RESTAPIRawResponse) ([]map[string]any, error)
	NextPageToken func(body []byte, headers http.Header) (string, bool)
	// Method has no app default; "" is passed to http.NewRequestWithContext,
	// which the Go stdlib treats as GET.
	Method string
	// Path has no default — required (empty just appends nothing to BaseURL).
	Path string
	// PageToken has no default — the zero value "" is simply the initial token.
	PageToken string
	// MaxPages: 0 (the zero value) means unlimited pages.
	MaxPages int
}
```

```go
type RESTAPISourceWebhookOptions struct {
	// ParseFn is required; the source errors if nil.
	ParseFn func(RESTAPIRawResponse) ([]map[string]any, error)
	// ListenAddr has no app default; passed straight to http.Server{Addr:
	// ListenAddr}. Go stdlib defaults an empty Addr to ":http" (port 80).
	ListenAddr string
	// Path has no default — required (empty pattern makes mux.HandleFunc panic).
	Path string
	// Secret: "" (the zero value) skips HMAC verification entirely — all
	// requests are accepted.
	Secret string
	// RecordBufferSize: 0 means an unbuffered channel.
	RecordBufferSize int
}
```

```go
type RESTAPISourceCursorOptions struct {
	// ParseFn and NextPageToken are both required; the source errors if either is nil.
	// Requests are always sent as GET (hardcoded), regardless of any Method field.
	ParseFn       func(RESTAPIRawResponse) ([]map[string]any, error)
	NextPageToken func(body []byte, headers http.Header) (string, bool)
	// Path has no default — required (empty produces a request to BaseURL root).
	Path string
	// CursorParam has no default logic — used verbatim as the query-param key;
	// "" becomes a query param literally named "".
	CursorParam string
	// CursorValue has no default logic — the zero value "" is simply the
	// initial cursor sent on the first request.
	CursorValue string
}
```

```go
type RESTAPIDestQueryPayload struct {
	// Headers and Body have no default logic — nil means no headers/body sent.
	Headers map[string]string
	Body    map[string]any
	// Method has no app default; "" is passed to http.NewRequestWithContext,
	// which the Go stdlib treats as GET.
	Method string // POST, PUT, PATCH, DELETE
	// Path has no default — required (empty produces a request to BaseURL root).
	Path string // e.g. "/v1/events"
}
```

```go
// RESTAPIDestOptions has no settings today: ApplyOptions is a no-op regardless
// of content.
type RESTAPIDestOptions struct{}
```

### File connectors

Source: `models/file_model.go`

```go
// WriteMode controls whether a file destination appends to or clears
// existing part files before writing. The zero value (WriteModeAppend)
// preserves existing parts.
type WriteMode string
```

```go
const (
	WriteModeAppend    WriteMode = ""
	WriteModeOverwrite WriteMode = "overwrite"
)
```

```go
// ParquetCompressionCodec selects the page compression codec applied to
// every column of a Parquet destination. The zero value
// (ParquetCompressionCodecNone) and "none" both mean uncompressed;
// matching is case-insensitive, resolved once per run by
// resolveParquetCodec in core/destination/parquet.
type ParquetCompressionCodec string
```

```go
const (
	ParquetCompressionCodecNone   ParquetCompressionCodec = ""
	ParquetCompressionCodecSnappy ParquetCompressionCodec = "snappy"
	ParquetCompressionCodecGzip   ParquetCompressionCodec = "gzip"
	ParquetCompressionCodecZstd   ParquetCompressionCodec = "zstd"
	ParquetCompressionCodecLz4    ParquetCompressionCodec = "lz4"
	ParquetCompressionCodecBrotli ParquetCompressionCodec = "brotli"
)
```

```go
type CSVSourceScanOptions struct {
	// HasHeader defaults to true when nil.
	HasHeader *bool
	// Delimiter defaults to ',' when empty.
	Delimiter      string
	Files          []string
	RowLimit       int
	StartAfterPart int
	StartAfterRow  int
}
```

```go
type CSVDestOptions struct {
	// HasHeader defaults to true when nil.
	HasHeader *bool
	// Delimiter defaults to ',' when empty.
	Delimiter         string
	WriteMode         WriteMode
	FilePrefix        string
	MaxRecordsPerPart int
}
```

```go
type CSVDestWritePayload struct {
	Rows []map[string]any
}
```

```go
type JSONSourceScanOptions struct {
	// Lines defaults to false (nil) — whole-file JSON array mode rather than
	// JSON-Lines mode.
	Lines *bool
	// RootPath selects the row array within a non-array-root document, as a
	// dot-separated key path (e.g. "meta.results" reads the array at
	// doc["meta"]["results"]). "" (default) means the document root itself
	// is the row array — the original behavior. Only meaningful when Lines
	// is false/nil; ignored in JSONL mode, since each line is already one
	// row with no enclosing document to navigate.
	RootPath       string
	Files          []string
	RowLimit       int
	StartAfterPart int
	StartAfterRow  int
}
```

```go
// JSONDestOptions has no Lines/RootPath fields: the destination always
// writes JSONL, one object per line, streamed as records arrive. A bare
// JSON array was considered but rejected — a JSON array is one value, so
// writing it means buffering the entire part in memory until rotation or
// Close, which is unbounded when MaxRecordsPerPart is 0. JSONSourceScanOptions
// keeps Lines/RootPath for reading; this is a destination-only restriction.
type JSONDestOptions struct {
	WriteMode         WriteMode
	FilePrefix        string
	MaxRecordsPerPart int
}
```

```go
type JSONDestWritePayload struct {
	Rows []map[string]any
}
```

```go
type ExcelSourceScanOptions struct {
	// HasHeader defaults to true when nil.
	HasHeader *bool
	// SheetName empty falls through to SheetIndex, then to the first sheet.
	SheetName string
	Files     []string
	// SheetIndex is 0-based, but 0 is treated as "unset" (the check is
	// `SheetIndex > 0`); use SheetName or accept the first-sheet default.
	SheetIndex     int
	RowLimit       int
	StartAfterPart int
	StartAfterRow  int
}
```

```go
type ExcelDestOptions struct {
	// HasHeader defaults to true when nil.
	HasHeader *bool
	// SheetName empty falls through to SheetIndex, then to the first sheet.
	SheetName  string
	WriteMode  WriteMode
	FilePrefix string
	// SheetIndex: same "0 means unset" caveat as ExcelSourceScanOptions.
	SheetIndex        int
	MaxRecordsPerPart int
}
```

```go
type ExcelDestWritePayload struct {
	Rows []map[string]any
}
```

```go
type ParquetSourceScanOptions struct {
	Files          []string
	RowLimit       int
	StartAfterPart int
	StartAfterRow  int
}
```

```go
type ParquetDestOptions struct {
	// CompressionCodec selects the page compression codec applied to every
	// column: ParquetCompressionCodecSnappy/Gzip/Zstd/Lz4/Brotli (case-
	// insensitive); "" (default, ParquetCompressionCodecNone) or "none"
	// means uncompressed. Resolved once for the whole run in
	// ApplyOptions/Setup, like MaxRecordsPerPart/WriteMode/FilePrefix —
	// parquet-go's Writer takes one Compression WriterOption per writer
	// instance, so this can't vary per record.
	CompressionCodec  ParquetCompressionCodec
	WriteMode         WriteMode
	FilePrefix        string
	MaxRecordsPerPart int
}
```

```go
type ParquetDestWritePayload struct {
	Rows []map[string]any
}
```

```go
type AvroSourceScanOptions struct {
	Files          []string
	RowLimit       int
	StartAfterPart int
	StartAfterRow  int
}
```

```go
// AvroCompressionCodec selects the OCF block compression codec applied by an
// Avro destination. The zero value (AvroCompressionCodecNull) and "null"
// both mean uncompressed; matching is case-insensitive, resolved once per
// run by resolveAvroCodec in core/destination/avro.
type AvroCompressionCodec string
```

```go
const (
	AvroCompressionCodecNull      AvroCompressionCodec = ""
	AvroCompressionCodecDeflate   AvroCompressionCodec = "deflate"
	AvroCompressionCodecSnappy    AvroCompressionCodec = "snappy"
	AvroCompressionCodecZStandard AvroCompressionCodec = "zstandard"
)
```

```go
type AvroDestOptions struct {
	// SchemaPath, when set, is the path to a .avsc file read once in
	// ApplyOptions/Setup and used verbatim for the entire run, instead of
	// inferring a schema from the first row (buildAvroSchema). Mutually
	// exclusive with inference, not layered on top of it: when set,
	// inference never runs at all. "" (default) keeps the existing
	// inference behavior.
	SchemaPath string
	// CompressionCodec selects the OCF block compression codec. Resolved
	// once for the whole run — hamba/avro's ocf.Encoder takes one codec per
	// encoder, so this can't vary per record.
	CompressionCodec  AvroCompressionCodec
	WriteMode         WriteMode
	FilePrefix        string
	MaxRecordsPerPart int
}
```

```go
type AvroDestWritePayload struct {
	Rows []map[string]any
}
```

```go
type FixedWidthField struct {
	Name   string `json:"name" binding:"required"`
	Start  int    `json:"start" binding:"min=0"` // 0-based byte offset
	Length int    `json:"length" binding:"required,min=1"`
}
```

```go
type FixedWidthSourceScanOptions struct {
	// TrimOnRead defaults to true when nil.
	TrimOnRead     *bool
	Files          []string
	Fields         []FixedWidthField
	RowLimit       int
	StartAfterPart int
	StartAfterRow  int
}
```

```go
type FixedWidthDestOptions struct {
	// PadChar defaults to ' ' (space) when empty.
	PadChar           string
	WriteMode         WriteMode
	FilePrefix        string
	Fields            []FixedWidthField
	MaxRecordsPerPart int
}
```

```go
type FixedWidthDestWritePayload struct {
	Rows []map[string]any
}
```

### Directories

Source: `models/directory_model.go`

```go
// IDirectoryGetter is implemented by every file-based source (CSV, JSON,
// Excel, Parquet, Avro, FixedWidth). Their stable, connect-time-resolved
// base directory lives on an unexported connConfig field that reflection
// cannot reach (reflect.Value.Interface panics on unexported-field values),
// so — like ICaptureMethodSetter (capture_model.go) — this is a real method
// + type assertion, not a cast/cast.go reflection helper.
type IDirectoryGetter interface {
	GetDirectory() string
}
```

### Record.Meta keys

Source: `models/meta_keys.go`

```go
// Meta keys set by the engine on Record.Meta follow one convention: a leading
// underscore (marks the key as engine-internal, never something a transform
// should set) plus a domain prefix grouping keys by the connector family that
// produces them. Consumers — client-authored transforms and checkpoint hooks —
// should reference these constants rather than raw string literals so producer
// and consumer can't drift apart.
//
// CDC/replication sources (mysql, maria, oracle, postgres, mssql) never put
// per-event *content* — raw statement, transaction/change ids, timestamps,
// redo/undo SQL, relation OID, before/after images — through this Meta-key
// convention: that content stays on typed fields of each source's own
// ChangeEvent struct (MySQLChangeEvent, MariaChangeEvent, OracleChangeEvent,
// PostgresChangeEvent, MicrosoftServerChangeEvent in sql_model.go), consumed by
// ParseFn to build Record.Data. MSSQL's ChangeEvent additionally carries its
// own `.Meta` field for `__$*` system columns, because that set is numerous
// and driver-specific rather than fixed — that field is ParseFn input, not
// Record.Meta, and is unrelated to the bullet below.
//
// Per docs/CONNECTOR_RECORD_FIELD_POLICY.md (Rule 2), every source that has
// a resume position must expose it on Record.Meta, under a constant here,
// regardless of connector family — CDC sources are not exempt, and (as of
// this comment) none are: postgres WAL (MetaPostgresWALLSN), oracle LogMiner
// (MetaOracleSCN), mssql CDC (MetaMSSQLLSN), and mysql/maria binlog
// (MetaMySQLBinlogFile/Pos, MetaMariaBinlogFile/Pos) are all compliant.
// All 18 connectors are Rule 2 compliant; see that doc's compliance table.
//
// Elasticsearch doesn't use this convention either, for a different reason:
// its response envelope (_index/_id/_score/_shards/took/aggregations/SQL
// columns/...) is inherently dynamic per query type and API version, so a
// fixed constant set can't cover it. core/source/elastic/implementation.go
// copies the envelope fields onto Meta verbatim, keyed by ES's own raw field
// names rather than models.Meta* constants — see splitElasticDoc and
// handleSearchResults/handleSQLResponse.
const (
	// _file_* — file sources (csv, json, avro, excel, parquet, fixedwidth).
	// Identify a delivered record's position for a client-authored checkpoint hook.
	MetaFilePart = "_file_part" // 0-based index into the source's file list
	MetaFileRow  = "_file_row"  // 0-based row index within that file, resets per file

	// _mq_* — message-queue sources (rabbitmq).
	// Carried so the source can ack/nack the originating message.
	MetaMQDeliveryTag = "_mq_delivery_tag"
	MetaMQConsumerTag = "_mq_consumer_tag"

	// _kafka_* — kafka source. Identifies the originating message; ParseFn
	// only returns the parsed user-facing payload, not these.
	MetaKafkaKey       = "_kafka_key"
	MetaKafkaTopic     = "_kafka_topic"
	MetaKafkaPartition = "_kafka_partition"
	MetaKafkaOffset    = "_kafka_offset"

	// _qdrant_* — qdrant sources. Identify the point a record came from.
	MetaQdrantCollection = "_qdrant_collection"
	MetaQdrantPointID    = "_qdrant_point_id"

	// _graphql_* — graphql sources. The cursor that fetched the page the record came from.
	MetaGraphQLCursor = "_graphql_cursor"

	// _soap_* — soap sources. The cursor that fetched the page the record came from.
	MetaSOAPCursor = "_soap_cursor"

	// _mssql_* — mssql Service Broker source. Needed to end the conversation
	// after processing; not business data, so ParseFn never sees it in Data.
	MetaMSSQLConversationHandle = "_mssql_conversation_handle"

	// _mssql_lsn — mssql CDC source (ReadByCDC). The LSN that produced this
	// change, needed to resume via MicrosoftServerSourceCDCOptions.FromLSN
	// after a restart (docs/CONNECTOR_RECORD_FIELD_POLICY.md Rule 2) — not
	// part of the change event's own content (which stays in Data via
	// ParseFn). Hex-encoded with a leading "0x", matching FromLSN's own
	// expected format exactly (convertHexStringToLSNBytes), so a checkpoint
	// hook can feed this value straight back in with zero conversion.
	MetaMSSQLLSN = "_mssql_lsn"

	// _redis_* — redis sources. The key/type/ttl describe how a Keys-scan
	// value was addressed, not the value itself; the channel that matched a
	// Keyspace subscription is likewise a by-product of the subscription, not
	// part of the notification's own content (which stays Key/Event in Data).
	MetaRedisKey      = "_redis_key"
	MetaRedisDataType = "_redis_data_type"
	MetaRedisTTL      = "_redis_ttl"
	MetaRedisChannel  = "_redis_channel"

	// _redis_stream_* — redis Streams source. StreamName is a by-product of
	// the subscription (like Kafka's topic); MessageID is needed to XAck the
	// entry (like Kafka's offset or rabbitmq's delivery tag) — neither is part
	// of the entry's own field/value content, which stays in Data.
	MetaRedisStreamName = "_redis_stream_name"
	MetaRedisMessageID  = "_redis_stream_message_id"

	// _pg_notify_* — postgres LISTEN/NOTIFY source. Which channel matched and
	// the sending backend's PID are by-products of the subscription, not part
	// of the NOTIFY payload itself (which stays in Data).
	MetaPostgresNotifyChannel = "_pg_notify_channel"
	MetaPostgresNotifyPID     = "_pg_notify_pid"

	// _pg_wal_* — postgres WAL/logical-replication CDC source
	// (ReadByWAL, both pgoutput and wal2json). The LSN that produced this
	// change, needed to resume replication after a restart
	// (docs/CONNECTOR_RECORD_FIELD_POLICY.md Rule 2) — not part of the
	// change event's own content (which stays in Data via ParseFn).
	MetaPostgresWALLSN = "_pg_wal_lsn"

	// _mongo_* — mongodb Streams/Oplog sources. Needed to resume the stream
	// after a restart; not part of the change/oplog event's own content
	// (which stays in Data unfiltered, since it's the full query result).
	MetaMongoResumeToken    = "_mongo_resume_token"
	MetaMongoClusterTime    = "_mongo_cluster_time"
	MetaMongoOplogTimestamp = "_mongo_oplog_ts"

	// _cassandra_* — cassandra CQL query source. The page state that fetched
	// the record's page — i.e. re-issuing the query with this state re-fetches
	// the whole page from the top, not just the unseen rows within it. Page
	// granularity (not row granularity) is a deliberate choice: gocql only
	// hands back a page state per page fetched, not per row, and resuming from
	// a state that already points past the current page would silently skip
	// any of its rows not yet delivered before a crash.
	MetaCassandraPageState = "_cassandra_page_state"

	// _restapi_* — REST API pagination/cursor sources. The token/cursor value
	// used for the request that produced this record — like Cassandra's page
	// state, this is page-granularity: resuming with it re-fetches the whole
	// page. ReadByWebhook never sets these — a webhook delivery has no
	// pagination position to resume from.
	MetaRESTAPIPageToken = "_restapi_page_token"
	MetaRESTAPICursor    = "_restapi_cursor"

	// _oracle_* — oracle LogMiner CDC source (ReadByCDC). The SCN that
	// produced this change, needed to resume LogMiner after a restart
	// (docs/CONNECTOR_RECORD_FIELD_POLICY.md Rule 2) — not part of the
	// change event's own content (which stays in Data via ParseFn). Carried
	// as uint64, matching OracleSourceCDCOptions.StartSCN's type, so a
	// checkpoint hook can feed this value straight back in without a string
	// round-trip.
	MetaOracleSCN = "_oracle_scn"

	// _mysql_binlog_* — mysql BinLog CDC source (ReadByBinLog). The
	// (file, position) coordinate that produced this change, needed to
	// resume via MySQLSourceBinlogOptions.StartFile/StartPosition after a
	// restart (docs/CONNECTOR_RECORD_FIELD_POLICY.md Rule 2) — not part of
	// the change event's own content (which stays in Data via ParseFn).
	// Two separate keys, not one combined string, so a checkpoint hook can
	// read both and pass them straight back into StartFile/StartPosition
	// with zero parsing; MySQLChangeEvent.Position is still the combined
	// "file:pos" string, for human-readable display via ParseFn only.
	MetaMySQLBinlogFile = "_mysql_binlog_file" // string
	MetaMySQLBinlogPos  = "_mysql_binlog_pos"  // uint32

	// _maria_binlog_* — mariadb BinLog CDC source (ReadByBinLog). Same
	// shape and rationale as _mysql_binlog_* above.
	MetaMariaBinlogFile = "_maria_binlog_file" // string
	MetaMariaBinlogPos  = "_maria_binlog_pos"  // uint32

	// _transform_index — the Transformer hook (core/pipelinerunner), not a connector. Set by the engine
	// itself, not a hook: 0-based position among the records one Transformer invocation returned, reset
	// to 0 on every invocation. Merged into whatever Meta the hook's own returned record already carries
	// (never clobbering it), alongside whatever Meta that record inherited from the single input record
	// the invocation expanded — which is already, for free, the "which group" half of resuming a
	// multi-output expansion; this is the "which position within it" half. See
	// docs/plans/multi-output-transformer.md (studio repo) for the full design.
	MetaTransformIndex = "_transform_index" // int
)
```

### Per-record write results

Source: `models/record_result_model.go`

```go
type RecordResultStatus int
```

```go
const (
	RecordResultUnset RecordResultStatus = iota // zero value — no outcome recorded yet
	RecordResultCommitted
	RecordResultFailed
	RecordResultNotAttempted // batch aborted before this row was reached
)
```

```go
type RecordResult struct {
	Err    error // nil iff Status == RecordResultCommitted
	Row    int   // position in the input payloads slice — join key back to payloads/records
	Status RecordResultStatus
}
```

### Record push statuses

Source: `models/record_status_model.go`

```go
type RecordMigrationStatus int
```

```go
const (
	RecordPushNone RecordMigrationStatus = iota
	RecordPushCommitted
	RecordPushBatched
	RecordPushFailed
)
```

### Source read results

Source: `models/source_read_model.go`

```go
type ReadByImpl struct {
	Channel      <-chan *Record
	Cleanup      func() error
	CommitHook   func(records []*Record) PipelineAction
	FlushRequest chan chan error
}
```

### Connection configs (the config object of register)

Source: `models/connection_model.go`

```go
type DBMySQLConfig struct {
	Username string `json:"username" binding:"required"`
	Password string `json:"password"`
	Host     string `json:"host" binding:"required"`
	Database string `json:"database" binding:"required"`
	Port     int    `json:"port" binding:"required"`
	ServerID int    `json:"serverID" binding:"required"`
}
```

```go
type DBMariaConfig struct {
	Username string `json:"username" binding:"required"`
	Password string `json:"password"`
	Host     string `json:"host" binding:"required"`
	Database string `json:"database" binding:"required"`
	Port     int    `json:"port" binding:"required"`
	ServerID int    `json:"serverID" binding:"required"`
}
```

```go
type DBPostgresConfig struct {
	ConnectToReplica *bool  `json:"connectToReplica" binding:"required"`
	Username         string `json:"username" binding:"required"`
	Password         string `json:"password"`
	Host             string `json:"host" binding:"required"`
	Database         string `json:"database" binding:"required"`
	SSLMode          string `json:"sslMode" binding:"required"`
	Port             int    `json:"port" binding:"required"`
}
```

```go
type DBMicrosoftServerConfig struct {
	Username string `json:"username" binding:"required"`
	Password string `json:"password"`
	Host     string `json:"host" binding:"required"`
	Database string `json:"database" binding:"required"`
	Port     int    `json:"port" binding:"required"`
}
```

```go
type DBOracleConfig struct {
	Username string `json:"username" binding:"required"`
	Password string `json:"password"`
	Host     string `json:"host" binding:"required"`
	Database string `json:"database" binding:"required"`
	Port     int    `json:"port" binding:"required"`
}
```

```go
type DBMongoConfig struct {
	IsAtlas  *bool  `json:"isAtlas" binding:"required"`
	Username string `json:"username"`
	Password string `json:"password"`
	Host     string `json:"host" binding:"required"`
	Database string `json:"database" binding:"required"`
	Port     int    `json:"port" binding:"required"`
}
```

```go
type DBRedisConfig struct {
	Username      string `json:"username"`
	Password      string `json:"password"`
	Host          string `json:"host" binding:"required"`
	Port          int    `json:"port" binding:"required"`
	DatabaseIndex int    `json:"databaseIndex" binding:"min=0"`
}
```

```go
type DBElasticsearchConfig struct {
	Username     string `json:"username"`
	Password     string `json:"password"`
	URL          string `json:"url" binding:"required"`
	CloudID      string `json:"cloudId"`
	APIKey       string `json:"apiKey"`
	InsecureSkip bool   `json:"insecureSkip"`
}
```

```go
type DBQdrantConfig struct {
	Host         string `json:"host" binding:"required"`
	Port         int    `json:"port"`
	APIKey       string `json:"apiKey"`
	UseTLS       bool   `json:"useTLS"`
	InsecureSkip bool   `json:"insecureSkip"`
}
```

```go
type DBKafkaConfig struct {
	ClientID      string   `json:"clientID"`
	SASLMechanism string   `json:"saslMechanism"` // PLAIN, SCRAM-SHA-256, SCRAM-SHA-512
	SASLUsername  string   `json:"saslUsername"`
	SASLPassword  string   `json:"saslPassword"`
	KafkaVersion  string   `json:"kafkaVersion"` // e.g. "3.6.0"; empty means sarama auto-negotiate
	Brokers       []string `json:"brokers" binding:"required"`
	TLSEnabled    bool     `json:"tlsEnabled"`
	TLSSkipVerify bool     `json:"tlsSkipVerify"`
}
```

```go
type DBRabbitMQConfig struct {
	Username string `json:"username" binding:"required"`
	Password string `json:"password" binding:"required"`
	Host     string `json:"host" binding:"required"`
	VHost    string `json:"vhost" binding:"required"`
	Port     int    `json:"port" binding:"required"`
	UseTLS   bool   `json:"useTLS"`
}
```

```go
type CustomAuthConfig struct {
	TokenURL    string            `json:"tokenURL" binding:"required"`
	Method      string            `json:"method"`                       // defaults to POST
	Headers     map[string]string `json:"headers"`                      // e.g. {"Content-Type": "application/json"}
	Body        string            `json:"body"`                         // raw request body
	TokenPath   string            `json:"tokenPath" binding:"required"` // e.g. $.data.accessToken
	ExpiryPath  string            `json:"expiryPath"`                   // optional, seconds-until-expiry field
	TokenPrefix string            `json:"tokenPrefix"`                  // header prefix, defaults to "Bearer"
}
```

```go
type DBCassandraConfig struct {
	Keyspace      string   `json:"keyspace" binding:"required"`
	Username      string   `json:"username"`
	Password      string   `json:"password"`
	Consistency   string   `json:"consistency"` // e.g. "quorum", "one", "local_quorum"
	DataCenter    string   `json:"dataCenter"`  // for DC-aware routing
	Hosts         []string `json:"hosts" binding:"required"`
	Port          int      `json:"port" binding:"required"`
	TLSEnabled    bool     `json:"tlsEnabled"`
	TLSSkipVerify bool     `json:"tlsSkipVerify"`
}
```

```go
type DBCSVConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBJSONConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBExcelConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBParquetConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBAvroConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBFixedWidthConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBRawFileConfig struct {
	Directory string `json:"directory" binding:"required"`
}
```

```go
type DBRESTAPIConfig struct {
	CustomAuth    *CustomAuthConfig    `json:"customAuth"`
	ClientSecret  string               `json:"clientSecret"`
	Token         string               `json:"token"`
	APIKey        string               `json:"apiKey"`
	APIKeyHeader  string               `json:"apiKeyHeader"`
	ClientID      string               `json:"clientID"`
	RefreshToken  string               `json:"refreshToken"`
	BaseURL       string               `json:"baseURL" binding:"required"`
	TokenURL      string               `json:"tokenURL"`
	Username      string               `json:"username"`
	Password      string               `json:"password"`
	AuthType      enum.RESTAPIAuthType `json:"authType"`
	Scopes        []string             `json:"scopes"`
	TLSSkipVerify bool                 `json:"tlsSkipVerify"`
}
```

```go
type DBGraphQLConfig struct {
	CustomAuth    *CustomAuthConfig    `json:"customAuth"`
	ClientSecret  string               `json:"clientSecret"`
	Token         string               `json:"token"`
	APIKey        string               `json:"apiKey"`
	APIKeyHeader  string               `json:"apiKeyHeader"`
	ClientID      string               `json:"clientID"`
	RefreshToken  string               `json:"refreshToken"`
	Endpoint      string               `json:"endpoint" binding:"required"`
	TokenURL      string               `json:"tokenURL"`
	Username      string               `json:"username"`
	Password      string               `json:"password"`
	AuthType      enum.RESTAPIAuthType `json:"authType"`
	Scopes        []string             `json:"scopes"`
	TLSSkipVerify bool                 `json:"tlsSkipVerify"`
}
```

```go
type DBSOAPConfig struct {
	CustomAuth    *CustomAuthConfig    `json:"customAuth"`
	ClientSecret  string               `json:"clientSecret"`
	Token         string               `json:"token"`
	APIKey        string               `json:"apiKey"`
	APIKeyHeader  string               `json:"apiKeyHeader"`
	ClientID      string               `json:"clientID"`
	RefreshToken  string               `json:"refreshToken"`
	Endpoint      string               `json:"endpoint" binding:"required"`
	SOAPVersion   string               `json:"soapVersion"`
	TokenURL      string               `json:"tokenURL"`
	Username      string               `json:"username"`
	Password      string               `json:"password"`
	AuthType      enum.RESTAPIAuthType `json:"authType"`
	Scopes        []string             `json:"scopes"`
	TLSSkipVerify bool                 `json:"tlsSkipVerify"`
}
```

```go
type DBSnowflakeConfig struct {
	Account    string `json:"account" binding:"required"`
	Username   string `json:"username" binding:"required"`
	Database   string `json:"database" binding:"required"`
	Schema     string `json:"schema" binding:"required"`
	Warehouse  string `json:"warehouse" binding:"required"`
	Role       string `json:"role"`
	Password   string `json:"password"`
	PrivateKey string `json:"privateKey"`
	OAuthToken string `json:"oAuthToken"`
}
```

```go
type DBAgentConfig struct {
	Fd int `json:"fd,omitempty"`
}
```

### API connector

Source: `models/api_connector_model.go`

```go
// IAPIConnectorSource is implemented by both DBRESTAPISourceImpl and
// DBRESTAPIDestinationImpl. Both store their *http.Client and BaseURL on
// unexported fields that reflection cannot reach — analogous to
// IDirectoryGetter, this is a real method + type assertion rather than a
// cast/cast.go reflection helper.
type IAPIConnectorSource interface {
	GetHTTPClient() *http.Client
	GetBaseURL() string
}
```

### Capture methods

Source: `models/capture_model.go`

```go
type ICaptureMethodSetter interface {
	SetCaptureMethod(captureMethod int)
}
```

### Collection definitions

Source: `models/collection_model.go`

```go
type MachineInfo struct {
	Cores        int
	TotalRAM     uint64
	AvailableRAM uint64
}
```

```go
type CollectionDefinitionImpl struct {
	FlowOrchestratorDefinition FlowOrchestratorDefinitionImpl `json:"flowOrchestratorDefinition"`
	FlowDefinition             []FlowDefinitionImpl           `json:"flowDefinition"`
	SetupFixture               FixtureDefinitionImpl          `json:"setupFixture"`
	TeardownFixture            FixtureDefinitionImpl          `json:"teardownFixture"`
}
```

### Connector interfaces

Source: `models/connector_model.go`

```go
// IConnector is the common contract every cast/* helper resolves to: a
// resolved, ready-to-use handle for reaching a connector's target, whatever
// shape that target takes for the family — a live DB/warehouse client, a
// pre-built API client already wired for auth, or a file-system location.
// It carries no behavior of its own; it exists so cast results share a
// nominal type across families instead of being an unrelated grab-bag of
// *pgx.Conn / sarama.Client / *http.Client / a bare string.
type IConnector interface {
	Kind() string // connector family, e.g. "postgres", "restapi", "file"
}
```

```go
// DBConnector wraps a live database/warehouse driver client already returned
// fully connected by the engine. T is the concrete driver type (*pgx.Conn,
// *mongo.Client, sarama.Client, etc.); DBConnector adds no behavior beyond
// identifying the family, since a connected driver client is already fully
// self-sufficient. The wrapper's main payoff is nominal: two families that
// happen to share a driver type (MSSQL/Oracle both *sql.DB; MySQL/MariaDB
// both *client.Conn) would otherwise be indistinguishable by static type
// alone — Kind() disambiguates them.
type DBConnector[T any] struct {
	Client T
	kind   string
}
```

```go
func NewDBConnector[T any](client T, kind string) DBConnector[T]
```

```go
func (c DBConnector[T]) Kind() string
```

```go
// APIConnector is a pre-built REST client: Client already injects auth on
// every request (see connector/restapi's authRoundTripper /
// customAuthRoundTripper); BaseURL is included so callers don't have to
// separately know/duplicate it to build a request URL.
type APIConnector struct {
	Client  *http.Client
	BaseURL string
}
```

```go
func (c APIConnector) Kind() string
```

```go
// FileConnector is a resolved file-based source's physical base directory —
// the stable, connect-time-resolved value (contrast with the transient
// per-file ConnectorInstance handle each file source also carries, nil
// except while a specific file is actively being streamed).
type FileConnector struct {
	Directory string
}
```

```go
func (c FileConnector) Kind() string
```

### Contracts

Source: `models/contract_model.go`

```go
type IPipelineContextContract interface {
	GetName() string
	GetContext() context.Context
	CancelContext()
	GetFlowReplicaProps() map[string]any
	GetReplicaProps() map[string]any
}
```

```go
// IPipelineRuntimeState is the restricted view of a running pipeline exposed
// to developer-provided callbacks. It surfaces safe observable properties and
type IPipelineRuntimeState interface {
	GetName() string
	GetFlowName() string
	GetReplicaProps() map[string]any
	// GetMachinePartition is this machine's portion of a distributed run; nil for a normal run.
	GetMachinePartition() *MachinePartition
	GetLogger() ILoggerContract
	GetDestinationWriteBatchSize() int
}
```

```go
type IFlowContextContract interface {
	GetName() string
	GetContext() context.Context
	CancelContext()
	GetReplicaProps() map[string]any
}
```

```go
type ILoggerContract interface {
	Info(msg string, fields ...zap.Field)
	Error(msg string, fields ...zap.Field)
	Warn(msg string, fields ...zap.Field)
	Debug(msg string, fields ...zap.Field)
	DPanic(msg string, fields ...zap.Field)
	Panic(msg string, fields ...zap.Field)
	Fatal(msg string, fields ...zap.Field)
}
```

### data_keys

Source: `models/data_keys.go`

```go
// Data keys declared here cover connectors whose Record.Data is a fixed envelope the connector
// itself invents — not the source system's own dynamic schema (a DB's columns, a file's rows, an
// API's response body, or a client-authored ParseFn's output, none of which a constant set could
// ever enumerate). Per docs/CONNECTOR_RECORD_FIELD_POLICY.md (Rule 4), every such connector must
// expose its Data keys as pre-declared constants here, the same mechanism meta_keys.go uses for
// Record.Meta, so IDE autocomplete on `models.Data` surfaces exactly what a bridge or transform
// can read, and a rename is caught at compile time rather than drifting silently between producer
// and consumer.
//
// Unlike Meta keys, these carry no leading-underscore convention by default — they're ordinary
// business-content field names a consumer reads directly off Data. Qdrant is the one exception:
// its Data also merges the point's own stored payload fields (arbitrary, source-defined names), so
// its envelope fields are prefixed with "_" precisely to avoid colliding with those.
const (
	// S3 — object-store source (ReadByPrefix). One record per listed object.
	DataS3Bucket       = "bucket"
	DataS3Key          = "key"
	DataS3Size         = "size"          // int64
	DataS3LastModified = "last_modified" // string, RFC3339 UTC

	// GCS — object-store source (ReadByPrefix). One record per listed object.
	DataGCSBucket  = "bucket"
	DataGCSName    = "name"
	DataGCSSize    = "size"    // int64
	DataGCSUpdated = "updated" // string, RFC3339 UTC

	// ADLS — object-store source (ReadByPrefix). One record per listed blob.
	DataADLSContainer    = "container"
	DataADLSName         = "name"
	DataADLSSize         = "size"         // int64
	DataADLSLastModified = "lastModified" // string, RFC3339 UTC

	// RawFile — whole-file source (full-scan). One record per file, body unparsed.
	DataRawFileName = "name"
	DataRawFileBody = "body" // []byte

	// Redis Streams source (ReadByStream). One record per stream entry.
	DataRedisStreamValues    = "values"    // map[string]any, the entry's field/value pairs
	DataRedisStreamTimestamp = "timestamp" // time.Time, decoded from the entry's ID

	// Qdrant source (ReadByQuery/ReadByUserDefinedFunc, pointRecord). Data also carries the
	// point's own payload fields verbatim, under their own names — these four never collide
	// with those because Qdrant payload field names can't start with "_" themselves by this
	// connector's own convention.
	DataQdrantID      = "_id"      // string (UUID) or uint64
	DataQdrantScore   = "_score"   // float32, only set for a scored search result
	DataQdrantVector  = "_vector"  // the point's single unnamed vector, if any
	DataQdrantVectors = "_vectors" // map[string]any, the point's named vectors, if any
)
```

### Connector capabilities

Source: `models/db_connector_capability_model.go`

```go
type IPostgresConnector interface {
	GetPostgresClient() *pgx.Conn
}
```

```go
type IMySQLConnector interface {
	GetMySQLClient() *client.Conn
}
```

```go
type IMariaConnector interface {
	GetMariaClient() *client.Conn
}
```

```go
type IMicrosoftServerConnector interface {
	GetMicrosoftServerClient() *sql.DB
}
```

```go
type IOracleConnector interface {
	GetOracleClient() *sql.DB
}
```

```go
type IMongoConnector interface {
	GetMongoClient() *mongo.Client
}
```

```go
type ICassandraConnector interface {
	GetCassandraClient() *gocql.Session
}
```

```go
type IRedisConnector interface {
	GetRedisClient() *redis.Client
}
```

```go
type IRabbitMQConnector interface {
	GetRabbitMQClient() *amqp.Connection
}
```

```go
type IElasticsearchConnector interface {
	GetElasticsearchClient() *elasticsearch.Client
}
```

```go
type IQdrantConnector interface {
	GetQdrantClient() *qdrant.Client
}
```

```go
type IKafkaConnector interface {
	GetKafkaClient() sarama.Client
}
```

```go
type ISnowflakeConnector interface {
	GetSnowflakeClient() *sql.DB
}
```

### Destination write handles

Source: `models/dest_write_handle_model.go`

```go
type DestinationWriteConfig struct {
	RecordsPerBatch int
}
```

```go
type DestinationWriteHandle struct {
	p atomic.Pointer[DestinationWriteConfig]
}
```

```go
func NewDestinationWriteHandle(initial *DestinationWriteConfig) *DestinationWriteHandle
```

```go
func (h *DestinationWriteHandle) GetRecordsPerBatch() int
```

```go
func (h *DestinationWriteHandle) SetRecordsPerBatch(n int)
```

```go
func (h *DestinationWriteHandle) SetDestinationWriteConfig(tune *DestinationWriteConfig)
```

### Engine

Source: `models/engine_model.go`

```go
// IDatabaseEngine is the full lifecycle contract connectors implement and
// the system uses to open/close connections. Never expose this type in a
// client-facing struct or function signature — use IDatabaseConnInfo there.
type IDatabaseEngine interface {
	IDatabaseConnInfo
	Connect(ctx context.Context, connectionConfig IConnectionConfig) error
	Close(ctx context.Context) error
}
```

```go
type IPinger interface {
	Ping(ctx context.Context, props map[string]any) (note string, err error)
}
```

```go
// NarrowAuxMap converts a system-owned auxiliary connection map to the
// read-only view handed to client code.
func NarrowAuxMap(m map[string]IDatabaseEngine) map[string]IDatabaseConnInfo
```

### Flow definitions

Source: `models/flow_model.go`

```go
type StatusLogType int
```

```go
const (
	Info  StatusLogType = 1
	Pass  StatusLogType = 2
	Fail  StatusLogType = 3
	Warn  StatusLogType = 4
	Error StatusLogType = 5
)
```

```go
type FlowSelfDefinitionImpl struct {
	Name string `json:"name"`
	PID  int    `json:"pid"`
}
```

```go
type PipelineTransformerDefinitionImpl struct {
	Name string `json:"name"`
	PID  int    `json:"pid"`
}
```

```go
type PipelineCheckpointDefinitionImpl struct {
	Name string
	PID  int
}
```

```go
type PipelineBacklogDefinitionImpl struct {
	Name string
	PID  int
}
```

```go
type PipelineAuxiliaryHubDefinitionImpl struct {
	Name             string `json:"name"`
	ConnectionParams string `json:"connectionParams"`
	PID              int    `json:"pid"`
	Type             int    `json:"type"`
}
```

```go
type FlowSourceDefinitionImpl struct {
	Name             string `json:"name"`
	ConnectionParams string `json:"connectionParams"`
	PID              int    `json:"pid"`
	Type             int    `json:"type"`
	CaptureMethod    int    `json:"captureMethod"`
}
```

```go
type FlowDestinationDefinitionImpl struct {
	Name             string `json:"name"`
	ConnectionParams string `json:"connectionParams"`
	PID              int    `json:"pid"`
	Type             int    `json:"type"`
	CaptureMethod    int    `json:"captureMethod"`
}
```

```go
type PipelineIsolationDefinitionImpl struct {
	Name string `json:"name"`
	Type string `json:"type"`
	PID  int    `json:"pid"`
}
```

```go
type FixtureDefinitionImpl struct {
	Name string `json:"name"`
	PID  int    `json:"pid"`
}
```

```go
type FlowOrchestratorDefinitionImpl struct {
	Name string
	Code string
	PID  int
}
```

```go
type PipelineOrchestratorDefinitionImpl struct {
	Name string
	Code string
	PID  int
}
```

```go
type PipelineTerminateDefinitionImpl struct {
	Name string `json:"name"`
	PID  int    `json:"pid"`
}
```

```go
type PipelineDestinationWriteDefinitionImpl struct {
	Name string `json:"name"`
	PID  int    `json:"pid"`
}
```

```go
type FlowPipelineRuntimeProps struct {
	ParentName string
}
```

```go
type FlowPipelineDefinitionImpl struct {
	Props                      map[string]any                         `json:"props,omitempty"`
	Name                       string                                 `json:"name"`
	EntityBaseName             string                                 `json:"entityBaseName"`
	Runtime                    FlowPipelineRuntimeProps               `json:"-"`
	SourceIsolationEntity      PipelineIsolationDefinitionImpl        `json:"sourceIsolationEntity"`
	DestinationIsolationEntity PipelineIsolationDefinitionImpl        `json:"destinatioIsolationEntity"`
	Terminate                  PipelineTerminateDefinitionImpl        `json:"terminate"`
	DestinationWrite           PipelineDestinationWriteDefinitionImpl `json:"destinationWrite"`
	Backlog                    PipelineBacklogDefinitionImpl          `json:"backlog"`
	SetupFixture               FixtureDefinitionImpl                  `json:"setupFixture"`
	TeardownFixture            FixtureDefinitionImpl                  `json:"teardownFixture"`
	Checkpoint                 PipelineCheckpointDefinitionImpl       `json:"checkpoint"`
	Transformers               []PipelineTransformerDefinitionImpl    `json:"transformers"`
}
```

```go
type FlowTestDefinitionImpl struct {
	TimeoutMs int `json:"timeoutMs"`
}
```

```go
type FlowDefinitionImpl struct {
	Props                          map[string]any                     `json:"props,omitempty"`
	Test                           *FlowTestDefinitionImpl            `json:"test,omitempty"`
	PipelineOrchestratorDefinition PipelineOrchestratorDefinitionImpl `json:"pipelineOrchestratorDefinition"`
	Flow                           FlowSelfDefinitionImpl             `json:"flow"`
	Pipelines                      []FlowPipelineDefinitionImpl       `json:"pipelines"`
	SetupFixture                   FixtureDefinitionImpl              `json:"setupFixture"`
	TeardownFixture                FixtureDefinitionImpl              `json:"teardownFixture"`
	AuxiliaryHub                   PipelineAuxiliaryHubDefinitionImpl `json:"auxiliaryHub"`
	Source                         FlowSourceDefinitionImpl           `json:"source"`
	Destination                    FlowDestinationDefinitionImpl      `json:"destination"`
}
```

```go
type FlowTimings struct {
	FirstRowMs *int64
	StreamMs   *int64
	DurationMs int64
}
```

### graphql_model

Source: `models/graphql_model.go`

```go
type GraphQLSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type GraphQLSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *http.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type GraphQLDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type GraphQLRawResponse struct {
	Headers    http.Header
	Body       []byte
	StatusCode int
}
```

```go
type GraphQLQueryOptions struct {
	ParseFn        func(GraphQLRawResponse) ([]map[string]any, error)
	NextPageToken  func(body []byte, headers http.Header) (string, bool)
	Headers        map[string]string
	Variables      map[string]any
	Query          string
	OperationName  string
	DataPath       string
	CursorVariable string
	MaxPages       int
}
```

```go
type GraphQLDestOptions struct{}
```

```go
type GraphQLDestQueryPayload struct {
	Headers       map[string]string
	Variables     map[string]any
	Mutation      string
	OperationName string
}
```

### Job definitions

Source: `models/job_model.go`

```go
type RunConfigImpl struct {
	FlowPID       int `json:"flowPid"`
	CollectionPID int `json:"collectionPid"`
}
```

```go
type ExecutionModeSpecificTimeInfoImpl struct {
	Date *time.Time `json:"date,omitempty"`
}
```

```go
type ExecutionConfigImpl struct {
	RecurringInfo  *ExecutionModeRecurringInfoImpl    `json:"executionModeRecurringInfo,omitempty"`
	CustomTimeInfo *ExecutionModeSpecificTimeInfoImpl `json:"executionModeSpecificTimeInfo,omitempty"`
}
```

```go
type CustomModeInfoImpl struct {
	Date       *time.Time `json:"date,omitempty"`
	DailyDays  []int      `json:"dailyDays,omitempty"`
	DailyDates []int      `json:"dailyDates,omitempty"`
}
```

```go
type ExecutionModeRecurringInfoImpl struct {
	Type           *int                `json:"type,omitempty"`
	CustomModeInfo *CustomModeInfoImpl `json:"customModeInfo,omitempty"`
}
```

```go
type RetryPolicyImpl struct {
	MaxRetry           int  `json:"maxRetry"`
	ExponentialBackOff bool `json:"exponentialBackOff"`
	ImmediateRetry     bool `json:"immediateRetry"`
}
```

```go
type PipelinesExecutionMode int
```

```go
const (
	SEQUENTIAL       PipelinesExecutionMode = 1
	OPTIMAL_PARALLEL PipelinesExecutionMode = 2
	ALL_PARALLEL     PipelinesExecutionMode = 3
)
```

```go
type TracingConfig struct {
	OutputFile string `json:"outputFile"` // defaults to "traces.jsonl" if empty
	Enabled    bool   `json:"enabled"`
}
```

```go
type JobDefinitionImpl struct {
	LastUpdateTimestamp    time.Time              `json:"lastUpdatedTimestamp"`
	NextEligibleTimestamp  time.Time              `json:"nextEligibleTimestamp"`
	CreatedTimestamp       time.Time              `json:"createdTimestamp"`
	ExecutionConfigJSON    ExecutionConfigImpl    `json:"executionConfigJSON"`
	Tracing                TracingConfig          `json:"tracing"`
	Purpose                string                 `json:"purpose"`
	LogSink                string                 `json:"logSink,omitempty"`
	Tags                   []string               `json:"tags"`
	TeardownFixture        FixtureDefinitionImpl  `json:"teardownFixture"`
	SetupFixture           FixtureDefinitionImpl  `json:"setupFixture"`
	RetryPolicy            RetryPolicyImpl        `json:"retryPolicy"`
	RunConfigJSON          RunConfigImpl          `json:"runConfigJSON"`
	PipelinesExecutionMode PipelinesExecutionMode `json:"pipelinesExecutionMode"`
	ControlFd              int                    `json:"controlFd,omitempty"`
	LoggingLevel           int                    `json:"loggingLevel"`
	PID                    int                    `json:"pid"`
	WorkspacePID           int                    `json:"wPid"`
	EmitRowMeta            bool                   `json:"emitRowMeta,omitempty"`
	MetricLogDisabled      bool                   `json:"metricLogDisabled,omitempty"`
	// Role is "plan" for the plan worker of a distributed run (it only runs the machine orchestrator and writes the plan), "work"
	// for one machine's work and empty for a normal run.
	Role string `json:"role,omitempty"`
	// Machines is the number of machines of a distributed run.
	Machines int `json:"machines,omitempty"`
	// RunnersInfo is what the plan worker tells the machine orchestrator about the selected runners.
	RunnersInfo []MachineRunnerInfo `json:"runnersInfo,omitempty"`
	// Assignment is a work worker's portion of the machine plan.
	Assignment *MachinePartition `json:"assignment,omitempty"`
}
```

```go
const (
	JobRolePlan = "plan"
	JobRoleWork = "work"
)
```

### machine_model

Source: `models/machine_model.go`

```go
// MachineRunnerInfo is what the machine orchestrator is told about one selected runner, in the order they were selected. A
// portion goes to the runner of the same index.
type MachineRunnerInfo struct {
	Name        string `json:"name"`
	Version     string `json:"version"` // the runner's own version
	TotalMemory int64  `json:"totalMemory"`
	Index       int    `json:"index"`
	Cores       int    `json:"cores"`
}
```

```go
// MachinePipelineInfo is a pipeline of a flow as the machine orchestrator sees it.
type MachinePipelineInfo struct {
	Name           string
	EntityBaseName string
}
```

```go
// MachineFlowInfo is a flow of the run as the machine orchestrator sees it, with live connections like a flow orchestrator has.
type MachineFlowInfo struct {
	SourceDBConn       IDatabaseConnInfo
	DestDBConn         IDatabaseConnInfo
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Name               string
	Pipelines          []MachinePipelineInfo
}
```

```go
// MachineOrchestratorProps is the input of the machine orchestrator: how many machines there are, what each runner is, and the
// flows and pipelines to split.
type MachineOrchestratorProps struct {
	Runners  []MachineRunnerInfo
	Flows    []MachineFlowInfo
	Machines int
	RunID    int
}
```

```go
// MachineOrchestratorTune is the machine orchestrator's answer for one machine: Props is the machine's portion and Notes is
// anything a person reading the plan log may need (it is logged with the entry and kept in machine_plan.json, and the studio does
// not store it). Both are free-form and must serialize to JSON.
type MachineOrchestratorTune struct {
	Props   map[string]any
	Notes   map[string]any
	Machine int
}
```

```go
// MachinePartition is one machine's portion. Index is the machine, Count the number of machines and RunID the run, so a fixture
// or an orchestrator can find what the developer left for it. Props is the portion the machine orchestrator returned.
type MachinePartition struct {
	Props map[string]any `json:"props"`
	Index int            `json:"index"`
	Count int            `json:"count"`
	RunID int            `json:"runId"`
}
```

### Optional time

Source: `models/optional_time_model.go`

```go
type OptionalTime time.Time
```

```go
func (ot *OptionalTime) UnmarshalJSON(data []byte) error
```

```go
func (ot *OptionalTime) Ptr() *time.Time
```

```go
func (ot OptionalTime) MarshalJSON() ([]byte, error)
```

### rawfile_model

Source: `models/rawfile_model.go`

```go
type RawFileSourceScanOptions struct {
	Files          []string
	StartAfterPart int
}
```

```go
// RawFileArchiveFormat selects RawFileDestOptions' write shape. The zero value
// (RawFileArchiveFormatNone) is Mode A: one record, one output file, named by the next part
// sequence, same as every other File destination. RawFileArchiveFormatZip is Mode B: records are
// batched as entries inside one zip, rolling over to a new part once MaxRecordsPerPart or
// MaxBytesPerPart is reached (whichever comes first) — see core/destination/rawfile for the
// rollover logic.
type RawFileArchiveFormat string
```

```go
const (
	RawFileArchiveFormatNone RawFileArchiveFormat = ""
	RawFileArchiveFormatZip  RawFileArchiveFormat = "zip"
)
```

```go
type RawFileDestOptions struct {
	WriteMode     WriteMode
	FilePrefix    string
	Extension     string
	ArchiveFormat RawFileArchiveFormat
	// MaxRecordsPerPart and MaxBytesPerPart apply only when ArchiveFormat is
	// RawFileArchiveFormatZip; both zero means unlimited (one zip for the whole run). Whichever
	// threshold is reached first ends the current part and starts the next.
	MaxRecordsPerPart int
	MaxBytesPerPart   int64
}
```

```go
type RawFileDestWritePayload struct {
	Body []byte
}
```

### soap_model

Source: `models/soap_model.go`

```go
type SOAPSourceQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type SOAPSourceFetch struct {
	State              IPipelineRuntimeState
	SourceDBConn       *http.Client
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
}
```

```go
type SOAPDestQuery struct {
	State              IPipelineRuntimeState
	AuxiliaryDBConnMap map[string]IDatabaseConnInfo
	Records            []*Record
}
```

```go
type SOAPRawResponse struct {
	Headers    http.Header
	Body       []byte
	StatusCode int
}
```

```go
type SOAPQueryOptions struct {
	ParseFn           func(SOAPRawResponse) ([]map[string]any, error)
	NextPageToken     func(body []byte, headers http.Header) (string, bool)
	Headers           map[string]string
	Action            string
	Body              string
	HeaderXML         string
	DataPath          string
	CursorPlaceholder string
	CursorPath        string
	InitialCursor     string
	MaxPages          int
}
```

```go
type SOAPDestOptions struct{}
```

```go
type SOAPDestQueryPayload struct {
	Headers   map[string]string
	Action    string
	Body      string
	HeaderXML string
}
```

### Version

Source: `models/version.go`

```go
const ExecutorVersion = "3.3.0"
```

## Package cast

Each helper turns a connection from `AuxiliaryDBConnMap`, `SourceDBConn` or `DestDBConn` into the driver's client, or returns an error when the connection is of another type. Import path `etlfunnel/execution/cast/<name>`.

### `cast/avro`

```go
func CastAsAvroConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/cassandra`

```go
func CastAsCassandraConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*gocql.Session], error)
```

### `cast/csv`

```go
func CastAsCSVConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/elastic`

```go
func CastAsElasticsearchConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*elasticsearch.Client], error)
```

### `cast/excel`

```go
func CastAsExcelConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/fixedwidth`

```go
func CastAsFixedWidthConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/graphql`

```go
func CastAsGraphQLConnection(engine models.IDatabaseConnInfo) (models.APIConnector, error)
```

### `cast/json`

```go
func CastAsJSONConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/kafka`

```go
func CastAsKafkaConnection(engine models.IDatabaseConnInfo) (models.DBConnector[sarama.Client], error)
```

### `cast/maria`

```go
func CastAsMariaConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*client.Conn], error)
```

### `cast/mongodb`

```go
func CastAsMongoConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*mongo.Client], error)
```

### `cast/mssql`

```go
func CastAsMicrosoftServerConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*sql.DB], error)
```

### `cast/mysql`

```go
func CastAsMySQLConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*client.Conn], error)
```

### `cast/oracle`

```go
func CastAsOracleConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*sql.DB], error)
```

### `cast/parquet`

```go
func CastAsParquetConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/postgres`

```go
func CastAsPostgresConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*pgx.Conn], error)
```

### `cast/qdrant`

```go
func CastAsQdrantConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*qdrant.Client], error)
```

### `cast/rabbitmq`

```go
func CastAsRabbitMQConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*amqp.Connection], error)
```

### `cast/rawfile`

```go
func CastAsRawFileConnection(engine models.IDatabaseConnInfo) (models.FileConnector, error)
```

### `cast/redis`

```go
func CastAsRedisConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*redis.Client], error)
```

### `cast/restapi`

```go
func CastAsRESTAPIConnection(engine models.IDatabaseConnInfo) (models.APIConnector, error)
```

### `cast/snowflake`

```go
func CastAsSnowflakeConnection(engine models.IDatabaseConnInfo) (models.DBConnector[*sql.DB], error)
```

### `cast/soap`

```go
func CastAsSOAPConnection(engine models.IDatabaseConnInfo) (models.APIConnector, error)
```

