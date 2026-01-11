# Hybrid Predictive System for Store Sales Forecasting and Anomaly Detection

**Repository Name:** `ml_course_project`

##  Project Overview

This repository contains a **Machine Learning course project** that implements a **hybrid predictive system** combining **time series sales forecasting** with **anomaly detection** for retail store sales data.

The system predicts future sales using supervised and ensemble learning techniques and simultaneously detects abnormal sales patterns using unsupervised learning methods. The project is implemented entirely in a Jupyter Notebook and is based on the **Store Sales – Time Series Forecasting dataset**.

---

##  Project Objectives

* Forecast daily store sales accurately
* Detect abnormal sales patterns such as sudden spikes or drops
* Integrate supervised, ensemble, and unsupervised ML techniques
* Simulate real-time anomaly alerts for business decision support

---

##  Repository Structure

```
ml_course_project/
│
├── ML_Project(1).ipynb        # Complete implementation (EDA, models, evaluation)
├── README.md               # Project documentation
```

---

##  Technologies & Tools Used

* Python 3
* Jupyter Notebook / Google Colab
* Pandas, NumPy
* Matplotlib
* Scikit-learn

---

##  System Architecture & Pipeline

The system follows a modular machine learning pipeline:

**Raw Datasets**
(train, oil, holidays, stores)

⬇️ Data Preprocessing & Cleaning
⬇️ Feature Engineering (Time Series)
⬇️ Sales Forecasting Models (Linear Regression, Random Forest)
⬇️ Model Evaluation (RMSE, MAPE)
⬇️ Anomaly Detection (K-Means, Isolation Forest)
⬇️ Streaming Alerts
⬇️ Business Decision Support

---

##  Dataset Description

The project uses multiple CSV files from the Store Sales – Time Series Forecasting dataset:

| File Name             | Description                              |
| --------------------- | ---------------------------------------- |
| `train.csv`           | Historical daily sales data              |
| `oil.csv`             | Daily crude oil prices                   |
| `holidays_events.csv` | Holiday and event information            |
| `stores.csv`          | Store metadata (type, location, cluster) |

External factors such as **oil prices** and **holidays** are incorporated to improve forecasting accuracy.

---

##  Data Preprocessing & Feature Engineering

### Data Preprocessing Steps

* Converted date columns to datetime format
* Handled missing oil prices using forward fill
* Removed transferred holidays
* Converted holidays into a binary feature (`is_holiday`)
* Merged all datasets into a single dataframe
* Aggregated total daily sales

### Feature Engineering

* Day, month, year
* Day of week
* Lag features:

  * `lag_1` (previous day sales)
  * `lag_7` (previous week sales)

These features help capture trend and seasonality in time series data.

---

## 🧠 Machine Learning Models Used

### 1️ Linear Regression (Baseline Model)

* Captures linear relationships between sales and explanatory variables
* Used as a baseline for comparison

### 2️ Random Forest Regressor (Ensemble Model)

* Captures non-linear relationships
* More robust and accurate than linear regression
* **Hyperparameters:**

  * `n_estimators = 100`
  * `random_state = 42`

---

##  Model Evaluation

The models are evaluated using:

* **RMSE (Root Mean Squared Error)**
* **MAPE (Mean Absolute Percentage Error)**

Results demonstrate superior performance of the **Random Forest Regressor** compared to the baseline model.

---

##  Anomaly Detection

### Objective

Identify unusual sales patterns that may indicate fraud, demand shocks, or data issues.

### Techniques Used

**K-Means Clustering**

* Groups similar sales patterns
* Top 5% of distant points from cluster centers marked as anomalies

**Isolation Forest**

* Isolates anomalies using random splits
* Effective for high-dimensional data

---

##  Streaming Anomaly Alerts

A threshold-based alert mechanism simulates real-time monitoring.

**Example Alert:**
`ALERT: Sales anomaly detected on 2016-08-15`

This enables proactive business decision-making.

---

##  Business Impact & Mitigation Strategy

### Business Impact

* Early fraud detection
* Improved demand planning
* Reduced stock-out and overstock risks
* Lower financial risk

### Mitigation Strategy

* Trigger real-time alerts
* Manual investigation of anomalies
* Adjust inventory and pricing
* Periodic model retraining

---

##  Challenges, Limitations & Ethics

### Challenges

* Large dataset processing time
* Seasonal demand variations
* Anomaly threshold selection

### Limitations

* Promotions and discounts not included
* Model performance may degrade over time

### Ethics

* No personal or sensitive data used
* Responsible use of anomaly alerts

---

##  Setup & Run Instructions

### Environment Setup

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Hardware Requirements

* CPU-based system
* Minimum 8GB RAM
* Google Colab compatible

### Run Instructions

1. Upload all CSV files to Google Colab or local environment
2. Open `ML_Project(1).ipynb`
3. Run all cells sequentially

---

##  Conclusion

This project demonstrates a complete hybrid machine learning system that integrates **sales forecasting** with **anomaly detection**. By combining supervised, ensemble, and unsupervised learning techniques, the system provides accurate predictions and timely alerts, enabling data-driven business decisions.

---

## 👤 Author

**zainabnoorrr**

---

