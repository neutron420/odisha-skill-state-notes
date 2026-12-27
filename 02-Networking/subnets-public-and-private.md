# Amazon VPC Subnets (Public, Private App, and Private DB)

## 1. Introduction

An **Amazon VPC Subnet** is a contiguous range of IP addresses partitioned from a VPC's CIDR block that lives strictly within a **single Availability Zone (AZ)**. Unlike traditional on-premises VLANs tied to physical switches, AWS subnets define fault-isolation boundaries and attach directly to a **Route Table** and a **Network ACL (NACL)**. Crucially, in AWS, a subnet is **not** inherently "public" or "private" because of its name tag or IP range — its classification is determined **exclusively by its associated Route Table**.

### Tier Classification & Exact Behavioral Difference

| Subnet Tier | Route Table Entries | Public IP Assigned? | Inbound Internet Access? | Outbound Internet Access? | Typical Workloads |
|---|---|---|---|---|---|
| **Public Subnet** | `local` + **`0.0.0.0/0 -> igw-<id>`** | Yes (ALB/NAT EIP or `MapPublicIpOnLaunch`) | **Yes** (if SG & NACL permit) | **Yes** (via IGW) | ALB, NLB, **NAT Gateway**, CloudFront custom origin, Bastion (legacy) |
| **Private App Subnet** | `local` + **`0.0.0.0/0 -> nat-<id>`** (+ optional `vpce-*`) | **No** (Private IP only) | **Blocked** (No IGW route, no public IP) | **Yes, Outbound-Only** (SNAT via NAT GW in Public Subnet) | EC2 app servers, ECS Fargate tasks, EKS worker nodes, VPC Lambda |
| **Private Isolated / DB Subnet** | **`local` ONLY** (+ optional S3/DDB `vpce-*`) | **No** (Private IP only) | **Blocked** | **Blocked** (AWS backbone endpoints only) | Amazon RDS, Aurora, ElastiCache, Amazon Redshift, EFS mount targets |

### Competition & General Use Cases
- **IndiaSkills 2025 District Module 2 (`B05`) & State Module 1 (`S1-05`)**: *Instances in private subnets need OS patches without assigning public IPs or opening SSH (`22`).* Solution: Keep instances in **Private Subnets** with no public IPs and restrictive Security Groups, and route outbound patching traffic (`0.0.0.0/0`) through a **NAT Gateway** residing in a Public Subnet (plus use SSM Session Manager for administration).
- **WorldSkills 2024 TP53 Day 1 & Day 2**: Placing ALBs in Public Subnets across 2+ AZs, ECS Fargate tasks / `DataProcessingAPP` / `DataExtractionAPP` / VPC-bound Lambda in Private App Subnets with NAT/VPC Endpoints, and PostgreSQL RDS / Aurora in Private DB Subnets (`PubliclyAccessible=false`, zero `0.0.0.0/0` SG rules, zero port `22`).
- **Multi-AZ Resilience (`State M1` Diagram Rules)**: Every competition diagram and live deployment separates `Public`, `Private App`, and `Private DB` tiers across at least two Availability Zones (`us-east-1a`, `us-east-1b`).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Traps |
|---|---|---|
| **Blast-Radius Isolation** | Compromise of a public-facing ALB cannot directly SSH/reach DB subnets protected by private routing + SG chaining | Misplacing a NAT Gateway inside a *Private* subnet silently breaks all private egress! |
| **High Availability** | Subnets map 1:1 to AZs, enabling Multi-AZ ALB failover, RDS Synchronous Standby, and per-AZ NAT redundancy | Placing a Lambda ENI inside a *Public* subnet STILL yields zero internet access because Lambda ENIs **never** get public IPs! |
| **Network ACL Control** | Coarse stateless subnet firewall boundary per tier | Changing a subnet's AZ or CIDR after creation is impossible — must create a new subnet |

### When to Use Each Tier vs. When NOT to Use
- **Use Public Subnets ONLY for** edge components that require direct public IP communication: **ALBs, internet-facing NLBs, and NAT Gateways** (which must live in a public subnet to reach the IGW).
- **Use Private App Subnets for** application compute (`EC2`, `ECS`, `EKS`, `Lambda`) that needs outbound internet patches/APIs or AWS service connectivity without exposing inbound internet sockets.
- **Use Private Isolated / DB Subnets for** databases (`RDS`, `Aurora`, `ElastiCache`, `Redshift`) that should NEVER initiate outbound connections to the public internet.
- **Do NOT put databases or backend application servers in Public Subnets**, and **do NOT enable `MapPublicIpOnLaunch`** on private subnets!

---

## 2. Architecture

### Multi-AZ Layout & Why Private Subnets Block Inbound Internet SSH (`B05` / `S1-05`)

