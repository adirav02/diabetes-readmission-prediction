# Preliminary findings

## Raw data and cohort

The raw file contains 101,766 encounters from 71,518 patients. Of these patients, 16,773 appear more than once. After the discharge exclusions, 99,343 encounters represent 69,990 patients, including 16,341 with repeated encounters. In both histograms most patients have one encounter, with a long tail of repeat visits. An encounter-level rate gives more weight to patients with more encounters. [Raw profiling](../notebooks/01_eda.ipynb) · [Cohort analysis](../notebooks/02_data_proccessing.ipynb)

The raw missingness figure shows weight missing in nearly all encounters, admitting specialty in roughly half, and payer code in roughly two-fifths. Diagnosis codes have the highest observed cardinality among non-identifier fields. Missing fields and coded unknowns may reflect differences in recording or care processes. The notebook profiles completeness overall and leaves comparisons of missingness by outcome and patient subgroup for later work.

## Training-set comparisons

All rates below are percentages of encounters in the indicated group. The overall training rate is 11.45%.

| Prior inpatient visits | Encounters | Early readmissions | Rate |
| --- | ---: | ---: | ---: |
| 0 | 46,457 | 4,031 | 8.68% |
| 1 | 13,259 | 1,766 | 13.32% |
| 2 | 5,089 | 913 | 17.94% |
| 3+ | 4,665 | 1,243 | 26.65% |

The rate increases across all four groups. Prior utilization may reflect differences in illness burden or access to care. The analysis does not measure those explanations, and the 3+ category pools all higher counts.

| HbA1c category | Encounters | Early readmissions | Rate |
| --- | ---: | ---: | ---: |
| `>7` | 2,635 | 252 | 9.56% |
| `>8` | 5,706 | 551 | 9.66% |
| `Norm` | 3,399 | 330 | 9.71% |
| Not Tested | 57,730 | 6,820 | 11.81% |

Most encounters have no recorded HbA1c result. The differences among documented result categories are small compared with the gap between those categories and Not Tested. Selection into testing or differences in documentation could contribute to the gap. The comparison does not establish a benefit from testing.

Age-specific rates vary without a consistent increase across age bands. The highest rate was 15.80% at ages 20–29 (186 of 1,177 encounters). The lowest was 1.74% under age 10 (2 of 115). Unequal denominators matter when interpreting these extremes.

| Numerical feature | No early readmission, mean (median) | Early readmission, mean (median) |
| --- | ---: | ---: |
| Hospital stay, days | 4.32 (4) | 4.73 (4) |
| Medications during the stay | 15.87 (15) | 16.83 (16) |
| Previous emergency visits | 0.18 (0) | 0.34 (0) |
| Recorded diagnoses | 7.36 (8) | 7.68 (9) |

All four means are higher in the early-readmission group. The hospital stay median is four days in both groups, and previous emergency visits have a median of zero in both groups with a long upper tail. The boxplots show overlapping distributions, so a difference in means alone leaves individual predictive value uncertain. [Focused EDA tables and figures](../notebooks/02_data_proccessing.ipynb)

## Interpretation limits

The comparisons are unadjusted and reflect repeated encounters, unequal group sizes, and historical care patterns. Length of stay, medication counts, and diagnosis counts may reflect related aspects of case complexity, but their dependence has yet to be quantified. No formal tests, confidence intervals, adjusted effects, or model results are available. These patterns inform candidate hypotheses. [Planned statistical analysis](statistical_plan.md)
