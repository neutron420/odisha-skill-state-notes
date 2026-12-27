# Amazon RDS Read Replicas

## 1. Introduction

**Amazon RDS Read Replicas** are asynchronously replicated, read-only database instances created from an existing Amazon RDS source DB instance (or Multi-AZ DB cluster) to scale read-heavy workloads, isolate long-running analytical/BI queries from Online Transaction Processing (OLTP) primaries, and establish Cross-Region Disaster Recovery (DR) standbys.

Unlike **RDS Multi-AZ DB Instances**—whose synchronous standby is strictly passive and **cannot** serve application queries—an **RDS Read Replica** exposes its own dedicated DNS endpoint (`<replica-id>.<random>.us-east-1.rds.amazonaws.com`) capable of serving production `SELECT` queries, reporting dashboards, and batch extracts concurrently.

### Supported Engines & Replication Modes
| Engine | Native Asynchronous Replication Mechanism | Cross-Region Support | Max Read Replicas per Source |
|---|---|---|---|
| **PostgreSQL** | Streaming Write-Ahead Log (WAL) replication | Yes | Up to 15 (cascading up to 3–4 tiers) |
| **MySQL / MariaDB** | Row/Mixed Binary Log (`binlog`) replication | Yes | Up to 15 (MySQL 8.0 / MariaDB) |
| **Oracle** | Oracle Active Data Guard (Enterprise / BYOL) | Yes | Up to 5 |
| **SQL Server** | Always On Availability Groups async secondary | Yes | Up to 15 (Enterprise Edition) |
| **Amazon Aurora** | Shared distributed storage cluster reader (`create-db-instance` inside cluster, NOT `create-db-instance-read-replica`) | Yes (Aurora Global DB) | Up to 15 Aurora Replicas |

### Real-World & Competition Use Cases
- **IndiaSkills 2025 (`District M2 B01` & `State M1 S1-01` — *"Protect OLTP writes & scale reads"*)**: An architecture diagram (`ALB -> EC2 ASG -> RDS Multi-AZ` in `us-east-1`) experiences heavy read traffic degrading OLTP write performance. **Solution**: Add an asynchronous **RDS Read Replica** for read scaling, route read queries to the replica endpoint, monitor `ReplicaLag`, and **preserve Multi-AZ** on the primary for write durability/HA.
- **IndiaSkills 2025 (`District M2 B09` & `State M1 S1-09` — *"Isolate Analytics from OLTP"*)**: BI/analytics SQL reports lock rows and saturate CPU/IOPS on the OLTP primary. **Solution**: Route all analytics/reporting queries exclusively to an **RDS Read Replica**, monitor **`ReplicaLag`** (throttle/pause analytics if `ReplicaLag` climbs), keep **Multi-AZ** + automated backups (`> 7` days) on the primary.
- **Cross-Region Disaster Recovery & Local Reads**: Replicate a primary database in `us-east-1` (`N. Virginia`) to `us-west-2` (`Oregon`) or `us-east-2` (`Ohio`) to achieve low-RPO (seconds) disaster recovery via promotion and sub-10ms local reads for west-coast users.
- **Zero-Downtime Engine/Schema Migration Prep**: Promote a replica or spin up a replica with larger instance class/gp3 storage before switching writes cleanly during a brief maintenance window.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Scales read throughput horizontally without locking or slowing OLTP primary writes | **Eventual consistency (`ReplicaLag`)**: Recent primary commits may not appear on the replica for milliseconds to seconds |
| Can live in the same AZ, a different AZ, or an **entirely different AWS Region** | **One-way promotion**: Promoting a replica permanently breaks replication and cannot be re-attached as a replica later |
| Independently resizable compute (`--db-instance-class`), storage, and indexes (MySQL/MariaDB) | Source DB **must** have automated backups enabled (`BackupRetentionPeriod > 0`) |
| Automated backups on the replica are OFF by default (or can be enabled if needed for replica PITR) | Cross-Region Read Replicas incur cross-region AWS data transfer fees (`$0.02/GB` from `us-east-1`) |

### When to Use vs. When NOT to Use
- **Use RDS Read Replicas when**:
  - Read traffic exceeds 70–80% of workload (`SELECT` heavy web apps, catalogs, analytics/BI reporting).
  - You must isolate heavy reporting/ETL extracts from OLTP latency (`B09` / `S1-09`).
  - You need Cross-Region Disaster Recovery (`us-east-1 -> us-west-2`) with seconds of RPO.
- **Do NOT use RDS Read Replicas when**:
  - You need **synchronous zero-data-loss (`RPO = 0`) automated failover** inside the same region -> Use [RDS Multi-AZ](./rds-multi-az.md).
  - Your bottleneck is **write scaling (`INSERT`/`UPDATE`/`DELETE`)** -> Read Replicas still ingest every write! Use caching, write batching, sharding, or DynamoDB instead.
  - Your application cannot tolerate even milliseconds of stale reads (`read-after-write` consistency required immediately after checkout/payment) -> Route critical `read-after-write` queries to the Primary endpoint and non-critical reads to the Replica.

---

## 2. Architecture

