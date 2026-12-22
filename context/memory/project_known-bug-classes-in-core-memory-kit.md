---
id: P-UJSUa2TV
aliases: [P-UJSUa2TV]
type: project
shape: Timeless
title: Known Bug Classes in core-memory-kit
created_at: 2026-08-15T12:31:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 5cb974f722743af3ed58f6da96544defe3f3c5a97e1d9944d3abd0017f4ef86d
---

- **Composition bugs**: Two modules each correct in isolation, but broken when used together (e.g., per-file caps vs snapshot caps, inner subprocess timeout vs outer hook ceiling, writer format vs reader parser).
- **Budget/cap edges**: Behavior exactly at and just over a documented cap produces bugs.
- **Over-mutation**: A targeted remove/replace touches neighboring records due to regex or section-walker edge cases.
- **Unit-green, real-input-broken**: Code passes unit tests but fails on real inputs (BOM/CRLF/empty-string/unicode at stdin and file boundaries).

**Why:** These patterns have been observed repeatedly in prior reviews and represent highest-risk areas.

**How to apply:** When reviewing code, hunt for these patterns specifically. Prioritize modules most likely to exhibit them.
