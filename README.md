# Data Lakehouse – Medallion Architecture

### Building a Scalable Data Platform with Modern Data Engineering Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Parquet](https://img.shields.io/badge/Apache_Parquet-50ABF1?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

---

## Project Overview

This project focuses on designing and implementing an end-to-end Data Lakehouse platform using the Medallion Architecture.

The objective is to build a scalable and structured data platform capable of ingesting, processing, transforming, validating, and organizing real-world datasets to support analytical workloads and business intelligence solutions.

The implementation will simulate a production-oriented data engineering environment, applying modern data architecture principles and best practices.

## Business Objectives

- Centralize data from different sources.
- Implement automated data ingestion processes.
- Improve data quality and consistency.
- Organize data into structured processing layers.
- Optimize storage and analytical query performance.
- Prepare trusted datasets for business intelligence and analytics.
- Establish a reproducible and maintainable data pipeline.

## Architecture

The platform will follow the Medallion Architecture pattern.

### Bronze Layer – Raw Data

Responsible for ingesting and storing data from original sources.

Key activities:
- Data extraction and ingestion.
- Preservation of source data.
- Initial metadata management.
- Ingestion monitoring.

### Silver Layer – Cleansed Data

Responsible for transforming raw data into reliable and standardized datasets.

Key activities:
- Data cleaning and standardization.
- Data type validation.
- Duplicate detection.
- Missing value handling.
- Data quality controls.

### Gold Layer – Business-Ready Data

Responsible for preparing optimized datasets for analytical consumption.

Key activities:
- Dimensional modeling.
- Fact and dimension tables.
- Business metrics and aggregations.
- Analytical data structures.
- BI-ready datasets.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data ingestion and transformation |
| Pandas | Data manipulation and analysis |
| PySpark | Distributed data processing |
| AWS S3 | Data Lake storage |
| AWS Glue | Data cataloging and ETL |
| Amazon Athena | Serverless analytical queries |
| AWS Lake Formation | Data access governance |
| Apache Parquet | Columnar data storage |
| SQL | Data transformation and analysis |
| Git & GitHub | Version control and documentation |

## Data Sources

The project will use authentic publicly available datasets from reliable sources.

Potential sources include:
- Government open data platforms.
- Public institutional APIs.
- World Bank Open Data.
- Other verified public data providers.

The selected dataset, source documentation, extraction methodology, and data characteristics will be documented during implementation.

## Project Structure

```text
data-lakehouse-medallion/
│
├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── notebooks/
│
├── src/
│   ├── ingestion/
│   ├── bronze/
│   ├── silver/
│   ├── gold/
│   └── utils/
│
├── sql/
│
├── architecture/
│
├── tests/
│
├── config/
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

## Engineering Principles

The implementation will prioritize:

- Modular and reusable code.
- Data quality and validation.
- Scalable data processing.
- Separation of concerns across architectural layers.
- Error handling and logging.
- Reproducible data pipelines.
- Documentation and version control.
- Security and responsible data management.

## Expected Outcomes

By the end of the project, the platform is expected to provide:

- An end-to-end data ingestion pipeline.
- A functional Bronze, Silver, and Gold architecture.
- Standardized and validated datasets.
- Analytical data models.
- SQL-based analytical queries.
- Documented architecture and processing workflows.

## Project Status

**Status:** In Development

This repository documents the progressive implementation of a production-oriented Data Lakehouse project. Architecture, technologies, and implementation details will be updated as development progresses.

---

### Author

**Franklyn D Los Angeles**

Data Science Analyst | Data Engineer | BI Developer

[GitHub](https://github.com/DLosAngeles18)
