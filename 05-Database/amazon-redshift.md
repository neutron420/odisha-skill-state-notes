# Amazon Redshift

## 1. Introduction

**Amazon Redshift** is a fully managed, petabyte-scale **Massively Parallel Processing (MPP) columnar data warehouse** built for Online Analytical Processing (OLAP), complex multi-terabyte SQL aggregations, and business intelligence dashboards. Unlike row-oriented OLTP databases ([Amazon RDS](./amazon-rds.md) and [Amazon Aurora](./amazon-aurora.md)) optimized for single-row `INSERT`/`UPDATE` transactions, Amazon Redshift stores each column contiguously in compressed 1 MB blocks with **Zone Maps** (min/max metadata) so analytical queries scan only referenced columns across parallel compute slices.

### Purpose & Real-World Examples
- **Enterprise BI & Historical Telemetry Warehousing**: Powering Amazon QuickSight, Tableau, and Power BI dashboards across billions of clickstream, sales ledger, and IoT events without slowing down production OLTP databases.
- **Healthcare IoT Anomaly History (`WSC2024 TP53 Day 2`)**: Storing historical blood pressure streaming metrics and anomaly scores alongside `cloudraiser-iot` (DynamoDB live store) using a **Provisioned Redshift Cluster** fed via Amazon Kinesis Data Firehose / S3 `COPY` or Redshift Streaming Ingestion.
- **S3 Data Lake Integration (`Redshift Spectrum` + `COPY`/`UNLOAD`)**: Loading multi-gigabyte CSV/JSON/Parquet datasets from Amazon S3 in parallel across all compute slices (`COPY`) or querying S3 Parquet lakes directly without copying data into local storage (`Redshift Spectrum`).

> [!CAUTION]
> **Critical Competition Prohibition (`WSC2024 TP53 Day 2`)**: **Amazon Redshift Serverless is STRICTLY PROHIBITED in WSC2024 Day 2!** You MUST deploy a **Provisioned Redshift Cluster** (e.g., single-node `dc2.large` or `ra3.xlplus` in `us-east-1` inside Private Subnets via a Cluster Subnet Group, `--no-publicly-accessible`, `--encrypted`, and no `0.0.0.0/0` Security Group rules).

### Provisioned Redshift (`RA3` vs. `DC2`) vs. Redshift Serverless

| Feature | Provisioned `RA3` (`ra3.xlplus`+) | Provisioned `DC2` (`dc2.large` / `dc2.8xlarge`) | Redshift Serverless (Workgroup / RPU) |
|---|---|---|---|
| **Architecture** | **Decoupled compute & Managed Storage** (NVMe cache + S3 backing) | **Tightly coupled compute + local NVMe SSD** (must add nodes to add disk!) | Serverless compute scaled automatically in Redshift Processing Units (RPUs) |
| **Storage Scaling** | Scales storage independently up to **128 TB/node**; pay only for used TB | Fixed `160 GB/node` (`dc2.large`) or `2.56 TB/node` (`dc2.8xlarge`) | Automatic pay-per-used Redshift Managed Storage |
| **Pause / Resume?** | **Yes** (`pause-cluster` stops compute billing) | **Yes** (`pause-cluster` stops compute billing) | Auto-scales to `0` RPUs when idle |
| **WSC2024 Day 2 Allowed?** | **YES** (Higher hourly cost—watch Cost Ratio!) | **YES** (`dc2.large` 1-node is cheapest for Cost Ratio `[CR]`) | **NO — Explicitly Prohibited** |

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Columnar storage + Zone Maps + MPP slices deliver 10x–100x faster `SUM`/`AVG`/`GROUP BY` scans than OLTP RDS | **Never use Redshift for OLTP**: high single-row `INSERT`/`UPDATE` concurrency locks tables and degrades throughput |
| Native parallel `COPY` from Amazon S3 + `UNLOAD` to Parquet + Streaming Ingestion from Kinesis | `DC2` clusters require resizing node count whenever local SSD reaches 80%+ capacity (`RA3` solves this) |
| `RA3` clusters support **Cross-AZ** and **Data Sharing** across accounts; **Pause/Resume** stops compute charges | Provisioned clusters incur hourly billing 24/7 unless paused (`pause-cluster`) |
| **Enhanced VPC Routing** keeps `COPY`/`UNLOAD` traffic private inside AWS via S3 Gateway Endpoint | Redshift Serverless is prohibited in `WSC2024 Day 2`—verify rules before picking Serverless |

### When to Use vs. When NOT to Use
- **Use Provisioned Amazon Redshift (`dc2.large` / `ra3.*`)** for structured SQL analytics, historical IoT/clickstream warehousing, S3 `COPY` ETL pipelines, BI reporting, and `WSC2024 Day 2` compliance.
- **Use Redshift Serverless** for intermittent, ad-hoc analytical teams in commercial environments where paying 24/7 cluster costs is wasteful (ONLY when contest constraints do not forbid serverless).
- **Do NOT use Amazon Redshift** when:
  - You serve high-concurrency single-row web transactions -> use [Amazon RDS](./amazon-rds.md) or [Amazon Aurora](./amazon-aurora.md).
  - You need key-value low-latency app reads (`< 10 ms`) -> use [Amazon DynamoDB](./amazon-dynamodb.md) or [Amazon ElastiCache](./amazon-elasticache.md).
  - You only run occasional ad-hoc queries over raw S3 files -> use **Amazon Athena** (pay per TB scanned, `$0` idle cost).

---

## 2. Architecture

A **Provisioned Amazon Redshift Cluster** consists of a **Leader Node** (client SQL endpoint on TCP **`5439`**) coordinating one or more **Compute Nodes** divided into parallel **Slices**, placed inside a **Cluster Subnet Group** in Private VPC Subnets.

