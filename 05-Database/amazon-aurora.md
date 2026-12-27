# Amazon Aurora

## 1. Introduction

**Amazon Aurora** is a cloud-native, MySQL- and PostgreSQL-compatible relational database service engineered by AWS that decouples database compute instances from a distributed, fault-tolerant, self-healing **Cluster Storage Volume** replicated **6 ways across 3 Availability Zones**. Unlike standard [Amazon RDS](./amazon-rds.md) where each instance owns an independent EBS volume, Aurora compute nodes read and write against a single shared storage layer that automatically grows from 10 GiB up to **128 TiB** in 10 GiB increments.

### Purpose & Real-World Examples
- **High-Throughput Mission-Critical OLTP Applications**: Enterprise SaaS platforms, fintech ledgers, and high-traffic e-commerce APIs needing up to **5x standard MySQL** / **3x standard PostgreSQL** throughput, sub-10-ms read replica lag, and sub-30-second failover across up to **15 Aurora Replicas**.
- **Unpredictable Variable Spikes (`IndiaSkills 2025 District M2 B23` & `State M1 S1-23`)**: Flash sales, ticketing surges, or spiky business-hour traffic handled elastically using **Aurora Serverless v2** (`MinCapacity`/`MaxCapacity` Aurora Capacity Units — ACUs) scaling compute instantaneously in 0.5-ACU increments without dropping active connections.
- **Enterprise Operation Backend (`WSC2024 TP53 Day 2`)**: Storing operational row updates (`id, val1..val10` all strings) from `POST /post_data` and serving low-latency `GET /get_value?id=<id>` queries via API Gateway + Lambda using **Provisioned Amazon Aurora**.

> [!CAUTION]
> **Critical Competition Prohibition (`WSC2024 TP53 Day 2`)**: **Aurora Serverless (both v1 and v2) is STRICTLY PROHIBITED in WSC2024 Day 2!** You MUST deploy **Provisioned Amazon Aurora** (`db.t3.medium`, `db.t4g.medium`, or `db.r6g.large` instance class—never `db.serverless`), enable **Deletion Protection (`C2`)**, and set **Backup Retention `> 7` days (`14` days for `F2`)**. Always follow the active round's constraint over general patterns like `B23` / `S1-23`.

### Provisioned Aurora vs. Aurora Serverless v2

| Dimension | Provisioned Aurora (`db.t3.*` / `db.r6g.*`) | Aurora Serverless v2 (`db.serverless`) |
|---|---|---|
| **Compute Scaling** | Manual or Auto Scaling via adding/resizing Reader instances (minutes) | Instantaneous vertical scaling (`0.5` ACU steps) in fractions of a second |
| **Granularity** | Fixed vCPU / RAM per DB instance class | `0.5` ACU (1 GiB RAM) up to `256` ACUs (can pause to `0` ACU if configured on supported engines) |
| **Best Workload** | Steady-state predictable OLTP & strict cost budgets (`WSC2024 Day 2`) | Highly variable, spiky, or bursty multi-tenant workloads (`District M2 B23` / `State M1 S1-23`) |
| **WSC2024 Day 2 Allowed?** | **YES — Mandatory** | **NO — Explicitly Prohibited** |

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| 6-way storage across 3 AZs survives loss of 2 copies without losing write availability (4/6 quorum) or 3 copies for reads | Higher base compute price (`db.t3.medium` minimum on many Aurora versions vs `db.t3.micro` on standard RDS) |
| Dedicated **Cluster Endpoint** (writer) and **Reader Endpoint** (round-robin load balanced) eliminate manual replica DNS stitching | **Standard I/O mode** charges per million storage I/O requests (can surprise I/O-heavy apps unless switched to **Aurora I/O-Optimized**) |
| Up to **15 low-latency Replicas** (< 10–20 ms lag) sharing the exact same storage (no duplicate storage charges per replica!) | Stopping an Aurora cluster automatically resumes it after **7 days** for AWS patching |
| Fast **Database Cloning** (copy-on-write) and **Backtrack** (MySQL rewind without full restore) | Aurora Serverless v2 banned in specific competition profiles (`WSC2024 Day 2`) |

### When to Use vs. When NOT to Use
- **Use Provisioned Amazon Aurora** for production MySQL/PostgreSQL workloads needing >5 replicas, rapid failover, shared storage across AZs, or whenever `WSC2024 Day 2` mandates Provisioned Aurora.
- **Use Aurora Serverless v2** when workloads swing wildly (e.g., 10x bursts during flash events in `District M2 B23` / `State M1 S1-23`) and rules permit serverless DBs.
- **Do NOT use Amazon Aurora** when:
  - A task mandates non-serverless **standard RDS** (`WSC2024 Day 1` `DataProcessingAPP`) or commercial engines (Oracle/SQL Server).
  - You need schemaless single-digit-ms key-value throughput -> use [Amazon DynamoDB](./amazon-dynamodb.md).
  - You are running petabyte-scale analytical aggregations -> use [Amazon Redshift](./amazon-redshift.md).

---

## 2. Architecture

Amazon Aurora separates **compute nodes** (Writer and up to 15 Readers in your Private DB Subnet Group) from an AWS-managed **Distributed Cluster Storage Volume** spanning **3 Availability Zones (6 storage nodes total)**.

```mermaid
flowchart TD
    App["App Tier (Lambda / ECS Fargate / EC2)"] -->|"Write SQL (TCP 3306 or 5432)"| WriterEP["Cluster Endpoint (ro.cluster-... vs .cluster-...)"]
    App -->|"Read SQL (DNS Round-Robin)"| ReaderEP["Reader Endpoint (.cluster-ro-...)"]
    WriterEP --> Writer["Primary Writer Instance (AZ-1 Private Subnet)"]
    ReaderEP --> Reader1["Aurora Replica 1 (AZ-2 Private Subnet)"]
    ReaderEP --> Reader2["Aurora Replica 2 (AZ-3 Private Subnet)"]
    Writer -->|"Redo Log Streams Only (4/6 Write Quorum)"| Storage["Shared Aurora Cluster Volume (6 Copies across AZ-1, AZ-2, AZ-3)"]
    Reader1 -.->|"Reads Shared Pages + Invalidation Cache"| Storage
    Reader2 -.->|"Reads Shared Pages + Invalidation Cache"| Storage
    Storage -->|"Continuous Incremental Backup"| S3["Managed Amazon S3 Backup Storage (14-Day Retention)"]
```

