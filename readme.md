# YouTube Data Engineering & Analytics Pipeline

An end-to-end data engineering project that ingests YouTube data,
processes it using AWS serverless services, stores it in S3,
transforms JSON data into Parquet, queries it using Amazon Athena,
and visualizes the resulting analytics in Power BI.

## Architecture
```text
                         YouTube Data API
                                │
                                ▼
                    ┌──────────────────────┐
                    │     AWS Lambda       │
                    │ IngestFromYouTubeAPI │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      Amazon S3       │
                    │     Bronze Layer     │
                    │       Raw Data       │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   AWS Step Functions │
                    │ Pipeline Orchestration│
                    └──────────┬───────────┘
                               │
                    WaitForS3Consistency
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Parallel Processing │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
        ┌──────────────────┐       ┌──────────────────┐
        │   AWS Lambda     │       │    AWS Glue      │
        │ Transform        │       │ Bronze → Silver  │
        │ Reference Data   │       │    PySpark ETL   │
        └────────┬─────────┘       └────────┬─────────┘
                 │                           │
                 └─────────────┬─────────────┘
                               ▼
                    ┌──────────────────────┐
                    │  Data Quality Checks │
                    │      AWS Lambda      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Evaluate Data Quality│
                    └──────────┬───────────┘
                               │
                       ┌───────┴───────┐
                       │               │
                     PASS             FAIL
                       │               │
                       ▼               ▼
              ┌──────────────┐   ┌──────────────┐
              │   AWS Glue   │   │  Amazon SNS  │
              │ Silver → Gold│   │ DQ Failure   │
              └──────┬───────┘   └──────────────┘
                     │
                     ▼
              ┌──────────────┐
              │   S3 Gold    │
              │  Analytics   │
              │ Ready Data   │
              └──────┬───────┘
                     │
                     ▼
              ┌──────────────┐
              │ Amazon Athena│
              │     SQL      │
              └──────┬───────┘
                     │
                     ▼
              ┌──────────────┐
              │   Power BI   │
              │  Dashboards  │
              └──────────────┘
```
## Technologies

- Python
- AWS Lambda
- AWS S3
- AWS Glue
- AWS Step Functions
- Amazon Athena
- PySpark
- SQL
- Power BI

## Dashboards

### Category Analytics

![Category Analytics](<power_bi/Dashboard Screenshots/Category Analytics.png>)

Analyzes:
- Category views
- Category growth
- Engagement
- Monthly trends

### Channel Analytics

![Channel Analytics](<power_bi/Dashboard Screenshots/Channel Analytics.png>)

Analyzes:
- Channel performance
- Subscribers
- Views
- Top channels


## Key Engineering Features

- Incremental data processing
- JSON to Parquet transformation
- Bronze/Silver data architecture
- Serverless AWS processing
- SQL analytics using Athena
- Power BI dashboarding