### Internal Replication Mechanics & Read/Write Splitting
1. **Snapshot Initialization**: When `create-db-instance-read-replica` executes, Amazon RDS triggers a snapshot of the Source DB (if Single-AZ, brief I/O suspension occurs; if Source is **Multi-AZ**, AWS takes the snapshot from the **Standby** with zero Primary impact!).
2. **Volume Hydration & Catch-Up**: AWS creates a new EBS volume from that snapshot in the target AZ/Region and replays buffered WAL / binary logs generated since the snapshot started until `ReplicaLag` drops near `0` seconds.
3. **Continuous Asynchronous Streaming**: Every committed transaction on the Primary writes to WAL/binlog and streams asynchronously over secure AWS network links to the Read Replica (`Read-Only = true` enforced via `default_transaction_read_only` / `read_only=1`).
4. **Application Read/Write Split (`B01` / `B09` / `S1-01` / `S1-09`)**:
   - **OLTP App Tier**: Sends `INSERT`, `UPDATE`, `DELETE`, and strict `read-after-write` `SELECT` queries to `<primary-endpoint>`.
   - **Read-Heavy App Tier & BI/Analytics Clients**: Connect to `<replica-endpoint>` (or a weighted Route 53 CNAME / RDS Proxy read-only endpoint when scaling multiple replicas).

```mermaid
flowchart LR
    OLTP["OLTP App Tier (Writes + Strict Reads)"]
    BI["BI / Analytics / Reporting Tier (Heavy SELECTs)"]

    subgraph PrimaryRegion["Primary Region: us-east-1"]
        subgraph MultiAZPrimary["Primary RDS (Multi-AZ Enabled)"]
            Prim["Primary Writer (us-east-1a | R/W Endpoint)"]
            Stdby["Sync Standby (us-east-1b | Passive - Not Readable)"]
        end
        LocalRep["Same-Region Read Replica (us-east-1b or 1c | Read Endpoint)"]
        CW["CloudWatch Alarm: ReplicaLag > 30s"]
    end

    subgraph DRRegion["DR Region: us-west-2"]
        DRRep["Cross-Region Read Replica (us-west-2a | Async DR & Local Reads)"]
    end

    OLTP -->|"R/W Queries"| Prim
    Prim <-->|"Synchronous Block Sync (RPO=0)"| Stdby
    BI -->|"Offloaded Analytics Queries"| LocalRep
    Prim -->|"Async WAL / Binlog Stream"| LocalRep
    Prim -->|"Cross-Region Encrypted Async Stream"| DRRep
    LocalRep -.->|"Emits ReplicaLag Metric"| CW
```

---

## 3. Prerequisites

| Requirement | Specification & Competition Notes |
|---|---|
| **AWS Region** | **`us-east-1` (`N. Virginia`)** for primary & same-region replica (add secondary region like `us-west-2` only for cross-region DR) |
| **Account / Role Context** | `LabRole` or `HengHaTeamRole` |
| **Source DB Requirement** | Automated backups **MUST** be enabled on Source DB (`BackupRetentionPeriod > 0`; set **`14`** days for `WSC2024 F1/F2`) |
| **IAM Permissions Required** | `rds:CreateDBInstanceReadReplica`, `rds:PromoteReadReplica`, `rds:DescribeDBInstances`, `rds:ModifyDBInstance`, `rds:DeleteDBInstance`, `rds:AddTagsToResource`, `kms:CreateGrant`, `kms:DescribeKey` (if KMS-encrypted cross-region) |
| **Network Prerequisites** | Existing Private [DB Subnet Group](./database-subnet-groups.md) (`>= 2` AZs) and `DB-SG` allowing TCP `5432`/`3306` from App/BI tier Security Groups |
| **Local Tooling** | AWS CLI v2 (`aws --version`), `psql` / `mysql` client (for verification via SSM) |

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Same-Region RDS Read Replica (`us-east-1`)
1. Open the AWS Management Console and confirm Region is **`US East (N. Virginia) us-east-1`**.
2. Search for **`RDS`** -> click **Databases** in the left menu.
3. Select the radio button next to your Primary DB instance (e.g., `prod-oltp-postgres`).
   - *Verify*: Confirm under **Maintenance & backups** that **Automated backups** retention is `> 0` days (e.g., `14` days). If `0`, click **Modify** first to enable backups!
4. Click **Actions** (top right) -> **Create read replica**.
5. Configure **Replica source & settings**:
   - **Source DB instance**: Pre-filled as `prod-oltp-postgres`.
   - **DB instance identifier**: Enter `prod-analytics-replica` *(Why: Distinct DNS prefix for read-only & BI endpoints)*.
6. Configure **Instance configuration & Availability**:
   - **DB instance class**: Select same class as primary (e.g., `db.t3.medium` or `db.m6i.large`) *(Why: Undersizing the replica causes `ReplicaLag` spikes under write bursts)*.
   - **Multi-AZ deployment**: Choose **Create a standby instance** only if the read tier itself needs HA failover (`--multi-az`), or **Do not create a standby instance** for standard cost-optimized read replicas.
