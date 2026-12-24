# Ironman Florida: Year-to-Year Performance Analysis (2020–2021)

**Jennifer Hans | Statistical analysis project | May 2026**

This project examines whether prior race performance helps explain future overall finish times among athletes who completed IRONMAN Florida in both 2020 and 2021. It also compares the 2021 results of returning finishers with those of other finishers.

[View the project summary (PDF)](reports/ironman_performance_summary.pdf) · [Download the rendered analysis (HTML)](reports/ironman_analysis.html) · [View the R Markdown source](ironman_analysis.Rmd)

The HTML report can be downloaded and opened in a web browser.

## Research questions

- How are 2020 swim, bike, run and transition times associated with 2021 overall finish time?
- Which event times are informative when considered together in a multiple linear regression?
- How do 2021 performance distributions differ by repeat participation status and gender?

## Data and methodology

The project uses race-results datasets provided as part of a graduate-level statistics course, containing 1,354 records from 2020 and 2,333 from 2021. The matching procedure filters for finishers, excludes records with duplicate names within a year, joins on athlete name, and screens for implausible changes in age group. The final matched cohort contains 167 athletes (48 female and 119 male); 166 are included in the final regression after excluding the PC division.

The analysis includes:

1. Data cleaning, time-string conversion, calculation of transition times, and record linkage.
2. Exploratory data analysis, including scatterplot matrices and correlations.
3. Simple and multiple linear regression, coefficient estimates and confidence intervals.
4. Exploratory decision-tree modeling and regression diagnostics.
5. A seeded 70/30 train/test split to evaluate the final regression.
6. Comparisons of repeat and other 2021 finishers using summary statistics, boxplots and density plots.

## Key findings

All three 2020 event times were positively associated with overall race time in 2021 in the final multiple linear regression.

| Predictor (2020) | Estimated change in 2021 overall minutes per additional minute |
|---|---:|
| Bike time | 0.808 |
| Run time | 0.890 |
| Swim time | 2.779 |

The fitted intercept was 5.288 minutes. Run time had the largest absolute t-statistic among the predictors in this model.

The project summary reports the following held-out test-set metrics:

| Metric | Reported value |
|---|---:|
| Mean absolute percentage error (MAPE) | 5.94% |
| Root mean squared error (RMSE) | 61.23 minutes |

Returning finishers averaged 803.3 minutes in 2021 versus 813.8 minutes for other finishers. Their times were also more variable (SD 116.35 versus 106.73 minutes). These are descriptive associations, not evidence that returning to the race caused better performance.

## Repository structure

```text
ironman-florida-analysis/
├── README.md
├── ironman_analysis.Rmd
├── ironman-florida-analysis.Rproj
├── data/
│   ├── README.md
│   └── raw/
│       ├── IM_Florida_20.csv
│       └── IM_Florida_21.csv
├── reports/
│   ├── ironman_analysis.html
│   └── ironman_performance_summary.pdf
├── REVIEW_NOTES.md
└── .gitignore
```

## Reproduce the analysis

Use R (4.1 or later for native pipe syntax), RStudio if desired, and Pandoc for R Markdown rendering. Open the R project from the repository root and install the required packages:

```r
install.packages(c(
  "rmarkdown", "knitr", "dplyr", "GGally", "gtsummary",
  "sjPlot", "gridExtra", "ggplot2", "rpart", "rpart.plot",
  "caret", "tidyr", "kableExtra"
))
```

Render from the repository root:

```r
rmarkdown::render("ironman_analysis.Rmd", output_format = "html_document")
```

For the original Word or PDF output formats, choose the corresponding format in RStudio's Knit menu. PDF rendering requires an appropriate LaTeX installation. The supplied PDF is the author’s updated project summary, not a newly rendered version of the R Markdown.

**Reproduction verified:** On December 23, 2026, the author successfully knitted the repository version of the R Markdown file in RStudio using the reorganized data paths. The resulting HTML is included in `reports/`. Its reported test metrics (MAPE 5.94%, RMSE 61.23 minutes) and final regression coefficients match the project summary. Package versions from the author’s environment were not recorded. See [review notes](REVIEW_NOTES.md) for methodological limitations.

## Data availability and limitations

The 2020 and 2021 datasets were provided to the author as part of a graduate-level statistics course. The author did not independently retrieve them; the original source URL, retrieval dates and redistribution terms were not provided. The archive contains these original course-supplied CSVs for local reproduction. The files contain identifiable athlete names; verify permissions before publishing the datasets or report publicly. See [data documentation](data/README.md).

Name-based linkage is imperfect, the comparison is limited to observed finishers in these two races, and the study does not establish causality. The decision tree used 2020 overall time as its response, so its splits describe within-year relationships, not necessarily future performance. The regression and test results should not be generalized to other races or years without additional validation.

## Authorship

Original R analysis and course report: Jennifer Hans. Repository organization, README and data documentation were prepared with AI assistance in December 2026. Only the CSV file paths in the R Markdown were changed for the repository layout; the analytical code was otherwise retained, and both the author’s updated project summary and locally knitted HTML report are included unchanged.
