# formula1-data-engineering
End-to-end Formula 1 Data Engineering pipeline using Azure Databricks, PySpark, Delta Lake, and Synapse Analytics.

This project is part of my learning journey in Data Engineering using Azure.  
It covers ingestion, transformation, and analysis of Formula1 racing data with different Azure services.  

## 🚀 Tech Stack  
- **Azure Data Lake Storage** (raw, processed, presentation layers)  
- **Azure Databricks** (data ingestion & transformation using PySpark)  
- **Azure Data Factory** (pipeline orchestration)  
- **Azure Synapse Analytics** (data modeling & querying)  
- **Azure Key Vault** (secrets management)  

## 📂 Project Workflow  
1. **Ingestion** – Raw Formula1 datasets ingested into Azure Data Lake.  
2. **Transformation** – Cleaning and structuring data with PySpark in Databricks.  
3. **Processing** – Data stored in structured zones (bronze, silver, gold).  
4. **Orchestration** – Automated pipelines with ADF.  
5. **Analytics** – Querying data using Synapse Analytics.  

## 🔑 Key Learnings  
- Hands-on with modern data engineering tools in Azure.  
- Building ETL pipelines using PySpark.  
- Managing data securely using Key Vault.  
- End-to-end project covering ingestion → processing → analytics.  

## 📌 Note  
This repository contains only **non-sensitive code**.  
Any private configuration files (like `config.json` or `.sas` files) are excluded using `.gitignore`.
