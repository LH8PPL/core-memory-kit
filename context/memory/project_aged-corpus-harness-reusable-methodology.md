---
id: P-5M25T9aA
aliases: [P-5M25T9aA]
type: project
shape: Timeless
title: Aged-Corpus Harness (Reusable Methodology)
created_at: 2026-08-05T10:36:29Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: e82a8b379700a129785c2bec0e85bfcd910438ff135ab081db6cf8f2616bc04d
---

Built a harness to test against aged/stale corpus (to catch bugs that fresh-test cycles hide). Caught the embedding corruption on cycle 2 (one-cycle version would have passed it). Designed as reusable seam; planned to extend for Task 263's live-test surface.

**Why:** Provides early-warning detection for corpus-related bugs that pass green tests. Prevents "fresh-green-but-aged-broken" surprises.

**How to apply:** Reuse this harness architecture for Task 263 and future cross-time correctness tests. Establish it as a standard gate for corpus-touching PRs.
