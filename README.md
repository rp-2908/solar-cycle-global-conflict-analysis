# Solar Cycle & Global Conflict Correlation Analysis

**Heliobiology + Economics + Machine Learning**

An interdisciplinary project that investigates whether the ~11-year solar cycle (sunspot activity) correlates with global conflicts, while accounting for economic growth as a stabilizing factor.

## 📋 Project Overview
- **Time Period**: 1820–2025 (200+ years)
- **Data Sources**: Sunspot numbers (SIDC), Global GDP (Maddison Project), Interstate Wars (Correlates of War)
- **Objective**: Explore non-linear relationships using Machine Learning and test the "Heliobiology" hypothesis
- **Model**: Random Forest Regressor with lag features and recursive forecasting

## 🛠️ Technologies Used
- Python, Pandas, NumPy, Matplotlib, Seaborn
- Scikit-Learn (Random Forest Regressor)
- Feature Engineering: Lag features (`Sunspot_Lag1`, `War_Lag1`)
- Techniques: EDA, Correlation Analysis, Model Comparison (RF vs XGBoost), Recursive Prediction

## 📊 Data Sources
The dataset was **custom-built** by combining and aligning data from multiple reputable public sources:
- Sunspot numbers — SIDC (Royal Observatory of Belgium)
- Global GDP per capita & growth — Maddison Project Database
- Interstate War data — Correlates of War (COW) Project

## 📊 Key Findings
- Weak positive correlation between Sunspot Count and Active Wars (~0.10)
- Negative correlation with Global GDP Growth (~-0.11) — suggesting economy acts as a stabilizer
- Best performing model: Random Forest Regressor
- Generated recursive forecast for 2004–2025

## 📚 References & Inspiration
This project is heavily inspired by the research paper:

> **"Extraordinary Economic and Social Events Associated with the Solar Cycle Maximum"**  
> by **Mikhail Gorbanev** (January 2025)  
> MPRA Paper No. 123402  
> [Link to Paper](https://mpra.ub.uni-muenchen.de/123402/)

## 📁 Project Structure
├── Solar_Cycle_Global_Conflict_Analysis.ipynb
├── README.md
└── .gitignore
 


## 🚀 Key Learnings
- Handling noisy, non-stationary, small-sample time series data
- Importance of lag features in temporal prediction
- Interdisciplinary application of ML (Astronomy + Economics + Political Science)

---
**Built by Ramya Prajapati**  
