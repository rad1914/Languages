---
id: "cd1d027f-2815-44d3-a690-cf261e97b1e3"
title: "Gemini Session Expiry: Bot-Blocked Auto Re-login, Manual VNC Login Path & Send Quirk"
description: "When Gemini capsule generation stalls with a \"Sign in to create images\" banner or Google rejects automated re-login with recaptcha: symptoms, the reload-to-send quirk, x11vnc restart, and the manual VNC login procedure. Complements 13ae14ed-3732-4930-9f4e-b42b0e2149d9."
status: "active"
created_at: "2026-12-31T23:14:12.500Z"
updated_at: "2026-12-31T23:14:12.500Z"
content_hash: "805c355f3d4d771b689d15ae77f2f6e0930ceaef7cd355411863ccbe2c568fc7"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-6ce279b6-b4cc-49c4-a11c-aec09dfdf0a5"
memory_body_ids:
  []
---

# Gemini Session Expiry — Bot-Blocked Auto Re-login & Manual VNC Recovery

Verified Dec 31, 2026 during a black-hole capsule generation task. Related: `13ae14ed-3732-4930-9f4e-b42b0e2149d9` (Kiosk Chrome/Xorg Reboot Recovery & Toolkit Consolidation — persistent toolkit at `/root/Documents/scripts/tiktok-flow/`, reboot recovery).

## Symptoms of an expired Google session in Gemini
- Banner "Sign in to create images, upload files, and more. Sign in" appears in the Gemini app.
- Prompts get only conversational replies (no video); `<video>` polling hangs indefinitely while the page keeps showing the sign-in banner.
- Video generation, once actually running, takes ~8–10 minutes before a new `<video>` (1080×1920) appears.

## Gemini app send quirk (verified)
- In the affected app session, neither Enter (even with focus) nor a programmatic `.click()` on the "Enviar mensaje" button submitted the prompt — the composer kept the text.
- **Reloading the app page fixed it**: after reload, the same send worked (composer emptied and generation started, in a new conversation id).
- Practical rule: if a prompt sits unsubmitted in the Gemini composer after Enter/click attempts, reload the app page and resend before assuming the prompt failed.

## Automated Google re-login is blocked (hard blocker)
- Scripted sign-in (puppeteer, typed email/password) triggers bot detection: "Verify it's you / Confirm you're not a robot" recaptcha challenge, then **"Couldn't sign you in — Google couldn't verify this account belongs to you. Try again later."**
- "Try another way" is a dead end (account-recovery page). There is no automated workaround; do not keep retrying scripted logins (risk of further lockout).
- A human must sign in manually — as a real user the recaptcha/2FA passes.

## Manual login procedure (recovery path)
1. Ensure x11vnc is running — **it does not autostart after a kiosk restart**; relaunch:
   `x11vnc -display :0 -forever -shared -rfbport 5900 -noxdamage -listen 0.0.0.0`
2. Connect a VNC client (TigerVNC/Remmina/RealVNC) to port **5900** on the kiosk (reachable via LAN and Tailscale interfaces; observed LAN `192.168.100.77`, Tailscale `100.126.46.63` — verify current IPs).
3. The kiosk Chrome should already be on `gemini.google.com/app` (navigate if needed); sign in manually as the account owner.
4. Resume automation: send the capsule prompt (reload-first if it won't send), wait for the new `<video>`, download, then continue with the TikTok upload/schedule toolkit scripts.

## Notes
- Credentials/VNC passwords are intentionally NOT recorded here.
- Ad-hoc scripts lived in `/tmp/gemini-task/` (wiped on reboot); the persistent toolkit is `/root/Documents/scripts/tiktok-flow/` per the related doc.
