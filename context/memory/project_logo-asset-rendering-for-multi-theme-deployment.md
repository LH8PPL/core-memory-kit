---
id: P-DEMBX2WX
type: project
title: Logo/Asset Rendering for Multi-Theme Deployment
created_at: 2026-06-16T05:17:51Z
write_source: auto-extract
trust: medium
source_file: auto-extract
source_line: 1
source_sha1: bf48f1e8c3cb339ef31eefab5774cae8174d8b224dfd0e71d29196312b355b37
---

- **Dark mode safety:** Use `<picture>` tag with explicit light/dark variants (not hardcoded text colors that vanish on dark theme)
- **README deployment:** Repo-relative SVG paths for GitHub; absolute raw-content URLs for npm docs (since `/docs/` doesn't ship in npm tarball)
- **Test both renders** before final commit — dark mode was caught pre-ship because assistant explicitly rendered + visually verified
- Asset files (source PNG + scratch HTML) are gitignored; final SVG is committed
