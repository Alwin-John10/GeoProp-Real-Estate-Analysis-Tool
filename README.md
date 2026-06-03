# 🏠 GeoProp Analyzer

## Geospatial Housing Market Intelligence & Investment Risk Analysis System

---

## 📌 Overview

GeoProp Analyzer is an end-to-end data analytics and machine learning system designed to examine housing market behavior through geospatial and statistical analysis.

The project integrates exploratory data analysis, predictive modeling, and interactive visualization to identify patterns in housing prices, investment risk levels, and regional affordability disparities.

This system demonstrates how data-driven methods can support structured investigation of real estate markets, which is relevant to consumer protection, housing policy analysis, and economic research.

---

## 🎯 Objectives

This project aims to:

* Analyze housing price distribution across geographic regions
* Identify patterns of affordability and overvaluation
* Build predictive models for property investment scoring
* Visualize spatial trends in real estate markets
* Support reproducible, data-driven market analysis workflows

---

## 🧠 Key Features

### 📊 Data Analysis

* Exploratory Data Analysis (EDA) of real estate dataset
* Feature engineering (price per sqft, property attributes)
* Trend analysis across zip codes and neighborhoods

### 🤖 Machine Learning Models

* XGBoost-based investment scoring model
* Logistic regression baseline model
* Model comparison for performance evaluation
* Predictive analysis of property value trends

### 🗺️ Geospatial Visualization

* Interactive map-based property visualization
* Geographic clustering of price trends
* Map-based filtering of housing attributes

### 📈 Dashboard (Interactive Tool)

* Property-level filtering (ZIP code, size, price, bedrooms/bathrooms)
* Investment score visualization
* Market trend exploration interface

---

## 📁 Project Structure

```
GeoProp/
│
├── data/
│   └── filtered_real_estate_data.csv      # Cleaned dataset
│
├── notebooks/
│   └── EDA_Realestate.ipynb               # Exploratory analysis
│
├── src/
│   ├── model_training.py                  # ML model training pipeline
│   ├── model_comparison.py                # Model evaluation
│   ├── logistic_model_test.py            # Logistic regression testing
│   ├── xgboost_model_test.py             # XGBoost evaluation
│   └── adrs_ext.py                       # Feature engineering / utilities
│
├── dashboard/
│   ├── main.py                            # Application entry point
│   └── map.html                           # Interactive geospatial map
│
├── models/
│   └── xgboost_investment_model.pkl      # Trained ML model
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Requirements

* Python 3.7+
* pip package manager

### 2. Install dependencies

```bash
pip install dash plotly pandas scikit-learn xgboost joblib
```

---

## 🚀 How to Run the Project

### Step 1: Run Exploratory Analysis (optional)

```bash
jupyter notebook notebooks/EDA_Realestate.ipynb
```

---

### Step 2: Train / Evaluate Models

```bash
python src/model_training.py
python src/model_comparison.py
```

---

### Step 3: Launch Dashboard

```bash
python dashboard/main.py
```

Then open:

```
http://localhost:8050/
```

---

## 📊 Methodology

### 1. Data Processing

* Cleaning missing and inconsistent values
* Standardizing property attributes
* Generating derived features such as:

  * Price per square foot
  * Location-based grouping (ZIP code analysis)

### 2. Feature Engineering

* Encoding categorical variables
* Normalizing numeric distributions
* Constructing investment-relevant indicators

### 3. Modeling Approach

* Logistic Regression (baseline interpretability model)
* XGBoost (non-linear predictive model)
* Model evaluation through comparative performance analysis

### 4. Geospatial Analysis

* Mapping property-level data to geographic coordinates
* Identifying regional pricing clusters
* Visual inspection of spatial inequality patterns

---

## 📌 Key Insights (Illustrative)

* Housing prices vary significantly across ZIP codes, indicating strong geographic segmentation.
* Certain regions show consistent overvaluation relative to structural property features.
* Machine learning models can capture nonlinear patterns in housing valuation more effectively than baseline linear models.
* Investment scoring highlights properties with potential deviation from predicted fair market value.

---

## ⚠️ Limitations

* Dataset is limited to available historical records and may not reflect real-time market shifts.
* External economic variables (interest rates, macroeconomic shocks) are not included.
* Model outputs are predictive and should not be interpreted as financial advice.
* Geospatial accuracy depends on completeness of location data.

---

## 📌 Policy & Analytical Relevance

This project demonstrates how data science techniques can support structured analysis of housing markets. Such approaches can be applied in:

* Consumer protection investigations (price anomalies)
* Housing affordability studies
* Market manipulation detection
* Urban economic inequality research
* Data-driven policy development

The workflow emphasizes reproducibility, transparency, and explainability—key principles in public-sector data analysis.

---

## 👨‍💻 Technologies Used

* Python
* Pandas / NumPy
* Scikit-learn
* XGBoost
* Plotly / Dash
* Jupyter Notebook

---

## 📈 Future Improvements

* Integration of real-time housing API data
* Advanced spatial econometric modeling
* Time-series forecasting of housing prices
* Deployment of dashboard as a web service
* Enhanced anomaly detection for pricing irregularities

---

## 📄 Author

Developed as a collaborative academic project in data science, focusing on geospatial analysis and predictive modeling of real estate markets.
