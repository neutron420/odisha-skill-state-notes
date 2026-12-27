# CloudWatch Metrics

## 1. Introduction

**CloudWatch Metrics** is the foundational time-series telemetry service inside Amazon CloudWatch that stores, aggregates, graphs, transforms (via Metric Math), and evaluates numerical operational measurements over time. Every metric in CloudWatch is uniquely identified by a three-part composite key: **`Namespace` + `MetricName` + exact set of `Dimensions`** (up to 30 `Name=Value` pairs per metric).

Metrics power reactive Auto Scaling policies (`EC2 Auto Scaling`, `ECS Service Auto Scaling`, `DynamoDB`), threshold and anomaly alarms (`CloudWatch Alarms`), and executive/operational `CloudWatch Dashboards`.

### Real-World & Competition Use Cases
- **Fast Auto Scaling Reaction (Detailed Monitoring)**: Switching EC2 instances from free **5-minute Basic** monitoring to **1-minute Detailed** monitoring cuts Auto Scaling detection lag by up to 4 minutes during flash-crowd traffic surges.
- **Actionable ALB & SQS Monitoring (`District M2 B06`, `State M1 S1-04` / `S1-06`)**: Track `AWS/ApplicationELB` `HTTPCode_ELB_5XX_Count` and `TargetResponseTime` (`p95`), and `AWS/SQS` `ApproximateAgeOfOldestMessage` to detect throttled Lambda consumers or Dead-Letter Queue (DLQ) backups before users complain.
- **Near Real-Time Business KPIs via EMF (`District M2 B17`, `State M1 S1-17`)**: Emit **Embedded Metric Format (EMF)** JSON logs from Lambda or ECS stdout so CloudWatch creates custom KPIs (`OrdersFailed`, `CheckoutLatencyMs`) asynchronously with zero network latency overhead on API calls.
- **Database & Replica Bottleneck Isolation (`District M2 B09`, `State M1 S1-09`)**: Monitor `AWS/RDS` `ReplicaLag`, `DatabaseConnections`, `FreeableMemory`, and `FreeStorageSpace` to separate BI read queries onto Read Replicas without saturating OLTP primaries.

### Advantages & Disadvantages
- **Advantages**: Zero infrastructure to scale; 15-month automated historical data rollups (`1m -> 5m -> 1h`); native Metric Math and ML Anomaly Detection bands; asynchronous zero-latency metric extraction via EMF; native AWS service metrics (`ALB`, `RDS`, `SQS`, `Lambda`, `EC2` 5-min) included at zero base metric cost.
- **Disadvantages**: **Strict Dimension Exact-Match** semantics (no automatic rollup across dimensions); high-cardinality dimensions (e.g., `UserId` or `OrderId`) create exponential `$0.30/metric/month` charges; minimum datapoint granularity is `1 second` (not sub-millisecond).

### When to Use vs. When NOT to Use
- **Use CloudWatch Metrics** for all AWS infrastructure monitoring, ASG/ECS autoscaling targets, SLA latency percentiles (`p95`/`p99`), and bounded-cardinality business KPIs (`Service`, `Environment`, `EndpointGroup`).
- **Do NOT use CloudWatch Custom Metrics** to track unbounded per-user, per-session, or per-UUID dimensions (`OrderId=12345`)—emit high-cardinality fields as regular JSON properties in **EMF logs** and query them via **CloudWatch Logs Insights** instead!

---

## 2. Architecture

CloudWatch Metrics ingests time-series datapoints into a distributed regional storage tier in **`us-east-1`**, retains raw and pre-aggregated rollups across four fixed time-resolution buckets, and exposes them to `GetMetricData`, Metric Math, Dashboards, and Alarms.

```mermaid
flowchart LR
    subgraph Producers["Metric Emitters (us-east-1)"]
        Svc["AWS Services (AWS/EC2, ALB, RDS, SQS, Lambda)"]
        Agent["Unified CW Agent (CWAgent Namespace)"]
        API["CLI / SDK (PutMetricData API)"]
        EMF["Lambda / ECS JSON Logs (EMF _aws Header)"]
    end

    subgraph Pipeline["CloudWatch Metrics Ingestion & Rollup Engine"]
        Ingest["Ingestion Endpoint (monitoring.us-east-1.amazonaws.com)"]
        EMFExtract["CloudWatch Logs EMF Extractor"]
        Store["Time-Series Store (Key: Namespace + Name + Exact Dimensions)"]
        Rollup["Automated Rollup (1s -> 60s -> 5m -> 1h)"]
    end

    subgraph Retention["Retention Tiers"]
        R1["High-Res <60s: 3 Hours"]
        R2["1-Minute (60s): 15 Days"]
        R3["5-Minute (300s): 63 Days"]
        R4["1-Hour (3600s): 455 Days (15 Months)"]
    end

    Svc --> Ingest
    Agent --> Ingest
    API --> Ingest
    EMF --> EMFExtract --> Ingest
    Ingest --> Store --> Rollup
    Rollup --> R1 & R2 & R3 & R4
```

### Critical Internal Mechanics

