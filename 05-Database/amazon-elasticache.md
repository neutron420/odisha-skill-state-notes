# Amazon ElastiCache

## 1. Introduction

**Amazon ElastiCache** is a fully managed, in-memory key-value data store and caching service offering sub-millisecond read/write latency using **Valkey**, **Redis OSS**, or **Memcached**. By keeping hot application data, session state, leaderboards, and repeated database query results in server RAM instead of hitting disk-backed relational databases ([Amazon RDS](./amazon-rds.md) / [Amazon Aurora](./amazon-aurora.md)) on every page load, ElastiCache slashes p99 API latency and shields origin databases from read exhaustion.

### Purpose & Real-World Examples
- **Stateless Horizontal Scaling via Externalized Sessions (`IndiaSkills 2025 District M2 B12` & `State M1 S1-12`)**: Legacy applications storing login sessions in local EC2 RAM or relying on **ALB Sticky Sessions** break during Auto Scaling scale-in, rolling ECS deployments, or AZ failovers (users get logged out and traffic becomes unbalanced). Storing session keys (`session:<token>`) in **ElastiCache for Valkey/Redis** lets an [Application Load Balancer](../02-Networking/application-load-balancer.md) stay **100% stateless** and distribute requests freely across any healthy target.
- **Database Look-Aside Caching**: Caching expensive `JOIN` queries (`product:1042`) with a 5-minute TTL reduces RDS CPU by 70–90% during flash traffic.
- **Real-Time Rate Limiting & Leaderboards**: Using atomic Redis counters (`INCR` + `EXPIRE`) for API throttling and `ZADD`/`ZRANGE` Sorted Sets for live competition/gaming scoreboards.

### Valkey vs. Redis OSS vs. Memcached

| Capability | **Valkey** (Recommended Default) | **Redis OSS** | **Memcached** |
|---|---|---|---|
| **Architecture & Threading** | Open-source Redis-compatible fork (Linux Foundation); multi-threaded I/O | Primarily single-threaded command engine with I/O threads | Multi-threaded across vCPUs (scales CPU vertically cleanly) |
| **Data Structures** | Strings, Hashes, Lists, Sets, Sorted Sets, Streams, Geospatial, Bitmaps | Identical rich data structures (`ZSET`, `HSET`, Lua, Pub/Sub) | Plain key-value Strings/Objects only (`1 MB` max value) |
| **Replication & Multi-AZ Failover** | **Yes** (Primary + Replicas + Automatic Multi-AZ Failover) | **Yes** (Primary + Replicas + Automatic Multi-AZ Failover) | **No** (no replication or failover; cache miss falls back to DB) |
| **Persistence & Backups** | **Yes** (RDB Snapshots + AOF) | **Yes** (RDB Snapshots + AOF) | **No** (pure volatile RAM) |
| **Encryption & Auth** | **TLS in transit + KMS at rest + AUTH Token / RBAC** | **TLS in transit + KMS at rest + AUTH Token / RBAC** | TLS in transit + SASL auth (no encryption at rest) |
| **Pricing Advantage** | **~20%–33% cheaper** than Redis OSS on AWS (Serverless & Node pricing) | Standard ElastiCache pricing | Standard ElastiCache pricing |

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Sub-millisecond (`< 1 ms`) read/write latency in VPC memory | Memory-bound capacity: hitting `maxmemory` evicts keys or throws `OOM` errors |
| Decouples session state from EC2/ECS instances (`District M2 B12` / `State M1 S1-12`) | **No Stop/Start**: Node-based ElastiCache clusters bill 24/7 until deleted (unlike RDS/Redshift) |
| Multi-AZ automatic failover promotes a replica with minimal disruption | **VPC-Only Access**: Cannot be exposed directly via public IP (must connect from inside VPC/Peering/TGW) |
| Full Valkey/Redis compatibility + KMS encryption at rest + TLS + RBAC/AUTH | Enabling TLS (`--transit-encryption-enabled`) and KMS at rest must be decided **at creation time** |

### When to Use vs. When NOT to Use
- **Use Amazon ElastiCache (Valkey / Redis OSS)** for stateless HTTP session stores (`B12`/`S1-12`), DB read caching (Cache-Aside), rate limiting, distributed locks, Pub/Sub, and sub-millisecond leaderboards.
- **Use Memcached** strictly for massive multi-threaded pure key-value object caching where zero persistence, zero failover, and horizontal shard scale-out simplicity matter.
- **Do NOT use Amazon ElastiCache** when:
  - You need a **durable system-of-record** surviving complete cluster loss or multi-GB querying -> use [Amazon DynamoDB](./amazon-dynamodb.md) (or DAX if caching DynamoDB specifically) or [Amazon RDS](./amazon-rds.md).
  - You run SQL analytical aggregations -> use [Amazon Redshift](./amazon-redshift.md).

---

## 2. Architecture

Amazon ElastiCache places cache nodes exclusively inside **Private Subnets** defined by a **Cache Subnet Group**, enforcing access via VPC Security Groups on TCP **`6379`** (Valkey / Redis OSS) or **`11211`** (Memcached).

