# Research methodology

## Unit of analysis and initial profiling

Each row is a hospital encounter, identified by `encounter_id`. The same `patient_nbr` can occur on multiple rows. Raw profiling reviewed the encounter table, feature cardinality, parsed missingness, the source outcome, encounter frequency per patient, discharge codes, and constant fields. Both notebooks parse `?` as missing and disable default NA token recognition, preserving literal values such as `None`. [Raw profiling notebook](../notebooks/01_eda.ipynb)

## Cohort and outcome

The cohort filter applies to encounters with `discharge_disposition_id` in `[11, 13, 14, 19, 20, 21]`, the specified death and hospice categories. Excluding them removes 2,423 of 101,766 encounters. Other encounters belonging to the same patient remain eligible. Unknown or unmapped dispositions are outside the exclusion list. The resulting cohort defines the scope of the analysis. [Discharge code definitions](data_dictionary.md#administrative-code-mappings)

The original outcome is mapped to `readmitted_30` with `<30` assigned 1 and `>30` and `NO` assigned 0. The saved output reports zero missing mapped labels. The 88,029 negative and 11,314 positive encounters represent 88.61% and 11.39% of the analyzed cohort, respectively.

## Patient-level splitting and leakage prevention

The notebook builds the candidate feature matrix by excluding `readmitted_30`, `readmitted`, `patient_nbr`, and `encounter_id`. It uses `patient_nbr` separately as the group for two `GroupShuffleSplit` calls with seed 42. The first reserves 15% of patient groups for test. The second reserves `0.15 / 0.85` of the remaining patient groups for validation. The resulting allocation is approximately 70/15/15 by patient. Encounter totals vary with the number of rows per patient. Group assignment is not stratified by outcome.

| Split | Encounters | Unique patients | % positive encounters |
| --- | ---: | ---: | ---: |
| Train | 69,470 | 48,992 | 11.45 |
| Validation | 15,022 | 10,499 | 11.39 |
| Test | 14,851 | 10,499 | 11.11 |

The saved checks confirm zero pairwise patient overlap, complete patient and row counts, and index alignment between features and labels. Grouping prevents cross-split reuse of a patient's encounters. It leaves within-patient dependence in each split. Removing the original outcome prevents direct label leakage. A predictor-availability audit still needs to establish the prediction time and check which variables are known by then. For example, length of stay and discharge disposition reflect the index visit through discharge.

## Focused exploratory analysis

The notebook copies the training features and attaches the training labels. Age, prior inpatient use, and HbA1c tables report encounter counts, positive counts, and the percentage positive per group. Grouped bar charts use the overall training rate as a reference. The numerical summary and boxplots describe four count or duration features by target class. The EDA groupings are temporary columns on the training copy. The notebooks have reached descriptive analysis. [Cohort and focused EDA notebook](../notebooks/02_data_proccessing.ipynb)

The held-out split supports a later evaluation on different patients from the same dataset. It does not establish performance on later years or other hospitals. Model preprocessing, including any data-driven feature selection, encoding, imputation, scaling, or normalization, remains planned and must be fitted on training data. [Preliminary findings](findings.md)
