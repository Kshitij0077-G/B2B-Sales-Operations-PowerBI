# B2B Sales & Operations Analytics — End-to-End Power BI Dashboard

An executive-grade **B2B Sales & Operations Analytics** Power BI solution showcasing the full analytics lifecycle: diagnosing and untangling a fragmented, error-prone source schema into a clean **Star/Galaxy data model**, building centralized DAX measures, and designing an F-pattern executive dashboard across 2025–2026 commercial and inventory operations.

![B2B Sales & Operations Analytics Dashboard](assets/Dashboard_Overview.png)

---

## 1. The Challenge: Untangling the Initial Data Model

Before any visuals or KPIs could be built, the raw source model suffered from severe structural issues that broke filtering, caused ambiguous paths, and prevented reliable cross-subject reporting:

* **Fragmented Fact Tables & Duplicated Sources:** Order history was split across separate annual tables (`ORDERS_2025` and `ORDERS_2026`), shipment data was duplicated across `shipments` and `Sheet1`, and transactional lines were scattered across `INVOICES`, `invoice_lines`, `order_line_items`, and `payments`.
* **Circular Paths, Inactive Relationships & Bidirectional Traps:** Multiple competing join paths between `INVOICES`, `ORDERS_2026`, `CUST_MASTER`, `customer_contacts`, and `payments` created inactive dotted relationships and bidirectional filters (`1:*` loops) that risked double-counting or filter propagation errors.
* **Unpromoted Headers & Floating Lookup Tables:** Critical tables such as `inventory`, `regions`, `cities`, `dim_order`, and `campaign_skus` imported with unpromoted generic headers (`Column1`, `Column2`, …), while `sales_targets`, `exchange_rates`, and `CAMPAIGN_LOG` sat completely disconnected from the model—making target-vs-actual or date-based analysis impossible.

<details>
<summary><strong>View Initial Raw Data Model (Before Restructuring)</strong></summary>

![Initial Raw Data Model](assets/Initial_Raw_Data_Model.png)
</details>

---

## 2. The Solution: Rebuilding a Clean Star/Galaxy Architecture

To establish a single source of truth, the data model was rebuilt from the ground up in Power Query and Power BI Model View into a disciplined **Star/Galaxy schema** with clear one-to-many (`1:*`) single-direction filtering:

![Clean Star/Galaxy Data Model](assets/Clean_Data_Model.pbix.png)

### Key Modeling Improvements
* **Consolidated Transactional Fact Tables:**
  * `fact_sales` — Unified 2025–2026 order line transactions (`cost`, `customer_id`, `bill_to_city_key`, `ship_to_city_key`, `product_key`, `flag_key`, `date`).
  * `fact_orders_process` — End-to-end order lifecycle milestone dates (`order_date`, `invoice_date`, `ship_date`, `delivery_date`, `pay_date`) linked via active and role-playing date relationships to `dim_date`.
  * `fact_inventory` — Cleaned monthly inventory unit snapshots (`month`, `product_key`, `units`) with properly promoted column headers.
  * `fact_sales_targets`, `fact_campaign_spend`, & `fact_promotion_coverage` — Connected directly to conformed date, product, and campaign dimensions so targets and marketing spend can be evaluated alongside revenue.
* **Conformed Dimension Tables & Role-Playing Keys:**
  * `dim_date` — Centralized calendar table (`Date`, `month`, `year`) driving chronological time intelligence across sales, targets, inventory, and order milestones.
  * `dim_customer` & `security` — Merged customer master and contact details (`account_manager`, `contact_name`, `contact_email`, `city`) paired with a `security` table (`region`, `user_email`) to support Row-Level Security (RLS).
  * `dim_products`, `dim_geo`, `dim_order_flags`, & `dim_campaign` — Standardized surrogate keys (`product_key`, `geo_key`, `flag_key`, `campaign_key`) eliminating text-based joins and supporting role-playing billing vs. shipping geography.

### Core DAX Measures
All business metrics are organized inside a dedicated `_measures` table:

```dax
total_sales = SUM(fact_sales[line_total])

total_orders = DISTINCTCOUNT(fact_sales[order_id])

total_active_customers = DISTINCTCOUNT(fact_sales[customer_id])

avg_order_to_pay = AVERAGE(fact_sales[order_to_pay_days])

target_revenue = SUM(fact_targets[target_revenue])
```

---

## 3. Dashboard Development & Visual Design

