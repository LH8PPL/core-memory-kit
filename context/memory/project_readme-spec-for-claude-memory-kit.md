---
id: P-JFFHDaZZ
type: project
title: README Spec for claude-memory-kit
created_at: 2026-06-15T18:47:47Z
write_source: auto-extract
trust: medium
source_file: auto-extract
source_line: 1
source_sha1: d7a3e28f84e0bfeb04c5858cf64bf17c122b8e79a80e28cf05d87947478765b1
---

- ~170 lines (lean and focused)
- Minimal CLI table showing 6–8 most-used commands; full list in docs/CLI.md
- No Contributing, LICENSE, or CHANGELOG sections (use dedicated .md files instead)
- Explicit pointers to ARCHITECTURE.md (Layers), CONTRIBUTING.md (dev), docs/CLI.md (full CLI reference)

**Why:** README is an entry point, not a repository for all details; keeping it short and linked to dedicated files makes it scannable and GitHub-native (CONTRIBUTING.md is auto-surfaced).

**How to apply:** Future README changes should respect this trimmed structure and defer depth to dedicated doc files via explicit links. Long sections belong in dedicated files, not README.
