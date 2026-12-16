# Task B2 Dataset: Wine Reviews (WineEnthusiast)

- **Source:** Kaggle (`zynicide/wine-reviews`), file `winemag-data-130k-v2.csv`
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Citation:** Zack Thoutt, "Wine Reviews (130k wine reviews with variety, location, winery, price, and description)," Kaggle, 2017.
- **License:** CC BY-NC-SA 4.0 (see Kaggle dataset page)

## How to Download
Using the Kaggle CLI (with `~/.kaggle/kaggle.json` configured):
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```
Or via `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("zynicide/wine-reviews")
```
Do not commit `winemag-data-130k-v2.csv` (> 50 MB) to GitHub.
