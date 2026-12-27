# Amazon CloudWatch

## 1. Introduction

**Amazon CloudWatch** is AWS's native, unified observability and monitoring telemetry hub that collects, correlates, visualizes, and acts upon operational data across AWS compute, networking, storage, databases, containers, serverless functions, and on-premises servers. Rather than deploying separate third-party agents and databases for metrics, log aggregation, synthetic probing, and alerting, CloudWatch unifies five core telemetry capabilities under one regional control plane:

1. **CloudWatch Metrics**: Time-series numerical measurements (`CPUUtilization`, `HTTPCode_ELB_5XX_Count`, custom KPIs, Embedded Metric Format).
2. **CloudWatch Logs**: Centralized log ingestion, retention lifecycle management, **Logs Insights** SQL-like analytics, Metric Filters, Live Tail, and real-time Subscription Filters (`Lambda`, `Kinesis`).
3. **CloudWatch Alarms**: Metric and Composite threshold/anomaly evaluators triggering **Amazon SNS**, Auto Scaling, or EC2 recovery actions.
4. **CloudWatch Dashboards & Synthetics Canaries**: Single-pane-of-glass operational boards plus headless Chromium synthetic journeys capturing screenshots, HAR files, and X-Ray trace links.
5. **Container Insights, Lambda Insights & ServiceLens**: Deep telemetry for **Amazon ECS**, **Amazon EKS**, **AWS Lambda**, and correlated **AWS X-Ray** distributed trace maps.

### Observability vs. Traditional Monitoring (`District M1 A13`)
A critical architectural distinction tested in **IndiaSkills 2025 District Module 1 (`A13`)** is **Observability vs. Traditional Monitoring**:
- **Traditional Monitoring** tracks predefined, known thresholds (for example, *"Is CPU > 80%?"* or *"Are ALB 5XX errors >= 5?"*). It excels at alerting operators *when* something known breaks.
- **Observability** combines **Metrics** (*what* degraded), **Structured Logs / EMF** (*why* it failed at the request/payload level), and **Distributed Traces via AWS X-Ray** (*where* across API Gateway -> Lambda -> ECS -> DynamoDB -> RDS the bottleneck occurred). Observability enables engineers to diagnose **unknown, emergent failure modes** in distributed microservices without deploying new debug code.

### Shared Responsibility Model for OS Metrics (Hypervisor vs. Guest OS)
A classic cloud engineering trap is assuming Amazon EC2 emits **Memory (`RAM`)** and **Disk Space (`/` utilization)** metrics automatically:
- **AWS Hypervisor Responsibility (Default Native Metrics)**: The Nitro/Xen hypervisor sees physical CPU time, network packets (`NetworkIn`/`NetworkOut`), EBS block operations, and host reachability (`StatusCheckFailed`). These require zero OS access.
- **Customer Guest OS Responsibility (Unified CloudWatch Agent)**: AWS **cannot** read inside your Linux/Windows kernel page tables (distinguishing active process RAM vs. Linux filesystem page cache) or filesystem inode tables (`df -h`). Collecting `mem_used_percent`, `disk_used_percent`, swap usage, and OS/application files (`/var/log/messages`, `/var/log/secure`, Nginx/Apache logs) requires installing the **Unified CloudWatch Agent (`CWAgent`)** inside the guest OS with an IAM Instance Profile.

### Real-World & Competition Use Cases
- **WSC2024 TP53 Day 2 (`D2` Marking Scheme)**: Enable **ECS Container Insights (`1.00` mark)**, **ECS Task Definition `awslogs` logging (`0.50` mark)**, **VPC Flow Logs (`1.00` mark)**, and **CloudWatch Alarms (`1.00` mark)** in `us-east-1`—accounting for `3.50` out of `7.00` `D2` marks.
- **WSC2024 TP53 Day 3 (`Security Chaos Quest`)**: Rapidly instrument a legacy EC2 web app with VPC Flow Logs, Unified CloudWatch Agent OS + web logs, HTTP `5XX` Log Metric Filters, and `StatusCheckFailed` availability alarms.
- **Production Incident Triage (`District M2 B06` / `B17` / `B27`)**: Route ALB `5XX` alerts with embedded Dashboard & Runbook URLs to SNS/ChatOps, stream logs via Subscription Filter to Lambda for near real-time KPIs, and run Synthetics Canaries to catch intermittent login/checkout failures.

### Advantages & Disadvantages
- **Advantages**: Zero infrastructure provisioning or patching; native 1-click integration with 70+ AWS services; tight IAM/KMS security; scales automatically from 1 EC2 to 10,000 containers; unified alerting into Auto Scaling, SNS, and EventBridge.
- **Disadvantages**: Per-metric and per-GB log ingestion costs escalate rapidly if high-cardinality dimensions or `Never expire` log retention are left unchecked; cross-region/multi-cloud aggregation is less flexible than Prometheus + Grafana if running multi-cloud Kubernetes.

### When to Use vs. When NOT to Use
- **Use Amazon CloudWatch** for all AWS-native infrastructure telemetry, ECS/EKS Container Insights, Lambda logging/metrics, operational threshold alerting, and synthetic endpoint probing.
- **Do NOT use CloudWatch Logs alone** as a replacement for **AWS CloudTrail** (CloudTrail is the authoritative governance audit trail of AWS API calls), nor for **terabyte-scale long-term SQL analytics** (export/stream cold logs to **Amazon S3** + **Amazon Athena**), nor for multi-cloud PromQL standardization (use **Amazon Managed Service for Prometheus** + **Amazon Managed Grafana**).

