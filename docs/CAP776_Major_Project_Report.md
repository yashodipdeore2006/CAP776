**CAP776 \| PROGRAMMING IN PYTHON**

**MAJOR PROJECT  
REPORT**

**My Data, My Story: Season 2**

Visual & Diagnostic Personal Activity Intelligence  
Units IV–VI Analytics Report

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| **Field**           | **Details**                | **Field**               | **Details**                   |
|---------------------|----------------------------|-------------------------|-------------------------------|
| Student Name        | Yashodip Deore             | Registration / Roll No. | \[Enter registration number\] |
| Programme / Section | CAP776 / \[Enter section\] | Faculty / Guide         | \[Enter faculty name\]        |
| Recording Window    | 17 Aug 2026 – 04 Dec 2026  | Phase Split             | P1: 36 days \| P2: 74 days    |
| Report Prepared     | 01 December 2026           | Submission Date         | \[Enter submission date\]     |

**RESULTS-READY REPORT DRAFT**

> The tracking window ends on 04 December 2026. As this report is prepared on 01 December 2026, final data-derived metrics, charts and recommendations must be refreshed after the window closes and the notebook is executed against the committed workbook.

# Executive Summary

My Data, My Story: Season 2 is a notebook-led Personal Activity Intelligence (PAI) project that extends a daily activity log into a longitudinal analytics workflow. It examines the 110-calendar-day period from 17 August 2026 to 4 December 2026 and separates the window into Phase 1 (17 August–21 September, 36 days) and Phase 2 (22 September–4 December, 74 days). The primary implementation is a self-contained Jupyter notebook stored in src/, with the supplied Excel workbook stored in data/.

The system uses Pandas for workbook ingestion, record provenance, date alignment and validation; NumPy for vectorized index calculations and outlier diagnostics; Matplotlib and Seaborn for statistical storytelling; and Pillow (PIL) for the 2×2 visual summary board. The PAIProject class contains the data and analytics pipeline, while SubmissionExporter writes reusable tables, chart images, a PDF report and a project manifest.

The analysis is designed to classify every expected date as Valid, Missing or Invalid; compare all nine displayed indices across the two phases and between weekdays and weekends; quantify selected activity-to-experience relationships with Pearson and Spearman correlations; and review extreme observations using absolute z-scores greater than three. Notes are assigned to keyword-based themes, and the report generator derives findings and quantified planning actions from the computed outputs.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Data integrity and reporting status</strong></p>
<p>No numeric results from the example report have been copied into this document. The live workbook was not executed in this report-generation runtime, and the stated recording window has not yet closed on the preparation date. Numerical result cells are therefore explicitly marked for population from the notebook outputs.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## Project scope and course alignment

| **Course unit**                 | **Implementation in this project**                                                                                                                 | **Evidence / deliverable**                                           |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Unit IV — NumPy and Pandas      | Workbook ingestion, data cleaning, 110-day audit, vectorized index calculations, phase/day-type comparisons, correlations and z-score diagnostics. | Audit tables, daily index table, comparison tables, statistics CSVs. |
| Unit V — Matplotlib and Seaborn | Time-series, time-budget, distribution, regression and correlation visualisations.                                                                 | Chart portfolio and executive multi-subplot figure.                  |
| Unit VI — Pillow / PIL          | Fit and resize selected charts, enhance contrast, add tile borders and composite a 2×2 board.                                                      | 1200×720 report-ready image board.                                   |

## Reporting boundary

This report documents the implemented system, its analysis design and the interpretation rules. Final descriptive statistics, charts, correlations, audit counts and data-derived recommendations must be inserted from a clean run of the notebook after 04 December 2026. The sample report is used as a structural reference only; its student identity and illustrative numeric results are not part of this project.

# 1. System Architecture (OOP) and Data Pipeline

The implementation is intentionally delivered as one self-contained Jupyter notebook. This keeps the assignment execution path simple and avoids duplicate source modules with potentially inconsistent logic. The main PAIProject class coordinates workbook loading, validation, calculations, comparisons, statistical analysis and chart generation. The SubmissionExporter class packages the resulting tables, figures, image board, PDF and manifest.

