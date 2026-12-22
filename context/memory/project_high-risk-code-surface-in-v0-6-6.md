---
id: P-2YBELCMC
aliases: [P-2YBELCMC]
type: project
shape: State
title: High-Risk Code Surface in v0.6.6
created_at: 2026-08-15T12:31:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: a1115a59567d1629908cb9bd197e3b3977e5cabf0d63e62dc1830954dec2679d
---

- viewer.mjs + viewer-page.html: Localhost HTTP server (path traversal, XSS, SSE handling, paging edge cases)
- link-facts.mjs / link-backfill.mjs: Loop-to-completion and floor logic
- doctor-repair.mjs: Repair-verb allowlist (destructive verbs reachable without confirmation?)
- fact-store.mjs: Archive encoding
- write-fact.mjs: ID-regeneration boundary

**Why:** Freshest code in v0.6.6; historically highest bug density in these areas.

**How to apply:** Prioritize code review on these modules. Check for composition bugs, budget edges, over-mutation, and unit-green-real-input-broken patterns.