Why is it physically impossible for an attacker (or admin) on the internet to initiate an inbound SSH (`TCP 22`) connection directly to an instance in a Private Subnet?
1. **No Public IP / No 1:1 IGW NAT Mapping**: Private subnet instances hold only RFC 1918 private IPs (e.g., `10.10.11.42`). The VPC's Internet Gateway maintains a 1:1 NAT table mapping public IPs/EIPs to private IPs; without a public IP, the IGW has zero target mapping for inbound internet packets.
2. **No `0.0.0.0/0 -> igw-*` Route**: Even if packets entered the VPC, the private subnet's Route Table routes `0.0.0.0/0` to a **NAT Gateway** (`nat-*`) or has no default route (`local` only). A NAT Gateway is stateful for *outbound-initiated* SNAT sessions only and **drops unsolicited inbound packets** from the internet.
3. **Defense-in-Depth Firewalling**: Private Security Groups (`App-SG`, `DB-SG`) allow ingress exclusively from upstream Security Groups (`ALB-SG`, `App-SG`) — never `0.0.0.0/0` and never TCP `22` (`WSC2024 C2`).

### Bidirectional Traffic Flow Across Multi-AZ Public & Private Subnets

```mermaid
flowchart LR
    Client["Internet User / Patch Repo"]
    IGW["Internet Gateway (igw-xxx)"]

    subgraph VPC["Amazon VPC (10.10.0.0/16 — us-east-1)"]
        subgraph AZA["AZ: us-east-1a"]
            PubA["Public Subnet 1a (10.10.1.0/24) | RT: 0.0.0.0/0 -> igw"]
            ALBA["ALB Node 1a + NAT GW 1a (EIP)"]
            AppA["Private App Subnet 1a (10.10.11.0/24) | RT: 0.0.0.0/0 -> nat-1a"]
            EC2A["App / ECS / Lambda (10.10.11.25 — No Public IP)"]
            DBA["Private DB Subnet 1a (10.10.21.0/24) | RT: local ONLY"]
            RDSA["RDS Primary (10.10.21.15)"]
        end

        subgraph AZB["AZ: us-east-1b"]
            PubB["Public Subnet 1b (10.10.2.0/24) | RT: 0.0.0.0/0 -> igw"]
            ALBB["ALB Node 1b + NAT GW 1b (EIP)"]
            AppB["Private App Subnet 1b (10.10.12.0/24) | RT: 0.0.0.0/0 -> nat-1b"]
            EC2B["App / ECS / Lambda (10.10.12.25 — No Public IP)"]
            DBB["Private DB Subnet 1b (10.10.22.0/24) | RT: local ONLY"]
            RDSB["RDS Standby (10.10.22.15)"]
        end
    end

    Client <-->|"1. Inbound HTTPS 443"| IGW
    IGW <-->|"Public RT"| ALBA
    IGW <-->|"Public RT"| ALBB
    ALBA -->|"2. Forward TCP 8080 (ALB-SG -> App-SG)"| EC2A
    ALBB -->|"2. Forward TCP 8080 (ALB-SG -> App-SG)"| EC2B
    EC2A <-->|"3. SQL TCP 5432 (App-SG -> DB-SG)"| RDSA
    RDSA <-->|"Sync Replication"| RDSB
    EC2A -->|"4. Patch Egress 443 -> NAT GW 1a -> SNAT"| ALBA
    ALBA -->|"Return Traffic via Stateful NAT"| EC2A
    PubA --- ALBA
    AppA --- EC2A
    DBA --- RDSA
    PubB --- ALBB
    AppB --- EC2B
    DBB --- RDSB
```

### Key Architectural Mechanics
- **Availability Zone Mapping**: A single subnet cannot span multiple AZs. Note that AZ *names* (`us-east-1a`) map randomly to physical AZ *IDs* (`use1-az1`, `use1-az2`) across different AWS accounts; inspect `AvailabilityZoneId` when aligning cross-account subnets for minimum latency!
- **Per-AZ Private Route Tables**: In Multi-AZ production architectures, `Private-App-1a` routes `0.0.0.0/0 -> nat-1a` (in Public-1a), while `Private-App-1b` routes `0.0.0.0/0 -> nat-1b` (in Public-1b). If you share a single NAT Gateway across both AZs in cost-sensitive labs, cross-AZ traffic works but incurs `$0.01/GB` cross-AZ data transfer and loses AZ-level egress fault isolation.

---

## 3. Prerequisites

- **AWS Account & Role**: `LabRole` or `HengHaTeamRole` in **`us-east-1`**.
- **Dependent Resources**:
  - Active Amazon VPC with non-overlapping CIDR (e.g., `10.10.0.0/16`) and DNS attributes enabled (`enableDnsSupport=true`, `enableDnsHostnames=true`).
  - Attached Internet Gateway (`igw-*`) for Public Subnets.
  - Allocated Elastic IP + NAT Gateway (inside a Public Subnet) if Private App Subnets require outbound internet access.
