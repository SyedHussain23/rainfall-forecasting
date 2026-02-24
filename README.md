# 🌧️ rainfall-forecasting

This project develops a **time series forecasting model** to predict monthly rainfall and estimate the highest daily rainfall for future months using historical climate data.

It demonstrates a complete **end-to-end forecasting pipeline**, including:

* Data loading and exploration
* Time series preprocessing
* Trend and seasonal analysis
* SARIMA model development
* Model evaluation and forecasting
* Visualization of predictions

The objective is to forecast rainfall for the next year and estimate peak rainfall within each month, supporting planning and disaster preparedness. 

---

## 📌 Project Overview

* **Problem Type:** Time Series Forecasting
* **Domain:** Climate / Environmental Analytics
* **Target Variable:** total_rainfall
* **Model Used:** SARIMA
* **Forecast Horizon:** 12 months

---

## 📊 Dataset

The project uses three rainfall datasets:

* Monthly Total Rainfall
* Monthly Highest Daily Rainfall
* Monthly Number of Rainy Days

Dataset link:
[https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1004-RainfallTS.zip](https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1004-RainfallTS.zip)

---

## 🔍 Exploratory Data Analysis

Key insights:

* Clear seasonal rainfall patterns
* Significant variability across months
* No major missing values
* Highest daily rainfall correlates with total rainfall

Seasonal decomposition confirmed:

* Trend component
* Seasonal periodicity
* Residual variability

---

## 🔧 Data Preprocessing

* Converted date column to datetime
* Set datetime index for time series modeling
* Visualized rainfall trends and seasonality
* Split dataset into training and testing (last 12 months)

---

## 🧠 Model Development

A **SARIMA model** was selected due to strong seasonality in rainfall data.

Model configuration:

```bash
SARIMA(1,1,1) × (1,1,1,12)
```

This captures:

* Autoregressive behavior
* Differencing for stationarity
* Moving average effects
* Monthly seasonal cycles

---

## 📈 Model Evaluation

Metrics used:

* RMSE: **100.30**
* MAE: **90.85**

The model captures seasonality but leaves room for accuracy improvement.

---

## 🔮 Forecasting

### 1️⃣ Total Monthly Rainfall

The SARIMA model forecasts rainfall for the next 12 months.

### 2️⃣ Highest Daily Rainfall

Estimated using:

* Historical ratio between daily peak rainfall and monthly total
* Applied to forecasted monthly rainfall

---

## 📊 Visualization

The project visualizes:

* Historical vs forecast rainfall
* Seasonal decomposition plots
* Highest daily rainfall predictions

---

## ⚠️ Challenges

* Parameter selection for SARIMA
* Forecast uncertainty
* Ratio-based estimation for daily peak rainfall
* Capturing extreme rainfall variability

---

## 🚀 Future Improvements

* Grid search for SARIMA parameters
* Prophet forecasting
* LSTM deep learning models
* Multivariate forecasting with climate indicators
* Extreme rainfall prediction model
* Prediction interval estimation

---

## 🚀 How to Run

```bash
git clone https://github.com/SyedHussain23/rainfall-forecasting
cd rainfall-forecasting
pip install -r requirements.txt
jupyter notebook rainfall-forecasting.ipynb
```

---

## 👨‍💻 Author

**Syed Hussain Abdul Hakeem**

* GitHub: [https://github.com/SyedHussain23](https://github.com/SyedHussain23)
* LinkedIn: [https://www.linkedin.com/in/syed-hussain-abdul-hakeem](https://www.linkedin.com/in/syed-hussain-abdul-hakeem)

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐.
