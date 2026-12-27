# AWS Transit Gateway

## 1. Introduction
**AWS Transit Gateway (TGW)** is a regional, highly available managed Layer-3 network transit hub that interconnects Amazon Virtual Private Clouds (VPCs), AWS Site-to-Site VPNs, AWS Direct Connect Gateways, SD-WAN appliances (Connect), and peer Transit Gateways in other AWS Regions through a single **hub-and-spoke** topology.

Instead of managing `N*(N-1)/2` point-to-point VPC Peering links (`10` peerings for `5` VPCs, `45` peerings for `10` VPCs), each VPC attaches once to the Transit Gateway (`N` attachments), and Transit Gateway Route Tables control **transitive routing** and **network segmentation** between spokes, shared services, inspection VPCs, and on-premises networks.

### Real-World & Competition Examples
- **Enterprise Multi-VPC Hub**: Centralizing 50+ Dev, Staging, Prod, and Shared-Services VPCs with strict Prod-to-Dev isolation using separate TGW Route Tables (`Prod-RT`, `Dev-RT`, `Shared-RT`).
- **Centralized Egress & Inspection**: Routing all `0.0.0.0/0` internet egress from spoke VPCs through a single [AWS Network Firewall](./aws-network-firewall.md) Inspection VPC using **TGW Appliance Mode** (`WSC2024 Day 3 Challenge 9`).
- **WSC2024 Day 3 Challenge 4 ("Upgrade Peering Connections")**: **Aegis Corp** (regulated financial enterprise) and **Ninja Operations** (AWS partner) migrate existing intra-regional VPC Peering in `us-east-1` to an AWS Transit Gateway with strict security isolation so future VPCs scale seamlessly (`2.00 marks` with `0 clues`).
- **WSC2024 Day 3 Challenge 5 ("Rebuild Your Application in a Disrupted Network")**: **SuperTech Co., Ltd.** test account was compromised, wiping the Transit Gateway and resources while leaving **5 VPCs** intact. You must rebuild the TGW hub, re-attach all 5 VPCs, clear `blackhole` routes, and restore RDS and application connectivity (`2.00 marks` with `0 clues`).

### Advantages vs. Disadvantages
| Dimension | Advantages | Disadvantages / Limitations |
|---|---|---|
| **Scalability** | Scales up to **5,000 VPC attachments** per Transit Gateway; eliminates full-mesh peering sprawl. | Incurs hourly attachment fee (`$0.05/hr/VPC`) + data processing (`$0.02/GB`), making it costlier than free VPC Peering for 2 simple VPCs. |
| **Routing & Security** | Supports **transitive routing**, **isolated TGW Route Tables** (VRF-like segmentation), **Appliance Mode**, and **blackhole routes**. | **Does NOT support cross-VPC Security Group ID references** (`sg-...` from another VPC fails)—must use CIDR blocks or Managed Prefix Lists. |
| **Hybrid Reachability** | Unifies VPCs, VPN (with ECMP bandwidth aggregation), and Direct Connect Gateway on one control plane. | Still requires **non-overlapping CIDRs** across all communicating attachments (unless NAT/PrivateLink is placed in between). |

### When to Use vs. When NOT to Use
- **Use AWS Transit Gateway when**:
  - You connect **3–5+ VPCs** (`WSC2024 Day 3 Challenge 4 & 5`), need centralized traffic segmentation, or connect VPCs to VPN/Direct Connect hubs.
  - You deploy centralized egress / inline inspection ([AWS Network Firewall](./aws-network-firewall.md), `Challenge 9`) requiring **Appliance Mode**.
- **Do NOT use AWS Transit Gateway when**:
  - You only have **2–3 static VPCs** with tight cost constraints and no transitive/inspection requirements (use free [VPC Peering](./vpc-peering.md), e.g., **WSC2024 Day 1**).
  - Connected VPCs have **overlapping CIDRs** and cannot be re-addressed (use [AWS PrivateLink](./aws-privatelink.md)).

---

## 2. Architecture

### Internal Workings: Two-Layer Routing Model
Traffic across AWS Transit Gateway traverses **two independent routing planes**:
1. **VPC Subnet Route Tables** (inside each VPC): Decide *which* packets exit the VPC toward `tgw-<id>` (e.g., `10.0.0.0/8 -> tgw-0abc...` or `0.0.0.0/0 -> tgw-0abc...`).
2. **Transit Gateway Route Tables** (inside the TGW): Decide *which* destination attachment receives the packet based on the **Association** and **Propagation/Static Routes** of the incoming attachment.

```mermaid
flowchart TB
    subgraph SpokeA["Spoke VPC A - App (10.10.0.0/16)"]
        AppA["App Instance (10.10.11.10)"]
        ATGW["TGW Subnet A (/28)"]
        RTA["VPC RT: 10.0.0.0/8 -> tgw-hub"]
    end

    subgraph SpokeB["Spoke VPC B - RDS (10.20.0.0/16)"]
        RDSB["RDS PostgreSQL (10.20.21.50)"]
        BTGW["TGW Subnet B (/28)"]
        RTB["VPC RT: 10.0.0.0/8 -> tgw-hub"]
    end

    subgraph InspectVPC["Central Inspection / Shared VPC (10.100.0.0/16)"]
        FW["Network Firewall / Shared Tooling"]
        ITGW["TGW Attachment (ApplianceMode=enable)"]
    end

    subgraph TGW["AWS Transit Gateway (us-east-1)"]
        RT_Spoke["TGW Spoke Route Table (Assoc: A, B)"]
        RT_Shared["TGW Shared/Inspect Route Table (Assoc: Inspect)"]
    end

    AppA --> ATGW -->|"Attachment A"| RT_Spoke
    RT_Spoke -->|"Propagated or Static Route"| ITGW
    ITGW -->|"5-Tuple AZ Pinned"| FW
    FW --> ITGW -->|"Attachment Inspect"| RT_Shared
    RT_Shared -->|"Propagated 10.20.0.0/16"| BTGW --> RDSB
```

