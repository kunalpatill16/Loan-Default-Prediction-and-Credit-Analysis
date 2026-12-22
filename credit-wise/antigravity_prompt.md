This folder holds CreditWise, a working Flask + scikit-learn loan default project.
Read README.md first, run `python -m ml.train` and `python -m pytest -q`, then improve it.

Keep: the ml/ pipeline (data, train, predict), server-side validation, the "synthetic data" and
"not official CIBIL" notices, and honest test-set metrics (never tune on the test set).

Do one task at a time and show me the result before the next:
1. Add user login and a per-user prediction history stored in SQLite.
2. Add SHAP explanations for the best model.
3. Add probability calibration and a calibration chart in Model Lab.
