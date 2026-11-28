<div align="center">

# E-Commerce Sales Performance Analysis

### 4 years of data. 7 markets. One question: what is driving business performance?

**Excel** &nbsp;·&nbsp; **MySQL** &nbsp;·&nbsp; **Power BI**

[![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-Data%20Preparation-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![MySQL](https://img.shields.io/badge/MySQL-SQL%20Analysis-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

<br>

**Which markets generate the most revenue? What is actually driving profit? Which products are worth prioritising—and where is the business losing money?**

This project follows the journey from data preparation and SQL analysis to a three-page Power BI dashboard, turning sales records into findings that can support better business decisions.

</div>

---

## Project snapshot

<table>
  <tr>
    <td align="center" width="20%">
      <h2>$12.63M</h2>
      <sub><b>Total Sales</b></sub>
    </td>
    <td align="center" width="20%">
      <h2>$1.47M</h2>
      <sub><b>Total Profit</b></sub>
    </td>
    <td align="center" width="20%">
      <h2>25,026</h2>
      <sub><b>Orders</b></sub>
    </td>
    <td align="center" width="20%">
      <h2>$505</h2>
      <sub><b>Avg. Order Value</b></sub>
    </td>
    <td align="center" width="20%">
      <h2>14.3%</h2>
      <sub><b>Avg. Discount</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <b>2011–2014</b> &nbsp;·&nbsp; <b>51,246 cleaned records</b> &nbsp;·&nbsp; <b>7 markets</b>
</p>

---

## The dashboard

The Power BI report is designed as a three-page business walkthrough. Shared **Year, Market and Category** filters allow users to explore performance across different views. The report opens with 2014 selected by default.

### 01 — Executive Overview

**How is the business performing overall?**

Start with the headline KPIs, then explore year-over-year movement, monthly sales and profit trends, category contribution, market profitability and the top countries by sales.

<p align="center">
  <img src="dashboard/Dashboard_Images/Page_1-Executive_Overview.png" alt="Executive Overview — Power BI dashboard" width="100%">
</p>

### 02 — Sales Analysis

**Where are sales coming from, and how does performance vary?**

Compare category performance, examine the sales mix across markets, identify the strongest regions and follow monthly sales trends.

<p align="center">
  <img src="dashboard/Dashboard_Images/Page_2-Sales_Analysis.png" alt="Sales Analysis — Power BI dashboard" width="100%">
</p>

### 03 — Product & Customer Insights

**Which products and customers contribute the most value?**

Explore the most profitable products, leading customers, profit by sub-category and performance across Consumer, Corporate and Home Office segments.

<p align="center">
  <img src="dashboard/Dashboard_Images/Page_3-Product_Insights.png" alt="Product and Customer Insights — Power BI dashboard" width="100%">
</p>

---

## What the numbers are telling us

| Business question | What the analysis found |
|---|---|
| **Is the business growing?** | Sales increased **90%**, from **$2.26M in 2011** to **$4.29M in 2014**. Profit increased **102%** over the same period. |
| **Which markets lead revenue?** | **APAC ($3.58M)** leads, followed by **EU ($2.94M)** and **US ($2.30M)**. |
| **Which category creates the most profit?** | **Technology** leads with approximately **$663K** in profit. |
| **Where are margins under pressure?** | **Furniture** has the lowest category margin (**7.0%**) and the highest average discount (**16.8%**). This relationship deserves further investigation. |
| **Is any sub-category losing money?** | **Tables** is the only loss-making sub-category, with an approximate **$64K net loss**. |
| **When is demand strongest?** | **November and December** are the strongest sales months, with approximately **$1.55M** and **$1.58M** in sales across the four years. |
| **Which customer segment contributes most?** | **Consumer** leads with approximately **$6.50M** in sales and **$748K** in profit. |

### The story behind the results

- **Growth is strong—but growth is not the whole story.** Sales and profit both increased substantially between 2011 and 2014.
- **Technology is a major profit driver.** It leads category profit, while Furniture needs a closer review of discounts and margins.
- **Tables needs attention.** Its negative contribution makes pricing, discount levels and product-level performance worth reviewing.
- **Market performance is uneven.** EMEA generated about $805K in sales but only a 5.4% profit margin. Canada had a 26.8% margin, but a much smaller sales base of about $66K.
- **Seasonality creates a planning opportunity.** The November–December peak can guide inventory, staffing and campaign planning.

---

## From raw data to business insights

This project follows a practical analytics workflow rather than jumping straight into visualisation.

| Stage | What was done |
|---|---|
| **01 · Excel — Data preparation** | Reviewed data quality, investigated duplicate records and missing profit values, standardised fields and documented cleaning decisions. |
| **02 · MySQL — Data analysis** | Loaded the cleaned dataset into a database and used SQL queries to explore sales, profit, markets, products, customers and business performance. |
| **03 · Power BI — Visualisation** | Built an interactive three-page dashboard with measures, KPI cards, trends, category comparisons and market-level analysis. |
| **04 · Business storytelling** | Interpreted the results, highlighted areas of opportunity and translated findings into practical recommendations. |

## Data quality & preparation

The raw dataset was reviewed before analysis so that the dashboard would be based on a consistent dataset.

| Data quality check | Result / action |
|---|---|
| Exact duplicate records | **54** identified and removed |
| Possible duplicates | **78** reviewed: 10 removed and 68 retained for analysis |
| Missing profit values | **14** rows removed |
| Blank customer names | Replaced with **Unknown** (20 rows) |
| Dates, numbers and text | Standardised and validated |
| Final cleaned dataset | **51,246 records** |

The Excel workbook contains the data-cleaning audit and supporting analysis.

---

## Business recommendations

The findings point to several areas the business could investigate next:

1. **Review discount strategy.** Examine how discount levels affect profitability, especially in Furniture and Tables, before changing discount policies.
2. **Address loss-making Tables.** Review product-level margins, pricing and discounting to understand the source of the loss.
3. **Investigate EMEA profitability.** Review operating costs, shipping and discount practices in a market with relatively low margin.
4. **Prioritise profitable Technology products.** Consider inventory and marketing focus on strong profit contributors such as Copiers and Phones.
5. **Plan for seasonal demand.** Prepare inventory and campaigns ahead of the November–December sales peak.
6. **Test Canada's growth potential carefully.** Validate whether its high margin can be sustained as sales volume increases.

---

## Tools & technologies

| Tool | Role in the project |
|---|---|
| **Microsoft Excel** | Data preparation, quality checks, cleaning audit and exploratory analysis |
| **MySQL** | Database setup, SQL querying and business-question analysis |
| **Power BI Desktop** | Data modelling, DAX measures, interactive reporting and visual storytelling |
| **Power Query** | Data transformation and preparation within the analytics workflow |

---

## Repository structure

```text
ecommerce-sales-business-analytics/
│
├── dashboard/
│   ├── Dashboard.pdf
│   └── Dashboard_Images/
│       ├── Page_1-Executive_Overview.png
│       ├── Page_2-Sales_Analysis.png
│       └── Page_3-Product_Insights.png
│
├── data/
│   └── Cleaned_Dataset.csv
│
├── excel/
│   └── Excel_Analysis.xlsx
│
├── powerbi/
│   └── PowerBI_Dashboard.pbix
│
├── report/
│   └── Final_Business_Insights_Report.pdf
│
├── sql/
│   ├── import_orders.sql
│   └── SQL_Queries.sql
│
├── .gitignore
└── README.md
```

## Explore the project

1. **See the dashboard:** Open the three images in `dashboard/Dashboard_Images/` or view `dashboard/Dashboard.pdf`.
2. **Review the findings:** Read `report/Final_Business_Insights_Report.pdf`.
3. **Explore the Excel work:** Open `excel/Excel_Analysis.xlsx` to review the cleaning audit and analysis.
4. **Explore the SQL:** Run `sql/import_orders.sql` in MySQL to create the `sales_db` database and load the `orders` table, then run `sql/SQL_Queries.sql`.
5. **Interact with the report:** Open `powerbi/PowerBI_Dashboard.pbix` in Power BI Desktop. If prompted, point the data source to `data/Cleaned_Dataset.csv`.

---

## Dataset source & acknowledgement

The dataset used in this project was provided as part of the **Primoer internship material**. It was used for data preparation, SQL analysis, dashboard development and business insight generation as part of the internship project.

The analysis and visualisations in this repository are my work. Dataset ownership and any reuse or redistribution should follow the terms and guidance provided with the original internship material.

---

## Project details

- **Project:** E-Commerce Sales Performance Analysis
- **Project context:** Internship project — Primoer
- **Domain:** E-commerce / Retail
- **Analysis period:** 2011–2014
- **Dataset size after cleaning:** 51,246 records
- **Markets covered:** 7
- **Tools:** Excel, MySQL and Power BI

## Author

**Mohit Chaudhary**  
Aspiring Data Analyst | Excel · SQL · Power BI

[GitHub Profile](https://github.com/mohitch888)

---

<div align="center">

*The goal was not just to show what happened—but to understand what drove performance, where profit was under pressure, and what the business could do next.*

</div>
