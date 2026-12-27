# Amazon DynamoDB

## 1. Introduction

**Amazon DynamoDB** is a fully managed, serverless, multi-AZ NoSQL key-value and document database built to deliver consistent single-digit-millisecond read and write latency at virtually any scale—without servers to provision, patch, reboot, or stop. Data is automatically partitioned across SSD-backed storage nodes and synchronously replicated across **three Availability Zones** within an AWS Region.

### Purpose & Real-World Examples
- **High-Concurrency Serverless APIs & Session/Cart State**: Powering mobile backends, IoT telemetry ingestion, user profiles, shopping carts, and gaming leaderboards handling millions of requests per second via HTTPS API calls (`dynamodb.us-east-1.amazonaws.com`).
- **UnicornTech Anomaly Ingestion (`WSC2024 TP53 Day 1`)**: A single VPC-bound Lambda behind API Gateway writes raw equipment codes into **`FeedbackTable`** (Partition Key: `id` `String`, Sort Key: `message` `String`), which `DataProcessingAPP` scans/queries to populate RDS PostgreSQL.
- **Healthcare Blood Pressure IoT (`WSC2024 TP53 Day 2`)**: Kinesis Data Analytics (`RANDOM_CUT_FOREST`) streams anomaly scores into **`cloudraiser-iot`** (Partition Key: `No` `String`, attributes `Systolic`, `Diastolic`, `Score`) with **TTL set to 48 hours (`172800` seconds)** so old IoT telemetry auto-purges at zero WCU cost while ECS Fargate (`stub1.zip`) serves live results.
- **Fixing Serverless Hot Partitions (`IndiaSkills 2025 District M2 B03` & `State M1 S1-03`)**: Redesigning low-cardinality partition keys (e.g., `status="ACTIVE"` or `date="2026-01-01"`) to high-cardinality composite/sharded keys paired with `BatchWriteItem` and **On-Demand (`PAY_PER_REQUEST`)** capacity.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Zero servers, OS patching, VPC subnet groups, or connection pools (`max_connections` never exists!) | No SQL `JOIN`, arbitrary `GROUP BY`, or ad-hoc multi-table relational foreign keys |
| Predictable single-digit-ms performance at any table size via hash partitioning | Poorly chosen low-cardinality Partition Keys cause **Hot Partition** throttling (`1,000 WCU` / `3,000 RCU` per physical partition ceiling) |
| Automatic **3-AZ replication**, On-Demand scaling, and zero-WCU **TTL** auto-expiration | `Scan` operations read every item and rapidly exhaust RCUs & spike latency at scale |
| Native **DynamoDB Gateway Endpoint** keeps VPC traffic private inside AWS backbone for **$0/hour** | Maximum single item size is **400 KB** (large blobs must reside in Amazon S3 with pointers in DynamoDB) |
| Continuous **PITR** (second-level recovery for 35 days) + **Deletion Protection** + **SSE/KMS** | Modifying primary key (`HASH`/`RANGE`) after table creation requires rebuilding/migrating to a new table |

### When to Use vs. When NOT to Use
- **Use Amazon DynamoDB** for high-throughput key-value/document lookups, serverless APIs (`API Gateway + Lambda`), event/IoT ingestion (`FeedbackTable`, `cloudraiser-iot`), ephemeral state with TTL, and zero-ops multi-AZ durability.
- **Do NOT use Amazon DynamoDB** when:
  - You require complex relational `JOIN`s, multi-column ad-hoc SQL filters, or ACID normalized schemas -> use [Amazon RDS](./amazon-rds.md) or [Amazon Aurora](./amazon-aurora.md).
  - You run petabyte-scale columnar BI aggregations (`SUM`, `AVG`, `GROUP BY`) -> use [Amazon Redshift](./amazon-redshift.md).
  - You need sub-millisecond in-memory data structures (`ZSET`, Lua, Pub/Sub) without durable primary storage -> use [Amazon ElastiCache](./amazon-elasticache.md).

---

## 2. Architecture

DynamoDB hashes every item's **Partition Key** through an internal consistent hash function to route reads and writes directly to the exact storage partition replicated across **3 Availability Zones**.

```mermaid
flowchart TD
    Client["Lambda / ECS / EC2 (in VPC Private Subnets)"] -->|"HTTPS 443 via IAM SigV4"| GWEndpoint["DynamoDB VPC Gateway Endpoint (Prefix List in Route Table)"]
    GWEndpoint -->|"AWS Private Backbone (Zero NAT Cost)"| RequestRouter["DynamoDB Request Router (Auth + Schema + Partition Map)"]
    RequestRouter -->|"Consistent Hash(Partition Key)"| Part1["Physical Partition 1 (Leader + 2 AZ Followers)"]
    RequestRouter -->|"Consistent Hash(Partition Key)"| Part2["Physical Partition 2 (Leader + 2 AZ Followers)"]
    Part1 -->|"Storage Quorum (2 of 3 AZs)"| StorageSSD["3-AZ SSD Storage Nodes"]
    Part1 -.->|"Async Replication"| GSI["Global Secondary Index (GSI)"]
    Part1 -.->|"Change Events (24h)"| Streams["DynamoDB Streams -> Lambda"]
    Part1 -.->|"Continuous 35-Day Logs"| PITR["Point-in-Time Recovery (PITR) & Backups"]
    Part1 -.->|"Background Expiry (0 WCU)"| TTL["TTL Sweeper (Deletes Expired Epoch Items)"]
```