7. Configure **Network & Security**:
   - **Destination Region**: `US East (N. Virginia) us-east-1` *(for local read scaling; pick `us-west-2` for Cross-Region DR)*.
   - **DB subnet group**: Select your private `prod-private-db-subnets`.
   - **Public access**: Select **No** *(Mandatory: keeps replica unreachable from public internet)*.
   - **Availability Zone**: Pick `us-east-1b` (or `No preference`) to spread read/analytics I/O away from Primary `us-east-1a`.
   - **VPC security groups**: Attach `DB-SG` (and create/attach `BI-SG` rule allowing TCP `5432` from BI/App tier only).
8. Configure **Encryption & Monitoring**:
   - **Encryption**: Inherited from encrypted source (`Enabled` with KMS key).
   - **Enable Performance Insights**: Check **Enable** *(Helps identify slow BI queries spiking `ReplicaLag`)*.
   - **Log exports**: Check **PostgreSQL log** / **Upgrade log** (`Error log` / `Slow query log` for MySQL).
9. Click **Create read replica**. Wait until Status transitions from `Creating` -> `Available` (`5–15` minutes depending on DB size).

### Part B: Promote a Read Replica to a Standalone Primary
1. In **RDS -> Databases**, select `prod-analytics-replica`.
2. Click **Actions** -> **Promote**.
3. Configure **Backup retention period**: Set **`14` days** (or `> 7`) and select your preferred Backup window *(Why: Read Replicas default to `0` backup retention; setting `> 0` protects the newly promoted standalone DB)*.
4. Click **Promote read replica**.
5. *Warning*: Promotion **permanently severs** replication from `prod-oltp-postgres` and cannot be undone. Update application connection strings or Route 53 CNAMEs to point to the promoted endpoint.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Verify Source Automated Backups (`> 0` Days Required)

```bash
export AWS_REGION="us-east-1"
export SOURCE_DB_ID="prod-oltp-postgres"
export REPLICA_DB_ID="prod-analytics-replica"

# Confirm automated backup retention is enabled (> 0; 14 recommended) on Source DB
aws rds describe-db-instances \
  --db-instance-identifier "$SOURCE_DB_ID" \
  --query "DBInstances[0].{Id:DBInstanceIdentifier,Status:DBInstanceStatus,BackupDays:BackupRetentionPeriod,MultiAZ:MultiAZ,Engine:Engine,KmsKey:KmsKeyId}" \
  --output json --region $AWS_REGION
```
**What it does**: Checks that `$SOURCE_DB_ID` is `available` and has `BackupDays > 0` (and records its `KmsKey` if encrypted).
**Expected output snippet**:
```json
{
    "Id": "prod-oltp-postgres",
    "Status": "available",
    "BackupDays": 14,
    "MultiAZ": true,
    "Engine": "postgres",
    "KmsKey": "arn:aws:kms:us-east-1:123456789012:key/11112222-3333-4444-5555-666677778888"
}
```

### 5.2 Create a Same-Region RDS Read Replica

```bash
REPLICA_ARN=$(aws rds create-db-instance-read-replica \
  --db-instance-identifier "$REPLICA_DB_ID" \
  --source-db-instance-identifier "$SOURCE_DB_ID" \
  --db-instance-class db.t3.medium \
  --availability-zone us-east-1b \
  --db-subnet-group-name prod-private-db-subnets \
  --vpc-security-group-ids "$RDS_SG" \
  --no-publicly-accessible \
  --storage-type gp3 \
  --enable-cloudwatch-logs-exports '["postgresql","upgrade"]' \
  --deletion-protection \
  --tags Key=Name,Value="$REPLICA_DB_ID" Key=role,Value=analytics-read-replica Key=env,Value=prod \
  --region $AWS_REGION \
  --query "DBInstance.DBInstanceArn" \
  --output text)

echo "Creating REPLICA_ARN=$REPLICA_ARN"
aws rds wait db-instance-available --db-instance-identifier "$REPLICA_DB_ID" --region $AWS_REGION
```
**What it does**: Provisions an asynchronous Read Replica in `us-east-1b` inside private subnets and blocks until `Status=available`.
- `--source-db-instance-identifier`: Source primary DB identifier (or ARN for cross-region).
- `--availability-zone`: Pins replica to `us-east-1b` (or omit for automatic placement).
- `--no-publicly-accessible`: Enforces private-only VPC access.
- `--enable-cloudwatch-logs-exports`: Exports engine logs for query audit and debugging.
- `--deletion-protection`: Protects against accidental deletion.
**Expected output snippet**:
```text
Creating REPLICA_ARN=arn:aws:rds:us-east-1:123456789012:db:prod-analytics-replica
```

### 5.3 Capture Replica Endpoint & Verify Replication Status

