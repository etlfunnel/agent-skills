# Releases, packages, and stages

A **release** is a frozen, whole-workspace snapshot. **"Package" is the same thing** — it's the human/UI word for a release; there is no separate package entity, table, or status anywhere in the code. A release gets cut once, then is **promoted** through two stages in order — **staging**, then **production** — by someone directly taking it in and signing it off. There is no separate request/diff-approval object for this (an earlier design for one was never built); the review mechanism that does exist is shared code with change-set review (see [changesets-and-drafts.md](changesets-and-drafts.md)), applied here to a release deciding a stage instead of a draft deciding base.

All routes are under `/:tenant/workspace/:workspacePID/...`. Confirmed live against a running studio instance, December 2026.

**Same MCP restriction as change-set approval:** cutting a release and taking/signing off a stage are registered after the MCP tool-list snapshot, so they are UI/REST-only, deliberately unreachable from an agent's MCP tool calls. See [SKILL.md](../SKILL.md) for what that means in practice.

## Contents

- [Cutting a release](#cutting-a-release)
- [Release state and error codes](#release-state-and-error-codes)
- [Stage promotion: take, then sign off](#stage-promotion-take-then-sign-off)
- [The whole-story state](#the-whole-story-state)
- [Stage error codes](#stage-error-codes)
- [Hub bindings](#hub-bindings)
- [What actually runs, and when](#what-actually-runs-and-when)
- [Who can do what](#who-can-do-what)
- [Things that surprised us](#things-that-surprised-us)

## Cutting a release

```
POST /workspace/1/release/cut  {"name":"doctest release 1"}
→ {"pid":1,"wPid":1,"number":1,"name":"doctest release 1","status":"building", ...}
```

This reads **every row of every kind currently live in the workspace** inside one database snapshot — confirmed by direct test: a flow sitting in an unmerged change set at cut time was absent from that release's manifest; cutting again after the change set merged picked it up automatically, with no extra parameter. **There is no item-by-item picking — a release is always the whole workspace, as of its cut moment.**

Each entity row is content-addressed (stored once, keyed by its SHA-256 digest), so unchanged entities across releases cost no extra storage — a release's own folder holds only the manifest, not a full copy of everything. **Once a release reaches `ready`, it's immutable** — a database trigger rejects any update to a ready row.

```
GET /workspace/1/release/1
→ {"pid":1,"number":1,"name":"...","status":"ready",
   "manifest":{"version":2,"entries":[{"kind":"flow","pid":1,"name":"doctest_flow_1","sha256":"...","version":1}],"contentHash":"..."},
   "origin":{"changeSets":[{"pid":3,"note":"first test submit","owner":1,"approvedBy":1,"mergedAt":"..."}]},
   "createdBy":1,"createdTimestamp":"..."}
```

`origin.changeSets` records which change sets merged since the previous release — purely for display, since the underlying entity history is pruned after about a year.

## Release state and error codes

| Status | Meaning |
|---|---|
| `building` | Row inserted, manifest already computed; writing the object files to disk is still happening in the background. |
| `ready` | The only usable state — can be run, diffed, or taken into a stage. Immutable from here on. |
| `failed` | Can be retried (same number/name, re-reads the workspace fresh) or deleted — this is the **only** state a release can ever be deleted from. |

| Code | HTTP | Message |
|---|---|---|
| `release_no_changes` | 409 | `No changes since <name>.` — cutting when the manifest hash exactly matches the latest ready release. |
| `release_not_found` | 404 | `That release does not exist.` |
| `release_bad_name` | 400 | `Give the package a name.` (empty) / `The name can be 120 characters at most.` |
| `release_in_progress` | 409 | `<name> is still being built.` — cutting while the newest release is still `building`. |
| `release_not_retryable` | 409 | `Only the newest package, and only when it could not be built, can be retried.` |
| `release_not_deletable` | 409 | `Only a package that could not be built can be deleted.` — tried on a `ready` release. |
| `release_entity_not_found` | 404 | `That release holds no such entity.` — from the entity-level diff endpoint. |

`ReleaseItem` (the list/grid shape) adds `createdByName` and `canRetry` (true only for the single newest release in the workspace, and only while it's `failed`).

## Stage promotion: take, then sign off

Only two stages exist past dev: **`staging`**, then **`production`**, always in that order. Dev isn't a "stage" in this model at all — it has no pointer, no binding, no entry history.

```
GET /workspace/1/stage
→ {"staging":{"wPid":1,"stage":"staging","releasePid":null,...},
   "production":{"wPid":1,"stage":"production","releasePid":null,"releasedPid":null,...}}
```

Production's pointer carries two release references: `releasePid` (what's currently held there) and `releasedPid` (the last release actually *signed off* there — see [What actually runs, and when](#what-actually-runs-and-when) for why that distinction matters). Only production has the second one; staging has no concept of "released" separate from "held."

**Take a release into a stage** (direct — no request/diff object):

```
POST /workspace/1/stage/staging/take  {"releasePid":1}  → {"status":true}
```

Taking straight into production without a staging sign-off first fails with `stage_not_signed_off` (see below) — **that** is what actually prevents stage-skipping, not a separate "skip" check.

**Sign off** (comment required when rejecting):

```
POST /workspace/1/stage/staging/signoff  {"releasePid":1,"verdict":"signed_off","comment":"looks good"}  → {"status":true}
```

`verdict` is `signed_off` or `rejected`. Once a stage has a verdict for a release, re-signing it off fails (`stage_decided`) — a verdict is final for that (release, stage) pair. A release rejected at a stage is terminal there; it never moves on. Fixing the problem means cutting a new release.

**One real guard against self-dealing**: the same non-superuser can't sign off the same release in two consecutive stages (`stage_same_signer`) — the tenant's super user is exempted, the same exemption pattern as change-set review.

**Full timeline for a release**:

```
GET /workspace/1/release/1/timeline
→ {"story":{"now":{"state":"signed_off","stage":"production","succeeded":0,"failed":0}},
   "events":[{"kind":"signed_off","stage":"production",...}, {"kind":"entered","stage":"production",...}, ...]}
```

`events` is newest-first and includes a `cut` event plus an `entered`/`signed_off` (or `rejected`) pair per stage it passed through.

## The whole-story state

A release's overall state (`StageNow.state` above) is one of:

| State | Meaning |
|---|---|
| `not_taken` | No stage has ever taken this release in. |
| `waiting` | A stage holds it; no verdict yet. |
| `signed_off` | The last stage it entered approved it. **Signed off in production is "released" — there's no separate "released" string; that's what it means.** |
| `rejected` | The last stage it entered rejected it. Terminal — it never moves on. |
| `replaced` | A newer release was taken into the same stage before this one got a verdict there. |

## Stage error codes

| Code | HTTP | Message |
|---|---|---|
| `stage_not_signed_off` | 409 | `"<name>" has not been approved in staging, so it cannot go to production.` — this is the real stage-skip guard. |
| `stage_not_newer` | 409 | `<stage> already holds "<name>"; only a newer package can be taken in.` |
| `stage_needs_comment` | 400 | `Say why the package is rejected.` |
| `stage_decided` | 409 | `"<name>" already has a verdict in <stage>.` |
| `stage_not_current` | 409 | `<stage> no longer holds <name>; a newer package was taken in.` |
| `stage_same_signer` | 409 | `You approved <name> in <stage>; someone else approves it in <stage>.` |
| `stage_release_missing` | 404 | `That package does not exist in this workspace.` |
| `stage_no_entry` | 404 | `That package was never taken into <stage>.` |
| `stage_hub_missing` | 404 | `Hub <pid> does not exist in this workspace or is deleted.` |
| `stage_hub_tier` | 409 | `Hub <pid> is a <tier> hub; <stage> binds only <stage>-tier hubs.` |
| `stage_hub_in_use` | 409 | `Hub "<name>" can't be deleted. Used by N flow(s): <names>. Change their hubs first.` |
| `stage_bad_binding` | 400/409 | Several messages for malformed binding shapes (unknown role, a flow binding the same role twice, a flow not among the release's own roots). |
| `stage_stale` | 409 | `The binding changed since you read it.` — optimistic-concurrency on a binding update. |
| `stage_not_bound` | 409 | `"<name>" is not bound in <stage>, so it has no hubs to run against.` |
| `stage_runs_no_release` | 409 | `<stage> holds no package yet.` (or, for a scheduled production run specifically: `Production has no released package yet; sign one off there first.`) |

**One confirmed discrepancy**: hitting an unknown stage name through `/stage/:stage/bindings` returns a bare `{"error":"unknown stage"}` with **no `code` key** (400) — that route's own guard builds the error directly rather than through the shared `stage_bad_stage` coded-error helper used elsewhere in this area. If you're matching on a `code` field, don't assume this one route has it.

**`stage_skips_stage` is declared in the code but never actually used anywhere to construct an error** — don't document or expect it; `stage_not_signed_off` is what you'll actually see.

## Hub bindings

A flow or collection needs a hub bound per role it actually uses (`source`, `destination`, `auxiliary`) — **separately in staging and production**. Bindings are versioned per (workspace, root kind, root pid, stage) for optimistic concurrency, and changed directly by whoever holds the matching `hub:<stage>:manage` permission — not gated by review.

```
GET /workspace/1/stage/staging/bindings
→ {"release":{...StagePointer...}, "targets":[{"kind":"flow","pid":1,"name":"...","needs":[...],"binding":null}]}

PUT /workspace/1/stage/staging/bindings/flow/1  {"version":0,"items":[{"flowPid":1,"role":"source","hubPid":5}]}
→ {"status":true}
```

Every hub used in a binding must exist, be undeleted, and match the stage's own tier exactly — a hub's tier is fixed for life once created; dev-tier hubs can never be bound in staging or production.

**Coverage and drift are informational, not gates:**

```
"coverage": {"roots": 3, "bound": 2, "unbound": [{"kind":"flow","pid":4,"name":"..."}]}
"drift":    {"behind": 1, "succeeded": 5, "failed": 0, "lastRunAt": "..."}
```

An unbound root doesn't block promotion — it just fails at run time, naming the missing hub. Running a release in a stage first is a recommended practice this surfaces, not something enforced.

## What actually runs, and when

A manual run in a stage always uses whatever release that stage's pointer currently holds. A **scheduled** run in production is different on purpose: it always uses the stage's `releasedPid` — the last release actually *signed off* there — never a newer release that's merely been taken in but not yet decided. That's deliberate: taking a new candidate into production must never silently change what an unattended schedule runs.

Runners carry an optional `tag` (`user`, `dev`, `staging`, `production`) that gates which jobs they claim — a staging-tagged runner only claims staging-stage jobs, and so on. See [workspace-and-access.md](workspace-and-access.md#runners) for how runner ownership and the shared-runner restriction work.

## Who can do what

Two of the built-in groups map cleanly onto this area:

- **Release manager** — can cut a release, and fully operate **staging** (take, sign off, manage staging hubs) — but nothing in production.
- **Production approver** — can run, take, sign off, and manage hubs **only in production** — can't cut a release or touch staging at all.

So by default, the person who cuts a release and moves it into staging is never the same role as the one who promotes it into production — reinforced by the same-signer rule above.

## Things that surprised us

- **"Package" never appears as a distinct domain object anywhere in the models or routes** — it's purely a label. The permission catalog itself calls `release:cut` "Cut a package" and `stage:staging:manage` "Take a package into staging, approve or reject it, and manage staging schedules." If a user or a ticket says "package," they mean "release."
- **An earlier design for a stage-request/diff-approval flow (a per-flow diff shown before a human signs off) was never built.** The code says so directly: a stage's owners "take a package in and sign it off directly; there is no request." The only diff that exists is read-only and informational — comparing a release to the previous one, and marking how a promotion target's flows changed versus what the stage currently runs. Neither blocks anything.
- **Neither release-cutting nor stage take/sign-off is reachable through MCP** — same restriction, same reasoning, as change-set approval. See [SKILL.md](../SKILL.md).