\
```mermaid
flowchart LR
    A["Source workbook<br/>data/12620514.xlsx"] --> B["Pandas ingestion<br/>110-day audit"]
    B --> C["PAIProject<br/>NumPy + Pandas<br/>9 indices and diagnostics"]
    C --> D["Matplotlib / Seaborn<br/>visual analytics"]
    D --> E["Pillow board<br/>SubmissionExporter<br/>PDF + manifest"]
```

Figure 1. Implemented high-level architecture. The diagram describes the code path and is not a plot of the source activity data.

## 1.1 Main software components

| **Component**          | **Responsibility**                                                                 | **Key operations**                                                                                                                                                              |
|------------------------|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PAIProject             | Owns the data pipeline and computed analysis state.                                | resolve_sheets(), load_workbook(), audit_and_clean(), calculate_indices(), comparison_tables(), correlation_analysis(), outlier_analysis(), build_visuals(), build_pil_board(). |
| SubmissionExporter     | Exports the reproducible analysis package.                                         | Writes audit/index/comparison/statistics CSVs, PNG charts, PIL board, PDF report and project_manifest.json.                                                                     |
| Notebook configuration | Defines the analysis window, workbook mapping, scoring rules and output locations. | Start/end dates, phase boundary, expected day count, sheet keyword rules, raw-column mapping and dependency setup.                                                              |

## 1.2 Workbook ingestion contract

- Source file: data/12620514.xlsx, read-only.

- Expected month-labelled sheets: August, October, and the November/December worksheet (matched by sheet-name keywords).

- Input mapping: columns A:N beginning at Excel row 7, covering Date, Sleep, Fitness, Study, Coding, Class, Classes_Attended, Other_Activities, Total_Tracked, Free_Time, Feeling, Satisfaction, Energy and Notes.

- Source provenance is retained through Source_Sheet, Source_Period and Excel_Row fields, allowing validation findings to be traced back to the workbook.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Design principle</strong></p>
<p>The workbook is the source of truth. The notebook does not create missing daily observations and does not modify the Excel file.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 1.3 110-Day Data Audit and Cleaning Rules

The audit constructs a complete expected calendar from 17 August through 4 December 2026 (110 dates). Source rows are parsed and normalised, numeric activity fields are coerced, text values are trimmed, and duplicate dates are reviewed before a daily row is selected. For duplicate dates within the analysis window, the implementation prioritises a range-valid row, then a row with activity, then the more complete source row.

| **Audit rule**                 | **Implementation**                                                                                                                                                                    |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Missing date                   | No source record exists for an expected calendar date.                                                                                                                                |
| No activity entered            | A dated row exists but none of the tracked activity-duration fields contains an activity value; the expected date is classified as Missing.                                           |
| Invalid range                  | Any tracked time value is negative or exceeds 1,440 minutes, or the combined daily allocation across Sleep, Fitness, Study, Coding, Class and Other Activities exceeds 1,440 minutes. |
| Valid date                     | A dated expected-calendar row has at least one activity entry and passes the configured range checks.                                                                                 |
| Additional raw-row disclosures | Duplicate extra records, undated non-empty rows, out-of-window rows and raw range/allocation violations are reported separately.                                                      |

## 1.4 Calendar and audit summary

<table>
<colgroup>
<col style="width: 30%" />
<col style="width: 22%" />
<col style="width: 22%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Audit metric</strong></th>
<th><strong>Phase 1<br />
17 Aug–21 Sep</strong></th>
<th><strong>Phase 2<br />
22 Sep–04 Dec</strong></th>
<th><strong>Full window<br />
110 days</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Expected calendar days</td>
<td>36</td>
<td>74</td>
<td>110</td>
</tr>
<tr class="even">
<td>Valid recorded days</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
</tr>
<tr class="odd">
<td>Missing / unlogged days</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
</tr>
<tr class="even">
<td>Invalid / excluded days</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
</tr>
<tr class="odd">
<td>Data Continuity Index (DCI)</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
<td>[Notebook result]</td>
</tr>
</tbody>
</table>

Populate the result cells from outputs/tables/daily_110_day_audit.csv and outputs/tables/data_audit_summary.csv after running the notebook. Do not use the sample report values.

