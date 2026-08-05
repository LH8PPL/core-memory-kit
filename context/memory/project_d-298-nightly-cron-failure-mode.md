---
id: P-5DRJB6GZ
aliases: [P-5DRJB6GZ]
type: project
shape: Event
title: D-298 — Nightly Cron Failure Mode
created_at: 2026-08-04T18:21:22Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: b2f10ee9015e56f642bd515c7f3ca43e3c33bd73b485fd6fb2d3c6d11a2cbaac
---

Nightly compression cron was killed mid-run five consecutive nights. Made zero forward progress on each run. `recent.md` went five days stale. Health check reported green despite staleness. Machine asleep at 23:00 = job never runs.

**Why:** Demonstrates that nightly crons are unreliable load-bearing paths in this kit. Layer 6 crons are optional—many users never register them. Makes "nightly" a design smell for critical work.

**How to apply:** When designing background work, use opportunistic patterns (piggyback on existing commands) not scheduled jobs. Pattern: Task 250 (Git's gc --auto, Homebrew's 30-day cleanup).
