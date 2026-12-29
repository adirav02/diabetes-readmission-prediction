# Statistical plan

**Status:** Planned. Hypothesis testing is the next research phase.

The training-set EDA suggests candidate questions about prior inpatient utilization, recorded HbA1c testing, and differences in stay duration and encounter counts by outcome. Specify each hypothesis, comparison, and estimand before running tests. For example, a planned utilization comparison could estimate the encounter-level difference in early-readmission rates between the 3+ and zero prior admission groups. Record that this candidate arose from exploration of the same training data when interpreting any follow-up analysis.

- Choose the analysis unit and account for multiple encounters per patient. Consider patient-clustered standard errors or resampling entire patients while keeping their encounters together. Review group sizes, skew, and test assumptions before selecting methods.
- Define which results are descriptive, which hypotheses will be tested, and the significance level and approach to multiple comparisons. Consider power and precision where relevant, particularly for sparse categories.
- Report effect sizes such as absolute percentage-point differences and confidence intervals alongside any p-values. Consider clinical relevance separately from statistical significance. Assess confounding when planning adjusted estimates and interpret observational associations with appropriate caution.
- Examine patterns of missingness, including the absence of documented HbA1c results. Assess feature dependence using methods appropriate to the data types and investigate multicollinearity before fitting adjusted models.
- Keep evaluation splits reserved for their intended roles. Later model comparisons should use the same held-out observations, report uncertainty in performance differences, and account for patient clustering. Metrics should reflect the positive class imbalance and include precision and recall, discrimination, and calibration.

The [README roadmap](../README.md#roadmap) tracks later preprocessing, modeling, and evaluation work.