```mermaid
flowchart TD
    BI["BI Tools / App / Redshift Data API"] -->|"TCP 5439 (JDBC/ODBC + TLS)"| Leader["Redshift Leader Node (SQL Planner & Coordinator)"]
    Leader -->|"Compiled Parallel Execution Plan"| Compute1["Compute Node 1 (Slices 1..N)"]
    Leader -->|"Compiled Parallel Execution Plan"| Compute2["Compute Node 2 (Slices N+1..M)"]
    Compute1 <-->|"Parallel COPY / UNLOAD / Managed Storage"| S3GW["S3 VPC Gateway Endpoint (Enhanced VPC Routing)"]
    Compute2 <-->|"Parallel COPY / UNLOAD / Managed Storage"| S3GW
    S3GW <--> S3["Amazon S3 (Data Lake, Staging & Redshift Backups)"]
    KDS["Kinesis Data Streams / Firehose"] -->|"Streaming Ingestion or S3 Stage"| Compute1
```

### Internal Architecture Components
1. **Leader Node**: Accepts client connections on TCP **`5439`** (only single-node clusters combine Leader + Compute on one node to save cost; multi-node clusters isolate a dedicated Leader Node at **$0 extra cost**!). Parses SQL, generates MPP execution plans, and merges sorted intermediate results from Compute Nodes.
2. **Compute Nodes & Slices**: Each Compute Node is partitioned into **Slices** (each slice owns a portion of node memory and disk). During `COPY`, Redshift distributes S3 files across all slices simultaneously in parallel!
3. **RA3 Redshift Managed Storage (RMS) vs. DC2 Local SSD**:
   - `DC2` stores data directly on instance NVMe SSDs (`dc2.large` = 160 GB, 2 slices).
   - `RA3` caches hot blocks on fast local NVMe SSDs while persisting all data durably in S3-backed Managed Storage, allowing compute scaling without data-size constraints.
4. **Cluster Subnet Group**: Defines which VPC Private Subnets hold the Redshift cluster ENIs. Always use Private Subnets with zero Internet Gateway routes and disable **Publicly accessible** (`--no-publicly-accessible`).
5. **Enhanced VPC Routing (`--enhanced-vpc-routing`)**: Forces all `COPY` and `UNLOAD` data transfers between Redshift and Amazon S3 (or DynamoDB) to traverse your **VPC Route Tables and S3 VPC Gateway Endpoint** rather than AWS public network paths. *(Important: If Enhanced VPC Routing is enabled without an S3 Gateway Endpoint or NAT route, `COPY` will fail!)*

---

## 3. Prerequisites

- **AWS Account & IAM Role Context**:
  - Competition accounts use **`HengHaTeamRole`** (`WSC2024 Day 2`) or **`LabRole`** (`IndiaSkills`).
- **Default Region**: **`us-east-1` (`N. Virginia`)**.
- **Required IAM Permissions**:
  - Cluster administration: `redshift:CreateClusterSubnetGroup`, `redshift:CreateClusterParameterGroup`, `redshift:CreateCluster`, `redshift:ModifyCluster`, `redshift:PauseCluster`, `redshift:ResumeCluster`, `redshift:RebootCluster`, `redshift:CreateClusterSnapshot`, `redshift:RestoreFromClusterSnapshot`, `redshift:DeleteCluster`, `redshift:CreateTags`.
  - Redshift Data API (optional HTTPS querying): `redshift-data:ExecuteStatement`, `redshift-data:DescribeStatement`, `redshift-data:GetStatementResult`.
  - IAM Role for Redshift (`--iam-roles`): A service role trusted by `redshift.amazonaws.com` granting least-privilege `s3:GetObject`, `s3:ListBucket` (for `COPY`), `s3:PutObject` (for `UNLOAD`), and `kinesis:DescribeStream`/`GetRecords`/`GetShardIterator`/`ListShards` (for Streaming Ingestion).
- **Dependent AWS Resources**:
  - VPC with Private Subnets (`$PRIV_SUB_A`, `$PRIV_SUB_B`), Private Route Table (`$PRIV_RT_ID`) attached to an **S3 VPC Gateway Endpoint** (`com.amazonaws.us-east-1.s3`).
  - Redshift Security Group (`$RS_SG_ID`) allowing TCP `5439` strictly from authorized Bastion/SSM/App Security Groups—never `0.0.0.0/0`.
- **Local CLI & Query Tools**: AWS CLI v2, `psql` (PostgreSQL wire protocol works seamlessly against Redshift port `5439`), or **Redshift Query Editor v2** in the AWS Console.

---

## 4. AWS Console: Complete Implementation

### Part A: Create an IAM Role for Redshift S3 `COPY` & Kinesis Ingestion
1. Verify Console Region is **`US East (N. Virginia) us-east-1`**.
2. Search **`IAM`** -> **Roles** -> **Create role**.
3. **Trusted entity**: **AWS service** -> Use case: **Redshift** -> **Redshift - Customizable** -> **Next**.
4. Attach least-privilege policies (e.g., S3 read/write scoped to your data/staging bucket + Kinesis read if using Streaming Ingestion) -> name the role **`RedshiftS3KinesisRole`** -> **Create role** -> copy its Role ARN.

### Part B: Create Cluster Subnet Group & Parameter Group (`require_ssl = true`)
1. Search **`Amazon Redshift`** in the top search bar.
2. In the left navigation menu, go to **Configurations -> Subnet groups** -> **Create cluster subnet group**:
   - **Name**: `day2-rs-subnets`
   - **VPC**: Select target VPC.
   - **Add subnets**: Select **Private Subnets** across at least 2 AZs (`us-east-1a`, `us-east-1b`) -> click **Add all subnets** (or select strictly the private ones!) -> **Create cluster subnet group**.
