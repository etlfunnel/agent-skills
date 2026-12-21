# Hooks

A hook is a piece of Go source, stored per-entity in the studio and compiled normally as part of a generated project — **not** sent inside a request and **not** run by an interpreter. (An earlier version of this page described a different, now-removed mechanism: JSON `run` requests carrying hook source that an embedded interpreter, yaegi, compiled at request time via a standalone tool called `dfshell`. That tool and the interpreter path were removed from the engine on 2026-12-03. See [client-folder.md](client-folder.md) for how a hook is actually written, named and wired up today — read that page first if you are writing a hook from scratch.) Each hook is a function with a fixed name and signature; the engine does not look inside it. Every type a hook receives or returns is listed field by field in [models.md](models.md), which is generated from the source and is the authority on field names and types. This page says what the engine does with them at run time.

Everything a hook needs is in this documentation: the signatures (below), the types ([models.md](models.md)), the connector-specific read and write hooks ([connectors.md](connectors.md)), what Go a hook can use ([Writing Go that runs in a hook](#writing-go-that-runs-in-a-hook)) and what values arrive ([Values in `Record.Data`](#values-in-recorddata)).

## Contents

- [The hooks at a glance](#the-hooks-at-a-glance)
- [How a pipeline runs](#how-a-pipeline-runs)
- [Rules for every hook](#rules-for-every-hook)
- [Transform](#transform)
- [Destination write rule](#destination-write-rule)
- [Checkpoint](#checkpoint)
- [Backlog](#backlog)
- [Terminate](#terminate)
- [Fixtures](#fixtures)
- [Orchestrators](#orchestrators)
- [The pipeline state and logger](#the-pipeline-state-and-logger)
- [Writing Go that runs in a hook](#writing-go-that-runs-in-a-hook)
- [Values in `Record.Data`](#values-in-recorddata)
- [Packages a hook can import](#packages-a-hook-can-import)
- [Error codes a hook can cause](#error-codes-a-hook-can-cause)
- [How a hook is written and wired up](#how-a-hook-is-written-and-wired-up)

## The hooks at a glance

Every hook source starts with a `package` clause whose name is dictated by the entity (`client_transformer_<pid>`, `client_checkpoint_<pid>`, ...; see [client-folder.md](client-folder.md#package-names-and-entry-functions)) and imports what it uses. Hooks that use the engine's types import `etlfunnel/execution/models`.

```go
package client_transformer_16

import "etlfunnel/execution/models"
```

| Hook | Entity kind | Wired into | Entry function | Input | Returns |
|---|---|---|---|---|---|
| Read | `connector_entity` (source) | pipeline's `sourceIsolationEntity` | per connector, a method on `IUseConnector`, [connectors.md](connectors.md#reading-the-source-hook) | `*models.<X>SourceQuery` | `*models.<X>SourceQueryOptions` |
| Capture parse | `connector_entity` (source) | same entity, a change-capture method | `Parse`, per capture mode, [connectors.md](connectors.md) | the raw event of the mode | `map[string]any` (or rows) |
| Capture cursor | `connector_entity` (source) | same entity (REST `cursor` only) | `NextPageToken` | `[]byte`, `http.Header` | `string`, `bool` |
| User-defined capture | `connector_entity` (source) | same entity, [connectors.md](connectors.md#user-defined-capture-every-connector) | `FetchRecords` | `*models.<X>SourceFetch` | `<-chan *models.Record` |
| Write | `connector_entity` (destination) | pipeline's `destinationIsolationEntity` | per connector, a method on `IUseConnector`, [connectors.md](connectors.md#writing-destinations) | `*models.<X>DestQuery` | `[]*models.<X>DestQueryPayload` |
| Write options | `connector_entity` (destination) | same entity | `GenerateOptions` | `*models.<X>DestQuery` | `*models.<X>DestOptions` |
| Transform | `transformer` (one, or an array run in order, flat-mapped) | pipeline's `transformers[]` | `Transformer` | `*models.TransformerProps` | `[]*models.Record, error` |
| Destination write rule | `sink_write` | pipeline's `destinationWrite` | `DestinationWriteRule` | `*models.DestinationWriteProps` | `*models.DestinationWriteTune, error` |
| Checkpoint | `checkpoint` | pipeline's `checkpoint` | `Checkpoint` | `*models.CheckpointProps` | `*models.CheckpointTune, error` |
| Backlog | `backlog` | pipeline's `backlog` | `Backlog` | `*models.BacklogProps` | `*models.BacklogTune, error` |
| Terminate | `terminate` | pipeline's `terminate` | `TerminateRule` | `*models.TerminateRuleProps` | `*models.TerminateRuleTune, error` |
| Setup fixture | `fixture`, type `1` | flow's `setupFixture` | `Setup` | `*models.FixtureProps` | `error` |
| Teardown fixture | `fixture`, type `2` | flow's `teardownFixture` | `Teardown` | `*models.FixtureProps` | `error` |
| Pipeline orchestrator | `orchestrator`, type `2` | flow's `orchestrator` | `PipelineOrchestrator` | `*models.PipelineOrchestratorProps` | `[]models.PipelineOrchestratorTune, error` |
| Flow orchestrator | `orchestrator`, type `1` | collection's `orchestrator` | `FlowOrchestrator` | `*models.FlowOrchestratorProps` | `[]models.FlowOrchestratorTune, error` |
| Machine orchestrator (distributed runs) | `orchestrator`, type `3` | a distributed run's plan, not a static definition | `MachineOrchestrator` | `*models.MachineOrchestratorProps` | `[]models.MachineOrchestratorTune, error` |

How these PIDs sit in a flow and a collection's own definition, and the full worked example wiring every one of them into one pipeline, are in [client-folder.md](client-folder.md#wiring-hooks-into-a-flow-and-a-collection). Every hook except the source connector entity (or the capture method that replaces its query mode) is optional.

## How a pipeline runs

The order in which things happen decides what a hook sees and when it runs.

1. **Request validation** (at submit time). A problem with any pipeline rejects the whole run before anything starts.
2. **Per flow:** the flow orchestrator and pipeline orchestrator are called, replicas are created, and `SetupFixture` runs before the flow's pipelines.
3. **Per pipeline, at start:** the source and destination connections are opened. (Every hook of the pipeline was already compiled earlier, as part of building the generated project — see [client-folder.md](client-folder.md) — so a hook that doesn't compile, is missing its entry function, or has the wrong signature fails the **build**, before any run starts, not a running pipeline.)
4. **`TerminateRule` and `DestinationWriteRule` are called once**, before the read starts, to obtain their tune. Their `CheckInterval` then drives a timer (see the sections below).
5. **The read hook is called once** (`GenerateQuery` or the capture mode's hook) and the source starts producing records.
6. **For every source record**, in order: the transform chain runs, then every record it produced goes to the destination.
   - A transform error, or a panic, **fails just the one record** the step was handling: the backlog hook runs with stage `FailureStageTransform` and the pipeline carries on — siblings already produced, and other source records, are unaffected.
   - A transform that returns `nil` or an empty slice **drops** the record silently.
   - Each record that survives is written, in order. A database destination buffers records and writes them when the batch size (`RecordsPerBatch`) is reached; the **agent destination** (a flow without `destination`) emits the row immediately, so every record is a batch of one.
   - Records the destination **committed** go to the source's commit hook (this is where Kafka offsets, RabbitMQ and Redis stream acknowledgements happen, exactly as in a legacy pipeline) and then to the **checkpoint** hook.
   - Records the destination **rejected** go to the backlog hook with stage `FailureStageDestination`.
7. **The termination timer** fires every `CheckInterval`; when the rule's condition holds the pipeline stops with end reason `terminated`.
8. **At the end of the read** the destination is flushed once more, and the last batch goes through backlog, commit and checkpoint like any other.
9. **`TeardownFixture` runs** after the flow's pipelines, even if the setup failed.

A pipeline's end reason is `success`, `failure`, `terminated` or `cancelled` ([protocol.md](protocol.md#flow_done)). A checkpoint or backlog hook that returns `ActionStop` ends the read early with end reason `success` (verified: stopping at the first checkpoint of a 10-row read gave `rows: 1`, `endReason: success`).

## Rules for every hook

- **One source, one entry function.** A hook is a single Go source. It cannot import another hook, and — confirmed live — it cannot import `etlfunnel/execution/client/userlibraries` either (`could not import ...: no required module provides package`). Put helper functions and constants in the same source, next to the entry function; a `user_library` entity's helpers have to be copied in, the same as any other hook's.
- **The package name is not free.** It is dictated by the entity and checked when you save: `client_transformer_<pid>`, `client_checkpoint_<pid>`, and so on — see [client-folder.md](client-folder.md#package-names-and-entry-functions) for the exact name of every kind. Saving the wrong one fails immediately with `package must be "..." for this entity`.
- **Return values.** The tune or record is a pointer. Returning `nil, nil` is meaningful only where stated below: for a transform it drops the record, for a checkpoint or backlog it means "continue", and for `TerminateRule` and `DestinationWriteRule` it is an error (`EF-E502`, `EF-E503`).
- **Errors and panics.** An error return is handled as described for each hook. A **panic is turned into an error** whose detail starts with `hook panic:`; it never takes the engine down.
- **State.** Unverified against the current build (written for the removed interpreter, where each pipeline got a fresh instance): package-level variables likely persist across every call to a given hook for the life of one run's process, including across different pipelines if they happen to share the same entity PID, since a hook's package is now loaded once into a normal compiled binary rather than re-instantiated per pipeline. Until this is re-confirmed, keep state in the auxiliary connection or a file rather than relying on a package-level variable, exactly as the rest of this page already recommends. Hooks of one pipeline run one at a time on that pipeline's goroutine; a hook that starts goroutines of its own has to synchronise them (`sync` works).
- **Hooks are not sandboxed.** They can read files, open network connections and use any connection the flow holds. See the safety notes in [README.md](README.md#safety-read-this-before-pointing-it-at-anything-real).
- **Idempotence.** Destination, checkpoint and backlog hooks run once per batch; write them so that a repeat is harmless.
- **The auxiliary connection.** Hooks that receive `AuxiliaryDBConnMap` get the flow's `auxiliary` connection there, under the name it was registered with ([concepts.md](concepts.md#auxiliary-connection-optional)). Turn a connection into a driver client with the `cast` helper of its type ([models.md](models.md#package-cast)).

## Transform

```go
func Transformer(p *models.TransformerProps) ([]*models.Record, error)
```

| Input field | Meaning |
|---|---|
| `p.Record` | The record. `Record.Data` (`map[string]any`) is what the connector read; `Record.Meta` is connector bookkeeping (`_kafka_offset`, `_pg_wal_lsn`, ... see [Record.Meta keys](models.md#recordmeta-keys)) and is delivered to the client with `features.meta`. `OutcomeError` and `OutcomeStatus` are set by the engine after the stage and are not for a transformer to read or write. |
| `p.State` | The [pipeline state](#the-pipeline-state-and-logger). |
| `p.AuxiliaryDBConnMap` | The auxiliary connection. |

It runs once per record, after the read and before the write: one input record, zero or more output records — the common case is a one-element slice (changed in place, or a new `&models.Record{Data: ..., Meta: p.Record.Meta}`), but a transform can also split one record into several (splitting a composite record, flattening a nested array already present in the data) or drop it.

- **Return the output records** (a one-element slice to keep the record as-is or changed; more to split it; copy `p.Record.Meta` onto every output that should resume together with its siblings — see below) to keep them. Keep `Meta` when a new record is built from scratch, or the position is lost.
- **Return `nil` or an empty slice** to drop the record entirely. A dropped record is counted nowhere except in the gap between `rowsRead` and `rows`.
- **Return an error** (or panic) to fail **just that one input record**: `EF-E401` is raised with the error text in `detail`, `rowsFailed` counts it, the record goes to the backlog hook with stage `FailureStageTransform`, and the pipeline carries on. Siblings this same invocation already produced, and other source records, are unaffected — there is no shared fate across a split. Because an error event was raised, the pipeline ends `failure`.
- **An array of sources** composes as a flat-map: each step's outputs — however many — each feed forward into the next step independently, so a chain can expand (or drop/fail a record) at any position, not only the last step.
- **`models.MetaTransformIndex`** is stamped by the engine itself on every surviving output record: its 0-based position among that one invocation's output, reset to 0 each time. It is merged in without disturbing any other key already on that record's `Meta` — including whatever the hook itself copied forward from `p.Record.Meta` — which is how a checkpoint hook recovers "which source record, which position within its output" after a resume. Resuming re-reads the source record and re-runs the transform, which must be deterministic to regenerate the same output; there is no per-output resume position.
- The values in `Data` have the Go types in [Values in `Record.Data`](#values-in-recorddata); a type assertion that does not match panics, which fails that one record. Check with `v, ok := x.(int32)`.

```go
func Transformer(p *models.TransformerProps) ([]*models.Record, error) {
	p.Record.Data["name"] = strings.ToUpper(fmt.Sprint(p.Record.Data["name"]))
	return []*models.Record{p.Record}, nil
}
```

Splitting one record into several:

```go
func Transformer(p *models.TransformerProps) ([]*models.Record, error) {
	items, _ := p.Record.Data["items"].([]any)
	out := make([]*models.Record, 0, len(items))
	for _, item := range items {
		out = append(out, &models.Record{Data: map[string]any{"item": item}, Meta: p.Record.Meta})
	}
	return out, nil
}
```

## Destination write rule

```go
func DestinationWriteRule(p *models.DestinationWriteProps) (*models.DestinationWriteTune, error)
```

Called **once**, before the read starts. It tunes how records are batched for a database destination.

| Tune field | Meaning |
|---|---|
| `RecordsPerBatch` | The batch size. A value of 0 or less leaves the default, which is **1** (every record is written alone). |
| `CheckInterval` | How often `UserDefinedCheckFunc` runs. Zero means **1 second**. |
| `UserDefinedCheckFunc` | Optional, `func(*models.CustomDestinationWriteCheckProps) (*models.DestinationWriteActionTune, error)`. Called on every interval with `TotalMessages` (records read so far), `SinceLastMessage` (time since the last record), `State`, `Logger` and `AuxiliaryDBConnMap`. Return `&models.DestinationWriteActionTune{NewBatchSize: &n}` to change the batch size; `nil` or a nil `NewBatchSize` changes nothing. An error is logged and ignored. |

`DestinationWriteProps` carries `State`, `Logger` and `AuxiliaryDBConnMap`.

- Returning `nil, nil` fails the pipeline with `EF-E503` ("failed to register batch tune"); returning an error does the same. Return a tune, even an empty one.
- Without a destination (the agent destination) every record is committed on its own, so the batch size has no effect there; the rule matters when the flow has a `destination`.

```go
func DestinationWriteRule(p *models.DestinationWriteProps) (*models.DestinationWriteTune, error) {
	return &models.DestinationWriteTune{RecordsPerBatch: 200, CheckInterval: 30 * time.Second}, nil
}
```

## Checkpoint

```go
func Checkpoint(p *models.CheckpointProps) (*models.CheckpointTune, error)
```

Runs after each batch the destination committed, and once more after the final flush. `p.Records` are the committed records, `p.State` the pipeline state and `p.AuxiliaryDBConnMap` the auxiliary connection. With the agent destination every row is its own batch, so it runs once per row. It is the place to remember how far the run got: read the position from `Record.Meta` or `Record.Data` and write it through the auxiliary connection.

- Return `&models.CheckpointTune{Action: models.ActionContinue}` to carry on, or `models.ActionStop` to stop the read. `nil, nil` means continue. Stopping ends the pipeline `success` with the rows committed so far.
- An error is logged as `EF-E204`, which also ends the pipeline `failure` (an error event was raised). If the hook returned a non-nil tune together with the error, that tune's `Action` is applied; otherwise the pipeline continues. An error that the source classifies as a connection error stops the pipeline.
- A checkpoint is metered at most once a minute (`models.CheckpointMetricInterval`); that only limits the metric line, not the calls.

## Backlog

```go
func Backlog(p *models.BacklogProps) (*models.BacklogTune, error)
```

Runs when records could not be transformed or could not be written.

| Input field | Meaning |
|---|---|
| `p.Records` | The failed records. For a transform failure it is the single record; for a destination failure it is the rejected batch. |
| `p.FailureStage` | `models.FailureStageTransform` or `models.FailureStageDestination` (`FailureStageNone` is the zero value and is never passed). `p.FailureStage.String()` gives the name. |
| each `Record` | `OutcomeError` is the error that failed it and `OutcomeStatus` is `RecordResultFailed` or `RecordResultNotAttempted` (the batch aborted before the row was reached); see [Per-record write results](models.md#per-record-write-results). |
| `p.State`, `p.AuxiliaryDBConnMap` | As elsewhere. |

- Return `models.ActionContinue` to carry on; the records then count in `rowsBacklog`. `ActionStop` ends the read (the pipeline ends `failure` when the records came from a transform error, since that already raised `EF-E401`); those records are not counted as backlog. `nil, nil` means continue.
- An error is logged as `EF-E203` and, like any error event, makes the pipeline end `failure`; the records are not counted in `rowsBacklog`. A non-nil tune returned with the error still decides the action.
- Without a backlog hook, transform failures are only counted in `rowsFailed` and rejected destination rows only in `rowsRejected`; both are dropped.

## Terminate

```go
func TerminateRule(p *models.TerminateRuleProps) (*models.TerminateRuleTune, error)
```

Stops a pipeline early without it being a failure. Called **once**, before the read starts; the tune is then checked on a timer.

| Tune field | Meaning |
|---|---|
| `MaxRecords` (`*uint64`) | Stop when this many records have been read. |
| `IdleTimeout` (`*time.Duration`) | Stop when no record arrived for this long (measured from the pipeline start until the first record). |
| `MaxPipelineTime` (`*time.Duration`) | Stop when the pipeline has run this long. |
| `CheckInterval` | How often the conditions are checked. Zero means **1 second**. |
| `UserDefinedCheckFunc` | Optional, `func(*models.CustomTerminateRuleCheckProps) (*models.TerminateRuleActionTune, error)`. Called on the same interval, after the three built-in conditions, with `State`, `LastMessageAt`, `StartTime`, `TotalMessages` and `AuxiliaryDBConnMap`. Return `&models.TerminateRuleActionTune{Action: models.ActionStop, RuleName: "...", Reason: "..."}` to stop. An error is logged (`EF-E402`) and the check is skipped. |

The conditions are checked in the order `MaxRecords`, `IdleTimeout`, `MaxPipelineTime`, then the custom function. Because the check runs on the interval, **more records than `MaxRecords` can get through** before the pipeline stops; use a small `CheckInterval` (the examples use 50 ms) when the count matters. A pipeline stopped this way ends `terminated` and the rows already written are kept. The source is given 3 seconds to stop after the rule fires.

`TerminateRuleProps` carries `State` and `AuxiliaryDBConnMap`. Returning `nil, nil` or an error fails the pipeline with `EF-E502`.

```go
func TerminateRule(p *models.TerminateRuleProps) (*models.TerminateRuleTune, error) {
	max := uint64(1000)
	return &models.TerminateRuleTune{MaxRecords: &max, CheckInterval: 50 * time.Millisecond}, nil
}
```

A change-capture read never ends by itself, so it needs this hook, `cancel`, or the end of input ([connectors.md](connectors.md)).

## Fixtures

```go
func Setup(p *models.FixtureProps) error
func Teardown(p *models.FixtureProps) error
```

Two separate `fixture` entities (type `1` setup, type `2` teardown), set as the flow's `setupFixture` and `teardownFixture`. `Setup` runs before the flow's pipelines and `Teardown` after them, and the teardown runs even when the setup failed. An error from the teardown makes the run `completed_with_errors` (the data was already written), not `failed`.

| `FixtureProps` field | Meaning |
|---|---|
| `SourceDBConn`, `DestDBConn` | The flow's source and destination connections (`IDatabaseConnInfo`). For a flow without `destination`, `DestDBConn` is the agent destination (its dynamic type is the engine's agent destination, which no `cast` helper accepts). |
| `AuxiliaryDBConnMap` | The auxiliary connection. |
| `FlowName` | The flow's name (a replica's own name, if it is one). |
| `FlowReplicaProps` | The flow's props as a map, including its `hooks`. |

Turn a connection into the driver's client with the `cast` helper of its type. A fixture can, for instance, create the destination table the pipelines then write into:

```go
package client_fixture_21

import (
	"etlfunnel/execution/models"
	cast "etlfunnel/execution/cast/maria"
)

func Setup(p *models.FixtureProps) error {
	conn, err := cast.CastAsMariaConnection(p.DestDBConn)
	if err != nil {
		return err
	}
	res, err := conn.Client.Execute("CREATE TABLE sales_copy (id BIGINT, name VARCHAR(50))")
	if err != nil {
		return err
	}
	res.Close()
	return nil
}
```

## Orchestrators

An orchestrator replaces a flow or a pipeline with replicas. One `orchestrator` entity kind covers three roles, picked by the entity's `type`: `1` is a flow orchestrator (wired as a **collection's** own `orchestrator`), `2` is a pipeline orchestrator (wired as a **flow's** `orchestrator`), and `3` is a machine orchestrator, covered on its own just below.

```go
func FlowOrchestrator(o *models.FlowOrchestratorProps) ([]models.FlowOrchestratorTune, error)
func PipelineOrchestrator(o *models.PipelineOrchestratorProps) ([]models.PipelineOrchestratorTune, error)
```

| Input | Fields |
|---|---|
| `FlowOrchestratorProps` | `Flows []FlowOrchestratorItemProps`: each has `Name`, `SourceDBConn`, `DestDBConn`, `AuxiliaryDBConnMap`. |
| `PipelineOrchestratorProps` | `Pipelines []PipelineOrchestratorItemProps` (each has `Name`, `EntityBaseName`, `SourceDBConn`, `DestDBConn`, `AuxiliaryDBConnMap`), `FlowName`, `FlowReplicaProps`. |

A tune is `{ParentName, ReplicaName, ReplicaProps}`: `ParentName` names the flow or pipeline being replicated, `ReplicaName` is the new name, and `ReplicaProps` (optional) replaces the replica's props.

- **The orchestrator is called again after every round.** It must return nothing to stop, otherwise it replicates forever. Whether a package-level variable reliably counts rounds is part of the state caveat above (unverified against the current build) — deciding from the names (for example skip names that already look like replicas) works regardless of that.
- **A replica inherits its parent's props** (its hooks, so it reads and writes like the parent). Give `ReplicaProps` to replace them with props of your own.
- A flow the flow orchestrator does not return never runs and is reported `failure`; see [protocol.md](protocol.md#replicas).

```go
package client_orchestrator_11

import "etlfunnel/execution/models"

var round int

func FlowOrchestrator(o *models.FlowOrchestratorProps) ([]models.FlowOrchestratorTune, error) {
	round++
	if round > 1 {
		return nil, nil
	}
	var out []models.FlowOrchestratorTune
	for _, f := range o.Flows {
		out = append(out,
			models.FlowOrchestratorTune{ParentName: f.Name, ReplicaName: f.Name + "_a"},
			models.FlowOrchestratorTune{ParentName: f.Name, ReplicaName: f.Name + "_b"})
	}
	return out, nil
}
```

### Machine orchestrator (distributed runs)

```go
func MachineOrchestrator(o *models.MachineOrchestratorProps) ([]models.MachineOrchestratorTune, error)
```

The tenth hook, and the odd one out: it is not part of a flow or collection's static definition at all. It belongs to a distributed run's plan, called once before the run starts to split it across `o.Machines` machines (`o.Runners`, `o.Flows`, `o.RunID` describe what is being split). Each `MachineOrchestratorTune.Machine` names one machine, with `Props` and `Notes` for it; the machine's own `FixtureProps`/orchestrator `Props` later see that portion through `Machine *MachinePartition` (`Index`, `Count`, `RunID`, and the `Props` this hook returned for it).

```go
func MachineOrchestrator(o *models.MachineOrchestratorProps) ([]models.MachineOrchestratorTune, error) {
	var out []models.MachineOrchestratorTune
	for i := 0; i < o.Machines; i++ {
		out = append(out, models.MachineOrchestratorTune{Machine: i})
	}
	return out, nil
}
```

## The pipeline state and logger

Every hook except the fixtures receives `State`, a `models.IPipelineRuntimeState`:

| Method | Returns |
|---|---|
| `GetName()` | The pipeline's name (a replica's own name). |
| `GetFlowName()` | The flow's name. |
| `GetReplicaProps()` | The pipeline's props as a map, including its `hooks`. |
| `GetDestinationWriteBatchSize()` | The batch size in force right now. |
| `GetLogger()` | A `models.ILoggerContract` with `Info`, `Error`, `Warn`, `Debug` (and `DPanic`, `Panic`, `Fatal`; do not use the last three), each taking a message and `zap.Field` values. |

The destination write hooks also get the logger directly as `p.Logger`. Log lines reach the client only with `features.logs.run` true ([protocol.md](protocol.md)).

```go
import "go.uber.org/zap"

func Checkpoint(p *models.CheckpointProps) (*models.CheckpointTune, error) {
	p.State.GetLogger().Info("batch committed", zap.Int("records", len(p.Records)))
	return &models.CheckpointTune{Action: models.ActionContinue}, nil
}
```

## Writing Go that runs in a hook

A hook is compiled normally as part of the `etlfunnel/execution` module — there is no interpreter, no restricted Go-version subset, and no list of unsupported language features. (An earlier version of this page described such a list — `for i := range 3`, `min`/`max`/`clear`, the `maps` package, most of `slices`, and others, all said not to work — none of that applies: it described the removed yaegi interpreter, not this build system.) Write ordinary Go; the one thing enforced beyond the compiler is the exact `package` name the entity requires ([client-folder.md](client-folder.md#package-names-and-entry-functions)).

Saving a hook's code runs `gopls` against it immediately and reports a real compiler diagnostic at the position in your source — for example `p.Records undefined (type *models.DestinationWriteProps has no field or method Records)`, or `package must be "client_transformer_16" for this entity (found "hook")`. An import outside what's listed in [Packages a hook can import](#packages-a-hook-can-import) fails the same way, for example `could not import etlfunnel/execution/client/userlibraries (no required module provides package ...)`. `gopls` checks the file in isolation, though: it does not know whether the entity's required entry function (`Transformer`, `Checkpoint`, ...) is present, missing, or misnamed — that is only caught later, when the generated project is actually built.

## Values in `Record.Data`

These are the Go types a hook sees (checked with `fmt.Sprintf("%T", v)` on a row from each connector). They are not the JSON shapes the client receives; for those see [connectors.md](connectors.md#value-mapping-cheat-sheet). A column that is `NULL` is `nil`.

**PostgreSQL (pgx)**

| Column type | Go type |
|---|---|
| `smallint` | `int16` |
| `integer` | `int32` |
| `bigint` | `int64` |
| `real` | `float32` |
| `double precision` | `float64` |
| `numeric` | `pgtype.Numeric` (`n.Float64Value()` gives a `pgtype.Float8` with `.Float64` and `.Valid`) |
| `text`, `varchar`, `char`, `money` | `string` |
| `boolean` | `bool` |
| `date`, `timestamp`, `timestamptz` | `time.Time` |
| `time` | `pgtype.Time` |
| `interval` | `pgtype.Interval` |
| `uuid` | `[16]uint8` |
| `json`, `jsonb` | `map[string]interface{}` (or `[]interface{}`, `string`, `float64`, `bool` for other JSON values) |
| `bytea` | `[]uint8` |
| arrays | `[]interface{}` |
| `inet` | `netip.Prefix` |

**MySQL and MariaDB** (identical)

| Column type | Go type |
|---|---|
| `tinyint`, `smallint`, `int`, `bigint` | `int64` |
| `bigint unsigned` | `uint64` |
| `float`, `double` | `float64` |
| `decimal` | `string` |
| `char`, `varchar`, `text`, `enum`, `set`, `json` | `string` |
| `date`, `datetime`, `timestamp`, `time` | `string` (`2026-01-02`, `2026-01-02 03:04:05`, `03:04:05`) |
| `year`, `bit` | `uint64` |
| `blob`, `binary` | `[]uint8` |

**SQL Server**

| Column type | Go type |
|---|---|
| `tinyint`, `smallint`, `int`, `bigint` | `int64` |
| `real`, `float` | `float64` |
| `decimal`, `money` | `string` |
| `char`, `varchar`, `nvarchar`, `xml`, `uniqueidentifier`, `time` | `string` |
| `bit` | `bool` |
| `date`, `datetime`, `datetime2`, `datetimeoffset` | `time.Time` |
| `varbinary` | `[]uint8` |

**Oracle** (column names come back upper case)

| Column type | Go type |
|---|---|
| `NUMBER`, `NUMBER(p,s)`, `FLOAT` | `godror.Number` (a string type: use `fmt.Sprint(v)` then `strconv.ParseFloat`) |
| `NUMBER(p)` with no scale | `int64` |
| `BINARY_DOUBLE` | `float64` |
| `VARCHAR2`, `CHAR`, `CLOB` | `string` |
| `DATE`, `TIMESTAMP`, `TIMESTAMP WITH TIME ZONE` | `time.Time` |
| `RAW`, `BLOB` | `[]uint8` |

**MongoDB** (`go.mongodb.org/mongo-driver/v2/bson` types)

| BSON type | Go type |
|---|---|
| `ObjectId` | `bson.ObjectID` |
| string, bool, double | `string`, `bool`, `float64` |
| int32, int64 | `int32`, `int64` |
| date | `bson.DateTime` |
| decimal128 | `bson.Decimal128` |
| binary | `bson.Binary` |
| timestamp | `bson.Timestamp` |
| regex | `bson.Regex` |
| sub-document | `bson.D` |
| array | `bson.A` |

**Other connectors** (the default row shape of [connectors.md](connectors.md))

| Connector | Fields and Go types |
|---|---|
| Redis (keys) | `key`, `dataType`, `value` are `string`; `ttlSeconds` is `float64` |
| Kafka | `topic`, `key` are `string`; `partition` is `int32`; `offset` is `int64`; `headers` is `map[string]string`; `value` is `string` (a payload that is valid JSON arrives decoded: a `map[string]interface{}`, `float64`, `bool` or `[]interface{}`) |
| RabbitMQ | `body`, `contentType`, `exchange`, `routingKey` are `string`; `headers` is `map[string]interface{}` |
| Elasticsearch | `_id` is `string`; the document's fields are decoded JSON (numbers `float64`, objects `map[string]interface{}`) |
| Cassandra | `bigint` is `int64`, `text` is `string`; other CQL types have the type `gocql` maps them to |
| REST API, JSON files | decoded JSON: numbers `float64`, strings `string`, objects `map[string]interface{}`, arrays `[]interface{}` |
| CSV, Excel, fixed-width | every value is a `string`, including numbers |
| Parquet, Avro | the column's type: integers `int64`, strings `string` |

Snowflake is not covered here.

A conversion helper that handles the numeric types above (copy it into the hook, it needs `fmt`, `strconv` and `github.com/jackc/pgx/v5/pgtype`):

```go
func toFloat(v any) (float64, bool) {
	switch n := v.(type) {
	case nil:
		return 0, false
	case int:
		return float64(n), true
	case int16:
		return float64(n), true
	case int32:
		return float64(n), true
	case int64:
		return float64(n), true
	case uint64:
		return float64(n), true
	case float32:
		return float64(n), true
	case float64:
		return n, true
	case pgtype.Numeric:
		f, err := n.Float64Value()
		return f.Float64, err == nil && f.Valid
	default:
		f, err := strconv.ParseFloat(fmt.Sprint(n), 64)
		return f, err == nil
	}
}
```

## Packages a hook can import

A hook is compiled as part of the `etlfunnel/execution` module, so it can import the full standard library and anything that module already vendors — there is no allowlist in the interpreter sense. Confirmed useful ones:

- `etlfunnel/execution/models` (every exported declaration, [models.md](models.md)) and `etlfunnel/execution/cast/<name>` for each connector ([models.md](models.md#package-cast)).
- `go.uber.org/zap`.
- Drivers, to use a client a `cast` helper returns: `github.com/jackc/pgx/v5` (with `pgconn` and `pgtype`), `github.com/go-mysql-org/go-mysql/client` and `.../mysql`, `go.mongodb.org/mongo-driver/v2/mongo`, `.../bson` and `.../mongo/options`, `github.com/gocql/gocql`, `github.com/redis/go-redis/v9`, `github.com/IBM/sarama`, `github.com/rabbitmq/amqp091-go`, `github.com/elastic/go-elasticsearch/v8` (with `esapi`), `github.com/qdrant/go-client/qdrant`.

Confirmed **not** available, despite being part of the same product: `etlfunnel/execution/client/userlibraries` — see [User libraries](client-folder.md#user-libraries). A package the `etlfunnel/execution` module does not already require (an arbitrary `github.com/...` module) fails with a plain Go `BrokenImport` diagnostic, not a special error code.

## Error codes a hook can cause

| Code | Stage | When |
|---|---|---|
| `EF-E664` | `hook_load` | **Dead code, confirmed.** The constant is still declared in `errorcodes/public.go`, but the `adhoc/` package it belonged to was deleted along with the rest of the ad-hoc/yaegi mechanism on 2026-12-03, and a repo-wide search turns up zero emission sites left anywhere in the engine. A hook that fails to compile today fails the **build** of the generated project (see [client-folder.md](client-folder.md)), not a running pipeline, and carries no EF code — it's an ordinary Go build error. Don't expect to see this code in a current log. |
| `EF-E101` | `source` | The read hook returned an error or panicked (`detail` is the error, or `hook panic: ...`), or returned options without the required field (for example an empty `Query`). Some connectors also raise their own code first (for SQL: `EF-E638` for PostgreSQL). |
| `EF-E401` | none | A transform returned an error or panicked; one error per record. |
| `EF-E402` | none | A terminate rule's `UserDefinedCheckFunc` returned an error. |
| `EF-E203` | none | The backlog hook returned an error. |
| `EF-E204` | none | The checkpoint hook returned an error (or panicked). The pipeline stops at the first one and ends `failure`: a checkpoint that cannot be saved means a restart would replay data that was already written. |
| `EF-E520` | none | `SetupFixture` or `TeardownFixture` returned an error or panicked; `detail` is the error. A failed setup ends the flow `failure`. A failed teardown runs after the data was written, so the run ends `completed_with_errors` instead. |
| `EF-E502` | `init` | `TerminateRule` returned an error or no tune. |
| `EF-E503` | `init` | `DestinationWriteRule` returned an error or no tune. |

Codes without a stage arrive as `error` events taken from the engine's log lines, next to the typed one when there is one ([protocol.md](protocol.md#flow_done)). The full list is in `EF_CODES.md`, shipped next to these files.

## How a hook is written and wired up

The entity kinds, their package names and entry functions, what a hook can import, and a complete worked example covering every hook kind are in [client-folder.md](client-folder.md).
