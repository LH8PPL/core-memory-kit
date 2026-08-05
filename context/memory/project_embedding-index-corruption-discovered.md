---
id: P-E7PWXN56
aliases: [P-E7PWXN56]
type: project
shape: Event
title: Embedding Index Corruption Discovered
created_at: 2026-08-04T20:42:17Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: d6a70b416270838f6069855120f39cc2a7c79900c71eeda8116d0df3e7ea0e83
---

cmk reindex verification surfaced that 86.7% of facts (2,012 of 2,321) held incorrect embeddings in the live corpus. Root cause unknown; discovered via aged-corpus harness cycle-2 rebuild. Measurement method (duplicate counting) structurally undercounts pure permutations. Fixed by `cmk reindex --full` on real corpus; all facts now correct. Harness now validates two-cycle aging to catch similar issues in future releases.

**Why:** A multi-stage embedding corruption went undetected in production; without the harness, a green single-cycle result would have shipped.

**How to apply:** Aged-corpus harness is now part of Task 261; semantic search joins live-test automation for the first time. Document the measurement limitation (duplicate-counting bias) for future audit work.
