---
id: "13ae14ed-3732-4930-9f4e-b42b0e2149d9"
title: "Kiosk Chrome/Xorg Reboot Recovery & Toolkit Consolidation"
description: "Reboot recovery for the kiosk Xorg/Chrome + CDP stack, why /tmp persistence fails (profile + scripts wiped, Google session lost), and the persistent toolkit location consolidating the Gemini/TikTok flow scripts."
status: "active"
created_at: "2026-12-31T21:12:54.605Z"
updated_at: "2026-12-31T21:12:54.605Z"
content_hash: "677e34e52ae4cdb15e79ee44c2cde80372a6296cfc87d3f33dd2eef7e05901ac"
source_paths:
  - "scripts/tiktok-flow/README.md"
session_ids:
  - "mnemon-review-v1-0c605815-06dc-4560-986f-c81c3cb34522"
memory_body_ids:
  []
---

# Kiosk Chrome/Xorg Reboot Recovery & Toolkit Consolidation

## Context
Kiosk stack on the arch server: Xorg on VT1 (`:0`) + kiosk Chromium with CDP on port 9222 (`--kiosk --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-profile-persistent`). Automation (Gemini capsule generation, TikTok Studio upload/schedule) connects via puppeteer at `http://127.0.0.1:9222`. See related docs: `72218ca9-acdf-46ce-bfff-c7d27bf808d3` (TikTok Studio scheduled posting) and `799c14d9-7b83-4458-bb44-674cc52c0150` (TikTok Studio private upload).

## Verified end-to-end Dec 31, 2026 (reboot incident)
Machine restarted mid-task (during a YouTube upload flow). Observed state after reboot:
- CDP port 9222 closed, no chromium processes; `xdpyinfo` → `unable to open display ":0"` (Xorg also dead).
- `/tmp/gemini-task/` gone → consolidated scripts moved to persistent path (see below).
- **Google session lost**: `studio.youtube.com` redirected to `accounts.google.com` signin; `gemini.google.com/app` served logged-out page ("Sign in"). Cause: the persistent Chrome profile is `/tmp/chrome-profile-persistent` — `/tmp` is wiped on reboot, so the "persistent" profile is NOT persistent across reboots. Re-login is required after every reboot (the TikTok session likewise; TikTok login previously recovered via password-reset + recovery-email code).

## Recovery procedure (verified)
1. Relaunch Xorg: `Xorg :0 vt1 -keeptty -nolisten tcp` (X.Org 1.26.1; `/etc/X11/xorg.conf`).
2. Relaunch kiosk Chrome: chromium `--no-sandbox --disable-gpu --user-data-dir=/tmp/chrome-profile-persistent --kiosk --remote-debugging-port=9222 --window-size=1366,768 <url>`.
3. Verify CDP responds at 127.0.0.1:9222 and the tab loads; expect a redirect to Google signin → **manual re-login required** before any YouTube/Gemini automation.

## Persistent toolkit (survives reboots; consolidated from wiped /tmp/gemini-task)
`/root/Documents/scripts/tiktok-flow/` (workspace: `Documents/scripts/tiktok-flow/`), documented in its `README.md`:
- `gemini-capsule.js "PROMPT"` — send prompt to Gemini kiosk tab, wait for new `<video>`, click the last "Descargar video" button; Chrome saves to `/root/Downloads`.
- `tiktok-upload-schedule.js <file> <hour> "<description>"` — upload to TikTok Studio, set visibility **Friends**, switch to Schedule, click **Allow**, set `<hour>:00`, set description, click Schedule.
- `tiktok-verify.js` — dump Posts list (newest first, with privacy).
- Run with `NODE_PATH=/usr/lib/node_modules node <script> [args]`.
- Frozen Marketplace proxy: direct gofile download links with cookies still fail — Chrome handles the download click instead. Direct `fetch()` of `contribution.usercontent.google.com` video URLs fails with TypeError (CORS); downloads must go through the Chrome session.

## MEMORY.md hygiene (same session)
Plaintext credentials had accumulated in MEMORY.md and were removed (including stale password entries); the flow pointer now references the toolkit. Note: `Documents/.env` still contains credentials and was left in place pending user decision; runtime memory is the wrong place for secrets regardless.

## Gotchas / lessons
- `/tmp` is wiped on reboot → never keep the only copy of scripts or the Chrome profile there; keep reusable scripts under `/root/Documents/` and expect to re-login Google/TikTok after every reboot.
- The README in the toolkit still names `/tmp/chrome-profile-persistent` as the profile path — accurate for a single boot, misleading across reboots; do not treat it as durable session storage.
- Interrupted YouTube upload (Dec 31, 2026): `magnetares_60fps.mp4` was accepted by YouTube Studio upload and reached the "Detalles" form (title auto-filled "magnetares 60fps", "¿niños?" required, saved as private) when the session was interrupted; visibility was never decided. Completion of that upload is a pending user decision, not a finished fact.
- Modal "Turn on automatic content checks?" appeared on upload — dismissed with Cancel; modal "Got it" dismissed the same way.
