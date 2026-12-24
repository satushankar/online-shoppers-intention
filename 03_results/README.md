# 03_results: what the models scored

Copied from the notebook outputs. Test set = 2,441 sessions.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Dummy (always "no") | 0.844 | 0.000 | 0.000 | 0.000 | 0.500 |
| Logistic Regression | 0.846 | 0.505 | 0.796 | 0.618 | 0.910 |
| Random Forest | 0.873 | 0.563 | 0.827 | 0.670 | 0.929 |

| Threshold | Precision | Recall | Sessions flagged |
|---|---|---|---|
| 0.3 | 0.41 | 0.94 | 874 |
| 0.5 | 0.56 | 0.83 | 561 |
| 0.7 | 0.70 | 0.63 | 344 |

Without `PageValues` the Random Forest ROC-AUC drops from 0.929 to 0.785.

## Figures
| File | Shows |
|---|---|
| [quick_charts.png](figures/quick_charts.png) | buy rate by month and visitor type, PageValues |
| [confusion_matrix.png](figures/confusion_matrix.png) | Random Forest right and wrong guesses |
| [feature_importance.png](figures/feature_importance.png) | top 10 columns for the Random Forest |
