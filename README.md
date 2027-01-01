
# Car Sales Incremental Data Pipeline | Azure Sql Database, Azure Data Factory & Azure Databricks

## Project Overview

An end-to-end data engineering project that ingests car sales data from GitHub into Azure SQL Database, then uses Azure Data Factory and Azure Databricks to orchestrate incremental ingestion and data transformation.

The solution implements watermark-based incremental loading and follows the Medallion Architecture (Bronze, Silver and Gold) to produce analytics-ready dimensional models.

## Architecture & Workflow

### 1. Source Data and Incremental Data Ingestion

Azure Data Factory extracts car sales data from GitHub and loads it into Azure SQL Database using the `copy_source_pipeline`.
Azure Data Factory uses `last_load` and `current_load` lookup activities to identify incremental records. Data is copied into Azure Data Lake Storage, the watermark is updated through a stored procedure, and the Databricks job is triggered automatically.

![ADF Incremental Pipeline](images/incremental-pipeline.jpg)

### 3. Databricks Transformation & Orchestration

Azure Databricks executes a multi-task workflow:

- **Silver:** Cleans and transforms ingested data.
- **Gold Dimensions:** Builds Branch, Date, Dealer and Model dimension tables in parallel.
- **Gold Fact:** Builds the Sales fact table after the dimension tasks complete.

![Databricks Job Orchestration](images/databricks-orchestration.png)

### 4. Full Architecture Diagram

The complete architecture illustrates the end-to-end data flow from GitHub through Azure SQL Database, Azure Data Factory and Azure Data Lake Storage to Azure Databricks and the final Gold dimensional model.

![End-to-End Data Pipeline Architecture](images/carsales-architecture-image.png)

### Technologies Used

| Technology | Purpose |
|---|---|
| GitHub | Source data and version control |
| Azure Data Factory | Data ingestion and pipeline orchestration |
| Azure SQL Database | Relational source data storage |
| Azure Data Lake Storage Gen2 | Data lake and intermediate data storage |
| Azure Databricks | Data transformation and job orchestration |
| Python | Programming and data processing |
| PySpark | Distributed data transformation |
| SQL | Data extraction and watermark management |
| Excalidraw | Drawing the data Architecture and workflow |

### Key Features

- Automated ingestion from GitHub to Azure SQL Database.
- Watermark-based incremental data loading.
- Automated orchestration between Azure Data Factory and Databricks.
- Medallion Architecture implementation.
- Parallel dimension table processing.
- Dimensional modelling with a Sales fact table.
