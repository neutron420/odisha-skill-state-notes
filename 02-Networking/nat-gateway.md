# Amazon VPC NAT Gateway

## 1. Introduction

**Amazon VPC NAT Gateway** is a fully managed, horizontally scalable Network Address Translation (NAT) service that enables workloads in **private subnets** (without public IPv4 addresses) to initiate outbound connections to the internet or other private networks, while preventing external hosts from initiating unsolicited inbound connections to those private workloads.

### Connectivity Types & Availability Modes

| Dimension | Option | How It Works | Primary Use Case |
|---|---|---|---|
| **Connectivity Type** | **Public** (Default) | Translates private source IPs to **Elastic IP(s)** and routes outbound traffic via an **Internet Gateway (IGW)** | Private EC2/ECS/Lambda instances downloading patches, container images, or calling external public APIs (`District M2 B05`, `State M1 S1-05`) |
| **Connectivity Type** | **Private** | Performs SNAT using private IPv4 addresses **without an Elastic IP or IGW**, routing over AWS Transit Gateway, Site-to-Site VPN, or Direct Connect | Communicating across **overlapping CIDRs** (e.g., `10.0.0.0/16` in VPC-A talking to `10.0.0.0/16` on-premises via a non-overlapping transit CIDR) |
| **Availability Mode** | **Zonal** (Default) | Deployed inside **one specific Public Subnet in a single Availability Zone (AZ)** with explicit EIP(s) | Single-AZ cost-conscious setups or explicit per-AZ subnet-level control (e.g., pairing 1:1 with AZ-specific AWS Network Firewall endpoints) |
| **Availability Mode** | **Regional** | Operates as a single **VPC-wide Multi-AZ resource** that automatically expands/contracts across AZs where workloads exist (`--vpc-id`) | Simplified Multi-AZ high availability without manually provisioning public subnets and route tables in every AZ |

### Core Architectural Rule: Why a Public Zonal NAT Gateway MUST Live in a Public Subnet
A **Public Zonal NAT Gateway** performs source NAT (SNAT) and then looks up the destination `0.0.0.0/0` in the **route table associated with the subnet where the NAT Gateway itself resides**:
1. If placed in a **Public Subnet** (whose route table contains `0.0.0.0/0 -> igw-<id>`), translated packets leave through the IGW to the internet and return cleanly.
2. If accidentally placed in a **Private Subnet** (whose route table has no `0.0.0.0/0 -> igw-<id>` route, or routes back to a NAT Gateway), packets arrive at the NAT Gateway and **blackhole immediately**. A Public Zonal NAT Gateway **must always be created inside a Public Subnet**.

*(Note: A **Regional NAT Gateway** automatically manages its own IGW routing internally across active AZs via `AWSServiceRoleForNATGateway`, eliminating the need for you to manually maintain public subnets solely for NAT placement, though the VPC must still have an attached IGW.)*

### Per-AZ High Availability vs. Centralized Shared-Services NAT (`District M2 B30`)
- **Single Zonal NAT Gateway (1 AZ)**: Lowest single-VPC fixed cost (`$0.045/hr`), but creates a single-AZ failure domain and incurs cross-AZ data transfer (`$0.02/GB`) for private subnets in other AZs.
- **Per-AZ Zonal NAT Gateways (or Regional NAT Gateway)**: Eliminates cross-AZ failure domains and cross-AZ transfer fees inside a single VPC; recommended for production workloads within one VPC.
- **Centralized NAT in a Shared Services / Egress VPC (`District M2 B30`)**: When an organization operates **many small VPCs** (e.g., 10–50 microservice VPCs), deploying per-AZ NAT Gateways in every VPC multiplies fixed hourly charges (`20 NAT Gateways × $32.85/month = $657/month` idle cost) and consumes scarce Elastic IPs. Centralizing NAT Gateways (1 per AZ for availability) inside a dedicated **Shared Services / Egress VPC** connected via **AWS Transit Gateway** cuts idle NAT costs dramatically, improves sustainability, and centralizes egress governance.

### Advantages & Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| Fully managed HA within an AZ (or across AZs in Regional mode); zero OS patching | Charged hourly (`$0.045/hr` per Zonal NAT or active Regional AZ) **plus** `$0.045/GB` data processed |
| Scales automatically up to **100 Gbps** bandwidth (supports up to 8 Elastic IPs per Zonal NAT) | Cannot attach a Security Group directly to a NAT Gateway (filtering relies on workload SGs & subnet NACLs) |
| Preserves true private subnet isolation (no public IPs on backend EC2/RDS/Lambda) | Supports TCP, UDP, and ICMP only; 55,000 simultaneous connections per destination IP/port/protocol tuple per EIP |
| Regional mode automatically scales across AZs with zonal affinity | Private NAT cannot use an IGW; public Zonal NAT requires EIP quota (default 5 EIPs/region) |

### When to Use vs. When NOT to Use
- **Use NAT Gateway when**: Private IPv4 instances/containers/VPC-bound Lambdas need outbound internet access (`443`/`80`) or Private NAT translation is needed for overlapping CIDRs.
- **Do NOT use NAT Gateway when**:
  - Private resources only access **Amazon S3** or **Amazon DynamoDB** -> Use **VPC Gateway Endpoints** (`$0.00/hr`, `$0.00/GB` data processing!).
  - Private resources access **ECR, SSM, CloudWatch Logs, KMS, or Secrets Manager** heavily -> Evaluate **VPC Interface Endpoints (PrivateLink)** (`$0.01/hr/AZ` + `$0.01/GB`) to avoid NAT's `$0.045/GB` charge.
  - Subnets use **IPv6** outbound-only -> Use an **Egress-Only Internet Gateway (EIGW)** (`$0.00/hr`, `$0.00/GB` processing!).
  - Resources need to accept **inbound** internet connections -> Use an **ALB/NLB** in Public Subnets or an **IGW** directly.

