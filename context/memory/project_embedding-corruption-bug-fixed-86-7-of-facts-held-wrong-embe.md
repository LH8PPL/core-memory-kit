---
id: P-FZa2G5J7
aliases: [P-FZa2G5J7]
type: project
shape: Event
title: Embedding Corruption Bug Fixed (86.7% of Facts Held Wrong Embedding)
created_at: 2026-08-05T10:36:29Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 070a90a255c239095b712a9dc3f905f99537ebbf0714e233a32a449dbfdf7fea
---

**Root Cause:** Embeddings were keyed by external ID instead of fact's own ID, causing cross-contamination (86.7% of facts referenced someone else's embedding).

**Fix:** Re-key vectors by fact's own ID (immune to rebuilds). Automatic repair deployed. New health check prevents silent recurrence.

**Related Bugs Found:** Rebuild aborted on any supersession; `cmk links` returning empty confidently.

**Why:** Understanding the root cause and repair strategy is essential for confidence in the recall backend; informs future embedding/migration work.

**How to apply:** If future tasks involve embeddings, corpus migrations, or embedding keys, refer back to this lesson. The vector-keying pattern prevents similar contamination.
