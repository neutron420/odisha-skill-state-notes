# Amazon VPC Route Tables

## 1. Introduction

An **Amazon VPC Route Table** is a logical set of routing rules (**routes**) evaluated by the VPC's implicit virtual router to determine where network packets leaving a subnet or entering through an edge gateway are forwarded. Every route entry pairs a **Destination** (an IPv4/IPv6 CIDR block or AWS Managed Prefix List) with a **Target** (`local`, Internet Gateway, NAT Gateway, Transit Gateway, VPC Peering connection, Gateway VPC Endpoint, Network Interface/GWLB Endpoint, or Virtual Private Gateway).

### Purpose and Real-World Examples
- **Tiered Internet & Private Segregation**: Pointing Public Subnets (`0.0.0.0/0 -> igw-*`), Private App Subnets (`0.0.0.0/0 -> nat-*`), and Private DB Subnets (`local` only) to exact destinations.
- **Zero-Cost AWS Backbone Routing**: Injecting S3 and DynamoDB **Gateway VPC Endpoint** prefix lists (`pl-* -> vpce-*`) into Private Route Tables so private compute reaches S3/DynamoDB without touching NAT Gateways (`District M2 B15`, `State M1 S1-15`, `WSC2024 B2`).
- **Centralized Security Inspection (Gateway Route Tables & Middlebox Routing)**: Using **Gateway Route Tables** (Edge Associations on IGW/VGW) alongside **Subnet Route Tables** to force inbound and outbound traffic through an **AWS Network Firewall** or **Gateway Load Balancer Endpoint (`vpce-*`)** (`WSC2024 Day 3 Challenge 9`).

### Competition & General Use Cases
- **WorldSkills 2024 Day 1 & Day 2**: Updating route tables on `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` for VPC Peering (`B1`) and attaching S3/DynamoDB Gateway Endpoints (`B2`).
- **WorldSkills 2024 Day 3 (`Challenges 4, 5, 8, 9`)**: Fixing blackhole routes after deleting legacy peering connections during Transit Gateway migration (`Challenge 4`), restoring broken 5-VPC TGW routing (`Challenge 5`), cross-VPC EFS routing (`Challenge 8`), and chaining TGW -> Firewall Endpoint -> NAT -> IGW routes symmetrically in the Centralized Egress VPC (`Challenge 9`).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Traps |
|---|---|---|
| **Longest Prefix Match (LPM)** | Predictable, deterministic routing overrides (`pl-*` S3 endpoints automatically beat `0.0.0.0/0 -> nat-*`) | Adding a broad route or forgetting return routes in the destination VPC causes silent asymmetric blackholes |
| **Granular Subnet Binding** | One custom route table can govern multiple subnets in the same tier (or separate per-AZ tables for NAT HA) | Relying on implicit association to a modified **Main Route Table** can accidentally expose new subnets to the public internet |
| **Gateway Route Tables** | Transparently steers inbound IGW/VGW traffic through inline firewalls without changing app code | Forgetting symmetric return routing through the same firewall ENI causes stateful firewalls to drop return packets! |

### When to Use Custom vs. Main vs. Gateway Route Tables
- **Keep the Main Route Table isolated (`local` only)** and leave it strictly as a safe default catch-net.
- **Create Custom Subnet Route Tables** explicitly associated (`rtbassoc-*`) with every Public, Private App (one per AZ in HA setups), and Private DB subnet.
- **Use a Gateway Route Table (Edge Association)** ONLY when you need to intercept traffic entering via an **IGW** or **VGW** and steer it through an inline **Gateway Load Balancer endpoint** or **firewall ENI** before it hits target subnets.

---

## 2. Architecture

### 1. Main vs. Custom Route Tables & Explicit vs. Implicit Associations
- **Main Route Table**: Created automatically with every VPC (`Associations[].Main = true`). Cannot be deleted while the VPC exists. Every newly created subnet that has **not** been explicitly bound to a custom route table **implicitly** uses the Main Route Table.
  - *Security Trap*: If you add `0.0.0.0/0 -> igw-*` to the Main Route Table, every future subnet created in that VPC becomes **public** the instant it is created!
- **Custom Route Table**: Manually created and **explicitly associated** with one or more subnets (`associate-route-table`, yielding an `rtbassoc-*` ID). One subnet can associate with **only 1 route table** at a time, while one route table can associate with multiple subnets.

### 2. Longest Prefix Match (LPM) Evaluation Order
When a packet leaves a subnet (or arrives at an edge gateway), the AWS VPC router selects the single route whose destination CIDR matches the target IP with the **longest (most specific) prefix length**, regardless of the order routes were added:

