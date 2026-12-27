# Amazon Relational Database Service (Amazon RDS)

## 1. Introduction

**Amazon Relational Database Service (Amazon RDS)** is a fully managed relational database service that automates provisioning, OS and engine patching, automated snapshots, point-in-time recovery (PITR), storage scaling, Multi-AZ high availability failover, and read-replica scaling across commercial and open-source SQL engines (**PostgreSQL**, **MySQL**, **MariaDB**, **Oracle**, **Microsoft SQL Server**, and **IBM Db2**).

Instead of launching Amazon EC2 instances, formatting EBS volumes, installing `postgresql` packages, configuring `pg_hba.conf`, scripting cron `pg_dump` backups, and managing Pacemaker failover manually, Amazon RDS exposes a managed database endpoint (`<identifier>.<random>.us-east-1.rds.amazonaws.com`) while keeping underlying OS/hypervisor patching and backup durability inside AWS's operational responsibility.

### Purpose & Real-World Examples
- **Transactional OLTP Web & Microservice Backends**: Powering e-commerce checkout ledgers, healthcare patient records, ERP systems, and user account stores requiring strict ACID compliance, foreign keys, and predictable single-digit-millisecond SQL queries.
- **UnicornTech Batch Anomaly Pipeline (`WSC2024 TP53 Day 1`)**: `DataProcessingAPP` reads raw records from Amazon DynamoDB (`FeedbackTable`), normalizes them, and persists rows into a **non-serverless PostgreSQL RDS** table named `DataProcessingAPP` inside `Data-Processing-VPC`, which `DataExtractionAPP` (in `Data-Extraction-VPC` via VPC Peering) then reads and stores in SSM Parameter Store.
- **Read-Heavy Retail & Analytics Offloading (`IndiaSkills 2025 District M2 B01 / B09` & `State M1 S1-01 / S1-09`)**: Keeping a Multi-AZ primary for OLTP writes while offloading reporting and search traffic to an asynchronous **RDS Read Replica** so analytical scans never degrade checkout write latency.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Zero OS/DB-engine patching burden; automated minor version upgrades | No SSH or root OS shell access (`rds_superuser` / `rds_admin` privileges only) |
| Native Multi-AZ synchronous standby with automatic DNS failover (~60–120 s) | Fixed hourly compute billing unless explicitly stopped (and auto-restarts after 7 days) |
| Automated daily snapshots + transaction log PITR up to 35 days (`>7` days easily met) | Maximum 15 Read Replicas per MySQL/PostgreSQL/MariaDB instance (unlike Aurora's 6-way shared storage) |
| One-click CloudWatch Logs export (`postgresql`, `upgrade`, `slowquery`, `error`) | Storage size (`AllocatedStorage`) cannot be shrunk in place after scaling up |
| Native KMS encryption at rest (`gp3`/`io2`) + TLS 1.2/1.3 enforcement via Parameter Groups | High connection concurrency from Lambda/Fargate requires connection pooling (RDS Proxy) |

### When to Use vs. When NOT to Use
- **Use Amazon RDS** when you need standard PostgreSQL/MySQL/SQL Server/Oracle compatibility, strict relational schemas/JOINs, predictable `Cost Ratio`, explicit single-instance control (`db.t3.micro`/`db.t4g.micro`/`db.m6i.large`), or when competition rules prohibit serverless DBs (`WSC2024 Day 1` requires standard non-serverless RDS PostgreSQL).
- **Do NOT use Amazon RDS** when you require:
  - Sub-second global multi-region shared storage or 10+ auto-scaling read replicas -> use [Amazon Aurora](./amazon-aurora.md).
  - Schemaless key-value / single-digit-ms serverless scale -> use [Amazon DynamoDB](./amazon-dynamodb.md).
  - Petabyte-scale columnar OLAP data warehousing -> use [Amazon Redshift](./amazon-redshift.md).
  - Sub-millisecond in-memory session caching -> use [Amazon ElastiCache](./amazon-elasticache.md).
  - OS-level root kernel extensions or unsupported custom DB plugins -> self-manage on [Amazon EC2](../03-Compute/amazon-ec2.md).

---

## 2. Architecture

Amazon RDS provisions dedicated compute ENIs inside **Private Subnets** defined by a **DB Subnet Group** (spanning at least two Availability Zones) attached to EBS storage (`gp3` or `io2`) encrypted via AWS KMS, while restricting client connectivity through VPC Security Groups and keeping the RDS management control plane isolated from the public internet.

```mermaid
flowchart TD
    App["App Tier (EC2 / ECS Fargate / Lambda in Private Subnets)"] -->|"TCP 5432 or 3306 (TLS Enforced)"| DNS["RDS Endpoint DNS Name (Private IP Resolution)"]
    DNS -->|"Active Primary ENI"| Primary["RDS Primary Instance (AZ-1 Private DB Subnet)"]
    Primary -->|"EBS Block Storage (gp3/io2 + KMS Encrypted)"| PrimaryEBS["Primary EBS Volume"]
    Primary -->|"Synchronous Block Replication (Multi-AZ)"| Standby["RDS Standby Instance (AZ-2 Private DB Subnet)"]
    Standby -->|"Mirrored EBS Volume"| StandbyEBS["Standby EBS Volume"]
    Primary -->|"Asynchronous Replication"| Replica["RDS Read Replica (AZ-2 or Cross-Region)"]
    Primary -->|"Automated Snapshots + Transaction Logs (5 min)"| S3Backup["Managed Amazon S3 Backup Storage (14-Day Retention)"]
    Primary -->|"CloudWatch Logs Export (postgresql, upgrade)"| CWLogs["Amazon CloudWatch Logs"]
    SecretMgr["AWS Secrets Manager / SSM"] -.->|"Credentials & Rotation"| App
```

### Internal Mechanics & Dependencies
1. **DB Subnet Group (`DBSubnetGroup`)**: A collection of subnets across **at least two Availability Zones** within the same VPC. Even when deploying a Single-AZ instance (`--no-multi-az`), AWS requires a Multi-AZ DB Subnet Group so AWS can relocate or convert the instance to Multi-AZ cleanly. Always populate it strictly with **Private Subnets** that have no route to an Internet Gateway (`IGW`).
2. **Primary vs. Multi-AZ Standby**:
   - In **Multi-AZ DB Instance** deployment, AWS maintains a passive standby replica in a second AZ with **synchronous storage replication**. You **cannot** read from the standby directly. When the primary fails or undergoes maintenance, AWS flips the canonical DNS CNAME to the standby ENI in roughly **60–120 seconds**.
   - In **Multi-AZ DB Cluster** deployment (MySQL/PostgreSQL), AWS provisions one writer and two readable standby instances across three AZs with semi-synchronous quorum replication, cutting failover time to ~35 seconds and allowing read traffic on standbys.
3. **Read Replicas**: Separate RDS instances populated asynchronously from the primary's WAL (PostgreSQL) or binlog (MySQL). Each Read Replica has its own DNS endpoint and supports reporting queries (`ReplicaLag` metric tracks seconds behind primary).
4. **DB Parameter Groups & Option Groups**:
   - **DB Parameter Group**: Engine-level configuration (`rds.force_ssl`, `max_connections`, `log_statement`, `slow_query_log`, `shared_buffers`). Static parameters require a manual **Reboot** to take effect (`ApplyMethod=pending-reboot`).
   - **Option Group**: Extra engine features (e.g., MySQL `MARIADB_AUDIT_PLUGIN` or Oracle TDE/OEM). PostgreSQL primarily uses Parameter Groups and in-DB extensions (`CREATE EXTENSION pgaudit;`).
5. **Network & Security Boundaries**: RDS has no SSH access. Every packet enters via an AWS-managed Elastic Network Interface (ENI) inside your DB Subnet Group and is evaluated by the attached **VPC Security Group** (inbound TCP `5432` for PostgreSQL or `3306` for MySQL strictly from application Security Group IDs—never `0.0.0.0/0`).

---

## 3. Prerequisites

- **AWS Account & IAM Role Context**:
  - Competition environments use **`LabRole`** (IndiaSkills / AWS Academy) or **`HengHaTeamRole`** (WSC2024). Inspect role policies first (`aws iam get-role-policy` / `aws iam list-attached-role-policies`) so you know whether custom KMS keys or IAM DB roles are permitted.
- **Default Region**: **`us-east-1` (`N. Virginia`)** strictly mandated across IndiaSkills 2025 and WSC2024 TP53.
- **Required IAM Permissions**:
  - RDS lifecycle: `rds:CreateDBSubnetGroup`, `rds:CreateDBParameterGroup`, `rds:ModifyDBParameterGroup`, `rds:CreateDBInstance`, `rds:ModifyDBInstance`, `rds:DescribeDBInstances`, `rds:StartDBInstance`, `rds:StopDBInstance`, `rds:RebootDBInstance`, `rds:CreateDBSnapshot`, `rds:RestoreDBInstanceToPointInTime`, `rds:DeleteDBInstance`, `rds:AddTagsToResource`.
  - Supporting services: `ec2:DescribeSubnets`, `ec2:DescribeVpcs`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `kms:DescribeKey`, `kms:CreateGrant`, `logs:CreateLogGroup`, `logs:DescribeLogGroups`, `iam:CreateServiceLinkedRole` (needed first time RDS runs in an account for `AWSServiceRoleForRDS`).
- **Dependent AWS Resources**:
  - Existing VPC (`Data-Processing-VPC` in WSC2024 Day 1, or custom `10.0.0.0/16` VPC) with **at least 2 Private Subnets in different AZs** (e.g., `us-east-1a` and `us-east-1b`).
  - Application Security Group (`$APP_SG_ID`) and Database Security Group (`$RDS_SG_ID`) allowing inbound TCP `5432` (PostgreSQL) or `3306` (MySQL) only from `$APP_SG_ID` (or peered VPC CIDR in multi-VPC setups).
- **Local CLI & Client Tools**:
  - AWS CLI v2 (`aws --version`), PostgreSQL client (`psql`) or MySQL client (`mysql`), plus AWS Systems Manager Session Manager plugin if connecting from a private EC2/container via SSM without SSH.

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Private DB Subnet Group
1. Sign in to the AWS Console and verify the Region selector in the top-right corner displays **`US East (N. Virginia) us-east-1`**.
2. In the top Console Search bar, type **`RDS`** and select **RDS**.
3. In the left navigation pane, click **Subnet groups** -> click **Create DB subnet group**.
4. Configure **Subnet group details**:
   - **Name**: `prod-private-db-subnets` (or `day1-postgres-subnets` in WSC2024 Day 1). *(Why: Identifies the isolated subnet set attached to the RDS ENI).*
   - **Description**: `Private multi-AZ subnets isolated from IGW`.
   - **VPC**: Select your target VPC (e.g., `Data-Processing-VPC`).
5. Under **Add subnets**:
   - **Availability Zones**: Select **`us-east-1a`** and **`us-east-1b`** (minimum 2 AZs required by RDS).
   - **Subnets**: Choose **only private subnets** whose route tables contain NO route (`0.0.0.0/0`) to an Internet Gateway. *(Why: Guarantees RDS can never accidentally obtain routable public exposure even if modified later).*
6. Click **Create**.

### Part B: Create a Hardened DB Parameter Group (TLS & Audit Logging)
1. In the RDS left navigation pane, click **Parameter groups** -> **Create parameter group**.
2. Select:
   - **Engine type**: `PostgreSQL` (or `MySQL`).
   - **Parameter group family**: Match your major engine version (e.g., `postgres16` or `mysql8.0`).
   - **Type**: `DB Parameter Group`.
   - **Group name**: `prod-postgres16-hardened` | **Description**: `Enforces SSL and logs statements`.
3. Click **Create**. Open the created group -> click **Edit**:
   - For **PostgreSQL**: Search `rds.force_ssl`, change value to **`1`** *(Why: Rejects unencrypted plaintext TCP connections)*; search `log_connections` and `log_disconnections`, set to **`1`**; search `log_min_duration_statement`, set to **`1000`** (logs queries slower than 1 second).
   - For **MySQL**: Search `require_secure_transport`, set to **`ON`**; search `slow_query_log`, set to **`1`**; search `general_log`, set to **`1`** (or use MariaDB Audit Plugin if auditing DML).
4. Click **Save changes**.

### Part C: Create the Amazon RDS Database Instance
1. In the RDS left navigation pane, click **Databases** -> **Create database**.
2. **Choose a database creation method**: Select **Standard create** *(Why: Exposes security, subnet group, backup retention, log export, and deletion protection controls that Easy Create hides)*.
3. **Engine options**:
   - **Engine type**: **PostgreSQL** (or **MySQL**).
   - **Engine version**: Select latest stable PostgreSQL `16.x` (or `15.x` / MySQL `8.0.x`).
4. **Templates**:
   - Choose **Production** (enables Multi-AZ and Provisioned/gp3 defaults) or **Free tier / Dev/Test** (`db.t3.micro` for tight competition Cost Ratio `[CR] <= 1.0`, while manually enabling Multi-AZ/backups if required).
5. **Availability and durability**:
   - Choose **Multi-AZ DB instance** for production high availability (`B01`/`B09`), or **Single DB instance** only if strict single-node Cost Ratio constraints apply (verify competition rubric).
6. **Settings**:
   - **DB instance identifier**: `day1-postgres` (or `prod-app-postgres`).
   - **Credentials Settings**:
     - **Master username**: `postgres` (avoid default `admin` if policy requires custom name).
     - Select **Manage master credentials in AWS Secrets Manager** *(Recommended in production for automatic rotation)* OR **Self managed** with a strong 20+ character password (avoid `@`, `/`, `"` in connection strings).
7. **Instance configuration & Storage**:
   - **DB instance class**: Burstable `db.t3.micro` / `db.t4g.micro` (cost-optimal competition workloads) or Memory-optimized `db.r6g.large` (production OLTP).
   - **Storage type**: **General Purpose SSD (`gp3`)** *(Why: 3,000 baseline IOPS / 125 MB/s without `gp2` burst exhaustion)*.
   - **Allocated storage**: `20` GiB. Enable **Storage autoscaling** with **Maximum storage threshold** (`100` GiB) to prevent disk-full crashes while capping unexpected runaway growth.
8. **Connectivity**:
   - **Compute resource**: Don't connect to an EC2 compute resource (configure Security Groups explicitly).
   - **VPC**: Select target VPC (`Data-Processing-VPC`).
   - **DB subnet group**: Select `prod-private-db-subnets` (`day1-postgres-subnets`).
   - **Public access**: **No** *(Mandatory: `--no-publicly-accessible` prevents public IP assignment)*.
   - **VPC security group**: **Choose existing** -> select `$RDS_SG_ID` (remove `default` SG!).
   - **Database port**: `5432` (PostgreSQL) or `3306` (MySQL).
9. **Database authentication**: Select **Password and IAM database authentication** *(Why: Allows EC2/Lambda roles to obtain 15-minute short-lived auth tokens alongside password auth)*.
10. **Monitoring & Additional configuration** (Expand **Additional configuration** — critical for marks!):
    - **Initial database name**: `unicorndb` (or `appdb`). *(Why: RDS skips creating an initial database if left blank, causing apps to fail connecting unless explicitly specified)*.
    - **DB parameter group**: Select `prod-postgres16-hardened`.
    - **Backup**: Enable automated backups -> **Backup retention period**: **`14` days** *(Mandatory in WSC2024 Day 1/2: satisfies `> 7` days for `F1`/`F2` sustainability marks and bi-weekly backup rules)*.
    - **Encryption**: Check **Enable encryption** -> choose `aws/rds` or Customer Managed KMS Key (`CMK`).
    - **Log exports**: Check **PostgreSQL log** (`postgresql`) and **Upgrade log** (`upgrade`) *(Mandatory in WSC2024 Day 1 Criterion `D1`: `1.00` mark!)*.
    - **Maintenance**: Check **Enable deletion protection** *(Mandatory in WSC2024 Day 1 `C1` & Day 2 `C2`: `1.00` mark!)*.
    - **Tags**: Add `env=prod` (or `env=day1`), `owner=cloud-team`, `Name=day1-postgres`.
11. Click **Create database** and wait ~5–10 minutes until **Status** becomes **Available**.

### Part D: Verify in Console & Create `DataProcessingAPP` Table (`WSC2024 Day 1`)
1. Click the instance identifier -> **Connectivity & security** tab -> copy **Endpoint** and verify **Publicly accessible = No**, **Security groups = `$RDS_SG_ID`**, **Subnets = Private**.
2. Click **Configuration** tab -> verify **Deletion protection = Enabled**, **Backup retention period = 14 days**, **Encryption = Enabled**, **Published logs = PostgreSQL log, Upgrade log**.
3. Connect from an authorized EC2/ECS task inside `Data-Processing-VPC` via AWS SSM Session Manager (no SSH!) and execute:
   ```sql
   CREATE TABLE IF NOT EXISTS DataProcessingAPP (
       id SERIAL PRIMARY KEY,
       message VARCHAR(255)
   );
   ```

---

## 5. AWS CLI: Complete Implementation

### Step 1: Set Context Variables & Verify Identity (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export DB_SUBNET_GROUP="day1-postgres-subnets"
export DB_PARAM_GROUP="prod-postgres16-hardened"
export DB_INSTANCE_ID="day1-postgres"
export DB_NAME="unicorndb"
export DB_USER="postgres"
export DB_PASS="<STRONG_DB_PASSWORD>"
export VPC_ID="<VPC_ID>"
export PRIV_SUB_A="<PRIVATE_SUBNET_AZ1>"
export PRIV_SUB_B="<PRIVATE_SUBNET_AZ2>"
export APP_SG_ID="<APP_SECURITY_GROUP_ID>"

aws sts get-caller-identity --region $AWS_REGION
```
- **What it does**: Initializes consistent variables in `us-east-1` and verifies active IAM role (`LabRole` / `HengHaTeamRole`). Never hardcode secrets or real account IDs in repository files.

### Step 2: Create Dedicated RDS Security Group (Zero `0.0.0.0/0`, Zero SSH)
```bash
RDS_SG_ID=$(aws ec2 create-security-group \
  --group-name day1-postgres-sg \
  --description "Allow PostgreSQL 5432 strictly from app tier" \
  --vpc-id $VPC_ID \
  --region $AWS_REGION \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $RDS_SG_ID \
  --protocol tcp \
  --port 5432 \
  --source-group $APP_SG_ID \
  --region $AWS_REGION

echo "Captured RDS_SG_ID=$RDS_SG_ID"
```
- **Parameters**: `--source-group $APP_SG_ID` restricts port `5432` exclusively to ENIs carrying the app Security Group (satisfying WSC2024 `C2` no-`0.0.0.0/0` rule). Capture `$RDS_SG_ID`.

### Step 3: Create Private DB Subnet Group
```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name $DB_SUBNET_GROUP \
  --db-subnet-group-description "Private multi-AZ subnets for RDS PostgreSQL" \
  --subnet-ids $PRIV_SUB_A $PRIV_SUB_B \
  --tags Key=env,Value=day1 Key=Name,Value=$DB_SUBNET_GROUP \
  --region $AWS_REGION
```
- **What it does**: Registers a multi-AZ subnet pool for RDS placement.
- **Expected output snippet**:
  ```json
  {
      "DBSubnetGroup": {
          "DBSubnetGroupName": "day1-postgres-subnets",
          "VpcId": "vpc-0abc123456789def0",
          "SubnetGroupStatus": "Complete"
      }
  }
  ```

### Step 4: Create & Configure Hardened DB Parameter Group
```bash
aws rds create-db-parameter-group \
  --db-parameter-group-name $DB_PARAM_GROUP \
  --db-parameter-group-family postgres16 \
  --description "Hardened PostgreSQL 16 parameter group (SSL + slow query logs)" \
  --region $AWS_REGION

aws rds modify-db-parameter-group \
  --db-parameter-group-name $DB_PARAM_GROUP \
  --parameters \
    "ParameterName=rds.force_ssl,ParameterValue=1,ApplyMethod=immediate" \
    "ParameterName=log_connections,ParameterValue=1,ApplyMethod=immediate" \
    "ParameterName=log_disconnections,ParameterValue=1,ApplyMethod=immediate" \
    "ParameterName=log_min_duration_statement,ParameterValue=1000,ApplyMethod=immediate" \
  --region $AWS_REGION
```
- **Parameters**: `--db-parameter-group-family postgres16` matches PostgreSQL 16.x; `rds.force_ssl=1` requires TLS on every session; `ApplyMethod=immediate` applies dynamic settings without rebooting.

### Step 5: Launch Encrypted RDS PostgreSQL Instance (With Deletion Protection, 14-Day Backup, CloudWatch Log Exports)
```bash
aws rds create-db-instance \
  --db-instance-identifier $DB_INSTANCE_ID \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 16.4 \
  --allocated-storage 20 \
  --max-allocated-storage 100 \
  --storage-type gp3 \
  --storage-encrypted \
  --db-name $DB_NAME \
  --master-username $DB_USER \
  --master-user-password "$DB_PASS" \
  --vpc-security-group-ids $RDS_SG_ID \
  --db-subnet-group-name $DB_SUBNET_GROUP \
  --db-parameter-group-name $DB_PARAM_GROUP \
  --backup-retention-period 14 \
  --preferred-backup-window "03:00-04:00" \
  --preferred-maintenance-window "sun:05:00-sun:06:00" \
  --enable-iam-database-authentication \
  --enable-cloudwatch-logs-exports '["postgresql","upgrade"]' \
  --deletion-protection \
  --no-publicly-accessible \
  --copy-tags-to-snapshot \
  --tags Key=env,Value=day1 Key=Name,Value=$DB_INSTANCE_ID \
  --region $AWS_REGION
```
- **Key parameters**:
  - `--max-allocated-storage 100`: Enables Storage Autoscaling up to 100 GiB.
  - `--storage-encrypted`: Encrypts EBS storage, automated backups, snapshots, and replicas using default `aws/rds` KMS key (add `--kms-key-id <KMS_KEY_ARN>` for a CMK).
  - `--backup-retention-period 14`: Sets automated daily backups + PITR to 14 days (`> 7` days requirement).
  - `--enable-cloudwatch-logs-exports '["postgresql","upgrade"]'`: Streams RDS PostgreSQL logs to `/aws/rds/instance/day1-postgres/postgresql` in CloudWatch Logs (`D1` mark).
  - `--deletion-protection`: Blocks `delete-db-instance` until explicitly disabled (`C1`/`C2` mark).
  - `--no-publicly-accessible`: Guarantees no public IP is assigned.
  *(Add `--multi-az` for production / `B01` / `B09` high availability).*
- **Expected output snippet**:
  ```json
  {
      "DBInstance": {
          "DBInstanceIdentifier": "day1-postgres",
          "DBInstanceStatus": "creating",
          "Engine": "postgres",
          "BackupRetentionPeriod": 14,
          "DeletionProtection": true,
          "PubliclyAccessible": false,
          "StorageEncrypted": true
      }
  }
  ```

### Step 6: Wait for Availability & Capture Endpoint / ARN Variables
```bash
aws rds wait db-instance-available \
  --db-instance-identifier $DB_INSTANCE_ID \
  --region $AWS_REGION

RDS_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier $DB_INSTANCE_ID \
  --query 'DBInstances[0].Endpoint.Address' \
  --output text --region $AWS_REGION)

DB_ARN=$(aws rds describe-db-instances \
  --db-instance-identifier $DB_INSTANCE_ID \
  --query 'DBInstances[0].DBInstanceArn' \
  --output text --region $AWS_REGION)

echo "Captured RDS_ENDPOINT=$RDS_ENDPOINT | DB_ARN=$DB_ARN"
```
- **What it does**: Polls until RDS finishes creating and applying its initial backup, then captures `<RDS_ENDPOINT>` and `<DB_ARN>` for application `config.ini` and monitoring alarms.

### Step 7: Create Read Replica (Offloading Analytics — `B01` / `B09`)
```bash
aws rds create-db-instance-read-replica \
  --db-instance-identifier "${DB_INSTANCE_ID}-replica" \
  --source-db-instance-identifier $DB_INSTANCE_ID \
  --db-instance-class db.t3.micro \
  --no-publicly-accessible \
  --storage-encrypted \
  --tags Key=env,Value=day1 Key=role,Value=read-replica \
  --region $AWS_REGION
```
- **What it does**: Provisions an asynchronous Read Replica inheriting encryption and private VPC placement for read/BI query offloading.

### Step 8: Modify, Snapshot, Restore (PITR), and Stop/Start/Reboot Operations
```bash
# Modify backup retention or instance class immediately (causes brief downtime if class changes)
aws rds modify-db-instance \
  --db-instance-identifier $DB_INSTANCE_ID \
  --backup-retention-period 14 \
  --deletion-protection \
  --apply-immediately \
  --region $AWS_REGION

# Create manual snapshot (persists even after instance deletion)
aws rds create-db-snapshot \
  --db-instance-identifier $DB_INSTANCE_ID \
  --db-snapshot-identifier "${DB_INSTANCE_ID}-prechange-snap" \
  --region $AWS_REGION

# Point-in-Time Recovery (restores into a NEW DB instance!)
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier $DB_INSTANCE_ID \
  --target-db-instance-identifier "${DB_INSTANCE_ID}-pitr-restored" \
  --use-latest-restorable-time \
  --db-subnet-group-name $DB_SUBNET_GROUP \
  --vpc-security-group-ids $RDS_SG_ID \
  --no-publicly-accessible \
  --region $AWS_REGION

# Temporarily stop / start / reboot instance
aws rds stop-db-instance --db-instance-identifier $DB_INSTANCE_ID --region $AWS_REGION
aws rds start-db-instance --db-instance-identifier $DB_INSTANCE_ID --region $AWS_REGION
aws rds reboot-db-instance --db-instance-identifier $DB_INSTANCE_ID --force-failover --region $AWS_REGION
```
- **Note on `--force-failover`**: Valid only on Multi-AZ instances; forces DNS failover to the standby AZ so you can validate application reconnect resilience.

### Step 9: Cleanup (Safe Dependency Order)
```bash
# 1. Disable Deletion Protection first (otherwise deletion fails)
aws rds modify-db-instance \
  --db-instance-identifier $DB_INSTANCE_ID \
  --no-deletion-protection \
  --apply-immediately \
  --region $AWS_REGION

# 2. Delete Read Replica (if present), then Primary Instance
aws rds delete-db-instance \
  --db-instance-identifier "${DB_INSTANCE_ID}-replica" \
  --skip-final-snapshot \
  --region $AWS_REGION

aws rds delete-db-instance \
  --db-instance-identifier $DB_INSTANCE_ID \
  --final-db-snapshot-identifier "${DB_INSTANCE_ID}-final-snap" \
  --region $AWS_REGION

aws rds wait db-instance-deleted --db-instance-identifier $DB_INSTANCE_ID --region $AWS_REGION

# 3. Remove Subnet Group, Parameter Group, and Security Group
aws rds delete-db-subnet-group --db-subnet-group-name $DB_SUBNET_GROUP --region $AWS_REGION
aws rds delete-db-parameter-group --db-parameter-group-name $DB_PARAM_GROUP --region $AWS_REGION
aws ec2 delete-security-group --group-id $RDS_SG_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Amazon RDS is a **provisioned, long-running stateful database service** (not serverless scale-to-zero). Compute nodes run 24/7 unless explicitly stopped.

### Operational States & Transitions
1. **Create (`creating` -> `backing-up` -> `available`)**:
   - AWS provisions ENIs, EBS volumes, and installs the engine. Immediately upon entering `backing-up`, RDS takes the initial automated snapshot required to anchor PITR.
2. **Configure / Modify (`available` -> `modifying` -> `available`)**:
   - Parameter updates marked `immediate` apply online; `pending-reboot` parameters (e.g., `shared_buffers`, `max_connections` on some engines) hold until the next reboot or maintenance window.
3. **Stop (`available` -> `stopping` -> `stopped`)**:
   - Halts EC2 compute billing while preserving EBS storage and automated snapshot billing.
   - **Critical AWS 7-Day Auto-Start Rule**: A stopped RDS DB instance **automatically starts again after 7 consecutive days** so AWS can apply pending OS/engine maintenance patches. If you do not need the DB long-term, take a final snapshot and delete it.
   - **Cannot Stop**: You cannot stop an instance that has an active Read Replica or is itself a Read Replica (for SQL Server Multi-AZ mirrors, stopping also has constraints depending on deployment).
4. **Start (`stopped` -> `starting` -> `available`)**:
   - Boots the engine and reattaches the original ENI and DNS endpoint name.
5. **Reboot / Restart (`available` -> `rebooting` -> `available`)**:
   - Restarts the database engine process cleanly without changing the instance identifier or DNS name. Passing `--force-failover` on Multi-AZ transitions traffic to the secondary AZ standby.
6. **Upgrade / Storage Scale (`upgrading` / `storage-optimization`)**:
   - Storage expansion moves into `storage-optimization` for several hours after scaling up; you cannot modify storage size again for 6 hours (`cooldown` window).
7. **Delete (`deleting` -> removed)**:
   - Blocked when **Deletion Protection** is enabled (`InvalidParameterCombination: Cannot delete protected DB Instance`). Automated backups expire after retention unless `--delete-automated-backups` is omitted or manual snapshots exist.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    API["API Gateway + Lambda (Data-Ingestion-VPC)"] --> DDB["DynamoDB FeedbackTable"]
    DDB -->|"Read Raw Codes"| Proc["DataProcessingAPP (ECS/EC2 in Data-Processing-VPC)"]
    Proc -->|"VPC SG TCP 5432 + TLS"| RDS["Amazon RDS PostgreSQL (Private DB Subnet)"]
    RDS -->|"VPC Peering + TCP 5432"| Extract["DataExtractionAPP (Data-Extraction-VPC)"]
    Extract -->|"PutParameter"| SSM["SSM Parameter Store (Intelligent-Tiering)"]
    Secrets["AWS Secrets Manager"] -.->|"Auto-Rotate Master Password"| RDS
    Secrets -.->|"GetSecretValue"| Proc
    RDS -->|"Export postgresql & upgrade"| CW["CloudWatch Logs & Alarms"]
```

### Integration 1: `DataProcessingAPP` / `DataExtractionAPP` Multi-VPC Integration (`WSC2024 Day 1`)
- **Source & Destination**: Compute tasks (`DataProcessingAPP` in `Data-Processing-VPC`, `DataExtractionAPP` in `Data-Extraction-VPC`) -> Amazon RDS PostgreSQL (`day1-postgres` in `Data-Processing-VPC` Private Subnets).
- **Purpose**: Persist preprocessed anomaly records into `DataProcessingAPP(id, message)` and enable cross-VPC extraction to SSM Parameter Store without public internet routing.
- **Prerequisites**: Active VPC Peering (`pcx-...`) between `Data-Processing-VPC` and `Data-Extraction-VPC` with non-overlapping CIDRs and bidirectional route table entries.
- **IAM Permissions**: Compute role (`game-ec2-role` / `game-ecs-role`) needs network access (plus `rds-db:connect` if using IAM auth, or `secretsmanager:GetSecretValue` if pulling DB credentials from Secrets Manager).
- **Network Connectivity & Ports**: TCP `5432` from `$PROC_APP_SG` and `$EXTRACT_VPC_CIDR` (or referenced peered SG if same region) inbound to `$RDS_SG_ID`.
- **Security Configuration**: Enforce `rds.force_ssl=1` in Parameter Group; use `sslmode=require` (or `verify-full` with AWS RDS CA bundle) inside `config.ini` / app code.
- **Console Steps**:
  1. Open **VPC -> Peering connections** -> verify `Status = Active`.
  2. Open **EC2 -> Security Groups -> `day1-postgres-sg`** -> **Inbound rules -> Edit** -> add TCP `5432` from `$PROC_APP_SG` AND from `$EXTRACT_APP_SG` (or `$EXTRACT_CIDR`).
- **CLI Commands**:
  ```bash
  aws ec2 authorize-security-group-ingress \
    --group-id $RDS_SG_ID \
    --protocol tcp --port 5432 \
    --cidr "<EXTRACT_VPC_CIDR>" \
    --region $AWS_REGION
  ```
- **Testing**: Connect from an SSM session inside `Data-Extraction-VPC`:
  ```bash
  PGSSLMODE=require psql -h "$RDS_ENDPOINT" -U postgres -d unicorndb -c "\dt" -c "SELECT count(*) FROM DataProcessingAPP;"
  ```
- **Troubleshooting**: If connection hangs (timeout), check VPC Peering route tables in **both** VPCs and verify NACL ephemeral return ports (`1024–65535`). If `FATAL: no pg_hba.conf entry for host ... SSL off`, enable SSL in the client (`sslmode=require`).

### Integration 2: AWS Secrets Manager Automatic Credential Rotation + RDS Proxy
- **Source & Destination**: ECS Fargate / AWS Lambda -> RDS Proxy (or directly using AWS Secrets Manager SDK) -> Amazon RDS PostgreSQL.
- **Purpose**: Eliminate hardcoded DB credentials in `config.ini`/env vars, rotate master passwords every 30 days automatically, and pool high-burst Lambda/ECS TCP connections without hitting `max_connections`.
- **Prerequisites**: RDS in Private Subnets; Secrets Manager VPC Interface Endpoint (`com.amazonaws.us-east-1.secretsmanager`) or NAT Gateway for Lambda in VPC to call Secrets Manager API.
- **IAM Permissions**: Workload role requires `secretsmanager:GetSecretValue` and `kms:Decrypt` on the secret's KMS key; RDS Proxy execution role requires `secretsmanager:GetSecretValue`.
- **Network Connectivity & Ports**: TCP `443` from Lambda/ECS to Secrets Manager endpoint; TCP `5432` from RDS Proxy SG to `$RDS_SG_ID`.
- **CLI Commands**:
  ```bash
  SECRET_ARN=$(aws secretsmanager create-secret \
    --name prod/rds/day1-postgres \
    --secret-string "{\"username\":\"postgres\",\"password\":\"${DB_PASS}\",\"engine\":\"postgres\",\"host\":\"${RDS_ENDPOINT}\",\"port\":5432,\"dbname\":\"unicorndb\"}" \
    --region $AWS_REGION --query 'ARN' --output text)

  aws rds create-db-proxy \
    --db-proxy-name day1-postgres-proxy \
    --engine-family POSTGRESQL \
    --role-arn "arn:aws:iam::<ACCOUNT_ID>:role/rds-proxy-role" \
    --vpc-subnet-ids $PRIV_SUB_A $PRIV_SUB_B \
    --vpc-security-group-ids $RDS_SG_ID \
    --require-tls \
    --auth "AuthScheme=SECRETS,SecretArn=${SECRET_ARN},IAMAuth=DISABLED" \
    --region $AWS_REGION
  ```
- **Testing**: `aws rds describe-db-proxies --db-proxy-name day1-postgres-proxy --region us-east-1` (`Status = available`) and test `psql` against the proxy endpoint (`*.proxy-*.us-east-1.rds.amazonaws.com`).
- **Troubleshooting**: `SecretsManager` rotation Lambda times out if Lambda lacks a Secrets Manager VPC Endpoint or route to NAT; check `/aws/lambda/SecretsManager*` logs.

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - Enable `--storage-encrypted` at creation time. RDS encrypts the underlying EBS volume, automated backups, snapshots, and Read Replicas via AES-256.
  - **Crucial Constraint**: You **cannot** toggle encryption ON for an existing unencrypted RDS instance in place. To encrypt an existing DB, take a snapshot -> copy snapshot with `--kms-key-id` -> restore a new encrypted DB instance -> cut over DNS/endpoints.
- **AWS-Managed (`aws/rds`) vs. Customer-Managed KMS Keys (`CMK`)**:
  - `aws/rds` is zero-config and free for key management, suitable for standard competition deployments.
  - Customer-Managed Keys (`CMK`) allow custom Key Policies, cross-account snapshot sharing (`kms:CreateGrant` / `kms:Decrypt`), automatic annual rotation (`aws kms enable-key-rotation`), and CloudTrail key audit trails (`IndiaSkills District M2 B14` / `State M1 S1-14`).
- **Encryption in Transit (TLS/SSL)**:
  - Enforce `rds.force_ssl = 1` (PostgreSQL) or `require_secure_transport = ON` (MySQL) in the DB Parameter Group.
  - Validate RDS server certificates using the official AWS **RDS global trust bundle (`global-bundle.pem`)** (`sslmode=verify-full`) and track RDS CA rotation (`rds-ca-rsa2048-g1` / `rds-ca-rsa4096-g1`) before older CAs expire.
- **IAM Authentication & Secret Management**:
  - Enable `--enable-iam-database-authentication` for short-lived 15-minute IAM tokens (`aws rds generate-db-auth-token`) alongside Secrets Manager rotation.
- **Public Access Prevention**:
  - Always deploy in **Private DB Subnets** with `--no-publicly-accessible` and verify no Security Group rule exposes `5432`/`3306` to `0.0.0.0/0`.
  - Ensure **Automated Snapshots** and **Manual Snapshots** are NEVER shared publicly (`aws rds describe-db-snapshot-attributes` must not show `all`).
- **Console & CLI Encryption Enforcement**:
  - Console: *Create database -> Additional configuration -> Encryption -> Enable encryption* + Parameter Group `rds.force_ssl=1`.
  - CLI: `--storage-encrypted --kms-key-id <KMS_KEY_ARN>` + `modify-db-parameter-group` setting `rds.force_ssl=1`.

### Security Checklist
- **[Mandatory]** Deploy RDS inside Private DB Subnets (`--no-publicly-accessible`) with zero public IP allocation.
- **[Mandatory]** Restrict DB Security Group inbound (`5432`/`3306`) strictly to Application Security Groups or internal peered VPC CIDRs; zero `0.0.0.0/0`, zero SSH `22`.
- **[Mandatory]** Enable encryption at rest (`--storage-encrypted`) on creation and enforce TLS in transit (`rds.force_ssl=1` / `require_secure_transport=ON`).
- **[Mandatory]** Enable **Deletion Protection** (`--deletion-protection`) on all staging/production/competition instances (`WSC2024 C1/C2`).
- **[Competition-Specific]** Set Backup Retention Period **`> 7` days (`14` days)** (`WSC2024 F1/F2`) and export CloudWatch Logs (`postgresql`, `upgrade`) (`WSC2024 D1`).
- **[Recommended]** Store master credentials in AWS Secrets Manager with 30-day rotation and enable IAM DB Authentication.
- **[Recommended]** Use a Customer-Managed KMS Key (CMK) with annual key rotation if cross-account snapshot replication or strict key-access auditing is required.
- **[Optional]** Deploy **Amazon RDS Proxy** when serving hundreds of concurrent short-lived AWS Lambda invocations.

---

## 9. Monitoring

- **Amazon CloudWatch Metrics (`AWS/RDS` Namespace)**:
  - `CPUUtilization`: Sustained `> 80%` indicates missing indexes, unoptimized queries, or undersized instance class.
  - `FreeableMemory`: Near `0` causes OS swapping (`SwapUsage` climbing) and severe query latency spikes.
  - `FreeStorageSpace`: Monitor closely; hitting `0` bytes puts RDS in `storage-full` state and stalls writes.
  - `DatabaseConnections`: Compare against engine `max_connections` (`LEAST({DBInstanceClassMemory/9531392}, 5000)` on PostgreSQL).
  - `ReadLatency` / `WriteLatency` / `ReadIOPS` / `WriteIOPS`: Storage latencies consistently `> 10–20 ms` indicate IOPS saturation (`gp3` baseline `3,000` IOPS exceeded).
  - `ReplicaLag`: Essential for Read Replicas (`B09`); alerts when async replication falls behind primary.
- **CloudWatch Logs Export**:
  - PostgreSQL exports to `/aws/rds/instance/<DB_INSTANCE_ID>/postgresql` and `/aws/rds/instance/<DB_INSTANCE_ID>/upgrade`.
  - MySQL exports `error`, `general`, `slowquery`, and `audit`.
- **Enhanced Monitoring & Performance Insights**:
  - **Enhanced Monitoring**: OS-level 1–60 second granularity metrics (`top`-style process memory/CPU breakdown via `rds-monitoring-role`).
  - **Performance Insights**: Top SQL queries, Wait Events (`IO:DataFileRead`, `Lock:transactionid`), and DB Load (`DBLoad` vs `vCPU` capacity). Free tier retains 7 days of rolling history.
- **CloudWatch Alarms + SNS CLI Example**:
  ```bash
  TOPIC_ARN=$(aws sns create-topic --name rds-alerts --region $AWS_REGION --query 'TopicArn' --output text)

  aws cloudwatch put-metric-alarm \
    --alarm-name "${DB_INSTANCE_ID}-low-storage" \
    --alarm-description "Trigger when free RDS storage drops below 4 GB" \
    --namespace AWS/RDS \
    --metric-name FreeStorageSpace \
    --dimensions Name=DBInstanceIdentifier,Value=$DB_INSTANCE_ID \
    --statistic Minimum --period 300 --evaluation-periods 2 \
    --threshold 4294967296 --comparison-operator LessThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION

  aws cloudwatch put-metric-alarm \
    --alarm-name "${DB_INSTANCE_ID}-high-cpu" \
    --namespace AWS/RDS --metric-name CPUUtilization \
    --dimensions Name=DBInstanceIdentifier,Value=$DB_INSTANCE_ID \
    --statistic Average --period 300 --evaluation-periods 3 \
    --threshold 85 --comparison-operator GreaterThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION
  ```
- **AWS CloudTrail Auditing**:
  - Records control-plane API calls (`CreateDBInstance`, `ModifyDBInstance`, `ModifyDBSnapshotAttribute`, `DeleteDBInstance`, `RebootDBInstance`) for compliance and forensic auditing.

---

## 10. Verification

### 1. Console Verification
- **RDS -> Databases -> `<DB_INSTANCE_ID>`**:
  - **Status**: `Available`.
  - **Connectivity & security**: `Publicly accessible = No`; `DB subnet group` shows private subnets in 2+ AZs; `VPC security groups` allows only app SG on `5432`/`3306`.
  - **Configuration**: `Deletion protection = Enabled`; `Encryption = Enabled`; `Backup retention period = 14 days`; `Published logs` lists `postgresql`, `upgrade`.

### 2. CLI Verification Commands
```bash
aws rds describe-db-instances \
  --db-instance-identifier $DB_INSTANCE_ID \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Engine:Engine,Endpoint:Endpoint.Address,Port:Endpoint.Port,Public:PubliclyAccessible,Encrypted:StorageEncrypted,DelProt:DeletionProtection,BackupDays:BackupRetentionPeriod,Logs:EnabledCloudwatchLogsExports,MultiAZ:MultiAZ}' \
  --output table --region $AWS_REGION
