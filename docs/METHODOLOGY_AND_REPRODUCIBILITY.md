# Methodology and reproducibility

## Source workbook

The notebook loads `data/12620514.xlsx`. The workbook's month-labelled sheets are resolved through the documented month-keyword rules. The expected source columns A:N are read beginning at Excel row 7. The original workbook is not changed.

## Date audit

The expected calendar spans 17 August through 4 December 2026, inclusive (110 days). Every expected date is classified as Valid, Missing or Invalid. Source sheet and Excel row provenance are retained. Duplicate dates, undated rows, out-of-window rows and invalid time values are disclosed separately. The analysis does not fabricate missing observations.

## PAI indices and scoring assumptions

The notebook presents nine indices: the PAI composite and eight components (TPI, AAI, PhAI, SRI, ABI, TUI, EI and DCI). The defined composite is:

```text
PAI = 0.15*TPI + 0.20*AAI + 0.15*PhAI + 0.20*SRI
    + 0.15*TUI + 0.10*EI + 0.05*global_DCI
```

The weighting and transformations are project implementation assumptions; the brief does not supply a universally validated PAI equation. Minute-based measures and rating-based EI are not all on the same native scale. The composite is therefore an internal project measure, not a normalized clinical or scientific wellbeing score.

For valid-day calculations, blank duration cells contribute zero to the relevant calculation while their original missingness remains visible in the audit. Missing and invalid dates are not treated as valid daily index observations.

## Comparisons and diagnostics

The analysis compares Phase 1 with Phase 2 and weekdays with weekends. Pearson correlation measures linear association; Spearman correlation provides a rank-based comparison. Correlation does not establish causation. Z-score outliers are flags for review, not automatic exclusions.

## Reproducible execution

1. Use Python 3.10 or newer.
2. Install the root-level dependencies with `pip install -r requirements.txt`.
3. Launch Jupyter from the repository root.
4. Open `src/CAP776_Major_Project_Season_2_complete.ipynb`.
5. Restart the kernel and run all cells.

The notebook writes result tables to `outputs/tables/`, figures to `outputs/charts/`, and the generated PDF report to `outputs/reports/`. The output root is resolved to the repository root whether the kernel starts there or in `src/`.

## Final validation

Run against the committed source workbook from a clean kernel. Confirm all source worksheets resolve, all 110 dates are audited, phase counts are 36 and 74, charts render, the image board is 1200×720, dynamic findings and recommendations are generated, and the PDF page-count smoke test passes. JSON/syntax validation alone does not confirm execution against the actual workbook.
