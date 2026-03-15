End-to-End Azure Data Engineering Project with Power BI Dashboard
📌 Project Overview
This project is a complete end-to-end Azure Data Engineering solution built using:
- Azure Data Factory (ADF) for ingestion
- Azure Databricks for transformation
- Azure Data Lake Gen2 for storage
- Azure Synapse Analytics for modeling
- Power BI for executive reporting
To extend the original tutorial, I designed a custom Power BI Executive Summary Dashboard that highlights key business insights and demonstrates my BI and storytelling skills.
This project showcases my ability to work across the full modern data stack—from raw ingestion to analytics.

🏗 Architecture Overview
1. Azure Data Factory (ADF) – Ingestion
- Ingested raw CSV files from GitHub into ADLS Gen2
- Configured linked services, datasets, and dynamic pipelines
- Loaded data into the Bronze Layer
2. Azure Databricks – Transformation
- Developed PySpark notebooks for cleaning and transformation
- Created Silver and Gold Delta/Parquet tables
- Applied schema enforcement and business logic
3. Azure Synapse Analytics – Modeling
- Created external tables using SQL scripts
- Built views on top of Gold layer tables
- Validated data for reporting and analytics
4. Power BI – Executive Dashboard (Custom Enhancement)
- Designed a clean, professional dashboard
- Highlighted KPIs, trends, and territory performance

📊 Power BI Dashboard Highlights
Key Metrics
- 25K Total Orders
- 84K Total Items Ordered
- 130 Products
- 17K Customers
- 10 Territories
- 3.35 Avg Items per Order
Visuals Included
- Line chart: Orders Over Time
- Bar chart: Orders by Territory
- Tree map: Order Quantity by Territory
- Line chart: Items Ordered Over Time
- KPI Cards for executive insights
Business Insights
- Identified high-performing territories
- Analyzed order trends and seasonality
- Evaluated customer and product distribution
- Delivered an executive-level summary for decision-making

📁 Project Structure (Updated)
azure-data-engineering-project/
│
├── adf-pipelines/
│   ├── pipelines/
│   │   ├── GitToRaw.json
│   │   └── DynamicGitToRaw.json
│   │
│   ├── datasets/
│   │   ├── Ds_Bronze.json
│   │   ├── ds_git.json
│   │   ├── DS_git_dynamic.json
│   │   ├── Ds_http.json
│   │   ├── ds_sink_dynamic.json
│   │   └── git.json
│   │
│   ├── linkedServices/
│   │   ├── storagedatalake.json
│   │   └── Httplinkedservice.json
│   │
│   └── factory/
│       └── adf-aw1-project_ARMTemplateForFactory.json
│
├── databricks-notebooks/
│   └── Silver_layer.ipynb
│
├── sql-scripts/
│   ├── Create External Table.sql
│   └── Create Views Gold.sql
│
├── powerbi/
│   ├── azure data sample.pbix
│   └── azure.pbix
│
└── data/
    └── Sample CSV files used for ingestion



▶️ How to Run This Project
- Upload sample CSV files into ADLS Gen2 → bronze container
- Trigger ADF pipeline to ingest raw data
- Run Databricks notebook to transform data into Silver and Gold layers
- Use Synapse SQL scripts to create external tables and views
- Open the Power BI file and connect to Synapse to refresh the dashboard

🙌 Credits / Inspiration
This project was inspired by a YouTube tutorial.
All implementation, enhancements, transformations, and documentation are my own work.

🚀 What This Project Demonstrates
- Cloud data engineering (ADF, Databricks, ADLS, Synapse)
- PySpark transformations and Delta Lake architecture
- Data modeling and SQL development
- Executive dashboard design in Power BI
- Ability to extend a tutorial into a real portfolio project
