# Solar Cycle & Global Conflict Correlation Analysis

**Heliobiology + Economics + Machine Learning**

An interdisciplinary project exploring the relationship between the ~11-year solar cycle (sunspot activity), global economic growth, and interstate conflicts over 200+ years.

## 📋 Project Overview
- **Time Period**: 1820 – 2025
- **Objective**: Test whether solar maximums correlate with increased global conflict and whether strong economic growth acts as a stabilizing factor.
- **Approach**: Custom dataset creation + Random Forest Regressor with lag features and recursive forecasting.

## 🛠️ Technologies Used
- Python, Pandas, NumPy, Matplotlib, Seaborn
- Scikit-Learn (Random Forest Regressor)
- Feature Engineering: Lag features (`Sunspot_Lag1`, `War_Lag1`)

## 📊 Data Sources
The dataset was **custom-built** by combining and aligning data from multiple reputable public sources:
- Sunspot numbers — SIDC (Royal Observatory of Belgium)
- Global GDP per capita & growth — Maddison Project Database
- Interstate War data — Correlates of War (COW) Project

## 📈 Key Findings
- Weak positive correlation between Sunspot Count and Active Wars (~0.10)
- Negative correlation with Global GDP Growth (~-0.11) — economy acts as a stabilizer
- Best Model: Random Forest Regressor
- Generated recursive forecast for 2004–2025

## 📚 References & Inspiration
This project draws heavy inspiration from:

> **"Extraordinary Economic and Social Events Associated with the Solar Cycle Maximum"**  
> by **Mikhail Gorbanev** (January 2025)  
> MPRA Paper No. 123402  
> [Link to Paper](https://mpra.ub.uni-muenchen.de/123402/)

## 📁 Project Structure
├── Solar_Cycle_Global_Conflict_Analysis.ipynb
├── README.md
└── .gitignore
 



## 🚀 Learnings
- Created a custom time-series dataset from multiple heterogeneous sources
- Handled non-stationary and noisy historical data
- Applied lag features and recursive prediction techniques

---
**Built by Ramya Prajapati**  