### Core Components & Concepts
- **Dedicated TGW Attachment Subnets (`/28`)**: AWS places an Elastic Network Interface (ENI) for the TGW inside one subnet per Availability Zone you select. Always create dedicated small `/28` subnets (11 usable AWS IPs) specifically for TGW attachments so workload NACLs and route tables remain decoupled from TGW transit routing.
- **TGW Route Table Association**: Maps an attachment's **inbound** packets to **exactly one** TGW Route Table (`1:1` association per attachment).
- **TGW Route Table Propagation**: Automatically advertises an attachment's CIDR prefixes into one or more target TGW Route Tables (`N:M` propagation).
- **Default Route Table Behavior**: By default, `DefaultRouteTableAssociation=enable` and `DefaultRouteTablePropagation=enable` turn TGW into a flat "allow-all" mesh. **In regulated or competition architectures (`Challenge 4`, `Challenge 9`)**, disable default association/propagation and build explicit segmented TGW Route Tables!
- **Appliance Mode (`ApplianceModeSupport=enable`)**: By default, TGW prefers AZ-local routing (keeps traffic within the same AZ if the destination attachment has an ENI in that AZ). However, if AZ-a sends traffic through an Inspection VPC to AZ-b or an internet NAT in AZ-b, return packets could enter a different AZ ENI and break stateful firewall sessions. Enabling **Appliance Mode** on the Inspection VPC attachment forces TGW to hash the flow's 5-tuple and pin both directions to the **same AZ**!

---

## 3. Prerequisites
- **AWS Account & Role**: `us-east-1` competition region using `LabRole`, `HengHaTeamRole`, or an IAM role with EC2 Transit Gateway permissions.
- **Required IAM Permissions**:
  - `ec2:CreateTransitGateway`, `ec2:CreateTransitGatewayVpcAttachment`, `ec2:ModifyTransitGatewayVpcAttachment`
  - `ec2:CreateTransitGatewayRouteTable`, `ec2:AssociateTransitGatewayRouteTable`, `ec2:EnableTransitGatewayRouteTablePropagation`, `ec2:CreateTransitGatewayRoute`
  - `ec2:CreateRoute`, `ec2:ReplaceRoute`, `ec2:DeleteRoute`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateTags`
  - *(Cross-Account Sharing)*: AWS Resource Access Manager (`ram:CreateResourceShare`, `ram:AssociateResourceShare`).
- **Dependent AWS Resources**:
  - Two or more VPCs with **non-overlapping CIDRs** (and `enableDnsSupport=true`, `enableDnsHostnames=true`).
  - At least 1 subnet (preferably dedicated `/28` subnets across ≥2 AZs) in each attached VPC.
- **Local Tools**: AWS CLI v2, SSM Session Manager (`session-manager-plugin`), `jq` (optional).

---

## 4. AWS Console: Complete Implementation

### Step 1: Create the AWS Transit Gateway
1. Open the AWS Management Console in **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** -> click **VPC**.
3. In the left sidebar, scroll to **Transit gateways** -> click **Transit gateways** -> **Create transit gateway**.
4. Configure key parameters:
   - **Name tag**: `main-hub-tgw`
   - **Description**: `Hub TGW for multi-VPC segmentation`
   - **Amazon side ASN**: `64512` *(Default private BGP ASN; only change if connecting to an existing BGP peer with conflicting ASN).*
   - **DNS support**: **Checked** *(Allows Route 53 Private Hosted Zones and cross-VPC DNS resolution where configured).*
   - **VPN ECMP support**: **Checked** *(Allows multi-tunnel VPN bandwidth aggregation).*
   - **Default route table association**: **Uncheck** for strict financial/firewall segmentation (`Challenge 4` / `Challenge 9`), OR **Check** for quick flat connectivity (`Challenge 5` restoration if flat mesh is desired).
   - **Default route table propagation**: **Uncheck** when using custom route tables; **Check** only for flat mesh.
   - **Auto accept shared attachments**: **Uncheck** (recommended in regulated accounts so cross-account attachments require explicit approval).
   - **Tags**: `Name = main-hub-tgw`, `env = production`.
5. Click **Create transit gateway** and wait until **State** changes from `pending` to **available** (~30–60 seconds).

### Step 2: Create Transit Gateway VPC Attachments
1. In the VPC left sidebar, click **Transit gateway attachments** -> **Create transit gateway attachment**.
2. Configure for each VPC (e.g., `Aegis-App-VPC`, `Ninja-Ops-VPC`, or all 5 VPCs in `Challenge 5`):
   - **Name tag**: `tgw-attach-<vpc-name>`
   - **Transit gateway ID**: Select `main-hub-tgw` (`tgw-...`).
   - **Attachment type**: **VPC**.
   - **DNS support**: **Checked**.
   - **Appliance mode support**: **Unchecked** for normal App/DB Spoke VPCs; **CHECKED (`enable`)** if attaching a stateful Firewall / Inspection VPC!
   - **VPC ID**: Select the target VPC.
   - **Subnet IDs**: Select **1 dedicated TGW subnet per Availability Zone** (e.g., `10.10.250.0/28` in `us-east-1a` and `10.10.250.16/28` in `us-east-1b`).
3. Click **Create transit gateway attachment** and repeat for all participating VPCs. Wait until all attachments are **Available**.

### Step 3: Configure TGW Route Tables (Association & Propagation)
*(If you unchecked Default Route Table Association/Propagation for segmented security)*:
1. Click **Transit gateway route tables** -> **Create transit gateway route table**.
   - Create `TGW-Spoke-RT` and `TGW-Ops-Shared-RT` (select `main-hub-tgw`).
2. Select `TGW-Spoke-RT`:
   - **Associations** tab -> **Create association** -> associate Spoke VPC attachments (`App-VPC`, `DB-VPC`).
   - **Propagations** tab -> **Create propagation** -> propagate `Ninja-Ops-VPC` (and `DB-VPC` if Spoke->DB is permitted). Do **NOT** propagate `Dev-VPC` into `Prod-RT` if isolation is required!
   - **Routes** tab -> **Create static route** (if sending `0.0.0.0/0` to an Inspection VPC or adding a **Blackhole** route to drop unauthorized cross-env CIDRs like `10.99.0.0/16`).
3. Select `TGW-Ops-Shared-RT`:
   - **Associations** tab -> associate `Ninja-Ops-VPC` attachment.
   - **Propagations** tab -> propagate all managed Aegis Corp Spoke VPC attachments so Ninja Operations can reach every managed VPC bidirectionally.

### Step 4: Update Every VPC's Subnet Route Tables
1. Navigate to **VPC -> Route tables**.
2. For each workload subnet route table (and each TGW attachment subnet route table if routing to an internal firewall first):
   - **Routes -> Edit routes -> Add route**:
   - **Destination**: Remote VPC CIDR (e.g., `10.20.0.0/16`) or supernet (`10.0.0.0/8` / `172.16.0.0/12`) or `0.0.0.0/0` (for centralized egress).
   - **Target**: **Transit Gateway** -> select `tgw-...`.
   - **CRITICAL (`Challenge 5`)**: Check for any existing routes in **Blackhole** state pointing to an old deleted `tgw-...` ID, and **Edit/Replace** them with the new `tgw-...` ID!
3. Click **Save changes**.

### Step 5: Update Security Groups (CIDR-Based — NOT SG IDs!)
1. Navigate to **VPC -> Security groups**.
2. Select target resource Security Groups (e.g., `RDS-SG`, `App-SG`, `Management-SG`).
3. **Edit inbound rules -> Add rule**:
   - Set **Protocol/Port** (e.g., `TCP 5432`, `TCP 443`).
   - **Source**: Enter the **remote VPC's CIDR block** (e.g., `10.10.0.0/16`) or a Managed Prefix List. **WARNING**: Entering another VPC's Security Group ID (`sg-...`) fails across Transit Gateway!
4. Click **Save rules**.

---

## 5. AWS CLI: Complete Implementation

### Set Region Context
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION
```

