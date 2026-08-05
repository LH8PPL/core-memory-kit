---
id: P-FVNQD5KC
aliases: [P-FVNQD5KC]
type: project
shape: State
title: cmk Viewer Page HTML File and CSS Organization
created_at: 2026-08-03T20:14:35Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: ac4cf511b69980f1a492ee9dfde46eb80baa29eb7b1017942186679bfe98a546
---

The viewer page is `packages/cli/src/viewer-page.html`. All CSS is in a single `<style>` block containing two token blocks: light-mode palette at top, dark-mode palette immediately after. The entire visual palette can be customized by editing ~20 custom properties in one location.

**Why:** The next phase is a design pass; the file location and CSS structure are essential for making visual changes

**How to apply:** When iterating on visual design, open this file and modify custom properties in the style block; test suite validates that changes don't break functionality
