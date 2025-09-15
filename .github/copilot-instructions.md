<!-- .github/copilot-instructions.md
     Purpose: concise, actionable guidance for AI coding agents (Copilot / assistants)
     Keep this file short (20-50 lines) and grounded in discoverable patterns.
-->

# Copilot / AI assistant instructions — Metaverse Transaction Anomaly Detection

Quick goal
- Help maintain, reproduce, and extend the ML pipeline that preprocesses the `data/metaverse_transactions_dataset.csv`, trains models (notably Gaussian Naive Bayes), and produces evaluation metrics. The primary working artifact is `notebook/Final_Anamoly_detection_Meta_phyton.ipynb`.

What to read first
- `README.md` — high-level project purpose and pipeline steps (preprocess → SMOTE → PCA → train/evaluate).
- `notebook/Final_Anamoly_detection_Meta_phyton.ipynb` — canonical implementation and runnable cells; use it as the source of truth for code, feature engineering, and parameter choices.

Repository conventions & important files
- Data: `data/metaverse_transactions_dataset.csv` — single CSV used by the notebook. Always operate on a copy when experimenting.
- Notebook: `notebook/Final_Anamoly_detection_Meta_phyton.ipynb` — contains end-to-end code (preprocessing, SMOTE, PCA, model training). Prefer refactoring reusable parts from notebook into small `.py` modules when implementing automated scripts or tests.
- Report: `metaverse_transaction_anamoly_detection_ML_model_report.pdf` — contains results, charts, and key conclusions; use it to verify metric expectations.

Environment & run commands (discoverable from repo content)
- This is a Python project. A minimal environment should include: `python` (3.8+), `pandas`, `numpy`, `scikit-learn`, `imbalanced-learn`, `matplotlib`, `seaborn`. Create a `venv` and install these with `pip`.
  Example (PowerShell):
  ```powershell
  python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn
  ```

Project-specific patterns and notes for code edits
- The notebook performs preprocessing in-place and uses PCA to reduce dimensionality to ~91% variance. Preserve the notebook's ordering: load → clean → encode → scale → SMOTE → PCA → train/eval.
- Categorical encoding: the notebook uses one-hot encoding. When refactoring, encapsulate encoders so train and inference reuse the same fitted objects.
- Class imbalance handled with SMOTE from `imbalanced-learn`. Keep random seeds (`random_state`) consistent for reproducibility.
- Models compared include Logistic Regression, Decision Tree, Random Forest, KNN, and Gaussian Naive Bayes. The final choice in the report is GaussianNB for generalization — reference the PDF/README if metrics differ.

Testing and quick checks
- There are no existing unit tests. For quick validation, create a small script that:
  1. Loads the first 100 rows of `data/metaverse_transactions_dataset.csv`.
  2. Runs the notebook's preprocessing pipeline functions (extracted to `.py` files).
  3. Trains a small GaussianNB model and prints accuracy/F1.

Integration points & limitations
- No external services or APIs detected — repo is self-contained with a local CSV and a notebook.
- Large-scale runs (full dataset training) may require more memory/time. For iterative development, sample rows or run PCA with fewer components.

When making PRs / edits
- Keep changes minimal and isolate refactors: prefer adding `scripts/` or `src/` modules and keep the notebook intact unless you port code into those modules.
- Add a short runnable example (script or small test) that reproduces a single, documented notebook cell's output.

If you need clarification
- If code behavior in the notebook differs from README or the PDF results, flag the discrepancy in the PR description and include the notebook cell output that produced the different metric.

Files referenced in this document
- `README.md`
- `notebook/Final_Anamoly_detection_Meta_phyton.ipynb`
- `data/metaverse_transactions_dataset.csv`
- `metaverse_transaction_anamoly_detection_ML_model_report.pdf`

End of instructions
