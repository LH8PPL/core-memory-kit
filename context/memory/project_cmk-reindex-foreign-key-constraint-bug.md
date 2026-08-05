---
id: P-2NNPGZ59
aliases: [P-2NNPGZ59]
type: project
shape: State
title: cmk reindex Foreign Key Constraint Bug
created_at: 2026-08-04T20:42:17Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 5ff19f0e18ef162dde981082cbed04b999fc71f11927786c3114fe00a8be4641
---

`cmk reindex --full` aborts on any corpus containing supersessions. better-sqlite3 enables foreign keys where raw SQLite doesn't; a `superseded_by` pointer to a later-indexed fact violates the constraint mid-flight. User's corpus contains zero supersessions, masking the bug. Reviewers are probing whether FK behavior changes altered other guarantees.

**Why:** Bug prevented full-cycle verification in some configurations; likely affects other deployments.

**How to apply:** Flag as blocker or known limitation for reindex before v0.6.5 ships. Test FK-off scenarios during reviewer pass.
