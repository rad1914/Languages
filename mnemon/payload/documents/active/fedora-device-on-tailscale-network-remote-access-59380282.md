---
id: "59380282-e5d1-41bf-8058-833de160acb4"
title: "Fedora device on Tailscale network — remote access status and Wayland VNC limitation"
description: "Infrastructure facts and investigation finding: fedora machine (Fedora 45 KDE Wayland-only) is SSH-reachable via Tailscale but krfb VNC cannot serve remote viewers without physical portal approval; x11vnc/tigervnc absent."
status: "active"
created_at: "2027-01-01T00:46:23.682Z"
updated_at: "2027-01-01T00:46:23.682Z"
content_hash: "66ec19177e518d7d543e24e147328f52835542049642db79146954bfa405de3a"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-456d6d9b-e258-4561-99a7-6fe3c978aecb"
memory_body_ids:
  []
---

# Fedora device on Tailscale network — remote access status and Wayland VNC limitation

## Machine facts (from checkpoint, no credentials stored)
- Device name `fedora` on the tailnet (`tail5ad6b2.ts.net`), Tailscale IP `100.109.232.85`, LAN IP `10.54.179.111`.
- Fedora Linux 45, KDE Plasma **Desktop Edition**, user `sam` with an active graphical session on `seat0`/`tty2`.
- **Wayland-only**: only `plasma.desktop` session exists; no `plasma-x11` session. `Xwayland` runs on `:0` (`WAYLAND_DISPLAY=wayland-1`).
- Firefox installed; no Chrome/Chromium. `krfb` (KDE VNC) installed; `x11vnc` and `tigervnc-server` **not installed**.
- SSH (port 22) open; `sshpass` was installed on the Arch host to enable scripted SSH login.
- Public egress IP differs from the Arch host's (Arch egresses via IPv6), so a Google IP-block on Arch would not necessarily apply to fedora.

## Key investigation finding: krfb VNC does not work remotely on Wayland-only Fedora
- Launching `krfb` inside the user's Wayland session starts the process but **never opens port 5900** — it blocks on the KDE/xdg-desktop-portal screen-sharing approval dialog, which appears only on the physical screen and cannot be approved remotely.
- Conclusion: for unattended remote desktop on this machine, krfb is not viable. Options that would work:
  1. Log in physically once and approve the portal, or switch to a login path that exposes a VNC/RDP service without portal gating.
  2. Install `x11vnc`/`tigervnc-server` (not currently present) — note X11-only tools still need an X session; only Xwayland is available.
- The machine also went offline (Tailscale offline, ping loss) shortly after the attempt; treat reachability as intermittent.

## Practical takeaway
- Prefer the Arch host (X11, working x11vnc) for remote browser/Google-session work; see related documents below.
- Any Google sign-in attempt from an automated browser triggers recaptcha/account blocking; manual human login (including QR verification) is required.

## Related documents
- `ccf65663-a445-4a3c-b3d1-dc0b9c2aaa40` — VNC Remote Access for Distrobox Chrome Agent (x11vnc) on the Arch host.
- `ff2a1d6d-767d-4a27-9bcc-56502ec1b044` — Distrobox headed Chrome agent setup on the Arch host.

## Source
Completed checkpoint review (maintenance pass). Passwords and account secrets deliberately omitted per security redline.
