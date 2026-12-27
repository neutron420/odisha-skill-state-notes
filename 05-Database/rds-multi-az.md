# Amazon RDS Multi-AZ Deployments

## 1. Introduction

**Amazon RDS Multi-AZ** is a managed High Availability (HA) and durability architecture that automatically maintains synchronous (or quorum-replicated) database redundancy across physically isolated Availability Zones (AZs) within the same AWS Region (`us-east-1`). If a primary database instance, underlying compute host, EBS storage volume, or entire Availability Zone fails, Amazon RDS performs **automatic failover** to a healthy standby without manual intervention, preserving zero data loss (`RPO = 0`).

Crucially, AWS offers **two fundamentally different Multi-AZ topologies** that competition architects must never confuse:

| Dimension | Multi-AZ DB Instance (`create-db-instance --multi-az`) | Multi-AZ DB Cluster (`create-db-cluster`) |
|---|---|---|
| **Topology** | **1 Primary + 1 Passive Standby** (`2` AZs) | **1 Writer + 2 Readable Standbys** (`3` AZs) |
| **Replication Model** | **Synchronous physical block replication** (AWS-managed EBS mirror; Always On/Mirroring on SQL Server) | **Semi-synchronous quorum transaction log replication** (commits when >= 1 of 2 standbys acknowledges) |
| **Can Standbys Serve Read Queries?** | **NO** — Standby is strictly passive (`1-standby model` does NOT scale reads!) | **YES** — Both standbys serve read traffic via a dedicated **Reader Endpoint** |
| **Endpoints Provided** | **1 Single DNS Endpoint** (CNAME flips on failover) | **2 Cluster Endpoints** (Writer Endpoint + Load-Balanced Reader Endpoint) + Instance Endpoints |
| **Typical Failover Time** | **`60–120` seconds** (DNS CNAME propagation + crash recovery) | **`< 35` seconds** (fast log-based promotion) |
| **Supported Engines** | PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2 | **MySQL** (`8.0+`) and **PostgreSQL** (`13+`) only |
| **DB Subnet Group Requirement** | Minimum **`2` AZs** | Minimum **`3` AZs** (or 3 subnets across 3 distinct AZs) |
| **Best Competition Fit** | Default HA for OLTP primary (`District M2 B01`, `S1-01`, `WSC2024 Day 1`) | High-throughput OLTP needing faster commits, `< 35s` failover, and built-in read scaling |

### Why Multi-AZ DB Instance Does NOT Scale Reads (The `1-Standby` Trap)
In the classic **Multi-AZ DB Instance** deployment (`--multi-az`), the standby instance is purely a warm physical block-level replica controlled by AWS internals—it **has no public or private SQL listener**, **cannot accept `SELECT` connections**, and exists solely for durability (`RPO = 0`), automated zero-impact backups, and AZ failover.
- Therefore, if an application suffers read bottlenecks or heavy BI reporting load on an RDS Multi-AZ DB Instance (**`IndiaSkills District M2 B01`, `B09`, `State M1 S1-01`, `S1-09`**), **Multi-AZ alone solves ZERO read scaling issues!** You must **combine Multi-AZ on the Primary + an asynchronous [RDS Read Replica](./rds-read-replicas.md)** (or migrate to a Multi-AZ DB Cluster / Aurora).

### Real-World & Competition Use Cases
- **IndiaSkills 2025 (`District M2 B01`, `B09` & `State M1 S1-01`, `S1-09`)**: Preserve **Multi-AZ** on the OLTP Primary to guarantee zero-data-loss HA and automated failover (`60–120s`), while offloading reads and analytics onto an asynchronous **RDS Read Replica** (`ReplicaLag` monitored).
- **WorldSkills 2024 TP53 Day 1 (`UnicornTech`)**: Deploying **non-serverless PostgreSQL RDS** inside `Data-Processing-VPC` across 2 AZs (`day1-postgres-subnets`) with `BackupRetentionPeriod > 7` (`14` days) and Deletion Protection. *(Note: evaluate Cost Ratio `[CR]` if adding Multi-AZ on `db.t3.micro` vs Single-AZ if workload stays within budget `0.2 <= [CR] <= 1.0`).*
- **Zero-Downtime Maintenance & Backups**: On Multi-AZ DB Instances, AWS performs OS/minor engine upgrades on the Standby first, triggers a brief failover, then patches the old Primary—and takes automated daily snapshots from the **Standby** so the Primary experiences zero backup I/O freeze!

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Zero data loss (`RPO = 0`) synchronous replication across isolated AZs | **2x compute + storage cost** (Multi-AZ DB Instance) or **3x compute + storage cost** (Multi-AZ DB Cluster) |
| Automatic endpoint failover (`60–120s` DB Instance / `< 35s` DB Cluster) requiring zero manual DB ops | Classic 1-standby Multi-AZ DB Instance **cannot serve read queries** |
| Automated backups run against Standby (no Primary I/O freeze) | Slightly higher write commit latency (~1–3ms) due to cross-AZ synchronous ACK |
| Seamless conversion from Single-AZ to Multi-AZ via `modify-db-instance --multi-az` | Applications with aggressive DNS caching (`JVM` infinite TTL) hang after failover unless tuned or fronted by **RDS Proxy** |

