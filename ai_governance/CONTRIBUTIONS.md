# Project Contributions

**Project:** LEGO Set Price Prediction

**Draft ownership assignments.** Alan and Erwan are temporary assignees. Before submission, confirm the work each person completed and assign the four modules to four distinct group members, one lead per module.

## Ownership Matrix

| Pipeline module | Provisional lead | Responsibilities | Implementation references |
| --- | --- | --- | --- |
| 1. Data preparation and exploratory analysis | Alan | Inspect missing values and outliers, explore the target distribution and its relationship with other variables, and document cleaning decisions. | `week3.ipynb` · WEEK 2 · Clean the data, Outliers, Target distribution, Correlation analysis, Categorical feature analysis |
| 2. Feature preprocessing and validation design | Erwan | Define the input features and target. Build the preprocessing pipeline, document the split, and check for leakage from preprocessing or repeated set identifiers. | `week3.ipynb` · WEEK 2 · Preprocessing, Pipeline, Several risks must be considered |
| 3. Baseline, model training and tuning | Alan | Implement the baseline, train candidate models, and document model and hyperparameter choices across AutoML iterations. | `week3.ipynb` · WEEK 2 · Baseline model, AutoML v0.1. WEEK 3 · Improvement from the baseline, AutoML v0.2–v0.4 |
| 4. Model evaluation and interpretation | Erwan | Compare baseline and candidate models on the agreed regression metrics, interpret performance differences, and document limitations for the report. | `week3.ipynb` · WEEK 2 · Baseline evaluation. WEEK 3 · Evaluation sections, Limitation of the last version, Limitations of AutoML v0.3 |