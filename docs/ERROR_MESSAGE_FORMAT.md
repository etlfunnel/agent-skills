# Error Message Format

> Rules for the text of every `fmt.Errorf`/`errors.New` call **and** every
> `logger.*(...).{Error,Warn,Info,Debug}(...)` call anywhere in the codebase.
> A log line and a Go error value are different mechanisms, but both are
> "the string a human reads to find out what happened," and this doc treats
> them as one problem: **it doesn't matter which of the two, or which
> level, produced a message — all of them must look the same.** Part 1
> covers Go `error` values; Part 2 covers `logger` calls at every level
> (`Error`/`Warn`/`Info`/`Debug` — there is no per-level exemption).
>
> Neither part governs the [`EF-Exxx` code](EF_CODES.md) passed via
> `zap.String("code", ...)`, or the connector/scope identity the logger
> already attaches — those are structured metadata, not message text, and
> the message string must not duplicate them.
>
> This landed by scanning the whole repo (not just `core/**`) and fixing
> every anomaly found: the `redis:`-prefixed error, 18 `%v`-instead-of-`%w`
> sites, `core/source/postgres/implementation.go`'s ~35 log lines with
> trailing colons/concatenation/empty-keyed fields/an unformatted `%d`/an
> `=>` arrow, a `log.Printf`-based path that bypassed the structured logger
> entirely (`manager/job_manager.go`), and — the largest single change —
> ~110 `Error`/`Warn`/`Info` messages re-cased to lowercase (Part 2, Rule 5)
> so capitalization no longer depends on which log level happened to carry
> the message. Anything found later is fixed opportunistically when the
> surrounding line is touched anyway — not as a standalone sweep.

---

# Part 1 — Go error values (`fmt.Errorf` / `errors.New`)

## Rule 1 — No connector-name prefix

The file path (`core/destination/redis/...`), the `EF-Exxx` code, and the
logger's `connector` field already say which connector produced the error.
Repeating it inside the message string is redundant and, if only some call
sites do it, makes the ones that don't look incomplete.

**Non-compliant** (fixed by this doc's introduction —
[implementation.go:141](../core/destination/redis/implementation.go)):

```go
err = fmt.Errorf("redis: pipeline returned %d results for %d queued commands", ...)
```

**Compliant:**

```go
err = fmt.Errorf("pipeline returned %d results for %d queued commands", ...)
```

The one existing exception is a proper-noun type/field name that happens to
start the sentence, e.g. `"RedisSourceKeysOptions.ParseFn must not be nil"`
— that's identifying a symbol, not restating the connector.

---

## Rule 2 — Wrap the underlying error with `%w`, never `%v` or `.Error()`

If the message carries a caller-supplied `error`, wrap it with `%w` so
`errors.Is`/`errors.As` still works after the message passes through
`bridge.go`, retry logic, or test assertions. `%v` (or manually appending
`err.Error()`) stringifies it — the chain is gone and downstream code can no
longer unwrap to the original driver error.

**Compliant** (the dominant pattern already, ~30 call sites):

```go
return fmt.Errorf("failed to create consumer: %w", err)
return fmt.Errorf("failed to bind queue '%s' with key '%s': %w", queue.Name, rk, err)
```

**Fixed** — 18 sites used `%v` instead of `%w`: the 16 `Connect()` methods
across the cloud/DB connectors, plus two more found on a wider sweep
(`core/source/redis/implementation.go`, `core/destination/rabbitmq/implementation.go`)
and two in the lower-level driver wrapper `connector/nosql/mongodb/mongodb.go`
— that package sits a layer below `core/**` and was missed by the first pass:

```go
// was: fmt.Errorf("failed to connect to S3. Error %v", err)
return fmt.Errorf("failed to connect to S3: %w", err)

// was: fmt.Errorf("failed to get ttl for key %s", err) — %s was bound to
// err, not the key; the real key name was never in the message at all
return fmt.Errorf("failed to get ttl for key %s: %w", key, err)
```

Don't reintroduce `%v` in a new `Connect()`/driver-wrapper implementation.

---

## Rule 3 — Lowercase, no trailing punctuation, not a sentence

Go error strings are meant to be wrapped and concatenated (`fmt.Errorf("x: %w", fmt.Errorf("y: %w", err))` reads as `"x: y: ..."`), so they must not
start with a capital letter or end with a period — both break that
composition and are flagged by standard Go linting (ST1005).

**Non-compliant:**

```go
fmt.Errorf("failed to connect to S3. Error %v", err)      // capital "Error", trailing structure of two sentences
fmt.Errorf("ONLINE mode not implemented yet. Please Contact Support")  // full sentence, mid-string capital
fmt.Errorf("invalid connection parameter type for PostrgesDB")  // typo — fixed to "PostgresDB"
```