### When to Use vs. When NOT to Use
- **Use RDS Multi-AZ** for **every** production OLTP database where data loss (`RPO > 0`) or extended outage during an AZ/hardware failure is unacceptable.
- **Use Multi-AZ + Read Replica together** when you need BOTH **HA/Durability (`RPO = 0`)** AND **Read/Analytics Scaling** (`B01`, `B09`, `S1-01`, `S1-09`).
- **Do NOT rely on Multi-AZ alone** for:
  - **Cross-Region Disaster Recovery** (Multi-AZ only spans AZs inside *one* Region `us-east-1` -> add a Cross-Region Read Replica for regional DR).
  - **Accidental `DROP TABLE` / bad `DELETE` recovery** (synchronous replication immediately copies destructive SQL statements to the Standby! -> rely on [Database Backups & PITR](./database-backups-and-pitr.md)).
  - **Read scaling on a 1-standby Multi-AZ DB Instance** -> Add an RDS Read Replica or deploy a Multi-AZ DB Cluster.

---

## 2. Architecture

### Model A: Multi-AZ DB Instance (`2` AZs, Synchronous Passive Standby, DNS CNAME Failover)
1. Application connects exclusively to the single RDS DNS endpoint (`prod-oltp.c9akciq32.us-east-1.rds.amazonaws.com`), which resolves via private VPC DNS CNAME to the active Primary IP in `us-east-1a` (`10.10.21.15`).
2. Every transaction write replicates synchronously at the block storage layer to the Standby in `us-east-1b` (`10.10.22.18`).
3. If `us-east-1a` degrades or `reboot-db-instance --force-failover` is invoked, RDS detects heartbeat loss, promotes the Standby in `us-east-1b` to Primary, runs crash recovery, and flips the DNS CNAME record (`TTL = 5s`) to `10.10.22.18` within **`60–120` seconds**.

### Model B: Multi-AZ DB Cluster (`3` AZs, 1 Writer + 2 Readable Standbys)
1. Uses dedicated **Writer Endpoint** (`cluster-id.cluster-...`) routing writes to the single Writer in `us-east-1a`, and **Reader Endpoint** (`cluster-id.cluster-ro-...`) load-balancing read-only connections across the **2 Readable Standbys** in `us-east-1b` and `us-east-1c`.
2. Each write commits as soon as **at least 1 of the 2** standby nodes acknowledges the transaction log (`2 of 3` quorum), eliminating slowest-node tail latency and delivering **< 35s** failover!

```mermaid
flowchart TB
    subgraph ModelA["Architecture A: Multi-AZ DB Instance (2 AZs - HA Only, No Standby Reads)"]
        AppA["App Tier (Writes & Reads)"] -->|"Single DNS Endpoint (CNAME TTL 5s)"| PrimA["Primary Instance (us-east-1a | Active)"]
        PrimA <-->|"Synchronous Block Replication (RPO=0)"| StdbyA["Passive Standby (us-east-1b | Not Readable)"]
        StdbyA -.->|"60-120s Automatic DNS CNAME Flip on Failover"| AppA
    end

    subgraph ModelB["Architecture B: Multi-AZ DB Cluster (3 AZs - HA + 2 Readable Standbys)"]
        AppW["OLTP Writes"] -->|"Writer Endpoint"| WriterB["Writer Instance (us-east-1a)"]
        AppR["Read-Heavy Queries"] -->|"Reader Endpoint (LB)"| ReaderB1["Readable Standby 1 (us-east-1b)"]
        AppR -->|"Reader Endpoint (LB)"| ReaderB2["Readable Standby 2 (us-east-1c)"]
        WriterB <-->|"Quorum Log Sync (Commits on >=1 ACK)"| ReaderB1
        WriterB <-->|"Quorum Log Sync (Commits on >=1 ACK)"| ReaderB2
    end
```

---

## 3. Prerequisites

| Requirement | Specification & Competition Notes |
|---|---|
| **AWS Region** | **`us-east-1` (`N. Virginia`)** |
| **Account / Role Context** | `LabRole` or `HengHaTeamRole` |
| **IAM Permissions Required** | `rds:CreateDBInstance`, `rds:ModifyDBInstance`, `rds:RebootDBInstance`, `rds:CreateDBCluster`, `rds:ModifyDBCluster`, `rds:FailoverDBCluster`, `rds:DescribeDBInstances`, `rds:DescribeDBClusters`, `rds:DescribeEvents` |
| **DB Subnet Group** | Private [DB Subnet Group](./database-subnet-groups.md) covering **`>= 2` AZs** for Multi-AZ DB Instance (`>= 3` AZs for Multi-AZ DB Cluster) |
| **Instance Class Constraints** | Multi-AZ DB Clusters require specific Nitro/NVMe instance classes (e.g., `db.m5d.*`, `db.m6gd.*`, `db.r6gd.*`, `db.r5d.*`) and `io1`/`io2`/`gp3` storage |
| **Local Tooling** | AWS CLI v2 (`aws --version`), `dig`, `psql` / `mysql` via SSM Session Manager |