```
- **Expected Output**:
  ```text
  --------------------------------------------------------------------------------------------------------------------------------------------------------
  |                                                                  DescribeDBInstances                                                                 |
  +------------+-------------------+---------------------------------------------------+----------+---------+--------+------+------------+---------------+
  | BackupDays |      DelProt      |                     Endpoint                      |  Engine  | MultiAZ |  Port  |Public|   Status   |  Encrypted    |
  +------------+-------------------+---------------------------------------------------+----------+---------+--------+------+------------+---------------+
  |  14        |  True             |  day1-postgres.xxxxxxxxxxxx.us-east-1.rds...      |  postgres|  False  |  5432  | False|  available |  True         |
  +------------+-------------------+---------------------------------------------------+----------+---------+--------+------+------------+---------------+
  ```
- Verify CloudWatch log group exists and receives logs:
  ```bash
  aws logs describe-log-groups --log-group-name-prefix "/aws/rds/instance/${DB_INSTANCE_ID}" --region $AWS_REGION
  ```

### 3. Functional & Connectivity Verification (`DataProcessingAPP` Table)
From an authorized SSM session inside the VPC:
```bash
PGSSLMODE=require psql -h "$RDS_ENDPOINT" -U postgres -d unicorndb -c "SELECT version();" \
  -c "SELECT table_name, column_name, data_type FROM information_schema.columns WHERE table_name = 'dataprocessingapp';"
