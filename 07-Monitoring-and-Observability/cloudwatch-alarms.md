# CloudWatch Alarms

## 1. Introduction

**Amazon CloudWatch Alarms** continuously watch a single CloudWatch Metric, a **Metric Math** expression, an **ML Anomaly Detection** band, or a Boolean combination of child alarms (**Composite Alarms**) and automatically execute actions whenever the evaluated value breaches a defined threshold over a specified evaluation window.

Rather than forcing engineers to stare at graphs 24/7, CloudWatch Alarms turn passive telemetry into automated operational responses: paging on-call engineers via **Amazon SNS** (Email, AWS Chatbot/Slack/Teams, PagerDuty), scaling **EC2 Auto Scaling** or **ECS Service Auto Scaling** groups, stopping/rebooting/recovering failed EC2 instances, or initiating AWS Systems Manager OpsCenter/Incident Manager workflows.

### Real-World & Competition Use Cases
- **Actionable ALB 5XX Alarms (`District M2 B06`, `State M1 S1-06`)**: Eliminates noisy alert fatigue by alarming on `HTTPCode_ELB_5XX_Count` (or `% 5XX Error Rate` via Metric Math) -> deduplicated **Amazon SNS Topic** -> Email + ChatOps, with **Runbook URL** and **CloudWatch Dashboard URL** embedded directly in the alarm description.
- **SQS Burst & DLQ Protection (`State M1 S1-04`, `State M1 S1-16`)**: Alarm on primary queue **`ApproximateAgeOfOldestMessage`** to catch throttled Lambda consumers (`ReservedConcurrency=5`) falling behind SLAs, AND alarm on Dead-Letter Queue **`ApproximateNumberOfMessagesVisible >= 1`** (`notBreaching`) so poisoned messages trigger immediate investigation.
- **RDS Read Replica Lag Protection (`District M2 B09`, `State M1 S1-09`)**: Alert on `AWS/RDS` `ReplicaLag` before analytics queries return stale data or replication fails.
- **WSC2024 TP53 Day 2 (`D2`: `1.00` Mark) & Day 3 (`Security Chaos Quest`)**: Deploy properly dimensioned, non-missing alarms in `us-east-1` (`ALB 5XX` / `TargetResponseTime` / `StatusCheckFailed` / Log `5XX` Metric Filter) backed by active SNS notifications.

### Advantages & Disadvantages
- **Advantages**: Fully managed evaluation every `10s`, `30s`, or `60s`; `M out of N` datapoints prevents false pages from transient spikes; native EC2 hardware recovery (`arn:aws:automate:us-east-1:ec2:recover`) without Lambda code; Composite Alarms eliminate multi-alarm alert storms.
- **Disadvantages**: Standard alarms cannot dynamically discover new metrics by wildcard tag (must create alarms per dimension set, or use CloudWatch Container Insights / IaC automation); **Metric Math alarms cannot trigger EC2 Auto Scaling directly** unless using specific supported target-tracking patterns; Composite Alarms cannot invoke Auto Scaling actions directly (SNS/Lambda/OpsItem only).

### When to Use vs. When NOT to Use
- **Use CloudWatch Alarms** for continuous numeric SLA monitoring (`5XX`, `p95 Latency`, `SQS Age`, `ReplicaLag`, `CPU`, `Memory`, `Disk`), Auto Scaling triggers, EC2 hardware recovery, and composite incident routing.
- **Do NOT use CloudWatch Alarms** for instant control-plane API event reactions (such as *"alert immediately when someone calls `DeleteBucket` or modifies Security Groups"*)—use **Amazon EventBridge** rules matching **AWS CloudTrail** events instead!

---

## 2. Architecture

Every CloudWatch Alarm operates as a regional state machine in **`us-east-1`** evaluating datapoints over sliding evaluation windows and emitting state-transition notifications (`OK`, `ALARM`, `INSUFFICIENT_DATA`) only when state changes occur (plus optional Actions on transition).

```mermaid
flowchart LR
    subgraph Inputs["Telemetry Sources (us-east-1)"]
        M1["Single Metric (ALB 5XX / SQS Age / RDS Lag)"]
        M2["Metric Math Expression (5XX Error Rate %)"]
        M3["Anomaly Detection Band (ML Upper/Lower)"]
    end

    subgraph Engine["Alarm Evaluation Engine"]
        Eval["Sliding Window (M out of N Periods + TreatMissingData)"]
        S_OK["State: OK (Within Threshold)"]
        S_ALM["State: ALARM (Breached M of N)"]
        S_INS["State: INSUFFICIENT_DATA (Missing / Startup)"]
        Comp["Composite Alarm (ALARM A AND NOT ALARM B)"]
    end

    subgraph Targets["Automated Actions"]
        SNS["Amazon SNS Topic (Email + AWS Chatbot Slack/Teams)"]
        EC2Act["EC2 Action (Recover / Reboot / Stop)"]
        Scale["Auto Scaling Policy (Scale Out / In)"]
    end

    M1 & M2 & M3 --> Eval
    Eval --> S_OK & S_ALM & S_INS
    S_ALM --> Comp
    S_ALM -->|"State Change -> ALARM"| SNS & EC2Act & Scale
    S_OK -->|"Recovery -> OK"| SNS
    Comp -->|"Consolidated Alert"| SNS
```

