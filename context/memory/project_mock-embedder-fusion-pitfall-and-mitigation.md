---
id: P-QR3MEZF5
aliases: [P-QR3MEZF5]
type: project
shape: Absence
title: Mock-Embedder Fusion Pitfall and Mitigation
created_at: 2026-08-15T09:06:52Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: cceab182ecfa62c5c772ff4e62b3552be2ff8ba99dab0a4780dfaddbea81723e
---

CMK defaults to a mock embedder. When mock vectors (8-dim, low-rank) are fused at full weight with real embeddings, they create ~40% noise in downstream top-5 discovery (observed in Repowise). Mitigation: verify that fusion paths cannot blend mock and real embedders in the same session, or explicitly disable fusion when mock is active.

**Why:** Silent degradation; mock is used for testing and should fail loudly if merged with real embeddings, not degrade silently

**How to apply:** Task 286 scope now includes a verify-fusion-path check; if adding mock embedders elsewhere, confirm the same guard is in place
