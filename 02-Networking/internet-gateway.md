# Amazon VPC Internet Gateway (IGW) & Egress-Only Internet Gateway (EIGW)

## 1. Introduction

An **Amazon VPC Internet Gateway (IGW)** is a horizontally scaled, redundant, and highly available VPC perimeter component managed by AWS that enables bidirectional communication between resources in your VPC and the public internet. An **Egress-Only Internet Gateway (EIGW)** is a separate, stateful IPv6-only VPC edge component that allows private-subnet instances to initiate outbound IPv6 connections while blocking unsolicited inbound IPv6 connections from the internet.

### Purpose and Real-World Examples
- **Public Ingress & Egress for Edge Tiers**: Serving HTTPS traffic to internet clients through an Application Load Balancer (ALB) or Network Load Balancer (NLB), and letting a Public Subnet **NAT Gateway** forward outbound traffic from Private App Subnets (`0.0.0.0/0 -> igw-*`).
- **Stateless 1:1 Public-to-Private IPv4 Translation**: Mapping an instance's Elastic IP or auto-assigned public IPv4 address cleanly to its primary private IPv4 address at the VPC boundary so the guest OS never manages public interfaces directly.
- **IPv6 Private Egress (`EIGW`)**: Letting dual-stack backend servers fetch OS patches over IPv6 (`::/0 -> eigw-*`) without allowing external hosts to connect back to their globally unique IPv6 addresses.