## 1.5 Data quality interpretation

DCI is calculated as valid recorded days divided by expected calendar days, multiplied by 100. It measures coverage of the expected window; it does not measure the correctness of every subjective rating or the accuracy of activity logging. Missing raw cells remain visible in the audit. For daily index arithmetic only, a missing minute field on an otherwise valid date contributes zero for that activity, while the original missingness is retained for transparency.

# 2. Longitudinal Activity Summary and PAI Index Design

The notebook calculates nine displayed indices: the Personal Activity Index (PAI) composite plus eight components. The index table is computed with vectorized Pandas and NumPy operations over the audited daily calendar. The composite formula is an explicit project assumption; the assignment brief does not define a universal PAI equation.

| **Code** | **Index**               | **Definition in the implementation**                                                                       | **Native unit** |
|----------|-------------------------|------------------------------------------------------------------------------------------------------------|-----------------|
| TPI      | Tech Productivity Index | Daily Coding duration.                                                                                     | Minutes / day   |
| AAI      | Academic Activity Index | Daily Study + Class duration.                                                                              | Minutes / day   |
| PhAI     | Physical Activity Index | Daily Fitness duration.                                                                                    | Minutes / day   |
| SRI      | Sleep & Recovery Index  | Daily Sleep duration.                                                                                      | Minutes / day   |
| ABI      | Activity Balance Index  | Recorded Free_Time; if absent, derived as 1,440 minutes less tracked activity allocation, clipped at zero. | Minutes / day   |
| TUI      | Time Utilization Index  | Recorded Total_Tracked; if absent, derived from Sleep, Fitness, Study, Coding, Class and Other Activities. | Minutes / day   |
| EI       | Experience Index        | Mean of mapped Feeling, Satisfaction and Energy scores, skipping missing ratings.                          | Score scale     |
| DCI      | Data Continuity Index   | Daily flag is 100 for Valid and 0 otherwise; overall valid-day percentage is used in PAI.                  | Percent / flag  |
| PAI      | Personal Activity Index | Weighted composite of activity components and global DCI.                                                  | Project score   |

## 2.1 Experience rating mappings

| **Input field** | **Mapping used by the notebook**                                                       |
|-----------------|----------------------------------------------------------------------------------------|
| Feeling         | Excellent = 5; Good = 4; Neutral = 3; Low = 2; Stressed = 1.                           |
| Satisfaction    | Very Satisfied = 5; Satisfied = 4; Neutral = 3; Unsatisfied = 2; Very Unsatisfied = 1. |
| Energy          | High = 5; Medium = 3; Low = 1.                                                         |

## 2.2 Composite formula

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>PAI = 0.15*TPI + 0.20*AAI + 0.15*PhAI + 0.20*SRI</p>
<p>+ 0.15*TUI + 0.10*EI + 0.05*global_DCI</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

The global_DCI term is the valid-day percentage across the complete 110-day expected window. The daily DCI column remains a separate 0/100 status flag. ABI is reported as a component index but is not included in the implemented PAI composite equation.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Important limitation</strong></p>
<p>The components are expressed on different native scales: most are minutes/day, EI is a mapped rating average and global DCI is a percentage. The weighted output is a project-specific index, not a validated or dimensionless measure. Comparisons are meaningful only under the same definitions and input window.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 2.3 Phase 1 vs Phase 2 and Weekday vs Weekend Comparison

The phase comparison groups the daily calendar by the fixed phase boundary: Phase 1 ends on 21 September 2026 and Phase 2 begins on 22 September 2026. The notebook reports the mean for each of the nine displayed indices and calculates the absolute change as Phase 2 minus Phase 1. A separate day-type table calculates Weekend minus Weekday.

<table>
<colgroup>
<col style="width: 12%" />
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 26%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Index</strong></th>
<th><strong>Phase 1 mean</strong></th>
<th><strong>Phase 2 mean</strong></th>
<th><strong>Season 2 mean</strong></th>
<th><strong>Phase change<br />
(P2 − P1)</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>PAI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="even">
<td>TPI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="odd">
<td>AAI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="even">
<td>PhAI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="odd">
<td>SRI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="even">
<td>ABI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="odd">
<td>TUI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="even">
<td>EI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
<tr class="odd">
<td>DCI</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
<td>[Run result]</td>
</tr>
</tbody>
</table>

