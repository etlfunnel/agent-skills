---
name: etlfunnel-connectors
description: Reference for ETLFunnel's source and destination connectors — config fields, auth options, read/write behavior, defaults, bounded reads, and per-connector pitfalls, across all supported connector types (databases, warehouses, object stores, message queues, lakehouse formats, and more). Use this whenever the user is configuring a connector, choosing auth fields for a source or destination, debugging a connection, or asking how a specific connector reads or writes records. Trigger on mentions of a specific connector by name (e.g. Postgres, Snowflake, Kafka, S3, Iceberg, Delta Lake, MongoDB) in the context of an ETLFunnel pipeline, even if they don't say "connector" explicitly.
---

# ETLFunnel connectors

`references/connectors.md` documents the per-connector behavior for every supported source and destination type: connection config fields and which auth fields go together, how reads and writes actually behave (pagination, batching, bounded reads), defaults, and known pitfalls per connector.

It is a single large reference file (organized by connector, roughly alphabetical) — search it for the connector name in question rather than reading it end to end. A connector's config fields are documented as field *names and shapes* (e.g. which auth fields are required together), never with real credential values.

If the question is instead about what a hook does with the records a connector produces, see the `etlfunnel-hooks` skill — this one covers the connector's own config and wire behavior, not hook logic.
