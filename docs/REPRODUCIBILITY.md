# Reproduction guide

## 1. Environment and execution

The original main notebook uses Python, NumPy, pandas, SciPy, scikit-learn, Matplotlib, joblib, CatBoost, PyTorch and statsmodels. It installs CatBoost 1.2.8 and statsmodels >=0.14.4 if absent. Supplementary cells install or import additional dependencies as needed (including cloudpickle, pyreadstat, requests, SHAP, LIME and R tooling for survey checks).

The manuscript reports that the independent CPU re-execution used Python 3.13, PyTorch 2.15.0, CatBoost 1.2.10 and scikit-learn 1.9.1. These are reported environment details, not a tested environment lock for the deposited notebook. Do not assume numerical identity across hardware or library versions.

1. Open the original main notebook in Colab (recommended) or a compatible Jupyter environment. Review the configuration and use a writable location; Colab prefers mounted Google Drive, with a fallback location. The non-Colab path uses the current directory (or /content if present).
2. For an engineering test, set quick_test to True before running the cell. Smoke and full configurations use distinct hashes and run directories.
3. Restore quick_test=False for the original full protocol; keep the model settings and seeds unchanged. The notebook attempts to download the official XPT files and builds the cohorts. If the downloads fail, obtain the official files and place them in the expected raw directories; do not silently substitute datasets.
4. Record configuration, library versions, device and output manifests. Resume only a compatible run and retain the original results unchanged. The main notebook writes the source freeze before constructing/using target labels.
5. Inspect the source aggregate and fold/prediction files before interpreting any result. Check the advancement gates before considering follow-up analyses.

## 2. Main V4.1 artifacts

Paths below are relative to the notebook-generated run directory, not files already included in Git.

| Artifact | Purpose |
| --- | --- |
| data/nhanes_2017_march2020_primary.csv | Main analytic cohort |
| data/nhanes_2021_2023_primary.csv | Modern target analytic cohort |
| checkpoints/source_outer_cv_folds.csv | Fold-level metrics |
| checkpoints/source_outer_cv_predictions.csv | Held-out probabilities |
| tables/source_cv_aggregate.csv | Source comparison summary |
| tables/E4_grouping_advancement_gate.csv | Grouping gate |
| tables/E6C_independent_architecture_advancement_gate.csv | Neural advancement gates |
| manifests/SOURCE_DEVELOPMENT_FREEZE.json | Frozen source-development record |
| tables/exploratory_temporal_target_metrics.csv | Modern frozen-target metrics |
| tables/E7_interaction_corrected_tests.csv | Interaction comparison, conditional on original gate |
| tables/E9_E10_missingness_stress_summary.csv | Original gate-dependent stress summary |
| manifests/artifact_hashes.csv | Run artifact inventory |

The manuscript reports 826,100 held-out probability rows, 500 successful model-fold evaluations, and 8,261 unique source participants. These are expected archival evidence counts, not checks completed by rerunning this deposit.

## 3. Supplementary source notebook

Use the original zero-based cell index below. Each stage was designed as a one-cell workflow, often with its own configuration, file paths, and prerequisites. Earlier variants are retained for transparency; they are not all final evidence or a sequential Run All pipeline.

| Cell index | Stage |
| --- | --- |
| 0 | V5 completion audit: source and modern/historical cohorts, frozen comparisons, supporting diagnostics |
| 3 | V6 matched-participant and matched-mask validation |
| 4 | V7 robustness forensics |
| 5 | V8 controlled training-selection and XAI |
| 6 | V9 explanation reliability |
| 7 | Exploratory research prototype; not a main manuscript model |
| 8 | Strict V4.1 read-only audit |
| 9–11 | V5 recovery/rebuild and V6–V8 evidence/provenance checks |
| 12–16 | V8–V9 LIME reconciliation and repeat-agreement diagnostics; includes corrected revision |
| 17 | Main-pipeline archival variant (use the separately deposited original V4.1 notebook for the primary source) |
| 19, 21, 22 | Age/sex-excluded sensitivity variants; inspect saved-run compatibility and the later fixed revision |
| 24–25 | Survey reporting repair and zero-phlebotomy-weight audit |
| 26 | Separate original-run recovery utility; not a primary renal experiment |
| 27, 29–30 | Participant-level and frozen-model forensic diagnostics |
| 31–38 | V7-series robustness, target-integrity and consolidation stages (including alternative revisions) |
| 39, 42 | V8.0 target-integrity and frozen-model audit variants |
| 45 | V8.1 reporting-only recovery |
| 48 | V8.1 outcome-eligibility and natural-missingness crosswalk |
| 50 | V8.1 saved-prediction sensitivity restricted to 242 creatinine-observed incomplete records |

Other cells are empty or ancillary file-mount, archive, inspection and export utilities. Review hard-coded Drive paths, output folders and expected checksums before running any stage. Preserve historical artifacts, and never point a write-enabled stage at the only copy of original evidence.

## 4. Manuscript traceability

| Manuscript evidence | Relevant deposited source |
| --- | --- |
| Tables 4–5: common source comparison and neural component contrasts | Main V4.1 notebook |
| Table 6: separate grouping development experiment | Main grouping analyses and supplementary historical evidence; original dedicated experiment archive required to verify exact values |
| Table 7: age/sex-excluded sensitivity | Supplementary cells 19, 21, 22 |
| Tables 8, 9, 12: selected frozen chronological, robustness and probability-quality results | Main and V5–V7 supplementary stages; corresponding earlier archived runs required |
| Tables 10–11: natural-missingness and survey sensitivities | Supplementary V8.1 and survey audit stages; saved predictions and upstream artifacts required |
| Table 13: local LIME fidelity | Supplementary V8/V9 and reconciliation cells |
| Tables 14–15: independent re-execution | Exact later re-execution script and results archive still required; original main notebook is not identical to that procedure |

This is a source-level navigation guide, not a claim that every reported number has been reconstructed or independently verified from the deposited files.

## 5. Known deviations and missing evidence

The original V4.1 source conditionally runs its interaction gate and parts of its stress testing. The manuscript explicitly describes a later independent re-execution in which these stages were run regardless of the grouping outcome, raw files were supplied in place of the downloader, and checkpoint reloading was adjusted. No scientific parameters have been changed in this source deposit.

For a complete release, archive the exact later script, environment manifest, raw data checksums, analytic CSVs, the relevant older experiment scripts/outputs, and the table/figure generation evidence, subject to applicable data-use and author permissions. The supplementary report-repair and restricted-subgroup cells rely on previously generated artifacts which are not supplied here. Until those dependencies are deposited, the full end-to-end manuscript reproduction remains unverified from this repository alone.
