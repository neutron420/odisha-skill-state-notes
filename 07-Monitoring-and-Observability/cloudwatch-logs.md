# CloudWatch Logs

## 1. Introduction

**Amazon CloudWatch Logs** is AWS's fully managed, serverless log ingestion, retention, query, transformation, and streaming service. It centralizes logs from **Amazon EC2** (Unified CloudWatch Agent), **AWS Lambda** (`/aws/lambda/*`), **Amazon ECS** (`awslogs`), **Amazon RDS** (`postgresql`, `error`, `slowquery`), **Amazon VPC Flow Logs**, **AWS CloudTrail**, and custom applications into durable **Log Groups** and **Log Streams** inside **`us-east-1`**.

Instead of SSHing into ephemeral containers or autoscaled EC2 instances whose local `/var/log` directories vanish upon instance termination, CloudWatch Logs provides durable centralized search (**Logs Insights**), real-time alerting (**Metric Filters**), live streaming (**Live Tail**), and event-driven processing (**Subscription Filters**).

### Real-World & Competition Use Cases
- **Near Real-Time Product KPIs from Logs (`District M2 B17`, `State M1 S1-17`)**: Attach a **CloudWatch Logs Subscription Filter** streaming JSON application logs to an **AWS Lambda** function, which aggregates/samples events prudently and emits custom CloudWatch Metrics / Embedded Metric Format (EMF) KPIs with threshold alarms.
- **HTTP 5XX Log Alarming (`WSC2024 Day 3 Security Chaos Quest`)**: Configure a **Metric Filter** scanning Apache/Nginx access logs (`[ip, id, user, timestamp, request, status=5*, bytes]`) to emit a custom metric `HTTP5xxCount` and trigger an SNS availability alarm.
- **VPC Flow Logs & RDS Audit Logs (`WSC2024 Day 1 D1`, `Day 2 D2`)**: Capture VPC `ALL` traffic flow logs and RDS `postgresql`/`upgrade` logs centrally for automated scoring and rapid security/network debugging.
- **Cost-Controlled Log Lifecycle**: Enforce explicit **Retention Policies** (`14` or `30` days instead of `Never expire`) and choose the **`Infrequent Access`** log class for bulky flow/debug logs (`50%` cheaper ingestion).

### Advantages & Disadvantages
- **Advantages**: Zero log server management (no Elasticsearch/OpenSearch cluster patching); automatic scaling to gigabytes/second; pay-as-you-go query scanning (**Logs Insights**); native **KMS CMK encryption**; near real-time (`<2s`) streaming via Subscription Filters to Lambda/Kinesis/Firehose; automatic EMF metric extraction.
- **Disadvantages**: `Standard` ingestion (`$0.50/GB`) + `Never expire` retention can grow expensive at high volumes; **maximum 2 Subscription Filters per Log Group**; `Infrequent Access` class sacrifices Metric Filters, Subscriptions, Live Tail, and EMF extraction.

### When to Use vs. When NOT to Use
- **Use CloudWatch Logs** for operational AWS service logs (Lambda, ECS `awslogs`, VPC Flow Logs, RDS, API Gateway), fast interactive troubleshooting (`Logs Insights`), real-time Log Metric Filters, and Subscription Filter -> Lambda KPI pipelines.
- **Do NOT use CloudWatch Logs** for multi-terabyte long-term cold compliance archiving (stream to **Amazon S3** via Kinesis Data Firehose + S3 Glacier Lifecycle and query with **Amazon Athena**), nor for full-text Kibana fuzzy dashboards requiring complex multi-index joins (use **Amazon OpenSearch Service** via Firehose/Subscription).

---

## 2. Architecture

CloudWatch Logs organizes logs hierarchically inside each AWS Region (`us-east-1`): **Log Events** (timestamp + raw string/JSON) flow into **Log Streams** (one stream per instance, container task, or Lambda sandbox), which reside inside a **Log Group** that enforces access policies, KMS encryption, log class, retention TTL, Metric Filters, and Subscription Filters.

```mermaid
flowchart LR
    subgraph Sources["Log Producers (us-east-1)"]
        Lambda["AWS Lambda (/aws/lambda/fn)"]
        ECS["ECS Fargate (awslogs Driver)"]
        EC2["EC2 Unified CW Agent"]
        VPC_RDS["VPC Flow Logs / RDS Exports"]
    end

    subgraph CWLogs["CloudWatch Logs Engine (Log Group)"]
        Stream["Log Streams (Per Source/Task)"]
        KMS["AWS KMS CMK Encryption + Data Protection PII Masking"]
        Retention["Retention TTL Policy (e.g. 30 Days)"]
        MetricFilter["Metric Filter (Pattern -> Metric)"]
        SubFilter["Subscription Filter (Max 2, Base64+Gzip)"]
    end

    subgraph Consumers["Query & Downstream Destinations"]
        Insights["CloudWatch Logs Insights / Live Tail"]
        Metrics["CloudWatch Custom Metrics -> Alarms"]
        SubLambda["AWS Lambda KPI Aggregator (EMF)"]
        Firehose["Kinesis Firehose -> S3 Archive"]
    end

    Lambda & ECS & EC2 & VPC_RDS -->|"HTTPS PutLogEvents"| Stream
    Stream --- KMS
    Stream --- Retention
    Stream --> Insights
    Stream --> MetricFilter --> Metrics
    Stream --> SubFilter
    SubFilter -->|"Near Real-Time (<2s)"| SubLambda
    SubFilter -->|"Batch Archive"| Firehose
```