| Route Destination | Target | Prefix Specificity | Evaluation Outcome for Packet to `10.10.1.50` / `52.216.10.5` / `8.8.8.8` |
|---|---|---|---|
| `10.10.1.0/24` | `vpce-gwlb` *(optional override)* | `/24` *(Most Specific)* | Wins for `10.10.1.50` if a middlebox override exists! |
| `10.10.0.0/16` | `local` | `/16` | Wins for intra-VPC `10.10.x.x` traffic (cannot be removed) |
| `10.20.0.0/16` | `pcx-0123` / `tgw-0123` | `/16` | Wins for peer VPC `10.20.x.x` traffic |
| `pl-63a5400a` *(S3 Prefix List)* | `vpce-s3` | `/16`–`/20` regional S3 CIDRs | **Beats `0.0.0.0/0`** for `52.216.10.5` (Amazon S3 `us-east-1`)! |
| `0.0.0.0/0` | `nat-0123` or `igw-0123` | `/0` *(Least Specific)* | Catch-all default route for `8.8.8.8` |

*(Tie-breaker for identical prefixes via VGW propagation: **Static routes** > **Direct Connect BGP** > **Site-to-Site VPN static/BGP**.)*

### 3. Blackhole Routes
A route displays state **`blackhole`** when its configured target (`nat-*`, `pcx-*`, `tgw-*`, `eni-*`, `vpce-*`) no longer exists or its peering/TGW attachment is disconnected. Because Longest Prefix Match still matches the blackhole entry rather than falling back to `0.0.0.0/0`, **every packet matching that CIDR is silently dropped** until you replace or delete the blackhole route!

### 4. Gateway Route Tables (VPC Ingress Routing)
A **Gateway Route Table** attaches to an **Internet Gateway (`igw-*`)** or **Virtual Private Gateway (`vgw-*`)** instead of a subnet. It contains the VPC's `local` route plus **more specific routes whose destination matches an entire subnet CIDR** (e.g., `10.10.1.0/24`) pointing to a **Gateway Load Balancer Endpoint (`vpce-*`)** or **Firewall ENI (`eni-*`)**, forcing inbound internet traffic through the inspection appliance before reaching the target subnet.

### Longest Prefix Match & Gateway Route Table Architecture

```mermaid
flowchart TD
    Pkt["Packet Leaving Private App Subnet (10.10.11.25)"]
    LPM["AWS VPC Router: Longest Prefix Match (LPM)"]
    R1["10.10.0.0/16 -> local (Intra-VPC)"]
    R2["10.20.0.0/16 -> pcx-xxx / tgw-xxx (Peer VPC)"]
    R3["pl-63a5400a -> vpce-s3 (S3 Gateway Endpoint)"]
    R4["0.0.0.0/0 -> nat-xxx (Default Internet Egress)"]
    BH["Deleted Target? State = blackhole -> Silent Packet Drop!"]

    Pkt --> LPM
    LPM -->|"Dest = 10.10.21.15"| R1
    LPM -->|"Dest = 10.20.5.10"| R2
    LPM -->|"Dest = S3 IP (Beats /0)"| R3
    LPM -->|"Dest = External IP"| R4
    R2 -.->|"If pcx/nat deleted"| BH

    IGW["Internet Gateway + Gateway Route Table (Edge Assoc)"]
    GWLB["Firewall / GWLB Endpoint (vpce-fw)"]
    PubSub["Target Public Subnet (10.10.1.0/24)"]
    IGW -->|"More-Specific Route: 10.10.1.0/24 -> vpce-fw"| GWLB
    GWLB -->|"Inspected Traffic (local)"| PubSub
```

---

## 3. Prerequisites

- **AWS Account & Role**: `LabRole` or `HengHaTeamRole` in **`us-east-1`**.
- **Dependent Resources**: Active VPC (`$VPC_ID`), Subnets (`$PUB_SUB_A`, `$APP_SUB_A`, `$DB_SUB_A`), and target gateways (`$IGW_ID`, `$NAT_ID`, `$PCX_ID`, `$TGW_ID`, or `$VPCE_ID`).
- **Required IAM Permissions**: `ec2:CreateRouteTable`, `ec2:DescribeRouteTables`, `ec2:CreateRoute`, `ec2:ReplaceRoute`, `ec2:DeleteRoute`, `ec2:AssociateRouteTable`, `ec2:DisassociateRouteTable`, `ec2:ReplaceRouteTableAssociation`, `ec2:DeleteRouteTable`, `ec2:EnableVgwRoutePropagation`.
- **Quotas (`us-east-1`)**: Up to **200 route tables per VPC** (adjustable) and **50 routes per route table** by default (adjustable up to 1,000, though AWS recommends keeping under 100 for performance).

