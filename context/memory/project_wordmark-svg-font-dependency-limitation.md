---
id: P-G5WaAF3T
type: project
title: Wordmark SVG Font-Dependency Limitation
created_at: 2026-06-16T05:18:52Z
write_source: auto-extract
trust: medium
source_file: auto-extract
source_line: 1
source_sha1: 081735a3fe32159355c642da1907ee103ebca3f4d5f7162766d4cc7d762f4cc3
---

The current wordmark uses `<text font-family="JetBrains Mono">`. SVG viewers without this font installed fall back to a generic monospace, causing the wordmark to render differently per viewer. The robust solution is to convert the text to outlined paths (vector paths), making the wordmark pixel-identical and font-independent everywhere.

**Why:** For a public repo, an outlined-path wordmark ensures consistent appearance across all viewers and GitHub themes, regardless of whether they have JetBrains Mono installed. This is a real upgrade over the current `<text>`-based approach.

**How to apply:** Request the wordmark as outlined-path SVG (light + dark variants) from Claude-design. Once received, swap it in for the current wordmark (same filename/path). Requires no code changes.
