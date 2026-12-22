---
id: P-7W5BBAVA
aliases: [P-7W5BBAVA]
type: project
shape: Timeless
title: Documentation Brevity Validation with 25-Word Cap
created_at: 2026-08-15T12:38:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: ea46f2ceae88f6c4d82608c04cf422c58c35a4ff02d1a91fd98eae8b15637c49
---

Project runs `validate-docs --only brevity` as part of CI validation pipeline. All documentation entries must be ≤25 words. This validation must pass before merge.

**Why:** Keeps documentation concise and readable; prevents sprawl

**How to apply:** When writing or updating documentation, keep entries to 25-word maximum. Run validate-docs locally before committing to verify compliance.
