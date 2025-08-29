# 🏡 California Housing Price Predictor (XGBoost + Streamlit)

## 📖 Introduction
Housing prices are influenced by multiple factors such as location, age of the house, number of rooms, population in the area, and proximity to the ocean.  
This project applies **machine learning** to predict housing prices in California, helping real estate companies, investors, and policymakers make data-driven decisions.  
By using **XGBoost**, a powerful boosting algorithm, the model captures complex relationships between housing features and market value.

---

## 📌 Project Workflow

### 1. Define the Problem
- **Goal:** Predict `median_house_value` (continuous variable).  
- **Type:** Supervised Regression problem.  

### 2. Dataset
Features include:
- `longitude`, `latitude` → Location  
- `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`  
- `ocean_proximity` (categorical)  
- Target → `median_house_value`  

### 3. Preprocessing
- Filled missing values in `total_bedrooms` using **median**.  
- Converted `ocean_proximity` into dummy variables (`pd.get_dummies`).  

### 4. Model Training
- Used **XGBRegressor** (`objective="reg:squarederror"`)  
- Hyperparameters tuned:
  - `learning_rate`: `[0.01, 0.05, 0.1]`  
  - `n_estimators`: `[100, 300, 500]`  
  - `max_depth`: `[3, 5, 7]`  
- Performed **5-fold cross-validation**.  

### 5. Evaluation
- Metrics used:  
  - **RMSE (Root Mean Squared Error)**  
  - **R² Score**  

---

## 📊 Visualizations

### 🔹 1. Correlation Heatmap of Features
Shows how input features relate to each other and to the target variable.
![Correlation Heatmap](Images/Correlation_Heatmap.png)

---

### 🔹 2. Feature Importance (XGBoost)
Highlights which features impact housing prices the most.  
![Feature Importance](Images/Feature_important_in_XGboost.png)

---

### 🔹 3. Predicted vs Actual Prices
Checks how well predictions align with true values.  
![Predicted vs Actual](Images/Income_vs_house_sale.png)

---

### 🔹 4. Residual Distribution
Residual = (Actual - Predicted).  
If normally distributed around 0 → model is well-fitted.  
![Residual Distribution](Images/Distribution_of_house_price.png)

---

### 🔹 6. Streamlit App Screenshot
User-friendly interface for making predictions.  
![Streamlit App](Images/House_price.png)

---

## ✅ Conclusion
This project demonstrates how **machine learning** can be applied to predict real estate prices with high accuracy.  
By combining **XGBoost regression**, **cross-validation**, and a simple **Streamlit interface**, the solution provides both predictive power and usability.  
The approach can be extended to other regions or enriched with more features to further improve predictions.  

---# -Predicting-Housing-Prices-with-XGBoost