---

## 4. AWS Console: Complete Implementation

### Part A: Deploy or Convert to a Multi-AZ DB Instance (`2` AZs)
1. Sign in to the AWS Management Console and verify Region = **`US East (N. Virginia) us-east-1`**.
2. Search **`RDS`** -> click **Databases** -> **Create database**.
3. Choose **Standard create** -> **PostgreSQL** (or **MySQL**).
4. Under **Templates**, choose **Production** *(Automatically selects Multi-AZ DB Instance or Cluster options)* or **Free tier / Dev/Test** (remember to toggle Multi-AZ manually if needed!).
5. Under **Availability and durability**:
   - Select **Multi-AZ DB instance** *(Why: Creates 1 Primary + 1 Synchronous Standby in a second AZ; select **Multi-AZ DB cluster** if you specifically want 1 Writer + 2 Readable Standbys across 3 AZs)*.
6. Configure **Settings**:
   - **DB instance identifier**: `prod-oltp-postgres`
   - **Master username**: `postgres`; choose **Managed in AWS Secrets Manager** (recommended) or enter a strong password.
7. Configure **Instance configuration & Storage**:
   - Pick `db.t3.medium` (or `db.m6i.large`) and **`gp3`** storage with **Enable storage autoscaling** (`Max = 100 GiB`).
8. Configure **Connectivity**:
   - **VPC**: Select `prod-core-vpc` (or `Data-Processing-VPC`).
   - **DB subnet group**: Select `prod-private-db-subnets` (`>= 2` AZs).
   - **Public access**: **No** *(Mandatory: never expose RDS publicly)*.
   - **VPC security group**: Attach `DB-SG` (allowing TCP `5432`/`3306` from `App-SG` only).
9. Configure **Additional configuration**:
   - **Backup retention period**: Select **`14` days** *(Mandatory `> 7` days for `WSC2024 F1/F2`!)*.
   - **Encryption**: **Enable encryption** (AWS KMS).
   - **Log exports**: Check **PostgreSQL log** and **Upgrade log**.
   - **Deletion protection**: Check **Enable deletion protection**.
10. Click **Create database** -> wait until Status shows **Available** and **Multi-AZ** displays **`Yes`** (confirm **Region & AZ** and **Secondary Zone** show two distinct AZs, e.g., `us-east-1a` and `us-east-1b`).

*(To convert an existing Single-AZ instance: select DB -> **Modify** -> Availability and durability -> **Create a standby instance** -> **Continue** -> **Apply immediately**.)*

### Part B: Trigger & Observe Manual Multi-AZ Failover in Console
1. In **RDS -> Databases**, select `prod-oltp-postgres`.
2. Click **Actions** -> **Reboot**.
3. Check the box **Reboot with failover?** *(Why: Forces Amazon RDS to flip the Primary role to the Standby in the secondary AZ and update the DNS CNAME—essential for testing application reconnect logic!)*.
4. Click **Confirm**. Watch **Region & AZ** swap from `us-east-1a` to `us-east-1b` within `60–120` seconds!

---

## 5. AWS CLI: Complete Implementation

### 5.1 Create a Multi-AZ DB Instance (`2` AZs, Encrypted, `14`-Day Backup, Deletion Protection)

```bash
export AWS_REGION="us-east-1"
export DB_ID="prod-oltp-postgres"
export SUBNET_GROUP="prod-private-db-subnets"

MULTI_AZ_ARN=$(aws rds create-db-instance \
  --db-instance-identifier "$DB_ID" \
  --db-instance-class db.t3.medium \
  --engine postgres \
  --engine-version 16.4 \
  --allocated-storage 20 \
  --max-allocated-storage 100 \
  --storage-type gp3 \
  --storage-encrypted \
  --master-username postgres \
  --manage-master-user-password \
  --db-subnet-group-name "$SUBNET_GROUP" \
  --vpc-security-group-ids "$RDS_SG" \
  --multi-az \
  --no-publicly-accessible \
  --backup-retention-period 14 \
  --deletion-protection \
  --enable-cloudwatch-logs-exports '["postgresql","upgrade"]' \
  --tags Key=Name,Value="$DB_ID" Key=ha,Value=multi-az Key=env,Value=prod \
  --region $AWS_REGION \
  --query "DBInstance.DBInstanceArn" \
  --output text)

echo "Created MULTI_AZ_ARN=$MULTI_AZ_ARN"
aws rds wait db-instance-available --db-instance-identifier "$DB_ID" --region $AWS_REGION
```
**What it does**: Creates a Multi-AZ PostgreSQL DB instance with AWS Secrets Manager-managed master password (`--manage-master-user-password`), KMS encryption, storage autoscaling, `14`-day backups, and deletion protection.
- `--multi-az`: Allocates synchronous Standby in a secondary AZ (`SecondaryAvailabilityZone`).
- `--manage-master-user-password`: Eliminates hardcoded credentials by creating/rotating the password automatically in AWS Secrets Manager.
**Expected output snippet**:
```text
Created MULTI_AZ_ARN=arn:aws:rds:us-east-1:123456789012:db:prod-oltp-postgres
```

