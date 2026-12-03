![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:0891B2&height=220&section=header&text=Telecom%20Expense%20Intelligence&fontSize=35&fontColor=FFFFFF&fontAlignY=35&desc=Cost%20Optimization%20and%20Billing%20Analytics&descSize=18&descAlignY=55)

<h3 align="center">AUDIT • ANALYZE • OPTIMIZE</h3>
<p align="center">Transforming Telecom Billing Data into Actionable Business Insights</p>

<p align="center">
  <img src="https://img.shields.io/badge/Billing_Records-5040-0891B2?style=for-the-badge" alt="5040 billing records"/>
  <img src="https://img.shields.io/badge/Unique_Lines-1680-0F172A?style=for-the-badge" alt="1680 unique lines"/>
  <img src="https://img.shields.io/badge/Dashboards-3-217346?style=for-the-badge" alt="3 dashboards"/>
  <img src="https://img.shields.io/badge/Data-Simulated-64748B?style=for-the-badge" alt="Simulated data"/>
</p>

<p align="center">
  <a href="Dataset/"><img src="https://img.shields.io/badge/View_Dataset-217346?style=for-the-badge" alt="Dataset"/></a>
  <a href="SQL_Queries/"><img src="https://img.shields.io/badge/SQL_Queries-4479A1?style=for-the-badge" alt="SQL queries"/></a>
  <a href="PowerBI/"><img src="https://img.shields.io/badge/Power_BI_Report-F2C811?style=for-the-badge" alt="Power BI report"/></a>
  <a href="Dashboard_Screenshots/"><img src="https://img.shields.io/badge/Dashboard_Previews-0891B2?style=for-the-badge" alt="Dashboard previews"/></a>
</p>

---

## 📌 Project Overview

**Telecom Expense & Cost Optimization Analysis** is a business analytics portfolio project that combines Telecom Expense Management (TEM) domain knowledge with Excel, MySQL, Power BI and DAX to investigate telecom spending, billing patterns, overages and plan usage.

**Analysis period:** November 2025 – January 2026  
**Dataset:** 5,040 billing records covering 1,680 unique telecom lines across three months.

> **Data disclaimer:** This project uses simulated telecom billing and usage data. The findings do not represent actual historical AT&T billing performance or realized client savings.

## 📑 Quick Navigation