### Cluster Endpoints Explained
1. **Cluster (Writer) Endpoint** (`<cluster-id>.cluster-<random>.us-east-1.rds.amazonaws.com`): Always resolves to the single active **Writer** DB instance. Every `INSERT`/`UPDATE`/`DELETE`/DDL statement must target this endpoint. During failover, Aurora promotes a Reader and updates this CNAME in ~10–30 seconds.
2. **Reader Endpoint** (`<cluster-id>.cluster-ro-<random>.us-east-1.rds.amazonaws.com`): Automatically load-balances **new TCP connections** across all active Aurora Replicas using DNS round-robin. *(Important: existing long-lived connections stay pinned to one node until closed, and if 0 Readers exist, the Reader Endpoint resolves to the Writer).*
3. **Custom Endpoint** (`<custom-name>.cluster-custom-<random>.us-east-1.rds.amazonaws.com`): Targets a specific subset of replicas (e.g., pinning heavy BI queries to two dedicated `db.r6g.xlarge` analytics replicas so they never impact OLTP latency).
4. **Instance Endpoint** (`<instance-id>.<random>.us-east-1.rds.amazonaws.com`): Connects directly to a single specific node for administrative diagnostics. Avoid hardcoding instance endpoints in application code because failover swaps writer/reader roles.

### 6-Way Storage Quorum & Auto-Healing
- **4-of-6 Write Quorum**: Aurora writes only redo log records across the network (never full 8 KB/16 KB dirty pages like traditional MySQL/PostgreSQL), reducing network amplification dramatically. As soon as **4 out of 6** storage nodes across the 3 AZs acknowledge the write, the transaction commits!
- **3-of-6 Read Quorum**: Reads complete as long as 3 copies are reachable, meaning an entire Availability Zone failure (2 copies lost) **plus** one additional node failure still leaves Aurora readable and writable (`AZ+1` fault tolerance).

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - Competition accounts use **`HengHaTeamRole`** (`WSC2024 Day 2`) or **`LabRole`** (`IndiaSkills`). Verify permissions for both `rds:*` cluster operations and VPC/KMS operations.
- **Default Region**: **`us-east-1` (`N. Virginia`)**.
- **Required IAM Permissions**:
  - Cluster & instance lifecycle: `rds:CreateDBSubnetGroup`, `rds:CreateDBClusterParameterGroup`, `rds:CreateDBCluster`, `rds:CreateDBInstance`, `rds:ModifyDBCluster`, `rds:FailoverDBCluster`, `rds:StopDBCluster`, `rds:StartDBCluster`, `rds:CreateDBClusterSnapshot`, `rds:RestoreDBClusterToPointInTime`, `rds:DeleteDBCluster`, `rds:DeleteDBInstance`, `rds:AddTagsToResource`.
  - Supporting permissions: `ec2:DescribeSubnets`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `kms:DescribeKey`, `kms:CreateGrant`, `iam:CreateServiceLinkedRole`.
- **Dependent AWS Resources**:
  - VPC with **at least 2 Private Subnets in distinct Availability Zones** (3 AZs recommended for full 3-AZ storage alignment; 2 AZs minimum for DB Subnet Group).
  - Dedicated Aurora Security Group (`$AURORA_SG_ID`) allowing TCP `3306` (Aurora MySQL) or `5432` (Aurora PostgreSQL) strictly from Application/Lambda Security Groups (`$APP_SG_ID`)—never `0.0.0.0/0`.
- **Local CLI & DB Clients**: AWS CLI v2, `mysql` client (for Aurora MySQL) or `psql` (for Aurora PostgreSQL), and SSM Session Manager plugin.

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Private DB Subnet Group
1. Confirm top-right AWS Console Region is **`US East (N. Virginia) us-east-1`**.
2. Search **`RDS`** -> click **Subnet groups** -> **Create DB subnet group**.
3. Configure:
   - **Name**: `day2-aurora-subnets` (or `prod-aurora-subnets`).
   - **Description**: `Private multi-AZ subnets for Amazon Aurora cluster`.
   - **VPC**: Select target VPC.
   - **Availability Zones & Subnets**: Select **`us-east-1a`** and **`us-east-1b`** (and `us-east-1c` if present) and select **only Private Subnets** without IGW routes.
4. Click **Create**.

### Part B: Create the Provisioned Amazon Aurora Cluster (`WSC2024 Day 2` Compliant)
*(Note: For `IndiaSkills B23` / `S1-23` Serverless v2 scenarios, see step 5 note below—NEVER select Serverless in `WSC2024 Day 2`!)*
1. In **RDS -> Databases**, click **Create database**.
2. **Choose a database creation method**: **Standard create**.
3. **Engine options**:
   - **Engine type**: **Aurora (MySQL Compatible)** (or **Aurora (PostgreSQL Compatible)**).
   - **Engine version**: Select stable LTS version (e.g., Aurora MySQL `3.07.x` compatible with MySQL `8.0`, or Aurora PostgreSQL `16.x`).
4. **Templates**: Select **Production** (or **Dev/Test** to keep `Cost Ratio <= 1.0` with a single writer or 1 writer + 1 reader).
5. **Settings**:
   - **DB cluster identifier**: `day2-aurora-cluster`.
   - **Master username**: `admin` (or `auroraadmin`).
   - **Credentials management**: **Manage in AWS Secrets Manager** (production) or **Self managed** with strong password.
6. **Instance configuration**:
   - **DB instance class**: Select **Burstable classes (`db.t3.medium` or `db.t4g.medium`)** for cost-efficient Provisioned Aurora (`WSC2024 Day 2`), OR **Memory optimized (`db.r6g.large`)** for heavy production OLTP.
   - *(Serverless v2 only — **`District M2 B23` / `State M1 S1-23`**, PROHIBITED in WSC2024 Day 2)*: Select **Serverless v2** (`db.serverless`), set **Minimum ACUs** (`0.5` or `1`) and **Maximum ACUs** (`16`) so capacity scales dynamically during bursts without idling large instances.
