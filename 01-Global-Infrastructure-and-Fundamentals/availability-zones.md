# Availability Zones

## 1. Introduction

An **Availability Zone (AZ)** is one or more discrete, physically separated data center facilities within a single [AWS Region](./aws-regions.md), engineered with independent power substations, redundant generators, separate cooling plants, independent physical security, and separate flood-plain/seismic siting. All Availability Zones within a Region are interconnected through redundant, high-bandwidth, ultra-low-latency (typically `< 2 ms` RTT), encrypted metro fiber networks.

### Purpose and Real-World Examples
- **Fault Domain Isolation (`District M1 A02`, `A06`)**: If a substation failure, fire, fiber cut, or localized storm disables `use1-az1`, workloads deployed across `use1-az2` and `use1-az4` continue serving traffic uninterrupted.
- **Low-Latency Synchronous Replication**: Because AZs are separated by enough distance (up to ~100 km / 60 miles) to survive localized disasters yet close enough for sub-2 ms fiber RTT, stateful systems such as Amazon RDS Multi-AZ and Amazon Aurora perform **synchronous** cross-AZ writes without crippling application throughput.
- **Real-World Example (`us-east-1`)**: The `us-east-1` (N. Virginia) Region operates **6 Availability Zones** (`use1-az1` through `use1-az6`), enabling Application Load Balancers, Auto Scaling Groups, ECS Fargate services, and Multi-AZ databases to survive an entire facility outage automatically.

### Competition & Production Use Cases
- **`District M1 A02` (Regions & AZs Resilience)**: Organizing infrastructure into physically separate, low-latency Availability Zones within Regions isolates failures while keeping inter-node latency minimal.
- **`District M1 A06` (Multi-AZ High Availability)**: Designing across multiple failure domains eliminates single points of failure (SPOFs) using redundancy across compute instances, NAT Gateways, Load Balancers, and database replicas.
- **`State M1 S1-01` & `S1-09` (OLTP Multi-AZ + Read Replica)**: Keeping RDS Multi-AZ enabled for the OLTP primary database guarantees automatic synchronous failover, while offloading analytical queries to a Read Replica prevents read contention.
- **WSC2024 Day 1 & Day 2**: Pre-existing VPCs (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`) and ECS Fargate services (`minTasks >= 2`) must span at least two Availability Zones (`DB Subnet Group >= 2 AZs`, ALB `>= 2 AZs`).

### Advantages and Disadvantages

| Architecture Choice | Advantages | Disadvantages / Trade-offs |
|---|---|---|
| **Multi-AZ Deployment** | Eliminates zonal SPOFs; enables automatic ALB/RDS/ECS failover; supports zero-downtime AZ maintenance | Doubles baseline compute/NAT/DB cost (RDS Multi-AZ, per-AZ NAT Gateway); cross-AZ traffic incurs `$0.01/GB` per direction (`$0.02/GB` round trip) |
| **Single-AZ Deployment** | Lowest Cost Ratio (`[CR]`) and zero cross-AZ network transfer fees for non-critical dev/test jobs | Total downtime if that single AZ experiences capacity exhaustion, hardware maintenance, or power/network disruption |

### When to Use Multi-AZ vs. Single-AZ
- **Use Multi-AZ** for: Production web/API tiers behind ALB/NLB, RDS/Aurora primary databases, NAT Gateways serving production private subnets (`District M2 B30`), ECS Fargate/EC2 Auto Scaling (`min >= 2`), and VPC Interface Endpoints.
- **Use Single-AZ** only for: Short-lived dev/sandbox experiments, non-critical batch processing jobs that can safely restart from S3/SQS checkpoints, or ultra-low-latency tightly-coupled HPC nodes explicitly placed in a Cluster Placement Group (within 1 AZ).

---

## 2. Architecture

### AZ Isolation & Internal Topology
1. **Independent Physical Infrastructure**: Each AZ sits on independent utility feeds, backup battery/diesel systems, and metro network paths so no single physical event knocks out two AZs simultaneously.
2. **AZ Names vs. AZ IDs (Critical Multi-Account Concept)**:
   - **AZ Name** (e.g., `us-east-1a`, `us-east-1b`, `us-east-1c`): AWS independently and randomly maps AZ Names to physical facilities for each AWS account to distribute customer workloads evenly and prevent everyone from overloading `us-east-1a`. Consequently, **Account A's `us-east-1a` may be Account B's `us-east-1c`**.
   - **AZ ID** (e.g., `use1-az1`, `use1-az2`, `use1-az4`, `use1-az5`, `use1-az6`): A **globally consistent identifier** representing the exact same physical Availability Zone across **every AWS account**.
   - **Why AZ IDs Matter**: When sharing subnets across accounts via AWS Resource Access Manager (RAM), peering latency-sensitive cross-account workloads, or avoiding older constrained AZs (in `us-east-1`, **`use1-az3` / often mapped as `us-east-1e`** historically lacks support for newer EC2 families and EKS control-plane ENIs), you MUST verify **AZ IDs**, not AZ Names!
3. **Zonal vs. Regional Services**:
   - **Strictly Zonal Resources**: EC2 instances, **Amazon EBS volumes** (cannot mount to an EC2 instance in another AZ!), VPC Subnets, NAT Gateways, and RDS Primary/Standby instances.
   - **Multi-AZ / Regional Resources**: Amazon S3 (automatically replicates across `>= 3` AZs), Amazon DynamoDB (automatically replicates across `3` AZs), Amazon EFS (regional mount targets per AZ), AWS Lambda, and ALB/NLB nodes.

```mermaid
flowchart TD
    Internet["Internet Clients"] -->|"HTTPS 443"| ALB["Application Load Balancer (Cross-AZ Nodes)"]

    subgraph Region["AWS Region: us-east-1"]
        subgraph AZ1["AZ-1: Name us-east-1a | Physical ID use1-az1"]
            Pub1["Public Subnet 10.10.1.0/24 (ALB Node + NAT GW-1)"]
            App1["Private App Subnet 10.10.11.0/24 (EC2 / ECS Tasks)"]
            DB1["Private DB Subnet 10.10.21.0/24 (RDS Multi-AZ Primary)"]
            App1 -->|"Local AZ Route 0.0.0.0/0"| Pub1
        end

        subgraph AZ2["AZ-2: Name us-east-1b | Physical ID use1-az2"]
            Pub2["Public Subnet 10.10.2.0/24 (ALB Node + NAT GW-2)"]
            App2["Private App Subnet 10.10.12.0/24 (EC2 / ECS Tasks)"]
            DB2["Private DB Subnet 10.10.22.0/24 (RDS Multi-AZ Synchronous Standby)"]
            App2 -->|"Local AZ Route 0.0.0.0/0"| Pub2
        end
    end

    ALB -->|"Zone-Aware Target Routing"| App1
    ALB -->|"Zone-Aware Target Routing"| App2
    App1 -->|"TCP 5432"| DB1
    App2 -->|"TCP 5432"| DB1
    DB1 <-->|"Synchronous Replication (< 2 ms Fiber)"| DB2
```

---

## 3. Prerequisites

- **Account & Role Context**:
  - **IndiaSkills / AWS Academy**: `LabRole` (`us-east-1`).
  - **WorldSkills 2024 TP53**: `HengHaTeamRole` (`us-east-1`); remember on Day 1 you must use pre-existing VPCs (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`) and inspect which subnets/AZs already exist rather than creating unauthorized extra VPCs!
