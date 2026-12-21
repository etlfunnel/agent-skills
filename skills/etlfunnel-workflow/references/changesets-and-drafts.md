# Change sets and drafts

Every edit to a live entity — a hook, a connector, a flow, anything — goes through a **draft**, grouped into a **change set**, which is submitted for **review** and **merged** before it affects the live (base) version anyone else sees. There's no bare "save" on a live entity.

All routes below are under `/:tenant/workspace/:workspacePID/...`, need `Authorization: Bearer <JWT>` (from `POST /auth/login`, body `{"username","password"}`), workspace membership, and `entity:edit` for most writes (`changeset:approve` for approve/request-changes/discard — see [workspace-and-access.md](workspace-and-access.md) for what these mean). Confirmed live against a running studio instance, December 2026.

## Contents

- [Change-set status](#change-set-status)
- [There is no "create a change set" call](#there-is-no-create-a-change-set-call)
- [A member's op](#a-members-op)
- [Draft actions](#draft-actions)
- [Staging a delete or restore](#staging-a-delete-or-restore)
- [The confirmation pattern: repeat the call, not a token](#the-confirmation-pattern-repeat-the-call-not-a-token)
- [Submitting, reviewing, deciding](#submitting-reviewing-deciding)
- [Problems and warnings](#problems-and-warnings)
- [Error codes, verbatim](#error-codes-verbatim)
- [Things that surprised us](#things-that-surprised-us)

## Change-set status

| Status | Editable? | Meaning |
|---|---|---|
| `open` | yes | Freshly created, or resumed. |
| `changes_requested` | yes | A reviewer sent it back with a required comment. Same editability as `open` — the owner edits and resubmits. |
| `in_review` | no | Submitted and locked. Draft edits are refused (`set_locked`) until it's withdrawn. |
| `merged` | — | Approved and applied to base. Terminal. |
| `abandoned` | — | Owner-abandoned or reviewer-discarded. Terminal, but restorable within 90 days (after which a background purge removes it for good — there is no restore after that). |

Only one `open`/`changes_requested` set can be **active** per (user, workspace) at a time (`isActive`); `hold` deactivates it, `resume`/`withdraw` reactivate it and deactivate whatever else was active. A user can hold at most **10** editable sets per workspace at once (merged/abandoned ones don't count) — past that, every create/withdraw/restore fails with `set_limit`.

**A change set with no members left is deleted immediately, not left empty.** Discard a set's only draft, or undo its only staged delete, and the set's row is gone — `GET` on its pid then returns a generic `{"error":"entity not found","code":"not_found"}` (see [Things that surprised us](#things-that-surprised-us) for why that message, specifically, is different from every other "not found" in this area).

## There is no "create a change set" call

A change set is created lazily, the first time you touch an entity — `POST .../flow/create`, a draft save, a staged delete, whatever. If you have no active set in that workspace, one is created for you and becomes active. There's nothing to call up front.

```
POST /workspace/1/flow/create  {"name":"orders_sync"}
→ {"status":true,"draft":true,"changeSetPid":3,"changeSetStatus":"open"}
```

A brand-new entity like this lives in a **pending** table until merge — it already shows up in ordinary list/search calls for the user who created it (so an agent working through one session sees its own pending work immediately), but nobody else sees it, and it isn't live for anyone until the set merges.

## A member's op

Every entity inside a change set — called a "member" — is one of:

| Op | What it is | Carries |
|---|---|---|
| `create` | A brand-new entity, in the pending table until merge. | `applied` (false until merged, then true — it stays in the listing afterward) |
| `edit` | A draft of a live entity. | `baseVersion` (pinned when drafted/rebased), `currentVersion` (base's live version right now), `draftVersion` (bumped on every save) |
| `delete` | A staged delete of a live entity — the live row stays visible to everyone else until merge. | — |
| `restore` | A staged bring-back of a soft-deleted entity. | `newName` if the old name is now taken |

## Draft actions

**Ensure a draft exists** (what an "Edit" action does) — idempotent, returns the existing draft on a second call:

```
POST /workspace/1/draft/ensure  {"kind":"flow","pid":1}
→ {"status":true,"draft":true,"changeSetPid":4,"baseVersion":1,"draftVersion":1}
```

**Save a draft's content:**

```
POST /workspace/1/draft  {"kind":"flow","content":"<json>","pid":1,"draftVersion":1,"changeSetPid":4}
→ {"status":true,"draft":true,"changeSetPid":4,"baseVersion":1,"draftVersion":2}
```

`draftVersion` in the request is the version your editor last loaded; a mismatch (someone/something else saved first) is a plain version-conflict error, not a coded one. If you pass `changeSetPid` and that set turns out to be `merged`/`in_review`/gone, you get a coded error instead of a silent surprise (`set_merged`/`set_locked`/`not_found` — see the table below).

**Check staleness** — whether base has moved since this draft was pinned:

```
GET /workspace/1/draft/stale?kind=flow&pid=1
→ {"status":true,"info":{"draftBaseVersion":1,"liveVersion":2,"stale":true,"deleted":false}}
```

`info` is `null` (not an empty object) when you have no draft of that entity. `deleted:true` is a separate, terminal case — when the live row is gone entirely, `stale` is left `false`; that's a "this was deleted out from under you" situation, not a rebase situation.

**Rebase** (re-pin to the current live version — content is untouched, only the base pointer moves):

```
POST /workspace/1/draft/rebase  {"kind":"flow","pid":1}
→ {"status":true,"rebased":true,"changeSetPid":4,"baseVersion":2,"draftVersion":2}
```

There's no server-side confirmation step on rebase itself — it's a single unconditional call. (The studio UI puts its own "this can't be undone" dialog in front of it; that's a client-side courtesy, not an API requirement.)

**Discard a draft:**

```
POST /workspace/1/draft/discard  {"kind":"flow","pid":1}
→ {"status":true}
```

404 (`"There is no draft of <kind> <pid> in your change set."`) if there's nothing to discard. If this was the set's last member, the set itself disappears (see above).

**Read base content** (what's live right now — never the draft, useful for a diff view):

```
GET /workspace/1/draft/base?kind=flow&pid=1
→ {"content":"<json>","version":2}
```

## Staging a delete or restore

**Stage a delete:**

```
POST /workspace/1/draft/delete  {"kind":"flow","pids":[1],"discardDraft":false}
→ {"status":true,"changeSetPid":8,"staged":[1],"withdrawn":null}
```

`withdrawn` lists any pids that were brand-new pending creates — those get withdrawn outright rather than "staged for delete," since there's no live row to delete yet.

**Stage a restore** of something soft-deleted:

```
POST /workspace/1/draft/restore  {"kind":"flow","pid":1,"newName":"optional"}
→ {"status":true,"changeSetPid":10}
```

**Undo either**, before merge:

```
POST /workspace/1/draft/undo-delete   {"kind":"flow","pid":1}  → {"status":true}
POST /workspace/1/draft/undo-restore  {"kind":"flow","pid":1}  → {"status":true}
```

**See what's in the trash** (and whether your own active set already stages a restore of it):

```
GET /workspace/1/trash
→ {"rows":[{"kind":"flow","pid":1,"name":"...","version":2,"deletedAt":"...","deletedBy":1,"deletedByName":"admin","pendingRestore":false,"restoreName":null}]}
```

## The confirmation pattern: repeat the call, not a token

This system never hands back an opaque confirmation token. Every risky action is instead: call → get a coded 4xx that names exactly what's at risk → repeat the identical call with one field added that says you've acknowledged it.

- **Deleting an entity that has your own draft** — first call omits `discardDraft` (or sets it false) and gets `has_draft`; add `"discardDraft":true` and it succeeds, silently dropping the draft.
- **Restoring something whose name is now taken** — first call gets `name_taken` with `details.needsNewName:true`; add `"newName":"..."` and it succeeds.
- **Restoring an abandoned change set whose pending-create names now collide** — gets `name_taken` with `details.conflicts:[{kind,pid,name}]`; retry with `"names":[{"kind","pid","name":"<new name>"}]` for each listed conflict.
- **A reviewer deciding against a stale view** — `submission_changed` carries the current `submittedAt`; reload the review, then resend the decision with that fresh value.

One case has **no override flag at all**: editing an entity that already has a staged delete in the same set fails with `pending_delete`, and the only way through is to call `undo-delete` first — there's nothing to "confirm" your way past.

There is also **no hard-delete endpoint anywhere in this subsystem.** Every delete is the soft-delete-via-change-set mechanism above; permanent removal happens only through unexposed background purge jobs (trash after roughly 90 days, abandoned/merged change sets on a longer window) — nothing you can call directly.

## Submitting, reviewing, deciding

**List your change sets** (and the workspace-wide counters the UI uses for its badges):

```
GET /workspace/1/changeset
→ {"rows":[{...ChangeSetSummary}],"inReview":0,"changesRequested":0,"onHold":1}
```

Each summary carries `pid, status, isActive, submittedAt, createdAt, lastEditAt, abandonedAt, reviewerGroups[], webhookPids[], note`, plus `edits, creates, deletes, restores, changes` (`changes` is the sum, computed server-side).

**Submit:**

```
POST /workspace/1/changeset/3/submit  {"groups":[1,2],"note":"text","webhooks":[5,6]}
→ {"status":true,"submittedAt":"2026-12-21T06:09:49Z","warnings":[]}
```

`groups` is which reviewer groups can decide it — every one of those groups must itself hold `changeset:approve` and have at least one active member, or submit fails with `groups_invalid`. `groups` may be left empty only if the caller is the tenant's super user.

**Read it for review** (reviewer or the author themselves):

```
GET /workspace/1/changeset/3/review
→ {...everything the owner sees, plus: workspacePid, workspace, ownerPid, ownerName, canDecide, cannotBecause?, problems[], warnings[],
    members: [{..., before:"<json>", after:"<json>", changedSinceReview:false}]}
```

`before`/`after` are the full content strings — a reviewer's diff view needs no extra fetch. `changedSinceReview` is true if a member changed after the caller's own last "request changes" on this set.

**Approve** — the `submittedAt` you send must exactly equal the live value (time equality, the guard against deciding a stale view — see `submission_changed` above):

```
POST /workspace/1/changeset/3/approve  {"submittedAt":"2026-12-21T06:09:49Z","comment":""}
→ {"status":true,"result":{"updated":0,"created":1,"deleted":0,"restored":0}}
```

**Request changes** (comment required, non-empty) or **discard** (comment optional):

```
POST /workspace/1/changeset/3/request-changes  {"submittedAt":"...","comment":"required text"}  → {"status":true}
POST /workspace/1/changeset/3/discard          {"submittedAt":"...","comment":"optional"}       → {"status":true}
```

Request-changes sets status to `changes_requested` (the owner resumes it to edit further); discard sets status to `abandoned` — the same terminal status an owner's own `abandon` produces.

**Owner lifecycle**, all `POST /workspace/1/changeset/3/{hold,resume,abandon,withdraw}` → `{"status":true}`.

**Restore an abandoned set** (within the 90-day window):

```
POST /workspace/1/changeset/3/restore  {}
→ {"status":true}   (or 409 name_taken if a pending create's name is now live elsewhere — see the confirmation pattern above)
```

A restored set comes back `open`, never active — you have to `resume` it yourself.

**A reviewer can't decide their own set** — except the tenant's super user, who is explicitly exempted (otherwise a tenant with a single approver could never merge anything). A non-superuser hitting this gets `own_set` (403): `"You cannot decide a change set you authored. Another reviewer has to."`

**Merging is one transaction**: lock the set, lock every base row it touches (sorted by kind then pid, to avoid cross-merge deadlock), re-check everything under those locks, apply drafts, promote pending creates into base at version 1 (keeping their pids), apply staged deletes/restores, mark the set `merged`. If a late collision is caught only at that final step (a race with someone else's concurrent live create), it rolls back and sends the set back to the author the same way an ordinary check failure would.

**No history is kept across a merge** — there's no version-history endpoint for what a merge changed, only the before/after diff available while a set is still in review. Don't assume one exists.

## Problems and warnings

Checked at submit time and re-checked under lock at merge time. A **problem** blocks submit/merge; a **warning** doesn't.

| Type | Blocks? | Meaning | Details |
|---|---|---|---|
| `stale` | yes | The entity changed in base since this draft/op was staged. | `{baseVersion, currentVersion, lastUpdated}` |
| `deleted` | yes | The entity's base row is gone. | `{reason:"gone"\|"deleted", deletedAt?}` |
| `name_taken` | yes | A `create` or `restore`'s name is now used live. | `{op}` |
| `missing_reference` | yes | A drafted/pending flow or collection references something neither in base nor created by this same set. | — |
| `invalid_definition` | yes | A flow/collection's content doesn't parse as a valid definition. | — |
| `dead_end` | **no — warning only** | A member references something deleted in base, or deleted by this same set. | — |

## Error codes, verbatim

| Code | HTTP | Message | Details |
|---|---|---|---|
| `submit_blocked` | 409 | `the change set cannot be submitted: 1 problem(s)` | `{problems[], warnings[]}` |
| `comment_required` | 400 | `Say what needs to change.` | — |
| `submission_changed` | 409 | `The change set was submitted again since you looked at it. Reload it to review what changed.` | `{submittedAt}` |
| `set_locked` | 409 | `Change set #4 is in review, so its drafts are read-only. Withdraw it to edit.` | `{changeSetPid}` |
| `set_discarded` | 409 | `Change set #4 was discarded.` | `{changeSetPid}` |
| `set_merged` | 409 | `Change set #5 was merged. This entity is now the live version.` | `{changeSetPid, approvedBy, mergedAt, currentVersion}` |
| `set_limit` | 409 | `You already have 10 change sets in this workspace. Merge, discard or abandon one before starting another.` | `{limit:10}` |
| `groups_invalid` | 400 | `Every reviewing group must hold the approve permission and have an active member in this workspace.` | `{groups:[<bad pids>]}` |
| `has_draft` | 409 | `"<name>" has a draft in your change set. Deleting it discards the draft; confirm to continue.` | `{kind,pid,name,changeSetPid}` |
| `pending_delete` | 409 | `This entity has a delete staged in your change set, so it cannot be edited. Undo the delete first.` | — (no override field — undo the delete instead) |
| `not_deleted` | 409 | `"<name>" is not deleted, so there is nothing to restore.` | — |
| `name_taken` (one entity) | 409 | `The name "<name>" is in use. Choose a new name for the restored <kind>.` | `{name, needsNewName:true, kind, pid}` |
| `name_taken` (change-set restore) | 409 | `Some new entities in this change set have a name that is now taken. Choose a new name for each.` | `{conflicts:[{kind,pid,name}]}` |
| `own_set` | 403 | `You cannot decide a change set you authored. Another reviewer has to.` | — |
| `not_found` (service-level) | 404 | `That change set was not found.` | — |
| `not_found` (undo, nothing staged) | 404 | `There is no staged <op> of <kind> <pid> in your change set.` | — |
| `not_found` (discard, no draft) | 404 | `There is no draft of <kind> <pid> in your change set.` | — |

## Things that surprised us

- **A change set that was auto-deleted (its last member removed) surfaces a different error than every other "not found" here.** `GET` on its pid doesn't return the service's own `"That change set was not found."` — it returns the generic `{"error":"entity not found","code":"not_found"}` from the workspace-membership/ownership middleware, because that layer independently checks every `setPID`-shaped path parameter against the database *before the route handler runs*, and the row is genuinely gone (not just status-flagged). Every other "not found" case in this area goes through the route handler and gets the nicer, specific message; this one short-circuits earlier. If you're debugging "why does this 404 look different," that's why.
- **Reviewer groups and webhooks are remembered per set**, so a resubmit after `changes_requested` defaults to the same reviewers and the same webhook choices as last time.
- **Webhook notifications never carry the comment text or a link** — they're a "something happened" ping (`submitted`/`merged`/`sent_back`/`discarded`), sent best-effort (one retry, failures only logged, never block the action).
- **A pending (not-yet-merged) `create` is indistinguishable in shape from a live row** in an ordinary list call, for the user who created it — that's deliberate (so your own in-progress work doesn't look broken), but it also means "is this live yet?" can't be answered from the list response alone; check the change set's own status.
