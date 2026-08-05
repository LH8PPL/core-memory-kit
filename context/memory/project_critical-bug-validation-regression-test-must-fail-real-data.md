---
id: P-NE7HYD3C
aliases: [P-NE7HYD3C]
type: project
shape: Preference
title: Critical Bug Validation — Regression Test Must Fail + Real-Data Proof
created_at: 2026-08-04T18:59:40Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: c1cffc6f1578e13d27d64619adaa2b20a36f421d3db8d56f5b3bee505d2908e0
---

When fixing high-impact bugs (especially data corruption), the implementation and validation sequence is deliberate:

1. **Write regression test that fails on current broken code** — this proves the bug exists and the fix is necessary
2. The test mutates and rebuilds state (not just fresh scenarios, which can mask corruption)
3. Test asserts the fix resolves the specific corruption
4. Implement repair path + health check for existing corrupted installs
5. **Validate on real, corrupted production data** before shipping

**Rationale:** Existing test suites pass on happy paths (fresh indexes); corruption only manifests in rebuild scenarios. A red-to-green regression test plus real-world validation is the only proof a fix works.

**Why:** Green tests can mask latent bugs if they only exercise clean state. Data corruption bugs require validation against actual corrupted data to confirm the fix is real.

**How to apply:** For critical bugs: (a) write a test that reproduces and fails on current code, (b) verify it goes red on today's codebase (not theoretical), (c) validate on real corrupted data before shipping, (d) require both test and real-world proof, not one alone.