### 1. Create the Transit Gateway (Segmented Mode)
```bash
TGW_ID=$(aws ec2 create-transit-gateway \
  --description "Competition Hub Transit Gateway" \
  --options AmazonSideAsn=64512,AutoAcceptSharedAttachments=disable,DefaultRouteTableAssociation=disable,DefaultRouteTablePropagation=disable,DnsSupport=enable,VpnEcmpSupport=enable \
  --tag-specifications 'ResourceType=transit-gateway,Tags=[{Key=Name,Value=main-hub-tgw},{Key=env,Value=wsc2024}]' \
  --region $AWS_REGION \
  --query 'TransitGateway.TransitGatewayId' --output text)

echo "Waiting for TGW: $TGW_ID"
while [ "$(aws ec2 describe-transit-gateways --transit-gateway-ids $TGW_ID --region $AWS_REGION --query 'TransitGateways[0].State' --output text)" != "available" ]; do
  sleep 5
done
echo "TGW Available: $TGW_ID"
```
- **What it does**: Creates a regional TGW with isolated manual route table control (`DefaultRouteTableAssociation=disable`, `DefaultRouteTablePropagation=disable`).
- **Parameters**:
  - `AmazonSideAsn=64512`: BGP ASN for hybrid VPN/Direct Connect peering.
  - `DnsSupport=enable`: Enables private DNS resolution across TGW-attached VPCs when using Route 53 Private Hosted Zones / Resolver.
- **Captured ID**: `<TGW_ID>` (`tgw-...`).