```bash
REPLICA_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "$REPLICA_DB_ID" \
  --query "DBInstances[0].Endpoint.Address" \
  --output text --region $AWS_REGION)

aws rds describe-db-instances \
  --db-instance-identifier "$REPLICA_DB_ID" \
  --query "DBInstances[0].{Endpoint:Endpoint.Address,Source:ReadReplicaSourceDBInstanceIdentifier,Status:DBInstanceStatus,AZ:AvailabilityZone,Errors:StatusInfos}" \
  --output json --region $AWS_REGION

echo "Captured REPLICA_ENDPOINT=$REPLICA_ENDPOINT"
```
**What it does**: Captures the read-only DNS endpoint (`$REPLICA_ENDPOINT`) and inspects `StatusInfos` for replication health (`normal` vs `error`).
**Expected output snippet**:
```json
{
    "Endpoint": "prod-analytics-replica.c9akciq32.us-east-1.rds.amazonaws.com",
    "Source": "prod-oltp-postgres",
    "Status": "available",
    "AZ": "us-east-1b",
    "Errors": [
        {
            "StatusType": "read replication",
            "Normal": true,
            "Status": "replicating"
        }
    ]
}
```

### 5.4 Create an Encrypted Cross-Region DR Read Replica (`us-east-1` -> `us-west-2`)

```bash
export DR_REGION="us-west-2"
export SOURCE_ARN="arn:aws:rds:us-east-1:123456789012:db:${SOURCE_DB_ID}"
export DR_KMS_KEY_ID="arn:aws:kms:us-west-2:123456789012:key/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"

# AWS CLI v2 automatically generates --pre-signed-url when --source-region is provided!
aws rds create-db-instance-read-replica \
  --db-instance-identifier "dr-oltp-postgres-west" \
  --source-db-instance-identifier "$SOURCE_ARN" \
  --source-region "us-east-1" \
  --region "$DR_REGION" \
  --db-instance-class db.t3.medium \
  --kms-key-id "$DR_KMS_KEY_ID" \
  --db-subnet-group-name "dr-private-db-subnets" \
  --vpc-security-group-ids "$DR_RDS_SG" \
  --no-publicly-accessible \
  --multi-az
```
**What it does**: Creates a Multi-AZ encrypted Cross-Region DR Read Replica in `us-west-2` replicating asynchronously from `us-east-1`.
- `--source-region`: **Mandatory** for encrypted cross-region replicas so AWS CLI v2 generates the KMS grant `--pre-signed-url` in the source region automatically.
- `--kms-key-id`: **Mandatory** KMS key **in the destination region (`us-west-2`)** whenever the source DB is encrypted!
**Expected output snippet**: Returns `DBInstance` JSON with `DBInstanceStatus: "creating"`.

### 5.5 Modify Replica (Resize Compute or Enable Automated Backups on Replica)

```bash
# Scale replica independently for heavy analytics bursts & enable 14-day backups on MySQL/PostgreSQL replica
aws rds modify-db-instance \
  --db-instance-identifier "$REPLICA_DB_ID" \
  --db-instance-class db.m6i.large \
  --backup-retention-period 14 \
  --apply-immediately \
  --region $AWS_REGION
```
**What it does**: Vertically scales the replica independently of the OLTP primary and enables 14-day automated backups on the replica (if you want backup/PITR capability before promotion).

### 5.6 Promote Read Replica to Standalone Primary DB Instance

```bash
aws rds promote-read-replica \
  --db-instance-identifier "$REPLICA_DB_ID" \
  --backup-retention-period 14 \
  --preferred-backup-window "03:00-04:00" \
  --region $AWS_REGION

aws rds wait db-instance-available --db-instance-identifier "$REPLICA_DB_ID" --region $AWS_REGION
```
**What it does**: Permanently detaches `$REPLICA_DB_ID` from `$SOURCE_DB_ID`, disables read-only mode, and promotes it to an independent read/write Primary DB instance with 14-day automated backups.
- **Note**: After promotion, `ReadReplicaSourceDBInstanceIdentifier` becomes `null`.

### 5.7 Delete Read Replica (Cleanup)

```bash
aws rds modify-db-instance --db-instance-identifier "$REPLICA_DB_ID" --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier "$REPLICA_DB_ID" --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier "$REPLICA_DB_ID" --region $AWS_REGION
```
**What it does**: Disables deletion protection, deletes the read replica, and waits until deletion completes cleanly.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

An Amazon RDS Read Replica is a **running database compute instance**, not merely metadata, and follows engine-specific operational lifecycle rules:

| Lifecycle Action | Supported? | Behavior & Restrictions |
|---|---|---|
| **Create / Enable Replication** | Yes (`create-db-instance-read-replica`) | Snapshots source (from Standby if Multi-AZ), hydrates volume, starts continuous WAL/binlog streaming. |
| **Reboot (`reboot-db-instance`)** | Yes | Restarts DB engine process cleanly (~30–60s). If replica itself has `--multi-az`, supports `--force-failover`. Replication resumes automatically from last applied LSN/binlog position. |
| **Stop (`stop-db-instance`)** | **Conditional / Limited!** | Standard **MySQL/MariaDB/PostgreSQL/Oracle** Read Replicas generally **CANNOT be stopped** while acting as active read replicas (`InvalidDBInstanceState: You can't stop a Read Replica` on several configurations, or stopping breaks/pauses replication depending on engine version — check `stop-db-instance` support for your specific engine!). Always verify before assuming stop works on a replica, or delete/recreate non-prod replicas during off-hours. |
| **Pause / Resume Replication** | Engine-specific | RDS MySQL/MariaDB provides stored procedures (`CALL mysql.rds_stop_replication;` / `CALL mysql.rds_start_replication;`) to temporarily pause SQL apply threads for maintenance without breaking the replica link. |
| **Promote (`promote-read-replica`)** | Yes (One-way) | Permanently converts replica into a standalone R/W Primary DB instance. Cannot revert back to a replica! |
| **Delete (`delete-db-instance`)** | Yes | Removes replica cleanly; requires deleting Read Replicas **before** deleting the Source DB instance (otherwise deleting Source either prompts error or breaks/orphan-promotes depending on API/console options). |

