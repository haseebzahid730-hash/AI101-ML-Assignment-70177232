# Task B1 Dataset: Real or Fake Job Postings (EMSCAD)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Citation:** S. Vidros, C. Kolias, G. Kambourakis, and L. Akoglu, "Automatic detection of online recruitment frauds: Characteristics, methods, and a public dataset," *Future Internet*, vol. 9, no. 1, 2017.
- **License:** CC0: Public Domain (see Kaggle dataset page)

## How to Download
Using the Kaggle CLI (with `~/.kaggle/kaggle.json` configured):
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```
Or via `kagglehub`:
```python
import kagglehub
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
```
Do not commit `fake_job_postings.csv` to GitHub.