### Key Alarm Evaluation Mechanics

#### 1. The Three Alarm States
- **`OK`**: The metric/expression is within the defined threshold over the evaluation window.
- **`ALARM`**: The metric/expression has breached the threshold for at least **`M` (`DatapointsToAlarm`) out of `N` (`EvaluationPeriods`)** consecutive intervals.
- **`INSUFFICIENT_DATA`**: Either the alarm was just created, the metric does not have enough recent datapoints, or **the specified `Dimensions` do not match an active metric**.

#### 2. `TreatMissingData` Modes (Crucial for Eliminating False Pages!)
| Mode | Behavior When Datapoints Are Missing | Best Practice Use Case |
|---|---|---|
| **`missing`** (default) | Missing periods are ignored unless all recent periods are missing, moving alarm to `INSUFFICIENT_DATA`. | Standard continuous host metrics (`CPUUtilization`). |
| **`notBreaching`** | Treats missing periods as **`0` / healthy (within threshold)**. | **MANDATORY for sparse counters**: `HTTPCode_ELB_5XX_Count`, SQS DLQ `ApproximateNumberOfMessagesVisible`, Lambda `Errors`, Log Metric Filters! |
| **`breaching`** | Treats missing periods as **threshold breaches (`ALARM`)**. | **Heartbeat / Liveness checks**: Synthetics Canary `SuccessPercent`, custom heartbeat metrics! |
| **`ignore`** | Keeps the alarm in its previous state (`OK` or `ALARM`) until data resumes. | Sporadic batch jobs that run only once per hour/day. |

#### 3. `M out of N` Evaluation (`DatapointsToAlarm` vs. `EvaluationPeriods`)
- **`1 out of 1`** (`EvaluationPeriods=1`, `DatapointsToAlarm=1`): Pages immediately on the very first breach—ideal for **DLQ depth >= 1** or **EC2 `StatusCheckFailed >= 1`**.
- **`2 out of 3`** or **`3 out of 5`**: Requires multiple breaches inside a 3–5 minute sliding window—eliminates noisy midnight wake-ups caused by a single 2-second glitch (`District M2 B06`).

#### 4. Composite Alarms (Anti-Alert-Storm Pattern)
- Combines multiple underlying Metric Alarms using Boolean logic:
  `ALARM("ALB-5XX-High") OR ALARM("ALB-TargetLatency-p95-High") AND NOT ALARM("Scheduled-Maintenance-Flag")`
- Supports an **`ActionsSuppressor`** alarm (e.g., suppress downstream DB/App alarms when `Upstream-NAT-Down` or `Maintenance-Active` is already firing!).

---

## 3. Prerequisites

1. **AWS Account & Roles**:
   - `LabRole` / `HengHaTeamRole` or operator IAM permissions: `cloudwatch:PutMetricAlarm`, `cloudwatch:PutCompositeAlarm`, `cloudwatch:DescribeAlarms`, `cloudwatch:SetAlarmState`, `cloudwatch:EnableAlarmActions`, `cloudwatch:DisableAlarmActions`, `sns:CreateTopic`, `sns:Subscribe`.
2. **Region**: Strictly **`us-east-1` (`N. Virginia`)**. Alarm, Metric, and SNS Topic ARNs **must all reside in `us-east-1`**.
3. **Notification Target**:
   - Pre-created **Amazon SNS Topic** (Standard) with confirmed Email, AWS Chatbot (Slack/Teams), or Lambda webhook subscription.
   - *(Note: FIFO SNS Topics CANNOT be targets of CloudWatch Alarms—always use a **Standard SNS Topic**!)*
4. **Exact Metric Dimensions**: Verify active metrics with `aws cloudwatch list-metrics` before creating alarms to prevent permanent `INSUFFICIENT_DATA`.

---

## 4. AWS Console: Complete Implementation

### Task A: Create an Actionable ALB 5XX Alarm -> SNS with Runbook Links (`District M2 B06` / `State M1 S1-06`)

1. **Create & Confirm SNS Topic**:
   - Open **Amazon SNS** (`us-east-1`) -> **Topics** -> **Create topic** -> Type: **Standard**, Name: `ops-critical-alerts` -> **Create topic**.
   - Click **Create subscription** -> Protocol: **Email**, Endpoint: `oncall-team@example.com` -> **Create subscription** -> open your inbox and click **Confirm subscription**.
2. **Create CloudWatch Metric Alarm**:
   - Open **CloudWatch** (`us-east-1`) -> **Alarms** -> **All alarms** -> **Create alarm**.
   - Click **Select metric** -> **ApplicationELB** -> **Per AppELB Metrics** -> check **`HTTPCode_ELB_5XX_Count`** for your `prod-web-alb` -> **Select metric**.
   - **Specify metric and conditions**:
     - **Statistic**: `Sum` *(never use `Average` for `Count` metrics!)*.
     - **Period**: `1 minute`.
     - **Threshold type**: `Static` -> **Greater/Equal (`>=`)** `5`.
     - Expand **Additional configuration**:
       - **Datapoints to alarm**: `2` out of `3` *(prevents noisy single-minute blips)*.
       - **Missing data treatment**: Select **`Treat missing data as good (not breaching)`** *(critical so zero-error minutes stay `OK`!)*.
   - Click **Next**.
