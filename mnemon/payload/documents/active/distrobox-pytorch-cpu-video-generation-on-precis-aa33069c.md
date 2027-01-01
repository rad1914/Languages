---
id: "aa33069c-35dc-4b0d-be5c-4542a77c62f3"
title: "Distrobox PyTorch CPU Video Generation on Precision 3620"
description: "Operating procedure and investigation results for AI video generation using Distrobox container and PyTorch CPU on Dell Precision 3620 workstation"
status: "active"
created_at: "2027-01-01T07:09:54.674Z"
updated_at: "2027-01-01T07:09:54.674Z"
content_hash: "2afa65aef0e321455ee98677e754c2735ede82b6f2fa4c23134f9f35507268cb"
source_paths:
  - "gemini-video"
session_ids:
  - "mnemon-review-v1-fdc02ece-e0f9-4fb5-9c94-32738f56b36e"
memory_body_ids:
  []
---

# Distrobox PyTorch CPU Video Generation

## Container
- `ia-video` from `ubuntu:24.04`; PyTorch 2.16.0 CPU-only; FFmpeg installed

## Results
- 6 videos: `/root/Documents/gemini-video/` (27–61 MB, 1080×1920, 60fps)
- TikTok: 3 videos scheduled 1 Jan 2027 (GMT-6)

## Performance
- CPU: i7-7700K, 8 threads; RAM: 11 GiB (6.3 GiB free)
- Tensor 1×3×128×128: 192 KB; no CUDA/MPS

## Key finding
Pre-generated videos operational; Distrobox+PyTorch CPU viable for basic inference; real I2V constrained by 11 GiB RAM.
