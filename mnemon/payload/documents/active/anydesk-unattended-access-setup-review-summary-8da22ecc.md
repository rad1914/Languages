---
id: "8da22ecc-7bc0-4232-bd97-a9fb4788c80b"
title: "AnyDesk Unattended Access Setup - Review Summary"
description: "Investigation handoff: AnyDesk unattended access configured in distrobox container, end-to-end verification inconclusive."
status: "active"
created_at: "2026-12-29T22:30:14.790Z"
updated_at: "2026-12-29T22:30:14.790Z"
content_hash: "7aa2337b1c97e4fd02e85f473c6222e4700ecf2f0d063249107ea10f20bfc201"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-cddcfe71-808a-4530-a65e-c4f4d04714ed"
memory_body_ids:
  []
---

# AnyDesk Unattended Access Setup - Review Summary

## Task Context
Attempted to configure AnyDesk unattended access inside distrobox container `anydesk-remote` (image `archlinux:latest`, container ID `5f6652cfdce3`) on an Arch Linux host. Nothing was installed on the host.

## What Was Confirmed
| Detail | Value |
|--------|-------|
| AnyDesk ID | `1858915761` (from `ad.anynet.id`) |
| SAS default profile | `ad.security.permission_profiles._default.permissions.sas=0` |
| SAS unattended profile | `ad.security.permission_profiles._unattended_access.permissions.sas=0` |
| Service | `anydesk --service` and `anydesk --tray` processes observed running |
| Config files | `/etc/anydesk/service.conf`, `/etc/anydesk/system.conf`, `/etc/anydesk/user.conf` present |

## Issues Observed (Not Resolved)
1. **Unattended password may not have been set.** The password-setting attempt returned `Setting the password requires administrator privileges and an installed service. 0 / 0` — no confirmation the unattended password was actually stored.
2. **Container access was unstable.** Multiple `failed to execute enter command: exit status 1` errors, plus container restarts (SIGKILL) during the session.
3. **User reported "waiting for remote approval still"** — unattended access was not working end-to-end despite `sas=0` in config.
4. **Config persistence may be fragile.** After one container restart, `grep /etc/anydesk/system.conf` returned `No such file or directory` (exit 2), suggesting the config path may not persist across restarts.

## Recommendation for Follow-up
- Re-run the unattended password set with administrator privileges inside the container and confirm it is stored.
- Verify end-to-end connection from the host AnyDesk client without an approval dialog on the remote side.
- Investigate config persistence across container restarts (system.conf disappearing after restart).

## Source
Completed checkpoint review (maintenance pass). Password value deliberately omitted per security redline.
