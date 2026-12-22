---
id: P-TYRDQW6L
aliases: [P-TYRDQW6L]
type: project
shape: Timeless
title: Dogfood Memory Tier and Test Flushing Pattern
created_at: 2026-08-15T09:06:52Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 22261a451f949575424bc5140bc0352e16c5585aec731a98c1c9dc48c617f71e
---

The project maintains an internal "dogfood memory tier" (separate from user-visible memory) that tracks findings during development. This tier is flushed as part of the correction-batch workflow, ensuring internal findings are captured, reviewed, and rolled into the main memory/docs flow without residue.

**Why:** Tests the project's own memory/consolidation tools in realistic conditions (multi-agent findings, decay, consolidation); catches design pitfalls early

**How to apply:** When bundling corrections, flush the dogfood tier and verify all internal signals were rolled into the appropriate user-visible task or source record