Source: outputs/tables/phase_1_vs_phase_2_all_indices.csv. The season mean is calculated over valid daily rows; confirm denominator and status coverage using the accompanying audit table.

## 2.4 Day-type comparison

| **Index** | **Weekday mean** | **Weekend mean** | **Weekend − Weekday** |
|-----------|------------------|------------------|-----------------------|
| PAI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| TPI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| AAI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| PhAI      | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| SRI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| ABI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| TUI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| EI        | \[Run result\]   | \[Run result\]   | \[Run result\]        |
| DCI       | \[Run result\]   | \[Run result\]   | \[Run result\]        |

## 2.5 How to interpret the deltas

- Positive Phase change means the average Phase 2 index value exceeded the Phase 1 value; negative means it decreased.

- For ABI, a decrease means less recorded or derived unallocated time; it should be interpreted together with TUI and the activity allocation table.

- DCI differences are coverage changes, not activity improvements.

- Differences are descriptive and do not imply that the phase boundary caused the change.

# 3. Visual Analytics and Unit V Storytelling Portfolio

The notebook creates a multi-view visual portfolio so that the 110-day activity log can be interpreted through trend, allocation, distribution and association perspectives. Visuals are computed from valid daily rows and the audited calendar; axis scales and status context should be retained when interpreting the exported images.

| **Figure / output**        | **Visual type**                 | **Analytical question answered**                                                                                                               |
|----------------------------|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| 01_pai_line.png            | Line plot with moving averages  | How did PAI evolve across the recording window, and how did 7-calendar-day TPI and AAI averages behave around the 21 September phase boundary? |
| 02_weekly_stacked_bar.png  | Weekly stacked bar chart        | How was average daily time distributed across tracked activities and derived unaccounted time each week?                                       |
| 03_time_pie.png            | Overall allocation pie chart    | What share of the average 1,440-minute day belongs to each recorded or derived category?                                                       |
| 04_box_weekday_weekend.png | Box-and-whisker plots           | How do Sleep and Coding distributions differ between weekdays and weekends?                                                                    |
| 05_histograms.png          | Histograms with KDE             | What are the distributions and concentrations of Sleep and Coding by day type?                                                                 |
| 06_scatter_regression.png  | Scatter plots with regression   | What associations are visible between Sleep and Energy, and Coding and Satisfaction?                                                           |
| 07_correlation_heatmap.png | Correlation heatmap             | How are the selected PAI component indices linearly associated with one another?                                                               |
| 08_executive_figure.png    | 2×2 Matplotlib / Seaborn figure | Can the core trend, time allocation, sleep spread and sleep-energy relationship be viewed together?                                            |

## 3.1 Chart selection rationale

The line chart is suitable for ordered temporal observations; the moving average reduces daily noise without replacing the raw series. The stacked bars and pie chart show how a fixed 1,440-minute day is allocated. Box plots summarise medians, spread and potential outliers, while histograms show the shape of the distributions. Regression plots show direction and dispersion for selected activity-rating pairs; the heatmap gives a compact view of pairwise linear relationships.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Visual integrity</strong></p>
<p>A chart is evidence only when it is generated from the committed workbook and accompanied by the audit denominator. The figure captions and analysis text should describe observed outputs, not expected trends or sample-report values.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 3.2 Unit VI PIL Image Processing and Composite Board

The PIL post-processing step assembles four selected plots into one high-resolution summary image for the written report and viva. It takes the daily PAI trajectory, weekly allocation chart, weekday/weekend box plots and scatter/regression figure as the default panels.

| Board panel | Content |
|---|---|
| 1 - Time-series | PAI trajectory with seven-day moving average |
| 2 - Time allocation | Weekly stacked bars and overall 1,440-minute split |
| 3 - Distribution | Sleep and Coding weekday/weekend box plots |
| 4 - Association | Sleep-Energy and Coding-Satisfaction regression views |

Figure 2. Schematic of the four-panel composition. This is a workflow illustration; actual chart tiles are rendered by the notebook from workbook data.

