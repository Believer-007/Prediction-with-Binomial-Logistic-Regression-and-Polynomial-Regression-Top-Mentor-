# Logistic & Polynomial Regression Models 

##  Projects Overview
This repository contains implementations of **Polynomial Regression** and **Logistic Regression** using real-world datasets.  
Both models follow a complete machine learning workflow including **EDA, preprocessing, model building, evaluation, and visualization**.

---

#  Polynomial Regression

###  Dataset: `Position_Salaries.csv`
Used to model how salary varies with position level — a **non‑linear relationship**.

##  Workflow
###  Exploratory Data Analysis  
- Summary statistics  
- Checking null values  
- Correlation heatmap  
- Label encoding for categorical `Position`

###  Model Building  
Models implemented:
- **Simple Linear Regression**
- **Polynomial Regression (degree = 4)**

###  Visualization  
- Linear vs Polynomial regression curve comparison

###  Evaluation Metrics  
- **R² Score**
- **RMSE (Root Mean Square Error)**

Polynomial regression provides a **significantly better fit** for non‑linear salary progression.

---

#  Logistic Regression

###  Dataset: `bank-full.csv`
Predicting whether a customer subscribes to a term deposit (**binary classification**).

##  Workflow
###  EDA  
- Understanding dataset shape  
- Data types  
- Missing/duplicate value checks  

###  Data Preprocessing Pipeline  
Using **ColumnTransformer**:
- StandardScaler → Numerical Columns  
- OneHotEncoder → Categorical Columns  
- OrdinalEncoder → Binary/ordered columns  

###  Model Building  
- Logistic Regression trained on transformed features

###  Model Evaluation  
- **Accuracy Score**
- **Confusion Matrix**
- **Classification Report (Precision, Recall, F1)**

---

#  Key Insights

###  Polynomial Regression Insights
- Linear regression underfits for non‑linear patterns.
- Polynomial features allow capturing curved salary trends.
- RMSE drops significantly after applying polynomial transformation.

###  Logistic Regression Insights
- OneHotEncoding boosts model performance by handling categorical complexity.
- Strong recall for positive class enhances marketing campaign targeting.
- Helps businesses filter high‑potential subscribers.

---

#  Use Cases

###  Polynomial Regression
- Salary prediction  
- Growth curve modeling  
- Demand forecasting  
- Non-linear price modeling  

###  Logistic Regression
- Customer churn prediction  
- Loan approval classification  
- Email spam filtering  
- Medical diagnosis (binary classification tasks)

---

#  Tools & Technologies Used
- **Python**
- **Pandas, NumPy**
- **Seaborn, Matplotlib**
- **Scikit-learn**
- Encoders: LabelEncoder, OneHotEncoder, OrdinalEncoder  
- Models: LinearRegression, PolynomialFeatures, LogisticRegression

---

#  Keywords for Repository
`Polynomial Regression`, `Logistic Regression`, `Machine Learning`, `Classification`,  
`Regression Models`, `EDA`, `Data Preprocessing`, `Feature Engineering`,  
`Scikit-Learn`, `Model Evaluation`, `Predictive Analytics`, `Non-linear Modeling`

---