#### 1. Basic (5-Minute) vs. Detailed (1-Minute) Monitoring
| Service | Default (Free) Granularity | Enhanced / Detailed Option | Operational Impact |
|---|---|---|---|
| **Amazon EC2** | **Basic (`5 minutes` / `300s`)** | **Detailed (`1 minute` / `60s`)** via `monitor-instances` (`~$2.10/instance/mo`) | Enables 1-minute ASG scaling & rapid CPU alarms |
| **Amazon EBS** | `5 min` (`gp2`/`st1`/`sc1`) or `1 min` (`gp3`/`io1`/`io2`) | `1 min` on `gp3`/`io1`/`io2` free; Detailed on `Nitro` high-perf | Detects burst-balance / IOPS saturation early |
| **Amazon RDS** | **`1 minute` (`60s`)** free native | **Enhanced Monitoring** (`1s`–`60s` OS process list via OS agent) | Inspects per-OS-process RAM/CPU (`mysqld`/`postgres`) |
| **ALB / NLB** | **`1 minute` (`60s`)** free native | Always `1-minute` (`60s`) natively | Rapid `HTTPCode_ELB_5XX_Count` & `TargetResponseTime` alerts |
| **Amazon SQS** | **`1 minute` (`60s`)** free native | Always `1-minute` (`60s`) natively | Fast DLQ depth & `ApproximateAgeOfOldestMessage` tracking |
| **AWS Lambda** | **`1 minute` (`60s`)** free native | **Lambda Insights** (optional enhanced memory/network metrics) | Tracks `Errors`, `Throttles`, `Duration`, `ConcurrentExecutions` |

#### 2. Key Production & Competition Namespaces
| Namespace | Core Metrics | Critical Dimensions |
|---|---|---|
| **`AWS/EC2`** | `CPUUtilization`, `StatusCheckFailed`, `NetworkIn`, `NetworkOut`, `CPUCreditBalance` | `InstanceId`, `AutoScalingGroupName`, `ImageId`, `InstanceType` |
| **`CWAgent`** | `mem_used_percent`, `disk_used_percent`, `swap_used_percent` | `InstanceId` (plus `path`, `device`, `fstype` on `disk_used_percent`!) |
| **`AWS/ApplicationELB`** | `HTTPCode_ELB_5XX_Count`, `HTTPCode_Target_5XX_Count`, `TargetResponseTime`, `HealthyHostCount`, `RequestCount` | `LoadBalancer` (and `TargetGroup` + `AvailabilityZone` on target metrics!) |
| **`AWS/RDS`** | `CPUUtilization`, `DatabaseConnections`, `FreeableMemory`, `FreeStorageSpace`, `ReplicaLag`, `ReadLatency`, `WriteLatency` | `DBInstanceIdentifier`, `EngineName`, `DatabaseClass` |
| **`AWS/SQS`** | `ApproximateNumberOfMessagesVisible`, `ApproximateAgeOfOldestMessage`, `NumberOfMessagesSent`, `NumberOfMessagesDeleted` | `QueueName` |
| **`ECS/ContainerInsights`** | `CpuUtilized`, `CpuReserved`, `MemoryUtilized`, `MemoryReserved`, `RunningTaskCount` | `ClusterName`, `ServiceName`, `TaskDefinitionFamily` |
| **`AWS/Lambda`** | `Invocations`, `Errors`, `Duration`, `Throttles`, `ConcurrentExecutions`, `IteratorAge` | `FunctionName`, `Resource` |

#### 3. The Dimensions Exact-Match Trap (Exam & Production Top Bug!)
CloudWatch **does not aggregate metrics dynamically across missing dimensions**. Every unique set of dimension key-value pairs creates a **completely separate metric**:
- Suppose the Unified CloudWatch Agent emits `CWAgent / disk_used_percent` with **four dimensions**:
  `InstanceId=i-0abc123`, `path=/`, `device=nvme0n1p1`, `fstype=xfs`.
- If you create an alarm or run `get-metric-statistics` specifying **only** `InstanceId=i-0abc123`, CloudWatch looks for a distinct metric with *only* 1 dimension—which **does not exist**—returning **0 datapoints** and keeping your alarm permanently in **`INSUFFICIENT_DATA`**!
- Similarly, in **`AWS/ApplicationELB`**:
  - `HTTPCode_ELB_5XX_Count` supports dimension `LoadBalancer` (`app/prod-web-alb/50dc6c495c0c9188`), OR `LoadBalancer` + `AvailabilityZone`.
  - `HealthyHostCount` requires **BOTH** `LoadBalancer` **AND** `TargetGroup` (`targetgroup/prod-web-tg/73e2d6bc24d8a067`)! Providing `LoadBalancer` alone returns empty data!
- **Rule of Thumb**: Always run `aws cloudwatch list-metrics` first and copy the **exact `Dimensions` array verbatim** into your queries and alarms.

