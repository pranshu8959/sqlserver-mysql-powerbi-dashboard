# Inventory Data Pipeline & Power BI Dashboard

## 📌 Project Overview

This project simulates a **real-world client scenario** where reporting needed to be migrated from a **Test environment** to **Production** and later from **SQL Server** to **MySQL**.

Key objectives:

* Build data pipeline in SQL Server (Test → Prod)
* Clean and standardize messy production data
* Develop a **2-page Power BI dashboard** with DAX-based KPIs
* Seamlessly migrate data source from SQL Server to MySQL without rewriting DAX
* Validate outputs in **Power BI Service** across different environments

---

## 🔧 Tools & Technologies

* **SQL Server / SSMS** – Test & Production environments
* **MySQL + Connector** – Alternate database for migration
* **Power BI Desktop** – Data cleaning, DAX, and dashboarding
* **Power Query** – Data transformation
* **Power BI Service** – Publishing & validation

---

## ⚙️ Workflow

### 1. Test Environment Setup (SQL Server)

* Imported flat files (`Inventory Dataset`, `Products`) into SQL Server
* Created combined reporting table with join:

```sql
SELECT a.orderDate, a.productID, a.availability, a.demand,
       b.product_name, b.unit_price
INTO NewTable
FROM TestInventory a
LEFT JOIN Products b ON a.productID = b.productID;
```

* Result: **99 rows**

---

### 2. Power BI – Report Development

* Loaded `NewTable` into Power BI
* Cleaned column types in Power Query (Dates, Numbers, Currency)
* Created **calculated measures (DAX)**:

```DAX
Total Demand = SUM('DemandAvailability'[Demand])  
Total Availability = SUM('DemandAvailability'[Availability])  
Average Demand per Day = DIVIDE([Total Demand], [Total Number of Days])  
Total Profit = SUMX(FILTER('DemandAvailability', [Profit/Loss] > 0), [Profit/Loss] * [Unit Price])  
```

* Built **2 Pages**:

  * **Page 1 – Supply/Demand** → Avg Demand/Day, Avg Availability/Day, Total Shortage, Monthly Trends
  * **Page 2 – Profit/Loss** → Total Profit, Total Loss, Avg Daily Loss, Product-level breakdown

---

### 3. Production Migration (SQL Server → Prod)

* Imported Production dataset (**1,043 rows**)
* Fixed **inconsistent Product IDs** (21 → 7, 22 → 11, etc.)
* Rebuilt `NewTable` in Prod with same schema → switched Power BI source via **Data Source Settings**
* Validated KPIs matched SQL results

---

### 4. Database Migration (SQL Server → MySQL)

* Created `new_table` in MySQL with same join logic
* Installed **MySQL Connector** and connected Power BI
* Used **Advanced Editor** in Power Query to replace SQL Server source with MySQL source code
* Preserved all steps, DAX, and visuals without rework

---

### 5. Publishing & Validation

* Published reports to two Power BI workspaces:

  * `SQL Server Data Source`
  * `MySQL Data Source`
* Validated metrics (e.g., Avg Demand `48.65`, Total Profit `301K`) matched across environments

---

## 📊 Key Insights

* Identified **supply shortages vs demand** by product
* Quantified **daily average losses and profits**
* Showed that **clean data is critical** before reporting (mismatched IDs, nulls, formats)
* Achieved **cross-database reporting** with zero DAX rework

---

## 🚀 Outcomes

* End-to-end **data pipeline & BI reporting** delivered
* Demonstrated **data engineering + visualization skills**
* Built a **scalable Power BI dashboard** validated across Test, Prod, and MySQL