3. **Configure Actions & Actionable Description**:
   - **Alarm state trigger**: `In alarm` -> **Select an existing SNS topic** -> pick `ops-critical-alerts`.
   - Click **Add notification** -> **OK** -> also send to `ops-critical-alerts` so engineers receive automated recovery confirmation!
   - Click **Next**.
   - **Alarm name**: `ALB-5XX-Actionable-Alert`.
   - **Alarm description (Markdown supported in Console & Chatbot)**:
     ```markdown
     CRITICAL: ALB 5XX errors >= 5 for 2 of 3 minutes in us-east-1.
     Runbook: https://wiki.example.com/runbooks/alb-5xx-triage
     Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Prod-Operations
     ```
   - Click **Next** -> **Create alarm**.

### Task B: Create a Composite Alarm (Consolidate Multi-Symptom Alerts)

1. In **CloudWatch -> Alarms -> All alarms**, select checkboxes beside **`ALB-5XX-Actionable-Alert`** and **`SQS-DLQ-Depth-Alert`**.
2. Click **Create composite alarm** (top right).
3. **Alarm rule**: `(ALARM("ALB-5XX-Actionable-Alert") OR ALARM("SQS-DLQ-Depth-Alert"))`.
4. **Configure actions**: Attach `ops-critical-alerts` SNS topic (and optionally remove direct SNS actions from noisy child alarms so operators receive 1 unified page!).
5. **Name**: `Prod-Platform-Critical-Composite` -> **Create composite alarm**.

---

## 5. AWS CLI: Complete Implementation

Set your **`us-east-1`** shell context and create the Standard SNS Topic:

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

SNS_ARN=$(aws sns create-topic \
  --name "ops-critical-alerts" \
  --region $AWS_REGION \
  --query 'TopicArn' --output text)

aws sns subscribe \
  --topic-arn "$SNS_ARN" \
  --protocol email \
  --notification-endpoint "oncall-team@example.com" \
  --region $AWS_REGION
echo "SNS_ARN=$SNS_ARN"
```
- **Capture & reuse**: `$SNS_ARN`.

### Step 1: Create ALB 5XX Metric Alarm with Runbook & Dashboard Links (`District M2 B06`, `State M1 S1-06`, `WSC2024 Day 2 D2`)

```bash
# Discover exact LoadBalancer dimension string (format: app/<name>/<id>)
ALB_DIM=$(aws elbv2 describe-load-balancers \
  --names "prod-web-alb" --region $AWS_REGION \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text | awk -F'loadbalancer/' '{print $2}')

aws cloudwatch put-metric-alarm \
  --alarm-name "ALB-5XX-Actionable-Alert" \
  --alarm-description "CRITICAL: ALB 5XX >= 5 (2/3m). Runbook: https://wiki.example.com/runbooks/alb-5xx | Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Prod-Operations" \
  --namespace "AWS/ApplicationELB" \
  --metric-name "HTTPCode_ELB_5XX_Count" \
  --dimensions Name=LoadBalancer,Value="$ALB_DIM" \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_ARN" \
  --ok-actions "$SNS_ARN" \
  --tags Key=env,Value=prod Key=severity,Value=critical \
  --region $AWS_REGION
```
- **What each parameter means**:
  - `--dimensions Name=LoadBalancer,Value="$ALB_DIM"`: Must match `app/<name>/<id>` exactly (NOT the full ARN!).
  - `--statistic Sum`: Total error count over each 60-second bucket.
  - `--evaluation-periods 3 --datapoints-to-alarm 2`: Requires `2` breaching minutes within any `3`-minute window (`2 out of 3`).
  - `--treat-missing-data notBreaching`: Keeps alarm `OK` when zero 5XX errors occur.
  - `--alarm-actions` & `--ok-actions`: Sends both breach alerts and automated recovery alerts to SNS.

### Step 2: Create SQS `ApproximateAgeOfOldestMessage` & DLQ Depth Alarms (`State M1 S1-04` / `S1-16`)

```bash
PRIMARY_QUEUE="orders-ingest-queue"
DLQ_NAME="orders-ingest-dlq"

# 2A. Primary Queue Latency / Backlog Stall Alarm (>= 300 seconds oldest message)
aws cloudwatch put-metric-alarm \
  --alarm-name "SQS-OldestMessage-SLA-Breach" \
  --alarm-description "WARNING: SQS queue backlog age >= 300s (Lambda reserved concurrency 5 lagging). Runbook: https://wiki.example.com/runbooks/sqs-lag" \
  --namespace "AWS/SQS" \
  --metric-name "ApproximateAgeOfOldestMessage" \
  --dimensions Name=QueueName,Value="$PRIMARY_QUEUE" \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 300 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_ARN" \
  --region $AWS_REGION