**Compliant:**

```go
fmt.Errorf("failed to connect to S3: %w", err)
fmt.Errorf("online mode not implemented yet, contact support")
```

Leading capitals are fine only when the first token is a proper noun/symbol
that is capitalized on its own merits (`RedisSourceKeysOptions.ParseFn must
not be nil`, `RootPath %q: key %q not found`) — never because the sentence
is being capitalized.

---

## Rule 4 — Lead with what failed; state invariants directly

Two shapes cover every error in the codebase, and a given call site is
exactly one of them:

- **Wrapping an underlying error** — lead with a verb phrase describing the
  operation, then `: %w`:
  ```go
  fmt.Errorf("failed to start binlog sync: %w", err)
  fmt.Errorf("failed to consume partition %s:%d: %w", tp.Topic, tp.Partition, err)
  ```
- **No underlying error — a local invariant/validation failure** — state the
  violated condition directly, no `"failed to"` filler (there's nothing that
  "failed", something is simply invalid):
  ```go
  fmt.Errorf("invalid engine type")
  fmt.Errorf("unsupported operation: %s", cmd.Operation)
  fmt.Errorf("pipeline returned %d results for %d queued commands", got, want)
  ```

Don't blend the two — `"failed to X. Error %v", err` is really the first
shape written with the second shape's punctuation.

---

## Identifiers: `%s`/`%d` for known-safe values, `%q` for anything free-form

Include the concrete key, table, topic, partition, or index that failed —
it's what makes the message useful without attaching a debugger. Use `%q`
when the value could contain spaces/quotes/control characters (user-supplied
paths, JSON keys); use `%s`/`%d` for values that are already constrained
identifiers (enum-like operation names, partition numbers):

```go
fmt.Errorf("failed to bind queue '%s' with key '%s': %w", queue.Name, rk, err) // fine, but %q reads better than manual quotes
fmt.Errorf("RootPath %q: key %q not found", rootPath, key)
```

Prefer `%q` over hand-rolled `'%s'` quoting — it also escapes embedded quotes
correctly.

---

## Part 1 checklist

1. Does it start with the connector's own name? Delete that.
2. Is there an `err error` in scope being folded in? Use `: %w`, not `%v`/`.Error()`.
3. Does it start with a capital letter or end with `.`/`!`? Fix both.
4. Is it a wrapped failure ("failed to ...") or a stated invariant ("invalid ...", "unsupported ...")? Don't mix the two shapes.
5. Would a free-form value (path, name, JSON key) read better quoted? Use `%q`.

---

# Part 2 — Log message text (`logger.*(...).Error/Warn/Info/Debug`)

Everything here applies **identically to all four levels**. There is no
"Debug calls don't need to be as clean" exemption — a sloppy Debug line is
exactly as much of a weird combo as a sloppy Error line, and it was the
majority of what this sweep found.

## Rule 1 — The message is a constant string; variable data goes in fields

Never build the message with `+`. If two calls describing the same event
differ only in a slot name, a reason, or a byte count, that data belongs in
a `zap.Field`, not spliced into the string — otherwise every occurrence
becomes a distinct message and nothing can group or `grep` them together.

**Non-compliant** (all fixed):

```go
p.logger.Error("DestinationWriteTune error: " + err.Error())
pipeline.log.Info("Termination condition met: " + reason)
logger.Pipeline(ctx).Error("Failed to listen on postgres db channel: "+options.ChannelName, ...)
logger.Pipeline(ctx).Debug("System ID: " + sysident.SystemID + "Timeline: " + strconv.Itoa(...) + ...)
```

**Compliant:**

```go
p.logger.Error("DestinationWriteTune error", zap.Error(err))
pipeline.log.Info("termination condition met", zap.String("rule", ruleName), zap.String("reason", reason))
logger.Pipeline(ctx).Error("failed to listen on postgres db channel", zap.String("channel", options.ChannelName), zap.Error(err))
logger.Pipeline(ctx).Debug("identified Postgres system", zap.String("system_id", sysident.SystemID), zap.Int32("timeline", sysident.Timeline), zap.String("xlog_pos", sysident.XLogPos.String()), zap.String("db_name", sysident.DBName))
```

## Rule 2 — No trailing colon, period, ellipsis, or arrow

A log message is a label, not a sentence introducing something — nothing
follows it in the output except the structured fields, so trailing
punctuation reads as if the string got cut off. This was the single most
common anomaly found (`core/source/postgres/implementation.go` alone had
~20 messages ending in `": "`, plus two using `"=>"` as an ad hoc separator
found nowhere else in the codebase).

**Non-compliant → compliant** (all fixed):

