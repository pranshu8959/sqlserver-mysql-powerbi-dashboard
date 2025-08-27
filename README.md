# Inventory-data-pipeline-powe using **SQL Server, MySQL, and Power BI** covering data pipeline setup, test-to-production migration, data cleaning, DAX-based KPIs, and interactive dashboard reporting.


**📌 Description:**
End-to-end inventory analytics project
---

## 📌 Project Overview

This project simulates a client case where reporting was migrated from a **Test environment** to **Production**, and later from **SQL Server** to **MySQL**, without rewriting DAX. It includes data cleaning, table creation, and a **two-page Power BI dashboard** for supply, demand, and profit/loss analysis.

---

## 🔧 Tools & Technologies

* SQL Server / SSMS
* MySQL + Connector
* Power BI Desktop (Power Query, DAX)
* Power BI Service

---

## ⚙️ Workflow & SQL Queries

### 1. **Test Environment Setup (SQL Server)**

Imported flat files into SQL Server → joined into reporting table `NewTable`:

```sql
-- Join inventory with product details into reporting table
SELECT a.orderDate, a.productID, a.availability, a.demand,
       b.product_name, b.unit_price
INTO NewTable
FROM [Test Environment Inventory Data Set] a
LEFT JOIN products b ON a.productID = b.productID;
```

Check distinct values:

```sql
SELECT DISTINCT productID FROM [Test Environment Inventory Data Set];
SELECT DISTINCT orderDate FROM [Test Environment Inventory Data Set];
```

---

### 2. **Production Migration (SQL Server)**

Imported full dataset (1,043 rows) → fixed mismatched product IDs:

```sql
-- Fix inconsistent product IDs in production
UPDATE dbo.ProductInventoryEnvironmentInventoryDataSet
SET ProductID = 7
WHERE ProductID = 21;

UPDATE dbo.ProductInventoryEnvironmentInventoryDataSet
SET ProductID = 11
WHERE ProductID = 22;
```

Rebuilt reporting table in Prod:

```sql
-- Recreate reporting table in Production
SELECT a.orderDate, a.productID, a.availability, a.demand,
       b.product_name, b.unit_price
INTO NewTable
FROM dbo.ProductInventoryEnvironmentInventoryDataSet a
LEFT JOIN dbo.products b ON a.productID = b.productID;
```

---

### 3. **Database Migration (SQL Server → MySQL)**

When client shifted to MySQL, created equivalent table there:

```sql
-- Create new reporting table in MySQL
CREATE TABLE new_table AS
SELECT a.order_date AS order_date, a.product_id AS product_id,
       a.availability, a.demand,
       b.productName AS product_name, b.unitPrice AS unit_price
FROM production_inventory a
LEFT JOIN products b ON a.product_id = b.productID;
```

---

## 📊 DAX Measures in Power BI

```DAX
Total Number of Days = DISTINCTCOUNT('DemandAvailability'[orderDate])

Total Demand = SUM('DemandAvailability'[Demand])
Total Availability = SUM('DemandAvailability'[Availability])

Average Demand per Day = DIVIDE([Total Demand], [Total Number of Days])
Average Availability per Day = DIVIDE([Total Availability], [Total Number of Days])

Total Supply Shortage = [Total Demand] - [Total Availability]

Profit/Loss (col) = 'DemandAvailability'[Availability] - 'DemandAvailability'[Demand]

Total Loss = SUMX(
  FILTER('DemandAvailability', 'DemandAvailability'[Profit/Loss] < 0),
  'DemandAvailability'[Profit/Loss] * 'DemandAvailability'[Unit Price]
)

Total Profit = SUMX(
  FILTER('DemandAvailability', 'DemandAvailability'[Profit/Loss] > 0),
  'DemandAvailability'[Profit/Loss] * 'DemandAvailability'[Unit Price]
)

Average Loss Per Day = DIVIDE([Total Loss], [Total Number of Days])
```

---

## 📊 Dashboard Pages

**Page 1 – Supply/Demand**

* KPIs: Avg Demand/Day, Avg Availability/Day, Total Shortage
* Monthly transaction trends
* Filters: Product, Order Date

**Page 2 – Profit/Loss**

* KPIs: Total Profit, Total Loss, Avg Daily Loss
* Profit/Loss trends
* Product-level breakdown (Treemap / Top Products)

---

## 📈 Key Insights

* **Test (99 rows)** → **Prod (1,043 rows)** scaling required data quality fixes
* Supply shortages clearly highlighted per product
* **Savings from clean IDs**: mismatches could have miscalculated demand/supply
* Switching **SQL Server → MySQL** required **zero DAX rework**

---

## 🚀 Outcomes

* End-to-end pipeline from Test → Prod → MySQL
* Delivered a professional **2-page Power BI report** with 10+ KPIs
* Showcased **SQL + Power BI integration skills**
* Validated results in Power BI Service workspaces

---



