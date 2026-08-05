---
id: P-3PKTSD9Q
aliases: [P-3PKTSD9Q]
type: project
shape: State
title: Stale edges_built_at Sentinel Bug
created_at: 2026-08-04T20:42:17Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 0b77559c9a2774c08b1e3a69108e95e211adf4b951e2f29b654ce86097ee1145
---

When `cmk links` drops its tracking table mid-reindex, `edges_built_at` sentinel outlives the table. Downstream calls to `cmk links`, backlinks, and supersession chains then return empty results confidently (not error) until an unrelated file change resets the sentinel.

**Why:** Silent, confident failures are harder to debug than errors; masked by long-lived caches in user's workflow.

**How to apply:** Ensure sentinel lifecycle is tested in reindex rebuild cycle. Add defensive check to links entrypoints.