### 2. Create VPC Attachments (Spokes + Optional Appliance Mode Inspection VPC)
```bash
# Attach Aegis Workload VPC (Normal Spoke)
ATTACH_AEGIS=$(aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id $TGW_ID \
  --vpc-id $VPC_AEGIS_ID \
  --subnet-ids $AEGIS_TGW_SUB_A $AEGIS_TGW_SUB_B \
  --options DnsSupport=enable,ApplianceModeSupport=disable \
  --tag-specifications 'ResourceType=transit-gateway-attachment,Tags=[{Key=Name,Value=attach-aegis-vpc}]' \
  --region $AWS_REGION \
  --query 'TransitGatewayVpcAttachment.TransitGatewayAttachmentId' --output text)

# Attach Ninja Operations / Inspection VPC (Enable Appliance Mode if stateful firewall/NAT inspection!)
ATTACH_OPS=$(aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id $TGW_ID \
  --vpc-id $VPC_OPS_ID \
  --subnet-ids $OPS_TGW_SUB_A $OPS_TGW_SUB_B \
  --options DnsSupport=enable,ApplianceModeSupport=enable \
  --tag-specifications 'ResourceType=transit-gateway-attachment,Tags=[{Key=Name,Value=attach-ninja-ops}]' \
  --region $AWS_REGION \
  --query 'TransitGatewayVpcAttachment.TransitGatewayAttachmentId' --output text)

# Wait for attachments to reach 'available'
for ATT in $ATTACH_AEGIS $ATTACH_OPS; do
  while [ "$(aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids $ATT --region $AWS_REGION --query 'TransitGatewayVpcAttachments[0].State' --output text)" != "available" ]; do
    sleep 5
  done
  echo "Attachment Ready: $ATT"
done
```
- **What it does**: Deploys TGW ENIs into the selected AZ subnets of each VPC.
- **CRITICAL**: Include 1 subnet from **every AZ where workloads run** inside that VPC (otherwise traffic from an unattached AZ cannot reach TGW or suffers cross-AZ charges/isolation).
- **Appliance Mode Post-Creation Toggle** (if an attachment already exists):
  ```bash
  aws ec2 modify-transit-gateway-vpc-attachment \
    --transit-gateway-attachment-id $ATTACH_OPS \
    --options ApplianceModeSupport=enable \
    --region $AWS_REGION
  ```

### 3. Create Segmented TGW Route Tables, Associations, Propagations & Static/Blackhole Routes
```bash
# Create TGW Route Tables
TGW_RT_AEGIS=$(aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id $TGW_ID \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=tgw-rt-aegis}]' \
  --region $AWS_REGION --query 'TransitGatewayRouteTable.TransitGatewayRouteTableId' --output text)

TGW_RT_OPS=$(aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id $TGW_ID \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=tgw-rt-ops}]' \
  --region $AWS_REGION --query 'TransitGatewayRouteTable.TransitGatewayRouteTableId' --output text)

# Associate each attachment with its own TGW Route Table
aws ec2 associate-transit-gateway-route-table \
  --transit-gateway-route-table-id $TGW_RT_AEGIS \
  --transit-gateway-attachment-id $ATTACH_AEGIS --region $AWS_REGION

aws ec2 associate-transit-gateway-route-table \
  --transit-gateway-route-table-id $TGW_RT_OPS \
  --transit-gateway-attachment-id $ATTACH_OPS --region $AWS_REGION

# Cross-Propagate allowed CIDRs (Hub-and-Spoke: Spokes talk to Ops, NOT directly to unauthorized spokes)
aws ec2 enable-transit-gateway-route-table-propagation \
  --transit-gateway-route-table-id $TGW_RT_AEGIS \
  --transit-gateway-attachment-id $ATTACH_OPS --region $AWS_REGION

aws ec2 enable-transit-gateway-route-table-propagation \
  --transit-gateway-route-table-id $TGW_RT_OPS \
  --transit-gateway-attachment-id $ATTACH_AEGIS --region $AWS_REGION

# Optional: Add Static Blackhole Route to explicitly block a restricted CIDR
aws ec2 create-transit-gateway-route \
  --transit-gateway-route-table-id $TGW_RT_AEGIS \
  --destination-cidr-block 10.99.0.0/16 \
  --blackhole --region $AWS_REGION
```
- **What it does**: Creates two VRF-style routing domains—Aegis spokes communicate with Ninja Ops, while cross-spoke traffic between isolated Aegis VPCs is blocked unless explicitly propagated or routed!

### 4. Update VPC Subnet Route Tables (and Replace Any Disrupted Blackhole Routes)
```bash
# Add or replace route in Aegis VPC Route Table -> Ninja Ops CIDR via new TGW
aws ec2 create-route \
  --route-table-id $AEGIS_PRIV_RT \
  --destination-cidr-block $OPS_CIDR \
  --transit-gateway-id $TGW_ID --region $AWS_REGION \
|| aws ec2 replace-route \
  --route-table-id $AEGIS_PRIV_RT \
  --destination-cidr-block $OPS_CIDR \
  --transit-gateway-id $TGW_ID --region $AWS_REGION

# Add or replace route in Ninja Ops VPC Route Table -> Aegis Supernet/CIDR via new TGW
aws ec2 create-route \
  --route-table-id $OPS_PRIV_RT \
  --destination-cidr-block $AEGIS_CIDR \
  --transit-gateway-id $TGW_ID --region $AWS_REGION \
|| aws ec2 replace-route \
  --route-table-id $OPS_PRIV_RT \
  --destination-cidr-block $AEGIS_CIDR \
  --transit-gateway-id $TGW_ID --region $AWS_REGION
```
- **Why `create-route || replace-route`?** In **`Challenge 5`**, disrupted VPC route tables frequently still hold a `blackhole` route for the same destination CIDR pointing to the deleted old TGW ID—`create-route` fails with `RouteAlreadyExists`, whereas `replace-route` cleanly overwrites the blackhole entry with the new `$TGW_ID`!

