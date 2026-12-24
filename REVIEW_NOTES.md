# Repository review and reproducibility notes

The original report is dated May 2026. The repository packaging was prepared in December 2026 with AI assistance.

## Checks performed

An independent check of the supplied CSVs reproduced:
- 1,354 and 2,333 source records, respectively;
- 214 and 648 records with missing values in at least one of the four time fields;
- 167 matched finishers after excluding duplicate names and one implausible age-group change;
- 48 female and 119 male matched finishers;
- 166 observations and final regression coefficients (intercept 5.287619, bike 0.807840, run 0.890418 and swim 2.778698), to the rounding shown in the report.

The independent check applied the original time-conversion rule and matching logic. R was not available in the packaging environment, so that independent check did not rerun the entire R Markdown. On December 23, 2026, the author successfully knitted the repository R Markdown in her local RStudio environment. The supplied HTML confirms that the reported final regression coefficients and test-set metrics (MAPE 5.94%, RMSE 61.23 minutes) agree with the PDF. The author’s HTML and updated PDF are included unchanged.

## Recommended review before public release

- The decision tree predicts `Overall_min_20` using the 2020 event split times and division, not `Overall_min_21`. If the tree is intended to inform future-performance variable selection, consider rerunning it using 2021 overall time. Additionally, tree splits alone do not establish statistical interactions.
- The time conversion distinguishes two formats using a threshold of 18 in the first field. This is a dataset-specific heuristic and should be checked against the source formatting conventions, especially for ambiguous short durations.
- The absolute age-group difference screen permits backward age-category shifts of one category; it is a limited mismatch check rather than definitive authentication.
- The non-repeat group includes athletes who were not successfully matched; it does not establish whether they had competed in other years or other IRONMAN events.
- The train/test split occurred after exploratory modeling and variable selection on the full dataset. It is not a fully independent assessment of the model-selection pipeline.
- The datasets were supplied to the author for coursework; the original provider and redistribution terms were not supplied. Confirm redistribution rights and review the identifiable information visible in the datasets and report before publishing.

No analytical changes were made to resolve these issues during repository packaging. The author’s revised PDF fixes the overlapping summary table on the final page of the earlier report.