### Competition & General Use Cases
- **WorldSkills 2024 TP53 Day 1 — Strict Prohibition on IGW Modifications**: On Day 1 (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`), the official specification strictly mandates: **"Strict adherence to VPC naming conventions, avoidance of new VPC creation, and prohibition of Internet Gateway modifications are enforced."** Competitors must inspect existing IGWs read-only and NEVER detach, delete, replace, or add IGWs on Day 1!
- **WorldSkills 2024 Day 2 & Day 3 (`Challenges 5, 9`)**: Public ALB/WAF tiers and Centralized Egress VPCs rely on IGW routes (`0.0.0.0/0 -> igw-*`) in public/NAT subnets and Gateway Route Tables (`Challenge 9` / ingress inspection).
- **IndiaSkills 2025 (`District M2 B05`, `State M1 S1-05`)**: Distinguishing why Public Subnets use `igw-*` (for ALBs and NAT Gateways) while Private Subnets MUST NOT route directly to `igw-*`.

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Constraints |
|---|---|---|
| **Managed Scalability & Cost** | Horizontally redundant across all AZs with **no bandwidth bottleneck** and **`$0.00/hr` gateway charge** | Only **1 IGW per VPC** allowed; cannot be shared across multiple VPCs |
| **1:1 IPv4 NAT** | Seamless mapping between public IPv4/EIP and primary private IPv4 without guest OS config | Instances **without** a public IPv4/EIP cannot communicate through an IGW directly (require NAT Gateway) |
| **IPv6 Parity (`EIGW`)** | Egress-Only IGW (`$0.00/hr`) prevents unsolicited inbound IPv6 sessions statefully | Separate object from IPv4 IGW; IPv6-only — does NOT handle IPv4 traffic |

### When to Use IGW / EIGW vs. When NOT to Use
- **Use an IGW (`igw-*`) when**: Any subnet in your VPC needs to host internet-facing ALBs/NLBs, NAT Gateways, or public bastion/edge nodes.
- **Use an EIGW (`eigw-*`) when**: A dual-stack VPC has IPv6-enabled Private Subnets requiring outbound-only IPv6 internet access (`::/0 -> eigw-*`).
- **Do NOT attach an IGW** to strictly isolated/air-gapped VPCs (e.g., spoke VPCs behind a Centralized Egress VPC in `WSC2024 Day 3 Challenge 9` — spoke VPCs must route `0.0.0.0/0 -> tgw-*` with **no** local IGW to prevent bypass!).
- **Do NOT modify or detach pre-existing IGWs on WSC2024 Day 1** — prohibited by test rules!

---

## 2. Architecture

### 1:1 NAT Mechanics (IPv4) & Bidirectional Packet Flow
Unlike a NAT Gateway (which performs *many-to-one* source-port overload NAT/PAT for private subnets), an **Internet Gateway performs stateless 1:1 Network Address Translation** at the VPC border for instances that possess a **public IPv4 address or Elastic IP**:
1. Inside an EC2 instance in `10.10.1.0/24`, the primary Elastic Network Interface (ENI) holds **only its private IP** (e.g., `10.10.1.25`). Running `ip addr` inside Linux never displays the Elastic IP!
2. The IGW maintains a 1:1 mapping table (`54.198.0.10 <-> 10.10.1.25`) managed by AWS Hyperplane.
3. **Outbound Packet**: EC2 emits packet (`Src: 10.10.1.25` -> `Dst: 198.51.100.10`). Subnet RT sends `0.0.0.0/0 -> igw-*`. The IGW rewrites `Src` from `10.10.1.25` to `54.198.0.10` and transmits to the internet.
4. **Inbound Packet**: External client sends packet (`Src: 198.51.100.10` -> `Dst: 54.198.0.10`). The IGW translates `Dst` from `54.198.0.10` to `10.10.1.25` and forwards into the VPC (`local` route -> NACL -> SG -> EC2 ENI).
5. **No Public IP = Dropped at IGW**: If an instance in a public subnet lacks a public IPv4/EIP (e.g., a VPC-bound Lambda ENI!), the IGW has no 1:1 translation mapping and drops outbound packets silently!

### IPv4 IGW vs. IPv6 IGW vs. Egress-Only Internet Gateway (EIGW)

| Feature | Internet Gateway (`igw-*`) — IPv4 | Internet Gateway (`igw-*`) — IPv6 | Egress-Only IGW (`eigw-*`) — IPv6 |
|---|---|---|---|
| **Translation Behavior** | **Stateless 1:1 NAT** (Public IPv4/EIP <-> Primary Private IPv4) | **No NAT** (Direct routing for globally unique IPv6 addresses) | **Stateful IPv6 Filtering** (No NAT; tracks outbound flows) |
| **Inbound from Internet** | **Allowed** (if SG & NACL permit) | **Allowed** (if SG & NACL permit) | **BLOCKED** (Drops unsolicited external IPv6 SYNs!) |
| **Outbound to Internet** | **Allowed** (requires Public IPv4/EIP) | **Allowed** | **Allowed** |
| **Route Table Target** | `0.0.0.0/0 -> igw-*` | `::/0 -> igw-*` | `::/0 -> eigw-*` |
| **Hourly Fee** | `$0.00/hr` | `$0.00/hr` | `$0.00/hr` |

### Attachment Constraints
- **1-to-1 Cardinality**: One VPC can have **at most 1 attached IGW** (and at most 1 EIGW). One IGW can attach to **at most 1 VPC** at a time.
- **Detach Guardrail**: Detaching an IGW fails with `DependencyViolation` if any instance, NAT Gateway, or ENI inside that VPC still has an associated Elastic IP or auto-assigned public IPv4 address.

### Internet Gateway & Egress-Only IGW Architecture

```mermaid
flowchart LR
    Inet["Public Internet"]
    IGW["Internet Gateway (igw-xxx) | 1:1 IPv4 NAT + Direct IPv6"]
    EIGW["Egress-Only IGW (eigw-xxx) | Stateful IPv6 Outbound-Only"]

    subgraph VPC["Amazon VPC (10.10.0.0/16 + 2600:.../56) — 1 IGW Limit"]
        PubSub["Public Subnet (10.10.1.0/24)"]
        NAT["NAT Gateway (EIP: 54.x.x.x) + ALB"]
        EC2Pub["Public EC2 (OS sees 10.10.1.25 | IGW 1:1 NAT <-> EIP)"]
        PrivSub["Private App Subnet (10.10.11.0/24 + 2600:.../64)"]
        EC2Priv["Private EC2 (10.10.11.25 — No Public IPv4)"]
    end

    Inet <-->|"IPv4 Inbound/Outbound"| IGW
    IGW <-->|"0.0.0.0/0 (1:1 NAT)"| PubSub
    PubSub --- NAT
    PubSub --- EC2Pub
    EC2Priv -->|"IPv4 Egress (0.0.0.0/0 -> nat)"| NAT
    EC2Priv -->|"IPv6 Egress (::/0 -> eigw)"| EIGW
    EIGW -->|"Outbound IPv6 Allowed"| Inet
    Inet -.->|"Unsolicited Inbound IPv6 DROPPED"| EIGW
```

---

## 3. Prerequisites

- **AWS Account & Role**: `LabRole` or `HengHaTeamRole` in **`us-east-1`**.
- **Dependent Resources**: Active custom Amazon VPC (`$VPC_ID`), Public Subnet(s), and a Public Route Table (`$PUB_RT_ID`).
- **Required IAM Permissions**:
  - IGW: `ec2:CreateInternetGateway`, `ec2:AttachInternetGateway`, `ec2:DetachInternetGateway`, `ec2:DeleteInternetGateway`, `ec2:DescribeInternetGateways`, `ec2:CreateTags`.
  - EIGW: `ec2:CreateEgressOnlyInternetGateway`, `ec2:DescribeEgressOnlyInternetGateways`, `ec2:DeleteEgressOnlyInternetGateway`.
- **Competition Guardrail**: Before executing any `create-internet-gateway`, `attach-internet-gateway`, or `detach-internet-gateway` command, run `describe-internet-gateways` to verify you are **not** working in WSC2024 Day 1 VPCs (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`), where modifying IGWs is forbidden!