### Core Architectural Mechanics
1. **Primary Keys (`Partition Key` vs. `Partition Key + Sort Key`)**:
   - **Simple Primary Key (`HASH` only)**: e.g., `cloudraiser-iot` uses `No` (`String`). Every item's `No` must be unique; `GetItem` directly resolves `No`.
   - **Composite Primary Key (`HASH` + `RANGE`)**: e.g., `FeedbackTable` uses Partition Key `id` (`String`) + Sort Key `message` (`String`). Multiple items can share the same `id` provided their `message` differs; items sharing `id` are stored physically sorted by `message` enabling fast range `Query` operations (`begins_with`, `between`).
2. **Physical Partition Limits & Hot Partitions (`District M2 B03` / `State M1 S1-03`)**:
   - Regardless of total table capacity, a **single physical partition** maxes out at **1,000 Write Capacity Units (WCU)** (1 KB/write) and **3,000 Read Capacity Units (RCU)** (4 KB/strongly consistent read).
   - **Hot Partition Problem**: If 90% of writes target `PartitionKey="GLOBAL"` or `date="2026-12-27"`, all traffic funnels into one 1,000-WCU partition and triggers `ProvisionedThroughputExceededException` even if your table is On-Demand or provisioned for 50,000 WCUs!
   - **Fix**: Choose high-cardinality keys (`user_id`, `device_uuid`, `order_id`), apply **write sharding** (`2026-12-27#<shard_0_to_9>`), batch writes (`BatchWriteItem` up to 25 items / 16 MB), and use **On-Demand (`PAY_PER_REQUEST`)** + Adaptive Capacity.
3. **Capacity Modes (`PAY_PER_REQUEST` vs. `PROVISIONED`)**:
   - **On-Demand (`PAY_PER_REQUEST`)**: Instant scaling up to double previous peak traffic with zero capacity planning (`WSC2024 Day 1 E1` / `Day 2` recommended for spiky workloads).
   - **Provisioned (`PROVISIONED` + Application Auto Scaling)**: Specify explicit `RCU`/`WCU` (cheaper by ~50–70% for smooth, predictable 24/7 steady traffic).
4. **Secondary Indexes (`GSI` vs. `LSI`)**:
   - **LSI (Local Secondary Index)**: Same Partition Key, alternate Sort Key; **must be created at table creation time**; shares table RCUs/WCUs; 10 GB per partition key limit.
   - **GSI (Global Secondary Index)**: Different Partition Key and Sort Key; **can be added/deleted anytime**; has its own throughput/On-Demand scaling; updated **asynchronously** (note: **if a GSI throttles on writes, it back-pressures and throttles writes on the base table!**).
5. **DynamoDB Gateway Endpoint**: A route-table prefix entry (`pl-...`) inside your VPC routing `dynamodb.us-east-1.amazonaws.com` directly over the AWS private network—no NAT Gateway charges, no Internet Gateway required, and mandatory for private-subnet Lambda/ECS tasks without NAT!

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - Competition roles: **`LabRole`** (IndiaSkills) or **`HengHaTeamRole`** / `game-lambda-role` / `game-ecs-role` (`WSC2024 Day 1 & Day 2`).
- **Default Region**: **`us-east-1` (`N. Virginia`)**.
- **Required IAM Permissions**:
  - Table admin: `dynamodb:CreateTable`, `dynamodb:UpdateTable`, `dynamodb:DescribeTable`, `dynamodb:UpdateTimeToLive`, `dynamodb:DescribeTimeToLive`, `dynamodb:UpdateContinuousBackups`, `dynamodb:DescribeContinuousBackups`, `dynamodb:CreateBackup`, `dynamodb:TagResource`, `dynamodb:DeleteTable`.
  - Data plane (app/Lambda roles): `dynamodb:PutItem`, `dynamodb:GetItem`, `dynamodb:UpdateItem`, `dynamodb:DeleteItem`, `dynamodb:BatchWriteItem`, `dynamodb:Query`, `dynamodb:Scan`.
  - Gateway Endpoint setup: `ec2:CreateVpcEndpoint`, `ec2:DescribeRouteTables`.
- **Dependent Resources**:
  - For private VPC access: An existing VPC and Private Route Table ID (`$PRIV_RT_ID`) to attach the **DynamoDB Gateway Endpoint**.
- **Local CLI Tools**: AWS CLI v2 (`aws --version`), `jq`, Python 3 + `boto3` (for TTL epoch tests & `BatchWriteItem`).

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Hardened DynamoDB Table (`FeedbackTable` / `cloudraiser-iot`)
1. Sign in to the AWS Console and confirm the top-right Region is **`US East (N. Virginia) us-east-1`**.
2. In the top Console Search bar, type **`DynamoDB`** and select **DynamoDB**.
3. In the left navigation pane, click **Tables** -> **Create table**.
4. Configure **Table details**:
   - **Table name**:
     - For `WSC2024 Day 1`: **`FeedbackTable`**
     - For `WSC2024 Day 2`: **`cloudraiser-iot`**
   - **Partition key**:
     - For `FeedbackTable`: **`id`** (Data type: **`String`**).
     - For `cloudraiser-iot`: **`No`** (Data type: **`String`**).
   - **Sort key (Optional)**:
     - For `FeedbackTable`: **`message`** (Data type: **`String`**). *(Why: Allows multiple distinct messages per `id` and range queries).*
     - For `cloudraiser-iot`: Leave blank (Partition Key `No` uniquely identifies each sensor/patient row).
