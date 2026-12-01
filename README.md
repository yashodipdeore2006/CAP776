# CAP776 — Major Project: My Data, My Story (Season 2)

A reproducible notebook-led analysis of a 110-day personal activity log. The project audits source records, calculates the project-defined PAI composite and component indices, compares time periods and day types, analyses correlations and outliers, generates visualisations, and exports a structured PDF report.

## Repository layout

```text
CAP776/
├── data/
│   ├── 12620514.xlsx
│   └── README.md
├── src/
│   ├── CAP776_Major_Project_Season_2_complete.ipynb
│   └── README.md
├── docs/
│   ├── CAP776_Major_Project_Report.md
│   ├── PROJECT_OVERVIEW.md
│   └── METHODOLOGY_AND_REPRODUCIBILITY.md
├── outputs/
│   └── .gitkeep
├── README.md
├── requirements.txt
└── .gitignore
```

## Project report

The six-section major project report is available at [docs/CAP776_Major_Project_Report.md](docs/CAP776_Major_Project_Report.md). It follows the provided sample report structure and documents the implemented architecture, data audit, nine indices, comparisons, visual portfolio, statistical methods, diagnostic findings, SMART actions and reproducibility.

**Report status:** results-ready draft. The recording window ends on 4 December 2026. Replace marked result cells with the outputs from a clean notebook run after that date before final academic submission. The sample report's identity and illustrative figures have not been copied.

## Setup and execution

1. Clone the repository and check out `feat/major-project-season-2`.
2. Create a Python 3.10+ virtual environment.
3. Install dependencies: `pip install -r requirements.txt`.
4. Launch Jupyter from the repository root: `jupyter lab`.
5. Open `src/CAP776_Major_Project_Season_2_complete.ipynb` and select **Kernel → Restart Kernel and Run All**.

The notebook detects the project root whether the kernel starts in the repository root or `src/`. It reads `data/12620514.xlsx` without modifying the workbook and writes generated tables, charts and the PDF report to `outputs/`.

## Analysis window

- Overall: 17 August 2026 – 4 December 2026 (110 calendar days).
- Phase 1: 17 August – 21 September 2026 (36 days).
- Phase 2: 22 September – 4 December 2026 (74 days).

## Interpretation

The PAI composite and its component weights are project-defined implementation assumptions. They are not a clinically validated or universal wellbeing score. Review `docs/METHODOLOGY_AND_REPRODUCIBILITY.md` before interpreting the results.

## Troubleshooting missing Python imports

If VS Code reports missing `scipy` or `reportlab` imports, create the project `.venv`, install `requirements.txt`, and select that same interpreter for both Pylance and the notebook kernel. See [docs/ENVIRONMENT_SETUP.md](docs/ENVIRONMENT_SETUP.md) for the exact PowerShell commands.
