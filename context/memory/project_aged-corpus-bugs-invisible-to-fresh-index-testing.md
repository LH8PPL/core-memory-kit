---
id: P-VKWV59KY
aliases: [P-VKWV59KY]
type: project
shape: Absence
title: Aged-Corpus Bugs Invisible to Fresh-Index Testing
created_at: 2026-08-04T19:02:46Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 954e2c4e7a07dba3a7919dfd20140fb3bb2091b5b77f802cfcf6b220617bf3bb
---

Semantic search lacks live-verify entirely. Fresh-sandbox testing masks age-related bugs because rowids coincidentally line up post-insert. Corruption only surfaces after N rebuild+mutation cycles.

This is a sibling to the existing lesson "unit-green ≠ works-on-real-input": the new parallel is **"fresh-green ≠ works-on-an-aged-corpus."**

The perfect test subject exists here — dogfooded repo has an aged index — but was never pointed at with a real search.

**Why:** A class of bugs (rebuild-cycle desync, aged-state corruption) is invisible by construction to fresh-only testing. Users can't tell index corruption from poor match results.

**How to apply:** Add live-verify for semantic; add aged-corpus stage to live-test suite (build, mutate, rebuild, assert); implement health check sampling.
