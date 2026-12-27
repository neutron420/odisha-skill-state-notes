# AWS Billing and Cost Explorer

## 1. Introduction

**AWS Billing and Cost Explorer** encompasses AWS's financial visibility, attribution, alerting, and forecasting suite inside **AWS Billing and Cost Management**:
- **AWS Cost Explorer** (`aws ce`): Interactive and programmatic cost/usage analytics engine supporting up to 14 months of historical spend, 12-month ML forecasts, hourly resource-level granularity, and rightsizing recommendations.
- **Cost Allocation Tags**: Metadata keys (`env`, `owner`, `project`) explicitly activated for billing reports so spend maps cleanly to teams, projects, and environments (**IndiaSkills 2025 District M1 `A21`**).
- **AWS Budgets** (`aws budgets`): Threshold-based cost, usage, Reservation, and Savings Plans monitors that send alerts (Email/Amazon SNS) or trigger automated IAM/SCP/EC2/RDS remediation actions before overruns occur.
- **AWS Cost Anomaly Detection** (`aws ce`): Machine-learning spend anomaly detector that tracks sudden spikes (e.g., runaway NAT Gateway egress or accidental GPU launch) without brittle static thresholds.

### Purpose and Real-World Examples
- **Showback / Chargeback via Cost Allocation Tags (District M1 `A21`)**: Activate `env` and `owner` tags so management can filter costs between `env=state-level`, `env=dev`, and `env=prod` and enforce team accountability rather than relying on an opaque monthly invoice (`A21`).
- **Exposing Hidden Network Egress & NAT Gateway Charges**: Many engineers wonder why **`EC2-Other`** and **`AWS Data Transfer`** spike even with tiny `t3.micro` instances. Cost Explorer's **`Usage Type`** dimension pinpoints exact culprits like `USE1-NatGateway-Hours` (`$0.045/hr`), `USE1-NatGateway-Bytes` (`$0.045/GB`), `USE1-DataTransfer-Out-Bytes` (`$0.09/GB`), and `USE1-DataTransfer-Regional-Bytes` (cross-AZ traffic at `$0.01/GB` each way).
- **Competition & Exam Use Cases**:
  - Track hourly burn rate in `us-east-1` to protect your **WSC2024 Cost Ratio (`0.2 <= [CR] <= 1.0`)**.
  - Set a `$10` or `$25` AWS Budget alarm on personal/practice AWS accounts so forgotten NAT Gateways, NATed RDS backups, or EBS volumes never cause surprise charges.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| **Cost Explorer UI, Cost Anomaly Detection, and first 2 Budgets are free** | **Cost Explorer API (`aws ce`) costs `$0.01` per paginated request** — polling `get-cost-and-usage` in tight loops incurs charges |
| **Deep filtering by Service, Usage Type, Operation, Region, and Tags** exposes egress & NAT costs immediately | **Cost Allocation Tags are forward-only** — newly activated tags take up to 24 hours to appear and never backfill historical bills |
| **ML-powered Cost Anomaly Detection** catches unexpected NAT/egress/crypto-mining spikes automatically | **Billing data lags 8–24 hours** — Cost Explorer is not real-time to the minute (use CloudWatch Billing Alarms or live resource inventory during 3-hour timed rounds) |
| **Consolidated Organization view** rolls up all member accounts into the Management Account | **Requires explicit Root Account setting** (`IAM user and role access to Billing information`) before IAM roles/users can open Billing Console |

### When to Use vs. When NOT to Use
- **Use AWS Billing, Cost Explorer, Budgets, and Anomaly Detection when**: tracking live post-deployment AWS spend, isolating `NatGateway-Bytes` / `DataTransfer-Out` costs, attributing costs by `env`/`owner` tags (`A21`), or setting proactive spend alerts.
- **Do NOT use Cost Explorer when**: estimating greenfield workloads *before* deployment (use [AWS Pricing Calculator](./aws-pricing-calculator.md)) or expecting **second-by-second** updates during a 4-hour timed competition (inspect active running instances/NATs directly via EC2/RDS/ECS CLI!).

---

## 2. Architecture

AWS Billing & Cost Explorer operates as a **global control-plane financial metering pipeline** anchored in **`us-east-1`** (`ce.us-east-1.amazonaws.com` and `budgets.amazonaws.com`).

```mermaid
flowchart TD
    Services["AWS Services (EC2, NAT GW, S3, RDS, ECS, Data Transfer)"] -->|"Emits Hourly Usage & Tag Metadata"| Meter["AWS Metering & Billing Pipeline"]
    Meter -->|"Activates User & AWS Tags"| CAT["Cost Allocation Tags (env, owner, aws:createdBy)"]
    CAT -->|"Enriches Hourly Line Items"| CE["AWS Cost Explorer Engine (us-east-1 Global Endpoint)"]

    CE -->|"UI Charts & Usage Type Breakdown"| Console["Billing & Cost Management Console"]
    CE -->|"Paid API ($0.01 / request)"| CLI["AWS CLI v2 (aws ce)"]
    CE -->|"ML Spend Baseline"| CAD["AWS Cost Anomaly Detection (Monitors + Subscriptions)"]

    Meter -->|"Evaluates Actual & Forecast Spend"| BUD["AWS Budgets (Cost / Usage / RI / SP)"]
    BUD -->|"Threshold Breached (80% Actual / 100% Forecast)"| SNS["Amazon SNS Topic (SSE-KMS)"]
    CAD -->|"Spend Spike Detected"| SNS
    SNS -->|"Alert / Auto-Remediate"| OPS["Email / Slack / Lambda Guardrail"]
```

