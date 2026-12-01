# Dataset Instructions — Task A1 (Breast Cancer Wisconsin Diagnostic)

No raw dataset files are committed to this repository in accordance with course submission rules.

## Dataset Details
- **Name:** Breast Cancer Wisconsin (Diagnostic)
- **Source:** UCI Machine Learning Repository (ID: 17)
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Authors:** W. N. Street, W. H. Wolberg, and O. L. Mangasarian (1993)
- **License:** CC BY 4.0
- **Size:** 569 samples × 30 real-valued nuclear features (`212` Malignant, `357` Benign)

## How to Load
The dataset is loaded directly inside `A1_notebook.ipynb` via `scikit-learn`:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```

Alternatively, it can be fetched from UCI using `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo
dataset = fetch_ucirepo(id=17)
X, y = dataset.data.features, dataset.data.targets
```
