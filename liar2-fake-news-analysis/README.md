# LIAR2 Fake News Classification & Truthfulness Prediction

🎓 **Academic project** – Introduction to Data Science, Reichman University

Can a political statement's text and metadata predict whether it's misleading? This project uses the [LIAR2 dataset](https://huggingface.co/datasets/chengxuphd/liar2) of fact-checked political statements.

**Walkthrough video and saved models:** [huggingface.co/datasets/nadavsaar/liar2-fake-news-analysis](https://huggingface.co/datasets/nadavsaar/liar2-fake-news-analysis)

## What I did

- **Cleaning:** missing values, duplicates, binary labels, a statement-length feature, IQR outlier check
- **EDA:** fake-statement rates by subject, context/platform, location and speaker type
- **Features:** speaker history counts, encoded metadata, TF-IDF text features, and a K-Means text-cluster feature (visualized with PCA)
- **Two modeling tasks:**
  - **Regression:** predict a 0–5 truthfulness score
  - **Classification:** FAKE vs. REAL (the ambiguous "half-true" label removed)

## Results

| Regression | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression (baseline) | 1.275 | 1.525 | 0.028 |
| Ridge Regression | 1.275 | 1.543 | 0.004 |
| **Random Forest Regressor** | **1.047** | **1.380** | **0.204** |

| Classification | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.570 | 0.604 | 0.713 | 0.654 |
| Naive Bayes | 0.559 | 0.578 | 0.841 | 0.685 |
| **Random Forest Classifier** | **0.664** | **0.675** | **0.791** | **0.729** |

Random Forest did best on both tasks. Online contexts (headlines, Instagram, blogs, Facebook) were more associated with fake statements, and combining features revealed stronger patterns than any single feature.

## Files

- `liar2_fake_news_analysis.ipynb`: the full notebook
- `_hf_README.md`: the original detailed write-up from Hugging Face

## Tech

Python · pandas · scikit-learn (TF-IDF, K-Means, PCA, Random Forest, Logistic Regression, Naive Bayes) · matplotlib/seaborn