- [Business Problem & Objectives](#-business-problem--objectives)
- [Executive KPI Snapshot](#-executive-kpi-snapshot)
- [Analytical Methodology](#-analytical-methodology)
- [Dashboard 1 — Telecom Expense Overview](#-dashboard-1--telecom-expense-overview)
- [Dashboard 2 — Billing Audit & Cost Optimization](#-dashboard-2--billing-audit--cost-optimization)
- [Dashboard 3 — Usage & Plan Optimization](#-dashboard-3--usage--plan-optimization)
- [Key Business Insights](#-key-business-insights)
- [Cost Optimization Recommendations](#-cost-optimization-recommendations)
- [Project Resources](#-project-resources)

---

## 🎯 Business Problem & Objectives

Enterprise telecom expenses can be difficult to monitor when billing, usage, plan information and line statuses must be reviewed together. Recurring overages and high-cost lines may indicate opportunities for investigation, but a high charge alone does not establish a billing error.

This project aims to:

- Monitor overall telecom expenses and monthly spending trends.
- Identify high-cost lines and overage charges for further investigation.
- Compare domestic and international usage and overages.
- Evaluate costs and data consumption across telecom plans.
- Identify potential opportunities for expense reduction and plan optimization.
- Present findings through interactive business intelligence dashboards.

---

## 📊 Executive KPI Snapshot

| KPI | Reported result |
|---|---:|
| Total telecom charges | 926.83K |
| Total overages | 129.70K |
| Overage share of telecom charges | Approximately 14% |
| Billing records | 5,040 |
| Unique telecom lines | 1,680 |
| Total domestic data usage | 93.89K GB |
| Analysis period | 3 months |
| Interactive Power BI dashboards | 3 |

**Key observation:** Overage charges account for approximately 14% of total telecom charges, making them a priority for further review. This percentage is not a savings estimate.

Monetary figures are presented in the units reported in the original project documentation; currency is not independently confirmed. K denotes thousands.

---

## 🛠️ Tools & Technologies

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)

| Tool | Application |
|---|---|
| Microsoft Excel | Data preparation and validation |
| MySQL | Data exploration, aggregation and analysis |
| Power BI | Data modeling, visualization and interactive reporting |
| DAX | KPI calculations and month-over-month comparisons |

## 🔄 Analytical Methodology

```mermaid
flowchart TD
    A[Simulated Telecom Billing Data] --> B[Excel Data Preparation and Validation]
    B --> C[MySQL Data Analysis]
    B --> D[Power BI Data Model]
    D --> E[DAX Measures and KPIs]
    E --> F[Expense Overview]
    E --> G[Billing Audit]
    E --> H[Usage and Plan Optimization]
    C --> I[Business Insights]
    F --> I
    G --> I
    H --> I
    I --> J[Cost Optimization Recommendations]
```

The diagram illustrates the analytical approach, rather than an automated data pipeline or verified live connection between MySQL and Power BI.

### Dataset — Business Data Categories

| Category | Analytical purpose |
|---|---|
| Billing month | Monthly trends and period comparisons |
| Telecom line identifier | Unique line counts and high-cost line analysis |
| Line status | Compare expenses across line statuses |
| Plan information | Plan-level charges and usage comparison |
| Telecom charges | Overall spending and average charges |
| Domestic and international overages | Identify additional charge patterns |
| Domestic and international data usage | Evaluate consumption and plan alignment |

These are business data categories, not an exact column-level schema. Refer to the [Excel dataset](Dataset/) for actual field names.

### SQL Analysis — Business Questions

| Business question | Analytical approach |
|---|---|
| How much is spent each month? | Aggregate charges by billing month |
| Which lines have the highest charges? | Aggregate and rank line-level charges |
| Which lines generate the most overages? | Aggregate and rank overage charges |
| How do domestic and international overages compare? | Compare aggregated overage categories |
| Which plans have higher average monthly charges? | Compare plan-level monthly line costs |
| How does data consumption vary across months and plans? | Aggregate domestic and international usage |

These questions describe the analysis scope; see [SQL scripts](SQL_Queries/) for the implemented queries.

---

## 📈 Dashboard 1 — Telecom Expense Overview

![Telecom Expense Overview](Dashboard_Screenshots/Dashboard_1_Overview.png)

**Objective:** Provide a high-level view of telecom spending and monthly expense movements.

| KPI | Value |
|---|---:|
| Total telecom charges | 926.83K |
| Total overages | 129.70K |
| Unique telecom lines | 1,680 |
| Domestic data usage | 93.89K GB |

**Visualizations**

- Telecom charges by plan
- Monthly telecom expense trend
- Month-over-month charge analysis
- Billing and line status filters

**Business value:** Supports expense monitoring and identification of periods and plans requiring further investigation.

---

## 🔍 Dashboard 2 — Billing Audit & Cost Optimization

![Billing Audit Dashboard](Dashboard_Screenshots/Dashboard_2_Billing_Audit.png)

**Objective:** Identify high-cost lines and prioritize overage investigations.

**Visualizations**

- Top 10 highest-cost lines
- Top 5 lines by overages
- Domestic versus international overages
- Total charges by line status

**Business value:** Helps prioritize lines and billing patterns for further investigation. Contractual rates and billing agreements should be reviewed before confirming overcharges.

---

## 📱 Dashboard 3 — Usage & Plan Optimization

![Usage and Plan Optimization](Dashboard_Screenshots/Dashboard_3_Usage_Optimization.png)

**Objective:** Understand data consumption and evaluate plan-level costs.

**Visualizations**

- Domestic and international data usage KPIs
- Data usage by plan
- Monthly domestic versus international data usage
- Average monthly charge per line by plan
- Average monthly data usage by plan

**Business value:** Supports identification of plans that may benefit from additional review based on usage requirements and cost patterns.

---

## 💡 Key Business Insights

### 1. Monthly Telecom Spending

| Month | Telecom charges | Month-over-month change |
|---|---:|---:|
| November 2025 | 297.43K | — |
| December 2025 | 321.38K | +8.05% |
| January 2026 | 308.03K | −4.15% |

December recorded the highest monthly telecom charges. January spending declined compared with December. Investigate changes in usage, plan mix and additional charges before attributing the movement to a particular cause.

### 2. Overage Charges

Total overages reached approximately **129.70K**, representing about **14%** of total telecom charges. Recurring overages are an important area for investigation and plan alignment review.

### 3. Domestic and International Overages

International overages were a substantial component of additional charges. Roaming activity, international add-on coverage and plan allowances are potential areas for investigation.

### 4. High-Cost Telecom Plans

Pooled Data Share plans showed some of the highest average monthly charges per line. Evaluate shared allowances, usage requirements and billing structures before recommending plan changes.

### 5. Data Usage Trends

Domestic data usage was highest in December 2025, reaching approximately **35.30K GB**. This coincided with the highest monthly telecom charges, providing a starting point for investigating cost drivers. The coincidence alone does not establish causation.

---

## 💰 Cost Optimization Recommendations

| Finding | Recommended action | Validation before implementation |
|---|---|---|
| Recurring overages | Review plan alignment | Confirm allowances and recurring usage |
| High-cost lines | Prioritize billing investigation | Validate charges against applicable agreements |
| International overages | Review roaming and add-on options | Confirm travel requirements and eligibility |
| High-cost pooled plans | Evaluate plan suitability | Review shared allowances and group usage |
| Monthly spending fluctuations | Monitor expense KPIs regularly | Investigate changes in usage and billing |

**Note:** These are potential optimization opportunities, not confirmed billing errors or realized financial savings. Quantifying savings requires applicable contract rates, plan alternatives and implementation assumptions.

---

## 📚 Business Analyst Skills Demonstrated

| Competency | Project application |
|---|---|
| Telecom Expense Management | Billing, usage, overage and plan analysis |
| Financial Analysis | Expense trends and month-over-month comparisons |
| Business Problem Solving | Prioritizing high-cost lines and potential cost drivers |
| Data Analysis | SQL-based exploration and aggregation |
| Business Intelligence | Interactive Power BI dashboards and DAX KPIs |
| Decision Support | Translating findings into actionable review recommendations |

## 📂 Project Resources

| Resource | Access |
|---|---|
| Excel practice dataset | [Dataset folder](Dataset/) |
| MySQL analysis scripts | [SQL Queries folder](SQL_Queries/) |
| Power BI report | [PowerBI folder](PowerBI/) |
| Dashboard images | [Dashboard Screenshots](Dashboard_Screenshots/) |

```text
Telecom-Expense-Cost-Optimization-Analysis/
├── Dataset/
│   └── Telecom_3_Month_Practice_Data.xlsx
├── SQL_Queries/
│   └── Telecom_Analysis.sql
├── PowerBI/
│   └── Telecom_Expense_Analysis.pbix
├── Dashboard_Screenshots/
│   ├── Dashboard_1_Overview.png
│   ├── Dashboard_2_Billing_Audit.png
│   └── Dashboard_3_Usage_Optimization.png
└── README.md
```

## ⚙️ How to Explore the Project

1. Download the Excel dataset from the Dataset folder.
2. Review the SQL scripts and their database and table requirements before executing them in MySQL.
3. Download the PBIX file and open it in Power BI Desktop.
4. If refreshing the report, update its data source path or connection as required.
5. Explore the three dashboards and available filters.
6. Compare the findings with the business insights and recommendations in this README.

## 🔒 Data Disclaimer & Limitations

- The project uses simulated telecom billing and usage data for portfolio practice.
- Results are not actual AT&T billing performance or client financial outcomes.
- Recommendations require contract and operational validation before implementation.
- Reported monthly charges sum to 926.84K, compared with the reported overall KPI of 926.83K. This small difference may be due to rounding; underlying data should be checked to confirm.

## 🏁 Project Outcome

Developed three interactive Power BI dashboards covering telecom spending, billing audit and usage optimization. The project demonstrates how telecom domain knowledge, SQL, Excel, Power BI and DAX can transform billing information into actionable business insights.

## 🌐 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/chetana-singh-520b1058"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/Csingh2888"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://github.com/Csingh2888/Business-Analyst-portfolio"><img src="https://img.shields.io/badge/My_Portfolio-0891B2?style=for-the-badge" alt="Portfolio"/></a>
</p>

<p align="center"><b>Telecom Domain Expertise | Business Analytics | Cost Optimization</b></p>
<p align="center"><i>Turning Data into Insights and Insights into Business Value.</i></p>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:0891B2&height=100&section=footer)
