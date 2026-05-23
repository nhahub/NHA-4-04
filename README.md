# NHA-4-04
# 🏥 Automated Healthcare Data Warehouse & ETL Pipeline (Medallion Architecture)

## 📖 Overview
This repository contains a production-grade, automated end-to-end **Data Warehouse** solution tailored for the healthcare industry. Built on **SQL Server** and orchestrated via **Python**, the pipeline implements a robust **Medallion Architecture** (Staging ➡️ Bronze ➡️ Silver ➡️ Gold) that seamlessly integrates raw clinical operations with predictive **Machine Learning** insights.

A Python-based automation wrapper acts as the pipeline's operational brain—generating realistic mock healthcare data, running ML inference, and orchestrating downstream SQL stored procedures to ensure a seamless, automated daily data flow.

---

## 🏗️ Architecture Design
The data warehouse segregates data into distinct schemas representing progressive layers of data maturity and cleanliness:
[ Raw CSV / ML Outputs ]
│
▼
┌──────────────────────────────────┐
│     staging (Landing Zone)       │ ──► Volatile layer, truncated before every run
└──────────────────────────────────┘
│
▼
┌──────────────────────────────────┐
│     bronze (Raw / History)       │ ──► Append-only historical archive with SHA2_256 hashing
└──────────────────────────────────┘
│
▼
┌──────────────────────────────────┐
│  silver (Cleansed & Conformed)   │ ──► Parsed, enriched, and merged with ML predictions
└──────────────────────────────────┘
│
▼
┌──────────────────────────────────┐
│    gold (Business Analytics)     │ ──► Star Schema (Fact/Dimension views) optimized for Power BI
└──────────────────────────────────┘
*   **⚡ staging (Landing Zone):** A temporary, volatile layer where raw clinical CSV data and ML predictions are bulk-inserted. It is strictly truncated before every execution loop.
*   **📜 bronze (Raw / History):** The append-only historical repository. It utilizes **Full Row Hashing (`SHA2_256`)** to maintain idempotency, ensuring only net-new records are appended. Metadata tracking columns (`ingested_at`, `batch_id`) are introduced here for lineage auditing.
*   **🧹 silver (Cleansed & Conformed):** The core transformation layer. Data types are strictly cast, text formatting is standardized (names, state codes), and records are enriched with critical clinical logic (e.g., SLA breach tracking, patient age, readmission flags). This layer explicitly merges operational records with incoming Machine Learning model outputs.
*   **👑 gold (Business & Analytics):** The consumption layer structured as a highly optimized **Star Schema**. It serves Dimension views (`Dim_Patient`, `Dim_Doctor`, `Dim_Date`) linked to a centralized, enriched Fact view (`Fact_Admissions`) containing calculated categorical bands, performance indicators, and variance metrics.
*   **🛠️ ops (Logging & Monitoring):** A dedicated operational framework that captures pipeline jobs, task durations, and dynamic row-count changes for real-time performance auditing and debugging.

---

## 🛠️ Tech Stack
*   **Database Engine:** Microsoft SQL Server (T-SQL)
*   **ETL Orchestration & Scheduling:** Python (`schedule`, `pandas`, `pyodbc`, `sqlalchemy`)
*   **Data Generation:** Python (`Faker`)
*   **Machine Learning:** Python (`scikit-learn`, `XGBoost`)
*   **Business Intelligence:** Power BI

---

## 📂 Repository Structure

| File / Folder | Description |
| :--- | :--- |
| `database_definition.sql` | Initializes the `HealthcareDataWarehouse` database and sets up core schemas. |
| `logging_utilities.sql` | Builds the `ops` logging tables and metadata tracking procedures. |
| `Create Staging Layer.sql` | DDL for the volatile staging structures (Clinical + ML Handover tables). |
| `ddl_bronze.sql` | DDL for the historical layer including hash keys and lineage tracking. |
| `ddl_SilverLayer.sql` | DDL for conformed, typed, and schema-mapped silver entities. |
| `ddl_goldLayer.sql` | Contains the analytical Star Schema views optimized for semantic modeling. |
| `AUTOMATED PIPELINE PROCEDURE (STAGING LOAD).sql` | Stored Procedure (`sp_run_healthcare_staging_load`) for fast bulk data ingestion. |
| `AUTOMATED PIPELINE PROCEDURE (BRONZE LOAD).sql` | Stored Procedure (`sp_run_healthcare_bronze_load`) implementing incremental anti-joins via hashes. |
| `LoadSilver.sql` | Stored Procedure (`sp_run_healthcare_silver_load`) handling lookups, validations, and ML merges. |
| `main_pipeline.py` | Conceptual Python automation script handles orchestration loop and scheduling. |

