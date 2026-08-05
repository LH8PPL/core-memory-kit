---
id: P-TC3WQ34N
aliases: [P-TC3WQ34N]
type: project
shape: State
title: Similarity Detection Infrastructure (Tasks 25, 143)
created_at: 2026-08-04T17:56:42Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 42b0b8238b90e6abbc8e7d15710a62c0c4394554141a7972ff0777fc7b684b51
---

**Task 25** implemented `detectConflicts` with pluggable `similarityFn` seam and calibrated thresholds:
- Semantic similarity: 0.85
- Token-Jaccard: 0.5

**Task 143** built write-time semantic near-duplicate detection reusing the seam, with embedding cache (no per-pair model calls):
- Measured threshold: 0.78 (empirically calibrated, not chosen)
- Current routing: conflicts to queue with keep-old/keep-new/merge-both options

**Gap:** duplicate-band detection is complete; middle band ("related" links) has no writer. Auto-extract never sets `related:` links (~5% of facts hand-written today).

**Why:** Prevents Task 261 from rebuilding existing infrastructure; these pieces are production-ready and calibrated on live data.

**How to apply:** Task 261 must reuse this seam to implement the middle band (deterministic "related" link writing) rather than building new similarity matching.
