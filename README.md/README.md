# PRDA-01 | Startup Profit Analysis

## 📌 Project Overview

This project analyzes startup financial data to understand the relationship between **R&D Spend, Administration Spend, Marketing Spend, State, and Profit**.

The project combines **Python-based statistical and regression analysis** with an interactive **Power BI dashboard** to identify the key factors associated with startup profitability and generate business insights.

## 🎯 Business Objective

The primary objectives of this analysis are to:

- Analyze startup profitability across different states.
- Understand the relationship between R&D, Administration, and Marketing spending and Profit.
- Identify which spending category has the strongest relationship with Profit.
- Build a multiple linear regression model to predict startup Profit.
- Evaluate the performance of the regression model.
- Present the findings through an interactive Power BI dashboard.

## 📊 Dataset

The dataset contains **50 startup records** with the following variables:

| Column | Description |
|---|---|
| `RD_Spend` | Investment in Research & Development |
| `Administration` | Administrative expenditure |
| `Marketing_Spend` | Marketing expenditure |
| `State` | Startup location/state |
| `Profit` | Startup profit |

### Data Quality

- **Records:** 50
- **Columns:** 5
- **Missing values:** None

## 🛠️ Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Scikit-learn, Statsmodels
- **Jupyter Notebook**
- **Power BI**
- **Excel/CSV**
- **GitHub**

## 🔍 Analysis Performed

### 1. Exploratory Data Analysis

- Dataset dimensions
- Data types
- Missing-value checks
- Descriptive statistics
- Profit analysis
- State-wise analysis

### 2. Correlation Analysis

| Variable | Correlation with Profit |
|---|---:|
| R&D Spend | **0.973** |
| Marketing Spend | **0.748** |
| Administration | **0.201** |

R&D Spend shows the strongest positive relationship with Profit in this dataset.

### 3. State-wise Analysis

#### Total Profit

| State | Total Profit |
|---|---:|
| New York | **$1.93M** |
| Florida | **$1.90M** |
| California | **$1.77M** |

New York generated the highest total Profit among the three states.

#### Average Profit

| State | Average Profit |
|---|---:|
| Florida | **$118.77K** |
| New York | **$113.76K** |
| California | **$103.91K** |

Florida had the highest average Profit per startup.

## 🤖 Regression Analysis

A **Multiple Linear Regression** model was developed using R&D Spend, Administration, and Marketing Spend as independent variables and Profit as the dependent variable.

### Regression Equation

**Profit = 54,071.88 + 0.8038 × R&D Spend − 0.0679 × Administration + 0.0312 × Marketing Spend**

### Model Performance

| Metric | Result |
|---|---:|
| MAE | **6,979.15** |
| MSE | **80,926,321.22** |
| RMSE | **8,995.91** |
| Test R² | **0.9001** |
| OLS R² | **0.951** |
| Adjusted R² | **0.948** |

The test-set R² of approximately **0.90** indicates that the model explains about 90% of the variation in the test-set Profit values.

## 📈 Feature Importance & Statistical Findings

Standardized coefficients were approximately:

- **R&D Spend:** 0.918
- **Marketing Spend:** 0.083
- **Administration:** -0.019

R&D Spend was the dominant predictor in the regression analysis.

Variance Inflation Factor (VIF) analysis did not indicate severe multicollinearity among the predictors.

## 💡 Key Business Insights

1. **R&D Spend has the strongest relationship with Profit**, with a correlation of approximately 0.973.
2. **Marketing Spend also shows a meaningful positive relationship** with Profit, with a correlation of approximately 0.748.
3. **Administration Spend has a comparatively weak relationship** with Profit, with a correlation of approximately 0.201.
4. **New York has the highest total Profit**, generating approximately $1.93M across the analyzed startups.
5. **Florida has the highest average Profit**, at approximately $118.77K per startup.
6. The regression model demonstrates **strong predictive performance**, with a test R² of approximately 0.90.

> **Note:** Correlation and regression results indicate statistical relationships and predictive patterns. They should not be interpreted as proof that increasing a particular type of spending directly causes Profit to increase.

## 📊 Power BI Dashboard

The Power BI dashboard provides an interactive view of startup profitability.

### Dashboard Features

- Total Profit KPI
- Average Profit KPI
- Total R&D Spend KPI
- Total Marketing Spend KPI
- R&D Spend vs Profit
- Marketing Spend vs Profit
- Total Profit by State
- Average Profit by State
- State slicer for interactive filtering

### Dashboard Preview

![Startup Profit Analysis Dashboard](powerbi/startup_profit_analysis_dashboard.png)

## 📁 Project Structure

```text
PRDA-01_Profit_Analysis/
│
├── data/
│   ├── profit_analysis_capstone.csv
│   └── startups.csv
│
├── python/
│   └── PRDA-01_Profit_Analysis.ipynb
│
├── powerbi/
│   ├── PRDA-01_Startup_Profit_Analysis.pbix
│   └── startup_profit_analysis_dashboard.png
│
└── README.md
```

## 🚀 Project Workflow

```text
Raw Startup Data
       ↓
Data Cleaning & Validation
       ↓
Exploratory Data Analysis
       ↓
Correlation Analysis
       ↓
State-wise Profit Analysis
       ↓
Multiple Linear Regression
       ↓
Model Evaluation
       ↓
Business Insights
       ↓
Power BI Dashboard
       ↓
GitHub Portfolio
```

## 📌 Conclusion

The analysis indicates that **R&D Spend is the strongest predictor of startup Profit** within this dataset, while Marketing Spend also demonstrates a positive relationship with profitability.

The combination of Python statistical analysis, regression modeling, and Power BI visualization provides an end-to-end analytical workflow from raw data to business insights.

## 👩‍💻 Project Author

**Shirshika**

Data Analytics Portfolio Project — PRDA-01

**Skills demonstrated:**  
Python | Pandas | Data Analysis | Statistical Analysis | Regression | Data Visualization | Power BI | Business Intelligence
