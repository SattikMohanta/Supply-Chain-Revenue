# 🏗️ Enterprise Supply Chain & Sales Data Modeling
## Meridian Commerce Group, 
### A mid-market omnichannel retail and supply-chain operator managing multi-brand distribution, fulfillment, and direct-to-consumer unit economics.

![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%26%20Star%20Schema-F2C811?style=for-the-badge&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-Queries%20%26%20Data%20Modeling-336791?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-Business%20Analyst-0A66C2?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Sample%20Superstore%20(2014--2017)-1E293B?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-QA%20Verified%20%26%20Production%20Ready-10B981?style=for-the-badge)

>**Note  --> **Guided Project Architecture Credit:** **Baraa Khatib Salkini** (*Data with Baraa*) 

## 🔍 Executive Model Comparison (`Enterprise Supply Chain.pbix` vs. `Enterprise Supply Chain.pbix` vs. Starter)

### TL;DR

**The Core Upgrade:** Evolved a 14-table clean Star/Galaxy blueprint (credit: Baraa Khatib Salkini / Data with Baraa) into a 16-table operational Power BI suite (Enterprise Supply Chain.pbix) across 3 executive pages (1920×1080: Sales, Orders, Customer & Unit Economics) with 43 explicit DAX measures inside _measures.

**Architecture & Multi-Fact Integrity:** Separates 6 distinct fact grains (sales, targets, inventory, order timestamps, campaign spend, promo coverage) through conformed dimensions—no fact-to-fact joins, no fan traps, and zero double-counting. Added Dim_status (Completed / In transit / Pending) and order_line_summary (grain-safe unit economics), and replaced hidden Auto Date/Time hierarchies with explicit Dim_date slicers (Year, Quarter_Name, Month, month_name) synced across all pages.

**Self-Audit & Model Hygiene:** Caught and fixed degenerate fact slicing by hiding Fact_sales[Channel] in favor of conformed Dim_order_flags[Channel], standardized naming/legacy column hygiene across the schema, and retained the clean validation model (Project_Clean_Model.pbix) alongside the extended .pbix for two-stage portfolio inspection.

**Executive Decisions Enabled:**

**CFO:** Wants margin-adjusted revenue (Profit_Per_Unit, COGS % of Revenue, Discount Rate % vs. Target_Margin)—not vanity quota attainment—to tighten discounting approvals and protect gross margin before quarter close.

**Supply Chain Lead:** Wants stage-level cycle times (Order-to-Pay, Order-to-Ship, Ship-to-Delivery) plus P90 vs. Mean tail risk and Target_OTD—not a blended average—to isolate warehouse vs. carrier bottlenecks and cut SLA breaches within 30–60 days.

**Growth & Retention:** Wants True Customer LTV split by Retention % vs. Churn % (New vs. Repeat cohorts) and Effective GPM% to shift acquisition spend away from leaking segments and lift repeat revenue over the next two quarters.


## 🧱 Schema Buildup Walkthrough (From "Nightmare" Tables to Star Schema)

Following **Baraa Khatib Salkini's** end-to-end modeling framework (`youtu.be/pQSMbRA3O6g`), transforming raw multi-domain extracts into an analytics-ready semantic model followed five architectural stages:

### Stage 1 — Separating Facts from Conformed Dimensions (Replacing Flat Tables)
In `My_First_Dashboard.pbix`, mixing customer attributes, geography, products, and transactions into just `customers` and `orders` leads to redundant storage and fragile visual aggregations (such as `Min(orders.order_id)` instead of true distinct counts).  
In `Project_Clean_Model.pbix`, data is normalized into clean **Conformed Dimensions** (`dim_customer`, `dim_product`, `dim_geo`, `dim_order_flags`, `dim_campaign`, `dim_date`) feeding **6 Multi-Grain Fact Tables** (`fact_sales`, `fact_inventory`, `fact_campaign_spend`, `fact_promotion_coverage`, `fact_order_process`, `fact_sales_targets`) — forming a true **star Schema** with isolated `_measures` and Row-Level Security (`security`).

### Stage 2 — Extending the Model in `Enterprise Supply Chain.pbix`
Once the guided `Enterprise Supply Chain .pbix` passed table-level validation (`Page 1` & `Page 2`), I extended the semantic model in **`Enterprise Supply Chain.pbix`** for executive and supply-chain operations:
1. **Added Operational Entities (`+2` Tables):**
   - **`Dim_status`:** Dedicated order-status dimension powering fulfillment state breakdowns (`Completed Orders`, `In transit Orders`, `Pending Orders`).
   - **`order_line_summary`:** Aggregated order-line bridge/summary table supporting grain-safe unit economics and revenue-per-order analysis.
2. **Eliminated Auto Date/Time Hierarchy Reliance:**
   - Switched visuals from `dim_date.Date.Variation.Date Hierarchy` to explicit `Dim_date` columns (`Year`, `Quarter_Name`, `Month`, `month_name`) driving unified `advancedSlicerVisual` filters across all 3 pages.
