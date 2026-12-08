# Prompt Log

## AI tools used
ChatGPT (early project summary and exploration), Gemini and NotebookLM (summaries, first draft of
audit claims), Claude (planning, model choice, code cells, evaluation drafts, governance files).
All outputs were checked against our notebook before use; flaws found are in AI_AUDIT.md.

## Entry 1 - Reconciling the two sets of instructions (Module: planning)
- Author: <Student 1> | Tool: Claude | Date: <date>
- Prompt v1 (sent): the weekly timeline and the Step 1 / Step 2 / AutoML v0.1 texts pasted together, with
  "j'ai l'impression que les 2 consigne se contredise".
- Weakness: no constraint on what to compare; the answer mixed real contradictions with a reorganised plan.
- Prompt v2 (to run): "Here are two documents. List only contradictions you can quote from both, with the
  exact sentence of each. If two items are just redundant, say so. Do not propose a plan, do not invent
  deadlines."
- Verification: <what you checked, e.g. the instructor's brief or an email>.

## Entry 2 - Choosing a model outside the course, backed by a paper (Module: AutoML v0.4)
- Author: <Student 2> | Tool: Claude | Date: <date>
- Prompt v1 (sent): "Peux-tu m'aider à faire la partie 3 ou je doit trouver un une nouvelle methode en s'appuyant sur un
  papier de recherche" + context summary + notebook.
- Weakness: no dataset constraints, no request to flag unverified claims, no definition of "outside the course".

## ENtry 3 - Feature engineering and data leakage prevention (Module: feature engineering)
- Author: Erwan | Tool: ChatGPT | Date: November 2026
- Prompt v1 (sent): "Je dois adapter le preprocessing, les features et le baseline à mon projet LEGO Price Prediction. La target choisie est USD_MSRP."
- Weakness: The requests focused mainly on implementing preprocessing rather than explicitly asking for a feature engineering strategy or a complete data leakage audit.