### Internal Mechanics
1. **Billing Metering & Data Feed**: AWS meters every service SKU (e.g., `BoxUsage:t3.micro`, `NatGateway-Hours`, `NatGateway-Bytes`, `DataTransfer-Out-Bytes`) and attaches active **Cost Allocation Tags**.
2. **Cost Allocation Tag Pipeline**: Two tag classes exist—**AWS-generated** (`aws:createdBy`) and **User-defined** (`env`, `owner`, `Name`). Tags become visible for billing reports **only after activation** and apply forward from activation time.
3. **Cost Explorer Engine**: Aggregates 14 months of daily/monthly data (plus optional 14 days of hourly/resource-level granularity) and computes statistical spend forecasts.
4. **AWS Budgets & Cost Anomaly Detection**:
   - **Budgets** evaluate spend roughly every 8–12 hours against fixed or dynamic monthly limits (`ACTUAL` and `FORECASTED`).
   - **Anomaly Detection** evaluates daily spend patterns per AWS service (`DIMENSIONAL`) or filtered tag/account (`CUSTOM`) and emits alerts via `DAILY`, `WEEKLY`, or `IMMEDIATE` SNS/email summaries.

---

## 3. Prerequisites

- **Root Account Setting (CRITICAL)**: By default on new standalone AWS accounts, IAM users and roles—even with `AdministratorAccess`—are **denied access to Billing Console** until the Root user enables **Account -> IAM user and role access to Billing information -> Activate IAM Access**. *(In AWS Organizations / Lab environments like `LabRole` or `HengHaTeamRole`, billing visibility may already be delegated or intentionally restricted at the SCP/Lab account boundary.)*
- **Global Control-Plane Endpoint Region**: Both **`aws ce`** and **`aws budgets`** require **`--region us-east-1`** regardless of where resources run.
- **Required IAM Permissions**:
  - Read-only viewing: `ce:GetCostAndUsage`, `ce:GetCostForecast`, `ce:GetDimensionValues`, `ce:ListCostAllocationTags`, `budgets:ViewBudget`, `ce:GetAnomalies`, `aws-portal:ViewBilling` / `billing:GetBillingData`.
  - Management: `ce:UpdateCostAllocationTagsStatus`, `ce:CreateAnomalyMonitor`, `ce:CreateAnomalySubscription`, `budgets:ModifyBudget` (`create-budget`, `delete-budget`), `sns:Publish` (for budget SNS targets).
- **Resource Tagging Prerequisite**: Resources must already carry consistent tags (`env=state-level`, `owner=<competitor-id>`) created via [AWS Resource Groups & Tag Editor](./aws-resource-groups.md) or IaC before activating those keys as Cost Allocation Tags.

---

## 4. AWS Console: Complete Implementation

### Part A — Enable Cost Explorer & Activate Cost Allocation Tags (`District M1 A21`)

1. **Open Billing and Cost Management**:
   - Sign in to the AWS Console and search **`Billing and Cost Management`**.
2. **Enable Cost Explorer (First-Time Accounts)**:
   - In the left menu under **Cost Analysis**, click **Cost Explorer**.
   - If not yet enabled, click **Enable Cost Explorer**. *(Wait up to 24 hours for historical/initial data backfill.)*
3. **Activate User-Defined Cost Allocation Tags**:
   - In the left navigation pane under **Cost Organization**, click **Cost allocation tags**.
   - Select the **User-defined cost allocation tags** tab.
   - Search for **`env`** and **`owner`** (plus `Name` or `project` if used).
   - Check the boxes next to **`env`** and **`owner`** -> Click **Activate**.
   - Also check **AWS-generated cost allocation tags** -> Activate **`aws:createdBy`** (tracks which IAM role/user launched each costly resource!).
   - *Why*: Tags applied in EC2/S3/Tag Editor remain invisible in Cost Explorer until explicitly marked **`Active`** here.

### Part B — Track Network Egress & NAT Gateway Charges in Cost Explorer

1. **Open Cost Explorer**:
   - Click **Cost Explorer -> Launch Cost Explorer**.
2. **Inspect NAT Gateway Charges (`EC2-Other`)**:
   - **Time Range**: Last `30 days` (or `Month-to-date`), **Granularity**: `Daily`.
   - **Group by**: Select **`Usage type`**.
   - In the right **Filters** panel -> **Service** -> Check **`EC2-Other`** and **`AWS Data Transfer`**.
   - Inspect the stacked chart/table for:
     - `USE1-NatGateway-Hours` -> Hourly fixed burn of NAT Gateways (`$0.045/hr` each).
     - `USE1-NatGateway-Bytes` -> Per-GB traffic processed through NAT Gateways (`$0.045/GB`—usually S3/ECR pulls missing VPC Endpoints!).
     - `USE1-DataTransfer-Out-Bytes` -> Internet egress (`$0.09/GB`).
     - `USE1-DataTransfer-Regional-Bytes` -> Cross-AZ traffic (`$0.01/GB` each way).
