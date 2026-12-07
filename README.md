# Google Transparency Report Analysis

Python analysis, Jupyter notebooks and a static Chart.js site for Google Transparency Report datasets. Not affiliated with Google.

## Status

The repository is archived on GitHub. Commit `a3a564f` cleared the tracked files in the working tree. The code, notebooks, site and tests live in commit `e06eb76`. To view them, run `git show e06eb76:<path>` or `git archive e06eb76 | tar -x -C <dir>`.

## Install (from e06eb76)

Requires Python 3.12 or newer.

```bash
pip install -r requirements.txt -r requirements-dev.txt
pip install -e .
```

## Run

```bash
python -m gtra.analyze --dataset copyright --download --report
python -m gtra.analyze --dataset all --report
python -m gtra.build_site_data
jupyter notebook notebooks/google-transparency-report-analysis.ipynb
```

## Test

```bash
python -m pytest tests/ -v --ignore=tests/e2e --tb=short
playwright install chromium
(cd docs && python -m http.server 8080 &) ; python -m pytest tests/e2e/ -v
```

## Configuration

No environment variables. `gtra.analyze` takes `--data-dir` (default `data/`) and `--output-dir` (default `output/`). Site JSON goes to `docs/data/`.

## Layout

- `src/gtra/` - dataset registry, download, analysis, charts, site-data export.
- `src/copyright_removals/` - older copyright-only download and analysis.
- `notebooks/` - master notebook and copyright deep-dive.
- `docs/` - static site, deployed by GitHub Pages.
- `tests/` - unit tests and Playwright e2e tests.
- `.github/workflows/` - ci, e2e, deploy, megalinter.

More detail: [okf/index.md](okf/index.md).
