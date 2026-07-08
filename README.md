# 🏃 Treadmill Buyer Profile Analysis — AeroFit EDA

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)

> **Exploratory Data Analysis to identify buyer profiles and drive product & marketing strategy for AeroFit's treadmill product line.**

---

## 📌 Project Overview

AeroFit is a fitness equipment company with three treadmill models (KP281, KP481, KP781) targeting different customer segments. This project performs a comprehensive **EDA on 180 customer records** to uncover demographic patterns, behavioral correlations, and product preferences — delivering actionable business recommendations.

---

## 🎯 Business Problem

AeroFit's market team needed to understand:
- Which customer profiles are buying which treadmill?
- What demographic and behavioral factors drive product choice?
- How can marketing and product strategy be tailored to each segment?

---

## 📊 Dataset

| Feature | Type | Description |
|---|---|---|
| Product | Categorical | KP281, KP481, or KP781 |
| Age | Numerical | Customer age (18–50) |
| Gender | Categorical | Male / Female |
| Education | Numerical | Years of education (12–21) |
| MaritalStatus | Categorical | Single / Partnered |
| Usage | Numerical | Expected weekly treadmill uses (2–7) |
| Fitness | Numerical | Self-rated fitness level (1–5) |
| Income | Numerical | Annual income ($29,562–$106,903) |
| Miles | Numerical | Expected weekly miles (21–360) |

**Records:** 180 · **Missing values:** 0 · **Duplicates:** 0

---

## 🔍 Analysis Performed

### 1. Data Exploration & Quality Check
- Shape, dtypes, null check, duplicate check
- Statistical summary (mean, median, std, min, max) for all numerical features

### 2. Univariate Analysis
- Age distribution → most buyers are 18–30 years old
- Miles box plot → typical range 50–100 miles/week; outliers > 250 miles

### 3. Bivariate Analysis
- Product vs Gender → KP281 & KP481 skew male; KP781 skews female
- Product vs Age → younger buyers (18–25) prefer KP281; older (30+) prefer KP781
- Product vs Income → KP781 buyers have significantly higher incomes

### 4. Correlation Analysis
- **Income vs Miles: r = 0.58** (moderate positive)
- **Fitness vs Usage: r = 0.79** (strong positive)
- **Fitness vs Miles: r = 0.79** (strong positive)
- Heatmap visualization of all feature correlations

### 5. Conditional Probability Analysis
- 70% of male customers purchased KP281
- 60% of female customers purchased KP781
- **78% of KP781 buyers are high-income**
- 75% of customers with fitness level 5 purchased KP781
- 30% of low-income customers purchased KP281

### 6. Outlier Detection
- Box plots for Miles and Income
- Identified niche segment: highly active individuals (>250 miles/week)

---

## 💡 Key Insights & Recommendations

| Finding | Recommendation |
|---|---|
| KP281 dominates among younger, budget-conscious males | Target via social media (Instagram, TikTok) with affordability messaging |
| KP781 buyers are high-income, high-fitness females | Promote at premium fitness clubs; emphasize premium features |
| Income–Miles correlation (r=0.58) | Bundle accessories for high-income segments to increase LTV |
| Outliers: ultra-active customers (>250 miles) | Create a "Performance" tier product between KP481 and KP781 |
| 61% of buyers are single | Single-lifestyle marketing: personal goals, self-improvement angle |

---

## 📁 File Structure

```
📁 aerofit-eda-python/
├── aerofit_eda.ipynb         # Full Jupyter notebook with code + outputs
├── aerofit_eda.py            # Python script version
├── AeroFit_Treadmill.csv     # Dataset
├── report/
│   └── AeroFit_EDA_Report.pdf
└── README.md
```

---

## 🚀 How to Run

```bash
# Install dependencies
pip install pandas matplotlib seaborn numpy jupyter

# Run notebook
jupyter notebook aerofit_eda.ipynb
```

---

## 📸 Key Visualizations

- Age Distribution Histogram
- Miles Box Plot (with outliers)
- Product vs Gender Bar Chart
- Product vs Age Box Plot
- Correlation Heatmap (6×6)
- Outlier Detection Box Plot

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/abdul-rasheed-551814244)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sheikhabdulrasheed2003@gmail.com)
