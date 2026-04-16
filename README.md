# Sales-Data-Analysis-PowerBI-Dashboard

### Dashboard Link : https://app.powerbi.com/links/P34E7vAaWp?ctid=91577f61-0170-494b-a390-0f33a2bb8755&pbi_source=linkShare

## Problem Statement

This dashboard analyzes **retail sales data** to provide actionable insights on revenue, profit, quantity sold, product performance, and customer trends. Built using a proper **Star Schema data model**, it enables business stakeholders to slice and dice sales data across products, customers, promotions, and time dimensions.

The dashboard helps identify top and bottom performing products, track sales trends over time, and measure the impact of promotions on overall revenue — making it a comprehensive sales intelligence tool.

---

## Project Highlights

- Multi-page Power BI report built on a **Star Schema** data model
- **5 tables**: 1 Fact Table + 3 Dimension Tables + 1 Measures Table
- **2 Date Tables** with **USERELATIONSHIP** DAX — advanced role-playing dimension technique
- Extensive **data transformation** in Power Query Editor (Merge Queries, Custom Columns, etc.)
- **Top/Bottom 5** Products by Sales, Quantity and Profit analysis
- **Different types of filters** in Filters Pane
- **Edit Interactions** between visuals
- **Changing Filter Behaviour** for Dimension Table Slicers
- Published to **Power BI Service**

---

## Data Model — Star Schema

<img width="1600" height="881" alt="Image" src="https://github.com/user-attachments/assets/f0036220-5846-414d-ae8a-8015b3b94aa6" />

*Star Schema with Fact Table at center connected to Dim Product, Dim Customers, Dim Promotion, Date Table 1, Date Table 2, and Measures Table*

### Tables Overview

| Table | Type | Rows | Columns | Description |
|---|---|---|---|---|
| Fact Table | Fact | 3,510 | 12 | Core transactional data — Orders, Sales, Profit |
| Dim Customers | Dimension | 50 | 7 | Customer details — Name, City, State, Pincode |
| Dim Product | Dimension | 30 | 4 | Product catalog — Name, Line, Price (INR) |
| Dim Promotion | Dimension | 5 | 6 | Promotion details — Name, Ad Type, Coupon, Discount |
| Date Table 1 | Date | — | 1 | Auto-generated calendar (CALENDARAUTO) |
| Date Table 2 | Date | — | 1 | Role-playing date table for USERELATIONSHIP |
| Measures Table | Measures | — | — | Centralized DAX measures storage |

### Relationships

- **Dim Product** → Fact Table (ProductID) — One to Many
- **Dim Customers** → Fact Table (CustomerID) — One to Many
- **Dim Promotion** → Fact Table (PromotionID) — One to Many
- **Date Table 1** → Fact Table (Date) — One to Many (active)
- **Date Table 2** → Fact Table (Date) — One to Many (inactive — used via USERELATIONSHIP)

---

## Data Source

- **Microsoft Excel** (loaded directly into Power BI Desktop)
- 5 separate source files/sheets loaded as individual queries

---

## Steps Followed

### Data Loading & Profiling

- **Step 1:** Loaded 4 source tables into Power BI Desktop — Fact Table, Dim Customers, Dim Product, Dim Promotion.
- **Step 2:** Performed **Data Profiling** on all tables — checked Column Distribution, Column Quality, and Column Profile based on entire dataset.

### Data Transformation in Power Query Editor

**Fact Table** (most complex — 999+ rows, 12 columns):
- Promoted Headers, Changed Type
- **Merged Queries** — merged with Dim Product to bring in product details
- **Expanded Dim Product** — expanded merged columns
- Renamed Columns, Removed Columns, Reordered Columns
- **Added Custom columns** (3 custom columns added)
- **Replaced Value** — fixed data inconsistencies
- **Added Index** column
- Multiple type changes with locale settings

**Dim Product** (30 rows, 4 columns):
- Source, Navigation, Promoted Headers, Changed Type

**Dim Promotion** (5 rows, 6 columns):
- Source, Navigation, Changed Type, Promoted Headers
- **Added Conditional Column** — created discount category
- Renamed Columns

