---
id: "9f66d9e2-8f2c-4345-9f30-10b96340db64"
title: "Schedule Gap Analysis - TikTok/YouTube"
description: "Analysis of current video scheduling gaps for 9:00, 15:30, 19:30 slots"
status: "active"
created_at: "2027-01-01T17:14:46.225Z"
updated_at: "2027-01-01T17:14:46.225Z"
content_hash: "25e90fddeb64a1b1fd38132d71ff81b9f4efe518ded49d81102b359428d07d04"
source_paths:
  - "gemini-video"
session_ids:
  - "mnemon-review-v1-05ca39b5-6045-4e40-becd-6ee644d48fe8"
memory_body_ids:
  []
---

# Schedule Gap Analysis

## Current TikTok Schedule (from checkpoint evidence)
- **9:00 AM (GMT-6)**: `radiacion_cherenkov_60fps.mp4` - ✅ Published
- **1:00 PM (GMT-6)**: `entrelazamiento_cuantico_60fps.mp4` - ✅ Scheduled
- **8:00 PM (GMT-6)**: `materia_oscura_60fps.mp4` - ✅ Scheduled

## Desired Schedule
User requests: **9:00, 15:30, 19:30** (timezone not specified, likely GMT-6 based on context)

## Gap Analysis
| Slot | Current | Desired | Status |
|------|---------|---------|--------|
| **9:00** | ✅ Cherenkov (published) | 9:00 | **OK** |
| **15:30** | ❌ (13:00 has entrelazamiento) | 15:30 | **MISSING** |
| **19:30** | ❌ (20:00 has materia_oscura) | 19:30 | **MISSING** |

## Available Unscheduled Videos
From `/root/Documents/gemini-video/`:
- `magnetares_60fps.mp4` (28.5 MB) - Not in current TikTok schedule
- `sonoluminiscencia_60fps.mp4` (61 MB) - Listed as "Publicado" in summary
- `ia_compone_musica_60fps.mp4` (53.9 MB) - Listed as "Publicado"

## Recommended Actions
1. **Fill 15:30 gap**: Use `magnetares_60fps.mp4` or generate new content
2. **Fill 19:30 gap**: Use remaining unscheduled videos or generate new content
3. **After gaps filled**: Create new video with no repeated idea
4. **Upload to next schedule slot**

## Notes
- Current schedules use GMT-6 timezone
- User wants 9:00, 15:30, 19:30 (may be local time or GMT-6)
- 3 videos already published/scheduled on TikTok
- 4 additional videos available in gemini-video directory