7. **Availability & durability**:
   - Select **Create an Aurora Replica or Reader node in a different AZ** for high-availability Multi-AZ failover (recommended in production; evaluate single writer vs reader against Cost Ratio in timed contests).
8. **Connectivity**:
   - **VPC**: Select target VPC.
   - **DB subnet group**: `day2-aurora-subnets`.
   - **Public access**: **No** *(Mandatory: never allocate public IPs to DB nodes)*.
   - **VPC security group**: **Choose existing** -> select `$AURORA_SG_ID` (remove `default` SG).
9. **Additional configuration** (Expand thoroughly!):
   - **Initial database name**: `enterprise_db` *(Ensures schema exists immediately on creation)*.
   - **DB cluster parameter group**: Custom hardened group enforcing TLS (`require_secure_transport=ON` for MySQL or `rds.force_ssl=1` for PostgreSQL).
   - **Backup retention period**: **`14` days** *(Mandatory: `> 7` days for `WSC2024 F2` sustainability mark + bi-weekly protection)*.
   - **Encryption**: **Enable encryption** (`aws/rds` or CMK).
   - **Log exports**: Check **Audit log**, **Error log**, **Slow query log** (MySQL) or **PostgreSQL log** (PostgreSQL).
   - **Deletion protection**: Check **Enable deletion protection** *(Mandatory for `WSC2024 C2`: `1.00` mark!)*.
   - **Tags**: `env=day2`, `owner=cloud-team`, `Name=day2-aurora-cluster`.
10. Click **Create database** and wait until both Cluster and Writer/Reader instances show **Available**.

### Part C: Verify Endpoints & Create `enterprise_ops` Schema (`WSC2024 Day 2`)
1. Open **Databases -> `day2-aurora-cluster`** -> **Connectivity & security** tab.
2. Confirm two distinct DNS endpoints:
   - **Writer instance endpoint (`Type = Writer`)**: `day2-aurora-cluster.cluster-xxxx.us-east-1.rds.amazonaws.com`
   - **Reader instance endpoint (`Type = Reader`)**: `day2-aurora-cluster.cluster-ro-xxxx.us-east-1.rds.amazonaws.com`
3. Connect from a Lambda/EC2 task inside the VPC using SSM Session Manager and initialize the `enterprise_ops` table:
   ```sql
   CREATE TABLE IF NOT EXISTS enterprise_ops (
       id VARCHAR(64) PRIMARY KEY,
       val1 VARCHAR(255), val2 VARCHAR(255), val3 VARCHAR(255), val4 VARCHAR(255), val5 VARCHAR(255),
       val6 VARCHAR(255), val7 VARCHAR(255), val8 VARCHAR(255), val9 VARCHAR(255), val10 VARCHAR(255)
   );
   ```

---

## 5. AWS CLI: Complete Implementation

### Step 1: Context Variables & Security Group Setup (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export CLUSTER_ID="day2-aurora-cluster"
export SUBNET_GROUP="day2-aurora-subnets"
export PARAM_GROUP="prod-aurora-mysql8-tls"
export DB_NAME="enterprise_db"
export DB_USER="admin"
export DB_PASS="<STRONG_AURORA_PASSWORD>"
export VPC_ID="<VPC_ID>"
export PRIV_SUB_A="<PRIVATE_SUBNET_AZ1>"
export PRIV_SUB_B="<PRIVATE_SUBNET_AZ2>"
export APP_SG_ID="<APP_SECURITY_GROUP_ID>"

