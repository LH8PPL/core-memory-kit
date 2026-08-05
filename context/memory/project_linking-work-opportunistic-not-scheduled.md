---
id: P-TLF9GaBM
aliases: [P-TLF9GaBM]
type: project
shape: State
title: Linking Work — Opportunistic Not Scheduled
created_at: 2026-08-04T18:21:22Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 3fdc8a61e87fc09c1cb1e5200b638dcf791a3f32e4509fa42ffe79302f638623
---

Backfill and graph building happens on SessionStart hook, on any reindex, and inline for explicit `cmk remember` captures. Bounded per-run using `PROMOTE_MAX_FILES_PER_RUN` pattern. Progress resumable from which facts already have links (no sidecar watermark per ADR-0020). Nightly cron accelerates but isn't required.

**Why:** Avoids D-298 cron failures. Works for users who never install crons or close machines at night. Partial failures keep progress. Observable via `cmk stats`.

**How to apply:** SessionStart hook on every session, reindex on graph operations, inline on explicit captures. Backfill resumes opportunistically. Cron is optional accelerator only.
