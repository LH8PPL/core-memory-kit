---
id: P-Q52Ca3JF
aliases: [P-Q52Ca3JF]
type: project
shape: Timeless
title: Test Environment Configuration
created_at: 2026-08-15T12:31:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 449cb6baf7f600ca7e2032b4643e8aa981e648bcb2e5d8d09688f8adcd30ec40
---

`CMK_SKIP_LIVE_HAIKU=1` env var skips live LLM spawn tests when Claude CLI credentials unavailable (e.g., external sandboxes). Full suite: `npm test`. This is a valid use case (external environment without credentials); distinct from banned save-round-trips optimization.

**Why:** External reviewers and CI may lack Anthropic credentials.

**How to apply:** When running tests in external environments without credentials, set `CMK_SKIP_LIVE_HAIKU=1`.
