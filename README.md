# Customer-Churn-Prediction
The objective of this project is to predict whether a customer is likely to leave (churn) a telecom company based on demographic information, account details, and service usage. Early prediction enables businesses to retain customers through targeted interventions.
Dataset: IBM Telco Customer Churn
Source: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
# Project Workflow
Data Collection
       ↓
Data Cleaning
       ↓
Exploratory Data Analysis
       ↓
Feature Engineering
       ↓
Train-Test Split
       ↓
Model Building
(Logistic Regression,
Random Forest,
XGBoost)
       ↓
Model Evaluation
       ↓
Prediction

# Compare Models
Model	              Accuracy	Recall	ROC-AUC
Logistic Regression	    ~80%	~58%	~0.84
Random Forest	          ~79%	~53%	~0.83
XGBoost	                ~82%	~61%	~0.86


# Business Insights
•	Customers on month-to-month contracts have the highest churn rate. 
•	Customers with short tenure are significantly more likely to leave. 
•	High monthly charges are associated with increased churn. 
•	Customers using electronic check payments tend to churn more frequently. 
•	Longer-term contracts (one-year and two-year) show much lower churn rates. 

# Conclusion
The XGBoost model achieved the best overall performance, providing the highest ROC-AUC and recall among the evaluated models. Since identifying customers who are likely to churn is more valuable than simply maximizing accuracy, recall and ROC-AUC were prioritized during model evaluation. The analysis indicates that contract type, tenure, monthly charges, and payment method are among the strongest predictors of customer churn.