### Key Architectural Concepts
1. **Log Classes (`Standard` vs. `Infrequent Access`)**:
   - **`STANDARD`** (default): Supports all CloudWatch Logs capabilities—Logs Insights, **Live Tail**, **Metric Filters**, **Subscription Filters**, **EMF extraction**, and **Data Protection Policies**. Cost: `$0.50/GB` ingested (`us-east-1`).
   - **`INFREQUENT_ACCESS`**: Designed for verbose logs queried occasionally via **Logs Insights** (e.g., dense VPC Flow Logs or verbose debug logs). Cost: `$0.25/GB` ingested (`50%` savings!), **but does NOT support Metric Filters, Subscription Filters, Live Tail, Data Protection, or EMF**. Log class is set at Log Group creation time and cannot be toggled later without recreating the group.
2. **Retention Policies (Preventing Infinite Storage Bills)**:
   - Newly auto-created Log Groups (e.g., first Lambda execution) default to **`Never expire`**! Over months, forgotten logs silently accumulate `$0.03/GB/month` indefinitely.
   - Always configure an explicit retention period (`1`, `3`, `5`, `7`, `14`, `30`, `60`, `90`, `180`, `365`, up to `3653` days). CloudWatch deletes expired events automatically at zero charge.
3. **Metric Filters vs. Subscription Filters**:
   - **Metric Filters** run natively inside CloudWatch Logs (`0` extra compute) to count pattern matches or extract a numeric value (`$.latency`) into a CloudWatch Metric. Best for simple error counts (`5XX`, `ERROR`, `AccessDenied`).
   - **Subscription Filters** stream compressed (`gzip` + `base64`) JSON payloads to **AWS Lambda**, **Kinesis Data Streams**, or **Kinesis Data Firehose** in near real time (`<1-2` seconds). Best when you must **aggregate, compute ratios/percentiles, sample prudently, or enrich KPIs** before publishing metrics (`District M2 B17`, `State M1 S1-17`).
4. **KMS CMK Encryption**:
   - By default, CloudWatch Logs encrypts stored bytes using AES-256 AWS-managed keys. Attaching a **Customer-Managed KMS Key (CMK)** gives you control over key rotation, CloudTrail decryption auditing, and instant key revocation—provided the KMS Key Policy explicitly permits `logs.us-east-1.amazonaws.com` scoped with `kms:EncryptionContext:aws:logs:arn`.

---

## 3. Prerequisites

1. **AWS Account & Role Context**:
   - `LabRole` / `HengHaTeamRole` or operator IAM permissions: `logs:CreateLogGroup`, `logs:PutRetentionPolicy`, `logs:AssociateKmsKey`, `logs:PutMetricFilter`, `logs:PutSubscriptionFilter`, `logs:StartQuery`, `logs:GetQueryResults`, `logs:FilterLogEvents`, `lambda:AddPermission`, `kms:CreateKey` / `PutKeyPolicy`.
2. **Region**: Strictly **`us-east-1` (`N. Virginia`)**. Log Groups, KMS CMKs, and Subscription Lambda functions **must reside in the same region** (`us-east-1`), except cross-account/region Kinesis destinations configured explicitly.
3. **Network Connectivity**:
   - Private EC2/ECS/Lambda producers need outbound HTTPS `443` via NAT Gateway or **VPC Interface Endpoint** `com.amazonaws.us-east-1.logs`.

---

## 4. AWS Console: Complete Implementation

### Task A: Create a KMS-Encrypted Log Group with 30-Day Retention

1. **Prepare KMS CMK Policy (Skip if using default SSE or pre-configured CMK)**:
   - Open **AWS KMS** (`us-east-1`) -> **Customer managed keys** -> **Create key** (`Symmetric`, `Encrypt and decrypt`, alias `alias/cw-logs-cmk`).
   - Under **Key policy -> Switch to policy view -> Edit**, append this statement authorizing CloudWatch Logs in `us-east-1`:
     ```json
     {
       "Sid": "AllowCloudWatchLogsUsEast1",
       "Effect": "Allow",
       "Principal": { "Service": "logs.us-east-1.amazonaws.com" },
       "Action": [
         "kms:Encrypt*",
         "kms:Decrypt*",
         "kms:ReEncrypt*",
         "kms:GenerateDataKey*",
         "kms:Describe*"
       ],
       "Resource": "*",
       "Condition": {
         "ArnLike": {
           "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:/app/prod/*"
         }
       }
     }
     ```
2. **Create Log Group in CloudWatch Console**:
   - Search **`CloudWatch`** (`us-east-1`) -> **Logs** -> **Log groups** -> **Create log group**.
   - **Log group name**: `/app/prod/orders-api`.
   - **Retention setting**: **`30 days (1 month)`** *(never leave as `Never expire`!)*.
   - **Log class**: **`Standard`** (required for Metric Filters & Lambda Subscription Filters).
   - **KMS key ARN**: Paste the CMK ARN from step 1 -> **Create**.

