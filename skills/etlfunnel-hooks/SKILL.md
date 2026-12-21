---
name: etlfunnel-hooks
description: Reference for writing ETLFunnel pipeline hooks — the Go functions (transformer, checkpoint, backlog, destination write, terminate, setup/teardown fixture, flow/pipeline/machine orchestrator, per-connector source/destination hooks) stored per-entity in the studio and woven into a generated client/ folder that is built and run normally — no interpreter involved. Use this whenever the user is writing, debugging, or asking about ETLFunnel hook code, the Go types a hook receives or returns, how a hook is wired into a pipeline/flow/collection, the layout of a collection's generated client/ folder, or wants a worked example of a hook. Trigger even if they don't say "ETLFunnel" by name but mention a transformer hook, checkpoint hook, backlog hook, sink write, fixture, orchestrator, or a pipeline's client/ folder.
---

# ETLFunnel hooks

A hook is a piece of Go source, stored per-entity in the studio (by PID) and compiled normally into a generated project the engine runs. There are ten hook entry functions in all — `Transformer`, `Checkpoint`, `Backlog`, `TerminateRule`, `DestinationWriteRule`, `Setup`, `Teardown`, `FlowOrchestrator`, `PipelineOrchestrator`, `MachineOrchestrator` — plus the per-connector source/destination methods every pipeline needs. Each is a function with a fixed name and signature, and the types it receives or returns are generated from the engine's own source — they are the authority on field names and types, not this summary.

**Start with `references/client-folder.md` for anything about writing or wiring a hook.** It has the entity-kind table, the exact package name and entry function of every kind, what a hook can and can't import, and one worked example that wires all ten hooks (plus a connector's source/destination hook) into a single pipeline.

## When to read which reference file

- **Writing a hook from scratch, wiring one into a pipeline/flow/collection, or asking "what's the package name / entry function for X"**: read `references/client-folder.md` first. It is the authoritative, current answer — verified directly against the engine source, the studio's codegen templates, and a live studio instance.
- **What the engine does with a hook at run time** (when it's called, what an error or a stop action does, the order pipelines execute in): read `references/hooks.md`.
- **The user asks "what type does X hook receive/return" or is getting a type error**: read `references/models.md`. It lists every Go struct/enum passed to or returned by hooks, per connector (source fetch/query structs, options, payloads), generated straight from the engine's `models` package — unaffected by anything below.
- **Per-connector read/write behavior and the Go type a column or field comes back as**: read `references/connectors.md` (in the `etlfunnel-connectors` skill).
- **A worked example of per-connector data (not of wiring)**: `references/examples.md` still shows real row shapes per connector, captured through a now-removed standalone tool — see the note at its top before trusting anything about *how* those requests were sent.

Read only the file(s) the question actually needs — these are large reference docs, not something to load in full every time.

## One thing to know before reading further

`hooks.md`, `models.md`, `connectors.md` and `examples.md` were originally written for a different, now-removed mechanism: a standalone tool (`dfshell`) that accepted a hook's Go source as a JSON string and compiled it at request time with an embedded interpreter (yaegi). That tool, and the interpreter path, were deleted from the engine on 2026-12-03. `client-folder.md` was rewritten in December 2026 against the real, current mechanism — plain Go source per entity, checked with `gopls`, woven by codegen into a generated project — and is the one to trust for anything about *how a hook is written or wired*. The Go **types** a hook receives and returns (`models.md`) are untouched by the removal; the **behavior** described in `hooks.md` (what happens when a checkpoint returns an error, when a transform drops a record, and so on) is also believed current, since it describes the pipeline runner, not the removed tool — but a few specifics inside it (two flagged inline) are not yet re-confirmed against the current build.
