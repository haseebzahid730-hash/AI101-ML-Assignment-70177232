# Task C3 Dataset: Flickr8k

- **Source:** Kaggle (`adityajn105/flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** M. Hodosh, P. Young, and J. Hockenmaier, "Framing image description as a ranking task: Data, models and evaluation metrics," *JAIR*, vol. 47, pp. 853–899, 2013.

## How to Download
Using the Kaggle CLI (with `~/.kaggle/kaggle.json` configured):
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
Or via `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("adityajn105/flickr8k")
```
Do not commit images (`Images/`) or `captions.txt` (> 50 MB) to GitHub.
