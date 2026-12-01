# Project overview

## Project title

**CAP776 Major Project — My Data, My Story: Season 2**

## Objective

Demonstrate an end-to-end personal activity data workflow: data curation, data analysis, data analytics and knowledge communication. The executable implementation is in `src/`; the source workbook is in `data/`.

## Observation window

| Segment | Dates | Calendar days |
|---|---|---:|
| Overall | 17 Aug 2026 – 4 Dec 2026 | 110 |
| Phase 1 | 17 Aug 2026 – 21 Sep 2026 | 36 |
| Phase 2 | 22 Sep 2026 – 4 Dec 2026 | 74 |

## Analysis workflow

1. Resolve the month-labelled source worksheets and preserve source-row provenance.
2. Audit each expected date as Valid, Missing or Invalid.
3. Calculate the project-defined PAI composite and eight component indices.
4. Compare Phase 1 with Phase 2 and weekdays with weekends.
5. Calculate Pearson/Spearman correlations and identify z-score outliers.
6. Generate six chart types, a correlation heatmap, a 2×2 image board and eight dynamic findings.
7. Produce three quantified SMART recommendations and a six-section PDF report.

## Deliverables

- Self-contained Jupyter notebook under `src/`.
- Original Excel workbook under `data/`.
- Project overview and methodology documentation under `docs/`.
- Regenerable analysis outputs under `outputs/`.
