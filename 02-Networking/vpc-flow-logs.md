# Amazon VPC Flow Logs

## 1. Introduction

**Amazon VPC Flow Logs** is a fully managed network telemetry feature that captures IP packet metadata—including source/destination IPs, ports, protocols, packet/byte counts, and `ACCEPT`/`REJECT` decisions—for traffic entering and leaving **Elastic Network Interfaces (ENIs)** inside your Amazon VPC. Crucially, Flow Logs run on the **AWS Hyperplane / Nitro network layer outside the guest OS**, imposing **zero CPU or network latency impact** on EC2 instances, NAT Gateways, ALBs, RDS databases, or VPC-bound Lambda functions.

### Capture Scopes, Filters, and Destinations
- **Three Capture Scopes**:
  1. **VPC (`--resource-type VPC`)**: Captures traffic for **every existing and future ENI** across all subnets in the VPC (EC2, ALB, NLB, NAT GW, RDS, Lambda, Interface Endpoints).
  2. **Subnet (`--resource-type Subnet`)**: Captures traffic for all ENIs inside one or more specific subnets.
  3. **Network Interface (`--resource-type NetworkInterface`)**: Targets a single ENI (`eni-xxx`) for focused packet diagnostics.
- **Traffic Filter (`--traffic-type`)**: `ALL` (both permitted and dropped flows—recommended!), `ACCEPT` (permitted by SG & NACL), or `REJECT` (dropped by SG or NACL).
- **Aggregation Interval (`--max-aggregation-interval`)**: `600` seconds (10 minutes, default) or `60` seconds (1 minute—essential for rapid competition troubleshooting!).
- **Three Destinations**:
  - **Amazon CloudWatch Logs**: Enables near-real-time **CloudWatch Logs Insights** queries, Metric Filters, and CloudWatch Alarms (requires an IAM delivery role).
  - **Amazon S3**: Lowest-cost long-term archive; supports **Apache Parquet** + **Hive-compatible partitions** for fast SQL queries via **Amazon Athena** (no IAM role needed; uses S3 bucket policy for `delivery.logs.amazonaws.com`).
  - **Amazon Data Firehose**: Real-time streaming to Amazon OpenSearch, Splunk, or third-party SIEM platforms.

### `ACCEPT` vs. `REJECT` Diagnostic Power
- **`REJECT`**: Guarantees the packet reached the VPC ENI boundary and was explicitly dropped by **either a Security Group OR a Network ACL** (useful to catch missing SG rules, blocked ports, or NACL `DENY` entries).
- **`ACCEPT`**: Proves the packet passed **both Security Groups and Network ACLs** in that direction. *(Note: If an app still times out while Flow Logs show `ACCEPT`, look inside the OS firewall [`iptables`/`firewalld`], check if the app daemon is listening on `0.0.0.0:PORT`, OR look for an immediate outbound `REJECT` caused by a missing stateless NACL ephemeral rule!)*

