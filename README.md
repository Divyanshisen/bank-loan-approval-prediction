# 🏦 Bank Loan Approval Prediction using Machine Learning

An end-to-end Machine Learning project that predicts whether a bank loan application is likely to be approved based on applicant demographic and financial information. The project demonstrates the complete machine learning pipeline, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction.

---

## 📖 Overview

Loan approval is one of the most important decision-making processes in the banking sector. Financial institutions evaluate multiple factors such as applicant income, employment status, education, credit history, loan amount, and property area before approving a loan.

This project leverages the **Random Forest Classifier** to automate loan approval prediction using historical loan application data. The workflow follows standard machine learning practices to build a reliable classification model.

---

## 🎯 Objectives

- Analyze and understand the loan application dataset.
- Clean and preprocess the data.
- Handle missing values and encode categorical variables.
- Perform Exploratory Data Analysis (EDA).
- Train a Random Forest classification model.
- Evaluate model performance using classification metrics.
- Predict loan approval for new applicants.

---

## 📂 Dataset

**Source:** Kaggle – Loan Prediction Dataset

The dataset contains demographic and financial details of loan applicants.

### Features

| Feature | Description |
|---------|-------------|
| Loan_ID | Unique Loan Identifier |
| Gender | Applicant Gender |
| Married | Marital Status |
| Dependents | Number of Dependents |
| Education | Education Level |
| Self_Employed | Self Employment Status |
| ApplicantIncome | Applicant Income |
| CoapplicantIncome | Co-applicant Income |
| LoanAmount | Requested Loan Amount |
| Loan_Amount_Term | Loan Repayment Term |
| Credit_History | Credit History Status |
| Property_Area | Property Location |
| Loan_Status | Loan Approval Status (Target Variable) |

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 🤖 Machine Learning Algorithm

This project uses the **Random Forest Classifier**, an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## 📊 Project Workflow

1. Import Required Libraries
2. Load and Explore the Dataset
3. Data Preprocessing
   - Handle Missing Values
   - Encode Categorical Variables
   - Remove Unnecessary Features
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Train-Test Split
7. Random Forest Model Training
8. Model Evaluation
9. Loan Approval Prediction

---

## 📈 Model Evaluation

The trained model is evaluated using the following performance metrics:

- Accuracy Score
- Classification Report
- Confusion Matrix
- Feature Importance Analysis

These metrics provide insights into the model's classification performance and feature contribution.

---

## 📁 Project Structure

```text
Bank-Loan-Approval-Prediction/
│
├── Loan_Approval_Prediction.ipynb
├── train.csv
├── README.md
├── requirements.txt
└── images/
    ├── loan_status_distribution.png
    ├── confusion_matrix.png
    └── feature_importance.png
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/bank-loan-approval-prediction.git
```

Navigate to the project directory:

```bash
cd bank-loan-approval-prediction
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the dataset (`train.csv`).
3. Run all notebook cells sequentially.
4. Review the model evaluation results.
5. Test the model with new applicant data for loan approval prediction.

---

## 📊 Results

The Random Forest model successfully classifies loan applications based on applicant information. The project demonstrates effective preprocessing, feature engineering, and model evaluation techniques, making it suitable for real-world loan approval prediction tasks.

---

## 🔮 Future Enhancements

- Compare Random Forest with XGBoost and other ensemble models.
- Perform hyperparameter tuning for improved performance.
- Develop an interactive web application using Streamlit.
- Deploy the trained model for real-time loan approval prediction.

---

## 👩‍💻 Author

**Divyanshi Sen**

B.Tech in Artificial Intelligence  
Machine Learning | Data Science | Python

---

## 📄 License

This project is licensed under the MIT License.