### Task B: Create a Metric Filter & Query via CloudWatch Logs Insights

1. Open `/app/prod/orders-api` -> **Metric filters** tab -> **Create metric filter**.
2. **Filter pattern**: `{ $.status >= 500 }` (matches structured JSON logs with numeric `status` `500`–`599`; or use `"ERROR"` for plaintext string match) -> **Test pattern** -> **Next**.
3. **Metric details**:
   - **Filter name**: `OrdersAPI-5XX-Filter`
   - **Metric namespace**: `Custom/OrdersApp`
   - **Metric name**: `Server5xxErrors`
   - **Metric value**: `1`
   - **Default value**: **`0`** *(CRITICAL: emits `0` during periods with zero errors so linked alarms stay `OK` instead of `INSUFFICIENT_DATA`!)*
   - Click **Next** -> **Create metric filter**.
4. **Query Logs with Logs Insights**:
   - Left menu **Logs** -> **Logs Insights**.
   - Select Log Group `/app/prod/orders-api`, set time window (`1h`), paste query, and click **Run query**:
     ```text
     fields @timestamp, @logStream, status, endpoint, latencyMs, orderId
     | filter status >= 400
     | stats count() as errorCount, pct(latencyMs, 95) as p95Latency by endpoint, status
     | sort errorCount desc
     | limit 20
     ```

### Task C: Attach a Subscription Filter -> Lambda for Near Real-Time KPIs (`District M2 B17` / `State M1 S1-17`)

1. Open `/app/prod/orders-api` -> **Subscription filters** tab -> **Create** -> **Create Lambda subscription filter**.
2. **Choose destination**: Select Lambda function `kpi-log-aggregator` (Console automatically creates the `lambda:AddPermission` resource policy statement for `logs.us-east-1.amazonaws.com`!).
3. **Configure log format & filters**:
   - **Log format**: `JSON`
   - **Subscription filter pattern**: `{ $.eventType = "CheckoutCompleted" || $.status >= 500 }`
   - **Subscription filter name**: `Orders-NearRealTime-KPI-Stream`
   - Click **Start streaming**.

---

## 5. AWS CLI: Complete Implementation

Set your **`us-east-1`** context:

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
LOG_GROUP="/app/prod/orders-api"
```

### Step 1: Create KMS CMK Policy & KMS-Encrypted Log Group with 30-Day Retention

```bash
# 1A. Build KMS Key Policy authorizing logs.us-east-1.amazonaws.com via EncryptionContext
cat <<EOF > cw-logs-kms-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableRootIAMManagement",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudWatchLogsUsEast1",
      "Effect": "Allow",
      "Principal": { "Service": "logs.us-east-1.amazonaws.com" },
      "Action": [
        "kms:Encrypt*",
        "kms:Decrypt*",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:Describe*"
      ],
      "Resource": "*",
      "Condition": {
        "ArnLike": {
          "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:*"
        }
      }
    }
  ]
}
EOF

KMS_KEY_ARN=$(aws kms create-key \
  --description "CMK for CloudWatch Logs us-east-1" \
  --policy file://cw-logs-kms-policy.json \
  --region $AWS_REGION \
  --query 'KeyMetadata.Arn' --output text)
aws kms enable-key-rotation --key-id "$KMS_KEY_ARN" --region $AWS_REGION

# 1B. Create STANDARD Log Group encrypted with CMK + 30-day Retention
aws logs create-log-group \
  --log-group-name "$LOG_GROUP" \
  --log-group-class STANDARD \
  --kms-key-id "$KMS_KEY_ARN" \
  --tags env=prod,owner=platform \
  --region $AWS_REGION

aws logs put-retention-policy \
  --log-group-name "$LOG_GROUP" \
  --retention-in-days 30 \
  --region $AWS_REGION
```
- **What it does**: Creates a rotating KMS CMK permitting CloudWatch Logs (`us-east-1`), creates the `STANDARD` Log Group bound to `$KMS_KEY_ARN`, and sets a 30-day expiration policy.
- **Capture & reuse**: `$KMS_KEY_ARN` and `$LOG_GROUP`. *(To encrypt an already-existing Log Group, run `aws logs associate-kms-key --log-group-name "$LOG_GROUP" --kms-key-id "$KMS_KEY_ARN" --region $AWS_REGION`.)*

### Step 2: Create a Metric Filter with `--default-value 0`

```bash
aws logs put-metric-filter \
  --log-group-name "$LOG_GROUP" \
  --filter-name "OrdersAPI-5XX-Filter" \
  --filter-pattern '{ $.status >= 500 }' \
  --metric-transformations \
    metricName=Server5xxErrors,metricNamespace=Custom/OrdersApp,metricValue=1,defaultValue=0,unit=Count \
  --region $AWS_REGION