---

## 4. AWS Console: Complete Implementation

### Part A: Create & Attach an Internet Gateway (IPv4/IPv6 Public Ingress & Egress)
1. **Confirm Region**: Verify **US East (N. Virginia) `us-east-1`** in the Console top-right bar.
2. **Open Internet Gateways**: Search `VPC` -> click **Internet gateways** in the left menu.
3. **Check Existing IGWs First**: Inspect if your target VPC already has an attached IGW (`Attached` state) — remember AWS allows only **1 IGW per VPC**! *(Stop here if working on WSC2024 Day 1!)*
4. **Create Internet Gateway**:
   - Click **Create internet gateway**.
   - **Name tag**: `prod-core-igw` — *Why*: Clear operational identification across multi-VPC accounts.
   - Add tags (`env = production`, `owner = cloud-team`) -> click **Create internet gateway**.
5. **Attach to VPC**:
   - On the banner (or **Actions** -> **Attach to VPC**), select your VPC (`prod-core-vpc`) -> click **Attach internet gateway**.
   - Confirm **State** changes from `Detached` to **`Attached`**.
6. **Add Default Route (`0.0.0.0/0` / `::/0`) to Public Route Table**:
   - Attaching an IGW alone does **not** expose any subnet!
   - Go to **Route tables** -> select `prod-public-rt` -> **Routes** -> **Edit routes** -> **Add route**:
     - **Destination**: `0.0.0.0/0` | **Target**: **Internet Gateway** -> `prod-core-igw` -> **Save changes**.
   - *(If using dual-stack public IPv6, also add `::/0 -> prod-core-igw`.)*

### Part B: Create an Egress-Only Internet Gateway (Private Subnet IPv6 Outbound-Only)
1. In the VPC left menu, click **Egress-only internet gateways** -> **Create egress-only internet gateway**.
2. **Name tag**: `prod-core-eigw` | **VPC**: Select `prod-core-vpc` (must already have an IPv6 `/56` CIDR) -> click **Create**.
3. Open **Route tables** -> select `prod-private-app-rt` -> **Routes** -> **Edit routes** -> **Add route**:
   - **Destination**: `::/0` | **Target**: **Egress-only Internet Gateway** -> `eigw-xxx` -> **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Inspect Existing IGWs & Attachments (Mandatory Pre-Check)
```bash
export AWS_REGION="us-east-1"

aws ec2 describe-internet-gateways --region $AWS_REGION \
  --query "InternetGateways[*].{IGW:InternetGatewayId,Name:Tags[?Key=='Name']|[0].Value,Attachments:Attachments[*].{VPC:VpcId,State:State}}" \
  --output table
```
- **What it does**: Lists every IGW and which VPC it is attached to in `us-east-1`. Prevents `ResourceCountExceeded` or violating WSC2024 Day 1's no-IGW-modification rule!

### Step 1: Create and Attach Internet Gateway
```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=prod-core-igw},{Key=env,Value=prod}]' \
  --region $AWS_REGION \
  --query 'InternetGateway.InternetGatewayId' --output text)

echo "Created IGW_ID=$IGW_ID"

aws ec2 attach-internet-gateway \
  --internet-gateway-id "$IGW_ID" \
  --vpc-id "$VPC_ID" \
  --region $AWS_REGION
```
- **Parameters**:
  - `--tag-specifications`: Tags the IGW at creation.
  - `--internet-gateway-id "$IGW_ID"` + `--vpc-id "$VPC_ID"`: Attaches the IGW (`available` immediately; 1 IGW per VPC max).
