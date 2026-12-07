---
type: Reference
description: Design decisions evident in the code and repo history.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- src layout with setuptools; package name `gtra`, Python 3.12+.
- Only the copyright dataset gets full analysis, because Google ships it as a bulk download. Other datasets are stubs.
- Downloads are cached on disk to avoid re-fetching large files.
- Site is static HTML plus Chart.js with no build step, served from `docs/` by GitHub Pages.
- CI runs unit tests without e2e; e2e runs in a separate workflow against a local http.server.
- Repo is archived. Working tree was cleared in `a3a564f`; code is kept in `e06eb76`.
