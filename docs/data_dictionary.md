# Data dictionary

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

## Administrative code mappings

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
