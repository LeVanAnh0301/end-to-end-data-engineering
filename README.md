# End-to-End Data Engineering Pipeline on AWS

## Overview
This repository contains a robust, scalable, and automated end-to-end data engineering pipeline built natively on AWS. The project is designed to ingest, process, and analyze large-scale datasets, demonstrating industry-standard practices in distributed data processing, serverless orchestration, open table formats (Apache Iceberg), and interactive analytics.

## Architecture & Technology Stack

The pipeline leverages a modern data stack centered around AWS services, distributed computing, and advanced table formats:

*   **AWS S3**: Serves as the foundational Data Lake, organizing data into Raw (landing) and Curated (processed) zones.
*   **Apache Iceberg**: Open table format used in the Curated zone to bring SQL behavior to the data lake, enabling ACID transactions, time travel, and schema evolution on huge analytic datasets.
*   **AWS Glue (PySpark)**: Serverless ETL (Extract, Transform, Load) engine used for heavy data transformations, cleansing, and writing data into the S3 Data Lake using the Iceberg table format.
*   **AWS Step Functions**: Serverless orchestration service used to coordinate the various components of the pipeline, ensuring reliable execution, error handling, and retries.
*   **Amazon Athena (SQL)**: Interactive query service used to analyze data and Iceberg tables directly in S3 using standard SQL.
*   **Amazon DynamoDB**: Fast, flexible NoSQL database utilized for storing pipeline metadata, job execution states, and audit logs.

## Pipeline Workflow

1.  **Data Ingestion**: Raw data is ingested and lands in the designated Amazon S3 `Raw Zone`.
2.  **Orchestration**: AWS Step Functions state machine is triggered (event-driven or schedule-based) to manage the ETL workflow.
3.  **Data Processing (ETL)**:
    *   The Step Function triggers an AWS Glue Job.
    *   The PySpark script within Glue extracts the raw data, applies business logic, handles null values, and performs data type casting.
    *   The transformed data is UPSERTed/written to the S3 `Curated Zone` as **Apache Iceberg tables**, enabling robust data mutability and ACID compliance.
4.  **State Tracking**: Throughout the execution, the pipeline interacts with Amazon DynamoDB to log job status (e.g., IN_PROGRESS, SUCCESS, FAILED), timestamps, and row counts.
5.  **Analytics & Reporting**: The AWS Glue Data Catalog maintains the Iceberg table schemas, making the curated data immediately available for ad-hoc querying, time-travel queries, and dashboarding via Amazon Athena using standard SQL.

## Repository Structure

```text
.
├── glue_jobs/
│   └── etl_processor.py           # PySpark transformation logic (Iceberg write operations)
├── step_functions/
│   └── state_machine.asl.json     # Amazon States Language definition for orchestration
├── sql/
│   └── athena_ddl.sql             # SQL scripts for creating and querying Athena Iceberg tables
├── config/
│   └── dynamodb_schema.json       # DynamoDB table definitions
└── README.md
```

## Setup & Deployment Instructions

To deploy this pipeline in your AWS environment, follow these steps:

1.  **Storage**: Create Amazon S3 buckets for the Raw and Curated data zones.
2.  **Security**: Configure IAM Roles with least-privilege access for Glue, Step Functions, Athena, and DynamoDB. Ensure Glue has permissions to perform Iceberg table operations.
3.  **Database**: Provision the necessary Amazon DynamoDB tables using the provided schemas in the `config/` directory.
4.  **ETL**: Upload the PySpark scripts to S3. Configure the AWS Glue Jobs with necessary Iceberg dependencies (e.g., providing the Iceberg connector JARs in the Glue job parameters).
5.  **Orchestration**: Deploy the Step Function state machine using the provided ASL JSON.
6.  **Analytics**: Execute the DDL scripts in Amazon Athena to register the S3 Iceberg tables with the Glue Data Catalog.

## Future Enhancements

*   **CI/CD Integration**: Automate deployments using Terraform/CloudFormation and GitHub Actions.
*   **Data Quality**: Implement pre- and post-processing data quality checks within the Glue jobs using Great Expectations.
*   **Real-time Streaming**: Expand the architecture to support streaming data ingestion via Amazon Kinesis.