- **Default Region**: `us-east-1` (`N. Virginia`).
- **Required IAM Permissions**:
  - `ec2:DescribeAvailabilityZones`, `ec2:DescribeSubnets`, `ec2:CreateSubnet`, `ec2:CreateRouteTable`, `ec2:AssociateRouteTable`, `ec2:AllocateAddress`, `ec2:CreateNatGateway`, `ec2:CreateRoute`.
  - `rds:CreateDBSubnetGroup`, `rds:CreateDBInstance`, `rds:ModifyDBInstance`, `rds:RebootDBInstance`.
  - `elasticloadbalancing:CreateLoadBalancer`, `elasticloadbalancing:SetSubnets`.
- **Dependent Resources**: An existing VPC with non-overlapping CIDR blocks (e.g., `10.10.0.0/16` split cleanly across `>= 2` AZs) and an attached Internet Gateway (`igw-...`).
- **Local CLI Tools**: AWS CLI v2, `jq`, `dig`/`nslookup`.

---

## 4. AWS Console: Complete Implementation

### Task A: Inspect Account AZ Names vs. Physical AZ IDs
1. Open the AWS Console, verify **`N. Virginia (us-east-1)`**, and search for **`VPC`**.
2. In the left navigation panel, click **Subnets**. Look at existing subnets or click **Create subnet** to inspect the **Availability Zone** dropdown.
   - Notice each entry displays both the Account AZ Name and the Physical AZ ID, e.g., **`us-east-1a (use1-az4)`** and **`us-east-1b (use1-az6)`**.
   - *Why*: Avoid selecting `use1-az3` (often mapped to `us-east-1e`) for EKS clusters or newer Graviton/Nitro EC2 instance families, and match AZ IDs when linking cross-account subnets.

### Task B: Build Multi-AZ Subnets, Per-AZ NAT Gateways, and RDS Multi-AZ
1. **Create Multi-AZ Subnets (`VPC -> Subnets -> Create subnet`)**:
   - Select `<VPC_ID>`.
   - Create `Pub-AZ1` in `us-east-1a` (`10.10.1.0/24`) and `Pub-AZ2` in `us-east-1b` (`10.10.2.0/24`).
   - Create `PrivApp-AZ1` in `us-east-1a` (`10.10.11.0/24`) and `PrivApp-AZ2` in `us-east-1b` (`10.10.12.0/24`).
   - Create `PrivDB-AZ1` in `us-east-1a` (`10.10.21.0/24`) and `PrivDB-AZ2` in `us-east-1b` (`10.10.22.0/24`).