3. **Group Spend by Cost Allocation Tag**:
   - Switch **Group by** to **`Tag`** -> Select **`env`** (or **`owner`**).
   - Click **Save to report library** -> Name it `Competition-Egress-And-Tag-Audit`.

### Part C — Configure AWS Budgets Alert & Cost Anomaly Detection

1. **Create an AWS Budget**:
   - Left menu under **Budgets and Planning** -> Click **Budgets** -> **Create a budget**.
   - Choose **Customize (advanced)** -> **Cost budget** -> **Next**.
   - **Budget name**: `competition-monthly-guardrail`.
   - **Period**: `Monthly` | **Budget renewal type**: `Recurring budget`.
   - **Budgeted amount**: `25.00` USD (or appropriate threshold from Pricing Calculator).
   - **Scope** *(optional)*: Filter by `Tag` (`env=state-level`) or leave unfiltered for full-account protection.
   - Click **Next** -> **Add an alert threshold**:
     - Alert 1: **`80%`** of budgeted amount (`$20.00`), Trigger: **`Actual`**, Email recipients: `finops@example.com`, **Amazon SNS ARN**: `arn:aws:sns:us-east-1:<ACCOUNT_ID>:<BUDGET_TOPIC>`.
     - Alert 2: **`100%`** of budgeted amount (`$25.00`), Trigger: **`Forecasted`**.
   - Click **Next** -> Review -> **Create budget**.
2. **Create a Cost Anomaly Detection Monitor & Alert Subscription**:
   - Left menu under **Cost Analysis** -> Click **Cost Anomaly Detection**.
   - Click **Create monitor** -> Choose **AWS services** (recommended single dimensional monitor covering all services automatically) -> Name: `All-Services-Anomaly-Monitor` -> **Next**.
   - Configure **Alert subscription**:
     - **Name**: `Daily-Egress-Spike-Alerts`
     - **Threshold**: Alert when **Dollar impact > `$5.00`** (or `$10.00` / `10%` above expected baseline).
     - **Frequency**: `Daily summary` (or `Individual alerts` via SNS for immediate push!).
     - **Recipients**: Enter email or SNS topic ARN -> Click **Create monitor**.

---

## 5. AWS CLI: Complete Implementation

All `aws ce` and `aws budgets` commands run against **`--region us-east-1`** and capture `<ACCOUNT_ID>` dynamically.

> **Cost Caution**: Each call to `aws ce get-cost-and-usage`, `get-cost-forecast`, or `get-dimension-values` incurs **$0.01 per paginated request**. Avoid running these inside continuous `watch` loops!

### Step 1: Verify Identity & Account ID
```bash
aws sts get-caller-identity --region us-east-1
```
- **Capture**: Save `Account` as `<ACCOUNT_ID>` (12-digit string, required by `aws budgets`).

### Step 2: List & Activate Cost Allocation Tags (`aws ce`)
```bash
# 1. List existing User-Defined Cost Allocation Tags and their current status
aws ce list-cost-allocation-tags \
  --region us-east-1 \
  --type "UserDefined" \
  --output table

# 2. Activate 'env' and 'owner' for Cost Explorer & Billing attribution
aws ce update-cost-allocation-tags-status \
  --region us-east-1 \
  --cost-allocation-tags-status \
    TagKey=env,Status=Active \
    TagKey=owner,Status=Active
```
- **Parameters**:
  - `--type "UserDefined"`: Filters customer tags vs `AWSGenerated` (`aws:createdBy`).
  - `--cost-allocation-tags-status`: Batch updates up to 20 tag keys (`Active` or `Inactive`).
- **Expected output**:
```json
{
    "Errors": []
}
```

### Step 3: Query Spend by Service, Tag, and NAT/Egress Usage Type
```bash
# 1. Monthly cost breakdown grouped by AWS Service (replace dates with current month)
aws ce get-cost-and-usage \
  --region us-east-1 \
  --time-period Start=2026-12-01,End=2026-12-28 \
  --granularity MONTHLY \
  --metrics "UnblendedCost" "UsageQuantity" \
  --group-by Type=DIMENSION,Key=SERVICE \
  --output json

# 2. Specifically audit NAT Gateway & Network Egress charges grouped by USAGE_TYPE
cat << 'EOF' > ce-egress-filter.json
{
  "Dimensions": {
    "Key": "SERVICE",
    "Values": ["EC2 - Other", "AWS Data Transfer", "Amazon Virtual Private Cloud"]
  }
}
EOF

aws ce get-cost-and-usage \
  --region us-east-1 \
  --time-period Start=2026-12-01,End=2026-12-28 \
  --granularity DAILY \
  --metrics "UnblendedCost" "UsageQuantity" \
  --filter file://ce-egress-filter.json \
  --group-by Type=DIMENSION,Key=USAGE_TYPE \
  --query "ResultsByTime[*].{Date:TimePeriod.Start,Items:Groups[?Metrics.UnblendedCost.Amount!='0'].{UsageType:Keys[0],USD:Metrics.UnblendedCost.Amount,Qty:Metrics.UsageQuantity.Amount}}" \
  --output json

# 3. Filter and group spend by Cost Allocation Tag ('env')
aws ce get-cost-and-usage \
  --region us-east-1 \
  --time-period Start=2026-12-01,End=2026-12-28 \
  --granularity MONTHLY \
  --metrics "UnblendedCost" \
  --group-by Type=TAG,Key=env \
  --output table
```
- **Parameters**:
  - `--time-period`: `Start` inclusive, `End` exclusive (`YYYY-MM-DD`).
  - `--granularity`: `HOURLY`, `DAILY`, or `MONTHLY`.
  - `--metrics`: `UnblendedCost`, `BlendedCost`, `AmortizedCost`, `UsageQuantity`.
  - `--group-by`: Up to 2 group dimensions (`SERVICE`, `USAGE_TYPE`, `REGION`, `TAG`).