# 2B. Dead-Letter Queue (DLQ) Immediate Poison-Pill Alarm (>= 1 message visible)
aws cloudwatch put-metric-alarm \
  --alarm-name "SQS-DLQ-Depth-Alert" \
  --alarm-description "CRITICAL: >= 1 failed message entered DLQ ${DLQ_NAME}. Inspect & redrive! Runbook: https://wiki.example.com/runbooks/dlq-redrive" \
  --namespace "AWS/SQS" \
  --metric-name "ApproximateNumberOfMessagesVisible" \
  --dimensions Name=QueueName,Value="$DLQ_NAME" \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 1 \
  --datapoints-to-alarm 1 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_ARN" \
  --ok-actions "$SNS_ARN" \
  --region $AWS_REGION
```

### Step 3: Create RDS `ReplicaLag` (`District M2 B09`) & EC2 `StatusCheckFailed` Recovery Alarms

```bash
# 3A. RDS Read Replica Lag Alarm (>= 30 seconds lag)
aws cloudwatch put-metric-alarm \
  --alarm-name "RDS-ReadReplica-Lag-High" \
  --alarm-description "HIGH: RDS Read Replica lag >= 30s. Throttle BI queries! Runbook: https://wiki.example.com/runbooks/rds-lag" \
  --namespace "AWS/RDS" \
  --metric-name "ReplicaLag" \
  --dimensions Name=DBInstanceIdentifier,Value="prod-postgres-replica" \
  --statistic Average \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 30 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data missing \
  --alarm-actions "$SNS_ARN" \
  --region $AWS_REGION

# 3B. EC2 Host Auto-Recovery + SNS Alert on StatusCheckFailed
EC2_ID="<YOUR_INSTANCE_ID>"
aws cloudwatch put-metric-alarm \
  --alarm-name "EC2-StatusCheck-AutoRecover" \
  --alarm-description "CRITICAL: EC2 ${EC2_ID} failed status check; triggering automated EC2 host recovery." \
  --namespace "AWS/EC2" \
  --metric-name "StatusCheckFailed" \
  --dimensions Name=InstanceId,Value="$EC2_ID" \
  --statistic Maximum \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions "arn:aws:automate:us-east-1:ec2:recover" "$SNS_ARN" \
  --region $AWS_REGION
```

### Step 4: Create a Metric Math Alarm (% ALB 5XX Rate) & a Composite Alarm

```bash
# 4A. Metric Math Alarm: Alert when (ELB 5XX + Target 5XX) / RequestCount * 100 >= 2.0%
cat <<EOF > alb-5xx-rate-math.json
[
  {
    "Id": "elb5xx",
    "MetricStat": {
      "Metric": {"Namespace": "AWS/ApplicationELB", "MetricName": "HTTPCode_ELB_5XX_Count", "Dimensions": [{"Name": "LoadBalancer", "Value": "${ALB_DIM}"}]},
      "Period": 60, "Stat": "Sum"
    },
    "ReturnData": false
  },
  {
    "Id": "tgt5xx",
    "MetricStat": {
      "Metric": {"Namespace": "AWS/ApplicationELB", "MetricName": "HTTPCode_Target_5XX_Count", "Dimensions": [{"Name": "LoadBalancer", "Value": "${ALB_DIM}"}]},
      "Period": 60, "Stat": "Sum"
    },
    "ReturnData": false
  },
  {
    "Id": "reqs",
    "MetricStat": {
      "Metric": {"Namespace": "AWS/ApplicationELB", "MetricName": "RequestCount", "Dimensions": [{"Name": "LoadBalancer", "Value": "${ALB_DIM}"}]},
      "Period": 60, "Stat": "Sum"
    },
    "ReturnData": false
  },
  {
    "Id": "err_rate_pct",
    "Expression": "IF(reqs > 0, (FILL(elb5xx, 0) + FILL(tgt5xx, 0)) / reqs * 100, 0)",
    "Label": "Total 5XX Error Rate (%)",
    "ReturnData": true
  }
]
EOF

aws cloudwatch put-metric-alarm \
  --alarm-name "ALB-5XX-Rate-Percent-High" \
  --alarm-description "CRITICAL: ALB+Target 5XX rate >= 2%. Runbook: https://wiki.example.com/runbooks/alb-5xx" \
  --metrics file://alb-5xx-rate-math.json \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 2.0 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_ARN" \
  --region $AWS_REGION

# 4B. Composite Alarm combining ALB + SQS DLQ Alarms
aws cloudwatch put-composite-alarm \
  --alarm-name "Prod-Platform-Critical-Composite" \
  --alarm-description "Unified Incident: Either ALB 5XX Rate High OR SQS DLQ has failed messages." \
  --alarm-rule 'ALARM("ALB-5XX-Rate-Percent-High") OR ALARM("SQS-DLQ-Depth-Alert")' \
  --alarm-actions "$SNS_ARN" \
  --ok-actions "$SNS_ARN" \
  --region $AWS_REGION