```
- **Failure Indicators**:
  - `timeout expired` -> SG inbound rule missing, missing VPC Peering route, or NACL blocking return ephemeral ports `1024–65535`.
  - `no pg_hba.conf entry ... SSL off` -> `rds.force_ssl=1` active while client omitted TLS (`sslmode=require`).
  - `password authentication failed` -> Incorrect password/username or stale `config.ini` entry.

---

## 11. Troubleshooting

### Case 1: Application Connection Timeout (`psycopg2.OperationalError: timeout expired`)
- **Symptom**: `DataProcessingAPP` or `DataExtractionAPP` logs connection timed out to `<RDS_ENDPOINT>:5432`.
- **Diagnosis**: TCP handshake SYN packets are dropped by a Security Group, NACL, or missing Route Table entry (especially across peered VPCs).
- **Diagnostic Commands**:
  ```bash
  # Check RDS SG inbound rules
  aws ec2 describe-security-groups --group-ids $RDS_SG_ID --query 'SecurityGroups[0].IpPermissions' --region us-east-1
  # Check route table in source app subnet (for peered VPCs)
  aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=<APP_SUBNET_ID>" --query 'RouteTables[0].Routes' --region us-east-1
  # Test TCP reachability from app host via SSM
  nc -zv "$RDS_ENDPOINT" 5432
  ```
- **Root Cause**: `$RDS_SG_ID` only allowed the local VPC's app SG, omitting the peered `Data-Extraction-VPC` CIDR/SG, or VPC Peering route was added in one VPC only.
- **Fix**: Add bidirectional VPC Peering routes in both route tables and authorize TCP `5432` from the source Security Group / CIDR on `$RDS_SG_ID`.
- **Verification**: `nc -zv "$RDS_ENDPOINT" 5432` prints `succeeded!`; `psql` executes `SELECT 1;`.

### Case 2: `FATAL: no pg_hba.conf entry for host ... no encryption`
- **Symptom**: Network TCP port `5432` is reachable (`nc` succeeds), but PostgreSQL immediately rejects login.
- **Diagnosis**: Server enforces TLS via `rds.force_ssl=1`, while client library attempts non-TLS connection.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-parameters --db-parameter-group-name $DB_PARAM_GROUP \
    --query "Parameters[?ParameterName=='rds.force_ssl'].{Name:ParameterName,Value:ParameterValue}" --region us-east-1
  ```
