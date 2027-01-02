---
id: "b177e4b6-2be0-409a-bc94-38fb898dbc35"
title: "Gemini→TikTok Capsule Pipeline: Schedule Update & Subagent Handoff"
description: "Durable handoff of the Gemini/TikTok capsule pipeline: updated publish times (9:30, 15:33, 19:30), toolkit and kiosk dependencies, two in-flight subagents awaiting results, and committed working-memory entries."
status: "active"
created_at: "2027-01-02T01:24:48.690Z"
updated_at: "2027-01-02T01:24:48.690Z"
content_hash: "4eaf4edeb023ba6e3dd25689b3f2a240beed1c0224bf04625328c455ceb9827f"
source_paths:
  - "scripts/tiktok-flow/README.md"
session_ids:
  - "mnemon-review-v1-3d002e68-9f59-46a9-abcd-ae0254f4baec"
memory_body_ids:
  []
---

# Gemini → TikTok Capsule Pipeline — Schedule Update & Subagent Handoff

Status: active — handoff in progress (subagent results pending)

## What changed
- Publish schedule updated to **9:30, 15:33, 19:30** (replaces 9:00, 15:30, 19:30 from the earlier gap analysis). No repeated ideas; fill gaps with new generation.
- Two subagents were started and were still **running at last check** (capacity 2/8): `video-generator` and `social-uploader`. Their results (generated video paths; TikTok upload/schedule status) were not yet collected — follow up to retrieve them.
- Pipeline context committed to Mnemon working memory in two entries (receipts 2027-01-02T01:17:28Z and 2027-01-02T01:20:01Z). No dedicated Memory Space could be created in this View (`memory-spaces/manage-spaces` action not offered), so context lives in session memory only.

## Toolkit (unchanged)
`/root/Documents/scripts/tiktok-flow/` (workspace `scripts/tiktok-flow/`), documented in its README:
- `gemini-capsule.js "PROMPT"` — sends prompt to the Gemini kiosk tab, waits for a new `<video>`, clicks the last "Descargar video" button; Chrome saves to /root/Downloads, then copy to /root/Documents/gemini-video/.
- `tiktok-upload-schedule.js <file> <HHMM> "<description>"` — uploads to TikTok Studio, visibility **Friends**, sets schedule time; private videos cannot be scheduled.
- `tiktok-verify.js` — dumps the Posts list (newest first, with privacy) to confirm uploads/schedules.
- Run with `NODE_PATH=/usr/lib/node_modules node <script> [args]`.
See `13ae14ed-3732-4930-9f4e-b42b0e2149d9` (Kiosk Chrome/Xorg Reboot Recovery & Toolkit Consolidation) for kiosk reboot recovery and the persistent toolkit location.

## Environment dependencies
- Kiosk Chrome on `DISPLAY=:0`, profile `/tmp/chrome-profile-persistent`, CDP at `http://127.0.0.1:9222`, with a `gemini.google.com` tab open. Subagents connect via CDP; if the kiosk is not running they block on connection.
- Videos destination: `/root/Documents/gemini-video/` (9 videos at checkpoint).
- gofile fallback: `curl -F "file=@<path>" https://upload.gofile.io/uploadFile`.

## Known limitations
- **YouTube is not supported** by the current toolkit — no YouTube upload script exists (`tiktok-upload-schedule.js` is TikTok only). The `social-uploader` subagent reports this explicitly.
- Schedule times shown as GMT+0 in the TikTok picker; kiosk timezone must match the intended audience or adjust manually (per toolkit README).
- `9f66d9e2-8f2c-4345-9f30-10b96340db64` (Schedule Gap Analysis) still lists the old 9:00/15:30/19:30 slots; treat its times as superseded by this document.

## Related documents
- `13ae14ed-3732-4930-9f4e-b42b0e2149d9` — kiosk/CDP recovery + toolkit consolidation
- `9f66d9e2-8f2c-4345-9f30-10b96340db64` — schedule gap analysis (old times; superseded)