**Dim Customers** (50 rows, 7 columns):
- Source, Navigation, Promoted Headers, Changed Type
- Columns: Customer ID, Customer Name, City, State, Pincode, EmailID, Phone Number

### Data Modeling

- **Step 3:** Defined **Primary Keys** for all dimension tables and set relationships in Model View.
- **Step 4:** Established **Cardinality** (One-to-Many) for all relationships between Fact and Dimension tables.
- **Step 5:** Built **Star Schema** — Fact Table at center, all dimension tables connected via foreign keys.
- **Step 6:** Created **2 Date Tables** using `CALENDARAUTO()`:
  - Date Table 1 — active relationship with Fact Table
  - Date Table 2 — inactive relationship, used via `USERELATIONSHIP` in DAX for role-playing dimension pattern

### Power Query Editor Snapshots

**Fact Table — Applied Steps (Part 1)**

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/48aac186-aa3b-4335-97d3-e2060d0c538c" />

**Fact Table — Applied Steps (Part 2)**

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/089b6e06-c75c-4e19-948d-a17791bb6d95" />

**Dim Product**

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/5b7ab26c-8481-4b31-9c67-23e6b2cc0a28" />

**Dim Promotion**

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/2472977c-e310-4d37-ba09-dd9cc9a240b7" />

**Dim Customers**

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/e202bcde-92b7-4a9c-a5e7-dabe05c2129c" />

---

## DAX Measures

All measures stored in a centralized **Measures Table**.

### Sum of Net Sales
```dax
Sum of Net Sales = 
CALCULATE(
    SUM('Fact Table'[Net Sales]),
    ALL('Date Table 1'),
    USERELATIONSHIP('Date Table 2'[Date],'Fact Table'[Date (dd/mm/yyyy)])
)
```
> Uses `USERELATIONSHIP` to activate the inactive Date Table 2 relationship while deactivating Date Table 1 using `ALL()`.

### Total Profit
```dax
Total Profit = 
CALCULATE(
    SUM('Fact Table'[Profit]),
    ALL('Date Table 1'),
    USERELATIONSHIP('Date Table 2'[Date],'Fact Table'[Date (dd/mm/yyyy)])
)
```

### Total Quantity Sold
```dax
Total Quantity Sold = 
CALCULATE(
    SUM('Fact Table'[Units Sold]),
    ALL('Date Table 1'),
    USERELATIONSHIP('Date Table 2'[Date],'Fact Table'[Date (dd/mm/yyyy)])
)
```

### Date Tables
```dax
Date Table 1 = CALENDARAUTO()
Date Table 2 = CALENDARAUTO()
```

### Sum Dim (base measure)
```dax
Sum Dim = SUM('Fact Table'[Net Sales])
```

---

## Report Snapshots (Power BI Desktop)

### Page 1 — Overview

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/ed56b80e-4e0e-49cd-8eb0-ff1a71daf4a6" />

*Bar chart (Net Sales by City), KPI Card (3,510 Orders), Average Discount by Promotion Categories, Profit vs Net Sales scatter plot, Sales Trends by Period (2020–2024)*

### Page 2 — TOP/BOTTOM 5 Analysis

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/1fc74b77-ef08-4641-aa9f-b9f7c8267939" />

*Top 5 and Bottom 5 Products by Sales, Quantity, and Profit — 6 bar charts*

### Page 3 — Comparison Sales/Profit/Quantity

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/a0a71b33-7257-444e-97ca-eb61a4165a2a" />

*Side-by-side comparison of Total Sales, Total Profit, and Total Quantity Sold across two independently controlled date ranges using Date Table 1 and Date Table 2 with USERELATIONSHIP*

### Page 4 — Edit Interactions

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/df4c08c1-5c5f-4ccb-a494-1f44ef451563" />

*Demonstrates cross-visual filter interactions — Two date range slicers controlling separate visuals independently*

### Page 5 — Table Visual

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/ffb08612-adda-43e1-9d40-57f9454ea796" />

