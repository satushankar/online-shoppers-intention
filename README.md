# Online Shoppers Purchase Intention

Predicting whether a visit to an online shop ends in a purchase, using the session data (pages visited, time spent, bounce and exit rates, month, visitor type and so on).

This is my second ML project. I'm working through common ML projects to learn the full workflow on real data.

## Data

[Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) from the UCI Machine Learning Repository (CC BY 4.0). 12,330 sessions, 17 features, target column `Revenue`. Only about 15.5% of sessions end with a purchase, so the classes are imbalanced.

The notebook downloads the data into `data/` the first time it runs.

## What the notebook does

1. Loads and explores the data (buy rate by month, visitor type, PageValues)
2. Removes duplicate rows and does a stratified train/test split
3. Scales numeric columns and one-hot encodes categorical ones inside a scikit-learn `Pipeline`
4. Compares a dummy baseline, Logistic Regression and Random Forest (both with `class_weight="balanced"`)
5. Evaluates with precision, recall, F1, ROC-AUC and a confusion matrix
6. Looks at how the decision threshold changes precision and recall
7. Checks feature importance and model weights
8. Retrains without `PageValues` as a leakage check
9. Predicts the purchase chance for a new session

## Results (test set)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Dummy (always "no") | 0.844 | 0.000 | 0.000 | 0.000 | 0.500 |
| Logistic Regression | 0.846 | 0.505 | 0.796 | 0.618 | 0.910 |
| Random Forest | 0.873 | 0.563 | 0.827 | 0.670 | 0.929 |

The dummy model gets 84% accuracy without finding a single buyer, which is why accuracy alone is not useful here. Without `PageValues` the Random Forest ROC-AUC drops from 0.929 to 0.785, so that one feature carries a lot of the signal.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook shoppers_intention.ipynb
```