#### 4. Embedded Metric Format (EMF)
Instead of invoking synchronous HTTPS `PutMetricData` calls from high-throughput APIs/Lambdas (which adds network latency and can bottleneck under concurrency), applications print a single JSON line containing an `_aws` header to `stdout` (or `PutLogEvents` / CloudWatch Agent TCP/UDP `25888`). CloudWatch Logs **asynchronously extracts** the metrics into CloudWatch Metrics while keeping extra properties (`RequestId`, `CustomerId`) searchable in **Logs Insights**.

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - `LabRole` / `HengHaTeamRole` or workload role containing `cloudwatch:PutMetricData`, `cloudwatch:GetMetricData`, `cloudwatch:ListMetrics`, `cloudwatch:GetMetricStatistics`, `ec2:MonitorInstances`, and `logs:CreateLogGroup` / `logs:PutLogEvents` (for EMF ingestion).
   - Restrict `cloudwatch:PutMetricData` with `"Condition": {"StringEquals": {"cloudwatch:namespace": "Custom/MyApp"}}` for least privilege.
2. **Region**: Strictly **`us-east-1` (`N. Virginia`)**.
3. **Dependencies**:
   - Active AWS resources emitting native metrics (EC2, ALB, RDS, SQS) or Unified CloudWatch Agent (`CWAgent`) for OS metrics.
   - Outbound HTTPS `443` access (via NAT Gateway or `com.amazonaws.us-east-1.monitoring` VPC Interface Endpoint) for private workloads calling `PutMetricData`.

---

## 4. AWS Console: Complete Implementation

### Task A: Inspect Dimensions, Enable EC2 Detailed Monitoring, and Graph Metric Math

1. Open the AWS Console in **`US East (N. Virginia) us-east-1`** -> search **`CloudWatch`** -> click **Metrics** -> **All metrics**.
2. **Avoid the Dimension Trap**:
   - Click **ApplicationELB** -> **Per AppELB Metrics** -> check `HTTPCode_ELB_5XX_Count` (uses 1 dimension: `LoadBalancer`) and compare against **Per AppELB, per TG Metrics** -> `HealthyHostCount` (uses 2 dimensions: `LoadBalancer`, `TargetGroup`).
   - Click the **Graphed metrics** tab to inspect exact Dimension names, `Statistic` (`Sum` for error counts; `Average` or `p95` for latency), and `Period` (`1 minute`).
3. **Create a Metric Math Expression (`5XX Error Rate %`)**:
   - Under **Graphed metrics**, select `HTTPCode_ELB_5XX_Count` (ID: **`m1`**, Statistic: `Sum`, Period: `1 Minute`), `HTTPCode_Target_5XX_Count` (ID: **`m2`**, Statistic: `Sum`, Period: `1 Minute`), and `RequestCount` (ID: **`m3`**, Statistic: `Sum`, Period: `1 Minute`).
   - Uncheck `m1`, `m2`, `m3` visibility checkboxes if you only want the percentage line graphed.
   - Click **Add math** -> **Start with empty expression** -> enter:
     ```text
     (FILL(m1,0) + FILL(m2,0)) / m3 * 100
     ```
   - *(Why `FILL(..., 0)`? If ALB returns zero 5XX errors in a minute, `m1` or `m2` can be sparse; without `FILL`, Metric Math skips the datapoint instead of computing `0%`!)*
4. **Enable EC2 Detailed Monitoring (1-Minute Granularity)**:
   - Open **EC2** Console -> **Instances** -> check your target instance -> **Actions** -> **Monitor and troubleshoot** -> **Manage detailed monitoring** -> check **Enable** -> **Save**.

---

## 5. AWS CLI: Complete Implementation

Set your **`us-east-1`** shell context:

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
```

### Step 1: Discover Exact Dimensions Before Querying or Alarming

```bash
aws cloudwatch list-metrics \
  --namespace "AWS/ApplicationELB" \
  --metric-name "HealthyHostCount" \
  --region $AWS_REGION
```
- **What it does**: Lists all active metric definitions for `HealthyHostCount` so you copy exact `LoadBalancer` and `TargetGroup` dimension strings without guessing.
- **Expected output snippet**:
  ```json
  {
    "Metrics": [
      {
        "Namespace": "AWS/ApplicationELB",
        "MetricName": "HealthyHostCount",
        "Dimensions": [
          { "Name": "TargetGroup", "Value": "targetgroup/prod-web-tg/73e2d6bc24d8a067" },
          { "Name": "LoadBalancer", "Value": "app/prod-web-alb/50dc6c495c0c9188" }
        ]
      }
    ]
  }
  ```
- **Capture & reuse**: Extract `LB_DIM="app/prod-web-alb/50dc6c495c0c9188"` and `TG_DIM="targetgroup/prod-web-tg/73e2d6bc24d8a067"`.

### Step 2: Enable / Disable EC2 1-Minute Detailed Monitoring

```bash
INSTANCE_ID="<YOUR_INSTANCE_ID>"

# Enable 1-minute Detailed Monitoring
aws ec2 monitor-instances \
  --instance-ids "$INSTANCE_ID" \
  --region $AWS_REGION

# Confirm monitoring state = enabled
aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].Monitoring.State' \
  --output text --region $AWS_REGION
```
- **What it does**: Switches EC2 hypervisor sampling for `$INSTANCE_ID` from 300s (`basic`) to 60s (`detailed`).
- **Expected output**: `enabled` (or `pending` briefly during activation).

### Step 3: Publish Custom Metrics (`PutMetricData` Standard, Pre-Aggregated, and High-Resolution)

```bash
# 3A. Standard 60-second custom metric datapoint
aws cloudwatch put-metric-data \
  --namespace "Custom/OrderService" \
  --metric-name "OrdersProcessed" \
  --dimensions Service=Checkout,Environment=prod \
  --value 42 \
  --unit Count \
  --storage-resolution 60 \
  --region $AWS_REGION

