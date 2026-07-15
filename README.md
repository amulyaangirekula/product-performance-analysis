# 📊 Product Performance Analysis using Snowflake

## 📌 Project Overview

This project analyzes product performance using the Global Superstore dataset. The data is loaded into Snowflake, cleaned using SQL Stored Procedures, processed into an analytics-ready table, and used to generate business reports for management.

The objective is to identify high-performing and low-performing products by analyzing sales and profit across different dimensions such as product, category, and region.

---

# 🎯 Business Problem

Management wants to:

- Clean product data
- Calculate total sales per product
- Calculate total profit per product
- Identify Top 10 and Bottom 10 performing products
- Analyze Category-wise Profit
- Analyze Region-wise Product Performance

---

# 📂 Dataset

- **Dataset:** Global Superstore Dataset
- **Source:** Kaggle
- **Records:** 51,290
- **Columns:** 27

---

# 🔍 Data Profiling

Before loading the dataset into Snowflake, an initial data profiling was performed using a Jupyter Notebook to understand the quality and structure of the dataset.

The following checks were performed:

- Dataset shape and dimensions
- Column names and data types
- Missing value analysis
- Duplicate record analysis
- Summary statistics
- Unique value analysis
- Data type validation
- Identification of unnecessary columns

### Key Findings

- Total Records: **51,290**
- Total Columns: **27**
- Missing Values: **0**
- Duplicate Rows: **0**
- Identified `CONSTANT_COL` as a non-informative column containing the same value for all records.
- Verified that every product belongs to a single category.
- Identified the required columns for product performance analysis.

---

# 🛠️ Tech Stack

- Snowflake
- SQL
- SQL Stored Procedures
- Snowsight
- Jupyter Notebook
- Git
- GitHub

---

# 📁 Project Structure

```text
product-performance-analysis
│
├── data
│   └── Global_Superstore.csv
│
├── notebooks
│   └── data_profiling.ipynb
│
├── sql
│   ├── 01_database_setup.sql
│   ├── 02_load_raw_data.sql
│   ├── 03_clean_data.sql
│   ├── 04_process_data.sql
│   ├── 05_reports.sql
│   ├── 06_validation.sql
│   └── 07_master_etl.sql
│
└── README.md
```

---

# 🔄 ETL Workflow

```text
CSV Dataset
      │
      ▼
Data Profiling
(Jupyter Notebook)
      │
      ▼
RAW_SUPERSTORE
      │
      ▼
SP_CLEAN_DATA()
(Removes CONSTANT_COL & Duplicate Records)
      │
      ▼
CLEAN_SUPERSTORE
      │
      ├──────────────► REGION_PRODUCT_PERFORMANCE
      │
      ▼
SP_PROCESS_DATA()
(Calculates Product-level Sales, Profit & Quantity)
      │
      ▼
PRODUCT_PERFORMANCE
      │
      ├──► TOP_10_PRODUCTS
      ├──► BOTTOM_10_PRODUCTS
      └──► CATEGORY_PROFIT
```

---

# 📋 ETL Process

## Step 1 - Data Loading

- Loaded the Global Superstore CSV into Snowflake.
- Created the `RAW_SUPERSTORE` table.

---

## Step 2 - Data Cleaning

Implemented using the stored procedure:

```sql
SP_CLEAN_DATA()
```

Cleaning operations performed:

- Removed the unnecessary `CONSTANT_COL`
- Removed duplicate records using `SELECT DISTINCT`
- Stored the cleaned data into `CLEAN_SUPERSTORE`

---

## Step 3 - Data Processing

Implemented using the stored procedure:

```sql
SP_PROCESS_DATA()
```

Processing performed:

- Calculated Total Sales per Product
- Calculated Total Profit per Product
- Calculated Total Quantity Sold
- Created the analytics-ready table `PRODUCT_PERFORMANCE`

---

## Step 4 - Report Generation

Generated the following report tables:

- TOP_10_PRODUCTS
- BOTTOM_10_PRODUCTS
- CATEGORY_PROFIT
- REGION_PRODUCT_PERFORMANCE

---

## Step 5 - Master ETL Procedure

Created a master stored procedure:

```sql
SP_RUN_ETL()
```

The master procedure executes the complete ETL pipeline by calling:

- `SP_CLEAN_DATA()`
- `SP_PROCESS_DATA()`

---

# 🗄️ Database Objects

## Tables

- RAW_SUPERSTORE
- CLEAN_SUPERSTORE
- PRODUCT_PERFORMANCE
- TOP_10_PRODUCTS
- BOTTOM_10_PRODUCTS
- CATEGORY_PROFIT
- REGION_PRODUCT_PERFORMANCE

---

## Stored Procedures

### SP_CLEAN_DATA()

Responsible for cleaning the raw dataset by removing unnecessary columns and duplicate records.

---

### SP_PROCESS_DATA()

Responsible for calculating product-level sales, profit and quantity, and creating the `PRODUCT_PERFORMANCE` table.

---

### SP_RUN_ETL()

Executes the complete ETL workflow by calling the cleaning and processing procedures.

---

# 📈 Reports Generated

### Top 10 Products

Displays the top-performing products based on total profit.

---

### Bottom 10 Products

Displays the least-performing products based on total profit.

---

### Category-wise Profit

Shows the total profit generated for each product category.

---

### Region-wise Product Performance

Shows product-wise sales, profit and quantity across different regions.

---

# ✅ Validation

Validation queries were executed to verify:

- Raw data row count
- Cleaned data row count
- Processed table creation
- Report table creation
- Data consistency after ETL processing

---

# 📸 Screenshots

## 1. Data Profiling Notebook

![Data Profiling](screenshots/01_data_profiling.png)

---

## 2. Snowflake Database Structure

![Database Structure](screenshots/02_database_structure.png)

---

## 3. RAW_SUPERSTORE Table

![RAW_SUPERSTORE](screenshots/03_raw_superstore.png)

---

## 4. CLEAN_SUPERSTORE Table

![CLEAN_SUPERSTORE](screenshots/04_clean_superstore.png)

---

## 5. PRODUCT_PERFORMANCE Table

![PRODUCT_PERFORMANCE](screenshots/05_product_performance.png)

---

## 6. TOP_10_PRODUCTS Report

![TOP_10_PRODUCTS](screenshots/06_top10_products.png)

---

## 7. CATEGORY_PROFIT Report

![CATEGORY_PROFIT](screenshots/07_category_profit.png)

---

## 8. REGION_PRODUCT_PERFORMANCE Report

![REGION_PRODUCT_PERFORMANCE](screenshots/08_region_product_performance.png)

---

# ⭐ Key Features

- Performed data profiling before building the ETL pipeline.
- Implemented a layered ETL architecture (Raw → Clean → Processed → Reports).
- Used SQL Stored Procedures for data cleaning and processing.
- Built a reusable Master ETL Stored Procedure.
- Generated business-ready analytical reports.
- Stored all processed datasets and reports inside Snowflake.
- Modular SQL scripts for better maintainability.

---

# 🎯 Key Learning Outcomes

- Data Profiling
- Data Cleaning
- SQL Stored Procedures
- ETL Pipeline Design
- Data Aggregation
- Snowflake Database Management
- SQL Reporting
- Business Data Analysis