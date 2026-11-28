# Dataset Access — Task A1: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17) / `scikit-learn` built-in dataset
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Shape:** 569 samples × 30 numeric features (212 malignant, 357 benign)

## How to Load
No manual download is required. The notebook loads the dataset directly via:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer()
```