5. Under **Table settings**, select **Customize settings** *(Why: Default settings leave Deletion Protection OFF and may pick non-optimal billing/encryption defaults)*:
   - **Table class**: **DynamoDB Standard** (choose *Standard-IA* only when storage exceeds ~50% of total DynamoDB bill).
   - **Capacity mode**: Select **On-demand** (`PAY_PER_REQUEST`) *(Why: Absorbs 2-minute ingestion bursts and scoring traffic spikes with zero throttling; explicitly sets Capacity Mode for `WSC2024 E1`)* — or **Provisioned** with Auto Scaling for steady predictable loads.
   - **Encryption at rest**: Select **Owned by Amazon DynamoDB** (zero cost, SSE enabled!) OR **Stored in your account, managed by AWS (`aws/dynamodb` or CMK)** *(Satisfies `WSC2024 C1/C2` encryption check)*.
   - **Deletion protection**: Check **Turn on deletion protection** *(Mandatory for `WSC2024 Day 1 B1/C1/D1` and `Day 2 C2`)*.
6. Under **Tags**, click **Add new tag**:
   - Key: `env`, Value: `day1` (or `day2` / `prod`)
   - Key: `owner`, Value: `cloud-team`
   *(Mandatory for `WSC2024 Day 1 B1` DynamoDB tagging mark!)*
7. Click **Create table** and wait ~15 seconds until **Status = Active**.

### Part B: Enable TTL (`48h = 172800s` for `cloudraiser-iot`), PITR Backups & Streams
1. Open the newly created table (`cloudraiser-iot` or `FeedbackTable`).
2. **Enable Point-in-Time Recovery (PITR) & Backups** (`WSC2024 Day 1 D1` = `1.00` mark):
   - Click the **Backups** tab -> **Point-in-time recovery (PITR)** -> **Edit** -> check **Turn on point-in-time recovery** -> **Save changes**.
   - Also click **Create backup** under **On-demand backups** for an explicit point-in-time snapshot before major releases.
3. **Enable Time to Live (TTL)** (`WSC2024 Day 2 E2` = `0.50` mark):
   - Click the **Additional settings** tab -> scroll to **Time to Live (TTL)** -> click **Turn on**.
   - **TTL attribute name**: Type **`ttl`** (or `expires_at` — **must match the exact epoch-second Number attribute written by your Lambda/Flink app**, i.e., `int(time.time()) + 172800` for **48 hours**).
   - Click **Turn on TTL**.
4. **Create DynamoDB VPC Gateway Endpoint** (`WSC2024 Day 2 B2` = `0.50` mark + private VPC connectivity):
   - Search **`VPC`** -> **Endpoints** -> **Create endpoint**.
   - **Type**: **AWS services** -> search **`dynamodb`** -> select **`com.amazonaws.us-east-1.dynamodb`** (Type = **Gateway**).
   - **VPC**: Select target VPC -> **Route tables**: Select all **Private Route Tables** used by Lambda/ECS/EC2 -> **Policy**: Full access (or restrict to specific table ARNs) -> **Create endpoint**.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Set Context Variables (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export DAY1_TABLE="FeedbackTable"
export DAY2_TABLE="cloudraiser-iot"
export VPC_ID="<VPC_ID>"
export PRIV_RT_ID="<PRIVATE_ROUTE_TABLE_ID>"

aws sts get-caller-identity --region $AWS_REGION
```

### Step 2: Create `FeedbackTable` (`WSC2024 Day 1`) & `cloudraiser-iot` (`WSC2024 Day 2`)
```bash
# A. WSC2024 Day 1: FeedbackTable (PK: id [S], SK: message [S])
aws dynamodb create-table \
  --table-name $DAY1_TABLE \
  --attribute-definitions \
    AttributeName=id,AttributeType=S \
    AttributeName=message,AttributeType=S \
  --key-schema \
    AttributeName=id,KeyType=HASH \
    AttributeName=message,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --sse-specification Enabled=true \
  --deletion-protection-enabled \
  --tags Key=env,Value=day1 Key=owner,Value=unicorntech \
  --region $AWS_REGION

# B. WSC2024 Day 2: cloudraiser-iot (PK: No [S])
aws dynamodb create-table \
  --table-name $DAY2_TABLE \
  --attribute-definitions AttributeName=No,AttributeType=S \
  --key-schema AttributeName=No,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --sse-specification Enabled=true \
  --deletion-protection-enabled \
  --tags Key=env,Value=day2 Key=owner,Value=healthcare-iot \
  --region $AWS_REGION

aws dynamodb wait table-exists --table-name $DAY2_TABLE --region $AWS_REGION
```
- **Parameters**:
  - `--attribute-definitions`: Declare **only** key attributes (`HASH`, `RANGE`, or index keys)—DynamoDB is schemaless for non-key attributes (`Systolic`, `Diastolic`, `Score`, `ttl`).
  - `--billing-mode PAY_PER_REQUEST`: Enables serverless On-Demand scaling (use `--billing-mode PROVISIONED --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5` for fixed capacity).
  - `--sse-specification Enabled=true`: Enables AWS-managed KMS (`aws/dynamodb`) encryption at rest (add `--sse-type KMS --kms-master-key-id <KMS_KEY_ARN>` for a CMK).
  - `--deletion-protection-enabled`: Protects against accidental deletion.
- **Expected output snippet**:
  ```json
  {
      "TableDescription": {
          "TableName": "cloudraiser-iot",
          "TableStatus": "CREATING",
          "BillingModeSummary": {
              "BillingMode": "PAY_PER_REQUEST"
          },
          "DeletionProtectionEnabled": true,
          "TableArn": "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/cloudraiser-iot"
      }
  }
  ```

### Step 3: Capture Table ARN, Enable TTL (`48h = 172800s`), Enable PITR & On-Demand Backup
```bash
TABLE_ARN=$(aws dynamodb describe-table \
  --table-name $DAY2_TABLE \
  --query 'Table.TableArn' --output text --region $AWS_REGION)
echo "Captured TABLE_ARN=$TABLE_ARN"

# Enable TTL on attribute 'ttl' (records store Unix epoch seconds = now + 172800 for 48 hours!)
aws dynamodb update-time-to-live \
  --table-name $DAY2_TABLE \
  --time-to-live-specification "Enabled=true,AttributeName=ttl" \
  --region $AWS_REGION

# Enable Continuous Backups (Point-in-Time Recovery = 35-day second-level restore)
aws dynamodb update-continuous-backups \
  --table-name $DAY2_TABLE \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true \
  --region $AWS_REGION

# Create explicit On-Demand Backup snapshot
BACKUP_ARN=$(aws dynamodb create-backup \
  --table-name $DAY2_TABLE \
  --backup-name "${DAY2_TABLE}-initial-backup" \
  --query 'BackupDetails.BackupArn' --output text --region $AWS_REGION)
echo "Captured BACKUP_ARN=$BACKUP_ARN"
```
- **Expected output snippet (`update-time-to-live`)**:
  ```json
  {
      "TimeToLiveSpecification": {
          "Enabled": true,
          "AttributeName": "ttl"
      }
  }
  ```

### Step 4: Deploy DynamoDB VPC Gateway Endpoint (`B2` Mark + Private VPC Access)
```bash
VPCE_ID=$(aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_ID \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.dynamodb \
  --route-table-ids $PRIV_RT_ID \
  --tag-specifications "ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=dynamodb-gw-endpoint}]" \
  --query 'VpcEndpoint.VpcEndpointId' --output text --region $AWS_REGION)
echo "Captured VPCE_ID=$VPCE_ID"
```
- **Parameters**: `--vpc-endpoint-type Gateway` automatically injects an AWS managed prefix-list route (`pl-... -> vpce-...`) into `$PRIV_RT_ID` at **$0/hr**.

### Step 5: Write, Query, BatchWrite, Modify Capacity & Enable DynamoDB Streams
```bash
# Write a test item with 48-hour TTL (172800 seconds from current Unix epoch)
EXPIRY_EPOCH=$(( $(date +%s) + 172800 ))

aws dynamodb put-item \
  --table-name $DAY2_TABLE \
  --item "{
    \"No\": {\"S\": \"bp-patient-001\"},
    \"Systolic\": {\"S\": \"148\"},
    \"Diastolic\": {\"S\": \"96\"},
    \"Score\": {\"S\": \"3.42\"},
    \"ttl\": {\"N\": \"${EXPIRY_EPOCH}\"}
  }" --region $AWS_REGION