| **Processing operation** | **Implementation detail**                                           | **Purpose**                                                         |
|--------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------|
| Canvas                   | RGB image, 1200 × 720 pixels.                                       | Consistent report-ready output size.                                |
| Tile layout              | Four tiles, nominal 560 × 320 px, 20 px gap and 20 px outer margin. | 2×2 visual hierarchy.                                               |
| Fit / resize             | ImageOps.fit with LANCZOS resampling.                               | Uniform dimensions and quality resizing.                            |
| Enhancement              | ImageEnhance.Contrast factor 1.08.                                  | Improve visual separation without changing underlying chart values. |
| Framing                  | Five-pixel white tile border on a dark navy canvas.                 | Separate panels and establish a clean presentation frame.           |
| Export                   | 09_pil_2x2_summary_board.png at 300-DPI metadata.                   | Reusable image for the PDF report and viva.                         |

## 3.3 Figure placement in the final submission

The actual exported board should be inserted as Figure 1 in the final result-complete report. The four underlying chart PNGs should also be retained in outputs/charts/ so that each panel can be inspected independently. The board must be checked for clipped titles, unreadable axis labels and overly dense legends before submission.

# 4. Statistical Correlation and Qualitative Note Theme Analysis

The statistical module pairs valid daily activity observations with mapped subjective ratings. It reports Pearson r and its p-value for linear association, Spearman rho and its p-value for rank-based association, and the actual pairwise-complete sample size (n). Correlations are descriptive evidence and do not establish causation.

| **Feature pair**      | **X variable** | **Y variable**     | **Test output**                          |
|-----------------------|----------------|--------------------|------------------------------------------|
| Sleep ↔ Energy        | Sleep minutes  | Energy score       | Pearson r / p; Spearman rho / p; valid n |
| Coding ↔ Satisfaction | Coding minutes | Satisfaction score | Pearson r / p; Spearman rho / p; valid n |
| Study ↔ Satisfaction  | Study minutes  | Satisfaction score | Pearson r / p; Spearman rho / p; valid n |
| Coding ↔ Energy       | Coding minutes | Energy score       | Pearson r / p; Spearman rho / p; valid n |
| Sleep ↔ Satisfaction  | Sleep minutes  | Satisfaction score | Pearson r / p; Spearman rho / p; valid n |

## 4.1 Z-score outlier diagnostics

For Sleep, Fitness, Study, Coding, Class, Other Activities, Total Tracked and Free Time, the notebook computes population-standardised z-scores using the valid-day mean and population standard deviation (ddof = 0). Observations with an absolute z-score greater than 3 are flagged. A flag is a review signal; it is not an automatic reason to delete a record.

## 4.2 Qualitative notes grouping

| **Category**            | **Keyword examples used by the notebook**                                      |
|-------------------------|--------------------------------------------------------------------------------|
| Coding / technical work | code, coding, program, debug, project, development, github, python, javascript |
| Study / academics       | study, class, lecture, assignment, exam, college, university, learn, revision  |
| Fitness / health        | gym, workout, fitness, run, walk, exercise, sport, health                      |
| Sleep / recovery        | sleep, tired, rest, nap, insomnia, recovery                                    |
| Mood / stress           | stress, stressed, happy, sad, anxious, tension, mood, motivation               |
| Social / personal       | friend, family, social, outing, travel, event, meeting                         |
| Other / uncategorised   | Notes that do not match an earlier keyword rule or are missing.                |

## 4.3 Reporting requirements

The final report must copy each correlation coefficient, p-value and valid n from correlation_analysis.csv. It should identify the strongest measured relationship by absolute Pearson r, disclose its sample size, and describe it as an association. The note-theme table should report counts from notes_keyword_categories.csv; keyword matching is a lightweight grouping technique and does not replace human reading of the original notes.

# 5. Diagnostic Findings and Evidence-Based SMART Recommendations

The notebook generates up to eight distinct findings from data quality, phase deltas, day-type deltas, average time allocation, correlation results, qualitative note themes and z-score diagnostics. The final submission should select at least five findings that have a supporting table or chart and explain the practical meaning without causal overstatement.