3. Go to **Configurations -> Workload management / Parameter groups** -> **Create parameter group**:
   - **Parameter group name**: `prod-rs-tls-params`
   - **Parameter group family**: Match cluster version (`redshift-1.0`).
   - Edit parameters -> set **`require_ssl`** = **`true`** *(Why: Rejects unencrypted non-TLS connections on port `5439`)* and **`enable_user_activity_logging`** = **`true`** *(Why: Records user SQL queries for auditing)* -> **Save**.

### Part C: Create a Provisioned Redshift Cluster (`WSC2024 Day 2` Compliant)
1. In the Redshift left menu, click **Clusters** -> **Create cluster**.
2. **Cluster configuration**:
   - **Cluster identifier**: `day2-redshift`.
   - Choose **Provisioned** *(NEVER select Redshift Serverless in `WSC2024 Day 2`!)*.
   - **Node type**: Select **`dc2.large`** (1 node for lowest Cost Ratio `[CR] <= 1.0`) or **`ra3.xlplus`** (2+ nodes recommended for Managed Storage in production).
   - **Number of nodes**: `1` (for cost-optimized single-node `dc2.large`) or `2+` (adds dedicated free Leader Node + Multi-node MPP parallelism).
3. **Database configurations**:
   - **Admin user name**: `rsadmin` (avoid weak defaults).
   - Select **Generate a password** / **AWS Secrets Manager** (or enter strong password manually).
4. **Cluster permissions**:
   - Under **Associated IAM roles**, click **Manage IAM roles -> Associate IAM role** -> select **`RedshiftS3KinesisRole`** (and optionally set it as Default IAM Role).
5. **Additional configurations** (Toggle **Use defaults** OFF to configure security!):
   - **Network and security**:
     - **VPC**: Select target VPC.
     - **VPC security groups**: Select `$RS_SG_ID` (remove `default`).
     - **Cluster subnet group**: Select `day2-rs-subnets`.
     - **Enhanced VPC routing**: **Turn ON** *(Why: Forces `COPY`/`UNLOAD` through your S3 VPC Gateway Endpoint)*.
     - **Publicly accessible**: **Turn OFF** *(Mandatory: zero public IP)*.
   - **Database configurations**:
     - **Database name**: `analyticsdb`, **Port**: `5439`.
     - **Parameter group**: `prod-rs-tls-params`.
   - **Backup**: Set **Automated snapshot retention** = **`14` days** *(Satisfies `> 7` days retention best practice)*.
   - **Encryption**: Check **Use AWS KMS** (`aws/redshift` or CMK).
   - **Audit logging**: Enable logging to your secured S3 bucket (`connectionlog`, `userlog`, `useractivitylog`).
   - **Tags**: `env=day2`, `Name=day2-redshift`.