- **Root Cause**: Application `config.ini` or ORM DSN lacks `sslmode=require` (or `sslmode=verify-full`).
- **Fix**: Append `?sslmode=require` (or configure `PGSSLMODE=require` / download `global-bundle.pem` for `verify-full`) in the client configuration rather than disabling `rds.force_ssl`.
- **Verification**: Application connects cleanly; `SELECT ssl, version FROM pg_stat_ssl WHERE pid = pg_backend_pid();` returns `t` (true).

### Case 3: `FATAL: sorry, too many clients already` / Connection Exhaustion
- **Symptom**: Intermittent database connection failures during Lambda/ECS burst traffic even though CPU is below 30%.
- **Diagnosis**: Concurrent app instances open more TCP sessions than PostgreSQL `max_connections` (e.g., ~85–112 connections on `db.t3.micro`).
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name DatabaseConnections \
    --dimensions Name=DBInstanceIdentifier,Value=$DB_INSTANCE_ID \
    --start-time "$(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 60 --statistics Maximum --region us-east-1
  ```
- **Root Cause**: Stateless Lambda functions or bloated pool sizes in ECS tasks open new unpooled connections per invocation.
- **Fix**: Deploy **Amazon RDS Proxy** in front of RDS, reuse DB connections outside the Lambda handler (`global conn`), or scale instance class / pool size appropriately.
- **Verification**: `DatabaseConnections` stabilizes well below `max_connections` under load.

### Case 4: `DBInstance` Stuck in `storage-full` State
- **Symptom**: All `INSERT`/`UPDATE` statements fail; CloudWatch `FreeStorageSpace` reads `0`.
- **Diagnosis**: Uncapped bloat, large temporary sort files, or heavy WAL accumulation filled `AllocatedStorage` before autoscaling triggered (or autoscaling was disabled).
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier $DB_INSTANCE_ID \
    --query 'DBInstances[0].{Status:DBInstanceStatus,AllocatedGB:AllocatedStorage,MaxAllocatedGB:MaxAllocatedStorage}' --region us-east-1
  ```
