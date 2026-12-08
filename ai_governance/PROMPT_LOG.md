# Prompt Log

## AI tools used
ChatGPT (early project summary and exploration), Gemini and NotebookLM (summaries, first draft of
audit claims), Claude (planning, model choice, code cells, evaluation drafts, governance files).
All outputs were checked against our notebook before use; flaws found are in AI_AUDIT.md.

## Entry 1 - Reconciling the two sets of instructions (Module: planning)
- Author: Erwan | Tool: Claude | Date: 26/11/2026
- Prompt : the weekly timeline and the Step 1 / Step 2 / AutoML v0.1 texts pasted together, with
  "j'ai l'impression que les 2 consigne se contredise".
- Weakness: no constraint on what to compare; the answer mixed real contradictions with a reorganised plan.

## Entry 2 - Choosing a model outside the course, backed by a paper (Module: AutoML v0.4)
- Author: Erwan | Tool: Claude | Date: 26/11/2026
- Prompt: "Peux-tu m'aider à faire la partie 3 ou je doit trouver un une nouvelle methode en s'appuyant sur un
  papier de recherche" + context summary + notebook.
- Weakness: no dataset constraints, no request to flag unverified claims, no definition of "outside the course".

## ENtry 3 - Feature engineering and data leakage prevention (Module: feature engineering)
- Author: Erwan | Tool: ChatGPT | Date: 26/11/2026
- Prompt : "Je dois adapter le preprocessing, les features et le baseline à mon projet LEGO Price Prediction. La target choisie est USD_MSRP."
- Weakness: The requests focused mainly on implementing preprocessing rather than explicitly asking for a feature engineering strategy or a complete data leakage audit.

## Entry 4 - Choosing feature selection methods and candidate models (Module: AutoML v0.2)
- Author: Alan | Tool: ChatGPT | Date: 26/11/2026
- Prompt: "En partant de notre v0.1, et en t'appuyant sur le cours et les td pour la week 3, peux tu dire les modèles et méthodes de selection tester en v0.2"
- Weakness: The prompt named the course and labs as constraints. It left the comparison protocol and the criteria for an outside-course model implicit.
- Response summary: ChatGPT proposed comparing linear and polynomial regression, Ridge, Lasso, a decision tree, KNN, and SVR in v0.2, with f_regression or mutual information for feature selection.

## Entry 5 - Interpreting conflicting MAE and RMSE results (Module: AutoML v0.2)
- Author: Alan | Tool: ChatGPT | Date: 26/11/2026
- Prompt: “La v0.2 sélectionne une régression polynomiale de degré 2 avec 75 % des variables. Par rapport à Ridge en v0.1, la RMSE en validation croisée passe de 20,89 à 20,05 et la MAE sur le jeu de validation de 9,70 à 9,46 USD, mais la RMSE sur ce même jeu passe de 20,04 à 20,38. Comment interpréter ces résultats et les présenter dans le notebook ?”
- Weakness: The prompt supplied the scores and their evaluation sets. It left the primary metric and residual checks implicit.
- Response summary: Version 0.2 improved cross-validation RMSE and validation MAE. On the validation set, RMSE increased and R² fell slightly. Specify the metric and evaluation set when presenting the conclusion.