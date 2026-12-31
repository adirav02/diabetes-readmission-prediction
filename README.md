# Predicting 30-Day Hospital Readmission in Patients with Diabetes

**Current status:** Statistical analysis and Stage 1 validation modeling are complete. The original test split is reserved for Stage 2. [Stage 1 findings](modeling_findings.md)

## Research problem

Early readmission is a hospital utilization outcome that may help identify patients who could benefit from additional discharge planning or follow-up. This project describes patterns in recorded early readmissions among inpatient encounters involving patients with diabetes and plans to evaluate whether encounter data can support prediction.

1. Which patient and encounter characteristics are associated with recorded early readmission?
2. How large and uncertain are those associations when repeated encounters from the same patient are accounted for?
3. How accurately can models predict early readmission for held-out patients, which features contribute to their predictions, and do more complex models improve on simpler baselines?

## Dataset and target

The UCI Diabetes 130-US Hospitals dataset covers inpatient care from 1999 to 2008 at 130 US hospitals and integrated delivery networks. The local CSV has 101,766 encounter rows and 50 columns, including identifiers and the outcome. Fields cover demographics, diagnoses, laboratory results, medications, hospital stay, and prior healthcare utilization. [UCI dataset and citation](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

The binary target `readmitted_30` maps the source label `<30` to 1 and both `>30` and `NO` to 0. Thus the negative class includes later readmissions as well as encounters with no recorded readmission. The mapping follows the source categories exactly.

The dataset is distributed under CC BY 4.0. Cite Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014), *Diabetes 130-US Hospitals for Years 1999–2008*. [Dataset DOI](https://doi.org/10.24432/C5230J) · [License](https://creativecommons.org/licenses/by/4.0/)

## Completed methodology and findings

The notebooks profiled the raw data, excluded encounters with six specified death or hospice discharge codes, constructed the binary target, and created patient-disjoint train, validation, and test sets. Raw profiling and cohort summaries used all eligible rows at their respective stages. Detailed comparisons by outcome used training encounters only. The prepared cohort has **99,343 encounters from 69,990 patients**, including **11,314 early readmissions (11.39% of encounters)**. [Methodology and split checks](#research-methodology)

Repeated encounters require grouping by patient for the split and appropriate handling in future inference. Other challenges include unequal class sizes, incomplete records, high-cardinality diagnosis codes, skewed utilization counts, possible feature dependence, and predictor availability at the intended prediction time. [Data dictionary and category mappings](#data-dictionary)

In the training sample of **48,992 patients** with one encounter each, early readmission rose from **5.83%** for zero previous inpatient visits to **23.33%** for three or more. Recorded HbA1c testing and length of stay showed smaller associations. All three tests were statistically significant after Holm correction. The comparisons are exploratory and unadjusted. [Statistical findings](statistical_findings.md)

## Roadmap

- [x] Define the research question and profile the raw data and medical categories.
- [x] Prepare the initial cohort, construct the target, and quantify class imbalance.
- [x] Split by patient and verify split integrity.
- [x] Complete initial training-set EDA and document descriptive findings.
- [x] Test three exploratory associations using one encounter per training patient, report effect sizes and odds-ratio confidence intervals, and adjust p-values with Holm correction. [Statistical findings](statistical_findings.md)
- [x] Audit predictors for use at discharge, fit preprocessing and four preliminary models on training encounters, and compare them on validation. [Stage 1 findings](modeling_findings.md)
- [ ] Evaluate candidate improvements, calibration, and thresholds with patient-grouped development data.
- [ ] Finalize the model and evaluate it on the original held-out test encounters with patient-aware uncertainty estimates.
- [ ] Interpret model behavior and document generalizability, clinical implications, and final conclusions.

## Repository structure

| Path | Contents |
| --- | --- |
| [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb) | Raw data profiling and saved ID mapping display |
| [`notebooks/02_data_proccessing.ipynb`](notebooks/02_data_proccessing.ipynb) | Cohort, target, splits, and focused EDA |
| [`notebooks/03_statistical_analysis.ipynb`](notebooks/03_statistical_analysis.ipynb) | Training sample, hypothesis tests, and figures |
| [`statistical_findings.md`](statistical_findings.md) | Results, interpretation, limitations, and modeling recommendations |
| [`outputs/statistical_analysis/`](outputs/statistical_analysis/) | Aggregate CSV tables and figures in PNG and PDF |
| [`notebooks/04_preliminary_modeling.ipynb`](notebooks/04_preliminary_modeling.ipynb) | Discharge-time predictor audit, training pipelines, and validation comparisons |
| [`modeling_findings.md`](modeling_findings.md) | Stage 1 validation results, interpretation, and Stage 2 priorities |
| [`outputs/preliminary_modeling/`](outputs/preliminary_modeling/) | Validation metrics, patient bootstrap interval, and figures in PNG and PDF |
| `data/raw/` | UCI encounter and ID mapping CSVs |

Tables and figures are embedded in the notebooks.

## Reproduction notes

Saved outputs can be reviewed without running the notebooks. Both source CSVs are included in `data/raw/`.

The statistical notebook runs independently from a Python 3 kernel, tested with Python 3.14. From the repository root, run the commands below in the Python environment you want to use for the notebook.

```bash
python -m pip install -r requirements-statistical.txt
python -m nbconvert --to notebook --execute --inplace notebooks/03_statistical_analysis.ipynb
```

The notebook verifies and uses `data/processed/statistical_base.parquet` when available. Otherwise, it reconstructs the training data from the source CSV with the original cohort rules and patient split. Interactive runs support the repository root and `notebooks/` as kernel working directories.

Run raw profiling before cohort preparation when following the research workflow. Each notebook reads the encounter CSV independently. The first expects the kernel working directory to be the repository root and the second expects `notebooks/`. A clean-kernel run of the first notebook also requires `mapping` to be loaded from `IDS_mapping.csv` into that kernel before the mapping display cell. Its initialization is absent from the notebook. The dimension and column-list cell prints a reference to `df.info` in place of a dtype and non-null summary. [UCI download](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

### Stage 1 modeling

From the repository root, install the existing pinned dependencies into your notebook environment and execute the modeling notebook with a fresh Python 3 kernel. The notebook was verified with Python 3.14.

```bash
python -m pip install -r requirements-statistical.txt
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 notebooks/04_preliminary_modeling.ipynb
```

The notebook recreates the split from the raw CSV, checks training rows against the statistical Parquet export when present, and runs independently of the preceding notebooks. Interactive runs support the repository root and `notebooks/` as kernel working directories. Each run regenerates the findings report and aggregate outputs.

## Research methodology

### Unit of analysis and initial profiling

Each row is a hospital encounter, identified by `encounter_id`. The same `patient_nbr` can occur on multiple rows. Raw profiling reviewed the encounter table, feature cardinality, parsed missingness, the source outcome, encounter frequency per patient, discharge codes, and constant fields. Both notebooks parse `?` as missing and disable default NA token recognition, preserving literal values such as `None`. [Raw profiling notebook](notebooks/01_eda.ipynb)

### Cohort and outcome

The cohort filter applies to encounters with `discharge_disposition_id` in `[11, 13, 14, 19, 20, 21]`, the specified death and hospice categories. Excluding them removes 2,423 of 101,766 encounters. Other encounters belonging to the same patient remain eligible. Unknown or unmapped dispositions are outside the exclusion list. The resulting cohort defines the scope of the analysis. [Discharge code definitions](#administrative-code-mappings)

The original outcome is mapped to `readmitted_30` with `<30` assigned 1 and `>30` and `NO` assigned 0. The saved output reports zero missing mapped labels. The 88,029 negative and 11,314 positive encounters represent 88.61% and 11.39% of the analyzed cohort, respectively.

### Patient-level splitting and leakage prevention

The notebook builds the candidate feature matrix by excluding `readmitted_30`, `readmitted`, `patient_nbr`, and `encounter_id`. It uses `patient_nbr` separately as the group for two `GroupShuffleSplit` calls with seed 42. The first reserves 15% of patient groups for test. The second reserves `0.15 / 0.85` of the remaining patient groups for validation. The resulting allocation is approximately 70/15/15 by patient. Encounter totals vary with the number of rows per patient. Group assignment is not stratified by outcome.

| Split | Encounters | Unique patients | % positive encounters |
| --- | ---: | ---: | ---: |
| Train | 69,470 | 48,992 | 11.45 |
| Validation | 15,022 | 10,499 | 11.39 |
| Test | 14,851 | 10,499 | 11.11 |

The saved checks confirm zero pairwise patient overlap, complete patient and row counts, and index alignment between features and labels. Grouping prevents cross-split reuse of a patient's encounters and leaves within-patient dependence in each split. Stage 1 predicts at discharge and uses eligible index-encounter summaries such as length of stay and discharge disposition. [Predictor audit and preprocessing](notebooks/04_preliminary_modeling.ipynb)

### Focused exploratory analysis

The preprocessing notebook copies the training features and attaches the training labels. Age, prior inpatient use, and HbA1c tables report encounter counts, positive counts, and the percentage positive per group. Grouped bar charts use the overall training rate as a reference. The numerical summary and boxplots describe four count or duration features by target class. The EDA groupings are temporary columns on the training copy. [Cohort and focused EDA notebook](notebooks/02_data_proccessing.ipynb)

Stage 1 fits preprocessing and models on the training split and compares them on the validation split. The test split supports a later evaluation on different patients from the same historical dataset. [Stage 1 findings](modeling_findings.md)

## Preliminary findings

### Raw data and cohort

The raw file contains 101,766 encounters from 71,518 patients. Of these patients, 16,773 appear more than once. After the discharge exclusions, 99,343 encounters represent 69,990 patients, including 16,341 with repeated encounters. In both histograms most patients have one encounter, with a long tail of repeat visits. An encounter-level rate gives more weight to patients with more encounters. [Raw profiling](notebooks/01_eda.ipynb) · [Cohort analysis](notebooks/02_data_proccessing.ipynb)

The raw missingness figure shows weight missing in nearly all encounters, admitting specialty in roughly half, and payer code in roughly two-fifths. Diagnosis codes have the highest observed cardinality among non-identifier fields. Missing fields and coded unknowns may reflect differences in recording or care processes. The notebook profiles completeness overall and leaves comparisons of missingness by outcome and patient subgroup for later work.

### Training-set comparisons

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

All four means are higher in the early-readmission group. The hospital stay median is four days in both groups, and previous emergency visits have a median of zero in both groups with a long upper tail. The boxplots show overlapping distributions, so a difference in means alone leaves individual predictive value uncertain. [Focused EDA tables and figures](notebooks/02_data_proccessing.ipynb)

### Interpretation limits

These encounter-level comparisons are unadjusted and reflect repeated encounters, unequal group sizes, and historical care patterns. Length of stay, medication counts, and diagnosis counts may reflect related aspects of case complexity. The follow-up hypothesis tests use one encounter per patient. [Statistical findings](statistical_findings.md)

## Data dictionary

These fields cover the analysis and related raw feature families. Integer-valued identifiers and administrative codes represent categories or record keys. Their numerical distances have no quantitative interpretation. [UCI variable descriptions](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

| Fields | Type and interpretation |
| --- | --- |
| `encounter_id`, `patient_nbr` | Encounter and patient identifiers. Patient ID defines split groups. Both are excluded from the candidate feature matrix. |
| `age`, `weight` | Ordered intervals. Age is grouped by decade and weight is recorded in pound ranges. |
| `race`, `gender`, `payer_code`, `medical_specialty` | Categorical demographics, payer, and admitting specialty. |
| `admission_type_id`, `admission_source_id`, `discharge_disposition_id` | Nominal codes for admission circumstances, origin, and destination or status at discharge. |
| `diag_1`, `diag_2`, `diag_3` | Primary, secondary, and additional diagnosis codes. Treat them as categorical even when values look numeric. |
| `time_in_hospital` | Duration of the index stay in days. |
| `num_lab_procedures`, `num_procedures`, `num_medications`, `number_diagnoses` | Index encounter counts for lab procedures, other procedures, medications, and recorded diagnoses. |
| `number_outpatient`, `number_emergency`, `number_inpatient` | Visits in the year before the index hospitalization. Focused EDA groups prior inpatient counts as 0, 1, 2, or 3+. |
| `A1Cresult`, `max_glu_serum` | Categorical lab results. HbA1c uses source labels `Norm`, `>7`, `>8`, and `None`. The EDA labels `None` and nulls `Not Tested` and treats each remaining source label as its own category. |
| Drug columns, `change`, `diabetesMed` | Categorical medication status, therapy change, and diabetes medication indicator. Drug fields can indicate no drug, steady dose, or dose increased or decreased. `examide` and `citoglipton` have one observed non-null level each. |
| `readmitted`, `readmitted_30` | Source outcome (`<30`, `>30`, `NO`) and derived binary outcome (1, 0, 0 respectively). Neither enters the candidate feature matrix. |

### Administrative code mappings

`data/raw/IDS_mapping.csv` contains three mapping sections. Examples include admission type 1 (emergency), admission source 7 (emergency room), and discharge disposition 1 (home). The cohort filter uses these discharge codes:

| Code | Meaning in the mapping |
| --- | --- |
| 11 | Expired |
| 13 | Hospice at home |
| 14 | Hospice in a medical facility |
| 19 | Expired at home |
| 20 | Expired in a medical facility |
| 21 | Expired with place unknown |

The mapping includes explicit unknown, unavailable, and unmapped codes. They remain separate from parsed nulls in the analyzed data. For example, discharge disposition 18 has a `NULL` description in the mapping and is retained by the cohort filter. The notebook's missingness chart counts parsed nulls. Review coded unknowns and test absence separately when assessing data quality.

## Statistical plan

The exploratory hypothesis tests are complete. The analysis used one encounter per training patient, reported effect sizes and odds-ratio confidence intervals, and applied Holm correction across the three primary tests. [Statistical findings](statistical_findings.md)

The hypotheses about prior inpatient utilization, recorded HbA1c testing, and length of stay arose from exploration of the same training data. Further analysis can address dependence across repeated encounters and assess how the associations change after adjustment.

- For analyses that reuse repeated encounters, consider patient-clustered standard errors or resampling entire patients while keeping their encounters together.
- Assess confounding when estimating adjusted associations. Consider clinical relevance separately from statistical significance.
- Examine patterns of missingness, including the absence of documented HbA1c results. Assess feature dependence using methods appropriate to the data types and investigate multicollinearity before fitting adjusted models.
- Keep evaluation splits reserved for their intended roles. Later model comparisons should use the same held-out observations, report uncertainty in performance differences, and account for patient clustering. Metrics should reflect the positive class imbalance and include precision and recall, discrimination, and calibration.

The [README roadmap](#roadmap) tracks later preprocessing, modeling, and evaluation work.