3. **Scaled DAX Engineering from `2` Validation Measures → `40+` Decision KPIs:**
   - **Page 1 — `Sales` (`12` visuals):** `Total Sales`, `Total_COGS`, `Gross Profit`, `Gross_Profit_Margin_%` vs. `Target_Margin`, `COGS % of Revenue`, `Discount Rate %`, `Profit_Per_Unit`, `Rev_per_period`, `GP_per_period`, `Min_sales`, and `Sum(Fact_sales_targets.TargetRevenue)` gauges.
   - **Page 2 — `Orders` (`10` visuals):** End-to-end supply chain lead times (`Avg order to pay days`, `Avg order to ship`, `Avg ship to delivery`, `Avg order to Delivery`, `Cycle_Time_3M_Avg`), `Order fulfillment Rate %` vs. `Target_OTD` / `Min OTD` / `Max OTD`, `Avg Qty per Order`, `Order_Health_Status`, and `Customer Lifetime Value (LTV)` / `True Customer LTV`.
   - **Page 3 — `Customer & unit economics` (`15` visuals):** Tail-latency risk (`Cycle Time P90 (vs mean)`, `cycle_time_var`, `Cycle_time Ratio`), customer health (`New_Customers`, `Repeat_Customers`, `Churn_rate%`, `Customer_Retention_Rate_%`, `Avg orders per customeer`, `Avg. Order Value`), `Effective GPM%`, `Revenue_per_order(vs avg qty)`, and `Top_Product_Revenue`.

---

## 🛠️ Data Modeling Self-Audit & Next Refactoring Fixes

Reviewing the `.pbix` metadata directly surfaced **3 model-hygiene improvements** to make `Enterprise Supply Chain.pbix` even cleaner for self-service users:
1. **Hide Degenerate Fact Columns:** On Page 1 (`Sales`), the bar chart slices by `Dim_order_flags[Channel]` while the donut chart references `Fact_sales[Channel]`. **Fix:** Hide `Fact_sales[Channel]` in Model View so report authors always slice through the conformed dimension `Dim_order_flags`.
2. **Standardize Naming & Fix Minor Typos:** Rename `_measures[Avg orders per customeer]` → `Avg Orders per Customer`, standardize `Dim_products` / `order_line_summary` / `Supp_security` casing consistently, and clean legacy source-column naming from the baseline (`fact_inventory[untis]`, mixed `LineTotal` vs `line_total`).
3. **Two-Stage Portfolio Presentation:** Keep `Project_Clean_Model.pbix` alongside `Enterprise Supply Chain.pbix` in this repository so interviewers can inspect both the **clean schema validation stage** and the **full 3-page dark-theme analytical application**.

Executive Questions Answered by the Visualization & Data Model
 ## 💰 Sales & Margin Questions (Page 1: Sales)
1. Are we hitting our revenue quota (TargetRevenue) while protecting Target_Margin? → Answered immediately by pairing the Total Sales Gauge against Fact_sales_targets with the Gross_Profit_Margin_% KPI trend over Dim_date.Month.
2. Which Brand and Channel combinations are eroding gross margin through aggressive Discount Rate %? → Answered by the clustered Brand × Channel Discount Rate bar chart alongside the hierarchical Brand / Channel / Category Margin Donut.
3. How much of top-line revenue is absorbed by product cost (Total_COGS & COGS % of Revenue) vs. retained as Profit_Per_Unit? → Answered by the executive KPI cards with synchronized Year / Quarter / Month slicing.
 ## 🚚 Supply Chain & Fulfillment Questions (Page 2: Orders)
4. Where is the bottleneck in our Order-to-Delivery cycle—payment clearance (order to pay), warehouse handling (order to ship), or carrier transit (ship to delivery)? → Answered by the monthly lineClusteredColumnComboChart stacking stage delays under the Cycle_Time_3M_Avg rolling trendline.
5. Is our Order fulfillment Rate % healthy relative to Target_OTD, and how many orders remain In transit or Pending each month? → Answered by the OTD Gauge, dynamic Order_Health_Status banner, and monthly status column chart with #F59E0B reference line.
6. Which Category and Subcategory drive higher basket size (Avg Qty per Order) and True Customer LTV? → Answered by the Category/Subcategory column chart with LTV tooltip drill-down.
   ## 👥 Customer & Tail-Risk Questions (Page 3: Customer & unit economics)
7. Is business growth driven by sticky Repeat_Customers (Customer_Retention_Rate_%) or costly replacement of Churn_rate% with New_Customers? → Answered by the side-by-side cohort KPIs and Avg orders per customeer.
8. Does Avg order to Delivery hide extreme worst-case customer delays? → Answered by Cycle Time P90 (vs mean), cycle_time_var, and Cycle_time Ratio—exposing whether top-10% delayed shipments skew far above the mean.
10. Which product categories fall below Target_order fulfillment SLA, and how do Avg. Order Value and Revenue_per_order(vs avg qty) translate into Effective GPM%? → Answered by the Category SLA KPI paired with unit-economics cards.
 ## 🏗️ Data Modeling Questions (Model View — Inspired by Baraa's End-to-End Architecture)