### 5. Verify & Clean Up (Dependency Order)
```bash
# Inspect effective routes inside a TGW Route Table
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id $TGW_RT_AEGIS \
  --filters "Name=state,Values=active,blackhole" --region $AWS_REGION

# Cleanup order: VPC Routes -> TGW Route Tables/Propagations -> Attachments -> TGW
aws ec2 delete-route --route-table-id $AEGIS_PRIV_RT --destination-cidr-block $OPS_CIDR --region $AWS_REGION
aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id $ATTACH_AEGIS --region $AWS_REGION
aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id $ATTACH_OPS --region $AWS_REGION
# Wait until attachments are 'deleted' before deleting TGW!
aws ec2 delete-transit-gateway --transit-gateway-id $TGW_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
AWS Transit Gateway is a **managed regional virtual router** running on the AWS Hyperplane—it has **no EC2 instances to start, stop, or reboot**.

| Lifecycle Phase | States & Actions | Operational Notes |
|---|---|---|
| **Creation** | `pending` -> `available` | Takes ~30–60s for TGW, ~30–90s per VPC attachment. |
| **Attachment Modification** | `modifying` -> `available` | Adding/removing AZ subnets (`modify-transit-gateway-vpc-attachment`) or toggling `ApplianceModeSupport` occurs in-place with minimal or zero impact on unaffected AZs. |
| **Routing Control** | `associating` -> `associated` \| `disassociating` | Changing a TGW Route Table association takes a few seconds and immediately swaps the active forwarding table. |
| **Disable Traffic (Isolation)** | Disable Propagation / Add `--blackhole` Route / Disassociate | Because there is no "Stop TGW" button, isolate a compromised VPC instantly by adding a `--blackhole` static route or disassociating its TGW Route Table. |
| **Deletion** | `deleting` -> `deleted` | Requires **all** attachments (VPC, VPN, Peering, DXGW) and custom TGW route tables to be deleted first; leaves VPC subnet routes in `blackhole` state until cleaned up. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    subgraph Day3Ch4["WSC2024 Day 3 Challenge 4: Aegis Corp Migration"]
        Ninja["Ninja Ops VPC (10.50.0.0/16)"] <-->|"TGW-RT-Ops"| TGW4["Transit Gateway (us-east-1)"]
        TGW4 <-->|"TGW-RT-Prod"| AegisP["Aegis Prod VPC (10.10.0.0/16)"]
        TGW4 <-->|"TGW-RT-Dev (Isolated from Prod)"| AegisD["Aegis Dev VPC (10.20.0.0/16)"]
    end

    subgraph Day3Ch5["WSC2024 Day 3 Challenge 5: SuperTech 5-VPC Rebuild"]
        V1["App VPC 1"] <--> TGW5["New TGW Hub"]
        V2["Web VPC 2"] <--> TGW5
        V3["Shared VPC 3"] <--> TGW5
        V4["Batch VPC 4"] <--> TGW5
        TGW5 <--> V5["Database VPC 5 (RDS)"]
    end
```

### Integration 1: Migrating VPC Peering to TGW (`WSC2024 Day 3 Challenge 4` — Aegis Corp & Ninja Operations)
- **Source -> Destination**: `Ninja Operations` management VPC <-> `Aegis Corp` workload VPC(s) in `us-east-1`.
- **Purpose**: Retire non-scalable VPC Peering (`pcx-...`) in favor of segmented TGW hub-and-spoke routing ready for additional regulated VPCs.
- **Exact Migration Sequence (Zero-Drop Best Practice)**:
  1. Audit existing `pcx-...` connections, VPC CIDRs, subnet route tables, and **Security Groups** (especially look for cross-VPC SG references `sg-...`!).
  2. Create the TGW with `DefaultRouteTableAssociation=disable` and `DefaultRouteTablePropagation=disable` to meet Aegis Corp financial-sector segmentation policies.
  3. Create dedicated TGW attachments for Ninja Ops VPC and Aegis VPC(s).
  4. Configure TGW Route Tables (`TGW-Ops-RT` & `TGW-Aegis-RT`) with explicit associations and propagations so only authorized VPC pairs communicate.
  5. **CRITICAL Security Group Fix**: Replace any `Source: sg-<peer-sg>` rules on EC2/RDS Security Groups with the **remote VPC CIDR** (e.g., `10.50.0.0/16`), because cross-VPC SG ID references stop working once traffic shifts from `pcx-...` to `tgw-...`!
  6. Update VPC subnet route tables (`replace-route` or temporary more-specific `/24` routes -> `tgw-...` for phased cutover, then replace the `/16` route target from `pcx-...` to `tgw-...`).
  7. Verify bidirectional traffic (`nc -zv`, application health checks, Reachability Analyzer).
  8. Delete old `pcx-...` peering connection(s) (`delete-vpc-peering-connection`) so zero legacy peering dependencies remain.

### Integration 2: Restoring a 5-VPC Disrupted Network & RDS Connectivity (`WSC2024 Day 3 Challenge 5` — SuperTech Co., Ltd.)
- **Source -> Destination**: 4 application/service VPCs <-> New Transit Gateway <-> Database VPC hosting Amazon RDS.
- **Purpose**: Recover full network routing after an attacker deleted the previous TGW and disrupted VPC/RDS links, leaving only the 5 VPCs intact.
- **Exact Recovery Sequence**:
  1. Enumerate all 5 preserved VPCs, their CIDRs, subnets, route tables (`State=blackhole`), Security Groups, and RDS endpoint/subnet placement.
  2. Create a new Transit Gateway in `us-east-1`.
  3. Attach all 5 VPCs (selecting 1 subnet per AZ per VPC). Wait until all 5 attachments are `available`.
  4. Clean up all `blackhole` routes across every VPC's route tables (`replace-route` pointing `<Remote_CIDR>` or `0.0.0.0/0` to the new `$TGW_ID`).
  5. Configure TGW Route Table(s) so all required spoke-to-RDS and spoke-to-spoke routes are `active` in `search-transit-gateway-routes`.
  6. Inspect RDS Security Group (`TCP 3306` / `5432`) and App Security Groups—ensure rules allow the **App VPC CIDRs** (and check Network ACLs for ephemeral `1024-65535`).
  7. Test application -> RDS query end-to-end.

