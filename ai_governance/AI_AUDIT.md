# AI Audit

Fields: Author | AI tool | Flaw | Root cause | Detection | Fix | Evidence

## A1 - Row-wise vs column-wise count (ChatGPT)
- Author: Alan Cocusse | Tool: ChatGPT | Date: 20/11/2026
- Flaw: The expression `(df.isna().sum() == 0).sum()` was presented as a way to count complete rows. It actually counts the columns that contain no missing value.
- Root cause: Confusion between a column-wise aggregation (`isna().sum()` returns one value per column) and a row-wise one.
- Detection: Compared with `df.notna().all(axis=1).sum()`, which counts rows with no missing value.
- Fix: The row-wise count is used in the notebook and gives 2,222 complete rows out of 14,936. The same result is obtained with `df.dropna().shape[0]`.
- Evidence: Notebook, Week 2, "Clean the data", cell `df.notna().all(axis=1).sum()` (output: 2222).

## A2 - Dominant feature left out without justification (ChatGPT)
- Author: Alan Cocusse  | Tool: ChatGPT | Date: 25/11/2026
- Flaw: ChatGPT proposed a 9-variable selection (Year, Theme, Subtheme, Theme_Group, Category, Packaging, Num_Instructions, Owned, Rating) that excludes Pieces, the variable most correlated with the target (r = 0.88). The Linear Regression reported on that selection was MAE 19.69, RMSE 36.77, R2 0.269.
- Root cause: The selection was never justified by a correlation analysis or an ablation test.
- Detection: Our pipeline on the same split gives MAE 9.93, RMSE 20.36, R2 0.776. The Dummy Regressor scores are identical (MAE 23.60, RMSE 45.55, R2 -0.122), so the two runs share the same split. An ablation was then run.
- Fix: Pieces is kept. Removing it only from the Linear Regression pipeline gives MAE 20.05 (+102%), RMSE 35.68 (+75%), R2 0.312, which is the same order of magnitude as ChatGPT's figures. This is consistent with the omission of Pieces explaining the gap, but it is not an exact replication (different variable lists), so we do not claim it as proven.
- Evidence: Ablation table, rows "All features" and "Without Pieces" (validation set, Linear Regression, random_state=42).

## A3 - Post-release variables never audited for leakage (ChatGPT)
- Author: Erwan Berthelot | Tool: ChatGPT | Date: 25/11/2026
- Flaw: Owned and Rating (and, in our dataset, Total_Quantity) describe the set after its release, while the target is the launch price (USD_MSRP). ChatGPT kept Owned and Rating without checking when they become available.
- Root cause: Availability at prediction time was not part of the selection criteria. Features were kept because they were in the file and correlated with the target (about 0.16 for Owned and Rating).
- Detection: Review of each feature against the question "is it known when the price is set?". The meaning of Total_Quantity is not documented in our notebook; it is treated as post-release by assumption, to be confirmed in the dataset documentation.
- Fix: Ablation test. Without Owned, Rating and Total_Quantity: MAE 9.95 (vs 9.93), RMSE 20.32 (vs 20.36), R2 0.777 (vs 0.776). The three variables bring no measurable gain on this model and split. Decision: <remove them from the final pipeline / keep them and document the limitation>. The ablation covers one linear model on one validation split, so tree-based models could behave differently.
- Evidence: Ablation table, rows "All features" and "Without Owned, Rating, Total_Quantity".

## A4 - Pipeline status asserted without access to the code (ChatGPT)
- Author: Alan Cocusse  | Tool: ChatGPT | Date: 25/11/2026
- Flaw: In its project summary, ChatGPT stated as facts the 70/15/15 split, median imputation, StandardScaler, the status of the Random Forest, of the AutoML pipeline and of the test set, without having the updated notebook.
- Root cause: The statements were reconstructed from earlier conversations and not from the executed code.
- Detection: Cell-by-cell check of the notebook at the time of the audit.
- Fix: Verified items: split = `train_test_split(test_size=0.30)` then `test_size=0.50`, random_state=42 (70/15/15); `SimpleImputer(strategy='median')` and `StandardScaler` inside `numeric_pipeline`; preprocessing fitted only inside Pipelines; test set not used in any evaluation cell. Not done at that time: Random Forest. From now on, any status claim in the report is taken from an executed cell.
- Evidence: Notebook cells "Preprocessing" (split), "Pipeline" (imputer, scaler, encoder), "Baseline model" and "AutoML v0.1/v0.2" (all evaluations use X_val / y_val).

## A5 - Wrong governance requirements (NotebookLM / Gemini)
- Author: Erwan Berthelot | Tool: Gemini | Date: 04/12/2026
- Flaw: Folder `ai-governance/`, 3-5 prompts, 3 audited errors; the brief requires `ai_governance/`, 4-6 prompts, >= 4 flaws.
- Detection: Compared with the brief. Fix: structure and targets corrected.
- Evidence: ![screenshot of the original output and of the brief](AI_Audit_5.png)