---

## 2. Architecture

Amazon CloudWatch operates as a **regional, multi-AZ, serverless telemetry plane** (`us-east-1`). Telemetry enters via three ingestion paths—AWS Service Hypervisor/Control Planes, In-Guest Agents/Applications (`CWAgent` / SDK / EMF), and Synthetic Probes—flows into separate time-series Metric stores and Log Group storage shards, and feeds continuous evaluation and visualization engines.

```mermaid
flowchart LR
    subgraph Sources["Telemetry Producers (us-east-1)"]
        AWS["AWS Services (ALB, RDS, SQS, Lambda, ECS)"]
        EC2["EC2 Guest OS + Unified CW Agent"]
        Custom["Apps / Lambda (PutMetricData / EMF)"]
        Canary["Synthetics Canaries (Chromium)"]
    end

    subgraph Ingestion["CloudWatch Ingestion & Storage Plane"]
        MetricsDB["CloudWatch Metrics Time-Series Store"]
        LogsDB["CloudWatch Logs (Log Groups -> Streams, KMS)"]
    end

    subgraph Intelligence["Evaluation, Query & Correlation"]
        Alarms["Alarms Engine (Metric & Composite)"]
        Insights["Logs Insights / Metric Filters / Subscriptions"]
        Dash["Dashboards & Container Insights"]
        ServiceLens["ServiceLens + AWS X-Ray Traces"]
    end

    subgraph Actions["Automated Actions & Destinations"]
        SNS["Amazon SNS -> Email / Slack / PagerDuty"]
        ASG["Auto Scaling / EC2 Recovery"]
        LambdaSub["Lambda KPI Aggregator / Firehose -> S3"]
    end

    AWS -->|"Native Metrics (1m/5m)"| MetricsDB
    AWS -->|"awslogs / VPC Flow Logs / RDS Logs"| LogsDB
    EC2 -->|"CWAgent (CWAgent Namespace)"| MetricsDB
    EC2 -->|"OS & App Log Files"| LogsDB
    Custom -->|"EMF JSON Logs (Async)"| LogsDB
    Custom -->|"PutMetricData API"| MetricsDB
    LogsDB -->|"Auto-Extract EMF & Metric Filters"| MetricsDB
    Canary -->|"SuccessPercent / Latency + S3 HAR"| MetricsDB

    MetricsDB --> Alarms
    MetricsDB --> Dash
    LogsDB --> Insights
    MetricsDB & LogsDB --- ServiceLens

    Alarms -->|"ALARM State"| SNS
    Alarms -->|"Scale / Recover"| ASG
    Insights -->|"Subscription Filter (gzip JSON)"| LambdaSub
```

### Internal Data Flow & Dependencies
1. **Metric Path**: AWS services push telemetry asynchronously into `AWS/<Service>` namespaces (`us-east-1`). Custom workloads push either synchronously via `PutMetricData` (`monitoring.us-east-1.amazonaws.com`) or asynchronously via **Embedded Metric Format (EMF)** JSON written to `stdout`/CloudWatch Logs (`logs.us-east-1.amazonaws.com`).
2. **Log Path**: Log streams inside a **Log Group** store immutable timestamped events. Metric Filters scan incoming events in real time to increment numeric metrics, while Subscription Filters deliver gzip-compressed event batches to **AWS Lambda**, **Kinesis Data Streams**, or **Kinesis Data Firehose** in `<2` seconds.
3. **Evaluation & Action Path**: Alarms query Metrics every `10s`–`60s` (`1` minute standard; `10s`/`30s` high-resolution) across `M out of N` evaluation periods and transition among `OK`, `ALARM`, and `INSUFFICIENT_DATA`, dispatching state-change payloads to SNS or Auto Scaling.
4. **Network Dependency**: Private-subnet EC2 instances and ECS tasks require either a **NAT Gateway** OR **VPC Interface Endpoints** (`com.amazonaws.us-east-1.monitoring` and `com.amazonaws.us-east-1.logs`) to reach CloudWatch APIs over HTTPS `443`.

---

## 3. Prerequisites

1. **AWS Account & Role Context**:
   - Use **`LabRole`** (IndiaSkills) or **`HengHaTeamRole`** (WSC2024 TP53) when operating in sandboxed accounts. Inspect attached IAM policies before provisioning custom roles.
   - For EC2/ECS workloads, attach `CloudWatchAgentServerPolicy` (EC2 instance profile like `game-ec2-profile`) or `AmazonECSTaskExecutionRolePolicy` (`game-ecs-execution-role` for `logs:CreateLogStream`, `logs:PutLogEvents`).