- **Root Cause**: `AllocatedStorage` filled completely while `--max-allocated-storage` was unset or reached.
- **Fix**: Increase `--allocated-storage` by at least `10%` via `modify-db-instance --apply-immediately`, then drop/vacuum stale bloat and set `--max-allocated-storage`.
- **Verification**: Status returns to `available` and `FreeStorageSpace` climbs above `10%`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
1. **Instance Compute Hours**: Billed per second/hour based on `DBInstanceClass` and engine license (`db.t3.micro` ~$0.017/hr vs `db.r6g.large` ~$0.26/hr; Multi-AZ doubles instance hourly cost!).
2. **Allocated EBS Storage (`gp3`)**: Billed per GiB-month; remember **RDS storage cannot be shrunk** once allocated!
3. **Backup Storage**: Free up to **100% of total provisioned DB storage** across your Region; only backups/manual snapshots exceeding total allocated DB size incur per-GiB-month charges.
4. **Data Transfer & Cross-AZ / Cross-Region Replication**: Multi-AZ synchronous replication traffic is **free**, whereas Read Replica traffic across Regions or NAT/Internet egress incurs standard data transfer fees.
5. **Competition Cost Ratio Trap (`WSC2024 [CR] <= 1.0`)**: Launching oversized `db.r6i.2xlarge` Multi-AZ instances or leaving abandoned PITR/snapshot-restored test DBs running destroys your Cost Ratio score. Right-size to `db.t3.micro` / `db.t4g.micro` / `db.t3.small` when testing/competing unless workload metrics prove CPU/memory exhaustion.