2. **Deploy Per-AZ NAT Gateways (`VPC -> NAT gateways -> Create NAT gateway`)**:
   - Create `NAT-AZ1` inside `Pub-AZ1` with Connectivity type **Public** and an allocated **Elastic IP**.
   - Create `NAT-AZ2` inside `Pub-AZ2` with a second **Elastic IP**.
   - *Why*: If you deploy only one NAT Gateway in AZ-1 and route both AZ-1 and AZ-2 private subnets to it, an AZ-1 failure breaks AZ-2 outbound access AND every gigabyte from AZ-2 pays cross-AZ transfer (`$0.02/GB` round trip).
3. **Create Separate Per-AZ Private Route Tables (`VPC -> Route tables`)**:
   - `PrivApp-RT-AZ1`: Route `0.0.0.0/0 -> NAT-AZ1`, associated strictly with `PrivApp-AZ1`.
   - `PrivApp-RT-AZ2`: Route `0.0.0.0/0 -> NAT-AZ2`, associated strictly with `PrivApp-AZ2`.
4. **Create Multi-AZ DB Subnet Group & RDS Multi-AZ Instance (`RDS -> Subnet groups -> Create DB subnet group`)**:
   - Name: `prod-db-subnet-group`, VPC: `<VPC_ID>`.
   - Under **Availability Zones**, select **both** `us-east-1a` and `us-east-1b`, and add `PrivDB-AZ1` and `PrivDB-AZ2`.
   - During **RDS -> Create database**, under **Availability & durability**, select **Multi-AZ DB instance** (creates a synchronous standby in the second AZ) or **Multi-AZ DB cluster** (2 readable standbys across 3 AZs).

---

## 5. AWS CLI: Complete Implementation

### 5.1 Discover AZ Names, Physical AZ IDs, and Capabilities
```bash
# Set region context
aws configure set region us-east-1

# Map Account AZ Names to Globally Consistent Physical AZ IDs
aws ec2 describe-availability-zones \
  --region us-east-1 \
  --filters "Name=opt-in-status,Values=opt-in-not-required" \
  --query "AvailabilityZones[*].{AZ_Name:ZoneName,AZ_ID:ZoneId,State:State,ZoneType:ZoneType}" \
  --output table
```
- **What it does**: Lists all standard Availability Zones in `us-east-1`, showing your account's specific mapping from `ZoneName` (`us-east-1a`..`1f`) to the physical `ZoneId` (`use1-az1`..`use1-az6`) and operational `State`.
- **Expected output**:
```text
-------------------------------------------------------------------------
|                       DescribeAvailabilityZones                       |
+------------+------------+------------+--------------------------------+
|   AZ_ID    |  AZ_Name   |   State    |           ZoneType             |
+------------+------------+------------+--------------------------------+
|  use1-az4  |  us-east-1a|  available |  availability-zone             |
|  use1-az6  |  us-east-1b|  available |  availability-zone             |
|  use1-az1  |  us-east-1c|  available |  availability-zone             |
|  use1-az2  |  us-east-1d|  available |  availability-zone             |
|  use1-az3  |  us-east-1e|  available |  availability-zone             |
|  use1-az5  |  us-east-1f|  available |  availability-zone             |
+------------+------------+------------+--------------------------------+
```
*(Notice how `ZoneId` vs `ZoneName` differs per account! Capture two reliable AZ IDs such as `use1-az1` and `use1-az2` or `use1-az4` and `use1-az6`.)*

```bash
# Verify whether a specific instance type (e.g., t3.micro or m6i.large) is offered in every AZ
aws ec2 describe-instance-type-offerings \
  --location-type availability-zone \
  --filters "Name=instance-type,Values=t3.micro,m6i.large" \
  --region us-east-1 \
  --query "InstanceTypeOfferings[*].{Type:InstanceType,AZ:Location}" \
  --output table
```