---

## 7. Service-to-Service Integration

### Integration Architecture Diagram

```mermaid
flowchart LR
    subgraph Compute["Application & Analytics Consumers"]
        WebApp["EC2 ASG / ECS Fargate (OLTP Service)"]
        Analytics["BI Tool / Glue / QuickSight (Heavy Analytics)"]
    end

    subgraph Database["Amazon RDS Layer (Private DB Subnet Group)"]
        Primary["Primary Multi-AZ DB (Writer Endpoint)"]
        Replica["RDS Read Replica (Reader Endpoint)"]
    end

    subgraph ObsDR["Observability & DNS Failover"]
        CW["CloudWatch Alarm (ReplicaLag >= 30s)"]
        SNS["Amazon SNS -> Ops / Throttle Webhook"]
        R53["Route 53 Failover / DR CNAME"]
    end

    WebApp -->|"Writes + Strict Reads"| Primary
    WebApp -->|"Read-Heavy Catalog Queries"| Replica
    Analytics -->|"Read-Only Complex JOINs"| Replica
    Primary -->|"Async Replication"| Replica
    Replica -->|"Metric: ReplicaLag"| CW --> SNS
    R53 -.->|"Updates CNAME on DR Promotion"| Replica
```

### Integration 1: EC2 ASG / ECS Application Read-Write Splitting + Analytics Offload (`B01` / `B09` / `S1-01` / `S1-09`)
- **Source -> Destination**: Application Compute (`EC2 ASG` / `ECS Fargate`) & Analytics (`BI / QuickSight / Glue`) -> Primary DB (writes) & Read Replica (reads).
- **Purpose**: Eliminates CPU/IOPS contention on the OLTP Primary caused by analytical full-table scans and read bursts.
- **IAM & Network Configuration**: Security Group `DB-SG` allows inbound TCP `5432`/`3306` from `App-SG` and `BI-SG` (zero `0.0.0.0/0`); both Primary and Replica use private endpoints via `DB Subnet Group`.
- **Application Pattern**: Configure dual connection pools (e.g., `DB_WRITE_HOST=<primary-endpoint>`, `DB_READ_HOST=<replica-endpoint>` via AWS Secrets Manager or SSM Parameter Store).
- **Testing & Troubleshooting**: Verify `SHOW transaction_read_only;` (PostgreSQL) or `SELECT @@global.read_only;` (MySQL) returns `on` / `1` on `$REPLICA_ENDPOINT` and `off` / `0` on `$PRIMARY_ENDPOINT`.

### Integration 2: CloudWatch `ReplicaLag` Alarm -> Amazon SNS Throttling Alert (`S1-09`)
- **Source -> Destination**: RDS Read Replica (`AWS/RDS` namespace `ReplicaLag`) -> CloudWatch Alarm -> Amazon SNS Topic.
- **Purpose**: Detects replication falling behind during write surges or long-running analytical `SELECT` locks (`State M1 S1-09`: *"monitor replica lag, throttle analytics if lag climbs"*).
- **CLI Command**:
  ```bash
  SNS_ARN=$(aws sns create-topic --name rds-replica-lag-alerts --region us-east-1 --query 'TopicArn' --output text)
  aws sns subscribe --topic-arn "$SNS_ARN" --protocol email --notification-endpoint "ops@example.com" --region us-east-1

  aws cloudwatch put-metric-alarm \
    --alarm-name "rds-prod-replica-lag-high" \
    --alarm-description "ReplicaLag > 30s on prod-analytics-replica. Throttle BI/analytics queries! Runbook: https://internal/runbooks/rds-lag" \
    --namespace "AWS/RDS" \
    --metric-name "ReplicaLag" \
    --dimensions Name=DBInstanceIdentifier,Value="$REPLICA_DB_ID" \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 3 \
    --threshold 30 \
    --comparison-operator GreaterThanThreshold \
    --alarm-actions "$SNS_ARN" \
    --region us-east-1
  ```

### Integration 3: Cross-Region DR Promotion with Amazon Route 53 Private/Public DNS
- **Source -> Destination**: Route 53 Hosted Zone CNAME (`db-read.internal.corp` / `db-dr.internal.corp`) -> RDS Read Replica endpoint.
- **Purpose**: Abstracts the underlying RDS instance hostname behind a custom low-TTL (`60s`) Route 53 CNAME so promoting a Cross-Region DR replica requires updating only the Route 53 record instead of redeploying dozens of microservices.
- **Troubleshooting**: Remember JVM / Python / Go DNS caching! Set low TTLs (`60s`) on Route 53 records and disable infinite JVM DNS caching (`networkaddress.cache.ttl=30`).

