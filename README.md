# ACCT3112 Final Project — Board Tenure, Earnings Quality, and Future Firm Performance

**Group 3:** Yau Nga Sze, Tsai Ching Man, Law Long Yin Thomson

## Overview

This repository contains the R Markdown analysis and rendered report for an empirical accounting project examining whether board tenure improves corporate governance through accumulated experience or weakens monitoring through reduced independence.

The study links director-level governance data from **ISS Directors** to **Compustat** accounting data and **CRSP** stock returns via WRDS. It tests the association between board tenure and:

- Earnings quality: absolute discretionary accruals (Modified Jones model), performance-controlled discretionary accruals, and scaled total accruals
- Future performance: 12-month buy-and-hold returns (BHAR) and one-year-ahead ROA

Regressions include industry and year fixed effects with standard errors clustered by firm (CUSIP).

## Key Findings

The results generally support the **Experience Hypothesis**:

- Longer board tenure is associated with **lower absolute total accruals**
- Longer board tenure is associated with **higher future stock returns**
- Longer board tenure is associated with **higher future ROA**
- Evidence for absolute discretionary accruals is weaker and statistically insignificant

Robustness checks use median tenure, long-tenure director percentage, and board refreshment rate.

## Repository Contents

| File | Description |
|---|---|
| `Board_Tenure.Rmd` | Main reproducible R Markdown analysis and report |
| `index.html` | Rendered HTML/PDF-style report |

## Reproducing the Analysis

1. Open `Board_Tenure.Rmd` in RStudio.
2. Install required R packages:

```r
install.packages(c(
  "DBI", "tidyverse", "lubridate", "knitr", "RPostgres",
  "dbplyr", "dplyr", "readr", "janitor", "fixest",
  "modelsummary", "kableExtra", "psych", "ggplot2"
))