---

## 2. Architecture

### Internal Workings & Packet Flow
Under the hood, AWS NAT Gateway runs on **AWS Hyperplane** (a distributed, multi-tenant, software-defined network function virtualization layer). When a Zonal NAT Gateway is created in a Public Subnet, AWS allocates a requester-managed **Elastic Network Interface (ENI)** with a private IP from that subnet and binds the selected **Elastic IP (EIP)** via 1:1 mapping at the IGW.

1. **Outbound Packet (`Private Instance -> Internet`)**:
   - Private EC2 (`10.10.11.25:49152`) sends `SYN` to `52.94.236.248:443`.
   - `Private-App-RT` matches `0.0.0.0/0 -> nat-0abc123`.
   - NAT Gateway replaces source `10.10.11.25:49152` with NAT private IP + ephemeral port `10.10.1.10:10240`, records the 5-tuple in its Hyperplane state table, and forwards according to `Public-RT` (`0.0.0.0/0 -> igw-0def456`).
   - IGW performs 1:1 NAT from `10.10.1.10` to the NAT Gateway's Elastic IP (`198.51.100.44`) and sends the packet to the internet.
2. **Return Packet (`Internet -> Private Instance`)**:
   - Destination replies to `198.51.100.44:10240`.
   - IGW translates `198.51.100.44` back to `10.10.1.10` and delivers to the NAT Gateway ENI.
   - NAT Gateway matches `(10240 -> 52.94.236.248:443)` in its connection tracking table, translates destination back to `10.10.11.25:49152`, and delivers via the VPC `local` route.
3. **Gateway Endpoint Bypass**:
   - If `Private-App-RT` includes an S3 Gateway Endpoint (`pl-63a5400a -> vpce-xxx`), AWS longest-prefix match routes S3 traffic directly over the private AWS backbone, completely bypassing the NAT Gateway and its `$0.045/GB` fee.