### 5.2 Inspect Primary & Secondary AZ Placement + Endpoint

```bash
aws rds describe-db-instances \
  --db-instance-identifier "$DB_ID" \
  --query "DBInstances[0].{Id:DBInstanceIdentifier,Status:DBInstanceStatus,MultiAZ:MultiAZ,PrimaryAZ:AvailabilityZone,StandbyAZ:SecondaryAvailabilityZone,Endpoint:Endpoint.Address,BackupDays:BackupRetentionPeriod}" \
  --output json --region $AWS_REGION
```
**Expected output snippet**:
```json
{
    "Id": "prod-oltp-postgres",
    "Status": "available",
    "MultiAZ": true,
    "PrimaryAZ": "us-east-1a",
    "StandbyAZ": "us-east-1b",
    "Endpoint": "prod-oltp-postgres.c9akciq32.us-east-1.rds.amazonaws.com",
    "BackupDays": 14
}
```

### 5.3 Convert an Existing Single-AZ DB Instance to Multi-AZ

```bash
aws rds modify-db-instance \
  --db-instance-identifier "single-az-db" \
  --multi-az \
  --apply-immediately \
  --region $AWS_REGION
```
**What it does**: Instructs RDS to snapshot the Single-AZ primary, build a synchronous Standby in a second AZ, and convert the instance to Multi-AZ **without downtime** (minor latency possible during initial sync).

### 5.4 Test Automatic Failover (`reboot-db-instance --force-failover`)

```bash
aws rds reboot-db-instance \
  --db-instance-identifier "$DB_ID" \
  --force-failover \
  --region $AWS_REGION

# Watch AZ flip from us-east-1a -> us-east-1b
aws rds wait db-instance-available --db-instance-identifier "$DB_ID" --region $AWS_REGION
aws rds describe-db-instances --db-instance-identifier "$DB_ID" \
  --query "DBInstances[0].{PrimaryAZ:AvailabilityZone,StandbyAZ:SecondaryAvailabilityZone}" \
  --region $AWS_REGION
```
**What it does**: Forces immediate Multi-AZ failover (`60–120s`) to validate DNS CNAME update and application reconnect resilience.

### 5.5 Create a 3-AZ Multi-AZ DB Cluster (`1` Writer + `2` Readable Standbys)

```bash
CLUSTER_ID="prod-pg-multiaz-cluster"

CLUSTER_ARN=$(aws rds create-db-cluster \
  --db-cluster-identifier "$CLUSTER_ID" \
  --engine postgres \
  --engine-version 16.4 \
  --db-cluster-instance-class db.m6gd.large \
  --allocated-storage 100 \
  --storage-type gp3 \
  --iops 3000 \
  --storage-encrypted \
  --master-username postgres \
  --manage-master-user-password \
  --db-subnet-group-name "prod-3az-private-db-subnets" \
  --vpc-security-group-ids "$RDS_SG" \
  --no-publicly-accessible \
  --backup-retention-period 14 \
  --deletion-protection \
  --enable-cloudwatch-logs-exports '["postgresql"]' \
  --region $AWS_REGION \
  --query "DBCluster.DBClusterArn" \
  --output text)

echo "Created Multi-AZ DB Cluster ARN=$CLUSTER_ARN"
```
**What it does**: Automatically deploys **3 DB instances** (`1` Writer + `2` Readable Standbys) across `3` AZs, exposing both `Endpoint` (Writer) and `ReaderEndpoint` (load-balanced across the 2 standbys).
- `--db-cluster-instance-class`: Mandatory parameter distinguishing an RDS Multi-AZ DB Cluster (`mysql` / `postgres`) from an Aurora cluster!
- **Trigger Cluster Failover (`< 35s`)**:
  ```bash
  aws rds failover-db-cluster --db-cluster-identifier "$CLUSTER_ID" --region $AWS_REGION
  ```

### 5.6 Disable Multi-AZ or Delete Instance (Cleanup)

