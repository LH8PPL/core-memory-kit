---
id: P-LL3BBBHR
aliases: [P-LL3BBBHR]
type: project
shape: Timeless
title: Release Publishing Workflow via Git Tags
created_at: 2026-08-03T18:54:30Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: b5e5bb56c556acecbde5612160e6fb0bb12f6c69f647d7a155e5a72505932135
---

When a release is tagged and pushed (e.g., `git tag v0.6.5 && git push origin v0.6.5`), it automatically triggers `publish.yml`, which runs the test suite, publishes to npm with provenance, and creates a GitHub Release from the corresponding CHANGELOG section.

**Why:** Understanding the auto-publish pipeline ensures coordinated releases and helps diagnose publishing issues.

**How to apply:** To release a version, tag it locally, push the tag, then monitor CI for publish.yml to complete.