- **Captured variable**: `$IGW_ID` (e.g., `igw-0123456789abcdef0`).
- **Expected output**: Empty stdout, exit code `0`.

### Step 2: Wire Public Route Table to IGW (`0.0.0.0/0 -> $IGW_ID`)
```bash
aws ec2 create-route \
  --route-table-id "$PUB_RT_ID" \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id "$IGW_ID" \
  --region $AWS_REGION
```
- **Expected output**: `{"Return": true}`

### Step 3: Create Egress-Only Internet Gateway (IPv6 Private Egress)
```bash
EIGW_ID=$(aws ec2 create-egress-only-internet-gateway \
  --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=egress-only-internet-gateway,Tags=[{Key=Name,Value=prod-core-eigw}]' \
  --region $AWS_REGION \
  --query 'EgressOnlyInternetGateway.EgressOnlyInternetGatewayId' --output text)

echo "Created EIGW_ID=$EIGW_ID"

# Add IPv6 egress-only route on Private App Route Table (requires IPv6 VPC CIDR)
aws ec2 create-route \
  --route-table-id "$APP_RT_ID" \
  --destination-ipv6-cidr-block "::/0" \
  --egress-only-internet-gateway-id "$EIGW_ID" \
  --region $AWS_REGION
```
- **Captured variable**: `$EIGW_ID` (e.g., `eigw-0123456789abcdef0`).

### Step 4: Verify Attachments & Route Binding
```bash
aws ec2 describe-internet-gateways --internet-gateway-ids "$IGW_ID" --region $AWS_REGION
aws ec2 describe-egress-only-internet-gateways --egress-only-internet-gateway-ids "$EIGW_ID" --region $AWS_REGION
```
- **Expected IGW output**:
```json
{
    "InternetGateways": [
        {
            "Attachments": [
                {
                    "State": "available",
                    "VpcId": "vpc-0abc1234def567890"
                }
            ],
            "InternetGatewayId": "igw-0123456789abcdef0"
        }
    ]
}
```

### Step 5: Safe Cleanup (Detach & Delete)
```bash
# 1. Remove route table entries referencing IGW/EIGW and release ALL public IPs/EIPs/NAT GWs/ALBs first!
aws ec2 delete-route --route-table-id "$PUB_RT_ID" --destination-cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 delete-route --route-table-id "$APP_RT_ID" --destination-ipv6-cidr-block "::/0" --region $AWS_REGION

# 2. Detach & delete IGW; delete EIGW (automatically detaches on delete)
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID" --region $AWS_REGION
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID" --region $AWS_REGION
aws ec2 delete-egress-only-internet-gateway --egress-only-internet-gateway-id "$EIGW_ID" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Internet Gateways and Egress-Only Internet Gateways are horizontally scaled, AWS-managed edge services — they have NO `Start`, `Stop`, or `Reboot` lifecycle.** Once attached to a VPC, they remain continuously online (`available`) across all AZs:

| Lifecycle Action | States | API Operation | Notes |
|---|---|---|---|
| **Create IGW** | `detached` | `CreateInternetGateway` | Created unattached; passes zero traffic until attached to a VPC and targeted by a Route Table |
| **Attach IGW** | `attaching` -> `available` | `AttachInternetGateway` | Enforces strict **1 IGW per VPC** limit |
| **Create EIGW** | `attaching` -> `attached` | `CreateEgressOnlyInternetGateway` | Attached to target VPC atomically at creation; IPv6 stateful egress only |
| **Detach IGW** | `detaching` -> `detached` | `DetachInternetGateway` | Blocked (`DependencyViolation`) if any public IPv4 / EIP remains mapped in the VPC |
| **Delete** | Deleted | `DeleteInternetGateway` / `DeleteEgressOnlyInternetGateway` | Must be detached first (IGW); EIGW detaches and deletes in one step |

---

## 7. Service-to-Service Integration

### Integration 1: Internet Gateway <-> Public Subnet NAT Gateway <-> Private App Subnets (`District M2 B05`)
- **Purpose**: Allows a NAT Gateway living in a Public Subnet to send SNAT outbound traffic from Private App Subnets to the internet and receive replies back.
- **Prerequisites**: IGW attached to VPC -> Public Subnet Route Table routes `0.0.0.0/0 -> igw-*` -> NAT Gateway launched in that **Public Subnet** with an Elastic IP (`eipalloc-*`) -> Private App Route Table routes `0.0.0.0/0 -> nat-*`.
- **Network / Security**: IGW performs 1:1 NAT between the NAT Gateway's primary private IP and its Elastic IP (`54.x.x.x`). Public Subnet NACL must permit outbound `80`/`443` and inbound ephemeral `1024-65535` from `0.0.0.0/0`!
- **Testing**: `curl -s https://checkip.amazonaws.com` from a private EC2 SSM session returns the NAT Gateway's EIP.

