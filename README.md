# ETLFunnel Agent Skills

Agent- and developer-facing reference docs for building on [ETLFunnel](https://etlfunnel.com): writing hooks, understanding connector behavior, and reading error codes. These are the same docs served to AI clients through ETLFunnel's MCP server (`docs_list` / `docs_search` / `docs_read` tools) — published here as installable [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) (the open `SKILL.md` convention, also read by Cursor, Copilot and other assistants) so any AI coding assistant can find and load them, and so people can browse the same content directly.

## Skills

| Skill | Covers |
|---|---|
| [`skills/etlfunnel-hooks`](skills/etlfunnel-hooks) | Writing hook functions (transformer, checkpoint, backlog, destination write, terminate, setup/teardown fixture, flow/pipeline/machine orchestrator, per-connector hooks), the Go types they receive/return, a worked example covering all ten, and the generated `client/` folder layout. |
| [`skills/etlfunnel-connectors`](skills/etlfunnel-connectors) | Per-connector config fields, auth options, read/write behavior, defaults and pitfalls for every supported source/destination type. |
| [`skills/etlfunnel-errors`](skills/etlfunnel-errors) | EF-M/EF-E event codes, error message format, and the API's pagination/bulk-operation limits. |

Each skill is a `SKILL.md` (short, always loaded when the skill triggers) plus a `references/` folder of the full docs (loaded only as needed) — see [skill-creator's anatomy of a skill](https://docs.claude.com/en/docs/claude-code/skills) if you want the general pattern.

## Installing

**Claude Code:**
```
/plugin marketplace add etlfunnel/agent-skills
/plugin install etlfunnel-hooks@etlfunnel
/plugin install etlfunnel-connectors@etlfunnel
/plugin install etlfunnel-errors@etlfunnel
```

**Cursor, Copilot, or any other assistant with a skills convention:** clone this repo and copy the `skills/*` directories you want into your assistant's own skills folder (e.g. `.cursor/skills/`, `.github/skills/`), or just point the assistant at this repo directly — the `references/*.md` files are plain Markdown either way.

## License

This content is documentation, not source code for the ETLFunnel engine itself. See [LICENSE](LICENSE) for terms.
