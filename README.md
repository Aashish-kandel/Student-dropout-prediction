\# Predicting Student Dropout and Academic Success



CMP6202 Artificial Intelligence and Machine Learning – individual coursework.

Student ID: 241126350, Birmingham City University.



\## What this project does

Predicts whether a student will drop out, stay enrolled or graduate, using three

classifiers (Logistic Regression, Random Forest, XGBoost) with a leak-free

scikit-learn pipeline, hyperparameter tuning, SMOTE and an early-warning model

that uses no 2nd-semester data.



\## Dataset

Predict Students' Dropout and Academic Success – UCI Machine Learning Repository,

licence CC BY 4.0.

Source: https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

File: `data/data.csv` (semicolon-separated).



\## How to run

\*\*Google Colab (recommended)\*\*

1\. Upload this folder to Google Drive as `MyDrive/student-dropout-prediction`.

2\. Open `notebooks/dropout\_analysis.ipynb` in Colab.

3\. Runtime → Run all, and allow Google Drive access when asked.



\*\*Locally\*\*

1\. Install Python 3 (e.g. Anaconda).

2\. `pip install -r requirements.txt`

3\. Open the notebook in Jupyter, skip the first (Google Drive) cell, then run all cells.



The grid search in Section 7 takes about 5–15 minutes.



\## Repository structure

\- `data/` – raw dataset

\- `notebooks/` – analysis notebook

\- `figures/` – charts used in the report

\- `requirements.txt` – Python libraries needed





