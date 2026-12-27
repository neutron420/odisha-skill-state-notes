# CIDR and Subnetting in Amazon VPC

## 1. Introduction

**Classless Inter-Domain Routing (CIDR)** and **VPC Subnetting** define the IP address allocation, subnet capacity, and routing boundaries of every network inside **Amazon VPC**. Rather than relying on legacy IPv4 classful boundaries (Class A/B/C), AWS uses variable-length subnet masking (VLSM) written as `<base-IP>/<prefix-length>` (for example, `10.10.0.0/16`), allowing architects to slice a VPC into Availability Zone-scoped subnets sized precisely for load balancers, compute clusters, databases, and Transit Gateway attachments.

### Purpose and Real-World Examples
- **Multi-AZ Tiered Isolation**: Carving a `/16` VPC (`10.10.0.0/16`) into `/24` Public (`10.10.1.0/24`, `10.10.2.0/24`), Private App (`10.10.11.0/24`, `10.10.12.0/24`), Private DB (`10.10.21.0/24`, `10.10.22.0/24`), and `/28` Transit Gateway attachment subnets (`10.10.250.0/28`, `10.10.250.16/28`).
- **Kubernetes / EKS High-Density IP Planning**: Associating a secondary `100.64.0.0/16` (RFC 6598 CGNAT) CIDR block to a VPC so Amazon EKS VPC CNI assigns Pod IPs from `100.64.x.x` without exhausting corporate `10.x.x.x` IP space (`WSC2024 Day 3 Challenge 11` Karpenter burst scaling).
- **Multi-VPC Enterprise & Hybrid Connectivity**: Assigning globally unique, non-overlapping `/16` blocks per VPC and per Region so VPC Peering, AWS Transit Gateway, AWS Site-to-Site VPN, and Direct Connect never experience route collisions.

### Competition & General Use Cases
- **IndiaSkills 2025 District Level Module 1 (`A27`)**: Explicitly tests *why* CIDR planning is mandatory before deploying VPCs and peering relationships — preventing overlapping CIDRs avoids routing conflicts and blocked inter-VPC connectivity later.
- **IndiaSkills 2025 District Level Module 2 (`B11`) & State Level Module 1 (`S1-11`)**: Tests remediation when VPC Peering fails due to overlapping CIDRs — DNS or static route hacks cannot bypass IP overlaps; you must redesign one VPC to a non-overlapping CIDR, migrate subnets, update routes/Security Groups, and verify connectivity.
- **WorldSkills 2024 TP53 Day 1 & Day 3**: `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` (Day 1 peering) and the 5-VPC Transit Gateway topology (Day 3 Challenges 4, 5, 9) depend entirely on non-overlapping CIDRs and properly sized `/28` TGW attachment subnets.

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Traps |
|---|---|---|
| **Deterministic Routing** | Contiguous supernetting allows compact route tables (for example, summarizing `10.10.0.0/16` across TGW/VPN) | Primary VPC CIDR **cannot be resized** after creation; bad initial sizing requires secondary CIDRs or VPC migration |
| **Granular Tier Sizing** | Subnets range flexibly from `/28` (16 IPs) to `/16` (65,536 IPs) | AWS reserves **5 IP addresses per subnet**, leaving only **11 usable IPs** in a `/28` (easy to exhaust with ALB/NAT/EKS ENIs!) |
| **Zero-Downtime Expansion** | Secondary IPv4 CIDRs (up to 4 additional by default) and IPv6 `/56` CIDRs can be attached live | AWS enforces strict RFC 1918 association restrictions (for example, cannot add `172.16.0.0/12` to a `10.0.0.0/16` VPC) |

### When to Use Specific Sizes vs. When NOT to Use
- **Use `/16` (`65,536` IPs) for VPCs** in multi-tier production systems unless corporate IP scarcity dictates `/20`–`/22`; you only pay `$0` for unused private IPs inside a VPC, whereas running out of space forces painful migrations.
- **Use `/24` (`251` usable IPs) for standard subnets** (`Public`, `Private App`, `Private DB`), `/22`–`/20` for high-density EKS/ECS worker subnets, and `/28` (`11` usable IPs) exclusively for Transit Gateway or Network Firewall endpoint attachment subnets (which use 1 ENI IP per AZ).
- **Do NOT use `/28` subnets for Application Load Balancers**: AWS requires each ALB subnet to have at least **8 free IP addresses** (a `/28` starts with 11 usable IPs and immediately leaves almost zero headroom for scaling nodes or NAT Gateways).
- **Do NOT reuse the Default VPC CIDR (`172.31.0.0/16`)** when creating custom VPCs intended for peering or TGW attachment across AWS accounts — every AWS account's Default VPC uses `172.31.0.0/16`, creating guaranteed overlap!

---

## 2. Architecture

### IPv4 CIDR Rules, Subnetting Math & the 5 AWS Reserved IPs