```mermaid
flowchart TD
    Users["End Users (HTTPS)"] --> ALB["Application Load Balancer (Stickiness DISABLED - Stateless)"]
    ALB --> App1["ECS Fargate / EC2 App (AZ-1 Private Subnet)"]
    ALB --> App2["ECS Fargate / EC2 App (AZ-2 Private Subnet)"]
    App1 -->|"TCP 6379 (TLS + AUTH Token)"| PriEP["ElastiCache Primary Endpoint"]
    App2 -->|"TCP 6379 (TLS + AUTH Token)"| PriEP
    App1 -.->|"Read-Only Queries"| ReadEP["ElastiCache Reader Endpoint"]
    PriEP --> Primary["Primary Cache Node (AZ-1 Private Subnet)"]
    Primary -->|"Async Replication"| Replica1["Replica Node 1 (AZ-2 Multi-AZ Failover Target)"]
    ReadEP --> Replica1
    Primary -.->|"Optional Fallback on Cache Miss"| RDS["Amazon RDS / Aurora (Private DB Subnet)"]
    Primary -.->|"RDB Snapshots"| S3Snap["AWS-Managed Snapshot S3 Storage"]
```

### Cluster Mode Disabled (`CMD`) vs. Cluster Mode Enabled (`CME`)

| Topology | **Cluster Mode Disabled (`CMD`)** | **Cluster Mode Enabled (`CME`)** |
|---|---|---|
| **Shard Count** | **1 Shard** (`NodeGroup`) containing 1 Primary + 0–5 Read Replicas | **1 to 500 Shards** splitting **16,384 hash slots** across shards |
| **Scale Direction** | Vertical node resizing (`cache.t4g.micro` -> `cache.r7g.xlarge`) + Read Replicas | Horizontal write & RAM scaling (add/remove shards dynamically online!) |
| **Client Endpoints** | **Primary Endpoint** (writes) + **Reader Endpoint** (reads) | Single **Configuration Endpoint** (`clustercfg...`); client must be cluster-aware (`-c` / `RedisCluster`) |
| **Multi-Key Ops (`MGET`, Lua)** | Works across all keys without restriction | Keys in a multi-key command must share the same hash slot (`{user123}:profile`, `{user123}:cart`) |
| **Best Use Case** | Session externalization, DB caching fitting `< ~50–400 GB` RAM | Massive write-heavy workloads or multi-terabyte in-memory datasets |

### Multi-AZ Failover Mechanics
- When `--multi-az-enabled` and `--automatic-failover-enabled` are active on a `CMD` or `CME` replication group, AWS distributes replicas across separate Availability Zones (`us-east-1a`, `us-east-1b`).
- If the Primary node fails (or AZ outage occurs), ElastiCache detects the failure, selects the replica with the least replication lag, promotes it to Primary, and updates the **Primary Endpoint DNS record** in ~15–60 seconds without requiring application endpoint reconfiguration.

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - Competition roles: **`LabRole`** (IndiaSkills) or **`HengHaTeamRole`** (WSC2024).
- **Default Region**: **`us-east-1` (`N. Virginia`)**.
- **Required IAM Permissions**:
  - ElastiCache admin: `elasticache:CreateCacheSubnetGroup`, `elasticache:CreateCacheParameterGroup`, `elasticache:CreateReplicationGroup`, `elasticache:ModifyReplicationGroup`, `elasticache:TestFailover`, `elasticache:CreateSnapshot`, `elasticache:DeleteReplicationGroup`, `elasticache:CreateUser`, `elasticache:CreateUserGroup`, `elasticache:AddTagsToResource`.
  - Supporting services: `ec2:DescribeSubnets`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `kms:DescribeKey`, `kms:CreateGrant`, `iam:CreateServiceLinkedRole` (`AWSServiceRoleForElastiCache`).
- **Dependent AWS Resources**:
  - VPC with **at least 2 Private Subnets in distinct Availability Zones** (`$PRIV_SUB_A`, `$PRIV_SUB_B`).
  - Cache Security Group (`$CACHE_SG_ID`) allowing TCP `6379` (Valkey/Redis) strictly from Application Security Groups (`$APP_SG_ID`)—never `0.0.0.0/0`.
- **Local CLI & Client Tools**: AWS CLI v2, `redis-cli` (compiled with TLS support `--tls`, or Valkey CLI `valkey-cli`) installed on a private EC2/SSM host or container inside the VPC for testing.

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Private ElastiCache Subnet Group
1. Confirm the top-right AWS Console Region displays **`US East (N. Virginia) us-east-1`**.
2. Search **`ElastiCache`** in the Console search bar and open **Amazon ElastiCache**.
3. In the left navigation menu, click **Subnet groups** -> **Create subnet group**:
   - **Name**: `prod-valkey-subnets`
   - **Description**: `Private multi-AZ subnets for ElastiCache`
   - **VPC ID**: Select your target VPC.
   - **Subnets**: Select **at least 2 Private Subnets** in distinct AZs (`us-east-1a`, `us-east-1b`) with no IGW route -> click **Create**.

### Part B: Create Hardened Valkey / Redis OSS Cache (Node-Based Multi-AZ)
1. In the left menu, click **Valkey caches** (or **Redis OSS caches**) -> **Create cache**.
2. **Engine**: Choose **Valkey** (version `7.2` / `8.0` — recommended for lower cost & full Redis compatibility) or **Redis OSS** (`7.1`).
3. **Deployment option**: Select **Design your own cache** (or **Serverless** for zero node management when steady cost vs burst favors Serverless; choose **Design your own** for predictable `cache.t4g.micro` Cost Ratio!).
4. **Creation method**: **Easy create** hides security/subnet controls—select **Configure and create a new cache**.
5. **Cluster mode**: Select **Disabled** (`CMD` for single-shard session store / standard look-aside caching) or **Enabled** (`CME` for multi-shard write scale).
6. **Cluster info**:
   - **Name**: `prod-session-cache`.
   - **Port**: `6379`.
   - **Node type**: Select **`cache.t4g.micro`** (or `cache.t3.micro`) for cost-optimized apps / labs, or `cache.r7g.large` for production RAM.
   - **Number of replicas**: `1` (minimum 1 replica in another AZ for Multi-AZ failover!).
