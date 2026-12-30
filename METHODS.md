# Why do PhD students consider leaving?

[Study](https://github.com/TheBladeOfMiquella/aspirants-dropout-intention) · [Python implementation](https://github.com/TheBladeOfMiquella/aspirants-dropout-intention/blob/main/analysis/models_decomp.py) · [Results](https://github.com/TheBladeOfMiquella/aspirants-dropout-intention/blob/main/reports/models_decomp_report.md) · [Slides](https://github.com/TheBladeOfMiquella/aspirants-dropout-intention/blob/main/presentation/pitch_hse_ivo_2026.pdf) · [Download film (MP4)](https://github.com/TheBladeOfMiquella/TheBladeOfMiquella/raw/main/films/PhD.mp4)

The 2021 survey covered 5,007 doctoral students at 248 Russian universities. I studied **intentions to leave**. A single survey wave cannot establish what caused students to leave or tell us who eventually did.

## Who would a complete-case analysis miss?

Among the 4,569 respondents who had a supervisor and answered the outcome question, 972 considered leaving (21.3%). Restricting the sample to 3,144 complete cases would lower that figure to 18.6%. I handled questionnaire skips separately and used chained equations (MICE) to impute missing answers across 20 datasets.

## What changes when the order changes?

I grouped the predictors into demographics and motivation (DM), life circumstances (L), educational environment (E) and supervision (S). Each column in the [animated chart](assets/phd.svg) represents one row below. Dots mark the included blocks from top to bottom in that order. Bar height shows the mean Tjur R² across imputations.

Tjur R² measures the gap in average predicted probability between students who considered leaving and those who did not. The full model separates these groups by **27.68 percentage points**.

| Included blocks | Mean Tjur R² |
|:--|--:|
| DM | 0.0616 |
| L | 0.0494 |
| E | 0.2020 |
| S | 0.1204 |
| DM + L | 0.1021 |
| DM + E | 0.2364 |
| L + E | 0.2220 |
| DM + S | 0.1662 |
| L + S | 0.1506 |
| E + S | 0.2295 |
| DM + L + E | 0.2550 |
| DM + L + S | 0.1887 |
| DM + E + S | 0.2604 |
| L + E + S | 0.2475 |
| DM + L + E + S | 0.2768 |

When life circumstances enter first, the gain is **0.0494**. When they enter last, it is only **0.0165** (0.276847 minus 0.260366, rounded to four places). Other blocks already capture some of the same information.

## Two ways of treating overlap

**Commonality analysis** keeps the shared component visible. Academic environment and supervision jointly account for a unique 63.1% of the full model’s R². Life circumstances add a unique 6.0%. The overlap between these two groups accounts for 11.3%, including higher-order intersections with controls. The remaining 19.6% involves demographic and motivational controls.

**Shapley / LMG** distributes that overlap. I averaged incremental gains across all 24 possible orders. Environment receives 50.3%, supervision 24.0%, demographics and motivation 15.3%, and life circumstances 10.5%. Totals may differ from 100% due to rounding.

## How stable is the result?

I checked the findings using ordered logistic regression, university-clustered standard errors and additional adjustment for PHQ-8 symptoms. I also fitted a mixed-effects model on one imputed dataset. [See the estimates and limitations](https://github.com/TheBladeOfMiquella/aspirants-dropout-intention/blob/main/reports/models_decomp_report.md).

The table reconstructs the original 300 fits from [saved commonality components](https://github.com/TheBladeOfMiquella/aspirants-dropout-intention/blob/main/analysis/models_decomp_results.json). For each imputation and selected subset, sum the components whose labels intersect that subset, then average the 20 scores. The original analysis uses Python, pandas, statsmodels and scikit-learn.

[Back to profile](README.md)