## 5.1 Evidence-backed finding structure

| **Finding area**                   | **Evidence source**                       | **What to report after execution**                                                     |
|------------------------------------|-------------------------------------------|----------------------------------------------------------------------------------------|
| Data integrity                     | 110-day audit and phase coverage table    | Valid, missing and invalid dates; full-window and phase DCI.                           |
| Phase progression                  | PAI index comparison                      | Direction and size of PAI change; component with the largest absolute phase shift.     |
| Weekday / weekend pattern          | Day-type comparison and box plots         | Meaningful differences in sleep, coding, fitness and experience; include denominators. |
| Time allocation                    | Weekly stacked bars and overall pie chart | Largest time category, unaccounted minutes and any visible week-to-week change.        |
| Activity / experience relationship | Pearson and Spearman correlation table    | Strongest measured relationship, coefficient, p-value and pairwise n.                  |
| Data anomalies and notes           | Z-score summary and notes categories      | Variables with most flags and most frequent note category; discuss review needs.       |

## 5.2 Quantified SMART actions produced by the implementation

| **Action**            | **Baseline source**         | **30-day target**                                    | **Weekly execution**                                            |
|-----------------------|-----------------------------|------------------------------------------------------|-----------------------------------------------------------------|
| Sleep and recovery    | Mean SRI across valid days  | Reach or maintain at least 450 minutes/day.          | Log sleep daily; review the seven-day average every Sunday.     |
| Focused coding blocks | Mean TPI across valid days  | Add 30 focused coding minutes on five days per week. | Schedule five protected sessions and log actual coding minutes. |
| Physical activity     | Mean PhAI across valid days | Add 15 activity minutes on five days per week.       | Log five sessions weekly and compare week-to-week averages.     |

## 5.3 Formula sensitivity (not a causal forecast)

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Sleep sensitivity = 0.20 × max(0, 450 − baseline SRI)</p>
<p>Coding sensitivity = 0.15 × (30 × 5 / 7) = 3.21 PAI points</p>
<p>Fitness sensitivity = 0.15 × (15 × 5 / 7) = 1.61 PAI points</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

The sensitivities above are arithmetic implications of the notebook-defined PAI weights, holding all other components constant. They do not predict that the real-world PAI or a health outcome will improve by that amount. The sleep sensitivity is dependent on the measured baseline and is zero when the average SRI is already at or above 450 minutes/day.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Recommendation quality rule</strong></p>
<p>Keep only actions that address an observed gap in the executed data. Do not claim a baseline, expected lift or behavioural effect until the notebook has been run and its results reviewed.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# 6. Reproducibility, Limitations and Student Declaration

## 6.1 Repository and execution environment

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p>CAP776/</p>
<p>├── data/12620514.xlsx</p>
<p>├── src/CAP776_Major_Project_Season_2_complete.ipynb</p>
<p>├── docs/</p>
<p>├── outputs/</p>
<p>├── requirements.txt</p>
<p>└── README.md</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

The report is stored under docs/ in the same repository structure as the source notebook and workbook. The notebook is self-contained and is executed from the repository root using the relative source path data/12620514.xlsx. Dependencies are declared in requirements.txt, including pandas, numpy, matplotlib, seaborn, scipy, openpyxl, Pillow, reportlab, IPython, notebook and JupyterLab.

## 6.2 Reproducible run procedure

- Clone the repository and switch to feat/major-project-season-2.

- Create and activate a Python 3.10+ virtual environment.

- Install dependencies using pip install -r requirements.txt.

- Launch Jupyter from the repository root and open src/CAP776_Major_Project_Season_2_complete.ipynb.

- Restart the kernel and run all cells after the recording window has closed.

- Inspect the 110-day audit, phase/day-type comparisons, correlations, outlier summary, note categories, charts and PIL board.

- Check outputs/reports/ and outputs/project_manifest.json; record the source workbook SHA-256 from the manifest.

- Update the result placeholders in this report from the generated tables and re-export the final PDF.

## 6.3 Limitations and interpretation safeguards

- The data are self-recorded and may contain recall, rounding or logging bias; the audit can identify structural gaps but cannot verify every reported activity duration.

