---
id: "ce6ca358-2c7a-4db8-b43d-3bd3adb70c16"
title: "Arch Linux Clean Rebuild — Baseline & Recovery Plan (2027-01-02)"
description: "Baseline and recovery plan for the completed 2027-01-02 Arch Linux cleanup: what was removed, what was preserved, verification results, backup paths, and outstanding issues."
status: "active"
created_at: "2027-01-02T02:11:09.639Z"
updated_at: "2027-01-02T02:11:09.639Z"
content_hash: "e9413230a90c3b42a3b8a89fdaae134ad75035c8ae34ac5044f8c71580400b85"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-7fae9e52-0d44-442d-ab5f-bae93f8e93b1"
memory_body_ids:
  []
---

# Arch Linux Clean Rebuild — Baseline & Recovery Plan (2027-01-02)

Project artifact from the completed Arch Linux autonomous cleanup checkpoint. Backups live in `/var/backups/2027-01-02-cleanup/` (outside protected `/root`).

## State at baseline
- Arch Linux rolling (build 2026-12-24), kernel 7.3.11-arch1-2, x86_64, 8 cores, ~11 GiB RAM, 4 GiB swap
- `/` on `/dev/sdb2` (btrfs, 223 GiB, ~29 GiB used / 192 GiB free / 14%); `/mnt/sdk` LUKS-encrypted ext4 (869 GiB free, separate disk)
- Final: 41 explicit packages, 0 orphans, no systemd services removed; 463 total packages
- Journal vacuumed 248 → 96 MiB; pacman cache kept deliberately (1.3 GiB) for quick recovery
- `/tmp` NOT touched (personal working files from video automation sessions)

## Removed (15 explicit) → ~94 total with exclusive deps
firefox, gamescope, i3-wm, imagemagick, lightdm, lightdm-gtk-greeter, mesa-utils, nvtop, stress-ng, tigervnc, uv, vkmark, vulkan-tools, x11vnc, corepack. Verified no remaining explicit package depended on them.

## Preserved / verified intact
OpenSSH (sshd active), Distrobox (18→15 containers, 2 Up: dynamicrafter, ia-video; 1 Created: temp-check; 12 Exited — 0 tocados), Tailscale 1.106.6 (status byte-identical to baseline; Funnel arch.tail5ad6b2.ts.net pre-existed), PM2 (`dsh` online, fork, ~858 MiB, 29h), DSH 0.4.0-rc.1 via pnpm global (`pnpm` 12.31.0; `dsh --version` 0.4.0-rc.1), npm kept (puppeteer global used by `/root/Documents/scripts/tiktok-flow/*.js`), Chromium kiosk / Xorg / Vulkan / Mesa retained, /root/ never modified (only read).

## Outstanding issues (not acted on)
1. `@tmhs/tailscale-mcp` still runs via `npm exec` inside protected `/root/.dsh/` — migrating to pnpm needs explicit authorization.
2. No container removals (destructive, not authorized).
3. 1.3 GiB installed-package tarballs kept in pacman cache for recovery.

## Recovery plan
Backups: `/var/backups/2027-01-02-cleanup/` contains `explicit-packages.txt`, `pre-removal-explicit.txt`, `all-packages.txt`, `orphans.txt`, `enabled-services.txt`, `running-services.txt`, `pm2-list.txt`, `distrobox-list.txt`, `FINAL-BASELINE.md`, `RECOVERY-PLAN.md`. Restore via `pacman -S <pkg>`; PM2 via `pm2 start`; services via `systemctl enable`.

## Operating rules (saved to runtime memory by parent)
- Never install packages on the host machine; use distrobox and turn it off ("turn off") once finished.
- Delegate all work to a dedicated subagent; never work manually in the main session.

## Verification results (final pass)
`pacman -Dk` clean; `pacman -Qdt` 0 orphans; `pnpm`/`dsh` versions OK; `pm2 list` online; `sshd`/`tailscaled`/`pm2-root` active; `tailscale status` diff clean; `distrobox list` 15 intact; `df -h /` 192G free.
