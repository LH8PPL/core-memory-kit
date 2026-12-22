---
id: P-UKKMK2XF
aliases: [P-UKKMK2XF]
type: project
shape: State
title: 'Dry-run fix verified: `mkdirSync`/`writeFile` are fully behind `if (!dryRun)`; t'
created_at: 2026-08-10T20:41:42Z
write_source: user-explicit
trust: high
recurrence_count: 1
source_file: review-promote
source_line: 1
source_sha1: 5e457bfb414df67205905aaadbb5020038c9a0e54eaba8b22e5ab03353d1f2f1
---

Dry-run fix verified: `mkdirSync`/`writeFile` are fully behind `if (!dryRun)`; the linux + darwin dry-run legs never had the bug (checked — they return before any write). Real-filesystem state door is pinned, not just the injected seam.
