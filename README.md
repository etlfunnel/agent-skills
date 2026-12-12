# ETLFunnel Knowledge Base

Agent- and developer-facing reference docs for building on [ETLFunnel](https://etlfunnel.com): writing hooks, understanding connector behavior, and reading error codes. These are the same docs served to AI clients through ETLFunnel's MCP server (`docs_list` / `docs_search` / `docs_read` tools) — published here as plain Markdown so people (and any other tool) can browse them directly.

## Contents

| Doc | What it covers |
|---|---|
| [`docs/hooks.md`](docs/hooks.md) | The Go hook functions (transformer, checkpoint, backlog, destination write, terminate, per-connector source/destination hooks): names, signatures, rules and gotchas. |
| [`docs/models.md`](docs/models.md) | Go types passed to and returned by hooks, per connector (source fetch/query structs, options, payloads, enums). |
| [`docs/connectors.md`](docs/connectors.md) | Per-connector behavior for every supported source/destination type: how reads and writes work, config options, defaults, bounded reads, pitfalls. |
| [`docs/examples.md`](docs/examples.md) | Worked hook examples. |
| [`docs/client-folder.md`](docs/client-folder.md) | How user code is laid out in a job's generated `client/` folder. |
| [`docs/api-limits.md`](docs/api-limits.md) | Page-size and bulk-delete limits every ETLFunnel API caller must respect. |
| [`docs/EF_CODES.md`](docs/EF_CODES.md) | Structured event codes (EF-M metrics, EF-E errors) for mapping a log/metric event to a cause. |
| [`docs/ERROR_MESSAGE_FORMAT.md`](docs/ERROR_MESSAGE_FORMAT.md) | How ETLFunnel engine error messages are structured. |

## A note on origin

`hooks.md`, `models.md`, `connectors.md`, `examples.md` and `client-folder.md` were originally written for a standalone execution tool (internally "dfshell") that has since been folded into the ETLFunnel engine itself. A few passages still mention that tool's own WebSocket protocol, `register`/`run` commands, or `SH` error codes — those don't apply to the ETLFunnel engine. Everything about hook signatures, models, connector behavior, the yaegi interpreter, and EF codes is current and applies directly.

## Using this with an AI coding assistant

Point any assistant (Claude Code, Cursor, Copilot, etc.) at this repo, or clone it alongside your project, so it can look up hook signatures, connector config fields, and error codes while you write pipeline hooks.

## License

This content is documentation, not source code for the ETLFunnel engine itself. See [LICENSE](LICENSE) for terms.
