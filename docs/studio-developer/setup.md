# Developer setup

## Windows

Use Git for Windows and 64-bit CPython 3.10 or newer. The commands below use Python 3.12 with the Windows Python launcher. Run them in PowerShell, starting in a short, writable directory to keep dependency paths manageable.

### Clone and create a virtual environment

```powershell
git --version
py -3.12 --version
git clone https://github.com/OSIPI/pyasl-studio.git
cd pyasl-studio
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -c "import sys; print(sys.executable)"
```

The printed path should end in `.venv\Scripts\python.exe`. If PowerShell blocks activation, leave the execution policy unchanged and substitute `.\.venv\Scripts\python.exe` for `python` in the commands below. If the launcher is missing or reports "No installed Python found", use the executable directly. For a default per-user Python 3.12 installation, replace the two `py` commands with the following commands, running the second from the cloned repository before activation.

```powershell
& "$HOME\AppData\Local\Programs\Python\Python312\python.exe" --version
& "$HOME\AppData\Local\Programs\Python\Python312\python.exe" -m venv .venv
```

### Install the project

From the repository root, install the editable package with the GUI, pipeline and development extras. Install pre-commit separately because the development extra does not include it.

```powershell
python -m pip install -e ".[gui,pipeline,dev]" pre-commit
python -m pip check
```

Keep the quotes around the extras. The first installation downloads large packages including TensorFlow and PyQt6. If pip reports that no distribution matches, check your Python version and architecture before recreating the environment.

### Run tests and lint checks

```powershell
python -m pytest tests
python -m ruff check pyasl tests
```

For a focused rerun, pass a single test file to pytest. Quote paths containing spaces.

```powershell
python -m pytest "tests/Smoke Test/test_p1_node_timeout.py"
```

### Check for pre-commit hooks

The current checkout has no tracked `.pre-commit-config.yaml`. Installing the tool alone does not define any checks. Use the direct commands above until the project supplies a configuration.

```powershell
python -m pre_commit --version
if (Test-Path .pre-commit-config.yaml) {
    python -m pre_commit install
    python -m pre_commit run --all-files
}
```

After activating the environment, run `deactivate` to leave it. In a new PowerShell session, return to the repository root and activate the existing environment again.
