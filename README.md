# 📊 Customer Churn Prediction using Machine Learning

## 📌 Project Overview

Customer churn is one of the biggest challenges for telecom companies. Retaining existing customers is often more cost-effective than acquiring new ones. This project uses Machine Learning to predict whether a customer is likely to leave the telecom service based on customer demographics, account information, and service usage.

The project includes data preprocessing, exploratory data analysis (EDA), model building, evaluation, and business insights to help identify customers at risk of churning.

---

## 🎯 Objective

The primary objective of this project is to:

- Analyze customer behavior and identify factors contributing to churn.
- Build machine learning models to predict customer churn.
- Compare multiple classification models.
- Generate actionable business insights to improve customer retention.

---

## 📂 Dataset

**Dataset:** IBM Telco Customer Churn Dataset

The dataset contains information about telecom customers, including:

- Customer demographics
- Services subscribed
- Account information
- Billing details
- Customer churn status

**Target Variable**

- **Churn**
  - Yes → Customer left the company
  - No → Customer stayed

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## 📁 Project Structure

```
Customer-Churn-Prediction/
│
├── telecom_churn.csv
├── Customer_Churn_Prediction.ipynb
├── customer_churn_model.pkl
├── requirements.txt
└── README.md
```

---

## 🔄 Project Workflow

1. Import Libraries
2. Load Dataset
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Data Preprocessing
7. Feature Encoding
8. Train-Test Split
9. Model Building
    - Logistic Regression
    - Random Forest
10. Model Evaluation
11. Feature Importance Analysis
12. Business Insights
13. Save the Best Model

---

## 📊 Exploratory Data Analysis

Several visualizations were created to understand customer behavior, including:

- Churn Distribution
- Contract Type vs Churn
- Gender vs Churn
- Senior Citizen vs Churn
- Internet Service vs Churn
- Payment Method vs Churn
- Monthly Charges Distribution
- Total Charges Distribution
- Customer Tenure Analysis
- Correlation Heatmap

---

## 🤖 Machine Learning Models

The following classification models were trained and evaluated:

- Logistic Regression
- Random Forest Classifier

---

## 📈 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

---

## 📌 Key Business Insights

- Customers with **Month-to-Month contracts** are more likely to churn.
- Customers with **shorter tenure** have a higher probability of leaving the company.
- Customers paying **higher monthly charges** tend to churn more frequently.
- Customers without **Online Security** and **Tech Support** services are more likely to churn.
- Long-term contracts significantly reduce churn.

---

## 🚀 Results

Among the implemented models, the **Random Forest Classifier** achieved the best overall performance for predicting customer churn.

The trained model was saved using **Joblib** for future predictions.

---

## ▶️ How to Run the Project

### Clone the repository

```bash
git clone https://github.com/yourusername/Customer-Churn-Prediction.git
```

### Navigate to the project folder

```bash
cd Customer-Churn-Prediction
```

### Install required libraries

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Customer_Churn_Prediction.ipynb
```

---

## 📌 Future Improvements

- Hyperparameter tuning using GridSearchCV
- Handle class imbalance using SMOTE
- Deploy the model using Flask or Streamlit
- Create an interactive Power BI dashboard
- Integrate the model into a real-time prediction system

---

## 👨‍💻 Author

**Md Taufique Azam**

- 📧 Email: taufiqueazam123@gmail.com
- 💼 LinkedIn: https://www.linkedin.com/in/md-taufique-azam-b42210254
- 💻 GitHub: https://github.com/taufique2001

---

## ⭐ If you found this project useful, consider giving it a star!