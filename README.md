# 🎬 Cinema Audience Forecasting

Time-series forecasting project to predict daily theatre audience using multi-source booking data (POS + online platforms).

##  Overview
- Forecast daily audience for each theatre
- Data includes bookings, visits, theatre metadata, and calendar info
- Combines historical trends, seasonality, and theatre-level behavior

##  Approach
- Performed EDA to identify weekly seasonality and demand patterns  
- Engineered features:  
  - Temporal → day of week, month, weekend  
  - Historical → rolling means (30-day), activity trends  
  - Theatre-level → encoded ID, capacity proxy  
- Applied leakage-safe transformations using shifted rolling windows  

##  Models
- XGBoost (Tweedie loss)  
- LightGBM (Tweedie loss)  
- ExtraTrees Regressor  
- Final prediction via weighted ensemble (blending)

##  Validation
- Time-based split (last 2 weeks)  
- Metrics: RMSE, R²  
- Hyperparameter tuning using RandomizedSearchCV with TimeSeriesSplit  

##  Output
- Final predictions generated and saved as `submission.csv`  
- Ensemble approach improves generalization and stability  

##  Tech Stack
- Python, Pandas, NumPy  
- Scikit-learn, XGBoost, LightGBM  
- Matplotlib, Seaborn  

---

💡 Focus: Feature engineering + ensemble learning for robust time-series forecasting
