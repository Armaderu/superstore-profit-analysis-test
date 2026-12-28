# Superstore Profit & Discount Analysis

## Executive Summary
An exploratory data analysis of 9,994 retail orders (2014–2017) to investigate why the business is losing money on specific sales despite high overall revenue.

**Key takeaway:** Heavy discounting (20% or higher) is the primary driver of negative profit, concentrated in bulky sub-categories like **Tables** and **Bookcases**.

---

## Visual Findings
![Total Profit by Sub-Category and Discount Level](profit_analysis.png)

## Key Insights
* **Money-losing sub-categories:** Tables, Bookcases, and Supplies show negative total profit overall.
* **The 20% discount cliff:** Orders with 0%–15% discounts remain profitable on average. Once discounts hit **20% or more**, average profit per order drops below zero.
* **High-discount severity:** Orders discounted between 50% and 80% generate severe losses per transaction.

## Business Recommendations
1. **Cap standard discounts at 15%–20%** across the catalog, requiring manager approval for anything higher.
2. **Audit pricing and shipping costs** for Tables and Bookcases, or bundle them with high-margin items instead of discounting them standalone.

---

## Tools & Skills Used
* **Python (`pandas`, `matplotlib`)** — Data cleaning, type conversion, feature engineering (`Shipping Days`, `Profit Margin %`), aggregation, and visualization.
* **Google Colab** — Exploratory analysis notebook (`analysis.ipynb`).
