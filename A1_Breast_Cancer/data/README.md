# Task A1 Dataset: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17) / `sklearn.datasets.load_breast_cancer()`
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation:** W. Street, W. Wolberg, and O. Mangasarian, "Nuclear feature extraction for breast tumor diagnosis," *IS&T/SPIE International Symposium on Electronic Imaging*, 1993.
- **License:** CC BY 4.0

## How to Download / Load
No manual download is required. The notebook loads the dataset directly via scikit-learn (`load_breast_cancer(as_frame=True)`) or `ucimlrepo.fetch_ucirepo(id=17)`:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
