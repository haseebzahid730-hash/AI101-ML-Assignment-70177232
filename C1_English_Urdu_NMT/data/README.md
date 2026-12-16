# Task C1 Dataset: OPUS-100 (English–Urdu)

- **Source:** Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** B. Zhang, P. Williams, I. Titov, and R. Sennrich, "Improving massively multilingual neural machine translation and zero-shot translation," *ACL*, 2020.

## How to Download / Load
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
Raw dataset caches and model checkpoints must not be committed to GitHub.
