---
id: P-4BSTSRK4
aliases: [P-4BSTSRK4]
type: project
shape: Timeless
title: Windows Task Scheduler Settings Prevent Opportunistic Cron Execution
created_at: 2026-08-04T18:23:06Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 549ed748a0c542b82bc212148b7cfb11259172f079c4c44e0430a5eb01c4a0a5
---

Compression cron fails due to task scheduler configuration:
- `StopOnIdleEnd: true` — kills job when user returns to machine
- `RestartOnIdle: false` — never restarts after being stopped
- `DisallowStartIfOnBatteries: true` — no runs on battery
- `StopIfGoingOnBatteries: true` — kills on unplug
- `IdleSettings.Duration: PT10M` — requires 10 minutes idle before start

This explains D-298 (five nights of mid-run kills). The combination makes scheduled execution unreliable for user machines.

**Why:** Root cause of cron unreliability; justifies design shift to opportunistic, session-attached work rather than scheduled batches

**How to apply:** For any load-bearing background feature, attach work to session start/reindex/explicit captures; treat scheduler as optional accelerator
