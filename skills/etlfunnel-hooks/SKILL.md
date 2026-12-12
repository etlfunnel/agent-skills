---
name: etlfunnel-hooks
description: Reference for writing ETLFunnel pipeline hooks — the Go functions (transformer, checkpoint, backlog, destination write, terminate, per-connector source/destination hooks) that a pipeline runs against the yaegi interpreter. Use this whenever the user is writing, debugging, or asking about ETLFunnel hook code, the Go types a hook receives or returns, the layout of a job's generated client/ folder, or wants a worked example of a hook. Trigger even if they don't say "ETLFunnel" by name but mention a transformer hook, checkpoint hook, backlog hook, or a pipeline's client/ folder.
---

# ETLFunnel hooks

A hook is a piece of Go source a pipeline runs through an embedded interpreter (yaegi). Each hook is a function with a fixed name and signature, and the types it receives or returns are generated from the engine's own source — they are the authority on field names and types, not this summary.

## When to read which reference file

- **Writing or debugging a hook function itself** (signature, what the engine does before/after calling it, rules and gotchas): read `references/hooks.md`. It documents the transformer, checkpoint, backlog, destination-write, terminate, and per-connector source/destination hooks.
- **The user asks "what type does X hook receive/return" or is getting a type error**: read `references/models.md`. It lists every Go struct/enum passed to or returned by hooks, per connector (source fetch/query structs, options, payloads).
- **The user wants a worked example to copy from**: read `references/examples.md` before writing hook code from scratch — there is usually a close match already.
- **The user asks about the generated `client/` folder a pipeline job produces, or how to share state across hooks**: read `references/client-folder.md`. Note in particular: each hook of each pipeline has its own interpreter instance, so package-level variables do not persist state across hooks — shared state belongs in the auxiliary connection or a file, as described there.

Read only the file(s) the question actually needs — these are large reference docs, not something to load in full every time.

A few passages in `hooks.md` reference a `protocol.md` that isn't bundled here and a request-validation step that doesn't apply to ETLFunnel directly — skip those if they don't match what you're seeing. Everything about hook signatures, the yaegi interpreter, and the Go types in `models.md` is current and applies directly to ETLFunnel.
