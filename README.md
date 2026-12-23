# Data Center Power Consumption Prediction

**Course:** MIS444 — Predictive Analytics in Business | **Student ID:** 22204150  
**Dataset:** Data Center Telemetry (`green_ai_datacenter.csv`, 100,000 rows × 35 columns)

---

## Project Files

- [MIS444_project_22204150.ipynb](MIS444_project_22204150.ipynb) — Self-contained Jupyter Notebook (23 cells, 7 charts, 0 errors)
- `green_ai_datacenter.csv` — Data center server, compute, thermal, and facility telemetry (`0.00%` missing, `0.00%` duplicates, 6 post-consumption leakage columns excluded)

## Model Performance (`80/20` Split — `20,000` Test Records)

| Regression Model (5 Selected Features) | Train $R^2$ | Test $R^2$ | MAE (kW) | MAPE | RMSE (kW) |
|---|---:|---:|---:|---:|---:|
| **Neural Network (`MLPRegressor`, Tuned)** | 94.20% | **93.93%** | **7.53** | **7.12%** | **22.23** |
| Neural Network (`MLPRegressor`, Default) | 94.19% | 93.92% | 7.79 | 7.18% | 22.24 |
| Random Forest (Tuned) | 94.69% | 93.86% | 7.70 | 7.23% | 22.36 |
| Decision Tree (Tuned) | 94.29% | 93.78% | 8.08 | 7.46% | 22.50 |
| Random Forest (Default) | 97.96% | 93.43% | 8.04 | 7.44% | 23.12 |
| Linear Regression (Baseline) | 87.29% | 87.20% | 20.88 | 20.38% | 32.28 |
| Decision Tree (Default) | 100.00% | 86.63% | 10.67 | 10.01% | 32.99 |

- **5-Fold Cross-Validation (`Neural Network Tuned`):** $R^2 = 94.18\% \pm 0.57\%$.
- **Companion Classification (`Peak Alert >= 200 kW`):** `Neural Network (MLPClassifier)` achieved **`99.43%` Accuracy** and **`99.71%` ROC-AUC** (compared alongside `Decision Tree Classifier` at `99.40%` and `Logistic Regression` at `99.34%`).