- **Expected output (excerpt)**:
  - Shows `USE1-NatGateway-Hours`, `USE1-NatGateway-Bytes`, `USE1-DataTransfer-Out-Bytes` amounts in USD and GB/Hours.

### Step 4: Create an AWS Budget with 80% Actual & 100% Forecast SNS/Email Alerts
Create `budget.json`:
```json
{
  "BudgetName": "competition-monthly-guardrail",
  "BudgetLimit": {
    "Amount": "25",
    "Unit": "USD"
  },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST",
  "CostTypes": {
    "IncludeTax": true,
    "IncludeSubscription": true,
    "UseBlended": false,
    "IncludeRefund": false,
    "IncludeCredit": false
  }
}
```
Create `budget-notifications.json`:
```json
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 80,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [
      {
        "SubscriptionType": "SNS",
        "Address": "arn:aws:sns:us-east-1:<ACCOUNT_ID>:<BUDGET_SNS_TOPIC>"
      }
    ]
  },
  {
    "Notification": {
      "NotificationType": "FORECASTED",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 100,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [
      {
        "SubscriptionType": "EMAIL",
        "Address": "alerts@example.com"
      }
    ]
  }
]
```
```bash
aws budgets create-budget \
  --region us-east-1 \
  --account-id "<ACCOUNT_ID>" \
  --budget file://budget.json \
  --notifications-with-subscribers file://budget-notifications.json
```
- **Parameters**:
  - `--account-id`: 12-digit `<ACCOUNT_ID>` (mandatory for `aws budgets`).
  - `--budget`: Defines limit (`$25 USD`), period (`MONTHLY`), and type (`COST`).
  - `--notifications-with-subscribers`: Up to 10 threshold notifications per budget (`ACTUAL` / `FORECASTED`).
- **Expected output**: Empty HTTP 200 success (verify immediately via `aws budgets describe-budgets`).

### Step 5: Create a Cost Anomaly Monitor & Subscription (`aws ce`)
```bash
# 1. Create a Dimensional Monitor covering all AWS services
aws ce create-anomaly-monitor \
  --region us-east-1 \
  --anomaly-monitor '{
    "MonitorName": "All-Services-Anomaly-Monitor",
    "MonitorType": "DIMENSIONAL",
    "MonitorDimension": "SERVICE"
  }'
```
- **Expected output**:
```json
{
    "MonitorArn": "arn:aws:ce::<ACCOUNT_ID>:anomalymonitor/<MONITOR_UUID>"
}
```
- **Capture**: Save `MonitorArn` as `<MONITOR_ARN>`.

```bash
# 2. Subscribe an SNS topic or email to anomalies exceeding $5 USD impact
aws ce create-anomaly-subscription \
  --region us-east-1 \
  --anomaly-subscription '{
    "SubscriptionName": "Daily-Spend-Spike-Alert",
    "MonitorArnList": ["<MONITOR_ARN>"],
    "Subscribers": [
      {
        "Type": "SNS",
        "Address": "arn:aws:sns:us-east-1:<ACCOUNT_ID>:<BUDGET_SNS_TOPIC>"
      }
    ],
    "Threshold": 5.0,
    "Frequency": "IMMEDIATE"
  }'
```
- **Note**: `IMMEDIATE` frequency is supported **only with SNS subscribers** (`EMAIL` requires `DAILY` or `WEEKLY`).
- **Capture**: Save `SubscriptionArn` as `<SUBSCRIPTION_ARN>`.

