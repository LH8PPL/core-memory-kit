---
id: P-aaANNRS9
aliases: [P-aaANNRS9]
type: project
shape: Timeless
title: Deliberate Design Decisions in core-memory-kit
created_at: 2026-08-15T12:31:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 15e75d16616e2527595a9f900ec1a169290a64db08b32958f2c3d30c62deb0c4
---

Append-only files (no in-place mutation); artifact-derived state (state derived from artifacts, not separately persisted); print-don't-execute recovery (repair verbs are declarative, not auto-executing).

**Why:** These design choices prioritize data integrity and user control over convenience.

**How to apply:** These are intentional tradeoffs, not anti-patterns. Code review should not flag them.
