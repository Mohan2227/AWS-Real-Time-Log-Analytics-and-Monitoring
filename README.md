# AWS Real-Time Log Analytics and Monitoring

An event-driven log analytics and monitoring project built on AWS. It collects application logs through Amazon CloudWatch Logs, processes them with AWS Lambda, stores structured JSON Lines files in Amazon S3, catalogs the data with AWS Glue, and queries it using Amazon Athena. Amazon SNS sends email notifications when error messages are detected. A Metabase dashboard provides visual log analytics.

> **Note:** This is an event-driven, near-real-time pipeline. Logs are processed when CloudWatch delivers subscription batches; dashboard results reflect the data currently stored in S3 and queried by Athena.

## Architecture

```text
Application
    |
    v
Amazon CloudWatch Logs
    |
    | Subscription Filter
    v
AWS Lambda (LogProcessorFunction)
    |                         |
    | Structured JSONL        | If ERROR is detected
    v                         v
Amazon S3                 Amazon SNS
(processed-jsonl/)        (Email alert)
    |
    v
AWS Glue Crawler
    |
    v
AWS Glue Data Catalog
    |
    v
Amazon Athena
    |
    v
Metabase Dashboard (local Docker)
```

## AWS Services and Tools

| Service / Tool | Purpose |
|---|---|
| Amazon CloudWatch Logs | Collects application log events |
| AWS Lambda | Decodes CloudWatch subscription payloads, processes log events and writes JSONL data to S3 |
| Amazon S3 | Stores processed logs and Athena query results |
| AWS Glue Crawler | Discovers the JSONL schema and updates the Data Catalog |
| AWS Glue Data Catalog | Stores database and table metadata |
| Amazon Athena | Runs SQL queries on the S3 log data |
| Amazon SNS | Sends email alerts when Lambda detects ERROR messages |
| Amazon CloudWatch Alarm | Monitors Lambda execution errors and sends notifications through SNS |
| Metabase | Displays KPI cards and log analytics charts |
| Docker | Runs Metabase locally |

## Processing Workflow

1. Application log events are written to the CloudWatch log group `/real-time-log-analytics/application`.
2. A CloudWatch Logs subscription filter forwards log batches to `LogProcessorFunction`.
3. Lambda decodes and decompresses the subscription payload, extracts each event, and serializes the records as JSON Lines.
4. Lambda stores the processed records in the S3 `processed-jsonl/` prefix.
5. If a message contains `ERROR`, Lambda publishes an alert to the `LogAnalyticsAlerts` SNS topic.
6. The Glue crawler discovers the JSONL data and updates the `log_analytics_db` catalog.
7. Athena queries the Glue table `processed_jsonl`.
8. Metabase connects to Athena and visualizes the query results.

## Dashboard

The Metabase dashboard is named **AWS Real-Time Log Analytics Dashboard** and contains:

- **Total Logs KPI** — count of all records in the catalog table.
- **Total Errors KPI** — count of messages containing `ERROR`.
- **Error Rate KPI** — percentage of records whose messages contain `ERROR`.
- **Log Messages Overview** — count of log messages.
- **INFO vs ERROR Log Distribution** — distribution of derived log levels.
- **Logs Over Time** — log counts grouped by hour.

Add dashboard screenshots to a `screenshots/` folder and update the links below when the images have been committed:

<!-- Example: ![Dashboard](screenshots/dashboard.png) -->

## Athena SQL Examples

Run these queries in the Athena workgroup configured for this project.

### 1. View log records with derived log levels

```sql
SELECT
    from_unixtime(timestamp / 1000) AS log_time,
    message,
    CASE
        WHEN upper(trim(coalesce(message, ''))) LIKE '%ERROR%' THEN 'ERROR'
        WHEN upper(trim(coalesce(message, ''))) LIKE '%INFO%' THEN 'INFO'
        WHEN upper(trim(coalesce(message, ''))) LIKE '%WARNING%' THEN 'WARNING'
        ELSE 'OTHER'
    END AS log_level
FROM log_analytics_db.processed_jsonl;
```

