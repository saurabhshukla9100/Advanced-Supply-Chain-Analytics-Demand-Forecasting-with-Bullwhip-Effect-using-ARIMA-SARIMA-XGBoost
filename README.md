# Advanced-Supply-Chain-Analytics-Demand-Forecasting-with-Bullwhip-Effect-using-ARIMA-SARIMA-XGBoost
Advanced supply chain analytics project focusing on demand forecasting under the Bullwhip Effect. Includes statistical (ARIMA, SARIMA) and machine learning (XGBoost) models with feature engineering for improved accuracy.

This project focuses on **forecasting demand in a supply chain** while considering the **Bullwhip Effect**.  
We use **classical time-series models (ARIMA, SARIMA)** and **machine learning models (XGBoost)** to compare performance.

---

## 📊 Dataset
- Original dataset: Daily sales of a retailer (5 years).  
- Preprocessing:
  - Renamed `sales → retailer_demand`
  - Set `date` as time index  
- **Bullwhip Simulation**:
  - `wholesaler_orders` generated from `retailer_demand`
  - `manufacturer_orders` generated from `wholesaler_orders`

---

## 🔄 Bullwhip Effect
The **Bullwhip Effect** shows how demand variability amplifies as we move upstream in the supply chain.  

- Retailer demand is the base input.  
- Wholesaler and manufacturer orders are simulated.  
- Feature engineering captures this amplification through ratios and lag features.  

![Bullwhip Effect Plot](results/bullwhip_effect.png)

---

## ⚙️ Methods
We tested three models for forecasting:

1. **ARIMA** → baseline statistical model  
2. **SARIMA** → accounts for seasonality (weekly patterns)  
3. **XGBoost** → machine learning model using lagged features, rolling stats, and bullwhip ratios  

---

## 🔧 Feature Engineering
Features engineered for ML models:
- Lag features (`t-1`, `t-2`, `t-3`)  
- Rolling statistics (3-day mean/std, 7-day mean/std)  
- Ratios (`wholesaler/retailer`, `manufacturer/wholesaler`)  

---

## 📈 Results

### Model Comparison
| Model   | MAE | RMSE | MAPE |
|---------|-----|------|------|
| ARIMA   | …   | …    | …    |
| SARIMA  | …   | …    | …    |
| XGBoost | …   | …    | …    |

*(Fill in with your metrics from `model_comparison_metrics.csv`)*

### Forecast Plots
- **Actual vs ARIMA Forecast**
- **Actual vs SARIMA Forecast**
- **Actual vs XGBoost Forecast**
- **Comparison of All Models**

![Forecast Comparison](results/comparison.png)

---

## 📂 Repository Structure
