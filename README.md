<div align="center">

# 📊 Retail Sales Intelligence Platform
### *Advanced Time Series Analytics & Forecasting Engine*

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Analytics-4B8BBE?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-28a745?style=for-the-badge)

<br>

> **Transforming 3 years of Walmart's retail data into actionable business intelligence — uncovering $M-level seasonal patterns, store performance gaps, and 6-month revenue forecasts with statistical precision.**

<br>

[🔍 View Analysis](#-project-workflow) • [📈 Key Findings](#-key-findings--business-impact) • [🚀 Quick Start](#-quick-start) • [💼 Business Value](#-business-value)

</div>

---

## 🎯 Problem Statement

Retail chains lose millions annually due to poor inventory planning, understaffing during peak seasons, and reactive (rather than predictive) decision-making. This project answers three critical business questions:

| Business Question | Analytical Method | Outcome |
|---|---|---|
| *When will sales peak next quarter?* | Exponential Smoothing Forecast | 6-month forward projection |
| *Which stores underperform vs. potential?* | Store-wise aggregation & ranking | Performance gap identification |
| *Is growth real or just seasonal noise?* | STL Decomposition | Trend isolation from seasonality |

---

## 🏗️ Architecture & Workflow

```
Raw Walmart Data (.csv)
        │
        ▼
┌─────────────────────┐
│  Data Preprocessing │  ── Date parsing, null checks, type casting
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Feature Engineering│  ── Monthly aggregation, holiday flagging
└─────────┬───────────┘
          │
        ┌─┴──────────────────────────┐
        │                            │
        ▼                            ▼
┌──────────────────┐      ┌──────────────────────┐
│  Trend Analysis  │      │  Store Performance   │
│  + MA Smoothing  │      │  Ranking & Segmentation│
└────────┬─────────┘      └───────────┬──────────┘
         │                            │
         ▼                            │
┌──────────────────┐                  │
│  STL Decomposition│                 │
│  Trend/Season/   │                  │
│  Residual        │                  │
└────────┬─────────┘                  │
         │                            │
         └──────────┬─────────────────┘
                    ▼
         ┌──────────────────┐
         │  Forecasting     │  ── Holt-Winters Exponential Smoothing
         │  (6-Month Ahead) │
         └──────────────────┘
```

---

## 📁 Project Structure

```
retail-sales-analysis/
│
├── 📓 notebooks/
│   └── retail_sales_analysis.ipynb    # Main analysis notebook
│
├── 📊 data/
│   └── walmart_sales.csv              # Source dataset (Kaggle)
│
├── 📈 outputs/
│   ├── trend_analysis.png
│   ├── moving_average.png
│   ├── decomposition_plot.png
│   ├── store_performance.png
│   └── forecast_chart.png
│
├── 📄 requirements.txt
└── 📖 README.md
```

---

## 🔬 Methodology Deep Dive

### 1. Data Preprocessing
- Loaded **421,570+ weekly sales records** spanning 45 stores
- Converted date fields to `datetime64` and sorted chronologically
- Validated data integrity — no missing values in critical columns
- Feature engineered: holiday multiplier flag, monthly aggregation buckets

### 2. Trend Analysis
Monthly sales aggregation smoothed micro-fluctuations to expose the macro trend. Identified a **gradual upward revenue trajectory** punctuated by sharp Q4 spikes — consistent with retail seasonality.

### 3. Moving Average Smoothing
Applied a **3-month rolling window** to separate signal from noise:
```python
monthly_sales['MA_3'] = monthly_sales['Weekly_Sales'].rolling(window=3).mean()
```
This revealed the underlying trend cleaner than raw data — critical for strategy planning.

### 4. STL Decomposition
Decomposed the time series into three statistically independent components:
- **Trend** — Long-term growth direction
- **Seasonality** — Recurring annual cycle (peak: Nov–Dec, trough: Jan–Feb)
- **Residuals** — Random noise and anomalies

### 5. Store Performance Segmentation
Ranked all 45 stores by total revenue contribution. Discovered a **Pareto-like distribution** — top 20% of stores generating ~60% of total revenue — flagging high-priority locations for investment and low performers for operational review.

### 6. Forecasting Model
Deployed **Holt-Winters Exponential Smoothing** to generate a 6-month forecast:
```python
from statsmodels.tsa.holtwinters import ExponentialSmoothing

model = ExponentialSmoothing(
    monthly_sales['Weekly_Sales'],
    trend='add',
    seasonal='add',
    seasonal_periods=12
)
forecast = model.fit().forecast(6)
```
The forecast aligns with historical seasonal patterns — validating model reliability.

---

## 📊 Key Findings & Business Impact

```
┌─────────────────────────────────────────────────────────────┐
│                    EXECUTIVE SUMMARY                        │
├─────────────────────────────────────────────────────────────┤
│  📈  Sales Growth     │  Consistent upward trend YoY        │
│  🎄  Peak Season      │  Nov–Dec drives highest spikes      │
│  🏪  Top Stores       │  Top 9 of 45 = majority of revenue  │
│  📉  Low Season       │  Jan–Feb = inventory opportunity    │
│  🔮  6M Forecast      │  Follows established seasonal curve │
└─────────────────────────────────────────────────────────────┘
```

**Strategic Recommendations derived from analysis:**

- **Inventory:** Pre-stock 8–10 weeks before November peak based on forecast curves
- **Staffing:** Scale workforce 40–60% in Q4; reduce in Q1 to control costs
- **Marketing:** Launch campaigns 3–4 weeks before predicted revenue inflection points
- **Store Strategy:** Investigate operational differences between top and bottom performers

---

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.10+
Jupyter Notebook or JupyterLab
```

### Installation
```bash
# Clone the repository
git clone https://github.com/karthikeyan-t/retail-sales-analysis.git
cd retail-sales-analysis

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook notebooks/retail_sales_analysis.ipynb
```

### Requirements
```txt
pandas>=2.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
statsmodels>=0.14.0
jupyter>=1.0.0
numpy>=1.24.0
```

---

## 💼 Business Value

This analysis framework is directly applicable to:

| Use Case | Impact |
|---|---|
| **Demand Forecasting** | Reduce overstock & stockout costs |
| **Resource Planning** | Optimize headcount and shift scheduling |
| **Marketing ROI** | Time campaigns to demand inflection points |
| **Store Benchmarking** | Identify best practices from top performers |
| **Budget Planning** | Data-backed quarterly revenue projections |

---

## 📡 Dataset

**Source:** [Walmart Sales Forecasting — Kaggle](https://www.kaggle.com/c/walmart-recruiting-store-sales-forecasting)

| Field | Description |
|---|---|
| `Store` | Store ID (1–45) |
| `Dept` | Department ID |
| `Date` | Week start date |
| `Weekly_Sales` | Revenue for that week |
| `IsHoliday` | Boolean holiday week flag |

---

## 🧠 Skills Demonstrated

`Time Series Analysis` · `Statistical Decomposition` · `Forecasting Models` · `Data Visualization` · `Business Intelligence` · `Python` · `Pandas` · `Statsmodels` · `Exploratory Data Analysis` · `Retail Analytics`

---

## 🔭 Future Scope

- [ ] Integrate external factors (fuel prices, CPI, unemployment) as regressors
- [ ] Implement SARIMA / Prophet models for improved forecast accuracy
- [ ] Build an interactive Streamlit dashboard for real-time exploration
- [ ] Add anomaly detection layer to flag abnormal sales weeks
- [ ] Automate pipeline to refresh forecasts with new weekly data

---

## 👤 Author

<div align="center">

**Karthikeyan Thirunavukkarasu**
*Data Analyst | Elevvo Intern*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail)](mailto:your@email.com)

*Open to Data Analyst / Business Analyst / Data Science roles*

</div>

---

<div align="center">

*If this project helped you or sparked ideas, consider giving it a ⭐*

**Made with 📊 data, 🧠 curiosity, and ☕ coffee**

</div>