- **Required IAM Permissions**: `ec2:CreateSubnet`, `ec2:DescribeSubnets`, `ec2:ModifySubnetAttribute`, `ec2:DeleteSubnet`, `ec2:CreateTags`, `ec2:DescribeAvailabilityZones`, `ec2:AssociateRouteTable`.
- **Local Tools**: AWS CLI v2, SSM Session Manager plugin (`session-manager-plugin`) for accessing private instances without SSH.

---

## 4. AWS Console: Complete Implementation

1. **Confirm Region**: Verify **US East (N. Virginia) `us-east-1`** in the Console top-right bar.
2. **Open VPC Subnets**: Search `VPC` -> click **Subnets** in the left menu -> click **Create subnet**.
3. **Select VPC**: Pick your custom VPC (`prod-core-vpc` — `10.10.0.0/16`).
4. **Create All 6 Multi-AZ Tiered Subnets**:
   - **Subnet 1 (Public AZ-a)**:
     - **Subnet name**: `prod-public-1a`
     - **Availability Zone**: `us-east-1a`
     - **IPv4 subnet CIDR block**: `10.10.1.0/24`
   - Click **Add new subnet** and repeat for:
     - `prod-public-1b` | `us-east-1b` | `10.10.2.0/24`
     - `prod-private-app-1a` | `us-east-1a` | `10.10.11.0/24`
     - `prod-private-app-1b` | `us-east-1b` | `10.10.12.0/24`
     - `prod-private-db-1a` | `us-east-1a` | `10.10.21.0/24`
     - `prod-private-db-1b` | `us-east-1b` | `10.10.22.0/24`
   - Click **Create subnet**.
5. **Configure Public IPv4 Auto-Assign Settings (`ModifySubnetAttribute`)**:
   - Select `prod-private-app-1a`, `prod-private-app-1b`, `prod-private-db-1a`, `prod-private-db-1b` -> confirm **Auto-assign IP settings** (`Auto-assign public IPv4 address`) is **`No`** — *Why*: Private subnets must NEVER receive public IPs (`District M2 B05`).
   - Optionally select `prod-public-1a` / `prod-public-1b` -> **Actions** -> **Edit subnet settings** -> check **Enable auto-assign public IPv4 address** ONLY if launching public-facing EC2s without EIPs (leave unchecked if only ALB and NAT Gateways with EIPs reside there).
6. **Bind Each Tier to Its Correct Route Table** *(Crucial — this is what actually makes them Public vs Private!)*:
   - Open **Route tables** -> select `prod-public-rt` (which has `0.0.0.0/0 -> igw-xxx`) -> **Subnet associations** -> **Edit subnet associations** -> select `prod-public-1a` and `prod-public-1b` -> **Save associations**.
   - Select `prod-private-app-rt` (which has `0.0.0.0/0 -> nat-xxx` where the NAT GW sits inside `prod-public-1a`) -> associate `prod-private-app-1a` and `prod-private-app-1b`.
   - Select `prod-private-db-rt` (`local` route ONLY) -> associate `prod-private-db-1a` and `prod-private-db-1b`.
7. **Verify**: Click any subnet -> inspect the **Route table** tab -> confirm `prod-public-1a` shows `igw-*`, `prod-private-app-1a` shows `nat-*`, and `prod-private-db-1a` shows ONLY `local`.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Verify Availability Zones in `us-east-1`
```bash
export AWS_REGION="us-east-1"
aws ec2 describe-availability-zones --region $AWS_REGION \
  --query "AvailabilityZones[?State=='available'].{ZoneName:ZoneName,ZoneId:ZoneId}" --output table
```
- **What it does**: Confirms active Availability Zones and their physical Zone IDs (`use1-az*`) in `us-east-1`.

### Step 1: Create Multi-AZ Public, Private App, and Private DB Subnets
*(Assumes `$VPC_ID`, `$IGW_ID` already exist in `10.10.0.0/16`.)*
```bash
# Public Subnets (AZ-a and AZ-b)
PUB_SUB_A=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.1.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-public-1a},{Key=Tier,Value=public}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

PUB_SUB_B=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.2.0/24 --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-public-1b},{Key=Tier,Value=public}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

# Private App Subnets (AZ-a and AZ-b)
APP_SUB_A=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.11.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-app-1a},{Key=Tier,Value=private-app}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

APP_SUB_B=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.12.0/24 --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-app-1b},{Key=Tier,Value=private-app}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

# Private DB Subnets (AZ-a and AZ-b)
DB_SUB_A=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.21.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-db-1a},{Key=Tier,Value=private-db}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

DB_SUB_B=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.22.0/24 --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-db-1b},{Key=Tier,Value=private-db}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

echo "PUB=($PUB_SUB_A, $PUB_SUB_B) APP=($APP_SUB_A, $APP_SUB_B) DB=($DB_SUB_A, $DB_SUB_B)"
```
- **Captured variables**: `$PUB_SUB_A`, `$PUB_SUB_B`, `$APP_SUB_A`, `$APP_SUB_B`, `$DB_SUB_A`, `$DB_SUB_B`.