6. Click **Create cluster** and wait ~5–8 minutes until **Status = Available**.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Set Context Variables & Security Group (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export RS_CLUSTER_ID="day2-redshift"
export RS_SUBNET_GROUP="day2-rs-subnets"
export RS_PARAM_GROUP="prod-rs-tls-params"
export RS_DB_NAME="analyticsdb"
export RS_ADMIN="rsadmin"
export RS_PASS="<STRONG_REDSHIFT_PASSWORD>"
export VPC_ID="<VPC_ID>"
export PRIV_SUB_A="<PRIVATE_SUBNET_AZ1>"
export PRIV_SUB_B="<PRIVATE_SUBNET_AZ2>"
export APP_SG_ID="<APP_OR_SSM_BASTION_SG_ID>"
export RS_IAM_ROLE_ARN="arn:aws:iam::<ACCOUNT_ID>:role/RedshiftS3KinesisRole"

RS_SG_ID=$(aws ec2 create-security-group \
  --group-name day2-redshift-sg \
  --description "Allow Redshift TCP 5439 strictly from authorized App/SSM SG" \
  --vpc-id $VPC_ID --region $AWS_REGION --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $RS_SG_ID --protocol tcp --port 5439 \
  --source-group $APP_SG_ID --region $AWS_REGION

echo "Captured RS_SG_ID=$RS_SG_ID"
```

### Step 2: Create Cluster Subnet Group & TLS Parameter Group
```bash
aws redshift create-cluster-subnet-group \
  --cluster-subnet-group-name $RS_SUBNET_GROUP \
  --description "Private multi-AZ subnets for Provisioned Redshift" \
  --subnet-ids $PRIV_SUB_A $PRIV_SUB_B \
  --tags Key=env,Value=day2 \
  --region $AWS_REGION

aws redshift create-cluster-parameter-group \
  --parameter-group-name $RS_PARAM_GROUP \
  --parameter-group-family redshift-1.0 \
  --description "Enforce TLS (require_ssl) and activity logging" \
  --region $AWS_REGION

aws redshift modify-cluster-parameter-group \
  --parameter-group-name $RS_PARAM_GROUP \
  --parameters \
    "ParameterName=require_ssl,ParameterValue=true" \
    "ParameterName=enable_user_activity_logging,ParameterValue=true" \
  --region $AWS_REGION
```
- **Parameters**: `require_ssl=true` requires TLS connections on port `5439`; `enable_user_activity_logging=true` logs every SQL statement to S3 audit logs.

### Step 3: Launch Provisioned Redshift Cluster (Encrypted, Private, Enhanced VPC Routing)
```bash
aws redshift create-cluster \
  --cluster-identifier $RS_CLUSTER_ID \
  --cluster-type single-node \
  --node-type dc2.large \
  --db-name $RS_DB_NAME \
  --master-username $RS_ADMIN \
  --master-user-password "$RS_PASS" \
  --cluster-subnet-group-name $RS_SUBNET_GROUP \
  --cluster-parameter-group-name $RS_PARAM_GROUP \
  --vpc-security-group-ids $RS_SG_ID \
  --iam-roles $RS_IAM_ROLE_ARN \
  --automated-snapshot-retention-period 14 \
  --encrypted \
  --enhanced-vpc-routing \
  --no-publicly-accessible \
  --tags Key=env,Value=day2 Key=Name,Value=$RS_CLUSTER_ID \
  --region $AWS_REGION

aws redshift wait cluster-available --cluster-identifier $RS_CLUSTER_ID --region $AWS_REGION
```
- **Key Parameters**:
  - `--cluster-type single-node --node-type dc2.large`: Cost-optimal Provisioned cluster (for multi-node `RA3` in production, use `--cluster-type multi-node --number-of-nodes 2 --node-type ra3.xlplus`).
  - `--enhanced-vpc-routing`: Ensures `COPY`/`UNLOAD` uses the VPC S3 Gateway Endpoint.
  - `--no-publicly-accessible`: Blocks public IP allocation.
  - `--encrypted`: Encrypts all cluster blocks and snapshots with KMS (`aws/redshift` or add `--kms-key-id <KMS_KEY_ARN>`).
- **Expected output snippet**:
  ```json
  {
      "Cluster": {
          "ClusterIdentifier": "day2-redshift",
          "NodeType": "dc2.large",
          "ClusterStatus": "creating",
          "Encrypted": true,
          "PubliclyAccessible": false,
          "EnhancedVpcRouting": true
      }
  }
  ```

### Step 4: Capture Endpoint, Enable Audit Logging & Execute SQL via Redshift Data API
```bash
RS_ENDPOINT=$(aws redshift describe-clusters --cluster-identifier $RS_CLUSTER_ID \
  --query 'Clusters[0].Endpoint.Address' --output text --region $AWS_REGION)
echo "Captured RS_ENDPOINT=$RS_ENDPOINT"

# Enable Audit Logging to private S3 bucket (bucket policy must allow redshift.amazonaws.com)
aws redshift enable-logging \
  --cluster-identifier $RS_CLUSTER_ID \
  --bucket-name "<AUDIT_LOG_BUCKET>" \
  --s3-key-prefix "redshift-audit/" \
  --region $AWS_REGION

# Create Blood Pressure historical analytics table via Redshift Data API (no psql client needed!)
STMT_ID=$(aws redshift-data execute-statement \
  --cluster-identifier $RS_CLUSTER_ID \
  --database $RS_DB_NAME \
  --db-user $RS_ADMIN \
  --sql "CREATE TABLE IF NOT EXISTS bp_anomalies (no VARCHAR(64), systolic INT, diastolic INT, anomaly_score DOUBLE PRECISION, recorded_at TIMESTAMP DEFAULT GETDATE());" \
  --region $AWS_REGION --query 'Id' --output text)

aws redshift-data describe-statement --id $STMT_ID --region $AWS_REGION
```
- **What `redshift-data execute-statement` does**: Submits SQL asynchronously over AWS HTTPS API (`443`) using IAM credentials—avoiding manual PostgreSQL client tunneling when running quick DDL/COPY automation.

### Step 5: Modify, Pause / Resume / Reboot, Snapshot & Cleanup
```bash
# Pause cluster (stops compute billing while retaining storage & snapshots!)
aws redshift pause-cluster --cluster-identifier $RS_CLUSTER_ID --region $AWS_REGION

# Resume paused cluster
aws redshift resume-cluster --cluster-identifier $RS_CLUSTER_ID --region $AWS_REGION

# Reboot (required after static parameter group changes like require_ssl)
aws redshift reboot-cluster --cluster-identifier $RS_CLUSTER_ID --region $AWS_REGION

# Take manual snapshot
aws redshift create-cluster-snapshot \
  --cluster-identifier $RS_CLUSTER_ID \
  --snapshot-identifier "${RS_CLUSTER_ID}-manual-snap" \
  --region $AWS_REGION

# Safe Cleanup (Dependency order)
aws redshift delete-cluster \
  --cluster-identifier $RS_CLUSTER_ID \
  --skip-final-cluster-snapshot \
  --region $AWS_REGION

aws redshift wait cluster-deleted --cluster-identifier $RS_CLUSTER_ID --region $AWS_REGION
aws redshift delete-cluster-subnet-group --cluster-subnet-group-name $RS_SUBNET_GROUP --region $AWS_REGION
aws redshift delete-cluster-parameter-group --parameter-group-name $RS_PARAM_GROUP --region $AWS_REGION
aws ec2 delete-security-group --group-id $RS_SG_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Provisioned Amazon Redshift clusters run dedicated MPP nodes continuously until explicitly paused, resized, or deleted. *(Note: Redshift Serverless uses dynamic workgroups/namespaces instead of `pause-cluster`—prohibited in `WSC2024 Day 2`).*

1. **Create (`creating` -> `available`)**: Provisions Leader/Compute nodes, creates initial S3 backup baseline, and binds ENIs inside the Cluster Subnet Group.
2. **Modify / Elastic Resize (`modifying` / `resizing`)**:
   - **Elastic Resize**: Adds/removes nodes on `RA3` or `DC2` in minutes (brief connection pause ~5–10 minutes) without needing snapshot-and-restore.
   - **Classic Resize**: Needed when changing node type families (e.g., `dc2.large` -> `ra3.xlplus`), copying data to a parallel cluster (`read-only` during copy).
3. **Pause (`available` -> `pausing` -> `paused`) & Resume (`paused` -> `resuming` -> `available`)**:
   - Supported on **Provisioned** clusters (`DC2` and `RA3`). **Pausing halts 100% of compute hourly billing** while keeping data durable in Redshift Managed Storage / S3 backup storage!
   - **Resume** restores the cluster back to full availability in a few minutes at the exact same DNS endpoint.
4. **Reboot (`rebooting` -> `available`)**: Required to activate static Cluster Parameter Group changes (including `require_ssl = true` and `enable_user_activity_logging = true`).
5. **Delete (`deleting`)**: Destroys nodes and optionally writes a final cluster snapshot (`--final-cluster-snapshot-identifier`). Automated snapshots expire per retention period; manual snapshots remain indefinitely until deleted.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    KDS["Kinesis Data Streams (bp-monitoring-stream)"] -->|"Firehose Delivery or Direct Streaming Ingestion"| StagingS3["Amazon S3 Staging Bucket (SSE Encrypted)"]
    StagingS3 -->|"Parallel COPY via S3 Gateway Endpoint"| RS["Amazon Redshift Provisioned Cluster (VPC Private Subnet)"]
    KDS -->|"Direct Redshift Streaming Ingestion"| RS
    RS -->|"UNLOAD Parquet to Data Lake"| StagingS3
    Lambda["ETL / Orchestration Lambda"] -->|"HTTPS 443 Redshift Data API"| RS
    QS["Amazon QuickSight / BI Tools"] -->|"Private VPC ENI TCP 5439 (TLS)"| RS
```

### Integration 1: Amazon S3 Parallel `COPY` (`Enhanced VPC Routing` + IAM Role)
- **Source & Destination**: Amazon S3 Bucket (`s3://<DATA_BUCKET>/bp-events/`) -> Provisioned Amazon Redshift Cluster (`bp_anomalies` table).
- **Purpose**: Ingest millions of rows (CSV, JSON, Parquet, Avro) in parallel across all compute slices in seconds—orders of magnitude faster than row-by-row SQL `INSERT` statements!
- **Prerequisites**: `S3 VPC Gateway Endpoint` attached to Redshift's subnet route table (mandatory when `--enhanced-vpc-routing` is enabled); IAM role `$RS_IAM_ROLE_ARN` attached to the Redshift cluster with `s3:GetObject` and `s3:ListBucket` on `<DATA_BUCKET>`.
- **SQL `COPY` Command (via `redshift-data` or `psql`)**:
  ```sql
  COPY bp_anomalies (no, systolic, diastolic, anomaly_score)
  FROM 's3://<DATA_BUCKET>/bp-events/'
  IAM_ROLE 'arn:aws:iam::<ACCOUNT_ID>:role/RedshiftS3KinesisRole'
  FORMAT AS JSON 'auto'
  GZIP
  TIMEFORMAT 'auto'
  COMPUPDATE ON;
  ```
- **Testing & Troubleshooting**: Inspect `STL_LOAD_ERRORS` table (`SELECT * FROM stl_load_errors ORDER BY starttime DESC LIMIT 10;`) if any JSON field fails type casting (`Invalid digit` / `String length exceeds DDL length`).

### Integration 2: Amazon Kinesis Data Streams / Firehose -> Redshift (`WSC2024 Day 2`)
- **Source & Destination**: Amazon Kinesis Data Streams (`bp-monitoring-stream`) -> Kinesis Data Firehose (buffering to S3 + executing Redshift `COPY`) **OR** native **Redshift Streaming Ingestion** (Materialized View consuming Kinesis stream directly without S3 staging!).
- **Purpose**: Persist streaming blood pressure anomalies (`WSC2024 Day 2`) into Redshift for historical trend analytics alongside DynamoDB (`cloudraiser-iot`).
- **Prerequisites**:
  - For **Firehose -> Redshift**: Firehose needs an S3 intermediate bucket, a Firehose IAM role with S3 + Redshift credentials/Data API permissions, and (if Redshift is private) Firehose public CIDR allowlisting in `$RS_SG_ID` **or** Firehose VPC delivery / Lambda + Data API pattern (remember `WSC2024 C2` forbids `0.0.0.0/0` in SGs!).
  - **Competition-Safe Private Pattern (`Zero 0.0.0.0/0` SG!)**: Route Kinesis Analytics / Firehose output -> **S3 staging bucket** -> trigger **AWS Lambda** (or Step Functions / EventBridge) calling **`aws redshift-data execute-statement`** (`COPY ... FROM 's3://...'`) over HTTPS `443`, OR use **Redshift Streaming Ingestion** (`CREATE EXTERNAL SCHEMA` from Kinesis + `CREATE MATERIALIZED VIEW ... AUTO REFRESH YES`) which pulls directly over IAM without exposing port `5439` to Firehose!
- **Redshift Streaming Ingestion SQL Example**:
  ```sql
  CREATE EXTERNAL SCHEMA kds_schema
  FROM KINESIS
  IAM_ROLE 'arn:aws:iam::<ACCOUNT_ID>:role/RedshiftS3KinesisRole';

  CREATE MATERIALIZED VIEW bp_stream_mv AUTO REFRESH YES AS
  SELECT
      json_extract_path_text(from_varbyte(kinesis_data, 'utf-8'), 'no') AS no,
      CAST(json_extract_path_text(from_varbyte(kinesis_data, 'utf-8'), 'systolic') AS INT) AS systolic,
      CAST(json_extract_path_text(from_varbyte(kinesis_data, 'utf-8'), 'diastolic') AS INT) AS diastolic,
      approximate_arrival_timestamp
  FROM kds_schema."bp-monitoring-stream";
  ```
- **Testing**: `REFRESH MATERIALIZED VIEW bp_stream_mv; SELECT count(*) FROM bp_stream_mv;` and verify rows appear continuously as Kinesis records arrive.

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - Enable `--encrypted` with `aws/redshift` or a Customer-Managed KMS Key (`CMK`) on cluster creation. Redshift encrypts all node blocks, temp staging files, and S3 automated snapshots using hardware-accelerated 4-tier KMS hierarchy (`Master Key -> Cluster Key -> Database Key -> Data Encryption Key`).
  - **In-Place KMS Migration**: Redshift allows converting an existing unencrypted cluster to KMS-encrypted (`modify-cluster --encrypted`), though enabling `--encrypted` at creation avoids lengthy background migration overhead.
- **Encryption in Transit (`require_ssl = true`)**:
  - Configure `require_ssl = true` in the Cluster Parameter Group (`prod-rs-tls-params`) and **reboot the cluster** so TLS 1.2+ is strictly mandatory on TCP `5439`.
- **Network Isolation & Enhanced VPC Routing**:
  - Always set `--no-publicly-accessible` and deploy inside a Private **Cluster Subnet Group**.
  - Enable `--enhanced-vpc-routing` so `COPY`/`UNLOAD` traffic never traverses public internet routes—all S3 traffic stays inside the VPC S3 Gateway Endpoint.
- **IAM & Secrets Management**:
  - Never embed `AWS_ACCESS_KEY_ID` inside SQL `COPY` statements (`CREDENTIALS 'aws_access_key_id=...'` is a severe anti-pattern!). Always use `--iam-roles` (`IAM_ROLE 'arn:aws:iam::...'`).
  - Store Redshift master password in **AWS Secrets Manager** (`--manage-master-password`) and query via **Redshift Data API** using IAM roles.

### Security Checklist
- **[Mandatory]** Set `--no-publicly-accessible` and deploy inside a Private Cluster Subnet Group (`WSC2024 C2`).
- **[Mandatory]** Never allow `0.0.0.0/0` or SSH `22` in `$RS_SG_ID`; permit port `5439` solely from known VPC internal Security Groups (or keep `0` inbound rules if querying exclusively via **Redshift Data API** / Console Query Editor v2!).
- **[Mandatory]** Enable `--encrypted` at rest and set `require_ssl = true` in the Parameter Group + reboot.
- **[Mandatory]** Use IAM Roles (`IAM_ROLE`) for S3 `COPY`/`UNLOAD` and Kinesis Streaming Ingestion—never static access keys inside SQL!
- **[Competition-Specific]** Deploy **Provisioned** Redshift (`dc2.large` / `ra3.*`), **NOT Redshift Serverless**, in `WSC2024 Day 2`.
- **[Recommended]** Enable `--enhanced-vpc-routing` paired with an S3 VPC Gateway Endpoint, plus `enable_user_activity_logging = true` and S3 audit logging.
- **[Optional]** Enable **Automated Snapshot Copy** to a secondary DR Region (`us-west-2`) encrypted with destination KMS CMK.

---

## 9. Monitoring

- **Key CloudWatch Metrics (`AWS/Redshift` Namespace)**:
  - `CPUUtilization`: Track per-node and cluster-wide CPU. Consistently `> 90%` signals poorly distributed joins/sorts or undersized compute.
  - `PercentageDiskSpaceUsed`: **Critical alert threshold at `75%`–`80%` on `DC2` clusters!** Reaching `100%` crashes queries and prevents vacuuming/resizing.
  - `HealthStatus`: Binary `1` (healthy) / `0` (unhealthy) monitoring Leader & Compute node health.
  - `DatabaseConnections`: Tracks active JDBC/ODBC sessions against cluster connection limits (`500` on `dc2.large`).
  - `WLMQueueLength` & `QueryDuration`: Shows queued queries waiting on Workload Management (WLM) memory slots.
- **Redshift System Tables (`STL_*` / `SVV_*` / `SYS_*`)**:
  - `STL_LOAD_ERRORS`: Exact S3 file, line number, column, and error reason for failed `COPY` loads.
  - `SVV_TABLE_INFO`: Displays table skew (`skew_rows`), unsorted percentage (`unsorted`), and `pct_used` so you know when to run `VACUUM` / `ANALYZE` or adjust `DISTKEY`/`SORTKEY`.
- **CloudWatch Alarms + SNS CLI Example**:
  ```bash
  TOPIC_ARN=$(aws sns create-topic --name redshift-alerts --region $AWS_REGION --query 'TopicArn' --output text)

  aws cloudwatch put-metric-alarm \
    --alarm-name "${RS_CLUSTER_ID}-disk-high" \
    --namespace AWS/Redshift --metric-name PercentageDiskSpaceUsed \
    --dimensions Name=ClusterIdentifier,Value=$RS_CLUSTER_ID \
    --statistic Maximum --period 300 --evaluation-periods 2 \
    --threshold 75 --comparison-operator GreaterThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION

  aws cloudwatch put-metric-alarm \
    --alarm-name "${RS_CLUSTER_ID}-unhealthy" \
    --namespace AWS/Redshift --metric-name HealthStatus \
    --dimensions Name=ClusterIdentifier,Value=$RS_CLUSTER_ID \
    --statistic Minimum --period 60 --evaluation-periods 2 \
    --threshold 1 --comparison-operator LessThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION
  ```
- **AWS CloudTrail**: Logs `CreateCluster`, `ModifyCluster`, `PauseCluster`, `ResumeCluster`, `AuthorizeClusterSecurityGroupIngress`, `DeleteCluster`, and `redshift-data:ExecuteStatement`.

---

## 10. Verification

### 1. Console Verification
- **Amazon Redshift -> Clusters -> `day2-redshift`**:
  - Verify **Status = Available**, **Cluster type = Provisioned**, **Node type = `dc2.large`** (NOT Serverless!).
  - Under **Properties**: Confirm **Publicly accessible = Disabled**, **Encrypted = Enabled**, **Enhanced VPC routing = Enabled**, **Automated snapshots retention = 14 days**, **Associated IAM roles** includes `RedshiftS3KinesisRole`.

### 2. CLI Verification
```bash
aws redshift describe-clusters \
  --cluster-identifier $RS_CLUSTER_ID \
  --query 'Clusters[0].{ID:ClusterIdentifier,Status:ClusterStatus,NodeType:NodeType,Nodes:NumberOfNodes,Encrypted:Encrypted,Public:PubliclyAccessible,EnhancedVPC:EnhancedVpcRouting,RetentionDays:AutomatedSnapshotRetentionPeriod,Endpoint:Endpoint.Address,Port:Endpoint.Port}' \
  --output json --region $AWS_REGION
```
- **Expected Output**:
  ```json
  {
      "ID": "day2-redshift",
      "Status": "available",
      "NodeType": "dc2.large",
      "Nodes": 1,
      "Encrypted": true,
      "Public": false,
      "EnhancedVPC": true,
      "RetentionDays": 14,
      "Endpoint": "day2-redshift.xxxxxxxxxxxx.us-east-1.redshift.amazonaws.com",
      "Port": 5439
  }
  ```

### 3. Functional Query Verification (`Redshift Data API`)
```bash
STMT_ID=$(aws redshift-data execute-statement \
  --cluster-identifier $RS_CLUSTER_ID \
  --database $RS_DB_NAME --db-user $RS_ADMIN \
  --sql "SELECT current_database(), count(*) FROM bp_anomalies;" \
  --region $AWS_REGION --query 'Id' --output text)

sleep 3
aws redshift-data get-statement-result --id $STMT_ID --region $AWS_REGION
```
- **Failure Indicators**: `Status = FAILED` in `describe-statement` (inspect `Error` field), `PubliclyAccessible: true`, or `Encrypted: false`.

---

## 11. Troubleshooting

### Case 1: `COPY` Fails With `S3ServiceException: Access Denied` or Network Timeout Under Enhanced VPC Routing
- **Symptom**: `COPY bp_anomalies FROM 's3://...'` hangs for minutes and times out, or immediately fails with `Access Denied` / `Cannot reach S3`.
- **Diagnosis**: With `--enhanced-vpc-routing` active, Redshift requires an **S3 VPC Gateway Endpoint** attached to the cluster's subnet route tables (and valid S3 endpoint policy + IAM role `s3:GetObject`/`s3:ListBucket` + KMS `kms:Decrypt`).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" "Name=service-name,Values=com.amazonaws.us-east-1.s3" --region us-east-1
  aws redshift describe-clusters --cluster-identifier $RS_CLUSTER_ID --query 'Clusters[0].IamRoles' --region us-east-1
  ```
- **Root Cause**: Missing S3 Gateway Endpoint on the Redshift subnet's Route Table, or `$RS_IAM_ROLE_ARN` wasn't added to `--iam-roles` (or S3 bucket uses SSE-KMS CMK without granting the Redshift IAM role `kms:Decrypt`).
- **Fix**: Attach the S3 VPC Gateway Endpoint to the Private Route Table of `$PRIV_SUB_A`/`$PRIV_SUB_B`, verify `IamRoles` shows `in-sync`, and grant `s3:GetObject` + `kms:Decrypt` to `RedshiftS3KinesisRole`.
- **Verification**: Re-run `COPY`; `STL_LOAD_COMMITS` records ingested files cleanly.

### Case 2: `FATAL: no pg_hba.conf entry for host ... SSL off`
- **Symptom**: `psql` or BI tool hits port `5439` yet is instantly rejected before running SQL.
- **Diagnosis**: `require_ssl = true` is active in the Cluster Parameter Group (`prod-rs-tls-params`), while the client connected without SSL.
- **Diagnostic Commands**:
  ```bash
  aws redshift describe-cluster-parameters --parameter-group-name $RS_PARAM_GROUP \
    --query "Parameters[?ParameterName=='require_ssl'].{Name:ParameterName,Value:ParameterValue}" --region us-east-1
  ```
- **Root Cause**: JDBC/ODBC/psycopg2 connection string omitted `?sslmode=require` (or `ssl=true`).
- **Fix**: Set `PGSSLMODE=require` or `?sslmode=require` on the client connection string (never disable `require_ssl`).
- **Verification**: Connection succeeds; `SELECT ssl_version FROM stv_sessions WHERE process = pg_backend_pid();` confirms active TLS.

### Case 3: `Disk Full` (`ERROR: Disk Full` / `PercentageDiskSpaceUsed >= 95%`) on `dc2.large`
- **Symptom**: Analytical queries or `COPY` loads abort with `ERROR: Disk Full`.
- **Diagnosis**: `dc2.large` only includes `160 GB` total storage; unvacuumed dead tuples (`DELETE`/`UPDATE` ghosts) or skewed `DISTKEY` distribution filled one node/slice first.
- **Diagnostic Commands**:
  ```bash
  aws redshift-data execute-statement --cluster-identifier $RS_CLUSTER_ID --database $RS_DB_NAME --db-user $RS_ADMIN \
    --sql "SELECT table, pct_used, unsorted, skew_rows FROM svv_table_info ORDER BY pct_used DESC LIMIT 10;" --region us-east-1
  ```
- **Root Cause**: Frequent updates/deletes without `VACUUM DELETE ONLY`, or massive staging tables never truncated after load, or bad `DISTKEY` concentrating 90% of data onto 1 slice.
- **Fix**: Truncate old staging tables, run `VACUUM FULL <table>; ANALYZE <table>;`, change `DISTSTYLE` to `AUTO` (or higher-cardinality `DISTKEY`), or Elastic Resize to `ra3.xlplus` / more nodes.
- **Verification**: `PercentageDiskSpaceUsed` drops safely below `60%`.

### Case 4: `WSC2024 Day 2` Score Event / Validation Rejects Redshift Setup
- **Symptom**: Scoring check flags Redshift violation or high Cost Ratio `[CR]`.
- **Diagnosis**: Deployed **Redshift Serverless** (`redshift-serverless`), left `PubliclyAccessible = true`, opened Security Group `5439` to `0.0.0.0/0`, or ran an oversized 4-node `ra3.4xlarge` cluster.
- **Diagnostic Commands**:
  ```bash
  aws redshift describe-clusters --query 'Clusters[*].{ID:ClusterIdentifier,Node:NodeType,Public:PubliclyAccessible}' --region us-east-1
  aws redshift-serverless list-workgroups --region us-east-1
  ```
- **Root Cause**: Serverless Redshift is prohibited in Day 2; oversized node fleets spike hourly costs; `0.0.0.0/0` SG fails `C2` (`1.00` mark!).
- **Fix**: Delete any Redshift Serverless workgroup/namespace, deploy Provisioned `1-node dc2.large` with `--no-publicly-accessible`, remove `0.0.0.0/0` SG rule, and query via Redshift Data API or private SG chaining.
- **Verification**: `list-workgroups` returns empty; `describe-clusters` shows `dc2.large`, `PubliclyAccessible: false`, and SG audit passes.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
1. **Provisioned Node Hours**:
   - `dc2.large`: **~$0.25/hr** (~$180/month for 1 node—cheapest Provisioned Redshift option for Cost Ratio `[CR]`!).
   - `ra3.xlplus`: ~$1.086/hr per node (minimum 2 nodes typical in multi-node setups) + **$0.024/GB-month** for Redshift Managed Storage.
2. **Backup Storage**: Automated snapshots up to `100%` of provisioned storage are free; manual snapshots exceeding provisioned storage bill per GB-month.
3. **Redshift Spectrum**: Bills **$5 per TB of S3 data scanned** (convert CSV/JSON to compressed Parquet/ORC and partition by date to slash scan costs by 90%+!).
4. **Pause/Resume Cost Saver**: Always call `aws redshift pause-cluster` on non-24/7 dev/test provisioned clusters overnight to cut compute bills by ~70%.
5. **Cost Ratio Trap (`WSC2024 Day 2`)**: Never launch multi-node `ra3.4xlarge` or `dc2.8xlarge` when a single `dc2.large` node handles the match workload smoothly!

### Safe Cleanup Order
1. Delete Kinesis Streaming Materialized Views / stop Firehose deliveries targeting Redshift.
2. Delete Provisioned Redshift Cluster (`delete-cluster --skip-final-cluster-snapshot` in labs or `--final-cluster-snapshot-identifier` in prod) and wait for `cluster-deleted`.
3. Delete any unused manual snapshots (`delete-cluster-snapshot`).
4. Delete Cluster Subnet Group (`delete-cluster-subnet-group`), Parameter Group (`delete-cluster-parameter-group`), IAM role (`RedshiftS3KinesisRole`), and `$RS_SG_ID`.

---

## 13. Competition Quick Notes

- **Region**: **`us-east-1`** strictly.
- **HARD RULE (`WSC2024 Day 2`)**: **Redshift Serverless is PROHIBITED!** Always deploy a **Provisioned Redshift Cluster** (single-node **`dc2.large`** keeps Cost Ratio `[CR]` optimal!).
- **Zero `0.0.0.0/0` SG Rule (`WSC2024 C2`)**: Never open TCP `5439` to `0.0.0.0/0`! Keep `--no-publicly-accessible` and use **Redshift Data API** (`redshift-data execute-statement`) or private VPC SG references (`$APP_SG_ID`).
- **Enhanced VPC Routing + S3 Gateway Endpoint**: Turn ON `--enhanced-vpc-routing` so S3 `COPY` traffic routes natively over your `S3 VPC Gateway Endpoint` (`B2` mark).
- **Rapid Verification One-Liner**:
  ```bash
  aws redshift describe-clusters --region us-east-1 --query "Clusters[*].{ID:ClusterIdentifier,Status:ClusterStatus,Node:NodeType,Nodes:NumberOfNodes,Public:PubliclyAccessible,Encrypted:Encrypted,EnhancedVPC:EnhancedVpcRouting}" --output table
  ```

---

## 14. Official References

- Amazon Redshift Management Guide: https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html
- Provisioned Cluster Node Types (`RA3` vs `DC2`): https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html
- Loading Data with `COPY` from Amazon S3: https://docs.aws.amazon.com/redshift/latest/dg/t_loading-data-from-s3.html
- Amazon Redshift Streaming Ingestion (Kinesis Data Streams): https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-streaming-ingestion.html
- Security, Encryption, and Enhanced VPC Routing in Amazon Redshift: https://docs.aws.amazon.com/redshift/latest/mgmt/security-overview.html
- AWS CLI v2 `redshift` & `redshift-data` Reference: https://docs.aws.amazon.com/cli/latest/reference/redshift/index.html
