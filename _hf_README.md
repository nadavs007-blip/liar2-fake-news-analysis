# LIAR2 Fake News Classification and Truthfulness Prediction

## Project Video

A short walkthrough video explaining the project is available in this repository:

[Watch the project video](./project_walkthrough.mp4)


## Project Overview

This project uses the LIAR2 dataset to analyze and predict the truthfulness of political statements.

The main goal is to explore whether statement text and metadata can help predict whether a statement is misleading or truthful.

The project includes:
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Regression models
- Clustering
- Classification models
- Model evaluation
- Final model saving

Dataset used: [LIAR2 on Hugging Face](https://huggingface.co/datasets/chengxuphd/liar2)

---

## Dataset Description

The LIAR2 dataset contains fact-checked political statements with labels representing different levels of truthfulness.

The original labels include:
- false
- half-true
- mostly-true
- barely-true
- true
- pants-fire

The dataset also includes metadata such as:
- statement text
- subject
- speaker
- speaker description
- state/location
- context
- previous speaker truthfulness counts
- justification

---

## Project Goals

This project has two main machine learning goals:

### 1. Regression

Predict a numeric truthfulness score from 0 to 5.

A lower score means the statement is more fake, and a higher score means the statement is more truthful.

### 2. Classification

Predict whether a statement is:

- FAKE
- REAL

For classification, the half-true category was removed because it is ambiguous.

---

## Data Cleaning and Preprocessing

The cleaning process included:

- Checking missing values
- Filling missing metadata values with `"Unknown"`
- Removing duplicate statements
- Creating binary labels for classification
- Creating a statement length feature
- Checking outliers using the IQR method

Outliers were not removed because they appeared to be valid examples, such as long statements or frequent speakers, rather than corrupted data.

---

## Exploratory Data Analysis

The EDA focused on understanding which features may help predict truthfulness.

Main EDA questions:

1. Do FAKE statements tend to be longer than REAL statements?
2. Which subjects have the highest percentage of FAKE statements?
3. Are certain contexts or platforms associated with higher FAKE percentages?
4. Do some states or locations have higher FAKE percentages?
5. Are certain speaker types associated with higher FAKE percentages?
6. Do combinations of location and context reveal stronger patterns?

Main findings:
- Statement length alone does not strongly separate REAL and FAKE statements.
- Some subjects have much higher FAKE percentages.
- Online contexts such as headlines, Instagram, blogs, and Facebook were more associated with FAKE labels.
- Location and speaker type showed some signal, but should be interpreted carefully.
- Combining features revealed stronger patterns than looking at single features alone.

---

## Feature Engineering

Several types of features were created:

### Numeric Features
- statement length
- true counts
- mostly true counts
- half true counts
- mostly false counts
- false counts
- pants on fire counts

### Metadata Features
Metadata columns were cleaned and encoded:
- state/location
- primary subject
- context category
- speaker type

### Text Features
The statement text was converted into numeric features using TF-IDF.

### Clustering Feature
KMeans clustering was applied to TF-IDF text features.

The cluster label was added as a new feature for the models.

PCA was also used to visualize the text clusters in two dimensions.

---

## Regression Models

The regression task predicted an ordered truthfulness score from 0 to 5.

Models tested:
- Baseline Linear Regression
- Improved Linear Regression
- Ridge Regression
- Random Forest Regressor

### Regression Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Baseline Linear Regression | 1.275 | 1.525 | 0.028 |
| Improved Linear Regression | 1.278 | 1.547 | -0.001 |
| Ridge Regression | 1.275 | 1.543 | 0.004 |
| Random Forest Regressor | 1.047 | 1.380 | 0.204 |

The Random Forest Regressor performed best.

This suggests that predicting exact truthfulness level is difficult, but non-linear models can capture more useful patterns than linear models.

---

## Classification Models

The classification task predicted whether a statement was FAKE or REAL.

Models tested:
- Logistic Regression
- Naive Bayes
- Random Forest Classifier

### Classification Results

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.570 | 0.604 | 0.713 | 0.654 |
| Naive Bayes | 0.559 | 0.578 | 0.841 | 0.685 |
| Random Forest Classifier | 0.664 | 0.675 | 0.791 | 0.729 |

The Random Forest Classifier performed best overall.

It had the highest accuracy and F1-score, making it the final selected classification model.

---

## Final Model

The final selected classification model was:

```text
Random Forest Classifier