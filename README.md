# 📊 Nexora Inc. — Finance Budget vs Actuals Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

A fully interactive 3-page executive finance dashboard built in Power BI, backed by a MySQL database. Tracks $5M in annual budget across 5 departments with variance analysis, heatmap reporting, and 2025 forecasting.

---

## 📸 Dashboard Preview

### Page 1 — Executive Summary
> KPI cards, monthly actuals vs budget chart, department spend breakdown, quarterly summary

### Page 2 — Department Analysis
> Variance heatmap matrix, cost category breakdown, OPEX vs CAPEX donut chart

### Page 3 — Forecast & 2025 Planning
> 2024 vs 2025 comparison, department forecast table, key insights commentary

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| MySQL | Database design, data storage and simulation |
| Power BI Desktop | Dashboard design and visualization |
| Power Query | Data connection, cleaning and transformation |
| DAX | Business measures and calculations |
| Star Schema | Data modeling |

---

## 🗄️ Data Model

5-table Star Schema:

```
dim_date          → 366 rows  (date dimensions)
dim_department    → 5 rows    (Engineering, Marketing, Operations, HR, Sales)
dim_cost_category → 6 rows    (Salaries, Marketing, Travel, Software, Infrastructure, Training)
fact_actuals      → 633 rows  (daily transactions with vendor and description)
fact_budget       → 288 rows  (monthly budget allocations per dept/category)
```

### Relationships
```
dim_date[date_key]         → fact_actuals[date_key]
dim_department[dept_id]    → fact_actuals[dept_id]
dim_cost_category[cat_id]  → fact_actuals[category_id]
dim_department[dept_id]    → fact_budget[dept_id]
dim_cost_category[cat_id]  → fact_budget[category_id]
```

> Note: dim_date is NOT connected to fact_budget — budget is month-level only, not daily.

---

## 📐 DAX Measures

### Foundation
```dax
Total Actuals = SUM(fact_actuals[actual_amt])

Total Budget = SUM(fact_budget[budget_amt])
```

### Variance & Performance
```dax
Variance Amt = [Total Budget] - [Total Actuals]

Budget Utilization % = DIVIDE([Total Actuals], [Total Budget], 0)

Variance % = 
DIVIDE(
    [Monthly Budget] - [Total Actuals],
    [Monthly Budget],
    0
)
```

### Time Intelligence
```dax
YTD Actuals = CALCULATE([Total Actuals], DATESYTD(dim_date[full_date]))

YTD Budget = 
CALCULATE(
    [Total Budget],
    FILTER(
        fact_budget,
        fact_budget[month_num] <= MAX(dim_date[month_num])
        && fact_budget[year] = MAX(dim_date[year])
    )
)

Monthly Budget = 
CALCULATE(
    SUM(fact_budget[budget_amt]),
    FILTER(
        fact_budget,
        fact_budget[month_num] = MAX(dim_date[month_num])
        && fact_budget[year] = MAX(dim_date[year])
    )
)
```

### Forecasting
```dax
Next Year Budget Forecast =
SUMX(
    VALUES(dim_date[month_num]),
    CALCULATE([Total Actuals]) * 1.10
)

Budget Increase = [Next Year Budget Forecast] - [Total Actuals]

Growth Rate % = 
DIVIDE(
    [Next Year Budget Forecast] - [Total Actuals],
    [Total Actuals],
    0
)
```

---

## 🔍 Key Insights From The Data

| Finding | Detail |
|---------|--------|
| Engineering overspent April | -21.8% over budget |
| Marketing overspent June | -33.65% over budget |
| Marketing overspent July | -37.93% over budget |
| Marketing overspent August | -26.30% over budget |
| Operations overspent September | -18.57% over budget |
| Overall company variance | +7.03% under budget |
| Salaries dominate spend | 94.52% OPEX vs 5.48% CAPEX |

---

## 🎨 Design System

```
Canvas Background  →  #0D1B2A  (dark navy)
Card Background    →  #0f2132
Border             →  #1a2d45
Teal (actuals)     →  #00D4AA
Blue (budget)      →  #4F9EFF
Orange (over budget) → #FF6B35
Yellow (forecast)  →  #FFD166
```

Each page has its own color identity:
```
Page 1 Executive Summary    → Teal header
Page 2 Department Analysis  → Blue header
Page 3 Forecast & Planning  → Yellow header
```

---

## 📁 Repository Structure

```
nexora-finance-dashboard/
│
├── data/
│   ├── dim_date.csv
│   ├── dim_department.csv
│   ├── dim_cost_category.csv
│   ├── fact_actuals.csv
│   └── fact_budget.csv
│
├── sql/
│   └── nexora_finance_schema.sql
│
├── screenshots/
│   ├── page1_executive_summary.png
│   ├── page2_department_analysis.png
│   └── page3_forecast_planning.png
│
├── Nexora_Finance_Dashboard.pbix
└── README.md
```

---

## 🚀 How to Run This Project

1. **Set up MySQL database**
```sql
CREATE DATABASE nexora_finance;
-- Then run nexora_finance_schema.sql
```

2. **Import CSV data** into the 5 tables

3. **Open Power BI Desktop**

4. **Connect to MySQL**
```
Get Data → MySQL Database
Server: localhost
Database: nexora_finance
```

5. **Open Nexora_Finance_Dashboard.pbix**

---

## 💡 What I Learned

- How to design a **Star Schema** data model from scratch
- Why **fact_budget** cannot connect to **dim_date** (granularity mismatch)
- How **filter context** works in DAX vs explicit CALCULATE filters
- How to use **SUMX** to fix total row calculation problems
- How to build a **variance heatmap matrix** with conditional formatting
- How **YTD measures** behave differently with and without a date slicer
- Real company workflow: MySQL → Power Query → DAX → Dashboard

---

## 👤 Author

Built as a portfolio project to demonstrate end-to-end business intelligence skills.

**Skills demonstrated:** MySQL · Power BI · Power Query · DAX · Data Modeling · Dashboard Design · Financial Analysis

---

⭐ If you found this project useful, please give it a star!