```
- **What it does**: Scans every incoming JSON log line in real time; increments `Custom/OrdersApp : Server5xxErrors` by `1` whenever `status >= 500`, and emits `0` otherwise (`defaultValue=0`) to avoid alarm `INSUFFICIENT_DATA` gaps.

### Step 3: Deploy Logs Subscription Filter -> AWS Lambda for Near Real-Time KPIs (`District M2 B17`, `State M1 S1-17`)

First, write the Python Lambda aggregator (`kpi_aggregator.py`) that decompresses CloudWatch Logs batches, aggregates/samples counts & p95-ready latency sums prudently, and emits a **single aggregated EMF metric payload** per batch (zero metric explosion!):

```python
import base64
import gzip
import json
import time

def lambda_handler(event, context):
    # Decode base64 + gzip payload delivered by CloudWatch Logs Subscription Filter
    compressed_payload = base64.b64decode(event["awslogs"]["data"])
    log_data = json.loads(gzip.decompress(compressed_payload))

    total_orders = 0
    total_revenue = 0.0
    error_count = 0

    for record in log_data.get("logEvents", []):
        try:
            msg = json.loads(record["message"])
            if msg.get("eventType") == "CheckoutCompleted":
                total_orders += 1
                total_revenue += float(msg.get("amountUsd", 0.0))
            if int(msg.get("status", 200)) >= 500:
                error_count += 1
        except (ValueError, KeyError, TypeError):
            continue

    # Emit aggregated EMF KPIs to stdout -> extracted asynchronously as CloudWatch Metrics!
    emf = {
        "_aws": {
            "Timestamp": int(time.time() * 1000),
            "CloudWatchMetrics": [{
                "Namespace": "Custom/BusinessKPIs",
                "Dimensions": [["Environment", "Service"]],
                "Metrics": [
                    {"Name": "OrdersCompleted", "Unit": "Count"},
                    {"Name": "RevenueUSD", "Unit": "None"},
                    {"Name": "CheckoutErrors", "Unit": "Count"}
                ]
            }]
        },
        "Environment": "prod",
        "Service": "OrdersAPI",
        "OrdersCompleted": total_orders,
        "RevenueUSD": round(total_revenue, 2),
        "CheckoutErrors": error_count,
        "BatchStream": log_data.get("logStream")
    }
    print(json.dumps(emf))
    return {"processedEvents": len(log_data.get("logEvents", []))}
```

Now package Lambda, grant CloudWatch Logs invoke permission (**mandatory before `put-subscription-filter`!**), and attach the Subscription Filter:

```bash
zip kpi_aggregator.zip kpi_aggregator.py
LAMBDA_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/game-lambda-role"  # Must have AWSLambdaBasicExecutionRole

LAMBDA_ARN=$(aws lambda create-function \
  --function-name "kpi-log-aggregator" \
  --runtime python3.12 \
  --handler kpi_aggregator.lambda_handler \
  --role "$LAMBDA_ROLE_ARN" \
  --zip-file fileb://kpi_aggregator.zip \
  --timeout 15 --memory-size 256 \
  --tags env=prod,purpose=kpi-aggregation \
  --region $AWS_REGION \
  --query 'FunctionArn' --output text)

# MANDATORY: Grant CloudWatch Logs service principal permission to invoke this Lambda!
aws lambda add-permission \
  --function-name "kpi-log-aggregator" \
  --statement-id "AllowCWLogsSubscriptionUsEast1" \
  --principal "logs.us-east-1.amazonaws.com" \
  --action "lambda:InvokeFunction" \
  --source-arn "arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:${LOG_GROUP}:*" \
  --source-account "$ACCOUNT_ID" \
  --region $AWS_REGION

# Attach Subscription Filter
aws logs put-subscription-filter \
  --log-group-name "$LOG_GROUP" \
  --filter-name "Orders-NearRealTime-KPI-Stream" \
  --filter-pattern '{ $.eventType = "CheckoutCompleted" || $.status >= 500 }' \
  --destination-arn "$LAMBDA_ARN" \
  --region $AWS_REGION
```
- **What each parameter means**:
  - `--principal "logs.us-east-1.amazonaws.com"`: Regional CloudWatch Logs service principal for `us-east-1`.
  - `--source-arn "arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:${LOG_GROUP}:*"`: Trailing `:*` covers all Log Streams inside the Log Group.
  - `--source-account "$ACCOUNT_ID"`: Confused-deputy protection ensuring only your AWS account's Log Group can invoke Lambda.
  - `--destination-arn "$LAMBDA_ARN"`: Target Lambda ARN receiving compressed log batches.

### Step 4: Push Sample Log Events & Run a Logs Insights Query via CLI

```bash
STREAM_NAME="orders-pod-01"
aws logs create-log-stream --log-group-name "$LOG_GROUP" --log-stream-name "$STREAM_NAME" --region $AWS_REGION
NOW_MS=$(($(date +%s) * 1000))

cat <<EOF > sample-logs.json
[
  {"timestamp": ${NOW_MS}, "message": "{\"eventType\":\"CheckoutCompleted\",\"status\":200,\"amountUsd\":149.50,\"latencyMs\":84,\"orderId\":\"ord-101\"}"},
  {"timestamp": $((NOW_MS + 100)), "message": "{\"eventType\":\"CheckoutFailed\",\"status\":503,\"amountUsd\":0,\"latencyMs\":3012,\"orderId\":\"ord-102\"}"}
]
EOF

