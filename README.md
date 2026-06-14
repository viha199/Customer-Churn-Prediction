# Customer Churn Prediction System (Machine Learning Project)

## Overview

This project is a Machine Learning-based Customer Churn Prediction System that predicts whether a customer will churn (leave) or stay with a telecom company.

It uses the Telco Customer Churn dataset and a scikit-learn Pipeline model with preprocessing and classification integrated into a single workflow. The project also includes a Flask web application with an HTML/CSS frontend for real-time predictions.

---

## Problem Statement

Customer churn is a major problem in subscription-based businesses. The goal of this project is to:

- Analyze customer behavior
- Build a predictive model
- Predict whether a customer will churn
- Help businesses take preventive actions

---

## Machine Learning Approach

- Dataset: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- Type: Binary Classification
- Algorithm: Random Forest Classifier
- Preprocessing:
  - OneHotEncoding for categorical features
  - StandardScaler for numerical features
- Model: sklearn Pipeline (End-to-End)

---

## Features Used

### Customer Information
- gender
- SeniorCitizen
- Partner
- Dependents

### Services
- PhoneService
- MultipleLines
- InternetService
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport
- StreamingTV
- StreamingMovies

### Account Information
- Contract
- PaperlessBilling
- PaymentMethod
- MonthlyCharges
- TotalCharges
- tenure

---

## Project Structure

churn-system-pro/
│
├── model/
│   └── model.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
├── train.py
├── app.py
├── requirements.txt
└── README.md

---

## Installation & Setup

### 1. Clone Repository
git clone https://github.com/your-username/churn-system-pro.git
cd churn-system-pro

---

### 2. Create Virtual Environment (Optional)
python -m venv venv

Windows:
venv\Scripts\activate

Mac/Linux:
source venv/bin/activate

---

### 3. Install Dependencies
pip install -r requirements.txt

---

### 4. Train Model
python train.py

This will generate:
model/model.pkl

---

### 5. Run Flask App
python app.py

---

### 6. Open in Browser
http://127.0.0.1:5000/

---

## How It Works

1. User enters customer details in the web form
2. Data is converted into a DataFrame
3. ML Pipeline processes:
   - Encodes categorical features
   - Scales numerical features
4. Model predicts churn probability
5. Result is displayed on UI

---

## Output Example

- ❌ Customer WILL CHURN (Risk: 78%)
- ✅ Customer WILL STAY (Risk: 22%)

---

## Model Details

- Model: RandomForestClassifier
- n_estimators: 200
- Framework: sklearn Pipeline
- Encoding: OneHotEncoder
- Scaling: StandardScaler
- Accuracy: ~80–85%

---

## Challenges Solved

- Feature mismatch errors
- Missing column issues
- Data type (NaN / isnan) errors
- Encoding problems
- Model deployment integration issues

---

## Future Improvements

- Add SHAP explainability (why churn happens)
- Deploy on cloud (Render / AWS / Azure)
- Add Streamlit dashboard version
- Improve UI with charts and risk meter
- Compare multiple ML models

---

## Tech Stack

- Python
- Scikit-learn
- Pandas
- Flask
- HTML
- CSS
- Joblib

---

## Author

Machine Learning Project built for learning and portfolio development.

---

## If you like this project

⭐ Star this repository and share it with others.