### Integration 3: Hybrid Connectivity (Site-to-Site VPN & Route 53 Resolver via TGW)
- **Source -> Destination**: On-premises corporate data center <-> TGW VPN Attachment / Direct Connect Gateway <-> Multiple AWS VPCs.
- **Purpose**: Connect on-premises networks to multiple AWS VPCs over a single BGP/IPsec VPN attachment (`VpnEcmpSupport=enable` supports multiple 1.25 Gbps tunnels for higher aggregate throughput) paired with [Route 53 Resolver](./route-53-resolver.md) Inbound/Outbound endpoints in a Shared Services VPC.

---

## 8. Security and Encryption
- **Encryption in Transit**: All intra-region traffic traversing TGW remains on the AWS private backbone (hardware-encrypted at the physical/Nitro link layer across AZs). Inter-region TGW Peering traffic is automatically encrypted by AWS over the global backbone. Application-level TLS (`HTTPS 443`, `PostgreSQL SSL`) should still be enforced end-to-end.
- **Traffic Segmentation (Zero-Trust Lateral Isolation)**: Never leave `DefaultRouteTableAssociation=enable` on production multi-environment hubs. Use dedicated TGW Route Tables (`Prod-RT`, `NonProd-RT`, `Egress-RT`) and explicit **Blackhole** routes to enforce strict east-west isolation (e.g., preventing `Dev-VPC` from reaching `Prod-VPC` even if someone misconfigures a VPC subnet route table).
- **Security Groups vs. NACLs**: Remember TGW attachments do **not** have Security Groups of their own; filtering happens in the **source/destination workload Security Groups** (using CIDRs, NOT peer SG IDs!), **Subnet NACLs**, and optional inline **AWS Network Firewall** (`ApplianceModeSupport=enable`).
- **AWS RAM Sharing Security**: Set `AutoAcceptSharedAttachments=disable` so external/spoke accounts cannot attach unauthorized VPCs without explicit hub admin approval.

### Security Checklist
- **[Mandatory]** Disable `DefaultRouteTableAssociation` and `DefaultRouteTablePropagation` when strict environment isolation (`Challenge 4` regulated financial workloads) or firewall inspection (`Challenge 9`) is required.
- **[Mandatory]** Use **VPC CIDR blocks** (never cross-VPC Security Group IDs) in Security Group rules for TGW-routed traffic, keeping ports least-privileged and **never opening SSH `22` or `0.0.0.0/0`**.
- **[Mandatory]** Enable **`ApplianceModeSupport=enable`** on any Transit Gateway VPC Attachment hosting stateful inspection/NAT/firewall appliances (`Challenge 9`).
- **[Recommended]** Enable **VPC Flow Logs** on all attached VPCs AND **Transit Gateway Flow Logs** (to CloudWatch Logs or S3) to audit cross-VPC flows.
- **[Recommended]** Restrict TGW attachment subnets using dedicated `/28` subnets and strict NACLs or Security Groups on workload subnets.
- **[Optional]** Enable **Route 53 Resolver DNS Firewall** alongside TGW centralized inspection for L7 DNS exfiltration defense.
- **[Competition-Specific]** In **`Challenge 4`**, ensure legacy `pcx-...` peering is cleanly retired and segmented TGW routes meet Aegis Corp security team requirements without burning clues (`-0.50` marks per clue).

---

## 9. Monitoring
AWS Transit Gateway emits rich metrics under the **`AWS/TransitGateway`** CloudWatch namespace, plus **Transit Gateway Flow Logs** and **AWS Network Manager** topology visibility.

| Metric / Log Source | Key Metric / Field | Meaning & Troubleshooting Signal |
|---|---|---|
| **CloudWatch (`AWS/TransitGateway`)** | `BytesIn` / `BytesOut` & `PacketsIn` / `PacketsOut` | Confirms active forwarding volume at both TGW and per-attachment levels. |
| **CloudWatch (`AWS/TransitGateway`)** | **`PacketDropCountBlackhole`** | **CRITICAL**: Non-zero means packets matched a blackhole route in the TGW Route Table (intentional block OR missing propagation!). |
| **CloudWatch (`AWS/TransitGateway`)** | **`PacketDropCountNoRoute`** | **CRITICAL**: Non-zero means incoming packets had **no matching route** in the associated TGW Route Table (forgot propagation or static route!). |
| **CloudWatch (`AWS/TransitGateway`)** | `BytesDropCountBlackhole` / `BytesDropCountNoRoute` | Tracks dropped payload volume; trigger a CloudWatch Alarm > 0 -> SNS for silent routing failures. |
| **Transit Gateway Flow Logs** | `tgw-id`, `tgw-attachment-id`, `srcaddr`, `dstaddr`, `flow-direction`, `log-status` | Captures exact packet-level transit across TGW attachments (`aws ec2 create-flow-logs --resource-type TransitGateway`). |
| **AWS CloudTrail** | `CreateTransitGateway*`, `AssociateTransitGatewayRouteTable`, `ReplaceTransitGatewayRoute` | Audits unauthorized route table modifications or breached account deletions (`Challenge 5` forensics). |

