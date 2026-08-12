# Project Summary: Loan Approval Prediction

## Objective
Build a machine learning model that predicts whether a bank loan application will be approved or rejected, using applicant demographic, financial, and asset data — reducing manual review effort and improving approval consistency.

## Data
- 4,269 loan applications, 12 predictor features, 1 binary target (`loan_status`)
- No missing values or duplicates found; dataset was clean at the source
- Features covered income, loan details, CIBIL score, and four categories of asset value

## Approach
1. Explored the data through univariate, bivariate, and multivariate analysis
2. Encoded categorical variables and scaled numerical features
3. Split data into 80% training and 20% testing sets
4. Trained six classification models: Logistic Regression, Decision Tree, Random Forest, KNN, SVM, AdaBoost, and XGBoost
5. Tuned the top-performing model (Random Forest) using GridSearchCV and RandomizedSearchCV
6. Evaluated feature importance to identify key business drivers

## Results
- **Best model:** Random Forest tuned with RandomizedSearchCV
- **Test accuracy:** 98.01%
- Tree-based ensemble models (XGBoost, Random Forest, Decision Tree, AdaBoost) all performed strongly (96–98% accuracy), while distance-based models (KNN, SVM) performed poorly on this dataset (57–63% accuracy)

## Key Finding
**CIBIL score is the dominant driver of loan approval**, responsible for over 80% of the model's predictive power — far ahead of income, loan amount, or asset values.

## Business Recommendations
1. Prioritize CIBIL score as the primary loan-screening criterion
2. Use annual income as a secondary eligibility filter
3. Factor in asset holdings and bank balance as supporting signals
4. Automate initial screening with the trained model to speed up decisions, while keeping human review for borderline cases

## Deliverables
- `Loan_Approval_Dataset_project.ipynb` — full analysis and modeling notebook
- `Loan_model.pk1` — saved trained model
- `Loan_Approval_Prediction.pptx` — stakeholder presentation
- `README.md` — full project documentation