```go
"No Pipeline found:"                              -> "no pipeline found"
"Error closing connection:"                        -> "error closing connection"
"SendStandbyStatusUpdate failed:"                  -> "SendStandbyStatusUpdate failed"
"Stream commit message: "                          -> "stream commit message"
"Primary Keepalive Message =>"                     -> "primary keepalive message"
"Execution completed, checking orchestration again for more work..." -> "execution completed, checking orchestration again for more work"
```

## Rule 3 — Every `zap.Field` needs a real, non-empty key

`zap.String("", value)` (or `zap.Uint32("", ...)`, etc.) is not a style nit
— it's a bug: the field serializes with an empty key, which most log
sinks/dashboards either drop or can't filter on, so the value is
functionally invisible in production. Eight sites had this in
`core/source/postgres/implementation.go`; all now have a descriptive key
(`"type"`, `"relation_id"`, `"xid"`, `"wal_data"`).

## Rule 4 — Never put a printf verb in a log message; zap does not format it

`logger.Error("Unknown relation ID %d", zap.Uint32("", id))` looks like it
should print the ID, but `zap`'s `Error(msg string, fields ...zap.Field)`
never runs `msg` through `fmt`. The log literally contains the four
characters `%d`, and the actual value sits in a separate, in this case
empty-keyed, field — the reader sees `"Unknown relation ID %d"` with no
visible ID at all. Found (and fixed) in six identical call sites across
`core/source/postgres/implementation.go`'s WAL decoders:

```go
// was:
logger.Error("Unknown relation ID %d", zap.String("code", ...), zap.Uint32("", logicalMsg.RelationID))
// now:
logger.Error("Unknown relation ID", zap.String("code", ...), zap.Uint32("relation_id", logicalMsg.RelationID))
```

If you catch yourself writing a `%s`/`%d`/`%v` inside a `logger.*` message
string, that value belongs in a field instead.

## Rule 5 — Lowercase, same as Part 1, at every level

`Error`/`Warn`/`Info`/`Debug` all follow the exact same casing rule as Go
error values (Part 1, Rule 3): lowercase, unless the leading word is a
genuine proper noun or acronym that is capitalized on its own merits — a
connector/product name (`BigQuery`, `MySQL`, `RabbitMQ`, `Elasticsearch`),
an acronym (`CSV`, `JSON`, `S3`, `SCN`, `CDC`), or a real Go identifier
being named verbatim (`ParseXLogData failed`, `SendStandbyStatusUpdate
failed`, `ReadByStream scan failed`). A capital letter earns its place by
naming something specific — not by habit, not by "it's the start of a
message," and not because the log level is `Error` rather than `Debug`.

This was originally documented as a deliberate split — capitalized
Error/Warn/Info, lowercase Debug — because that's what a first sweep found
already dominant. It wasn't a good rule: it meant the exact same situation
(e.g. "established connection to X") would be capitalized as an `Info` log
and lowercase as a `Debug` log purely because of which level happened to
carry it, which is the opposite of "all logs look the same." ~110 sites
were re-cased to fix this — for example:

```go
"Failed to execute query"                          -> "failed to execute query"
"No Pipeline found"                                -> "no pipeline found"
"Established connection to Source Database"        -> "established connection to source database"
"Error from client BigQuery Execute by Query"      -> "error from client BigQuery execute by query"
"Termination condition met"                        -> "termination condition met"
```

while proper nouns/acronyms/identifiers leading a message are untouched:

```go
"BigQuery Executor type not found"     // BigQuery is a proper noun — no change
"ParseXLogData failed"                 // real Go identifier — no change
"Postgres NOTIFY ParseFn error"        // Postgres (proper noun) + NOTIFY (SQL keyword) — no change
```

## Rule 6 — Identical situations get byte-identical message text

If the same event is logged from several branches (six WAL message types
all hitting "unknown relation," four flows all reporting "no pipeline
found"), the message string must be exactly the same across all of them,
with only the fields differing. That's what makes the message groupable in
Loki/Grafana and greppable from a shell — a message that's 90% the same
each time is worse than one that's 0% the same, because it looks
groupable and isn't.

---

## Part 2 checklist

1. Any `+` building the message string? Move that value into a `zap.Field`.
2. Does it end in `:`, `.`, `...`, or `=>`? Delete the trailing punctuation.
3. Does any `zap.Field` have `""` as its key? Give it a real name.
4. Does the message contain `%s`/`%d`/`%v`? zap won't format it — move the value to a field and drop the verb.
5. Capitalized for a reason that isn't a real proper noun/acronym/identifier? Lowercase it — same rule at every level.
6. If this same situation is logged elsewhere, is the message text byte-identical to that call?