### Step 6: Inspect Rightsizing Recommendations, Forecast & Cleanup
```bash
# Check EC2 rightsizing recommendations & 30-day cost forecast
aws ce get-rightsizing-recommendation --region us-east-1 --service "AmazonEC2"
aws ce get-cost-forecast --region us-east-1 \
  --time-period Start=2026-12-28,End=2027-01-27 \
  --metric "UNBLENDED_COST" --granularity "MONTHLY"

# Cleanup Budgets and Anomaly resources in dependency order (Subscription -> Monitor -> Budget)
aws ce delete-anomaly-subscription --region us-east-1 --subscription-arn "<SUBSCRIPTION_ARN>"
aws ce delete-anomaly-monitor --region us-east-1 --monitor-arn "<MONITOR_ARN>"
aws budgets delete-budget --region us-east-1 --account-id "<ACCOUNT_ID>" --budget-name "competition-monthly-guardrail"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: AWS Cost Explorer, Cost Allocation Tags, AWS Budgets, and Cost Anomaly Detection are **AWS-managed global financial governance services** running continuously in the control plane—there are no EC2 instances or containers to start/stop/reboot.

| Lifecycle Stage | Action | State Transitions & Timing |
|---|---|---|
| **1. Enable** | Enable **IAM Access to Billing** (Root) + **Enable Cost Explorer** | **Irreversible activation** for Cost Explorer (no monthly fee; starts building 14-month history; initial load takes up to 24 hours). |
| **2. Tag Activation** | `update-cost-allocation-tags-status` (`Inactive` -> `Active`) | Applies **forward-only** from activation date; takes up to 24 hours for tags to appear in Cost Explorer `TAG` group-by. |
| **3. Configure Alerts** | `create-budget`, `create-anomaly-monitor`, `create-anomaly-subscription` | Active immediately; Budgets evaluate every 8–12 hours, Anomaly Detection evaluates 1–3x daily (and within ~24h for initial ML baseline). |
| **4. Suspend / Disable** | Deactivate unused tag (`Status=Inactive`) or delete unused Budgets/Subscriptions | Deactivating a Cost Allocation Tag stops tracking that key in future billing data while preserving past reports. |
| **5. Start / Stop / Restart** | **N/A** (Control plane) | Note: **AWS Budget Actions** can *trigger* Start/Stop on EC2/RDS or apply restrictive IAM policies automatically when a budget threshold triggers! |
| **6. Delete** | `delete-anomaly-subscription`, `delete-anomaly-monitor`, `delete-budget` | Cleanly removes alerting objects without affecting underlying AWS compute/storage workloads. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    RG["AWS Resource Groups & Tag Editor (env, owner)"] -->|"Standardized Resource Tags"| CAT["Cost Allocation Tags (Activated in Billing)"]
    CAT -->|"Tag-Attributed Spend"| CE["AWS Cost Explorer"]
    BUD["AWS Budgets & Cost Anomaly Detection"] -->|"Threshold / Spike Alert"| SNS["Amazon SNS (SSE-KMS)"]
    SNS -->|"Notify Team"| EMAIL["Email / Slack (AWS Chatbot)"]
    SNS -->|"Automated Cost Guardrail"| LAMBDA["AWS Lambda / IAM Budget Action (Stop Idle EC2)"]
    CE -->|"Exposes High NatGateway-Bytes"| VPCE["VPC Gateway Endpoints & CloudFront"]
```

### Integration 1: AWS Billing / Budgets + Amazon SNS (+ Budget Actions Auto-Remediation)
- **Source**: AWS Budgets (`competition-monthly-guardrail`) and Cost Anomaly Detection (`<MONITOR_ARN>`).
- **Destination**: **Amazon SNS** topic (`arn:aws:sns:us-east-1:<ACCOUNT_ID>:<BUDGET_SNS_TOPIC>`) -> Email / AWS Chatbot / Lambda.
- **Purpose**: Guarantees immediate alerting—and optional automated containment—when runaway egress, idle NAT Gateways, or oversized instances threaten budgets.
- **Prerequisites**: SNS topic in **`us-east-1`** with an **SNS Topic Policy** permitting `budgets.amazonaws.com` and `costalerts.amazonaws.com` to call `sns:Publish`! *(If SNS uses KMS encryption, the KMS Key Policy must ALSO allow `budgets.amazonaws.com` and `costalerts.amazonaws.com` to call `kms:GenerateDataKey*` and `kms:Decrypt`!)*
- **Required SNS Topic Policy Statement**:
  ```json
  {
    "Sid": "AllowBudgetsAndAnomalyAlerts",
    "Effect": "Allow",
    "Principal": {
      "Service": ["budgets.amazonaws.com", "costalerts.amazonaws.com"]
    },
    "Action": "SNS:Publish",
    "Resource": "arn:aws:sns:us-east-1:<ACCOUNT_ID>:<BUDGET_SNS_TOPIC>"
  }
  ```
- **Testing & Troubleshooting**: Create a temporary `$0.01` budget or inspect SNS `NumberOfNotificationsDelivered` / `NumberOfNotificationsFailed` in CloudWatch; delivery failure almost always stems from missing `costalerts.amazonaws.com`/`budgets.amazonaws.com` permissions on the SNS Topic Policy or KMS Key Policy.

### Integration 2: Cost Explorer (`USAGE_TYPE`) + VPC Endpoints / NAT Gateway
- **Source**: Cost Explorer report filtered by `Service = EC2 - Other` and `AWS Data Transfer`.
- **Destination**: Network architecture remediation in [VPC Endpoints](../02-Networking/vpc-endpoints.md) and [NAT Gateway](../02-Networking/nat-gateway.md).
- **Purpose**: Identifies exact `NatGateway-Bytes` (`$0.045/GB`) and `DataTransfer-Out-Bytes` (`$0.09/GB`) leaks caused by private subnets pulling ECR/S3/DynamoDB over NAT Gateway instead of **S3 & DynamoDB Gateway Endpoints (`$0.00`)** and **CloudFront (`1 TB` free egress)**.
- **CLI Check**: Compare `USE1-NatGateway-Bytes` usage quantity daily before and after attaching Gateway Endpoints to Private Route Tables.

