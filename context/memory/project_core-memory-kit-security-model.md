---
id: P-PA79PBKA
aliases: [P-PA79PBKA]
type: project
shape: State
title: core-memory-kit Security Model
created_at: 2026-08-15T12:31:39Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 8e525e34429abbabc036eeaea900928062c246d8116e6da37054ef9918cfc32d
---

Hooks execute on users' machines (not sandboxed); memory content includes untrusted transcript text. High-risk surface: path traversal in HTTP server (viewer.mjs/viewer-page.html), XSS from rendered memory, SSE handling, poison-guard screening bypasses, command/prompt injection through memory content, malicious repo context/ files.

**Why:** core-memory-kit is public; untrusted input from both external users and potentially malicious upstream.

**How to apply:** Security review must prioritize viewer HTTP server and input sanitization. Validate that poison-guard cannot be bypassed and malicious context files cannot trigger unintended CLI actions.
