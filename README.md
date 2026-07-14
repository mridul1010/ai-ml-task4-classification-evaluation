# AI/ML Task 4 – Classification Models, Evaluation Metrics & Handling Imbalanced Data

Binary classification system built on the Breast Cancer Wisconsin dataset (scikit-learn), covering model training, evaluation beyond accuracy, and class imbalance handling.

## Contents
- `AI_ML_Task4_Classification_Evaluation.ipynb` — full notebook (data prep, Logistic Regression, Decision Tree, confusion matrix, ROC-AUC, class weighting)
- `AI_ML_Task4_Report.pdf` — 3-page write-up: metric selection, imbalance handling, final model decision
- `confusion_matrix.png`, `roc_curve.png`, `roc_comparison.png` — result plots

## Models Compared
| Model | Accuracy | Malignant Recall | AUC |
|---|---|---|---|
| Logistic Regression (baseline) | 0.98 | 0.98 | 0.997 |
| Logistic Regression (balanced) | 0.96 | 0.98 | ~0.997 |
| Decision Tree | 0.91 | 0.93 | lower |
