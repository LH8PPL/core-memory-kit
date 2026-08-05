---
id: P-M36P6ZTA
aliases: [P-M36P6ZTA]
type: project
shape: State
title: W2 Semantic Live Test at Cut-Gate
created_at: 2026-08-04T19:04:44Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: 326fa0fea7ee3b265fa8ce151156b17bca878c8f794376dfa059001f28ea22b8
---

- W2 is the semantic live-verify test embedded in the cut-gate that runs at every deployment boundary
- Uses a real embedder with hybrid search (default mode)
- Tests paraphrase queries with zero keyword overlap to verify semantic recall
- Example queries: "how do we manage python dependencies", "where does business logic belong"
- Correctly asserts that the right fact is returned
- Currently tests fresh-state only (clean install, one session, one index build)

**Why:** W2 is the project's semantic end-to-end test; it correctly passes on fresh indices but structurally cannot detect aged-corpus bugs (rowid/vector desync after rebuilds)

**How to apply:** Recognize W2 as the existing semantic verification gate; understand that fresh-state passing is insufficient; the aged-corpus gate stage is a necessary complement to catch this class of bug
