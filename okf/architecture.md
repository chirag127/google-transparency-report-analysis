---
type: Architecture
description: Structure and data flow of the gtra package and static site, as of commit e06eb76.
tags: [python, pandas, chartjs, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

All code is in commit `e06eb76`. The current working tree holds only AGENTS.md and okf/.

- `src/gtra/datasets.py` - `DATASETS` registry of 8 ids: copyright, gov-removals, gov-user-data, https, safe-browsing, email-encryption, eu-privacy, traffic-disruptions. `DATASET_BY_ID` maps id to entry.
- `src/gtra/download.py` - `download_copyright`, `download_dataset`, `download_all`. Caches files under `data/<id>/`; `force` re-fetches.
- `src/gtra/analyze.py` - `analyze_copyright` does full analysis of the copyright bulk CSV. Other datasets use `analyze_stub`. `main()` is the CLI.
- `src/gtra/charts.py` - matplotlib/seaborn helpers.
- `src/gtra/build_site_data.py` - `build()` writes JSON from `output/` into `docs/data/`.
- `src/copyright_removals/` - earlier copyright-only package. [GUESS] superseded by gtra.
- `docs/` - static HTML pages per dataset, `assets/app.js` (Chart.js) and `style.css`.

Flow: download -> analyze -> charts and output JSON -> build_site_data -> docs/data -> static site.