### 5.2 Create Multi-AZ Subnets & Per-AZ NAT Gateways (Targeting Safe AZ IDs)
```bash
VPC_ID="<VPC_ID>"
AZ_ID_1="use1-az1"
AZ_ID_2="use1-az2"

# Create Public Subnets using --availability-zone-id for deterministic physical placement
PUB_SUB_1=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.1.0/24 --availability-zone-id "$AZ_ID_1" --region us-east-1 --query "Subnet.SubnetId" --output text)
PUB_SUB_2=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.2.0/24 --availability-zone-id "$AZ_ID_2" --region us-east-1 --query "Subnet.SubnetId" --output text)

# Create Private App and Private DB Subnets across the same two physical AZ IDs
APP_SUB_1=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.11.0/24 --availability-zone-id "$AZ_ID_1" --region us-east-1 --query "Subnet.SubnetId" --output text)
APP_SUB_2=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.12.0/24 --availability-zone-id "$AZ_ID_2" --region us-east-1 --query "Subnet.SubnetId" --output text)
DB_SUB_1=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.21.0/24 --availability-zone-id "$AZ_ID_1" --region us-east-1 --query "Subnet.SubnetId" --output text)
DB_SUB_2=$(aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block 10.10.22.0/24 --availability-zone-id "$AZ_ID_2" --region us-east-1 --query "Subnet.SubnetId" --output text)

# Allocate EIPs and provision one NAT Gateway per AZ
EIP_1=$(aws ec2 allocate-address --domain vpc --region us-east-1 --query "AllocationId" --output text)
EIP_2=$(aws ec2 allocate-address --domain vpc --region us-east-1 --query "AllocationId" --output text)

NAT_1=$(aws ec2 create-nat-gateway --subnet-id "$PUB_SUB_1" --allocation-id "$EIP_1" --region us-east-1 --query "NatGateway.NatGatewayId" --output text)
NAT_2=$(aws ec2 create-nat-gateway --subnet-id "$PUB_SUB_2" --allocation-id "$EIP_2" --region us-east-1 --query "NatGateway.NatGatewayId" --output text)

aws ec2 wait nat-gateway-available --nat-gateway-ids "$NAT_1" "$NAT_2" --region us-east-1
```
- **Capture**: `<PUB_SUB_1>`, `<PUB_SUB_2>`, `<APP_SUB_1>`, `<APP_SUB_2>`, `<DB_SUB_1>`, `<DB_SUB_2>`, `<EIP_1>`, `<EIP_2>`, `<NAT_1>`, `<NAT_2>`.
- **Why `--availability-zone-id`**: Guarantees deterministic physical placement across accounts and avoids `us-east-1e` (`use1-az3`) surprises!

### 5.3 Associate Per-AZ Private Route Tables & Configure Multi-AZ RDS Subnet Group
```bash
# Create isolated private route tables per AZ so traffic never crosses AZs to reach NAT
RT_APP_1=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --region us-east-1 --query "RouteTable.RouteTableId" --output text)
RT_APP_2=$(aws ec2 create-route-table --vpc-id "$VPC_ID" --region us-east-1 --query "RouteTable.RouteTableId" --output text)

aws ec2 create-route --route-table-id "$RT_APP_1" --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_1" --region us-east-1
aws ec2 create-route --route-table-id "$RT_APP_2" --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_2" --region us-east-1

aws ec2 associate-route-table --route-table-id "$RT_APP_1" --subnet-id "$APP_SUB_1" --region us-east-1
aws ec2 associate-route-table --route-table-id "$RT_APP_2" --subnet-id "$APP_SUB_2" --region us-east-1

# Create Multi-AZ DB Subnet Group
aws rds create-db-subnet-group \
  --db-subnet-group-name "multi-az-db-subnets" \
  --db-subnet-group-description "Multi-AZ private DB subnets in us-east-1" \
  --subnet-ids "$DB_SUB_1" "$DB_SUB_2" \
  --region us-east-1

# Upgrade an existing Single-AZ RDS instance to Multi-AZ (triggers snapshot + standby provisioning)
aws rds modify-db-instance \
  --db-instance-identifier "<DB_INSTANCE_ID>" \
  --multi-az \
  --apply-immediately \
  --region us-east-1
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Availability Zones themselves are continuously operating AWS physical infrastructure; customers cannot start, stop, or disable standard Availability Zones. Operational lifecycle actions apply to **zonal and Multi-AZ resources placed inside AZs**:

1. **AWS-Managed AZ Operational States**:
   - `available` (normal operations) -> `information` -> `impaired` -> `unavailable` (AWS stops scheduling new capacity into an impaired AZ and routes automated ASG/Multi-AZ recovery to healthy AZs).
2. **RDS Multi-AZ Failover Lifecycle**:
   - Modifying `--multi-az` transitions the DB state: `available` -> `modifying` -> `backing-up` -> `available` (now showing `SecondaryAvailabilityZone`).
   - Testing or triggering failover (`aws rds reboot-db-instance --db-instance-identifier <ID> --force-failover`) swaps DNS CNAME in ~60–120 seconds without changing connection strings.
3. **EBS Volumes & Zonal Binding**:
   - EBS volumes exist strictly within one AZ (`creating` -> `available` -> `in-use`). An EBS volume **cannot** be moved directly to another AZ; you must run `create-snapshot` (stored regionally in S3) -> `create-volume --availability-zone <NEW_AZ>`.
4. **ALB / NLB Zonal Enable/Disable**:
   - Subnets/AZs attached to a Load Balancer can be added or removed dynamically via `aws elbv2 set-subnets`.

---

## 7. Service-to-Service Integration

### Integration 1: Application Load Balancer -> Multi-AZ Compute (EC2 ASG / ECS Fargate) -> RDS Multi-AZ + Read Replica
- **Source / Destination**: ALB (`Pub-AZ1`, `Pub-AZ2`) -> Compute Targets (`App-AZ1`, `App-AZ2`) -> RDS Multi-AZ Primary (`DB-AZ1`) + Standby (`DB-AZ2`) + Read Replica (`State M1 S1-01`, `S1-09`, `District M1 A02`, `A06`).
- **Purpose**: Provide continuous availability across AZ failures while offloading read-heavy queries from the OLTP writer.
- **Prerequisites**: Target Group health checks configured (`/health`); `DBSubnetGroup` spanning `>= 2` AZs; chained Security Groups (`ALB-SG` -> `App-SG` -> `DB-SG` TCP `5432`).
- **Network & Cost Optimization**: Use **Target Group zonal traffic routing** / ALB cross-zone considerations (`NLB` disables cross-zone by default to prevent cross-AZ data transfer fees; `ALB` enables cross-zone by default for even balancing).
- **CLI Verification / Failover Test**:
```bash
# Force Multi-AZ RDS failover to verify application resilience
aws rds reboot-db-instance \
  --db-instance-identifier "<DB_INSTANCE_ID>" \
  --force-failover \
  --region us-east-1