### Step 2: Explicitly Disable `MapPublicIpOnLaunch` on Private Subnets (Ensure Zero Public IP Leakage)
```bash
for s in "$APP_SUB_A" "$APP_SUB_B" "$DB_SUB_A" "$DB_SUB_B"; do
  aws ec2 modify-subnet-attribute --subnet-id "$s" --no-map-public-ip-on-launch --region $AWS_REGION
done
```
- **What it does**: Explicitly guarantees `MapPublicIpOnLaunch` is `false` on every private tier subnet (`District M2 B05`).

### Step 3: Place NAT Gateway in Public Subnet and Wire Behavioral Route Tables
```bash
# Public Route Table -> IGW
PUB_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --region $AWS_REGION \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-public-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id "$PUB_RT" --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID" --region $AWS_REGION
aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_SUB_A" --region $AWS_REGION
aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_SUB_B" --region $AWS_REGION

# Allocate EIP & Launch NAT Gateway inside PUBLIC subnet PUB_SUB_A (NEVER in a private subnet!)
EIP_ID=$(aws ec2 allocate-address --domain vpc --region $AWS_REGION --query 'AllocationId' --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id "$PUB_SUB_A" --allocation-id "$EIP_ID" --region $AWS_REGION \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=prod-nat-1a}]' \
  --query 'NatGateway.NatGatewayId' --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids "$NAT_ID" --region $AWS_REGION

# Private App Route Table -> NAT Gateway (Outbound-only patching/APIs)
APP_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --region $AWS_REGION \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-private-app-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id "$APP_RT" --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_ID" --region $AWS_REGION
aws ec2 associate-route-table --route-table-id "$APP_RT" --subnet-id "$APP_SUB_A" --region $AWS_REGION
aws ec2 associate-route-table --route-table-id "$APP_RT" --subnet-id "$APP_SUB_B" --region $AWS_REGION

# Private DB Route Table -> local ONLY (Zero internet egress!)
DB_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --region $AWS_REGION \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-private-db-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 associate-route-table --route-table-id "$DB_RT" --subnet-id "$DB_SUB_A" --region $AWS_REGION
aws ec2 associate-route-table --route-table-id "$DB_RT" --subnet-id "$DB_SUB_B" --region $AWS_REGION
```
- **What it does**: Creates the exact behavioral distinction between Public (`igw-*`), Private App (`nat-*`), and Private DB (`local` only).

### Step 4: Verify Subnet Behavior & Associations
```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --region $AWS_REGION \
  --query "Subnets[*].{Name:Tags[?Key=='Name']|[0].Value,AZ:AvailabilityZone,CIDR:CidrBlock,AutoPubIP:MapPublicIpOnLaunch,FreeIPs:AvailableIpAddressCount}" \
  --output table
```
- **Expected output**:
```text
----------------------------------------------------------------------------
|                              DescribeSubnets                             |
+------------+----------------+-----------+-----------+--------------------+
|     AZ     |   AutoPubIP    |   CIDR    |  FreeIPs  |       Name         |
+------------+----------------+-----------+-----------+--------------------+
| us-east-1a | False          | 10.10.1.0/24  | 250   | prod-public-1a     |
| us-east-1b | False          | 10.10.2.0/24  | 251   | prod-public-1b     |
| us-east-1a | False          | 10.10.11.0/24 | 251   | prod-private-app-1a|
| us-east-1b | False          | 10.10.12.0/24 | 251   | prod-private-app-1b|
| us-east-1a | False          | 10.10.21.0/24 | 251   | prod-private-db-1a |
| us-east-1b | False          | 10.10.22.0/24 | 251   | prod-private-db-1b |
+------------+----------------+-----------+-----------+--------------------+
```
*(Notice `prod-public-1a` dropped from 251 to 250 free IPs because the NAT Gateway consumed 1 ENI IP in `10.10.1.0/24`!)*