---

## 4. AWS Console: Complete Implementation

1. **Confirm Region**: Verify **US East (N. Virginia) `us-east-1`** in the Console top-right bar.
2. **Open Route Tables**: Search `VPC` -> click **Route tables** in the left navigation pane.
3. **Inspect & Tag the Main Route Table (Keep Isolated!)**:
   - Locate the route table where **Main** = **`Yes`** for your VPC.
   - Rename its `Name` tag to `prod-main-isolated-rt`.
   - Click the **Routes** tab and verify it contains **ONLY** the `local` route (`10.10.0.0/16 -> local`) — *Why*: Keeps any future unassociated subnet completely private by default.
4. **Create Custom Public Route Table**:
   - Click **Create route table**.
   - **Name**: `prod-public-rt` | **VPC**: `prod-core-vpc` -> click **Create route table**.
   - Click **Routes** tab -> **Edit routes** -> **Add route**:
     - **Destination**: `0.0.0.0/0`
     - **Target**: Select **Internet Gateway** -> pick `igw-xxx` -> **Save changes**.
   - Click **Subnet associations** tab -> **Edit subnet associations** -> select `prod-public-1a`, `prod-public-1b` -> **Save associations** — *Why*: Converts implicit Main RT binding into explicit Public RT binding.
5. **Create Custom Private App Route Table (Per-AZ Best Practice)**:
   - Click **Create route table** -> **Name**: `prod-private-app-1a-rt` -> **VPC**: `prod-core-vpc` -> **Create**.
   - **Routes** -> **Edit routes** -> **Add route**: Destination `0.0.0.0/0` -> Target **NAT Gateway** (`nat-1a`) -> **Save changes**.
   - **Subnet associations** -> select `prod-private-app-1a` -> **Save associations**. *(Repeat for `1b` if using per-AZ NAT HA.)*
6. **Create Custom Private DB Route Table (`local` only)**:
   - Click **Create route table** -> **Name**: `prod-private-db-rt` -> **VPC**: `prod-core-vpc` -> **Create**.
   - Leave **Routes** as **`local` ONLY** -> **Subnet associations** -> select `prod-private-db-1a`, `prod-private-db-1b` -> **Save associations**.
7. **Configure a Gateway Route Table (Optional — Inline Inspection)**:
   - Create a route table named `prod-igw-ingress-rt`.
   - **Edge associations** tab -> **Edit edge associations** -> check your Internet Gateway (`igw-xxx`) -> **Save changes**.
   - **Routes** -> **Edit routes** -> **Add route**: Destination `<Public_Subnet_CIDR>` (must match exact subnet CIDR, e.g., `10.10.1.0/24`) -> Target **Gateway Load Balancer Endpoint** (`vpce-fw-1a`) -> **Save changes**.
8. **Verify**: Check every custom route table's **Routes** tab shows **Status = `Active`** (zero `Blackhole` routes!) and **Explicit subnet associations** cover 100% of your subnets.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Inspect Existing Route Tables, Main Flag, and Blackholes
```bash
export AWS_REGION="us-east-1"

aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --region $AWS_REGION \
  --query "RouteTables[*].{ID:RouteTableId,Name:Tags[?Key=='Name']|[0].Value,Main:Associations[?Main==\`true\`].Main|[0],Subnets:Associations[*].SubnetId,Routes:Routes[*].{Dest:DestinationCidrBlock,State:State,GW:GatewayId,NAT:NatGatewayId,PCX:VpcPeeringConnectionId,TGW:TransitGatewayId}}" \
  --output json
```
- **What it does**: Audits Main vs Custom route tables, explicit vs implicit associations, and detects any `blackhole` states.

### Step 1: Create Custom Route Table & Add Default Route (`0.0.0.0/0`)
```bash
# Public Route Table
PUB_RT_ID=$(aws ec2 create-route-table \
  --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-public-rt}]' \
  --region $AWS_REGION \
  --query 'RouteTable.RouteTableId' --output text)

aws ec2 create-route \
  --route-table-id "$PUB_RT_ID" \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id "$IGW_ID" \
  --region $AWS_REGION

echo "PUB_RT_ID=$PUB_RT_ID"
```
- **Parameters**:
  - `--route-table-id`: Target custom route table ID.
  - `--destination-cidr-block 0.0.0.0/0`: Default IPv4 route.
  - `--gateway-id`: Use `--gateway-id` for `igw-*` or `vgw-*` or `vpce-*`; use `--nat-gateway-id` for `nat-*`; use `--vpc-peering-connection-id` for `pcx-*`; use `--transit-gateway-id` for `tgw-*`.
