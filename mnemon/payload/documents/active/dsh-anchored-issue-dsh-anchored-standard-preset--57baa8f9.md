---
id: "57baa8f9-9667-42c3-b607-b0624034eaf4"
title: "DSH anchored issue — dsh-anchored-standard preset investigation"
description: "Investigation findings for the \"let fix dsh anchored\" request: workspace reference state, memory-log pending item, and what's blocked."
status: "active"
created_at: "2027-01-02T01:25:28.124Z"
updated_at: "2027-01-02T01:25:28.124Z"
content_hash: "79c3faa38c5a4ca6d21ae102d3022a1d1a72bbf9065defe973cccd9da6096fde"
source_paths:
  - "~/.dsh/workspace/reference/dsh-anchored-issue.md"
  - "~/.dsh/workspace/memory-log.md"
session_ids:
  - "mnemon-review-v1-8ddb8c8c-e82e-4cc5-8527-3d40f7305bc1"
memory_body_ids:
  []
---

# DSH anchored issue — investigation handoff

## Context

User request: "let fix dsh anchored" — fix a DSH anchored panel/component not loading issue.

## Key findings

**Project:** `dsh-anchored-standard` — a frozen community DeepSeek Harness preset.
- Source repo: `/root/Documents/dsh-anchored-standard/` (git repo, branch `main`, frozen since 2026-09-10; V4 Pro retired)
- Bundle: `/root/Documents/dsh-anchored-standard-bundle/` (contains `cordis.patch.yml` + `.mjs` plugin files)
- Bundle installed in any DSH profile: **no** — neither `headless` nor `web` profile has it enabled

**Workspace memory:** `~/.dsh/workspace/` (git repo, branch `master`, clean)
- `memory-log.md`: records a staged pending item `pending/2026-12-29-user-dsh-anchored-issue-not-loading.md` about the dsh anchored issue not loading fix (details TBD)
- `reference/dsh-anchored-issue.md`: stub reference file; all four confirmation items unfilled:
  1. Which component isn't loading
  2. Symptom & trigger condition
  3. Fix (file change / issue / PR ref)
  4. Verification method
- `pending/` directory: empty — the staged pending file referenced in memory-log.md is missing
- `reference/skills/_about.md`: skill memory rules (not directly relevant)

## Blocker

The assistant could not proceed without user confirmation of the four items above. No fix was applied, no documentation was completed, and no commit was made. The conversation ended waiting for user input.

## Source paths

- `~/.dsh/workspace/reference/dsh-anchored-issue.md`
- `~/.dsh/workspace/memory-log.md`
