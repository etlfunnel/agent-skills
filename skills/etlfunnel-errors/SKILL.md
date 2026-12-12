---
name: etlfunnel-errors
description: Reference for diagnosing ETLFunnel errors and API usage limits — the structured EF-M (metric) and EF-E (error) event codes, how engine error messages are formatted, and the page-size/bulk-delete limits every ETLFunnel API caller must respect. Use this whenever the user pastes an ETLFunnel log line, error message, or EF-code, is debugging a failing pipeline from its logs, or is hitting pagination/bulk-operation limits calling the ETLFunnel API. Trigger on any `EF-M` or `EF-E` code the user mentions, even without more context.
---

# ETLFunnel errors and API limits

- **Given an EF-code or a log/metric event and asked what it means**: read `references/EF_CODES.md`. It maps each `EF-M` (metric) and `EF-E` (error) code to the condition that produced it.
- **Given a raw error message and asked to parse or explain its structure**: read `references/ERROR_MESSAGE_FORMAT.md`.
- **The user is calling the ETLFunnel API directly and hitting a limit, or asking how to page through results or bulk-delete safely**: read `references/api-limits.md` — it is short (search page size, bulk-delete batch size, how to page and chunk).

These are independent lookups; read only the one the question needs.
