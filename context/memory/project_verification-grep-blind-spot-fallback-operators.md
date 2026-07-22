---
id: P-NXF4FLL6
type: project
shape: Absence
title: 'Verification Grep Blind Spot: Fallback Operators'
created_at: 2026-07-22T09:25:01Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 5b8675d0542462e4b2414167982bf91cfb49399a760a2e650909a9e437feffc6
---

The done-criteria grep `projectRoot: process.cwd()` does not catch fallback patterns where the vulnerable value is assigned via optional chaining or ternary (`?? process.cwd()`, `|| process.cwd()`). In this session, this blind spot allowed the fourth hook (cmk-precompact) to escape detection and pass a green-check despite containing the vulnerability. The grep pattern must be widened for future verification passes.

**Why:** Incomplete verification creates false confidence and allows real bugs to hide under "clean" status. A verification tool with blind spots undermines the entire validation chain.

**How to apply:** Widen the grep pattern (e.g., regex that catches both direct and fallback assignments) or manually verify fallback patterns as part of the done-criteria checklist.