```bash
# Revert Multi-AZ to Single-AZ (e.g., to lower cost ratio during dev)
aws rds modify-db-instance --db-instance-identifier "$DB_ID" --no-multi-az --apply-immediately --region $AWS_REGION

# Delete Multi-AZ DB Instance safely
aws rds modify-db-instance --db-instance-identifier "$DB_ID" --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier "$DB_ID" --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier "$DB_ID" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

| Lifecycle Action | Multi-AZ DB Instance | Multi-AZ DB Cluster (`1W + 2R`) | Operational Notes |
|---|---|---|---|
| **Enable Multi-AZ** | `modify-db-instance --multi-az` | Created natively via `create-db-cluster` | Converting Single-AZ -> Multi-AZ runs online with zero outage |
| **Disable Multi-AZ** | `modify-db-instance --no-multi-az` | Not supported in place (must snapshot & restore to Single-AZ instance) | Terminates passive Standby in secondary AZ; retains Primary |
| **Stop (`stop-db-instance`)** | **Supported** (up to **7 consecutive days**, auto-restarts after 7 days!) | **Supported** (`stop-db-cluster`, up to 7 days) | Stops compute billing for BOTH Primary & Standby; storage + snapshot billing continues! Cannot stop if instance has Read Replicas attached |
| **Start (`start-db-instance`)** | **Supported** | **Supported** (`start-db-cluster`) | Resumes both Primary and Standby cleanly |
| **Reboot (`reboot-db-instance`)** | Supports `--force-failover` (`60–120s` AZ flip) or in-place reboot (`--no-force-failover`) | Supports `failover-db-cluster` (`< 35s` promotion of a readable standby) | Always test `--force-failover` in staging to verify app DNS cache expiry |
| **Backup & Patching** | Automated backups & minor patching run on **Standby first**, then brief failover | Backups offloaded; rolling patch minimizes writer interruption | Avoids primary storage I/O pause during daily backup snapshot |

---

## 7. Service-to-Service Integration

### Integration Architecture Diagram

```mermaid
flowchart LR
    subgraph AppLayer["Compute Tier (Private App Subnets - us-east-1a & 1b)"]
        ECS["ECS Fargate / EC2 ASG (OLTP Writes + Critical Reads)"]
        BI["Analytics / Reporting Client (Heavy SELECTs)"]
    end

    Proxy["Amazon RDS Proxy (Sub-Second Connection Multiplexing)"]

    subgraph DBLayer["Private DB Subnet Group (us-east-1a & 1b)"]
        subgraph MultiAZ["OLTP Primary: Multi-AZ DB Instance"]
            Prim["Primary (us-east-1a)"]
            Stdby["Sync Standby (us-east-1b | Passive)"]
        end
        Replica["Async RDS Read Replica (us-east-1b | Read Scaling)"]
    end

    Secrets["AWS Secrets Manager (Auto-Rotated Credentials)"]

    ECS -->|"TCP 5432 (TLS)"| Proxy
    Proxy -->|"Pooled Failover-Safe Conn"| Prim
    Proxy -.->|"Secrets Lookup"| Secrets
    Prim <-->|"Sync Replication (RPO=0)"| Stdby
    Prim -->|"Async WAL/Binlog Stream"| Replica
    BI -->|"Offloaded Read Queries"| Replica
