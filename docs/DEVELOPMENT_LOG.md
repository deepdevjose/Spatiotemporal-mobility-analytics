# Development log

## 2026-12-07 - Infrastructure milestone

- Inspected the repository inventory, current Git status, existing setup files, package and test placeholders, notebooks, local data, and both coursework PDFs.
- Confirmed that the repository already contains the requested top-level project directories and an untracked local `data/taxi_data.csv` file of about 191 MiB. The file was not Git-tracked and the previous ignore rules did not cover its root-level location.
- Read the official requirements: five assessed sections total 100 marks; notably vectorized Pandas filtering, vendor-aware median imputation, NumPy Haversine features, hourly aggregation/report append, a two-panel Matplotlib dashboard, row-wise versus NumPy benchmarking, and a technical reflection. The specification prohibits directly AI-generated runnable code snippets or complete programs for submission.
- Found Python 3.15.2 and Python 3.12.16. The active Python 3.15.2 has NumPy 2.5.5, Pandas 3.1.1, Matplotlib 3.11.2, and Pytest 9.2.0 installed. The system Python 3.12.16 has no pip module and does not currently have NumPy installed.
- Added project instructions, a distilled coursework specification, quality/environment guidance, pinned project dependencies, local dataset exclusion, and README setup instructions. Created this log to record milestone work.
- Created `.venv` with Python 3.15.2 and installed the editable project and pinned dependencies from `requirements.txt`.

### Environment validation

- `.venv/bin/python -m pip check`: passed; no broken requirements.
- Imported NumPy, Pandas, Matplotlib, Pytest, and the editable `mobility_analytics` package successfully; installed versions are 2.5.5, 3.1.1, 3.11.2, and 9.2.0 respectively.
- `.venv/bin/python -m pytest -q`: exit code 5, no tests collected. Existing test modules contain only module docstrings, so this is not a passing test suite.
- `git diff --check`: passed.
- `git check-ignore -v data/taxi_data.csv`: confirmed the dataset is ignored by `/data/taxi_data.csv`; it remains local and is not Git-tracked.
- Python 3.12.16 is present but its system installation lacks pip and NumPy; only the Python 3.15.2 environment was provisioned and checked in this milestone.

### Repository state notes

- The requested project directories were already present. Existing source and tests are placeholders; no coursework implementation was added.
- Before this milestone, Git already reported a modified `README.md` and multiple untracked scaffold files, including the PDFs, dataset directory, package, tests, and notebooks. Those existing files were preserved; the current README was extended with the requested setup guidance.

## 2026-12-07 - Dataset inspection and exploratory profile

- Read `data/taxi_data.csv` using the project `.venv` with Pandas 3.1.1; the full CSV parsed successfully as 1,458,644 rows by 11 columns. The file is 199,921,928 bytes (190.660 MiB).
- Confirmed 0 missing values across all columns, 0 exact duplicate rows, and 1,458,644 unique non-missing `id` values with no duplicate IDs.
- Recorded full numerical summaries, category and passenger distributions, coordinate ranges, global-coordinate and coursework-bounding-box counts, duration rule counts, and timestamp parse/chronology/duration-consistency checks in `docs/DATASET_PROFILE.md`.
- Measured DataFrame deep memory at 437,593,332 bytes (417.322 MiB); process RSS was 593.9 MiB after loading and peaked at 788.8 MiB during profiling. The host had 23 GiB available before analysis.
- Identified 3,060 passenger counts below 1 (3,000 are 0.5 and 60 are 0), 8,595 trips below 60 seconds, 4 trips over 86,400 seconds, and 1,726 trips with at least one endpoint outside the coursework bounding box. No globally invalid coordinates, missing/invalid timestamps, negative/zero durations, or dropoff-before-pickup trips were found.
- Confirmed the source CSV size and modification timestamp were unchanged after profiling. No dependencies or source CSV content were changed, and no coursework pipeline parts were implemented. The profile includes memory measurements and data-driven implementation cautions.