```

### Step 5: Test Alarm Delivery End-to-End Using `set-alarm-state`

```bash
# Inject synthetic ALARM state to verify SNS Email/ChatOps delivery & Runbook formatting
aws cloudwatch set-alarm-state \
  --alarm-name "ALB-5XX-Actionable-Alert" \
  --state-value ALARM \
  --state-reason "Competition drill: verifying SNS Runbook notification pipeline" \
  --region $AWS_REGION

# Verify state & history
aws cloudwatch describe-alarm-history \
  --alarm-name "ALB-5XX-Actionable-Alert" \
  --history-item-type StateUpdate \
  --max-records 3 --region $AWS_REGION

# Reset manually back to OK (or wait for next evaluation period)
aws cloudwatch set-alarm-state \
  --alarm-name "ALB-5XX-Actionable-Alert" \
  --state-value OK \
  --state-reason "Drill completed cleanly" \
  --region $AWS_REGION
```
- **What `set-alarm-state` does**: Temporarily forces the alarm's state without altering real metric data—triggering configured `--alarm-actions` (SNS email/Chatbot/Lambda) within seconds so you prove notifications actually arrive!

### Step 6: Maintenance Silencing & Safe Cleanup

```bash
# Temporarily suppress notifications during maintenance (keeps alarm evaluating!)
aws cloudwatch disable-alarm-actions --alarm-names "ALB-5XX-Actionable-Alert" --region $AWS_REGION
# Re-enable after maintenance:
aws cloudwatch enable-alarm-actions --alarm-names "ALB-5XX-Actionable-Alert" --region $AWS_REGION

# Cleanup alarms & SNS topic
aws cloudwatch delete-alarms --alarm-names \
  "Prod-Platform-Critical-Composite" "ALB-5XX-Actionable-Alert" "ALB-5XX-Rate-Percent-High" \
  "SQS-OldestMessage-SLA-Breach" "SQS-DLQ-Depth-Alert" "RDS-ReadReplica-Lag-High" "EC2-StatusCheck-AutoRecover" \
  --region $AWS_REGION
aws sns delete-topic --topic-arn "$SNS_ARN" --region $AWS_REGION
rm -f alb-5xx-rate-math.json
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

CloudWatch Alarms run on a continuous serverless evaluation loop inside AWS (`us-east-1`). There is no "reboot" or "stop server" state; instead, lifecycle control focuses on state transitions and action toggles:

1. **Create / Update (`put-metric-alarm` / `put-composite-alarm`)**: Starts in `INSUFFICIENT_DATA` until the first evaluation window completes (`1–3` minutes depending on `--period` and `--evaluation-periods`), then transitions to `OK` or `ALARM`. Calling `put-metric-alarm` with an existing `--alarm-name` updates thresholds/actions in place without losing alarm history.
2. **Disable / Enable Actions (`disable-alarm-actions` / `enable-alarm-actions`)**: Pauses SNS/EC2/AutoScaling triggers cleanly (`ActionsEnabled: false`) while continuing metric evaluation and history logging—the right way to silence pages during planned deployments!
3. **Simulate State (`set-alarm-state`)**: Injects a transient state (`OK`, `ALARM`, `INSUFFICIENT_DATA`) to test downstream SNS/Lambda runbooks; automatically overwritten on the next real evaluation interval!
4. **Delete (`delete-alarms`)**: Permanently removes the alarm definition (Composite Alarms can be deleted independently; delete child alarms only after updating or deleting parent Composite Alarms).

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    ALB["ALB (5XX / Latency)"] --> CW_ALB["Alarm: ALB-5XX-Rate-Percent-High"]
    SQS["SQS Queue + DLQ"] --> CW_SQS["Alarm: SQS-DLQ-Depth / Age"]
    RDS["RDS Read Replica"] --> CW_RDS["Alarm: ReplicaLag"]
    CW_ALB & CW_SQS --> Comp["Composite Alarm (Boolean OR/AND)"]
    Comp -->|"ALARM State + Runbook URL"| SNS["Amazon SNS (Standard Topic)"]
    SNS --> Email["On-Call Email"]
    SNS --> Chatbot["AWS Chatbot (Slack / Teams)"]
    SNS --> LambdaRem["AWS Lambda Auto-Remediation"]
    CW_ALB -->|"Target Tracking / Step Scaling"| ASG["EC2 / ECS Auto Scaling"]