### Step 5: Cleanup
```bash
# 1. Delete NAT Gateway and wait until deleted before releasing EIP or deleting subnet
aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_ID" --region $AWS_REGION
aws ec2 wait nat-gateway-deleted --nat-gateway-ids "$NAT_ID" --region $AWS_REGION
aws ec2 release-address --allocation-id "$EIP_ID" --region $AWS_REGION
# 2. Delete all 6 subnets (only after all EC2/RDS/ALB/Lambda ENIs inside them are gone)
for s in "$PUB_SUB_A" "$PUB_SUB_B" "$APP_SUB_A" "$APP_SUB_B" "$DB_SUB_A" "$DB_SUB_B"; do
  aws ec2 delete-subnet --subnet-id "$s" --region $AWS_REGION
done
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Subnets are static logical IP partitions in the AWS VPC control plane (`pending` -> `available`) and do NOT have `Start`, `Stop`, or `Restart` operations.** You alter a subnet's behavioral tier dynamically (with zero downtime) by updating its **Route Table association** or its **`MapPublicIpOnLaunch` / `AssignIpv6AddressOnCreation`** attributes:

| Lifecycle Action | States / Transitions | Mechanism | Notes |
|---|---|---|---|
| **Create** | `pending` -> `available` | `CreateSubnet` | Automatically associates implicitly with VPC Main Route Table and Default NACL |
| **Change Tier (Public <-> Private)** | Immediate | `ReplaceRouteTableAssociation` | Swap between a Route Table with `igw-*` and one with `nat-*` / `local` |
| **Modify Attributes** | Immediate | `ModifySubnetAttribute` | Toggle `MapPublicIpOnLaunch`, `EnableResourceNameDnsARecordOnLaunch`, or `PrivateDnsHostnameTypeOnLaunch` |
| **Associate Custom NACL** | Immediate | `ReplaceNetworkAclAssociation` | Apply tier-specific stateless firewall rules |
| **Delete** | Deleted | `DeleteSubnet` | Requires zero ENIs (`available` or `in-use`) remaining inside the subnet |

---

## 7. Service-to-Service Integration

### Integration 1: Public Subnet (ALB) -> Private App Subnet (EC2 / ECS Fargate) -> Private DB Subnet (RDS)
- **Purpose**: Classic 3-tier Multi-AZ web/API architecture (`WSC2024 Day 2`, `State M1 S1-01`, `S1-19`).
- **Prerequisites**: ≥2 Public Subnets (ALB), ≥2 Private App Subnets (EC2/Fargate), ≥2 Private DB Subnets (`DBSubnetGroup`).
- **Network / Security**:
  - `ALB-SG` (Public): Inbound `443` from `0.0.0.0/0` (or CloudFront prefix list); Outbound `8080` to `App-SG`.
  - `App-SG` (Private App): Inbound `8080` **only from `ALB-SG`** (NO `0.0.0.0/0`, NO port `22`!); Outbound `5432` to `DB-SG` + `443` for AWS APIs.
  - `DB-SG` (Private DB): Inbound `5432` **only from `App-SG`**; `PubliclyAccessible=false`.
  - **NACL Check**: Private App NACL must allow TCP `8080` inbound from Public Subnet CIDRs (`10.10.1.0/24`, `10.10.2.0/24`) AND ephemeral TCP `1024-65535` outbound back to Public Subnet CIDRs!
- **Testing**: `curl -I https://<ALB_DNS>/health` returns `HTTP/2 200`, while `nc -zv <PRIVATE_DB_IP> 5432` from outside `App-SG` times out.

### Integration 2: Private App Subnet -> NAT Gateway (in Public Subnet) -> Internet (`District M2 B05`, `State M1 S1-05`) + SSM Session Manager
- **Purpose**: Enables private instances (`yum`/`apt`/`pip`/external webhooks) to fetch updates and allows admins to open interactive shells **without public IPs and without SSH port 22**.
- **Prerequisites**: NAT Gateway deployed in **Public Subnet**; Private App Route Table routes `0.0.0.0/0 -> nat-*`; EC2 IAM Role has `AmazonSSMManagedInstanceCore`.
- **CLI Verification Inside Private EC2 (via SSM)**:
```bash
aws ssm start-session --target "$INSTANCE_ID" --region us-east-1
# Inside the private session:
curl -s https://checkip.amazonaws.com    # Returns the NAT Gateway's Elastic IP!
sudo dnf update -y                       # OS patches succeed without public IP or SSH!
```

### Integration 3: Private App Subnet -> VPC Endpoints (Lambda in `Data-Ingestion-VPC`, ECS in `WSC2024 Day 2`)
- **Purpose**: AWS Lambda attached to a VPC (`Data-Ingestion-VPC`) or ECS Fargate tasks in Private Subnets **never receive public IPs**, even if mistakenly placed in a Public Subnet! To access DynamoDB, S3, ECR, or Logs privately, attach **S3/DynamoDB Gateway Endpoints** to the Private App Route Table and **Interface Endpoints (`ecr.api`, `ecr.dkr`, `logs`, `ssm`)** into the Private App Subnets.

### Multi-Tier Subnet Integration Diagram

