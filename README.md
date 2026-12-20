# Fraud Detection: an explainable XGBoost classifier

<p align="center">
  <img src="docs/images/hero.webp" width="100%" alt="Fraud Detection: explainable XGBoost classifier. On a synthetic test set, the tuned model detected 496 of 644 fraudulent transactions against 59 for the baseline, with 11 false positives across 166,072 legitimate test transactions. Artwork from the portfolio, a concept illustration.">
</p>

**Detecting synthetic fraud cases a baseline misses, and showing an analyst why each transaction was flagged.**

MSc Business Analytics team project (module MI6228, Maynooth University) · Python · XGBoost · SHAP · Gradio

**Live dashboard:** [basant-kumarr.github.io/fraud-detections-xgboost](https://basant-kumarr.github.io/fraud-detections-xgboost/) (GitHub Pages, published from `main`)

[**Case study**](https://basant-kumar.netlify.app/fraud-detection.html) · [Portfolio](https://basant-kumar.netlify.app/) · [GitHub profile](https://github.com/basant-kumarr)


---

## The problem

Card fraud is rare: 0.4% of transactions in this synthetic dataset. A model can look accurate while missing most fraud, and a model that flags too much overwhelms investigators with false positives. A fraud operations team needs a model that detects more fraud, keeps false positives low, and can explain each decision. This academic project explores that problem on simulated data; it does not demonstrate performance on real card transactions or any commercial outcome.

## Objective

Build and evaluate a fraud-detection pipeline on a severely imbalanced dataset, compare it with an interpretable baseline, and explain which transaction behaviours separate fraud from legitimate activity.

## My contribution

Team project (Group 6B: Karishma Yadav, Aadhish, Abhinand, Basant Kumar, Sreejith, Varun). My part:

- **Feature engineering:** behavioural features such as spend deviation from the cardholder's average, distance to merchant and a card-not-present proxy.
- **XGBoost tuning:** GridSearchCV and a precision-first decision threshold of 0.7.
- **SHAP analysis:** explaining which features drive predictions.
- **Gradio demo:** an interactive demo of the tuned model (not a production deployment).

Data cleaning, the baseline model and evaluation were shared team work.

## How it works

<p align="center">
  <img src="docs/images/pipeline.webp" width="100%" alt="Pipeline diagram. Transactions, clean and impute, behavioural features, baseline versus XGBoost, GridSearchCV tuning, hold-out evaluation, SHAP analysis, Gradio demo. Feature engineering, tuning, SHAP and the Gradio demo are highlighted as my contribution.">
</p>

1. **Data.** A public synthetic Kaggle credit-card dataset, filtered to UK cities. This is simulated data, not real card-network data. Project materials give different totals for the full dataset, so the total is not stated here until the original notebook is recovered; the hold-out test set below is confirmed by the confusion matrix.
2. **Preparation.** Raw fields cleaned and missing values imputed.
3. **Behavioural features.** `amt_diff_from_avg`, `distance_to_merchant_km`, `CNP_proxy` and time-of-day flags. These describe how a transaction differs from normal behaviour, which keeps the model readable for an analyst.
4. **Models.** A logistic regression baseline and a default XGBoost classifier. The baseline is a standard, interpretable benchmark that XGBoost has to clearly beat.
5. **Tuning.** GridSearchCV over XGBoost hyperparameters, with a 0.7 threshold so that alerts are precise.
6. **Evaluation.** A hold-out test set of 166,716 transactions (644 fraud, 166,072 legitimate).
7. **Explanation.** SHAP shows which features push a prediction towards fraud.

## Results

<p align="center">
  <img src="docs/images/results.webp" width="100%" alt="Results on the synthetic test set. Bars show 59 of 644 fraudulent transactions detected by logistic regression and 496 of 644 by tuned XGBoost. Confusion matrix for tuned XGBoost: 496 true positives, 148 false negatives, 11 false positives, 166,061 true negatives.">
</p>

**From the [live dashboard](https://basant-kumarr.github.io/fraud-detections-xgboost/):** each square is one of the 644 synthetic fraud cases in the test set, green when the model detected it.

<p align="center">
  <img src="docs/images/fraud-dashboard.webp" width="100%" alt="Screenshot of the project dashboard: two grids of 644 squares, one per fraud case in the test set. The logistic regression grid has 59 green squares for detected cases; the tuned XGBoost grid has 496.">
</p>

| On the hold-out set (n = 166,716) | Logistic regression baseline | Tuned XGBoost |
|---|---|---|
| Synthetic fraud cases detected (true positives), of 644 | 59 | **496** |
| Synthetic fraud cases missed (false negatives) | 585 | 148 |
| False positives, of 166,072 legitimate transactions | not published | **11** |

On this synthetic test set, the tuned model detected **437 more** fraud cases than the baseline. The team's presentation also reported an AUC-ROC of 0.999 for the tuned model; that figure is team-reported and has not been checked against an evaluation run.

> **Synthetic data, not real-world fraud.** Every count above refers to labelled fraudulent transactions in a public simulated dataset. The counts compare the two models on that data; they are not detection rates on real card traffic, and they do not represent savings, losses prevented or any other business outcome.

> **Metric reconciliation.** Earlier versions of this README and the dashboard showed a precision, recall and F1 table that does not match the published confusion matrix. The original evaluation run has not been recovered, so no percentage metric is presented as a result; only the confusion-matrix counts above are.

## Explainability

- The three most influential features in the team's SHAP analysis were `amt_diff_from_avg`, `distance_to_merchant_km` and `CNP_proxy`. SHAP values are not published in this repository, so only the rank order is given.

## Technology

| Technology | What it contributes |
|---|---|
| Python, pandas | Data cleaning, imputation and feature engineering |
| scikit-learn | Logistic regression baseline and model evaluation |
| XGBoost | Gradient-boosted classifier that copes well with severe class imbalance |
| GridSearchCV | Systematic hyperparameter search for the tuned model |
| SHAP | Per-feature explanation of model predictions |
| Gradio | Interactive demo: enter transaction details, get a fraud probability |
| HTML, CSS, JavaScript | The dashboard in this repository: hand-built SVG and CSS charts, no chart library |

## Limitations

- Card-not-present and point-of-sale labels are heuristic proxies, not ground truth.
- One static decision threshold; it does not adapt by merchant category or in real time.
- Trained and evaluated on static batch data, with no streaming.
- The dataset is synthetic and lacks demographics and device or browser metadata.
- Not validated on real transactions; no production deployment or commercial outcome is claimed.
- Percentage metrics and the card-not-present fraud rates are withheld until the original notebook is recovered: the reported percentages do not reconcile with the counts, and the reported card-not-present sample sizes do not match the dataset or either split.

## What is in this repository

| File | Contents |
|---|---|
| `index.html` | The project dashboard (single file), published on [GitHub Pages](https://basant-kumarr.github.io/fraud-detections-xgboost/) |
| `docs/images/` | The figures used in this README |

The training notebook and the Gradio app are not published in this repository.

## Possible next steps

- Score transactions in real time behind an API or streaming pipeline.
- Retrain from analyst-confirmed outcomes.
- Add unsupervised anomaly detection for unseen fraud patterns.
- Tune thresholds per merchant category.

---

**Basant Kumar** · MSc Business Analytics, Maynooth University · [Portfolio](https://basant-kumar.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/basantsingh-/) · [GitHub](https://github.com/basant-kumarr)
