---
id: P-3WHFUZ6Y
aliases: [P-3WHFUZ6Y]
type: project
shape: Preference
title: Code Review Discipline for core-memory-kit
created_at: 2026-08-15T12:31:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 38cad5b8cb2c6fbd58813933bc14d5e37010c8e94fca86bd62fe653eff9a05e9
---

Verify each finding against actual code path (include minimal reproducer if possible). No style/naming/formatting nits. Falsify external findings before filing—external reviewers historically produce plausible-but-wrong findings at a meaningful rate; data-loss claims especially require heightened scrutiny (D-366 protocol). Do not review frozen records: docs/adr/, docs/research/, docs/journey/, archive/.

**Why:** Prior external reviews produced false positives; project prioritizes verified findings over high finding volume.

**How to apply:** When receiving external code review, validate each claim before acting. Data-loss claims require special scrutiny before filing.
