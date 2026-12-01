# Source data

`12620514.xlsx` is the original source workbook for the CAP776 Season 2 analysis.

- The notebook reads this file from `data/12620514.xlsx`.
- Preserve the workbook filename and the source worksheet tabs.
- Expected fields are read from columns A:N beginning at Excel row 7, as documented in the notebook.
- Treat the workbook as read-only. Generated tables, figures and reports belong in `outputs/`.
- Missing or invalid observations must be reported by the audit, not replaced with invented source data.
