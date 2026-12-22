---
id: P-KLE69TTG
aliases: [P-KLE69TTG]
type: project
shape: Timeless
title: Documentation Updates Synchronized with Feature PRs
created_at: 2026-08-15T12:38:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 11442f136a939a219e914f2ec630490c99b91e37543b0449edd296bdda63e1d4
---

Each feature PR updates its affected documentation in the same merge, not deferred. Documentation files (README.md, packages/cli/README.md, docs/FEATURES.md, CHANGELOG) are kept in lockstep with code changes as part of PR approval and merge.

**Why:** Prevents documentation drift and ensures docs always reflect current feature set

**How to apply:** When implementing features, include documentation updates in the same PR. Do not batch or defer documentation changes to later sprints.
