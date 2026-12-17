# AI-101 Machine Learning Assignment — Three Data Modalities

**The University of Lahore** | Department of Intelligent Systems | **AI-101: Introduction to Artificial Intelligence (Fall 2026)**  
**Instructor:** Dr. Muhammad Awais

| Field | Details |
| :--- | :--- |
| **Student Name** | Muhammad Haseeb Zahid |
| **Roll No. / SAP ID** | 70177232 |
| **Section** | A |
| **GitHub Repository** | `https://github.com/haseebzahid730-hash/AI101-ML-Assignment-70177232` |
| **Random Seed** | `42` (all notebooks) |

---

## Graded Tasks & Bonus Tasks

Per assignment guidelines, three primary graded tasks (one per pool) are designated below, alongside the remaining six bonus tasks:

| Pool | Task ID | Role | Title | Dataset | Notebook | 2-Page Report PDF | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A (Numerical)** | `A2` | **Graded** | Concrete Compressive Strength | UCI Concrete (ID 165) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177232_A2_Report.pdf](A2_Concrete_Strength/report/70177232_A2_Report.pdf) | Executed & Verified |
| **B (Num + Text)** | `B1` | **Graded** | Fraudulent Job Postings | EMSCAD (Kaggle) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177232_B1_Report.pdf](B1_Fake_Job_Postings/report/70177232_B1_Report.pdf) | Executed & Verified |
| **C (Seq2Seq)** | `C3` | **Graded** | Image Captioning (CNN+LSTM) | Flickr8k (Kaggle) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | Pending Colab T4 Run | Notebook + EDA Ready (GPU Needed) |
| **A (Numerical)** | `A1` | Bonus | Breast Cancer Diagnosis | UCI Wisconsin (ID 17) | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177232_A1_Report.pdf](A1_Breast_Cancer/report/70177232_A1_Report.pdf) | Executed & Verified |
| **A (Numerical)** | `A3` | Bonus | Dry Bean Varieties | UCI Dry Bean (ID 602) | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177232_A3_Report.pdf](A3_Dry_Bean/report/70177232_A3_Report.pdf) | Executed & Verified |
| **B (Num + Text)** | `B2` | Bonus | Wine Critic Scores | Wine Reviews 130k (Kaggle) | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177232_B2_Report.pdf](B2_Wine_Reviews/report/70177232_B2_Report.pdf) | Executed & Verified |
| **B (Num + Text)** | `B3` | Bonus | Clothing Review Ratings | Women's Clothing (Kaggle) | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177232_B3_Report.pdf](B3_Clothing_Reviews/report/70177232_B3_Report.pdf) | Executed & Verified |
| **C (Seq2Seq)** | `C1` | Bonus | English → Urdu NMT | OPUS-100 `en-ur` (HF) | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | Pending Colab T4 Run | Notebook Ready (GPU Needed) |
| **C (Seq2Seq)** | `C2` | Bonus | Abstractive News Summarisation | XSum BBC (HF) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | Pending Colab T4 Run | Notebook Ready (GPU Needed) |

---

## Verified Test-Set Results (Executed Notebooks)

| Task | Best Model | Key Test-Set Result |
| :--- | :--- | :--- |
| **A1** | Balanced Logistic Regression / SVM (RBF) | Accuracy `0.9912`, Precision `1.0000`, Recall `0.9762`, F1 `0.9880`, ROC-AUC `0.9977` (LogReg); threshold `0.215` reaches Recall `1.0000` at Precision `0.8571` |
| **A2** | Gradient Boosting (10 engineered features) | MAE `2.8181` MPa, RMSE `4.2508` MPa, $R^2$ `0.9299` (56.6% lower RMSE than raw Linear Regression `9.7965`) |
| **A3** | SVM (RBF, `C=30, gamma=0.05`, `class_weight=None`) | Accuracy `0.9265`, Macro-F1 `0.9368`, Weighted-F1 `0.9265`; 8 PCA components retain `100.0%` of best macro-F1 |
| **B1** | Calibrated Linear SVM (`C=1.0`, thr `0.44`) | Fraud Precision `0.9052`, Recall `0.8077`, F1 `0.8537`, PR-AUC `0.9413`, ROC-AUC `0.9914` (Combined beats Text-only `0.9189` and Structured-only `0.4106` PR-AUC) |
| **B2** | Ridge Regression (`alpha=2.0`, deduped 119,955 reviews) | MAE `1.1632`, RMSE `1.4864`, $R^2$ `0.7695` (vs. Metadata-only Ridge $R^2$ `0.5438` and Text-only Ridge $R^2$ `0.7027`) |
| **B3** | Balanced Logistic Regression | 5-class Macro-F1 `0.4903`, Accuracy `0.6338`, Ordinal MAE `0.4530`; 3-class re-framing: Accuracy `0.8166`, Macro-F1 `0.6499` |

---

## Repository Structure

```text
AI101-ML-Assignment-70177232/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/        (A1_notebook.ipynb, figures/, data/README.md, report/70177232_A1_Report.pdf, report/source/A1_Report.tex)
├── A2_Concrete_Strength/    (A2_notebook.ipynb, figures/, data/README.md, report/70177232_A2_Report.pdf, report/source/A2_Report.tex)
├── A3_Dry_Bean/             (A3_notebook.ipynb, figures/, data/README.md, report/70177232_A3_Report.pdf, report/source/A3_Report.tex)
├── B1_Fake_Job_Postings/    (B1_notebook.ipynb, figures/, data/README.md, report/70177232_B1_Report.pdf, report/source/B1_Report.tex)
├── B2_Wine_Reviews/         (B2_notebook.ipynb, figures/, data/README.md, report/70177232_B2_Report.pdf, report/source/B2_Report.tex)
├── B3_Clothing_Reviews/     (B3_notebook.ipynb, figures/, data/README.md, report/70177232_B3_Report.pdf, report/source/B3_Report.tex)
├── C1_English_Urdu_NMT/     (C1_notebook.ipynb, figures/, data/README.md, report/source/)
├── C2_News_Summarisation/   (C2_notebook.ipynb, figures/, data/README.md, report/source/)
└── C3_Image_Captioning/     (C3_notebook.ipynb, figures/, data/README.md, report/source/)
```

---

## How to Run

1. Create a Python 3.11 environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. See each task folder's `data/README.md` for dataset access (`ucimlrepo` for Pool A, `kagglehub` for Pool B & `C3`, Hugging Face `datasets` for `C1` & `C2`).
3. For Pool C deep sequence-to-sequence tasks (`C1`, `C2`, `C3`), open the `.ipynb` notebooks in **Google Colab** (`Runtime -> Change runtime type -> T4 GPU`) and run all cells top-to-bottom (`Runtime -> Run all`).
4. Datasets and large model checkpoints (`> 50 MB`) are excluded via `.gitignore`.

## AI Use Disclosure
See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and the AI Use Disclosure section at the end of every report.