Once the Star/Galaxy relationships and DAX measures were validated, the **B2B Sales & Operations Analytics** report page was built to support executive decision-making and interactive exploration across **Segment**, **Region**, and **Year**:

### F-Pattern Layout & Visual Architecture
* **Top Row — Global Slicers & Executive KPI Cards:**
  * **Interactive Slicers:** Positioned at the top right for instant slicing by **Segment** (Enterprise, Mid-Market, SMB), **Region**, and **Year** (2025, 2026).
  * **4 Headline KPI Cards:** Display **Total Sales** (`$526.64K`), **Total Orders** (`80`), **Total Active Customers** (`47`), and **Avg Order to Pay** (`32.84` days).
* **Middle Row — Revenue Performance & Commercial Mix:**
  * **Sales vs. Target by Month & Year (Clustered Bar/Column Chart):** Tracks monthly actual revenue against target benchmarks chronologically across 2025–2026.
  * **Sales by Region (Horizontal Bar Chart):** Ranks geographic revenue contribution across Europe, Middle East, Asia Pacific, North America, and Latin America.
  * **Sales by Category (Horizontal Bar Chart):** Compares product line revenue across Electronics, Apparel, Home, Sports, Beauty, and Industrial categories.
* **Bottom Row — Channel Split, Inventory & Key Accounts:**
  * **Total Orders by Channel (Donut Chart):** Breaks down order volume and percentage share across Field Sale, Online Store, Retail Partner, and Wholesale channels.
  * **Inventory Units by Month (Line/Area Trend):** Monitors monthly stock movement across 2025 to spot peak inventory levels and drawdowns.
  * **Top Customers by Sales & Orders (Ranked Table):** Highlights key revenue-generating customer accounts alongside their order counts.

### Cohesive Color & Styling System
* **Clean Canvas & Card Framing:** Designed on a neutral light-gray background (`#F4F7FA`) with crisp white visual cards (`#FFFFFF`) and subtle `6–8 px` rounded corners for clear visual separation.
* **Color-Linked Visual Encoding:** Each KPI card carries a left accent stripe matched directly to the 4-color palette of the **Total Orders by Channel** donut chart:
  * **Slate Teal (`#3B5B61`):** Total Sales / Field Sale
  * **Ochre Gold (`#C9A236`):** Total Orders / Online Store
  * **Terracotta (`#B85A3A`):** Active Customers / Wholesale
  * **Warm Bronze (`#9C6234`):** Avg Order to Pay / Retail Partner

---

## 4. Executive Summary & Key Business Insights

* **Top-Line Performance:** Generated **$526.64K** in total sales across **80** distinct orders and **47** active customer accounts, with an average order-to-pay cycle of **32.84 days**.
* **Revenue vs. Target Tracking:** Connecting `fact_sales_targets` to `dim_date` enabled direct monthly variance tracking across 2025–2026, highlighting peak revenue months such as **April 2025 ($47K actual vs. $49K target)** and **July 2026 ($45K actual vs. $47K target)**.
* **Regional Leadership:** **Europe** leads regional revenue (approx. $165K), followed by the **Middle East** (approx. $118K), **Asia Pacific** (approx. $103K), **North America** (approx. $98K), and **Latin America** (approx. $42K).
* **Product Category Drivers:** **Electronics** (approx. $130K) and **Apparel** (approx. $101K) account for the largest share of product revenue, outperforming Home, Sports, Beauty, and Industrial lines.
* **Balanced Channel Distribution:** Order volume is split evenly at **25% (20 orders each)** across **Field Sale**, **Online Store**, **Retail Partner**, and **Wholesale** channels.
* **Inventory & Account Concentration:** Monthly inventory units peaked in **June 2025 at 7.8K units** (dipping to **4.7K in August 2025**), while **Cascade Retail** ($29,202 across 2 orders) and **Cascade Commerce** ($22,257 across 3 orders) lead customer revenue.

---

## 5. Repository Structure & Local Usage

```text
B2B-Sales-Operations-PowerBI/
├── assets/
│   ├── dashboard-overview.png       # Final B2B Sales & Operations Analytics dashboard
│   ├── data-model.png             # Rebuilt Star/Galaxy schema
│   └── incorrect-data-model.png   # Original raw schema before restructuring
├── powerbi/
│   └── Enterprise_Sales_Operations.pbix
└── README.md
```

### How to Explore Locally
1. Clone this repository or download `powerbi/Enterprise_Sales_Operations.pbix`.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the **Segment**, **Region**, and **Year** slicers—or click any bar, donut segment, or customer row—to dynamically cross-filter the report.

