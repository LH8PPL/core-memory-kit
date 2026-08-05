---
id: P-EKNX3DZR
aliases: [P-EKNX3DZR]
type: project
shape: State
title: Cron Registration is Separate and Optional by Design
created_at: 2026-08-04T18:23:06Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 0dfbeed9e40e17d1b499b4f755ccd081f6603c4f52a617971eb2ab74b987315b
---

`cmk register-crons` is a separate command, NOT called by `install.mjs`. Default state: no crons, no notification that crons exist. Most users never discover or run it.

**Why:** Explains why scheduler features are not load-bearing; most users silently have zero crons

**How to apply:** When promoting scheduler features, either fold into main install or provide fallback for users who never run register-crons