```

### Integration 1: Multi-AZ Primary + Asynchronous RDS Read Replica (`District M2 B01` / `B09`, `State M1 S1-01` / `S1-09`)
- **Source -> Destination**: Multi-AZ Primary (`prod-oltp-postgres`) -> Async Read Replica (`prod-analytics-replica`).
- **Purpose**: **Multi-AZ** protects OLTP writes with zero-data-loss synchronous HA failover (`60–120s`), while the **Read Replica** offloads heavy `SELECT` and BI analytics queries (`B09`/`S1-09`)—note that Multi-AZ creates the initial Read Replica snapshot from the **Standby**, eliminating I/O impact on the OLTP Primary!
- **CLI Step**: Ensure Primary has `--multi-az` and `--backup-retention-period 14`, then launch replica via `aws rds create-db-instance-read-replica`.
- **Verification**: `describe-db-instances` shows `MultiAZ: true` on Primary and `ReadReplicaDBInstanceIdentifiers: ["prod-analytics-replica"]`.

### Integration 2: Amazon RDS Proxy for Failover Acceleration (`60–120s` -> `< 5s` App Recovery)
- **Source -> Destination**: ECS Fargate / VPC Lambda (`WSC2024 Day 1` / `Day 2`) -> Amazon RDS Proxy -> RDS Multi-AZ Primary.
- **Purpose**: Standard Multi-AZ DB Instance failover takes `60–120s` and breaks existing TCP sockets, while JVM/Node/Python apps often cache old DNS IPs beyond the 5-second RDS CNAME TTL. **RDS Proxy** holds pooled backend connections, detects failover at the driver/DNS layer immediately, queues active app requests briefly, and cuts application failover disruption by up to **66–90%** without modifying app DNS caches!
- **Prerequisites**: Secrets Manager secret (`--manage-master-user-password`), IAM role for proxy (`secretsmanager:GetSecretValue`), and private DB Subnet Group with `/24` IP headroom.
- **CLI Integration**:
  ```bash
  aws rds register-db-proxy-targets \
    --db-proxy-name prod-rds-proxy \
    --db-instance-identifiers "$DB_ID" \
    --region us-east-1
  ```

### Integration 3: Amazon CloudWatch Events + EventBridge -> SNS Failover Alerting
- **Source -> Destination**: RDS Event Subscription (`failover` category) -> Amazon SNS -> Ops Email / Pager / Chatbot.
- **Purpose**: Immediately notifies SREs whenever an unexpected Multi-AZ failover occurs (`RDS-EVENT-0049` / `RDS-EVENT-0046`), ensuring silent hardware failovers are investigated even when apps auto-recover cleanly.
- **CLI Integration**:
  ```bash
  aws rds create-event-subscription \
    --subscription-name rds-multiaz-failover-alerts \
    --sns-topic-arn "$SNS_TOPIC_ARN" \
    --source-type db-instance \
    --event-categories "failover" "failure" "availability" \
    --source-ids "$DB_ID" \
    --enabled \
    --region us-east-1
  ```

---

## 8. Security and Encryption

- **Encryption at Rest**: Enable `--storage-encrypted` with KMS (AWS-managed `aws/rds` or Customer-Managed CMK `--kms-key-id`) at creation time. Both Primary and Synchronous Standby encrypt all EBS blocks, automated snapshots, and replication streams using the same KMS key. *(Cannot toggle encryption on an existing Multi-AZ instance directly—must take snapshot -> copy encrypted -> restore).*
- **Encryption in Transit**: Synchronous cross-AZ block storage replication runs inside AWS isolated infrastructure encrypted at the physical/network layer; enforce client-to-DB TLS via Parameter Group **`rds.force_ssl = 1`** (PostgreSQL) or **`require_secure_transport = ON`** (MySQL/Aurora).
- **Network & Access Controls**: Deploy inside Private [DB Subnet Groups](./database-subnet-groups.md) with `--no-publicly-accessible`, restrictive `DB-SG` (`App-SG` / `Proxy-SG` inbound only), and Secrets Manager (`--manage-master-user-password`) or IAM Database Authentication.

### Security Checklist
- **[Mandatory]** Set **`PubliclyAccessible = false`** (`--no-publicly-accessible`) inside Private DB Subnets across `>= 2` AZs (`3` AZs for Multi-AZ Cluster).
- **[Mandatory]** Enable **Storage Encryption (`--storage-encrypted`)** via KMS on Primary and Standby volumes.
- **[Mandatory]** Restrict DB Security Group strictly to App/Proxy SGs on DB port (`5432`/`3306`)—zero `0.0.0.0/0` inbound and zero port `22` (`WSC2024 Criterion C2`).
- **[Recommended]** Enforce **TLS (`rds.force_ssl = 1` / `require_secure_transport = ON`)** and store credentials in **AWS Secrets Manager** (`--manage-master-user-password`).
- **[Recommended]** Enable **Deletion Protection** (`--deletion-protection`) and **CloudWatch Log Exports** (`postgresql`, `upgrade`, `error`, `slowquery`).
- **[Optional]** Pair with **Amazon RDS Proxy** (`--require-tls`) and **IAM Database Authentication** for zero static passwords on application compute.
- **[Competition-Specific]** Set **`BackupRetentionPeriod > 7`** (use **`14`** days for `WSC2024 F1/F2`), and verify **no Serverless Aurora/RDS** is used where prohibited (`WSC2024 Day 1` & `Day 2`)!

---

## 9. Monitoring

### Key Multi-AZ Telemetry (`AWS/RDS`)
| Metric / Event | Meaning | Troubleshooting & Alert Guidance |
|---|---|---|
| **`WriteLatency`** / **`CommitLatency`** | Disk + cross-AZ synchronous ACK time | Normal `1–5ms`; sudden spikes indicate AZ network degradation or `gp2`/`gp3` IOPS saturation |
| **`DiskQueueDepth`** | Pending I/O requests waiting on storage | Sustained `> 5` slows synchronous commits across both AZs |
| **`DatabaseConnections`** | Active client connections | Sudden drop to `0` followed by gradual climb = Multi-AZ failover occurred! |
| **`ReplicaLag`** *(Multi-AZ Cluster)* | Lag on the 2 readable standbys | Monitor when using Multi-AZ DB Cluster Reader Endpoint |
| **RDS Events (`RDS-EVENT-0049`)** | `Completed failover to DB instance` | Route `failover` + `failure` event categories via SNS (`create-event-subscription`) |
| **CloudTrail (`RebootDBInstance`, `FailoverDBCluster`, `ModifyDBInstance`)** | Tracks manual failovers or accidental `--no-multi-az` downgrades | Audit unauthorized HA state changes |

### Create CloudWatch Alarm for Multi-AZ Connection Drop / Latency Spike

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "rds-multiaz-write-latency-high" \
  --alarm-description "WriteLatency > 20ms on Multi-AZ primary. Check EBS IOPS or AZ health." \
  --namespace "AWS/RDS" \
  --metric-name "WriteLatency" \
  --dimensions Name=DBInstanceIdentifier,Value="$DB_ID" \
  --statistic Average \
  --period 60 \
  --evaluation-periods 3 \
  --threshold 0.02 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions "$SNS_TOPIC_ARN" \
  --region us-east-1
```