```

### Integration 1: CloudWatch Alarms -> Amazon SNS -> AWS Chatbot / Email (`District M2 B06` / `State M1 S1-06`)
- **Source -> Destination**: CloudWatch Alarm (`us-east-1`) -> [Amazon SNS](./sns-notifications.md) (`Standard` topic) -> Email + AWS Chatbot (Slack/Microsoft Teams).
- **Purpose**: Deliver instant, deduplicated, actionable incident messages containing exact breach metrics, **Runbook URLs**, and **CloudWatch Dashboard links** directly inside engineering chat channels.
- **Security / IAM**: If the SNS Topic uses SSE-KMS encryption (`aws/sns` or Customer CMK), the KMS Key Policy MUST grant `cloudwatch.amazonaws.com` `kms:Decrypt` and `kms:GenerateDataKey*`—otherwise CloudWatch fails silently to publish alarms to the encrypted SNS topic!

### Integration 2: CloudWatch Alarms -> EC2 Auto-Recovery & Auto Scaling
- **Source -> Destination**: `AWS/EC2` `StatusCheckFailed_System` / `StatusCheckFailed` -> `arn:aws:automate:us-east-1:ec2:recover` (or Step Scaling Policy ARN).
- **Purpose**: Automatically migrate an EC2 instance onto healthy underlying Nitro/Xen hardware (`ec2:recover`) preserving its Private IP, Elastic IP, EBS volumes, and instance metadata—without human intervention.

### Integration 3: CloudWatch Alarms -> AWS Lambda / Systems Manager Automation (Self-Healing)
- **Source -> Destination**: CloudWatch Alarm -> SNS -> AWS Lambda (or EventBridge Rule matching `"CloudWatch Alarm State Change"` -> SSM Automation Runbook).
- **Purpose**: Execute automated remediation (e.g., capture thread dumps, deregister flapping ALB target per `District M2 B19`, or purge stale cache keys) when an alarm flips to `ALARM`.

---

## 8. Security and Encryption

- **Encryption in Transit**: All alarm APIs and SNS deliveries traverse TLS 1.2+ internal AWS channels.
- **SNS Encryption Trap (`cloudwatch.amazonaws.com` KMS Permission)**:
  - If your target SNS Topic is encrypted with a **Customer-Managed KMS Key (CMK)** (recommended for regulated data), you **MUST** add a KMS Key Policy statement allowing `Service: cloudwatch.amazonaws.com` (`kms:Decrypt`, `kms:GenerateDataKey*`). Without this, `ActionsEnabled=true` fires nothing when the alarm trips!
- **IAM Least Privilege**:
  - Restrict `cloudwatch:SetAlarmState` to QA/Admin roles only—prevent compromised app roles from spoofing `OK` states to hide active incidents!
  - Protect production alarm definitions by denying `cloudwatch:DeleteAlarms` and `cloudwatch:DisableAlarmActions` for developer roles outside CI/CD pipelines.
- **Sanitize Alarm Descriptions**: Keep Runbook URLs and operational guidance inside `AlarmDescription`, never secrets, credentials, or internal customer PII (SNS emails traverse external mail relays).

### Security Checklist
- **[Mandatory]** Use a **Standard** SNS Topic (never FIFO) and confirm subscriptions cleanly; verify `cloudwatch.amazonaws.com` has KMS permissions if SNS SSE-KMS is enabled.
- **[Mandatory]** Restrict `cloudwatch:SetAlarmState`, `DeleteAlarms`, and `DisableAlarmActions` via IAM least privilege to prevent alert tampering.
- **[Mandatory]** Never place passwords, API keys, or PII inside `AlarmName` or `AlarmDescription`.
- **[Recommended]** Embed Runbook URLs and CloudWatch Dashboard URLs inside `AlarmDescription`, and configure both `--alarm-actions` and `--ok-actions`.
- **[Recommended]** Use Composite Alarms with `ActionsSuppressor` to prevent alert storms during upstream outages or maintenance windows.
- **[Optional]** Stream CloudWatch Alarm State Change events via Amazon EventBridge into AWS Security Hub / OpsCenter for centralized incident tracking.
- **[Competition-Specific]** For `WSC2024 Day 2 D2` (`1.00` mark), `District M2 B06`, and `State M1 S1-04`/`S1-06`: ensure at least one active, non-`INSUFFICIENT_DATA` CloudWatch Alarm exists in `us-east-1` (`ALB 5XX` / `TargetResponseTime` / `SQS Age` / `DLQ Depth`), backed by SNS with Runbook links and `--treat-missing-data notBreaching`.

---

## 9. Monitoring

Validate alarm engine health and notification delivery continuously:
- **Alarm State Distribution**: Inspect **CloudWatch -> Alarms -> All alarms** filter `State = INSUFFICIENT_DATA` daily; any production alarm stuck in `INSUFFICIENT_DATA` is effectively blind!
- **SNS Delivery Metrics (`Namespace: AWS/SNS`)**:
  - `NumberOfNotificationsDelivered` vs `NumberOfNotificationsFailed` — catches bounced emails, revoked webhook URLs, or **KMS `AccessDenied` silent drops**!
- **CloudTrail Auditing**: Alert on `DeleteAlarms`, `DisableAlarmActions`, and `SetAlarmState` calls in `us-east-1` to catch accidental or malicious silencing of critical production alerts.

---

## 10. Verification

### Console Checks
1. Open **CloudWatch -> Alarms -> All alarms** in `us-east-1`.
2. Confirm `State` is **`OK`** (green) — NOT `INSUFFICIENT_DATA` — and **Actions** column lists your SNS topic (`Actions enabled`).
3. Click the alarm -> **History** tab -> verify `SetAlarmState` test triggered `Successfully executed action arn:aws:sns:us-east-1:...` (and zero `Failed to execute action` errors!).

### CLI Verification Commands
```bash
# 1. Verify alarm states, dimensions, missing data config, and actions
aws cloudwatch describe-alarms --region us-east-1 \
  --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,ActionsEnabled:ActionsEnabled,MissingData:TreatMissingData,Actions:AlarmActions}' --output table