# Read exact item by Partition Key (strongly consistent read)
aws dynamodb get-item \
  --table-name $DAY2_TABLE \
  --key '{"No": {"S": "bp-patient-001"}}' \
  --consistent-read --region $AWS_REGION

# Enable DynamoDB Streams (NEW_AND_OLD_IMAGES) for event-driven Lambda triggers
aws dynamodb update-table \
  --table-name $DAY2_TABLE \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES \
  --region $AWS_REGION

# Switch between On-Demand and Provisioned (24h cooldown applies after switching to Provisioned)
aws dynamodb update-table \
  --table-name $DAY2_TABLE \
  --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=10,WriteCapacityUnits=10 \
  --region $AWS_REGION
```

### Step 6: Cleanup (Safe Dependency Order)
```bash
# 1. Disable Deletion Protection (required before delete-table!)
aws dynamodb update-table \
  --table-name $DAY2_TABLE \
  --no-deletion-protection-enabled \
  --region $AWS_REGION

# 2. Delete Table & On-Demand Backups
aws dynamodb delete-table --table-name $DAY2_TABLE --region $AWS_REGION
aws dynamodb wait table-not-exists --table-name $DAY2_TABLE --region $AWS_REGION
aws dynamodb delete-backup --backup-arn "$BACKUP_ARN" --region $AWS_REGION

# 3. Delete VPC Gateway Endpoint (only if no other tables in VPC use it)
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Amazon DynamoDB is a 100% serverless, continuously AWS-managed control-plane and data-plane service.** Unlike RDS or Redshift, **there is NO instance `Start`, `Stop`, or `Reboot` operation** in DynamoDB—storage and request routers stay continuously available across 3 AZs, and On-Demand tables cost `$0` for compute when idle (you pay only for stored GB-months and actual reads/writes).

### Resource States & Feature Toggles
1. **Table Lifecycle (`CREATING` -> `ACTIVE` -> `UPDATING` -> `ARCHIVING` -> `DELETING`)**:
   - `CREATING` lasts ~10–30 seconds.
   - `UPDATING` occurs briefly during capacity mode switches, KMS key updates, or GSI backfills (reads/writes continue uninterrupted during `UPDATING`!).
