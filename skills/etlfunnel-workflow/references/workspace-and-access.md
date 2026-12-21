# Workspaces, groups, and access

Three nested layers scope who can do what: **tenant** (a whole deployed customer — one Postgres schema), **workspace** (a sub-division within one tenant's schema — most of what people mean by "workspace scoping"), and **group** (a tenant-level role, assigned to a user separately in each workspace they belong to). A **tenant super user** sits across all of it, bypassing every check.

Confirmed live against a running studio instance, December 2026.

## Contents

- [The three layers](#the-three-layers)
- [Groups and permissions](#groups-and-permissions)
- [Assigning a user to a workspace](#assigning-a-user-to-a-workspace)
- [How a request is actually checked](#how-a-request-is-actually-checked)
- [Runners](#runners)
- [Auth](#auth)
- [Error messages, verbatim](#error-messages-verbatim)

## The three layers

**Tenant** — identity (`sys_schema.users`) is the one table shared across every tenant; each user row is pinned to exactly one tenant's schema for life. Everything else below — workspaces, groups, assignments — lives entirely inside that tenant's own schema, invisible across a tenant boundary. The community edition is single-tenant; a multi-tenant deployment provisions each tenant's own super user separately.

**Workspace** — a sub-division within one tenant. A tenant can have any number of workspaces.

```go
Workspace{ PID, Name, DeletedTimestamp, PurgeSettings, LastUpdateTimestamp }
```

**Group** — a role, defined once **per tenant**, not per workspace: "an edit to it applies in every workspace it's assigned in." The same group (say, "Developer") can be assigned to the same user in several different workspaces independently. Six groups ship by default: **Viewer** (no permissions), **Developer**, **Reviewer**, **Release manager**, **Production approver**, **Operator** — plus any custom group you create (optionally seeded from an existing one's permission set).

## Groups and permissions

The full grantable catalog — 14 keys, nothing else exists to assign:

```
entity:edit, entity:rename, changeset:approve,
run:dev, run:staging, run:production, run:delete,
hub:dev:manage, hub:staging:manage, hub:production:manage,
release:cut, stage:staging:manage, stage:production:manage,
webhook:manage
```

Managing users or groups is never itself a permission — that's super-user-only, full stop, not something any group can be granted.

```
GET /groups       → {"rows":[{"pid","name","builtin","permissions":[...],"memberCount","workspaceCount"}]}
GET /permissions  → {"rows":[{"key","area","label"}]}   -- all 14, with the label each shows in the UI

POST /groups/create              {"name":"QA Editor","copyFromPid":2}   → {"group":{...}}
PUT  /groups/:groupPID/rename     {"name":"..."}                        → {"status":true}
PUT  /groups/:groupPID/permissions {"permissions":["entity:edit","run:dev"]}  → {"status":true}
DELETE /groups/:groupPID/delete   → {"status":true} or 409 if anyone still holds it
```

All of the above require the super user — group management is tenant-wide administration.

## Assigning a user to a workspace

One row per (user, workspace) — a user has exactly one group in any given workspace, but can belong to many workspaces, each with its own group:

```
POST /users/create  {"username","email","password","workspaces":[{"workspacePid":2,"groupPid":7}]}
→ {"user":{"pid":2,"username":"qauser","isSuperuser":false,"isActive":true,"workspaces":[{"workspacePid":2,"groupPid":7}]}}

PUT    /users/:userPID/workspaces/:workspacePID  {"groupPid": 3}   -- assign or change a group
DELETE /users/:userPID/workspaces/:workspacePID                   -- remove the assignment
GET    /workspace-members/:workspacePID          → {"rows":[{"userPid","username","groupPid","isActive"}]}
```

At least one workspace is required when creating a user (`workspaces: min=1`), and **a user's last remaining workspace assignment can't be removed** (`CodeLastAssignment`) — nor can a workspace be deleted while it's anyone's sole workspace (`CodeSoleMembers`, which names the blocking users in `details.users`).

**The super user has no rows in this table at all** — not "assigned everywhere," just exempt from the whole mechanism. `permission.Member`/`permission.Can` both hard-code "superuser → true" ahead of any lookup.

Request-time, a user's access is a simple shape rebuilt from the database on every request (not trusted from the JWT, so a deactivation or a group change takes effect immediately, not at next login):

```go
UserContext{ Username, TenantSchema, PID, IsSuperuser bool, Workspaces map[int]WorkspaceAccess }
WorkspaceAccess{ GroupPID, Permissions []string }
```

## How a request is actually checked

Two checks, both in middleware, both ahead of the route handler, both confirmed live with a second real user and a real login:

1. **Membership.** Any path with a `:workspacePID` segment is checked first: is the caller a member of that workspace (or the super user)? If not — **404**, not 403: `{"error":"workspace not found","code":"not_found"}`. A non-member can't even tell the workspace exists.
2. **Ownership of every other id in the path.** Every other path-embedded id (a flow pid, a connector pid, a run-job pid, ...) is checked against its own real workspace column. Mismatch — **404**: `{"error":"entity not found","code":"not_found"}`. This is what stops someone from taking an entity's pid from a workspace they're not in and reaching it by slotting it into a URL for a workspace they are in.

Confirmed live: a second user who belongs only to workspace 2 got workspace-not-found on workspace 1's URL, and entity-not-found when a flow that actually lives in workspace 1 was addressed via a workspace-2 URL (even though workspace 2 was their own workspace) — membership and per-entity ownership are two independent checks, and both ran.

If a route also requires a specific permission, the ownership check is deliberately deferred until *after* the permission check — so a caller who lacks the permission is told "you can't do that" (403) rather than "that doesn't exist" (404) first. Both checks still run before the handler either way; this only changes which error comes back first.

## Runners

Runners are **tenant-level — there is no workspace column on the runner table at all.** Any workspace in the tenant can dispatch to any runner of that tenant; what a runner claims is governed by its `tag` (`user`, `dev`, `staging`, `production`, or `release`), not by workspace.

A runner's `owner_user_pid` is null for a **shared** runner, or set for a personal one. Anyone signed in may register, reset, or delete a runner of their own — but **running a shared runner is effectively super-user-only**: the `runner:manage` permission key was removed from every existing group's permission set in one migration, and from the grantable catalog itself, so it can no longer be assigned to any group at all, custom or built-in.

## Auth

```
POST /auth/login  {"username","password"}  → {"accessToken","refreshToken","tenantCode"}
```

Stateless JWT — no server-side session store. `GET /auth/me` deliberately returns identity only (`{"pid","username","tenant","isSuperuser"}`); a caller's actual permissions and group per workspace come only from `GET /workspace/all`, never from the token or `/auth/me`. Regular username/password login works for any created user — no impersonation trick is needed to test as a second user.

## Error messages, verbatim

| Message | HTTP | When |
|---|---|---|
| `{"error":"workspace not found","code":"not_found"}` | 404 | Caller isn't a member of the workspace named in the URL. |
| `{"error":"entity not found","code":"not_found"}` | 404 | An id in the path belongs to a different workspace than the URL's. |
| `{"error":"super user access required"}` | 403 | A super-user-only route (group/user management, workspace create/delete), caller isn't one. |
| `N user(s) still hold this group. Give them another group first.` | 409 | Deleting a group still in use. |
| `This is the only workspace of <user>. Assign them to another workspace first.` | 409 | Deleting a workspace that's someone's sole one (`details.users` names them). |
| `A user needs at least one workspace. Assign another before removing this one.` | 409 | Removing a user's last workspace assignment. |