- **Expected output**: `{"Return": true}` from `create-route`.

### Step 2: Explicitly Associate Subnets (Capture Association ID)
```bash
ASSOC_PUB_A=$(aws ec2 associate-route-table \
  --route-table-id "$PUB_RT_ID" \
  --subnet-id "$PUB_SUB_A" \
  --region $AWS_REGION \
  --query 'AssociationId' --output text)

echo "ASSOC_PUB_A=$ASSOC_PUB_A"
```
- **Captured variable**: `$ASSOC_PUB_A` (e.g., `rtbassoc-0123456789abcdef0`), needed if you later swap or disassociate the subnet's route table.

### Step 3: Add VPC Peering / Transit Gateway Route & Replace Existing Route Safely
```bash
# Add peer route (e.g., Data-Ingestion-VPC -> Data-Processing-VPC)
aws ec2 create-route \
  --route-table-id "$APP_RT_ID" \
  --destination-cidr-block 10.20.0.0/16 \
  --vpc-peering-connection-id "$PCX_ID" \
  --region $AWS_REGION

# Replace a route atomically (e.g., migrating Peering -> Transit Gateway in WSC2024 Day 3 Challenge 4!)
aws ec2 replace-route \
  --route-table-id "$APP_RT_ID" \
  --destination-cidr-block 10.20.0.0/16 \
  --transit-gateway-id "$TGW_ID" \
  --region $AWS_REGION
```
- **What it does**: `replace-route` switches a destination CIDR from `pcx-*` to `tgw-*` (or replaces a broken `nat-*` blackhole target) **in a single atomic operation without dropping routes in between**!

### Step 4: Create a Gateway Route Table (Edge Association on IGW)
```bash
IGW_RT_ID=$(aws ec2 create-route-table \
  --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-igw-ingress-rt}]' \
  --region $AWS_REGION \
  --query 'RouteTable.RouteTableId' --output text)

# Associate with Internet Gateway (Edge Association)
IGW_ASSOC_ID=$(aws ec2 associate-route-table \
  --route-table-id "$IGW_RT_ID" \
  --gateway-id "$IGW_ID" \
  --region $AWS_REGION \
  --query 'AssociationId' --output text)

# Add more-specific route matching the exact Public Subnet CIDR -> GWLB Endpoint
aws ec2 create-route \
  --route-table-id "$IGW_RT_ID" \
  --destination-cidr-block 10.10.1.0/24 \
  --vpc-endpoint-id "$GWLB_EP_ID" \
  --region $AWS_REGION
```
- **What it does**: Intercepts inbound internet packets bound for `10.10.1.0/24` at the IGW and routes them through `$GWLB_EP_ID` first!

