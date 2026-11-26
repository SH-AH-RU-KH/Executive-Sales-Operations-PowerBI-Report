# Executive Sales & Operations Report (Power BI)

## Executive Summary
This 4-page interactive **Microsoft Power BI** report transforms raw retail transaction, return, and forecast datasets into an executive decision-making system. Built on a clean **Star Schema** data model with a centralized `_Measure` table, the report tracks short-term operational momentum (**YTD, QTD, MTD, MoM%**) alongside long-term product profitability (**$2M Revenue, 59.67% Margin**) and regional customer health (**10K Customers, $2.62K AOV, 0.99% Return Rate**).

---

## Key Business Findings
* **Operational Momentum:** Achieved **412K YTD units sold** with **7.12% Month-over-Month (MoM) growth**, generating **$101K in period revenue** and **$60K in profit** against **$41K cost**.
* **High-Margin Product Mix:** Across **833K total units sold**, the business generated **$2M in total revenue** and **$1M in net profit** at a strong **59.67% profit margin**, led by **Tri-State**, **Washington**, and **Walrus** brands.
* **Regional & Customer Health:** Maintained a low **0.99% return rate** across **10K active customers** with a **$2.62K Average Order Value (AOV)**. **North West ($847.83K)** emerged as the top revenue-generating region.

---

## Dashboard Pages & Visual Walkthrough

### 1. Cover & Interactive Navigation
* Custom dark-teal executive landing page with button-driven navigation across **Home**, **Product**, and **Customer** views.

![Cover & Navigation](Screenshot%202026-11-26%20015659.png)

### 2. Executive Summary & KPIs
* Tracks **YTD (412K)**, **QTD (139K)**, and **MTD (48K)** units sold with **7.12% MoM growth**, brand performance, and daily revenue/return trends.

![Executive Summary](Screenshot%202026-11-26%20015817.png)

### 3. Product & Brand Performance
* Evaluates **$2M Revenue**, **$1M Profit**, **833K Units Sold**, and **59.67% Profit Margin** with SKU-level profitability, brand share, and quarterly sales vs. profit trends.

![Product Performance](Screenshot%202026-11-26%20015850.png)

### 4. Customer & Regional Insights
* Analyzes **10K Customers**, **$2.62K AOV**, and **0.99% Return Rate**, highlighting **North West ($847.83K)**, district profitability, and Top 5 Customers.

![Customer & Regional Insights](Screenshot%202026-11-26%20015934.png)

---

## Data Modeling & Technical Architecture
* **Star Schema Modeling:** Connected fact tables (`Transactions_1997-1998`, `Return_1997-1998`, `Forecast`) with conformed dimension tables (`Products`, `Customer`, `Region`, `Stores`, and `calendar_table`).
* **Centralized DAX (`_Measure` Table):** Isolated all custom time-intelligence (`TOTALYTD`, `TOTALQTD`, `TOTALMTD`, `MoM %`) and financial KPIs (`Profit Margin %`, `AOV`, `Return Rate %`) for clean scalability.
* **Interactive UX:** Dynamic Year-Month slicers, cross-page button navigation, and consistent visual hierarchy.

---

## Tools & Tech Stack
* **Microsoft Power BI Desktop**
* **DAX (Data Analysis Expressions)**
* **Power Query & Relational Data Modeling**
