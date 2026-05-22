# NHA-4-04
🏥 Healthcare Data Warehouse & Automated ETL Pipeline
📖 Overview
This repository contains a complete, automated, end-to-end Data Warehouse solution tailored for the Healthcare industry. It leverages the Medallion Architecture (Staging -> Bronze -> Silver -> Gold) built on SQL Server, integrated with Machine Learning predictions.
A Python-based ETL automation wrapper acts as the bridge that schedules, generates mock healthcare data, and orchestrates the SQL stored procedures to keep the pipeline flowing seamlessly.
🏗️ Architecture Design
The Data Warehouse is segregated into distinct schemas representing different levels of data maturity:
staging (Landing Zone): A temporary, volatile layer where raw CSV data (both operational data and ML predictions) is bulk-inserted. It is truncated before every run.
bronze (Raw / History): The append-only historical layer. Uses Full Row Hashing (SHA2_256) to ensure idempotency and prevent duplicate inserts, appending only net-new records. Also includes audit columns (ingested_at, batch_id).
silver (Cleansed & Conformed): The transformation layer. Here, raw data is parsed, cleaned (name formatting, state normalization, data typing), enriched with business logic (SLA breaches, patient age, readmission flags), and merged with Machine Learning predictions (Risk Scores, Predicted LOS).
gold (Business & Analytics): The consumption layer structured as a Star Schema. It contains Dimension views (Dim_Patient, Dim_Doctor, Dim_Date, etc.) and a central Fact view (Fact_Admissions) heavily enriched with categorical bands, variance metrics, and performance indicators ready for Power BI.
ops (Logging & Monitoring): A custom operational framework tracking Pipeline/Job runs, task durations, and row counts, allowing for easy debugging and ETL monitoring.
🛠️ Tech Stack
Database Engine: Microsoft SQL Server (T-SQL)
ETL Orchestration & Scheduling: Python (using libraries like schedule, pandas, pyodbc/sqlalchemy)
Data Generation: Python (Faker/Mock data generators)
Machine Learning: Python (Scikit-Learn/XGBoost - outputs integrated into the Silver/Gold layers)
Visualization: Power BI
📂 Repository Structure
File
Description
database_definetion.sql
Initializes the HealthcareDataWarehouse database and core schemas (staging, bronze, silver, gold).
logging_utilites.sql
Sets up the ops schema, job/task tracking tables, and generic stored procedures for ETL logging.
Creat Staging Layer.sql
DDL for the volatile staging tables (Clinical Data + ML Predictions).
ddl_bronze.sql
DDL for the bronze historical tables, featuring audit lineage columns.
ddl_SilverLayer.sql
DDL for the silver layer, designed with strict data types and business logic columns.
ddl_goldLayer.sql
DDL for the gold layer Star Schema Views (Dimensions + Enriched Fact View).
AUTOMATED PIPELINE PROCEDURE (STAGING LOAD).sql
Stored procedure (sp_run_healthcare_staging_load) for truncating and bulk-loading raw CSV files.
AUTOMATED PIPELINE PROCEDURE (BRONZE LOAD).sql
Stored procedure (sp_run_healthcare_bronze_load) performing the Anti-Join Hash insert to append new data.
LoadSilver.sql
Stored procedure (sp_run_healthcare_silver_load) executing complex string manipulation, logic flags, sequence checks, and ML table merges.
main_pipeline.py (Conceptual)
Python script responsible for generating daily data, scheduling runs, and triggering the SQL procedures.

🐍 Python Automation (The "Bridge")
While the heavy lifting of data transformation happens in SQL (ELT approach), Python is the operational brain of the pipeline:
Data Generation: Python scripts simulate daily hospital interactions (patients, encounters, vitals) and generate New_Generated_Dataset.csv.
Machine Learning: Python runs predictive models against the new data to generate ML_Results_Handover_Final.csv (predicting Safety Incidents, Risk Scores, Length of Stay, and Cost).
Database Bridge: Using pyodbc or sqlalchemy, Python connects to SQL Server.
Scheduling & Execution: Using Python's schedule library, the script automatically triggers the sequential execution of the SQL Stored Procedures to run the code continuously:
EXEC ops.sp_run_healthcare_staging_load
EXEC ops.sp_run_healthcare_bronze_load
EXEC ops.sp_run_healthcare_silver_load
📊 Data Modeling, EDA & Power BI
The pipeline is designed with downstream analytics in mind:
ERD (Entity-Relationship Diagram): The data warehouse is mapped out using a robust Star Schema architecture (connecting 1 Fact table to 6 Dimension tables). This logical ERD guarantees optimized query performance.
EDA (Exploratory Data Analysis): Pre-pipeline EDA was conducted via Python to discover clinical trends, identify missing value patterns, and establish the categorical bands (like Risk, Severity, and Wait Time) built into the SQL layer.
Power BI: The gold.vw_Fact_Admissions view serves as the direct, pristine data source for our interactive Power BI dashboards. It comes pre-calculated with:
Time Sequence Quality Flags: Identifies logical data entry errors.
ML Integration: Direct variance analysis (true_los_days vs ML_predicted_los_days).
Virtual Categorical Bands: Pre-grouped segments for Severity, Comorbidity, and Satisfaction.
🚀 Setup & Installation
1. Database Setup
Execute the SQL scripts in SQL Server Management Studio (SSMS) or Azure Data Studio in the following order:
database_definetion.sql
logging_utilites.sql
Creat Staging Layer.sql
ddl_bronze.sql
ddl_SilverLayer.sql
ddl_goldLayer.sql
Run all three AUTOMATED PIPELINE PROCEDURE scripts and LoadSilver.sql to create the stored procedures.
2. Python Environment Setup
Ensure you have Python 3.8+ installed, along with the required libraries:
pip install pandas pyodbc schedule faker scikit-learn


3. File Paths
Ensure the bulk insert paths in the STAGING LOAD procedure match your local or server environment. Currently, they point to:
D:\Final Graduation Project Healthcare\Dataset\New_Generated_Dataset.csv
D:\Final Graduation Project Healthcare\ML\ML_Results_Handover_Final.csv
📜 Logging & Auditing
Check pipeline health at any time by querying the Ops schema:
SELECT * FROM ops.job_runs ORDER BY started_at DESC;
SELECT * FROM ops.task_runs ORDER BY started_at DESC;
[Dataset Link](https://drive.google.com/drive/folders/10ljJ6S1GMDfGrwa9dt0wI3JobSjW4ZqO?usp=drive_link) 




