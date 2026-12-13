# Quality assurance and environment

## Supported environment

- Python: `>=3.12,<3.16`
- Runtime libraries: NumPy, Pandas, Matplotlib
- Test runner: Pytest
- Exact direct dependency versions are maintained in `pyproject.toml`; `requirements.txt` installs the project in editable mode with its development extra.

## Create and install a local environment

Linux/macOS:

```bash
python3.15 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Windows PowerShell:

```powershell
py -3.15 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Use another installed interpreter in the declared Python range if Python 3.15 is unavailable. Keep `.venv` local and do not commit environment files.

## Checks

From the activated environment, run:

```bash
python --version
python -m pip check
python -m pytest
```

The current test files are placeholders, so a passing test-runner exit status does not establish that the coursework pipeline works. Add focused behavioral tests as functionality is independently implemented. For the real-data workflow, verify the input path and resulting outputs explicitly; never treat an absent dataset as a successful run.

## Data handling

The provided `data/taxi_data.csv` is a local input and must not be added to Git or submission archives. Keep generated figures, tables, logs, and reports in their designated output directories. Do not overwrite the supplied summary log when appending future reports.
