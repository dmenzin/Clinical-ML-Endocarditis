# How to run the v18 endocarditis analysis

[Back to the study overview](../README.md)

If you want to see how I handled late lab results and repeat admissions, start with the [synthetic demo](../README.md#run-the-synthetic-demo). It runs without patient records. The rest of this guide covers the full analysis.

## What the notebook compares

I wanted to compare two points in the same hospitalization. At the first assessment, what could we learn from the labs already available? Once the patient had repeat testing, how did the estimates change?

I grouped lab draws into one-hour windows. The first qualifying window starts within 24 hours of admission. The repeat window starts at least six hours after the first starts and within 48 hours of admission. I allowed four hours for reporting in the primary analysis. A patient could qualify for the lab analysis without any prior history. I evaluated historical diagnosis features separately in patients with usable prior codes.

```mermaid
flowchart LR
    M["MIMIC-III cohort and timed features"] --> F["Patient-grouped fitting and thresholds"]
    E["eICU-CRD cohort and timed features"] --> X["Apply the MIMIC model and thresholds in eICU"]
    F --> X
    X --> R["Discrimination, calibration, alert burden, and timing checks"]
```

I selected the reported XGBoost model and its thresholds using MIMIC. I also used eICU to check design decisions during development. One separate experiment used the observed eICU case rate to adjust the mix of cases and controls in the MIMIC training data. I interpret those results separately because that experiment used information about the target population.

## Set up a fresh run

1. Obtain access to [MIMIC-III](https://physionet.org/content/mimiciii/) and [eICU-CRD](https://physionet.org/content/eicu-crd/). Keep the extracts and all patient-level outputs outside this repository.
2. Set `BE_DATA_ROOT` in the environment that starts Jupyter. Put the MIMIC files `ADMISSIONS.csv`, `PATIENTS.csv`, `DIAGNOSES_ICD.csv` and `LABEVENTS.csv` in that directory, along with the [CMS Version 32 diagnosis dictionary](https://www.cms.gov/medicare/coding-billing/icd-10-codes/icd-9-cm-diagnosis-procedure-codes-abbreviated-and-full-code-titles) named `CMS32_DESC_LONG_SHORT_DX.xlsx`. Put the eICU files `patients.csv`, `diagnoses.csv` and `lab.csv` in the `eicu/` subdirectory.
3. Install the [reference dependencies](requirements-reference.txt) in the environment used by your Jupyter kernel. From the repository root, run

   ```sh
   python -m pip install -r reproducibility/requirements-reference.txt
   ```

4. Open [the v18 notebook](../Endocarditis_Clinical_ML_v18.ipynb) and choose **Run All**. Leave `USE_AUDITED_RECOVERY=False` and `PRESENTATION_ONLY=False`. The notebook builds features and fits models under `BE_DATA_ROOT/BE_integrated_grid_v18_public_rebuild_outputs`. Use the same run name to resume an interrupted run with unchanged inputs and settings.

The study ran on Python 3.14.4. The listed code mapper reproduced the saved decisions for the diagnosis codes we checked. The exact database releases, original mapper version and General Equivalence Mappings (GEM) release still need confirmation.

### Where to find the results

| File under the run directory | Contents |
|---|---|
| `primary/feature_sampling_grid.csv` | Tabular models by feature set and sampling method |
| `cnn_primary/cnn_comparison_results.csv` | CNN comparisons |
| `all_scenario_grid.csv` | Combined results, including checks on reporting delay, age and lab panel |

## Where to look in the notebook

Cell numbers start at 1 and include Markdown cells.

- **Which results were available?** In cells 5–11 and 20, `load_admissions` defines cases and controls, `draw_landmarks` finds qualifying lab windows and `_build_features_batch` applies the cutoffs to both summaries and sequences. The ICD cells align the two databases' diagnosis histories.
- **How did I keep patients separate?** Cells 13 and 25 cover patient folds and the inner holdouts. For the final fitting logic, see cells 35–37. Cell 35 defines the tabular schedule and `fit_grid_partition`. Cell 37 checks the run and checkpoints and sets the Stack threshold. Some of these functions replace earlier definitions.
- **How did the models compare?** Cells 41, 43 and 45 cover the tabular grid, paired assessments and lab-only plots. Cells 47–48 run the CNN comparisons. Cell 50 combines results and runs the tabular sensitivity analyses.

## Check the manuscript results

### When was the diagnosis entered?

I kept each admission's score and the original decision threshold fixed, then checked what changed when I excluded cases already coded by the time of scoring and one case with unclear timing.

[The timing script](eicu_later_coded_sensitivity.py) reads the run manifest, saved predictions and score times. Replace the paths below with your local directories. Use `--feature-bank` if the feature files are in a different location.

```sh
python reproducibility/eicu_later_coded_sensitivity.py --data-root "<data-root>" --run-dir "<run-dir>" --output "<run-dir>/later_coded_results.json"
```

Compare the aggregate output with the [manuscript counts, metrics and patient-level bootstrap intervals](eicu_later_coded_expected.json).

### How well did the ICD features carry over?

The [category coverage script](coverage/compute_evidence.py) and [selected feature check](coverage/selected_portability.py) default to the original run paths. For a fresh build, set `BE_DATA_ROOT`, `BE_RUN_DIR` and `BE_FEATURE_BANK` explicitly. Point the last two at your run directory and its matching feature files.

## How this copy differs from the manuscript run

For the [manuscript analysis](https://github.com/SoppingBook/Precision-Medicine-BIOE5860/tree/d27bff91daf170ec56bc23a45cf56434d284b94b/analysis/v18), we checked and reused saved work for the primary models and CNNs. In this copy I removed the historical checkpoint catalog and disabled that recovery path. The public notebook rebuilds features from the source files. We haven't verified that a fresh build reproduces the entire original feature bank exactly.

The [run record](provenance/analysis_provenance.json) lists the original November 2026 filenames, checksums and recovery checks. It records the 12-hour reporting delay run as `complete_with_failures`. The [v15 notebook](provenance/v15_model_source.ipynb) shows the earlier model setup. The [12-hour run cells](provenance/fast12h_execution_cells.ipynb) depend on the original local checkpoints. Both are included for reference.

## What changed after the course project?

In April we used ICD-9 421.0 in MIMIC, sampled controls by admission history, selected features with a chi-squared test within each fold and evaluated them in MIMIC.

In v18 I used actual index admissions, added ICD-9 421.1 and 421.9 and included I33-family codes in eICU. I excluded separate eICU hospitalizations from the same year when building prior history because I couldn't reliably order those stays. I fit preprocessing and feature selection on training patients and refit models on all of MIMIC for evaluation in eICU.

The separate prevalence-matching experiment duplicated MIMIC controls to approach the eICU case rate. Both evaluation cohorts kept their observed case rates. The cohorts, labels and predictors changed enough that comparing v18 scores directly with the April scores would be misleading.
