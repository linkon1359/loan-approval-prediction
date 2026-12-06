# CreditWise: Loan Approval Prediction

A machine learning project that predicts whether a loan application will be approved from applicant data.

## What I did
- Handled missing values (mean imputation for numeric, most-frequent for categorical)
- Ran EDA: class balance, category counts, income distributions, correlation heatmap
- Encoded categorical features and scaled numeric features
- Engineered features by adding squared Credit Score and DTI Ratio
- Compared four models and selected **Random Forest**, with **90% accuracy** on a held-out test set (200 samples)

## Dataset
[Source and link]. 1,000 applicants, 20 columns, including missing values.
Credit Score and DTI Ratio had the strongest correlation with approval.

## Results (test set)
| Model | Accuracy | Precision |
|---|---|---|
| Logistic Regression | 87.5% | 79.0% |
| KNN | 74.0% | 59.6% |
| Gaussian Naive Bayes | 87.0% | 79.7% |
| Random Forest | 90.0% | [add after running] |

## Tech stack
Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn

## How to run
1. `pip install -r requirements.txt`
2. Open `creditwise.ipynb` in Jupyter Notebook
3. Run all cells from top to bottom