7. **Location & Availability**:
   - **Multi-AZ**: **Enabled** *(Mandatory for automatic AZ failover)*.
   - **Auto-failover**: **Enabled** *(Mandatory to promote replica automatically)*.
   - **Subnet group**: Select `prod-valkey-subnets`.
8. **Security** (Click **Next** to Reach Security Step):
   - **Encryption at rest**: Check **Enable** (use AWS-managed key or Customer-managed KMS key). *(Cannot be turned on later without recreating!)*
   - **Encryption in transit**: Check **Enable** *(Mandatory for TLS `rediss://` and required before setting an AUTH token!)*.
   - **Access control**: Select **Redis AUTH default user access** and enter a strong 16–32 character `AUTH` token (avoid `@`, `/`, `"`, spaces) — OR configure **Role-Based Access Control (RBAC)** User Group with separate app user + password.
   - **Security groups**: **Choose existing** -> select `$CACHE_SG_ID` (remove `default` SG!).
9. **Backup & Maintenance**:
   - **Automatic backups**: Enable with **Backup retention period = `7`–`14` days** (for durable session/state snapshot protection; note `0` disables automatic RDB snapshots).
   - **Tags**: `env=prod`, `purpose=sessions`, `Name=prod-session-cache`.
10. Review and click **Create** (~5–8 minutes until **Status = Available**).