### Integration 3: Resource Groups Tagging (`env`, `owner`) -> Cost Allocation Tags
- **Source**: Consistent resource tags applied via [AWS Resource Groups & Tag Editor](./aws-resource-groups.md).
- **Destination**: Cost Explorer `Group by -> Tag` and AWS Budgets Cost Filters.
- **Purpose**: Maps every dollar spent back to `env=state-level` or `owner=<competitor-id>` (**District M1 `A21`**) and isolates untagged `NoTagKey` shadow infrastructure.

---

## 8. Security and Encryption

### Billing Access Isolation & Data Protection
- **Encryption in Transit**: All Billing Console sessions, `aws ce`, and `aws budgets` APIs enforce **HTTPS (TLS 1.2+)** via SigV4 against `us-east-1`.
- **Encryption at Rest**: Cost Explorer datasets, Budgets configurations, and Cost Anomaly Detection state are encrypted at rest by AWS-managed keys. If you export **AWS Cost and Usage Reports (CUR / Data Exports)** to an **Amazon S3 bucket**, configure **SSE-S3 or SSE-KMS** default encryption, **S3 Versioning**, and **Block Public Access ON**.
- **Root-Controlled IAM Billing Delegation**: By default, IAM users/roles cannot read Billing/Cost Explorer even with `AdministratorAccess` until Root enables **IAM User and Role Access to Billing Information**. Never share Root credentials—enable IAM Billing Access once with MFA on Root, then manage FinOps strictly through dedicated IAM roles (`AWSBillingReadOnlyAccess` or custom `ce:Get*`/`budgets:ViewBudget`).
- **Budget Actions Least Privilege**: If using automated AWS Budget Actions (e.g., applying a deny policy or stopping EC2 instances at 100% budget), grant the **Budget Action IAM Execution Role** narrow permissions scoped strictly to target non-critical tags/environments so a misconfigured budget never halts production databases!

### Security Checklist
- **[Mandatory]** Keep **IAM User and Role Access to Billing** tightly controlled via least-privilege IAM policies (`ce:*`, `budgets:*`, `billing:*`)—never use the AWS Root account for daily cost monitoring.
- **[Mandatory]** Enforce **HTTPS/TLS** on all billing API calls and enable **Block Public Access + Encryption (`SSE-S3`/`SSE-KMS`)** on any S3 bucket receiving Cost & Usage Reports (CUR).
- **[Recommended]** Encrypt Amazon SNS alert topics with **AWS KMS (`SSE-KMS`)** and explicitly grant `budgets.amazonaws.com` and `costalerts.amazonaws.com` `kms:GenerateDataKey*` + `kms:Decrypt` in the KMS Key Policy.
- **[Recommended]** Enable **AWS CloudTrail** management event auditing in `us-east-1` for `CreateBudget`, `DeleteBudget`, `UpdateCostAllocationTagsStatus`, and `CreateAnomalyMonitor`.
- **[Optional]** Enable **Amazon CloudWatch Billing Alarms** (`AWS/Billing` metric `EstimatedCharges` in `us-east-1`, requires Billing Alerts toggle in Billing Preferences) alongside AWS Budgets for dual-layer alerting.
- **[Competition-Specific]** In AWS Academy / WSC2024 temporary accounts (`LabRole` / `HengHaTeamRole`), billing portal access may be intentionally restricted by competition organizers—never attempt to bypass SCPs/IAM boundaries; instead use Cloud Raiser **ScoreEvents** and direct CLI resource inventory (`ec2`, `rds`, `ecs`, `nat`) to verify `[CR] <= 1.0`.

---

## 9. Monitoring

- **CloudWatch Billing Metrics (`AWS/Billing` — `us-east-1` only)**:
  - Enable **Receive Billing Alerts** in **Billing Preferences** -> Creates `EstimatedCharges` metric in `us-east-1` (updated roughly every 4–6 hours).
  - Create CloudWatch Alarm on `EstimatedCharges > $25` -> SNS notification.
- **AWS Cost Anomaly Detection Metrics & History**:
  - Query detected anomalies programmatically:
    ```bash
    aws ce get-anomalies --region us-east-1 \
      --date-interval StartDate=2026-12-01,EndDate=2026-12-28 \
      --output table
    ```
- **AWS Budgets History**: Inspect `aws budgets describe-budget-performance-history` to audit past months' actual vs. budgeted limits.
- **AWS CloudTrail**: Audit all `ce.amazonaws.com` and `budgets.amazonaws.com` API events in `us-east-1`.

---

## 10. Verification

1. **Verify Cost Allocation Tags Are Active**:
   ```bash
   aws ce list-cost-allocation-tags --region us-east-1 --status Active --output table
   ```
   - **Expected Output**: Lists `env`, `owner` (and `aws:createdBy` if enabled) with `Status: Active`.
