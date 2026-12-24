# Data Provenance — Ironman Florida (2020–2021)

**Project author:** Jennifer Hans  
**Course:** DS 705, Universities of Wisconsin, Spring 2026  
**Assignment:** Project Three: The Ironman Triathlon  
**Documentation updated:** December 23, 2026

## 1. Data source and acquisition

The datasets contain individual race results from the 2020 and 2021 Ironman Florida competitions. They were provided to the author as part of a graduate-level data science course through the Universities of Wisconsin Canvas learning management system.

- **Immediate source:** DS 705 course materials, Spring 2026.
- **Assignment documentation:** [Project Three Description](https://uws.instructure.com/courses/801835/pages/project-three-description).
- **Original data provider:** Not identified in the assignment materials.
- **Original collection method and date:** Not identified in the assignment materials.
- **Date obtained by the author:** Spring 2026; exact date not recorded.
- **Access:** Course materials and dataset download links may require Canvas authentication.

The author did not independently collect or retrieve the race results from their original provider.

## 2. Dataset inventory

| Race year | Filename in assignment | Repository filename | Records (excluding header) |
|---|---|---|---:|
| 2020 | [IM_FL_20.csv](https://uws.instructure.com/courses/801835/files/98611768?wrap=1) | [IM_Florida_20.csv](raw/IM_Florida_20.csv) | 1,354 |
| 2021 | [IM_FL_21.csv](https://uws.instructure.com/courses/801835/files/98611765?wrap=1) | [IM_Florida_21.csv](raw/IM_Florida_21.csv) | 2,333 |

The repository preserves the CSV files as supplied by the author without modifying their contents. The files downloaded from Canvas were not separately compared with the supplied copies. Cleaning and transformation are performed in memory by [ironman_analysis.Rmd](../ironman_analysis.Rmd).

## 3. Source variables and documented formats

Descriptions below are based on the course assignment.

| Variable | Description |
|---|---|
| Bib | Race-assigned bib number |
| Name | Athlete name |
| Country | Athlete's recorded country |
| Gender | Recorded gender (Male or Female) |
| Division | Gender and age category; PRO and PC are professional and physically challenged divisions |
| DivisionRank | Overall rank within the division |
| OverallTime | Total race time including transitions (HH:MM:SS) |
| OverallRank | Overall race rank |
| SwimTime | Swim duration (HH:MM:SS for one hour or longer; MM:SS:00 for less than one hour) |
| SwimRank | Swim segment rank |
| BikeTime | Cycling duration (HH:MM:SS) |
| BikeRank | Cycling segment rank |
| RunTime | Running duration (HH:MM:SS) |
| RunRank | Running segment rank |
| FinishStatus | Finisher, DNF (did not finish), DNS (did not start), or DQ (disqualified); the supplied 2021 file also contains one blank status |

The two documented swim-time formats are especially relevant to preprocessing because the values must be converted to a common unit. The analysis uses a dataset-specific threshold in the first time field to distinguish the formats.

## 4. Data processing and derived variables

- Convert race durations into numeric minutes (`Overall_min`, `Swim_min`, `Bike_min`, `Run_min`).
- Derive transition time (`Trans_min`) as overall time minus the sum of swim, bike and run times.
- Derive `AgeGroup` from the recorded division by removing its leading gender designation.
- Exclude duplicate athlete names within race years and restrict the cross-year match to finishers.
- Match records by athlete name and screen for implausible changes in age category (`age_diff`); exclude one suspicious match. PRO and PC categories are treated separately from age categories.
- Create collapsed age groups (`Division`) for multivariable modeling and exclude the PC division from the final regression.
- Create `Repeat` for the comparison of 2021 finishers, identifying athletes in the screened two-year matched cohort.

| Data quality or analytical count | Number |
|---|---:|
| 2020 records missing at least one required time field | 214 |
| 2021 records missing at least one required time field | 648 |
| Matched finishers after age-group screening | 167 |
| Observations used in the final multiple linear regression | 166 |

The matching procedure has limitations: athlete names may not uniquely identify individuals, and a non-match does not establish that an athlete had no prior triathlon experience. No separately processed athlete-level dataset is distributed.

## 5. Data availability and usage

No original data license or redistribution permission is specified in the provided assignment materials. The source files include athlete names and other individual-level race information. Confirm permission to redistribute the data publicly before making the repository or its identifiable outputs public. The original course links are provided for attribution and traceability, not as evidence of open licensing.

## 6. Reproducibility

The analysis was successfully knitted by the author in RStudio using the repository's relative data paths on December 23, 2026. The [rendered HTML analysis](../reports/ironman_analysis.html) and [project summary](../reports/ironman_performance_summary.pdf) document the results. Further methodological considerations are recorded in [REVIEW_NOTES.md](../REVIEW_NOTES.md).