```mermaid
flowchart LR
    Internet["Internet Client / Package Mirror"]
    IGW["Internet Gateway (igw-xxx)"]
    PubSub["Public Subnets (1a/1b) | ALB + NAT GW"]
    AppSub["Private App Subnets (1a/1b) | ECS / EC2 / VPC Lambda"]
    DBSub["Private DB Subnets (1a/1b) | RDS Multi-AZ"]
    VPCE["S3/DDB Gateway + SSM/ECR Interface Endpoints"]

    Internet <-->|"HTTPS 443"| IGW
    IGW <-->|"0.0.0.0/0 -> igw"| PubSub
    PubSub -->|"ALB -> App-SG (8080)"| AppSub
    AppSub -->|"App-SG -> DB-SG (5432)"| DBSub
    AppSub -->|"Outbound Patching (0.0.0.0/0 -> nat)"| PubSub
    AppSub <-->|"Private AWS Backbone (TCP 443)"| VPCE
```

---

## 8. Security and Encryption

- **Traffic Isolation by Subnet Routing**: Because Private App and Private DB subnets have **no route to an Internet Gateway**, internet-originated packets cannot route to them directly — enforcing structural perimeter isolation regardless of accidental OS firewall mistakes.
- **Zero Public IPs on Private Tiers**: Keep `MapPublicIpOnLaunch = false` on all Private App and Private DB subnets and `PubliclyAccessible = false` on all RDS/Aurora/Redshift clusters.
- **Stateless Subnet Firewalls (Network ACLs)**: Pair stateful Security Groups (ENI level) with Network ACLs (subnet level) to explicitly deny forbidden lateral movement (for example, denying Public Subnets direct TCP `5432`/`3306` access to Private DB Subnets so only Private App Subnets can talk to DBs!).
- **Encryption in Transit & At Rest**: Enable TLS on ALB (`HTTPS:443`), RDS (`rds.force_ssl=1`), and VPC Endpoint APIs (`443`); enable KMS encryption on RDS, EBS, S3, and VPC Flow Logs captured per subnet.

### Security Checklist
- **[Mandatory]** Never attach an `igw-*` route to Private App or Private DB subnet route tables; only Public Subnets route `0.0.0.0/0 -> igw-*`.
- **[Mandatory]** Keep `MapPublicIpOnLaunch = false` on all Private Subnets (`District M2 B05`, `State M1 S1-05`).
- **[Mandatory]** Eliminate all inbound SSH (`22`) and `0.0.0.0/0` rules on Private App and Private DB Security Groups; use **AWS Systems Manager Session Manager** instead (`WSC2024 C2`).
- **[Recommended]** Deploy separate Custom Route Tables per tier (and per AZ for Private App NAT routing) rather than relying on the VPC Main Route Table.
- **[Recommended]** Apply a custom Network ACL to Private DB Subnets allowing TCP `5432`/`3306` **only from Private App Subnet CIDRs** plus ephemeral return ports.
- **[Optional]** Enable **VPC Flow Logs** directly on high-risk Public or DB Subnets if granular per-subnet log streams are desired in addition to VPC-level logging.
- **[Competition-Specific]** Always distribute subnets across **≥2 Availability Zones** (`us-east-1a`, `us-east-1b`) for ALB, RDS DB Subnet Groups, and ECS/EKS scoring criteria (`State M1` physical diagrams & `WSC2024` reliability).

---

## 9. Monitoring

- **Subnet IP Availability Monitoring**: Monitor `AvailableIpAddressCount` via `describe-subnets` or AWS IPAM / CloudWatch custom metrics to prevent ENI exhaustion during Auto Scaling bursts.
- **Subnet-Scoped VPC Flow Logs**: Enable Flow Logs at the VPC or individual Subnet level (`create-flow-logs --resource-type Subnet`) and filter by subnet ID (`interface-id` or subnet CIDR) in CloudWatch Logs Insights to verify that zero internet-routed packets hit Private DB subnets (`REJECT` spikes).
- **NAT Gateway & ALB Health Metrics per Subnet AZ**: Monitor `NATGateway.ErrorPortAllocation` and `ALB.UnHealthyHostCount` across AZs to detect single-subnet routing or NACL breaks immediately.
- **AWS CloudTrail Auditing**: Tracks `CreateSubnet`, `DeleteSubnet`, `ModifySubnetAttribute`, `AssociateRouteTable`, and `ReplaceNetworkAclAssociation`.

---

## 10. Verification

### AWS Console Verification
1. **VPC** -> **Subnets** -> check every subnet:
   - Public subnets sit in `us-east-1a` and `us-east-1b` and show **Route table** containing `0.0.0.0/0 -> igw-*`.
   - Private App subnets show **Auto-assign public IPv4 address: No** and **Route table** containing `0.0.0.0/0 -> nat-*`.
   - Private DB subnets show **Auto-assign public IPv4 address: No** and **Route table** containing ONLY `local` (plus optional Gateway Endpoint `vpce-*`).
