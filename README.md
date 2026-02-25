🏦 CreditGuard — Credit Default Prediction System

An AI-powered credit default prediction system built for Indian Bank loan risk assessment using Deep Learning (ANN) and deployed as a Flask web application.


📌 Project Overview
CreditGuard predicts whether a loan applicant is likely to default on their loan using an Artificial Neural Network trained on 1,48,670 real loan records. The system provides individual predictions, bulk CSV predictions, EDA visualizations, and model comparisons — all through a bank-style web interface.

🎯 Key Features

Individual Prediction — Fill a form and get instant risk report with gauge chart
Bulk CSV Upload — Upload multiple records and get batch predictions
EDA Dashboard — 6 interactive charts showing default patterns
Model Comparison — ANN vs Logistic Regression vs Random Forest
Customer Report — Detailed per-customer risk assessment with feature flags


🧠 Model Details
PropertyValueAlgorithmArtificial Neural Network (ANN)Hidden Layers3 (128 → 64 → 32 neurons)ActivationReLU + SigmoidOptimizerAdamRegularizationDropout + BatchNormalizationImbalance HandlingSMOTEInput Features31Training Records1,48,670

📊 Model Performance
ModelAccuracyAUC-ROCLogistic Regression84.2%0.871Random Forest91.5%0.953ANN (Selected)93.1%0.967

📁 Project Structure
CreditGuard-Credit-Default-Prediction/
├── flask_app/
│   ├── app.py                  # Main Flask backend
│   ├── requirements.txt        # Python dependencies
│   ├── model/
│   │   ├── ann_model.h5        # Trained ANN model
│   │   ├── scaler.pkl          # StandardScaler
│   │   └── feature_columns.pkl # Feature column list
│   └── templates/
│       ├── base.html
│       ├── home.html
│       ├── predict.html
│       ├── report.html
│       ├── bulk.html
│       ├── eda.html
│       └── model_comparison.html
├── notebook/
│   └── credit_default_prediction.ipynb
├── dataset/
│   └── Loan_Default.csv
└── README.md

🚀 How to Run Locally
Step 1 — Clone the Repository
bashgit clone https://github.com/yourusername/CreditGuard-Credit-Default-Prediction.git
cd CreditGuard-Credit-Default-Prediction/flask_app
Step 2 — Install Dependencies
bashpip3 install -r requirements.txt
Step 3 — Run the App
bashpython3 app.py
Step 4 — Open in Browser
http://127.0.0.1:5000

📦 Dataset

Source: Kaggle — Loan Default Dataset
Records: 1,48,670
Features: 34 columns (31 used after preprocessing)
Target: Status → 0 = No Default, 1 = Default
Class Distribution: 75% No Default / 25% Default (handled with SMOTE)


🛠️ Tech Stack
LayerTechnologyML / DLTensorFlow, Keras, Scikit-learnData ProcessingPandas, NumPyVisualizationMatplotlib, SeabornWeb FrameworkFlaskFrontendHTML, CSS, Bootstrap 5LanguagePython 3.9

👨‍💻 Team

Himanshu Singh - 065080
Manas Gupta - 065090
Mahaveer Soni - 065089


📄 License
This project is for academic purposes only.
