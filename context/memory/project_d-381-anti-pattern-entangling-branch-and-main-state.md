---
id: P-73VWL7FL
type: project
shape: Timeless
title: 'D-381 Anti-Pattern: Entangling Branch and Main State'
created_at: 2026-07-22T09:25:01Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 85cf658205e68fcf6c65df2c4d884831671fe6c7260458fe989db243f7d3c52a
---

Filing non-code work (e.g., task backlog items) on both a working branch AND directly on main creates numbering gaps and validation conflicts. Recovery required a reserved marker for conflicting validators—itself a smell. The clean pattern: file all backlog/housekeeping tasks direct-to-main only; keep working branches to code changes only.

**Why:** Branches diverge from main; mixing state in both places causes synchronization friction, masking hygiene and forcing error-recovery workarounds. Clean separation is simpler and avoids the entire error class.

**How to apply:** Never file backlog tasks on working branches. All non-code work (including task cleanup, archiving, validation) goes direct-to-main. Reserve branches for code + its immediate flip.
