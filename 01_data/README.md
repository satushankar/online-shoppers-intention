# 01_data: raw website sessions

The notebook downloads the dataset here on its first run. The data files are not in git, only this README.

## Source
- [Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset), UCI Machine Learning Repository
- Sakar et al., Neural Computing and Applications, 2019
- Licence: CC BY 4.0

## What lands here
| Path | What it is |
|---|---|
| `shoppers.zip` | the downloaded archive |
| `online_shoppers_intention.csv` | 12,330 sessions, 17 features, target `Revenue` |

Only about 15.5% of the sessions end with a purchase, so the classes are imbalanced.

## Check
The first notebook cell prints `(12330, 18)`.