*Full granular data table with 4 slicers: Date, Customer Name, Product Name, Promotion Name — showing all transaction columns*

---

## Key KPIs

| KPI | Value |
|---|---|
| Total Number of Orders | 3,510 |
| Total Sales (Full Period) | 89M |
| Total Profit (Full Period) | 8.9M |
| Total Quantity Sold | 5.1K |

---

## TOP 5 Products by Sales

| Rank | Product | Sales |
|---|---|---|
| 1 | Apple iPhone 14 | 21.4M |
| 2 | Apple MacBook Air | 19.6M |
| 3 | Sony Bravia 55" TV | 19.4M |
| 4 | Samsung Galaxy S21 | 15.3M |
| 5 | HP Pavilion Laptop | 14.4M |

## BOTTOM 5 Products by Sales

| Rank | Product | Sales |
|---|---|---|
| 1 | Colgate Toothpaste | 0.02M |
| 2 | Dove Soap Pack | 0.08M |
| 3 | Nivea Body Lotion | 0.08M |
| 4 | L'Oreal Shampoo | 0.17M |
| 5 | Tupperware Lunch Box | 0.26M |

## TOP 5 Products by Quantity

| Rank | Product | Units |
|---|---|---|
| 1 | Apple iPhone 14 | 281 |
| 2 | Raymond Suit | 274 |
| 3 | Fossil Smartwatch | 269 |
| 4 | Zara Casual Shirt | 269 |
| 5 | IFB Microwave Oven | 259 |

## Average Discount by Promotion

| Promotion | Avg Discount |
|---|---|
| Weekend Flash Sale | 23K |
| Clearance Sale | 18K |
| Summer Sale | 7K |
| New Year Special | 3K |
| Festive Diwali | 0K |

---



## Advanced Concept — Changing Filter Behaviour for Dimension Table Slicers

### The Problem
In a Star Schema, all relationships are **unidirectional** — filters flow **from Dimension tables → Fact Table only**.

This means:
- Selecting a **Customer Name** in the Customer slicer → filters the Fact Table ✅
- But that filter **cannot propagate further** to other Dimension tables like Dim Promotion ❌
- So the **Promotion Name slicer does NOT react** when you select a customer — it still shows all promotions

This is the default behavior of unidirectional relationships.

### The Solution — DAX Measure as a Filter

To make **all** Dimension Table slicers interact dynamically with each other, a DAX measure was used as a **filter condition** in the Filters Pane of **every dimension table slicer** (Customer Name, Product Name, Promotion Name, Date):

```dax
Sum Dim = SUM('Fact Table'[Net Sales])
```

This measure was added to the **Filters Pane of all dim table slicers** with the condition:
> **"Show items when the value is not blank"**

### How It Works — Step by Step

```
Step 1: Select "Ananya Mehta" in the Customer Name slicer

Step 2: Filter travels to the Fact Table
        → Fact Table now only shows rows for Ananya Mehta

Step 3: For every other Dimension table slicer (Product, Promotion, Date),
        Power BI calculates Sum Dim (Sum of Net Sales) for each item:
        → Items Ananya Mehta is related to  = Net Sales exists (NOT blank) ✅
        → Items she has no relation with    = Net Sales = BLANK ❌

Step 4: The "is not blank" condition on ALL other slicers
        → Hides all items where Sum Dim = BLANK
        → All slicers now show only values relevant to Ananya Mehta
```

**Result:** All dimension slicers **dynamically update together** when any one slicer is selected! ✅

### Why This Works
- The DAX measure `Sum Dim` is **context-aware** — it evaluates within the current filter context
- When any slicer filters the Fact Table, the Net Sales for unrelated dimension items becomes **BLANK**
- The **"is not blank"** condition in the Filters Pane acts as a bridge between all dimension tables
- This effectively **simulates bidirectional filtering** across all slicers without enabling it in the data model

### Screenshots — Adding Sum Dim to Filters Pane of All Slicers

**Step 1 — Adding Sum Dim to Date slicer filter:**

<img width="1600" height="834" alt="Image" src="https://github.com/user-attachments/assets/1b406f83-b23e-44f6-afb1-6bd09386e5b5" />