2. **Feature Enable / Disable Controls**:
   - **TTL**: Enable/disable via `update-time-to-live` (`ENABLING` -> `ENABLED` / `DISABLING` -> `DISABLED`).
   - **PITR**: Enable/disable via `update-continuous-backups`. Disabling PITR deletes the continuous 35-day restore history immediately.
   - **Streams**: Enable (`StreamEnabled=true`) or disable (`StreamEnabled=false`). Disabling preserves existing 24-hour shards until they age out, then stops emitting new records.
   - **Deletion Protection**: Toggle `--deletion-protection-enabled` / `--no-deletion-protection-enabled` dynamically without downtime.
3. **Delete**: Blocked whenever `DeletionProtectionEnabled = true` (`ValidationException: Resource cannot be deleted as it is currently protected against deletion`).

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    APIGW["API Gateway + WAF + X-Ray"] -->|"AWS_PROXY"| Lambda1["Single Ingestion Lambda (Data-Ingestion-VPC)"]
    Lambda1 -->|"HTTPS via DynamoDB Gateway Endpoint"| DDB1["DynamoDB FeedbackTable"]
    DDB1 -->|"Scan / Query via Gateway Endpoint"| ProcApp["DataProcessingAPP (Data-Processing-VPC)"]

    KDS["Kinesis Data Stream (1 Shard KMS)"] --> KDA["Kinesis Data Analytics (Random Cut Forest)"]
    KDA -->|"Output Lambda (ttl = now + 172800)"| DDB2["DynamoDB cloudraiser-iot"]
    DDB2 -->|"GetItem / Scan via Gateway Endpoint"| ECS["ECS Fargate (stub1.zip >= 2 tasks)"]
    DDB2 -->|"DynamoDB Streams"| AlertLambda["Notification / Audit Lambda"]