2. **Verify Budgets & Anomaly Monitors Exist**:
   ```bash
   aws budgets describe-budgets --region us-east-1 --account-id "<ACCOUNT_ID>" --output table
   aws ce get-anomaly-monitors --region us-east-1 --output table
   aws ce get-anomaly-subscriptions --region us-east-1 --output table
   ```
   - **Expected Output**: Shows `competition-monthly-guardrail` with `BudgetLimit: 25 USD` and `All-Services-Anomaly-Monitor` attached to `Daily-Spend-Spike-Alert`.
3. **Failure Indicators**:
   - `AccessDeniedException` on `aws ce` or `aws budgets` -> IAM Billing Access not enabled on Root, or IAM role lacks `ce:*`/`budgets:*` (expected in restricted sandbox `LabRole`).
   - Tag missing from `list-cost-allocation-tags` -> Either zero resources in the account carry that tag key yet, or `<24 hours` have elapsed since first tagging.

---

## 11. Troubleshooting

### Case 1: Newly Activated Cost Allocation Tag (`env`, `owner`) Shows `$0` or `NoTagKey` in Cost Explorer
- **Symptom**: You tagged EC2/S3/DynamoDB resources with `env=state-level`, activated `env` in Billing Console, yet today's Cost Explorer query puts all costs under `No tag key`.
- **Diagnosis**: Cost Allocation Tags require up to **24 hours** to propagate after activation and **never apply retroactively** to previous days' usage.
- **Diagnostic Commands**:
  ```bash
  aws ce list-cost-allocation-tags --region us-east-1 --tag-keys "env" "owner"
  aws resourcegroupstaggingapi get-resources --region us-east-1 --tag-filters "Key=env,Values=state-level"
  ```
- **Root Cause**: Timing propagation window (<24h), case mismatch (`Env` vs `env`), or resource type doesn't support billing tags (e.g., Data Transfer / some shared networking line items).
- **Fix**: Ensure exact lowercase tag keys on resources, verify `Status: Active` in `list-cost-allocation-tags`, and filter Cost Explorer starting **after** the activation date.
- **Verification**: Check Cost Explorer `Group by -> Tag -> env` after 24 hours.

### Case 2: `AccessDeniedException` When Opening Cost Explorer or Running `aws ce` / `aws budgets`
- **Symptom**: IAM Admin user/role gets `User: arn:aws:iam::... is not authorized to access Billing` or `AccessDeniedException`.
- **Diagnosis**: Root account setting **IAM User and Role Access to Billing Information** is disabled (or Organization SCP blocks billing APIs, common in AWS Academy `LabRole`).
- **Diagnostic Commands**:
  ```bash
  aws sts get-caller-identity --region us-east-1
  ```
- **Root Cause**: AWS separates Billing Console authorization from standard IAM `AdministratorAccess` until Root opts in via **Account Settings**.
- **Fix**: On standalone/personal accounts, sign in once as Root -> **Account -> IAM user and role access to Billing information -> Edit -> Activate IAM Access** -> Sign out of Root. *(In competition accounts where Root is unavailable, do NOT attempt workarounds—rely on Cloud Raiser ScoreEvents and `aws pricing` + active resource counts.)*
- **Verification**: Re-run `aws budgets describe-budgets --region us-east-1 --account-id <ACCOUNT_ID>`.

### Case 3: Unexpected Bill Spike in `EC2 - Other` and `AWS Data Transfer`
- **Symptom**: Cost Anomaly Detection or Budget alarm fires even though EC2 compute is just a `t3.micro`.
- **Diagnosis**: NAT Gateway hourly/byte charges or cross-AZ/Internet egress drove the bill.
- **Diagnostic Commands**:
  ```bash
  aws ce get-cost-and-usage --region us-east-1 \
    --time-period Start=2026-12-01,End=2026-12-28 --granularity MONTHLY \
    --metrics "UnblendedCost" "UsageQuantity" \
    --filter file://ce-egress-filter.json \
    --group-by Type=DIMENSION,Key=USAGE_TYPE
  aws ec2 describe-nat-gateways --region us-east-1 --filter "Name=state,Values=available"
  ```
- **Root Cause**: Heavy S3/ECR downloads routed through NAT Gateway (`$0.045/GB`), multiple idle NAT Gateways (`$32.85/mo` each), or chatty cross-AZ DB/cache traffic (`USE1-DataTransfer-Regional-Bytes`).
- **Fix**: Attach free **S3 and DynamoDB VPC Gateway Endpoints** to private route tables, delete unused NAT Gateways, serve public static assets via **CloudFront**, and verify EC2/ECS/RDS AZ locality where appropriate.
- **Verification**: Monitor `USE1-NatGateway-Bytes` drop to near-zero over the next 24–48 hours in Cost Explorer.

### Case 4: Budget / Anomaly Alerts Never Arrive at Encrypted SNS Topic
- **Symptom**: Budget breached `80%`, yet no Slack/Email notification arrived via SNS.
- **Diagnosis**: Missing `budgets.amazonaws.com` / `costalerts.amazonaws.com` permission on either the **SNS Topic Policy** or the **SNS KMS Key Policy**.
- **Diagnostic Commands**:
  ```bash
  aws sns get-topic-attributes --region us-east-1 --topic-arn "arn:aws:sns:us-east-1:<ACCOUNT_ID>:<BUDGET_SNS_TOPIC>"
  ```