### Step 5: Swap Main Route Table or Cleanup Custom Route Tables
```bash
# Optional: Replace the Main Route Table association if needed (do NOT delete the active Main RT)
# MAIN_ASSOC_ID=$(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" "Name=association.main,Values=true" --query "RouteTables[0].Associations[?Main==\`true\`].RouteTableAssociationId | [0]" --output text)
# aws ec2 replace-route-table-association --association-id "$MAIN_ASSOC_ID" --route-table-id "$NEW_MAIN_RT_ID" --region $AWS_REGION

# Cleanup custom route table: disassociate subnets/gateways -> delete custom routes -> delete route table
aws ec2 disassociate-route-table --association-id "$ASSOC_PUB_A" --region $AWS_REGION
aws ec2 delete-route --route-table-id "$PUB_RT_ID" --destination-cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 delete-route-table --route-table-id "$PUB_RT_ID" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**VPC Route Tables are continuously active AWS Hyperplane control-plane forwarding tables — they have NO `Start`, `Stop`, or `Restart` lifecycle.** Changes to routes propagate globally across the VPC router fabric within seconds:

| Lifecycle Action | Mechanism | Operational Behavior |
|---|---|---|
| **Auto-Create Main RT** | `CreateVpc` | Created automatically (`Main=true`); receives automatic `local` routes for every VPC CIDR |
| **Create Custom RT** | `CreateRouteTable` | Starts with `local` route only; zero traffic impact until associated with subnets or gateways |
| **Add / Replace / Delete Route** | `CreateRoute`, `ReplaceRoute`, `DeleteRoute` | Takes effect immediately; `ReplaceRoute` avoids packet drops during failover (`nat-1` -> `nat-2` or `pcx` -> `tgw`) |
| **Propagate VGW Routes** | `EnableVgwRoutePropagation` / `DisableVgwRoutePropagation` | Dynamically injects BGP/static VPN & Direct Connect routes from a Virtual Private Gateway |
| **Blackhole Transition** | Target deletion / Peering disconnection | Route stays in table with `State = blackhole` and silently drops matching packets until updated/deleted |
| **Delete Custom RT** | `DeleteRouteTable` | Fails if any subnet or edge gateway remains associated, or if `Main=true` |

---

## 7. Service-to-Service Integration

### Integration 1: VPC Route Tables <-> VPC Gateway Endpoints (S3 & DynamoDB)
- **Purpose**: Automatically injects an AWS-managed Prefix List (`pl-63a5400a` for `s3` in `us-east-1`, `pl-02cd2c6b` for `dynamodb` in `us-east-1`) targeting `vpce-*` into selected Route Tables (`WSC2024 B2`, `District M2 B15`, `State M1 S1-15`).
- **Mechanism**: Because AWS S3/DynamoDB public CIDR blocks inside the managed prefix list are more specific (`/16`–`/20`) than `0.0.0.0/0`, **Longest Prefix Match automatically sends S3/DynamoDB traffic through the free Gateway Endpoint** even if the route table also has `0.0.0.0/0 -> nat-*`!
- **CLI Commands**:
```bash
aws ec2 create-vpc-endpoint --vpc-id "$VPC_ID" --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.s3 --route-table-ids "$APP_RT_ID" "$DB_RT_ID" --region us-east-1
```

### Integration 2: Route Tables <-> VPC Peering & AWS Transit Gateway (`WSC2024 Day 1` & `Day 3 Challenges 4, 5`)
- **Purpose**: Enables bidirectional cross-VPC private communication (`Data-Ingestion-VPC` <-> `Data-Processing-VPC` <-> `Data-Extraction-VPC`).
- **Critical Rule**: Peering and Transit Gateway **require routes in BOTH VPC route tables** (`VPC-A RT: 10.20.0.0/16 -> pcx/tgw` AND `VPC-B RT: 10.10.0.0/16 -> pcx/tgw`)! Missing the return route in the destination VPC causes 100% timeouts even if Security Groups are wide open.

### Integration 3: Gateway Route Table + Subnet Route Tables <-> AWS Network Firewall / GWLB (`WSC2024 Day 3 Challenge 9`)
- **Purpose**: Forces bidirectional inspection through a firewall endpoint (`vpce-fw`) inside a Centralized Egress VPC:
  1. **Egress TGW Attachment Subnet RT**: `0.0.0.0/0 -> vpce-fw`
  2. **Egress Firewall Subnet RT**: `0.0.0.0/0 -> nat-gw` (outbound) + `<Spoke_Supernet> -> tgw-id` (return to spokes)
  3. **Egress Public (NAT/IGW) Subnet RT**: `0.0.0.0/0 -> igw-id` (outbound) + `<Spoke_Supernet> -> vpce-fw` (forces return traffic from NAT GW back through Firewall before TGW!)
  4. **TGW Attachment Setting**: `ApplianceModeSupport = enable` (guarantees AZ symmetry!).

### Route Table & Multi-Service Integration Diagram

```mermaid
flowchart LR
    Sub["Private App Subnet (10.10.11.0/24)"]
    RT["Custom Route Table (prod-private-app-rt)"]
    Local["local (10.10.0.0/16) -> Private DB RDS"]
    VPCE["Prefix List pl-* -> S3/DDB Gateway Endpoint"]
    TGW["10.20.0.0/16 -> TGW / Peering (Needs Return Route!)"]
    NAT["0.0.0.0/0 -> NAT GW -> FW Endpoint -> IGW"]

    Sub --> RT
    RT -->|"LPM /16"| Local
    RT -->|"LPM Prefix List (Beats /0)"| VPCE
    RT -->|"LPM /16"| TGW
    RT -->|"LPM /0"| NAT