**Step 2 — Adding Sum Dim to Product Name slicer filter:**

<img width="1600" height="877" alt="Image" src="https://github.com/user-attachments/assets/0e743922-467a-418b-83ff-56270f5cb05f" />

**Step 3 — Adding Sum Dim to Customer Name slicer filter:**

<img width="1600" height="728" alt="Image" src="https://github.com/user-attachments/assets/45899e4e-8146-4de4-a29d-a6aee9aa07eb" />

**Step 4 — Adding Sum Dim to Promotion Name slicer filter:**

<img width="1600" height="886" alt="Image" src="https://github.com/user-attachments/assets/b117582b-0af0-4a79-a027-e724e53beb49" />

### Screenshots — Dynamic Filtering in Action

**Selecting a Customer — all other slicers update dynamically:**

<img width="1600" height="817" alt="Image" src="https://github.com/user-attachments/assets/c737c605-ac1f-48ba-b633-473b2e7b5d82" />

**Selecting a Product — other slicers show only related values:**

<img width="1600" height="844" alt="Image" src="https://github.com/user-attachments/assets/20ff2a1e-5f3f-4058-8af9-2e1af1e7f58c" />

**Selecting a Promotion — slicers filter to show relevant customers & products:**

<img width="1600" height="865" alt="Image" src="https://github.com/user-attachments/assets/bfedaea5-b6e5-4067-90db-e5cb96374d3a" />

**Selecting a Date — all slicers update to show values for that period:**

<img width="1600" height="829" alt="Image" src="https://github.com/user-attachments/assets/9938bc00-6c95-4d35-bc2f-2aa31ce0e2c0" />

---

| Feature | Details |
|---|---|
| Star Schema | Fact Table connected to 3 Dimension Tables + 2 Date Tables |
| Primary & Foreign Keys | Defined on all dimension tables for proper relationships |
| Cardinality | One-to-Many relationships across all table joins |
| Role-Playing Dimension | 2 Date Tables with USERELATIONSHIP DAX pattern |
| Merge Queries | Fact Table merged with Dim Product in Power Query |
| Top/Bottom N Filter | Top 5 and Bottom 5 Products by Sales, Quantity, Profit |
| Filter Types | Different filter types used in Filters Pane |
| Edit Interactions | Custom interaction behaviour set between visuals |
| Filter Behaviour | Modified filter behaviour for Dimension Table slicers |
| Measures Table | All DAX measures centralized in dedicated table |

---

## Product Categories

| Category | Sample Products |
|---|---|
| Electronics | Apple iPhone 14, Samsung Galaxy S21, HP Pavilion Laptop, Sony Bravia TV |
| Footwear | Nike Running Shoes, Adidas Sneakers, Puma Sports Shoes |
| Clothing | Levi's Denim Jeans, Zara Casual Shirt, H&M T-Shirt, FabIndia Kurta |
| Home Appliances | Bajaj Mixer Grinder, LG Washing Machine, IFB Microwave Oven |
| Accessories | Titan Wrist Watch, Fossil Smartwatch |
| Kitchenware | Tupperware Lunch Box, Borosil Glass Set |
| Bags | Puma Backpack, American Tourister Suitcase |

---

## Promotions Data

| Promotion | Ad Type | Coupon Code | Discount |
|---|---|---|---|
| Summer Sale | Email | SUMMER21 | 20% off |
| Festive Diwali | Social Media | FESTIVE2022 | 10% off |
| New Year Special | Website Banner | NEWYEAR22 | Buy 1 Get 1 Free |
| Weekend Flash Sale | Mobile Push | FLASH50 | 50% off |
| Clearance Sale | In-App | CLEARANCE23 | 70% off |

---

## Tools & Technologies

- Power BI Desktop & Power BI Service
- Power Query Editor (M Language)
- DAX (Data Analysis Expressions) — CALCULATE, USERELATIONSHIP, CALENDARAUTO, SUM, ALL
- Microsoft Excel (data source)
- Data Modeling — Star Schema, Primary/Foreign Keys, Cardinality
