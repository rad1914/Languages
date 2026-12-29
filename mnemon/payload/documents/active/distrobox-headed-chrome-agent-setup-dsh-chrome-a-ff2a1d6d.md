---
id: "ff2a1d6d-767d-4a27-9bcc-56502ec1b044"
title: "Distrobox headed Chrome agent setup (dsh-chrome-agent)"
description: "Operating procedure: headed Chrome inside distrobox container with Xvfb virtual display and GPU passthrough on a headless Arch Linux host."
status: "active"
created_at: "2026-12-29T15:59:34.742Z"
updated_at: "2026-12-29T15:59:34.742Z"
content_hash: "737214892cf5539bc7b6cbee5b2f338ec9215a3b5983e2c9df6dae857bb0d641"
source_paths:
  - "dsh-chrome-agent-usage.md"
session_ids:
  - "mnemon-review-v1-dcdb0421-c58c-48e8-8e5a-8987572776cb"
memory_body_ids:
  []
---

# Distrobox Headed Chrome Agent Setup (dsh-chrome-agent)

## What was done
Created distrobox container `dsh-chrome-agent` from `archlinux:latest` on an Arch Linux host running headless/SSH (no `DISPLAY`/Wayland, no X server, no `/tmp/.X11-unix`). `distrobox`, `podman`, `crun` all present at `/usr/bin`.

## Container
- Name: `dsh-chrome-agent`
- Base image: `archlinux:latest`
- GPU passthrough: `/dev/dri/card0`, `card1`, `renderD128`, `renderD129`; `video`/`render` groups so Chrome can use hardware acceleration
- Runs as root → Chrome requires `--no-sandbox`

## Headed display (virtual framebuffer)
Since the host is headless, Chrome runs on Xvfb inside the container:
- `export DISPLAY=:99`
- `Xvfb :99 -screen 0 1280x800x24 -nolisten tcp &` (once per session)

## Verification
- Chromium launched headed on `:99`
- DevTools Protocol at `ws://127.0.0.1:9222`
- DBus/portal errors in logs are non-fatal (no system bus inside container)
- `xdpyinfo` not installed (not required)

## Usage
```
distrobox enter dsh-chrome-agent
export DISPLAY=:99
Xvfb :99 -screen 0 1280x800x24 -nolisten tcp &
chromium --no-sandbox --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-agent "https://example.com"
```
Profile persists under `--user-data-dir`; use a durable path for long-lived sessions.

## Security
No Google account credentials were stored or handled. Account sign-in must be done manually by the user in the browser window.

## Source
Full commands documented in `/root/Documents/dsh-chrome-agent-usage.md` (created during this session).
