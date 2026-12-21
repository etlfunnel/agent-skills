# How a hook is written and wired up

There is no request that carries hook source as a JSON string, and no interpreter compiling it at run time. A hook is **plain Go source stored per-entity** in the studio (keyed by a PID), type-checked with `gopls` when you save it, and woven by codegen into a generated project that is built and run normally. A flow or pipeline wires a hook in by referencing its **PID** — never its source.

(An earlier version of this page, and of [hooks.md](hooks.md) and [examples.md](examples.md), described a different, JSON-request mechanism — "props.hooks.sourceQuery" strings interpreted at run time by an embedded Go interpreter, yaegi, via a standalone tool called `dfshell`. That tool, and the interpreter path, were removed from the engine on 2026-12-03. Everything on this page was verified directly against the current engine and studio source, and against a live studio instance, in December 2026.)

## Contents

- [The entity kinds](#the-entity-kinds)
- [Package names and entry functions](#package-names-and-entry-functions)
- [What a hook can import](#what-a-hook-can-import)
- [Wiring hooks into a flow and a collection](#wiring-hooks-into-a-flow-and-a-collection)
- [The generated `client/` folder](#the-generated-client-folder)
- [A complete worked example](#a-complete-worked-example)
- [Connector entity hooks (source and destination)](#connector-entity-hooks-source-and-destination)
- [User libraries](#user-libraries)

## The entity kinds

Every kind of hook is one row in a per-workspace table, with Go source in its `code` column. This is the complete, current list (`kinds/kinds.go`, the one registry; `check_hook_code`'s `entityType` enum matches it):

| Kind (API `entityType`) | Table | Has a `type`/sub-kind? | What it is |
|---|---|---|---|
| `transformer` | `transformer` | no | One step of a pipeline's transform chain |
| `checkpoint` | `save_checkpoint` | no | A pipeline's checkpoint hook |
| `backlog` | `incident_backlog` | no | A pipeline's backlog hook |
| `terminate` | `terminate_rule` | no | A pipeline's termination rule |
| `sink_write` | `sink_write_rule` | no | A pipeline's destination-write rule (generated package and function are both named "destinationwrite"/`DestinationWriteRule` — the API and UI call the entity "sink write") |
| `fixture` | `fixture` | yes: `1` setup, `2` teardown | A flow's setup or teardown fixture |
| `orchestrator` | `orchestrator` | yes: `1` flow, `2` pipeline, `3` machine | A flow orchestrator, a pipeline orchestrator, or (distributed runs only) a machine orchestrator |
| `connector_entity` | `connector_entity` | no (varies by connector) | A connector's source or destination hook, nested under its connector |
| `user_library` | `user_library` | no | Shared Go source — see [User libraries](#user-libraries) |

A fixture or orchestrator's sub-kind is its `type` integer, set at creation and never `0` (the API rejects `type: 0` as missing). `1`/`2` for a fixture are `LU_FIXTURE_SETUP_TYPE`/`LU_FIXTURE_TEARDOWN_TYPE`; `1`/`2`/`3` for an orchestrator are `LU_ORCHESTRATOR_FLOW_TYPE`/`_PIPELINE_TYPE`/`_MACHINE_TYPE` (`luenum/fixture_enum.go`, `luenum/orchestrator_enum.go`).

## Package names and entry functions

When you save a hook's code (or call `check_hook_code` to check it first), the engine enforces two things: the file's `package` clause must be an exact, deterministic name, and codegen later calls one exact function name in that package. Both are confirmed directly — the package-name error ("package must be \"...\" for this entity") comes back live when you get it wrong, and the function name comes from the Go template codegen fills in (`template/pipeline_template.tmpl`, `template/fixture_template.tmpl`, `template/orchestration_template.tmpl`):

| Kind | Package name | Entry function | Signature |
|---|---|---|---|
| `transformer` | `client_transformer_<pid>` | `Transformer` | `func Transformer(p *models.TransformerProps) ([]*models.Record, error)` |
| `checkpoint` | `client_checkpoint_<pid>` | `Checkpoint` | `func Checkpoint(p *models.CheckpointProps) (*models.CheckpointTune, error)` |
| `backlog` | `client_backlog_<pid>` | `Backlog` | `func Backlog(p *models.BacklogProps) (*models.BacklogTune, error)` |
| `terminate` | `client_terminate_<pid>` | `TerminateRule` | `func TerminateRule(p *models.TerminateRuleProps) (*models.TerminateRuleTune, error)` |
| `sink_write` | `client_destinationwrite_<pid>` | `DestinationWriteRule` | `func DestinationWriteRule(p *models.DestinationWriteProps) (*models.DestinationWriteTune, error)` |
| `fixture`, type `1` (setup) | `client_fixture_<pid>` | `Setup` | `func Setup(p *models.FixtureProps) error` |
| `fixture`, type `2` (teardown) | `client_fixture_<pid>` | `Teardown` | `func Teardown(p *models.FixtureProps) error` |
| `orchestrator`, type `1` (flow) | `client_orchestrator_<pid>` | `FlowOrchestrator` | `func FlowOrchestrator(o *models.FlowOrchestratorProps) ([]models.FlowOrchestratorTune, error)` |
| `orchestrator`, type `2` (pipeline) | `client_orchestrator_<pid>` | `PipelineOrchestrator` | `func PipelineOrchestrator(o *models.PipelineOrchestratorProps) ([]models.PipelineOrchestratorTune, error)` |
| `orchestrator`, type `3` (machine) | `client_orchestrator_<pid>` | `MachineOrchestrator` | `func MachineOrchestrator(o *models.MachineOrchestratorProps) ([]models.MachineOrchestratorTune, error)` |
| `connector_entity` | `client_connector_<connectorPid>_iso_entity_<pid>` | varies by connector — see [Connector entity hooks](#connector-entity-hooks-source-and-destination) | a method on a `type IUseConnector struct{}` you declare |
| `user_library` | `client_userlibrary` (one shared package per workspace, **not** suffixed by PID) | none required | any helper names |

These **ten** entry functions — `Transformer`, `Checkpoint`, `Backlog`, `TerminateRule`, `DestinationWriteRule`, `Setup`, `Teardown`, `FlowOrchestrator`, `PipelineOrchestrator`, `MachineOrchestrator` — are every hook a pipeline, flow or collection can carry, aside from the per-connector `connector_entity` methods. The field types each receives and returns (`TransformerProps`, `CheckpointTune`, ...) are in [models.md](models.md) and did not change with the removal above — `models.md` is generated straight from the engine's `models` package, not hand-written.

A mismatch is caught immediately: an empty file saved as `checkpoint` PID 1 with `package hook` (instead of `package client_checkpoint_1`) comes back as `package must be "client_checkpoint_1" for this entity (found "hook")`. A package name that's merely well-formed Go compiles fine — `gopls` doesn't check that the entry function exists; a missing or misnamed one fails later, when the generated project is actually built (not at save time).

## What a hook can import

A hook's code is a plain Go file compiled as part of the `etlfunnel/execution` module (confirmed: that is the engine's own `go.mod` module path, and it is also the import path every hook uses for `models` and `cast`). There is **no yaegi allowlist, no restricted Go-version subset, and none of the "doesn't work in the interpreter" gotchas** an earlier version of this page described (range over an integer, the `maps`/`slices` packages, `min`/`max`/`clear`, and so on) — those applied only to the removed interpreter and do not apply here. A hook can use:

- The full standard library.
- `etlfunnel/execution/models` and `etlfunnel/execution/cast/<name>` (every exported declaration — [models.md](models.md)).
- Any package already vendored by the `etlfunnel/execution` module — this includes `go.uber.org/zap` and the connector drivers `pgx`, `go-mysql`, the Mongo driver, `gocql`, `go-redis`, `sarama` (Kafka), `amqp091-go` (RabbitMQ), `go-elasticsearch`, and more (see `etlfunnel-execution/vendor/` if you need to check one).

What a hook currently **cannot** do: import another hook, or import `etlfunnel/execution/client/userlibraries` — see [User libraries](#user-libraries), confirmed live below.

## Wiring hooks into a flow and a collection

A pipeline, flow and collection reference hooks by PID, in this shape (from the studio's own `update_flow_definition` and `create_collection`/`update_collection_definition` request bodies):

```json
{
  "primarySource": {"pid": 1},
  "destination": {"pid": 2},
  "auxiliaryHub": {"name": "aux", "typePid": 6},
  "orchestrator": {"pid": 11},
  "setupFixture": {"pid": 21},
  "teardownFixture": {"pid": 22},
  "pipelines": [{
    "name": "p",
    "sourceIsolationEntity": {"pid": 101},
    "destinationIsolationEntity": {"pid": 102},
    "transformers": [{"pid": 31}, {"pid": 32}],
    "checkpoint": {"pid": 41},
    "backlog": {"pid": 42},
    "terminate": {"pid": 43},
    "destinationWrite": {"pid": 44}
  }]
}
```

A flow's `orchestrator` is its **pipeline** orchestrator (type `2`); a collection's own `orchestrator` (in `create_collection`/`update_collection_definition`) is the **flow** orchestrator (type `1`). A machine orchestrator (type `3`) is not part of either static definition — it belongs to a distributed run's plan, set up separately.

`transformers` is explicitly an array: a pipeline's transform step is a **chain**, not a single hook. Every step's output is flat-mapped into the next step's input, in list order.

## The generated `client/` folder

Building a run folder writes every wired hook's saved code to a fixed path and generates the bridge files that call it (`codegen/*.go`, `kinds/kinds.go`):

```
client/
  transformers/transformer_<pid>/transformer.go
  checkpoints/checkpoint_<pid>/checkpoint.go
  backlogs/backlog_<pid>/backlog.go
  terminates/terminate_<pid>/terminate.go
  destinationwrites/destinationwrite_<pid>/destinationwrite.go
  fixtures/fixture_<pid>/fixture.go
  orchestrators/orchestrator_<pid>/orchestrator.go
  connectors/connector_<connectorPid>/iso_entity_<pid>/connector.go
  userlibraries/userlibrary_<pid>.go
  pipelines/flow_<flowPid>/pipeline_<name>/bridge.go     generated, not user code
  bridge/fixture.go                                       generated, not user code
  bridge/orchestrator.go                                  generated, not user code
```

The generated `pipeline_<name>/bridge.go` is a direct instantiation of this (real) template:

```go
package client_flow_7_pipeline_p

import (
	client_transformer_31 "etlfunnel/execution/client/transformers/transformer_31"
	client_transformer_32 "etlfunnel/execution/client/transformers/transformer_32"
	client_checkpoint_41 "etlfunnel/execution/client/checkpoints/checkpoint_41"
	client_backlog_42 "etlfunnel/execution/client/backlogs/backlog_42"
	client_terminate_43 "etlfunnel/execution/client/terminates/terminate_43"
	client_destinationwrite_44 "etlfunnel/execution/client/destinationwrites/destinationwrite_44"
	client_source_entity "etlfunnel/execution/client/connectors/connector_1/iso_entity_101"
	client_destination_entity "etlfunnel/execution/client/connectors/connector_2/iso_entity_102"

	"etlfunnel/execution/contexts"
	"etlfunnel/execution/core/destination"
	"etlfunnel/execution/core/pipelinerunner"
	"etlfunnel/execution/core/source"
	"etlfunnel/execution/models"
)

func PerformOperations(pcm *contexts.PipelineContextManager, producer source.ISourceRecordsProducer, consumer destination.IDestinationRecordsConsumer, pipelineDBConnector *models.PipelineDBConnectors) {
	pipelinerunner.Run(pcm, producer, consumer, pipelineDBConnector, pipelinerunner.Config{
		SourceBridge:         &client_source_entity.IUseConnector{},
		DestinationBridge:    &client_destination_entity.IUseConnector{},
		CheckpointFunc:       client_checkpoint_41.Checkpoint,
		BacklogFunc:          client_backlog_42.Backlog,
		TerminationRule:      client_terminate_43.TerminateRule,
		DestinationWriteRule: client_destinationwrite_44.DestinationWriteRule,
		TransformSteps: []pipelinerunner.TransformFunc{
			client_transformer_31.Transformer,
			client_transformer_32.Transformer,
		},
	})
}
```

Nothing here is user-editable; it exists only to prove what calls your hook, with what name, and in what order.

## A complete worked example

One pipeline wired with every hook kind that exists. PIDs are placeholders — the studio assigns real ones on create.

**1. The transform chain** (two steps; `transformer` PID 31, 32):

```go
package client_transformer_31

import "etlfunnel/execution/models"

func Transformer(p *models.TransformerProps) ([]*models.Record, error) {
	p.Record.Data["name"] = fmt.Sprint(p.Record.Data["name"])
	return []*models.Record{p.Record}, nil
}
```

```go
package client_transformer_32

import "etlfunnel/execution/models"

func Transformer(p *models.TransformerProps) ([]*models.Record, error) {
	if p.Record.Data["name"] == "" {
		return nil, nil // drop
	}
	return []*models.Record{p.Record}, nil
}
```

**2. Checkpoint** (PID 41) — records the last committed position via the auxiliary connection:

```go
package client_checkpoint_41

import "etlfunnel/execution/models"

func Checkpoint(p *models.CheckpointProps) (*models.CheckpointTune, error) {
	// write the position of p.Records[len(p.Records)-1] through p.AuxiliaryDBConnMap
	return &models.CheckpointTune{Action: models.ActionContinue}, nil
}
```

**3. Backlog** (PID 42) — runs on a transform or destination failure:

```go
package client_backlog_42

import "etlfunnel/execution/models"

func Backlog(p *models.BacklogProps) (*models.BacklogTune, error) {
	return &models.BacklogTune{Action: models.ActionContinue}, nil
}
```

**4. Terminate** (PID 43) — stop after 10,000 records:

```go
package client_terminate_43

import (
	"time"

	"etlfunnel/execution/models"
)

func TerminateRule(p *models.TerminateRuleProps) (*models.TerminateRuleTune, error) {
	max := uint64(10000)
	return &models.TerminateRuleTune{MaxRecords: &max, CheckInterval: 1 * time.Second}, nil
}
```

**5. Destination write rule** (PID 44) — batch size:

```go
package client_destinationwrite_44

import (
	"time"

	"etlfunnel/execution/models"
)

func DestinationWriteRule(p *models.DestinationWriteProps) (*models.DestinationWriteTune, error) {
	return &models.DestinationWriteTune{RecordsPerBatch: 200, CheckInterval: 30 * time.Second}, nil
}
```

**6. Setup and teardown fixtures** (one `fixture` entity each, PID 21 type `1`, PID 22 type `2`):

```go
package client_fixture_21

import "etlfunnel/execution/models"

func Setup(p *models.FixtureProps) error {
	return nil // e.g. create the destination table
}
```

```go
package client_fixture_22

import "etlfunnel/execution/models"

func Teardown(p *models.FixtureProps) error {
	return nil
}
```

**7. Pipeline orchestrator** (`orchestrator` PID 12, type `2`) — on the flow's `orchestrator`:

```go
package client_orchestrator_12

import "etlfunnel/execution/models"

func PipelineOrchestrator(o *models.PipelineOrchestratorProps) ([]models.PipelineOrchestratorTune, error) {
	return nil, nil // one round, no replicas
}
```

**8. Flow orchestrator** (`orchestrator` PID 11, type `1`) — on the collection's `orchestrator`:

```go
package client_orchestrator_11

import "etlfunnel/execution/models"

func FlowOrchestrator(o *models.FlowOrchestratorProps) ([]models.FlowOrchestratorTune, error) {
	return nil, nil
}
```

**9. Machine orchestrator** (distributed runs only; `orchestrator` type `3`) — splits one run across runners, called once in plan mode:

```go
package client_orchestrator_13

import "etlfunnel/execution/models"

func MachineOrchestrator(o *models.MachineOrchestratorProps) ([]models.MachineOrchestratorTune, error) {
	var out []models.MachineOrchestratorTune
	for i := 0; i < o.Machines; i++ {
		out = append(out, models.MachineOrchestratorTune{Machine: i})
	}
	return out, nil
}
```

**10. Source and destination** — see [Connector entity hooks](#connector-entity-hooks-source-and-destination) just below; they complete the ten.

Wiring it together (`update_flow_definition` body, abbreviated):

```json
{
  "orchestrator": {"pid": 12},
  "setupFixture": {"pid": 21},
  "teardownFixture": {"pid": 22},
  "pipelines": [{
    "name": "p",
    "sourceIsolationEntity": {"pid": 101},
    "destinationIsolationEntity": {"pid": 102},
    "transformers": [{"pid": 31}, {"pid": 32}],
    "checkpoint": {"pid": 41},
    "backlog": {"pid": 42},
    "terminate": {"pid": 43},
    "destinationWrite": {"pid": 44}
  }]
}
```

and the collection that holds the flow:

```json
{"name": "my_collection", "collectionDefinition": {"flows": [{"pid": 7}], "orchestrator": 11}}
```

## Connector entity hooks (source and destination)

A connector entity's package name is `client_connector_<connectorPid>_iso_entity_<pid>` (confirmed live). Inside it, declare `type IUseConnector struct{}` and give it one method per capture mode or write mode your connector supports — the method name and its parameter/return types are fixed per connector and per mode (`GenerateQuery`, `GenerateScan`, `GenerateCQLQuery`, `GenerateKeys`, `GenerateSubscription`, `GenerateQueue`, `GeneratePrefixScan`, `GeneratePaginateRequest`, ... for reads; `GenerateQuery`/`GenerateOptions` for writes — see [connectors.md](../../etlfunnel-connectors/references/connectors.md) for the full per-connector list). A method the pipeline's capture mode does not use can be omitted.

```go
package client_connector_1_iso_entity_101

import "etlfunnel/execution/models"

type IUseConnector struct{}

func (d *IUseConnector) GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {
	return &models.PostgresSourceQueryOptions{Query: "SELECT id, name FROM orders"}, nil
}
```

```go
package client_connector_2_iso_entity_102

import "etlfunnel/execution/models"

type IUseConnector struct{}

func (d *IUseConnector) GenerateQuery(p *models.PostgresDestQuery) ([]*models.PostgresDestQueryPayload, error) {
	var out []*models.PostgresDestQueryPayload
	for _, r := range p.Records {
		out = append(out, &models.PostgresDestQueryPayload{Query: "INSERT INTO sales_copy(id, amount) VALUES ($1, $2)", Value: []any{r.Data["id"], r.Data["amount"]}})
	}
	return out, nil
}
```

## User libraries

A `user_library` entity lets you keep Go source in the studio outside any one hook. Every `user_library` entity in a workspace shares **one** package, `client_userlibrary` — the save check enforces that exact name regardless of the entity's PID, so two libraries in the same workspace are two files in one package, not two packages.

**Confirmed live: a hook cannot currently import it.** A transformer hook with `import "etlfunnel/execution/client/userlibraries"` fails with `could not import etlfunnel/execution/client/userlibraries (no required module provides package "etlfunnel/execution/client/userlibraries")`. So, for now, copy any helper a hook needs directly into that hook's own source — the same rule as before, just no longer because of an interpreter restriction.
