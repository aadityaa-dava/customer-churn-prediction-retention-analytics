# Customer Churn Prediction & Retention Analytics

## Project Overview

Customer churn is one of the most critical challenges faced by subscription-based businesses. This project combines Data Analytics, Customer Segmentation, Machine Learning, and Business Intelligence to identify customers at risk of churning, quantify revenue exposure, and provide actionable retention insights.

Using the Telco Customer Churn dataset, the project analyzes customer behavior, engineers business-focused features, develops predictive machine learning models, segments customers into meaningful personas, and visualizes key insights through an interactive Power BI dashboard.

---

## Business Problem

Customer attrition directly impacts revenue growth and profitability. The objective of this project is to:

- Identify factors driving customer churn
- Predict customers likely to churn
- Quantify revenue at risk
- Segment customers into actionable groups
- Support retention strategies through data-driven insights

---

## Project Objectives

- Perform exploratory data analysis to uncover churn patterns
- Engineer customer-focused business features
- Build customer segmentation using clustering techniques
- Develop churn prediction models
- Create customer risk scores
- Quantify customer lifetime value (CLV)
- Visualize findings using Power BI dashboards

---

## Dataset Information

**Dataset:** Telco Customer Churn Dataset

### Dataset Size

- Records: 7,032 Customers
- Features: 29 Columns (after feature engineering)

### Target Variable

- Churn
  - Yes
  - No

---

## Tech Stack

### Programming & Analytics

- Python
- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-Learn
- XGBoost

### Business Intelligence

- Power BI

---

## Project Workflow

### 1. Data Cleaning

Performed:

- Missing value handling
- Data type corrections
- Duplicate checks
- Data validation

Final dataset size:

```text
7032 rows × 21 columns
```

---

### 2. Exploratory Data Analysis (EDA)

Analyzed customer churn across:

- Contract type
- Internet service
- Payment method
- Monthly charges
- Customer tenure
- Online security
- Tech support
- Customer demographics

### Key Findings

#### Contract Type

| Contract | Churn Rate |
|-----------|-----------:|
| Month-to-Month | 42.71% |
| One Year | 11.28% |
| Two Year | 2.85% |

#### Internet Service

| Service | Churn Rate |
|----------|-----------:|
| Fiber Optic | 41.89% |
| DSL | 18.96% |
| No Internet | 7.40% |

#### Online Security

| Online Security | Churn Rate |
|-----------------|-----------:|
| Yes | 14.64% |
| No | 41.78% |

#### Tech Support

| Tech Support | Churn Rate |
|-------------|-----------:|
| Yes | 15.20% |
| No | 41.65% |

---

### 3. Feature Engineering

Created several business-focused features:

#### Customer Lifetime Value (CLV)

```text
CLV = MonthlyCharges × Tenure
```

### CLV Statistics

| Metric | Value |
|---------|-------:|
| Mean | $2,283.15 |
| Median | $1,394.57 |
| Max | $8,550.00 |

---

#### Customer Value Segmentation

Customers were segmented into:

- High Value
- Medium Value
- Low Value

Distribution:

| Segment | Customers |
|----------|---------:|
| High Value | 2,344 |
| Medium Value | 2,344 |
| Low Value | 2,344 |

---

#### Tenure Groups

Customers categorized as:

| Group | Customers |
|---------|---------:|
| New Customer | 2,175 |
| Developing Customer | 1,024 |
| Established Customer | 1,594 |
| Loyal Customer | 2,239 |

---

#### Additional Features

- ServiceCount
- AutoPay Flag
- HighRiskCustomer Flag

Final engineered dataset:

```text
7032 rows × 27 columns
```

---

## 4. Customer Segmentation

### K-Means Clustering

Features used:

- CLV
- ServiceCount
- MonthlyCharges
- Tenure

### Optimal Clusters

Elbow Method identified:

```text
K = 4
```

### Cluster Profiles

