# Spatiotemporal Mobility Analytics

A research-oriented Python project for the SOE108TC Coursework 2 taxi-mobility analysis. The planned work covers data filtering and imputation, temporal aggregation and reporting, visualization, efficiency benchmarking, and technical reflection. The current repository contains project scaffolding; the assessed analytics implementation has not yet been completed.

## Project structure

- `data/`: local input and processed data. Keep `data/taxi_data.csv` out of Git and submission archives.
- `src/mobility_analytics/`: reusable analytics package.
- `notebooks/`: exploratory and analysis notebooks.
- `tests/`: automated tests.
- `outputs/`: generated figures, tables, and logs.
- `reports/` and `submission/`: project reports and submission materials.
- `docs/`: project documentation and development log.

## Environment setup

Use Python 3.12-3.15. For example, on Linux or macOS:

```bash
python3.15 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The dependency versions are pinned in `pyproject.toml`. Run the available tests with:

```bash
python -m pytest
```

See [QUALITY_ASSURANCE.md](QUALITY_ASSURANCE.md) for Windows setup and validation details, and [PROJECT_SPEC.md](PROJECT_SPEC.md) for the coursework requirements.

## Academic integrity

The coursework specification permits moderate AI use as a coding aid but prohibits directly AI-generated runnable code snippets or complete programs for submission. The student must independently author and understand the assessed implementation. See [AGENTS.md](AGENTS.md) for project-specific working constraints.
