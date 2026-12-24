# Data documentation

## Source inventory

| File | Race year | Rows (excluding header) |
|---|---:|---:|
| raw/IM_Florida_20.csv | 2020 | 1,354 |
| raw/IM_Florida_21.csv | 2021 | 2,333 |

Both datasets were provided to the project author as part of a graduate-level statistics course and are preserved byte-for-byte. The author did not independently retrieve them. The original data provider, download URL, retrieval dates and redistribution terms were not provided. Do not infer that a dataset is openly licensed from its presence in the archive. Confirm source and rights before a public release.

## Variables in the source files

| Columns | Description |
|---|---|
| Bib, Name | Race bib and athlete name |
| Country, Gender, Division | Country, reported gender and race division |
| DivisionRank, OverallRank | Placement by division and overall |
| OverallTime, SwimTime, BikeTime, RunTime | Recorded time strings |
| SwimRank, BikeRank, RunRank | Placement for each race segment |
| FinishStatus | Race completion status (including Finisher, DNS, DNF and DQ) |

## Derived variables

- `Overall_min`, `Swim_min`, `Bike_min`, `Run_min`: numeric durations in minutes, using the time-conversion function in the original R Markdown.
- `Trans_min`: overall time less the sum of swim, bike and run times.
- `AgeGroup`: division with its leading gender designation removed.
- `age_diff`: absolute difference in the ordered age-group categories across races, with PRO and PC treated separately.
- `Division`: collapsed age-group categories used for multivariable modeling.
- `Repeat`: whether a 2021 finisher was in the screened two-year matched cohort.

No processed athlete-level file is stored separately; the analysis creates it in memory.

For publication, consider supplying provenance and access instructions rather than redistributing the raw identifiable records unless permission is established.
