---
id: P-HaVQ2CaT
type: project
title: v0.3.2 Release Readiness and Manual Gate Steps
created_at: 2026-06-16T05:17:51Z
write_source: auto-extract
trust: medium
source_file: auto-extract
source_line: 1
source_sha1: 0dadab59b9154b2e15453a13844dbe7cd7ef9aa3956ecd761d2a5059806a0aa3
---

- **Code-ready criteria:** PRs #191, #192, #147, #153 (README, logo, fixes, test probes all green)
- **Cut-guide:** Verified + probes verified (runnable)
- **README + logo:** Both finalized and committed
- **Manual gate steps (user-owned):** 
  - Cut-gate run (`npm run release -- patch` — assistant can prep, user runs)
  - Tag-push (user does)
- Assistant can optionally prep npm tarball for real 0.3.2 test before manual cut