---

## 10. Verification

### Console Checks
1. **RDS -> Databases -> `prod-oltp-postgres` -> Configuration**:
   - **Availability -> Multi-AZ**: **`Yes`**
   - **Availability Zone**: e.g., `us-east-1a`
   - **Secondary Zone**: e.g., `us-east-1b` (MUST differ from Primary AZ!)
2. **Logs & events -> Recent events**: Shows `"Multi-AZ instance failover started"` followed by `"Multi-AZ instance failover completed"` after a `--force-failover` test.

### CLI & Failover Verification

```bash
export AWS_REGION="us-east-1"

# 1. Verify Multi-AZ status, 2 distinct AZs, Encryption, Deletion Protection, and Backup > 7 days
aws rds describe-db-instances \
  --db-instance-identifier "$DB_ID" \
  --query "DBInstances[0].{Status:DBInstanceStatus,MultiAZ:MultiAZ,PrimaryAZ:AvailabilityZone,StandbyAZ:SecondaryAvailabilityZone,BackupDays:BackupRetentionPeriod,Encrypted:StorageEncrypted,DelProt:DeletionProtection,Public:PubliclyAccessible}" \
  --output json --region $AWS_REGION

# 2. Verify RDS Failover Event History
aws rds describe-events \
  --source-identifier "$DB_ID" \
  --source-type db-instance \
  --duration 1440 \
  --query "Events[*].{Date:Date,Message:Message}" \
  --output table --region $AWS_REGION
```
**Expected Output**: `MultiAZ: true`, `PrimaryAZ != StandbyAZ`, `BackupDays: 14`, `Encrypted: true`, `DelProt: true`, `Public: false`. During failover test, `PrimaryAZ` and `StandbyAZ` swap cleanly and DNS `dig +short $ENDPOINT` switches to the secondary subnet's private IP within `60–120s`.

---

## 11. Troubleshooting

### Case 1: Application Hangs Forever After Multi-AZ Failover Despite DB Returning `available`
- **Symptom**: RDS completed failover to `us-east-1b` in 75 seconds, `psql` from a fresh shell connects fine, yet the long-running Java/Python application keeps timing out trying to reach the old `us-east-1a` IP!
- **Diagnosis**: Application runtime or OS cached the DNS A-record response past the 5-second RDS CNAME TTL (classic JVM default `networkaddress.cache.ttl = -1` / infinite!).
- **Diagnostic Commands**:
  ```bash
  # Compare live DNS resolution vs what app logs show
  dig +nocmd "$ENDPOINT" any +noall +answer
  ```
- **Root Cause**: Stale client-side DNS cache or un-recycled connection pool holding dead TCP sockets to the failed Primary IP.
- **Fix**:
  1. Set JVM property `-Dsun.net.inetaddr.ttl=5` (or `networkaddress.cache.ttl=5` in `java.security`).
  2. Configure connection pool `maxLifetime` / validation queries (`SELECT 1`) and short TCP timeouts.
  3. Best architectural fix: Put **Amazon RDS Proxy** in front of the Multi-AZ DB so the app keeps talking to the stable Proxy endpoints!
- **Verification**: Trigger `aws rds reboot-db-instance --force-failover` and verify the application recovers automatically within `< 90s` (or `< 5s` behind RDS Proxy).

### Case 2: Error Trying to Scale Reads Against a Multi-AZ DB Instance
- **Symptom**: Architect attempts to route BI `SELECT` queries to the Secondary AZ IP or expects 2x read throughput after enabling `--multi-az`.
- **Diagnosis**: Multi-AZ DB Instance (`1-standby model`) exposes **only one endpoint** pointing exclusively to the Primary; the Standby has no SQL endpoint.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier "$DB_ID" --query "DBInstances[0].{MultiAZ:MultiAZ,ReadReplicas:ReadReplicaDBInstanceIdentifiers}" --region us-east-1
  ```
- **Root Cause**: Misunderstanding Multi-AZ (HA/Durability) vs Read Replica (Read Scaling).
- **Fix**: Keep `--multi-az` on the Primary for HA, and create an asynchronous **RDS Read Replica** (`create-db-instance-read-replica`) for read/analytics traffic—OR deploy a 3-AZ **Multi-AZ DB Cluster** (`create-db-cluster`) which exposes a `ReaderEndpoint` across 2 readable standbys.
- **Verification**: Query `ReadReplicaDBInstanceIdentifiers` (or Cluster `ReaderEndpoint`) and confirm read traffic hits the replica endpoint.

### Case 3: `create-db-cluster` (Multi-AZ DB Cluster) Fails With `DBSubnetGroupDoesNotCoverEnoughAZs` or `InvalidParameterValue`
- **Symptom**: Launching a 3-node Multi-AZ DB Cluster fails during creation.
- **Diagnosis**: Either the DB Subnet Group covers only `2` AZs (Multi-AZ Clusters require **3 AZs**), or a non-supported instance class (`db.t3.micro`) was specified instead of a supported Nitro/NVMe cluster class (`db.m6gd.large`, `db.m5d.large`).
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-subnet-groups --db-subnet-group-name "$SUBNET_GROUP" --query "DBSubnetGroups[0].Subnets[*].SubnetAvailabilityZone.Name" --region us-east-1
  aws rds describe-orderable-db-instance-options --engine postgres --engine-version 16.4 --query "OrderableDBInstanceOptions[?SupportsClusters==\`true\`].DBInstanceClass" --region us-east-1
  ```
