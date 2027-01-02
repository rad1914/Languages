---
id: "a452f427-ce93-4f77-b602-b3b6c0aea2b8"
title: "DSH anchored-standard bundle fix — invalid tool-subagent-list-agents entry removed"
description: "Root cause and fix for the anchored-standard preset not loading: cordis.patch.yml referenced a non-existent ./list-agents subpath export of @deepseek-ai/dsh-tool-subagent-control; list_agents is already registered via registerListAgents(ctx) in the plugin apply(). Entry removed and verified."
status: "active"
created_at: "2027-01-02T02:08:17.022Z"
updated_at: "2027-01-02T02:08:17.022Z"
content_hash: "e3e85ad5584221acfe3279da4656af37e72c2bdad25ce97d3c48a44e57414992"
source_paths:
  - "~/.dsh/workspace/reference/dsh-anchored-issue.md"
session_ids:
  - "mnemon-review-v1-33fcdc31-240d-41b2-95ac-b13f88aec54d"
memory_body_ids:
  []
---

# DSH anchored-standard preset fix — invalid tool-subagent-list-agents entry removed

## Context

Delegated review of completed checkpoint ("let fix dsh anchored"). The DSH anchored-standard preset was not loading. Investigation traced two problems, both in the bundle `@local/dsh-anchored-standard` installed via `cordis.patch.yml`.

## Root cause (verified from checkpoint)

**Problem 1 — missing dependency (fixed earlier):** `cordis.patch.yml` line 11 referenced `@deepseek-ai/dsh-agent-preset`, which was not installed in the web profile `node_modules`, so `preset-anchored-standard` could not register. Fixed by installing `@deepseek-ai/dsh-agent-preset@0.4.0-rc.1` into the web profile (`package.json` and `pnpm-lock.yaml` updated).

**Problem 2 — invalid subpath export (this fix):** `cordis.patch.yml` contained:
```yaml
- id: tool-subagent-list-agents
  name: '@deepseek-ai/dsh-tool-subagent-control/list-agents'
```
`./list-agents` is not exported by `@deepseek-ai/dsh-tool-subagent-control` (exports are only `.`, `./src/*`, `./package.json`, `./locale/*.json`), producing `ERR_PACKAGE_PATH_NOT_EXPORTED` and log `tool-subagent-list-agents (@deepseek-ai/dsh-tool-subagent-control/list-agents): never started`. In fact `list_agents` is already registered by the main plugin entry through `registerListAgents(ctx)` called inside `apply()` at `index.js:239`, so the separate bundle entry is unnecessary and harmful.

## Fix applied

Removed the `tool-subagent-list-agents` entry from `/root/Documents/dsh-anchored-standard-bundle/cordis.patch.yml` (previously around lines 202-203). Verified the edit: file now transitions from `tool-subagent-control` directly to `tool-subagent` around lines 195-214.

## Verification

- DSH restarted, new PID 379942.
- Web GUI listening on `100.126.46.63:3080` (authenticated 401 response).
- Latest startup log at review time had not yet refreshed to the new run; confirm anchored-standard preset loads in the Web GUI at http://100.126.46.63:3080.

## Workspace records updated

- `~/.dsh/workspace/reference/dsh-anchored-issue.md` — updated with full root cause and fix (both problems).
- `~/.dsh/workspace/memory-log.md` — append line recorded.
- Git commit `45e09a2` "memory: update dsh-anchored-issue fix with corrected root cause" on `~/.dsh/workspace/` master.

## Related

- `57baa8f9-9667-42c3-b607-b0624034eaf4` — older investigation stub for the same anchored issue; predates the fix and states no fix was applied. Superseded by this document.

Source path: `~/.dsh/workspace/reference/dsh-anchored-issue.md`
