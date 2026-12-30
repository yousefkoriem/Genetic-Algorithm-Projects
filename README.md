# Genetic Algorithm Optimization Suite

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10+-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Genetic_Algorithms-Evolutionary_Optimization-4f46e5?style=for-the-badge" alt="Genetic Algorithms" />
  <img src="https://img.shields.io/badge/scikit--learn-RandomForest-f7931e?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-f37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

Controlled experiments applying **Genetic Algorithms (GAs)** to two core machine learning optimization tasks on the **UCI Wisconsin Breast Cancer Diagnostic** dataset (`data/breast+cancer+wisconsin+diagnostic/`), benchmarked against standard baselines with leakage-free preprocessing.

## Notebooks

| Notebook | Task | Baseline vs. GA |
| :--- | :--- | :--- |
| [`notebooks/feature-selection.ipynb`](https://github.com/yousefkoriem/Genetic-Algorithm-Projects/blob/master/notebooks/feature-selection.ipynb) | **Feature Selection** | **Lasso (L1 regularization)** vs. **Genetic Algorithm (0/1 Knapsack)** for `RandomForestClassifier` after stratified splitting, standardization, and iterative correlation pruning. |
| [`notebooks/hyper-parameters.ipynb`](https://github.com/yousefkoriem/Genetic-Algorithm-Projects/blob/master/notebooks/hyper-parameters.ipynb) | **Hyperparameter Tuning** | **`RandomizedSearchCV`** vs. **Genetic Algorithm** for tuning `RandomForestClassifier` hyperparameters (correlation pruned to `\|r\| ≤ 0.70`). |

## Repository Structure

```text
Genetic-Algorithm-Projects/
├── data/                         # Wisconsin Breast Cancer Diagnostic dataset (wdbc.data)
├── notebooks/
│   ├── feature-selection.ipynb   # Lasso vs. GA (0/1 Knapsack) feature selection
│   └── hyper-parameters.ipynb    # RandomizedSearchCV vs. GA hyperparameter tuning
├── main.py                       # Project entry script
├── pyproject.toml                # uv dependency specification
└── uv.lock                       # Locked environment
```

## Setup & Usage

```bash
# Install dependencies (uv recommended)
uv sync

# Launch Jupyter Lab
uv run jupyter lab
```
