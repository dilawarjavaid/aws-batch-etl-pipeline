# AWS Batch ETL Pipeline

## Overview
This project demonstrates an end-to-end batch data engineering pipeline on AWS.

## Architecture
Raw data is uploaded to S3, transformed using AWS Glue/Python, stored in processed Parquet format, queried using Athena, and optionally loaded into Redshift for analytics.

## Tech Stack
- AWS S3
- AWS Glue
- AWS Athena
- AWS Redshift
- Python
- SQL
- Terraform
- GitHub Actions

## Data Flow
1. Download raw NYC Taxi data
2. Upload raw data to S3
3. Run Glue ETL job
4. Store cleaned data as Parquet
5. Query using Athena
6. Load curated data into Redshift
7. Run analytics queries

## Folder Structure
Explain each folder here.

## How to Run
Step-by-step setup commands.

## Results
Add screenshots and sample query outputs.

## What I Learned
Mention AWS data lake, ETL, partitioning, Parquet, Athena, Redshift, and automation.
