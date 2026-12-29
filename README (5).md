# RiskLens: Credit Risk Analysis & Predictive Modeling

## 📌 Project Overview

RiskLens is an end-to-end data analytics and machine learning project focused on understanding and predicting the factors that contribute to loan defaults. Using a dataset of over **255,000 loan records**, this project applies exploratory data analysis (EDA), customer segmentation, and robust machine learning algorithms (including an optimized XGBoost pipeline) to accurately identify high-risk borrowers and generate actionable business insights for credit risk assessment.

---

## 🎯 Business Problem

Financial institutions face significant losses due to loan defaults. The objective of this project is to analyze customer demographics and financial characteristics to identify patterns associated with loan defaults. By building a robust predictive model that specifically handles class imbalance, RiskLens empowers lenders to make data-driven, automated loan approval decisions and minimize financial risk.

---

## 📂 Dataset Information

- **Total Records:** 255,347
- **Features:** 18
- **Target Variable:** `Default` (Binary Classification)
- **Dataset Type:** Loan Default Dataset

---

## 🛠️ Tech Stack

- **Languages:** Python
- **Data Manipulation & Analysis:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost, Imbalanced-learn (SMOTE)
- **Data Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## 🔄 Project Workflow

1. **Data Loading & Cleaning:** Handling missing values and data quality checks.
2. **Exploratory Data Analysis (EDA):** Visualizing distributions and feature relationships.
3. **Customer Segmentation & Correlation Analysis:** Identifying risk groups and feature collinearity.
4. **Data Preprocessing Pipeline:** Automating One-Hot Encoding for categorical variables and Standard Scaling for numerical features.
5. **Handling Class Imbalance:** Addressing the skewed target variable (Defaults) to ensure model robustness.
6. **Model Training & Hyperparameter Tuning:** Training multiple models (Logistic Regression, Random Forest) and optimizing **XGBoost** as the final classifier.
7. **Model Evaluation:** Assessing performance using F1-Score, Recall, Precision, and ROC-AUC metrics.
8. **Business Insights & Recommendations:** Translating model predictions into actionable lending strategies.

---

# 📊 Key Visualizations

### Exploratory Data Analysis
1. Loan Default Distribution
2. Credit Score & Income Distributions
3. Loan Purpose & Employment Type vs. Default
4. Correlation Heatmap

### Machine Learning Performance
5. **Confusion Matrix:** Evaluating the model's ability to minimize False Negatives (missed defaults).
6. **ROC-AUC Curve:** Showcasing the model's classification capabilities.
7. **Feature Importance:** Highlighting the most critical variables (e.g., Credit Score, DTI Ratio, Interest Rate) driving the XGBoost model's decisions.

---

# 🤖 Machine Learning Highlights

- **Custom Sklearn Pipeline:** Built a seamless inference pipeline (`preprocessor` + `classifier`) that automatically scales numerical data and encodes categorical text, allowing single-row dictionaries to be evaluated instantly.
- **Algorithm Used:** The final production model utilizes **XGBoost**, chosen for its high performance on structured tabular data and ability to handle complex, non-linear relationships.
- **Risk Assessment Output:** The model outputs both a binary prediction (Approved/Rejected) and a probabilistic **Risk Score (e.g., 57.75%)**, allowing loan officers to set custom risk thresholds.

---

# 💡 Key Insights & Business Recommendations

- **Credit Scores & DTI are Paramount:** Customers with lower credit scores and higher debt-to-income (DTI) ratios exhibited a significantly higher likelihood of loan default.
- **Income is Secondary:** Income alone was not a sufficient indicator of default risk; it must be evaluated alongside loan amount, term, and DTI.
- **Stricter Thresholds:** Implement automated review flags for applicants falling in the top 20% of the model's predicted probability scores.
- **Targeted Approvals:** Use the model's confidence scores to confidently fast-track applicants with a predicted risk score of <5%, improving customer experience for low-risk borrowers.

---

# 📁 Repository Structure

```text
RiskLens-Credit-Risk-Analysis/
│
├── data/
│   └── loan_default.csv
├── notebook/
│   └── RiskLens.ipynb
│
├── models/
│   └── best_xgb_model.pkl          <-- (Added model artifact folder)
│
├── images/
│   ├── default_distribution.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png      <-- (Added ML viz)
│   ├── confusion_matrix.png        <-- (Added ML viz)
│   └── risk_category.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

🚀 Future Improvements
Deploy the machine learning model via a FastAPI backend.

Build an interactive web frontend using Streamlit for real-time applicant scoring.

Develop a Power BI dashboard for executive reporting on aggregate portfolio risk.

Integrate MLflow for model tracking and lifecycle management.

👨‍💻 Author
Ayush Sharma

If you found this project useful, feel free to ⭐ the repository!
