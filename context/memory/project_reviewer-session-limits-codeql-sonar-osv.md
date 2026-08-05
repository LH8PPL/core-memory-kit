---
id: P-Q9X7TLAV
aliases: [P-Q9X7TLAV]
type: project
shape: Timeless
title: Reviewer Session Limits (CodeQL/Sonar/osv)
created_at: 2026-08-05T10:36:29Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 23572cf1b0e62f57904e04e54d5f54804760b1928e706a863508a486421eca2f
---

Cloud-based code reviewers (CodeQL/Sonar/osv) hit account session limits on large reviews. Limit resets at 1:40am UTC. Workaround: perform manual verification and record as "combined coverage" rather than waiting for single-pass review.

**Why:** Prevents stalled reviews from creating a false sense of incomplete coverage; establishes workflow for handling rate/session limits.

**How to apply:** On large PRs, monitor for session-limit error messages. Have manual verification path ready as backup. Document combined-coverage approach for handoff.