```

### Integration 2: Private Subnets -> Per-AZ NAT Gateways (`District M2 B05`, `B30`, `State M1 S1-05`)
- **Source / Destination**: Private EC2/Lambda ENIs in `App-AZ1` -> `NAT-AZ1` (and `App-AZ2` -> `NAT-AZ2`).
- **Purpose**: Eliminate cross-AZ NAT failures and cross-AZ egress billing penalties (`$0.02/GB` round trip) while allowing zero public IPs on private instances.
- **Network & Security**: Separate route tables per AZ (`RT-AZ1`, `RT-AZ2`) pointing `0.0.0.0/0` to the local AZ's NAT Gateway; Security Groups restrict outbound ports as needed.

### Integration 3: Cross-Account VPC Subnet Sharing via AWS RAM (Matched by AZ ID)
- **Source / Destination**: Network Owner Account VPC Subnets -> Participant Workload Account EC2/ECS/RDS via AWS RAM (`aws-organizations.md`).
- **Purpose**: Deploy resources across multiple accounts into the exact same VPC and physical AZ (`use1-az1`, `use1-az2`) without peering overhead.
- **Prerequisites**: AWS Organizations RAM sharing enabled; always inspect `AvailabilityZoneId` (never rely on `us-east-1a` string equality across accounts).

```mermaid
flowchart LR
    OwnerAcct["Network Account (Shares Subnet via RAM)"] -->|"Matched by Physical AZ ID use1-az1"| ParticipantAcct["Workload Account (Launches ECS Tasks in Shared Subnet)"]
    Client["Client Traffic"] -->|"HTTPS 443"| ALB["ALB Spanning use1-az1 & use1-az2"]
    ALB -->|"Local AZ Preferred"| ECS1["ECS Task (use1-az1)"]
    ALB -->|"Local AZ Preferred"| ECS2["ECS Task (use1-az2)"]
    ECS1 -->|"Writes (TCP 5432)"| RDSPri["RDS Primary (use1-az1)"]
    ECS2 -->|"Reads (Replica Endpoint)"| RDSRep["RDS Read Replica (use1-az2)"]
    RDSPri <-->|"Synchronous Multi-AZ Replication"| RDSStb["RDS Synchronous Standby (use1-az2)"]