---

## 10. Verification

### 1. Console Checks
1. **VPC -> Transit gateways**: State = **Available**.
2. **VPC -> Transit gateway attachments**: Every expected VPC attachment is **Available**; verify **Subnets** cover every active AZ; verify **Appliance mode** = **Enabled** (on firewall/inspection VPCs).
3. **VPC -> Transit gateway route tables**: Select each route table -> **Associations** shows attached VPCs -> **Routes** shows expected destination CIDRs with State = **Active** (and intentional blocks as **Blackhole**).

### 2. CLI Verification Commands
```bash
# 1. Verify all TGW attachments are available and cover expected subnets/AZs
aws ec2 describe-transit-gateway-vpc-attachments --region $AWS_REGION \
  --filters "Name=transit-gateway-id,Values=$TGW_ID" \
  --query 'TransitGatewayVpcAttachments[].{AttachId:TransitGatewayAttachmentId,Vpc:VpcId,State:State,Subnets:SubnetIds,ApplianceMode:Options.ApplianceModeSupport}'

# 2. Verify every route in a TGW Route Table
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id $TGW_RT_AEGIS \
  --filters "Name=state,Values=active,blackhole" \
  --region $AWS_REGION \
  --query 'Routes[].{CIDR:DestinationCidrBlock,State:State,Type:Type,Target:TransitGatewayAttachments[0].TransitGatewayAttachmentId}'

# 3. Verify zero 'blackhole' routes remain in VPC Route Tables
aws ec2 describe-route-tables --region $AWS_REGION \
  --query 'RouteTables[].{RT:RouteTableId,Blackholes:Routes[?State==`blackhole`]}'

# 4. Run Reachability Analyzer across TGW (Source ENI -> Destination ENI)
PATH_ID=$(aws ec2 create-network-insights-path \
  --source $SRC_ENI --destination $DST_ENI --protocol tcp --destination-port 5432 \
  --region $AWS_REGION --query 'NetworkInsightsPath.NetworkInsightsPathId' --output text)
ANALYSIS_ID=$(aws ec2 start-network-insights-analysis --network-insights-path-id $PATH_ID --region $AWS_REGION --query 'NetworkInsightsAnalysis.NetworkInsightsAnalysisId' --output text)
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids $ANALYSIS_ID --region $AWS_REGION \
  --query 'NetworkInsightsAnalyses[0].{Status:Status,PathFound:NetworkPathFound,Explanations:Explanations}'
```

### 3. Live End-to-End Connectivity Test
From an EC2 instance inside Spoke A via **SSM Session Manager**:
```bash
nc -zv <TARGET_PRIVATE_IP> <PORT>
# Verify traceroute or TCP connection succeeds cleanly
```

---

## 11. Troubleshooting

### Scenario 1: Cross-VPC Traffic Drops Immediately After Migrating from Peering to TGW (`Challenge 4`)
- **Symptom**: Traffic worked over `pcx-...`, TGW routes look active in both VPC and TGW route tables, yet connections time out after switching routes to `tgw-...`.
- **Diagnosis**: Target Security Group still uses a **Peer Security Group ID** (`sg-0123...` from the source VPC) instead of a CIDR block.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-security-groups --group-ids $DEST_SG_ID --region us-east-1 \
    --query 'SecurityGroups[0].IpPermissions'
  ```
- **Root Cause**: Same-region VPC Peering supports cross-VPC Security Group ID references; **AWS Transit Gateway does NOT**.
- **Fix**: Replace the `UserIdGroupPairs` SG rule with an explicit `IpRanges` rule containing the **source VPC CIDR** (e.g., `10.50.0.0/16`).
- **Verification**: `nc -zv <DEST_IP> <PORT>` succeeds immediately and `NetworkPathFound: true`.

### Scenario 2: Disrupted Network Still Drops Traffic Despite Rebuilding TGW (`Challenge 5`)
- **Symptom**: New `$TGW_ID` is created and all 5 VPCs are attached, yet App instances cannot connect to RDS in VPC 5.
- **Diagnosis**: VPC subnet route tables still hold stale **`blackhole`** routes pointing to the deleted old `tgw-old...` ID, OR the TGW attachment wasn't created in the **same AZ** where the workload/RDS subnet lives (wait—no, TGW can cross AZs internally once inside the attachment, EXCEPT if a VPC has **zero** TGW attachment subnets in that VPC or if the subnet's own route table still points to `tgw-old...`!).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --region us-east-1 \
    --query 'RouteTables[].{RT:RouteTableId,VPC:VpcId,Routes:Routes[?TransitGatewayId!=`null`]}'
  ```
- **Root Cause**: `aws ec2 create-route` either wasn't run on the specific subnet route table, or failed silently because a `blackhole` route for the same CIDR already existed pointing to the deleted TGW.
- **Fix**: Use `aws ec2 replace-route --route-table-id $RT_ID --destination-cidr-block $CIDR --transit-gateway-id $TGW_ID` on every affected VPC subnet route table.
- **Verification**: Confirm `State: active` on all TGW routes in VPC route tables and verify `PacketDropCountNoRoute == 0`.