11. How do you compare Fact_sales ($ Revenue) against Fact_sales_targets (TargetRevenue) and Fact_Inventory (Units) on one page without double-counting? → By connecting independent-grain Fact tables solely through Conformed Dimensions (Dim_date, Dim_products) in a star Schema, never fact-to-fact.
12. Why replace Power BI's default Auto Date/Time variations with an explicit Dim_date table? → Eliminates hidden local date-table memory bloat (Sattik_Datamodel_2_Audited.pbix slices cleanly on Year, Quarter_Name, Month, month_name with nulls excluded across all 3 pages).
13. Why hide degenerate fact columns like Fact_sales[Channel]? → Enforces a single source of truth via Dim_order_flags[Channel] so cross-filtering never breaks across visuals.
    
## 4️⃣ Medium / Portfolio Case Study Storyboard: "From a 2-Table Dashboard to a 16-Table star Star Schema in Power BI"
Most early Power BI builds look clean on the surface while silently breaking under multi-page cross-filtering. Comparing my earliest dashboard (My_First_Dashboard.pbix: customers + orders, implicit Min(order_id) aggregations, auto date hierarchy) against Baraa Khatib Salkini's 14-table clean modeling blueprint (Project_Clean_Model.pbix) and my extended 16-table operational suite (Sattik_Datamodel_2_Audited.pbix) highlights why semantic model engineering precedes dashboard design.


## Challenge:
Integrate 6 distinct enterprise grains (line-item sales, monthly targets, warehouse inventory, order-processing timestamps, campaign spend, and promo coverage) into a single 1920×1080 executive decision suite answering Revenue, Supply Chain SLA, and Customer Retention questions simultaneously—without fan traps or DAX ambiguity.
Action:
## Foundation:
Built a 14-table star Schema separating 6 Conformed Dimensions from 6 Fact Tables, verified with tableEx cross-fact validation grids.
## Production Extension:
Added Dim_status and order_line_summary, replaced auto date variations with explicit Dim_date slicers synced across all 3 pages, authored 43 explicit DAX measures inside _measures (including P90 cycle-time tail latency, 3M rolling averages, LTV, Churn %, and dynamic text titles), and unified the Sales Donut onto Dim_order_flags[Channel].

## Result:
Delivered a cohesive, dark-themed (DataFlip Supply Chain Dark) 3-page analytical workspace where CEO, Finance, Supply Chain Operations, and Retention leaders share one governed semantic truth.

## 🙏 Acknowledgments

A sincere thank you to **Baraa Khatib Salkini** (*Data with Baraa*) for his clear, visual walkthrough of enterprise Power BI data modeling, breaking down fact-dimension grain, multi-fact star schemas, and model validation steps laid the architectural foundation that enabled extending the baseline model into a full 3-page supply chain and unit economics suite.

---

### 🏷️ GitHub Topics
`powerbi` `data-modeling` `star-schema` `star-schema` `dax` `supply-chain-analytics` `business-intelligence` `data-with-baraa`


---
| **Schema Pattern & Tables** | **2 Tables** (`customers`, `orders`) | **14 Tables** (`6` Dim + `6` Fact + `security` + `_measures`) | **16 Tables** (`6` Dim + `6` Fact + `Supp_security` + `_measures` + **`Dim_status`** + **`order_line_summary`**) |
| **Date Intelligence** | Auto Date Hierarchy on `orders.order_date` | `dim_date` using built-in `Date.Variation.Date Hierarchy` | **Explicit `Dim_date` columns** (`Year`, `Quarter_Name`, `Month`, `month_name`) — avoids hidden Auto Date bloat |
| **Measure Repository (`_measures`)** | None (implicit visual aggregations like `Sum(orders.sales)` and `Min(orders.order_id)`) | Validation baseline (`total_sales`, `total_orders`, `_measures` node `234×72`) | **40+ Production KPIs** across Finance, Fulfillment, P90 Cycle-Time & Unit Economics (`_measures` node `234×476.67`) |
| **Multi-Fact Coverage** | Single order table only | Validates `fact_sales`, `fact_inventory`, `fact_sales_targets` against `dim_date` | Full reporting across Sales, Targets, Inventory, Order Process, Campaign Spend & Promotion Coverage |
| **Report Layer & UX** | 1 basic page (`10` visuals, Page 2 blank) | 2 validation pages (`tableEx` cross-check grids + `2` `cardVisual`s) | **3 `1920×1080` Executive Pages** (`Sales`, `Orders`, `Customer & unit economics`) styled with **`DataFlip Supply Chain Dark`** (`#0F172A`) |

---
