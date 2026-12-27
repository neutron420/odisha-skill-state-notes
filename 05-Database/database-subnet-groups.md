# Amazon RDS DB Subnet Groups

## 1. Introduction

An **Amazon RDS DB Subnet Group** is a named VPC networking configuration object that defines a collection of subnets—spanning multiple Availability Zones (AZs) inside a single Amazon VPC—in which Amazon RDS (and Amazon Aurora) is permitted to provision database Elastic Network Interfaces (ENIs), instances, Multi-AZ standbys, and read replicas. Whenever you launch an RDS DB instance, Multi-AZ DB cluster, or Aurora DB cluster inside a VPC, AWS requires you to attach a DB Subnet Group (or explicitly let AWS reference the `default` VPC's subnet group).

*(Note: While Amazon Redshift uses a sibling object called a **Cluster Subnet Group** (`aws redshift create-cluster-subnet-group`), and Amazon ElastiCache uses a **Cache Subnet Group** (`aws elasticache create-cache-subnet-group`), the architectural principles—Multi-AZ coverage, strict private subnet isolation, and CIDR IP headroom—are identical across all managed AWS database services.)*

### Core Purpose & Multi-AZ Private Subnet Mandate
- **Multi-AZ Requirement (`>= 2` AZs; `>= 3` AZs for Multi-AZ DB Clusters)**: Amazon RDS enforces that every DB Subnet Group **must** contain at least one subnet in **at least two different Availability Zones** within the target Region (`us-east-1`). For **RDS Multi-AZ DB Clusters** (1 Writer + 2 Readable Standbys), you must provide subnets spanning **at least three different Availability Zones**. Even if you initially launch a Single-AZ DB instance, AWS requires 2+ AZs in the DB Subnet Group upfront so that converting to Multi-AZ, failing over, or patching hosts across AZs can happen seamlessly without recreating the subnet group.
- **Strict Private Subnet Isolation (`PubliclyAccessible = false`)**: Production and competition DB Subnet Groups **must** consist exclusively of **Private Isolated DB Subnets** whose Route Tables contain only the VPC `local` route (plus optional VPC Gateway Endpoints)—never `0.0.0.0/0 -> igw-<id>`.

### Why Public Subnets Are Dangerous Even With Restrictive Security Group Rules
A frequent architectural mistake is placing RDS inside a **Public Subnet** (a subnet whose Route Table routes `0.0.0.0/0 -> igw-<id>`) and assuming a tight Security Group (`App-SG -> TCP 5432`) makes it safe. **That assumption is dangerous for four concrete reasons:**
1. **Single Human Mistake = Instant Internet Exposure**: If any engineer temporarily adds `0.0.0.0/0` to the DB Security Group while debugging—or attaches the wrong SG during a snapshot restore—and `PubliclyAccessible` is enabled, the database becomes immediately reachable from the public internet and hammered by automated credential-stuffing bots within seconds.
2. **Public DNS & Route 53 Exposure**: When `PubliclyAccessible=true` in a public subnet, Amazon RDS assigns an ephemeral public IPv4 address on the ENI and publishes that public IP inside public DNS lookups outside the VPC (even though internal VPC DNS resolves to the private IP). Attackers can enumerate endpoints and probe open ports if any SG drift occurs.
3. **NACL / SG Drift & Blast-Radius Coupling**: Public subnets share routing fate and Network ACL policies with internet-facing edge resources (ALBs, NAT Gateways). True Defense-in-Depth (`AWS Well-Architected Security Pillar` and `State M1` Layer Separation rules) requires **both** network-layer routing isolation (no path to an Internet Gateway) **and** stateful Security Group chaining (`ALB-SG -> App-SG -> DB-SG`).
4. **The Inverse Misconfiguration Trap (`PubliclyAccessible=true` in a Private Subnet)**: If you leave `--publicly-accessible` enabled while targeting a Private Subnet DB Subnet Group, RDS still assigns a public IP in DNS, yet packets sent to that public IP fail because the Private Route Table has no Internet Gateway route—causing puzzling connection timeouts from external tools while still wasting/exposing a public IP allocation. Always keep `--no-publicly-accessible` **AND** use Private Subnets.

### CIDR Sizing Strategy for DB Subnet Groups
Unlike EC2 instances that hold static private IPs for months, managed database subnets need **extra free IP headroom** for AWS control-plane transitions:
- **Reserved AWS IPs**: In every VPC subnet, AWS reserves the **first 4 IPs and the last 1 IP** (`.0` network, `.1` VPC router, `.2` Amazon DNS, `.3` future use, `.255` broadcast in a `/24`). Thus, a `/28` (16 total IPs) provides only **`11` usable IPs**, which is dangerously tight.
- **Transient IP Consumption Events**:
  - **Multi-AZ Failover / OS Patching**: RDS provisions a replacement ENI in the standby AZ before tearing down the failed ENI.
  - **Read Replicas & Aurora Scaling**: Each reader instance consumes a subnet IP.
  - **Amazon RDS Proxy**: Deploys multiple ENIs across the DB subnets for connection pooling and zero-downtime proxy scaling.
  - **RDS Blue/Green Deployments**: Temporarily doubles the ENI footprint inside the same subnets during staged upgrades.
- **Recommended Sizing**: Use **`/24` (`251` usable IPs)** per AZ in standard `/16` VPCs (e.g., `10.10.21.0/24`, `10.10.22.0/24`, `10.10.23.0/24`), or **`/26` (`59` usable IPs)** at minimum in constrained `/20`–`/22` VPCs. Never size DB subnets below `/27` (`27` usable IPs).

### Real-World & Competition Examples
- **WorldSkills 2024 TP53 Day 1 (`UnicornTech`)**: Creating `day1-postgres-subnets` inside the preserved `Data-Processing-VPC` across two AZs for the non-serverless PostgreSQL RDS (`DataProcessingAPP`), without creating new VPCs or modifying existing IGWs.
- **WorldSkills 2024 TP53 Day 2 (`Healthcare IoT`)**: Creating `day2-aurora-subnets` (RDS DB Subnet Group) and `day2-rs-subnets` (Redshift Cluster Subnet Group) in private subnets across 2+ AZs (`Criterion C2`: zero `0.0.0.0/0` inbound rules, zero SSH port `22`).
- **WorldSkills 2024 TP53 Day 3 (`Challenge 5`)**: Rebuilding disrupted RDS connectivity across 5 preserved VPCs via Transit Gateway while verifying the existing RDS DB Subnet Group maps to healthy private DB subnets.
- **IndiaSkills 2025 State Level Module 1 (`Diagram Rules`)**: Mandatory physical separation of **Public Subnets** (ALB/NAT), **Private App Subnets** (EC2/ECS/Lambda), and **Private DB Subnets** (RDS DB Subnet Group) across `us-east-1a` and `us-east-1b`.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Operational Constraints |
|---|---|
| Enforces Multi-AZ placement eligibility from day one | Cannot span multiple VPCs (all subnets in one DB Subnet Group must belong to one VPC) |
| Decouples database ENIs from internet-routable IGW paths | Cannot delete a DB Subnet Group while any RDS instance, cluster, snapshot restore, or RDS Proxy references it |
| Supports seamless IPv4 (`IPV4`) or dual-stack (`DUAL`) migration | Modifying a DB Subnet Group **replaces** the subnet list; removing a subnet actively hosting an RDS ENI fails |
| Works uniformly across RDS engines, Multi-AZ Clusters, Aurora, and RDS Proxy | Changing an existing RDS instance to a *different VPC* requires snapshot + restore into a new DB Subnet Group |

### When to Use vs. When NOT to Use
- **Use a Custom Private DB Subnet Group** for **every** production, staging, and competition Amazon RDS, Amazon Aurora, RDS Proxy, and Redshift deployment.
- **Do NOT use the `default` VPC DB Subnet Group** in production or graded competition architectures, because the `default` VPC subnets are **Public Subnets** (`0.0.0.0/0 -> igw-*` + `MapPublicIpOnLaunch=true`).

---

## 2. Architecture

### Internal Workings & Multi-AZ Private Subnet Isolation
When you invoke `create-db-instance` with `--db-subnet-group-name prod-db-subnet-group` and `--no-publicly-accessible`, the RDS control plane inspects the subnets registered in the group, validates AZ diversity (`>= 2` distinct AZs), selects one subnet for the Primary instance (and a second subnet in another AZ for Multi-AZ standby), allocates a private IP from that subnet's CIDR block onto a requester-managed ENI, binds your DB Security Group to that ENI, and updates private Route 53 DNS (`<db-id>.<random>.us-east-1.rds.amazonaws.com`) to point strictly to that private IP.

```mermaid
flowchart LR
    Internet["Public Internet (Untrusted)"] -.->|"Blocked: No Public IP & No IGW Route"| PubSub["Public Subnets (10.10.1.0/24 & 10.10.2.0/24) | ALB + NAT"]

    subgraph VPC["Amazon VPC (10.10.0.0/16 - us-east-1)"]
        subgraph AppTier["Private App Subnets (10.10.11.0/24 & 10.10.12.0/24)"]
            AppA["App / ECS / Lambda AZ-1a (App-SG)"]
            AppB["App / ECS / Lambda AZ-1b (App-SG)"]
        end

        subgraph DBSubnetGroup["RDS DB Subnet Group: prod-db-subnet-group (Private Isolated)"]
            subgraph DBA["Private DB Subnet 1a (10.10.21.0/24 - us-east-1a)"]
                Prim["RDS Primary ENI (10.10.21.15 | DB-SG)"]
                ProxyA["RDS Proxy ENI (10.10.21.22)"]
            end
            subgraph DBB["Private DB Subnet 1b (10.10.22.0/24 - us-east-1b)"]
                Stdby["RDS Multi-AZ Standby ENI (10.10.22.18 | DB-SG)"]
                ProxyB["RDS Proxy ENI (10.10.22.24)"]
            end
            subgraph DBC["Private DB Subnet 1c (10.10.23.0/24 - us-east-1c)"]
                ClusterNode["Optional 3rd AZ for Multi-AZ DB Cluster"]
            end
        end

        DBRT["DB Route Table (local ONLY - Zero IGW / Zero NAT)"]
    end

    AppA -->|"TCP 5432 / 3306 (App-SG -> DB-SG)"| Prim
    AppB -->|"TCP 5432 / 3306 (App-SG -> DB-SG)"| Prim
    Prim <-->|"Sync Replication (AWS Backbone)"| Stdby
    DBA --- DBRT
    DBB --- DBRT
    DBC --- DBRT
```

### Dependencies & Network Flow Rules
1. **Route Table Dependency**: Each private DB subnet should associate with an isolated route table containing **`10.10.0.0/16 -> local`** (plus optional Transit Gateway / VPC Peering routes if cross-VPC access is required, as in `WSC2024 Day 1` and `Day 3 Challenge 5`, and optional S3/DynamoDB Gateway Endpoints if Aurora `SELECT INTO OUTFILE S3` or `LOAD DATA FROM S3` is used).
2. **Security Group Chaining**: The DB ENI attaches to `DB-SG`, which permits inbound TCP `5432` (PostgreSQL) or `3306` (MySQL/Aurora) **only** from `App-SG` (or peered/TGW private app CIDRs)—never from `0.0.0.0/0` and never TCP `22`.
3. **DNS Resolution**: VPC attributes `enableDnsSupport=true` and `enableDnsHostnames=true` **must** be enabled on the VPC for private RDS endpoint resolution and Multi-AZ CNAME failover to function properly.

---

## 3. Prerequisites

| Requirement | Specification & Competition Notes |
|---|---|
| **AWS Region** | **`us-east-1` (`N. Virginia`)** — verify top-right Console bar and `--region us-east-1` |
| **Account / Role Context** | `LabRole` (IndiaSkills) or `HengHaTeamRole` (WSC2024); inspect policy boundaries first |
| **IAM Permissions Required** | `rds:CreateDBSubnetGroup`, `rds:DescribeDBSubnetGroups`, `rds:ModifyDBSubnetGroup`, `rds:DeleteDBSubnetGroup`, `rds:AddTagsToResource`, `rds:ListTagsForResource`, `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:DescribeAvailabilityZones`, `ec2:DescribeRouteTables` |
| **Dependent VPC Resources** | Existing VPC with `enableDnsSupport=true` & `enableDnsHostnames=true`; at least **2 Private Subnets** in distinct AZs (`3` AZs if launching a Multi-AZ DB Cluster); isolated DB Route Table (`local` only); `DB-SG` Security Group |
| **Naming Rules** | DB Subnet Group name: `<= 255` characters, starts with a letter, letters/numbers/periods/underscores/spaces/hyphens, stored lowercase, cannot be `default` |
| **Local Tooling** | AWS CLI v2 (`aws --version`), `jq` (optional) |

---

## 4. AWS Console: Complete Implementation

1. **Confirm Region**: Sign in to the AWS Management Console and verify the Region selector in the top-right corner displays **`US East (N. Virginia) us-east-1`**.
2. **Navigate to RDS Subnet Groups**:
   - In the top Console Search bar, type **`RDS`** and select **RDS**.
   - In the left navigation menu, click **Subnet groups**.
3. **Start Creation**: Click **Create DB subnet group**.
4. **Configure Subnet Group Details**:
   - **Name**: Enter `prod-private-db-subnets` *(Why: Uniquely identifies the private database tier subnet group; RDS stores the name in lowercase)*.
   - **Description**: Enter `Private isolated DB subnets across us-east-1a and us-east-1b` *(Why: Required metadata aiding audit and jury inspection)*.
   - **VPC**: Select your target VPC (`vpc-... | prod-core-vpc` or `Data-Processing-VPC` in WSC2024 Day 1) *(Why: Locks the subnet group to a single VPC)*.
5. **Add Availability Zones and Private Subnets**:
   - Under **Add subnets -> Availability Zones**, select **at least 2 AZs**: `us-east-1a` and `us-east-1b` *(Select `us-east-1c` too if deploying a 3-AZ Multi-AZ DB Cluster)*.
   - Under **Subnets**, check the specific **Private DB Subnet IDs** corresponding to your private isolated subnets (verify CIDR blocks such as `10.10.21.0/24` and `10.10.22.0/24` — **double-check in VPC Console that none of these subnets route `0.0.0.0/0 -> igw-*`**).
   - *(Optional)* Click **Show subnets** to inspect total IP addresses and remaining free IPs (`Available IPv4 addresses`) to ensure at least 50+ free IPs exist.
6. **Configure Tags** *(Competition Best Practice)*:
   - Under **Tags**, click **Add new tag**:
     - `Key`: `Name`, `Value`: `prod-private-db-subnets`
     - `Key`: `env`, `Value`: `prod`
     - `Key`: `tier`, `Value`: `database`
7. **Create & Verify**:
   - Click **Create**.
   - In the **Subnet groups** table, click `prod-private-db-subnets` and confirm:
     - **Status**: `Complete`
     - **VPC ID**: Matches target VPC
     - **Subnets**: Lists both `us-east-1a` and `us-east-1b` private subnet IDs with status `Active`
     - **Network type**: `IPV4` (or `DUAL` if IPv6 CIDR is enabled on the subnets)

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Discover Private DB Subnets

```bash
export AWS_REGION="us-east-1"

# Verify active IAM role and account
aws sts get-caller-identity --region $AWS_REGION
```
**What it does**: Confirms your active AWS account and IAM role (`LabRole` / `HengHaTeamRole`) in `us-east-1`.
**Expected output snippet**:
```json
{
    "UserId": "AROAEXAMPLE123456:session",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/HengHaTeamRole/session"
}
```

```bash
# Discover VPC ID and Private DB Subnets (verify Name tags, AZs, CIDRs, and available IPs)
VPC_ID=$(aws ec2 describe-vpcs \
  --filters "Name=tag:Name,Values=prod-core-vpc" \
  --query "Vpcs[0].VpcId" --output text --region $AWS_REGION)

aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "Subnets[*].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,FreeIPs:AvailableIpAddressCount,MapPub:MapPublicIpOnLaunch,Name:Tags[?Key=='Name']|[0].Value}" \
  --output table --region $AWS_REGION
```
**What it does**: Lists every subnet in `$VPC_ID`, exposing `MapPublicIpOnLaunch` and `FreeIPs` so you never accidentally include a public subnet or an IP-exhausted `/28` subnet.
**Variables captured**: `$VPC_ID`, and from the table select `$DB_SUB_A`, `$DB_SUB_B` (and `$DB_SUB_C` if needed).
**Expected output snippet**:
```text
------------------------------------------------------------------------------------------------
|                                        DescribeSubnets                                       |
+------------------+--------------------+------------+----------+--------+---------------------+
|        AZ        |       Cidr         |  FreeIPs   |  MapPub  |  Name  |      SubnetId       |
+------------------+--------------------+------------+----------+--------+---------------------+
|  us-east-1a      |  10.10.21.0/24     |  251       |  False   |  db-1a |  subnet-0aaa1111... |
|  us-east-1b      |  10.10.22.0/24     |  251       |  False   |  db-1b |  subnet-0bbb2222... |
+------------------+--------------------+------------+----------+--------+---------------------+
```

### 5.2 Verify Route Tables Have NO Internet Gateway (`igw-*`)

```bash
DB_SUB_A="subnet-0aaa1111111111111"
DB_SUB_B="subnet-0bbb2222222222222"

aws ec2 describe-route-tables \
  --filters "Name=association.subnet-id,Values=$DB_SUB_A,$DB_SUB_B" \
  --query "RouteTables[*].{RouteTableId:RouteTableId,Routes:Routes[*].{Dest:DestinationCidrBlock,Gateway:GatewayId,Nat:NatGatewayId,State:State}}" \
  --output json --region $AWS_REGION
```
**What it does**: Confirms that the route table bound to `$DB_SUB_A` and `$DB_SUB_B` contains ONLY `local` routes and **no `igw-*` route**.
- `--filters "Name=association.subnet-id,..."`: Filters strictly to route tables explicitly associated with your chosen DB subnets (if empty, inspect the VPC's main route table using `Name=association.main,Values=true`).
**Expected output snippet**:
```json
[
    {
        "RouteTableId": "rtb-0123456789abcdef0",
        "Routes": [
            {
                "Dest": "10.10.0.0/16",
                "Gateway": "local",
                "Nat": null,
                "State": "active"
            }
        ]
    }
]
```

### 5.3 Create the DB Subnet Group

```bash
SUBNET_GROUP_NAME="prod-private-db-subnets"

SUBNET_GROUP_ARN=$(aws rds create-db-subnet-group \
  --db-subnet-group-name "$SUBNET_GROUP_NAME" \
  --db-subnet-group-description "Private isolated DB subnets across us-east-1a and us-east-1b" \
  --subnet-ids "$DB_SUB_A" "$DB_SUB_B" \
  --tags Key=Name,Value="$SUBNET_GROUP_NAME" Key=env,Value=prod Key=tier,Value=database \
  --region $AWS_REGION \
  --query "DBSubnetGroup.DBSubnetGroupArn" \
  --output text)

echo "Created SUBNET_GROUP_ARN=$SUBNET_GROUP_ARN"
```
**What it does**: Creates the RDS DB Subnet Group spanning `$DB_SUB_A` and `$DB_SUB_B` and captures its ARN.
- `--db-subnet-group-name`: Unique lowercase identifier (cannot be `default`).
- `--db-subnet-group-description`: Mandatory human-readable description.
- `--subnet-ids`: Space-separated list of `>= 2` subnet IDs across `>= 2` AZs (in the same VPC).
- `--tags`: Applies key-value tags at creation time.
**Expected output snippet**:
```text
Created SUBNET_GROUP_ARN=arn:aws:rds:us-east-1:123456789012:subgrp:prod-private-db-subnets
```

### 5.4 Verify & Inspect the DB Subnet Group

```bash
aws rds describe-db-subnet-groups \
  --db-subnet-group-name "$SUBNET_GROUP_NAME" \
  --region $AWS_REGION \
  --query "DBSubnetGroups[0].{Name:DBSubnetGroupName,VpcId:VpcId,Status:SubnetGroupStatus,NetworkTypes:SupportedNetworkTypes,Subnets:Subnets[*].{Id:SubnetIdentifier,AZ:SubnetAvailabilityZone.Name,Status:SubnetStatus}}" \
  --output json
```
**What it does**: Confirms `SubnetGroupStatus` is `Complete`, checks `SupportedNetworkTypes` (`["IPV4"]` or `["IPV4","IPV6"]`), and lists every subnet's AZ and status.
**Expected output snippet**:
```json
{
    "Name": "prod-private-db-subnets",
    "VpcId": "vpc-0abc123def4567890",
    "Status": "Complete",
    "NetworkTypes": ["IPV4"],
    "Subnets": [
        {"Id": "subnet-0aaa1111111111111", "AZ": "us-east-1a", "Status": "Active"},
        {"Id": "subnet-0bbb2222222222222", "AZ": "us-east-1b", "Status": "Active"}
    ]
}
```

### 5.5 Modify the DB Subnet Group (Add a 3rd AZ Subnet Safely)

```bash
DB_SUB_C="subnet-0ccc3333333333333"

aws rds modify-db-subnet-group \
  --db-subnet-group-name "$SUBNET_GROUP_NAME" \
  --db-subnet-group-description "Private isolated DB subnets across 3 AZs (1a, 1b, 1c)" \
  --subnet-ids "$DB_SUB_A" "$DB_SUB_B" "$DB_SUB_C" \
  --region $AWS_REGION
```
**What it does**: Replaces the subnet list in `$SUBNET_GROUP_NAME` with all 3 AZ subnets (`us-east-1a`, `us-east-1b`, `us-east-1c`), enabling 3-AZ Multi-AZ DB Cluster deployment.
- **CRITICAL**: `modify-db-subnet-group` **overwrites** the entire `--subnet-ids` list! Always include the existing subnets (`$DB_SUB_A`, `$DB_SUB_B`) alongside the newly added `$DB_SUB_C`, otherwise AWS attempts to remove `$DB_SUB_A`/`$DB_SUB_B` and fails if any DB instance resides there.
**Expected output snippet**:
```json
{
    "DBSubnetGroup": {
        "DBSubnetGroupName": "prod-private-db-subnets",
        "SubnetGroupStatus": "Complete",
        "Subnets": [
            {"SubnetIdentifier": "subnet-0aaa1111111111111"},
            {"SubnetIdentifier": "subnet-0bbb2222222222222"},
            {"SubnetIdentifier": "subnet-0ccc3333333333333"}
        ]
    }
}
```

### 5.6 Delete the DB Subnet Group (Dependency Cleanup)

```bash
# Fails if ANY RDS instance, Aurora cluster, or RDS Proxy still references it
aws rds delete-db-subnet-group \
  --db-subnet-group-name "$SUBNET_GROUP_NAME" \
  --region $AWS_REGION
```
**What it does**: Deletes the DB Subnet Group metadata object cleanly once all dependent DB instances/clusters/proxies have been deleted. Returns empty output with exit code `0`.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

An **Amazon RDS DB Subnet Group** is a **control-plane VPC placement metadata resource**, not a compute/running process. Consequently, it **does NOT have Start, Stop, Reboot, Enable, or Disable operations** and consumes zero compute runtime. Its lifecycle governs *where* dependent database engines can place ENIs:

| Lifecycle Action | Mechanism | Operational Impact on Running Databases |
|---|---|---|
| **Create** | `create-db-subnet-group` | Registers subnet IDs + VPC mapping (`Status = Complete`). Zero billing on the subnet group itself. |
| **Attach (Launch / Restore)** | `create-db-instance` / `create-db-cluster` / `restore-*` | RDS validates `>= 2` AZs (or `>= 3` for Multi-AZ Cluster), allocates ENI private IPs, and locks the VPC context of the DB instance. |
| **Modify (Add Subnets)** | `modify-db-subnet-group` | Non-disruptive metadata update adding extra AZ subnets (must re-specify existing subnets). |
| **Modify (Remove Subnets)** | `modify-db-subnet-group` | Allowed **only** if no active RDS instance, Multi-AZ standby, read replica, or RDS Proxy holds an ENI inside the subnet being removed and `>= 2` AZs remain. |
| **Migrate DB to Another Subnet Group** | `modify-db-instance --db-subnet-group-name <NEW_GROUP>` | Within the **same VPC**, triggers an instance replacement/failover if the DB's current AZ/subnet isn't in the new group; **across different VPCs**, direct modification is **unsupported**—requires Snapshot + Restore (`restore-db-instance-from-db-snapshot`)! |
| **Delete** | `delete-db-subnet-group` | Irreversible deletion of metadata; blocked by `InvalidDBSubnetGroupStateFault` until every associated DB instance, cluster, and RDS Proxy is deleted first. |

---

## 7. Service-to-Service Integration

### Integration Architecture Diagram

```mermaid
flowchart LR
    subgraph AppVPC["App / Ingestion VPC (10.20.0.0/16)"]
        Lambda["VPC-Bound Lambda / ECS Tasks"]
        Proxy["Amazon RDS Proxy (ENIs in DB Subnet Group)"]
    end

    subgraph DataVPC["Data-Processing-VPC (10.10.0.0/16)"]
        subgraph SubGrp["DB Subnet Group: prod-private-db-subnets"]
            DB1["RDS Primary / Aurora Writer (AZ-1a)"]
            DB2["RDS Standby / Aurora Reader (AZ-1b)"]
        end
    end

    NetLink["VPC Peering / AWS Transit Gateway"]

    Lambda -->|"1a. Local VPC TCP 5432"| Proxy
    Proxy -->|"1b. Pooled Connections (TCP 5432)"| DB1
    Lambda -.->|"2. Cross-VPC TCP 5432 via TGW / Peering"| NetLink
    NetLink -.->|"Route Table + DB-SG Inbound CIDR"| DB1
    DB1 <-->|"Sync Replication"| DB2
```

### Integration 1: Amazon RDS / Aurora Multi-AZ Placement
- **Source -> Destination**: Amazon RDS Control Plane -> DB Subnet Group (`prod-private-db-subnets`).
- **Purpose**: Guarantees Primary and Standby instances land in separate physical fault domains (`us-east-1a` vs `us-east-1b`) inside isolated private subnets.
- **Prerequisites & Security**: VPC DNS enabled (`enableDnsSupport`, `enableDnsHostnames`); DB Security Group allows inbound port `5432`/`3306` strictly from `App-SG`; `--no-publicly-accessible`.
- **CLI Integration Command**:
  ```bash
  aws rds create-db-instance \
    --db-instance-identifier day1-postgres \
    --db-instance-class db.t3.micro \
    --engine postgres \
    --allocated-storage 20 \
    --storage-encrypted \
    --master-username postgres \
    --master-user-password "<DB_PASSWORD>" \
    --db-subnet-group-name prod-private-db-subnets \
    --vpc-security-group-ids "$RDS_SG" \
    --multi-az \
    --no-publicly-accessible \
    --backup-retention-period 14 \
    --deletion-protection \
    --region us-east-1
  ```
- **Testing & Troubleshooting**: Verify `aws rds describe-db-instances --db-instance-identifier day1-postgres --query "DBInstances[0].{AZ:AvailabilityZone,SecondaryAZ:SecondaryAvailabilityZone,Public:PubliclyAccessible,SubnetGroup:DBSubnetGroup.DBSubnetGroupName}"` confirms `Public: false` and two distinct AZs.

### Integration 2: Amazon RDS Proxy (Shared DB Subnet Placement)
- **Source -> Destination**: App/Lambda -> Amazon RDS Proxy -> RDS DB Subnet Group ENIs.
- **Purpose**: Serverless/Lambda bursts (`WSC2024 Day 1` or high-concurrency APIs) exhaust PostgreSQL/MySQL `max_connections`; RDS Proxy multiplexes connections using ENIs deployed directly inside your DB Subnet Group's private subnets.
- **Prerequisites & IAM**: Secrets Manager secret holding DB credentials; IAM Role allowing `secretsmanager:GetSecretValue`; DB Subnet Group must have **sufficient free private IPs** (`>= 10` free IPs per subnet recommended for proxy scaling!).
- **CLI Integration Command**:
  ```bash
  aws rds create-db-proxy \
    --db-proxy-name prod-rds-proxy \
    --engine-family POSTGRESQL \
    --auth '[{"AuthScheme":"SECRETS","SecretArn":"'"$SECRET_ARN"'","IAMAuth":"DISABLED"}]' \
    --role-arn "$PROXY_ROLE_ARN" \
    --vpc-subnet-ids "$DB_SUB_A" "$DB_SUB_B" \
    --vpc-security-group-ids "$PROXY_SG" \
    --require-tls \
    --region us-east-1
  ```
- **Troubleshooting**: If `create-db-proxy` fails with `InsufficientAvailableIPsInSubnet`, resize/add `/24` private subnets to your DB Subnet Group before launching RDS Proxy.

### Integration 3: Cross-VPC Database Connectivity via VPC Peering / Transit Gateway (`WSC2024 Day 1` & `Day 3 Challenge 5`)
- **Source -> Destination**: `Data-Extraction-VPC` (`DataExtractionAPP`) -> VPC Peering / TGW -> `Data-Processing-VPC` DB Subnet Group (`day1-postgres`).
- **Purpose**: Allows compute in a separate VPC to query RDS inside its private DB Subnet Group without exposing RDS to the public internet.
- **Network & Security Configuration**:
  1. **Both Route Tables** (source compute subnet RT **and** DB Subnet Group's private DB subnet RT!) must have symmetric routes pointing each peer CIDR to `pcx-*` or `tgw-*`.
  2. `DB-SG` must allow inbound TCP `5432`/`3306` from the remote VPC's CIDR (or peered SG ID for same-region VPC Peering).
- **Testing**: From compute instance in `Data-Extraction-VPC` via SSM Session Manager:
  ```bash
  nc -zv <RDS_PRIVATE_ENDPOINT> 5432
  ```
- **Troubleshooting**: One-way routing is the #1 bug—engineers update the app subnet route table (`pcx-*`) and forget to add the return route in the **DB Subnet Group's** private route table!

---

## 8. Security and Encryption

A DB Subnet Group itself stores no database bytes, so it has no KMS key attribute directly—yet it enforces the **foundational network perimeter** for database security:

- **Public Access Prevention**: Combine a Private Isolated DB Subnet Group (Route Table = `local` only, no `0.0.0.0/0 -> igw-*`) with `--no-publicly-accessible` on every RDS instance and cluster. Even if an operator misconfigures a Security Group, internet packets physically cannot route into an isolated private subnet without an IGW path and public IP mapping.
- **Encryption at Rest & In Transit**:
  - Enable `--storage-encrypted` (AWS-managed `aws/rds` or Customer-Managed KMS Key `--kms-key-id`) at DB instance/cluster creation time (cannot encrypt an unencrypted RDS instance in place later—must snapshot, copy encrypted, and restore into the DB Subnet Group).
  - Enforce TLS in transit via DB Parameter Group: **`rds.force_ssl = 1`** (PostgreSQL) or **`require_secure_transport = ON`** (MySQL/Aurora).
- **IAM & Resource Policy Controls**: Restrict `rds:ModifyDBSubnetGroup`, `rds:DeleteDBSubnetGroup`, and `rds:ModifyDBInstance` (with `PubliclyAccessible=true`) via IAM permissions or SCP conditions (`aws:RequestTag`, or denying `rds:CreateDBInstance` when `rds:PubliclyAccessible` is `true`—or enforcing private subnet placement).
- **Secrets Management**: Store DB master credentials in **AWS Secrets Manager** (`--manage-master-user-password`) or authenticate via **IAM Database Authentication** (`--enable-iam-database-authentication`), never hardcoding credentials in EC2 user-data or Git.

### Security Checklist
- **[Mandatory]** DB Subnet Group contains **only Private Subnets** (Route Table has ZERO routes to any Internet Gateway `igw-*`).
- **[Mandatory]** All subnets inside the DB Subnet Group span **at least 2 Availability Zones** (`3` AZs for Multi-AZ DB Clusters).
- **[Mandatory]** Every RDS/Aurora resource launched in the subnet group sets **`PubliclyAccessible = false`** (`--no-publicly-accessible`).
- **[Mandatory]** DB Security Group permits ingress **only** on DB port (`5432`/`3306`) from specific App Security Group IDs or peered private CIDRs—**ZERO `0.0.0.0/0` inbound** and **ZERO SSH port `22`** (`WSC2024 Criterion C2`).
- **[Recommended]** Size each DB subnet to `/24` (or `/26` minimum) so Multi-AZ failovers, Blue/Green upgrades, and RDS Proxy scaling never hit IP exhaustion.
- **[Recommended]** Enable **VPC Flow Logs** (`ALL` traffic) on the VPC hosting the DB Subnet Group to audit accepted and rejected DB connection attempts.
- **[Optional]** Attach restrictive subnet **Network ACLs** allowing only App Subnet CIDRs to DB port `5432`/`3306` inbound and ephemeral ports (`1024-65535`) outbound for defense-in-depth.
- **[Competition-Specific]** Tag the DB Subnet Group (`Name`, `env`, `owner`) and **preserve existing competition VPCs/IGWs** (`WSC2024 Day 1`: create DB Subnet Group inside `Data-Processing-VPC`, do NOT create a new VPC!).

---

## 9. Monitoring

While DB Subnet Groups do not emit standalone CloudWatch metrics, you monitor the **underlying subnets, ENIs, and VPC traffic** supporting them:

| Telemetry Source | Metric / Log Field | Purpose & Alert Threshold |
|---|---|---|
| **Amazon VPC Flow Logs** | `srcaddr`, `dstaddr`, `dstport`, `action` (`ACCEPT`/`REJECT`) | Audits all connections targeting DB ENIs inside the DB Subnet Group; catches dropped packets caused by `DB-SG` or `NACL` blocks (`WSC2024 D1/D2`) |
| **EC2 Subnet IP Monitoring (CLI / Lambda Custom Metric)** | `AvailableIpAddressCount` per DB subnet | Alert if `< 15` free IPs remain in any DB subnet (`InsufficientAvailableIPs` prevention) |
| **Amazon RDS `DatabaseConnections`** | Count of active TCP sessions on DB ENI | Correlates connection spikes against app tier subnets (`App-SG`) |
| **AWS CloudTrail** | `CreateDBSubnetGroup`, `ModifyDBSubnetGroup`, `DeleteDBSubnetGroup`, `ModifyDBInstance` | Tracks who altered subnet memberships or attempted to toggle `PubliclyAccessible` |
| **AWS Config Rules** | `rds-instance-public-access-check`, `rds-multi-az-support` | Continuously detects non-compliant RDS instances placed in public subnets or flagged `PubliclyAccessible=true` |

### Key Monitoring CLI Commands

```bash
# Audit CloudTrail events modifying DB Subnet Groups in the last 24h
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ModifyDBSubnetGroup \
  --region us-east-1

# Check remaining free IPv4 addresses across all subnets in the DB Subnet Group
aws ec2 describe-subnets \
  --subnet-ids "$DB_SUB_A" "$DB_SUB_B" \
  --query "Subnets[*].{SubnetId:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,FreeIPs:AvailableIpAddressCount}" \
  --output table --region us-east-1
```

---

## 10. Verification

### Console Checks
1. **RDS -> Subnet groups -> `prod-private-db-subnets`**: Confirm **Status = `Complete`**, **VPC ID** matches target VPC, and **Subnets** list at least **2 distinct AZs**.
2. **VPC -> Subnets -> Route table tab** (for each listed subnet): Confirm **Routes** contain NO `igw-*` target (`local` only, or peering/TGW private routes only).
3. **RDS -> Databases -> `<DB_ID>` -> Connectivity & security**: Confirm **Publicly accessible = `No`**, **Subnet group = `prod-private-db-subnets`**, and VPC Security Group shows **no `0.0.0.0/0`**.

### CLI Verification Script

```bash
export AWS_REGION="us-east-1"
SUBNET_GROUP_NAME="prod-private-db-subnets"

# 1. Verify DB Subnet Group Status and AZ diversity (>= 2 AZs)
aws rds describe-db-subnet-groups \
  --db-subnet-group-name "$SUBNET_GROUP_NAME" \
  --query "DBSubnetGroups[0].{Status:SubnetGroupStatus,Vpc:VpcId,AZs:Subnets[*].SubnetAvailabilityZone.Name}" \
  --output json --region $AWS_REGION

# 2. Verify every subnet in the group has MapPublicIpOnLaunch=false and sufficient FreeIPs
SUBNET_IDS=$(aws rds describe-db-subnet-groups \
  --db-subnet-group-name "$SUBNET_GROUP_NAME" \
  --query "DBSubnetGroups[0].Subnets[*].SubnetIdentifier" \
  --output text --region $AWS_REGION)

aws ec2 describe-subnets \
  --subnet-ids $SUBNET_IDS \
  --query "Subnets[*].{Id:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock,FreeIPs:AvailableIpAddressCount,MapPub:MapPublicIpOnLaunch}" \
  --output table --region $AWS_REGION

# 3. Verify attached RDS instance resolves strictly to a Private RFC 1918 IP inside the VPC
RDS_HOST=$(aws rds describe-db-instances --db-instance-identifier day1-postgres --query "DBInstances[0].Endpoint.Address" --output text --region $AWS_REGION)
# Run inside VPC via SSM:
dig +short "$RDS_HOST"
```
**Expected Output**: `dig +short` resolves to a private IP inside your DB Subnet CIDR (e.g., `10.10.21.15`).
**Failure Indicators**: Resolves to a public IPv4 address (indicates `PubliclyAccessible=true`), `< 2` AZs listed, or `0.0.0.0/0 -> igw-*` present in the subnet's Route Table.

---

## 11. Troubleshooting

### Case 1: `DBSubnetGroupDoesNotCoverEnoughAZs` During Create or Modify
- **Symptom**: Creating an RDS instance, Multi-AZ cluster, or DB Subnet Group fails with `DBSubnetGroupDoesNotCoverEnoughAZs: DB Subnet Group doesn't meet availability zone coverage requirement`.
- **Diagnosis**: Selected subnets reside in only **1 Availability Zone**, or a 3-AZ **Multi-AZ DB Cluster** was given a 2-AZ subnet group.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-subnet-groups --db-subnet-group-name "$SUBNET_GROUP_NAME" --query "DBSubnetGroups[0].Subnets[*].{Id:SubnetIdentifier,AZ:SubnetAvailabilityZone.Name}" --region us-east-1
  ```
- **Root Cause**: Fewer than 2 distinct AZs (for standard RDS/Aurora) or fewer than 3 distinct AZs (for RDS Multi-AZ DB Cluster).
- **Fix**: Add a private subnet from another AZ (`us-east-1b` / `us-east-1c`) using `modify-db-subnet-group` (passing **both** existing and new subnet IDs).
- **Verification**: Re-run `describe-db-subnet-groups` and confirm `SubnetGroupStatus: Complete` with 2 (or 3) distinct AZ names.

### Case 2: `InvalidDBSubnetStateFault` When Removing a Subnet From a DB Subnet Group
- **Symptom**: Running `aws rds modify-db-subnet-group` fails with `Cannot remove subnet subnet-0aaa1111... because it is currently in use`.
- **Diagnosis**: Either an active RDS Primary, Multi-AZ Standby, Read Replica, or RDS Proxy ENI occupies that subnet—OR you forgot to include existing subnet IDs when trying to add a new subnet!
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-network-interfaces --filters "Name=subnet-id,Values=subnet-0aaa1111111111111" --query "NetworkInterfaces[*].{ENI:NetworkInterfaceId,Desc:Description,IP:PrivateIpAddress}" --region us-east-1
  ```
- **Root Cause**: `modify-db-subnet-group --subnet-ids` replaces the full list rather than appending; or a live DB resource still runs in the target subnet.
- **Fix**: To *add* subnets, include all currently used subnets plus the new ones. To *migrate off* a subnet intentionally, first move/failover the RDS instance out of that subnet (or snapshot + restore into a new DB Subnet Group), then remove the old subnet.
- **Verification**: Confirm `modify-db-subnet-group` succeeds and `describe-db-subnet-groups` lists the desired set.

### Case 3: Application Times Out Connecting to RDS Despite Valid Security Group (`PubliclyAccessible` / Missing Return Route)
- **Symptom**: App or external client hangs on TCP `5432`/`3306` timeout even though `DB-SG` allows the port.
- **Diagnosis**: Either `PubliclyAccessible=true` was set inside a private subnet (returning a public IP to external DNS without an IGW route), OR cross-VPC Peering/TGW return route is missing on the **DB Subnet Group's** private route table.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier day1-postgres --query "DBInstances[0].{Public:PubliclyAccessible,Subnets:DBSubnetGroup.Subnets[*].SubnetIdentifier}" --region us-east-1
  aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$DB_SUB_A" --region us-east-1
  ```
- **Root Cause**: Asymmetric route table (missing return route to App VPC CIDR via `pcx-*`/`tgw-*`) or mismatched `PubliclyAccessible` setting.
- **Fix**: Enforce `--no-publicly-accessible` on the RDS instance (`modify-db-instance --no-publicly-accessible --apply-immediately`), and add symmetric routes in the DB subnet route table for peered/TGW CIDRs.
- **Verification**: Run `nc -zv <RDS_ENDPOINT> 5432` from an app instance inside the VPC/peered VPC via SSM -> `Connection succeeded!`.

### Case 4: `InvalidDBSubnetGroupStateFault` When Deleting DB Subnet Group
- **Symptom**: `aws rds delete-db-subnet-group` fails with `Cannot delete the subnet group because at least one database instance still uses it`.
- **Diagnosis**: A lingering DB instance, Read Replica, RDS Proxy, or pending DB deletion still references the group.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --query "DBInstances[?DBSubnetGroup.DBSubnetGroupName=='$SUBNET_GROUP_NAME'].DBInstanceIdentifier" --region us-east-1
  aws rds describe-db-proxies --query "DBProxies[*].{Name:DBProxyName,Subnets:VpcSubnetIds}" --region us-east-1
  ```
- **Root Cause**: Dependency order violation during cleanup.
- **Fix**: Delete dependent RDS Proxies, Read Replicas, and DB instances/clusters first (`wait db-instance-deleted`), then delete the DB Subnet Group.
- **Verification**: `aws rds describe-db-subnet-groups --db-subnet-group-name "$SUBNET_GROUP_NAME"` returns `DBSubnetGroupNotFoundFault`.

---

## 12. Cost and Cleanup

### Pricing & Billing Traps
- **DB Subnet Group Cost**: **`$0.00/hr`**. Creating and maintaining DB Subnet Groups and VPC subnets incurs **zero direct AWS cost**.
- **Indirect Network Cost Traps**:
  - **Cross-AZ Data Transfer (`$0.01/GB` each direction = `$0.02/GB` round-trip)**: If your application in `us-east-1a` queries an RDS Primary sitting in `us-east-1b` (or a cross-AZ Read Replica), cross-AZ data transfer applies. Keep app tiers Multi-AZ and use **RDS Proxy** or **Aurora/Multi-AZ Cluster local AZ routing** to minimize chatty cross-AZ traffic.
  - **Idle Public IPv4 (`$0.005/hr` per public IP)**: Leaving `--publicly-accessible` enabled unnecessarily incurs AWS public IPv4 hourly fees—another reason private DB subnets + `--no-publicly-accessible` saves cost!

### Dependency-Ordered Safe Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Remove deletion protection & delete dependent RDS instance(s) first
aws rds modify-db-instance --db-instance-identifier day1-postgres --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier day1-postgres --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier day1-postgres --region $AWS_REGION

# 2. Delete DB Subnet Group (only succeeds after step 1 completes)
aws rds delete-db-subnet-group --db-subnet-group-name prod-private-db-subnets --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Region Check**: Always verify **`us-east-1`** before creating subnets or DB Subnet Groups.
- **Never Create Unsolicited VPCs in WSC2024 Day 1**: Use the pre-existing `Data-Processing-VPC` and pick **at least 2 AZ private subnets** inside it (`day1-postgres-subnets`).
- **Diagram & Architecture Exam Rule (`State M1`)**: Explicitly draw and label separate **Public**, **Private App**, and **Private DB** subnets spanning **2+ AZs** (`us-east-1a`, `us-east-1b`), showing the DB Subnet Group wrapping ONLY the Private DB Subnets with zero route to the Internet Gateway.
- **No Public Subnet Trap**: Even if a Security Group restricts port `5432`, placing RDS in a Public Subnet fails best-practice audits and creates severe SG-drift risk.
- **Rapid Creation One-Liner**:
  ```bash
  aws rds create-db-subnet-group --db-subnet-group-name <NAME> --db-subnet-group-description "Private Multi-AZ DB subnets" --subnet-ids <SUB_A> <SUB_B> --region us-east-1
  ```

---

## 14. Official References

- [Working with a DB instance in a VPC (DB Subnet Groups)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithDBSubnetGroups.html)
- [Amazon RDS VPC Scenarios & Network Security](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.Scenarios.html)
- [AWS CLI v2 Reference — `create-db-subnet-group`](https://docs.aws.amazon.com/cli/latest/reference/rds/create-db-subnet-group.html)
- [AWS CLI v2 Reference — `modify-db-subnet-group`](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-subnet-group.html)
- [AWS CLI v2 Reference — `delete-db-subnet-group`](https://docs.aws.amazon.com/cli/latest/reference/rds/delete-db-subnet-group.html)

---

**Related Docs**: [Amazon RDS](./amazon-rds.md) | [RDS Multi-AZ](./rds-multi-az.md) | [RDS Read Replicas](./rds-read-replicas.md) | [Subnets: Public & Private](../02-Networking/subnets-public-and-private.md) | [Security Groups](../02-Networking/security-groups.md)
