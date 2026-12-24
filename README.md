<p align="center">
  <img src="_assets/banner.svg" alt="Online Shoppers Intention: Random Forest, ROC-AUC 0.929" width="100%">
</p>

# Online Shoppers Purchase Intention

Will this website visit end in a purchase? From the session data alone (pages visited, time spent, bounce and exit rates, month, visitor type) I predict which visitors will buy. Only 15.5% of visits end in a purchase, so the main lesson of this project is how to handle imbalanced classes and why accuracy can lie.

**Open the notebook:** [02_notebooks/shoppers_intention.ipynb](02_notebooks/shoppers_intention.ipynb)

## How it works

```mermaid
flowchart LR
    A[12,330 sessions] --> B[Drop duplicates<br/>stratified split]
    B --> C[Scale numbers<br/>one-hot categories]
    C --> D[Logistic Regression]
    C --> E[Random Forest]
    D --> F[Precision, recall,<br/>F1, ROC-AUC]
    E --> F
    F --> G[Pick the threshold]
```

## First look at the data

<p align="center">
  <img src="03_results/figures/quick_charts.png" alt="Buy rate by month and visitor type, and PageValues for buyers vs non-buyers" width="100%">
</p>

November has the highest buy rate. Buyers have a much higher `PageValues` than non-buyers.

## Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Dummy (always "no") | 0.844 | 0.000 | 0.000 | 0.000 | 0.500 |
| Logistic Regression | 0.846 | 0.505 | 0.796 | 0.618 | 0.910 |
| **Random Forest** | **0.873** | **0.563** | **0.827** | **0.670** | **0.929** |

**The accuracy trap:** a dummy model that always says "no buy" gets 84.4% accuracy and finds zero buyers. That is why I compare models on recall, F1 and ROC-AUC instead.

<p align="center">
  <img src="03_results/figures/confusion_matrix.png" alt="Random Forest confusion matrix" width="380">
  <img src="03_results/figures/feature_importance.png" alt="Random Forest top 10 features" width="440">
</p>

**The threshold is a business choice.** At 0.3 the model finds 94% of buyers but flags 874 visits. At 0.7 it is right 70% of the time but finds only 63% of buyers.

**Leakage check:** `PageValues` carries most of the signal. Without it, ROC-AUC drops from 0.929 to 0.785.

All numbers: [03_results/README.md](03_results/README.md)

## Project structure

```
online-shoppers-intention/
├── 01_data/          raw sessions (downloaded by the notebook, not in git)
├── 02_notebooks/     the notebook, step by step
├── 03_results/       scores and figures
├── _assets/          README banner
└── requirements.txt
```

The numbers show the order: data, then the notebook, then the results. Each folder has its own README with its inputs, steps, outputs and a check.

## Run it

```bash
git clone https://github.com/satushankar/online-shoppers-intention.git
cd online-shoppers-intention
pip install -r requirements.txt
jupyter notebook 02_notebooks/shoppers_intention.ipynb
```

The first cell downloads the data.

## Data

[Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset), UCI Machine Learning Repository, CC BY 4.0. Sakar et al., 2019.

## My ML projects

1. [Sentiment Analysis](https://github.com/satushankar/sentiment-analysis): text, supervised
2. **Online Shoppers Intention** (this one): tabular, supervised, imbalanced classes
3. [Customer Segmentation](https://github.com/satushankar/customer-segmentation): unsupervised, K-Means
4. [Digit Recognition](https://github.com/satushankar/digit-recognition): computer vision, deep learning, CNN
