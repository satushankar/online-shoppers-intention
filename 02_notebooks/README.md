# 02_notebooks: train and compare the models

One job: predict whether a session ends in a purchase, and compare models fairly.

## Inputs
- `../01_data/online_shoppers_intention.csv` (downloaded by the first cell)

## Steps in [shoppers_intention.ipynb](shoppers_intention.ipynb)
1. Get the data
2. Look at the data, the buy rate and the duplicates
3. Quick charts: buy rate by month and visitor type, PageValues
4. Drop duplicates, stratified train/test split
5. Scale the number columns, one-hot encode the category columns (`ColumnTransformer`)
6. Dummy baseline: the accuracy trap
7. Logistic Regression and Random Forest, both with `class_weight="balanced"`
8. Precision, recall, F1, ROC-AUC and a confusion matrix
9. Choose the decision threshold
10. Feature importance and model weights
11. Leakage check without `PageValues`
12. Predict a new visit

## Outputs
Saved inside the notebook. The charts are also in [`../03_results/figures/`](../03_results/figures/).

## Check
Run all cells from top to bottom. Random Forest ROC-AUC should be `0.929`.