### Safe Cleanup Sequence
Follow Step 9 in Section 5:
1. Disable Deletion Protection (`--no-deletion-protection`) on primary & replicas.
2. Delete Read Replicas first (`delete-db-instance --skip-final-snapshot`), wait until deleted.
3. Delete Primary RDS instance (with `--final-db-snapshot-identifier` in production, or `--skip-final-snapshot` in disposable labs), wait via `aws rds wait db-instance-deleted`.
4. Delete manual snapshots (`delete-db-snapshot`) once no longer needed (avoid lingering snapshot bills).
5. Delete DB Subnet Group, DB Parameter Group, Secrets Manager secret, RDS Proxy, and `$RDS_SG_ID`.

---

## 13. Competition Quick Notes

- **Region Mandate**: Verify **`us-east-1`** before creating DB Subnet Groups or RDS instances.
- **WSC2024 Day 1 (`UnicornTech`) Non-Serverless Rule**:
  - Must use **standard Amazon RDS PostgreSQL (NOT Aurora Serverless)**.
  - Exact PostgreSQL table required in `Data-Processing-VPC`:
    ```sql
    CREATE TABLE IF NOT EXISTS DataProcessingAPP (
        id SERIAL PRIMARY KEY,
        message VARCHAR(255)
    );
    ```
  - **Easy Marks Checklist**:
    - `C1` (`1.00` mark): **RDS Deletion Protection ON**.
    - `D1` (`1.00` mark): **RDS Config/CloudWatch Log Exports ON** (`["postgresql","upgrade"]`).
    - `F1` (`1.00` mark): **RDS Backup Retention `> 7` days** (configure **`14` days** to also satisfy bi-weekly requirement).
    - `A1` (`2.00` marks): Keep Cost Ratio `0.2 <= [CR] <= 1.0` (`db.t3.micro`, `20` GiB `gp3`).