```

---

## 8. Security and Encryption

Route Tables themselves control **packet forwarding paths** rather than payload encryption; however, routing configuration is the primary architectural control preventing unauthorized network paths and traffic inspection bypasses:

- **Default Deny / Isolated Main Route Table**: Never attach `0.0.0.0/0 -> igw-*` to the Main Route Table. Keep the Main Route Table strictly `local`-only so unconfigured subnets cannot leak traffic externally.
- **IAM Least Privilege on Route Mutation**: Restrict `ec2:CreateRoute`, `ec2:ReplaceRoute`, `ec2:DeleteRoute`, and `ec2:AssociateRouteTable` using IAM policies or AWS Organizations SCPs so application teams cannot insert rogue `0.0.0.0/0 -> igw-*` routes into private DB tiers!
- **Forced Inspection via Gateway Route Tables & Network Firewall**: Use Gateway Route Tables (`igw-*` edge associations) and Centralized Egress TGW routes to make it impossible for workloads to bypass IDS/IPS/WAF/Network Firewall inspection.
- **Encryption Alongside Routing**: Combine private route-table segmentation with TLS 1.2/1.3 in transit and S3/KMS encryption on VPC Flow Logs and CloudTrail audit logs.

### Security Checklist
- **[Mandatory]** Keep the VPC **Main Route Table** isolated (`local` route only) and explicitly associate every subnet with a tier-specific Custom Route Table.
- **[Mandatory]** Verify **zero `igw-*` routes** exist on Private App and Private DB subnet route tables.
- **[Mandatory]** Audit and remove or replace all **`blackhole`** routes immediately after deleting NAT Gateways, VPC Peering connections, or TGW attachments.
- **[Recommended]** Attach **S3 and DynamoDB Gateway Endpoints** directly to Private Route Tables so AWS storage traffic never traverses NAT Gateways or public internet paths.
- **[Recommended]** Enable **CloudTrail** alerts (EventBridge -> SNS) on `CreateRoute`, `ReplaceRoute`, and `AssociateRouteTable` API calls in sensitive production accounts.
- **[Optional]** Deploy a **Gateway Route Table** on Internet Gateways / Virtual Private Gateways when compliance mandates inline deep-packet inspection via GWLB appliances.
- **[Competition-Specific]** During WSC2024 Day 3 troubleshooting (`Challenges 4, 5, 8, 9`), check **both forward and return route tables** (plus TGW Route Tables and `ApplianceModeSupport`) before changing Security Groups!

---

## 9. Monitoring

- **Blackhole & Route Drift Auditing**: Run automated AWS Config managed rules (`vpc-default-security-group-closed`, custom Config rules checking for `0.0.0.0/0 -> igw-*` in private tiers or `State == "blackhole"`).
- **AWS Network Manager / Transit Gateway Flow Logs / VPC Flow Logs**: Spot unexpected `REJECT` or missing return flows caused by asymmetric routing or missing peer CIDR entries.
- **AWS VPC Reachability Analyzer**: Programmatically evaluates route table LPM decisions end-to-end between any source ENI/IGW and destination ENI/IGW without sending live traffic (`aws ec2 create-network-insights-path`).
- **AWS CloudTrail Events**: Tracks `CreateRouteTable`, `CreateRoute`, `ReplaceRoute`, `DeleteRoute`, `AssociateRouteTable`, `ReplaceRouteTableAssociation`, and `EnableVgwRoutePropagation` — essential for catching accidental routing breaks by teammates or Chaos attacks!

---

## 10. Verification

### AWS Console Verification
1. Open **VPC** -> **Route tables** -> inspect every route table in your VPC:
   - **Main** = `Yes` table has ONLY `local` route and `0` explicit private/public subnets attached unintentionally.
   - Public RT shows `0.0.0.0/0 -> igw-*` with **`Status: Active`** and Public Subnets explicitly listed under **Subnet associations**.
   - Private App RT shows `0.0.0.0/0 -> nat-*` (`Active`) + `pl-* -> vpce-*` (`Active`).
   - Private DB RT shows `local` (`Active`) + optional `pl-* -> vpce-*` (`Active`), with **zero `0.0.0.0/0`** entries.
   - **Zero routes** show `Status: Blackhole`.

### AWS CLI Verification Commands
```bash
# 1. Detect ANY blackhole routes across ALL route tables in us-east-1!
aws ec2 describe-route-tables --region us-east-1 \
  --query "RouteTables[*].{RT:RouteTableId,Name:Tags[?Key=='Name']|[0].Value,Blackholes:Routes[?State=='blackhole']}" \
  --output json

