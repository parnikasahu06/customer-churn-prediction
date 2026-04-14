# 📊 Customer Churn Prediction Project

This project analyzes customer churn behavior in a telecom company and builds a machine learning model to predict whether a customer will leave (churn) or stay.

---

## 🎯 Objective
- Identify key factors affecting churn  
- Perform exploratory data analysis (EDA)  
- Build and evaluate prediction models  
- Improve model performance using class imbalance handling  

---

## 📁 Dataset Information
- Customer-level telecom dataset  
- Each row represents one customer  
- Target variable: **Churn (0 = No, 1 = Yes)**  
- Includes both categorical and numerical features  

⚠️ `customerID` is only an identifier and not used for prediction.

---

## 🔍 Exploratory Data Analysis

### 📌 Churn Distribution
![Churn Distribution](outputs/charts/churn_distribution.png)

👉 Majority of customers are non-churn → dataset is imbalanced.

---

### 👩‍🦰 Churn by Gender
![Churn by Gender](outputs/charts/churn_by_gender.png)

👉 No significant difference observed between male and female customers.

---

### 👴 Churn by Senior Citizen
![Churn by Senior Citizen](outputs/charts/churn_by_senior_citizen.png)

👉 Senior citizens have a higher churn rate compared to non-senior customers.

---

### 📄 Churn by Contract Type
![Churn by Contract Type](outputs/charts/churn_by_contract_type.png)

👉 Customers with month-to-month contracts are more likely to churn.

---

### 💳 Churn by Payment Method
![Churn by Payment Method](outputs/charts/churn_by_PaymentMethod.png)

👉 Customers using electronic check show higher churn behavior.

---

### 📅 Tenure vs Churn
![Tenure vs Churn](outputs/charts/TenureVsChurn.png)

👉 Customers with low tenure are more likely to churn.

---

### 💰 Monthly Charges vs Churn
![Monthly Charges vs Churn](outputs/charts/MonthlyChargesVsChurn.png)

👉 Higher monthly charges are associated with higher churn.

---

### 📊 Tenure Distribution
![Tenure Distribution](outputs/charts/tenure_distribution.png)

👉 Many customers are in early tenure stages, indicating risk of churn.

---

## 🤖 Initial Model Performance

- Accuracy: **78%**
- Recall (Churn): **0.47 ❌**
- False Negatives: **197 ❌**

👉 The model failed to correctly identify many churn customers.

---

## 🚀 Improved Model (Handling Class Imbalance)

- Accuracy: **73%**
- Recall (Churn): **0.80 ✅**
- Better detection of churn customers  

👉 Accuracy slightly decreased, but model became significantly better at identifying churn customers (which is more important in real-world scenarios).

---

### 📊 Feature Importance
![Feature Importance](outputs/charts/feature_importance.png)

👉 Top factors affecting churn:
- MultipleLines (No phone service)
- Fiber optic internet service
- Electronic check payment method
- Senior citizen
- Paperless billing

---

## ✅ Conclusion

- Churn is strongly influenced by **tenure, contract type, and service usage**
- Class imbalance significantly impacts model performance
- Improved model prioritizes **recall**, making it more useful for business decisions

---

## 🚀 Future Improvements
- Use advanced models (Random Forest, XGBoost)
- Hyperparameter tuning
- Deploy as a web application (Flask/Streamlit)

⭐ If you like this project, feel free to star the repository!
