# 🏗️ Enterprise Supply Chain & Sales Data Modeling in Power BI — Star & Galaxy Schema Evolution

> **Guided Project Architecture Credit:** **Baraa Khatib Salkini** (*Data with Baraa*) — [*Power BI Data Modeling Portfolio Project End-to-End (Nightmare Data Model)*](https://youtu.be/pQSMbRA3O6g)  
> **Deliverable Scope:** Architectural & DAX evolution from a **2-table starter dashboard (`My_First_Dashboard.pbix`)** → the **14-table Guided Clean Galaxy Schema (`Project_Clean_Model.pbix` / `project_datamodel.pbix`)** → my **16-table, 3-page 1920×1080 Production BI Suite (`Sattik_Datamodel_2.pbix`)**.

[Power BI Data Model Comparison](/home/sattikm/.gemini/antigravity/brain/098305eb-79cf-49c1-86d9-13e198e4a676/pbix_datamodel_comparison.png)

---

## 🔍 Executive Model Comparison (`Enterprise Supply Chain.pbix` vs. `Enterprise Supply Chain.pbix` vs. Starter)

*(Note: Inspecting `Project_Clean_Model.pbix` and `project_datamodel.pbix` confirms they share identical content (`sha256[:16] = d263231883b6ceb6`) and serve as the 14-table clean modeling baseline.)*

| Engineering Dimension | 1. Starter (`My_First_Dashboard.pbix`) | 2. Guided Clean (`Project_Clean_Model.pbix`) | 3. My Extended Model (`Sattik_Datamodel_2.pbix`) |
| :--- | :--- | :--- | :--- |
| **Schema Pattern & Tables** | **2 Tables** (`customers`, `orders`) | **14 Tables** (`6` Dim + `6` Fact + `security` + `_measures`) | **16 Tables** (`6` Dim + `6` Fact + `Supp_security` + `_measures` + **`Dim_status`** + **`order_line_summary`**) |
| **Date Intelligence** | Auto Date Hierarchy on `orders.order_date` | `dim_date` using built-in `Date.Variation.Date Hierarchy` | **Explicit `Dim_date` columns** (`Year`, `Quarter_Name`, `Month`, `month_name`) — avoids hidden Auto Date bloat |
| **Measure Repository (`_measures`)** | None (implicit visual aggregations like `Sum(orders.sales)` and `Min(orders.order_id)`) | Validation baseline (`total_sales`, `total_orders`, `_measures` node `234×72`) | **40+ Production KPIs** across Finance, Fulfillment, P90 Cycle-Time & Unit Economics (`_measures` node `234×476.67`) |
| **Multi-Fact Coverage** | Single order table only | Validates `fact_sales`, `fact_inventory`, `fact_sales_targets` against `dim_date` | Full reporting across Sales, Targets, Inventory, Order Process, Campaign Spend & Promotion Coverage |
| **Report Layer & UX** | 1 basic page (`10` visuals, Page 2 blank) | 2 validation pages (`tableEx` cross-check grids + `2` `cardVisual`s) | **3 `1920×1080` Executive Pages** (`Sales`, `Orders`, `Customer & unit economics`) styled with **`DataFlip Supply Chain Dark`** (`#0F172A`) |

---

## 🧱 Schema Buildup Walkthrough (From "Nightmare" Tables to Galaxy Star Schema)

Following **Baraa Khatib Salkini's** end-to-end modeling framework (`youtu.be/pQSMbRA3O6g`), transforming raw multi-domain extracts into an analytics-ready semantic model followed five architectural stages:

### Stage 1 — Separating Facts from Conformed Dimensions (Replacing Flat Tables)
In `My_First_Dashboard.pbix`, mixing customer attributes, geography, products, and transactions into just `customers` and `orders` leads to redundant storage and fragile visual aggregations (such as `Min(orders.order_id)` instead of true distinct counts).  
In `Project_Clean_Model.pbix`, data is normalized into clean **Conformed Dimensions** (`dim_customer`, `dim_product`, `dim_geo`, `dim_order_flags`, `dim_campaign`, `dim_date`) feeding **6 Multi-Grain Fact Tables** (`fact_sales`, `fact_inventory`, `fact_campaign_spend`, `fact_promotion_coverage`, `fact_order_process`, `fact_sales_targets`) — forming a true **Galaxy / Constellation Schema** with isolated `_measures` and Row-Level Security (`security`).

### Stage 2 — Extending the Model in `Sattik_Datamodel_2.pbix`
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

Reviewing the `.pbix` metadata directly surfaced **3 model-hygiene improvements** to make `Sattik_Datamodel_2.pbix` even cleaner for self-service users:
1. **Hide Degenerate Fact Columns:** On Page 1 (`Sales`), the bar chart slices by `Dim_order_flags[Channel]` while the donut chart references `Fact_sales[Channel]`. **Fix:** Hide `Fact_sales[Channel]` in Model View so report authors always slice through the conformed dimension `Dim_order_flags`.
2. **Standardize Naming & Fix Minor Typos:** Rename `_measures[Avg orders per customeer]` → `Avg Orders per Customer`, standardize `Dim_products` / `order_line_summary` / `Supp_security` casing consistently, and clean legacy source-column naming from the baseline (`fact_inventory[untis]`, mixed `LineTotal` vs `line_total`).
3. **Two-Stage Portfolio Presentation:** Keep `Project_Clean_Model.pbix` alongside `Sattik_Datamodel_2.pbix` in this repository so interviewers can inspect both the **clean schema validation stage** and the **full 3-page dark-theme analytical application**.

---

## 🙏 Acknowledgments

A sincere thank you to **Baraa Khatib Salkini** (*Data with Baraa*) for his clear, visual walkthrough of enterprise Power BI data modeling in [**"Power BI Data Modeling Portfolio Project End-to-End (Nightmare Data Model)"**](https://youtu.be/pQSMbRA3O6g). Breaking down fact-dimension grain, multi-fact Galaxy schemas, and model validation steps laid the architectural foundation that enabled extending the baseline model into a full 3-page supply chain and unit economics suite.

---

### 🏷️ GitHub Topics
`powerbi` `data-modeling` `star-schema` `galaxy-schema` `dax` `supply-chain-analytics` `business-intelligence` `data-with-baraa`