- **Root Cause**: Default SNS Topic Policy only allows the account owner, blocking AWS Budgets and Cost Anomaly Detection service principals; KMS SSE on SNS adds a second mandatory key-policy gate.
- **Fix**: Add `Service: ["budgets.amazonaws.com", "costalerts.amazonaws.com"]` to the SNS Topic Policy (`SNS:Publish`) and KMS Key Policy (`kms:GenerateDataKey*`, `kms:Decrypt`).
- **Verification**: Inspect CloudWatch metric `NumberOfNotificationsDelivered` on the SNS topic after test trigger.

---

## 12. Cost and Cleanup

### Pricing Model & Billing Traps

| Component | Cost | Billing Trap to Avoid |
|---|---|---|
| **Cost Explorer (Web UI)** | **$0.00** (Free) | Free in Console—use Console UI for interactive exploration |
| **Cost Explorer API (`aws ce`)** | **$0.01 per paginated request** | **TRAP**: Never put `aws ce get-cost-and-usage` inside automated polling scripts or cron jobs running every minute! |
| **AWS Cost Anomaly Detection** | **$0.00** (Free) | Free monitors and SNS/Email alerts |
| **AWS Budgets (Alert-only)** | First **2 budgets free** (`$0.02/day` per additional budget) | **TRAP**: Budgets with **Budget Actions** cost `$0.10/day` after the first 2 action-enabled budgets free/month |
| **Cost Allocation Tags** | **$0.00** (Free) | Only tag management/reports; zero charge per tag |

### Cleanup Commands
```bash
# Clean up Anomaly Subscription -> Anomaly Monitor -> AWS Budget
aws ce delete-anomaly-subscription --region us-east-1 --subscription-arn "<SUBSCRIPTION_ARN>"
aws ce delete-anomaly-monitor --region us-east-1 --monitor-arn "<MONITOR_ARN>"
aws budgets delete-budget --region us-east-1 --account-id "<ACCOUNT_ID>" --budget-name "competition-monthly-guardrail"
```

---

## 13. Competition Quick Notes

- **District M1 `A21`**: Tags + Cost Allocation Reports map spend to projects/teams/environments, enabling accountability and budget guardrails (`env`, `owner`).
- **District M1 `A10`**: Watch `AWS Data Transfer` (`DataTransfer-Out-Bytes`) and `EC2-Other` (`NatGateway-Bytes`)—egress and NAT Gateway processing are the #1 hidden cloud cost leaks!
- **Global Billing Region Rule**: Always run `aws ce` and `aws budgets` with **`--region us-east-1`**.
- **Timed Competition Cost Survival Check (When Cost Explorer Lag Is 8–24h)**:
  During a 3-to-4 hour WSC2024 day, Cost Explorer won't reflect changes instantly—audit your live hourly cost footprint directly via CLI before scoring freezes:
  ```bash
  # Instant live inventory of main Cost Ratio [CR] drivers in us-east-1
  aws ec2 describe-instances --region us-east-1 --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].{ID:InstanceId,Type:InstanceType}" --output table
  aws ec2 describe-nat-gateways --region us-east-1 --filter "Name=state,Values=available" --query "NatGateways[*].NatGatewayId" --output table
  aws rds describe-db-instances --region us-east-1 --query "DBInstances[*].{ID:DBInstanceIdentifier,Class:DBInstanceClass,MultiAZ:MultiAZ}" --output table
  aws ecs list-services --region us-east-1 --cluster <CLUSTER_NAME>
  ```
- **Evaluation Checklist**:
  - [ ] Mandatory tags (`env`, `owner`) applied across resources and activated as Cost Allocation Tags (`Active`).
  - [ ] Zero idle NAT Gateways, unattached EIPs, or oversized EC2/RDS/Redshift instances inflating `[CR]`.
  - [ ] S3 & DynamoDB VPC Gateway Endpoints deployed to eliminate `NatGateway-Bytes` fees.
  - [ ] Budgets (`80%` Actual / `100%` Forecast) and Cost Anomaly Detection active on persistent accounts.

---

## 14. Official References

- [AWS Billing and Cost Management User Guide](https://docs.aws.amazon.com/awsbillingandcostmanagement/latest/userguide/)
- [Analyzing Your Costs and Usage with AWS Cost Explorer](https://docs.aws.amazon.com/awsbillingandcostmanagement/latest/userguide/ce-what-is.html)
- [Using Cost Allocation Tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
- [Managing Costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Detecting Unusual Spend with AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [AWS CLI v2 Reference — `ce`](https://docs.aws.amazon.com/cli/latest/reference/ce/index.html)
- [AWS CLI v2 Reference — `budgets`](https://docs.aws.amazon.com/cli/latest/reference/budgets/index.html)
- Related Handbook Guides: [AWS Resource Groups](./aws-resource-groups.md) | [AWS Pricing Calculator](./aws-pricing-calculator.md) | [AWS Well-Architected Framework](./aws-well-architected-framework.md)
