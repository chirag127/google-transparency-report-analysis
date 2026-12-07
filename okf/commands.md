---
type: Playbook
description: Commands for install, analysis, site export and tests, taken from e06eb76 code and workflows.
tags: [commands, cli, pytest]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Not run here: the working tree has no code (cleared by `a3a564f`). Extract `e06eb76` first. Healthy output below is [GUESS].

## Install

`pip install -r requirements.txt -r requirements-dev.txt && pip install -e .`
Healthy: ends with `Successfully installed gtra-0.1.0`.

## Analyze

`python -m gtra.analyze --dataset copyright --download --report`
Flags: `--dataset` (id or `all`, default copyright), `--download`, `--report`, `--data-dir`, `--output-dir`.
Healthy: download cached under `data/copyright/`, results under `output/`, exit 0.

## Export site data

`python -m gtra.build_site_data`
Healthy: JSON files in `docs/data/`, exit 0.

## Unit tests (CI)

`python -m pytest tests/ -v --ignore=tests/e2e --tb=short`
Healthy: all tests `PASSED`, summary line `N passed`.

## E2E tests

`playwright install chromium`, then `cd docs && python -m http.server 8080 &`, then `python -m pytest tests/e2e/ -v --tb=short`.
Healthy: every page test `PASSED`.
