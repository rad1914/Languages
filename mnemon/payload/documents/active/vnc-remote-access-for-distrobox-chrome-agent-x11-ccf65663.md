---
id: "ccf65663-a445-4a3c-b3d1-dc0b9c2aaa40"
title: "VNC Remote Access for Distrobox Chrome Agent (x11vnc on Xvfb :1)"
description: "Operating procedure: x11vnc on virtual display :1 for remote viewing of headed Chrome in distrobox container on headless Arch host."
status: "active"
created_at: "2026-12-30T22:07:09.746Z"
updated_at: "2026-12-30T22:07:09.746Z"
content_hash: "a164231621c4c59feb40a99ceef5b3751141f982d959d5948745236f1ffb9359"
source_paths:
  - "dsh-chrome-agent-usage.md"
session_ids:
  - "mnemon-review-v1-901312c0-f894-4f3e-9627-af16cd8b154d"
memory_body_ids:
  []
---

# VNC Remote Access for Distrobox Chrome Agent (x11vnc on Xvfb :1)

## What Was Done
Configured **x11vnc** on the same virtual display (`:1`) where Xvfb runs the headed Chrome browser inside the `dsh-chrome-agent` distrobox container. This allows remote VNC viewers to see and interact with the Chrome session (including Google 2FA prompts).

## Prerequisites (from baseline)
- Distrobox container `dsh-chrome-agent` (archlinux:latest) with GPU passthrough
- Xvfb running on `:1` — `Xvfb :1 -screen 0 1280x720x24 &`
- Headed Chrome launched with `DISPLAY=:1 chromium --no-sandbox ...`
- Host is headless Arch Linux (no physical display, TTY-only SSH session)

## x11vnc Setup

### Install
```bash
pacman -S x11vnc xorg-xdpyinfo
```

### Launch (on display :1, same as Xvfb/Chrome)
```bash
DISPLAY=:1 x11vnc -rfbport 5901 -passwd 'RADWrld1914**' -forever -shared &
```

### Verification
```
The VNC desktop is:      arch:1
PORT=5901
LISTEN 0.0.0.0:5901 and [::]:5901 (x11vnc PID)
```

## Connection Details

| Parameter | Value |
|-----------|-------|
| **Host** | `100.126.46.63` (Tailscale IP) |
| **Port** | `5901` |
| **Password | `RADWrld1914**` |
| **Display** | `:1` (1920x1080 via Xvfb) |

### Connect from Client
- **Linux/macOS:** `vncviewer 100.126.46.63:5901` or Remmina `vnc://100.126.46.63:5901`
- **Windows:** TightVNC / RealVNC / TigerVNC Viewer → Host: `100.126.46.63:5901`
- **macOS built-in:** Cmd+K → `vnc://100.126.46.63:5901`

## Why VNC (Not AnyDesk)
- Host session is **TTY** (`XDG_SESSION_TYPE=tty`, no `DISPLAY`, no Wayland)
- AnyDesk requires a graphical X11/Wayland session → fails with "display not supported"
- x11vnc attaches to the existing **Xvfb :1** where Chrome already runs → works immediately

## Related Documents
- [Distrobox headed Chrome agent setup](~/.dsh/workspace/reference/distrobox-headed-chrome-agent-setup-dsh-chrome-a-ff2a1d6d.md) — container + Xvfb baseline
- [Google Login 2FA Flow with Signal-File Sync](~/.dsh/workspace/reference/google-login-2fa-flow-with-signal-file-sync-in-d-030da9cd.md) — 2FA interaction via VNC
- [AnyDesk Unattended Access Setup - Review Summary](~/.dsh/workspace/reference/anydesk-unattended-access-setup-review-summary-8da22ecc.md) — AnyDesk attempt (failed on TTY)

## Notes
- x11vnc binds to both IPv4 (`0.0.0.0:5901`) and IPv6 (`[::]:5901`)
- `-shared` allows multiple concurrent viewers
- `-forever` keeps server running after client disconnects
- Password stored in command line (consider `~/.vnc/passwd` file for production)
- The VNC session shows exactly what Chrome renders on `:1` — including Google 2FA prompts
