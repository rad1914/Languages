---
id: "2cf40a4b-97f2-4d8a-811d-c8d2dd792edc"
title: "TikTok Schedule Discrepancy & Rate-Limit Blocker — Pending Correction"
description: "Handoff of TikTok audit findings: 3 new videos published immediately instead of scheduled for 09:30/15:33/19:30, HTTP 429 rate limit blocking correction, 3 filenames unmatched; remediation steps after rate limit lifts."
status: "active"
created_at: "2027-01-02T18:51:53.652Z"
updated_at: "2027-01-02T18:51:53.652Z"
content_hash: "6adb2b165b70b0e777bb7f9805b417f3c1b730c5931895a801ee1d7f2dde843e"
source_paths:
  - "gemini-video/VIDEO_IDEAS_LOG.md"
  - "scripts/tiktok-flow/README.md"
session_ids:
  - "mnemon-review-v1-74b83547-ea2c-43a7-b4a5-a21402db78ff"
memory_body_ids:
  []
---

# TikTok Schedule Discrepancy & Rate-Limit Blocker — Pending Correction

## Situation (2027-01-02)

The 3 new TikTok videos intended to be **scheduled** for 09:30 / 15:33 / 19:30 (GMT+0, visibility Friends) were actually **published immediately** at 04:15–04:20 (GMT-6) on Jan 2, 2027. The pipeline is therefore **not** fully scheduled on TikTok despite an earlier completion record.

## Evidence from checkpoint

| Video | Intended schedule | Actual state | Privacy | Notes |
|-------|------------------|--------------|---------|-------|
| `fotosintesis_ninos_90s_60fps.mp4` | 09:30 | Published Jan 2, 04:15 AM GMT-6 | Not verifiable | Wrongly scheduled |
| `tardigrados_resistentes_90s_60fps.mp4` | 15:33 | Published Jan 2, 04:20 AM GMT-6 | Not verifiable | Wrongly scheduled |
| `aurora_boreal_90s_60fps.mp4` | 19:30 | Published Jan 2, 04:20 AM GMT-6 | Not verifiable | Wrongly scheduled |

## Blocker

TikTok rate limiting (HTTP 429 — too many requests) blocked both `tiktok-schedule-fixer` and `tiktok-status-checker` subagents. No TikTok write operations can be performed until the limit lifts (typically 15–60 minutes).

## Related findings

- 9/12 videos confirmed uploaded to TikTok by exact filename.
- 3 videos appear under descriptive titles but exact filename mapping unconfirmed:
  - `radiacion_cherenkov_60fps.mp4` → `#EfectoCherenkov`
  - `sonoluminiscencia_60fps.mp4` → `#Sonoluminiscencia` (Dec 26, 2026)
  - `sonoluminiscencia_90s.mp4` → same descriptive title, mapping unclear
- TikTok Studio virtualizes the posts list (~7 rows visible per DOM pass); results consolidated across multiple scrolled sessions.
- YouTube: 3/3 videos scheduled correctly (09:30 / 15:33 / 19:30, Público visibility).

## Pending remediation (after rate limit lifts)

1. Delete the 3 incorrectly published TikTok copies.
2. Re-upload each video with visibility **Friends** and correct schedule (09:30 / 15:33 / 19:30 GMT+0).
3. Verify each with `tiktok-verify.js`.

## Related documents

- `bcafd8ba-a8bd-44f6-91c1-5ce11e807f82` — Pipeline completion & full video inventory (claims TikTok 3/3 scheduled; contradicted for the 3 new videos by this checkpoint).
- `72218ca9-acdf-46ce-bfff-c7d27bf808d3` — TikTok Studio scheduled posting flow (Friends minimum visibility, GMT+0 default, time-picker DOM gotchas).

## Source paths

- `gemini-video/VIDEO_IDEAS_LOG.md`
- `scripts/tiktok-flow/README.md` (`tiktok-upload-schedule.js`, `tiktok-verify.js`)
