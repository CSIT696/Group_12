# Group 12 research summary

**Fairness-Aware Machine Learning for Self-Reported Cardiovascular Disease History Using NHANES 2013–2018**  
Montclair State University · CSIT 696 – Research Method in Computing

## Scope and dataset preparation

The study compares classification performance and demographic error-rate gaps for existing, self-reported cardiovascular disease (CVD) history. It addresses prevalent, recorded history rather than future incidence or clinical diagnosis.

The preparation code combines the 2013–2014, 2015–2016, and 2017–2018 public-use NHANES cycles. Adults age 20 and older in DEMO are the cohort base. Within each cycle, MCQ, BMX, BPX, TCHOL, HDL, DIQ, and SMQ are left-joined by SEQN with one-to-one validation. The three cycle tables are concatenated. The target is positive if any of MCQ160B–MCQ160F reports heart failure, coronary heart disease, angina, heart attack, or stroke, negative only if all five responses are No, and otherwise missing.

Numeric predictors are age, BMI, systolic and diastolic blood pressure, total cholesterol, and HDL cholesterol. The blood pressure measures average the available readings. Categorical predictors are sex, race/ethnicity, diabetes, and smoking status. Diabetes is Yes or No when coded as such. Smoking is Never, Former, or Current. Unrecognized or missing responses remain missing. The source retains exam weights and masked design variables for survey evaluation.

| Cohort quantity | Count |
|---|---:|
| Adults | 17,057 |
| Unknown outcome, excluded before modeling | 81 |
| Known outcome | 16,976 |
| Training | 13,580 |
| Held-out test | 3,396 |
| Positive test cases | 384 |
| MEC-eligible test participants | 3,237 |
| Excluded from weighted test evaluation | 159 |

Training and test data come from a shared 80/20 split stratified by outcome with random state 42. The model pipelines use median imputation and standard scaling for numerical predictors, and most-frequent imputation and one-hot encoding for categorical predictors. The encoder ignores previously unseen categories. Preprocessing is fitted on training data, using the resampled training set for the resampling variant.

Implementation: `scripts/download_nhanes.py`, `scripts/prepare_data.py`, and the training scripts.

## Model configurations and mitigation

| Model | Configuration and training treatment |
|---|---|
| Baseline logistic regression | Balanced class weights, maximum 2,000 iterations, random state 42 |
| Baseline random forest | 200 trees, balanced class weights, random state 42, all available workers |
| Reweighted logistic regression | Baseline logistic regression settings plus intersectional training sample weights |
| Resampled logistic regression | Baseline logistic regression settings on a weighted resample of the training rows |
| Logistic regression without sensitive attributes | Baseline logistic regression settings with sex and race/ethnicity omitted from predictors |
| Random forest without sensitive attributes | Baseline random forest settings with sex and race/ethnicity omitted from predictors |

For each training example in sex–race/ethnicity intersection g and outcome class y, the reweighting factor is n(g) × n(y) ÷ [n × n(g,y)], using training counts only. Reweighting supplies those factors to the logistic regression fit. The resampling variant normalizes the same factors to sampling probabilities and draws n training rows with replacement using seed 42. The feature-exclusion models retain demographic labels for evaluation. Training fairness weights and NHANES survey weights serve different purposes.

Implementation: `scripts/train_models.py`, `scripts/train_fair_models.py`, `scripts/train_resampled_models.py`, and `scripts/train_without_sensitive.py`.

## Evaluation and comparisons

- The models are evaluated on the same held-out participants. Combined evaluation verifies participant alignment and matching outcomes and demographics. Performance metrics include accuracy, precision, recall, F1, and ROC-AUC. The extended weighted table reports overall false-positive rate as well. Binary metrics use the saved class predictions and ROC-AUC uses saved positive-class probabilities.
- True-positive rate (TPR) is the proportion of actual positive cases predicted positive. False-positive rate (FPR) is the proportion of actual negative cases predicted positive. For each outcome metric, sex and race/ethnicity gaps are the maximum minus the minimum of subgroup rates. The analysis compares each mitigation with the corresponding model-family baseline. A positive improvement equals a smaller gap. Relative reduction divides the absolute reduction by the baseline gap when that baseline is nonzero.
- The pooled six-year Mobile Examination Center (MEC) weight is WTMEC2YR ÷ 3. The extended weighted evaluation uses finite six-year weights greater than 1e-10. Weighted subgroup rates are ratios of weight sums, and reported headcounts remain observed counts. Comparisons with the full unweighted sample reflect differences in both eligibility and weighting.

Implementation and outputs: `scripts/evaluate_all_models.py`, `scripts/survey_weighted_all_models.py`, and the aggregate performance, subgroup, gap, and improvement tables in `results/`.

## Statistical uncertainty

- **Ordinary paired bootstrap.** The unweighted analysis resamples participants with replacement within the groups for each demographic category, sharing sampled rows across baseline and mitigation predictions. Each replicate recomputes both gaps and their difference. The reported 95% intervals use the 2.5th and 97.5th percentiles of 5,000 finite replicate differences per contrast with seed 42. 5 of 16 intervals lie entirely above zero.
- **Paired survey-design projection.** The weighted analysis linearizes subgroup rate ratios, aggregates contributions to masked primary sampling units (PSUs) within cycle-specific strata, and forms paired contrasts that preserve covariance between models. Bonferroni-adjusted t bounds over the candidate group-pair contrasts are projected onto each gap difference, allowing the extreme groups to differ across models. The design has 45 strata, 90 masked PSUs, and 45 degrees of freedom. 16 of 16 paired intervals include zero.
- **Exploratory individual survey-design intervals.** These approximate 95% Taylor-linearized intervals describe each model's weighted gap with its observed highest- and lowest-rate groups held fixed. They describe individual gaps rather than the difference between two models.

Implementation: `scripts/paired_fairness_bootstrap.py` and `scripts/survey_design_all_models.py`. Use the aggregate CSV tables for exact point estimates and interval limits. The ordinary intervals are descriptive across multiple comparisons and are not adjusted across all model and metric comparisons. The survey projection adjustment applies to candidate contrasts within a given comparison. Estimates also depend on small subgroup denominators, fixed models and thresholds, and reuse of one held-out cohort. There is no external validation.

## Package notes

- The repository and dashboard READMEs provide the existing project documentation. The repository README retains its original title and planning language. This summary follows the completed experiment scripts.
- The original figure index is included with the 14 final PNGs. Its links to PDF versions refer to exports outside this package.
- A standalone literature review bibliography was not located in the checked files. The repository README retains its existing CDC data catalog reference.
- This is a reference package. Participant-level inputs and predictions are omitted, so scripts that depend on those inputs require the original local research environment.
