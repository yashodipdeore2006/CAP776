# Python environment and VS Code setup

## Why the diagnostics appeared

The reported `ModuleNotFoundError: No module named 'scipy'` and unresolved `reportlab` imports mean the Python environment selected by VS Code / Jupyter did not contain those packages. The project declares both in the root-level `requirements.txt`; they must be installed into the active interpreter.

Pylance and Jupyter can use different Python environments. Installing a package into one environment does not make it available to the other.

## Create the project environment (Windows PowerShell)

Run these commands from the CAP776 repository root:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install ipykernel
```

## Point VS Code and Jupyter to the same interpreter

1. Open the repository root folder in VS Code.
2. Open the Command Palette and run **Python: Select Interpreter**.
3. Select `.venv\Scripts\python.exe`.
4. Open the notebook and use **Select Kernel**.
5. Select the same `.venv` Python environment.
6. Restart the notebook kernel and run all cells.

The notebook includes a dependency bootstrap cell. It checks the active kernel and, when a required package is missing, runs that kernel's Python executable with `pip install -r requirements.txt`. This is a recovery safeguard; the recommended reproducible setup is to create the virtual environment and install requirements before running the analysis.

## Verify the imports

Run this in the VS Code terminal:

```powershell
.\.venv\Scripts\python.exe -c "import scipy, reportlab, numpy, pandas, matplotlib, seaborn; from PIL import Image; print('All CAP776 imports are available.')"
```

Expected output:

```text
All CAP776 imports are available.
```

## Distinguish code errors from editor diagnostics

- `ModuleNotFoundError` is a runtime import failure in the active kernel.
- Pylance `reportMissingImports` / `reportMissingModuleSource` means its selected interpreter cannot resolve the package.
- cSpell warnings are dictionary warnings, not Python runtime errors. The repository `.cspell.json` contains technical names used in the report exporter and analysis documentation.
