# Credit Card Fraud Detection

Evaluation & Comparative Analysis of 9 Machine Learning Models

---

## 1. Performance Comparison Matrix

| Model | Accuracy (%) | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) |
|---|---|---|---|---|
| Random Forest | 99.956% | 0.97 | 0.77 | **0.86** |
| K-Nearest Neighbors (KNN) | 99.953% | 0.94 | 0.78 | **0.85** |
| Support Vector Machine (SVM) | 99.932% | 0.97 | 0.62 | **0.76** |
| Decision Tree | 99.905% | 0.70 | 0.80 | **0.74** |
| Logistic Regression | 99.895% | 0.83 | 0.49 | **0.62** |
| Linear Regression | 99.888% | N/A | N/A | N/A |
| Ridge Regression | 99.888% | N/A | N/A | N/A |
| Lasso Regression | 99.875% | N/A | N/A | N/A |
| Gaussian Naive Bayes | 99.301% | 0.63 | 0.15 | **0.24** |

---

## 2. Analysis: Performance Driver & Variation Breakdown

### Core Finding 1 — The Class Imbalance Paradox (Why Accuracy is Misleading)

All 9 models exhibit high accuracy ranging from **99.3% to 99.95%**. This occurs because the dataset is overwhelmingly imbalanced, containing **56,864 normal transactions** and only **98 fraudulent instances** in the test set.

A baseline model that naïvely classifies every single transaction as normal would automatically achieve a baseline accuracy of **99.82%**. Consequently, standard accuracy is an uninformative metric; model efficacy must be evaluated on minority class (Class 1) metrics — specifically **F1-Score, Recall, and Precision**.

---

### High Performers 2 — High-Performing Models (Random Forest, KNN, SVM)

- **Random Forest (F1: 0.86) & KNN (F1: 0.85):** Random Forest effectively captures complex, non-linear interactions across feature dimensions without over-fitting. KNN excels because standard scaling was applied (`StandardScaler`), properly aligning spatial metrics so minority fraud instances form distinct local clusters.

- **Support Vector Machine (F1: 0.76):** SVM achieved very high Precision (0.97) but lower Recall (0.62). This indicates it rarely generates false alarms on normal transactions, but misses a higher proportion of actual fraud cases.

---

### Low Performers 3 — Low-Performing Models (Gaussian Naive Bayes & Linear Methods)

- **Gaussian Naive Bayes (F1: 0.24, Recall: 0.15):** Yielded the lowest performance across minority class metrics. Naive Bayes operates on the strict assumption that all features are conditionally independent given the class label. In fraud detection datasets with correlated features or non-Gaussian distributions, this assumption fails, causing high false positive and negative rates.

- **Linear, Ridge, & Lasso Regression:** Using continuous linear regression algorithms with an arbitrary threshold cutoff (*y ≥ 0.5*) forces a linear decision boundary on a complex non-linear classification problem, leading to poor boundary fitting for rare positive instances.