```mermaid
flowchart LR
    subgraph VPC["Amazon VPC (10.10.0.0/16 - us-east-1)"]
        subgraph PrivSub["Private App Subnet (10.10.11.0/24 - us-east-1a)"]
            EC2["Private EC2 / VPC Lambda (10.10.11.25)"]
        end
        PrivRT["Private Route Table (local + 0.0.0.0/0 -> nat-gw + S3 Prefix List -> vpce-s3)"]
        subgraph PubSub["Public Subnet (10.10.1.0/24 - us-east-1a)"]
            NAT["Zonal Public NAT Gateway (ENI 10.10.1.10 + EIP 198.51.100.44)"]
        end
        PubRT["Public Route Table (local + 0.0.0.0/0 -> igw-main)"]
        IGW["Internet Gateway (igw-main)"]
        VPCE["S3 Gateway Endpoint (vpce-s3)"]
    end

    S3["Amazon S3 (Free Private Backbone)"]
    Internet["Public Internet (OS Patch Repos / External APIs)"]

    EC2 -->|"1. Outbound 443"| PrivRT
    PrivRT -->|"2a. S3 Prefix List (Free)"| VPCE --> S3
    PrivRT -->|"2b. Default Route 0.0.0.0/0"| NAT
    NAT -->|"3. SNAT to Private IP + Public-RT"| PubRT
    PubRT -->|"4. 1:1 EIP Mapping"| IGW
    IGW <-->|"5. Encrypted TLS Traffic"| Internet
```

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region** | `us-east-1` (`N. Virginia`) — strictly verify in Console and CLI (`--region us-east-1`) |
| **IAM Permissions** | `LabRole` / `HengHaTeamRole` or admin policy with `ec2:CreateNatGateway`, `ec2:DeleteNatGateway`, `ec2:DescribeNatGateways`, `ec2:AllocateAddress`, `ec2:ReleaseAddress`, `ec2:CreateRoute`, `ec2:ReplaceRoute`, `ec2:AssociateNatGatewayAddress`, and `iam:CreateServiceLinkedRole` (for Regional mode `AWSServiceRoleForNATGateway`) |
| **Dependent VPC Resources** | Existing VPC (`enableDnsSupport=true`), attached **Internet Gateway (`igw-xxx`)** for Public NAT, at least one **Public Subnet** with `0.0.0.0/0 -> igw-xxx` (for Zonal Public NAT), and **Private Subnet(s)** with a dedicated Private Route Table |
| **Service Quotas (`us-east-1`)** | Default **5 Elastic IPs per Region** and **5 NAT Gateways per Availability Zone** (clean up unused EIPs/NATs before creation if hitting `AddressLimitExceeded` or `NatGatewayLimitExceeded`) |
| **Local Tooling** | AWS CLI v2 (`aws --version` >= `2.15+`; latest v2 required for `--availability-mode regional`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Zonal Public NAT Gateway (Standard Public-Subnet Model)
1. Open the AWS Management Console, verify the top-right region selector is set to **US East (N. Virginia) `us-east-1`**.
2. In the top search bar, type **VPC** and open the **VPC** dashboard.
3. In the left navigation pane under **Virtual private cloud**, click **NAT gateways**.
4. Click **Create NAT gateway**.
5. Configure the **NAT gateway settings**:
   - **Name - optional**: Enter `prod-nat-gw-1a` (creates the `Name` tag; critical for competition identification).
   - **Availability mode**: Select **Zonal** (operates in a single AZ inside a subnet you specify).
   - **Subnet**: Select your **Public Subnet** in `us-east-1a` (e.g., `prod-public-1a` — **MUST** have a route table pointing `0.0.0.0/0 -> igw-xxx`). *Never select a private subnet here.*
   - **Connectivity type**: Select **Public** (enables outbound internet routing via Elastic IP + IGW).
   - **Elastic IP allocation ID**: Select an unattached EIP from the dropdown, or click **Allocate Elastic IP** to allocate a fresh static public IPv4 address automatically.
   - *(Optional)* **Secondary Elastic IP allocation IDs**: Add additional EIPs (up to 7 secondary, 8 total) if outbound concurrency exceeds 55,000 connections to one destination IP/port.
6. Under **Tags**, add mandatory operational/competition tags such as `env = prod` and `owner = <competitor-id>`.
7. Click **Create NAT gateway**. Wait until **State** transitions from `Pending` to `Available` (1–3 minutes).

### Part B: Create a Regional NAT Gateway (Automatic Multi-AZ Model)
1. From **VPC -> NAT gateways -> Create NAT gateway**, enter **Name**: `prod-regional-nat`.
2. **Availability mode**: Select **Regional**.
3. **VPC**: Select your target VPC (`vpc-xxx`, must already have an attached Internet Gateway).
4. **IP management mode**:
   - **Automatic (Recommended)**: AWS automatically detects workload ENIs across AZs, allocates EIPs, and scales coverage across AZs dynamically.
   - **Manual**: Explicitly select Availability Zones and bind pre-allocated EIPs per AZ.
5. Click **Create NAT gateway** (AWS automatically creates `AWSServiceRoleForNATGateway` if absent).

### Part C: Route Private Subnets to the NAT Gateway
1. In the VPC left menu, click **Route tables**.
2. Select your Private App Route Table (e.g., `prod-private-app-rt-1a`). *Do NOT edit the Public Route Table!*
3. Under the **Subnet associations** tab, verify that ONLY private subnets (e.g., `prod-private-app-1a`) are explicitly associated.
4. Click the **Routes** tab -> **Edit routes** -> **Add route**:
   - **Destination**: `0.0.0.0/0`
   - **Target**: Select **NAT Gateway**, then choose `nat-xxx (prod-nat-gw-1a)`.
5. Click **Save changes** and verify Status shows **Active** (not `Blackhole`).

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Verify Prerequisites

```bash
# Set region context explicitly to us-east-1
export AWS_REGION="us-east-1"

# Verify caller identity and confirm region
aws sts get-caller-identity --region $AWS_REGION
```
**What it does**: Confirms active IAM credentials (`LabRole` / `HengHaTeamRole`) and AWS account context before provisioning billable NAT resources.
**Expected output snippet**:
```json
{
    "UserId": "AROAEXAMPLE123456:session",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/HengHaTeamRole/session"
}
```

### 5.2 Allocate Elastic IP (for Zonal Public NAT Gateway)

```bash
EIP_ALLOC_ID=$(aws ec2 allocate-address \
  --domain vpc \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=prod-nat-eip-1a},{Key=env,Value=prod}]' \
  --query 'AllocationId' \
  --output text)

echo "Captured EIP_ALLOC_ID=$EIP_ALLOC_ID"
```
**What it does**: Allocates a static VPC Elastic IPv4 address and stores its `eipalloc-...` ID.
- `--domain vpc`: Required for modern VPC EIPs.
- `--tag-specifications`: Tags the EIP at creation time for cost tracking.
**Expected output snippet**:
```text
Captured EIP_ALLOC_ID=eipalloc-0a1b2c3d4e5f67890
```

### 5.3 Create a Zonal Public NAT Gateway & Wait Until Available

```bash
# Assumes PUB_SUB_A (a Public Subnet with 0.0.0.0/0 -> igw) is already captured
NAT_GW_ID=$(aws ec2 create-nat-gateway \
  --availability-mode zonal \
  --connectivity-type public \
  --subnet-id $PUB_SUB_A \
  --allocation-id $EIP_ALLOC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=prod-nat-gw-1a},{Key=env,Value=prod}]' \
  --query 'NatGateway.NatGatewayId' \
  --output text)

echo "Captured NAT_GW_ID=$NAT_GW_ID"

aws ec2 wait nat-gateway-available \
  --nat-gateway-ids $NAT_GW_ID \
  --region $AWS_REGION
```
**What it does**: Provisions a Zonal Public NAT Gateway in `$PUB_SUB_A` bound to `$EIP_ALLOC_ID` and blocks until the Hyperplane ENI becomes `available`.
- `--availability-mode zonal`: Single-AZ mode tied to `--subnet-id`.
- `--connectivity-type public`: Enables public internet egress via EIP + IGW.
- `--subnet-id`: **Must** be a Public Subnet in the target AZ.
- `aws ec2 wait nat-gateway-available`: Polls `DescribeNatGateways` until state is `available` (prevents `InvalidNatGatewayID.NotFound` or blackhole errors on route creation).
**Expected output snippet**:
```text
Captured NAT_GW_ID=nat-0123456789abcdef0
```
*(The `wait` command exits cleanly with code `0` once `available`.)*

### 5.4 Alternative: Create a Regional Multi-AZ NAT Gateway (Automatic Mode)

```bash
REGIONAL_NAT_ID=$(aws ec2 create-nat-gateway \
  --availability-mode regional \
  --vpc-id $VPC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=prod-regional-nat},{Key=env,Value=prod}]' \
  --query 'NatGateway.NatGatewayId' \
  --output text)

echo "Captured REGIONAL_NAT_ID=$REGIONAL_NAT_ID"

aws ec2 wait nat-gateway-available \
  --nat-gateway-ids $REGIONAL_NAT_ID \
  --region $AWS_REGION
```
**What it does**: Creates a VPC-scoped Regional NAT Gateway in automatic scaling mode (no `--subnet-id` or `--allocation-id` required; AWS auto-expands across active AZs and creates `AWSServiceRoleForNATGateway`).
**Expected output snippet**:
```text
Captured REGIONAL_NAT_ID=nat-0fedcba9876543210
```

### 5.5 Alternative: Create a Private NAT Gateway (Overlapping CIDR Use Case)

```bash
PRIV_NAT_ID=$(aws ec2 create-nat-gateway \
  --connectivity-type private \
  --subnet-id $TRANSIT_SUBNET_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=overlap-private-nat}]' \
  --query 'NatGateway.NatGatewayId' \
  --output text)

echo "Captured PRIV_NAT_ID=$PRIV_NAT_ID"
```
**What it does**: Provisions a Private NAT Gateway without an Elastic IP for SNAT over Transit Gateway / VPN / Direct Connect when source and destination CIDRs overlap.

### 5.6 Configure Private Subnet Route Table

```bash
aws ec2 create-route \
  --route-table-id $PRIV_RT_ID \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id $NAT_GW_ID \
  --region $AWS_REGION
```
*(If a `0.0.0.0/0` route already exists in `$PRIV_RT_ID`, use `aws ec2 replace-route` instead of `create-route`.)*
**What it does**: Directs all non-VPC IPv4 traffic from subnets associated with `$PRIV_RT_ID` to `$NAT_GW_ID`.
**Expected output snippet**:
```json
{
    "Return": true
}
```

### 5.7 Modify NAT Gateway (Scale Connections with Secondary EIP) & Verify

```bash
# Allocate and attach a secondary EIP to double SNAT port capacity (55k -> 110k per destination)
EIP_ALLOC_2=$(aws ec2 allocate-address --domain vpc --region $AWS_REGION --query 'AllocationId' --output text)

aws ec2 associate-nat-gateway-address \
  --nat-gateway-id $NAT_GW_ID \
  --allocation-ids $EIP_ALLOC_2 \
  --region $AWS_REGION

# Verify state, subnet, EIPs, and tags
aws ec2 describe-nat-gateways \
  --nat-gateway-ids $NAT_GW_ID \
  --region $AWS_REGION \
  --query 'NatGateways[*].{ID:NatGatewayId,Mode:AvailabilityMode,Type:ConnectivityType,State:State,Subnet:SubnetId,Addresses:NatGatewayAddresses[*].{EIP:PublicIp,PrivateIP:PrivateIp,Primary:IsPrimary,Status:Status}}'
```
**Expected output snippet**:
```json
[
    {
        "ID": "nat-0123456789abcdef0",
        "Mode": "zonal",
        "Type": "public",
        "State": "available",
        "Subnet": "subnet-0pub1a11111111111",
        "Addresses": [
            {
                "EIP": "198.51.100.44",
                "PrivateIP": "10.10.1.10",
                "Primary": true,
                "Status": "succeeded"
            },
            {
                "EIP": "203.0.113.88",
                "PrivateIP": "10.10.1.11",
                "Primary": false,
                "Status": "succeeded"
            }
        ]
    }
]
```

### 5.8 Delete NAT Gateway & Release EIPs (Safe Cleanup)

```bash
# 1. Remove route referencing the NAT Gateway first
aws ec2 delete-route --route-table-id $PRIV_RT_ID --destination-cidr-block 0.0.0.0/0 --region $AWS_REGION

# 2. Delete NAT Gateway and wait until fully deleted (releases ENI and unbinds EIPs)
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW_ID --region $AWS_REGION
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_GW_ID --region $AWS_REGION

# 3. Release EIPs so you stop paying $0.005/hr per idle IPv4 address!
aws ec2 release-address --allocation-id $EIP_ALLOC_ID --region $AWS_REGION
aws ec2 release-address --allocation-id $EIP_ALLOC_2 --region $AWS_REGION
```
**What it does**: Cleanly detaches routes, tears down the NAT Gateway, waits until EIP associations clear, and releases all allocated Elastic IPs to prevent ongoing `$0.005/hr` idle IPv4 billing.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Important AWS Operational Fact**: Amazon VPC NAT Gateway is a **managed AWS Hyperplane network resource**—there is **NO Start, Stop, Pause, or Reboot API**. Once created and in the `available` state, it runs continuously and bills hourly (`$0.045/hr`) regardless of whether any packets flow through it.

| Lifecycle State | Meaning & Operational Behavior | Transition Trigger |
|---|---|---|
| `pending` | AWS is allocating the Hyperplane ENI, binding EIP(s), and programming VPC SDN tables (takes ~60–120s). Traffic cannot flow yet. | `create-nat-gateway` |
| `failed` | Provisioning aborted (e.g., subnet has no available private IPv4 addresses, EIP is already associated, or quota exceeded). inspect `FailureMessage`. | Automatic on creation error |
| `available` | Active and forwarding traffic; hourly billing active (`$0.045/hr` + data processing). Supports dynamic secondary EIP association/disassociation. | Automatic after `pending` |
| `deleting` | AWS is draining active flows and detaching ENI/EIPs (~60s). **Routes pointing to this NAT turn into `blackhole`!** | `delete-nat-gateway` |
| `deleted` | Permanently terminated; record remains visible in `DescribeNatGateways` for ~1 hour for audit, then purged. Hourly billing stops, **but EIPs remain allocated until explicitly released**. | Automatic after `deleting` |

- **How to "Disable" NAT Temporarily Without Deleting**: Remove or replace the `0.0.0.0/0 -> nat-xxx` entry in the Private Route Table (routing still stops, though hourly NAT billing continues).
- **How to "Stop" Billing**: Run `delete-nat-gateway`, wait for `deleted`, and run `release-address` on its EIPs (re-provision via IaC/CLI when needed again).

---

## 7. Service-to-Service Integration

### Integration 1: Centralized Shared-Services Egress VPC (`District M2 B30` & `WSC2024 Day 3 Challenge 9`)
- **Source -> Destination**: Multiple Spoke Private Subnets (`10.1.0.0/16`, `10.2.0.0/16`) -> **AWS Transit Gateway (`tgw-xxx`)** -> **Shared Services / Egress VPC** -> Zonal NAT Gateways (1 per AZ) -> IGW -> Internet.
- **Purpose**: Consolidates dozens of per-VPC NAT Gateways into 2 AZ-redundant NAT Gateways, dramatically cutting idle hourly fees and EIP consumption (`District M2 B30`).
- **Prerequisites**: Non-overlapping spoke CIDRs; dedicated `/28` TGW attachment subnets in Egress VPC; TGW route tables propagating or statically routing `0.0.0.0/0` from spokes to the Egress VPC attachment.
- **IAM Permissions**: `ec2:CreateTransitGateway*`, `ec2:CreateRoute`, `ec2:CreateNatGateway`.
- **Network Connectivity & Critical Return Route Trap**:
  - Spoke Private RT: `0.0.0.0/0 -> tgw-xxx`
  - Egress TGW Attachment Subnet RT: `0.0.0.0/0 -> nat-gw-in-same-az`
  - **Egress Public (NAT) Subnet RT (CRITICAL!)**: `0.0.0.0/0 -> igw-xxx` **AND** `10.0.0.0/8` (Spoke Supernet) `-> tgw-xxx`! Without this return route, response traffic hits the NAT Gateway and fails because the Public RT has no route back to spoke CIDRs via TGW!
- **Console / CLI Snippet**:
```bash
# Add critical return route in the Egress Public Subnet Route Table back to Spoke supernet
aws ec2 create-route --route-table-id $EGRESS_PUB_RT --destination-cidr-block 10.0.0.0/8 --transit-gateway-id $TGW_ID --region us-east-1
```
- **Testing & Troubleshooting**: From a spoke private EC2 via SSM, run `curl -s https://checkip.amazonaws.com` -> returns the Egress VPC NAT Gateway EIP. If it times out, verify the return route `<Spoke_CIDR> -> tgw-xxx` on the Egress Public Subnet Route Table and enable **Appliance Mode** if an inline firewall sits in between.

### Integration 2: VPC-Bound AWS Lambda -> NAT Gateway -> External HTTPS APIs
- **Source -> Destination**: Private-Subnet **AWS Lambda** -> NAT Gateway -> IGW -> External REST APIs (payment gateway, GitHub webhook, third-party SaaS).
- **Purpose**: Gives VPC-connected Lambda functions (which **never** receive public IPv4 addresses, even in a public subnet!) deterministic outbound internet access and a static allowlisted egress EIP.
- **Prerequisites**: Lambda attached to **Private Subnets** (NOT public subnets!), `AWSLambdaVPCAccessExecutionRole`, NAT Gateway in a Public Subnet, S3/DynamoDB Gateway Endpoints attached to the same Private RT so AWS storage calls bypass NAT fees.
- **Security / Network Ports**: Lambda SG allows outbound TCP `443` to `0.0.0.0/0` (or external API CIDR); inbound rules empty.
- **Testing**: Invoke Lambda calling `https://checkip.amazonaws.com` -> logs show NAT EIP; check VPC Flow Logs on Lambda ENI (`interface-id`) for `ACCEPT` on port `443`.

### Integration 3: Private NAT Gateway + Transit Gateway for Overlapping CIDRs
- **Source -> Destination**: Merger/Partner VPC-A (`10.0.0.0/16`) -> Private NAT Gateway (in non-overlapping transit subnet `100.64.1.0/24`) -> TGW -> Partner VPC-B (`10.0.0.0/16`).
- **Purpose**: Resolves IP collisions without re-IPing production servers. Source traffic from `10.0.0.25` is SNATed to `100.64.1.10`, cleanly traversing TGW to `10.0.0.50` in VPC-B.

```mermaid
flowchart LR
    SpokeA["Spoke VPC-A Private Subnet (10.1.11.0/24)"] -->|"0.0.0.0/0 -> tgw-hub"| TGW["AWS Transit Gateway (tgw-hub)"]
    SpokeB["Spoke VPC-B Private Subnet (10.2.11.0/24)"] -->|"0.0.0.0/0 -> tgw-hub"| TGW
    TGW -->|"0.0.0.0/0"| EgressTGW["Egress VPC TGW Subnet (10.250.10.0/28)"]
    EgressTGW -->|"0.0.0.0/0 -> nat-az1"| EgressNAT["Egress Public Subnet + NAT GW (10.250.1.0/24, EIP)"]
    EgressNAT -->|"0.0.0.0/0 -> igw-egress"| IGW["Egress Internet Gateway"]
    EgressNAT -.->|"Return Route: 10.0.0.0/8 -> tgw-hub"| TGW
    IGW <-->|"Static Allowlisted Egress IP"| ExtAPI["External Internet / Partner APIs"]
```

---

## 8. Security and Encryption

### Encryption & Network Security Model
- **Encryption in Transit**: NAT Gateway operates strictly at Layers 3/4 (IP/TCP/UDP/ICMP). It does **not** perform TLS termination or payload inspection—end-to-end **TLS 1.2 / 1.3** encryption between your private EC2/Lambda/ECS workload and the external HTTPS endpoint remains untouched.
- **Encryption at Rest**: NAT Gateway is a stateless/ephemeral packet forwarder with no persistent customer storage. Flow logs exported from its ENI to S3/CloudWatch Logs should be encrypted with **SSE-S3** or **SSE-KMS**.
- **Security Groups vs. NACLs on NAT Gateway**:
  - **You CANNOT attach a Security Group to a NAT Gateway.** Egress restriction must be applied on the **source instance/Lambda Security Group** (e.g., restrict outbound to TCP `443` only, denying outbound `22`, `25`, etc.).
  - **Subnet Network ACLs (NACLs)** DO evaluate traffic entering and leaving the NAT Gateway's subnet! Ensure the Public NAT Subnet NACL allows inbound `1024-65535` from `0.0.0.0/0` (return responses from internet) and outbound `443`/`80` to `0.0.0.0/0` plus `1024-65535` back to private subnet CIDRs.
- **L7 Domain Inspection**: Because NAT Gateway cannot filter by FQDN (e.g., allow `*.ubuntu.com` only), place **AWS Network Firewall** inline between private subnets and NAT Gateway (as in `WSC2024 Day 3 Challenge 9`) when strict domain-level egress governance is required.

### Security & Architecture Checklist
- **[Mandatory]** Deploy NAT Gateways only for outbound-initiated egress; keep all backend EC2/RDS/ECS tasks in **Private Subnets** with `MapPublicIpOnLaunch=false`.
- **[Mandatory]** Never place a Public Zonal NAT Gateway inside a Private Subnet; confirm its host subnet routes `0.0.0.0/0 -> igw-xxx`.
- **[Mandatory]** Lock down **Source Workload Security Group outbound rules** (avoid unrestricted `All Traffic 0.0.0.0/0` egress in hardened environments; permit only required ports such as TCP `443`).
- **[Recommended]** Add **VPC Gateway Endpoints** for Amazon S3 and DynamoDB on every private route table to keep AWS storage traffic off the NAT Gateway and inside the private AWS backbone.
- **[Recommended]** Enable **VPC Flow Logs** on the VPC (captures `ACCEPT`/`REJECT` flows on the NAT Gateway's ENI `eni-xxx`).
- **[Optional]** Associate secondary Elastic IPs (up to 8 total) on high-concurrency Zonal NAT Gateways or switch to **Regional NAT Gateway** for automatic Multi-AZ resilience.
- **[Competition-Specific]** Tag every NAT Gateway and Elastic IP (`Name`, `env`), verify **zero unnecessary idle NAT Gateways** to preserve **Cost Ratio (`0.2 <= [CR] <= 1.0`)**, and consolidate multi-VPC egress via Shared Services VPC (`District M2 B30`) when appropriate.

---

## 9. Monitoring

### Key CloudWatch Metrics (`AWS/NATGateway`, Dimension: `NatGatewayId`)

| Metric | What It Measures | Healthy vs. Alert Threshold |
|---|---|---|
| **`ErrorPortAllocation`** | Number of times NAT GW could not allocate a source port because all 55,000 ephemeral ports per destination IP/port/protocol were exhausted | **Must be `0`**. Any `> 0` causes silent connection failures -> attach secondary EIP! |
| **`PacketsDropCount`** | Packets dropped by the NAT Gateway (often due to unsupported protocols, port allocation errors, or bandwidth saturation) | **Target `0`**; sustained spikes require Flow Log + traffic analysis |
| **`ActiveConnectionCount`** | Current total active concurrent TCP/UDP connections through the NAT Gateway | Track against `(55,000 × number of EIPs)` per destination endpoint |
| **`ConnectionAttemptCount`** / **`ConnectionEstablishedCount`** | Rate of outbound connection attempts vs. successfully established sessions | Large gap indicates upstream firewall/NACL drop or unreachable remote host |
| **`BytesOutToDestination`** / **`BytesInFromSource`** | Volume of traffic transiting NAT (directly determines your `$0.045/GB` bill!) | Sudden spikes often reveal missing S3/DynamoDB Gateway Endpoints! |
| **`IdleTimeoutCount`** | Connections closed after 350 seconds of idle inactivity | High count indicates missing TCP keepalives in long-lived DB/API clients |

### CloudWatch Alarm & CloudTrail CLI Setup

```bash
# Create CloudWatch Alarm to page immediately if NAT Gateway suffers port exhaustion
aws cloudwatch put-metric-alarm \
  --alarm-name "NAT-PortAllocationErrors-$NAT_GW_ID" \
  --metric-name ErrorPortAllocation \
  --namespace AWS/NATGateway \
  --statistic Sum \
  --period 60 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --evaluation-periods 1 \
  --dimensions Name=NatGatewayId,Value=$NAT_GW_ID \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:ops-alerts-topic \
  --region us-east-1

# Audit NAT Gateway control-plane changes in CloudTrail
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateNatGateway \
  --region us-east-1
```

---

## 10. Verification

### Console Checks
1. **VPC -> NAT gateways**: State = **Available**, Connectivity type = **Public**, Subnet matches a **Public** subnet, Elastic IP displayed.
2. **VPC -> Route tables -> Private RT -> Routes**: `0.0.0.0/0` target = `nat-xxx` and Status = **Active** (not `Blackhole`).
3. **VPC -> Route tables -> Public RT (hosting the NAT Subnet)**: `0.0.0.0/0` target = `igw-xxx` and Status = **Active**.

### CLI & Functional Data-Plane Tests

```bash
# 1. Confirm NAT Gateway is Available and inspect its ENI and Public IP
aws ec2 describe-nat-gateways --nat-gateway-ids $NAT_GW_ID --region us-east-1 \
  --query 'NatGateways[0].{State:State,Subnet:SubnetId,ENI:NatGatewayAddresses[0].NetworkInterfaceId,PublicIP:NatGatewayAddresses[0].PublicIp}'

# 2. Verify NO blackhole routes exist in the private route table
aws ec2 describe-route-tables --route-table-ids $PRIV_RT_ID --region us-east-1 \
  --query 'RouteTables[0].Routes[*].{Dest:DestinationCidrBlock,Target:NatGatewayId||GatewayId,State:State}' --output table

# 3. Run inside a Private EC2 Instance (via AWS SSM Session Manager — no SSH!)
curl -s --max-time 5 https://checkip.amazonaws.com
curl -I --max-time 5 https://aws.amazon.com
```
**Expected Output**:
- Route state is `active` (failure indicator: `blackhole`).
- `curl -s https://checkip.amazonaws.com` outputs the exact **NAT Gateway Elastic IP** (e.g., `198.51.100.44`).
- `curl -I https://aws.amazon.com` returns `HTTP/2 200` (failure indicator: connection timed out after 5 seconds -> inspect NACL / Subnet Route Table).

---

## 11. Troubleshooting

### Case 1: Private EC2 Instance Times Out Calling Internet (`curl` Hangs)
- **Symptom**: Private EC2 has `0.0.0.0/0 -> nat-xxx`, NAT Gateway shows `Available`, yet `curl https://aws.amazon.com` times out.
- **Diagnosis**: Verify which subnet houses the NAT Gateway and inspect that subnet's Route Table (`Public-RT`).
- **Diagnostic Commands**:
```bash
NAT_SUB=$(aws ec2 describe-nat-gateways --nat-gateway-ids $NAT_GW_ID --region us-east-1 --query 'NatGateways[0].SubnetId' --output text)
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$NAT_SUB" --region us-east-1 --query 'RouteTables[0].Routes'
```
- **Root Cause**: The NAT Gateway was accidentally created in a **Private Subnet** (missing `0.0.0.0/0 -> igw-xxx`), OR the Private Subnet is still using the VPC's Main Route Table instead of the custom Private Route Table.
- **Fix**: If placed in a Private Subnet, **you cannot move an existing NAT Gateway to another subnet**—you must create a new NAT Gateway in a Public Subnet (`0.0.0.0/0 -> igw-xxx`), update the Private Route Table to the new `nat-id`, and delete the misplaced NAT Gateway.
- **Verification**: Re-run `curl -s https://checkip.amazonaws.com` from the private instance and confirm it returns the NAT EIP.

### Case 2: Intermittent Outbound Timeouts Under Load (`ErrorPortAllocation > 0`)
- **Symptom**: High-concurrency microservices connecting to a single external API endpoint intermittently fail with connection timeouts.
- **Diagnosis**: Check CloudWatch `ErrorPortAllocation` metric for the NAT Gateway.
- **Diagnostic Commands**:
```bash
aws cloudwatch get-metric-statistics --namespace AWS/NATGateway --metric-name ErrorPortAllocation \
  --dimensions Name=NatGatewayId,Value=$NAT_GW_ID --start-time 2026-01-01T00:00:00Z --end-time 2026-01-01T01:00:00Z \
  --period 60 --statistics Sum --region us-east-1
```
- **Root Cause**: A single Elastic IP supports up to **55,000 simultaneous connections** per unique `(destination IP, destination port, protocol)` tuple. Burst traffic or unpooled connections exhausted SNAT ports.
- **Fix**: Allocate and associate a secondary Elastic IP (`aws ec2 associate-nat-gateway-address`), enable HTTP connection pooling/keep-alive in app code, or route AWS API traffic via VPC Endpoints.
- **Verification**: Confirm `ErrorPortAllocation` drops to `0` and `DescribeNatGateways` shows two `succeeded` addresses.

### Case 3: Centralized Shared-Services NAT Gateway Fails Return Traffic (`District M2 B30` / TGW)
- **Symptom**: Spoke VPC private instances send packets across Transit Gateway to the Egress VPC NAT Gateway, VPC Flow Logs show packets leaving via IGW, yet spoke instances never receive responses.
- **Diagnosis**: Check the Route Table of the **Public Subnet hosting the NAT Gateway** inside the Egress VPC.
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$EGRESS_NAT_SUBNET" --region us-east-1 --query 'RouteTables[0].Routes'
```
- **Root Cause**: The Egress Public Subnet Route Table only has `local` (`10.250.0.0/16`) and `0.0.0.0/0 -> igw-xxx`. When return traffic arrives back at the NAT Gateway destined for Spoke CIDR `10.1.11.25`, it matches `0.0.0.0/0 -> igw-xxx` instead of going back to TGW!
- **Fix**: Add a specific static route `<Spoke_Supernet> -> tgw-xxx` (e.g., `10.0.0.0/8 -> tgw-xxx`) to the Egress Public Subnet Route Table.
- **Verification**: Test `curl -I https://aws.amazon.com` from the spoke private instance -> immediate `HTTP 200`.

### Case 4: Custom Network ACL Blocks NAT Return Traffic
- **Symptom**: NAT Gateway works for VPC Flow Log outbound `ACCEPT`, yet packets drop at the Public NAT Subnet boundary.
- **Diagnosis**: Inspect the NACL attached to the Public NAT Subnet and Private App Subnet.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=$NAT_SUB" --region us-east-1
```
- **Root Cause**: Stateless NACL on the Public Subnet allows TCP `443` outbound, but lacks an Inbound rule allowing ephemeral return ports **`1024-65535`** from `0.0.0.0/0` (or lacks Outbound `1024-65535` back to the private subnet CIDR).
- **Fix**: Add explicit stateless NACL rules for ephemeral ports `1024-65535` in both inbound (from internet) and outbound (to private subnet) directions.
- **Verification**: Query VPC Flow Logs (`action="ACCEPT"`) and verify `curl` completes cleanly.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **Hourly Charge**: **`$0.045/hour`** per Zonal NAT Gateway (`~$32.85/month`), or **`$0.045/hour` per active Availability Zone** for a Regional NAT Gateway.
- **Data Processing Fee**: **`$0.045/GB`** for all data flowing through the NAT Gateway (inbound + outbound combined on the translation path).
- **Public IPv4 / Elastic IP Fee**: **`$0.005/hour`** (`~$3.65/month`) per attached Elastic IP address.
- **Data Transfer Out (DTO)**: Standard EC2 internet egress (`~$0.09/GB` after first 100 GB/month) plus `$0.01/GB` in each direction (`$0.02/GB` total) if a private workload crosses AZs to reach a Zonal NAT Gateway in another AZ.

### Common Billing Traps & Optimization
1. **The S3/DynamoDB NAT Tax**: Downloading 10 TB/month from S3 via NAT Gateway costs **$450/month** in NAT processing fees—adding a **free S3 Gateway Endpoint** cuts that cost to **$0.00**!
2. **Forgotten Orphaned EIPs**: Deleting a NAT Gateway stops the `$0.045/hr` NAT fee, **but leaves its Elastic IP allocated and billing `$0.005/hr` forever** until `release-address` is called!
3. **Multi-VPC NAT Sprawl (`District M2 B30`)**: Centralizing NAT inside a Shared Services VPC via TGW prevents paying `$36.50/month × 2 AZs` per isolated dev/app VPC.

### Dependency-Ordered Cleanup Script

```bash
# 1. Remove route table references first
aws ec2 delete-route --route-table-id $PRIV_RT_ID --destination-cidr-block 0.0.0.0/0 --region us-east-1

# 2. Delete NAT Gateway and WAIT until deleted
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW_ID --region us-east-1
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_GW_ID --region us-east-1

# 3. Release Elastic IP(s)
aws ec2 release-address --allocation-id $EIP_ALLOC_ID --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Region Check**: Always deploy in **`us-east-1`**.
- **Public Subnet Placement Rule**: In **IndiaSkills District M2 (`B05`)** and **State M1 (`S1-05`)**, private instances patching without public IPs require **NAT Gateway in a Public Subnet** + Private RT `0.0.0.0/0 -> nat-xxx` + strict SG egress (no SSH `22`, no public IPs on EC2).
- **Centralized Shared-Services NAT (`District M2 B30`)**: When asked how to lower cost across many small VPCs without losing Multi-AZ availability, the exact answer is **Centralize NAT in a Shared Services VPC with route sharing (via Transit Gateway), balanced across multiple gateways per AZ**.
- **WSC2024 Cost Ratio `[CR]` Trap**: On **Day 1 / Day 2**, only provision a NAT Gateway if private-subnet compute actually needs external internet access; always attach **free S3 & DynamoDB Gateway Endpoints** (`B2` criteria marks + zero NAT data fees!).
- **Rapid One-Liner Check**:
```bash
aws ec2 describe-nat-gateways --region us-east-1 --query "NatGateways[*].{ID:NatGatewayId,Mode:AvailabilityMode,State:State,Subnet:SubnetId,EIP:NatGatewayAddresses[0].PublicIp}" --output table
```

---

## 14. Official References

- [Amazon VPC NAT Gateways Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Regional NAT Gateways in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-scenarios.html)
- [AWS CLI v2 `create-nat-gateway` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-nat-gateway.html)
- [Monitor NAT Gateways with Amazon CloudWatch](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway-cloudwatch.html)
- [Troubleshoot NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html)
