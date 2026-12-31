---
id: "799c14d9-7b83-4458-bb44-674cc52c0150"
title: "TikTok Studio Private Upload Flow (kiosk Chrome)"
description: "Reusable procedure + DOM selectors for publishing a video privately (Only you) via TikTok Studio upload in the kiosk Chrome, including the blocking content-checks modal and combobox/listbox structure."
status: "active"
created_at: "2026-12-31T03:08:05.123Z"
updated_at: "2026-12-31T03:08:05.123Z"
content_hash: "0daecd52283044c7cf952b854df404c2737002044563db8094ceb2bc06ae3807"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-890e6184-565d-4b77-bee5-b2378cf468da"
memory_body_ids:
  []
---

# TikTok Studio Upload — Privacy "Only you" Procedure

## Context
Kiosk Chrome (logged-in) automation of `https://www.tiktok.com/tiktokstudio/upload` to publish a video as private. Verified end-to-end Dec 31, 2026 (post `estatica_tv_big_bang_60fps`, Posts 63).

## Key Findings

### Blocking modal
- A modal **"Turn on automatic content checks?"** can appear and block the page (`role=dialog`, class `TUXModal common-modal`). Dismiss with **Cancel** — do NOT enable checks unless asked.

### Privacy selector ("Who can see this post")
- Located inside `[data-e2e="video_visibility_container"]` (class `view-auth-container`).
- Trigger is `button[role=combobox][aria-haspopup=dialog]` with `data-open="false|true"`, text = current value (default `Everyone`).
- Click trigger → opens a `role=dialog` wrapper containing `role=listbox` (`.Select__contentWrapper`, `aria-multiselectable="false"`).
- Options are `role=option` items (`.Select__item`, `data-value="\"0\"|\"1\"|\"2\""`):
  - `Everyone` (value `"0"`, default, has CheckBold icon)
  - `Friends` / "Followers you follow back" (value `"2"`)
  - `Only you` (value `"1"`) ← private
- Click the `role=option` with text `Only you`; trigger then shows `Only you`.

### Gotchas
- Clicking the trigger while the listbox is already open **closes** it (toggle). Check `aria-expanded` before clicking.
- Option divs nest multiple ways (`role=option` > `.select-option` > `span.TUXText`); target `[role="option"]` by exact text.
- `listboxOptions` query returned empty in one pass — fall back to reading the `.Select__contentWrapper` innerHTML and matching `role=option` nodes.

### Publish flow
1. Upload video; wait for processing.
2. Dismiss any blocking modal (Cancel).
3. Set privacy via combobox → `Only you`.
4. Click **Post**. Page redirects to `/tiktokstudio/content`; new post appears with Privacy `Only me`, initially "Content under review" → becomes published after review clears (~80s in checkpoint).
5. Poll the content list (5s interval) until the row shows a creation timestamp instead of "Content under review".

## Notes
- Description defaults to the filename; edit if a caption is wanted.
- Upload leaves the video processing/analyzing in background; verify privacy shows `Only me` in the Posts list.