```

---

## 8. Security and Encryption

- **Encryption in Transit Across AZs**: Inter-AZ traffic between AWS Nitro-based EC2 instances inside the same VPC is **automatically encrypted in hardware (AES-256)** across the AWS metro fiber network with zero customer configuration. For RDS/Aurora across AZs, enforce TLS (`rds.force_ssl = 1` in PostgreSQL parameter groups).
- **Encryption at Rest**: Enable AWS KMS encryption on EBS volumes, RDS Multi-AZ instances/clusters, and EFS file systems. Note that KMS keys are regional—both Primary and Standby RDS nodes in different AZs share the same regional KMS key cleanly.
- **Network Layering (`State M1 S1-21`, `District M2 B21`)**: Combine **Stateful Security Groups** at the ENI/instance layer (per-tier chaining: `ALB-SG` -> `App-SG` -> `DB-SG`) with **Stateless Network ACLs** at the subnet layer across all AZs. Remember to include ephemeral return ports (`1024-65535`) in NACL outbound/inbound rules!
- **Governance Controls**: Use AWS Config managed rules (`rds-multi-az-support`, `elb-cross-zone-load-balancing-enabled`, `autoscaling-multiple-az`) to automatically flag single-AZ production deployments.

### Security Checklist
- **`[Mandatory]`** Place database tiers (RDS/Aurora/ElastiCache) in **Private DB Subnets** across at least 2 Availability Zones (`PubliclyAccessible = false`).
- **`[Mandatory]`** Encrypt EBS volumes, RDS Multi-AZ databases, and RDS snapshots at rest with KMS (`StorageEncrypted = true`) and enforce TLS (`rds.force_ssl = 1`).
- **`[Recommended]`** Isolate Private Route Tables per AZ when using per-AZ NAT Gateways so an AZ impairment cannot blackhole healthy AZs.
- **`[Recommended]`** Use `--availability-zone-id` (`use1-az1`, `use1-az2`, `use1-az4`) rather than AZ Names when peering cross-account or sharing subnets via AWS RAM.
- **`[Optional]`** Enable NLB zonal DNS or ALB Availability Zone DNS (`us-east-1a.<lb>...`) only when diagnosing zonal faults, keeping regional load-balanced DNS for normal traffic.
- **`[Competition-Specific]`** In **WSC2024 Day 1**, remember pre-existing VPCs (`Data-Ingestion-VPC`, etc.) already exist—inspect their exact existing subnets/AZs first; do NOT create extra VPCs or violate SG `0.0.0.0/0` / port `22` rules!

---

## 9. Monitoring

- **CloudWatch Zonal & Multi-AZ Metrics**:
  - **ALB Target Groups (`AWS/ApplicationELB`)**: Filter `HealthyHostCount` and `UnHealthyHostCount` by **`AvailabilityZone`** dimension (`us-east-1a`, `us-east-1b`) to catch single-AZ outages immediately.
  - **RDS (`AWS/RDS`)**: Monitor `DatabaseConnections`, `WriteLatency`, `ReadLatency`, `ReplicaLag` (for Read Replicas), and `FreeStorageSpace`.
  - **NAT Gateway (`AWS/NATGateway`)**: Monitor `ErrorPortAllocation` and `PacketsDropCount` per NAT Gateway ID across each AZ.
- **RDS Events & SNS Alarms**: Subscribe an **Amazon SNS** topic to RDS Event Subscriptions (`failover`, `availability`) so automatic Multi-AZ failovers immediately alert operators (`District M2 B06`).
- **AWS CloudTrail Events**: Audit `ModifyDBInstance` (detect Multi-AZ disabled!), `CreateSubnet`, `DeleteNatGateway`, `SetSubnets` (ALB AZ removal).
- **AWS Health Dashboard**: Subscribe via EventBridge to `AWS_EC2_OPERATIONAL_ISSUE` or `AWS_RDS_OPERATIONAL_ISSUE` scoped to specific AZs in `us-east-1`.

---

## 10. Verification

1. **Console Checks**:
   - **RDS Console -> Databases -> Configuration**: **Multi-AZ** reads **`Yes`**; **Secondary zone** lists a different AZ from **Availability Zone** (e.g., Primary `us-east-1a`, Secondary `us-east-1b`).
   - **EC2 Console -> Load Balancers -> Network mapping**: Lists `>= 2` Availability Zones with status **`Active`**.
   - **EC2 Console -> Target Groups -> Targets**: Shows `healthy` targets distributed evenly across both AZs.
2. **CLI Verification Commands**:
```bash
# 1. Verify Subnet AZ IDs and CIDR layout
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --region us-east-1 \
  --query "Subnets[*].{SubnetId:SubnetId,Cidr:CidrBlock,AZ_Name:AvailabilityZone,AZ_ID:AvailabilityZoneId}" \
  --output table

# 2. Verify RDS Multi-AZ primary & secondary zones
aws rds describe-db-instances \
  --db-instance-identifier "<DB_INSTANCE_ID>" \
  --region us-east-1 \
  --query "DBInstances[0].{MultiAZ:MultiAZ,PrimaryAZ:AvailabilityZone,SecondaryAZ:SecondaryAvailabilityZone,Status:DBInstanceStatus}"

# 3. Verify ALB Target Group health across AZs
aws elbv2 describe-target-health \
  --target-group-arn "<TARGET_GROUP_ARN>" \
  --region us-east-1 \
  --query "TargetHealthDescriptions[*].{Target:Target.Id,AZ:Target.AvailabilityZone,Health:TargetHealth.State}" \
  --output table
