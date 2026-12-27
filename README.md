# codeAlpha_DiseasePrediction
Machine learning project for disease prediction built as part of the CodeAlpha internship, including data preprocessing, model training, and evaluation.
# Disease Prediction from Medical Data

Machine Learning internship task (CodeAlpha, Task 4).

## Objective
Predict whether a tumor is malignant or benign using patient medical data.

## Dataset
Breast Cancer Wisconsin dataset (UCI ML Repository, via scikit-learn).

## Models Used
- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

## Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.974 | 0.972 | 0.986 | 0.979 | 0.997 |
| Random Forest | 0.965 | 0.959 | 0.986 | 0.972 | 0.995 |
| SVM | 0.982 | 0.973 | 1.0 | 0.986 | 0.997 |

SVM performed best, with the highest accuracy and a recall of 1.0.

## How to Run
Open the notebook in Google Colab and run all cells.

## Tech Stack
Python, scikit-learn
