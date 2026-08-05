---
id: P-a4TPDMVT
aliases: [P-a4TPDMVT]
type: project
shape: State
title: 'ADR-0023: Deferred Automatic Edge Derivation (Accepted 2026-07-19)'
created_at: 2026-08-04T17:56:42Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 267de0a5ac45a1a5079554c1b1b9ed3b8ee80b68e27b1ee99f4eed5cf479a507
---

**Status:** DEFER (trigger mechanism named but not fired)

**Deferred scope:** LLM-based automatic edge derivation (Memora-style `cues:`)

**Trigger to fire:** extend Task-99 benchmark with relational/multi-hop question types; measure whether recall suffers without links

**Governance rule:** cannot build inside a DEFER slice without (A) arguing scope or (B) firing trigger first

**Current state:** auto-extract never sets `related:` links; ~5% of facts have them (hand-written).

**Why:** Architectural governance prevents decisions from bypassing explicit deferrals. Task 261 proposes deterministic similarity matching, which may not fall in scope of what ADR-0023 deferred.

**How to apply:** Task 261 must choose Path A (argue deterministic work is outside scope; revisit ADR) or Path B (fire benchmark trigger first). Document the choice explicitly.