### Scenario 3: Asymmetric Routing Drops Stateful Firewall / NAT Traffic Across AZs
- **Symptom**: Intermittent 50% TCP connection timeouts when Spoke VPC workloads in `us-east-1a` and `us-east-1b` route through a shared Inspection/Egress VPC on TGW.
- **Diagnosis**: `ApplianceModeSupport` is `disable` on the Inspection VPC's TGW attachment.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids $INSPECT_ATTACH_ID --region us-east-1 \
    --query 'TransitGatewayVpcAttachments[0].Options.ApplianceModeSupport'
  ```
- **Root Cause**: Outbound flow goes through Inspection ENI in AZ-a, hits a firewall/NAT in AZ-a or AZ-b, and return traffic enters TGW via Inspection ENI in AZ-b—causing TGW AZ-affinity to route asymmetrically around the stateful firewall session table, so the firewall drops unknown return SYN-ACK/ACK packets.
- **Fix**: Enable Appliance Mode: `aws ec2 modify-transit-gateway-vpc-attachment --transit-gateway-attachment-id $INSPECT_ATTACH_ID --options ApplianceModeSupport=enable --region us-east-1`.
- **Verification**: Confirm `ApplianceModeSupport` returns `"enable"` and 100% of `curl` / `nc` requests succeed across both AZs.

### Scenario 4: `PacketDropCountNoRoute` Spikes in CloudWatch (`AWS/TransitGateway`)
- **Symptom**: Packets enter TGW from Spoke A, never reach Spoke B, and `PacketDropCountNoRoute` increments.
- **Diagnosis**: Missing route in Spoke A's **associated TGW Route Table** for Spoke B's CIDR.
- **Diagnostic Commands**:
  ```bash
  aws ec2 get-transit-gateway-route-table-associations --transit-gateway-route-table-id $TGW_RT_A --region us-east-1
  aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $TGW_RT_A --filters "Name=state,Values=active" --region us-east-1
  ```
- **Root Cause**: TGW was created with `DefaultRouteTablePropagation=disable` and the engineer forgot to propagate Attachment B into Attachment A's TGW Route Table (or forgot the `0.0.0.0/0` static route).
- **Fix**: Run `aws ec2 enable-transit-gateway-route-table-propagation` (or `create-transit-gateway-route` for static default `0.0.0.0/0`) on `$TGW_RT_A`.
- **Verification**: `search-transit-gateway-routes` shows Spoke B's CIDR `active` and `PacketDropCountNoRoute` drops to `0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Billing Item | Rate (`us-east-1`) | Cost Optimization / Billing Trap |
|---|---|---|
| **TGW Attachment (VPC / VPN / Peering)** | **$0.05/hour** (~`$36.50/month` per attached VPC) | **Biggest Trap**: Attaching 5 idle VPCs = `~$182.50/month` even with zero traffic! Never create unnecessary attachments during Day 1/Day 2 (`Cost Ratio [CR]`!). |
| **TGW Data Processing** | **$0.02/GB** | Charged per GB processed by TGW (in addition to standard cross-AZ transfer if crossing AZs). |
| **TGW Route Tables / Static Routes** | **$0.00** | Route tables and routes are free—segment aggressively! |

### Safe Dependency-Ordered Cleanup
1. Remove TGW routes (`delete-route`) from all VPC subnet route tables.
2. Delete all TGW attachments (`delete-transit-gateway-vpc-attachment` / VPN / Peering) and wait until `State == deleted`.
3. Delete custom TGW Route Tables (`delete-transit-gateway-route-table`).
4. Delete the Transit Gateway (`delete-transit-gateway`).

---

## 13. Competition Quick Notes
- **WSC2024 Day 3 Challenge 4 (`Upgrade Peering Connections` — Aegis Corp / Ninja Operations)**:
  - Migrate intra-regional VPC Peering -> **AWS Transit Gateway** in `us-east-1`.
  - Disable default association/propagation and build **segmented TGW Route Tables** (security team requirement for heavily regulated financial org).
  - Remember: **replace peer SG ID rules with remote VPC CIDRs**, then delete old `pcx-...` peering connections once validated!
- **WSC2024 Day 3 Challenge 5 (`Rebuild Your Application in a Disrupted Network` — SuperTech Co., Ltd.)**:
  - Account has **5 surviving VPCs**; TGW & RDS links were deleted.
  - Check for **`blackhole`** routes in VPC route tables pointing to the old deleted TGW ID—use `aws ec2 replace-route` with the new `$TGW_ID`!
  - Verify all 5 VPCs have TGW attachments across active AZs, TGW route tables propagate/route properly, and RDS Security Group allows app VPC CIDRs.
- **WSC2024 Day 3 Challenge 9 (`Centralize Your Network Egress`)**:
  - Always set **`ApplianceModeSupport=enable`** on the Centralized Egress/Inspection VPC's TGW attachment!
- **Zero-Clue Strategy**: Always inspect `describe-vpcs`, `describe-route-tables`, `describe-transit-gateways`, `describe-transit-gateway-vpc-attachments`, and `describe-security-groups` before touching a single clue (`-0.50` marks per clue!).

---

## 14. Official References
- [AWS Transit Gateway User Guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [Transit Gateway Design Best Practices (Appliance Mode & Dedicated Subnets)](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)
- [Transit Gateway Route Tables (Association, Propagation & Blackhole)](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html)
- [AWS CLI Reference — `create-transit-gateway`](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-transit-gateway.html)
- [AWS CLI Reference — `create-transit-gateway-vpc-attachment`](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-transit-gateway-vpc-attachment.html)
