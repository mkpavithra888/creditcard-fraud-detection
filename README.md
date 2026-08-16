\# Credit Card Fraud Detection - Pavithra's Contribution



\## Project



Fraud Detection with Full Data Validation Gate



\## Contribution



This repository contains Pavithra's machine learning contribution to the

Credit Card Fraud Detection MLOps project.



The implemented components are:



\- Baseline Logistic Regression

\- Class-weighted Logistic Regression

\- SMOTE-based Logistic Regression

\- Optuna hyperparameter optimization

\- MLflow experiment tracking and comparison



\## Dataset



Credit Card Fraud Detection dataset from Kaggle.



The dataset contains approximately 285,000 transactions and has a highly

imbalanced fraud class.



\## Models



\### Baseline Model



A Logistic Regression model trained without explicit class imbalance

handling.



\### Class Weighting



Logistic Regression using balanced class weights to give greater importance

to the minority fraud class.



\### SMOTE



Synthetic Minority Over-sampling Technique applied to the training data

to address class imbalance.



\### Optuna



Optuna was used for hyperparameter optimization of the Logistic Regression

model.



\## Model Comparison



| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |

|---|---:|---:|---:|---:|---:|---:|

| Optuna Optimized | 0.999175 | 0.831169 | 0.653061 | 0.731429 | 0.957252 | 0.742816 |

| Baseline | 0.999140 | 0.826667 | 0.632653 | 0.716763 | 0.960549 | 0.741382 |

| Class Weighted | 0.975528 | 0.060976 | 0.918367 | 0.114358 | 0.972083 | 0.718971 |

| SMOTE | 0.986798 | 0.106024 | 0.897959 | 0.189655 | 0.969722 | 0.716621 |



\## Best Model



The Optuna-optimized model achieved the highest PR-AUC among the evaluated

models at 0.742816.



It also achieved a precision of 0.831169 and F1-score of 0.731429.



The class-weighted model achieved the highest recall at 0.918367.



\## MLflow



MLflow was used to track and compare the experiments for:



1\. Baseline

2\. Class Weighted

3\. SMOTE

4\. Optuna Optimized



\## Repository Contents



```text

pavithra-fraud-detection/

│

├── models/

│   ├── fraud\_detection\_model.pkl

│   └── fraud\_detection\_scaler.pkl

│

├── notebook/

│   └── fraud\_detection\_modeling.ipynb

│

├── results/

│   └── model\_comparison.csv

│

└── README.md

