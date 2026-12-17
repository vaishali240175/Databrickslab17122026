# NMIMS Faculty Manual: Lab 2, MLflow Experiment Tracking

**Time:** 2 hours | **Platform:** Databricks | **Prerequisite:** Lab 1 completed

## Learning outcomes
- Explain the difference between data preparation, model training, evaluation and experiment tracking.
- Train Logistic Regression and Random Forest churn classifiers.
- Use MLflow to compare reproducible runs and retain a model artifact.

## Before class (10 minutes)
1. Open the Databricks workspace used for Lab 1.
2. Confirm `workspace.nmims_telco_lab.telco_gold` exists using `SELECT COUNT(*) FROM workspace.nmims_telco_lab.telco_gold`.
3. Import `NMIMS_Lab2_MLflow_Telco_Churn.ipynb` into Workspace and attach supported compute with Python, scikit-learn, pandas, and MLflow.
4. If Lab 1 used a different catalog/schema/table, update `CATALOG`, `SCHEMA`, and `GOLD` in cell 1.

## Teaching walkthrough
| Time | Notebook section | What to explain | Expected check |
|---|---|---|---|
| 0-15 min | 1-2 | Delta Gold table and target column | Row count, schema and churn distribution print |
| 15-35 min | 3 | Labels, missing values, feature leakage | Feature list and class proportions |
| 35-55 min | 4 | Stratified train/test split, preprocessing pipeline | Train/test sizes and feature counts |
| 55-85 min | 5 | Model training and MLflow logging | Two completed MLflow runs |
| 85-100 min | 6 | Compare ROC-AUC, precision, recall and F1 | Comparison table and selected run ID |
| 100-120 min | 7 | Experiment UI, hyperparameter exercise and discussion | Additional run after changing max_depth |

## Important concepts
- **Gold table:** curated features ready for analytics; its exact columns depend on Lab 1.
- **Pipeline:** bundles imputation, encoding, scaling and model so inference repeats the same transformations.
- **MLflow run:** records parameters, metrics, artifacts and the trained model for one training execution.
- **ROC-AUC:** measures ranking ability across classification thresholds; it does not directly measure intervention profit.
- **Model Registry (Lab 3):** stores governed model versions; Lab 2 logs artifacts but does not register them.

## Expected results
- Two model runs, one per algorithm, with metrics and artifacts.
- A comparison DataFrame with `accuracy`, `precision`, `recall`, `f1`, `roc_auc`, and `run_id`.
- Exact metric values may differ if Lab 1 Gold transformations differ. Do not promise fixed scores.

## Common issues
- **Table not found:** check `CATALOG`, `SCHEMA`, `GOLD` and access permissions.
- **Churn column missing:** inspect Gold schema; restore/rename the label rather than inventing it.
- **Only one target class:** confirm source rows and label mapping.
- **Package missing:** use an ML-capable Databricks runtime or install `scikit-learn`, `pandas`, `mlflow` on compute.
- **MLflow permission issue:** set a writable experiment in your user workspace with `mlflow.set_experiment(...)`.
- **Model logging API error:** update MLflow to a compatible runtime; recent MLflow supports `name=` in `mlflow.sklearn.log_model`.

## Student assessment
1. Why should preprocessing be fitted only on the training split?
2. Which metric matters if the business wants to catch as many churners as possible?
3. What changes when Random Forest `max_depth` is reduced?
4. Which MLflow run would you promote to Lab 3, and why?

## Handoff to Lab 3
Save the winning MLflow `run_id` and confirm the `model` artifact exists. Lab 3 will register a selected model in Unity Catalog.
