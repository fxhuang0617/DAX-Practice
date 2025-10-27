# 📘 DAX Practice Collection

This repository contains a collection of **DAX (Data Analysis Expressions)** queries and exercises designed for Power BI practice and interview preparation.  
The examples are written and tested in [DAX.do](https://dax.do/), focusing on real-world business scenarios such as sales analysis, customer segmentation, and performance reporting.

---

## 🎯 Objective

- Strengthen understanding of **DAX syntax and evaluation context**  
- Practice **EVALUATE**, **CALCULATE**, **SUMMARIZECOLUMNS**, and **FILTER** patterns  
- Build confidence for **Power BI technical assessments** (e.g., TestGorilla, company case studies)  
- Develop habits of writing **clean, well-structured DAX code**

---

## 🧩 Topics Covered

| Category | Description |
|-----------|-------------|
| 🧮 KPI Measures | Calculate total sales, unique orders, and customer counts |
| 🌍 Aggregation | Summarize sales and order count by country or region |
| 📅 Time Intelligence | Compare current vs. last year’s sales using `SAMEPERIODLASTYEAR` |
| 📊 Percentage Analysis | Calculate share of sales by brand with `DIVIDE()` |
| 💰 Profit Analysis | Add derived columns like Profit = Sales – Cost |
| 🥇 Ranking | Identify Top 10 customers by total sales |
| 🔍 Filtering | Filter products by average price thresholds |

---

## 💡 Example Snippets

### 🔹 Total Sales and Unique Counts

```dax
EVALUATE
ROW(
    "Sales Amount", [Sales Amount],
    "Uniq_Order", DISTINCTCOUNT(Sales[Order Number]),
    "Uniq_Customer", DISTINCTCOUNT(Customer[Customer Code])
)
