# Predicting 30-Day Hospital Readmission in Patients with Diabetes

**Current status:** Initial exploratory data analysis (EDA) completed. **Next step:** Hypothesis testing and statistical inference (not started).

## Research problem

Early readmission is a hospital utilization outcome that may help identify patients who could benefit from additional discharge planning or follow-up. This project describes patterns in recorded early readmissions among inpatient encounters involving patients with diabetes and plans to evaluate whether encounter data can support prediction.

1. Which patient and encounter characteristics are associated with recorded early readmission?
2. How large and uncertain are those associations when repeated encounters from the same patient are accounted for?
3. How accurately can models predict early readmission for held-out patients, which features contribute to their predictions, and do more complex models improve on simpler baselines?

## Dataset and target

The UCI Diabetes 130-US Hospitals dataset covers inpatient care from 1999 to 2008 at 130 US hospitals and integrated delivery networks. The local CSV has 101,766 encounter rows and 50 columns, including identifiers and the outcome. Fields cover demographics, diagnoses, laboratory results, medications, hospital stay, and prior healthcare utilization. [UCI dataset and citation](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

The binary target `readmitted_30` maps the source label `<30` to 1 and both `>30` and `NO` to 0. Thus the negative class includes later readmissions as well as encounters with no recorded readmission. The mapping follows the source categories exactly.

## Completed methodology and findings

The notebooks profiled the raw data, excluded encounters with six specified death or hospice discharge codes, constructed the binary target, and created patient-disjoint train, validation, and test sets. Raw profiling and cohort summaries used all eligible rows at their respective stages. Detailed comparisons by outcome used training encounters only. The prepared cohort has **99,343 encounters from 69,990 patients**, including **11,314 early readmissions (11.39% of encounters)**. [Methodology and split checks](docs/methodology.md)

Repeated encounters require grouping by patient for the split and appropriate handling in future inference. Other challenges include unequal class sizes, incomplete records, high-cardinality diagnosis codes, skewed utilization counts, possible feature dependence, and predictor availability at the intended prediction time. [Data dictionary and category mappings](docs/data_dictionary.md)

In training data, the early-readmission rate rose from **8.68%** for encounters with zero previous inpatient admissions to **26.65%** for those with three or more. Encounters labeled **Not Tested** for HbA1c had an **11.81%** rate versus **9.56–9.71%** across documented result categories. These are unadjusted encounter-level patterns. Statistical significance, causality, and predictive performance have yet to be established. [Preliminary findings and limitations](docs/findings.md)

## Roadmap

- [x] Define the research question and profile the raw data and medical categories.
- [x] Prepare the initial cohort, construct the target, and quantify class imbalance.
- [x] Split by patient and verify split integrity.
- [x] Complete initial training-set EDA and document descriptive findings.
- [ ] **Next, hypothesis testing and statistical inference.** Specify hypotheses, account for patient clustering, and report effect sizes and confidence intervals. [Statistical plan](docs/statistical_plan.md)
- [ ] Assess missingness, feature dependence and multicollinearity, and predictor timing. Design training-fitted encoding, imputation, and scaling or normalization where appropriate.
- [ ] Train baselines and candidate models, assess imbalance strategies, and tune with validation data.
- [ ] Evaluate discrimination, precision and recall, calibration, and thresholds. Compare models on the same held-out encounters with patient-aware uncertainty estimates.
- [ ] Interpret model behavior and document generalizability, clinical implications, and final conclusions.

## Repository structure

| Path | Contents |
| --- | --- |
| [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb) | Raw data profiling and saved ID mapping display |
| [`notebooks/02_data_proccessing.ipynb`](notebooks/02_data_proccessing.ipynb) | Cohort, target, splits, and focused EDA |
| `data/raw/` | Local, Git-ignored UCI encounter and mapping CSVs |
| [`docs/`](docs/) | Methodology, data dictionary, descriptive findings, and statistical plan |

Tables and figures are embedded in the notebooks.

## Reproduction notes

Saved outputs can be reviewed without running the notebooks. For a rerun, place `diabetic_data.csv` and `IDS_mapping.csv` in `data/raw/` from the UCI download. The saved notebooks use a Python 3 kernel with pandas, NumPy, Matplotlib, seaborn, and scikit-learn. The repository has no pinned dependency file.

Run raw profiling before cohort preparation when following the research workflow. Each notebook reads the encounter CSV independently. The first expects the kernel working directory to be the repository root and the second expects `notebooks/`. A clean-kernel run of the first notebook also requires `mapping` to be loaded from `IDS_mapping.csv` into that kernel before the mapping display cell. Its initialization is absent from the notebook. The dimension and column-list cell prints a reference to `df.info` in place of a dtype and non-null summary. [UCI download](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)