1. **Allowed AWS VPC & Subnet Block Sizes**:
   - **IPv4 VPC CIDR**: Netmask between **`/16`** (`65,536` total IPs) and **`/28`** (`16` total IPs). Recommended standard: RFC 1918 private spaces (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
   - **IPv4 Subnet CIDR**: Netmask between **`/16`** and **`/28`** (must fit entirely inside one of the VPC's CIDR blocks and must not overlap any other subnet in that VPC).
   - **IPv6 VPC & Subnet CIDR**: AWS allocates a fixed **`/56`** IPv6 block to the VPC, and every IPv6-enabled subnet uses a fixed **`/64`** prefix (`2^64` addresses).

2. **The 5 AWS Reserved IP Addresses Per IPv4 Subnet**:
   For **every** IPv4 subnet in Amazon VPC (using example subnet `10.10.1.0/24`), AWS reserves the **first 4** addresses and the **last 1** address (`Usable IPs = 2^(32 - prefix) - 5`):
   - **`.0` (`10.10.1.0`) — Network Address**: Base network identifier (cannot be assigned to any ENI).
   - **`.1` (`10.10.1.1`) — AWS VPC Router**: Implicit subnet default gateway address managed by AWS Hyperplane.
   - **`.2` (`10.10.1.2`) — Reserved by AWS (DNS / Future Use)**: Mapped consistently with the VPC base `+2` AmazonProvidedDNS resolver (`10.10.0.2`).
   - **`.3` (`10.10.1.3`) — Reserved by AWS for Future Use**: Unavailable for ENIs.
   - **Last Address (`10.10.1.255`) — Network Broadcast Address**: Reserved even though Amazon VPC does **not** support Layer 2 broadcast or multicast traffic!

| Subnet Prefix | Total IPs | AWS Reserved | Usable Host IPs | Recommended Competition / Production Role |
|---|---:|---:|---:|---|
| **`/16`** | 65,536 | 5 | **65,531** | Entire VPC supernet (rarely single subnet) |
| **`/20`** | 4,096 | 5 | **4,091** | Large EKS node groups / heavy Batch compute |
| **`/22`** | 1,024 | 5 | **1,019** | Medium container/ECS cluster subnets |
| **`/24`** | 256 | 5 | **251** | Standard Public / Private App / Private DB subnets |
| **`/26`** | 64 | 5 | **59** | Small RDS DB subnets or isolated app tiers |
| **`/27`** | 32 | 5 | **27** | Dedicated ALB/NLB subnets (minimum 8 free IPs met cleanly) |
| **`/28`** | 16 | 5 | **11** | Dedicated **TGW attachment** or **Network Firewall endpoint** subnets only |

3. **Secondary IPv4 CIDR Association Restrictions**:
   By default, a VPC holds **5 IPv4 CIDR blocks** (1 primary + up to 4 secondary, adjustable to 50). AWS enforces strict compatibility rules based on your primary range:

| Existing VPC IPv4 Range | Cannot Associate (Restricted) | Permitted Secondary Associations |
|---|---|---|
| **`10.0.0.0/8`** (RFC 1918) | `172.16.0.0/12`, `192.168.0.0/16` (and cannot add `10.0.0.0/16` if existing block is inside `10.0.0.0/15`) | Other non-overlapping blocks in `10.0.0.0/8`, `100.64.0.0/10` (RFC 6598), or public ranges |
| **`172.16.0.0/12`** or **`192.168.0.0/16`** | `10.0.0.0/8` | Other non-overlapping blocks in `172.16.0.0/12` / `192.168.0.0/16`, `100.64.0.0/10`, or public ranges |
| **Public / `100.64.0.0/10`** | **All** RFC 1918 blocks (`10/8`, `172.16/12`, `192.168/16`) | Other public blocks or non-overlapping `100.64.0.0/10` ranges |

### Non-Overlapping Multi-VPC CIDR Architecture

```mermaid
flowchart TD
    Plan["Enterprise / Competition IP Plan (us-east-1) — Zero Overlap"]
    V1["VPC-1: Data-Ingestion-VPC (10.10.0.0/16)"]
    V2["VPC-2: Data-Processing-VPC (10.20.0.0/16)"]
    V3["VPC-3: Data-Extraction-VPC (10.30.0.0/16)"]
    Hub["VPC Peering Mesh / Transit Gateway Hub"]

    Plan --- V1
    Plan --- V2
    Plan --- V3

    subgraph Sub1["VPC-1 Subnet Slice (10.10.0.0/16)"]
        S1A["Public 1a: 10.10.1.0/24 (251 usable)"]
        S1B["Private App 1a: 10.10.11.0/24 (251 usable)"]
        S1T["TGW Attach 1a: 10.10.250.0/28 (.0-.3,.15 reserved = 11 usable)"]
    end

    subgraph Sub2["VPC-2 Secondary Expansion"]
        S2P["Primary: 10.20.0.0/16"]
        S2S["Secondary CGNAT (EKS Pods): 100.64.0.0/16"]
    end

    V1 --- Sub1
    V2 --- Sub2
    V1 <-->|"Deterministic Route 10.20.0.0/16"| Hub
    V2 <-->|"Deterministic Route 10.10.0.0/16"| Hub
    V3 <-->|"Deterministic Route 10.30.0.0/16"| Hub
```

---

## 3. Prerequisites

- **AWS Account & IAM Role**: `LabRole` (IndiaSkills/AWS Academy), `HengHaTeamRole` (WorldSkills TP53), or admin/network engineer role.
- **Target Region**: `us-east-1` (`N. Virginia`).
- **Required IAM Permissions**:
  - `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:CreateVpc`, `ec2:CreateSubnet`, `ec2:AssociateVpcCidrBlock`, `ec2:DisassociateVpcCidrBlock`, `ec2:CreateTags`
  - Optional IPAM planning: `ec2:CreateIpam`, `ec2:CreateIpamPool`, `ec2:AllocateIpamPoolCidr`
- **Planning Pre-Checks Before Deployment**:
  1. Audit **all** existing VPCs, peered VPCs, Transit Gateway route tables, and VPN/Direct Connect on-prem prefixes to guarantee zero CIDR overlap (`District M1 A27`).
  2. Calculate peak ENI demand per subnet (EC2 + ALB minimum 8 IPs + NAT Gateway + RDS + Lambda Hyperplane ENIs + EKS pods) plus the **5 AWS reserved IPs**.
- **Local Tools**: AWS CLI v2, optional `ipcalc` or Python `ipaddress` module for offline CIDR verification.

---

## 4. AWS Console: Complete Implementation

### Part A: Designing & Creating Non-Overlapping Subnets Inside a VPC
1. **Confirm Region**: Verify **US East (N. Virginia) `us-east-1`** in the Console top-right bar.
2. **Open VPC Console**: Search `VPC` in the AWS Console search bar -> click **VPC**.
3. **Check Existing CIDRs (Overlap Prevention)**:
   - Click **Your VPCs** -> inspect all existing VPC **IPv4 CIDR** columns (e.g., Default `172.31.0.0/16`, `Data-Ingestion-VPC`, etc.).
   - Never choose a CIDR block that intersects any existing peer or TGW VPC.
4. **Add a Secondary IPv4 CIDR Block (When Existing VPC Space Runs Low)**:
   - Select your VPC -> click **Actions** -> **Edit CIDRs**.
   - Click **Add new IPv4 CIDR**.
   - Choose **IPv4 CIDR manual input** and enter a permitted non-overlapping CIDR (e.g., `10.11.0.0/16` or `100.64.0.0/16` if primary is `10.10.0.0/16`) — *Why*: Expands available address space cleanly without recreating the VPC or interrupting running workloads.
   - Click **Save changes**.
5. **Create Properly Sized Subnets**:
   - In the left navigation pane, click **Subnets** -> **Create subnet**.
   - **VPC ID**: Select your VPC (`10.10.0.0/16`).
   - Under **Subnet 1 of N**:
     - **Subnet name**: `prod-public-1a`
     - **Availability Zone**: `us-east-1a` — *Why*: Explicit AZ selection prevents AWS from placing two redundant subnets in the same AZ.
     - **IPv4 VPC CIDR block**: Select `10.10.0.0/16`.
     - **IPv4 subnet CIDR block**: Enter `10.10.1.0/24` (`251` usable IPs; `.0, .1, .2, .3, .255` reserved by AWS).
   - Click **Add new subnet** to define multi-tier slices cleanly in one batch:
     - `prod-public-1b` -> `us-east-1b` -> `10.10.2.0/24`
     - `prod-private-app-1a` -> `us-east-1a` -> `10.10.11.0/24`
     - `prod-private-app-1b` -> `us-east-1b` -> `10.10.12.0/24`
     - `prod-private-db-1a` -> `us-east-1a` -> `10.10.21.0/24`
     - `prod-private-db-1b` -> `us-east-1b` -> `10.10.22.0/24`
     - `prod-tgw-attach-1a` -> `us-east-1a` -> `10.10.250.0/28` (`11` usable IPs for TGW ENI)
     - `prod-tgw-attach-1b` -> `us-east-1b` -> `10.10.250.16/28` (`11` usable IPs for TGW ENI)
   - Click **Create subnet**.
6. **Verify**: On **Subnets**, check the **Available IPv4 addresses** column shows **`251`** for every `/24` and **`11`** for every `/28`, proving the 5 AWS reserved IP addresses are deducted automatically.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Set Region & Offline Python CIDR Overlap Check
```bash
export AWS_REGION="us-east-1"

# Verify zero CIDR overlap against all existing VPCs before creating anything
aws ec2 describe-vpcs \
  --region $AWS_REGION \
  --query "Vpcs[*].{VpcId:VpcId,Name:Tags[?Key=='Name']|[0].Value,CIDRs:CidrBlockAssociationSet[*].CidrBlock}" \
  --output table
```
- **What it does**: Audits all primary and secondary CIDRs currently allocated in `us-east-1` so you never accidentally introduce an overlap (`District M1 A27`).

### Step 1: Create Two Non-Overlapping VPCs (Peer/TGW Ready)
```bash
VPC_A=$(aws ec2 create-vpc --cidr-block 10.10.0.0/16 --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=app-vpc-a},{Key=env,Value=prod}]' \
  --query 'Vpc.VpcId' --output text)

VPC_B=$(aws ec2 create-vpc --cidr-block 10.20.0.0/16 --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=shared-vpc-b},{Key=env,Value=shared}]' \
  --query 'Vpc.VpcId' --output text)

echo "VPC_A=$VPC_A VPC_B=$VPC_B"
```
- **What it does**: Allocates disjoint `/16` blocks (`10.10.0.0/16` and `10.20.0.0/16`) so future VPC Peering or Transit Gateway attachments require zero re-IPing.
- **Captured variables**: `$VPC_A`, `$VPC_B`.

### Step 2: Slice VPC_A into Tiered Subnets + `/28` TGW Attachment Subnets
```bash
PUB_1A=$(aws ec2 create-subnet --vpc-id "$VPC_A" --cidr-block 10.10.1.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=app-public-1a}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

APP_1A=$(aws ec2 create-subnet --vpc-id "$VPC_A" --cidr-block 10.10.11.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=app-private-1a}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

TGW_1A=$(aws ec2 create-subnet --vpc-id "$VPC_A" --cidr-block 10.10.250.0/28 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=app-tgw-1a}]' \
  --region $AWS_REGION --query 'Subnet.SubnetId' --output text)

echo "PUB_1A=$PUB_1A APP_1A=$APP_1A TGW_1A=$TGW_1A"
```
- **What it does**: Creates a `/24` public subnet, `/24` private app subnet, and `/28` TGW attachment subnet in `us-east-1a`.
- **Expected usable IP verification**:
```bash
aws ec2 describe-subnets --subnet-ids "$PUB_1A" "$APP_1A" "$TGW_1A" \
  --region $AWS_REGION \
  --query "Subnets[*].{Name:Tags[?Key=='Name']|[0].Value,CIDR:CidrBlock,UsableIPs:AvailableIpAddressCount}" \
  --output table
```
- **Expected output**:
```text
-----------------------------------------------
|               DescribeSubnets               |
+---------------+---------------+-------------+
|     CIDR      |     Name      |  UsableIPs  |
+---------------+---------------+-------------+
| 10.10.1.0/24  | app-public-1a | 251         |
| 10.10.11.0/24 | app-private-1a| 251         |
| 10.10.250.0/28| app-tgw-1a    | 11          |
+---------------+---------------+-------------+
```

### Step 3: Associate a Secondary CIDR Block (`100.64.0.0/16`) & IPv6 `/56` Block
```bash
# Add RFC 6598 CGNAT secondary IPv4 CIDR (valid alongside 10.10.0.0/16)
SEC_CIDR_ID=$(aws ec2 associate-vpc-cidr-block \
  --vpc-id "$VPC_A" \
  --cidr-block 100.64.0.0/16 \
  --region $AWS_REGION \
  --query 'CidrBlockAssociation.AssociationId' --output text)

# Optionally associate an Amazon-provided IPv6 /56 CIDR block
IPV6_ASSOC_ID=$(aws ec2 associate-vpc-cidr-block \
  --vpc-id "$VPC_A" \
  --amazon-provided-ipv6-cidr-block \
  --region $AWS_REGION \
  --query 'Ipv6CidrBlockAssociation.AssociationId' --output text)

echo "SEC_CIDR_ID=$SEC_CIDR_ID IPV6_ASSOC_ID=$IPV6_ASSOC_ID"
```
- **What it does**: Dynamically appends a `100.64.0.0/16` IPv4 range (e.g., for EKS pods) and a `/56` IPv6 range to `$VPC_A` without touching existing subnets.
- **Note**: Attempting `--cidr-block 172.16.0.0/16` on a `10.10.0.0/16` VPC will immediately fail with `InvalidVpcRange` due to AWS RFC 1918 association restrictions!

### Step 4: Verify Local Routes Auto-Populated for All CIDRs
```bash
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$VPC_A" \
  --region $AWS_REGION \
  --query "RouteTables[*].Routes[*].{Dest:DestinationCidrBlock,IPv6Dest:DestinationIpv6CidrBlock,Target:GatewayId}" \
  --output table
```
- **What it does**: Confirms AWS automatically inserted `local` routes for both `10.10.0.0/16` and `100.64.0.0/16` (and the `/56` IPv6 block) into every route table of `$VPC_A`.

### Step 5: Safe Cleanup
```bash
aws ec2 delete-subnet --subnet-id "$PUB_1A" --region $AWS_REGION
aws ec2 delete-subnet --subnet-id "$APP_1A" --region $AWS_REGION
aws ec2 delete-subnet --subnet-id "$TGW_1A" --region $AWS_REGION
aws ec2 disassociate-vpc-cidr-block --association-id "$SEC_CIDR_ID" --region $AWS_REGION
aws ec2 disassociate-vpc-cidr-block --association-id "$IPV6_ASSOC_ID" --region $AWS_REGION
aws ec2 delete-vpc --vpc-id "$VPC_A" --region $AWS_REGION
aws ec2 delete-vpc --vpc-id "$VPC_B" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**CIDR blocks and subnet allocations are static IP-address-space definitions managed by the AWS VPC control plane — they have NO `Start`, `Stop`, or `Restart` lifecycle.** However, their association states transition carefully:

| Lifecycle Action | States | API Operation | Operational Constraint |
|---|---|---|---|
| **Associate Primary CIDR** | `associating` -> `associated` | `CreateVpc` | Immutable once created; cannot be resized or disassociated |
| **Associate Secondary CIDR** | `associating` -> `associated` | `AssociateVpcCidrBlock` | Must pass RFC 1918 compatibility checks; auto-adds a `local` route to all VPC route tables |
| **Create Subnet Slice** | `pending` -> `available` | `CreateSubnet` | Immutable CIDR once created; AWS reserves `.0`, `.1`, `.2`, `.3`, and last IP immediately |
| **Replace Overlapping Subnet/CIDR** | Create new -> Migrate ENIs -> Delete old | `CreateSubnet` + `DeleteSubnet` | Cannot shrink/expand an existing subnet CIDR in place |
| **Disassociate Secondary CIDR** | `disassociating` -> `disassociated` | `DisassociateVpcCidrBlock` | Fails (`InvalidVpcRange` / `DependencyViolation`) until every subnet inside that CIDR is deleted |

---

## 7. Service-to-Service Integration

### Integration 1: VPC CIDR Planning <-> VPC Peering (`District M1 A27`, `District M2 B11`, `State M1 S1-11`)
- **Purpose**: Connects two VPCs privately (`Data-Ingestion-VPC` <-> `Data-Processing-VPC` <-> `Data-Extraction-VPC`).
- **Prerequisites**: Zero CIDR overlap between any primary or secondary CIDR of Requester VPC and Accepter VPC.
- **Network / Security**: If CIDRs overlap, AWS refuses peering creation/activation (`InvalidVpcPeeringConnection.RangeOverlap`) or fails route insertion. Both VPC route tables require `<Peer_CIDR> -> pcx-*`, and Security Groups allow peer traffic.
- **CLI Commands**:
```bash
# Create peering only after verifying 10.10.0.0/16 != 10.20.0.0/16
PCX_ID=$(aws ec2 create-vpc-peering-connection \
  --vpc-id "$VPC_A" --peer-vpc-id "$VPC_B" --region us-east-1 \
  --query 'VpcPeeringConnection.VpcPeeringConnectionId' --output text)
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id "$PCX_ID" --region us-east-1
```
- **Troubleshooting (`B11` / `S1-11`)**: When two legacy VPCs both use `172.31.0.0/16` or `10.0.0.0/16`, you **cannot** "fix" overlap via DNS or static routes. Migrate workloads from one VPC into a freshly provisioned non-overlapping VPC (or non-overlapping secondary CIDR subnets if keeping one VPC), update routes/SGs, and decommission the conflicting CIDR.

### Integration 2: CIDR Planning <-> AWS Transit Gateway (Summarized Hub-and-Spoke)
- **Purpose**: Connects 3 to 5,000+ VPCs via Transit Gateway (`WSC2024 Day 3 Challenges 4, 5, 9`).
- **Prerequisites**: Non-overlapping spoke CIDRs; dedicated `/28` TGW attachment subnets in ≥2 AZs per VPC so workload subnets stay clean and contiguous.
- **Network / Security**: Contiguous Regional CIDR blocks (e.g., `10.10.0.0/16`, `10.11.0.0/16`, `10.12.0.0/16` summarized as `10.8.0.0/13`) let Centralized Egress VPCs and TGW route tables route thousands of subnets with a single summary route (`10.0.0.0/8` -> `tgw-*`).

### Integration 3: Secondary VPC CIDRs (`100.64.0.0/16`) <-> Amazon EKS VPC CNI
- **Purpose**: Solves pod IP exhaustion in `/24` subnets (`WSC2024 Day 3 Challenge 11` Karpenter autoscaling).
- **Prerequisites**: Secondary CIDR `100.64.0.0/16` associated with VPC -> dedicated CGNAT subnets (`100.64.0.0/19`, `100.64.32.0/19`) created -> EKS VPC CNI (`aws-node`) configured with `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true` and `ENIConfig` CRDs.
- **Testing**: `kubectl get pods -A -o wide` shows pods holding `100.64.x.x` IPs while worker nodes hold `10.10.x.x` IPs, leaving `10.10.x.x` space untouched!

### CIDR & Multi-VPC Integration Diagram

```mermaid
flowchart LR
    CIDR["Global IPAM / CIDR Registry (Zero Overlap)"]
    V1["VPC A: 10.10.0.0/16 + Secondary 100.64.0.0/16 (EKS Pods)"]
    V2["VPC B: 10.20.0.0/16"]
    V3["VPC C: 10.30.0.0/16"]
    TGW["Transit Gateway / VPC Peering (Non-Overlapping Check)"]
    EKS["EKS Pods (100.64.x.x via ENIConfig)"]
    OnPrem["Corporate On-Premises (192.168.0.0/16 via VPN/DX)"]

    CIDR --> V1
    CIDR --> V2
    CIDR --> V3
    CIDR --> OnPrem
    V1 -->|"Pod IP Expansion"| EKS
    V1 <-->|"10.10.0.0/16"| TGW
    V2 <-->|"10.20.0.0/16"| TGW
    V3 <-->|"10.30.0.0/16"| TGW
    OnPrem <-->|"192.168.0.0/16"| TGW
```

---

## 8. Security and Encryption

CIDR addressing itself is a network-layer logical address space and does not encrypt packets; however, strict CIDR planning directly enforces **network boundary isolation**, **zero-trust firewall rules**, and **anti-spoofing controls**:

- **Encryption in Transit & At Rest**:
  - Amazon VPC enforces **anti-spoofing** natively at the Nitro Hyperplane layer (`SourceDestCheck = true` by default on EC2 ENIs), dropping any packet whose source IP does not match an IP explicitly assigned to that ENI within its subnet CIDR.
  - Pair private CIDR segmentation with TLS 1.2/1.3 in transit and KMS CMK encryption at rest on Flow Logs and IPAM audit logs.
- **Least-Privilege Security Group & NACL CIDR Rules**:
  - Never whitelist broad RFC 1918 supernets (`10.0.0.0/8`) or `0.0.0.0/0` in database or backend Security Groups when a narrow subnet CIDR (`10.10.11.0/24`) or Security Group reference (`sg-app`) suffices.
  - **IAM / SCP Guardrails**: Restrict `ec2:AssociateVpcCidrBlock` and `ec2:CreateVpc` in production accounts to prevent rogue overlapping VPC creation (`172.31.0.0/16` collisions).
- **Preventing Accidental Public Exposure via CIDR**:
  - Allocate public subnets (`10.10.1.0/24`, `10.10.2.0/24`), private app subnets (`10.10.11.0/24`, `10.10.12.0/24`), and private DB subnets (`10.10.21.0/24`, `10.10.22.0/24`) in visually distinguishable, non-adjacent numeric ranges so engineers and NACLs immediately recognize tier boundaries by IP octet!

### Security Checklist
- **[Mandatory]** Audit every existing VPC, TGW attachment, and VPN CIDR before deploying new VPCs to enforce **100% non-overlapping CIDRs** (`District M1 A27`, `B11`, `S1-11`).
- **[Mandatory]** Separate Public, Private App, and Private DB CIDRs cleanly so NACL and firewall rules can filter tiers deterministically without accidental rule overlap.
- **[Recommended]** Reserve small `/28` subnets exclusively for infrastructure ENIs (Transit Gateway, Network Firewall) rather than placing application workloads in the same subnet.
- **[Recommended]** Use AWS VPC IP Address Manager (IPAM) across multi-account AWS Organizations to automate non-overlapping CIDR pool allocation.
- **[Optional]** Associate an IPv6 `/56` VPC CIDR only when dual-stack clients require IPv6, and ensure private subnets with IPv6 use an Egress-Only Internet Gateway (`eigw-*`) rather than an IGW (`::/0 -> igw-*` exposes globally routable IPv6 addresses!).
- **[Competition-Specific]** Never launch production or competition resources into the Default VPC (`172.31.0.0/16`) when peering across accounts/VPCs; always check pre-existing VPC CIDRs on WSC2024 Day 1 and Day 3 before attaching TGW or Peering.

---

## 9. Monitoring

- **Subnet IP Exhaustion Metrics & Monitoring**:
  - Amazon VPC publishes subnet utilization via `DescribeSubnets` (`AvailableIpAddressCount`) and **AWS CloudWatch / AWS IPAM** (`IpamPool` / `VpcIPUsage` if IPAM is enabled).
  - Create a lightweight scheduled **AWS Lambda + CloudWatch Custom Metric** (or CloudWatch Synthetic check) polling `AvailableIpAddressCount` on high-churn subnets (EKS node subnets, ALB subnets) and firing an **SNS Alarm** when free IPs drop below `20` (or `< 10` for ALB subnets).
- **VPC Flow Logs Analysis by Subnet CIDR**:
  - Filter Flow Logs by subnet prefix in CloudWatch Logs Insights to spot asymmetric routing or unexpected cross-CIDR scans:
    ```text
    fields @timestamp, srcAddr, dstAddr, dstPort, action
    | filter action = "REJECT" and (dstAddr like /^10\.10\.21\./ or dstAddr like /^10\.10\.22\./)
    | stats count(*) by srcAddr, dstAddr, dstPort
    ```
- **AWS CloudTrail Auditing**:
  - Monitor `CreateVpc`, `CreateSubnet`, `DeleteSubnet`, `AssociateVpcCidrBlock`, `DisassociateVpcCidrBlock`, and IPAM pool changes.

---

## 10. Verification

### AWS Console Verification
1. Open **VPC** -> **Your VPCs** -> select VPC -> **CIDRs** tab -> verify Primary and any Secondary IPv4/IPv6 CIDRs show status **`associated`**.
2. Open **VPC** -> **Subnets** -> verify **Available IPv4 addresses** matches `2^(32 - prefix) - 5` (minus running ENIs) and **no two subnets overlap**.
3. Check **VPC** -> **Peering connections** / **Transit Gateway route tables** -> confirm zero CIDR overlap warnings or inactive routes.

### AWS CLI Verification Commands
```bash
# 1. Verify all VPC CIDRs and association states
aws ec2 describe-vpcs \
  --region us-east-1 \
  --query "Vpcs[*].{Name:Tags[?Key=='Name']|[0].Value,VpcId:VpcId,Cidrs:CidrBlockAssociationSet[*].{Cidr:CidrBlock,State:CidrBlockState.State}}" \
  --output json

# 2. Verify usable IP counts per subnet (checking the 5-IP deduction & exhaustion headroom)
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_A" \
  --region us-east-1 \
  --query "Subnets[*].{Name:Tags[?Key=='Name']|[0].Value,AZ:AvailabilityZone,CIDR:CidrBlock,FreeIPs:AvailableIpAddressCount}" \
  --output table

# 3. Quick Python overlap detector across all VPCs in us-east-1
python3 -c '
import json, subprocess, ipaddress
vpcs = json.loads(subprocess.check_output(["aws","ec2","describe-vpcs","--region","us-east-1"]))["Vpcs"]
nets = [(v["VpcId"], ipaddress.ip_network(c["CidrBlock"])) for v in vpcs for c in v["CidrBlockAssociationSet"] if c["CidrBlockState"]["State"]=="associated"]
for i, (id1, n1) in enumerate(nets):
    for id2, n2 in nets[i+1:]:
        if n1.overlaps(n2):
            print(f"OVERLAP DETECTED: {id1} ({n1}) overlaps {id2} ({n2})")
'
```
- **Failure Indicators**: Overlapping output printed by the Python check, `AvailableIpAddressCount < 8` in an ALB subnet, or `CidrBlockState.State = failing`.

---

## 11. Troubleshooting

### Case 1: VPC Peering / Transit Gateway Fails Due to Overlapping CIDRs (`District M2 B11`, `State M1 S1-11`)
- **Symptom**: Inter-VPC traffic fails silently, `create-vpc-peering-connection` rejects activation, or adding `<Remote_CIDR> -> pcx-*` fails with `InvalidRoute.Malformed` / `RouteAlreadyExists`.
- **Diagnosis**: Both VPCs share intersecting IPv4 CIDRs (most commonly two Default VPCs both using `172.31.0.0/16` or two custom VPCs both created with `10.0.0.0/16`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[*].{ID:VpcId,Name:Tags[?Key=='Name']|[0].Value,CIDR:CidrBlock}" --output table
aws ec2 describe-vpc-peering-connections --region us-east-1 --query "VpcPeeringConnections[*].{Id:VpcPeeringConnectionId,Status:Status.Code,Msg:Status.Message}"
```
- **Root Cause**: AWS prohibits overlapping CIDRs in VPC Peering and causes non-deterministic/blackholed longest-prefix-match routing in Transit Gateway. DNS changes or extra static routes **cannot** override IP-layer CIDR collisions.
- **Fix**:
  1. Provision a new VPC (or migrate the smaller workload VPC) using a **non-overlapping CIDR** (for example, `10.20.0.0/16`).
  2. Recreate subnets, launch/migrate instances/RDS snapshots into the new CIDR, establish Peering/TGW, update Route Tables and Security Groups, validate traffic, then delete the old overlapping VPC.
  *(If only specific unused subnets overlapped inside a secondary CIDR, disassociate the conflicting secondary CIDR instead.)*
- **Verification**: Peering status transitions to `active`, route table entries show `active`, and `nc -zv <REMOTE_IP> <PORT>` succeeds cleanly.

### Case 2: `InsufficientFreeAddressesInSubnet` When Scaling EC2, Lambda, or Creating an ALB
- **Symptom**: Launching an ALB returns `Subnet 'subnet-...' does not have enough free addresses` (requires `>= 8` free IPs), or Auto Scaling / EKS pods stay `Pending`.
- **Diagnosis**: A `/28` (`11` usable IPs) or `/27` (`27` usable IPs) subnet ran out of free private IPs because AWS already reserved 5 IPs (`.0`, `.1`, `.2`, `.3`, broadcast) and existing ENIs consumed the remainder.
- **Diagnostic Commands**:
```bash
aws ec2 describe-subnets --subnet-ids "$SUBNET_ID" --region us-east-1 --query "Subnets[0].{CIDR:CidrBlock,FreeIPs:AvailableIpAddressCount}"
aws ec2 describe-network-interfaces --filters "Name=subnet-id,Values=$SUBNET_ID" --region us-east-1 --query "NetworkInterfaces[*].{ENI:NetworkInterfaceId,IP:PrivateIpAddress,Desc:Description}"
```
- **Root Cause**: Subnet netmask chosen was too small for workload ENI growth (plus AWS's 5 reserved IPs).
- **Fix**: Create a larger replacement subnet (e.g., `/24` or `/22`) in the same AZ — optionally after associating a secondary VPC CIDR if the primary VPC CIDR is full — and migrate ALB/ASG/Lambda to the larger subnet.
- **Verification**: `AvailableIpAddressCount` shows ample headroom (`>= 200` for `/24`) and ALB/ASG scales cleanly.

### Case 3: `InvalidVpcRange` When Adding a Secondary IPv4 CIDR Block (`172.16.0.0/16` to `10.10.0.0/16`)
- **Symptom**: `aws ec2 associate-vpc-cidr-block --vpc-id $VPC_ID --cidr-block 172.16.0.0/16` fails with `The CIDR '172.16.0.0/16' is restricted.`
- **Diagnosis**: Mixing restricted RFC 1918 ranges in the same VPC.
- **Diagnostic Commands**:
```bash
aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --query "Vpcs[0].CidrBlockAssociationSet" --region us-east-1
```
- **Root Cause**: AWS prohibits associating `172.16.0.0/12` or `192.168.0.0/16` to a VPC whose existing CIDR lies in `10.0.0.0/8` (and vice versa).
- **Fix**: Choose another unused block inside `10.0.0.0/8` (e.g., `10.11.0.0/16`) OR use RFC 6598 `100.64.0.0/10` (e.g., `100.64.0.0/16`).
- **Verification**: `associate-vpc-cidr-block` returns `CidrBlockState.State: associated`.

### Case 4: `InvalidSubnet.Conflict` When Creating a New Subnet
- **Symptom**: `create-subnet` fails with `The CIDR '10.10.1.128/25' conflicts with another subnet.`
- **Diagnosis**: The proposed CIDR mathematically intersects an existing subnet in the same VPC (`10.10.1.0/24` covers `.0`–`.255`, so `.128/25` overlaps `.128`–`.255`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[*].{Id:SubnetId,Cidr:CidrBlock}" --output table --region us-east-1
```
- **Fix**: Calculate the next non-overlapping boundary (e.g., `10.10.2.0/24` or `10.10.3.0/25`) on a clean bit boundary.
- **Verification**: `create-subnet` succeeds and returns the new `SubnetId`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Traps
- **IPv4 CIDR & Subnets**: `$0.00` for primary/secondary CIDRs and private subnet IP allocations.
- **Public IPv4 Addresses (`$0.005/hour` per IP = `~$3.60/month`)**: As of February 2024, **every AWS Public IPv4 address** (whether in use on an EC2/NAT/ALB or idle EIP!) costs `$0.005/hr` (`~$3.60/mo`). Oversizing public workloads unnecessarily increases public IPv4 charges; keeping backend tiers on **private RFC 1918 CIDRs** saves money and improves security!
- **AWS VPC IPAM (Optional)**: Active Tier costs `$0.00027/hr` per active IP address managed across pools (`Free Tier` available for single-account basic planning).

### Safe Dependency-Ordered Cleanup
1. Delete any workloads/ENIs holding private IPs in target subnets.
2. Delete subnets inside secondary CIDRs (`aws ec2 delete-subnet`).
3. Disassociate secondary CIDR blocks (`aws ec2 disassociate-vpc-cidr-block`).
4. Delete VPC (`aws ec2 delete-vpc`) if retiring the entire network.

---

## 13. Competition Quick Notes

- **5 Reserved IPs Rule (Instant Exam Recall)**: `.0` (network), `.1` (VPC router), `.2` (DNS/AWS reserved), `.3` (AWS reserved), and last IP (broadcast). Formula = **`2^(32 - mask) - 5`**:
  - `/24` = **251 usable** | `/25` = **123 usable** | `/26` = **59 usable** | `/27` = **27 usable** | `/28` = **11 usable**.
- **Never Overlap CIDRs (`District M1 A27`, `District M2 B11`, `State M1 S1-11`)**:
  - Default VPC in every account is `172.31.0.0/16` — **never** use `172.31.0.0/16` for custom peered VPCs.
  - Standard competition pattern: `10.10.0.0/16`, `10.20.0.0/16`, `10.30.0.0/16`, or `10.1.0.0/16`, `10.2.0.0/16`, `10.3.0.0/16`.
- **Remember AWS Subnet Size Limits**: Minimum `/28` (16 total, 11 usable), Maximum `/16` (65,536 total, 65,531 usable).
- **Quick CLI Audit One-Liner**:
```bash
aws ec2 describe-subnets --region us-east-1 --query "Subnets[*].{VPC:VpcId,Name:Tags[?Key=='Name']|[0].Value,AZ:AvailabilityZone,CIDR:CidrBlock,Free:AvailableIpAddressCount}" --output table
```
- **Checklist**:
  - [ ] All VPC primary and secondary CIDRs verified zero-overlap before Peering/TGW
  - [ ] Subnets explicitly assigned across ≥2 AZs (`us-east-1a`, `us-east-1b`)
  - [ ] ALB subnets have `>= 8` free IPs (`/24` or `/27` minimum)
  - [ ] TGW / Firewall attachment subnets cleanly sliced as `/28` (`11` usable IPs)
  - [ ] Public IPv4 assigned ONLY where internet ingress/NAT requires it (saving `$0.005/hr` per IP)

---

## 14. Official References

- [VPC CIDR blocks — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
- [Subnets for your VPC — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Amazon VPC quotas — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [AWS CLI v2 `associate-vpc-cidr-block` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/associate-vpc-cidr-block.html)
- [AWS CLI v2 `create-subnet` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-subnet.html)