- PAI is a project-specific weighted score, not a validated psychometric, health or productivity instrument. Minute-based components and rating-based EI are on different native scales.

- A blank minute field contributes zero only for daily arithmetic on an otherwise valid record; the blank remains visible in the audit.

- Pearson and Spearman tests are observational. Correlation and regression lines do not establish direction of effect or causation.

- Keyword-based notes categories are rule-based and may misclassify ambiguous language; source notes should be reviewed before quoting themes.

- Z-score flags identify unusual observations and should be investigated, not automatically deleted.

## 6.4 Student declaration

At final submission, I will verify that the daily activity workbook represents the records maintained for the stated analysis window and that the source code, generated tables and report agree. All derived tables and figures will be generated from the committed source workbook. Any corrections to source data or methodology will be disclosed. This declaration should be signed only after the final run and review are complete.

| **Student name** | **Signature**                                            | **Date of submission** |
|------------------|----------------------------------------------------------|------------------------|
| Yashodip Deore   | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ | \[Enter date\]         |

# Appendix A. Execution Evidence and Final Submission Checklist

The notebook exports machine-readable evidence files so that every numeric value in the final report can be traced back to a generated analysis artifact. The filenames below are defined by the current implementation; use the latest run outputs rather than manually transcribed sample values.

| **Evidence artifact**                                                     | **How it supports the report**                                                                     |
|---------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| outputs/tables/daily_110_day_audit.csv                                    | Row-level expected-calendar audit with status and source provenance.                               |
| outputs/tables/data_audit_summary.csv                                     | Summary counts of expected, valid, missing, invalid, duplicate, undated and out-of-window records. |
| outputs/tables/workbook_sheet_audit.csv                                   | Confirms which worksheets were selected and how many source records were loaded.                   |
| outputs/tables/daily_indices_110_days.csv                                 | Daily values for PAI and all eight component indices, plus phase and day-type labels.              |
| outputs/tables/phase_1_vs_phase_2_all_indices.csv                         | Phase means and Phase 2 minus Phase 1 changes for all nine indices.                                |
| outputs/tables/weekday_vs_weekend_all_indices.csv                         | Weekday and weekend means and deltas for all nine indices.                                         |
| outputs/tables/correlation_analysis.csv                                   | Pearson/Spearman statistics, p-values and pairwise sample sizes.                                   |
| outputs/tables/z_score_outlier_summary.csv                                | Counts and proportions of \|z\| \> 3 diagnostic flags.                                             |
| outputs/tables/notes_keyword_categories.csv                               | Daily note-to-theme assignment for qualitative review.                                             |
| outputs/tables/overall_time_allocation.csv and weekly_time_allocation.csv | Overall and weekly activity allocation summaries.                                                  |
| outputs/charts/\*.png and 09_pil_2x2_summary_board.png                    | Underlying visual portfolio and the final PIL composite.                                           |
| outputs/reports/\*.pdf and outputs/project_manifest.json                  | Generated report, run metadata, source workbook checksum and export paths.                         |

## Appendix B. Final pre-submission gate

- [ ] Run date is after 04 December 2026 and workbook contains the final intended records.

- [ ] Workbook SHA-256 in the manifest matches the submitted data file.

- [ ] All three expected worksheet groups are resolved exactly once.

- [ ] The calendar includes 110 expected dates and phase lengths of 36 and 74 days.

- [ ] All missing, invalid, duplicate, undated and out-of-window rows are reviewed.

- [ ] All nine index definitions and the PAI composite weighting are disclosed.

- [ ] All six chart types, the executive multi-subplot figure and the 1200×720 PIL board are present.

- [ ] At least five findings cite a table or figure; three SMART actions have an observed baseline and explicit targets.

- [ ] The report values match the CSV outputs; no sample-report figures have been copied.

- [ ] The PDF is checked visually for page count, clipping, table breaks and readable captions.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th><p><strong>Finalization note</strong></p>
<p>This document is intentionally marked as a results-ready draft. After the tracking window closes and the notebook is run against data/12620514.xlsx, replace every [Run result] or [Notebook result] cell, add the actual PIL board and chart figures, refresh the checksum, and remove this note before final submission.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>