- **IndiaSkills 2025 (`District M2 B01 / B09`, `State M1 S1-01 / S1-09`)**:
  - Always pair **Multi-AZ on Primary** (protect writes) + **Read Replica** (offload analytics/heavy reads) + monitor **`ReplicaLag`**.
- **Common Exam Mistakes**:
  1. Creating DB Subnet Group with Public Subnets or leaving `PubliclyAccessible = true`.
  2. Forgetting `--backup-retention-period 14` (default CLI value is `1` day, failing `> 7` check!).
  3. Forgetting `--enable-cloudwatch-logs-exports` or leaving PostgreSQL table `DataProcessingAPP` uncreated.
  4. Opening Security Group `5432` to `0.0.0.0/0` (fails `WSC2024 C2`).
- **Rapid 1-Liner Verification**:
  ```bash
  aws rds describe-db-instances --region us-east-1 --query "DBInstances[*].{ID:DBInstanceIdentifier,Engine:Engine,Status:DBInstanceStatus,DelProt:DeletionProtection,BackupDays:BackupRetentionPeriod,Public:PubliclyAccessible,Encrypted:StorageEncrypted,Logs:EnabledCloudwatchLogsExports}" --output table
  ```

---

## 14. Official References

- Amazon RDS User Guide: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html
- Amazon RDS for PostgreSQL Documentation: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html
- Security in Amazon RDS (Encryption, TLS, IAM Auth): https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html
- Working with DB Subnet Groups & VPCs: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html
- AWS CLI v2 `rds` Command Reference: https://docs.aws.amazon.com/cli/latest/reference/rds/index.html
- Amazon RDS API Reference: https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/Welcome.html
