---
id: P-GAR3BY4G
aliases: [P-GAR3BY4G]
type: project
shape: Preference
title: Workflow Changes Require Manual Approval
created_at: 2026-08-15T10:31:21Z
write_source: auto-extract
trust: medium
recurrence_count: 1
source_file: auto-extract
source_line: 1
source_sha1: eda289a5fe7b5476e0b500471deda86360079cda7533bf5fcbec2579ce5425a9
---

Workflow-file changes (GitHub Actions version bumps in files like security.yml) are on an explicit stop-list: they must be reviewed and explicitly approved by the user before merging, even if all automated checks are green.

**Why:** Workflow changes can affect build gates, security scanning, and deployment behavior. They require human judgment even when technically correct.

**How to apply:** When a workflow-file change is ready (all checks green), flag it to the user, explain what's changing, and request explicit approval before merging. Do not auto-merge workflow changes regardless of check status.
