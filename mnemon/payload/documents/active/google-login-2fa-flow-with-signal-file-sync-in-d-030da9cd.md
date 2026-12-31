---
id: "030da9cd-f4f0-4ca2-8b2e-745903bda367"
title: "Google Login 2FA Flow with Signal-File Sync in Distrobox Chrome Agent"
description: "Documents the 2FA/device verification flow, signal-file approach for user interaction in headless distrobox, and persistent profile management for Google login automation."
status: "active"
created_at: "2026-12-30T22:01:46.818Z"
updated_at: "2026-12-30T22:01:46.818Z"
content_hash: "b056be56e4cf56f4e2cdb9911aea6bccdcb0eb708c1530e829f7a6ad5b89f94a"
source_paths:
  - "dsh-chrome-agent-usage.md"
session_ids:
  - "mnemon-review-v1-9b787df6-b3d6-4f94-90d5-4e231955982f"
memory_body_ids:
  []
---

# Google Login 2FA Flow with Signal-File Sync in Distrobox Chrome Agent

## Context
Continuation of the unattended Google login automation in `dsh-chrome-agent` container. Previous work established headed Chrome with Xvfb; this checkpoint covers the **2FA/device verification challenge** and synchronization method when stdin is unavailable inside `distrobox enter`.

## Key New Findings

### 1. Google 2FA Challenge Flow (`challenge/dp`)
- After password entry, Google presents **"Account recovery / device verification"** screen
- Prompts: "Check your Pixel 4" / "Tap YES on your phone"
- **Cannot be fully automated** — requires physical device interaction
- URL pattern: `https://accounts.google.com/v3/signin/challenge/dp`

### 2. Signal-File Synchronization (replaces `input()`)
**Problem**: `input()` blocks inside `distrobox enter` because no interactive stdin.

**Solution**: Script polls for a signal file created by user in another terminal:
```python
# In automation script
while not os.path.exists("/tmp/2fa_done.signal"):
    time.sleep(1)
# User tapped YES on phone → continue
```

**User action** (in separate terminal):
```bash
touch /tmp/2fa_done.signal
```

### 3. Persistent Profile Path
- Profile directory: `/tmp/chrome-profile-persistent/`
- Survives script restarts — cookies/session preserved
- **Critical**: Only one Chrome instance can hold the profile lock
- Second instance fails with "profile locked" / "cannot connect to chrome at 127.0.0.1:XXXXX"

### 4. Xvfb "Server Already Running" is Harmless
```
_XSERVTransSocketUNIXCreateListener: ...SocketCreateListener() failed
(EE) Cannot establish any listening sockets - Make sure an X server isn't already running
```
- Xvfb `:1` already running from first script instance
- Chrome uses existing display — no functional impact

### 5. Process Management Issues
- Multiple background jobs spawned (PIDs 17679, 19928, etc.)
- `pgrep` pattern >15 chars fails → use `pgrep -f`
- Original script (PID 17768) kept running, blocking profile for subsequent checks
- Manual `SIGTERM` needed to release profile lock

## Working Sequence (from checkpoint)
1. Launch headed Chrome with persistent profile + Xvfb `:1`
2. Navigate to Google sign-in → enter credentials → reach 2FA prompt
3. Script waits at `while not os.path.exists("/tmp/2fa_done.signal")`
4. **User taps YES on Pixel 4**
5. User runs `touch /tmp/2fa_done.signal` in another terminal
6. Script detects signal → waits 5s → verifies login → keeps browser open
7. Session cookies saved to `/tmp/chrome-profile-persistent/`

## Verification Check (after signal)
```python
# Check myaccount.google.com and youtube.com
# YouTube showing "Sign in" = not logged in
# YouTube showing avatar = logged in
```

## Files from This Phase
- `/tmp/login_wait_2fa_v2.py` — waits for 2FA signal
- `/tmp/login_full_persistent.py` — full flow with persistent profile
- `/tmp/check_login_persistent.py` — verification script
- `/tmp/check_persistent.png` — screenshot evidence

## Related Documents
- [Distrobox headed Chrome agent setup](~/.dsh/workspace/reference/distrobox-headed-chrome-agent-setup-dsh-chrome-a-ff2a1d6d.md) — container + Xvfb baseline
- [DP Review: Unattended Login Solution](~/.dsh/workspace/reference/dp-review-unattended-login-solution-for-google-c-cf08af9c.md) — headless automation attempt and security constraints

## Lessons for Future Automation
| Issue | Resolution |
|-------|------------|
| No stdin in `distrobox enter` | Signal file (`/tmp/2fa_done.signal`) |
| Profile lock contention | Kill prior Chrome processes before new launch |
| Xvfb errors | Ignore — display already running |
| 2FA cannot automate | Manual tap + signal file is minimal human step |
| Session persistence | Use durable `--user-data-dir` path |

## Security Note
No credentials stored. 2FA approval requires physical device. Profile directory contains session cookies — treat as sensitive.
