# Module 2 Homework - NYC Taxi Data Ingestion

## Overview

This repository contains parameterized Kestra flows for ingesting NYC yellow and green taxi data for 2021.  
The flows are set up to download monthly parquet files and log completion.

---

## Backfill Execution

To ingest historical data for 2021, Kestra’s **Backfill functionality** was used:

- **Start date:** 2021-01-01
- **End date:** 2021-07-31
- Applied separately for both green and yellow taxi ingestion flows

**Note:** The NYC TLC 2021 datasets were not available in the GitHub repo at the time of execution (404 errors), so the exported CSVs are empty. Placeholder CSVs are included in the `outputs/` folder.

This approach avoids code duplication and leverages Kestra’s scheduling and orchestration capabilities.

---

## Repository Structure

```
de-zoomcamp/module-2-homework/
├── flows/
│   ├── green_taxi_flow.yaml
│   └── yellow_taxi_flow.yaml
├── outputs/
│   ├── green_taxi_2021.csv        # Placeholder CSV
│   └── yellow_taxi_2021.csv       # Placeholder CSV
└── README.md
```

---

## Key Learnings

- Building parameterized ingestion flows in Kestra  
- Backfilling historical datasets efficiently  
- Managing multi-year data ingestion pipelines  
- Handling missing data and documenting limitations

