# Can routine lab results help identify admissions with coded bacterial endocarditis?

I worked on this question with my team at Northeastern. I built the [v18 analysis pipeline](Endocarditis_Clinical_ML_v18.ipynb) for our manuscript, including the work to line up lab measurements across two hospital databases, keep each patient's admissions together during validation, and check when the diagnosis was entered relative to the model score.

One of the first things I wanted to know was how much of a time series we actually had. I grouped the results by admission and lab test. At the first assessment, about 98% of those groups had just one recorded timestamp in each database. That led to a practical question. How much could we learn from the first set of results, and what changed once we had repeat measurements?

## How I set up the comparison

I trained the models on MIMIC-III using five patient-grouped folds and evaluated them on eICU-CRD. I compared different ways of summarizing current and prior labs, incorporating diagnosis history and handling the small number of positive cases. I also compared lab sequences with and without summary features using a 1D CNN.

For the initial assessment, I used the first qualifying one-hour lab window starting within 24 hours of admission. For the repeat assessment, the next qualifying window had to start at least six hours after the first started and within 48 hours of admission. I assumed a four-hour reporting delay and only used results available by each cutoff.

The outcome was a bacterial endocarditis diagnosis code recorded during the hospitalization. We couldn't tell from the code alone when a clinician first suspected endocarditis.

## What stood out in the results

The XGBoost model below used age, sex and summaries of current and historical labs. I used MIMIC to select the model and estimate the Youden thresholds, then applied those thresholds unchanged in eICU.

| Broad eICU lab cohort | Initial assessment | Repeat assessment |
|---|---:|---:|
| Admissions | 148,686 | 128,076 |
| Admissions with an endocarditis code | 439 (0.30%) | 412 (0.32%) |
| AUROC | 0.756 | 0.775 |
| Average precision | 0.040 | 0.032 |
| Admissions flagged | 15.0% | 37.5% |
| Flagged admissions with an endocarditis code | 1.02% | 0.64% |

The repeat model had a higher AUROC, but it flagged more than a third of admissions. Only 0.64% of those flags corresponded to a coded case. The predicted probabilities also overestimated risk in eICU. That's why I looked at calibration and alert burden alongside AUROC.

The two columns cover different groups of admissions. To compare the two assessments on the same patients, the notebook also looks at admissions eligible for both.

When I checked the eICU timestamps, I found that 140 of 439 cases already had a code at the initial assessment and 180 of 412 had one at repeat. After excluding those cases and one with unclear timing, AUROC was 0.746 initially and 0.771 at repeat. Average precision dropped to 0.025 and 0.016. Even a later code entry can't tell us whether the clinical workup had already started. [See the post hoc timing analysis](reproducibility/eicu_later_coded_expected.json).

## Run the synthetic demo

You can try two parts of the pipeline without access to patient records. From the repository root, run

```sh
python -m pip install numpy pandas scikit-learn
python demo.py
```

[The demo](demo.py) uses the notebook's own functions. It checks that two lab values excluded at hour 6 appear in both the tabular and sequence inputs at hour 13. It also checks that repeat admissions from the same patient stay together across all five folds and the inner holdouts.

## Reproducing the study

The [reproduction guide](reproducibility/README.md) covers setup, notebook sections, the role of eICU during development and differences between the manuscript run and a fresh build. Full runs require separate authorization for [MIMIC-III](https://physionet.org/content/mimiciii/) and [eICU-CRD](https://physionet.org/content/eicu-crd/). Follow each dataset's data use agreement and keep clinical inputs, patient-level files, checkpoints and run outputs outside the Git working tree.

This repository includes code, aggregate results and synthetic examples. I left out clinical records, trained weights, individual predictions, the historical checkpoint catalog and earlier coursework.

I adapted this copy from our team's [November 2026 v18 analysis](https://github.com/SoppingBook/Precision-Medicine-BIOE5860/tree/66828afaefdc99b39c3afbe474411ba614e2c021/analysis/v18). Here's [my v18 pipeline contribution](https://github.com/SoppingBook/Precision-Medicine-BIOE5860/commit/e7295f2f21595a24755cf6b83ac249b4a9fd05f3).
