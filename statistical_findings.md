# Statistical findings · Diabetes readmission

## Methodology

The original patient-disjoint split was reproduced from the cohort filter and two seeded patient-group splits. The analysis used the verified training Parquet export. The held-out splits were used only for verifying split sizes, class balance, and patient separation. In training, one eligible encounter per patient was selected uniformly at random with seed 42 after sorting the analysis fields. This reduces within-patient dependence and weights each patient equally while discarding the other encounters. A second draw using the reverse row order reproduced exactly the same analysis data. All 48,992 rows had distinct patients, a binary outcome, and complete analysis fields. There were 3,638 early readmissions (7.43%) in the patient sample. The full training cohort had an encounter-level rate of 11.45%. Early readmission means the encounter was recorded as a readmission in fewer than 30 days. Later and no recorded readmission were coded 0.

The two categorical hypotheses were tested with Pearson's chi-square test of independence because both the exposure group and outcome are categorical. We report expected counts, Cramér's V, and odds ratios with pointwise log-Wald 95% confidence intervals. The two-sided Mann–Whitney U test compares length-of-stay distributions through ranks, using an asymptotic p-value with tie and continuity corrections. Its effect size is rank-biserial correlation. Holm correction uses a family-wise significance level of 0.05.

## 1. Previous inpatient visits

We grouped previous inpatient visits as 0, 1, 2, and 3+ to assess their association with early readmission.

Early readmission rose across the prior-visit groups: 5.83% (2,256/38,694) with zero, 10.87% (756/6,952) with one, 15.65% (315/2,013) with two, and 23.33% (311/1,333) with 3+ prior visits. Pearson's χ²(3) = 952.08, raw p = 4.473e-206, Holm-adjusted p = 1.342e-205. The smallest expected cell count was 98.98 (all were ≥ 5). Cramér's V = 0.139. The unadjusted odds ratio was 4.92 (95% CI 4.30–5.62). The odds ratio compares 3+ visits with zero. The association was statistically significant after Holm correction. The 17.50-percentage-point gap is substantial in this sample, and prior inpatient use merits evaluation as a predictor. Differences in disease severity or care access could contribute.

## 2. HbA1c testing

We assessed early readmission by whether an HbA1c result was documented. Source values `Norm`, `>7`, and `>8` counted as recorded testing. The source code `None` indicated no recorded test.

Early readmission was 6.40% (559/8,728) with a recorded HbA1c test and 7.65% (3,079/40,264) without one. Pearson's χ²(1) = 16.11, raw p = 5.991e-05, Holm-adjusted p = 5.991e-05. The smallest expected cell count was 648.12 (all were ≥ 5). Cramér's V = 0.018. The unadjusted odds ratio was 0.83 (95% CI 0.75–0.91). The odds ratio compares a recorded test with no recorded test. The association was statistically significant after Holm correction. The absolute difference of 1.24 percentage points and the small Cramér's V suggest a weak association. Testing decisions and documentation can differ between groups. These data do not establish that testing reduces readmission.

## 3. Length of hospital stay

We compared the distribution of hospital stay lengths by early-readmission status.

Median stay was 4 days (Q1–Q3: 2–7) for early readmission and 3 days (2–6) otherwise. Mean stays were 4.80 and 4.25 days, respectively. U = 91,945,601 for the early-readmission group, raw p = 3.433e-31, Holm-adjusted p = 6.866e-31. Rank-biserial correlation was +0.115. The association was statistically significant after Holm correction. The positive effect indicates that stays tended to be longer among early-readmitted patients, with substantial overlap and a small rank effect. The test compares ranks across the distributions. Case mix or discharge practices could contribute to the association. The confidence intervals in this report apply to the two odds ratios.

## Main preliminary conclusions

Prior inpatient use showed the clearest separation in observed readmission rates. Recorded HbA1c testing and length of stay had smaller effects despite statistically significant results. All three findings are exploratory associations. They cannot establish causation or how well any variable will predict individual readmission.

## Limitations

The hypotheses followed EDA on the same training cohort, so the Holm correction addresses the three reported tests while leaving the earlier data-driven selection unaccounted for. These comparisons are unadjusted. Comorbidities, illness severity, access to care, hospital practice, and recording differences may influence the results. The single seeded draw may be sensitive to which encounters are selected. The historical cohort also limits generalization to current patients and other hospitals.

## Recommendations for the machine learning stage

- Define the prediction time and check feature availability. Use final stay length only when the prediction time makes it available, such as at discharge. Audit when prior utilization and HbA1c information are available.
- Evaluate the incremental predictive value of these features on validation data. Compare ways to encode prior inpatient use and audit how the HbA1c recording pattern varies across patient groups.
- Keep the original patient-disjoint split. Fit preprocessing on training data, use validation for model selection and thresholds, and reserve test data for final evaluation. Report precision and recall, PR-AUC, and calibration. Account for patient clustering when estimating uncertainty from repeated encounters.

## Reproducible outputs

- [Statistical analysis notebook](notebooks/03_statistical_analysis.ipynb)
- [Hypothesis summary](outputs/statistical_analysis/tables/hypothesis_summary.csv)
- [Prior inpatient visit counts, expected frequencies, and rates](outputs/statistical_analysis/tables/prior_inpatient_visits.csv)
- [HbA1c counts, expected frequencies, and rates](outputs/statistical_analysis/tables/hba1c_testing.csv)
- [Length-of-stay descriptive statistics](outputs/statistical_analysis/tables/length_of_stay.csv)
- [Prior inpatient visits figure](outputs/statistical_analysis/figures/prior_inpatient_visits.png)
- [HbA1c testing figure](outputs/statistical_analysis/figures/hba1c_testing.png)
- [Length-of-stay figure](outputs/statistical_analysis/figures/length_of_stay.png)
