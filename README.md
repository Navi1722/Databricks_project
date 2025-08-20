# Databricks Project – Bronze to Silver Layer ETL

## 📌 Project Overview

This project implements a **data lakehouse pipeline** in **Databricks** that ingests raw data into the **Bronze Layer**, applies transformations/cleaning, and stores curated data in the **Silver Layer** for downstream analytics and reporting.

## ⚙️ Workflow

1. **Data Ingestion (Bronze Layer)**

   * Load raw datasets (Orders, Customers, Products, Regions) into the Bronze layer.
   * Store ingested data in Delta format for reliability and schema enforcement.

2. **Data Cleaning & Transformation**

   * Drop unwanted fields (e.g., `_rescued_data`).
   * Apply schema standardization and enforce Delta Lake structure.

3. **Data Storage (Silver Layer)**

   * Write transformed data into Silver layer storage.
   * Register Delta tables (e.g., `regions_silver`, `customers_silver`) in the **Databricks metastore**.

4. **Data Access**

   * Silver tables are now queryable using SQL or Spark DataFrame APIs.
   * Acts as the foundation for analytics, dashboards, or further transformations to the **Gold Layer**.

## 🛠 Tech Stack

* **Databricks** (Unified Data Analytics Platform)
* **Apache Spark** (Data Processing)
* **Delta Lake** (Reliable storage format with ACID transactions)
* **Azure Data Lake Storage (ADLS)** (Data Lake Storage)
* **Python & SQL** (ETL scripting & queries)

## 🚀 Key Features

* Bronze → Silver **ETL pipeline** with schema enforcement.
* **Delta Lake tables** for reliability and performance.
* Modular workflow handling multiple datasets (Orders, Customers, Products, Regions).
* Ready for extension to **Gold Layer** for business-level aggregations.

## 📂 Dataset Summary

* **Orders** – Customer orders data
* **Customers** – Customer profile data
* **Products** – Product catalog data
* **Regions** – Regional hierarchy data