---

## 8. Security and Encryption

- **Encryption at Rest (Same-Region vs Cross-Region)**:
  - Same-region Read Replicas automatically inherit the **exact KMS key** (`--kms-key-id`) of an encrypted Source DB. You cannot disable encryption on a replica of an encrypted primary, nor encrypt a replica of an *unencrypted* primary directly!
  - **Cross-Region Encrypted Replicas**: KMS keys are strictly regional; you **must** supply a KMS CMK (or AWS-managed key) in the **destination region** (`--kms-key-id`) plus `--source-region` so RDS securely re-encrypts replicated blocks across regions.
- **Encryption in Transit (TLS/SSL)**:
  - Replication traffic between Primary and Read Replica travels encrypted over AWS private networks using TLS/SSL.
  - Enforce TLS for client reads (`SELECT` queries) by attaching a DB Parameter Group setting `rds.force_ssl = 1` (PostgreSQL) or `require_secure_transport = ON` (MySQL/Aurora), and connecting with AWS RDS CA bundle (`rds-ca-rsa2048-g1`).
- **IAM & Network Isolation**:
  - Enable IAM Database Authentication (`--enable-iam-database-authentication`) on replicas so analytics Lambda/ECS roles connect using ephemeral 15-minute STS tokens (`aws rds generate-db-auth-token`) rather than shared static DB passwords.
  - Replicas inherit `DBSubnetGroup` and must set `--no-publicly-accessible`. Do **not** inherit an overly permissive default SG (`DB-SG` only!).

### Security Checklist
- **[Mandatory]** Set **`PubliclyAccessible = false`** (`--no-publicly-accessible`) inside Private [DB Subnet Groups](./database-subnet-groups.md).
- **[Mandatory]** Ensure Source DB and Read Replica are **encrypted at rest with KMS** (`StorageEncrypted = true`).
- **[Mandatory]** Restrict Read Replica Security Group (`DB-SG`) strictly to App/Analytics SGs on port `5432`/`3306`—zero `0.0.0.0/0` inbound, zero port `22`.
- **[Recommended]** Enforce TLS in transit (`rds.force_ssl = 1` / `require_secure_transport = ON`) for all client read connections.
- **[Recommended]** Use Customer-Managed KMS Keys (CMKs) with annual rotation enabled and least-privilege `kms:Decrypt` / `kms:CreateGrant` policies (`District M2 B14` / `State M1 S1-14`).
- **[Recommended]** Enable **Deletion Protection** (`--deletion-protection`) on both Primary and Replica instances.
- **[Optional]** Enable **IAM Database Authentication** + separate read-only PostgreSQL/MySQL DB user (`GRANT SELECT`) for BI/analytics connections so read endpoints remain strictly least-privilege even if promoted later.
- **[Competition-Specific]** Enable **CloudWatch Logs Export** (`postgresql`/`error`/`slowquery`) and keep **Automated Backup Retention `> 7` days** (`14` days) on Source Primary (and on Replica immediately upon promotion for `WSC2024 F1/F2`).

---

## 9. Monitoring

### Critical CloudWatch Metrics (`AWS/RDS`, Dimension: `DBInstanceIdentifier=<REPLICA_ID>`)
| Metric | Meaning | Recommended Alarm Threshold |
|---|---|---|
| **`ReplicaLag`** | Seconds (or ms in Aurora) behind the Primary | **Warning `> 10s`**, **Critical `> 30s`–`60s`** (throttle analytics!) |
| **`CPUUtilization`** | Compute load from read queries + log apply threads | `> 80%` sustained 5 mins (scale replica class or optimize indexes) |
| **`ReadIOPS` / `ReadLatency`** | Storage read load from analytics scans | `ReadLatency > 20ms` -> upgrade `gp3` IOPS or add memory (`FreeableMemory`) |
| **`WriteIOPS` / `DiskQueueDepth`** | Replicated write apply pressure on replica disk | Rising `DiskQueueDepth` + rising `ReplicaLag` = I/O bottleneck on replica |
| **`FreeableMemory`** | RAM available for OS page cache & DB buffers | `< 10%` of instance RAM -> heavy analytics sorting spilling to disk (`SwapUsage`) |
| **`OldestReplicationSlotLag`** *(PostgreSQL)* | Disk/WAL retention blocked on Primary by lagging replica | Alert if growing continuously — **can fill Primary storage (`FreeStorageSpace`) if replica stalls!** |

### RDS Event Subscriptions & CloudTrail
- Subscribe to RDS **Event Notification Category `read replica`** (`RDS-EVENT-0057`, `RDS-EVENT-0058`: replication stopped/error) routed to SNS.
- Audit CloudTrail events: `CreateDBInstanceReadReplica`, `PromoteReadReplica`, `ModifyDBInstance`.

---

## 10. Verification