2. **Default Region**: Strictly **`us-east-1` (`N. Virginia`)**. CloudWatch Metrics, Logs, and Alarms are **strictly regional**—metrics emitted in `us-east-1` do not appear in `us-west-2` unless Cross-Account/Cross-Region Observability is explicitly configured.
3. **IAM Permissions Required**:
   - `cloudwatch:PutMetricData`, `cloudwatch:GetMetricData`, `cloudwatch:ListMetrics`, `cloudwatch:PutMetricAlarm`, `cloudwatch:PutDashboard`
   - `logs:CreateLogGroup`, `logs:PutRetentionPolicy`, `logs:AssociateKmsKey`, `logs:PutMetricFilter`, `logs:PutSubscriptionFilter`, `logs:StartQuery`
   - `ecs:UpdateClusterSettings` (for Container Insights), `ec2:MonitorInstances` (for Detailed Monitoring), `sns:CreateTopic` (for alert delivery).
4. **Local Tools**:
   - **AWS CLI v2** (`aws --version >= 2.15`) configured with `--region us-east-1`.
   - `jq` (optional, for parsing JSON metric outputs locally).

---

## 4. AWS Console: Complete Implementation

### Task A: Explore & Configure Core CloudWatch Telemetry in `us-east-1`

1. Sign in to the AWS Management Console and verify the top-right region selector is set to **`US East (N. Virginia) us-east-1`**.
2. In the top search bar, type **`CloudWatch`** and click **CloudWatch**.
3. **Configure Baseline Retention & Inspect Log Groups**:
   - In the left navigation pane, expand **Logs** -> click **Log groups**.
   - Click **Create log group**:
     - **Log group name**: `/app/prod/platform` (structured hierarchical path makes IAM scoping and prefix querying clean).
     - **Retention setting**: Change from default *Never expire* to **`30 days (1 month)`** *(prevents unbounded storage cost growth)*.
     - **Log class**: Choose **`Standard`** (required if you need Live Tail, Metric Filters, or Subscription Filters; choose **`Infrequent Access`** only for cold VPC Flow Logs/ad-hoc queries at ~50% lower ingest cost).
     - **KMS key ARN**: Optional Customer-Managed Key (`arn:aws:kms:us-east-1:<ACCOUNT_ID>:key/<KEY_ID>`) whose policy allows `logs.us-east-1.amazonaws.com`.
     - Click **Create**.
4. **Inspect Service Metrics & Dimensions**:
   - In the left pane, expand **Metrics** -> click **All metrics**.
   - Browse namespaces (`EC2`, `ApplicationELB`, `RDS`, `SQS`, `CWAgent`, `ECS/ContainerInsights`).
   - Click **EC2** -> **Per-Instance Metrics**, select a metric such as `CPUUtilization`, and open the **Graphed metrics** tab to inspect `Statistic` (`Average`), `Period` (`5 Minutes` for Basic vs `1 Minute` for Detailed), and exact `Dimensions` (`InstanceId`).
5. **Enable ECS Container Insights (`WSC2024 Day 2 D2` — `1.00` Mark)**:
   - Either navigate to **Amazon ECS -> Clusters -> Create cluster** (expand **Monitoring** -> check **Use Container Insights**), OR click **Update cluster** on an existing cluster -> toggle **Monitoring** to **Container Insights** (or **Container Insights with enhanced observability**).
   - Return to **CloudWatch -> Insights -> Container Insights** to confirm `ECS/ContainerInsights` cluster, service, and task CPU/Memory metrics populate.
6. **Verify Global CloudWatch Settings (Cross-Account / Telemetry Config)**:
   - In the CloudWatch left pane, scroll to the bottom and click **Settings** -> **Traces** / **Observability access manager** (optional multi-account telemetry sharing) and review **Billing & Cost** metric alarms if permitted by your account role.

---

## 5. AWS CLI: Complete Implementation

Set your shell context once for all CloudWatch commands in **`us-east-1`**:

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
echo "Region=$AWS_REGION Account=$ACCOUNT_ID"
```

### Step 1: Discover Active Telemetry Namespaces and Metrics

```bash
aws cloudwatch list-metrics \
  --namespace "AWS/EC2" \
  --metric-name "CPUUtilization" \
  --region $AWS_REGION \
  --output table
```
- **What it does**: Queries all `AWS/EC2` `CPUUtilization` metric dimension combinations currently active (emitted within the past 2 weeks) in `us-east-1`.
- **Key parameters**: `--namespace` filters the AWS service namespace; `--metric-name` narrows to one metric; `--region us-east-1` enforces regional scope.
- **Expected output**:
  ```text
  ---------------------------------------------
  |                ListMetrics                |
  +-------------------+-----------------------+
  |    MetricName     |       Namespace       |
  +-------------------+-----------------------+
  |  CPUUtilization   |  AWS/EC2              |
  +-------------------+-----------------------+
  ```

### Step 2: Create a Hardened Log Group with Mandatory Retention Policy

```bash
LOG_GROUP="/app/prod/platform"

aws logs create-log-group \
  --log-group-name "$LOG_GROUP" \
  --log-group-class STANDARD \
  --tags env=production,owner=platform-team \
  --region $AWS_REGION

aws logs put-retention-policy \
  --log-group-name "$LOG_GROUP" \
  --retention-in-days 30 \
  --region $AWS_REGION
```
- **What it does**: Creates a `STANDARD` Log Group tagged for cost attribution and sets an automatic 30-day TTL expiration policy (preventing the default `Never expire` cost trap).
- **Capture & reuse**: Save `$LOG_GROUP` (`/app/prod/platform`) for Metric Filters, Subscription Filters, and ECS/EC2 agent targets.

### Step 3: Enable ECS Container Insights (`WSC2024 Day 2 D2`) & EC2 Detailed Monitoring

```bash
CLUSTER_NAME="prod-ecs-cluster"