# 2. Verify specific subnet's effective route table (handles both explicit & implicit associations!)
SUB_RT=$(aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$APP_SUB_A" --region us-east-1 --query "RouteTables[0].RouteTableId" --output text)
if [ "$SUB_RT" = "None" ]; then
  echo "Subnet uses IMPLICIT Main Route Table!"
  aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" "Name=association.main,Values=true" --region us-east-1 --query "RouteTables[0].Routes"
else
  echo "Explicit Route Table: $SUB_RT"
  aws ec2 describe-route-tables --route-table-ids "$SUB_RT" --region us-east-1 --query "RouteTables[0].Routes" --output table
fi

# 3. Run VPC Reachability Analyzer between Private App EC2 and RDS (or Peer EC2)
NIP_ID=$(aws ec2 create-network-insights-path --source "$PRIV_EC2_ID" --destination "$RDS_ENI_ID" --protocol tcp --destination-port 5432 --region us-east-1 --query 'NetworkInsightsPath.NetworkInsightsPathId' --output text)
NIA_ID=$(aws ec2 start-network-insights-analysis --network-insights-path-id "$NIP_ID" --region us-east-1 --query 'NetworkInsightsAnalysis.NetworkInsightsAnalysisId' --output text)
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids "$NIA_ID" --region us-east-1 --query "NetworkInsightsAnalyses[0].{Status:Status,PathFound:NetworkPathFound,Explanations:Explanations[*].ExplanationCode}"
```
- **Healthy Expected Output**: `Blackholes: []`, explicit `SUB_RT` returned, and Reachability Analyzer returns `NetworkPathFound: true`.

---

## 11. Troubleshooting

### Case 1: Traffic Silently Drops Because of a `blackhole` Route (`WSC2024 Day 3 Challenge 4`)
- **Symptom**: After upgrading VPC Peering to Transit Gateway or replacing a failed NAT Gateway, connectivity between two VPCs or to the internet drops 100% of packets even though a TGW/NAT route or `0.0.0.0/0` exists.
- **Diagnosis**: A stale route targeting the deleted `pcx-*` or `nat-*` remains in the Route Table with **`State = blackhole`** and has the same or longer prefix match!
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query "RouteTables[*].{RT:RouteTableId,Blackholes:Routes[?State=='blackhole']}"
```
- **Root Cause**: Deleting a Peering connection, NAT Gateway, or ENI does NOT automatically delete routes referencing it — AWS changes their state to `blackhole` and keeps matching packets on that entry.
- **Fix**:
```bash
# Replace with the new active target (or delete-route if obsolete)
aws ec2 replace-route --route-table-id "$APP_RT_ID" --destination-cidr-block 10.20.0.0/16 --transit-gateway-id "$TGW_ID" --region us-east-1
```
- **Verification**: Re-run `describe-route-tables`; `State` changes from `blackhole` to `active` and traffic resumes immediately.

### Case 2: VPC Peering / TGW Connection `active`, Security Groups Open, Yet Packets Time Out (Missing Return Route)
- **Symptom**: `Data-Ingestion-VPC` Lambda times out connecting to `Data-Processing-VPC` even though `pcx-*` status is `active` and Security Groups permit traffic.
- **Diagnosis**: Source VPC route table routes `<Dest_CIDR> -> pcx-*`, but **destination VPC route table forgot the reverse route** `<Source_CIDR> -> pcx-*`!
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$DEST_VPC_ID" --region us-east-1 --query "RouteTables[*].{RT:RouteTableId,Subnets:Associations[*].SubnetId,Routes:Routes}"
```
- **Root Cause**: IP routing is bidirectional; SYN reaches destination, but SYN-ACK either hits `0.0.0.0/0 -> igw/nat` (wrong path!) or has no route back to the source VPC.
- **Fix**: Add `<Source_CIDR> -> pcx-*` (or `tgw-*`) to every participating subnet's Route Table in the destination VPC.
- **Verification**: Reachability Analyzer reports `NetworkPathFound: true` and `nc -zv` connects immediately.

### Case 3: Newly Created Private Subnet Accidentally Exposes Instances to Public Internet
- **Symptom**: An engineer launches an instance in a new "private" subnet (no explicit route table associated yet), and it unexpectedly routes to an IGW.
- **Diagnosis**: The subnet inherited the VPC's **Main Route Table** implicitly, and someone previously added `0.0.0.0/0 -> igw-*` to the Main Route Table!
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" "Name=association.main,Values=true" --region us-east-1
```
- **Root Cause**: Implicit association fallback to a non-isolated Main Route Table.
- **Fix**: Remove `0.0.0.0/0 -> igw-*` from the Main Route Table (or promote a clean `local`-only route table to Main via `replace-route-table-association`), and explicitly associate Public Subnets with a dedicated Custom Public Route Table.
- **Verification**: Confirm `Main=true` route table contains ONLY `local`.

### Case 4: Asymmetric Routing Drop on Firewall / Gateway Route Table (`WSC2024 Day 3 Challenge 9`)
- **Symptom**: Outbound internet connections from Spoke VPCs reach the Internet through NAT Gateway, or inbound connections enter via IGW Gateway Route Table, yet sessions time out after SYN.
- **Diagnosis**: Return path bypasses the firewall endpoint! For example, the Egress Public (NAT) Subnet RT lacked `<Spoke_Supernet> -> vpce-fw`, sending return traffic straight to `tgw-*` via `local`/TGW route, OR TGW Attachment lacked `ApplianceModeSupport=enable`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$EGRESS_VPC_ID" --region us-east-1
aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids "$EGRESS_TGW_ATT" --region us-east-1 --query "TransitGatewayVpcAttachments[0].Options"
```
- **Root Cause**: Stateful firewalls drop packets when SYN and SYN-ACK cross different AZ ENIs or bypass the firewall on return.
- **Fix**: Enable `ApplianceModeSupport=enable` on the Inspection/Egress TGW VPC attachment AND ensure the NAT/Public subnet RT has `<Spoke_Supernet> -> vpce-fw-<same-AZ>`.
- **Verification**: `curl -I https://aws.amazon.com` succeeds from spoke private instances and Firewall logs show bidirectional flows.

---

## 12. Cost and Cleanup

- **Route Tables & Routes**: **`$0.00`** — AWS charges nothing for creating route tables, static routes, gateway route tables, or route propagation.
- **Indirect Cost Optimization**: Using Route Tables to steer S3 & DynamoDB traffic to **Gateway Endpoints (`pl-* -> vpce-*`)** instead of `0.0.0.0/0 -> nat-*` eliminates `$0.045/GB` NAT processing charges completely!
- **Cleanup Order**:
```bash
# Disassociate explicit subnet/gateway associations -> delete custom routes -> delete custom route tables
# (Never attempt to delete the Main Route Table directly — delete-vpc removes it automatically)
aws ec2 disassociate-route-table --association-id "$ASSOC_ID" --region us-east-1
aws ec2 delete-route-table --route-table-id "$CUSTOM_RT_ID" --region us-east-1
```

---

## 13. Competition Quick Notes

- **Longest Prefix Match (LPM) Golden Rule**: Most specific prefix ALWAYS wins (`/32 > /24 > /16 > /0`). S3/DynamoDB Managed Prefix Lists (`pl-*`) beat `0.0.0.0/0 -> nat-*` automatically!
- **Never Leave `0.0.0.0/0 -> igw-*` on the Main Route Table**: Always create explicit Custom Route Tables for Public (`igw`), Private App (`nat`), and Private DB (`local`), and keep Main RT `local`-only.
- **Blackhole Check First on Day 3**: If a broken network challenge has deleted a NAT GW or Peering connection, check `Routes[?State=='blackhole']` within the first 30 seconds!
- **60-Second Route Table Audit One-Liner**:
```bash
aws ec2 describe-route-tables --region us-east-1 --query "RouteTables[*].{VPC:VpcId,RT:RouteTableId,Name:Tags[?Key=='Name']|[0].Value,Main:Associations[?Main==\`true\`].Main|[0],Routes:Routes[*].{Dest:DestinationCidrBlock,State:State,GW:GatewayId,NAT:NatGatewayId,PCX:VpcPeeringConnectionId,TGW:TransitGatewayId}}" --output json
```
- **Checklist**:
  - [ ] Zero `blackhole` routes in any Route Table
  - [ ] Main Route Table kept `local`-only
  - [ ] Every subnet explicitly associated with its tier's Custom Route Table
  - [ ] Both source and destination VPC route tables updated for Peering/TGW
  - [ ] S3 & DynamoDB Gateway Endpoints attached to Private Route Tables

---

## 14. Official References

- [Route tables for your VPC — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Subnet route tables — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-routing.html)
- [Gateway route tables — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/gateway-route-tables.html)
- [AWS CLI v2 `create-route-table` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-route-table.html)
- [AWS CLI v2 `create-route` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-route.html)
- [AWS CLI v2 `replace-route` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/replace-route.html)