---

## 🐍 Python Automation (The Bridge)
While data transformations happen deep within the database engine following an **ELT (Extract-Load-Transform)** pattern, Python controls the operational sequence:

1.  **Data Simulation:** Simulates daily hospital interactions (admissions, clinical updates) via `Faker` to generate `New_Generated_Dataset.csv`.
2.  **ML Inference:** Runs trained models on incoming data to predict safety risk markers, length of stay (LOS), and projected costs, saving outcomes to `ML_Results_Handover_Final.csv`.
3.  **Database Orchestration:** Opens secure connections via `pyodbc`/`sqlalchemy` and systematically triggers the stored procedures in sequence using the `schedule` engine:
```sql
    EXEC ops.sp_run_healthcare_staging_load;
    EXEC ops.sp_run_healthcare_bronze_load;
    EXEC ops.sp_run_healthcare_silver_load;
    ```

---

## 📊 Data Modeling, EDA & Power BI
*   **Exploratory Data Analysis (EDA):** Pre-pipeline Python EDA identified structural data inconsistencies, missing value patterns, and medical correlation factors. These findings directly guided the SQL categorical bucketing logic.
*   **Star Schema ERD:** Built out with 1 central Fact View connected cleanly to 6 independent Dimension views, minimizing join complexity and eliminating data redundancy during downstream querying.
*   **Power BI Ready:** The `gold.vw_Fact_Admissions` view serves as a clean semantic source. It comes pre-packaged with:
*   **ML Variance Analysis:** On-the-fly comparisons between actual clinical stay metrics vs machine learning predicted benchmarks (`true_los_days` vs `ML_predicted_los_days`).
*   **Data Integrity Flags:** Time-sequence checks built directly into the SQL layer to flag anomalous data entry records.
*   **Pre-grouped Categorical Bands:** Native categorization for Patient Severity, Comorbidity Index, and Satisfaction scores to speed up visual slicing.

---

## 🚀 Setup & Installation

### 1. Database Deployment
Execute the SQL DDL/DML scripts inside SQL Server Management Studio (SSMS) or Azure Data Studio in the exact order below:
1. `database_definition.sql`
2. `logging_utilities.sql`
3. `Create Staging Layer.sql`
4. `ddl_bronze.sql`
5. `ddl_SilverLayer.sql`
6. `ddl_goldLayer.sql`
7. Deploy all three automated pipeline procedure scripts along with `LoadSilver.sql` to establish the core orchestration procedures.

### 2. Environment Configuration
Ensure Python 3.8+ is configured locally. Install required dependencies:
```bash
pip install pandas pyodbc schedule faker scikit-learn xgboost sqlalchemy

3. File Path Specifications
Update the bulk insert file configurations within your STAGING LOAD routine to reflect your server architecture. Currently structured for:

Clinical Feed: D:\Final Graduation Project Healthcare\Dataset\New_Generated_Dataset.csv

ML Prediction Feed: D:\Final Graduation Project Healthcare\ML\ML_Results_Handover_Final.csv
📜 Logging & Auditing
-- Track execution status and job durations
SELECT * FROM ops.job_runs ORDER BY started_at DESC;

-- Review row processing metrics and step-level failures
SELECT * FROM ops.task_runs ORDER BY started_at DESC;

[Dataset Link](https://drive.google.com/drive/folders/10ljJ6S1GMDfGrwa9dt0wI3JobSjW4ZqO?usp=drive_link) 

## 👥 Team Datax
This project was proudly developed and maintained by **Team Datax**:
*   **Dina Farid**
*   **Aya Ginidy**
*   **Fatma Mohamed**
*   **Panssee Mahmoud**

---



