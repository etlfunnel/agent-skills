---
name: etlfunnel-workflow
description: Reference for ETLFunnel's multi-user development process — how an edit becomes a draft inside a change set, how a change set is submitted, reviewed, and merged; how a release ("package") is cut as a whole-workspace snapshot and promoted through staging and production via direct take/sign-off; and how tenants, workspaces, groups, and permissions scope who can do what. Use this whenever the user asks about change sets, drafts, review/approval, releases, packages, stages (staging/production), hub bindings, workspaces, groups, permissions, or why an entity edit or MCP action behaved differently than expected in a multi-user ETLFunnel project. Trigger on any mention of a change set, draft, "in review", release, package, stage, staging, production, sign-off, workspace, or permission error.
---

# ETLFunnel's multi-user workflow

This is the **process** layer: how a change moves from one person's draft to something everyone runs, in a studio where several people work in the same workspace at once. It is a separate concern from [etlfunnel-hooks](../etlfunnel-hooks/SKILL.md) (how to write the Go code of a hook) and [etlfunnel-connectors](../etlfunnel-connectors/SKILL.md) (how a connector behaves) — those are the code layer; this is the layer around it.

**Read this first, always:** every action described here was tested directly against a running studio instance in December 2026. The one fact that changes how you should use any of it —

**An AI agent calling ETLFunnel's MCP tools can create and edit drafts, but cannot submit, approve, reject, merge, cut a release, or take/sign off a stage.** Those decision-making routes are registered in the server *after* the MCP tool-list snapshot is taken, specifically so they are unreachable by an agent — this is a deliberate design choice (the code's own comment: "the approval workflow is UI only"), not a gap. If you're an AI assistant working through MCP: you can get a change as far as "submitted," then a human has to open the studio UI to decide it, cut a release, or promote a stage. Don't attempt those calls, and don't tell a user you did something you can't have — tell them what's ready for them to approve instead.

The plain REST routes behind the same actions (`/​:tenant/workspace/:workspacePID/changeset/...`, `/release/...`, `/stage/...`) are not MCP-gated, so a script or a human using `curl`/the UI can still drive the whole lifecycle; only the MCP tool surface is restricted.

## When to read which reference file

- **An edit isn't showing up live, "draft," "change set," "stale," or anything about submitting/reviewing/merging an edit**: read `references/changesets-and-drafts.md`. It covers the change-set/draft lifecycle, every status and problem/warning type, the exact API shapes, and the "repeat the call with an added field" confirmation pattern this system uses instead of confirmation tokens.
- **"Release," "package," "stage," "staging," "production," "sign off," "promote," or a hub-binding question**: read `references/releases-and-stages.md`. Also read it if the user says "package" — that's the human word for a release; there is no separate package entity.
- **A permission error, "workspace not found" where you expected a different error, a question about who can do what, tenants vs. workspaces, groups, or runners**: read `references/workspace-and-access.md`.

Read only the file the question needs.
