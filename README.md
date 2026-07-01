# 📊 BFSI & Equity Markets Data Analytics Portfolio

Welcome to my portfolio! This repository contains production-ready data analytics solutions explicitly tailored for the Banking, Financial Services, and Insurance (BFSI) sectors.

---

## 📈 1. BFSI Wealth Management Sales Tracker (Power BI)
* **Objective:** Diagnose localized business performance trends and systematic investment plan (SIP) cancellation anomalies across regional branches.
* **Tech Stack:** Power BI Desktop, Power Query, DAX (Data Analysis Expressions).
* **Data Modeling:** Designed an optimized relational **Star Schema** connecting a central transactional fact table (`Sales_Data`) to independent master lookup dimension tables (`Branch_Master` and `Calendar`).
* **Implementation:** Cleaned headers using Power Query, set up active `1:*` cross-filtering, and authored dynamic DAX metrics (`CALCULATE`, `COUNTA`, `DIVIDE`) to isolate YoY registration trends.

---

## 🐍 2. Equity Portfolio Performance & Benchmark Analyzer (Python)
* **Objective:** Structure and manage an automated script to calculate real-time portfolio returns and individual valuations against market indices.
* **Tech Stack:** Python 3, Pandas, yfinance API, Matplotlib.
* **Implementation:** Built Python DataFrames to automate total cost-basis metrics, integrated live web scrapes via `yfinance` to grab daily equity close data, and used Matplotlib to plot outperformance metrics.

---

## 🗄️ 3. Relational Compliance Risk & Audit Monitor (SQL)
* **Objective:** Engineer an operational database logging system to capture internal compliance exception lifecycles and highlight unresolved risk parameters.
* **Tech Stack:** SQLite Engine, Relational SQL, Data Aggregations.
* **Implementation:** Formulated multi-layer structural analytical data queries utilizing conditional filter clauses (`WHERE`), chronological sorting (`ORDER BY`), and multi-field aggregations (`COUNT`, `AVG`) to track organizational cycle resolution times by business segments.
