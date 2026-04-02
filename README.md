# 🚢 Titanic Survival Prediction — Complete Data Science Project

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Sklearn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![PowerBI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![SQL](https://img.shields.io/badge/SQL-SQLite-green)

## 📌 Project Overview
End-to-end Data Science project predicting Titanic passenger 
survival using Machine Learning, SQL, and interactive dashboards.

**Final Model Accuracy: 81.94% | ROC-AUC: 0.90**

---

## 🔧 Tech Stack
| Tool | Purpose |
|------|---------|
| Python + Pandas | Data manipulation |
| Matplotlib + Seaborn | Static visualizations |
| Plotly | Interactive visualizations |
| Scikit-learn | ML models + Pipeline |
| SQLite + SQL | Database + queries |
| Power BI | Business dashboard |
| GitHub | Version control |

---

## 📊 What I Did

### 1. Data Cleaning
- Handled missing values — Age (median), Embarked (mode)
- Dropped Cabin column (687 missing values)

### 2. Exploratory Data Analysis
- 6 static graphs — survival patterns by gender, class, age
- 5 interactive Plotly graphs — Sunburst, Scatter, Heatmap, Funnel

### 3. Feature Engineering
- Created `FamilySize` = SibSp + Parch + 1
- Created `IsAlone` feature
- Extracted `Title` from Name column (Mr, Mrs, Miss, Master)

### 4. Outlier Detection
- IQR Method — found 116 outliers in Fare
- Z-Score Method — found 20 extreme outliers
- Removed outliers → cleaner data

### 5. ML Models Compared
| Model | Accuracy |
|-------|----------|
| Random Forest | **81.94%** 🥇 |
| Logistic Regression | 78.77% |
| Decision Tree | 77.65% |
| KNN | 76.13% |
| SVM | 78.06% |

### 6. Model Evaluation
- Cross Validation (5-Fold) — 81.71% avg
- ROC-AUC Score — **0.90** 🏆
- GridSearchCV Tuning — best params found

### 7. ML Pipeline
- StandardScaler + Random Forest in one Pipeline
- Model saved as `titanic_model.pkl`

### 8. SQL Integration
- SQLite database created
- 5 complex queries — GROUP BY, CASE, AVG, ORDER BY

### 9. Power BI Dashboard
- 5 interactive visuals
- Slicers for Class and Gender filtering

---

## 🔑 Key Findings
- **Women had 68.85% survival rate vs 17.89% for men**
- **1st Class female survival rate — 96.3%!**
- **Family of 4 had highest survival — 72.73%**
- **Fare was most important feature (0.27 importance score)**
- Same passenger — only gender changed — survival drops from 64.7% to 8.6%!

---

## 📁 Project Structure
titanic-data-science/
├── titanic_final.ipynb  ← Main notebook
├── titanic_model.pkl    ← Saved ML model
├── titanic_dashboard.pbix ← Power BI file
├── titanic.db           ← SQLite database
├── train.csv            ← Training data
└── titanic_powerbi.csv  ← Cleaned data

---

## 🚀 How to Run
1. Clone this repo
2. Install requirements: pip install pandas numpy matplotlib 
   seaborn scikit-learn plotly
3. Open titanic_final.ipynb
4. Run all cells!