### Part C: Externalize ALB Sessions (`District M2 B12` / `State M1 S1-12`)
1. Open **EC2 -> Target Groups -> `<APP_TARGET_GROUP>` -> Attributes -> Edit**.
2. Confirm **Stickiness** is **OFF (Unchecked)** *(Why: Sticky cookies pin users to a single instance and break rolling restarts/scaling; sessions now live in ElastiCache!)*.
3. Configure the web framework (`express-session` + `connect-redis`, Flask-Session, Spring Session Data Redis, or PHP `session.save_handler = redis`) to point to the ElastiCache **Primary Endpoint** over `rediss://:<AUTH_TOKEN>@<PRIMARY_EP>:6379`.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Set Context Variables & Cache Security Group (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export CACHE_ID="prod-session-cache"
export CACHE_SUBNET_GROUP="prod-valkey-subnets"
export CACHE_PARAM_GROUP="prod-valkey7-sessions"
export AUTH_TOKEN="<STRONG_32CHAR_AUTH_TOKEN>"
export VPC_ID="<VPC_ID>"
export PRIV_SUB_A="<PRIVATE_SUBNET_AZ1>"
export PRIV_SUB_B="<PRIVATE_SUBNET_AZ2>"
export APP_SG_ID="<APP_SECURITY_GROUP_ID>"

CACHE_SG_ID=$(aws ec2 create-security-group \
  --group-name prod-elasticache-sg \
  --description "Allow Valkey/Redis TCP 6379 strictly from App SG" \
  --vpc-id $VPC_ID --region $AWS_REGION --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $CACHE_SG_ID --protocol tcp --port 6379 \
  --source-group $APP_SG_ID --region $AWS_REGION

echo "Captured CACHE_SG_ID=$CACHE_SG_ID"
```

### Step 2: Create Cache Subnet Group & Custom Parameter Group (`volatile-lru` Eviction Policy)
```bash
aws elasticache create-cache-subnet-group \
  --cache-subnet-group-name $CACHE_SUBNET_GROUP \
  --cache-subnet-group-description "Private multi-AZ subnets for ElastiCache" \
  --subnet-ids $PRIV_SUB_A $PRIV_SUB_B \
  --tags Key=env,Value=prod \
  --region $AWS_REGION

aws elasticache create-cache-parameter-group \
  --cache-parameter-group-name $CACHE_PARAM_GROUP \
  --cache-parameter-group-family valkey7 \
  --description "Session & cache eviction tuning for Valkey 7" \
  --region $AWS_REGION

aws elasticache modify-cache-parameter-group \
  --cache-parameter-group-name $CACHE_PARAM_GROUP \
  --parameter-name-values "ParameterName=maxmemory-policy,ParameterValue=volatile-lru" \
  --region $AWS_REGION
```
- **Why `volatile-lru` vs `allkeys-lru`**:
  - Use **`volatile-lru`** when storing **both** persistent keys (no TTL) and expiring session/cache keys (with TTL) so ElastiCache evicts only oldest expiring keys rather than dropping permanent configuration entries.
  - Use **`allkeys-lru`** for pure cache layers where every key can safely be evicted on memory pressure.

### Step 3: Create Encrypted Multi-AZ Valkey Replication Group (CMD with TLS + AUTH + Auto-Failover)
```bash
aws elasticache create-replication-group \
  --replication-group-id $CACHE_ID \
  --replication-group-description "Multi-AZ encrypted Valkey session store" \
  --engine valkey \
  --engine-version 7.2 \
  --cache-node-type cache.t4g.micro \
  --num-cache-clusters 2 \
  --automatic-failover-enabled \
  --multi-az-enabled \
  --cache-subnet-group-name $CACHE_SUBNET_GROUP \
  --cache-parameter-group-name $CACHE_PARAM_GROUP \
  --security-group-ids $CACHE_SG_ID \
  --at-rest-encryption-enabled \
  --transit-encryption-enabled \
  --auth-token "$AUTH_TOKEN" \
  --snapshot-retention-limit 7 \
  --snapshot-window "04:00-05:00" \
  --tags Key=env,Value=prod Key=Name,Value=$CACHE_ID \
  --region $AWS_REGION

aws elasticache wait replication-group-available \
  --replication-group-id $CACHE_ID \
  --region $AWS_REGION
```
- **Key Parameters**:
  - `--engine valkey --engine-version 7.2`: Uses AWS's lower-cost Valkey engine (replace with `--engine redis --engine-version 7.1` if Redis OSS is required).
  - `--num-cache-clusters 2`: Creates 1 Primary + 1 Replica across 2 AZs (note: Multi-AZ + Auto-Failover requires `>= 2` clusters in CMD!).
  - `--transit-encryption-enabled --auth-token`: Enables TLS 1.2+ on port `6379` AND requires Redis `AUTH` password (`--auth-token` fails if `--transit-encryption-enabled` is omitted!).
  - *(For **Cluster Mode Enabled (`CME`)**, replace `--num-cache-clusters 2` with `--cluster-mode enabled --num-node-groups 2 --replicas-per-node-group 1`)*.
- **Expected output snippet**:
  ```json
  {
      "ReplicationGroup": {
          "ReplicationGroupId": "prod-session-cache",
          "Status": "creating",
          "AutomaticFailover": "enabled",
          "MultiAZ": "enabled",
          "AtRestEncryptionEnabled": true,
          "TransitEncryptionEnabled": true,
          "AuthTokenEnabled": true
      }
  }
  ```

### Step 4: Capture Primary & Reader Endpoints + ARN
```bash
PRIMARY_EP=$(aws elasticache describe-replication-groups \
  --replication-group-id $CACHE_ID \
  --query 'ReplicationGroups[0].NodeGroups[0].PrimaryEndpoint.Address' \
  --output text --region $AWS_REGION)

READER_EP=$(aws elasticache describe-replication-groups \
  --replication-group-id $CACHE_ID \
  --query 'ReplicationGroups[0].NodeGroups[0].ReaderEndpoint.Address' \
  --output text --region $AWS_REGION)

CACHE_ARN=$(aws elasticache describe-replication-groups \
  --replication-group-id $CACHE_ID \
  --query 'ReplicationGroups[0].ARN' \
  --output text --region $AWS_REGION)

echo "Captured PRIMARY_EP=$PRIMARY_EP | READER_EP=$READER_EP | CACHE_ARN=$CACHE_ARN"
```

### Step 5: Test Multi-AZ Failover, Rotate AUTH Token, Snapshot, Modify & Cleanup
```bash
# 1. Test Multi-AZ Automatic Failover (demotes current Primary & promotes Replica!)
aws elasticache test-failover \
  --replication-group-id $CACHE_ID \
  --node-group-id 0001 \
  --region $AWS_REGION

# 2. Online AUTH Token Rotation (ROTATE first, wait until complete, then COMPLETE)
aws elasticache modify-replication-group \
  --replication-group-id $CACHE_ID \
  --auth-token "<NEW_STRONG_32CHAR_AUTH_TOKEN>" \
  --auth-token-update-strategy ROTATE \
  --apply-immediately --region $AWS_REGION

# 3. Create Manual RDB Snapshot
aws elasticache create-snapshot \
  --replication-group-id $CACHE_ID \
  --snapshot-name "${CACHE_ID}-manual-snap" \
  --region $AWS_REGION

# 4. Safe Cleanup (Dependency Order)
aws elasticache delete-replication-group \
  --replication-group-id $CACHE_ID \
  --final-snapshot-identifier "${CACHE_ID}-final-snap" \
  --region $AWS_REGION

aws elasticache wait replication-group-deleted \
  --replication-group-id $CACHE_ID --region $AWS_REGION

aws elasticache delete-cache-subnet-group --cache-subnet-group-name $CACHE_SUBNET_GROUP --region $AWS_REGION
aws elasticache delete-cache-parameter-group --cache-parameter-group-name $CACHE_PARAM_GROUP --region $AWS_REGION
aws ec2 delete-security-group --group-id $CACHE_SG_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Node-based **Amazon ElastiCache** clusters run continuously in memory inside your VPC (`creating` -> `available` -> `modifying` -> `snapshotting` -> `deleting`). **Important Operational Distinction: Unlike EC2, RDS, or Redshift, Amazon ElastiCache does NOT support `Stop` or `Start` on cache clusters/replication groups!** Memory contents live purely in RAM, so stopping nodes does not exist—to eliminate idle charges in non-production environments, take an RDB snapshot (or use **ElastiCache Serverless**, which scales down to minimal memory footprint automatically), delete the replication group, and restore from snapshot when needed.

### Operational Transitions
1. **Create (`creating` -> `available`)**: Launches cache nodes in private subnets, initializes RDB storage, configures replication, and binds DNS endpoints.
2. **Scale / Modify (`modifying` -> `available`)**:
   - **Vertical Resize**: Upgrade/downgrade `--cache-node-type` online via rolling replacement across replicas before promoting new Primary.
   - **Horizontal Scale (`CME`)**: `modify-replication-group-shard-configuration` rebalances the 16,384 hash slots across new shards online with zero downtime.
3. **Failover (`failing-over` -> `available`)**: Automatic or triggered via `test-failover`, promoting a Replica to Primary in < 60 seconds.
4. **Reboot (`rebooting` -> `available`)**: `reboot-cache-cluster` restarts a single node/cluster process (triggers failover if Rebooting Primary with Multi-AZ, or clears local cache memory if no replicas/persistence exist).
5. **Delete (`deleting`)**: Destroys all nodes and clears RAM (persists final snapshot only if `--final-snapshot-identifier` is supplied!).

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Client["Mobile / Browser Clients"] -->|"HTTPS 443"| ALB["Application Load Balancer (Stickiness OFF)"]
    ALB -->|"Stateless Round-Robin HTTP"| AppNodes["Auto Scaling EC2 / ECS Fargate Fleet"]
    AppNodes -->|"TCP 6379 TLS (rediss:// + AUTH)"| CachePri["ElastiCache Valkey Primary (AZ-1)"]
    CachePri -->|"Async Replication"| CacheRep["ElastiCache Valkey Replica (AZ-2)"]
    AppNodes -->|"Read-Through Cache Miss"| RDS["Amazon RDS / Aurora (Private DB Subnet)"]
    RDS -.->|"Populate Cache (SETEX key ttl val)"| CachePri
    Secrets["AWS Secrets Manager"] -.->|"Store & Rotate AUTH Token"| AppNodes
```

### Integration 1: ALB Stateless Session Externalization (`IndiaSkills District M2 B12` & `State M1 S1-12`)
- **Source & Destination**: Application Load Balancer -> Auto Scaling EC2 / ECS Fargate (`AppNodes`) -> Amazon ElastiCache Valkey (`prod-session-cache`).
- **Purpose**: Replace brittle sticky cookies / local `/tmp` session files with a shared sub-millisecond session store so scale-in termination, blue-green deploys, and AZ failures cause **zero user logouts**.
- **Prerequisites**: Target Group Stickiness disabled (`stickiness.enabled=false`), private ElastiCache Multi-AZ Replication Group, and `$CACHE_SG_ID` allowing TCP `6379` from `$APP_SG_ID`.
- **IAM Permissions**: Compute role needs `secretsmanager:GetSecretValue` (to fetch the Valkey AUTH token securely at startup—ElastiCache data plane uses Redis `AUTH`/RBAC passwords or IAM Auth for ElastiCache!).
- **Network Connectivity & Ports**: TCP `6379` from `$APP_SG_ID` -> `$CACHE_SG_ID` (`TLS` encrypted).
- **Console / CLI Steps (Disable Stickiness + Test Python `redis-py`)**:
  ```bash
  # 1. Explicitly ensure ALB Target Group Stickiness is OFF (stateless ALB!)
  aws elbv2 modify-target-group-attributes \
    --target-group-arn "<TARGET_GROUP_ARN>" \
    --attributes Key=stickiness.enabled,Value=false \
    --region $AWS_REGION
  ```
  Python/Node Session Client Check (`rediss://` TLS scheme):
  ```python
  import redis
  r = redis.Redis(
      host="<PRIMARY_EP>",
      port=6379,
      password="<AUTH_TOKEN>",
      ssl=True,
      ssl_cert_reqs="required",
      decode_responses=True
  )
  # Store session with 3600s (1-hour) sliding TTL
  r.setex("session:user_001", 3600, '{"user":"alice","role":"admin"}')
  print(r.get("session:user_001"))
  ```
- **Testing & Troubleshooting**: Terminate one EC2/ECS task behind the ALB while logged in; the very next request hits a different AZ instance and reads `session:user_001` cleanly with zero re-login prompt.

### Integration 2: Cache-Aside Pattern Protecting Amazon RDS / Aurora
- **Source & Destination**: Backend API Service -> ElastiCache Valkey (`Reader Endpoint` for reads, `Primary Endpoint` for cache population) -> [Amazon RDS](./amazon-rds.md) / [Amazon Aurora](./amazon-aurora.md).
- **Purpose**: Offload 80–95% of repetitive catalog/profile reads from RDS/Aurora to RAM.
- **Data Flow**:
  1. App checks `GET item:<id>` on ElastiCache Reader Endpoint (`< 1 ms`).
  2. **Cache Hit**: Return JSON immediately without touching RDS.
  3. **Cache Miss**: Query RDS/Aurora -> write result back to ElastiCache Primary via `SETEX item:<id> 300 <json>` (always set bounded TTLs!) -> return JSON.
- **Troubleshooting**: Protect against **Cache Stampede** (thousands of simultaneous misses on an expired hot key hammering RDS) by adding randomized jitter to TTLs (`300 + random.randint(0, 60)`) or short mutex locks.

---

## 8. Security and Encryption

- **Encryption at Rest (`--at-rest-encryption-enabled`)**:
  - Encrypts local RDB swap/disk files and S3-stored automated/manual snapshots using AWS-managed key (`aws/elasticache`) or a Customer-Managed KMS Key (`--kms-key-id <KMS_KEY_ARN>`).
  - **Constraint**: Encryption at rest **cannot** be added or removed on an existing Replication Group in place—enable it at creation time!
- **Encryption in Transit (`--transit-encryption-enabled`)**:
  - Encrypts client-to-node and primary-to-replica replication traffic via TLS 1.2+.
  - **Constraint**: Must be enabled at creation time (`rediss://` / `valkey-cli --tls`). Required before configuring `--auth-token` or RBAC users!
- **Authentication (`AUTH` Token vs. Redis RBAC vs. ElastiCache IAM Auth)**:
  - **AUTH Token**: Legacy single shared password (`default` user). Always rotate using `--auth-token-update-strategy ROTATE` (temporarily accepts both old & new tokens during zero-downtime app rollout) followed by `COMPLETE`.
  - **RBAC (`User` + `UserGroup`)**: Create least-privilege per-service users (`read_only_user ~* &* +@read -@write`) and attach User Groups (`--user-group-ids`) for zero-trust separation.
  - **IAM Authentication for ElastiCache**: Supported on Valkey/Redis OSS 7+ when `--user-group-ids` uses `AuthenticationMode=IAM`—eliminating static passwords entirely using IAM Role SigV4 tokens!
- **Network Isolation**: Never attach ElastiCache Subnet Groups to Public Subnets; ElastiCache intentionally assigns **private VPC IPs only** with zero public IP option.

### Security Checklist
- **[Mandatory]** Deploy inside Private Subnets (`CacheSubnetGroup`) and restrict `$CACHE_SG_ID` inbound TCP `6379` strictly to `$APP_SG_ID` (zero `0.0.0.0/0`, zero SSH `22`).
- **[Mandatory]** Enable **both** `--at-rest-encryption-enabled` and `--transit-encryption-enabled` at cluster creation.
- **[Mandatory]** Require authentication (`--auth-token`, RBAC `UserGroup`, or **IAM Authentication**) — never run unauthenticated Redis/Valkey in production!
- **[Recommended]** Store AUTH tokens in **AWS Secrets Manager** and perform zero-downtime `ROTATE` -> `COMPLETE` updates periodically.
- **[Recommended]** Configure `rename-commands` or RBAC permissions to block dangerous administrative commands (`FLUSHALL`, `FLUSHDB`, `KEYS *`, `CONFIG`) from untrusted application users.
- **[Optional]** Use a Customer-Managed KMS Key (`CMK`) when cross-account snapshot sharing or strict key auditing is mandated.

---

## 9. Monitoring

- **Key CloudWatch Metrics (`AWS/ElastiCache` Namespace)**:
  - `EngineCPUUtilization`: Tracks the **single-threaded core CPU** executing Redis commands (more accurate than host `CPUUtilization` on multi-vCPU instances! Alert above `75%`–`80%`).
  - `DatabaseMemoryUsagePercentage`: Alert at **`>= 75%`–`80%`**; hitting `100%` triggers `Evictions` or `OOM` write failures (`ReservedMemory` overhead ~25% recommended for RDB `BGSAVE` forks!).
  - `Evictions`: Any non-zero value indicates RAM exhaustion forcing premature key eviction—investigate missing TTLs or undersized node types!
  - `CacheHits` & `CacheMisses`: Compute **Cache Hit Ratio** (`CacheHits / (CacheHits + CacheMisses)`). Healthy look-aside caches typically maintain `> 80%–95%`.
  - `CurrConnections`: Alert if approaching `65,000` limit or sudden spikes indicate connection leaks (missing client pooling).
  - `ReplicationLag`: Tracks seconds replicas trail primary; sustained `> 1–5 s` signals write overload or cross-AZ saturation.
- **Slow Log & Engine Logs**:
  - Enable **Log Delivery Configurations** (`--log-delivery-configurations`) in CloudWatch Logs / Kinesis Firehose to stream Redis/Valkey `slow-log` and `engine-log` (`LOG_FORMAT=JSON`).
- **CloudWatch Alarms + SNS CLI Example**:
  ```bash
  TOPIC_ARN=$(aws sns create-topic --name elasticache-alerts --region $AWS_REGION --query 'TopicArn' --output text)

  aws cloudwatch put-metric-alarm \
    --alarm-name "${CACHE_ID}-high-memory" \
    --namespace AWS/ElastiCache --metric-name DatabaseMemoryUsagePercentage \
    --dimensions Name=ReplicationGroupId,Value=$CACHE_ID \
    --statistic Maximum --period 300 --evaluation-periods 2 \
    --threshold 80 --comparison-operator GreaterThanThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION

  aws cloudwatch put-metric-alarm \
    --alarm-name "${CACHE_ID}-evictions" \
    --namespace AWS/ElastiCache --metric-name Evictions \
    --dimensions Name=ReplicationGroupId,Value=$CACHE_ID \
    --statistic Sum --period 300 --evaluation-periods 1 \
    --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
    --alarm-actions $TOPIC_ARN --region $AWS_REGION
  ```
- **AWS CloudTrail**: Audits control-plane APIs (`CreateReplicationGroup`, `ModifyReplicationGroup`, `TestFailover`, `CreateSnapshot`, `DeleteReplicationGroup`).

---

## 10. Verification

### 1. Console Verification
- **ElastiCache -> Valkey/Redis OSS caches -> `prod-session-cache`**:
  - **Status**: `Available`.
  - **Configuration**: `Multi-AZ = Enabled`, `Auto-failover = Enabled`, `Cluster mode = Disabled` (or `Enabled`), `Port = 6379`.
  - **Security**: `Encryption at rest = Enabled`, `Encryption in transit = Enabled`, `AUTH token = Enabled` (or RBAC User Group), `Subnet group` shows private subnets only.

### 2. CLI Verification
```bash
aws elasticache describe-replication-groups \
  --replication-group-id $CACHE_ID \
  --query 'ReplicationGroups[0].{ID:ReplicationGroupId,Status:Status,MultiAZ:MultiAZ,AutoFailover:AutomaticFailover,AtRest:AtRestEncryptionEnabled,InTransit:TransitEncryptionEnabled,Auth:AuthTokenEnabled,Primary:NodeGroups[0].PrimaryEndpoint.Address,Reader:NodeGroups[0].ReaderEndpoint.Address}' \
  --output json --region $AWS_REGION
```
- **Expected Output**: `Status: "available"`, `MultiAZ: "enabled"`, `AutoFailover: "enabled"`, `AtRest: true`, `InTransit: true`, `Auth: true`.

### 3. Functional TLS Connectivity Test (`redis-cli` / `valkey-cli` via SSM Inside VPC)
```bash
valkey-cli -h "$PRIMARY_EP" -p 6379 --tls -a "$AUTH_TOKEN" PING
# Expected: PONG

valkey-cli -h "$PRIMARY_EP" -p 6379 --tls -a "$AUTH_TOKEN" SETEX test:session 60 "ok"
valkey-cli -h "$READER_EP" -p 6379 --tls -a "$AUTH_TOKEN" GET test:session
# Expected: "ok"
```
- **Failure Indicators**: `Connection timed out` (`$CACHE_SG_ID` missing `$APP_SG_ID`), `Connection reset by peer` (omitted `--tls` against TLS-enabled cluster), or `NOAUTH Authentication required` (missing `-a $AUTH_TOKEN`).

---

## 11. Troubleshooting

### Case 1: `Connection reset by peer` or Immediate Socket Close on Port `6379`
- **Symptom**: `nc -zv <PRIMARY_EP> 6379` succeeds (TCP port open!), yet `redis-cli PING` immediately drops with `Error: Server closed the connection` or `Connection reset by peer`.
- **Diagnosis**: Cluster has `--transit-encryption-enabled`, which immediately drops plaintext TCP RESP handshakes that don't start with a TLS ClientHello!
- **Diagnostic Commands**:
  ```bash
  aws elasticache describe-replication-groups --replication-group-id $CACHE_ID \
    --query 'ReplicationGroups[0].TransitEncryptionEnabled' --region us-east-1
  openssl s_client -connect "${PRIMARY_EP}:6379" </dev/null | head -n 15
  ```
- **Root Cause**: Application library connected using `redis://` instead of `rediss://` (or omitted `ssl=True` / `--tls`).
- **Fix**: Update application connection URI to `rediss://` (`ssl=True`) and pass `--tls` in CLI tests—never recreate without TLS!
- **Verification**: `valkey-cli -h "$PRIMARY_EP" -p 6379 --tls -a "$AUTH_TOKEN" PING` returns `PONG`.

### Case 2: `OOM command not allowed when used memory > 'maxmemory'` & High `Evictions`
- **Symptom**: Session writes fail with `OOM` or users suddenly get logged out before their 1-hour session expires.
- **Diagnosis**: Node RAM filled completely because keys lacked TTLs (`SET` instead of `SETEX`) or node size (`cache.t4g.micro` = `0.5 GiB` RAM minus ~25% reserved failover memory) was too small for active working set.
- **Diagnostic Commands**:
  ```bash
  valkey-cli -h "$PRIMARY_EP" -p 6379 --tls -a "$AUTH_TOKEN" INFO memory | grep -E "used_memory_human|maxmemory_human|mem_fragmentation_ratio"
  aws cloudwatch get-metric-statistics --namespace AWS/ElastiCache --metric-name Evictions \
    --dimensions Name=ReplicationGroupId,Value=$CACHE_ID \
    --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
    --period 60 --statistics Sum --region us-east-1
  ```
- **Root Cause**: Unbounded keys without expiration (`TTL = -1`) or `noeviction` policy combined with insufficient RAM.
- **Fix**: Enforce TTLs on every cached key (`SETEX`), set `maxmemory-policy = volatile-lru` or `allkeys-lru` in Parameter Group, and scale node type up (e.g., `cache.t4g.micro` -> `cache.t4g.small`/`cache.r7g.large`).
- **Verification**: `DatabaseMemoryUsagePercentage` stabilizes below `75%` and `Evictions` returns to `0`.

### Case 3: `MOVED 12182 10.0.2.45:6379` or `CROSSSLOT Keys in request don't hash to the same slot` (`CME`)
- **Symptom**: Standard `redis-cli` or single-node client fails on Cluster Mode Enabled (`CME`) clusters with `MOVED` redirects or `CROSSSLOT` exceptions.
- **Diagnosis**: In `CME`, the 16,384 hash slots span multiple shards; non-cluster clients don't follow `MOVED` redirects, and `MGET`/`DEL`/`Lua` across multiple keys fail unless keys hash to the same slot.
- **Diagnostic Commands**:
  ```bash
  aws elasticache describe-replication-groups --replication-group-id $CACHE_ID \
    --query 'ReplicationGroups[0].ClusterEnabled' --region us-east-1
  ```
- **Root Cause**: App used standard `Redis()` client instead of `RedisCluster()` (`-c` flag in `valkey-cli`) or ran multi-key commands across unaligned keys.
- **Fix**: Use a cluster-aware SDK (`RedisCluster` / `ioredis.Cluster` / `valkey-cli -c`) pointed at the Configuration Endpoint, and wrap shared multi-key prefixes in **hash tags** like `{user42}:profile` and `{user42}:session` so CRC16 hashes only the `{user42}` substring!
- **Verification**: Cluster-aware client executes `SET`/`MGET` across shards seamlessly without `MOVED` errors.

### Case 4: Application Latency Spikes Despite Low Host `CPUUtilization` (`KEYS *` Blocking)
- **Symptom**: Web tier experiences 1–5 second Redis timeouts while host `CPUUtilization` reads `< 30%`.
- **Diagnosis**: Because Redis/Valkey command processing runs on a single main thread, one `O(N)` blocking command (`KEYS *`, huge `SMEMBERS`, or `FLUSHALL` without `ASYNC`) stalls every other client behind it, saturating `EngineCPUUtilization` to `100%` on 1 core!
- **Diagnostic Commands**:
  ```bash
  valkey-cli -h "$PRIMARY_EP" -p 6379 --tls -a "$AUTH_TOKEN" SLOWLOG GET 10
  ```
- **Root Cause**: Diagnostic script or app code executed `KEYS *` over millions of keys in production.
- **Fix**: Replace `KEYS *` with cursor-based **`SCAN 0 COUNT 100`**, use `UNLINK` instead of blocking `DEL` on large keys, and block `KEYS`/`FLUSHALL` via RBAC or `rename-commands`.
- **Verification**: `EngineCPUUtilization` drops below `40%` and `SLOWLOG` stays clear.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
1. **Node Hours (`Design Your Own Cache`)**: Billed per node-hour 24/7 (`cache.t4g.micro` ~$0.016/hr in `us-east-1`—very friendly to competition Cost Ratios `[CR]`; remember **2 nodes** for Multi-AZ = `2 x $0.016/hr`!). Using **Valkey** saves ~20%–33% compared to Redis OSS on identical nodes/Serverless!
2. **ElastiCache Serverless**: Billed per **ECPU** (Elasticache Processing Unit: reads/writes) + **GB-hours** of actual stored data (`$0.125/GB-month` min 100 MB on Valkey Serverless)—ideal when traffic sits nearly idle 90% of the day, whereas steady moderate caching can be cheaper on `cache.t4g.micro`.
3. **Backup Storage**: Free snapshot storage up to `1` snapshot per active cluster (`100%` of node RAM); extra snapshots bill per GB-month.
4. **No Stop/Start Trap**: Leaving an oversized `cache.r7g.2xlarge` Multi-AZ cluster idle over a weekend bills full hourly EC2-equivalent prices because ElastiCache cannot be paused/stopped—snapshot and delete unused test clusters!

### Safe Cleanup Order
1. Stop/repoint application traffic away from ElastiCache (disable session integration if tearing down).
2. Delete Replication Group (`delete-replication-group` with or without `--final-snapshot-identifier`) and wait via `replication-group-deleted`.
3. Delete obsolete manual snapshots (`delete-snapshot`), Cache Subnet Group (`delete-cache-subnet-group`), Cache Parameter Group (`delete-cache-parameter-group`), User Groups/Users, and `$CACHE_SG_ID`.

---

## 13. Competition Quick Notes

- **Region**: **`us-east-1`** strictly.
- **IndiaSkills 2025 (`District M2 B12` & `State M1 S1-12` — Sticky-Session Bottleneck)**:
  - **Problem**: ALB sticky sessions pin users to single instances, breaking horizontal Auto Scaling, rolling replacements, and AZ resilience.
  - **Exact Solution**: **Externalize sessions into ElastiCache (Valkey / Redis OSS)** + **disable ALB Target Group stickiness** (`stickiness.enabled=false`) + validate failover during rolling restarts!
- **Security Mandatory Pair**: `--at-rest-encryption-enabled` + `--transit-encryption-enabled` + `--auth-token` (or RBAC) + Private Subnet Group + `$CACHE_SG_ID` allowing TCP `6379` **only** from `$APP_SG_ID` (zero `0.0.0.0/0`).
- **Common Exam Mistakes**:
  1. Trying to pass `--auth-token` without `--transit-encryption-enabled` (AWS rejects this immediately!).
  2. Forgetting that `Cluster Mode Disabled` Multi-AZ Auto-Failover requires `--num-cache-clusters >= 2` across 2 AZs.
  3. Using `redis://` instead of `rediss://` when TLS in transit is enabled.
  4. Leaving ALB Target Group Stickiness enabled after moving sessions to ElastiCache (`B12` / `S1-12`).
- **Rapid Verification One-Liner**:
  ```bash
  aws elasticache describe-replication-groups --region us-east-1 --query "ReplicationGroups[*].{ID:ReplicationGroupId,Status:Status,MultiAZ:MultiAZ,AutoFailover:AutomaticFailover,AtRest:AtRestEncryptionEnabled,InTransit:TransitEncryptionEnabled,Auth:AuthTokenEnabled,Primary:NodeGroups[0].PrimaryEndpoint.Address}" --output table
  ```

---

## 14. Official References

- Amazon ElastiCache User Guide (Valkey / Redis OSS): https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html
- ElastiCache Cluster Modes (`CMD` vs `CME`) & Multi-AZ Failover: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoFailover.html
- ElastiCache Security, TLS, KMS Encryption & AUTH/RBAC: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/in-transit-encryption.html
- ElastiCache for Memcached Documentation: https://docs.aws.amazon.com/AmazonElastiCache/latest/mem-ug/WhatIs.html
- AWS CLI v2 `elasticache` Command Reference: https://docs.aws.amazon.com/cli/latest/reference/elasticache/index.html