### Console Checks
1. **RDS -> Databases -> `prod-analytics-replica`**:
   - **Role**: Displays **`Replica`** (with **Replicates from** pointing to `prod-oltp-postgres`).
   - **Status**: **`Available`**.
   - **Replication status**: **`Replicating`** (`Normal`).
   - **Connectivity & security**: **Publicly accessible = `No`**, private endpoint listed.
2. **Monitoring tab**: Confirm **`ReplicaLag`** graph stays near `0` seconds (`< 1s` at rest).

### CLI & Functional Verification

```bash
export AWS_REGION="us-east-1"

# 1. Verify Read Replica status, replication state, encryption, and deletion protection
aws rds describe-db-instances \
  --db-instance-identifier prod-analytics-replica \
  --query "DBInstances[0].{Status:DBInstanceStatus,Role:ReadReplicaSourceDBInstanceIdentifier,State:StatusInfos[0].Status,Encrypted:StorageEncrypted,Public:PubliclyAccessible,DelProt:DeletionProtection}" \
  --output json --region $AWS_REGION

# 2. Query live ReplicaLag over the last 10 minutes
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name ReplicaLag \
  --dimensions Name=DBInstanceIdentifier,Value=prod-analytics-replica \
  --start-time $(date -u -d '10 minutes ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 60 \
  --statistics Maximum \
  --region $AWS_REGION
```

**Functional End-to-End Replication Test (via SSM Session Manager on Private App EC2)**:
```bash
# On Primary (Write):
psql "host=$PRIMARY_ENDPOINT dbname=appdb user=postgres sslmode=require" -c "INSERT INTO health_probe (note) VALUES ('repl-check-1');"

# Immediately on Read Replica (Read):
psql "host=$REPLICA_ENDPOINT dbname=appdb user=postgres sslmode=require" -c "SELECT pg_is_in_recovery(), note FROM health_probe ORDER BY id DESC LIMIT 1;"
```
**Expected Output**: `pg_is_in_recovery()` returns **`t`** (`true` — confirms read-only replica) and row `'repl-check-1'` appears within 1 second! Attempting an `INSERT` on `$REPLICA_ENDPOINT` returns `ERROR: cannot execute INSERT in a read-only transaction`.

---

## 11. Troubleshooting

### Case 1: `ReplicaLag` Climbing Steadily During Analytics Queries (`State M1 S1-09`)
- **Symptom**: CloudWatch alarm fires for `ReplicaLag > 60s`; BI dashboards show stale data; on PostgreSQL, Primary `FreeStorageSpace` starts dropping (`OldestReplicationSlotLag` rises).
- **Diagnosis**: Long-running analytical `SELECT` queries on the PostgreSQL replica hold MVCC snapshots, causing replication apply conflicts (`max_standby_streaming_delay` pausing WAL apply) OR the replica's CPU/IOPS/RAM is undersized relative to Primary write rate.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name ReplicaLag --dimensions Name=DBInstanceIdentifier,Value=prod-analytics-replica --start-time $(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) --period 60 --statistics Maximum --region us-east-1
  # Inside psql on replica:
  # SELECT pid, now() - query_start AS duration, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC;
  ```
- **Root Cause**: Unbounded heavy BI queries blocking WAL replay, OR replica instance class/IOPS smaller than Primary, OR MySQL single-threaded replication (`slave_parallel_workers = 0`).
- **Fix**:
  1. Throttle/terminate runaway analytics queries (`pg_terminate_backend`) and schedule heavy ETL off-peak.
  2. Scale replica compute (`db.m6i.large`) and increase `gp3` IOPS/throughput (`modify-db-instance`).
  3. On MySQL 8.0+, enable parallel replication (`replica_parallel_workers > 1` in Parameter Group). On PostgreSQL, add dedicated reporting indexes or use a dedicated second Read Replica solely for BI.
- **Verification**: `ReplicaLag` drops back to `< 1` second within minutes and `DiskQueueDepth` normalizes.

### Case 2: Replication Breaks (`Error` Status: `Replication Error`)
- **Symptom**: `describe-db-instances` shows `StatusInfos: [{"Status": "error", "Message": "Replication has stopped"}]`.
- **Diagnosis**: Someone accidentally ran writes on a non-read-only MySQL replica (`read_only=0` via custom parameter group), modified tables causing binlog duplicate-key conflict, OR PostgreSQL primary recycled WAL segments while replica was disconnected/overloaded.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier prod-analytics-replica --query "DBInstances[0].StatusInfos" --region us-east-1
  aws rds describe-events --source-identifier prod-analytics-replica --source-type db-instance --duration 1440 --region us-east-1
  ```
- **Root Cause**: Replication state divergence or missing archived WAL/binlog on source (on MySQL, check `binlog retention hours` via `mysql.rds_show_configuration`).
- **Fix**: If unrecoverable WAL/binlog gap exists, delete the broken replica and recreate a fresh Read Replica (`create-db-instance-read-replica`), and increase `rds.log_retention` / `binlog retention hours` (`CALL mysql.rds_set_configuration('binlog retention hours', 24);`) on Primary.
- **Verification**: New replica transitions to `Status: available` and `StatusInfos.Status: replicating`.