### Integration 2: Internet Gateway <-> Application Load Balancer (ALB) + AWS WAF (`WSC2024 Day 2`)
- **Purpose**: Exposes web endpoints (`POST /post_data`, `GET /get_value`) to internet clients via ALB nodes in ≥2 Public Subnets while keeping ECS/EC2 targets completely private.
- **Prerequisites**: IGW attached -> ≥2 Public Subnets routing `0.0.0.0/0 -> igw-*` -> internet-facing ALB (`scheme: internet-facing`) with ACM TLS cert + AWS WAF WebACL attached.
- **Network / Security**: ALB Security Group allows TCP `443` (`80` redirect) from `0.0.0.0/0` (or CloudFront Managed Prefix List!). ALB nodes use IGW 1:1 NAT to receive public traffic and forward internally to Private App targets (`ALB-SG -> App-SG`).

### Integration 3: Internet Gateway + Gateway Route Table <-> Gateway Load Balancer Endpoint (`WSC2024 Day 3 Challenge 9` / Ingress Inspection)
- **Purpose**: Intercepts inbound internet packets arriving at the IGW **before** they reach Public Subnets (`10.10.1.0/24`) by binding a **Gateway Route Table** (`Edge Association`) to the IGW with `10.10.1.0/24 -> vpce-gwlb` (`vpce-*`).

### Internet Gateway & EIGW Service Integration Diagram

```mermaid
flowchart LR
    User["Internet Client / External API"]
    IGW["Internet Gateway (igw-xxx)"]
    GWRT["Optional IGW Gateway Route Table (Edge Assoc)"]
    ALB["Internet-Facing ALB + WAF (Public Subnets 1a/1b)"]
    NAT["NAT Gateway (EIP in Public Subnet 1a)"]
    App["Private App Subnet (ECS / EC2 / Patching)"]
    EIGW["Egress-Only IGW (eigw-xxx)"]

    User <-->|"HTTPS 443"| IGW
    IGW -->|"Normal or via Gateway RT"| ALB
    ALB -->|"ALB-SG -> App-SG (8080)"| App
    App -->|"IPv4 Egress 0.0.0.0/0"| NAT
    NAT <-->|"1:1 EIP NAT via IGW"| IGW
    App -->|"IPv6 Egress ::/0 (Blocks Inbound IPv6)"| EIGW
    EIGW -->|"Stateful Outbound IPv6"| User
```

---

## 8. Security and Encryption

An Internet Gateway sits directly on the boundary between your VPC and the untrusted public internet — it performs **zero packet filtering by itself** (it neither blocks ports nor replaces firewalls). Every security enforcement relies on combining IGW placement with Route Tables, NACLs, Security Groups, WAF, and TLS:

- **Encryption in Transit (Mandatory at Edge)**: Because traffic crossing an IGW traverses the public internet, terminate **TLS 1.2/1.3 (`HTTPS:443`)** at your ALB/NLB/API Gateway/CloudFront using AWS Certificate Manager (ACM) certificates (`TLS_AES_128_GCM_SHA256` / `ELBSecurityPolicy-TLS13-1-2-2021-06`). Never expose unencrypted HTTP (`80`) or plaintext database ports across an IGW!
- **Perimeter Defense Stack**:
  - **AWS Shield Standard** automatically protects all IGW/ALB/EIP boundaries against volumetric Layer 3/4 DDoS attacks at `$0`.
  - **AWS WAF** attached to ALB/CloudFront/API Gateway inspects Layer 7 HTTP payloads (SQLi, XSS, rate limiting — `WSC2024 C1`: `2.00` marks).
  - **Network ACLs** on Public Subnets enforce stateless subnet-level filtering (blocking known malicious IPs or unauthorized ports before traffic reaches ENIs).
  - **Security Groups** enforce stateful allow-only ENI rules (zero port `22` SSH from `0.0.0.0/0`!).
