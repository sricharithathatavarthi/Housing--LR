# Housing Dataset - Linear Regression 🏠

This repository contains step-by-step tasks performed on the Housing dataset using **Google Colab**.  
The goal is to preprocess the dataset and apply a **Linear Regression model** to predict house prices.

---

## 📂 Contents
- `Housing.csv` → Original dataset
- `Housing-Regression.ipynb` → Colab notebook with preprocessing + regression
- `README.md` → This guide

---

## 🪜 Steps
1. **Import & Preprocess**  
   - Encode categorical features (yes/no → 1/0, furnishingstatus → one-hot)  

2. **Train-Test Split**  
   - Split dataset into 80% train, 20% test  

3. **Linear Regression Model**  
   - Fit model using `sklearn.linear_model.LinearRegression`  
   - Predict house prices  

4. **Evaluation**  
   - Metrics: MAE, MSE, R²  
   - Scatter plot of actual vs predicted prices  

5. **Interpretation**  
   - Coefficients show feature importance  

---

## ⚙️ How to Run
1. Open [Google Colab](https://colab.research.google.com/)  
2. Upload `Housing.csv`  
3. Run notebook `Housing-Regression.ipynb` step by step  

---

## 🎯 Next Steps
- Try **Polynomial Regression** for non-linear relationships  
- Compare with Decision Trees or Random Forests  
- Tune hyperparameters for improved accuracy  

---

## 👩‍💻 Author
Created by **Charitha** — learning ML & AI step by step 🚀
