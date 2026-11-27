# Companies House API – Data Ingestion

## Project Overview

A configuration-driven data ingestion pipeline that extracts publicly available information for 20 UK companies using the Companies House REST API and stores it in Databricks Unity Catalog as Bronze Delta tables.

This project was developed as part of a practical Data Engineering assessment.

## Technologies Used

Python | PySpark | Databricks | Unity Catalog | Delta Lake | REST API | JSON | GitHub

## Project Architecture

```text
Companies House REST API
          ↓
Python Ingestion (config.json)
          ↓
Pagination, Logging & Error Handling
          ↓
PySpark DataFrames
          ↓
Bronze Delta Tables
          ↓
Data Quality Validation
```

## Key Features

- Configuration-driven and reusable ingestion pipeline.
- Secure API authentication using Databricks Secrets.
- Pagination for filing history and company officers.
- Automatic retry handling for HTTP 429 errors.
- Error logging and failed company recovery.
- Raw JSON preservation with ingestion timestamps.
- Compatible with Databricks Serverless compute.

## Unity Catalog and Ingestion Results

**Catalog:** `adhoctask`  
**Schema:** `companyhouse`

| Bronze Table | Records |
|---|---:|
| bronze_company_overview | 20 |
| bronze_filing_history | 59,795 |
| bronze_company_officers | 1,237 |
| **Total** | **61,052** |

All 20 companies were successfully processed.

## Data Quality Validation

- Company coverage: 20/20
- Failed companies: 0
- Null records in Bronze columns: 0
- Exact duplicate records: 0

## Challenges and Solutions

- **API rate limiting:** Implemented automatic retry handling and failed company recovery.
- **Serverless compatibility:** Replaced SparkContext with `spark.createDataFrame()`.
- **Configuration management:** Maintained company numbers, API endpoints and target tables separately in `config.json`.

## Repository Structure

```text
companies-house-data-ingestion/
├── ds2b_companyhouse.py
├── config.json
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository into Databricks.
2. Generate a Companies House REST API key.
3. Store the API key in Databricks Secrets.
4. Update `config.json` if required.
5. Run the ingestion notebook and validate the Bronze tables.

New companies can be added through the configuration file without modifying the ingestion code.

## Security

API credentials are securely managed using Databricks Secrets. No API keys or extracted datasets are included in the repository.

## References

- [Companies House API](https://developer.company-information.service.gov.uk/)
- [Databricks Documentation](https://docs.databricks.com/)
