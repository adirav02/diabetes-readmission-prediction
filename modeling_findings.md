# Stage 1 modeling findings · Diabetes readmission

## Data and preprocessing

All 69,470 eligible training encounters from 48,992 patients were used for model fitting. All 15,022 validation encounters from 10,499 different patients were scored. The original test partition was reserved for Stage 2. Early readmission prevalence was 11.45% in training and 11.39% in validation.

The prediction time is hospital discharge. The models use index-encounter information available by discharge, including final stay length and discharge disposition, plus prior utilization counts. Patient and encounter identifiers and the original and mapped target were excluded from predictors. The target was mapped from the source `<30` category. [Dataset and variable definitions](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

- Dropped weight (96.91% missing in training). A training-fitted zero-variance filter also removed constant columns after encoding, including the encoded indicators for `examide`, `citoglipton`, `metformin-rosiglitazone`.
- Used training medians for numerical imputation and training means and standard deviations for the logistic models. The forest used unscaled numerical values.
- Treated administrative IDs and diagnosis codes as nominal categories. Kept diagnosis strings intact and pooled levels seen fewer than 30 times per training feature. Other missing categorical values received a missing token before sparse one-hot encoding.
- Kept the lab code `None` (no recorded test) separate from genuine nulls. Lab categories were encoded without pooling. No lab nulls occurred in training, so an unseen null has no learned category effect.
- Compared a majority-class dummy, two L2 logistic regressions with and without balanced class weights, and an unweighted random forest with 160 trees, depth capped at 16, and a minimum of 15 encounters per leaf. Settings were fixed before evaluation.

## Validation results

| Model | Accuracy | Precision | Recall | Specificity | F1 | ROC-AUC | Average Precision | Brier |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Random forest | 0.8861 | 0.0000 | 0.0000 | 1.0000 | 0.0000 | 0.6811 | 0.2237 | 0.0976 |
| Standard logistic regression | 0.8861 | 0.5000 | 0.0257 | 0.9967 | 0.0489 | 0.6566 | 0.2127 | 0.0974 |
| Balanced logistic regression | 0.6450 | 0.1742 | 0.5658 | 0.6552 | 0.2663 | 0.6570 | 0.2121 | 0.2271 |
| Dummy | 0.8861 | 0.0000 | 0.0000 | 1.0000 | 0.0000 | 0.5000 | 0.1139 | 0.1009 |

Accuracy, precision, recall, specificity and F1 use the 0.50 threshold. AP and ROC-AUC summarize ranking across thresholds. Brier score is the squared error of probabilities averaged over encounters, so lower is better. Precision is set to zero when no positive predictions are made.

**Random forest ranked first by validation Average Precision** (0.2237, ROC-AUC 0.6811). Standard logistic regression scored 0.2127 by AP and balanced logistic regression scored 0.2121. The dummy's Average Precision of 0.1139 matched the 11.39% validation prevalence. Its accuracy was 88.61% while it detected 0 early readmissions.

The paired bootstrap compares random forest with standard logistic regression. Across 1,000 draws, the observed AP difference (comparator minus standard) was +0.0110 (95% percentile interval +0.0006 to +0.0224). The interval excludes zero for these fitted models on resampled validation patients. This interval is conditional on the fitted models and the comparison selected on validation.

## Precision and recall at a fixed threshold

At 0.50, the random forest detected 0 early readmissions and achieved 88.61% accuracy. Its ranking advantage did not translate into useful alerts at this threshold. Standard logistic regression detected 44 of 1,711 early readmissions (2.57% recall), with 50.00% precision and 44 false positives. Balanced logistic regression detected 968 (56.58% recall), with 17.42% precision and 4,590 false positives. The higher recall with class weighting comes with more false alerts and lower precision. Standard logistic regression had the lowest Brier score (0.0974). Balanced logistic regression had a Brier score of 0.2271. Class-weighted scores may need calibration before they are interpreted as absolute risks.

## Limitations

These results use one validation split from a historical cohort. Encounter-level metrics give more weight to patients with repeated visits. The paired interval accounts for within-patient dependence in validation, while training variability and the choice of the observed leader remain outside its scope. Feature definitions support discharge-time modeling, but the dataset lacks timestamps to verify when each value became available. The validation ranking does not establish current clinical utility or performance at other hospitals.

## Recommendations for Stage 2

- Continue with standard logistic regression as the reference and compare the Stage 1 AP leader using patient-grouped resampling within development data. Keep the original test split reserved until model, calibration method, and threshold are finalized.
- Examine reliability curves, especially for the class-weighted model. If calibration helps, fit it with patient-disjoint development data or out-of-fold scores.
- Choose a threshold using the expected follow-up capacity and acceptable false-alert burden. Report precision, recall, specificity, and calibration alongside AP.
- Check performance across patient groups and verify when key predictors would be available in a discharge workflow.

## Reproducible outputs

- [Executed notebook](notebooks/04_preliminary_modeling.ipynb)
- [Validation metrics and confusion counts](outputs/preliminary_modeling/tables/validation_metrics.csv)
- [Paired patient bootstrap](outputs/preliminary_modeling/tables/paired_ap_bootstrap.csv)
- [ROC curves](outputs/preliminary_modeling/figures/roc_curves.pdf)
- [Precision–recall curves](outputs/preliminary_modeling/figures/precision_recall_curves.pdf)
- [Confusion matrices](outputs/preliminary_modeling/figures/confusion_matrices.pdf)
- [Model performance comparison](outputs/preliminary_modeling/figures/model_performance.pdf)