aws logs put-log-events \
  --log-group-name "$LOG_GROUP" \
  --log-stream-name "$STREAM_NAME" \
  --log-events file://sample-logs.json \
  --region $AWS_REGION

# Run CloudWatch Logs Insights query asynchronously
QUERY_ID=$(aws logs start-query \
  --log-group-name "$LOG_GROUP" \
  --start-time $(($(date +%s) - 1800)) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, eventType, status, amountUsd, latencyMs | sort @timestamp desc | limit 10' \
  --region $AWS_REGION \
  --query 'queryId' --output text)

sleep 3
aws logs get-query-results --query-id "$QUERY_ID" --region $AWS_REGION
```
- **Expected output snippet**:
  ```json
  {
    "status": "Complete",
    "statistics": { "recordsMatched": 2.0, "recordsScanned": 2.0 },
    "results": [ ... ]
  }
  ```

### Step 5: Safe Cleanup

```bash
aws logs delete-subscription-filter --log-group-name "$LOG_GROUP" --filter-name "Orders-NearRealTime-KPI-Stream" --region $AWS_REGION
aws logs delete-metric-filter --log-group-name "$LOG_GROUP" --filter-name "OrdersAPI-5XX-Filter" --region $AWS_REGION
aws lambda delete-function --function-name "kpi-log-aggregator" --region $AWS_REGION
aws logs delete-log-group --log-group-name "$LOG_GROUP" --region $AWS_REGION
aws kms schedule-key-deletion --key-id "$KMS_KEY_ARN" --pending-window-in-days 7 --region $AWS_REGION
rm -f cw-logs-kms-policy.json kpi_aggregator.py kpi_aggregator.zip sample-logs.json
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

CloudWatch Logs is a **fully managed, continuously running serverless ingestion plane**—Log Groups have no "running/stopped" compute state:
1. **Create / Auto-Create**: Log Groups can be pre-created with explicit `retentionInDays`, `kmsKeyId`, and `logGroupClass`, or auto-created by AWS services (`Lambda`, `CodeBuild`, `RDS`)—auto-created groups default to `Never expire` and AWS-managed encryption until patched!
2. **Modify Configuration Live**: Update retention (`put-retention-policy`), attach/detach KMS CMKs (`associate-kms-key` / `disassociate-kms-key` — note: applies to **newly ingested** log events going forward!), or add/replace Metric Filters and Subscription Filters dynamically with zero ingestion downtime.
3. **Pause / Resume Streaming**: To stop log delivery from a source without deleting historical logs, stop the EC2 CloudWatch Agent (`amazon-cloudwatch-agent-ctl -a stop`), disable VPC Flow Logs, or delete the Subscription Filter (`delete-subscription-filter`).
4. **Expiration & Deletion**: Logs older than `retentionInDays` purge automatically. Deleting a Log Group (`delete-log-group`) permanently destroys all Log Streams, Metric Filters, and Subscription Filters within it immediately.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    EC2_App["EC2 / ECS / API Gateway JSON Logs"] -->|"PutLogEvents"| CWGroup["CloudWatch Log Group (/app/prod/orders-api)"]
    CWGroup -->|"Subscription Filter (Gzip + Base64)"| LambdaAgg["AWS Lambda KPI Aggregator"]
    LambdaAgg -->|"Aggregated EMF stdout"| CWMetrics["CloudWatch Custom Metrics (Custom/BusinessKPIs)"]
    CWMetrics -->|"Breach Alarm"| SNS["Amazon SNS -> Runbook Alert"]
    CWGroup -->|"Subscription Filter -> Firehose"| S3Cold["Amazon S3 Cold Archive (SSE-KMS + Glacier)"]
    S3Cold -->|"SQL Audit"| Athena["Amazon Athena"]
```

### Integration 1: CloudWatch Logs Subscription Filter -> AWS Lambda (`District M2 B17`, `State M1 S1-17`)
- **Source -> Destination**: CloudWatch Log Group (`/app/prod/orders-api`) -> AWS Lambda (`kpi-log-aggregator`) -> CloudWatch EMF Metrics.
- **Purpose**: Transform raw high-volume JSON/plaintext logs into near real-time business KPIs (`OrdersCompleted`, `RevenueUSD`, `p95` latency) without synchronous logging overhead or high-cardinality metric cost spikes.
- **Prerequisites & IAM**: Lambda resource-based policy MUST allow `logs.us-east-1.amazonaws.com` (`lambda:InvokeFunction`) scoped to `log-group:<NAME>:*` and `aws:SourceAccount`; Lambda execution role needs `AWSLambdaBasicExecutionRole` (to write EMF stdout to its own `/aws/lambda/kpi-log-aggregator` Log Group).
- **Network**: Runs entirely across AWS internal serverless control planes (`0` VPC/SG rules needed unless Lambda is VPC-attached!).
- **Troubleshooting**: If `DeliveryErrors` climbs, inspect `/aws/lambda/kpi-log-aggregator` for Python JSON decode errors or verify `--reserved-concurrent-executions` isn't throttling Lambda under burst log volumes.

### Integration 2: CloudWatch Logs -> Kinesis Data Firehose -> Amazon S3 (Long-Term Archive)
- **Source -> Destination**: CloudWatch Log Group -> [Kinesis Data Firehose](../08-Application-Integration/kinesis-data-firehose.md) -> [Amazon S3](../04-Storage/amazon-s3.md) -> [Amazon Athena](../11-Data-Analytics/amazon-athena.md).
- **Purpose**: Retain multi-year compliance/audit logs at `$0.023/GB` (S3 Standard) -> `$0.004/GB` (Glacier) instead of CloudWatch `$0.03/GB`, and run large SQL queries across months of data in Athena.
- **Security**: Firehose IAM Role (`logs.us-east-1.amazonaws.com` trust policy) writes GZIP/Parquet objects to an `SSE-KMS` encrypted S3 bucket with `Block Public Access ON`.

### Integration 3: VPC Flow Logs & RDS Logs -> CloudWatch Logs Insights (`WSC2024 Day 1 D1`, `Day 2 D2`)
- **Source -> Destination**: VPC Flow Logs (`ALL`) & RDS PostgreSQL (`postgresql`, `upgrade`) -> CloudWatch Logs.
- **Purpose**: Query rejected network packets or database slow queries directly from CloudWatch Logs Insights:
  ```text
  # Logs Insights query for VPC Flow Logs top rejected destination ports
  filter action="REJECT"
  | stats count() as drops by srcAddr, dstAddr, dstPort, protocol
  | sort drops desc
  | limit 15
  ```

---

## 8. Security and Encryption

- **Encryption in Transit**: `PutLogEvents`, `StartQuery`, and `StartLiveTail` run exclusively over **TLS 1.2+** (`https://logs.us-east-1.amazonaws.com`).
- **Encryption at Rest (AWS-Managed vs. KMS CMK)**:
  - AWS encrypts all Log Groups with AES-256 by default.
  - Attach a **Customer-Managed KMS Key (CMK)** when storing sensitive application logs, compliance trails, or auth logs. Remember: `logs.us-east-1.amazonaws.com` MUST appear in the KMS Key Policy conditioned on `kms:EncryptionContext:aws:logs:arn`!
- **Data Protection Policies (PII / Secret Detection & Masking)**:
  - Attach a Log Group Data Protection Policy (`aws logs put-data-protection-policy`) on `STANDARD` Log Groups to automatically audit and mask managed identifiers (Credit Cards, SSNs, AWS Access Keys, Email Addresses) when operators without `logs:Unmask` query logs!
- **IAM & Resource Isolation**:
  - Never grant `logs:*` on `"*"` to compute workloads. Scope `logs:CreateLogStream` and `logs:PutLogEvents` strictly to `arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:/app/prod/*:*`.
  - Use VPC Interface Endpoint `com.amazonaws.us-east-1.logs` so private-subnet workloads never traverse the public internet.

### Security Checklist
- **[Mandatory]** Enforce TLS `1.2+` (`443`) for all log ingestion and query access.
- **[Mandatory]** Set explicit Log Group retention (`7`–`365` days) to comply with data minimization and cost governance.
- **[Mandatory]** Scope `logs:PutLogEvents` IAM policies to specific Log Group ARNs and enforce `aws:SourceArn` + `aws:SourceAccount` on Subscription Filter Lambda permissions.
- **[Recommended]** Encrypt sensitive Log Groups with a KMS CMK (annual rotation enabled) using `kms:EncryptionContext:aws:logs:arn`.
- **[Recommended]** Enable CloudWatch Logs **Data Protection Policies** to mask secrets/PII in application logs.
- **[Optional]** Stream immutable audit logs via Kinesis Data Firehose to a centralized Security S3 bucket with Object Lock.
- **[Competition-Specific]** Verify VPC Flow Logs (`ALL` traffic) and RDS `postgresql`/`upgrade` CloudWatch Log Exports are enabled (`WSC2024 Day 1 D1` & `Day 2 D2`), and confirm ECS Task Definition `awslogs` logging is active (`0.50` mark in `D2`).

---

## 9. Monitoring

Monitor your CloudWatch Logs pipelines using native **`AWS/Logs`** metrics in `us-east-1`:
- **`IncomingBytes` & `IncomingLogEvents`**: Verify continuous log ingestion; a sudden drop to `0` triggers an alarm indicating dead agents or revoked IAM permissions.
- **`DeliveryErrors` & `DeliveryThrottling`** (Dimension: `LogGroupName`, `DestinationType=Lambda`): **Critical alarm target** whenever running Subscription Filters (`B17`/`S1-17`)—alerts immediately if the KPI aggregator Lambda fails or throttles!
- **`ForwardedBytes` & `ForwardedLogEvents`**: Measures throughput crossing Subscription Filters into Lambda/Kinesis/Firehose.
- **CloudTrail Audit Events**: Track `DeleteLogGroup`, `DeleteRetentionPolicy`, `PutSubscriptionFilter`, and `DisassociateKmsKey`.

---

## 10. Verification

### Console Checks
1. **CloudWatch -> Logs -> Log groups**: Verify `Retention` is not `Never expire`, `Log class` matches `Standard` (for Metric/Subscription Filters), and `KMS key` displays your CMK ARN when encryption is required.
2. **Subscription filters tab**: Status shows active target `kpi-log-aggregator` with zero `DeliveryErrors`.
3. **Logs Insights**: Executing a `fields @timestamp, @message | limit 5` query returns formatted JSON/log rows.

### CLI Verification Commands
```bash
# 1. Inspect Log Group retention, class, and KMS CMK binding
aws logs describe-log-groups \
  --log-group-name-prefix "/app/prod/" \
  --region us-east-1 \
  --query 'logGroups[*].{Name:logGroupName,Class:logGroupClass,Retention:retentionInDays,KMS:kmsKeyId,Bytes:storedBytes}' --output table

# 2. Verify Metric Filters & Subscription Filters attached
aws logs describe-metric-filters --log-group-name "$LOG_GROUP" --region us-east-1 --output table
aws logs describe-subscription-filters --log-group-name "$LOG_GROUP" --region us-east-1 --output table

# 3. Verify Lambda received and processed subscription events
aws logs tail "/aws/lambda/kpi-log-aggregator" --since 10m --region us-east-1
```
- **Failure Indicators**: `retentionInDays: None`; `describe-subscription-filters` empty; or Lambda logs showing `KeyError` / `JSONDecodeError`.

---

## 11. Troubleshooting

### Issue 1: `put-subscription-filter` Fails with `Could not execute the lambda function`
- **Symptom**: `aws logs put-subscription-filter` fails with `InvalidParameterException: Could not execute the lambda function. Make sure you have given CloudWatch Logs permission to execute your function.`
- **Diagnosis**: CloudWatch Logs tests invoking/validating the Lambda resource-based policy during `put-subscription-filter`; missing or mis-scoped `lambda:AddPermission` blocks creation.
- **Diagnostic Commands**:
  ```bash
  aws lambda get-policy --function-name "kpi-log-aggregator" --region us-east-1
  ```
- **Root Cause**: Lambda policy lacks `Principal: {"Service": "logs.us-east-1.amazonaws.com"}` or `--source-arn` omitted the trailing `:*` (`arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:<GROUP>:*`).
- **Fix**: Run `aws lambda add-permission` with exact `--principal logs.us-east-1.amazonaws.com`, `--source-arn "arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:${LOG_GROUP}:*"`, and `--source-account "$ACCOUNT_ID"`, then re-run `put-subscription-filter`.
- **Verification**: `describe-subscription-filters` lists `Orders-NearRealTime-KPI-Stream` cleanly.

### Issue 2: `associate-kms-key` or `create-log-group --kms-key-id` Fails with `AccessDeniedException`
- **Symptom**: Attaching CMK fails with `The specified KMS key does not exist or is not allowed to be used with LogGroup`.
- **Diagnosis**: KMS Key Policy does not grant CloudWatch Logs regional service principal permission to encrypt/decrypt data keys.
- **Diagnostic Commands**:
  ```bash
  aws kms get-key-policy --key-id "$KMS_KEY_ARN" --policy-name default --region us-east-1 --output text
  ```
- **Root Cause**: KMS CMK policy is missing `logs.us-east-1.amazonaws.com` or `kms:EncryptionContext:aws:logs:arn` doesn't match the target Log Group ARN (or CMK is in a different AWS region!).
- **Fix**: Ensure KMS key is in `us-east-1` and update its key policy with `logs.us-east-1.amazonaws.com` + `ArnLike` `arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:*`.
- **Verification**: `aws logs associate-kms-key` completes with exit code `0`.

### Issue 3: Metric Filter Alarm Stays Stuck in `INSUFFICIENT_DATA`
- **Symptom**: Metric filter created on error pattern, but when zero errors happen, the downstream CloudWatch Alarm enters `INSUFFICIENT_DATA` instead of `OK`.
- **Diagnosis**: CloudWatch Metric Filters **only emit a metric datapoint when a log line matches** unless `defaultValue` is explicitly configured!
- **Diagnostic Commands**:
  ```bash
  aws logs describe-metric-filters --log-group-name "$LOG_GROUP" --region us-east-1
  ```
- **Root Cause**: `defaultValue` was omitted when creating the Metric Filter AND the Alarm uses `--treat-missing-data missing`.
- **Fix**: Re-run `put-metric-filter` setting `defaultValue=0` inside `--metric-transformations` (note: cannot mix `defaultValue` with extracting dynamic numeric JSON fields like `$.latency`, so for dynamic fields set `--treat-missing-data notBreaching` on the alarm!).
- **Verification**: Custom metric shows steady `0` baseline datapoints and alarm transitions to `OK`.

### Issue 4: `put-subscription-filter` Fails with `LimitExceededException`
- **Symptom**: Creating a third subscription filter fails with `Resource limit exceeded`.
- **Diagnosis**: CloudWatch Logs enforces a hard architectural limit of **2 Subscription Filters per Log Group**.
- **Diagnostic Commands**:
  ```bash
  aws logs describe-subscription-filters --log-group-name "$LOG_GROUP" --region us-east-1 --query 'length(subscriptionFilters)'
  ```
- **Root Cause**: Two subscription filters already exist on that Log Group.
- **Fix**: Consolidate multiple downstream consumers by routing **1 Subscription Filter -> Amazon Kinesis Data Streams** (or **EventBridge / Fan-out Lambda**), then fan out to unlimited Lambda/Firehose/Analytics consumers!
- **Verification**: Fan-out architecture delivers identical events to all consumers using only 1 Log Group subscription slot.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **Ingestion**: **`$0.50 / GB`** (`Standard` class) vs **`$0.25 / GB`** (`Infrequent Access` class). First 5 GB/month free tier.
- **Storage**: **`$0.03 / GB / month`** compressed storage (same for both classes).
- **Logs Insights Queries**: **`$0.005 / GB`** of uncompressed log data scanned per query.
- **Live Tail**: First 1,800 minutes/month free, then **`$0.01 / minute`**.
- **Data Protection Scanning**: `$0.12 / GB` scanned (if enabled).
- **Subscription Delivery**: Free delivery to Lambda/Kinesis in same region (only pay target Lambda/Kinesis compute); `$0.50/GB` vended logs cross-service fees may apply for certain sources.

### Cost Traps & Optimization
- **Trap 1 — `Never expire` Retention**: Enforce `put-retention-policy` (`7`–`30` days) across ALL Log Groups—especially `/aws/lambda/*`, `/aws/codebuild/*`, and `/vpc/flow-logs`.
- **Trap 2 — Using `Standard` for High-Volume VPC Flow Logs**: Use `Infrequent Access` (`50%` cheaper ingest!) whenever you only need ad-hoc **Logs Insights** queries without Metric/Subscription Filters.
- **Trap 3 — Scanning Full 30 Days in Logs Insights**: Always narrow time ranges (`15m`/`1h`) and put `filter` clauses early in Logs Insights queries so you don't repeatedly pay `$0.005/GB` scanning gigabytes.
- **Trap 4 — Subscription Lambda Invoked on Every Line**: Set a targeted `--filter-pattern` (don't use `""` wildcard unless necessary!) and emit aggregated EMF metrics per Lambda batch rather than 1 metric per log line (`B17`/`S1-17`).

### Safe Dependency-Ordered Cleanup
```bash
aws logs delete-subscription-filter --log-group-name "$LOG_GROUP" --filter-name "Orders-NearRealTime-KPI-Stream" --region us-east-1
aws logs delete-metric-filter --log-group-name "$LOG_GROUP" --filter-name "OrdersAPI-5XX-Filter" --region us-east-1
aws lambda delete-function --function-name "kpi-log-aggregator" --region us-east-1
aws logs delete-log-group --log-group-name "$LOG_GROUP" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **`District M2 B17` & `State M1 S1-17` (Near Real-Time KPIs from Logs)**:
  1. Pre-create `STANDARD` Log Group + retention policy (`put-retention-policy`).
  2. Deploy aggregator Lambda that `gzip.decompress(base64.b64decode(event['awslogs']['data']))`, **aggregates/samples prudently**, and prints **EMF JSON** custom metrics.
  3. Grant `lambda:AddPermission` (`--principal logs.us-east-1.amazonaws.com` + `--source-arn ...:*` + `--source-account`).
  4. Attach `aws logs put-subscription-filter` + CloudWatch Alarm on the emitted custom KPI!
- **Retention = Cost & Sustainability Mark**: Never leave Log Groups on `Never expire`—immediately set `--retention-in-days 14` or `30`.
- **KMS Encryption Trap**: Always include `logs.us-east-1.amazonaws.com` + `kms:EncryptionContext:aws:logs:arn` in the KMS Key Policy BEFORE running `associate-kms-key`!
- **Subscription Filter Limit**: Hard cap of **`2` Subscription Filters per Log Group** (fan out via Kinesis Data Streams if `> 2` needed).
- **Rapid CLI One-Liners**:
  ```bash
  aws logs describe-log-groups --region us-east-1 --query 'logGroups[*].[logGroupName,retentionInDays,logGroupClass]' --output table
  aws logs tail "/aws/lambda/<FUNCTION_NAME>" --follow --region us-east-1
  aws logs put-retention-policy --log-group-name "<LOG_GROUP>" --retention-in-days 30 --region us-east-1
  ```

---

## 14. Official References

- [What Is Amazon CloudWatch Logs?](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [CloudWatch Logs Retention & Log Classes (`Standard` vs `Infrequent Access`)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)
- [Real-Time Processing of Log Data with Subscriptions (Lambda)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html#LambdaFunctionExample)
- [Encrypt Log Data in CloudWatch Logs Using AWS KMS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/encrypt-log-data-kms.html)
- [Analyzing Log Data with CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
- [AWS CLI v2 Logs Command Reference](https://docs.aws.amazon.com/cli/latest/reference/logs/index.html)
