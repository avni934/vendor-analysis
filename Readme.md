# 📊 End-to-End Vendor Performance & Inventory Analytics System

## 📌 Project Overview

This project is an end-to-end data analytics solution built to solve a real-world retail and wholesale business problem: **optimizing profitability through inventory, procurement, and vendor performance analysis**.

Unlike basic analytics projects, this solution implements a complete analytics pipeline—from ETL and SQL optimization on **10M+ records** to statistical hypothesis testing and an executive Power BI dashboard.

The project helps businesses identify underperforming brands, evaluate vendor dependency, optimize procurement strategies, and improve inventory efficiency using data-driven insights.

---

## 🎯 Business Objectives

- 📉 Identify underperforming brands requiring pricing or promotional adjustments.
- 🤝 Evaluate vendor performance based on sales and profitability.
- 📦 Analyze the impact of bulk purchasing on procurement costs.
- 📊 Improve inventory turnover and reduce holding costs.
- 📈 Compare profitability across vendors using statistical hypothesis testing.

---

# 🛠️ Tech Stack

| Category | Technologies |
|-----------|--------------|
| **Database** | SQLite |
| **Programming** | Python |
| **Libraries** | Pandas, SQLAlchemy, Matplotlib, Seaborn, SciPy |
| **SQL** | CTEs, Aggregations, Query Optimization |
| **Statistics** | T-Test, Confidence Intervals |
| **Business Intelligence** | Power BI, DAX, Power Query |

---

# ⚙️ Project Workflow

## 1️⃣ Data Ingestion & ETL

A production-ready ETL pipeline was developed to automate loading raw CSV files into SQLite.

### Features

- Automated CSV ingestion using SQLAlchemy
- Logging for execution monitoring and debugging
- Error handling and performance tracking
- Processed datasets containing **10+ million records (~2GB)**

---

## 2️⃣ SQL Query Optimization

To efficiently process large transactional datasets, Common Table Expressions (CTEs) were used.

### Optimization Highlights

- Aggregated purchases, freight, and sales separately
- Eliminated expensive joins on raw tables
- Reduced execution time from failing/stalling to **under one minute**
- Stored results in a `vendor_sale_summary` table for reporting

---

## 3️⃣ Feature Engineering & Statistical Analysis

Created business-focused metrics to generate actionable insights.

### Engineered Metrics

- Gross Profit
- Profit Margin
- Stock Turnover
- Sales-to-Purchase Ratio

### Statistical Analysis

- Independent Two-Sample T-Test
- 95% Confidence Interval Estimation
- P-value Analysis

---

## 4️⃣ Power BI Executive Dashboard

Built an interactive dashboard for business stakeholders.

### Dashboard Features

- KPI Cards
  - Total Sales
  - Purchase Cost
  - Gross Profit
  - Average Profit Margin

- Donut Chart
  - Vendor Purchase Contribution

- Funnel Chart
  - Lowest Stock Turnover Vendors

- Scatter Plot
  - High Margin & Low Sales Brands

- Interactive Filters
  - Vendor
  - Brand
  - Product Category

---

# 📈 Key Business Insights

## 📌 Vendor Dependency

- Only **10 vendors (out of 119)** contribute **65.69%** of total purchases.
- Highlights significant supplier dependency.

## 📌 Procurement Strategy

- Bulk purchasing reduces unit cost by approximately **72%**.
- Supports high-volume procurement decisions.

## 📌 Inventory Optimization

- Identified **198 brands** with:
  - High Profit Margins (>85%)
  - Low Sales Volume

These products are ideal candidates for promotional campaigns.

## 📌 Profitability Analysis

Statistical testing revealed:

- High-performing vendors average **~31%** profit margins.
- Low-performing vendors average **40–42%** profit margins.

This indicates premium products generate higher margins despite lower sales volumes.

---

# 📊 Dashboard Preview

![Dashboard Overview](dashboard.jpeg)
```

---

# 📂 Repository Structure

```text
├── data/                    # Raw CSV datasets
├── logs/                    # ETL execution logs
├── notebooks/               # EDA & Statistical Analysis
├── scripts/
│   ├── ingestion_db.py
│   └── get_vendor_summary.py
├── reports/                 # PDF report & presentation
├── dashboard.pbix           # Power BI dashboard
└── README.md
```

---

# 🚀 Getting Started

## Clone the Repository

```bash
git clone https://github.com/yourusername/vendor-performance-analytics.git
cd vendor-performance-analytics
```

## Install Dependencies

```bash
pip install pandas sqlalchemy matplotlib seaborn scipy
```

## Run ETL Pipeline

```bash
python scripts/ingestion_db.py
```

## Generate Vendor Summary

```bash
python scripts/get_vendor_summary.py
```

## Open Power BI Dashboard

Open **dashboard.pbix** using **Power BI Desktop**.

---

# 💼 Skills Demonstrated

- End-to-End Data Analytics
- ETL Pipeline Development
- SQL Query Optimization
- Data Cleaning & Transformation
- Exploratory Data Analysis (EDA)
- Statistical Hypothesis Testing
- Confidence Interval Analysis
- Business Intelligence
- Advanced DAX
- Power Query
- Data Storytelling

---

# 📌 Business Impact

This project demonstrates how data engineering, SQL optimization, statistical analysis, and business intelligence can be combined to solve real-world retail business problems.

The solution enables stakeholders to:

- Reduce procurement costs
- Identify vendor risks
- Improve inventory turnover
- Optimize pricing strategies
- Make data-driven business decisions

---

## 👩‍💻 Author

**Avni Jain**