2. Verify **Network ACL** tab on each subnet allows both inbound service ports AND outbound/inbound ephemeral ports (`1024-65535`).

### AWS CLI Verification Commands
```bash
# 1. Inspect every subnet's AZ, CIDR, Public-IP flag, and free IP count
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query "Subnets[*].{Name:Tags[?Key=='Name']|[0].Value,ID:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock,PubIP:MapPublicIpOnLaunch,Free:AvailableIpAddressCount}" \
  --output table

# 2. Verify exact Route Table target (igw vs nat vs local-only) for every subnet
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query "RouteTables[*].{RT:Tags[?Key=='Name']|[0].Value,Subnets:Associations[*].SubnetId,Routes:Routes[*].{Dest:DestinationCidrBlock,GW:GatewayId,NAT:NatGatewayId}}" \
  --output json

# 3. Verify private instance has NO public IP and reaches internet via NAT Gateway EIP (via SSM)
aws ec2 describe-instances --instance-ids "$PRIV_EC2_ID" --region us-east-1 \
  --query "Reservations[0].Instances[0].{PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,Subnet:SubnetId}"
```
- **Healthy Expected Output**: `PublicIP: null` on private EC2; `curl -s https://checkip.amazonaws.com` inside SSM session returns the NAT Gateway's EIP; `nc -zv <PRIVATE_EC2_PUBLIC_OR_PRIVATE> 22` from external internet fails immediately.

---

## 11. Troubleshooting

### Case 1: Private Subnet Instances Cannot Download OS Patches or Reach External APIs (`District M2 B05`)
- **Symptom**: `dnf update` or `curl https://aws.amazon.com` from a private EC2 instance times out (`Connection timed out`).
- **Diagnosis**: Private subnet lacks a valid NAT Gateway path, OR the NAT Gateway itself was mistakenly launched inside a **Private** subnet instead of a **Public** subnet!
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$APP_SUB_A" --region us-east-1
aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=$VPC_ID" --query "NatGateways[*].{Id:NatGatewayId,State:State,Subnet:SubnetId}" --region us-east-1
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$NAT_SUBNET_ID" --region us-east-1
```
- **Root Cause**: Most frequent competition error: placing the NAT Gateway in a Private subnet (`0.0.0.0/0 -> nat-*` loop or no `igw-*` route), OR forgetting `0.0.0.0/0 -> nat-*` on the Private App Route Table, OR missing ephemeral `1024-65535` inbound on the Public Subnet's NACL.
- **Fix**: Delete the misplaced NAT Gateway -> create a new NAT Gateway in a **Public Subnet** (`0.0.0.0/0 -> igw-*`) -> point the Private App Route Table `0.0.0.0/0` to the new `nat-*` -> verify Security Group outbound `443`/`80` and NACL rules.
- **Verification**: `curl -I https://aws.amazon.com` from SSM session returns `HTTP/2 200`.

### Case 2: AWS Lambda Placed in a "Public Subnet" Still Cannot Reach the Internet or DynamoDB
- **Symptom**: A Lambda function bound to `Data-Ingestion-VPC` (`WSC2024 Day 1`) times out connecting to external HTTPS endpoints or DynamoDB even though it was attached to Public Subnets!
- **Diagnosis**: Engineer assumed placing Lambda inside a Public Subnet gives it internet access.
- **Diagnostic Commands**:
```bash
aws lambda get-function-configuration --function-name "$FN_NAME" --region us-east-1 --query "VpcConfig"
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1
```
- **Root Cause**: **AWS Lambda Hyperplane ENIs NEVER receive public IPv4 addresses**, even in a Public Subnet! Because `igw-*` requires a public IP for 1:1 NAT, the IGW drops Lambda packets!
- **Fix**: Attach Lambda strictly to **Private App Subnets** (`0.0.0.0/0 -> nat-*` for internet access) AND add **S3 & DynamoDB Gateway VPC Endpoints** to that Private Route Table for zero-cost AWS API access.
- **Verification**: Lambda invocation completes in milliseconds without timeout.

