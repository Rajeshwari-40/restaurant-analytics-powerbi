# restaurant-analytics-powerbi
# 🍽️ Restaurant Analytics & Profitability Dashboard (Power BI)

An interactive **4-page Power BI Business Intelligence dashboard** analyzing restaurant sales, revenue trends, P&L unit economics, channel profitability, menu performance, delivery speed, and customer ratings.

> **Author:** Rajeshwari M B | [LinkedIn](https://www.linkedin.com/in/rajeshwari-mb) • [GitHub](https://github.com/Rajeshwari-40) • [Portfolio](https://rajeshwari-40.github.io/portfolio/)

---

## 📌 Project Overview

This project transforms raw restaurant order and operations data into a stakeholder-ready decision dashboard using **Power BI**, **DAX**, structured **data modeling**, and a custom dark executive theme (`MidnightExecutiveRestaurant.json`).

### Interactive Slicers (Available Across Pages)
- **Month**
- **City**
- **Category**
- **Ordering Channel**

---

## 📊 Dashboard Pages

### 1. Overview Dashboard
*Sales, Revenue, Orders & Profitability*
- KPI summary cards for headline performance
- **Net Revenue by Month** — Monthly revenue trajectory
- **Net Revenue by City** — Top performing locations
- **Orders Trend by Year-Month** — Total order volume over time
- **Net Revenue Share by Category** — Revenue contribution mix (donut chart)

### 2. Executive Summary
*P&L Snapshot — Order Value, Discounts, Refunds & Profit Bridge*
- **Key Financial Metrics Ledger** — Consolidated revenue, cost, and contribution metrics
- **Revenue, Cost & Profit by City** — Unit economics comparison across cities
- **Financial Performance by Category** — Orders, discounts, refunds, and margin by menu category

### 3. Profitability Investigation
*Margins & Cost Drivers — Category, Channel & Item-Level Deep Dive*
- **Contribution Profit by Category** — Highest profit generators
- **Variable Cost by Category** — Primary cost pressure points
- **Contribution Margin by Channel** — Margin efficiency per ordering channel
- **Channel Profitability Breakdown** — Matrix of orders, revenue, cost, profit, margin & refund rate
- **Contribution Margin Trend** — Monthly contribution margin percentage
- **Lowest Margin Food Items** — Items sorted ascending for cost/pricing review

### 4. Menu & Operations
*Dish Performance & Service Quality — Menu Matrix, Delivery & Ratings*
- **Contribution Profit by Food Item** — Top profit-contributing dishes
- **Food Item Performance Matrix** — Orders, revenue, variable cost, profit, margin & customer rating
- **Avg Delivery Time by Channel** — Operational speed (minutes) per channel
- **Average Rating by Channel** — Customer satisfaction score by channel
- **Orders by Order Status** — Fulfillment, cancellation & refund distribution

---

## 🧱 Data Model & Key Metrics

### Tables
- **`Restaurant_Analytics`** — Fact table with orders, financials, dishes, cities, channels, delivery times, ratings, and order status
- **`Calendar`** — Date table supporting time-intelligence and monthly/year-month trend visuals

### Key KPIs & Measures
| Category | Metrics |
|---|---|
| **Revenue & Orders** | Total Order Value, Net Revenue, Orders, Average Order Value (AOV) |
| **Deductions & Costs** | Total Discount, Total Refund, Refund Rate, Variable Cost |
| **Profitability** | Contribution Profit, Contribution Margin (%) |
| **Operations & CX** | Average Delivery Time (mins), Average Rating, Order Status Distribution |

---

## 🛠️ Tools & Technologies
- **Microsoft Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Data Modeling** (`Restaurant_Analytics` & `Calendar` tables)
- **Microsoft Excel** (source data preparation)
- **Custom JSON Theme** (`MidnightExecutiveRestaurant.json`)

---

## 📁 Repository Structure

```text
restaurant-analytics-powerbi/
├── Restaurant_Analytics_Project_Designed.pbix   # Main Power BI report
├── MidnightExecutiveRestaurant.json             # Custom dark executive theme
├── screenshots/                                 # (Add PNG exports of the 4 dashboard pages here)
└── README.md                                    # Project documentation
```

---

## 🚀 How to View This Project
1. Download `Restaurant_Analytics_Project_Designed.pbix`.
2. Open it in **Microsoft Power BI Desktop** (free download from Microsoft).
3. Use the **Month, City, Category, and Ordering Channel** slicers to explore each of the 4 dashboard pages interactively.

---

## 📸 Dashboard Screenshots
*(Tip: Export or screenshot all 4 pages from Power BI Desktop and upload them to a `screenshots/` folder so recruiters can preview your dashboard right on GitHub!)*
