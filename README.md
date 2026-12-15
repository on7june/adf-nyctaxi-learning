# NYC Taxi: Azure Data Factory Aggregated Loads

Hands-on Azure data engineering project: loading five aggregated datasets from Azure SQL Database into Azure Synapse Analytics using Azure Data Factory.

## Architecture

```
Azure SQL Database (Trip_DB_Engg_Src)
        |  Copy Activity (2-stage, PolyBase staging)
        v
Azure Blob Storage (staging)
        |
        v
Azure Synapse Dedicated SQL Pool (NYCTaxiDW, DW100c)
```

Orchestrated by a master pipeline with a Tumbling Window trigger.

## Pipelines

| Pipeline | Target table | Description |
|---|---|---|
| PL_Agg_TripSummary | Agg_TripSummary | Trip-level join across 5 source tables |
| PL_Agg_Rev_Vendor | Agg_RevenueByVendor | Trips, revenue, avg fare, tips by vendor |
| PL_Agg_Rev_Pymt_Type | Agg_RevenueByPayment | Revenue by payment type |
| PL_Agg_Trip_Dist_Analysis | Agg_TripDistance | Distance, trip time, passengers by vendor |
| PL_Agg_Fare_Brkdwn | Agg_FareBreakdown | Fare, surcharge, tax, tips, tolls by vendor |

**Master pipeline:** `PL_Master_AggLoad` runs all five using Execute Pipeline activities in parallel (about 1 minute end to end).

## Key configuration

- **Source:** SQL queries with multi-table joins and aggregations
- **Staging:** PolyBase via Blob Storage, with a separate staging linked service per pipeline
- **Trigger:** Tumbling Window, daily, retry 3, 30-minute retry interval, max concurrency 1
- **Target tables:** ROUND_ROBIN distribution in Synapse

## Run evidence
![Tumbling Window](docs/tumbling-window.JPG)
![Trigger config](docs/trigger-config.JPG)
![Aggregate Row Counts](docs/agg-row-counts.JPG)

## Issues hit and how I handled them

- **Serverless SQL DB auto-pause:** first connection failed with a routing/timeout error while the DB was resuming. Fixed by waking the DB first and adding activity retries.
- **Synapse access denied (error 22348 / DWCopyCommandOperationFailed):** COPY command could not write rejected-row logs to Blob Storage. Added Storage Blob Data Contributor to the workspace managed identity; copy logging remains disabled for now while I investigate permissions.
- **Cost control:** paused the dedicated SQL pool when idle, moved the source DB to Serverless, and removed the pool after the demo.

## Tech

Azure Data Factory, Azure Synapse Analytics (Dedicated SQL Pool), Azure SQL Database, Azure Blob Storage, PolyBase, T-SQL

## Next

- Incremental loads using a watermark pattern
- Databricks medallion architecture (Bronze/Silver/Gold) with Delta Lake

## Author

M. Saravanan, Senior Data Engineer (SSIS, Azure Data Factory), Chennai
https://www.linkedin.com/in/sarvanjonty/