### Case 3: Public EC2 Instance or ALB Unreachable From Internet Despite `0.0.0.0/0 -> igw-*` Route
- **Symptom**: `curl https://<PUBLIC_IP>` hangs indefinitely.
- **Diagnosis**: Subnet has `igw-*` route, OR instance lacks a public IP, OR NACL blocks ephemeral return traffic (`1024-65535`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-instances --instance-ids "$PUB_EC2_ID" --region us-east-1 --query "Reservations[0].Instances[0].{PubIP:PublicIpAddress,Subnet:SubnetId,SGs:SecurityGroups[*].GroupId}"
aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=$PUB_SUB_A" --region us-east-1
```
- **Root Cause**: Either `MapPublicIpOnLaunch` was `false` and no EIP was attached, OR a custom NACL allowed inbound `443` without allowing outbound ephemeral ports `1024-65535` (stateless!).
- **Fix**: Associate an Elastic IP (or launch behind an internet-facing ALB) AND add outbound NACL rule permitting TCP `1024-65535` to `0.0.0.0/0`.
- **Verification**: `curl -I http://<PUBLIC_IP>` returns `HTTP/1.1 200 OK`.

### Case 4: `InvalidParameterValue: DB Subnet Group doesn't meet availability zone coverage requirement`
- **Symptom**: Creating an Amazon RDS or Aurora instance fails during subnet group selection.
- **Diagnosis**: Both selected subnets belong to the **same** Availability Zone (`us-east-1a`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-subnets --subnet-ids "$DB_SUB_A" "$DB_SUB_B" --region us-east-1 --query "Subnets[*].{Id:SubnetId,AZ:AvailabilityZone}"
```
- **Root Cause**: RDS DB Subnet Groups strictly require subnets in **at least two distinct Availability Zones**.
- **Fix**: Recreate the second DB subnet in `us-east-1b` (`10.10.22.0/24`) and update the DB Subnet Group.
- **Verification**: `aws rds create-db-subnet-group` succeeds with `SubnetGroupStatus: Complete`.

---

## 12. Cost and Cleanup

- **Subnets & Route Tables**: `$0.00/hour` (no charge for creating public or private subnets).
- **Associated Tier Costs**:
  - **NAT Gateway (required for Private App egress)**: `~$0.045/hr` (`~$32.40/mo` per AZ) + `$0.045/GB`. Sharing 1 NAT Gateway vs 1 per AZ saves `$32.40/mo` in low-budget competition labs (watch Cost Ratio `[CR]`), while Multi-AZ production uses 1 NAT Gateway per AZ (`$64.80/mo` for 2 AZs) to prevent cross-AZ traffic charges (`$0.01/GB`) and single-AZ failure.
  - **S3 / DynamoDB Gateway Endpoints**: `$0.00` — always prefer them over NAT Gateways for S3/DynamoDB traffic!
  - **Public IPv4**: `$0.005/hr` per Public IP/EIP (`~$3.60/mo`). Keeping Private Subnets free of Public IPs eliminates these charges.
- **Cleanup**: Delete compute/RDS/ALB resources -> delete NAT Gateways (`wait nat-gateway-deleted`) -> release EIPs -> delete custom Route Table associations -> delete Subnets (`aws ec2 delete-subnet`).

---

## 13. Competition Quick Notes

- **Golden Subnet Rule**: Only the **Route Table** defines Public (`0.0.0.0/0 -> igw-*`) vs Private App (`0.0.0.0/0 -> nat-*`) vs Private DB (`local` only). Never trust a subnet `Name` tag blindly during Day 3 troubleshooting!
- **Why Private Subnets Block SSH (`District M2 B05` & `State M1 S1-05`)**: No route to `igw-*` + no public IPv4 address + Security Group denies `22` / `0.0.0.0/0`. Patch via **NAT Gateway** (placed in a **Public** subnet!) and administer via **SSM Session Manager**.
- **Lambda Trap**: VPC-attached Lambda ENIs **never** get public IPs — always attach Lambdas (`Data-Ingestion-VPC` on WSC2024 Day 1) to **Private Subnets** with Gateway Endpoints / NAT Gateway!
- **Rapid Audit One-Liner (Shows Every Subnet + Its Associated Route Table & Default Route Target)**:
```bash
aws ec2 describe-route-tables --region us-east-1 --query "RouteTables[*].{RT:RouteTableId,Name:Tags[?Key=='Name']|[0].Value,Subnets:Associations[*].SubnetId,DefaultTarget:Routes[?DestinationCidrBlock=='0.0.0.0/0']|[0].{GW:GatewayId,NAT:NatGatewayId,TGW:TransitGatewayId}}" --output table
```
- **Checklist**:
  - [ ] Multi-AZ layout (`us-east-1a` & `us-east-1b`) for Public, Private App, and Private DB tiers
  - [ ] NAT Gateway placed inside **Public** subnet, NOT Private subnet
  - [ ] `MapPublicIpOnLaunch = false` on all Private App & Private DB subnets
  - [ ] Zero SSH (`22`) and zero `0.0.0.0/0` inbound on Private SGs (`WSC2024 C2`)
  - [ ] S3 & DynamoDB Gateway Endpoints attached to Private Route Tables

---

## 14. Official References

- [Subnets for your VPC — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Subnet route tables — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-routing.html)
- [NAT gateways — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [AWS CLI v2 `create-subnet` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-subnet.html)
- [AWS CLI v2 `modify-subnet-attribute` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/modify-subnet-attribute.html)
