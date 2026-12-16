# Task C2 Dataset: XSum (Extreme Summarisation)

- **Source:** Hugging Face Datasets (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** S. Narayan, S. B. Cohen, and M. Lapata, "Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization," *EMNLP*, 2018.
- **License:** MIT / BBC research terms (see dataset card)

## How to Download / Load
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
Raw dataset caches and fine-tuned checkpoints must not be committed to GitHub.
