# Predicting 30-Day Hospital Readmission Using MIMIC-IV

This project studies whether information available by hospital discharge can identify admissions at higher risk of a qualifying recorded readmission within 30 days. The workflow covers cohort validation, outcome labeling, three tiers of predictors, and comparison of logistic regression, random forest, and XGBoost.

**Current status:** Cohort construction and readmission labeling have been reviewed and completed. Tier 1 feature engineering is in progress. The initial modeling workflow was previously completed; its features, splitting, preprocessing, and results are being rechecked before final reporting.

**Last updated:** Dec 11, 2026  
**Target README v1.0 publication:** Dec 31, 2026

## Contents

- [1. Motivation and Intended Use](#1-motivation-and-intended-use)
- [2. Research Question and Prediction Task](#2-research-question-and-prediction-task)
- [3. Analysis Pipeline](#3-analysis-pipeline)
- [4. Data Sources and Cohort Construction](#4-data-sources-and-cohort-construction)
- [5. Readmission Outcome](#5-readmission-outcome)
- [6. Feature Engineering](#6-feature-engineering)
- [7. Data Preparation and Leakage Prevention](#7-data-preparation-and-leakage-prevention)
- [8. Modeling and Evaluation](#8-modeling-and-evaluation)
- [9. Limitations and Future Work](#9-limitations-and-future-work)
- [10. Outputs and Reproducibility](#10-outputs-and-reproducibility)
- [11. Documentation Progress](#11-documentation-progress)

## 1. Motivation and Intended Use

Leaving the hospital begins another stage of recovery. Patients and families may need help understanding medications, arranging follow-up, recognizing concerning symptoms, and managing rehabilitation, transportation, or care at home. These needs motivate my interest in using health data to understand the period after discharge.

A validated readmission model could help nurses and care managers prioritize patients for closer assessment and discharge planning. A risk estimate would support discussion with patients and families; clinical judgment and individual circumstances would guide care.

This project examines prediction using historical hospital data. It does not evaluate deployment, determine which services a patient needs, or demonstrate that acting on predictions improves recovery or reduces readmissions.

## 2. Research Question and Prediction Task

**Research question:** Among eligible MIMIC-IV hospital admissions, how well can information available by discharge identify admissions at higher risk of readmission within 30 days, and which measured factors contribute most to those predictions?

| Component | Definition |
|-----------|------------|
| Unit of observation | One eligible hospital admission, identified by `hadm_id` |
| Patient linkage | `subject_id` links admissions belonging to the same patient |
| Prediction point | Discharge from the index admission |
| Target | `label_readmit_30d`, indicating a qualifying recorded return within 30 days after discharge |
| Candidate predictors | Demographics, prior utilization, and information from the index hospitalization |
| Model comparison | Logistic regression, random forest, and XGBoost; results pending review |

A patient may contribute multiple eligible index admissions. A stay counted as a return after an earlier admission may itself serve as an index admission if eligible. Patient-level splitting is the intended evaluation strategy; its implementation remains to be verified during the current review.

## 3. Analysis Pipeline

The detailed flowchart summarizes cohort accounting and the analysis workflow. Steps 1–3 are complete; Tier 1 feature engineering is in progress. Later stages and the candidate feature tiers remain subject to the current review.

```text
                    
MIMIC-IV Raw Tables
 ┌──────────────────────────────────────────────────────────────┐
 │                                                              │
 │  admissions.csv      diagnoses_icd.csv    procedures_icd.csv │
 │  patients.csv        icustays.csv         labevents.csv      │
 │  chartevents.csv                                             │
 │                                                              │
 └──────────────────────────────────────────────────────────────┘
                                │
                                ▼
                 Step 1 — Load and Validate Data
                            
                    546,028 admission records
                    223,452 unique patients
                                │
                                ▼
                 Step 2 — Cohort Definition
                           
              Apply sequential eligibility criteria

              • Unusable timestamps excluded:           0
              • Reversed timestamps excluded:         175
              • Death or hospice excluded:         17,302
              • Estimated age below 18 excluded:       0
              • Admission-type exclusions:             0

              Death/hospice exclusion:
              11,927 death-indicated admissions
               5,397 hospice-indicated admissions
                  22 meeting both criteria
              11,927 + 5,397 − 22 = 17,302

              Elective and observation admissions retained
                                │
                                ▼
                   Validated Step 2 Cohort
                     528,551 admissions
                     216,762 unique patients
                     19 columns
                                │
                                ▼
              Step 3 — Readmission Label Construction
                            
              Identify qualifying recorded returns
                 within 30 days after discharge
              using the full source admission history

              Additional exclusions:
              • Overlapping/touching admissions:     4,194
              • Uncertain returns:                      23
              • Unresolved mortality chronology:        25

              528,551 − 4,194 − 23 − 25 = 524,309
                                │
                                ▼
                    Final Step 3 Labeled Cohort
                     524,309 admissions
                     216,032 unique patients
                     19 cohort columns + outcome label

                     Readmission (Y = 1):       106,111
                     No qualifying return (Y = 0): 418,198
                                │
                                ▼
                    Step 4 — Feature Engineering
                    
            Construct predictors available by discharge
            Aggregate clinical tables to admission-level
                                │
          ┌─────────────────────┼─────────────────────┐
          ▼                     ▼                     ▼

        Tier 1               Tier 2                Tier 3 
   Demographics &         Hospitalization        Measurements &
   Admission History      & Discharge            Prescribing

    7 predictors          3 predictors          27 predictors

   age                    los_days              5 icu vital values
   gender                 icu_flag              7 lab values
   race/ethnicity         discharge_group       medication counts
   insurance                                    13 missingness flag
   admission type             
   prior adm count          

          │                     │                     │
          └─────────────────────┼─────────────────────┘
                                │
                                ▼
               Step 5 — Modeling Dataset and Split
                          (in progress)
               Final admission-level feature table
               Patient-level train/validation/test split
               Fit preprocessing on training data only
                                │
                                ▼
                         Feature Matrix
                         X  (features)
                         y  (readmission)
                                │
                                ▼
                        Step 6 — Modeling
                        Pending review
             Logistic Regression | Random Forest | XGBoost
                                │
                                ▼
               Step 7 — Evaluation and Interpretation
                        Pending review
              ROC-AUC | PR-AUC | Calibration | SHAP

Note: Y = 0 means no qualifying readmission was recorded within
30 days; it does not establish complete follow-up or survival.

```


## 3. Analysis Pipeline

Steps 1–4 are complete. Step 5 is in progress, with a planned 70% training, 15% validation, and 15% test split by patient. Modeling, evaluation, and interpretation are pending review.

```mermaid
flowchart TD
    raw["MIMIC-IV v3.1 source tables"]
    load["Step 1 — Load and validate data<br>546,028 admissions · 223,452 patients"]
    cohort["Step 2 — Define the eligible cohort<br>175 reversed timestamps excluded<br>17,302 death or hospice admissions excluded"]
    eligible["Validated Step 2 cohort<br>528,551 admissions · 216,762 patients · 19 columns"]
    label["Step 3 — Construct the 30-day readmission label<br>Use the full source admission history to identify qualifying returns<br>Exclude 4,194 overlapping or touching admissions,<br>23 uncertain returns, and 25 unresolved mortality cases"]
    labeled["Final labeled cohort<br>524,309 admissions · 216,032 patients<br>19 cohort columns plus the outcome label<br>Y = 1 · 106,111  Y = 0 · 418,198"]
    features["Step 4 — Engineer features<br>37 admission-level predictors under the discharge-time specification"]
    tier1["Tier 1 · 7 predictors<br>Demographics and admission history"]
    tier2["Tier 2 · 3 predictors<br>Length of stay, ICU use, and discharge destination"]
    tier3["Tier 3 · 27 predictors<br>7 lab values, 5 ICU vitals,<br>2 prescribing counts, and 13 missingness flags"]
    split["Step 5 — Prepare and split the modeling dataset<br>Keep all admissions from each patient together<br>Verify patient separation and admission coverage<br>Build X from the 37 predictors and y from the readmission label"]
    train["Training<br>70% of patients"]
    validation["Validation<br>15% of patients"]
    test["Test<br>15% of patients"]
    model["Step 6 — Preprocess and model<br>Fit preprocessing and models using training data only<br>Compare logistic regression, random forest, and XGBoost on validation data"]
    evaluate["Step 7 — Evaluate and interpret<br>Final test evaluation and SHAP interpretation<br>ROC-AUC, PR-AUC, and calibration"]

    raw --> load --> cohort --> eligible --> label --> labeled --> features
    features --> tier1 & tier2 & tier3
    tier1 & tier2 & tier3 --> split
    split --> train & validation & test
    train & validation --> model --> evaluate
    test --> evaluate
```

| Accounting detail | Result |
|---|---|
| Step 2 death or hospice exclusions | 11,927 death-indicated + 5,397 hospice-indicated − 22 meeting both criteria = **17,302** distinct admissions |
| Other Step 2 criteria | Zero exclusions for unusable timestamps, estimated age below 18, or admission type. Elective and observation index admissions were retained. |
| Step 3 reconciliation | 528,551 − 4,194 − 23 − 25 = **524,309** labeled admissions |
| Overall outcome prevalence | 106,111 ÷ 524,309 = **20.24%** |
| Split percentages | The 70% / 15% / 15% targets apply to unique patients. Admission percentages may differ. |

A label of `Y = 0` means no qualifying readmission was recorded within 30 days. Complete follow-up and survival are unconfirmed by this label.

```mermaid
flowchart TD
    raw["MIMIC-IV v3.1"]
    load["`**1 · Validate source data**
    546,028 admissions
    223,452 patients`"]
    cohort["`**2 · Define the cohort**
    528,551 admissions
    216,762 patients`"]
    label["`**3 · Label 30-day returns**
    524,309 admissions
    216,032 patients`"]
    features["`**4 · Engineer features**
    37 predictors`"]

    tier1["`**Tier 1 · 7**
    Demographics
    Admission history`"]
    tier2["`**Tier 2 · 3**
    Hospital stay
    Discharge`"]
    tier3["`**Tier 3 · 27**
    Labs and ICU vitals
    Prescribing and flags`"]

    split["`**5 · Split by patient**
    Prepare X and y
    In progress`"]
    train["`**Train**
    70% of patients`"]
    validation["`**Validation**
    15% of patients`"]
    test["`**Test**
    15% of patients`"]

    model["`**6 · Fit and compare models**
    Fit preprocessing on train
    Tune on validation`"]
    evaluate["`**7 · Evaluate and interpret**
    Final test evaluation
    Calibration and SHAP`"]

    raw --> load --> cohort --> label --> features
    features --> tier1 & tier2 & tier3
    tier1 & tier2 & tier3 --> split
    split --> train & validation & test
    train & validation --> model --> evaluate
    test --> evaluate
```

| Workflow block | What happens | Output and verification |
|---|---|---|
| **1–3 · Source data, cohort, and labels** | **Step 1 · Validate source data.** Load the MIMIC-IV v3.1 admissions and patients tables and validate identifiers and timestamps.<br><br>**Step 2 · Define the cohort.** Exclude 175 admissions with reversed timestamps and 17,302 with in-hospital death or hospice discharge. Elective and observation index admissions remain eligible.<br><br>**Step 3 · Label 30-day readmission.** Use the full admission history to identify qualifying recorded returns. Exclude 4,194 overlapping or touching admissions, 23 uncertain returns, and 25 with unresolved mortality chronology. | **Source:** 546,028 admissions · 223,452 patients.<br><br>**Eligible cohort:** 528,551 admissions · 216,762 patients.<br><br>**Labeled cohort:** 524,309 admissions · 216,032 patients.<br><br>**Y = 1:** 106,111 qualifying returns (20.24%).<br>**Y = 0:** 418,198 admissions with no qualifying return recorded. |
| **4–5 · Features and patient-level split** | **Step 4 · Build 37 predictors.** Tier 1 has 7 demographic and admission-history predictors. Tier 2 has 3 hospitalization and discharge predictors. Tier 3 has 27 predictors: 7 lab values, 5 ICU vital signs, 2 prescribing counts, and 13 missingness flags.<br><br>**Step 5 · Prepare the modeling data.** Build `X` from the approved predictors and `y` from `label_readmit_30d`. Use `subject_id` to keep all admissions for each patient in one split. | **Step 4 complete:** 37 predictors across 524,309 admissions.<br><br>**Step 5 in progress:** 70% training · 15% validation · 15% test, by unique patient.<br><br>Verify zero patient overlap, confirm every admission appears once, and report patient counts, admission counts, and readmission rates by split. |
| **6–7 · Modeling, evaluation, and interpretation** | **Step 6 · Fit and compare models.** Fit imputation, encoding, and any scaling on training data only. Use validation to compare and tune logistic regression, random forest, and XGBoost.<br><br>**Step 7 · Evaluate and interpret.** Use the held-out test set for final evaluation after model choices are fixed. | **Pending review:** ROC-AUC, PR-AUC, calibration, and threshold-based performance. Use SHAP to describe how predictors contribute to model predictions. |

**Cohort accounting.** The death and hospice rules flagged 11,927 and 5,397 admissions, respectively. Subtracting the 22 admissions flagged by both gives 17,302 distinct exclusions. There were zero additional Step 2 exclusions for unusable timestamps, estimated age below 18, or admission type. Step 3 removed another 4,242 admissions, yielding the final cohort of 524,309.

**Outcome interpretation.** `Y = 0` means no qualifying readmission was recorded within 30 days. Complete follow-up and survival are unconfirmed by this label.







## 4. Data Sources and Cohort Construction

**Status: ✅ Completed**

### Source Tables

Cohort construction used the MIMIC-IV v3.1 `admissions` and `patients` tables. The source admissions table contained **546,028 admissions from 223,452 unique patients**. The patients table contained **364,627 patient records** with demographic and age-reference information.

Source validation found no missing patient or admission identifiers, no duplicate admission IDs, and no duplicate patient IDs in the patients table. All admissions matched a patient record.

Additional tables identified for feature engineering are `diagnoses_icd`, `procedures_icd`, `icustays`, `labevents`, and `chartevents`. Their use and derived features will be confirmed during feature review.

### Eligibility Rules

Eligible index admissions required usable admission and discharge timestamps, discharge at or after admission, and estimated age of at least 18 years. Age was calculated as:

```python
age_at_admission = anchor_age + admission_year - anchor_year
```

Admissions were excluded when either `hospital_expire_flag = 1` or `discharge_location = "DIED"` indicated in-hospital death, or when discharge location indicated hospice. These exclusions applied to individual index admissions, rather than removing every admission belonging to that patient.

No admissions had missing estimated age or estimated age below 18. All admission types were retained, including observation admissions and 13,019 elective admissions in the Step 2 cohort. Admission type described how the index stay began and was not an index exclusion criterion.

### Cohort Flow

Exclusions were applied sequentially so each removed admission was counted once. Step 2 established index eligibility; Step 3 applied additional exclusions needed for outcome construction.

| Step | Stage | Admissions excluded | Admissions remaining |
|------|-------|--------------------:|---------------------:|
| 1 | Initial admissions | — | 546,028 |
| 2 | Require usable timestamps | 0 | 546,028 |
| 2 | Exclude discharge before admission | 175 | 545,853 |
| 2 | Exclude death or hospice | 17,302 | 528,551 |
| 2 | Require estimated age ≥18 | 0 | 528,551 |
| 2 | Review admission types; retain all categories | 0 | 528,551 |
| 3 | Exclude overlapping or touching admissions | 4,194 | 524,357 |
| 3 | Exclude uncertain returns | 23 | 524,334 |
| 3 | Exclude unresolved mortality chronology | 25 | 524,309 |

| Cohort | Admissions | Unique patients |
|--------|-----------:|----------------:|
| Validated Step 2 cohort | 528,551 | 216,762 |
| Final Step 3 labeled cohort | 524,309 | 216,032 |

### Data-Quality Findings

**Timestamp ordering.** Both admission and discharge timestamps were
present and parseable for all source admissions. We excluded 175 records
with discharge preceding admission without altering their original
timestamps. Five records with identical admission and discharge timestamps
were retained at this stage; none indicated death or hospice discharge.

**Mortality-field agreement.** Among the 545,853 admissions evaluated
after timestamp exclusions, 227 had a mortality flag of 0 with discharge
location `DIED`, and 143 had a mortality flag of 1 with another recorded
location. These 370 disagreements did not establish which field was
correct. Another 161 admissions had a mortality flag of 1 with a missing
discharge location and were reported separately as incomplete information.

Using either mortality indicator identified 11,927 admissions.
Hospice was indicated for 5,397 admissions, including 22 also identified
by the death rule. The combined exclusion therefore removed
17,302 unique admissions.


## 5. Readmission Outcome

**Status: ✅ Completed**

### Label Construction

Step 3 used two tables: the eligible Step 2 cohort supplied index admissions, and the full source admission history supplied candidate returns. This avoided losing candidate returns merely because those stays were ineligible as index observations.

The outcome window began at the index discharge, with the interval measured to the candidate return's admission time. Overlapping or touching encounters, uncertain returns, and unresolved mortality chronology were reviewed before finalizing the labeled cohort; their exclusion counts are recorded in the cohort-flow table.

| Label | Meaning | Admissions | Percentage |
|-------|---------|-----------:|-----------:|
| `1` | Qualifying recorded readmission within 30 days | 106,111 | 20.24% |
| `0` | No qualifying recorded readmission within 30 days | 418,198 | 79.76% |
| **Total** | | **524,309** | **100.00%** |

A negative label indicates no qualifying readmission recorded within 30 days. It does not establish complete follow-up, survival, recovery, or the absence of hospitalization elsewhere. The cohort should not be described as requiring survival for 30 days after discharge.

The detailed timing boundary, candidate-selection logic, and handling of elective returns and transfers should be traceable to the labeling notebook. Retaining elective **index admissions** does not by itself specify the eligibility of elective **returns**.

## 6. Feature Engineering

**Status: ✅ Completed**

We constructed **37 predictors** for **524,309 hospital admissions** to examine whether information available by discharge can help predict a qualifying readmission within 30 days.

### Predictor Groups and Rationale

| Group | Variables | Why they may matter for readmission |
|---|---|---|
| Demographics and admission context | Age, gender, grouped race, insurance, and admission type | Describe patient characteristics and care context that may be associated with differences in health needs, access, and follow-up care. |
| Prior utilization | Prior admission count and prior 30-day admission count | Capture recorded patterns of repeated hospital use before the index admission. |
| Hospitalization and discharge | Length of stay, ICU utilization, and discharge destination group | Describe the hospitalization course and the setting to which the patient is discharged. |
| Laboratory measurements | Last eligible creatinine, WBC, hemoglobin, sodium, potassium, BUN, and platelet count | Provide measurements related to renal function, blood counts, and electrolyte balance. |
| ICU vital signs | Last eligible heart rate, systolic blood pressure, respiratory rate, oxygen saturation, and temperature | Describe the patient's most recently observed physiology during qualifying ICU care. |
| Medication measures | Eligible MAIN pharmacy-entry count and distinct normalized drug-name count | Summarize prescribing activity and the variety of recorded medication names during hospitalization. |
| Missingness indicators | Seven laboratory flags, five vital-sign flags, and one medication flag | Distinguish unavailable measurements from observed values and represent differences in measurement and documentation patterns. |

These are candidate predictive associations, not evidence that a variable causes readmission. Race and insurance describe social and care context and should not be interpreted as biological explanations.

### Construction and Validation

- Linked source records to the correct patient and hospital admission.
- Applied documented measurement-window and record-availability checks.
- Reviewed units, numeric values, implausible observations, and selection ties.
- Selected the latest qualifying laboratory and ICU vital-sign observations.
- When a selected vital sign failed quality rules, searched backward within the same primary measurement source for an earlier qualifying observation.
- Reviewed alternative measurement sources separately rather than automatically combining them.
- Reconciled ICU utilization flags and validated prescription–pharmacy linkage.
- Preserved missing values with explicit indicators.
- Verified that joins preserved all admissions, row order, and outcome labels.

Admission-level summary of **524,309 admissions**.

#### Numeric Predictors

| Predictor | Observed n | Missing % | Mean | SD |
| --- | --- | --- | --- | --- |
| Age (years; capped at 90) | 524,309 | 0.00 | 58.81 | 18.95 |
| Prior admissions | 524,309 | 0.00 | 3.34 | 8.07 |
| Prior admissions within 30 days | 524,309 | 0.00 | 0.22 | 0.56 |
| Hospital stay (days) | 524,309 | 0.00 | 4.56 | 6.79 |
| Creatinine (mg/dL) | 383,310 | 26.89 | 1.19 | 1.31 |
| White blood cell count (K/µL) | 389,447 | 25.72 | 8.07 | 5.45 |
| Hemoglobin (g/dL) | 390,178 | 25.58 | 10.95 | 2.01 |
| Sodium (mEq/L) | 377,514 | 28.00 | 138.75 | 3.44 |
| Potassium (mEq/L) | 379,310 | 27.66 | 4.12 | 0.45 |
| Blood urea nitrogen (mg/dL) | 379,238 | 27.67 | 19.52 | 14.90 |
| Platelet count (K/µL) | 391,906 | 25.25 | 242.83 | 116.34 |
| ICU heart rate (bpm) | 73,401 | 86.00 | 82.58 | 15.29 |
| ICU systolic BP (mmHg) | 72,876 | 86.10 | 123.09 | 19.51 |
| ICU respiratory rate (breaths/min) | 73,311 | 86.02 | 19.50 | 5.11 |
| ICU oxygen saturation (%) | 73,382 | 86.00 | 96.32 | 2.77 |
| ICU temperature (°F) | 72,904 | 86.10 | 98.26 | 0.75 |
| MAIN prescription entries | 443,234 | 15.46 | 32.20 | 35.49 |
| Distinct MAIN drug names | 443,234 | 15.46 | 19.50 | 11.55 |

#### Categorical Predictors

| Predictor | Category | Admissions (%) |
| --- | --- | --- |
| Gender | Female | 52.21 |
| Gender | Male | 47.79 |
| Race group | WHITE | 66.09 |
| Race group | BLACK | 16.47 |
| Race group | HISPANIC LATINO | 5.98 |
| Race group | OTHER RECORDED | 4.59 |
| Race group | ASIAN | 3.59 |
| Race group | UNKNOWN OR NOT RECORDED | 3.27 |
| Insurance | MEDICARE | 44.26 |
| Insurance | PRIVATE | 32.25 |
| Insurance | MEDICAID | 19.28 |
| Insurance | OTHER | 2.48 |
| Insurance | UNKNOWN OR NOT RECORDED | 1.64 |
| Insurance | NO CHARGE | 0.09 |
| Admission type | OBSERVATION | 43.83 |
| Admission type | EMERGENCY | 35.81 |
| Admission type | URGENT | 9.73 |
| Admission type | SURGICAL SAME DAY | 8.15 |
| Admission type | ELECTIVE | 2.48 |
| Discharge destination | HOME | 36.70 |
| Discharge destination | UNKNOWN OR NOT RECORDED | 28.18 |
| Discharge destination | HOME HEALTH CARE | 18.90 |
| Discharge destination | SKILLED NURSING FACILITY | 10.03 |
| Discharge destination | REHABILITATION | 2.64 |
| Discharge destination | LONG TERM ACUTE CARE | 1.55 |
| Discharge destination | AGAINST ADVICE | 0.65 |
| Discharge destination | PSYCHIATRIC FACILITY | 0.51 |
| Discharge destination | ACUTE HOSPITAL | 0.43 |
| Discharge destination | OTHER RECORDED FACILITY | 0.42 |

**Notes:** Numeric statistics exclude missing observations. All percentages use the full admission cohort as the denominator; rounding may prevent category percentages from totaling exactly 100%. Laboratory and vital-sign values represent the last qualifying observations. ICU measurements may precede hospital discharge. For unavailable indicators, 1 means missing; for ICU utilization, 1 means qualifying recorded ICU care. Medication counts describe eligible MAIN prescriptions, not administered doses or concurrent use.

### Scope and Interpretation

ICU vital signs are available for approximately **14% of admissions** and may substantially precede hospital discharge. Medication counts describe prescriptions, not administered doses, concurrent medications, or a discharge medication list.

Diagnosis count and Charlson were retained for retrospective audit but excluded from the primary predictor specification because their availability by discharge was not established. Procedure-code features were also excluded.

### Output for Modeling

Feature engineering saved the reviewed dataset, an explicit **37-variable predictor list**, a feature manifest, and supporting audits. Identifiers, outcomes, and audit-only columns remain separate from model inputs.

No learned imputation, encoding, scaling, or model fitting was performed. 

### Main Improvements

- **Timing checks:** Added admission-window and record-availability checks. The original extraction did not consistently establish availability by discharge.
- **Value quality:** Reviewed units, invalid values, and selection ties. Invalid last vital signs are replaced by an earlier qualifying observation when available.
- **Missing data:** Preserved missing measurements with explicit flags instead of automatically treating unavailable information as zero.
- **ICU utilization:** Reconciled admission and ICU timing, with all changes recorded in an audit.
- **Medication definitions:** Replaced broad prescription-row counts with eligible MAIN pharmacy-entry and normalized drug-name counts. Removed the whole-stay “5+ drugs” polypharmacy flag because it did not establish concurrent use.
- **Reproducibility:** Added validated joins, a predictor specification, a feature manifest, and versioned outputs.

### Diagnosis and Procedure Measures

Diagnosis count and Charlson were calculated for retrospective audit but are **excluded from the current primary predictors**. Procedure codes and procedure count are also excluded. Their availability by discharge has not been established; this does not prove they were recorded after discharge.

### Remaining Limitations

- ICU vital signs cover approximately 14% of admissions and may substantially precede discharge.
- Medication names are not standardized active ingredients; prescriptions do not establish administration.
- Timing proxies and broad value checks do not guarantee complete clinical validity.
- The revised feature set differs from the original, so performance changes cannot be attributed to cleaning alone.

**Next:** patient-level splitting in next step, followed by preprocessing fitted on training data only.

## 7. Data Preparation and Leakage Prevention

The following checks remain part of the review of the modeling workflow:

- Keep all admissions from a patient in a single train, validation, or test partition; verify no `subject_id` crosses partitions.
- Exclude identifiers, future admission fields, mortality information occurring after the prediction point, and other label-construction fields from predictors.
- Fit imputation, scaling, encoding, and any learned feature selection on training data only.
- Restrict resampling, tuning, and threshold selection to the appropriate training and validation data; reserve the test set for final evaluation.
- Confirm that database fields used as predictors could have been available by discharge, including diagnoses and procedures that may be finalized later.
- Record split settings, partition sizes, preprocessing choices, and saved artifact versions.

Patient-level splitting prevents patient overlap between partitions. Repeated admissions within a partition still require consideration when estimating uncertainty and interpreting results.

## 8. Modeling and Evaluation

The initial workflow included logistic regression, random forest, and XGBoost. Settings, tuning procedures, and model comparisons are pending verification against the code and saved outputs. Performance estimates will be added after that review.

| Area | Planned reporting |
|------|-------------------|
| Discrimination | ROC-AUC and PR-AUC |
| Threshold performance | Precision, recall/sensitivity, specificity, and confusion matrices |
| Calibration | Agreement between predicted risks and observed outcomes |
| Model and tier comparisons | Performance across models and verified feature sets |
| Interpretation | SHAP and other model diagnostics, where applicable |

Feature contributions explain model predictions. They do not establish causes of readmission or show that changing a feature would reduce risk.

## 9. Limitations and Future Work

- **Outcome ascertainment:** Recorded returns do not capture all care outside the source system; a negative label does not guarantee full observation of the outcome window.
- **Mortality and encounter chronology:** Conflicting records and overlapping encounters required explicit review and exclusions.
- **Repeated admissions:** Multiple admissions from one patient are correlated; evaluation and uncertainty estimates must account for this structure.
- **Availability and missingness:** Retrospective database information may differ from what a clinical team could access at discharge. Missingness may reflect care processes as well as patient condition.
- **Generalizability:** Performance on this historical cohort does not establish performance in another hospital, time period, or patient population.
- **Clinical impact:** Prediction performance does not establish preventability of readmission or benefit from an intervention.

Future work includes verifying the complete modeling pipeline, examining calibration and performance across relevant patient groups, and evaluating transportability before considering operational use.

## 10. Outputs and Reproducibility

### Cohort and Label Outputs

| File | Purpose |
|------|---------|
| `cohort_step2.csv` | Validated eligible index admissions; 19 columns: 16 admission fields plus `anchor_age`, `anchor_year`, and `age_at_admission` |
| `cohort_step2_flow.csv` | Aggregate Step 2 cohort accounting |
| `cohort_step3.csv` | Input for Step 4; 19 cohort columns plus `label_readmit_30d` |
| `label_audit_step3.csv` | Label-validation details, including future-event information; excluded from model inputs |

Step 2 export checks confirmed unique admission IDs, identifier and timestamp validity, adult eligibility, exclusion-count reconciliation, and matching admission IDs and patient counts after read-back.

### Review Samples

Selected notebooks are available in [publication_review](https://github.com/jx82/MIMIC-IV3.1-Readmission-ML/tree/main/publication_review).

### Reproduction Status

The execution order follows Steps 1–7 in the pipeline. Exact notebook paths, environment requirements, feature-output filenames, and execution instructions will be finalized during repository cleanup. Reproduction requires authorized access to MIMIC-IV; source clinical data are not included in this README.

## 11. Documentation Progress

### Current Analysis Progress

| Section | Contents | Status |
|---|---|---|
| Data Sources and Cohort Construction | Source validation, eligibility, exclusions, and cohort accounting | ✅ Reviewed |
| Readmission Outcome | Return-admission rules, chronology checks, labels, and audits | ✅ Reviewed |
| Feature Engineering — Tier 1 | Demographics, admission context, and prior admission history | ✅ Reviewed |
| Feature Engineering — Tier 2 | Length of stay, ICU utilization, and discharge group; diagnosis and procedure measures reviewed separately | ✅ Reviewed |
| Feature Engineering — Tier 3 | Seven laboratory values, five ICU vital signs, medication counts, and missingness flags | ✅ Reviewed |
| Step 4 Finalization | 37-predictor specification, descriptive tables, ICU reconciliation, and validated exports | ✅ Completed |
| Patient-Level Splitting | Train/validation/test assignment and patient-overlap checks | ⏭️ Next |
| Preprocessing and Modeling | Training-only preprocessing; Logistic Regression, Random Forest, and XGBoost | ⬜ Pending review |
| Evaluation and Interpretation | Discrimination, calibration, threshold selection, and SHAP | ⬜ Pending review |

### Review Schedule

This schedule tracks the current reconstruction and documentation review.
Pending review does not mean the original modeling work was never performed.
Earlier review dates are retained; the latest Step 4 completion is recorded
separately. Future dates will be assigned as work progresses.

| Review Date / Sequence | Focus | Status |
|---|---|---|
| Oct 10, 2026 | README structure and project overview | ✅ Completed |
| Oct 12, 2026 | Cohort definition | ✅ Completed |
| Oct 20, 2026 | 30-day readmission outcome | ✅ Completed |
| Oct 22, 2026 | Cohort edge cases and exclusions | ✅ Completed |
| Oct 26 - Dec 9, 2026 | Initial Tier 1–3 feature review | ✅ Completed |
| Dec 9, 2026 | Step 4 detailed validation, predictor specification, descriptive statistics, and exports | ⏭️ Next |
| Step 5 | Load reviewed checkpoint; create patient-level splits and X/y tables | ⬜ Planned |
| Step 5 | Verify patient separation, split accounting, and outcome prevalence; save split assignments | ⬜ Planned |
| Step 6 | Fit imputation, encoding, and scaling using training data only | ⬜ Planned |
| Step 6 | Review Logistic Regression, Random Forest, and XGBoost | ⬜ Planned |
| Step 7 | Review discrimination, calibration, and validation-based threshold selection | ⬜ Planned |
| Step 7 | Final test evaluation and SHAP interpretation | ⬜ Planned |
| Documentation | Update findings, limitations, and comparison with the original analysis | ⬜ Planned |
| Finalization | Repository cleanup, reproduction instructions, and final README review | ⬜ Planned |

**Current checkpoint:** Step 4 is complete with 524,309 admissions and
37 selected predictors. Diagnosis count, Charlson, and procedure-code
features are excluded from the current primary predictor specification.
Availability and leakage checks will continue through splitting,
preprocessing, and modeling.
