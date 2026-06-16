---
id: P-SaP7JRPE
type: project
title: Release Workflow (Cut Sequence)
created_at: 2026-06-16T04:57:24Z
write_source: auto-extract
trust: medium
source_file: auto-extract
source_line: 1
source_sha1: 5eb0049cf26ce8d3ca8707199cef72def1b3a49be9584160dd5f4da1e0aac5a4
---

1. Code-complete on main
2. Cut-guide update & verification (add gates, verify against real CLI)
3. Manual gate test (run cut-gate — all ★ must pass)
4. Release-prep (`npm run release -- patch` → CHANGELOG + version bump)
5. Review diff
6. User tag-push & npm publish

The manual test (step 3) is the release quality gate and must run against real CLI/artifact before automation.

**Why:** Release quality gate must execute before version bump. User does the final irreversible step (tag-push).

**How to apply:** Update cut-guide and verify gates against real CLI. Run manual test with the real artifact to confirm. Proceed to release-prep only after all gates pass. Do not automate tag-push.