```
- **Expected Output**: RDS `MultiAZ: true` with distinct `PrimaryAZ` and `SecondaryAZ`; Target Group `Health: "healthy"` in at least 2 AZs; after `reboot-db-instance --force-failover`, `PrimaryAZ` and `SecondaryAZ` swap cleanly while DB endpoint DNS continues resolving.
- **Failure Indicators**: `MultiAZ: false`, single AZ in DB Subnet Group, `TargetHealth.State: "unhealthy"` in one AZ due to missing route/NACL/SG rule, or `SecondaryAvailabilityZone: null`.

---

## 11. Troubleshooting

### Scenario 1: `Unsupported` / `InsufficientInstanceCapacity` in `us-east-1e`
- **Symptom**: Launching an EC2 instance, EKS Node Group, or RDS instance in `us-east-1e` fails with `Unsupported: Your requested instance type is not supported in your requested Availability Zone` or `Cannot create EKS cluster with subnet in us-east-1e`.
- **Diagnosis**: `us-east-1e` (`use1-az3`) is one of the oldest physical zones in `us-east-1` and lacks hardware/control-plane support for several modern instance families and EKS managed control planes.
- **Diagnostic Commands**:
```bash
aws ec2 describe-availability-zones --region us-east-1 --output table
aws ec2 describe-instance-type-offerings --location-type availability-zone --filters Name=instance-type,Values=t3.medium --region us-east-1 --output table
```
- **Root Cause**: Selecting an unsupported physical AZ (`use1-az3`).
- **Fix**: Recreate subnets in supported physical AZ IDs (`use1-az1`, `use1-az2`, `use1-az4`, `use1-az6`) and pass only those subnet IDs to EKS/EC2/ALB.
- **Verification**: Re-run instance/cluster creation; provisioning proceeds cleanly.

### Scenario 2: EBS Volume Fails to Attach (`InvalidVolume.ZoneMismatch`)
- **Symptom**: An EC2 instance in `us-east-1b` cannot attach an existing data EBS volume (`vol-xxxx`), throwing `The volume 'vol-xxxx' is not in the same availability zone as instance 'i-yyyy'`.
- **Diagnosis**: EBS volumes are strictly bound to a single Availability Zone.
- **Diagnostic Commands**:
```bash
aws ec2 describe-volumes --volume-ids "<VOL_ID>" --region us-east-1 --query "Volumes[0].{AZ:AvailabilityZone,State:State}"
aws ec2 describe-instances --instance-ids "<INSTANCE_ID>" --region us-east-1 --query "Reservations[0].Instances[0].Placement.AvailabilityZone"
```
- **Root Cause**: EC2 Auto Scaling or manual recovery launched the replacement instance in `us-east-1b` while the EBS volume lives in `us-east-1a`.
- **Fix**: Take an EBS snapshot (`aws ec2 create-snapshot --volume-id <VOL_ID>`), wait for completion, then create a new EBS volume from that snapshot inside the target AZ (`aws ec2 create-volume --snapshot-id <SNAP_ID> --availability-zone us-east-1b --volume-type gp3`) and attach it. (For multi-AZ shared POSIX filesystems, use **Amazon EFS** instead of EBS!)
- **Verification**: `aws ec2 attach-volume` succeeds and volume enters `in-use`.

### Scenario 3: Cross-Account Latency or Subnet Sharing Mismatch
- **Symptom**: Account A and Account B both deployed workloads into `us-east-1a` assuming zero cross-AZ data transfer fees and minimal latency, yet CloudWatch/Billing reports cross-AZ transfer charges and 1.5 ms extra RTT.
- **Diagnosis**: Account A's `us-east-1a` maps to a different physical `ZoneId` than Account B's `us-east-1a`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-availability-zones --region us-east-1 --query "AvailabilityZones[*].[ZoneName,ZoneId]" --output table
```
- **Root Cause**: AZ Names are randomized per AWS account.
- **Fix**: Match deployments using `ZoneId` (e.g., both accounts target `use1-az1`).
- **Verification**: Compare `AvailabilityZoneId` across both accounts' subnets—both match `use1-az1`.

### Scenario 4: RDS DB Subnet Group Error (`DBSubnetGroupDoesNotCoverEnoughAZs`)
- **Symptom**: Creating an RDS instance or Aurora cluster fails with `DBSubnetGroupDoesNotCoverEnoughAZs`.
- **Diagnosis**: The DB Subnet Group only contains subnets in 1 Availability Zone.
- **Diagnostic Commands**:
```bash
aws rds describe-db-subnet-groups --db-subnet-group-name "<GROUP_NAME>" --region us-east-1
```
- **Root Cause**: AWS requires DB Subnet Groups to span at least **2 distinct Availability Zones**, even for Single-AZ RDS instances.
- **Fix**: Add a second private DB subnet located in a different AZ (`aws rds modify-db-subnet-group --subnet-ids $DB_SUB_1 $DB_SUB_2`).
- **Verification**: `describe-db-subnet-groups` lists two distinct AZs under `Subnets`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps (`[CR]` Optimization)
- **Cross-AZ Data Transfer**: Data crossing between EC2/RDS/ALB/NAT across two AZs in the same Region costs **`$0.01/GB` out + `$0.01/GB` in (`$0.02/GB` total)**!
  - *Exception*: Synchronous replication traffic between an **RDS Multi-AZ Primary and Standby** is included at **no extra data transfer charge** (though Read Replicas in another AZ DO incur cross-AZ transfer!).
  - *NAT Gateway Trap (`District M2 B30`)*: Placing 1 NAT Gateway per AZ costs `$0.045/hr` (~`$32.40/mo`) each in `us-east-1`. In cost-constrained competition builds (protecting Cost Ratio `[CR] <= 1.0`), deploy 2 AZs rather than 6 AZs, or share centralized NAT Gateways in a Shared Services VPC instead of per-VPC redundant NATs!
