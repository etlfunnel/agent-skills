# ETLFunnel API limits

Limits the ETLFunnel control-plane API enforces on every caller: the web UI, MCP tools and direct HTTP clients. This document is maintained in this repo and is not copied from the engine, so `scripts/sync_mcp_knowledge.sh` leaves it alone.

## Page size

Every paginated list ends in `/search` and takes a JSON body `{ "name": "<text>", "pageNum": 1, "pageSize": 25 }`.

- `pageNum` starts at 1.
- `pageSize` must be between 1 and 25. A larger value is rejected with `400`.
- The response is `{ "rows": [...], "pageNum": n, "pageSize": n, "totalCount": total }`. `totalCount` is the number of rows matching `name`, across all pages.
- To read everything, request `pageNum` 1, 2, 3, ... until the rows you have collected reach `totalCount`.

## Bulk delete

Every bulk delete is `DELETE .../delete?pids=1,2,3`, a comma-separated list of PIDs in the query string.

- At most 25 PIDs per call. A longer list is rejected with `400` and the message `too many pids: N given, at most 25 are allowed per call`.
- A missing or empty `pids` is rejected with `400` and the message `no pids found in query`.
- To delete more than 25 rows, send several calls of at most 25 PIDs each, one after another. The web UI does the same and stops at the first failing call.
- The calls are independent, so a failure part-way leaves the earlier calls' rows deleted. The failed call deleted nothing. Retry only the PIDs that were not yet deleted.
- The response is `200`. It is `207` when the rows were deleted but cleaning up some of their files failed; the `fsErrors` list names the files and errors.

## Why 25

The web grids load one 25-row page at a time, and the same number caps the calls above, so any list a grid can show can be deleted in a single call. The value lives in three places that must change together: the `max=25` tag on `GridSearchPOJO.PageSize`, `helper.MaxBulkPIDs` and the web `BACKEND_PAGE_SIZE`.