- **Root Cause**: Missing 3rd AZ in DB Subnet Group or unsupported instance class/storage type (`gp2` not supported on Multi-AZ clusters; use `io1`/`io2`/`gp3`).
- **Fix**: Add a private subnet in `us-east-1c` (`modify-db-subnet-group`), select a supported cluster class (`db.m6gd.large`) and `gp3`/`io1` storage.
- **Verification**: `create-db-cluster` succeeds and creates 1 Writer + 2 Readable Standbys.

### Case 4: `Cannot stop a DB instance that has a Read Replica`
- **Symptom**: `aws rds stop-db-instance` fails on a Multi-AZ Primary that has an active Read Replica.
- **Diagnosis**: AWS forbids stopping any RDS Primary instance while attached Read Replicas exist.
- **Root Cause**: Stopping Primary stops replication log generation, leaving replicas inconsistent.
- **Fix**: Delete temporary dev/test Read Replicas before stopping a Primary during off-hours, or leave Primary running.
- **Verification**: `describe-db-instances` shows `ReadReplicaDBInstanceIdentifiers: []`, allowing `stop-db-instance` to succeed.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Competition Cost Ratio (`[CR]`)
| Deployment Model | Compute Billing | Storage Billing | Data Transfer | Cost Note |
|---|---|---|---|---|
| **Multi-AZ DB Instance (`2` AZs)** | **2x Single-AZ hourly rate** | **2x storage + IOPS** | **`$0.00/GB`** sync replication between AZs | Doubles instance bill — size instance (`db.t3.micro`/`small`/`medium`) carefully to keep `WSC2024` `[CR] <= 1.0`! |
| **Multi-AZ DB Cluster (`3` AZs)** | **3x instance hourly rate** | **3x storage + IOPS** | **`$0.00/GB`** intra-cluster replication | Significantly costlier (`db.m6gd.large+`); only choose over Multi-AZ Instance + Replica if `<35s` failover & quorum commits are explicitly needed |

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Remove event subscriptions & alarms
aws rds delete-event-subscription --subscription-name rds-multiaz-failover-alerts --region $AWS_REGION
aws cloudwatch delete-alarms --alarm-names "rds-multiaz-write-latency-high" --region $AWS_REGION

# 2. Delete any attached Read Replicas FIRST, then delete the Multi-AZ DB Instance
aws rds modify-db-instance --db-instance-identifier "$DB_ID" --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier "$DB_ID" --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier "$DB_ID" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Golden Rule (`B01` / `S1-01`)**: **Multi-AZ DB Instance = High Availability (`60–120s` DNS CNAME failover, `RPO = 0`), NOT Read Scaling!** Combine **Multi-AZ Primary + Async Read Replica** whenever a question asks for BOTH HA and read/analytics scaling.
- **Multi-AZ DB Instance vs Multi-AZ DB Cluster**:
  - Instance: `1` Primary + `1` passive Standby (`2` AZs, `60–120s` failover, 1 endpoint, standby NOT readable).
  - Cluster: `1` Writer + `2` **readable** Standbys (`3` AZs, `<35s` failover, Writer + Reader endpoints).
- **WSC2024 Prohibitions**: Remember **Aurora Serverless** and **RDS Serverless** are **prohibited** on Day 1 & Day 2—use provisioned RDS / provisioned Aurora!
- **Mandatory Hygiene**: Private DB Subnet Group + `--no-publicly-accessible` + `--storage-encrypted` + `--deletion-protection` + **`--backup-retention-period 14`** (`> 7` days for `F1`/`F2`).
- **Rapid Failover Test One-Liner**:
  ```bash
  aws rds reboot-db-instance --db-instance-identifier <DB_ID> --force-failover --region us-east-1
  ```

---

## 14. Official References

- [Multi-AZ DB Instance Deployments for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [Multi-AZ DB Cluster Deployments for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
- [High Availability (Multi-AZ) for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS CLI v2 Reference — `create-db-instance`](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-instance.html)
- [AWS CLI v2 Reference — `create-db-cluster`](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-cluster.html)
- [AWS CLI v2 Reference — `reboot-db-instance`](https://docs.aws.amazon.com/cli/latest/reference/rds/reboot-db-instance.html)

---

**Related Docs**: [Amazon RDS](./amazon-rds.md) | [RDS Read Replicas](./rds-read-replicas.md) | [Database Subnet Groups](./database-subnet-groups.md) | [Database Backups & PITR](./database-backups-and-pitr.md)
