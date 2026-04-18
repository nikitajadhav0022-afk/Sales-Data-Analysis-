# Sales-Data-Analysis-PowerBI-Dashboard

### Dashboard Link : https://app.powerbi.com/links/P34E7vAaWp?ctid=91577f61-0170-494b-a390-0f33a2bb8755&pbi_source=linkShare

## Dashboard Walkthrough
[Watch the Dashboard Demo on YouTube](https://youtu.be/u26KUuPvMyg)

## Problem Statement

This dashboard analyzes **retail sales data** to provide actionable insights on revenue, profit, quantity sold, product performance, and customer trends. Built using a proper **Star Schema data model**, it enables business stakeholders to slice and dice sales data across products, customers, promotions, and time dimensions.

The dashboard helps identify top and bottom performing products, track sales trends over time, measure the impact of promotions on overall revenue, and compare performance across any two user-selected time periods.

---

## Business Requirements

| # | Requirement | Visual Used |
|---|---|---|
| 1 | Top/Bottom 5 Products by Sales, Profit, Quantity Sold | Bar Charts with Top N / Bottom N Visual Level Filters |
| 2 | How do sales trends vary over time (daily, monthly, quarterly, annually)? | Line Chart |
| 3 | Show relationship between Sales & Profit | Scatter Plot |
| 4 | Compare Sales/Profit/Quantity Sold between any two periods selected by user | Clustered Column Chart + 2 Date Slicers (2 Approaches) |
| 5 | Average discount offered in each promotion category | Bar Chart |
| 6 | Total number of orders | KPI Card (Index Column added in PQE) |
| 7 | Show Sales/Profit/Discount/Net Sales/all fields per order filtered by Product/Date/Customer/Promotion | Table Visual + 4 Slicers + DAX Filter Behaviour |
| 8 | Show sales by different cities | Horizontal Bar Chart |

---

## Project Highlights

- **5-page** interactive Power BI report built on a **Star Schema** data model
- **5 tables**: 1 Fact Table + 3 Dimension Tables + 2 Date Tables + 1 Measures Table
- **2 Date Tables** with `USERELATIONSHIP` DAX — advanced role-playing dimension technique
- **2 Approaches** implemented for Requirement 4 (date period comparison)
- **3 Filter Types** used — Visual Level, Page Level, Report Level
- **Edit Interactions** to control cross-visual filter behaviour
- **Changing Filter Behaviour** for Dimension Table Slicers using DAX
- Extensive data transformation in **Power Query Editor**
- Published to **Power BI Service**

---

## Data Model — Star Schema

<img width="1600" height="881" alt="Image" src="https://github.com/user-attachments/assets/f0036220-5846-414d-ae8a-8015b3b94aa6" />

*Star Schema with Fact Table at center connected to Dim Product, Dim Customers, Dim Promotion, Date Table 1 (active), Date Table 2 (inactive), and Measures Table*

### Tables Overview

| Table | Type | Rows | Columns | Description |
|---|---|---|---|---|
| Fact Table | Fact | **3,510** | 12 | Core transactional data — Orders, Sales, Profit |
| Dim Customers | Dimension | **50** | 7 | Customer details — Name, City, State, Pincode |
| Dim Product | Dimension | **30** | 4 | Product catalog — Name, Line, Price (INR) |
| Dim Promotion | Dimension | **5** | 6 | Promotion details — Name, Ad Type, Coupon, Discount |
| Date Table 1 | Date | — | 1 | Auto-generated calendar (CALENDARAUTO) — Active relationship |
| Date Table 2 | Date | — | 1 | Role-playing date table — Inactive relationship (USERELATIONSHIP) |
| Measures Table | Measures | — | — | Centralized DAX measures storage |

### Relationships

- **Dim Product** → Fact Table (ProductID) — One to Many — Unidirectional
- **Dim Customers** → Fact Table (CustomerID) — One to Many — Unidirectional
- **Dim Promotion** → Fact Table (PromotionID) — One to Many — Unidirectional
- **Date Table 1** → Fact Table (Date) — One to Many — **Active** (solid line)
- **Date Table 2** → Fact Table (Date) — One to Many — **Inactive** (dotted line — activated via USERELATIONSHIP)

---

## Data Source

- **Microsoft Excel** (loaded directly into Power BI Desktop)
- 4 separate source sheets: Fact Table, Dim Customers, Dim Product, Dim Promotion

---

## Steps Followed

### Data Loading & Profiling

- **Step 1:** Loaded 4 source tables into Power BI Desktop.
- **Step 2:** Performed **Data Profiling** — Column Distribution, Column Quality, Column Profile on entire dataset.

### Data Transformation in Power Query Editor

**Fact Table** (3,510 rows, 12 columns):
- Promoted Headers, Changed Type
- **Merged Queries** — merged with Dim Product to bring in product details
- **Expanded Dim Product** — expanded merged columns
- Renamed Columns, Removed Columns, Reordered Columns
- **Added Custom Column — Profit** → `Net Sales * 10/100`
  > Profit is assumed to be 10% of Net Sales (as per business requirement)
- **Added Index Column** → used as unique Order ID for counting Total Number of Orders (Requirement 6)
- Replaced Value — fixed data inconsistencies
- Multiple type changes with locale settings

**Dim Product** (30 rows, 4 columns):
- Source, Navigation, Promoted Headers, Changed Type

**Dim Promotion** (5 rows, 6 columns):
- Source, Navigation, Changed Type, Promoted Headers
- **Added Conditional Column** — created discount/price reduction category
- Renamed Columns

**Dim Customers** (50 rows, 7 columns):
- Source, Navigation, Promoted Headers, Changed Type
- Columns: Customer ID, Customer Name, City, State, Pincode, EmailID, Phone Number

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

### Data Modeling

- **Step 3:** Defined **Primary Keys** on all dimension tables and established relationships in Model View.
- **Step 4:** Set **Cardinality** as One-to-Many for all Fact ↔ Dimension relationships.
- **Step 5:** Built **Star Schema** — Fact Table at center, all dimension tables connected via foreign keys.
- **Step 6:** Created **2 Date Tables** using `CALENDARAUTO()` from Modeling tab → New Table.
  - `CALENDARAUTO()` automatically scans all date columns in the data model and generates a complete calendar table.
  - Set date column data types and formats to match the Fact Table date column.
  - **Date Table 1** → Active relationship with Fact Table (solid line, Single cross-filter direction)
  - **Date Table 2** → Inactive relationship with Fact Table (dotted line — activated in DAX via `USERELATIONSHIP`)

---

## Filter Types Used

| Filter Type | Scope | Used For |
|---|---|---|
| **Visual Level Filter** | Applies to one specific visual only | Top N / Bottom N filter on each bar chart for Requirement 1 |
| **Page Level Filter** | Applies to all visuals on one page | Filtering entire pages by specific dimensions |
| **Report Level Filter** | Applies to all pages and all visuals | Global filters across the entire report |

> **Requirement 1 implementation:** Top/Bottom 5 products were achieved using **Visual Level Filters** on each bar chart → Filters Pane → Product Name → Change to **Top N** → set value to 5 → drag Sum of Net Sales as the ranking field → Apply Filter.

---

## DAX Measures

All measures stored in a centralized **Measures Table**.

### Sum of Net Sales *(for Date Period Comparison — Requirement 4)*
```dax
Sum of Net Sales = 
CALCULATE(
    SUM('Fact Table'[Net Sales]),
    ALL('Date Table 1'),
    USERELATIONSHIP('Date Table 2'[Date],'Fact Table'[Date (dd/mm/yyyy)])
)
```
> `ALL('Date Table 1')` — Removes all filters coming from Date Table 1
> `USERELATIONSHIP(...)` — Activates the inactive relationship with Date Table 2
> **Net effect:** This measure calculates Net Sales using Date Table 2 (Slicer 2) instead of Date Table 1 (Slicer 1)

### Total Profit *(for Date Period Comparison)*
```dax
Total Profit = 
CALCULATE(
    SUM('Fact Table'[Profit]),
    ALL('Date Table 1'),
    USERELATIONSHIP('Date Table 2'[Date],'Fact Table'[Date (dd/mm/yyyy)])
)
```

### Total Quantity Sold *(for Date Period Comparison)*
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

### Sum Dim *(for Filter Behaviour — Requirement 7)*
```dax
Sum Dim = SUM('Fact Table'[Net Sales])
```

---

## Report Pages & Snapshots

### Page 1 — Overview

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/ed56b80e-4e0e-49cd-8eb0-ff1a71daf4a6" />


**Visuals:**
- Horizontal Bar Chart — Net Sales by City (Requirement 8)
- KPI Card — Total Number of Orders: **3,510** (Requirement 6)
- Bar Chart — Average Discount by Promotion Categories (Requirement 5)
- Scatter Plot — Profit vs Net Sales showing linear relationship (Requirement 3)
- Area/Column Chart — Sales Trends by Period 2020–2024 (Requirement 2)

---

### Page 2 — TOP/BOTTOM 5 Analysis

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/1fc74b77-ef08-4641-aa9f-b9f7c8267939" />

**Visuals:** 6 bar charts using **Visual Level Top N / Bottom N filters** (Requirement 1)
- TOP 5 Products by Sales | BOTTOM 5 Products by Sales
- TOP 5 Products by Quantity | BOTTOM 5 Products by Quantity
- TOP 5 Products by Profit | BOTTOM 5 Products by Profit

---

### Page 3 — Comparison Sales/Profit/Quantity (Requirement 4 — Approach 1)

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/a0a71b33-7257-444e-97ca-eb61a4165a2a" />

**Approach 1 — Using 2 Date Tables + USERELATIONSHIP DAX:**
- 2 independent date range slicers (Date Filter 1 and Date Filter 2)
- Date Filter 1 → controls orange bars via active Date Table 1 relationship
- Date Filter 2 → controls purple bars via inactive Date Table 2 + `USERELATIONSHIP` DAX
- 3 Clustered Column Charts: Total Sales, Total Profit, Total Quantity Sold

> **Note:** Approach 1 increases data model size by adding 2 Date Tables. It was implemented as a learning exercise to demonstrate the USERELATIONSHIP pattern.

---

### Page 4 — Edit Interactions (Requirement 4 — Approach 2)

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/df4c08c1-5c5f-4ccb-a494-1f44ef451563" />

**Approach 2 — Using Edit Interactions (preferred approach):**
- Same 2 date slicers but **without additional Date Tables**
- Used **Format tab → Edit Interactions** to control which visuals each slicer affects
- Date Filter 1 → set to interact only with orange bar charts (None for purple)
- Date Filter 2 → set to interact only with purple bar charts (None for orange)

> **Why Approach 2 is preferred:** Does not increase data model size. Whenever a requirement can be fulfilled without adding to the data model, this approach should be chosen.

---

### Page 5 — Table Visual (Requirement 7)

<img width="1600" height="1000" alt="Image" src="https://github.com/user-attachments/assets/ffb08612-adda-43e1-9d40-57f9454ea796" />

**Visuals:**
- Full granular data table showing all columns per order
- 4 Slicers: Date, Customer Name, Product Name, Promotion Name
- Filters Pane with visual level filter on Sum Dim (is not blank)

---

## Key KPIs

| KPI | Value |
|---|---|
| Total Number of Orders | 3,510 |
| Total Sales (Full Period) | 89M |
| Total Profit (Full Period) | 8.9M |
| Total Quantity Sold | 5.1K |

---

## TOP/BOTTOM 5 Analysis Results

### TOP 5 Products by Sales
| Rank | Product | Sales |
|---|---|---|
| 1 | Apple iPhone 14 | 21.4M |
| 2 | Apple MacBook Air | 19.6M |
| 3 | Sony Bravia 55" TV | 19.4M |
| 4 | Samsung Galaxy S21 | 15.3M |
| 5 | HP Pavilion Laptop | 14.4M |

### BOTTOM 5 Products by Sales
| Rank | Product | Sales |
|---|---|---|
| 1 | Colgate Toothpaste | 0.02M |
| 2 | Dove Soap Pack | 0.08M |
| 3 | Nivea Body Lotion | 0.08M |
| 4 | L'Oreal Shampoo | 0.17M |
| 5 | Tupperware Lunch Box | 0.26M |

### TOP 5 Products by Quantity
| Rank | Product | Units |
|---|---|---|
| 1 | Apple iPhone 14 | 281 |
| 2 | Raymond Suit | 274 |
| 3 | Fossil Smartwatch | 269 |
| 4 | Zara Casual Shirt | 269 |
| 5 | IFB Microwave Oven | 259 |

### Average Discount by Promotion Category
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
- But that filter **cannot propagate further** to other Dimension tables ❌
- So **Product Name, Promotion Name, Date slicers do NOT react** — they still show all values

This is the default behavior of unidirectional relationships.

### The Solution — DAX Measure as a Filter

To make **all** Dimension Table slicers interact dynamically with each other, the `Sum Dim` DAX measure was added to the **Filters Pane of every dimension table slicer** with the condition:

> **"Show items when the value is not blank"**

```dax
Sum Dim = SUM('Fact Table'[Net Sales])
```

### How It Works — Step by Step

```
Step 1: Select "Ananya Mehta" in the Customer Name slicer

Step 2: Filter travels to the Fact Table
        → Fact Table now shows only rows for Ananya Mehta

Step 3: For every other Dimension slicer (Product, Promotion, Date),
        Power BI calculates Sum Dim for each item:
        → Items related to Ananya Mehta   = Net Sales value exists (NOT blank) ✅
        → Items with no relation to her   = Net Sales = BLANK ❌

Step 4: The "is not blank" condition on ALL other slicers
        → Hides all items where Sum Dim = BLANK
        → All slicers now show only values relevant to Ananya Mehta
```

**Result:** All dimension slicers **dynamically update together** when any one slicer is selected! ✅

### Why This Works
- `Sum Dim` is **context-aware** — it evaluates within the current filter context
- When any slicer filters the Fact Table, Net Sales for unrelated dimension items becomes **BLANK**
- The **"is not blank"** condition bridges the gap between dimension tables
- This **simulates bidirectional filtering** without enabling it in the data model

### Screenshots — Adding Sum Dim to All Slicers

**Step 1 — Adding Sum Dim to Date slicer:**

<img width="1600" height="834" alt="Image" src="https://github.com/user-attachments/assets/1b406f83-b23e-44f6-afb1-6bd09386e5b5" />

**Step 2 — Adding Sum Dim to Product Name slicer:**

<img width="1600" height="877" alt="Image" src="https://github.com/user-attachments/assets/0e743922-467a-418b-83ff-56270f5cb05f" />

**Step 3 — Adding Sum Dim to Customer Name slicer:**

<img width="1600" height="728" alt="Image" src="https://github.com/user-attachments/assets/45899e4e-8146-4de4-a29d-a6aee9aa07eb" />

**Step 4 — Adding Sum Dim to Promotion Name slicer:**

<img width="1600" height="886" alt="Image" src="https://github.com/user-attachments/assets/b117582b-0af0-4a79-a027-e724e53beb49" />

### Screenshots — Dynamic Filtering in Action

**Selecting a customer — all other slicers update dynamically:**

<img width="1600" height="817" alt="Image" src="https://github.com/user-attachments/assets/c737c605-ac1f-48ba-b633-473b2e7b5d82" />

**Selecting a product — other slicers show only related values:**

<img width="1600" height="844" alt="Image" src="https://github.com/user-attachments/assets/20ff2a1e-5f3f-4058-8af9-2e1af1e7f58c" />

**Selecting a promotion — slicers filter to relevant customers & products:**

<img width="1600" height="865" alt="Image" src="https://github.com/user-attachments/assets/bfedaea5-b6e5-4067-90db-e5cb96374d3a" />

**Selecting a date — all slicers update to show values for that period:**

<img width="1600" height="829" alt="Image" src="https://github.com/user-attachments/assets/9938bc00-6c95-4d35-bc2f-2aa31ce0e2c0" />

---

## Key Features Implemented

| Feature | Details |
|---|---|
| Star Schema | Fact Table connected to 3 Dimension Tables + 2 Date Tables |
| Primary & Foreign Keys | Defined on all dimension tables for proper relationships |
| Cardinality | One-to-Many relationships across all table joins |
| Role-Playing Dimension | 2 Date Tables with USERELATIONSHIP DAX pattern |
| CALENDARAUTO | Auto-generated date tables from model date columns |
| Profit Column | Created in PQE as Custom Column — 10% of Net Sales |
| Index Column | Added in PQE for unique Order ID to count Total Orders |
| Merge Queries | Fact Table merged with Dim Product in Power Query |
| Visual Level Filter | Top N / Bottom N for Top/Bottom 5 products analysis |
| Page Level Filter | Applied to all visuals on specific pages |
| Report Level Filter | Applied across entire report |
| Scatter Plot | Shows linear relationship between Sales and Profit |
| Edit Interactions | Controls which visuals each date slicer affects (Approach 2) |
| Filter Behaviour | Sum Dim DAX measure added to all dim slicers (is not blank) |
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
- DAX — CALCULATE, USERELATIONSHIP, CALENDARAUTO, SUM, ALL
- Microsoft Excel (data source)
- Data Modeling — Star Schema, Primary/Foreign Keys, Cardinality#
