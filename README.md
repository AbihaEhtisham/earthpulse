# EarthPulse: Global Weather Intelligence & Forecasting Platform

**PM Accelerator Technical Assessment — Data Science Intern (Advanced Track)**

> Transforming historical weather data into actionable climate intelligence.

---

## 📊 Project Overview

EarthPulse analyzes the Global Weather Repository dataset (40+ features, cities worldwide) to uncover weather patterns, forecast temperatures, detect anomalies, and rank cities by comfort — turning raw data into meaningful insights.

---

## 🎯 Features

### 1. Data Cleaning & EDA
- Handled missing values and outliers
- Parsed 40+ weather features
- Visualized temperature, humidity, precipitation, wind, and air quality distributions
- Correlation analysis and seasonal decomposition

### 2. Multi-Model Forecasting
Built and compared 4 forecasting models:

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| Linear Regression | ✓ | ✓ | ✓ |
| Random Forest | ✓ | ✓ | ✓ |
| XGBoost | ✓ | ✓ | ✓ |
| Prophet | ✓ | ✓ | ✓ |

- Feature engineering (hour, day, month, dayofyear)
- Time-based train/test split
- Model comparison with visualization
- Feature importance analysis

### 3. Anomaly Detection
- Isolation Forest for extreme weather detection
- Identified 5% of records as anomalies
- Country-level anomaly distribution

### 4. Weather Comfort Index (Custom Metric)
A 0-100 score combining:
- Temperature (35% weight — ideal 22°C)
- Humidity (20% — ideal 40-60%)
- Wind (15% — lower is better)
- Visibility (15% — higher is better)
- Air Quality (15% — lower AQI is better)

Top cities ranked by comfort.

### 5. Spatial Analysis
- Country-level weather aggregation
- Temperature vs latitude visualization
- Hottest, coldest, wettest, and cleanest air rankings
- Country-level correlation analysis

---


## 🔧 Setup & Installation

### Prerequisites
- Python 3.12+
- pip

### Install dependencies
```bash
pip install -r requirements.txt