# Enable Container Insights on an existing ECS cluster
aws ecs update-cluster-settings \
  --cluster "$CLUSTER_NAME" \
  --settings name=containerInsights,value=enabled \
  --region $AWS_REGION

# Enable 1-minute Detailed Monitoring on a critical EC2 instance
EC2_ID="<INSTANCE_ID>"
aws ec2 monitor-instances \
  --instance-ids "$EC2_ID" \
  --region $AWS_REGION
```
- **What it does**: Activates `ECS/ContainerInsights` metrics (`CpuUtilized`, `MemoryUtilized`, `RunningTaskCount`) on the ECS cluster and switches EC2 hypervisor telemetry from free `5-minute` intervals to `1-minute` intervals.
- **Expected output snippet**:
  ```json
  {
    "cluster": {
      "clusterName": "prod-ecs-cluster",
      "settings": [
        { "name": "containerInsights", "value": "enabled" }
      ]
    }
  }
  ```

### Step 4: Publish a Custom Business KPI Metric & Create an SNS-Backed Alarm

```bash
SNS_TOPIC_ARN=$(aws sns create-topic \
  --name "cw-platform-alerts" \
  --region $AWS_REGION \
  --query 'TopicArn' --output text)

# Publish a sample custom metric datapoint
aws cloudwatch put-metric-data \
  --namespace "Custom/Platform" \
  --metric-name "FailedCheckouts" \
  --dimensions Service=CheckoutAPI,Environment=prod \
  --value 1 \
  --unit Count \
  --region $AWS_REGION

# Create an actionable CloudWatch Alarm referencing Runbook & Dashboard URLs
ALARM_NAME="Prod-FailedCheckouts-High"
aws cloudwatch put-metric-alarm \
  --alarm-name "$ALARM_NAME" \
  --alarm-description "CRITICAL: Checkout failures >= 5 in 1m. Runbook: https://wiki.example.com/runbooks/checkout | Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Platform-Overview" \
  --namespace "Custom/Platform" \
  --metric-name "FailedCheckouts" \
  --dimensions Name=Service,Value=CheckoutAPI Name=Environment,Value=prod \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_TOPIC_ARN" \
  --ok-actions "$SNS_TOPIC_ARN" \
  --region $AWS_REGION
```
- **Capture & reuse**: `$SNS_TOPIC_ARN` and `$ALARM_NAME`. Notice how `--dimensions` uses the exact same `Service` + `Environment` pair published by `put-metric-data`.

### Step 5: Verify Telemetry & Safely Clean Up Test Resources

```bash
aws logs describe-log-groups --log-group-name-prefix "$LOG_GROUP" --region $AWS_REGION --output table
aws cloudwatch describe-alarms --alarm-names "$ALARM_NAME" --region $AWS_REGION --query "MetricAlarms[0].{Name:AlarmName,State:StateValue}"

# Cleanup test artifacts
aws cloudwatch delete-alarms --alarm-names "$ALARM_NAME" --region $AWS_REGION
aws logs delete-log-group --log-group-name "$LOG_GROUP" --region $AWS_REGION
aws sns delete-topic --topic-arn "$SNS_TOPIC_ARN" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Amazon CloudWatch is a continuously running, AWS-managed serverless control plane.** You do not "start", "stop", or "reboot" CloudWatch itself; instead, you manage the **activation lifecycle of individual telemetry producers, features, and actions**:

| Component | Lifecycle Operations | Operational Behavior |
|---|---|---|
| **Core CloudWatch Plane** | Always active per AWS Region (`us-east-1`) | Multi-AZ ingestion and query APIs remain active continuously (`24x7`). |
| **EC2 Detailed Monitoring** | **Enable**: `aws ec2 monitor-instances` / **Disable**: `aws ec2 unmonitor-instances` | Toggles EC2 hypervisor sampling between `60s` (paid) and `300s` (free). |
| **Container Insights** | **Enable/Disable**: `aws ecs update-cluster-settings` (`enabled` / `disabled`) | Starts/stops cluster & task-level CPU, Memory, Network, and Storage telemetry collection. |
| **Unified CloudWatch Agent** | **Start / Stop / Restart**: `amazon-cloudwatch-agent-ctl -a start\|stop\|restart` | OS-level systemd service inside EC2; must be restarted (or `fetch-config -s`) after JSON config updates. |
| **CloudWatch Alarms Actions** | **Enable / Disable**: `enable-alarm-actions` / `disable-alarm-actions` | Silences SNS/ASG triggers cleanly during scheduled maintenance windows without deleting the alarm definition! |
| **Synthetics Canaries** | **Start / Stop**: `aws synthetics start-canary` / `stop-canary` | Transitions `READY -> STARTING -> RUNNING -> STOPPING -> STOPPED` to pause recurring headless Chromium charges. |
| **Log Groups** | **Create / Set Retention / Delete** | Log events expire automatically once older than `retentionInDays`; metrics expire per standard `15-month` retention policy. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    ALB["Application Load Balancer"] -->|"HTTPCode_ELB_5XX_Count"| CW["Amazon CloudWatch (us-east-1)"]
    ECS["ECS Fargate Service (Container Insights + awslogs)"] -->|"Task Logs & Container Metrics"| CW
    VPC["Amazon VPC Flow Logs"] -->|"ALL Traffic Logs"| CW
    RDS["Amazon RDS PostgreSQL"] -->|"postgresql + upgrade Logs + Metrics"| CW
    CW ---|"Correlated via Trace ID"| XRay["AWS X-Ray / ServiceLens"]
    CW -->|"Alarm State -> ALARM"| SNS["Amazon SNS -> Email / AWS Chatbot"]
