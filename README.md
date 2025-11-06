# 🪙 Gold Price Prediction using Random Forest Regression 📈

## 🌟 Overview

This project implements a **Random Forest Regressor** model to forecast the price of the Gold ETF ($\text{GLD}$). It leverages key macroeconomic and commodity indicators to predict future price movements. This is a **Regression** problem that demonstrates comprehensive data preparation, correlation analysis, and robust predictive modeling in Python.

## 📂 Dataset and Features

The model is trained on historical market data, with the target being the Gold ETF Price.

| Feature | Description | Relationship to Gold ($\text{GLD}$) |
| :--- | :--- | :--- |
| **GLD** | Gold ETF Price | **Target Variable** (Continuous) |
| **SPX** | S\&P 500 Index Price | Stock market health indicator. |
| **USO** | US Oil Fund ETF Price | Crude oil price proxy. |
| **SLV** | Silver ETF Price | Precious metal with high positive correlation. |
| **EUR/USD** | Euro to US Dollar Exchange Rate | US Dollar strength indicator. |

## 🛠️ Key Steps

1.  **Data Cleaning:** Confirmed zero missing values.
2.  **Correlation Analysis:** Used a **Heatmap** to confirm relationships, noting the strong positive link between $\text{GLD}$ and $\text{SLV}$.
3.  **Data Splitting:** Divided the data into $\mathbf{80\%}$ training and $\mathbf{20\%}$ testing sets.
4.  **Model Training:** Applied the **Random Forest Regressor** (Scikit-Learn).
5.  **Evaluation:** Assessed performance using the $R^2$ Score.

## 📊 Results

The model's performance on the unseen test data indicates an extremely high degree of accuracy for forecasting the continuous GLD price.

| Metric | Score |
| :--- | :--- |
| **$\mathbf{R^2}$ Score** | **$\mathbf{0.9889}$** 🎯 |

**Interpretation:**
An $R^2$ score of $0.9889$ means that **$\mathbf{98.89\%}$ of the variance** in the Gold price is explained by the features included in the model, suggesting an excellent fit.

## ⚡ Tech Stack

| Tool/Library | Purpose |
| :--- | :--- |
| **Python** 🐍 | Core language. |
| **pandas, numpy** | Data manipulation and numerical operations. |
| **matplotlib, seaborn** | Data visualization and correlation heatmap. |
| **scikit-learn** | Random Forest Regressor and evaluation metrics. |

## 📈 Usage

This model can be used for financial analysis, backtesting trading strategies, and serving as a high-confidence predictive component in FinTech applications.
