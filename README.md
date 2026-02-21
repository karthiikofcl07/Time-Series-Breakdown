# 🛒 Retail Sales Time Series Analysis

## 📌 Project Overview

This project performs a comprehensive time series analysis on retail sales data using the Walmart Sales Forecasting dataset.

The objective is to analyze historical sales patterns, identify trends and seasonality, evaluate store performance, and generate short-term sales forecasts.

This project demonstrates practical applications of time series analysis in a real-world retail business scenario.

---

## 🎯 Objectives

- Analyze historical retail sales data
- Identify long-term trends
- Detect seasonal patterns
- Perform moving average smoothing
- Decompose time series components
- Evaluate store-wise performance
- Forecast future sales using exponential smoothing

---

## 📊 Dataset Information

**Dataset:** Walmart Sales Forecasting (Kaggle)

### Key Columns:

- `Store` – Store ID
- `Dept` – Department ID
- `Date` – Weekly sales date
- `Weekly_Sales` – Sales revenue
- `IsHoliday` – Holiday indicator

The dataset contains historical weekly sales records across multiple stores.

---

## 🛠 Tools & Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook

---

## 🔎 Project Workflow

### 1️⃣ Data Loading & Preprocessing

- Imported dataset using Pandas
- Converted Date column to datetime format
- Sorted data chronologically
- Checked for missing values

---

### 2️⃣ Monthly Aggregation

Weekly sales were aggregated into monthly totals to better visualize long-term patterns.

---

### 3️⃣ Trend Analysis

A time series line plot was used to observe overall sales behavior over time.

**Observation:**

- Strong recurring seasonal spikes
- Sales increase during holiday periods
- Slight upward long-term growth

---

### 4️⃣ Moving Average Smoothing

A 3-month rolling average was applied to smooth short-term fluctuations and highlight the underlying trend.

---

### 5️⃣ Seasonal Decomposition

Time series decomposition was performed to separate:

- Trend Component
- Seasonal Component
- Residual Component

This allowed clear visualization of recurring seasonal patterns.

---

### 6️⃣ Store Performance Analysis

Sales were aggregated by store to identify high-performing locations.

**Key Insight:**
A small number of stores contribute significantly to total revenue.

---

### 7️⃣ Sales Forecasting

Exponential Smoothing was used to forecast the next 6 months of sales.

The forecast follows established seasonal patterns, indicating stable future performance.

---

## 📈 Key Insights

- Retail sales show consistent annual seasonality
- Holiday periods strongly influence revenue spikes
- Sales trend shows gradual long-term growth
- Store performance varies significantly
- Short-term forecasting aligns with historical behavior

---

---

## 💡 Business Relevance

Understanding sales trends and seasonality enables:

- Better inventory planning
- Improved staffing decisions
- Strategic marketing during peak seasons
- Data-driven revenue forecasting

This analysis provides foundational insights for retail decision-making.

---

## 🏁 Conclusion

This project successfully demonstrates:

- Practical time series analysis techniques
- Seasonal pattern detection
- Forecasting methods
- Business insight extraction from retail data

The workflow highlights how historical data can be transformed into actionable business intelligence.

---

## 👤 Author

Karthikeyan Thirunavukkarasu
Aspiring Data Analyst | Elevvo Intern