```

### Integration 1: Amazon CloudWatch + Amazon ECS on Fargate (`WSC2024 Day 2 D2`)
- **Source -> Destination**: Amazon ECS (`prod-ecs-cluster`) -> CloudWatch (`ECS/ContainerInsights` + `/ecs/<task>` Log Group).
- **Purpose**: Collect container-level CPU/Memory utilization (`Container Insights`: `1.00` mark) and application stdout/stderr logs (`awslogs` log driver: `0.50` mark) without running sidecar agents.
- **IAM Permissions**: ECS Task Execution Role (`game-ecs-execution-role`) requires `logs:CreateLogStream`, `logs:PutLogEvents` (and `logs:CreateLogGroup` if `awslogs-create-group` is `"true"`).
- **Network / Ports**: Outbound HTTPS `443` from Fargate task ENI via NAT Gateway or `com.amazonaws.us-east-1.logs` VPC Interface Endpoint.
- **CLI Snippet**:
  ```bash
  aws ecs update-cluster-settings --cluster prod-ecs-cluster --settings name=containerInsights,value=enabled --region us-east-1
  ```
- **Troubleshooting**: If ECS tasks fail to start with `CannotPullContainerError` or `ResourceInitializationError: unable to pull secrets or registry auth... failed to initialize logging driver`, verify the Task Execution Role has `logs:CreateLogGroup`/`logs:PutLogEvents` AND the pre-created Log Group exists in `us-east-1`.

### Integration 2: Amazon CloudWatch + AWS X-Ray (ServiceLens Observability)
- **Source -> Destination**: [AWS X-Ray](./aws-x-ray.md) + CloudWatch Metrics/Logs -> **CloudWatch ServiceLens**.
- **Purpose**: Fulfill true **Observability (`District M1 A13`)** by linking high-latency CloudWatch metric spikes directly to exact X-Ray trace segments and correlated application JSON logs carrying the `X-Amzn-Trace-Id` / `xray_trace_id`.
- **Configuration**: Enable Active Tracing on API Gateway (`--tracing-enabled` — `WSC2024 Day 1 E1` & `Day 2 E2`), Lambda (`TracingConfig Mode=Active`), and Synthetics Canaries (`ActiveTracing: true`).
- **Verification**: Open **CloudWatch -> X-Ray traces -> Service map** (or **ServiceLens**) and click any red/amber node to jump directly to matching CloudWatch Log Insights entries for that trace ID.

### Integration 3: Amazon CloudWatch + VPC Flow Logs & RDS Logs (`WSC2024 Day 1 D1` & `Day 2 D2`)
- **Source -> Destination**: [VPC Flow Logs](../02-Networking/vpc-flow-logs.md) & [Amazon RDS](../05-Database/amazon-rds.md) -> CloudWatch Logs.
- **Purpose**: Diagnose network packet drops (`ACCEPT`/`REJECT`) and database engine slow queries/errors (`postgresql`, `upgrade`) without SSHing into database hosts.
- **CLI Snippet**:
  ```bash
  aws rds modify-db-instance \
    --db-instance-identifier day1-postgres \
    --cloudwatch-logs-export-configuration '{"EnableLogTypes":["postgresql","upgrade"]}' \
    --apply-immediately --region us-east-1
  ```

---

## 8. Security and Encryption

- **Encryption in Transit**: All CloudWatch ingestion and query APIs (`monitoring.us-east-1.amazonaws.com`, `logs.us-east-1.amazonaws.com`) enforce **TLS 1.2+** HTTPS (`443`) endpoints. Never send logs over plaintext HTTP.
- **Encryption at Rest**:
  - **CloudWatch Metrics**: Encrypted at rest automatically using AWS-managed encryption.
  - **CloudWatch Logs**: Encrypted at rest by default with AES-256 AWS-managed keys; upgrade sensitive Log Groups (PHI, PII, auth logs) to **AWS KMS Customer-Managed Keys (CMKs)** via `--kms-key-id`.
  - **KMS Key Policy Requirement**: The KMS CMK policy MUST authorize service principal `logs.us-east-1.amazonaws.com` conditioned on `"ArnLike": {"kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:*"}`.
- **Private Network Isolation (VPC Endpoints)**: Deploy **Interface VPC Endpoints** (`PrivateLink`) for `com.amazonaws.us-east-1.monitoring` and `com.amazonaws.us-east-1.logs` so isolated Private Subnets never route telemetry over the public internet or burn NAT Gateway data-processing charges.
- **Data Protection & PII Masking**: Enable CloudWatch Logs **Data Protection Policies** on `STANDARD` Log Groups to detect and mask credentials, credit cards, or SSNs before unauthorized operators read them via `GetLogEvents`.
- **IAM Least Privilege**: Restrict `logs:PutLogEvents` to specific log group ARNs (`arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:/app/prod/*`) rather than `*`, and audit all `DeleteLogGroup` / `DisableAlarmActions` actions in CloudTrail.

### Security Checklist
- **[Mandatory]** Enforce TLS `1.2+` for all CloudWatch API/agent ingestion (`443` outbound only).
- **[Mandatory]** Apply least-privilege IAM roles (`CloudWatchAgentServerPolicy` or tightly scoped `logs:PutLogEvents` / `cloudwatch:PutMetricData` — zero hardcoded IAM access keys on EC2/containers).
- **[Mandatory]** Configure explicit Log Group retention (`7`–`365` days) so sensitive logs do not persist indefinitely without governance.
- **[Recommended]** Encrypt sensitive CloudWatch Log Groups with a KMS CMK scoped by `kms:EncryptionContext:aws:logs:arn` and annual key rotation enabled.
- **[Recommended]** Route private-subnet agent/container telemetry through VPC Interface Endpoints (`monitoring` + `logs`) with Security Group `443` restricted to VPC CIDR.
- **[Optional]** Enable CloudWatch Logs **Data Protection Policies** to audit/mask PII/secrets in application logs.
- **[Competition-Specific]** In `WSC2024 Day 1` & `Day 2` (`us-east-1`), verify VPC Flow Logs (`ALL` traffic), RDS `postgresql`/`upgrade` CloudWatch log exports, ECS Container Insights, ECS `awslogs` task logging, and active CloudWatch Alarms are all enabled without violating SG `0.0.0.0/0` rules.

---

## 9. Monitoring

Even though CloudWatch is your primary monitoring system, you must **monitor CloudWatch telemetry pipelines themselves** to detect silent blind spots:

- **CloudWatch `AWS/Logs` Health Metrics**:
  - `IncomingBytes` / `IncomingLogEvents`: Sudden drop to `0` signals an EC2 CloudWatch Agent crash, expired IAM role, or broken NAT/VPC Endpoint route.
  - `DeliveryErrors` & `DeliveryThrottling`: Signals a Subscription Filter destination (Lambda/Firehose) is throwing errors, hitting concurrency limits, or lacking IAM invoke permission!
  - `ForwardedBytes` / `ForwardedLogEvents`: Tracks real-time Subscription Filter throughput.
- **API Throttle Monitoring (`AWS/Usage`)**: Track `CallCount` against `Resource=GetMetricData` and `PutMetricData` to avoid rate throttling (`ThrottlingException`) during bursts.
- **CloudTrail Auditing (`us-east-1`)**: Alert via EventBridge/CloudWatch on destructive control-plane API events: `DeleteLogGroup`, `DeleteAlarms`, `DisableAlarmActions`, `DisassociateKmsKey`, and `PutRetentionPolicy` reductions.
- **Operational Dashboards & SNS**: Build a unified **Observability Health Dashboard** pairing workload SLIs (ALB `5XX`, p95 latency, ECS running tasks) with `AWS/Logs DeliveryErrors` routed to an operational SNS topic.

---

## 10. Verification

### Console Checks
1. **CloudWatch -> Log groups**: Confirm target Log Groups exist in `us-east-1`, show **Retention** (e.g., `30 days` instead of `Never expire`), and display active **Log streams** with recent `Last event time`.
2. **CloudWatch -> Metrics -> All metrics**: Confirm expected namespaces (`AWS/EC2`, `CWAgent`, `AWS/ApplicationELB`, `ECS/ContainerInsights`) contain fresh datapoints within the last `1–5` minutes.
3. **CloudWatch -> Alarms -> All alarms**: Confirm alarms show state **`OK`** (green) or **`ALARM`** (red) — NOT stuck in **`INSUFFICIENT_DATA`** due to broken dimension names.

### CLI Verification Commands
```bash
# 1. Verify Log Groups have retention configured (never null!)
aws logs describe-log-groups --region us-east-1 \
  --query 'logGroups[*].{Name:logGroupName,Class:logGroupClass,RetentionDays:retentionInDays,KMS:kmsKeyId}' --output table

# 2. Verify ECS Container Insights enabled
aws ecs describe-clusters --clusters prod-ecs-cluster --include SETTINGS --region us-east-1 \
  --query 'clusters[0].{Name:clusterName,Settings:settings}'

# 3. Verify active CloudWatch Alarms and SNS actions
aws cloudwatch describe-alarms --region us-east-1 \
  --query 'MetricAlarms[*].{Alarm:AlarmName,State:StateValue,Metric:MetricName,Actions:AlarmActions}' --output table
```
- **Failure Indicators**: `RetentionDays` = `None` (`Never expire` cost trap); `State` = `INSUFFICIENT_DATA` older than `3x` period (wrong `Dimensions` or stopped agent); `Settings` missing `containerInsights=enabled`.

---

## 11. Troubleshooting

### Issue 1: CloudWatch Agent Installed on EC2, But `CWAgent` Memory/Disk Metrics Never Appear
- **Symptom**: `AWS/EC2` `CPUUtilization` graphs normally, but `CWAgent` namespace is completely missing in `us-east-1`.
- **Diagnosis**: The EC2 instance lacks IAM permissions (`CloudWatchAgentServerPolicy`), has no outbound HTTPS `443` network path, or the agent service failed to load its JSON config.
- **Diagnostic Commands**:
  ```bash
  sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status
  sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
  curl -s -H "X-aws-ec2-metadata-token: $(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')" http://169.254.169.254/latest/meta-data/iam/security-credentials/
  ```
- **Root Cause**: Missing IAM Instance Profile on EC2, private subnet missing NAT Gateway / `monitoring` VPC Endpoint, or invalid JSON syntax in `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`.
- **Fix**: Attach an IAM Instance Profile with `CloudWatchAgentServerPolicy`, ensure outbound `443` connectivity via NAT or VPC Interface Endpoints (`monitoring` + `logs`), validate JSON, and reload:
  ```bash
  sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
  ```
- **Verification**: `status` reports `"status": "running"` and `aws cloudwatch list-metrics --namespace CWAgent --region us-east-1` returns `mem_used_percent` within 60 seconds.

### Issue 2: Metrics Exist in Console, But Alarm Stays Stuck in `INSUFFICIENT_DATA`
- **Symptom**: You see `disk_used_percent` or `HTTPCode_ELB_5XX_Count` in CloudWatch Metrics, yet your alarm permanently reads `INSUFFICIENT_DATA`.
- **Diagnosis**: CloudWatch treats a missing dimension or mismatched string as a completely distinct metric stream with zero datapoints.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch list-metrics --namespace "CWAgent" --metric-name "disk_used_percent" --region us-east-1
  aws cloudwatch describe-alarms --alarm-names "<ALARM_NAME>" --region us-east-1 --query 'MetricAlarms[0].Dimensions'
  ```
- **Root Cause**: Partial dimension matching (e.g., querying `InstanceId` alone when the agent emitted `InstanceId` + `path` + `device` + `fstype`), OR sparse error metrics (`HTTPCode_ELB_5XX_Count`) configured with `--treat-missing-data missing` instead of `notBreaching`.
- **Fix**: Re-create/update the alarm specifying **every single dimension key/value pair** returned by `list-metrics`, and set `--treat-missing-data notBreaching` for sparse error counters.
- **Verification**: Wait 1–2 evaluation periods; `describe-alarms` transitions from `INSUFFICIENT_DATA` to `OK`.

### Issue 3: `create-log-group` or `associate-kms-key` Fails with `AccessDeniedException`
- **Symptom**: Attaching a Customer-Managed KMS Key to a CloudWatch Log Group throws `The specified KMS key does not exist or is not allowed to be used with LogGroup`.
- **Diagnosis**: KMS Key Policy omits the CloudWatch Logs regional service principal.
- **Diagnostic Commands**:
  ```bash
  aws kms get-key-policy --key-id "<KEY_ID>" --policy-name default --region us-east-1 --output text
  ```
- **Root Cause**: KMS CMK policy lacks `logs.us-east-1.amazonaws.com` permissions (`kms:Encrypt*`, `kms:Decrypt*`, `kms:GenerateDataKey*`, `kms:DescribeKey`).
- **Fix**: Update the KMS Key Policy (`aws kms put-key-policy`) allowing `Service: logs.us-east-1.amazonaws.com` with `"ArnLike": {"kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:*"}`.
- **Verification**: `aws logs associate-kms-key --log-group-name "$LOG_GROUP" --kms-key-id "<KMS_KEY_ARN>" --region us-east-1` succeeds cleanly.

### Issue 4: ECS Fargate Task Fails Immediately with `CannotInitializeLoggingDriver`
- **Symptom**: ECS task stops before running app code with `ResourceInitializationError: failed to initialize logging driver: AccessDeniedException` or `ResourceNotFoundException`.
- **Diagnosis**: Task Execution Role lacks Log Group creation permissions or Log Group doesn't exist.
- **Diagnostic Commands**:
  ```bash
  aws ecs describe-tasks --cluster prod-ecs-cluster --tasks <TASK_ARN> --region us-east-1 --query 'tasks[0].stoppedReason'
  ```
- **Root Cause**: `awslogs` log driver referenced a nonexistent Log Group without `"awslogs-create-group": "true"`, or `game-ecs-execution-role` lacked `logs:CreateLogStream` / `logs:PutLogEvents` / VPC `logs` endpoint access.
- **Fix**: Pre-create the Log Group with retention (`aws logs create-log-group` + `put-retention-policy`), confirm `AmazonECSTaskExecutionRolePolicy` on the execution role, and verify outbound `443` access.
- **Verification**: New ECS task transitions to `RUNNING` and writes stdout lines into the target Log Stream.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Telemetry Component | Free Tier (Monthly) | Standard Paid Pricing (`us-east-1`) |
|---|---|---|
| **Basic AWS Service Metrics** | Unlimited (`AWS/EC2` 5-min, `ALB`, `RDS`, `SQS`) | `$0.00` |
| **EC2 Detailed Monitoring** | None | `~$2.10 / instance / month` (7 metrics at `$0.30`) |
| **Custom Metrics (`CWAgent`, `PutMetricData`, EMF)** | First 10 custom metrics | `$0.30 / metric / month` (first 10,000 metrics) |
| **CloudWatch Logs Ingestion** | First 5 GB | `$0.50 / GB` (`Standard`) vs `$0.25 / GB` (`Infrequent Access`) |
| **CloudWatch Logs Storage** | First 5 GB | `$0.03 / GB / month` |
| **CloudWatch Logs Insights Queries** | None | `$0.005 / GB` of data scanned |
| **CloudWatch Alarms** | First 10 standard alarms | `$0.10 / alarm / month` (Standard 60s), `$0.50 / Composite Alarm` |
| **CloudWatch Dashboards** | First 3 dashboards (up to 50 metrics) | `$3.00 / dashboard / month` |
| **Synthetics Canaries** | 100 canary runs | `$0.0012 / canary run` (`~$51.84/mo` if run every 1 min!) |

### Cost Traps & Optimization
- **Trap 1 — `Never expire` Log Retention**: Default Log Groups keep logs forever (`$0.03/GB/mo` compounding monthly). Enforce `7`–`30` day retention across non-compliance Log Groups and archive long-term logs to S3 + Glacier.
- **Trap 2 — High-Cardinality Custom Metrics**: Adding `UserId`, `RequestId`, or `ClientIP` as a CloudWatch **Dimension** spawns thousands of `$0.30/mo` unique metrics! Keep high-cardinality IDs in **EMF JSON body fields** (searchable in Logs Insights for free beyond log ingestion) rather than `Dimensions`.
- **Trap 3 — Unthrottled 1-Minute Synthetics Canaries**: A single canary running every `1 minute` costs `43,200 * $0.0012 = $51.84/mo` plus S3/Lambda charges—blowing up WSC2024's `[CR]` cost ratio (`0.2 <= [CR] <= 1.0`). Use `5-minute` or `15-minute` schedules.
- **Trap 4 — Verbose VPC Flow Logs in `Standard` Class**: Switch high-volume VPC Flow Logs / NAT logs that only need occasional Logs Insights SQL audits to **`Infrequent Access`** (`50%` cheaper ingest!).

### Safe Dependency-Ordered Cleanup
```bash
# 1. Disable/Delete Synthetics Canaries first (stops recurring Lambda + S3 artifacts)
aws synthetics stop-canary --name "<CANARY_NAME>" --region us-east-1
aws synthetics delete-canary --name "<CANARY_NAME>" --region us-east-1
# 2. Delete Dashboards & Alarms
aws cloudwatch delete-dashboards --dashboard-names "<DASHBOARD_NAME>" --region us-east-1
aws cloudwatch delete-alarms --alarm-names "<ALARM_NAME>" --region us-east-1
# 3. Disable paid EC2 Detailed Monitoring & ECS Container Insights if tearing down lab
aws ec2 unmonitor-instances --instance-ids "<INSTANCE_ID>" --region us-east-1
aws ecs update-cluster-settings --cluster "<CLUSTER_NAME>" --settings name=containerInsights,value=disabled --region us-east-1
# 4. Delete Log Groups & SNS Topics
aws logs delete-log-group --log-group-name "/app/prod/platform" --region us-east-1
aws sns delete-topic --topic-arn "<SNS_TOPIC_ARN>" --region us-east-1
```

---

## 13. Competition Quick Notes

- **`District M1 A13` (Observability vs Monitoring)**: Traditional monitoring = known thresholds (`CPU > 80%`); **Observability** = correlating **Metrics + Structured Logs + X-Ray Distributed Traces** to explain unknown distributed failures!
- **`Shared Responsibility for EC2 OS Metrics`**: Hypervisor emits CPU/Network/DiskOps/StatusChecks natively; **Memory & Disk Utilization** MUST be collected from inside the guest OS via the **Unified CloudWatch Agent (`CWAgent`)**.
- **`WSC2024 Day 2 D2` Telemetry Checklist (`us-east-1`)**:
  - **VPC Flow Logs** enabled (`1.00` mark)
  - **CloudWatch Alarm** active (`1.00` mark)
  - **ECS Container Insights** `enabled` (`1.00` mark)
  - **ECS Task Definition `awslogs`** logging (`0.50` mark)
  - **RDS CloudWatch Log Exports** (`postgresql`, `upgrade`) (`Day 1 D1`: `1.00` mark)
- **`WSC2024 Day 3 Quest` Rapid Observability Sequence**:
  1. Enable VPC Flow Logs (`ALL` traffic -> CloudWatch Logs).
  2. Install Unified CloudWatch Agent on EC2 (`/var/log/messages`, `/var/log/secure`, web logs + `mem_used_percent`, `disk_used_percent`).
  3. Create SNS topic + Metric Filter (`5XX` errors) + Alarms (`StatusCheckFailed`, `CPUUtilization`, `5XX`).
- **Rapid CLI One-Liners**:
  ```bash
  aws cloudwatch describe-alarms --region us-east-1 --query 'MetricAlarms[*].[AlarmName,StateValue,MetricName]' --output table
  aws logs describe-log-groups --region us-east-1 --query 'logGroups[*].[logGroupName,retentionInDays,storedBytes]' --output table
  aws cloudwatch list-dashboards --region us-east-1 --output table
  ```

---

## 14. Official References

- [What Is Amazon CloudWatch?](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon CloudWatch Concepts (Namespaces, Metrics, Dimensions, Retention)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [Unified CloudWatch Agent Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [Amazon CloudWatch Container Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ContainerInsights.html)
- [Amazon CloudWatch ServiceLens & AWS X-Ray Integration](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ServiceLens.html)
- [AWS CLI v2 CloudWatch Command Reference](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/index.html)
