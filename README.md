# Companies House API – Data Ingestion

## Project Overview

A configuration-driven data ingestion pipeline that extracts publicly available information for 20 UK companies using the Companies House REST API and stores it in Databricks Unity Catalog as Bronze Delta tables.

## Technologies Used

Python | PySpark | Databricks | Unity Catalog | Delta Lake | REST API | JSON | GitHub

## Project Architecture

```text
Companies House REST API
          ↓
Python Ingestion (config.json)
          ↓
Pagination, Retry & Error Handling
          ↓
PySpark DataFrames
          ↓
Bronze Delta Tables
          ↓
Data Quality Validation
```

## Task 1 – API Data Ingestion

- Secure API authentication using Databricks Secrets.
- Configuration-driven ingestion using `config.json`.
- Reusable API request and pagination functions.
- Automatic retry handling for HTTP 429 errors.
- Raw JSON storage with ingestion timestamps.
- Databricks Serverless compatibility.

## Task 2 – Enhanced Pagination

- Enhanced pagination using `start_index` and `items_per_page`.
- Detailed logging of page numbers and extracted records.
- Validation against API-reported record totals.
- Complete extraction of filing history and company officers.
- Per-company record count validation.
- Preview of 10 records from each DataFrame.
- Company coverage, null and duplicate validation.

## Unity Catalog and Ingestion Results

**Catalog:** `adhoctask`

**Schema:** `companyhouse`

| Bronze Table | Task 1 | Task 2 |
|---|---:|---:|
| bronze_company_overview | 20 | 20 |
| bronze_filing_history | 59,795 | 59,854 |
| bronze_company_officers | 1,237 | 1,238 |
| **Total** | **61,052** | **61,112** |

All 20 companies were successfully processed with no failed companies.

## Pagination Validation

| Dataset (Shell plc) | API Pages | Expected | Extracted |
|---|---:|---:|---:|
| Filing History | 25 | 1,207 | 1,207 |
| Company Officers | 2 | 66 | 66 |

Both pagination tests successfully matched the expected API record counts.

## Repository Structure

```text
companies-house-data-ingestion/
├── ds2b_companyhouse.py
├── config.json
├── Task_2_API_Terminology.docx
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository into Databricks.
2. Generate a Companies House REST API key.
3. Store credentials securely using Databricks Secrets.
4. Configure `config.json` as required.
5. Run the ingestion notebook and validate the Bronze tables.

New companies can be added through the configuration file without modifying the Python code.

## Security

API credentials are securely managed using Databricks Secrets. No API keys or extracted personal datasets are published in this repository.

## References

- [Companies House API](https://developer.company-information.service.gov.uk/)
- [Databricks Documentation](https://docs.databricks.com/)
