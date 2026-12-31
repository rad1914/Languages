---
id: "72218ca9-acdf-46ce-bfff-c7d27bf808d3"
title: "TikTok Studio Scheduled Posting Flow (kiosk Chrome)"
description: "Reusable procedure + TikTok-side constraints for scheduling posts via TikTok Studio upload (kiosk Chrome), incl. Friends-minimum visibility, GMT+0 default, time-picker DOM-click gotchas; complements 799c14d9."
status: "active"
created_at: "2026-12-31T04:05:49.262Z"
updated_at: "2026-12-31T04:05:49.262Z"
content_hash: "42a43d1a31e60ba530b4fbba0657f042f3bcae735da333d9b1970b4ae955f7c1"
source_paths:
  - "gemini-video"
session_ids:
  - "mnemon-review-v1-111a9157-b8a7-4091-9c81-3c6bd4bf0f8f"
memory_body_ids:
  []
---

# TikTok Studio Scheduled Posting — Procedure (kiosk Chrome)

## Context
Kiosk Chrome (logged-in) automation of `https://www.tiktok.com/tiktokstudio/upload` to schedule posts for later instead of publishing now. Verified end-to-end Dec 31, 2026: three 60fps science videos scheduled for Dec 31, 2026 — `radiacion_cherenkov` 09:00 (Posts 64), `entrelazamiento_cuantico` 13:00, `materia_oscura` 20:00 — all privacy **Friends**, timezone **GMT+0 (UTC)**. See also `799c14d9-7b83-4458-bb44-674cc52c0150` (TikTok Studio Private Upload Flow, same kiosk Chrome; covers upload/privacy/publish mechanics).

## Hard constraints (TikTok-side)
- **Private videos cannot be scheduled** — attempting schedule with `Only you` is blocked ("Private videos can't be scheduled"). Minimum schedulable visibility is **Friends**.
- Scheduled posts keep server-side copies ("Allow your video to be saved for scheduled posting?" modal on switching to Schedule) → must click **Allow**.
- Schedule timezone defaults to **GMT+0 (UTC)**, not Mexico City (UTC-6); a timezone selector exists but was not changed.
- Description/caption field accepts arbitrary text with emoji/hashtags; set before scheduling.

## Procedure
1. Upload video; wait for processing.
2. Set privacy via `[data-e2e="video_visibility_container"]` combobox → `Friends` (see related doc for selector mechanics).
3. Switch to schedule mode: click **Schedule** — the "Allow your video to be saved for scheduled posting?" modal appears → click **Allow**.
4. Page shows the Agenda/Schedule view:
   - Date combobox `aria="Select date"` (default `Dec 31, 2026`), `role=combobox`.
   - Time combobox `aria="Select time"` (default `04:00`), `role=combobox`.
   - Final buttons: `Schedule`, `Save draft`, `Posts`.
5. Set time via the time picker (see gotchas), set description, click **Schedule**.
6. Verify: page redirects to `/tiktokstudio/content`; new row shows created date + time (e.g. "Dec 31, 9:00 AM (GMT+0) UTC") and `Friends` privacy. Posts counter incremented (64).

## Time picker gotchas (verified)
- Opens as two `role=listbox` columns (`TimePicker__column`): hours `00`–`23`, minutes in **5-minute steps** (`00 05 … 55`) only.
- Clicking an **hour** option closes the whole dropdown (hour sets, listbox collapses). Re-open and click the **minute** separately.
- Option rows below the viewport fold (measured y≈878 > 768) are not clickable by coordinates — coordinate click silently fails. Click the option element via DOM instead (`optionCount: 36` visible when open).
- After picking hour then minute in one pass, the trigger text updates (e.g. `09:00`); verify via the two `Select date`/`Select time` combobox texts, not via transient DOM state.
- Minute `00` click via DOM worked; coordinate clicks reported `minute 00: false`.
- If the picker refuses to open (`ariaExpanded: false`, empty listboxes), check for a blocking overlay/modal first, and confirm no modal is present (dialogs list was empty in the passing run).

## Description captions used (Dec 31, 2026)
- Radiación Cherenkov: "¿Por qué el agua brilla de AZUL sin fuego? 🔵 La radiación Cherenkov explicada from scratch ⚛️✨ #ciencia #cherenkov #fisica #cuantos #fyp"
- Entrelazamiento cuántico: "Dos partículas, un solo destino: el entrelazamiento cuántico explicado from scratch ⚛️✨ #fisica #cuantico #ciencia #fyp"
- Materia oscura: "El 85% del universo que NO podemos ver 🌌 Materia oscura explicada paso a paso #cosmos #darkmatter #ciencia #fyp"

## Open items at checkpoint close
- User had not yet chosen: switch the 3 scheduled posts to GMT-6 Mexico City, leave GMT+0, or republish as Only you now (loses scheduling).
- `sonoluminiscencia_60fps.mp4` (Dec 30 23:31, in `/root/Documents/gemini-video/`) was not scheduled; `estatica_tv_big_bang` and `ia_compone_musica` were already posted (Only me / Everyone).

## Source paths
- `/root/Documents/gemini-video/` (generated 60fps MP4s)
- `/root/Downloads/` (downloaded copies)
- Checkpoint events 2951–3157 (Dec 31, 2026)
