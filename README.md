# Water quality prediction

How does pruning affect decision tree complexity and prediction error? Start with the [research report](reports/decision_tree_pruning.pdf) for the findings or open notebook 03 to explore the curves.

## Run locally

Unzip the project, open a terminal in the folder containing this README and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open each notebook with a fresh kernel. The notebooks are independent and expect the working directory to be `notebooks/`. They read [water_potability.csv](data/water_potability.csv). Graphviz's optional `dot` executable enables an extra PNG export in notebook 02.

## Notebook guide

| Notebook | Original | Purpose |
| --- | --- | --- |
| [01](notebooks/01_explore_water_quality.ipynb) | Data Analysis.ipynb | Inspect class counts, distributions, outliers and correlations. |
| [02](notebooks/02_visualize_cart_trees.ipynb) | Water.ipynb | Plot CART trees, export rules and inspect feature importance using a 25% test split. |
| [03](notebooks/03_compare_pruning_strategies.ipynb) | Untitled.ipynb | Compare tree depth and pruning strength using five-fold validation on the training portion of an 80/20 split. |
| [04](notebooks/04_bayesian_tree_tuning.ipynb) | ML Code.ipynb | Explore joint hyperparameter tuning and model evaluation on an 80/20 split. |

The [original rules](outputs/cart_tree_rules.txt) are preserved separately. Notebook 02 writes fresh exports to its working directory.

## Reproducing saved results

The saved notebook outputs come from the original submission. Two existing issues affect a clean run.

- Notebook 03 produces the plots, then the final summary requests a missing `Variance` column. The tables store `Validation SD`, which measures standard deviation.
- Notebook 04 references an undefined `tree` in `BayesSearchCV`. The intended estimator needs to be confirmed before reproducing the tuning results.

The original experiment settings and calculations are preserved. Notebook 02 selects a pruning parameter using test accuracy. Notebooks 03 and 04 compute imputation medians before splitting the data. Keep these limitations in mind when interpreting the scores.
