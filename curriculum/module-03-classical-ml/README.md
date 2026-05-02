# Module 03 — Classical ML (Weeks 5–6)

> **What this module owns:** the part of ML that still wins half of production. sklearn deep, model evaluation done right, calibration, feature engineering at the senior level.

---

## Why This Matters (Even In The LLM Era)

In a typical Saudi tech company today: ~60% of deployed ML systems are tabular / classical. Logistic regression, gradient boosting, random forests — these are still where the money lives.

The "I only do LLMs" engineer hits a ceiling fast. The senior MLE is comfortable across the full stack and reaches for the simplest model that solves the problem.

Classical ML is also the cleanest place to learn evaluation, calibration, and feature engineering — concepts that transfer directly to deep learning later.

---

## Concepts (in learning order)

### 1. The sklearn API at depth
- `fit`, `predict`, `predict_proba`, `score`
- `Pipeline` and `ColumnTransformer`
- `GridSearchCV` and `RandomizedSearchCV`
- Custom estimators by inheriting `BaseEstimator`
- **Depth target:** build a `Pipeline` with categorical encoding + scaling + a model, hyperparameter-tuned with `RandomizedSearchCV`

### 2. Linear models
- Linear regression — closed-form vs gradient descent
- Logistic regression — when the linear assumption holds
- Regularization: L1 (Lasso), L2 (Ridge), Elastic Net
- **Depth target:** explain WHY L1 produces sparse solutions geometrically

### 3. Tree-based models
- Decision trees — splitting criteria (Gini, entropy)
- Random forests — bagging + feature subsampling
- Gradient boosting — XGBoost, LightGBM, CatBoost
- **Depth target:** implement gradient boosting from scratch on a regression task

### 4. Model evaluation done right
- Train/validation/test split — when 80/20 fails
- k-fold cross-validation, stratified k-fold
- Time-series cross-validation (walk-forward)
- Common leakage patterns and how to detect them
- **Depth target:** identify all 5 leakage modes in a deliberately-broken pipeline (write the buggy version yourself)

### 5. Classification metrics beyond accuracy
- Precision, recall, F1, F-beta — when each fits
- ROC curve and AUC — what AUC actually measures
- PR curve — when ROC misleads (imbalanced data)
- Log loss, Brier score — proper scoring rules
- **Depth target:** for a fraud-detection problem (1% positive class), defend the choice between AUC, F1, and recall@k

### 6. Regression metrics
- MAE, MSE, RMSE, R²
- MAPE — its trap (asymmetric, infinite at zero)
- Huber loss — robust regression
- **Depth target:** explain when MAE beats RMSE for a real business problem

### 7. Calibration
- What miscalibrated probabilities cost you (especially in a routing system)
- Reliability diagrams
- Platt scaling, isotonic regression
- Expected Calibration Error (ECE)
- **Depth target:** calibrate a model that outputs `predict_proba`, measure ECE before and after

### 8. Feature engineering at the senior level
- Target encoding (with leakage prevention via cross-fitting)
- Frequency encoding
- Quantile binning, equal-width binning
- Cyclical encoding (sin/cos for time of day, day of year)
- Interaction features and how to discover them with mutual information
- **Depth target:** improve a baseline model's accuracy by ≥ 5% using only feature engineering, no model change

### 9. Class imbalance
- SMOTE and variants — when they help, when they leak
- Class weights — the simpler, often-better alternative
- Undersampling, oversampling, hybrid
- Threshold tuning vs resampling
- **Depth target:** for a 1:99 imbalanced problem, compare 4 strategies and pick the winner

### 10. Ensemble strategies
- Voting classifiers — hard vs soft
- Stacking with proper out-of-fold predictions
- Blending — when to use over stacking
- **Depth target:** stack 3 different model families correctly (no leakage), beat the best single model

---

## Curated Resources

### Primary
**[Hands-On Machine Learning, 3rd ed (Aurélien Géron)](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/)** — Ch 1, 2, 3, 4, 5, 6, 7. The single best book for this module.

### Reference
**[scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)** — the official guide is unusually well-written. Read Sections 1.1, 1.4, 1.10, 1.11, 1.16 (calibration).

### Boosting deep-dive
**[XGBoost paper (Chen 2016)](https://arxiv.org/abs/1603.02754)** — interrogate it, derive the second-order Newton-Raphson update.

### Skip
- "Top 10 ML algorithms" articles — surface-level junk
- Any "ML in Excel" content — you're past it
- Re-reading Andrew Ng's intro course — the time is better spent here

---

## Real Challenges

### Challenge 1 — Tabular competition
- **Task:** pick a real Kaggle tabular competition (Otto, Mercari Price Suggestion, or similar). Build an end-to-end pipeline.
- **Constraints:** sklearn `Pipeline` + proper CV + at least 3 model families compared + final ensemble. Document every choice.
- **Deliverable:** a public repo + Kaggle submission + a write-up explaining why each step beat the previous

### Challenge 2 — Gradient boosting from scratch
- **Task:** implement gradient boosting for regression (no library). Compare against XGBoost on the same dataset.
- **Constraints:** must include regularization (λ on leaf weights), histogram-based splits, early stopping
- **Deliverable:** a single-file library + benchmark + write-up

### Challenge 3 — Calibration in production
- **Task:** take a fine-tuned classifier (any), measure its calibration, fix it.
- **Constraints:** report ECE before and after, plot reliability diagrams, decide between Platt and isotonic with justification
- **Deliverable:** a notebook + a small library that adds calibration to any sklearn classifier

### Challenge 4 — Feature engineering challenge
- **Task:** take a baseline model on Titanic (or House Prices). Without changing the model, improve accuracy by ≥ 5%.
- **Constraints:** every new feature must come with a 1-line justification. No imports of "auto-feature-engineering" libraries.
- **Deliverable:** a notebook with before/after metrics + the feature-engineering reasoning document

### Challenge 5 — Imbalanced learning
- **Task:** on a 1:99 imbalanced classification problem (synthetic ok), compare 4 strategies: class weights, SMOTE, undersampling, threshold tuning.
- **Constraints:** measure on PR curve, not ROC. Use proper CV (stratified k-fold).
- **Deliverable:** a comparative analysis notebook + a recommendation matrix

---

## Microsoft Cert Mapping

This module aligns with **Course 3: Machine Learning with Python** in the Microsoft cert. The Microsoft course is more applied / less theoretical — it's a good companion to the theoretical depth here.

---

## Definition of Done

- [ ] All 10 concepts understood
- [ ] At least 2 Real Challenges completed and pushed
- [ ] One blog post: "5 leakage patterns I found in real ML pipelines"
- [ ] Microsoft Course 3 completed
- [ ] Module 03 row checked off in `progress.md`

---

## Anti-Patterns

- Skipping calibration because "it doesn't change accuracy" — calibration is what makes downstream business decisions trust your model
- Using SMOTE without checking that it didn't leak (it often does inside CV folds)
- Comparing models on accuracy alone with imbalanced data — you'll be wrong every time
- Calling `XGBoost` without understanding what `λ` does — that's a senior interview question
- Skipping this module because "everything is deep learning now" — wrong, and recruiters know it

---

## What This Module Replaces

- The Kaggle imposter syndrome
- The "I just plug in `RandomForestClassifier`" guilt
- The senior interview question on imbalanced learning that you currently freeze on
