---
id: P-XDD7R96R
type: project
title: Structural Test Validates Command Completeness
created_at: 2026-06-15T18:47:47Z
write_source: auto-extract
trust: medium
source_file: auto-extract
source_line: 1
source_sha1: aa08e547b9e7c0bcbfa6cec1dfa3321df662033acf2ce5301d6f56e813d1f4d3
---

The codebase has a test that ensures all commands/features are documented somewhere. When commands were cut from the README's CLI table without replacement, the test failed. After adding prose pointers to docs/CLI.md, the test passed—commands are still documented, just in a dedicated file.

**Why:** Automated enforcement that documentation is complete; prevents silent information loss when trimming content.

**How to apply:** When cutting content from README, the structural test will validate the change. Satisfy it by adding prose pointers or moving content to other .md files, not by silently deleting.