# 3B. Pre-aggregated StatisticValues batch (reduces API request costs by aggregating client-side)
aws cloudwatch put-metric-data \
  --namespace "Custom/OrderService" \
  --metric-name "CheckoutLatency" \
  --dimensions Service=Checkout,Environment=prod \
  --statistic-values SampleCount=100,Sum=14500,Minimum=45,Maximum=890 \
  --unit Milliseconds \
  --storage-resolution 60 \
  --region $AWS_REGION

# 3C. High-Resolution 1-second metric (use ONLY for sub-minute critical tracking; higher cost!)
aws cloudwatch put-metric-data \
  --namespace "Custom/OrderService" \
  --metric-name "QueueBurstDepth" \
  --dimensions Queue=IngestQueue \
  --value 128 \
  --unit Count \
  --storage-resolution 1 \
  --region $AWS_REGION
```
- **Key parameters**:
  - `--namespace`: Logical grouping (`AWS/*` is reserved by AWS—always use your own prefix like `Custom/*`).
  - `--dimensions`: Comma-separated `Key=Value` pairs (keep low cardinality!).
  - `--storage-resolution`: `60` (standard 1-minute, default) or `1` (high-resolution 1-second, billed at higher tier & retained 3 hours at 1s).
  - `--statistic-values`: Sends `SampleCount`, `Sum`, `Minimum`, `Maximum` in 1 API call instead of 100 individual calls!

### Step 4: Publish Zero-Latency Custom Metrics via Embedded Metric Format (EMF)

```bash
EMF_LOG_GROUP="/aws/lambda/order-emf-processor"
EMF_STREAM="stream-$(date +%Y%m%d)"
NOW_MS=$(($(date +%s) * 1000))

aws logs create-log-group --log-group-name "$EMF_LOG_GROUP" --region $AWS_REGION
aws logs put-retention-policy --log-group-name "$EMF_LOG_GROUP" --retention-in-days 14 --region $AWS_REGION
aws logs create-log-stream --log-group-name "$EMF_LOG_GROUP" --log-stream-name "$EMF_STREAM" --region $AWS_REGION

cat <<EOF > emf-events.json
[
  {
    "timestamp": ${NOW_MS},
    "message": "{\"_aws\":{\"Timestamp\":${NOW_MS},\"CloudWatchMetrics\":[{\"Namespace\":\"Custom/OrderEMF\",\"Dimensions\":[[\"Operation\",\"Status\"]],\"Metrics\":[{\"Name\":\"OrderLatencyMs\",\"Unit\":\"Milliseconds\"},{\"Name\":\"OrderCount\",\"Unit\":\"Count\"}]}]},\"Operation\":\"CreateOrder\",\"Status\":\"Success\",\"OrderLatencyMs\":142.8,\"OrderCount\":1,\"OrderId\":\"ord-998811\",\"CustomerTier\":\"Gold\"}"
  }
]
EOF

aws logs put-log-events \
  --log-group-name "$EMF_LOG_GROUP" \
  --log-stream-name "$EMF_STREAM" \
  --log-events file://emf-events.json \
  --region $AWS_REGION
```
- **What it does**: Writes a structured JSON log carrying the reserved `_aws` EMF block. Notice how `OrderId` and `CustomerTier` are **NOT** listed in `Dimensions`—they remain searchable in CloudWatch Logs Insights without creating paid per-order custom metrics!
- **Python Lambda Equivalent (Zero Extra Dependencies)**:
  ```python
  import json, time

  def lambda_handler(event, context):
      emf_payload = {
          "_aws": {
              "Timestamp": int(time.time() * 1000),
              "CloudWatchMetrics": [{
                  "Namespace": "Custom/OrderEMF",
                  "Dimensions": [["Operation", "Status"]],
                  "Metrics": [
                      {"Name": "OrderLatencyMs", "Unit": "Milliseconds"},
                      {"Name": "OrderCount", "Unit": "Count"}
                  ]
              }]
          },
          "Operation": "CreateOrder",
          "Status": "Success",
          "OrderLatencyMs": 142.8,
          "OrderCount": 1,
          "RequestId": context.aws_request_id
      }
      print(json.dumps(emf_payload))  # Lambda stdout automatically ships EMF to CloudWatch Logs!
      return {"statusCode": 200}
  ```

### Step 5: Query Metrics Using `get-metric-data` (Including Metric Math)

```bash
START_TIME=$(date -u -d '30 minutes ago' +"%Y-%m-%dT%H:%M:%SZ" 2>/dev/null || python3 -c "import datetime; print((datetime.datetime.utcnow()-datetime.timedelta(minutes=30)).strftime('%Y-%m-%dT%H:%M:%SZ'))")
END_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

cat <<EOF > metric-query.json
[
  {
    "Id": "orders",
    "MetricStat": {
      "Metric": {
        "Namespace": "Custom/OrderService",
        "MetricName": "OrdersProcessed",
        "Dimensions": [
          {"Name": "Service", "Value": "Checkout"},
          {"Name": "Environment", "Value": "prod"}
        ]
      },
      "Period": 60,
      "Stat": "Sum"
    },
    "ReturnData": true
  }
]
EOF

aws cloudwatch get-metric-data \
  --metric-data-queries file://metric-query.json \
  --start-time "$START_TIME" \
  --end-time "$END_TIME" \
  --region $AWS_REGION
```
- **Why prefer `get-metric-data` over legacy `get-metric-statistics`**: `get-metric-data` supports up to **500 metrics in 1 API call**, supports **Metric Math expressions**, runs faster, and scales cleanly for dashboards and automation scripts.

### Step 6: Cleanup Temporary Test Resources

```bash
aws logs delete-log-group --log-group-name "$EMF_LOG_GROUP" --region $AWS_REGION
aws ec2 unmonitor-instances --instance-ids "$INSTANCE_ID" --region $AWS_REGION
rm -f emf-events.json metric-query.json
```
*(Note: CloudWatch Metrics datapoints themselves cannot be deleted manually; unused custom metrics disappear from `list-metrics` automatically after 14 days of inactivity and cease incurring monthly charges immediately once datapoints stop arriving.)*

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

CloudWatch Metrics has **no server instances to start or stop**, but metric collection follows strict producer-driven lifecycles:

1. **Creation (Implicit)**: Custom metrics and EMF metrics do not require pre-registration (`CreateMetric` does not exist). Sending the first valid datapoint via `PutMetricData` or EMF automatically materializes the metric in `us-east-1` within ~1–2 minutes (often `<10s` for high-resolution metrics).
2. **Enable / Disable Collection**:
   - **EC2 Detailed Monitoring**: Toggled dynamically via `aws ec2 monitor-instances` / `unmonitor-instances` without rebooting the EC2 instance.
   - **RDS Enhanced Monitoring**: Toggled dynamically via `aws rds modify-db-instance --monitoring-interval 60|0` (zero DB reboot).
   - **CWAgent Metrics**: Controlled by editing `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json` and restarting the systemd agent (`fetch-config -s`).
3. **Retention & Expiration (Immutable)**: Raw 1-second/1-minute datapoints automatically age out through CloudWatch's rollup tiers (`3h -> 15d -> 63d -> 455d`) and expire after **15 months (`455 days`)**. There is no manual delete API for metric datapoints—to stop paying `$0.30/metric/month`, stop publishing to that unique `Namespace + MetricName + Dimensions` tuple!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    SQS["Amazon SQS (Queue + DLQ)"] -->|"ApproximateAgeOfOldestMessage"| CWMetrics["CloudWatch Metrics (us-east-1)"]
    RDS["Amazon RDS (Primary + Replica)"] -->|"ReplicaLag / CPU / FreeableMemory"| CWMetrics
    Lambda["AWS Lambda (EMF stdout)"] -->|"Async JSON Log"| CWLogs["CloudWatch Logs"]
    CWLogs -->|"Auto-Extract Custom Metrics"| CWMetrics
    CWMetrics -->|"Target Tracking Scaling"| ASG["EC2 / ECS Auto Scaling"]
    CWMetrics -->|"Threshold Breach"| Alarms["CloudWatch Alarms -> SNS"]
```

### Integration 1: CloudWatch Metrics -> EC2 / ECS Auto Scaling (`Target Tracking`)
- **Source -> Destination**: `AWS/EC2` / `AWS/ApplicationELB` (`RequestCountPerTarget`) / `AWS/SQS` (`ApproximateNumberOfMessagesVisible`) -> [EC2 Auto Scaling](../03-Compute/ec2-auto-scaling.md) or ECS Service Auto Scaling.
- **Purpose**: Automatically scale compute out when demand rises (`CPU > 70%` or `ALBRequestCountPerTarget > 500`) and scale in during off-peak troughs (`District M1 A03` & `WSC2024 Day 2 D2` `Tasks >= 2`).
- **IAM & Configuration**: Auto Scaling uses service-linked role `AWSServiceRoleForAutoScaling` / `AWSServiceRoleForApplicationAutoScaling` to read CloudWatch metrics and create internal target-tracking alarms automatically.
- **CLI Example (Target Tracking on ALB `RequestCountPerTarget`)**:
  ```bash
  aws application-autoscaling put-scaling-policy \
    --service-namespace ecs \
    --scalable-dimension ecs:service:DesiredCount \
    --resource-id service/prod-ecs-cluster/prod-web-service \
    --policy-name ecs-alb-req-tracking \
    --policy-type TargetTrackingScaling \
    --target-tracking-scaling-policy-configuration '{
      "TargetValue": 500.0,
      "PredefinedMetricSpecification": {
        "PredefinedMetricType": "ALBRequestCountPerTarget",
        "ResourceLabel": "app/prod-web-alb/50dc6c495c0c9188/targetgroup/prod-web-tg/73e2d6bc24d8a067"
      },
      "ScaleInCooldown": 300,
      "ScaleOutCooldown": 60
    }' --region us-east-1
  ```

### Integration 2: Amazon SQS + AWS Lambda -> CloudWatch Metrics (`State M1 S1-04`)
- **Source -> Destination**: [Amazon SQS](../08-Application-Integration/amazon-sqs.md) -> CloudWatch Metrics (`AWS/SQS`).
- **Purpose**: When Lambda uses `--reserved-concurrent-executions 5` (`State M1 S1-04`), traffic bursts queue safely in SQS. Monitoring **`ApproximateAgeOfOldestMessage`** detects when queue backlog processing falls behind SLA, while monitoring **`ApproximateNumberOfMessagesVisible`** on the **DLQ** catches permanent failures immediately.
- **Troubleshooting**: If `ApproximateAgeOfOldestMessage` returns `0` even with messages inside SQS, check whether messages are sitting in flight (`ApproximateNumberOfMessagesNotVisible`) or check SQS visibility timeout (`>= 6x` Lambda timeout).

### Integration 3: AWS Lambda / ECS -> Embedded Metric Format (EMF) -> CloudWatch Metrics (`District M2 B17`)
- **Source -> Destination**: Application stdout (`Lambda` / `ECS` / `CWAgent`) -> CloudWatch Logs -> CloudWatch Metrics.
- **Purpose**: Extract custom latency/error/KPI metrics at massive scale without burning Lambda execution duration on synchronous `PutMetricData` HTTP calls, while keeping rich `OrderId`/`UserId` context in CloudWatch Logs Insights.

---

## 8. Security and Encryption

- **Encryption in Transit**: All metric ingestion (`PutMetricData`) and retrieval (`GetMetricData`, `GetMetricStatistics`) endpoints enforce **TLS 1.2+** (`https://monitoring.us-east-1.amazonaws.com`).
- **Encryption at Rest**: CloudWatch Metrics time-series data is encrypted at rest by AWS automatically using AWS-managed encryption. When emitting metrics via **EMF**, encrypt the underlying CloudWatch Log Group with an **AWS KMS CMK** so sensitive JSON context fields (`CustomerName`, `ErrorPayload`) remain CMK-encrypted at rest.
- **VPC Endpoint Isolation**: Provision an **Interface VPC Endpoint** for `com.amazonaws.us-east-1.monitoring` (`PrivateDnsEnabled=true`) in private subnets so EC2/ECS custom metric emitters never cross the public internet.
- **IAM Namespace Scoping**: Prevent lateral metric pollution across teams by scoping `cloudwatch:PutMetricData` with IAM condition key `cloudwatch:namespace`:
  ```json
  {
    "Effect": "Allow",
    "Action": "cloudwatch:PutMetricData",
    "Resource": "*",
    "Condition": {
      "StringEquals": {
        "cloudwatch:namespace": "Custom/OrderService"
      }
    }
  }
  ```
- **Metric Streams (Kinesis Firehose)**: If exporting CloudWatch Metrics to S3/Splunk/Datadog via CloudWatch Metric Streams, enforce Firehose S3 SSE-KMS encryption and IAM role `sts:ExternalId` / least privilege.

### Security Checklist
- **[Mandatory]** Enforce TLS `1.2+` over HTTPS `443` for all `PutMetricData` and `CWAgent` endpoints.
- **[Mandatory]** Scope `cloudwatch:PutMetricData` IAM permissions using `"Condition": {"StringEquals": {"cloudwatch:namespace": "..."}}` rather than unrestricted wildcard namespaces where custom roles are editable.
- **[Mandatory]** Never embed PII, passwords, API keys, or credit card numbers inside Metric **Names** or **Dimension Values** (dimensions are plaintext metadata across billing/console listings).
- **[Recommended]** Route private-subnet `PutMetricData` traffic through the `com.amazonaws.us-east-1.monitoring` Interface VPC Endpoint.
- **[Recommended]** Encrypt EMF-backing CloudWatch Log Groups with a KMS CMK and apply Data Protection PII masking policies.
- **[Optional]** Use CloudWatch Metric Streams with SSE-KMS encrypted Kinesis Data Firehose for centralized multi-account lakehouse archiving.
- **[Competition-Specific]** Verify `LabRole` / `HengHaTeamRole` permissions before creating custom namespaces; keep dimension cardinality strictly bounded so custom metrics do not ruin WSC2024's `[CR]` cost ratio (`0.2 <= [CR] <= 1.0`).

---

## 9. Monitoring

Monitor metric ingestion reliability and API quota headroom using these indicators:
- **CloudWatch Usage Metrics (`Namespace: AWS/Usage`, Region: `us-east-1`)**:
  - `CallCount` where `Type=API`, `Service=CloudWatch`, `Resource=PutMetricData` / `GetMetricData` — warns before hitting account rate limits (e.g., `PutMetricData` default quota `500 TPS` or `GetMetricData` `50 TPS`).
- **EMF Ingestion Verification (`Namespace: AWS/Logs`)**:
  - Check `IncomingLogEvents` on your EMF Log Group; if log events arrive without generating metrics in `Custom/OrderEMF`, validate the JSON `_aws` block schema (`Timestamp` in **milliseconds**, not seconds!).
- **CloudTrail Auditing**: Capture `PutMetricData`? *(Note: `PutMetricData` is a high-volume data-plane call NOT logged by CloudTrail by default, whereas `PutMetricAlarm`, `PutDashboard`, and `MonitorInstances` ARE logged in CloudTrail!)*

---

## 10. Verification

### Console Checks
1. Open **CloudWatch -> Metrics -> All metrics** in `us-east-1`.
2. Confirm your custom namespace (`Custom/OrderService` and `Custom/OrderEMF`) appears under **Custom namespaces**.
3. Click into the metric and verify the **exact Dimension columns**, latest timestamp (`UTC`), and expected unit (`Count`, `Milliseconds`, `Percent`).

### CLI Verification Commands
```bash
# 1. Verify exact metric & dimensions emitted
aws cloudwatch list-metrics \
  --namespace "Custom/OrderEMF" \
  --region us-east-1 --output json

# 2. Fetch actual metric datapoints over last 15 minutes
aws cloudwatch get-metric-statistics \
  --namespace "Custom/OrderService" \
  --metric-name "OrdersProcessed" \
  --dimensions Name=Service,Value=Checkout Name=Environment,Value=prod \
  --start-time "$(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 \
  --statistics Sum \
  --region us-east-1
```
- **Expected Output**: `Datapoints` array contains non-empty objects with `"Sum": 42.0` and `"Unit": "Count"`.
- **Failure Indicator**: `"Datapoints": []` almost always indicates a **Dimension mismatch**, wrong `--region`, or missing `--period` alignment.

---

## 11. Troubleshooting

### Issue 1: `get-metric-statistics` or Alarm Returns Empty Datapoints (`INSUFFICIENT_DATA`) Even Though Metric Exists
- **Symptom**: Console displays `disk_used_percent` or `HealthyHostCount`, yet CLI `get-metric-statistics` returns `"Datapoints": []` and your alarm stays `INSUFFICIENT_DATA`.
- **Diagnosis**: CloudWatch Dimensions were partially specified or misordered in name/value.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch list-metrics --namespace "CWAgent" --metric-name "disk_used_percent" --region us-east-1
  ```
- **Root Cause**: `list-metrics` reveals 4 dimensions (`InstanceId`, `device`, `fstype`, `path`), whereas your query/alarm passed only `InstanceId`. CloudWatch **never aggregates across unspecified dimensions**.
- **Fix**: Copy **every single** `Name` and `Value` pair returned by `list-metrics` into `--dimensions` (or configure `aggregation_dimensions` in CWAgent config to aggregate down to `[["InstanceId"]]` before sending!).
- **Verification**: Re-running `get-metric-statistics` immediately returns populated `Datapoints`.

### Issue 2: EMF JSON Logs Appear in CloudWatch Logs, But Zero Custom Metrics Are Created
- **Symptom**: You see your JSON log line in `/aws/lambda/order-emf-processor`, yet `Custom/OrderEMF` never appears under Metrics.
- **Diagnosis**: Invalid `_aws` EMF schema structure or stale timestamp.
- **Diagnostic Commands**:
  ```bash
  aws logs filter-log-events --log-group-name "/aws/lambda/order-emf-processor" --limit 5 --region us-east-1
  ```
- **Root Cause**: Common EMF bugs: (1) `Timestamp` provided in **10-digit seconds** instead of **13-digit milliseconds** (`> 2 weeks` old in 1970 epoch is silently dropped!); (2) Metric value emitted as a JSON **string** (`"142.8"`) instead of a JSON **number** (`142.8`); (3) Dimension name listed in `_aws.CloudWatchMetrics[0].Dimensions` missing from root JSON keys; or (4) Log Group class set to **`Infrequent Access`** (Infrequent Access does NOT support EMF metric extraction!).
- **Fix**: Ensure Log Group class is `STANDARD`, `Timestamp` is 13-digit epoch milliseconds (`int(time.time() * 1000)`), metric fields are numeric JSON values, and every declared dimension exists at the JSON root.
- **Verification**: `aws cloudwatch list-metrics --namespace "Custom/OrderEMF" --region us-east-1` lists the metric within ~1 minute.

### Issue 3: `PutMetricData` Fails with `InvalidParameterValue: Timestamp must not be older than 2 weeks`
- **Symptom**: Custom batch script throws `InvalidParameterValue` when backfilling historical datapoints.
- **Diagnosis**: CloudWatch rejects timestamps older than 14 days or more than 2 hours in the future, OR EC2 host clock drifted (`chronyd` stopped).
- **Diagnostic Commands**:
  ```bash
  date -u
  chronyc tracking
  ```
- **Root Cause**: Unsynchronized system clock or attempting to backfill logs older than 14 days into CloudWatch Metrics.
- **Fix**: Restart `chronyd` (`sudo systemctl restart chronyd`) on EC2 hosts and filter out metrics older than 14 days before calling `PutMetricData`.
- **Verification**: `put-metric-data` returns HTTP 200 with exit code `0`.

### Issue 4: Sudden Monthly Billing Spike Under `CloudWatch - Custom Metrics`
- **Symptom**: AWS Cost Explorer shows hundreds of dollars under `CW:MetricMonitorUsage` (`us-east-1`).
- **Diagnosis**: High-cardinality metric explosion (e.g., `RequestId`, `UserId`, or container `TaskId` placed inside `Dimensions`).
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch list-metrics --namespace "Custom/OrderService" --region us-east-1 | grep -c "MetricName"
  ```
- **Root Cause**: Each unique `Namespace + MetricName + Dimensions` tuple created in a month costs `$0.30/month` (even if emitted only once!). `10,000` user IDs = `$3,000/month`!
- **Fix**: Immediately remove high-cardinality keys (`UserId`, `IP`, `OrderId`, `PodName`) from `Dimensions`. Move them into regular JSON fields inside **EMF Logs** (searchable via Logs Insights without spawning custom metrics!).
- **Verification**: Unique metric count from `list-metrics` stabilizes after 14 days as stale dimension tuples expire.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **AWS Native Metrics** (`AWS/EC2` 5-min, `ALB`, `RDS`, `SQS`, `Lambda`): **`$0.00`** base metric charge.
- **Custom Metrics (`CWAgent`, `PutMetricData`, `EMF`)**: First 10 free; then **`$0.30 / metric / month`** (for first 10,000 metrics).
- **EC2 Detailed Monitoring (1-min)**: `7` default metrics × `$0.30` = **`$2.10 / instance / month`** (prorated hourly).
- **API Requests**:
  - `PutMetricData`: `$0.01 per 1,000 requests` (bundle up to `1,000` metrics or use `--statistic-values` / EMF to avoid API charges!).
  - `GetMetricData`: `$0.01 per 1,000 metrics requested` (`GetMetricWidgetImage` `$0.02/1,000`).
- **High-Resolution Metrics (`1s`)**: Same per-metric fee, plus alarm evaluation at `10s`/`30s` costs `$0.30/alarm/mo` vs `$0.10/alarm/mo` for standard `60s`.

### Cost Optimization Best Practices
1. **Use EMF instead of `PutMetricData`** for Lambda/container workloads—eliminates `PutMetricData` API call fees while embedding free searchable debug context.
2. **Pre-aggregate with `--statistic-values`** (`SampleCount`, `Sum`, `Min`, `Max`) on batch workers instead of sending 1 HTTP call per event.
3. **Never put unbounded IDs in `Dimensions`** (`UserId`, `ContainerId`, `InstanceId` on ephemeral spot/Fargate tasks without cleanup). In CWAgent, collapse `disk_used_percent` dimensions with `aggregation_dimensions` when per-partition breakdown isn't needed.
4. **Use EC2 Basic 5-min monitoring** on steady-state dev/non-critical nodes; reserve 1-min Detailed Monitoring for production ASGs requiring fast scale-out.

### Safe Cleanup
```bash
# Disable paid EC2 Detailed Monitoring when no longer needed
aws ec2 unmonitor-instances --instance-ids "<INSTANCE_ID>" --region us-east-1

# Stop emitting custom/EMF metrics (custom metrics stop billing automatically once stopped)
# Delete EMF Log Groups if created for testing
aws logs delete-log-group --log-group-name "/aws/lambda/order-emf-processor" --region us-east-1
```

---

## 13. Competition Quick Notes

- **Basic vs Detailed (`EC2`)**: Default EC2 = **`5 minutes` (`300s`, free)**; Detailed = **`1 minute` (`60s`, paid `monitor-instances`)**. ALB, RDS, SQS, and Lambda emit `1-minute` metrics **for free**!
- **Dimensions Exact-Match Rule**: CloudWatch NEVER aggregates across missing dimensions! Run `aws cloudwatch list-metrics` and copy the **exact** `Dimensions` list (especially for `CWAgent` `disk_used_percent` and `AWS/ApplicationELB` `HealthyHostCount`).
- **EMF (`District M2 B17` / `State M1 S1-17`)**: Output `_aws` JSON to stdout on `STANDARD` Log Groups—CloudWatch automatically extracts custom metrics asynchronously while leaving high-cardinality fields (`OrderId`, `RequestId`) queryable in Logs Insights!
- **SQS + RDS Critical Competition Metrics**:
  - `AWS/SQS`: **`ApproximateAgeOfOldestMessage`** (stalled worker detection per `State M1 S1-04`) + DLQ `ApproximateNumberOfMessagesVisible`.
  - `AWS/RDS`: **`ReplicaLag`** (Read Replica health per `District M2 B09` / `State M1 S1-09`), `FreeStorageSpace`, `DatabaseConnections`.
  - `AWS/ApplicationELB`: **`HTTPCode_ELB_5XX_Count`**, `HTTPCode_Target_5XX_Count`, `TargetResponseTime` (`District M2 B06` / `State M1 S1-06`).
- **Rapid CLI One-Liners**:
  ```bash
  aws cloudwatch list-metrics --namespace "AWS/SQS" --region us-east-1 --output table
  aws cloudwatch list-metrics --namespace "CWAgent" --region us-east-1
  aws ec2 monitor-instances --instance-ids <INSTANCE_ID> --region us-east-1
  ```

---

## 14. Official References

- [Using Amazon CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
- [Publish Custom Metrics (`PutMetricData`)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)
- [CloudWatch Embedded Metric Format (EMF) Specification](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format_Specification.html)
- [Using Metric Math in CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html)
- [Enable or Disable Detailed Monitoring for EC2 Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-cloudwatch-new.html)
- [AWS Services That Publish CloudWatch Metrics (Namespaces & Dimensions)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/aws-services-cloudwatch-metrics.html)