### Mandatory Competition Scoring (`WSC2024 D1` & `D2` — 2.00 Marks Total!)
In the **WorldSkills 2024 Cloud Computing (TP53)** CIS marking scheme:
- **`D1` Reliability — Day 1 (`1.00` Mark)**: `Is VPC FlowLog enabled` (`Yes/No`). Since Day 1 has **three VPCs** (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`), enable VPC Flow Logs on **every active VPC**!
- **`D2` Reliability — Day 2 (`1.00` Mark)**: `Is VPC FlowLog enabled` (`Yes/No`). Enabling Flow Logs on your Day 2 VPC immediately secures a guaranteed `1.00` reliability mark while unlocking instant troubleshooting for Day 2/Day 3 connectivity bugs!

### Advantages & Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| **Zero compute overhead**: Captured out-of-band at Hyperplane/Nitro layer | **Metadata only**: Does NOT capture packet payloads (for payloads, use **VPC Traffic Mirroring**) |
| **Captures managed AWS ENIs**: Works on NAT Gateways, ALBs, RDS, and VPC Lambdas where you lack SSH/OS access | **Excludes special AWS internal traffic**: DHCP, Amazon DNS (`169.254.169.253`), Instance Metadata (`169.254.169.254`), NTP (`169.254.169.123`), Windows KMS (`169.254.169.250`), and ARP |
| **CloudWatch Logs Insights + Parquet/Athena**: Fast SQL filtering across millions of flows | **1-minute (`60s`) or 10-minute (`600s`) delivery delay**: Not instantaneous like `tcpdump` |
| **Custom v3–v5 fields (`pkt-srcaddr`, `flow-direction`, `traffic-path`)**: Pinpoints pre-NAT source IPs and exact gateway hops | **Ingestion cost**: High-volume `ALL` logs to CloudWatch Logs can be expensive without S3 Parquet + Lifecycle policies |

### When to Use vs. When NOT to Use
- **Use VPC Flow Logs when**: Diagnosing `REJECT` drops across SGs/NACLs, verifying traffic paths across NAT/TGW/Endpoints, meeting audit/compliance mandates, or securing **`WSC2024 D1/D2`** reliability marks.
- **Do NOT use VPC Flow Logs alone when**: You need full Layer-7 HTTP payloads/headers (use **ALB Access Logs** or **WAF Logs**) or raw deep-packet inspection (use **VPC Traffic Mirroring**).

---

## 2. Architecture

### Capture Pipeline, Aggregation, and Log Record Anatomy
1. **Capture Point**: Nitro/Hyperplane records 5-tuple metadata (`srcaddr`, `dstaddr`, `srcport`, `dstport`, `protocol`) plus `action` (`ACCEPT`/`REJECT`) at every ENI inside the selected VPC/Subnet.
2. **Aggregation Window**: Flows sharing the same 5-tuple and direction are aggregated into a single flow record over each **`60s` or `600s`** window.
3. **Delivery Pipeline**:
   - **Path A (CloudWatch Logs)**: Uses IAM Role (`sts:AssumeRole` by `vpc-flow-logs.amazonaws.com`) to write text records to `/aws/vpc/flow-logs/<vpc-name>`, enabling real-time **Logs Insights** & **Alarms**.
   - **Path B (Amazon S3)**: Uses service principal `delivery.logs.amazonaws.com` (authorized via S3 Bucket Policy + optional KMS Key Policy) to deposit gzipped text or **Apache Parquet** files under `AWSLogs/<AccountID>/vpcflowlogs/us-east-1/YYYY/MM/DD/`.

### Default (`v2`) vs. Custom (`v5`) Log Format Fields
- **Default Format (v2 — 14 space-delimited fields)**:
  `${version} ${account-id} ${interface-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${protocol} ${packets} ${bytes} ${start} ${end} ${action} ${log-status}`
- **Recommended Custom Format (v3/v4/v5 enhanced diagnostics)**:
  `${version} ${vpc-id} ${subnet-id} ${instance-id} ${interface-id} ${srcaddr} ${dstaddr} ${pkt-srcaddr} ${pkt-dstaddr} ${srcport} ${dstport} ${protocol} ${tcp-flags} ${packets} ${bytes} ${start} ${end} ${action} ${flow-direction} ${traffic-path} ${log-status}`
  - **`pkt-srcaddr` / `pkt-dstaddr` (v4)**: Reveals the **true original packet IP** before/after NAT Gateway or ALB/NLB translation!
  - **`flow-direction` (v5)**: Explicitly prints `ingress` or `egress` relative to the ENI!
  - **`traffic-path` (v5)**: Identifies the exact egress hop (`1` = intra-VPC, `2` = IGW, `5` = NAT Gateway, `7` = VPC Peering, `8` = Transit Gateway)!
  - **`tcp-flags` (v3)**: Bitmask (`2` = `SYN`, `18` = `SYN-ACK`, `4` = `RST`, `1` = `FIN`)—immediately distinguishes half-open `SYN` floods or unanswered `SYN` timeouts!
  - **`log-status`**: `OK` (normal), `NODATA` (zero traffic during window), or `SKIPDATA` (capacity drop during extreme burst).

```mermaid
flowchart LR
    subgraph VPC["Amazon VPC (us-east-1)"]
        ENI_ALB["ALB / NAT GW ENIs"]
        ENI_EC2["Private EC2 / ECS ENIs"]
        ENI_RDS["RDS / VPC Lambda ENIs"]
    end

    Collector["VPC Flow Logs Hyperplane Collector (60s / 600s Window)"]

    ENI_ALB -->|"Metadata Copy (0% CPU Impact)"| Collector
    ENI_EC2 -->|"Metadata Copy (ACCEPT / REJECT)"| Collector
    ENI_RDS -->|"Metadata Copy (Custom v5 Fields)"| Collector

    Collector -->|"IAM Role (vpc-flow-logs.amazonaws.com)"| CW["CloudWatch Logs Group -> Logs Insights + Metric Alarms"]
    Collector -->|"Bucket Policy (delivery.logs.amazonaws.com)"| S3["Amazon S3 (Parquet + Hive Partitions) -> Athena SQL"]
    Collector -->|"Real-Time Stream"| Firehose["Amazon Data Firehose -> OpenSearch / SIEM"]
```

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region** | `us-east-1` (`N. Virginia`) — destination S3 bucket or CloudWatch Log Group must reside in **`us-east-1`** |
| **IAM Permissions (Creator)** | `LabRole` / `HengHaTeamRole` with `ec2:CreateFlowLogs`, `ec2:DeleteFlowLogs`, `ec2:DescribeFlowLogs`, `iam:PassRole` (for CloudWatch destination), `logs:CreateLogGroup` |
| **Delivery Permissions** | **CloudWatch Logs**: IAM Role trusting `vpc-flow-logs.amazonaws.com` with `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogGroups`, `logs:DescribeLogStreams`. **S3**: Bucket policy allowing `delivery.logs.amazonaws.com` (`s3:PutObject`, `s3:GetBucketAcl`) |
| **KMS Prerequisite (If SSE-KMS S3)** | Customer-managed KMS key policy must allow `delivery.logs.amazonaws.com` (`kms:GenerateDataKey*`, `kms:Encrypt`, `kms:Decrypt`, `kms:DescribeKey`), and bucket must use full KMS Key ARN |
| **Local Tooling** | AWS CLI v2 (`aws --version`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Enable VPC Flow Logs to CloudWatch Logs (Fast Interactive Diagnostics)
1. Open the AWS Management Console and verify the top-right region is **US East (N. Virginia) `us-east-1`**.
2. First, prepare a **CloudWatch Log Group**:
   - Search **CloudWatch** -> left pane **Logs -> Log groups** -> **Create log group**.
   - **Log group name**: `/aws/vpc/flow-logs/prod-vpc`.
   - **Retention setting**: Choose **14 days** or **30 days** (never leave `Never expire` unless compliance requires it, to control storage cost!). Click **Create**.
3. Create (or inspect) the **IAM Delivery Role**:
   - If no `VPCFlowLogsRole` exists, open **IAM -> Roles -> Create role** -> **Custom trust policy** trusting `vpc-flow-logs.amazonaws.com` (with `aws:SourceAccount` condition) and attach inline policy granting `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogGroups`, `logs:DescribeLogStreams`. *(Note: In the VPC Console wizard, you can also click **Set up permissions** to jump directly to IAM role creation.)*
4. Search **VPC** -> click **Your VPCs** -> check your target VPC (`prod-vpc`—or repeat for all active VPCs on WSC2024 Day 1!).
5. In the bottom details pane, click the **Flow logs** tab -> **Create flow log**:
   - **Name - optional**: `prod-vpc-flow-logs-cw`
   - **Filter**: Select **All** (captures both `ACCEPT` and `REJECT`—essential for complete diagnostics and reliability checks).
   - **Maximum aggregation interval**: Select **1 minute** (`60s` granularity is critical during timed troubleshooting).
   - **Destination**: Select **Send to CloudWatch Logs**.
   - **Destination log group**: Select `/aws/vpc/flow-logs/prod-vpc`.
   - **IAM role**: Select your `VPCFlowLogsRole`.
   - **Log record format**: Choose **AWS default format** (fastest compatibility) OR **Custom format** and check `vpc-id`, `subnet-id`, `instance-id`, `pkt-srcaddr`, `pkt-dstaddr`, `tcp-flags`, `flow-direction`, `traffic-path`.
   - **Tags**: `Name = prod-vpc-flow-logs-cw`, `env = prod`.
6. Click **Create flow log**.

### Part B: Enable VPC Flow Logs to Amazon S3 (Low-Cost Parquet + Lifecycle Archiving)
1. Create an S3 bucket in `us-east-1` (e.g., `prod-vpc-flowlogs-<account-id>`, **Block Public Access ON**, **SSE-S3** enabled, **Lifecycle rule** transitioning to `STANDARD_IA` at 30 days).
2. In **VPC -> Your VPCs -> Flow logs -> Create flow log**:
   - **Filter**: **All**, **Interval**: **1 minute** (or **10 minutes** for archive cost savings).
   - **Destination**: **Send to an Amazon S3 bucket**.
   - **S3 bucket ARN**: `arn:aws:s3:::prod-vpc-flowlogs-<account-id>/` *(AWS automatically attaches the required `delivery.logs.amazonaws.com` bucket policy if you own the bucket and have `s3:PutBucketPolicy` permission!)*.
   - **Log file format**: Select **Parquet** (or Plain text), enable **Hive-compatible S3 prefixes** (`Yes`), and **Partition logs by time** -> **Every 1 hour**.
3. Click **Create flow log**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Create CloudWatch Log Group + Delivery IAM Role

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

# 1. Create CloudWatch Log Group with 14-day retention (cost/sustainability best practice!)
aws logs create-log-group --log-group-name /aws/vpc/flow-logs/prod-vpc --region $AWS_REGION
aws logs put-retention-policy --log-group-name /aws/vpc/flow-logs/prod-vpc --retention-in-days 14 --region $AWS_REGION

# 2. Create IAM Trust & Permissions files for VPC Flow Logs -> CloudWatch Logs
cat <<EOF > flowlogs-trust.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "vpc-flow-logs.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "$ACCOUNT_ID" },
        "ArnLike": { "aws:SourceArn": "arn:aws:ec2:$AWS_REGION:$ACCOUNT_ID:vpc-flow-log/*" }
      }
    }
  ]
}
EOF

cat <<EOF > flowlogs-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "arn:aws:logs:$AWS_REGION:$ACCOUNT_ID:log-group:/aws/vpc/flow-logs/*:*"
    }
  ]
}
EOF

FLOW_ROLE_ARN=$(aws iam create-role \
  --role-name VPCFlowLogsDeliveryRole \
  --assume-role-policy-document file://flowlogs-trust.json \
  --query 'Role.Arn' --output text)

aws iam put-role-policy \
  --role-name VPCFlowLogsDeliveryRole \
  --policy-name VPCFlowLogsCWWrite \
  --policy-document file://flowlogs-policy.json

echo "Captured FLOW_ROLE_ARN=$FLOW_ROLE_ARN"
```
*(Note: If IAM creation is restricted by `LabRole` in an exam, use an S3 bucket destination or check if a pre-created flow log role exists!)*

### 5.2 Enable VPC Flow Logs to CloudWatch Logs (Custom Enhanced v5 Format, 60s Interval)

```bash
FLOW_LOG_CW_ID=$(aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flow-logs/prod-vpc \
  --deliver-logs-permission-arn $FLOW_ROLE_ARN \
  --max-aggregation-interval 60 \
  --log-format '${version} ${account-id} ${vpc-id} ${subnet-id} ${instance-id} ${interface-id} ${srcaddr} ${dstaddr} ${pkt-srcaddr} ${pkt-dstaddr} ${srcport} ${dstport} ${protocol} ${tcp-flags} ${packets} ${bytes} ${start} ${end} ${action} ${flow-direction} ${traffic-path} ${log-status}' \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc-flow-log,Tags=[{Key=Name,Value=prod-vpc-flow-cw},{Key=env,Value=prod}]' \
  --query 'FlowLogIds[0]' --output text)

echo "Captured FLOW_LOG_CW_ID=$FLOW_LOG_CW_ID"
```
**What each parameter does**:
- `--resource-type VPC` (`Subnet` | `NetworkInterface`): Captures all ENIs across `$VPC_ID`.
- `--traffic-type ALL`: Captures both `ACCEPT` and `REJECT` records.
- `--max-aggregation-interval 60`: Emits logs every 1 minute (instead of default 10 minutes).
- `--log-format`: Requests v3–v5 fields (`pkt-srcaddr`, `flow-direction`, `traffic-path`, `tcp-flags`) in addition to the base tuple.
**Expected output snippet**:
```text
Captured FLOW_LOG_CW_ID=fl-0123456789abcdef0
```

### 5.3 Alternative: Enable VPC Flow Logs to S3 (Parquet + Hive Partitions, Zero IAM Role Required!)

```bash
BUCKET_NAME="prod-vpc-flowlogs-$ACCOUNT_ID"

aws s3api create-bucket --bucket $BUCKET_NAME --region $AWS_REGION
aws s3api put-public-access-block --bucket $BUCKET_NAME \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket $BUCKET_NAME \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

FLOW_LOG_S3_ID=$(aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination "arn:aws:s3:::$BUCKET_NAME/" \
  --max-aggregation-interval 60 \
  --destination-options FileFormat=parquet,HiveCompatiblePartitions=true,PerHourPartition=true \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc-flow-log,Tags=[{Key=Name,Value=prod-vpc-flow-s3}]' \
  --query 'FlowLogIds[0]' --output text)

echo "Captured FLOW_LOG_S3_ID=$FLOW_LOG_S3_ID"
```
**What it does**: Creates a secured SSE-S3 bucket (`BlockPublicAccess` ON) and writes VPC Flow Logs directly to S3 in compressed **Parquet** format with **Hive hourly partitions** (`AWSLogs/.../year=.../month=.../day=.../hour=...`).

### 5.4 Verify Status, Query Logs via Logs Insights, and Delete Flow Log

```bash
# 1. Verify Flow Log Status is ACTIVE and DeliverLogsStatus is SUCCESS
aws ec2 describe-flow-logs \
  --flow-log-ids $FLOW_LOG_CW_ID \
  --region $AWS_REGION \
  --query 'FlowLogs[*].{ID:FlowLogId,Resource:ResourceId,Status:FlowLogStatus,Delivery:DeliverLogsStatus,Error:DeliverLogsErrorMessage,Dest:LogDestinationType}' \
  --output table

# 2. Query REJECT traffic directly via CloudWatch Logs Insights CLI
QUERY_ID=$(aws logs start-query \
  --log-group-name /aws/vpc/flow-logs/prod-vpc \
  --start-time $(($(date +%s) - 900)) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, interfaceId, srcAddr, dstAddr, srcPort, dstPort, protocol, action | filter action = "REJECT" | sort @timestamp desc | limit 20' \
  --region $AWS_REGION \
  --query 'queryId' --output text)

sleep 3
aws logs get-query-results --query-id $QUERY_ID --region $AWS_REGION

# 3. Delete Flow Log when no longer needed
aws ec2 delete-flow-logs --flow-log-ids $FLOW_LOG_CW_ID --region $AWS_REGION
```
**Expected `describe-flow-logs` output**:
```text
------------------------------------------------------------------------------------------------
|                                       DescribeFlowLogs                                       |
+----------------------+------------------------+--------+----------+-------+------------------+
|          ID          |        Resource        | Status | Delivery | Error |       Dest       |
+----------------------+------------------------+--------+----------+-------+------------------+
| fl-0123456789abcdef0 | vpc-0abc123456789def0  | ACTIVE | SUCCESS  | None  | cloud-watch-logs |
+----------------------+------------------------+--------+----------+-------+------------------+
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

VPC Flow Logs operate as a **continuous Hyperplane telemetry subscription**—there is **no Start, Stop, Pause, or Restart command**. To "enable" logging you run `create-flow-logs`; to "disable" logging you run `delete-flow-logs` (existing delivered logs remain preserved in CloudWatch Logs or S3!).

| Lifecycle State | Operational Behavior | Trigger |
|---|---|---|
| **Created (`ACTIVE`, `DeliverLogsStatus: Pending/SUCCESS`)** | Immediately begins capturing flows across all matching ENIs (`1–3 min` initial delay before first records appear). | `create-flow-logs` |
| **Delivery Error (`ACTIVE`, `DeliverLogsStatus: FAILED`)** | Flow Log exists, **but AWS cannot write to the destination**! Inspect `DeliverLogsErrorMessage` (usually IAM Role missing `logs:PutLogEvents` or S3 bucket/KMS policy blocking `delivery.logs.amazonaws.com`). | IAM / S3 / KMS permission issue |
| **Immutable Properties** | Once created, you **cannot modify** a Flow Log's filter (`ACCEPT` -> `ALL`), format, interval, or destination—you must create a new Flow Log and delete the old one. | AWS design limitation |
| **Deleted** | Stops metadata capture immediately. Existing log events stay in CloudWatch Logs / S3 until their retention / lifecycle rule expires them. | `delete-flow-logs` |

---

## 7. Service-to-Service Integration

### Integration 1: VPC Flow Logs -> CloudWatch Logs Insights & Metric Filters -> SNS Alerts (`WSC2024 Day 3 Quest`)
- **Source -> Destination**: VPC Flow Logs (`ALL` traffic, `60s`) -> **CloudWatch Log Group** -> **Metric Filter** (e.g., counting `REJECT` to port `22`/`3389` or spikes in `REJECT`) -> **CloudWatch Alarm** -> **Amazon SNS** email/Slack alert.
- **Purpose**: Automated intrusion/scanning detection and immediate operational notification (`WSC2024` CloudWatch Alarms + Logging requirements).
- **CLI Metric Filter Snippet**:
```bash
aws logs put-metric-filter \
  --log-group-name /aws/vpc/flow-logs/prod-vpc \
  --filter-name SSHPort22Rejects \
  --filter-pattern '[version, account, eni, src, dst, srcport, dstport="22", protocol="6", packets, bytes, windowstart, windowend, action="REJECT", flowlogstatus]' \
  --metric-transformations metricName=VPCFlowSSHRejectCount,metricNamespace=Custom/Security,metricValue=1 \
  --region us-east-1
```

### Integration 2: VPC Flow Logs (S3 Parquet) -> Amazon Athena -> Security & Cost Analysis
- **Source -> Destination**: Multi-VPC Flow Logs -> **Centralized S3 Bucket** (Parquet, Hive-partitioned) -> **Amazon Athena** serverless SQL queries.
- **Purpose**: Investigates cross-AZ traffic costs (`srcaddr` vs `dstaddr` across AZs), NAT Gateway heavy talkers (missing S3/DDB Gateway Endpoints!), and long-term forensic timelines at pennies per TB scanned.

### Integration 3: VPC Flow Logs + Security Groups + Network ACLs (`District M2 B21` / `WSC2024 Day 3`)
- **Source -> Destination**: VPC Flow Logs on **ALB ENI**, **NAT GW ENI**, and **RDS ENI** -> Diagnosing blocked multi-tier traffic.
- **Purpose**: Pinpoints *which exact hop* dropped traffic:
  - No log record at destination ENI -> Traffic never arrived (check **Route Table** `0.0.0.0/0` / Peering / TGW!).
  - Inbound `REJECT` at destination ENI -> Blocked by **Inbound Security Group** or **Inbound NACL**.
  - Inbound `ACCEPT` + Outbound `REJECT` on reverse 5-tuple -> Blocked by **Stateless Outbound NACL** (missing `1024-65535`)!

```mermaid
flowchart LR
    VPC["Amazon VPC ENIs (ALB / EC2 / NAT GW / RDS)"] -->|"Capture ALL (60s)"| Flow["VPC Flow Logs"]
    Flow -->|"Stream Text"| CW["CloudWatch Logs (/aws/vpc/flow-logs/*)"]
    CW -->|"Logs Insights"| Ops["Live ACCEPT / REJECT Triage"]
    CW -->|"Metric Filter (> Threshold)"| Alarm["CloudWatch Alarm -> SNS Ops Alert"]
    Flow -->|"Parquet + Hive Partitions"| S3["Amazon S3 (SSE-S3 / SSE-KMS + Lifecycle 30d)"]
    S3 -->|"SQL Analytics"| Athena["Amazon Athena (Cross-AZ & NAT Cost Audit)"]
```

---

## 8. Security and Encryption

### Encryption at Rest & In Transit
- **Encryption in Transit**: All VPC Flow Log delivery between AWS Hyperplane and CloudWatch Logs or Amazon S3 travels strictly over encrypted internal AWS TLS channels.
- **Encryption at Rest (CloudWatch Logs)**: Encrypted automatically by AWS by default, or bind a **Customer-Managed KMS Key** (`kms-key-id` on the Log Group, granting `logs.us-east-1.amazonaws.com` key access).
- **Encryption at Rest (Amazon S3)**: Always enable **SSE-S3 (AES-256)** or **SSE-KMS** on the destination S3 bucket.
  - **CRITICAL SSE-KMS Rule**: If the S3 bucket uses a **Customer-Managed KMS Key (CMK)**, you MUST use the full KMS Key ARN on the bucket AND explicitly grant the **`delivery.logs.amazonaws.com`** service principal `kms:GenerateDataKey*`, `kms:Encrypt`, `kms:Decrypt`, `kms:ReEncrypt*`, and `kms:DescribeKey` in the KMS Key Policy!
- **Confused Deputy Protection**: Always include `aws:SourceAccount` and `aws:SourceArn` conditions in both the IAM trust policy (`vpc-flow-logs.amazonaws.com`) and the S3 Bucket Policy (`delivery.logs.amazonaws.com`).
- **Block Public Access**: Keep all 4 **S3 Block Public Access** settings `true` on every Flow Log S3 bucket!

### Security Checklist
- **[Mandatory]** Enable VPC Flow Logs on **every production and competition VPC** (`ALL` traffic filter recommended for both security visibility and reliability).
- **[Mandatory]** Keep **S3 Block Public Access ON** and **Default Encryption (SSE-S3 or SSE-KMS)** enabled on Flow Log destination buckets.
- **[Mandatory]** Include `aws:SourceAccount` and `aws:SourceArn` conditions in the IAM delivery role trust policy and S3 bucket policy.
- **[Recommended]** Set CloudWatch Log Group **Retention Policy** (e.g., `14` or `30` days) and S3 **Lifecycle Policy** (`STANDARD_IA` at 30 days -> expire at 365 days) to balance retention with cost (`District M2 B07`).
- **[Recommended]** Use `60-second` aggregation interval on critical/troubleshooting VPCs and include custom v4/v5 fields (`pkt-srcaddr`, `flow-direction`, `traffic-path`).
- **[Optional]** Stream `REJECT` logs or anomalous flows into **Amazon Athena** or **Amazon GuardDuty** (note: GuardDuty automatically inspects VPC Flow Logs directly at the AWS hypervisor level even if you haven't created your own Flow Log subscription!).
- **[Competition-Specific]** Verify **`WSC2024 D1` & `D2`** (`1.00` mark each!): Confirm `FlowLogStatus == ACTIVE` AND `DeliverLogsStatus == SUCCESS` on **all** active VPCs (all 3 VPCs on Day 1!).

---

## 9. Monitoring

### Monitoring Flow Log Health & Key Diagnostic Queries
1. **Delivery Health Check**: Always monitor `DeliverLogsStatus` (`SUCCESS` vs `FAILED`) in `describe-flow-logs` and watch for `SKIPDATA` in `log-status` (indicates hypervisor rate throttling during extreme DDoS/burst events).
2. **CloudWatch Logs Insights — Top 5 Diagnostic Queries**:
   - **Top Rejected Connections (SG/NACL Blocks)**:
     ```sql
     fields @timestamp, interfaceId, srcAddr, dstAddr, dstPort, protocol, action
     | filter action = "REJECT"
     | stats count(*) as rejectCount by srcAddr, dstAddr, dstPort, interfaceId
     | sort rejectCount desc
     | limit 20
     ```
   - **Confirm Traffic Reaches RDS (`5432`) / App (`8080`)**:
     ```sql
     fields @timestamp, srcAddr, dstAddr, dstPort, action, packets
     | filter dstPort = 5432 or dstPort = 8080
     | sort @timestamp desc
     | limit 50
     ```
   - **Identify Top NAT Gateway Talkers (Missing VPC Endpoints!)**:
     ```sql
     fields @timestamp, pktSrcAddr, dstAddr, dstPort, bytes
     | filter interfaceId = "<NAT_GW_ENI_ID>"
     | stats sum(bytes)/1048576 as MB by pktSrcAddr, dstAddr, dstPort
     | sort MB desc
     | limit 20
     ```
3. **CloudTrail Auditing**: Tracks `CreateFlowLogs` and `DeleteFlowLogs` so unauthorized tampering (an attacker deleting Flow Logs to hide tracks) triggers an immediate CloudWatch Alarm!

---

## 10. Verification

### Console Checks
1. **VPC -> Your VPCs -> select VPC -> Flow logs tab**: Confirm **Status** = `Active` (green), **Destination** = valid CloudWatch Log Group or S3 Bucket, **Filter** = `All`.
2. **CloudWatch -> Log groups -> `/aws/vpc/flow-logs/...`**: Wait 2–3 minutes after generating traffic (e.g., `curl`), refresh **Log streams**, and confirm ENI log streams (`eni-...-all`) appear with `OK` records (not empty/missing).

### CLI Verification Commands

```bash
# 1. Verify EVERY VPC in us-east-1 has an ACTIVE Flow Log delivering with SUCCESS
aws ec2 describe-flow-logs \
  --region us-east-1 \
  --query 'FlowLogs[*].{FlowLogId:FlowLogId,ResourceId:ResourceId,Traffic:TrafficType,Status:FlowLogStatus,Delivery:DeliverLogsStatus,Error:DeliverLogsErrorMessage}' \
  --output table

# 2. Verify actual log events arrived in CloudWatch Logs
aws logs describe-log-streams \
  --log-group-name /aws/vpc/flow-logs/prod-vpc \
  --order-by LastEventTime --descending --limit 5 \
  --region us-east-1 \
  --query 'logStreams[*].{Stream:logStreamName,LastEvent:lastEventTimestamp,Bytes:storedBytes}' --output table
```
**Expected Output**:
- `Status` = `ACTIVE`, `Delivery` = `SUCCESS`, `Error` = `None`.
- Failure indicators: `Delivery` = `FAILED` (permission error on IAM role or S3/KMS policy) or zero log streams after 5 minutes of active traffic.

---

## 11. Troubleshooting

### Case 1: Flow Log Created (`ACTIVE`), Yet `DeliverLogsStatus` Shows `FAILED` (`Access Error` to S3 with SSE-KMS)
- **Symptom**: `describe-flow-logs` shows `FlowLogStatus: ACTIVE` but `DeliverLogsStatus: FAILED` and no files appear in the S3 bucket.
- **Diagnosis**: Check `DeliverLogsErrorMessage` via `describe-flow-logs` and inspect the S3 bucket's encryption and policy.
- **Diagnostic Commands**:
```bash
aws ec2 describe-flow-logs --flow-log-ids $FLOW_LOG_S3_ID --region us-east-1 \
  --query 'FlowLogs[0].{Status:FlowLogStatus,Delivery:DeliverLogsStatus,Error:DeliverLogsErrorMessage}'
aws s3api get-bucket-encryption --bucket $BUCKET_NAME
aws s3api get-bucket-policy --bucket $BUCKET_NAME
```
- **Root Cause**: The S3 bucket uses **SSE-KMS with a Customer-Managed KMS Key**, and either: (a) the KMS Key Policy does not grant `delivery.logs.amazonaws.com` `kms:GenerateDataKey*`/`kms:Encrypt`, OR (b) the S3 encryption configuration used a KMS Key ID instead of the **full KMS Key ARN**, OR (c) the bucket policy lacks `s3:PutObject` / `s3:GetBucketAcl` for `delivery.logs.amazonaws.com`.
- **Fix**: Update the S3 bucket policy to allow `delivery.logs.amazonaws.com`, ensure the full KMS Key ARN is configured on the bucket, and add `delivery.logs.amazonaws.com` permissions to the KMS Key Policy.
- **Verification**: Generate traffic, wait 2–5 minutes, and re-run `describe-flow-logs` -> `DeliverLogsStatus` updates to `SUCCESS` and Parquet/log files appear in S3.

### Case 2: CloudWatch Log Group Shows Zero Log Streams After Enabling Flow Logs
- **Symptom**: Flow Log exists (`ACTIVE`), EC2 instances are sending traffic, yet `/aws/vpc/flow-logs/prod-vpc` remains completely empty after 5+ minutes.
- **Diagnosis**: Inspect `DeliverLogsErrorMessage` and the IAM Role attached to `--deliver-logs-permission-arn`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-flow-logs --region us-east-1 --query 'FlowLogs[*].[FlowLogId,DeliverLogsStatus,DeliverLogsErrorMessage,DeliverLogsPermissionArn]'
aws iam get-role --role-name VPCFlowLogsDeliveryRole --query 'Role.AssumeRolePolicyDocument'
```
- **Root Cause**: Either the IAM Role trust policy forgot `vpc-flow-logs.amazonaws.com`, the `aws:SourceArn` condition didn't match `:vpc-flow-log/*`, OR the attached policy lacks `logs:CreateLogStream` / `logs:PutLogEvents` on that Log Group ARN (or a `10-minute` aggregation window simply hasn't elapsed yet!).
- **Fix**: Correct the trust policy and inline permissions policy, ensure `MaxAggregationInterval` is `60` if testing quickly, and wait 2 minutes.
- **Verification**: `describe-log-streams` returns active `eni-...-all` streams with recent `lastEventTimestamp`.

### Case 3: App Connection Times Out While VPC Flow Logs Show `ACCEPT`!
- **Symptom**: You inspect Flow Logs expecting `REJECT`, yet inbound traffic to TCP `8080` shows **`ACCEPT`**—even though `curl` hangs or gets `Connection refused`.
- **Diagnosis**: Look at **BOTH** directions (`flow-direction` or swapped `srcaddr`/`dstaddr`) for the exact 5-tuple!
- **Diagnostic Commands**:
```bash
# Query all events (both ACCEPT and REJECT) involving the target port/IP in Logs Insights
aws logs start-query --log-group-name /aws/vpc/flow-logs/prod-vpc \
  --start-time $(($(date +%s) - 900)) --end-time $(date +%s) \
  --query-string 'fields @timestamp, srcAddr, dstAddr, srcPort, dstPort, tcpFlags, action | filter srcPort = 8080 or dstPort = 8080 | sort @timestamp desc | limit 30' \
  --region us-east-1
```
- **Root Cause**: Three possibilities when inbound is `ACCEPT`:
  1. **Outbound `REJECT` on reverse 5-tuple**: Stateless **Network ACL** allowed inbound `8080` but dropped the outbound ephemeral reply (`1024-65535`)!
  2. **`tcpFlags = 2` (`SYN`) inbound followed by `tcpFlags = 4` (`RST`) outbound**: The packet reached the EC2 OS cleanly, **nothing is listening** on port `8080` (service crashed or bound to `127.0.0.1` instead of `0.0.0.0`)!
  3. **`SYN` inbound with zero reply packets**: Guest OS firewall (`iptables` / `ufw`) inside the EC2 instance silently dropped the packet after Hyperplane delivered it!
- **Fix**: Fix Outbound NACL (`1024-65535`) if outbound `REJECT`; start/rebind app daemon to `0.0.0.0:8080` if `RST`; open guest OS firewall if `SYN` only.
- **Verification**: Flow logs show `ACCEPT` in both directions with `SYN` + `SYN-ACK` + data bytes flowing (`bytes > 100`).

### Case 4: Cannot See Original Client IP Behind NAT Gateway or ALB in Flow Logs
- **Symptom**: Flow logs on the destination or NAT ENI only show the NAT Gateway's or ALB's private IP in `srcaddr`, hiding which private EC2 instance generated the spike.
- **Diagnosis**: Check the Flow Log's `LogFormat` string.
- **Diagnostic Commands**:
```bash
aws ec2 describe-flow-logs --flow-log-ids $FLOW_LOG_CW_ID --region us-east-1 --query 'FlowLogs[0].LogFormat'
```
- **Root Cause**: The Flow Log uses the default **v2 format**, which lacks v4 packet-level fields `pkt-srcaddr` and `pkt-dstaddr`.
- **Fix**: Create a new Flow Log using a **Custom Format** containing `${pkt-srcaddr}` and `${pkt-dstaddr}` (plus `${flow-direction}` and `${traffic-path}`), then delete the old v2 Flow Log.
- **Verification**: New log lines distinguish the translated ENI IP (`srcaddr`) from the original workload IP (`pkt-srcaddr`).

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **VPC Flow Logs Ingestion (`CloudWatch Logs`)**: **`$0.50/GB`** ingested (first 10 TB/month) + `$0.03/GB/month` log storage + `$0.005/GB` scanned by CloudWatch Logs Insights.
- **VPC Flow Logs Ingestion (`Amazon S3`)**: **`$0.50/GB`** delivered (first 10 TB/month; drops to `$0.25/GB`+ at higher tiers) + `$0.023/GB/month` S3 Standard storage (drastically reduced via **Parquet compression** + **Lifecycle 30-day transition to `STANDARD_IA`**!).
- **Cost Optimization**:
  1. Never collect `ALL` logs into CloudWatch Logs with `Never expire` retention in high-throughput production—use **S3 Parquet + Lifecycle Policy** for archiving, or filter `REJECT`-only if purely monitoring blocked scans (use `ALL` when troubleshooting or when required by competition!).
  2. Set **14-day CloudWatch Log retention** on non-compliance log groups.

### Safe Cleanup Script

```bash
# 1. Delete Flow Log subscription(s)
aws ec2 delete-flow-logs --flow-log-ids $FLOW_LOG_CW_ID --region us-east-1

# 2. Clean up Log Group and IAM Delivery Role (if removing test lab entirely)
aws logs delete-log-group --log-group-name /aws/vpc/flow-logs/prod-vpc --region us-east-1
aws iam delete-role-policy --role-name VPCFlowLogsDeliveryRole --policy-name VPCFlowLogsCWWrite
aws iam delete-role --role-name VPCFlowLogsDeliveryRole
```

---

## 13. Competition Quick Notes

- **Region Check**: Always create Flow Logs and their S3/CloudWatch destinations in **`us-east-1`**.
- **`WSC2024 D1` & `D2` Guaranteed 2.00 Marks (`1.00/day`)**:
  - Enable VPC Flow Logs (`--traffic-type ALL`) on **ALL 3 VPCs on Day 1** (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`) and on your **main VPC on Day 2**!
  - **S3 Destination Shortcut (`LabRole` / Restricted IAM)**: If you lack `iam:CreateRole` permissions for CloudWatch delivery, send VPC Flow Logs directly to an **encrypted S3 bucket** (`--log-destination-type s3`)—it requires **zero IAM Role creation** and still earns the full `D1`/`D2` reliability mark AND pairs nicely with S3 Lifecycle/Encryption hygiene!
- **Day 3 Troubleshooting Superpower**: On **WSC2024 Day 3** (`Challenge 5`, `Challenge 8`, `Challenge 9`, `Quest`), enabling `60-second` Flow Logs with `ALL` to CloudWatch Logs immediately proves whether traffic is reaching an ENI and whether SG vs. NACL is dropping it—saving precious troubleshooting clues (`2.00` marks per zero-clue solve)!
- **Rapid One-Liner Check (Verify All VPCs Covered)**:
```bash
aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[*].VpcId" --output text
aws ec2 describe-flow-logs --region us-east-1 --query "FlowLogs[*].{ID:FlowLogId,VPC:ResourceId,Status:FlowLogStatus,Delivery:DeliverLogsStatus,Type:TrafficType}" --output table
```

---

## 14. Official References

- [Logging IP Traffic Using VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [VPC Flow Log Records & Available Fields (v2–v5)](https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html)
- [Publish Flow Logs to Amazon S3 (Bucket & KMS Policies)](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-s3.html)
- [Publish Flow Logs to CloudWatch Logs (IAM Role)](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-cwl.html)
- [AWS CLI v2 `create-flow-logs` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-flow-logs.html)