# 2. Check Composite Alarms
aws cloudwatch describe-alarms --alarm-types CompositeAlarm --region us-east-1 --output table

# 3. Inspect recent execution failures in alarm history
aws cloudwatch describe-alarm-history \
  --alarm-name "ALB-5XX-Actionable-Alert" \
  --history-item-type Action \
  --max-records 5 --region us-east-1
```
- **Failure Indicators**: `StateValue: INSUFFICIENT_DATA`; `ActionsEnabled: False`; or `describe-alarm-history` showing `Failed to execute action ... KMSAccessDeniedException`.

---

## 11. Troubleshooting

### Issue 1: Alarm Stuck Permanently in `INSUFFICIENT_DATA`
- **Symptom**: Newly created ALB/EC2/CWAgent alarm stays `INSUFFICIENT_DATA` indefinitely even after 15+ minutes.
- **Diagnosis**: Most commonly caused by either **Dimension mismatch** OR **`TreatMissingData=missing` on a sparse error metric** (`HTTPCode_ELB_5XX_Count`, SQS DLQ, Log Metric Filter).
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch describe-alarms --alarm-names "ALB-5XX-Actionable-Alert" --region us-east-1 --query 'MetricAlarms[0].Dimensions'
  aws cloudwatch list-metrics --namespace "AWS/ApplicationELB" --metric-name "HTTPCode_ELB_5XX_Count" --region us-east-1
  ```
- **Root Cause**: (1) `LoadBalancer` dimension used the full ARN instead of `app/<name>/<id>`, OR (2) zero `5XX` errors occurred so ALB emitted zero datapoints while `--treat-missing-data` defaulted to `missing`.
- **Fix**: Copy exact `Dimensions` from `list-metrics` and set `--treat-missing-data notBreaching` on sparse error/DLQ alarms.
- **Verification**: Alarm transitions to `OK` within 1–3 minutes.

### Issue 2: `set-alarm-state` Runs Cleanly, But Zero SNS Email / Slack Alerts Arrive
- **Symptom**: `set-alarm-state --state-value ALARM` succeeds in CLI, yet no notification arrives in inbox/Slack.
- **Diagnosis**: Either SNS subscription is `PendingConfirmation`, `ActionsEnabled` is `false`, or SNS Topic KMS CMK blocks `cloudwatch.amazonaws.com`!
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch describe-alarm-history --alarm-name "ALB-5XX-Actionable-Alert" --history-item-type Action --max-records 5 --region us-east-1
  aws sns list-subscriptions-by-topic --topic-arn "$SNS_ARN" --region us-east-1
  ```
- **Root Cause**: `describe-alarm-history` reveals `Failed to execute action ... Not authorized to access KMS key`, OR `SubscriptionArn` reads `PendingConfirmation`, OR `set-alarm-state` was called when the alarm was ALREADY in `ALARM` (actions only trigger on **state change**, e.g., `OK -> ALARM`!).
- **Fix**: Confirm SNS email subscription, add `cloudwatch.amazonaws.com` (`kms:Decrypt`, `kms:GenerateDataKey*`) to the SNS KMS key policy, ensure `enable-alarm-actions`, and cycle `OK -> ALARM`.
- **Verification**: `describe-alarm-history` logs `Successfully executed action` and email/Slack message arrives.

### Issue 3: Metric Math Alarm Enters `INSUFFICIENT_DATA` During Low-Traffic Minutes
- **Symptom**: `ALB-5XX-Rate-Percent-High` flips between `OK` and `INSUFFICIENT_DATA` late at night.
- **Diagnosis**: When zero 5XX errors occur, `HTTPCode_ELB_5XX_Count` / `HTTPCode_Target_5XX_Count` omit datapoints, causing raw `m1 + m2` math to fail evaluation (`NaN`/null)!
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch describe-alarms --alarm-names "ALB-5XX-Rate-Percent-High" --region us-east-1 --query 'MetricAlarms[0].Metrics'
  ```
- **Root Cause**: Expression omitted `FILL(..., 0)` around sparse error metrics and guard against division by zero (`reqs == 0`).
- **Fix**: Wrap sparse metrics in `FILL(elb5xx, 0)` and guard denominator with `IF(reqs > 0, ..., 0)`.
- **Verification**: Graph renders a continuous `0%` baseline and alarm remains solidly `OK`.

