# Credit Risk Prediction System

An end-to-end Machine Learning project that predicts the credit risk of loan applicants based on their financial information, employment details, loan characteristics, and credit history.

The system uses a trained Machine Learning model to estimate the probability of loan default and classifies applicants into **Low Risk** or **High Risk** categories using an optimized decision threshold.

## Project Overview

Credit risk assessment is an important process used by financial institutions to evaluate the possibility of a borrower failing to repay a loan.

This project aims to automate the credit risk assessment process using Machine Learning. It analyzes applicant details and generates a default probability to help understand the potential risk associated with a loan application.

## Features

- Predicts the probability of loan default.
- Classifies applicants into Low Risk and High Risk categories.
- Uses a trained Machine Learning model.
- Applies an optimized classification threshold.
- Provides a REST API using FastAPI.
- Validates user inputs using Pydantic.
- Processes applicant information using Pandas.
- Provides interactive API testing through Swagger UI.
- Supports deployment configuration using Render.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | Pandas, NumPy |
| Backend Framework | FastAPI |
| API Server | Uvicorn |
| Model Serialization | Joblib |
| Data Visualization / Analysis | Jupyter Notebook |
| API Documentation | Swagger UI |
| Deployment Configuration | Render |

## Project Structure

```text
Credit-Risk-Prediction/
│
├── static/
│   └── Frontend static files
│
├── main.py
├── Credit_Risk.ipynb
├── credit_risk_dataset.csv
├── credit_risk_model.pkl
├── best_threshold.pkl
├── requirements.txt
├── render.yaml
├── runtime.txt
├── .gitignore
└── README.md
```

## Dataset Description

The dataset contains information about loan applicants, including personal details, income, employment history, loan information, and credit history.

### Input Features

| Feature | Description |
|---|---|
| person_age | Age of the applicant |
| person_income | Annual income of the applicant |
| person_home_ownership | Home ownership status |
| person_emp_length | Employment length in years |
| loan_intent | Purpose of the loan |
| loan_grade | Assigned loan grade |
| loan_amnt | Loan amount requested |
| loan_int_rate | Loan interest rate |
| loan_percent_income | Loan amount as a percentage of income |
| cb_person_default_on_file | Previous default history |
| cb_person_cred_hist_length | Length of credit history |

## Machine Learning Model

The project uses a trained Machine Learning pipeline saved as `credit_risk_model.pkl`.

The model processes applicant information and generates a default probability using `predict_proba()`.

A separately saved threshold (`best_threshold.pkl`) is used to determine the final classification.

### Prediction Logic

- **Low Risk (0):** Default probability is below the selected threshold.
- **High Risk (1):** Default probability is equal to or above the selected threshold.

The threshold is loaded dynamically when the FastAPI application starts.

## API Development

The backend is developed using FastAPI.

### API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| POST | `/predict` | Predicts the credit risk of a loan applicant |

### Sample API Request

```json
{
  "person_age": 30,
  "person_income": 80000,
  "person_home_ownership": "OWN",
  "person_emp_length": 8,
  "loan_intent": "PERSONAL",
  "loan_grade": "A",
  "loan_amnt": 5000,
  "loan_int_rate": 7.5,
  "loan_percent_income": 0.06,
  "cb_person_default_on_file": "N",
  "cb_person_cred_hist_length": 8
}
```

### Sample API Response

```json
{
  "default_probability": 0.08,
  "default_prediction": 0,
  "threshold": 0.25,
  "Result": "Low Risk"
}
```

*Note: The response values above are illustrative. Actual predictions depend on the trained model and saved threshold.*

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Credit-Risk-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Credit-Risk-Prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the FastAPI Server

```bash
python -m uvicorn main:app --reload
```

### 6. Access the API Documentation

Open your browser and visit:

http://127.0.0.1:8000/docs

Use the interactive Swagger UI to submit loan applicant information and view prediction results.

## Model Files

The following trained model files are required to run the backend:

- `credit_risk_model.pkl` – Saved Machine Learning pipeline.
- `best_threshold.pkl` – Saved classification threshold.

Make sure both files are available in the project root directory.

## Future Enhancements

- Develop an improved and responsive user interface.
- Add visual dashboards for credit risk analysis.
- Improve model performance through hyperparameter tuning.
- Add more detailed prediction explanations.
- Deploy the complete application online.
- Integrate database storage for loan applications.

## Disclaimer

This project is developed for educational and demonstration purposes. Predictions are based on a trained Machine Learning model and should not be considered the sole basis for real-world lending or financial decisions. Final decisions require appropriate human review.

## Author

**Shreya Hande**

AI & Data Science Student

GitHub: https://github.com/YOUR_USERNAME

---

If you find this project useful, feel free to star the repository!