### 2. Total logs

```sql
SELECT COUNT(*) AS total_logs
FROM log_analytics_db.processed_jsonl;
```

### 3. Total errors

```sql
SELECT COUNT(*) AS total_errors
FROM log_analytics_db.processed_jsonl
WHERE upper(message) LIKE '%ERROR%';
```

### 4. Error rate

```sql
SELECT
    ROUND(
        100.0 * SUM(
            CASE WHEN upper(message) LIKE '%ERROR%' THEN 1 ELSE 0 END
        ) / NULLIF(COUNT(*), 0),
        2
    ) AS error_rate_percent
FROM log_analytics_db.processed_jsonl;
```

### 5. Log volume by hour

```sql
SELECT
    date_trunc('hour', from_unixtime(timestamp / 1000)) AS log_hour,
    COUNT(*) AS total_logs
FROM log_analytics_db.processed_jsonl
GROUP BY 1
ORDER BY 1;
```

## Configuration Summary

The project resources were configured in AWS Region **US East (N. Virginia) — `us-east-1`**.

| Resource | Name / Value |
|---|---|
| CloudWatch log group | `/real-time-log-analytics/application` |
| Lambda function | `LogProcessorFunction` |
| S3 bucket | `mohan-realtime-log-analytics-2026` |
| Processed data prefix | `processed-jsonl/` |
| Athena results prefix | `athena-results/` |
| Glue database | `log_analytics_db` |
| Glue table | `processed_jsonl` |
| SNS topic | `LogAnalyticsAlerts` |
| CloudWatch alarm | `LogProcessorErrorAlarm` |

## Running the Metabase Dashboard Locally

Metabase was run locally using Docker and connected to Amazon Athena.

1. Install and start Docker Desktop.
2. Start the Metabase container:

   ```bash
   docker run -d -p 3000:3000 --name metabase metabase/metabase:latest
   ```

   If the container already exists but is stopped, use:

   ```bash
   docker start metabase
   ```

3. Open [http://localhost:3000](http://localhost:3000).
4. Add an Amazon Athena database connection using the AWS Region, Athena workgroup, S3 query-results location, and IAM credentials.
5. Select the `log_analytics_db.processed_jsonl` table and create the dashboard questions.

**Security:** Never commit AWS access keys, secret keys, account credentials, private log data, or other secrets to this repository. Use a dedicated IAM identity with only the permissions required. Keep credentials in your local Metabase configuration.

## Cost and Cleanup Notes

This project uses managed AWS services that may incur charges depending on usage, storage, requests, query volume, and account pricing. Metabase runs locally in Docker; that does not make the AWS services free.

- Keep CloudWatch log retention short when long-term retention is not required.
- Avoid unnecessary Athena queries; queries scan data stored in S3.
- Remove test resources and data only after saving the documentation and screenshots you need.
- Review AWS Billing and Cost Explorer regularly.
- Do not delete resources that belong to other projects when cleaning up this project.

## Skills Demonstrated

- AWS serverless event-driven processing
- CloudWatch Logs subscription filters and monitoring
- Python and Boto3 in AWS Lambda
- Amazon S3 data storage
- IAM permissions and least-privilege access concepts
- AWS Glue Data Catalog and crawlers
- SQL analytics with Amazon Athena
- SNS email notifications
- Metabase dashboard creation
- Docker basics


## Dashboard Screenshots

### Complete Dashboard
![Dashboard](screenshots/dashboard.png)

### KPI Overview
![KPI Overview](screenshots/kpi-overview.png)

### Log Message Distribution
![Log Message Distribution](screenshots/log-message-distribution.png)

### INFO vs ERROR Distribution
![INFO vs ERROR](screenshots/log-distribution.png)

### Logs Over Time
![Logs Over Time](screenshots/logs-over-time.png)

## Future Improvements

- Add structured application log levels and richer metadata.
- Partition S3 data by date to improve Athena query efficiency at scale.
- Add dashboards for additional error categories and application components.
- Add automated deployment and infrastructure-as-code.
