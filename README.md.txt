# Enterprise Sales & Operations Summary — Power BI Dashboard

An executive-ready **B2B Sales & Operations** dashboard built in **Microsoft Power BI** using a Star/Galaxy data model. Designed with an F-pattern layout, global cross-filtering, and a cohesive 4-color accent system to monitor revenue vs. target performance, regional and category mix, order channels, inventory trends, and key customer accounts across 2025–2026.

![Enterprise Sales & Operations Summary](assets/dashboard-overview.png)

---

## Executive Summary & Key Insights

* **Top-Line Performance:** Generated **$526.64K** in total sales across **80** distinct orders and **47** active customer accounts, with an average order-to-pay cycle of **32.84 days**.
* **Regional Leadership:** **Europe** leads regional revenue (~$165K), followed by the **Middle East** (~$118K), **Asia Pacific** (~$103K), **North America** (~$98K), and **Latin America** (~$42K).
* **Product Category Drivers:** **Electronics** (~$130K) and **Apparel** (~$101K) account for the largest share of product revenue, outperforming Home, Sports, Beauty, and Industrial lines.
* **Balanced Channel Distribution:** Order volume is split evenly at **25% (20 orders each)** across **Field Sale**, **Online Store**, **Retail Partner**, and **Wholesale** channels.
* **Inventory & Account Concentration:** Monthly inventory units peaked in June 2025 at **7.8K** units (dipping to **4.7K** in August 2025), while **Cascade Retail** ($29,202) and **Cascade Commerce** ($22,257) lead customer revenue.

---

## Data Model Architecture

The report is powered by a **Star/Galaxy schema** separating transactional fact tables from conformed lookup dimensions:

![Data Model Schema](assets/data-model.png)

* **Fact Tables:**
  * `fact_sales` — Order-level sales transactions (`line_total`, `order_id`, `customer_id`, `order_to_pay_days`).
  * `fact_inventory` — Monthly inventory unit snapshots across 2025.
* **Dimension Tables:**
  * `dim_date` — Calendar hierarchy (`Year`, `Month`, chronological sort keys).
  * `dim_customer` — Account master (`customer_name`, `region`, `segment`).
  * `dim_products` — Product catalog (`category`).
  * `dim_order_flags` — Sales channel classification (`Field Sale`, `Online Store`, `Retail Partner`, `Wholesale`).

---

## Core DAX Measures

All business metrics are organized inside a dedicated `_measures` table:

```dax
total_sales = SUM(fact_sales[line_total])

total_orders = DISTINCTCOUNT(fact_sales[order_id])

total_active_customers = DISTINCTCOUNT(fact_sales[customer_id])

avg_order_to_pay = AVERAGE(fact_sales[order_to_pay_days])

target_revenue = SUM(fact_targets[target_revenue])