- **IAM Control over Perimeter Mutations**: Restrict `ec2:AttachInternetGateway`, `ec2:DetachInternetGateway`, `ec2:CreateInternetGateway`, and `ec2:CreateEgressOnlyInternetGateway` via IAM / SCPs so unauthorized users cannot punch a public internet exit inside an isolated VPC.

### Security Checklist
- **[Mandatory]** Never attach `0.0.0.0/0 -> igw-*` to Private App or Private DB subnet route tables.
- **[Mandatory]** Enforce HTTPS (`443` TLS 1.2/1.3) and AWS WAF on every public-facing ALB/API exposed through an IGW.
- **[Mandatory]** Ensure **zero Security Groups** permit inbound SSH (`22`) or database ports (`3306`/`5432`) from `0.0.0.0/0` across an IGW (`WSC2024 C2`).
- **[Recommended]** Use an **Egress-Only Internet Gateway (`eigw-*`)** for Private Subnets that use IPv6 so external attackers cannot initiate IPv6 connections inward.
- **[Recommended]** Enable **VPC Flow Logs (`ALL`)** to capture every accepted and rejected packet traversing Public Subnet ENIs behind the IGW.
- **[Optional]** Attach a **Gateway Route Table** (`Edge Association`) to the IGW routing public subnet CIDRs through AWS Network Firewall / GWLB when deep packet inspection is required.
- **[Competition-Specific]** On **WSC2024 Day 1** (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`), **NEVER create, detach, delete, or modify Internet Gateways** — strictly prohibited by Day 1 rules!

---

## 9. Monitoring

- **VPC Flow Logs at Public Subnet / NAT ENIs**: Because an IGW itself does not emit standalone CloudWatch metrics, monitor traffic crossing the VPC edge via **VPC Flow Logs** on Public Subnets (ALB ENIs, NAT Gateway ENIs, public EC2 ENIs) and via **ALB Access Logs** (`WSC2024 B2`: 1.00 mark) + **AWS WAF Logs**.
- **AWS CloudTrail Auditing**: Tracks every control-plane action (`CreateInternetGateway`, `AttachInternetGateway`, `DetachInternetGateway`, `DeleteInternetGateway`, `CreateEgressOnlyInternetGateway`) — crucial for alerting on rogue internet gateway attachments in private accounts!
- **Amazon CloudWatch Alarms & SNS**: Alert on `ALB HTTPCode_ELB_5XX_Count`, `NATGateway ErrorPortAllocation`, WAF `BlockedRequests`, and CloudTrail metric filters for `AttachInternetGateway` events.
- **AWS VPC Reachability Analyzer**: Trace exact IGW -> Public Subnet -> ENI paths (`--source igw-xxx --destination eni-xxx`) to validate ingress routing and NACL/SG rules before live testing.

---

## 10. Verification

### AWS Console Verification
1. Open **VPC** -> **Internet gateways** -> confirm your IGW shows **State: `Attached`** and **VPC ID** matches your target VPC.
2. Open **VPC** -> **Route tables** -> select Public Route Table -> confirm `0.0.0.0/0` targets `igw-xxx` with **Status: `Active`**, and Public Subnets are explicitly associated.
3. Open **VPC** -> **Egress-only internet gateways** (if IPv6 used) -> verify `eigw-xxx` shows `attached` and Private Route Table has `::/0 -> eigw-xxx`.

### AWS CLI Verification Commands
```bash
# 1. Confirm IGW is attached and state is available
aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query "InternetGateways[*].{IGW:InternetGatewayId,VPC:Attachments[0].VpcId,State:Attachments[0].State}" \
  --output table

# 2. Confirm Public Route Table routes 0.0.0.0/0 -> IGW and state is active
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" "Name=route.gateway-id,Values=$IGW_ID" --region us-east-1 \
  --query "RouteTables[*].{RT:RouteTableId,Subnets:Associations[*].SubnetId,Routes:Routes[?GatewayId=='$IGW_ID']}"

# 3. Functional ingress check (ALB or Public Endpoint)
curl -I "https://<ALB_DNS_NAME>/health"

# 4. Run Reachability Analyzer from IGW to Public ALB/EC2 ENI
NIP_IGW=$(aws ec2 create-network-insights-path --source "$IGW_ID" --destination "$PUB_ENI_ID" --protocol tcp --destination-port 443 --region us-east-1 --query 'NetworkInsightsPath.NetworkInsightsPathId' --output text)
NIA_IGW=$(aws ec2 start-network-insights-analysis --network-insights-path-id "$NIP_IGW" --region us-east-1 --query 'NetworkInsightsAnalysis.NetworkInsightsAnalysisId' --output text)
```
- **Healthy Expected Output**: `State: available`, `NetworkPathFound: true`, and `curl -I` returns `HTTP/2 200` (or `301`/`404` from your active listener rather than timeout!).

---

## 11. Troubleshooting

### Case 1: `DependencyViolation` When Detaching an Internet Gateway
- **Symptom**: `aws ec2 detach-internet-gateway` fails with `Network vpc-... has some mapped public address(es). Please unmap those public address(es) before detaching the gateway.`
- **Diagnosis**: AWS blocks IGW detachment while **any** public IPv4 address or Elastic IP remains mapped inside the VPC (NAT Gateways, ALBs, or EC2 instances with public IPs).
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-interfaces --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query "NetworkInterfaces[?Association.PublicIp!=null].{ENI:NetworkInterfaceId,PubIP:Association.PublicIp,Desc:Description}" --output table
aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=$VPC_ID" --query "NatGateways[*].{Id:NatGatewayId,State:State}" --region us-east-1
```
- **Root Cause**: Active Elastic IPs, NAT Gateways, ALBs, or EC2 public IPs depend on the attached IGW for 1:1 NAT mapping.
- **Fix**: Delete ALBs/NAT Gateways (`wait nat-gateway-deleted`), disassociate all EIPs (`disassociate-address`), and terminate/stop instances holding auto-assigned public IPs -> retry `detach-internet-gateway`.
- **Verification**: `detach-internet-gateway` exits `0` and `describe-internet-gateways` shows `Attachments: []`.

### Case 2: `ResourceLimitExceeded` / `GatewayAlreadyAttached` When Attaching an IGW
- **Symptom**: `attach-internet-gateway` fails with `The maximum number of internet gateways has been reached` or `resource igw-... is already attached`.
- **Diagnosis**: Target VPC **already** has an attached IGW, OR the IGW is already attached to another VPC.
- **Diagnostic Commands**:
```bash
aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID" --region us-east-1
```
- **Root Cause**: AWS strictly enforces **1 IGW per VPC** and **1 VPC per IGW**. *(Note: On WSC2024 Day 1, pre-existing IGWs are already attached and modifying them is strictly forbidden!)*
- **Fix**: Reuse the existing attached IGW in your Public Route Table (`0.0.0.0/0 -> <existing_igw_id>`), and delete the redundant detached IGW.
- **Verification**: Public Route Table `0.0.0.0/0` targets the active attached IGW (`State: active`).

### Case 3: Public EC2 Instance Can't Reach Internet Even With `0.0.0.0/0 -> igw-*`
- **Symptom**: `curl https://aws.amazon.com` inside a Public Subnet EC2 instance hangs (`Connection timed out`), yet `describe-route-tables` clearly shows `0.0.0.0/0 -> igw-*`.
- **Diagnosis**: Instance lacks a public IPv4 address (for example, `MapPublicIpOnLaunch=false` and no EIP, OR a secondary private IP is used without a mapped EIP), OR NACL outbound/inbound ephemeral `1024-65535` is blocked.
- **Diagnostic Commands**:
```bash
aws ec2 describe-instances --instance-ids "$PUB_EC2_ID" --region us-east-1 --query "Reservations[0].Instances[0].{PrivIP:PrivateIpAddress,PubIP:PublicIpAddress}"
aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=$PUB_SUB_A" --region us-east-1
```
- **Root Cause**: IGW 1:1 NAT requires an active public IPv4/EIP mapped to the primary private IPv4 address! Without `PublicIpAddress`, the IGW drops packets.
- **Fix**: Allocate and associate an Elastic IP (`aws ec2 allocate-address --domain vpc` + `associate-address`) — or use an ALB + NAT Gateway architecture — and verify Public Subnet NACL permits `443`/`80` outbound + `1024-65535` inbound.
- **Verification**: `curl -s https://checkip.amazonaws.com` succeeds and outputs the attached Elastic IP.

### Case 4: Private Subnet IPv6 Instances Receive Unsolicited Inbound Connections From Internet
- **Symptom**: Security audit flags IPv6 instances in a "private" subnet because external hosts can reach their ports directly over IPv6!
- **Diagnosis**: The Private Route Table had `::/0 -> igw-*` instead of `::/0 -> eigw-*`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$APP_SUB_A" --region us-east-1 \
  --query "RouteTables[0].Routes[?DestinationIpv6CidrBlock=='::/0']"
```
- **Root Cause**: Unlike IPv4 private IPs (which IGW ignores), IPv6 addresses are globally routable! Routing `::/0` to an `igw-*` permits bidirectional internet IPv6 traffic.
- **Fix**: Create an **Egress-Only Internet Gateway (`eigw-*`)** and run `replace-route` changing `::/0` from `igw-*` to `--egress-only-internet-gateway-id "$EIGW_ID"`.
- **Verification**: External IPv6 connection attempt times out while outbound `curl -6 https://ifconfig.co` from inside the instance succeeds!

---

## 12. Cost and Cleanup

- **Internet Gateway & Egress-Only Internet Gateway**: **`$0.00/hour`** (completely free to create and attach!).
- **Data Transfer & IPv4 Charges Associated with IGW Traffic**:
  - **Inbound from Internet (`Ingress`)**: `$0.00/GB` (free!).
  - **Outbound to Internet (`Egress` in `us-east-1`)**: First `100 GB/month` free tier across AWS, then **`$0.09/GB`** (up to 10 TB/month). Serving cacheable web assets via **Amazon CloudFront** reduces direct IGW/ALB data transfer costs and latency (`District M2 B10`).
  - **Public IPv4 / Elastic IPs**: `$0.005/hr` (`~$3.60/mo`) per public IPv4 address!
- **Cleanup**: Remove `0.0.0.0/0 -> igw-*` / `::/0 -> eigw-*` routes -> remove all public IPs/EIPs/NAT GWs/ALBs -> `detach-internet-gateway` -> `delete-internet-gateway` / `delete-egress-only-internet-gateway` *(NEVER run on WSC2024 Day 1 pre-existing VPCs!)*.

---

## 13. Competition Quick Notes

- **WSC2024 Day 1 Strict Rule**: **DO NOT create, detach, delete, or modify Internet Gateways** on `Data-Ingestion-VPC`, `Data-Processing-VPC`, or `Data-Extraction-VPC`. Inspect read-only only!
- **1:1 NAT Mental Model**: Guest OS sees **only private IP (`10.x.x.x`)**; IGW translates Public IP/EIP <-> Primary Private IP at the VPC edge. No public IP = **no IGW exit** (which is why VPC Lambdas and Private EC2s need NAT Gateways or VPC Endpoints!).
- **IPv4 vs IPv6 Outbound-Only**:
  - IPv4 Outbound-Only = **NAT Gateway** (`0.0.0.0/0 -> nat-*` in Private RT, NAT sits in Public Subnet).
  - IPv6 Outbound-Only = **Egress-Only Internet Gateway** (`::/0 -> eigw-*` in Private RT).
- **Rapid IGW Audit One-Liner**:
```bash
aws ec2 describe-internet-gateways --region us-east-1 --query "InternetGateways[*].{IGW:InternetGatewayId,Name:Tags[?Key=='Name']|[0].Value,VPC:Attachments[0].VpcId,State:Attachments[0].State}" --output table
```
- **Checklist**:
  - [ ] Confirmed max 1 IGW per VPC and verified WSC2024 Day 1 IGWs are **untouched**
  - [ ] Only Public Subnets route `0.0.0.0/0 -> igw-*`
  - [ ] All public traffic through IGW uses TLS (`HTTPS:443`) + WAF + zero `0.0.0.0/0` SSH (`22`)
  - [ ] IPv6 private subnets use `eigw-*`, never `igw-*`

---

## 14. Official References

- [Enable internet access for a VPC using an internet gateway — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [Enable outbound IPv6 traffic using an egress-only internet gateway — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html)
- [Amazon VPC quotas — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [AWS CLI v2 `create-internet-gateway` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-internet-gateway.html)
- [AWS CLI v2 `attach-internet-gateway` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/attach-internet-gateway.html)
- [AWS CLI v2 `create-egress-only-internet-gateway` Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-egress-only-internet-gateway.html)
