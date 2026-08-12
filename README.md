# Loan Approval Prediction

A machine learning project that predicts whether a bank loan application will be **approved** or **rejected**, based on the applicant's personal and financial information.

## Problem Statement

Banks manually review loan applications, which is slow and prone to inconsistent decisions. This project builds a supervised classification model that predicts loan approval outcomes automatically, helping to:

- Reduce manual verification effort
- Minimize the risk of approving high-risk applicants
- Improve turnaround time and customer experience

## Dataset

- **Records:** 4,269 loan applications
- **Target variable:** `loan_status` (Approved / Rejected)
- **Type:** Supervised learning, binary classification

| Feature | Description |
|---|---|
| `no_of_dependents` | Number of dependents the applicant has |
| `education` | Graduate / Not Graduate |
| `self_employed` | Whether the applicant is self-employed |
| `income_annum` | Annual income of the applicant |
| `loan_amount` | Loan amount requested |
| `loan_term_years` | Loan repayment period (years) |
| `cibil_score` | Credit score indicating creditworthiness |
| `residential_assets_value` | Value of residential assets |
| `commercial_assets_value` | Value of commercial assets |
| `luxury_assets_value` | Value of luxury assets |
| `bank_balance` | Bank balance / financial assets |
| `loan_status` | Target — Approved or Rejected |

## Project Workflow

1. **Business Understanding** – defined the problem, objectives, and ML framing
2. **Data Understanding** – explored shape, types, and summary statistics
3. **Data Cleaning** – checked for duplicates and missing values (none found), standardized column names
4. **Exploratory Data Analysis (EDA)** – univariate, bivariate, and multivariate analysis with visualizations
5. **Feature Engineering** – label encoding for categorical features, standard scaling for numerical features
6. **Data Splitting** – 80/20 train-test split (`random_state=42`)
7. **Model Building** – trained and compared six classification algorithms
8. **Hyperparameter Tuning** – optimized the Random Forest model using `GridSearchCV` and `RandomizedSearchCV`
9. **Feature Importance** – identified the key drivers of loan approval
10. **Conclusion & Recommendations** – summarized findings and business recommendations

## Models Compared

| Model | Test Accuracy |
|---|---|
| **XGBoost** | 97.78% |
| **Random Forest** | 97.54% |
| **Decision Tree** | 97.42% |
| **AdaBoost** | 96.25% |
| **SVM (RBF kernel)** | 62.76% |
| **KNN (k=5)** | 57.38% |

### Hyperparameter Tuning Results

| Method | Best Result | Best Parameters |
|---|---|---|
| GridSearchCV | 97.80% (CV score) | `n_estimators=50, max_depth=15, min_samples_split=2` |
| **RandomizedSearchCV** | **98.01% (test accuracy)** | `n_estimators=150, max_depth=15, min_samples_split=5, min_samples_leaf=1` |

The Random Forest tuned with `RandomizedSearchCV` produced the best overall result and was saved as the final model.

## Key Insights

- **CIBIL score is the single strongest predictor** of loan approval, accounting for over 80% of feature importance in the Random Forest model
- Applicants with a CIBIL score above ~600 have a much higher chance of approval
- Annual income has a very strong correlation with loan amount, luxury assets, and bank balance
- Self-employment status has little effect on approval outcome
- Graduates show a slightly higher approval rate than non-graduates
- No significant outliers were found in income or loan amount

## Recommendations

1. Use CIBIL score as the primary screening criterion
2. Use annual income as a secondary eligibility filter
3. Give some weighting to applicants with strong asset holdings
4. Favor applicants who maintain a healthy bank balance

## Tech Stack

- **Language:** Python
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, joblib
- **Environment:** Jupyter Notebook

## Repository Structure

```
├── Loan_Approval_Dataset_project.ipynb   # Full analysis and model notebook
├── Loan_model.pk1                        # Saved best-performing model (Random Forest)
├── Loan_Approval_Prediction.pptx         # Project presentation
├── PROJECT_SUMMARY.md                    # One-page project summary
└── README.md                             # Project documentation
```

## How to Run

1. Clone the repository
   ```bash
   git clone <repository-url>
   cd loan-approval-prediction
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib
   ```
3. Open and run the notebook
   ```bash
   jupyter notebook Loan_Approval_Dataset_project.ipynb
   ```

## Author

Feel free to connect for feedback or collaboration.
