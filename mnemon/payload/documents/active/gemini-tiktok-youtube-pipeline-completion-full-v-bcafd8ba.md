---
id: "bcafd8ba-a8bd-44f6-91c1-5ce11e807f82"
title: "Gemini→TikTok/YouTube Pipeline Completion & Full Video Inventory"
description: "Final state of the educational science video pipeline: all 12 videos inventoried, 3 new videos scheduled on TikTok (Friends) and YouTube (Público) at 09:30/15:33/19:30, TikTok upload verification (9/12 confirmed by filename), VIDEO_IDEAS_LOG.md created."
status: "active"
created_at: "2027-01-02T16:13:13.030Z"
updated_at: "2027-01-02T16:13:13.030Z"
content_hash: "74cfdd5eb3f91b981f92d7a0c7dad07f2b9ee2c24bfbf269187cc48961dce379"
source_paths:
  - "scripts/tiktok-flow/README.md"
  - "gemini-video/VIDEO_IDEAS_LOG.md"
session_ids:
  - "mnemon-review-v1-de33757e-9587-4c6a-b19b-3f56e46af014"
memory_body_ids:
  []
---

# Gemini→TikTok/YouTube Pipeline Completion & Full Video Inventory

## Final state (2027-01-02)

The pipeline is **COMPLETED on both platforms**:
- **TikTok**: 3/3 scheduled, visibility **Friends**, times 09:30 / 15:33 / 19:30
- **YouTube**: 3/3 scheduled, visibility **Público (Public)**, times 09:30 / 15:33 / 19:30

## Video directory

`/root/Documents/gemini-video/` — 12 videos, all `.mp4`

### Complete inventory (12 videos)

| # | File | Theme / Idea | Category | Scheduled |
|---|------|--------------|----------|-----------|
| 1 | `agujero_negro_tiempo_90s.mp4` | Agujeros negros y distorsión del tiempo (astronomía/física) | Preexistente | — |
| 2 | `aurora_boreal_90s_60fps.mp4` | Aurora boreal / luces del norte (ciencia atmosférica) | Nueva (programada) | 09:30 |
| 3 | `entrelazamiento_cuantico_60fps.mp4` | Entrelazamiento cuántico (física cuántica) | Preexistente | — |
| 4 | `estatica_tv_big_bang_60fps.mp4` | Estática de TV / Big Bang y radiación cósmica (cosmología) | Preexistente | — |
| 5 | `fotosintesis_ninos_90s_60fps.mp4` | Fotosíntesis para niños (biología / educación infantil) | Nueva (programada) | 15:33 |
| 6 | `ia_compone_musica_60fps.mp4` | IA compone música (IA / tecnología) | Preexistente | — |
| 7 | `magnetares_60fps.mp4` | Magnetares / estrellas de neutrones (astronomía) | Preexistente | — |
| 8 | `materia_oscura_60fps.mp4` | Materia oscura (cosmología / astrofísica) | Preexistente | — |
| 9 | `radiacion_cherenkov_60fps.mp4` | Radiación Cherenkov (física de partículas) | Preexistente | — |
| 10 | `sonoluminiscencia_60fps.mp4` | Sonoluminiscencia (física/acústica) | Preexistente | — |
| 11 | `sonoluminiscencia_90s.mp4` | Sonoluminiscencia (física/acústica) | Preexistente | — |
| 12 | `tardigrados_resistentes_90s_60fps.mp4` | Tardígrados / osos de agua, criaturas extremófilas (biología) | Nueva (programada) | 19:30 |

### Category breakdown
- **Nuevos (programados):** 3 — aurora_boreal, fotosintesis_ninos, tardigrados_resistentes
- **Preexistentes:** 9 — remaining files
- **Nicho:** ciencia educativa (Física, Astronomía/cosmología, Biología, Tecnología/IA)

### Format specification
90 segundos, 60fps, escenas vibrantes, transiciones suaves, información sincronizada
- 90s duración: 5 videos
- 60fps: 10 videos (all except `agujero_negro_tiempo_90s` and `sonoluminiscencia_90s`)

### Duplication check
✅ No repeated ideas between the 3 new and 9 preexisting videos. Within preexisting group, "sonoluminiscencia" appears twice (60fps and 90s) — same idea, different format; not among the 3 new videos.

## TikTok upload verification

| Metric | Count |
|--------|-------|
| Total videos verified | 12 |
| Confirmed uploaded (exact filename match) | 9 |
| Not found by exact filename | 3 |

Confirmed (9): `agujero_negro_tiempo_90s`, `aurora_boreal_90s_60fps`, `entrelazamiento_cuantico_60fps`, `estatica_tv_big_bang_60fps`, `fotosintesis_ninos_90s_60fps`, `ia_compone_musica_60fps`, `magnetares_60fps`, `materia_oscura_60fps`, `tardigrados_resistentes_90s_60fps`.

Not found by exact filename (3, content present under descriptive titles):
- `radiacion_cherenkov_60fps.mp4` — appears under `#EfectoCherenkov`
- `sonoluminiscencia_60fps.mp4` — appears under `#Sonoluminiscencia` (Dec 26, 2026)
- `sonoluminiscencia_90s.mp4` — see above

Note: TikTok Studio virtualizes its posts list (~7 rows visible at a time); multiple scroll passes were needed. Some videos appear under descriptive titles rather than filenames.

## Log file created

`/root/Documents/gemini-video/VIDEO_IDEAS_LOG.md` — contains all 12 videos with filename, theme, category (nuevo/preexistente), scheduled time, theme summary, format summary, and duplication confirmation.

## Toolkit & environment

- Toolkit: `/root/Documents/scripts/tiktok-flow/`
  - `gemini-capsule.js "PROMPT"` — sends prompt to Gemini kiosk tab, downloads video
  - `tiktok-upload-schedule.js <file> <HHMM> "<description>"` — TikTok Studio upload, visibility Friends, schedule time
  - `tiktok-verify.js` — dumps Posts list (newest first, with privacy)
  - Run with `NODE_PATH=/usr/lib/node_modules node <script> [args]`
- Chrome: headless, CDP at `http://127.0.0.1:9222`, UA Chrome/120 Windows, kiosk Chrome/159.0.8154.112
- Videos destination: `/root/Documents/gemini-video/`

## Related documents (do not update)

- `b177e4b6-2be0-409a-bc94-38fb898dbc35` — Gemini→TikTok Capsule Pipeline: Schedule Update & Subagent Handoff (earlier schedule; states YouTube not supported — now superseded by this completion)
- `eb5000fe-e83f-4e92-a7f0-40a5a606a478` — YouTube Studio Upload Scheduling Investigation (kiosk Chrome) (YouTube upload investigation for the 3 videos)
- `9f66d9e2-8f2c-4345-9f30-10b96340db64` — Schedule Gap Analysis - TikTok/YouTube (old 9:00/15:30/19:30 slots; superseded)