| Cluster | CLV | Tenure | Monthly Charges | Service Count |
|-----------|-------:|-------:|-------:|-------:|
| 0 | 5504.03 | 59.40 | 92.88 | 5.80 |
| 1 | 285.48 | 9.40 | 35.00 | 1.29 |
| 2 | 1754.33 | 53.87 | 33.00 | 1.92 |
| 3 | 1351.91 | 17.08 | 80.08 | 3.63 |

### Customer Personas

| Persona | Customers |
|-----------|---------:|
| At-Risk Premium Customers | 2,212 |
| Loyal Premium Customers | 1,935 |
| Low Engagement New Customers | 1,802 |
| Loyal Basic Customers | 1,083 |

---

## 5. Churn Prediction Modeling

### Data Preparation

- One-Hot Encoding
- Train-Test Split (80/20)
- Standard Scaling

Encoded feature count:

```text
43 Features
```

---

### Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---------|---------:|---------:|---------:|---------:|---------:|
| Logistic Regression | 79.53% | 64.33% | 51.60% | 57.27% | 83.44% |
| Random Forest | 78.96% | 64.23% | 47.06% | 54.32% | 83.70% |
| XGBoost | 79.18% | 62.94% | 52.67% | 57.35% | 83.75% |

### Best Performing Model

**XGBoost**

```text
ROC-AUC = 83.75%
```

---

## Churn Risk Scoring

Predicted churn probabilities were converted into risk categories:

| Risk Category | Customers |
|---------------|---------:|
| Low Risk | 4,325 |
| Medium Risk | 1,705 |
| High Risk | 1,002 |

---

## Revenue at Risk Analysis

### Total Revenue at Risk

```text
$2,862,576.90
```

### Revenue at Risk by Customer Segment

| Segment | Revenue At Risk |
|----------|---------------:|
| High Value | $1,834,823.10 |
| Medium Value | $840,260.55 |
| Low Value | $187,493.25 |

### Business Insight

Although High Value customers represent a smaller portion of churned customers, they account for the majority of revenue exposure.

---

## Feature Importance (XGBoost)

Top churn predictors:

| Feature | Importance |
|----------|-----------:|
| HighRiskCustomer | 0.434 |
| Contract_Two year | 0.135 |
| InternetService_Fiber optic | 0.103 |
| Contract_One year | 0.083 |
| InternetService_No | 0.035 |
| tenure | 0.025 |

---

## Power BI Dashboard

An interactive Power BI dashboard was developed to communicate findings and business recommendations.

### Dashboard Pages

#### 1. Executive Overview

Provides:

- Customer count
- Churn distribution
- Risk segmentation
- Revenue analysis
- Customer personas

#### 2. Churn Drivers Analysis

Analyzes:

- Contract type impact
- Internet service impact
- Payment method impact
- Customer tenure impact
- Customer persona impact

#### 3. ML Predictions & Risk Scoring

Highlights:

- Risk categories
- Revenue at risk
- Model performance
- Churn drivers
- Predictive insights

---

## Key Business Insights

- Overall churn rate is 26.58%
- Month-to-Month customers exhibit the highest churn rate
- Fiber Optic customers churn significantly more than DSL customers
- Customers without Online Security and Tech Support are more likely to churn
- High Value customers account for the majority of revenue exposure
- 1,002 customers were classified as High Risk
- Estimated revenue at risk exceeds $2.86M

---

## Project Structure

```bash
customer-churn-prediction-retention-analytics/

├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_customer_segmentation.ipynb
│   └── 05_churn_prediction_modeling.ipynb
│
├── dashboard/
│   ├── executive_overview.png
│   ├── churn_drivers_analysis.png
│   └── ml_predictions_risk_scoring.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Future Improvements

- Hyperparameter tuning
- SHAP explainability
- Real-time prediction API deployment
- Automated retention recommendation engine
- Cloud deployment using AWS or Azure

---

## Author

**Aadityaa Dava**

Data Analytics | Machine Learning | Business Intelligence
