# Behavioural Churn Intelligence

## Overview

Customer churn is rarely an abrupt event. It is typically preceded by subtle behavioural changes such as declining engagement, short-term contract preference, increasing cost burden, or reduced service dependency.

This project builds a **Behaviour-Driven Customer Churn Intelligence System** that moves beyond basic classification and focuses on behavioural risk modelling and actionable decision support.

The system:

* Predicts churn probability
* Identifies key behavioural risk drivers
* Segments customers into behavioural cohorts
* Estimates revenue at risk
* Recommends targeted retention strategies

---

## Problem Statement

Organizations often identify churn after revenue loss has already occurred. Traditional churn models rely heavily on static demographic attributes and fail to capture behavioural signals that precede disengagement.

This project reframes churn as a **behavioural risk evolution problem**, focusing on contract commitment, cost intensity, service engagement, and loyalty duration.

---

## Dataset

**IBM Telco Customer Churn Dataset**

* ~7,000 customers
* 21 original features
* Churn rate ≈ 26%
* Real-world telecom subscription data

---

## Data Preprocessing

* Converted `TotalCharges` to numeric
* Removed missing values
* Encoded categorical variables using one-hot encoding
* Converted churn label to binary
* Stratified train-test split

---

## Behavioural Feature Engineering

To transform the problem into behavioural analytics, the following features were engineered:

### 1. Revenue per Tenure

Measures long-term value contribution.

```
Revenue_per_Tenure = TotalCharges / (tenure + 1)
```

### 2. Service Adoption Score

Counts number of add-on services used (e.g., TechSupport, StreamingTV, OnlineSecurity).

Higher service dependency typically reduces churn risk.

### 3. Charge Intensity

Measures cost burden relative to loyalty duration.

```
Charge_Intensity = MonthlyCharges / (tenure + 1)
```

### 4. Contract Risk Indicator

Binary flag for month-to-month contracts.

Short-term commitment increases volatility and churn likelihood.

---

## Model Development

### Models Evaluated

* Logistic Regression (baseline, interpretable)
* XGBoost (boosted tree model)
* Threshold tuning to optimize churn recall

### Validation Performance

| Model               | ROC-AUC |
| ------------------- | ------- |
| Logistic Regression | ~0.84   |
| XGBoost             | ~0.83   |

Churn recall was optimized via threshold adjustment to prioritize early identification of at-risk customers.

---

## Key Behavioural Drivers

Feature importance analysis identified the following primary churn drivers:

### High Risk Indicators

* Month-to-month contract
* High charge intensity
* Fiber optic internet service
* Electronic check payment method

### Loyalty Indicators

* Long tenure
* Two-year contracts
* Tech support and security services

Churn is primarily influenced by **contract flexibility, cost burden, and service engagement**, rather than demographic variables.

---

## Behavioural Segmentation

KMeans clustering identified four behavioural cohorts:

### 1. Loyal High-Value Customers

* Long tenure
* High service usage
* Low churn (~10%)

### 2. High-Risk New Customers

* Very low tenure
* Month-to-month contracts
* High churn (~60%)

### 3. Low-Engagement Stable Customers

* Moderate tenure
* Low service adoption
* Low churn (~7%)

### 4. Price-Sensitive Volatile Customers

* Mid tenure
* High monthly charges
* Month-to-month contracts
* Moderate churn (~40%)

This segmentation enables targeted retention interventions.

---

## Revenue at Risk Estimation

Revenue at Risk was estimated using:

```
Revenue_at_Risk = MonthlyCharges × Churn_Probability
```

This highlights which behavioural segments contribute most to projected financial loss.

---

## Retention Strategy Framework

| Risk Profile               | Recommended Action                 |
| -------------------------- | ---------------------------------- |
| High Risk + Month-to-Month | Offer discounted annual contract   |
| High Charge Intensity      | Provide targeted pricing incentive |
| Low Tenure                 | Structured onboarding program      |
| Loyal High-Value           | Loyalty rewards & upsell strategy  |

This converts predictive modelling into actionable decision intelligence.

---

## Project Structure

```
Behavioural_Churn_Intelligence.ipynb
README.md
```

The notebook includes:

* Data cleaning
* Behavioural feature engineering
* Model comparison
* Threshold tuning
* Feature importance analysis
* Behavioural segmentation
* Revenue at risk estimation
* Retention recommendation engine

---

## Limitations

* Static dataset (no time-series behavioural tracking)
* No real-world intervention outcome validation
* Revenue-at-risk assumes probability directly maps to financial exposure

---

## Future Improvements

* Time-series behavioural drift detection
* Cost-sensitive optimization
* Probability calibration
* A/B retention impact simulation
* Deployment-ready production dashboard

---

## Key Takeaway

This project demonstrates how churn modelling can be reframed as a **Behavioural Retention Intelligence Platform**, combining predictive modelling, behavioural segmentation, financial impact estimation, and strategic intervention design.

The focus shifts from accuracy metrics to business decision support and actionable insights.
