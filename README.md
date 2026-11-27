# Customer Churn Analysis and Prediction

## Project Overview

Customer churn is a major challenge for telecommunications businesses because losing customers affects recurring revenue and long-term customer relationships.

This project analyses customer churn patterns and develops machine learning models to identify customers who are more likely to discontinue their services. The objective is to help businesses understand the factors associated with churn and support more targeted customer retention strategies.

## Project Objectives

- Prepare and clean the customer churn dataset.
- Explore customer characteristics and identify churn patterns.
- Develop and compare machine learning classification models.
- Evaluate model performance using classification metrics and ROC-AUC.
- Interpret important churn indicators.
- Recommend data-driven customer retention strategies.

## Dataset

The project uses a Telco Customer Churn dataset containing 7,043 customer records and information about customer demographics, services, account details, billing and churn status.

## Methodology

### 1. Data Preparation
- Inspected and cleaned the dataset.
- Handled missing values in `TotalCharges`.
- Removed the customer identifier.
- Prepared numerical and categorical features.
- Split the dataset into training and testing sets using stratified sampling.
- Applied feature scaling and one-hot encoding.

### 2. Exploratory Data Analysis
Investigated relationships between customer churn and:
- Contract type
- Customer tenure
- Monthly charges
- Payment methods
- Internet services
- Customer demographics

### 3. Model Development
Developed and compared multiple classification models, including:
- Logistic Regression
- Balanced Logistic Regression
- Tuned Logistic Regression
- Feature-selected Logistic Regression
- Random Forest
- Decision Tree

### 4. Model Evaluation

The tuned Logistic Regression model was selected as the final model.

| Metric | Result |
|---|---:|
| Accuracy | 74.17% |
| Precision | 50.87% |
| Recall | 78.61% |
| F1-score | 61.76% |
| ROC-AUC | 84.10% |

The model prioritises churn detection, achieving 78.61% recall on the test dataset.

## Key Findings

- Overall customer churn rate was 26.54%.
- Month-to-month contracts had a churn rate of approximately 42.71%.
- Customers using electronic check payments had a churn rate of approximately 45.29%.
- Customers who churned had shorter average tenure than customers who remained.
- Customers who churned also had higher average monthly charges.

## Business Recommendations

Based on the analysis, the following strategies are recommended:

1. **Contract retention:** Encourage month-to-month customers to consider longer-term contracts.
2. **Early engagement:** Prioritise customer engagement during the early stages of the customer relationship.
3. **Targeted retention:** Use churn predictions to identify customers who may benefit from retention interventions.
4. **Payment experience:** Investigate the relationship between electronic check payments and customer churn.
5. **Pricing strategy:** Review pricing and service packages for customers with higher monthly charges.

## Revenue Impact Scenario Analysis

A hypothetical scenario analysis was conducted to estimate the potential effect of reducing customer churn by 10%, 20% and 30%.

These scenarios illustrate possible retention outcomes and estimated monthly revenue retained. They are projections, not measured business results.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Project Structure

```text
customer-churn-analysis-prediction/
│
├── data/
│   └── Telco_Customer_Churn_Dataset.csv
│
├── models/
│   └── customer_churn_model.pkl
│
├── notebook/
│   └── Customer Churn Analysis and Prediction.ipynb
│
├── src/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Running the Project

1. Clone the repository:

```bash
git clone https://github.com/Moose-Pound/customer-churn-analysis-prediction.git
```

2. Navigate into the project directory:

```bash
cd customer-churn-analysis-prediction
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook in the `notebook` directory and run the analysis.

## Author

**Cavin Netshiavha**

GitHub: https://github.com/Moose-Pound

LinkedIn: https://www.linkedin.com/in/cavin-netshiavha-538ab4398/