### Issue 4: Noisy Flapping Alerts Waking On-Call Team Repeatedly (`OK -> ALARM -> OK`)
- **Symptom**: Operators receive 15 SNS emails per hour whenever a brief 15-second spike crosses a single threshold.
- **Diagnosis**: Alarm configured with `1 out of 1` evaluation period (`EvaluationPeriods=1`) and aggressive static threshold without Composite suppression.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch describe-alarms --alarm-names "<NOISY_ALARM>" --region us-east-1 --query 'MetricAlarms[0].{Eval:EvaluationPeriods,Datapoints:DatapointsToAlarm,Threshold:Threshold}'
  ```
- **Root Cause**: Single-datapoint sensitivity (`1/1`) triggers on transient jitter.
- **Fix**: Change to `M out of N` (e.g., `--evaluation-periods 5 --datapoints-to-alarm 3`), use Anomaly Detection for diurnal traffic, or gate via a **Composite Alarm** (`District M2 B06`).
- **Verification**: Transient 1-minute blips remain `OK`; sustained incidents still page reliably.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **Standard-Resolution Metric Alarm** (`60s` or greater period): First `10` alarms free/month, then **`$0.10 / alarm / month`**.
- **High-Resolution Metric Alarm** (`10s` or `30s` period): **`$0.30 / alarm / month`**.
- **Metric Math Alarms**: Billed **`$0.10 / metric`** referenced in the expression (e.g., 3 input metrics = `$0.30/mo`).
- **Anomaly Detection Alarms**: **`$0.30 / alarm / month`** (`3` metrics charged per band: metric + upper + lower).
- **Composite Alarms**: **`$0.50 / composite alarm / month`** (plus child metric alarms).
- **SNS Email Delivery**: First 1,000 email notifications free, then `$2.00 per 100,000`.

### Cost Optimization Best Practices
1. Delete orphaned alarms whenever temporary EC2 instances, test ALBs, or lab queues are terminated (orphaned alarms still cost `$0.10/mo` each!).
2. Keep `60-second` standard resolution for `95%` of alarms; reserve `10s/30s` high-res alarms only for latency-critical trading/API tier SLAs.
3. Combine Metric Math cleanly instead of duplicating multiple single-metric alarms where a single `% error rate` alarm is clearer and cheaper.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Delete Composite Alarms first (or child alarms independently)
aws cloudwatch delete-alarms --alarm-names "Prod-Platform-Critical-Composite" --region us-east-1
# 2. Delete Metric Alarms
aws cloudwatch delete-alarms --alarm-names \
  "ALB-5XX-Actionable-Alert" "ALB-5XX-Rate-Percent-High" \
  "SQS-OldestMessage-SLA-Breach" "SQS-DLQ-Depth-Alert" \
  "RDS-ReadReplica-Lag-High" "EC2-StatusCheck-AutoRecover" --region us-east-1
# 3. Delete SNS Topic if no longer used
aws sns delete-topic --topic-arn "$SNS_ARN" --region us-east-1
```

---

## 13. Competition Quick Notes

- **`WSC2024 Day 2 D2` (`1.00` Mark)**: Always create at least one valid, non-`INSUFFICIENT_DATA` CloudWatch Alarm in **`us-east-1`** monitoring your Day 2 ALB (`HTTPCode_ELB_5XX_Count` or `TargetResponseTime`), ECS service (`CPUUtilization`/`MemoryUtilization`), or RDS Aurora (`CPUUtilization`/`FreeableMemory`) connected to an SNS Topic!
- **`District M2 B06` & `State M1 S1-06` (Actionable ALB 5XX Alarms)**:
  - Use `HTTPCode_ELB_5XX_Count` (`Sum`, `60s`, `2 of 3`, `notBreaching`) or `% 5XX` Metric Math with `FILL(..., 0)`.
  - Put **Runbook URL + Dashboard URL** in `--alarm-description`.
  - Route to deduplicated **Standard SNS Topic** (Email + ChatOps).
- **`State M1 S1-04` & `S1-16` (SQS Alarms)**:
  - Primary Queue: **`ApproximateAgeOfOldestMessage`** (catches throttled Lambda with reserved concurrency 5!).
  - DLQ: **`ApproximateNumberOfMessagesVisible >= 1`** (`1 out of 1`, `notBreaching`).
- **`District M2 B09` & `State M1 S1-09` (RDS Read Replica)**: Alarm on `AWS/RDS` **`ReplicaLag`**.
- **Testing & Maintenance Commands**:
  ```bash
  aws cloudwatch set-alarm-state --alarm-name "<NAME>" --state-value ALARM --state-reason "Testing SNS alert" --region us-east-1
  aws cloudwatch disable-alarm-actions --alarm-names "<NAME>" --region us-east-1
  aws cloudwatch describe-alarms --region us-east-1 --query 'MetricAlarms[*].[AlarmName,StateValue,TreatMissingData]' --output table
  ```

---

## 14. Official References

- [Using Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [Evaluating an Alarm & Missing Data Treatment](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html#alarm-evaluation)
- [Creating Composite Alarms in CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html)
- [Using CloudWatch Anomaly Detection](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Anomaly_Detection.html)
- [Encrypting SNS Topics Used by CloudWatch Alarms (KMS Permissions)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/US_SetupSNS.html#setup-sns-kms)
- [AWS CLI v2 `put-metric-alarm` & `set-alarm-state` Reference](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/put-metric-alarm.html)