- **Multi-AZ RDS Cost**: Multi-AZ DB Instance doubles the hourly instance rate and storage cost; Multi-AZ DB Cluster triples compute/storage cost.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Remove DB Subnet Group (only after RDS instances using it are deleted)
aws rds delete-db-subnet-group --db-subnet-group-name "multi-az-db-subnets" --region us-east-1

# 2. Delete NAT Gateways and wait until fully deleted before releasing EIPs
aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_1" --region us-east-1
aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_2" --region us-east-1
aws ec2 wait nat-gateway-deleted --nat-gateway-ids "$NAT_1" "$NAT_2" --region us-east-1

aws ec2 release-address --allocation-id "$EIP_1" --region us-east-1
aws ec2 release-address --allocation-id "$EIP_2" --region us-east-1

# 3. Disassociate and delete custom Route Tables, then delete Subnets
aws ec2 delete-route --route-table-id "$RT_APP_1" --destination-cidr-block 0.0.0.0/0 --region us-east-1
aws ec2 delete-route --route-table-id "$RT_APP_2" --destination-cidr-block 0.0.0.0/0 --region us-east-1
for rt in "$RT_APP_1" "$RT_APP_2"; do
  for assoc in $(aws ec2 describe-route-tables --route-table-ids "$rt" --region us-east-1 --query "RouteTables[0].Associations[*].RouteTableAssociationId" --output text); do
    aws ec2 disassociate-route-table --association-id "$assoc" --region us-east-1
  done
  aws ec2 delete-route-table --route-table-id "$rt" --region us-east-1
done

for sub in "$PUB_SUB_1" "$PUB_SUB_2" "$APP_SUB_1" "$APP_SUB_2" "$DB_SUB_1" "$DB_SUB_2"; do
  aws ec2 delete-subnet --subnet-id "$sub" --region us-east-1
done
```

---

## 13. Competition Quick Notes

- **`District M1 A02` & `A06`**: Regions + AZs exist to isolate failures and minimize inter-AZ latency; Multi-AZ architecture removes single points of failure across failure domains.
- **`us-east-1e` Trap**: Never put EKS or modern Nitro EC2/RDS workloads in `us-east-1e` (`use1-az3`). Stick to `use1-az1`, `use1-az2`, `use1-az4`, or `use1-az6`.
- **AZ IDs (`use1-az1`) vs. AZ Names (`us-east-1a`)**: Only **AZ IDs** represent the exact same physical data center across multiple AWS accounts!
- **RDS Multi-AZ vs. Read Replica (`State M1 S1-01`, `District M2 B01`, `B09`)**: Multi-AZ provides synchronous High Availability & automatic failover (cannot accept reads on a standard Multi-AZ standby); Read Replicas provide asynchronous horizontal read scaling. Production OLTP workloads use **both**!
- **Rapid Verification One-Liner**:
```bash
aws ec2 describe-subnets --region us-east-1 --query "Subnets[*].{ID:SubnetId,VPC:VpcId,CIDR:CidrBlock,AZ:AvailabilityZone,AZ_ID:AvailabilityZoneId}" --output table
```
- **Competition Evaluation Checklist**:
  - [ ] All production VPCs span at least **2 Availability Zones** in `us-east-1`.
  - [ ] ECS/EC2 Auto Scaling enforces `minTasks >= 2` across multiple AZs (WSC2024 Day 2 requirement).
  - [ ] RDS/Aurora DB Subnet Group includes `>= 2` AZs with Multi-AZ enabled where HA is scored.
  - [ ] No unused NAT Gateways/EIPs left idle that inflate `[CR]`.
  - [ ] Cross-AZ dependencies verified using `ZoneId` if multi-account.

---

## 14. Official References

- [Regions and Availability Zones — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [Availability Zone IDs for Your AWS Resources — AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html)
- [High Availability (Multi-AZ) for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS CLI v2 Reference — `describe-availability-zones`](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-availability-zones.html)
- [AWS Well-Architected Framework — Reliability Pillar (Failure Management)](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