### Case 3: `create-db-instance-read-replica` Fails (`Automated backups must be enabled`)
- **Symptom**: CLI returns `InvalidDBInstanceState: Automated backups are not enabled on the source DB instance`.
- **Diagnosis**: Source Primary has `BackupRetentionPeriod = 0`.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier "$SOURCE_DB_ID" --query "DBInstances[0].BackupRetentionPeriod" --region us-east-1
  ```
- **Root Cause**: RDS relies on automated backups and WAL/binlog archiving to initialize and maintain replicas.
- **Fix**: Enable automated backups on Source DB (`modify-db-instance --backup-retention-period 14 --apply-immediately`), wait for status `available` (note: turning retention from `0` to `>0` causes a brief outage/reboot on older single-AZ engines!), then retry creating the replica.
- **Verification**: `BackupRetentionPeriod` returns `14`, and replica creation starts cleanly.

### Case 4: Cross-Region Encrypted Replica Creation Fails With KMS Error
- **Symptom**: `create-db-instance-read-replica` across regions (`us-east-1 -> us-west-2`) fails with `InvalidParameterValue: PreSignedUrl is required` or KMS access denied.
- **Diagnosis**: Missing `--source-region` or missing `--kms-key-id` pointing to a KMS key inside the destination region (`us-west-2`).
- **Root Cause**: KMS keys are regional; AWS needs `--source-region` to generate the encrypted cross-region presigned authorization URL and `--kms-key-id` in the target region to re-encrypt data.
- **Fix**: Pass BOTH `--source-region us-east-1` AND `--kms-key-id <US_WEST_2_KMS_KEY_ARN>` while targeting `--region us-west-2`.
- **Verification**: Cross-region replica enters `creating` -> `available`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
| Cost Component | Billing Rule | Competition Cost Trap (`[CR]`) |
|---|---|---|
| **Replica Compute Hours** | Full hourly DB instance charge (`db.t3.medium`, etc.) — **same rate as a Primary!** (2x if replica itself is `--multi-az`) | Oversizing analytics replicas to `db.r6i.2xlarge` destroys `WSC2024` Cost Ratio (`0.2 <= [CR] <= 1.0`)! |
| **Replica Storage & IOPS** | Full EBS `gp3`/`io1` allocated GB + provisioned IOPS/throughput | Remember each Read Replica maintains its own full copy of storage |
| **Same-Region Replication Traffic** | **`$0.00/GB`** (AWS waives intra-region RDS replication data transfer between AZs!) | App-to-Replica **cross-AZ query traffic** (`$0.01/GB` each way) still bills if app & replica sit in different AZs! |
| **Cross-Region Replication Traffic** | **`$0.02/GB`** outbound from `us-east-1` to peer US regions | High-churn OLTP write workloads replicate every WAL/binlog byte cross-region — monitor `NetworkTransmitThroughput` |

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Delete CloudWatch alarm & SNS topic
aws cloudwatch delete-alarms --alarm-names "rds-prod-replica-lag-high" --region $AWS_REGION

# 2. Delete Read Replica FIRST (before Source Primary)
aws rds modify-db-instance --db-instance-identifier prod-analytics-replica --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier prod-analytics-replica --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier prod-analytics-replica --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Exam Pattern `District M2 B01` / `State M1 S1-01`**: *"Scale reads without sacrificing HA"* -> **Multi-AZ on Primary** + **Async RDS Read Replica** for reads + monitor `ReplicaLag`. (Never rely on Multi-AZ alone to scale reads!).
- **Exam Pattern `District M2 B09` / `State M1 S1-09`**: *"Isolate analytics from OLTP"* -> Route BI/analytics strictly to **RDS Read Replica**, monitor **`ReplicaLag`**, throttle analytics if lag climbs, retain Multi-AZ + `> 7` days backups on Primary.
- **Prerequisite Gotcha**: Source Primary **MUST** have `BackupRetentionPeriod > 0` (use **`14`** days in competition!) before creating any Read Replica.
- **Never Overwrite/Corrupt**: Promoting a Read Replica (`promote-read-replica`) is irreversible—ensure you set `--backup-retention-period 14` during promotion.
- **Rapid One-Liner**:
  ```bash
  aws rds create-db-instance-read-replica --db-instance-identifier <REP_ID> --source-db-instance-identifier <SRC_ID> --db-instance-class db.t3.medium --no-publicly-accessible --region us-east-1
  ```

---

## 14. Official References

- [Working with Amazon RDS DB Instance Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [Working with PostgreSQL Read Replicas in Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.html)
- [Working with Multi-AZ DB Cluster Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-read-replicas.html)
- [AWS CLI v2 Reference — `create-db-instance-read-replica`](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance-read-replica.html)
- [AWS CLI v2 Reference — `promote-read-replica`](https://docs.aws.amazon.com/cli/latest/reference/rds/promote-read-replica.html)

---

**Related Docs**: [Amazon RDS](./amazon-rds.md) | [RDS Multi-AZ](./rds-multi-az.md) | [Database Subnet Groups](./database-subnet-groups.md) | [Database Backups & PITR](./database-backups-and-pitr.md)
