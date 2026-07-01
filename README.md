# Customer-Churn-Prediction
Name: CHAKIRI SUBRAMANYAM
Company: CODTECH IT SOLUTIONS
ID: CITS5137
Domain: DATA ANALYTICS
Duration: 18th JUNE 2026 to 16th JULY 2026
Mentor: NEELA SANTHOSH KUMAR

## 📊 Project Overview: Customer Churn Prediction

As part of my role at CODTECH IT SOLUTIONS, I completed a customer churn
prediction project on a synthetic telecom-style customer dataset. This
project involved exploratory analysis followed by building and evaluating
machine learning models to predict whether a customer is likely to churn.

### Objective

The primary goal was to identify customers at risk of churning by analyzing
their demographic, contract, billing, and service-usage attributes, and to
build classification models that predict churn with measurable accuracy.

### Steps Taken

**1. Data Generation and Loading:**
- Generated a synthetic dataset of 3,000 customers using `numpy`/`pandas`, including contract type, internet service, tenure, billing details, support history, and churn status.
- Built in realistic churn drivers (month-to-month contracts, lack of tech support/online security, electronic check payments, low tenure, and high support-call volume).

**2. Exploratory Data Analysis:**
- Visualized overall churn distribution.
- Compared churn rates across contract types.
- Examined tenure distribution split by churn status.
- Generated a correlation heatmap of numeric features.

**3. Preprocessing:**
- Label-encoded categorical features (Gender, Contract, InternetService, etc.).
- Split data into train/test sets (75/25, stratified by churn).
- Standardized features for the logistic regression model.

**4. Model Training and Evaluation:**
- Trained a **Logistic Regression** model and a **Random Forest Classifier**.
- Evaluated both with accuracy, precision/recall/F1, ROC-AUC, and confusion matrices.
- Compared ROC curves for both models.
- Extracted feature importance from the Random Forest model.

### Key Insights

- **Contract type** is the strongest predictor of churn — month-to-month customers churn far more than one- or two-year contract holders.
- Customers **without tech support or online security** are significantly more likely to churn.
- **Tenure** is inversely related to churn — newer customers are at higher risk.
- The Random Forest and Logistic Regression models achieved comparable ROC-AUC scores of ~0.72–0.73.
- **Number of support calls** correlates with increased churn likelihood.
- 
- ### Conclusion

This project showed how classification models can convert raw customer
attributes into a practical churn-risk signal. The feature importance
results point toward concrete retention actions — improving support
response, encouraging longer-term contracts, and promoting security/support
add-ons for at-risk segments.
## Output Graphs

### 1. Churn Distribution
<img width="660" height="550" alt="01_churn_distribution" src="https://github.com/user-attachments/assets/a08ff9a1-91bb-4877-9e0d-b476b2cbf5d9" />
### 2. Churn by Contract Type
<img width="880" height="550" alt="02_churn_by_contract" src="https://github.com/user-attachments/assets/a40cf0bc-d187-4fe4-92d0-4859b3345a04" />
### 3. Tenure Distribution by Churn Status
<img width="880" height="550" alt="03_tenure_by_churn" src="https://github.com/user-attachments/assets/3145826f-470e-461d-9d9c-02256c6436c6" />
### 4. Correlation Heatmap (Numeric Features)
<img width="770" height="660" alt="04_correlation_heatmap" src="https://github.com/user-attachments/assets/bb37e9cb-4361-4452-ae14-ffd98a134fbe" />
### 5. Confusion Matrix — Random Forest
<img width="660" height="550" alt="05_confusion_matrix" src="https://github.com/user-attachments/assets/9285d350-5752-422d-8727-98fda3e7bd79" />
### 6. ROC Curve Comparison
<img width="770" height="660" alt="06_roc_curve" src="https://github.com/user-attachments/assets/6984df9d-1622-4117-9aa6-b788c03be586" />
### 7. Feature Importance — Random Forest
<img width="990" height="660" alt="07_feature_importance" src="https://github.com/user-attachments/assets/9312426c-aed4-4d4c-9948-558dfb09fbde" />
## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python generate_data.py
python churn_prediction.py
```