```

### Integration 1: VPC-Bound AWS Lambda / ECS Fargate -> DynamoDB via Gateway Endpoint (`WSC2024 Day 1 & Day 2`)
- **Source & Destination**: Single Lambda in `Data-Ingestion-VPC` -> `FeedbackTable` (`Day 1`); ECS Fargate (`stub1.zip`) in Private Subnets -> `cloudraiser-iot` (`Day 2`).
- **Purpose**: Perform low-latency read/write operations from Private Subnets over the AWS private network without NAT Gateway fees or public internet hops.
- **Prerequisites**: Private Route Table attached to **DynamoDB VPC Gateway Endpoint (`com.amazonaws.us-east-1.dynamodb`)**.
- **IAM Permissions**: Execution role (`game-lambda-role` / `game-ecs-role`) needs scoped `dynamodb:PutItem`, `dynamodb:GetItem`, `dynamodb:Query`, `dynamodb:Scan` on exact table ARN (plus `kms:Decrypt`/`kms:GenerateDataKey` if using a CMK).
- **Network Connectivity & Ports**: Outbound HTTPS TCP `443` in `$APP_SG_ID` allowing destination prefix list `pl-...` (or `0.0.0.0/0` outbound `443`—never inbound!).
- **Security Configuration**: Attach a **VPC Endpoint Policy** restricting endpoint usage strictly to your AWS Account / specific table ARNs so compromised apps inside the VPC cannot exfiltrate data to an attacker's external DynamoDB table!
- **CLI Commands (Least-Privilege Endpoint Policy + Test)**:
  ```bash
  aws ec2 modify-vpc-endpoint \
    --vpc-endpoint-id $VPCE_ID \
    --policy-document '{
      "Version": "2012-10-17",
      "Statement": [{
        "Sid": "AllowOnlyAccountTables",
        "Effect": "Allow",
        "Principal": "*",
        "Action": ["dynamodb:PutItem","dynamodb:GetItem","dynamodb:Query","dynamodb:Scan","dynamodb:BatchWriteItem","dynamodb:UpdateItem"],
        "Resource": "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/*"
      }]
    }' --region $AWS_REGION
  ```
- **Troubleshooting**: If a Lambda attached to a VPC times out calling `dynamodb.put_item()`, 99% of the time the DynamoDB Gateway Endpoint was attached to the **wrong route table** (e.g., Main RT instead of the Private Subnet's custom RT) or outbound `443` is blocked by an SG/NACL.

### Integration 2: Kinesis Data Analytics -> Lambda -> DynamoDB `cloudraiser-iot` with 48h TTL (`WSC2024 Day 2`)
- **Source & Destination**: Kinesis Data Analytics (`RANDOM_CUT_FOREST`) -> AWS Lambda -> DynamoDB (`cloudraiser-iot`).
- **Purpose**: Persist real-time blood pressure anomaly scores and automatically expire records older than **48 hours (`172800` seconds)** via DynamoDB TTL.
- **Python Lambda Write Snippet (TTL + Strings)**:
  ```python
  import os, time, boto3
  table = boto3.resource("dynamodb", region_name="us-east-1").Table("cloudraiser-iot")

  def write_bp_record(no_id: str, systolic: str, diastolic: str, score: str):
      ttl_epoch = int(time.time()) + 172800  # Exact 48 hours in Unix epoch SECONDS
      table.put_item(Item={
          "No": str(no_id),
          "Systolic": str(systolic),
          "Diastolic": str(diastolic),
          "Score": str(score),
          "ttl": ttl_epoch  # Must be Number (N), NOT String (S), and in SECONDS!
      })
  ```
- **Testing & Troubleshooting**: Inspect an item via `aws dynamodb get-item --table-name cloudraiser-iot --key '{"No":{"S":"..."}}'`; confirm `"ttl": {"N": "17..."}` has exact **10 digits (seconds)**, NOT 13 digits (milliseconds)!

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - **AWS Owned Key (`DEFAULT`)**: Free (`$0`), rotates automatically, transparently encrypts table, GSIs, LSIs, Streams, and Backups.
  - **AWS Managed Key (`aws/dynamodb`)** or **Customer-Managed KMS Key (`CMK`)**: Allows CloudTrail auditing of KMS `Decrypt`/`GenerateDataKey` calls, custom Key Policies, and automatic annual rotation (`cmk` incurs $1/month + KMS API call costs beyond free tier).
- **Encryption in Transit**: All DynamoDB API endpoints enforce **HTTPS (TLS 1.2+)**; plain HTTP is not supported.
- **IAM & Resource-Based Policies**:
  - Scope IAM permissions strictly to specific table ARNs (`arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/FeedbackTable` and `/index/*`).
  - Use **Fine-Grained Access Control** via IAM condition key `dynamodb:LeadingKeys` so tenants/users can access only items matching their Partition Key (`${aws:userid}`).
  - Add **DynamoDB Resource-Based Policies** (supported directly on tables & streams) + **VPC Endpoint Policies** (`aws:SourceVpce`) to block external cross-account exfiltration.
- **Public Access Prevention**: DynamoDB has no public S3-style URLs or VPC IP sockets; access requires valid IAM SigV4 credentials over TLS. Never embed static IAM `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` inside application code; always use IAM Execution Roles.

### Security Checklist
- **[Mandatory]** Enable Encryption at Rest (`SSEDescription.Status = ENABLED`) on every table (`WSC2024 C1`).
- **[Mandatory]** Enable **Deletion Protection** (`DeletionProtectionEnabled = true`) (`WSC2024 B1/C1/D1/C2`).
- **[Mandatory]** Deploy a **DynamoDB VPC Gateway Endpoint** with a scoped Endpoint Policy (`WSC2024 Day 2 B2`).
- **[Mandatory]** Grant least-privilege table-scoped IAM roles (`game-lambda-role`, `game-ecs-role`) instead of `AmazonDynamoDBFullAccess` (`*`) in production.
- **[Competition-Specific]** Enable **PITR / Backups** (`WSC2024 Day 1 D1`), set **Billing Mode** explicitly (`E1`), **Tag** the table (`B1`), and enable **TTL (`172800`s)** on `cloudraiser-iot` (`E2`).
- **[Recommended]** Use a Customer-Managed KMS Key (`CMK`) when regulatory auditing (`CloudTrail` `kms:Decrypt`) or key-revocation control is required.
- **[Optional]** Enable **DynamoDB Streams** with KMS encryption or **CloudTrail Data Events** (`WriteOnly` / `All`) for sensitive row-level DML auditing.

---

## 9. Monitoring

- **Key CloudWatch Metrics (`AWS/DynamoDB` Namespace)**:
  - `ConsumedReadCapacityUnits` & `ConsumedWriteCapacityUnits`: Compare against provisioned limits or forecast On-Demand spend.
  - `ThrottledRequests` / `ReadThrottleEvents` / `WriteThrottleEvents`: **Must stay `0`**. Any spike indicates either insufficient Provisioned capacity OR a **Hot Partition** exceeding 1,000 WCU / 3,000 RCU.
  - `SuccessfulRequestLatency`: Track `GetItem` / `PutItem` / `Query` latency (target `< 10 ms`; sudden spikes often point to huge item sizes `> 100 KB` or network issues).
  - `TimeToLiveDeletedItemCount`: Confirms DynamoDB TTL background sweeper is actively purging expired 48-hour records!
  - `UserErrors` (4xx client bugs like `ValidationException` / `ConditionalCheckFailedException`) & `SystemErrors` (5xx AWS errors).
- **CloudWatch Contributor Insights for DynamoDB**:
  - Enable via `aws dynamodb update-contributor-insights` to instantly identify **which exact Partition Key values** are generating the most traffic or throttling events during a Hot Partition incident (`District M2 B03`)!
- **CloudWatch Alarms + SNS CLI Example**:
  ```bash
  TOPIC_ARN=$(aws sns create-topic --name dynamodb-alerts --region $AWS_REGION --query 'TopicArn' --output text)

  aws cloudwatch put-metric-alarm \
    --alarm-name "${DAY2_TABLE}-write-throttles" \
    --namespace AWS/DynamoDB --metric-name WriteThrottleEvents \
    --dimensions Name=TableName,Value=$DAY2_TABLE \
    --statistic Sum --period 60 --evaluation-periods 2 \
    --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION
  ```
- **AWS CloudTrail**: Audits control-plane changes (`CreateTable`, `UpdateTable`, `DeleteTable`, `UpdateTimeToLive`, `UpdateContinuousBackups`, `CreateBackup`) automatically; optionally enable **Data Events** to log individual `PutItem`/`GetItem`/`DeleteItem` API calls.

---

## 10. Verification

### 1. Console Verification
- **DynamoDB -> Tables -> `FeedbackTable` / `cloudraiser-iot`**:
  - **Overview**: `Status = Active`, `Deletion protection = On`, `Capacity mode = On-demand` (or Provisioned + Auto Scaling).
  - **Additional settings**: `Time to Live (TTL) = Enabled` on `ttl` (for `cloudraiser-iot`), `Encryption = Enabled`.
  - **Backups**: `Point-in-time recovery (PITR) = Enabled`.
  - **Tags**: `env`, `owner` populated.

### 2. CLI Verification Commands
```bash
# Verify table status, key schema, SSE, Deletion Protection, Billing Mode, and Tags
aws dynamodb describe-table \
  --table-name $DAY2_TABLE \
  --query 'Table.{Status:TableStatus,Keys:KeySchema,Billing:BillingModeSummary.BillingMode,DelProt:DeletionProtectionEnabled,SSE:SSEDescription.Status}' \
  --output json --region $AWS_REGION

# Verify TTL status
aws dynamodb describe-time-to-live --table-name $DAY2_TABLE --region $AWS_REGION

# Verify PITR Continuous Backups
aws dynamodb describe-continuous-backups --table-name $DAY2_TABLE --region $AWS_REGION

# Verify Tags
aws dynamodb list-tags-of-resource --resource-arn "$TABLE_ARN" --region $AWS_REGION
```
- **Expected Output**:
  - `TableStatus: "ACTIVE"`, `DeletionProtectionEnabled: true`, `SSE.Status: "ENABLED"`, `BillingMode: "PAY_PER_REQUEST"`.
  - `TimeToLiveStatus: "ENABLED"`, `AttributeName: "ttl"`.
  - `PointInTimeRecoveryStatus: "ENABLED"`.
- **Failure Indicators**:
  - `DeletionProtectionEnabled: false` -> fails `WSC2024 C1/C2`.
  - `TimeToLiveStatus: "DISABLED"` on `cloudraiser-iot` -> fails `WSC2024 E2`.
  - `PointInTimeRecoveryStatus: "DISABLED"` -> fails `WSC2024 D1` backup check if no backups exist.

---

## 11. Troubleshooting

### Case 1: Hot Partition Throttling (`ProvisionedThroughputExceededException` on On-Demand Table)
- **Symptom**: Write requests fail with `ProvisionedThroughputExceededException` even though the table uses `PAY_PER_REQUEST` (On-Demand) or has huge unused total WCUs.
- **Diagnosis**: All writes target a single hot Partition Key (e.g., `id="SYSTEM"` or `date="2026-12-27"`), saturating the single physical partition limit of **1,000 WCUs/sec** (`District M2 B03` / `State M1 S1-03`).
- **Diagnostic Commands**:
  ```bash
  aws dynamodb update-contributor-insights --table-name $DAY1_TABLE --contributor-insights-action ENABLE --region us-east-1
  aws cloudwatch get-metric-statistics --namespace AWS/DynamoDB --metric-name WriteThrottleEvents \
    --dimensions Name=TableName,Value=$DAY1_TABLE \
    --start-time "$(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 60 --statistics Sum --region us-east-1
  ```
- **Root Cause**: Low-cardinality Partition Key funnels concurrent writes into one partition; additionally, a GSI with low-cardinality PK can throttle back onto the base table.
- **Fix**: Redesign Partition Key to high cardinality (`uuid` or composite key with random shard suffix `0..9`), coalesce writes with `BatchWriteItem` (max 25 items/call) + exponential backoff with jitter, and ensure GSIs also have high-cardinality Partition Keys.
- **Verification**: Contributor Insights shows balanced distribution across top keys; `WriteThrottleEvents` drops to `0`.

### Case 2: VPC-Bound Lambda Times Out Calling DynamoDB (`ConnectTimeoutError` / `EndpointConnectionError`)
- **Symptom**: Lambda function inside `Data-Ingestion-VPC` times out at 3s/10s when executing `table.put_item(...)` to `FeedbackTable`.
- **Diagnosis**: Lambdas attached to VPC subnets receive **no public IP** and cannot reach `dynamodb.us-east-1.amazonaws.com` over the public internet unless a NAT Gateway or **DynamoDB VPC Gateway Endpoint** is attached to the Lambda subnet's Route Table.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" "Name=service-name,Values=com.amazonaws.us-east-1.dynamodb" --region us-east-1
  aws ec2 describe-route-tables --route-table-ids $PRIV_RT_ID --query 'RouteTables[0].Routes' --region us-east-1
  ```
- **Root Cause**: Missing DynamoDB Gateway Endpoint, or endpoint was associated with the wrong Route Table ID, or Lambda SG lacks outbound `TCP 443` permission.
- **Fix**: Create/modify the DynamoDB Gateway Endpoint and attach it to the exact Route Tables associated with Lambda's subnets; confirm Lambda SG allows outbound TCP `443`.
- **Verification**: Lambda writes to `FeedbackTable` in `< 20 ms` with zero NAT Gateway traffic.

### Case 3: DynamoDB TTL Items Older Than 48 Hours Never Expire (`cloudraiser-iot`)
- **Symptom**: Items written more than 72 hours ago remain in `cloudraiser-iot` despite `TimeToLiveStatus = ENABLED`.
- **Diagnosis**: DynamoDB TTL silently ignores attributes that are NOT **Number (`N`)** data type, are formatted in **milliseconds (13 digits)** instead of **seconds (10 digits)**, or are expired more than 5 years in the past.
- **Diagnostic Commands**:
  ```bash
  aws dynamodb describe-time-to-live --table-name cloudraiser-iot --region us-east-1
  aws dynamodb scan --table-name cloudraiser-iot --max-items 3 --region us-east-1
  ```
- **Root Cause**: Application stored `"ttl": {"S": "1735300000"}` (String instead of Number) or used `int(time.time() * 1000)` (milliseconds = year 56,000+!).
- **Fix**: Update code to store `ttl` strictly as an integer Number in Unix epoch **seconds**: `int(time.time()) + 172800` (48 hours = `172800` seconds). Note also AWS deletes expired items asynchronously within ~48 hours after expiry—filter `ttl > now` in queries if immediate precision is needed.
- **Verification**: `TimeToLiveDeletedItemCount` metric increments in CloudWatch once items pass their epoch timestamp.

### Case 4: `AccessDeniedException` on Encrypted Table With Customer-Managed KMS Key
- **Symptom**: ECS Fargate or Lambda role has `dynamodb:*` permissions yet fails with `AccessDeniedException: User is not authorized to perform: kms:GenerateDataKey`.
- **Diagnosis**: Table uses a CMK (`SSEType = KMS`) whose Key Policy or IAM Role lacks `kms:Decrypt` and `kms:GenerateDataKey`.
- **Diagnostic Commands**:
  ```bash
  aws dynamodb describe-table --table-name $DAY1_TABLE --query 'Table.SSEDescription' --region us-east-1
  ```
- **Root Cause**: IAM Role grants DynamoDB actions but omits KMS key permissions (or CMK Key Policy omits the role).
- **Fix**: Grant the execution role `kms:Decrypt`, `kms:GenerateDataKey`, and `kms:DescribeKey` scoped to the table's CMK ARN (via `kms:ViaService = dynamodb.us-east-1.amazonaws.com`).
- **Verification**: `aws dynamodb put-item` succeeds using the role.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
1. **Read/Write Operations**:
   - **On-Demand (`PAY_PER_REQUEST`)**: ~$1.25 per 1M Write Request Units (WRU, 1 KB) and ~$0.25 per 1M Read Request Units (RRU, 4 KB strongly consistent / 8 KB eventually consistent). Zero cost when idle!
   - **Provisioned**: ~$0.00065/hr per WCU and ~$0.00013/hr per RCU (over 50% cheaper when sustained utilization exceeds ~40–50%).
2. **Storage**: `$0.25/GB-month` (Standard) or `$0.10/GB-month` (Standard-IA, optimal when storage dominates >50% of bill).
3. **PITR & Backups**: PITR bills `$0.20/GB-month` of table size; On-Demand backups bill `$0.10/GB-month`.
4. **Cost Traps**:
   - **Unbounded `Scan` loops**: Polling a 10 GB table via `Scan` every 5 seconds burns billions of RCUs—replace `Scan` with `Query` or DynamoDB Streams!
   - **Large items without compression / S3 offloading**: Writing 200 KB JSON blobs per update costs **200 WRUs per write** instead of 1 WRU—compress payloads or store blobs in S3.
   - **Forgotten DAX clusters**: Leaving an Amazon DAX node cluster running bills hourly EC2-like rates even when the DynamoDB table is idle.

### Safe Cleanup Order
1. Disable Deletion Protection (`aws dynamodb update-table --table-name <NAME> --no-deletion-protection-enabled`).
2. Delete Table (`aws dynamodb delete-table --table-name <NAME>`).
3. Delete On-Demand Backups (`aws dynamodb delete-backup --backup-arn <ARN>`) and DynamoDB Contributor Insights if enabled.
4. Remove DynamoDB VPC Gateway Endpoint (`delete-vpc-endpoints`) if tearing down the VPC.

---

## 13. Competition Quick Notes

- **Region**: **`us-east-1`** strictly.
- **WSC2024 Day 1 (`FeedbackTable`) Checklist**:
  - Table Name: **`FeedbackTable`** | Partition Key: **`id` (`S`)** | Sort Key: **`message` (`S`)**.
  - Must check: **SSE Encryption (`C1` 1.00)**, **Deletion Protection (`B1/C1/D1` 2.00 total!)**, **Backup/PITR (`D1` 1.00)**, **Tags (`B1` 0.50)**, **Capacity Mode (`E1` 0.50)**, **DynamoDB Gateway Endpoint**.
- **WSC2024 Day 2 (`cloudraiser-iot`) Checklist**:
  - Table Name: **`cloudraiser-iot`** | Partition Key: **`No` (`S`)** | Attributes: `Systolic`, `Diastolic`, `Score`.
  - **TTL ENABLED (`E2` 0.50 mark)**: **`48 hours` = `172800` seconds** stored as **Unix epoch seconds Number (`N`)**.
  - Must check: **Deletion Protection (`C2` 0.50)**, **SSE Encryption**, **DynamoDB VPC Gateway Endpoint (`B2` 0.50)**.
- **IndiaSkills 2025 (`District M2 B03` / `State M1 S1-03`)**:
  - Hot Partition Remediation = **High-cardinality Partition Key (composite / write-sharded) + `BatchWriteItem` + On-Demand (`PAY_PER_REQUEST`) + Adaptive Capacity monitoring**.
- **Rapid Verification One-Liner**:
  ```bash
  aws dynamodb describe-table --table-name cloudraiser-iot --region us-east-1 --query "Table.{Name:TableName,Status:TableStatus,Keys:KeySchema,DelProt:DeletionProtectionEnabled,SSE:SSEDescription.Status,Billing:BillingModeSummary.BillingMode}" && aws dynamodb describe-time-to-live --table-name cloudraiser-iot --region us-east-1
  ```

---

## 14. Official References

- Amazon DynamoDB Developer Guide: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html
- Choosing the Right DynamoDB Partition Key (Avoiding Hot Partitions): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html
- Expiring Items by Using DynamoDB Time to Live (TTL): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
- DynamoDB Encryption at Rest & Security Best Practices: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html
- DynamoDB Gateway VPC Endpoints: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html
- AWS CLI v2 `dynamodb` Command Reference: https://docs.aws.amazon.com/cli/latest/reference/dynamodb/index.html