AURORA_SG_ID=$(aws ec2 create-security-group \
  --group-name day2-aurora-sg \
  --description "Allow Aurora MySQL 3306 strictly from App/Lambda SG" \
  --vpc-id $VPC_ID --region $AWS_REGION --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $AURORA_SG_ID --protocol tcp --port 3306 \
  --source-group $APP_SG_ID --region $AWS_REGION

echo "Captured AURORA_SG_ID=$AURORA_SG_ID"
```
- **What it does**: Creates `$AURORA_SG_ID` enforcing least-privilege port `3306` access strictly from `$APP_SG_ID` (zero `0.0.0.0/0`, zero SSH `22`).

### Step 2: Create Private DB Subnet Group & Hardened Cluster Parameter Group
```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name $SUBNET_GROUP \
  --db-subnet-group-description "Private multi-AZ subnets for Aurora" \
  --subnet-ids $PRIV_SUB_A $PRIV_SUB_B \
  --tags Key=env,Value=day2 \
  --region $AWS_REGION

aws rds create-db-cluster-parameter-group \
  --db-cluster-parameter-group-name $PARAM_GROUP \
  --db-parameter-group-family aurora-mysql8.0 \
  --description "Enforce TLS and slow query logging on Aurora MySQL 8.0" \
  --region $AWS_REGION

aws rds modify-db-cluster-parameter-group \
  --db-cluster-parameter-group-name $PARAM_GROUP \
  --parameters \
    "ParameterName=require_secure_transport,ParameterValue=ON,ApplyMethod=immediate" \
    "ParameterName=slow_query_log,ParameterValue=1,ApplyMethod=immediate" \
    "ParameterName=long_query_time,ParameterValue=1,ApplyMethod=immediate" \
  --region $AWS_REGION
```
- **Parameters**: `create-db-cluster-parameter-group` applies cluster-wide settings consistently across both Writer and all Reader instances.

### Step 3A: Create Provisioned Aurora Cluster + Writer & Reader Instances (`WSC2024 Day 2` Compliant)
```bash
# 1. Create the Cluster (Storage Volume + Control Plane)
aws rds create-db-cluster \
  --db-cluster-identifier $CLUSTER_ID \
  --engine aurora-mysql \
  --engine-version 8.0.mysql_aurora.3.07.1 \
  --master-username $DB_USER \
  --master-user-password "$DB_PASS" \
  --database-name $DB_NAME \
  --db-subnet-group-name $SUBNET_GROUP \
  --db-cluster-parameter-group-name $PARAM_GROUP \
  --vpc-security-group-ids $AURORA_SG_ID \
  --backup-retention-period 14 \
  --storage-encrypted \
  --enable-iam-database-authentication \
  --enable-cloudwatch-logs-exports '["error","slowquery","audit"]' \
  --deletion-protection \
  --copy-tags-to-snapshot \
  --tags Key=env,Value=day2 Key=Name,Value=$CLUSTER_ID \
  --region $AWS_REGION

# 2. Create Provisioned Writer Instance (NO Serverless in WSC2024 Day 2!)
aws rds create-db-instance \
  --db-instance-identifier "${CLUSTER_ID}-writer" \
  --db-cluster-identifier $CLUSTER_ID \
  --db-instance-class db.t3.medium \
  --engine aurora-mysql \
  --no-publicly-accessible \
  --tags Key=role,Value=writer \
  --region $AWS_REGION

# 3. Create Provisioned Reader Instance (Multi-AZ HA + Read Scaling)
aws rds create-db-instance \
  --db-instance-identifier "${CLUSTER_ID}-reader-1" \
  --db-cluster-identifier $CLUSTER_ID \
  --db-instance-class db.t3.medium \
  --engine aurora-mysql \
  --no-publicly-accessible \
  --tags Key=role,Value=reader \
  --region $AWS_REGION
```
- **Expected output snippet (`create-db-cluster`)**:
  ```json
  {
      "DBCluster": {
          "DBClusterIdentifier": "day2-aurora-cluster",
          "Engine": "aurora-mysql",
          "BackupRetentionPeriod": 14,
          "DeletionProtection": true,
          "StorageEncrypted": true,
          "Endpoint": "day2-aurora-cluster.cluster-xxxxxxxxxxxx.us-east-1.rds.amazonaws.com",
          "ReaderEndpoint": "day2-aurora-cluster.cluster-ro-xxxxxxxxxxxx.us-east-1.rds.amazonaws.com"
      }
  }
  ```

### Step 3B: Alternative — Aurora Serverless v2 (`District M2 B23` & `State M1 S1-23` ONLY — NOT WSC2024 Day 2!)
```bash
# ONLY use when competition/project explicitly permits Serverless v2 (e.g., District M2 B23 / State M1 S1-23)
aws rds create-db-cluster \
  --db-cluster-identifier "${CLUSTER_ID}-sv2" \
  --engine aurora-postgresql \
  --engine-version 16.4 \
  --master-username postgres \
  --master-user-password "$DB_PASS" \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=16 \
  --db-subnet-group-name $SUBNET_GROUP \
  --vpc-security-group-ids $AURORA_SG_ID \
  --backup-retention-period 14 \
  --storage-encrypted \
  --deletion-protection \
  --region $AWS_REGION

aws rds create-db-instance \
  --db-instance-identifier "${CLUSTER_ID}-sv2-writer" \
  --db-cluster-identifier "${CLUSTER_ID}-sv2" \
  --db-instance-class db.serverless \
  --engine aurora-postgresql \
  --no-publicly-accessible \
  --region $AWS_REGION
```
- **Parameters**: `--serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=16` bounds elastic scaling between 1 GiB RAM (`0.5` ACU) and 32 GiB RAM (`16` ACUs); `--db-instance-class db.serverless` activates Serverless v2 compute.

### Step 4: Capture Cluster & Reader Endpoints + Custom Analytics Endpoint
```bash
aws rds wait db-instance-available --db-instance-identifier "${CLUSTER_ID}-writer" --region $AWS_REGION

WRITER_EP=$(aws rds describe-db-clusters --db-cluster-identifier $CLUSTER_ID \
  --query 'DBClusters[0].Endpoint' --output text --region $AWS_REGION)

READER_EP=$(aws rds describe-db-clusters --db-cluster-identifier $CLUSTER_ID \
  --query 'DBClusters[0].ReaderEndpoint' --output text --region $AWS_REGION)

CLUSTER_ARN=$(aws rds describe-db-clusters --db-cluster-identifier $CLUSTER_ID \
  --query 'DBClusters[0].DBClusterArn' --output text --region $AWS_REGION)

echo "Captured WRITER_EP=$WRITER_EP | READER_EP=$READER_EP | CLUSTER_ARN=$CLUSTER_ARN"

# Optional: Create Custom Endpoint targeting dedicated analytics reader(s)
aws rds create-db-cluster-endpoint \
  --db-cluster-identifier $CLUSTER_ID \
  --db-cluster-endpoint-identifier analytics-readers \
  --endpoint-type READER \
  --static-members "${CLUSTER_ID}-reader-1" \
  --region $AWS_REGION
```

### Step 5: Failover Test, Modify, Snapshot, PITR, Stop/Start & Cleanup
```bash
# Test automatic writer promotion failover (Writer <-> Reader swap)
aws rds failover-db-cluster \
  --db-cluster-identifier $CLUSTER_ID \
  --target-db-instance-identifier "${CLUSTER_ID}-reader-1" \
  --region $AWS_REGION

# Create cluster snapshot & PITR restore into a NEW cluster
aws rds create-db-cluster-snapshot \
  --db-cluster-identifier $CLUSTER_ID \
  --db-cluster-snapshot-identifier "${CLUSTER_ID}-snap" \
  --region $AWS_REGION

aws rds restore-db-cluster-to-point-in-time \
  --source-db-cluster-identifier $CLUSTER_ID \
  --db-cluster-identifier "${CLUSTER_ID}-pitr" \
  --use-latest-restorable-time \
  --db-subnet-group-name $SUBNET_GROUP \
  --vpc-security-group-ids $AURORA_SG_ID \
  --region $AWS_REGION

# Stop / Start entire cluster (Writer + all Readers together)
aws rds stop-db-cluster --db-cluster-identifier $CLUSTER_ID --region $AWS_REGION
aws rds start-db-cluster --db-cluster-identifier $CLUSTER_ID --region $AWS_REGION

# Safe Cleanup (Delete Instances FIRST, then Cluster!)
aws rds modify-db-cluster --db-cluster-identifier $CLUSTER_ID --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier "${CLUSTER_ID}-reader-1" --skip-final-snapshot --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier "${CLUSTER_ID}-writer" --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier "${CLUSTER_ID}-writer" --region $AWS_REGION
aws rds delete-db-cluster --db-cluster-identifier $CLUSTER_ID --skip-final-snapshot --region $AWS_REGION
aws rds wait db-cluster-deleted --db-cluster-identifier $CLUSTER_ID --region $AWS_REGION
aws rds delete-db-subnet-group --db-subnet-group-name $SUBNET_GROUP --region $AWS_REGION
aws rds delete-db-cluster-parameter-group --db-cluster-parameter-group-name $PARAM_GROUP --region $AWS_REGION
aws ec2 delete-security-group --group-id $AURORA_SG_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Amazon Aurora manages two intertwined lifecycles: the **Cluster Storage Volume** (always durable across 3 AZs) and **Compute DB Instances** (either continuously provisioned nodes or Serverless v2 ACUs).

1. **Create (`creating` -> `available`)**:
   - You create the `DBCluster` first (defining encryption, backup retention, engine, endpoints, and storage volume), then attach one Writer `DBInstance` and 0–15 Reader `DBInstance`s.
2. **Failover (`available` -> `failing-over` -> `available`)**:
   - Triggered automatically on primary AZ/host failure or manually via `failover-db-cluster`. Because readers already attach to the shared storage volume, failover takes **~10–30 seconds** without replaying massive WAL files across EBS snapshots.
3. **Scaling (Compute vs. Storage)**:
   - **Storage**: Scales automatically up to 128 TiB with zero downtime; shrinks automatically on newer versions via dynamic reclamation when tables are dropped/truncated (`OPTIMIZE TABLE`).
   - **Provisioned Compute**: Add Readers with zero write downtime, or configure **Aurora Auto Scaling** on Reader count (`CPUUtilization` / `DatabaseConnections`).
   - **Serverless v2 Compute**: Scales ACUs vertically within milliseconds while preserving existing connections (`MinCapacity` = `0` auto-pause available on supported versions after inactivity timeout).
4. **Stop / Start (`available` -> `stopping` -> `stopped` -> `starting` -> `available`)**:
   - You stop/start at the **Cluster** level (`stop-db-cluster` / `start-db-cluster`), stopping all compute instances in the cluster simultaneously while billing only for shared Cluster Storage and snapshots.
   - **7-Day Auto-Start Rule**: Stopped Aurora clusters automatically restart after **7 consecutive days** for mandatory maintenance.
5. **Delete (`deleting`)**:
   - Blocked if `DeletionProtection = true`. You MUST delete every `DBInstance` inside the cluster (or remove it) before `delete-db-cluster` succeeds.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Client["Scoring Client / App"] -->|"POST /post_data and GET /get_value"| APIGW["API Gateway + AWS WAF + X-Ray"]
    APIGW -->|"AWS_PROXY"| Lambda["AWS Lambda (VPC Private Subnets)"]
    Lambda -->|"TCP 3306 (Cluster Writer EP)"| Writer["Aurora Writer Instance"]
    Lambda -->|"TCP 3306 (Reader EP - Optional)"| Reader["Aurora Reader Instance"]
    Writer <-->|"6-Way Storage"| Storage["Aurora Distributed Volume"]
    Reader -.->|"Shared Reads"| Storage
    Secrets["AWS Secrets Manager"] -.->|"Credentials"| Lambda
    AuroraS3["Aurora -> S3 Integration"] -.->|"LOAD DATA / SELECT INTO OUTFILE S3"| S3Bucket["Amazon S3 Bucket"]
```

### Integration 1: API Gateway + VPC-Bound Lambda -> Provisioned Aurora (`WSC2024 Day 2` Enterprise Operation API)
- **Source & Destination**: API Gateway (`POST /post_data`, `GET /get_value?id=<id>`) -> AWS Lambda (`Python 3.12` in VPC Private Subnets) -> Provisioned Aurora MySQL (`day2-aurora-cluster`).
- **Purpose**: Dynamically update columns `val1..val10` on row `id` (`POST /post_data` with `{"id":"01","column":"val1","value":"456"}`) and serve JSON `{"id":"01","val1":"456",...,"val10":null}` via `GET /get_value?id=01`.
- **Prerequisites**: VPC Private Subnets, `$LAMBDA_SG_ID`, `$AURORA_SG_ID`, Secrets Manager VPC Endpoint (or encrypted env vars / Secrets Manager) and Lambda execution role with `AWSLambdaVPCAccessExecutionRole`.
- **IAM Permissions**: `ec2:CreateNetworkInterface`, `ec2:DescribeNetworkInterfaces`, `ec2:DeleteNetworkInterface` (for VPC-bound Lambda ENIs), plus `secretsmanager:GetSecretValue` (or `rds-db:connect` for IAM auth).
- **Network Connectivity & Ports**: Lambda ENI `$LAMBDA_SG_ID` -> outbound TCP `3306` -> `$AURORA_SG_ID` inbound TCP `3306` from `$LAMBDA_SG_ID`.
- **Security Configuration**: Enforce `require_secure_transport=ON` in Aurora, validate `column` in Python strictly against a frozen whitelist `{"val1", ..., "val10"}` to prevent SQL injection, and use parameterized `%s` placeholders!
- **Console Steps**:
  1. Attach Lambda to the same VPC Private Subnets with `$LAMBDA_SG_ID`.
  2. Authorize `$LAMBDA_SG_ID` on `$AURORA_SG_ID` port `3306`.
  3. Set Lambda environment variables `DB_WRITER_HOST=$WRITER_EP`, `DB_READER_HOST=$READER_EP`, `DB_NAME=enterprise_db`, `SECRET_ARN=$SECRET_ARN`.
- **CLI Commands**:
  ```bash
  aws ec2 authorize-security-group-ingress \
    --group-id $AURORA_SG_ID --protocol tcp --port 3306 \
    --source-group $LAMBDA_SG_ID --region $AWS_REGION
  ```
- **Testing**:
  ```bash
  curl -s -X POST "https://<API_ID>.execute-api.us-east-1.amazonaws.com/prod/post_data" \
    -H "Content-Type: application/json" \
    -d '{"id":"01","column":"val1","value":"456"}'

  curl -s "https://<API_ID>.execute-api.us-east-1.amazonaws.com/prod/get_value?id=01"
  ```
- **Troubleshooting**: If Lambda hangs for 30s and times out, verify Lambda has `secretsmanager` VPC Interface Endpoint (a VPC-bound Lambda has **no public internet access** to call `secretsmanager.us-east-1.amazonaws.com` unless a NAT Gateway or Secrets Manager VPC Endpoint exists!).

### Integration 2: Aurora Serverless v2 + RDS Data API / RDS Proxy (`District M2 B23` / `State M1 S1-23`)
- **Source & Destination**: Event-driven microservices / AWS Lambda -> **RDS Proxy** (or **Aurora RDS Data API** over HTTPS) -> Aurora Serverless v2 cluster.
- **Purpose**: Handle rapid serverless connection bursts during sudden ACU scaling events without `max_connections` exhaustion or VPC ENI cold-start penalties (with Data API).
- **Network Connectivity & Ports**: RDS Proxy connects over TCP `5432`/`3306` inside VPC; Data API connects over HTTPS `443` via `rds-data:ExecuteStatement` without requiring Lambda to reside inside the VPC.
- **CLI Commands**:
  ```bash
  # Enable RDS Data API on supported Aurora Serverless v2 / Provisioned cluster
  aws rds enable-http-endpoint \
    --resource-arn $CLUSTER_ARN \
    --region $AWS_REGION
  ```
- **Testing**:
  ```bash
  aws rds-data execute-statement \
    --resource-arn $CLUSTER_ARN \
    --secret-arn $SECRET_ARN \
    --database $DB_NAME \
    --sql "SELECT 1;" --region $AWS_REGION
  ```
- **Troubleshooting**: `BadRequestException: HttpEndpoint is not enabled` -> verify engine version supports Data API and `enable-http-endpoint` succeeded.

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - Aurora encrypts the distributed 6-way storage cluster, automated snapshots, replicas, and backtrack logs using AES-256 via AWS KMS (`--storage-encrypted`).
  - Just like standard RDS, **you cannot encrypt an unencrypted Aurora cluster in place**—you must snapshot -> copy snapshot with `--kms-key-id` -> restore new encrypted cluster.
- **AWS-Managed vs. Customer-Managed KMS Keys (`CMK`)**:
  - Use `aws/rds` for standard workloads; use a Customer-Managed KMS Key (`CMK`) with key rotation enabled when sharing snapshots across AWS accounts or enforcing fine-grained `kms:CreateGrant` policies.
- **Encryption in Transit (TLS/SSL)**:
  - Set `require_secure_transport=ON` (Aurora MySQL) or `rds.force_ssl=1` (Aurora PostgreSQL) in the **DB Cluster Parameter Group** so unencrypted connections are rejected immediately.
- **IAM Authentication & Secrets Management**:
  - Use **AWS Secrets Manager** (`manage-master-user-password` or custom rotation secret) and enable `--enable-iam-database-authentication` for role-based `rds-db:connect` access.
- **Public Access Prevention**:
  - Always deploy `--no-publicly-accessible` on every Writer and Reader instance inside a **Private DB Subnet Group** with zero public IPs and zero `0.0.0.0/0` SG rules.

### Security Checklist
- **[Mandatory]** Place all Aurora DB instances in Private DB Subnets (`--no-publicly-accessible`).
- **[Mandatory]** Allow inbound port `3306`/`5432` in `$AURORA_SG_ID` strictly from App/Lambda Security Groups; zero `0.0.0.0/0`, zero SSH `22`.
- **[Mandatory]** Enable `--storage-encrypted` on cluster creation and enforce TLS (`require_secure_transport=ON` / `rds.force_ssl=1`) in the Cluster Parameter Group.
- **[Mandatory]** Enable **Deletion Protection** (`--deletion-protection`) on the Aurora Cluster (`WSC2024 C2`).
- **[Competition-Specific]** Set `BackupRetentionPeriod > 7` days (`14` days for `WSC2024 F2`), export logs (`error`, `slowquery`, `audit`), and **NEVER deploy Aurora Serverless on `WSC2024 Day 2`**.
- **[Recommended]** Store credentials in AWS Secrets Manager with automatic rotation and never hardcode DB passwords in Lambda/EC2 code.
- **[Optional]** Enable **Database Activity Streams** (encrypted via KMS) for real-time imperative SQL auditing to Kinesis Data Streams.

---

## 9. Monitoring

- **Key CloudWatch Metrics (`AWS/RDS` Namespace, Cluster & Instance Dimensions)**:
  - `VolumeBytesUsed`: Tracks actual distributed storage consumed (bills per GiB-month; shrinks dynamically on table drops in modern versions).
  - `VolumeReadIOPs` / `VolumeWriteIOPs`: Crucial for tracking I/O billing in Standard I/O mode vs deciding when to switch to **Aurora I/O-Optimized**.
  - `AuroraReplicaLag` (MySQL) / `AuroraReplicaLagMaximum` (PostgreSQL): Tracks sub-20-ms replication lag across readers. Alerts above `100` ms signal heavy read contention or stale long transactions.
  - `CPUUtilization`, `FreeableMemory`, `DatabaseConnections`: Monitor per Writer/Reader instance.
  - `ServerlessDatabaseCapacity` & `ACUUtilization` *(Serverless v2 — `District M2 B23` / `State M1 S1-23`)*: Monitor to verify ACU ceiling (`MaxCapacity`) isn't throttled during spikes and `MinCapacity` isn't over-provisioned when idle.
- **CloudWatch Logs & Performance Insights**:
  - Enable Performance Insights on Writer & Readers to catch top SQL waits (`synch/cond/sql/THD::LOCK_thd_data`, `IO:XactSync`).
  - Export `error`, `slowquery`, `audit` (MySQL) or `postgresql` (PostgreSQL) to CloudWatch Logs.
- **CloudWatch Alarm + SNS CLI Example**:
  ```bash
  TOPIC_ARN=$(aws sns create-topic --name aurora-alerts --region $AWS_REGION --query 'TopicArn' --output text)

  aws cloudwatch put-metric-alarm \
    --alarm-name "${CLUSTER_ID}-high-cpu" \
    --namespace AWS/RDS --metric-name CPUUtilization \
    --dimensions Name=DBClusterIdentifier,Value=$CLUSTER_ID \
    --statistic Average --period 300 --evaluation-periods 2 \
    --threshold 80 --comparison-operator GreaterThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION

  aws cloudwatch put-metric-alarm \
    --alarm-name "${CLUSTER_ID}-replica-lag" \
    --namespace AWS/RDS --metric-name AuroraReplicaLag \
    --dimensions Name=DBClusterIdentifier,Value=$CLUSTER_ID \
    --statistic Maximum --period 60 --evaluation-periods 3 \
    --threshold 100 --comparison-operator GreaterThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION
  ```
- **AWS CloudTrail**: Audits `CreateDBCluster`, `FailoverDBCluster`, `ModifyDBCluster`, `DeleteDBCluster`, and `CreateDBClusterSnapshot`.

---

## 10. Verification

### 1. Console Verification
- **RDS -> Databases -> `day2-aurora-cluster`**:
  - Verify **Engine** is `Aurora MySQL` / `Aurora PostgreSQL`, instance class is provisioned (e.g., `db.t3.medium`, NOT `db.serverless` for WSC2024 Day 2).
  - Verify **Deletion protection = Enabled**, **Backup retention period = 14 days**, **Encryption = Enabled**, **Publicly accessible = No** on every member instance.

### 2. CLI Verification
```bash
aws rds describe-db-clusters \
  --db-cluster-identifier $CLUSTER_ID \
  --query 'DBClusters[0].{Status:Status,Engine:Engine,DelProt:DeletionProtection,BackupDays:BackupRetentionPeriod,Encrypted:StorageEncrypted,WriterEP:Endpoint,ReaderEP:ReaderEndpoint,Members:DBClusterMembers[*].{ID:DBInstanceIdentifier,Writer:IsClusterWriter}}' \
  --output json --region $AWS_REGION

aws rds describe-db-instances \
  --filters "Name=db-cluster-id,Values=${CLUSTER_ID}" \
  --query 'DBInstances[*].{ID:DBInstanceIdentifier,Class:DBInstanceClass,Status:DBInstanceStatus,Public:PubliclyAccessible,AZ:AvailabilityZone}' \
  --output table --region $AWS_REGION
```
- **Expected Output**: `Status = "available"`, `DeletionProtection = true`, `BackupRetentionPeriod = 14`, `StorageEncrypted = true`, `Public = False`, and `Class` shows `db.t3.medium` (Provisioned) or `db.serverless` (only when Serverless v2 is explicitly desired).

### 3. Functional SQL & Failover Test
- Connect to `$WRITER_EP` (`SELECT @@innodb_read_only;` returns `0` on Writer) and `$READER_EP` (`SELECT @@innodb_read_only;` returns `1` on Reader).
- Insert a test row via Writer and read immediately from Reader.

---

## 11. Troubleshooting

### Case 1: `ERROR 1290 (HY000): The MySQL server is running with the --read-only option`
- **Symptom**: Application writes (`INSERT`/`UPDATE`) fail intermittently or permanently after failover with `read-only` error.
- **Diagnosis**: Application connected to the **Reader Endpoint** (`cluster-ro-...`) or cached the DNS IP of the **old Writer** (now demoted to a Reader after failover!).
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-clusters --db-cluster-identifier $CLUSTER_ID \
    --query 'DBClusters[0].{Endpoint:Endpoint,Members:DBClusterMembers[*].{ID:DBInstanceIdentifier,IsWriter:IsClusterWriter}}' --region us-east-1
  dig +short "$WRITER_EP"
  ```
- **Root Cause**: Application connection pool or JVM/Node DNS cache held the stale IP address beyond the 5-second Aurora DNS TTL, or `config` used `.cluster-ro-` for writes.
- **Fix**: Point writes exclusively to the **Cluster Endpoint** (`.cluster-`), lower DNS TTL caching in the app runtime (e.g., JVM `networkaddress.cache.ttl=1`), or route through **RDS Proxy** / AWS Advanced JDBC/Python wrapper which handles writer topology awareness natively.
- **Verification**: Re-test write SQL; `SELECT @@innodb_read_only;` returns `0`.

### Case 2: Surprise High Aurora Bill Due to Storage I/O Charges (`VolumeReadIOPs` / `VolumeWriteIOPs`)
- **Symptom**: Monthly Aurora bill or Cost Ratio `[CR]` exceeds expectations despite modest `db.t3.medium` compute usage.
- **Diagnosis**: Under **Aurora Standard** storage configuration, AWS bills **$0.20 per 1 million I/O requests** in addition to compute and GiB storage. Full table scans or heavy unindexed writes generate billions of I/Os.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name VolumeReadIOPs \
    --dimensions Name=DBClusterIdentifier,Value=$CLUSTER_ID \
    --start-time "$(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 3600 --statistics Sum --region us-east-1
  ```
- **Root Cause**: Missing secondary indexes on high-read tables (`WHERE val1 = ...` causing sequential scans) or genuinely I/O-intensive workload exceeding 25% of total spend.
- **Fix**: Add proper SQL indexes first (`EXPLAIN ANALYZE`), increase `BufferCacheHitRatio` (ensure working set fits in RAM), or switch cluster storage type to **Aurora I/O-Optimized** (`--storage-type aurora-iopt1`) when I/O charges exceed ~25% of total cluster spend.
- **Verification**: `VolumeReadIOPs` drops sharply after indexing, or monthly I/O line item drops to `$0` on `aurora-iopt1`.

### Case 3: Aurora Serverless v2 Latency Spike / Connection Drops During Rapid Burst (`District M2 B23`)
- **Symptom**: Sudden 10x traffic surge causes initial request timeouts before Serverless v2 settles.
- **Diagnosis**: `MinCapacity` was set too low (`0.5` ACU = 1 GiB RAM) or `0` (auto-pause enabled on supported versions), forcing cold buffer-pool warmup or exceeding `max_connections` tied to `MinCapacity` before scale-up finishes.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name ServerlessDatabaseCapacity \
    --dimensions Name=DBClusterIdentifier,Value="${CLUSTER_ID}-sv2" \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 60 --statistics Minimum,Maximum --region us-east-1
  ```
- **Root Cause**: `max_connections` in PostgreSQL/MySQL scales with current memory/ACU, or `MaxCapacity` ceiling was hit (`ACUUtilization = 100%`).
- **Fix**: Raise `MinCapacity` (e.g., `2` ACUs for latency-sensitive prod APIs), raise `MaxCapacity`, keep buffer pool warm, and place **RDS Proxy** in front of the cluster.
- **Verification**: `ACUUtilization` stays below `80%` and p95 latency stabilizes during synthetic burst tests.

### Case 4: `Cannot delete DBCluster: One or more DB instances are still associated`
- **Symptom**: Running `aws rds delete-db-cluster` returns `InvalidDBClusterStateFault`.
- **Diagnosis**: Aurora requires all member DB instances (Writer and Readers) to be deleted individually before the cluster container can be deleted.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-clusters --db-cluster-identifier $CLUSTER_ID --query 'DBClusters[0].DBClusterMembers' --region us-east-1
  ```
- **Root Cause**: Writer/Reader instance deletion was skipped or still in `deleting` state, or cluster `DeletionProtection` is still `true`.
- **Fix**: Disable cluster `DeletionProtection`, delete every `DBInstance` in `DBClusterMembers`, wait for `db-instance-deleted`, then delete the cluster.
- **Verification**: `aws rds describe-db-clusters --db-cluster-identifier $CLUSTER_ID` returns `DBClusterNotFoundFault`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
1. **Compute Instance Hours (or ACU-Hours)**: Each Writer and Reader instance bills per second/hour (`db.t3.medium` ~$0.082/hr in `us-east-1`; Serverless v2 bills ~$0.12/ACU-hour).
2. **Cluster Storage & I/O**:
   - **Aurora Standard**: `$0.10/GB-month` (charged strictly for `VolumeBytesUsed` high-water mark, shared across all 15 replicas!) + `$0.20 per 1M I/O requests`.
   - **Aurora I/O-Optimized**: ~30% higher compute + `$0.225/GB-month`, **$0 I/O charges** (saves up to 40% for I/O-heavy OLTP).
3. **Backup Storage**: Free up to `100%` of `VolumeBytesUsed` across the Region; extra snapshots or >100% retention changes bill `$0.021/GB-month`.
4. **Cost Ratio Trap (`WSC2024 Day 2`)**: Deploying multi-node `db.r6g.4xlarge` clusters or leaving Global Database secondary regions running wrecks `[CR] <= 1.0`. Use a single provisioned `db.t3.medium` writer (or 1 writer + 1 small reader only if HA check requires) for cost-tight matches.

### Safe Cleanup Order
1. Disable Deletion Protection (`modify-db-cluster --no-deletion-protection --apply-immediately`).
2. Delete all custom endpoints (`delete-db-cluster-endpoint`) if created.
3. Delete all Reader and Writer `DBInstance` members and wait until `db-instance-deleted`.
4. Delete the `DBCluster` (`delete-db-cluster --skip-final-snapshot` in labs or `--final-db-cluster-snapshot-identifier` in prod) and wait until `db-cluster-deleted`.
5. Delete DB Subnet Group, DB Cluster Parameter Group, and `$AURORA_SG_ID`.

---

## 13. Competition Quick Notes

- **Region**: **`us-east-1`** strictly.
- **PROHIBITED IN `WSC2024 Day 2`**: **NEVER use Aurora Serverless (`db.serverless` / Aurora Serverless v1/v2)** in WSC2024 Day 2—serverless DBs are explicitly banned! Use **Provisioned Amazon Aurora** (`db.t3.medium` or `db.t4g.medium`).
- **ALLOWED / TESTED IN `IndiaSkills 2025` (`District M2 B23`, `State M1 S1-23`)**: Use **Aurora Serverless v2** with well-tuned `MinCapacity`/`MaxCapacity` ACUs (`0.5`–`16`) and monitor `ServerlessDatabaseCapacity` & `ACUUtilization` when solving variable DB spike design questions.
- **WSC2024 Day 2 Marks Attached to Aurora**:
  - `C2` (`1.00` mark): **RDS/Aurora Deletion Protection ON**.
  - `F2` (`1.00` mark): **RDS/Aurora Backup Retention `> 7` days (`14` days)**.
  - Enterprise API (`GET /get_value?id=<id>` & `POST /post_data`): Create `enterprise_ops(id, val1..val10)` all `VARCHAR` and validate dynamic `column` names against an explicit whitelist!
- **Rapid Verification One-Liner**:
  ```bash
  aws rds describe-db-clusters --region us-east-1 --query "DBClusters[*].{ID:DBClusterIdentifier,Engine:Engine,Status:Status,DelProt:DeletionProtection,BackupDays:BackupRetentionPeriod,Encrypted:StorageEncrypted,Writer:Endpoint,Reader:ReaderEndpoint}" --output table
  ```

---

## 14. Official References

- Amazon Aurora User Guide: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html
- Amazon Aurora Storage and Reliability (6-Way 3-AZ Quorum): https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html
- Amazon Aurora Endpoints Explained: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html
- Using Amazon Aurora Serverless v2: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html
- AWS CLI v2 `rds` Reference: https://docs.aws.amazon.com/cli/latest/reference/rds/index.html
- Security in Amazon Aurora: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.html
