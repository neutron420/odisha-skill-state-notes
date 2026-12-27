# Amazon VPC Network Access Control Lists (Network ACLs)

## 1. Introduction

An **Amazon VPC Network Access Control List (Network ACL / NACL)** is a **stateless, subnet-level virtual firewall** that controls inbound and outbound IPv4/IPv6 packet traffic crossing a **subnet boundary**. Together with stateful **Security Groups** (at the ENI level), NACLs provide defense-in-depth network segmentation across your VPC (`District M2 B21`, `State M1 S1-21`).

### Key Behavioral Characteristics (Contrast with Security Groups)

| Feature | Network ACL (NACL) | Security Group (SG) |
|---|---|---|
| **Scope** | **Subnet boundary** (applies automatically to every ENI inside associated subnets; **1 NACL per subnet**) | **ENI / Resource level** (must be attached per instance/ALB/RDS/ENI; up to 5 SGs per ENI) |
| **Statefulness** | **Stateless** — return traffic is **NOT** automatically allowed; must explicitly allow ephemeral ports (`1024-65535`) | **Stateful** — return traffic for allowed connections is automatically permitted |
| **Rule Types** | Supports **BOTH `ALLOW` and explicit `DENY`** rules | **`ALLOW` only** (cannot explicitly deny a specific IP) |
| **Evaluation Order** | **Numbered (`1`–`32766`) evaluated lowest-to-highest**; **first match wins** (followed by uneditable `* DENY ALL`) | Evaluates **all rules** collectively before allowing or dropping |
| **Default Behavior** | **VPC Default NACL**: `#100 ALLOW ALL` in & out \| **New Custom NACL**: **`* DENY ALL` in & out** | **Custom SG**: Zero inbound rules (deny all in), `#1 ALLOW ALL` out |
| **Intra-Subnet Traffic** | Does **NOT** evaluate traffic between two hosts inside the **same** subnet | **DOES** filter traffic between two ENIs inside the same subnet |

### Why Ephemeral Ports (`1024-65535`) Are Mandatory
Because NACLs are **stateless**, an HTTP/HTTPS client on the internet initiates a connection from a random high **ephemeral source port** (e.g., `54321`) to destination port `443` on your ALB:
- **Inbound Rule** checks destination port **`443`** -> Allowed.
- **Outbound Rule** checks destination port **`54321`** (the client's ephemeral port!) -> If your Outbound NACL only allows port `443`, **the return response is silently dropped!** You **must** allow TCP **`1024-65535`** in the return direction (outbound for servers accepting inbound traffic; inbound for NAT Gateways/instances initiating outbound traffic!).
*(AWS ALB, NLB, NAT Gateway, and modern Linux/Windows clients allocate ephemeral ports across **`1024-65535`**; AWS Lambda/API Gateway/ELB health checks also rely on `1024-65535`.)*

### Explicit IP Blocking Use Case Alongside Security Groups
Because Security Groups are **allow-only**, you cannot block one abusive IP (`203.0.113.50/32`) when an ALB or NLB permits `0.0.0.0/0` (or when an NLB doesn't filter at L7). Placing a **lower-numbered `DENY` rule** (e.g., **Rule `#50 DENY 203.0.113.50/32`**) **above** **Rule `#100 ALLOW 0.0.0.0/0`** in the Public Subnet NACL stops that attacker at the subnet perimeter before packets ever reach EC2 or ALB ENIs!

### When to Use vs. When NOT to Use
- **Use Network ACLs when**: You need **explicit `DENY` rules** for abusive CIDRs, coarse **subnet-wide compliance guardrails** (e.g., explicitly blocking `22`/`3389` or internet CIDRs from entering a DB subnet), or defense-in-depth alongside Security Groups (`District M2 B21`).
- **Do NOT use Network ACLs as your sole firewall when**: Implementing granular per-application tier rules (`ALB-SG -> App-SG -> DB-SG`)—stateless ephemeral rules quickly become brittle and overly permissive (`1024-65535`). Keep **Security Groups** as your primary fine-grained control!

---

## 2. Architecture

### Stateless Inbound & Outbound Rule Evaluation Pipeline
1. A packet arriving at a subnet boundary enters **Inbound NACL evaluation** starting at the lowest rule number (`1`, `50`, `100`, `200`, ..., `*`).
2. The first rule matching `(Source CIDR, Protocol, Destination Port)` immediately terminates evaluation with `ALLOW` or `DENY`. If no numbered rule matches, the implicit `*` rule drops the packet.
3. Next, the destination instance's **Inbound Security Group** evaluates the packet.
4. On the response path, the **Outbound Security Group** automatically permits the return packet (stateful), **but the Outbound NACL evaluates the packet from scratch** starting at its lowest outbound rule number—requiring an explicit rule matching `(Destination CIDR, Protocol, Destination Ephemeral Port 1024-65535)`!

```mermaid
flowchart TD
    PacketIn["Inbound Packet (Src 198.51.100.10:52100 -> Dst 10.10.1.20:443)"] --> InR50{"Inbound Rule 50: DENY 203.0.113.50/32?"}
    InR50 -->|"Match"| Drop1["DROP Packet"]
    InR50 -->|"No Match"| InR100{"Inbound Rule 100: ALLOW TCP 443 from 0.0.0.0/0?"}
    InR100 -->|"No Match"| InStar["Implicit Rule *: DENY ALL -> DROP"]
    InR100 -->|"Match"| SG["Stateful Security Group Allows In + Auto-Allows Return"]
    SG --> App["App / ALB Processes Request"]
    App --> OutCheck["Response Packet (Src 10.10.1.20:443 -> Dst 198.51.100.10:52100)"]
    OutCheck --> OutR100{"Outbound Rule 100: ALLOW TCP 1024-65535 to 0.0.0.0/0?"}
    OutR100 -->|"Match"| OutDeliver["Deliver Packet to IGW / Client"]
    OutR100 -->|"No Match"| OutStar["Implicit Rule *: DENY ALL -> Silent Timeout"]
```

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region** | `us-east-1` (`N. Virginia`) — NACLs are VPC-scoped |
| **IAM Permissions** | `LabRole` / `HengHaTeamRole` with `ec2:CreateNetworkAcl`, `ec2:CreateNetworkAclEntry`, `ec2:ReplaceNetworkAclEntry`, `ec2:ReplaceNetworkAclAssociation`, `ec2:DeleteNetworkAcl*`, `ec2:DescribeNetworkAcls` |
| **Dependent VPC Resources** | Existing VPC (`$VPC_ID`) and target Subnet(s) (`$PUB_SUB_A`, `$PRIV_SUB_A`) |
| **Quotas (`us-east-1`)** | Default **200 NACLs per VPC**, **20 inbound + 20 outbound rules per NACL** (soft limit adjustable up to 40—keep rules concise!) |
| **Local Tooling** | AWS CLI v2 (`aws --version`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Create & Configure a Custom Public Subnet NACL (Blocking Malicious IP + Allowing HTTPS & Ephemeral Return)
1. Open the AWS Management Console and verify the top-right region is **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** in the top search bar -> open **VPC**.
3. In the left navigation menu under **Security**, click **Network ACLs**.
4. Click **Create network ACL**:
   - **Name - optional**: `prod-public-nacl`
   - **VPC**: Select your VPC (`vpc-xxx`).
   - **Tags**: `Name = prod-public-nacl`, `env = prod`.
   - Click **Create network ACL**. *(Warning: At this point it has ZERO numbered rules—only `* Deny`—and no subnets attached yet!)*
5. Select `prod-public-nacl` -> click **Inbound rules** tab -> **Edit inbound rules**:
   - Click **Add new rule** (`#50` — explicit IP block):
     - **Rule number**: `50` (must be `< 100` so it evaluates **before** broad allow rules!)
     - **Type**: `All Traffic`, **Source**: `203.0.113.50/32`, **Allow/Deny**: **`Deny`**
   - Click **Add new rule** (`#100` — HTTPS ingress):
     - **Rule number**: `100`, **Type**: `HTTPS (443)`, **Source**: `0.0.0.0/0`, **Allow/Deny**: `Allow`
   - Click **Add new rule** (`#110` — HTTP redirect if used):
     - **Rule number**: `110`, **Type**: `HTTP (80)`, **Source**: `0.0.0.0/0`, **Allow/Deny**: `Allow`
   - Click **Add new rule** (`#120` — **Ephemeral return traffic for NAT Gateway / outbound public calls!**):
     - **Rule number**: `120`, **Type**: `Custom TCP`, **Port range**: `1024-65535`, **Source**: `0.0.0.0/0`, **Allow/Deny**: `Allow`
   - Click **Add new rule** (`#130` — Internal VPC traffic, e.g., ALB/NAT talking to private subnets):
     - **Rule number**: `130`, **Type**: `All Traffic`, **Source**: `10.10.0.0/16`, **Allow/Deny**: `Allow`
   - Click **Save changes**.
6. Click **Outbound rules** tab -> **Edit outbound rules**:
   - **Rule `#50`**: `All Traffic`, **Destination**: `203.0.113.50/32`, **`Deny`**
   - **Rule `#100`**: `HTTPS (443)`, **Destination**: `0.0.0.0/0`, **`Allow`** (outbound calls from NAT GW)
   - **Rule `#110`**: `HTTP (80)`, **Destination**: `0.0.0.0/0`, **`Allow`** (outbound OS repo calls from NAT GW)
   - **Rule `#120`**: `Custom TCP`, **Port range**: `1024-65535`, **Destination**: `0.0.0.0/0`, **`Allow`** (CRITICAL: ALB/Web return responses to internet clients!)
   - **Rule `#130`**: `All Traffic`, **Destination**: `10.10.0.0/16`, **`Allow`** (ALB -> Private App subnet & NAT -> Private subnet return!)
   - Click **Save changes**.

### Part B: Associate the Custom NACL with Public Subnets
1. With `prod-public-nacl` selected, click **Subnet associations** tab -> **Edit subnet associations**.
2. Check your Public Subnets (`prod-public-1a`, `prod-public-1b`). *(Each subnet automatically detaches from the VPC's default NACL and attaches here.)*
3. Click **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Inspect Existing Subnet Association IDs

```bash
export AWS_REGION="us-east-1"

# Find the existing NACL Association ID for your target Public Subnet (needed to swap NACLs!)
OLD_ASSOC_A=$(aws ec2 describe-network-acls \
  --filters "Name=association.subnet-id,Values=$PUB_SUB_A" \
  --region $AWS_REGION \
  --query "NetworkAcls[0].Associations[?SubnetId=='$PUB_SUB_A'].NetworkAclAssociationId" \
  --output text)

echo "Captured OLD_ASSOC_A=$OLD_ASSOC_A"
```
**What it does**: Retrieves the current `aclassoc-...` binding `$PUB_SUB_A` to the VPC's default NACL, because replacing a subnet's NACL requires passing its **existing association ID** (`--association-id`).
**Expected output snippet**:
```text
Captured OLD_ASSOC_A=aclassoc-0123456789abcdef0
```

### 5.2 Create Custom NACL & Populate Rules BEFORE Associating Subnets

```bash
# 1. Create custom NACL (starts with * DENY ALL!)
PUB_NACL_ID=$(aws ec2 create-network-acl \
  --vpc-id $VPC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=prod-public-nacl},{Key=env,Value=prod}]' \
  --query 'NetworkAcl.NetworkAclId' \
  --output text)

echo "Captured PUB_NACL_ID=$PUB_NACL_ID"

# 2. INBOUND RULES (--ingress): Explicit block #50 MUST be lower than #100!
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --ingress --rule-number 50 --protocol -1 --rule-action deny --cidr-block 203.0.113.50/32 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --ingress --rule-number 100 --protocol 6 --port-range From=443,To=443 --rule-action allow --cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --ingress --rule-number 110 --protocol 6 --port-range From=80,To=80 --rule-action allow --cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --ingress --rule-number 120 --protocol 6 --port-range From=1024,To=65535 --rule-action allow --cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --ingress --rule-number 130 --protocol -1 --rule-action allow --cidr-block 10.10.0.0/16 --region $AWS_REGION

# 3. OUTBOUND RULES (--egress): Ephemeral 1024-65535 mandatory for ALB/server responses!
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --egress --rule-number 50 --protocol -1 --rule-action deny --cidr-block 203.0.113.50/32 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --egress --rule-number 100 --protocol 6 --port-range From=443,To=443 --rule-action allow --cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --egress --rule-number 110 --protocol 6 --port-range From=80,To=80 --rule-action allow --cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --egress --rule-number 120 --protocol 6 --port-range From=1024,To=65535 --rule-action allow --cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 create-network-acl-entry --network-acl-id $PUB_NACL_ID --egress --rule-number 130 --protocol -1 --rule-action allow --cidr-block 10.10.0.0/16 --region $AWS_REGION
```
**Parameter Notes**:
- `--protocol 6`: IANA protocol number `6` = TCP (`17` = UDP, `1` = ICMP, `-1` = All protocols).
- `--ingress` / `--egress`: Specifies Inbound vs Outbound direction.
- `--rule-number`: Integer `1`–`32766`. Leave gaps (e.g., `50`, `100`, `110`) so future `DENY` rules can be inserted above existing rules!
**Expected output snippet**: Each command returns exit code `0` cleanly (no output body).

### 5.3 Associate Custom NACL with Public Subnet & Modify/Verify Rules

```bash
# Replace subnet association (captures NEW_ASSOC_A for rollback/cleanup)
NEW_ASSOC_A=$(aws ec2 replace-network-acl-association \
  --association-id $OLD_ASSOC_A \
  --network-acl-id $PUB_NACL_ID \
  --region $AWS_REGION \
  --query 'NewAssociationId' --output text)

echo "Captured NEW_ASSOC_A=$NEW_ASSOC_A"

# Modify an existing rule number in place (replace-network-acl-entry)
aws ec2 replace-network-acl-entry \
  --network-acl-id $PUB_NACL_ID \
  --ingress --rule-number 50 --protocol -1 --rule-action deny \
  --cidr-block 203.0.113.0/24 \
  --region $AWS_REGION

# Verify rules sorted clearly
aws ec2 describe-network-acls \
  --network-acl-ids $PUB_NACL_ID \
  --region $AWS_REGION \
  --query 'NetworkAcls[0].Entries[*].{Rule:RuleNumber,Egress:Egress,Action:RuleAction,Proto:Protocol,Ports:PortRange,Cidr:CidrBlock}' \
  --output table
```
**Expected output snippet**:
```text
----------------------------------------------------------------------------
|                            DescribeNetworkAcls                           |
+-------+--------+---------+--------+-------------+------------------------+
| Rule  | Egress | Action  | Proto  |    Ports    |         Cidr           |
+-------+--------+---------+--------+-------------+------------------------+
|  50   | False  | deny    | -1     | None        | 203.0.113.0/24         |
|  100  | False  | allow   | 6      | 443-443     | 0.0.0.0/0              |
|  120  | False  | allow   | 6      | 1024-65535  | 0.0.0.0/0              |
|  32767| False  | deny    | -1     | None        | 0.0.0.0/0              |
+-------+--------+---------+--------+-------------+------------------------+
```
*(Note: `32767` represents the uneditable `*` implicit deny rule shown in CLI output!)*

### 5.4 Delete Custom NACL (Re-associate Subnet Back to Default NACL First)

```bash
# 1. Look up the VPC's default NACL ID
DEFAULT_NACL_ID=$(aws ec2 describe-network-acls \
  --filters "Name=vpc-id,Values=$VPC_ID" "Name=default,Values=true" \
  --region $AWS_REGION \
  --query 'NetworkAcls[0].NetworkAclId' --output text)

# 2. Re-associate subnet back to Default NACL (cannot delete a NACL while subnets remain attached!)
aws ec2 replace-network-acl-association --association-id $NEW_ASSOC_A --network-acl-id $DEFAULT_NACL_ID --region $AWS_REGION

# 3. Delete the custom NACL
aws ec2 delete-network-acl --network-acl-id $PUB_NACL_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Network ACLs are **stateless VPC SDN packet tables** enforced continuously by AWS Hyperplane—there is **no Start, Stop, Enable, Disable, or Restart operation**.

| Lifecycle Stage | Operational Behavior | CLI / Console Action |
|---|---|---|
| **Creation (Custom NACL)** | Created **unassociated** with only `* DENY ALL` (`32767`). Zero impact until associated with a subnet! | `create-network-acl` |
| **Rule Authoring** | Rules take effect **immediately** across all associated subnets with zero connection state preserved (changes immediately affect even active TCP sessions!). | `create-network-acl-entry` / `replace-network-acl-entry` |
| **Subnet Association** | Replaces the subnet's previous NACL atomically via `replace-network-acl-association` (best practice: always populate rules **before** associating a subnet!). | `replace-network-acl-association` |
| **Deletion** | Succeeds only for **non-default** NACLs that have **zero associated subnets**. | `delete-network-acl` |

---

## 7. Service-to-Service Integration

### Integration 1: Layered Defense-in-Depth (`Public NACL` + `ALB-SG` -> `Private App NACL` + `App-SG` -> `Private DB NACL` + `DB-SG`)
- **Source -> Destination**: Internet -> **Public NACL** (`ALB` + `NAT GW` Subnets) -> **Private App NACL** (`EC2`/`ECS` Subnets) -> **Private DB NACL** (`RDS`/`Aurora` Subnets).
- **Purpose**: Satisfies **`District M2 B21`** & **`State M1 S1-21`** layered security: NACLs enforce coarse CIDR/subnet boundaries (and explicit abusive IP blocks), while Security Groups enforce dynamic instance-level chaining (`ALB-SG -> App-SG -> DB-SG`).
- **Critical Port Flows Across Subnets**:
  - **Public NACL**: Inbound `443` + `1024-65535` (for NAT GW returns) + VPC CIDR `10.10.0.0/16`; Outbound `443`/`80` (for NAT GW) + `1024-65535` (for ALB client returns) + VPC CIDR `10.10.0.0/16`.
  - **Private App NACL**: Inbound `8080` from Public ALB CIDRs + `1024-65535` from Public NAT/Internet & DB subnet returns; Outbound `1024-65535` to Public ALB CIDRs + `5432` to Private DB CIDRs + `443` to `0.0.0.0/0` (for NAT/Endpoints).
  - **Private DB NACL**: Inbound `5432` **strictly from Private App Subnet CIDRs** (`10.10.11.0/24`, `10.10.12.0/24`); Outbound `1024-65535` **strictly to Private App Subnet CIDRs** (`DENY` everything else via `*`!).

### Integration 2: Network ACL + AWS Network Load Balancer (NLB) Client IP Preservation
- **Source -> Destination**: Internet Clients -> NLB (in Public Subnet) -> Private App Targets.
- **Purpose**: Unlike ALB (which terminates connections and talks to targets using ALB's own private IP), an NLB forwarding TCP traffic **preserves the original Client Public IP**!
- **Trap & Config**: The **Private App Subnet NACL** MUST allow inbound target port (e.g., `8080`) from `0.0.0.0/0` (the preserved client IP) AND outbound `1024-65535` back to `0.0.0.0/0` (plus NLB subnet CIDRs for health checks)! If the Private NACL only allows the VPC CIDR `10.10.0.0/16`, NLB traffic silently fails!

```mermaid
flowchart LR
    Client["Client (198.51.100.10:52100)"] -->|"TCP 443"| PubNACL["Public NACL: #50 DENY Attacker, #100 ALLOW 443 In, #120 ALLOW 1024-65535 Out"]
    PubNACL --> ALBSG["ALB-SG (Public Subnets 10.10.1.0/24)"]
    ALBSG -->|"TCP 8080"| AppNACL["Private App NACL: ALLOW 8080 from 10.10.1.0/24 + 1024-65535 Out"]
    AppNACL --> AppSG["App-SG (Private App 10.10.11.0/24)"]
    AppSG -->|"TCP 5432"| DBNACL["Private DB NACL: ALLOW 5432 from 10.10.11.0/24 + 1024-65535 Out Only"]
    DBNACL --> DBSG["DB-SG (RDS 10.10.21.0/24)"]
```

---

## 8. Security and Encryption

### Security Controls
- **Encryption in Transit**: Like Security Groups, NACLs inspect IP headers and TCP/UDP port numbers only—they cannot inspect encrypted TLS payloads or Layer-7 HTTP headers. Enforce HTTPS (`443`) and TLS 1.2+ at ALB/CloudFront/RDS (`rds.force_ssl=1`).
- **Automated Incident Response (IP Blacklisting)**: Lambda functions triggered by **GuardDuty** or **WAF** findings can automatically call `create-network-acl-entry` (Rule `1`–`99`) to quarantine malicious external IPs across an entire subnet immediately!
- **Rule Numbering Hygiene**: Always reserve Rules **`1–99`** for emergency explicit **`DENY`** blocks, and start `ALLOW` rules at **`100+`**. Never place an `ALLOW 0.0.0.0/0` at Rule `1`!

### Security Checklist
- **[Mandatory]** Populate required inbound and outbound rules **before** associating a new custom NACL to a live subnet (`* DENY ALL` drops everything instantly upon association).
- **[Mandatory]** Always pair stateful **Security Groups** with **Network ACLs** (`District M2 B21`, `State M1 S1-21`)—never delete Security Groups assuming NACLs alone suffice.
- **[Mandatory]** Explicitly configure **DB Subnet NACL** to permit ONLY database port (`5432`/`3306`) inbound from Private App CIDRs and ephemeral `1024-65535` outbound back to Private App CIDRs—blocking internet ingress/egress at the subnet layer.
- **[Recommended]** Leave number gaps of `10` or `50` between NACL rules (`100`, `110`, `120`) and reserve `1–99` exclusively for explicit `DENY` overrides.
- **[Recommended]** Monitor **AWS Config rule `nacl-no-unrestricted-ssh-rdp`** to ensure custom NACLs do not leave unrestricted port `22`/`3389` exposed on public subnets.
- **[Optional]** Automate malicious IP blocking via EventBridge + GuardDuty -> Lambda `create-network-acl-entry`.
- **[Competition-Specific]** When troubleshooting intermittent or one-way timeouts (`District M2 B21`), immediately check **ephemeral ports (`1024-65535`)** on BOTH Inbound and Outbound NACL tabs!

---

## 9. Monitoring

### Distinguishing NACL Drops from Security Group Drops via VPC Flow Logs
NACLs do not publish standalone CloudWatch metrics; **VPC Flow Logs** and **CloudTrail** provide complete visibility:
1. **VPC Flow Logs Signature of a Missing NACL Ephemeral Rule (Classic Diagnostic Pattern!)**:
   - **Inbound line**: `srcaddr=198.51.100.10 dstaddr=10.10.1.20 srcport=52100 dstport=443 action=ACCEPT` (Inbound NACL + Inbound SG allowed it!)
   - **Outbound line (milliseconds later)**: `srcaddr=10.10.1.20 dstaddr=198.51.100.10 srcport=443 dstport=52100 action=REJECT`!
   - Because Security Groups are **stateful**, an SG can **never** accept an inbound request and then reject its TCP response! An outbound `REJECT` immediately following an inbound `ACCEPT` on the exact reversed 5-tuple **proves 100% that a stateless NACL outbound rule (missing `1024-65535`) dropped the packet**!
2. **AWS CloudTrail**: Audits every `CreateNetworkAcl`, `CreateNetworkAclEntry`, `ReplaceNetworkAclAssociation`, and `DeleteNetworkAcl` API call.

```bash
# Inspect CloudTrail NACL modifications in us-east-1
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateNetworkAclEntry \
  --max-results 10 \
  --region us-east-1
```

---

## 10. Verification

### Console Checks
1. **VPC -> Network ACLs -> select NACL -> Inbound rules / Outbound rules**: Verify explicit `DENY` rule numbers are **lower** than `ALLOW` rules, ephemeral `1024-65535` exists on the return path, and **Subnet associations** lists the exact intended subnets.
2. **VPC -> Subnets -> select Subnet -> Network ACL tab**: Verify every Public, Private App, and Private DB subnet displays its intended NACL ID.

### CLI & Reachability Analyzer Verification

```bash
# 1. Verify which NACL is attached to each subnet and dump all entries
aws ec2 describe-network-acls \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --region $AWS_REGION \
  --query 'NetworkAcls[*].{NaclId:NetworkAclId,Default:IsDefault,Subnets:Associations[*].SubnetId,Name:Tags[?Key==`Name`]|[0].Value}' \
  --output table

# 2. Test end-to-end path with Reachability Analyzer (pinpoints exact blocking NACL rule!)
PATH_ID=$(aws ec2 create-network-insights-path \
  --source $IGW_ID --destination $ALB_ENI_ID \
  --protocol tcp --destination-port 443 --region $AWS_REGION \
  --query 'NetworkInsightsPath.NetworkInsightsPathId' --output text)
aws ec2 start-network-insights-analysis --network-insights-path-id $PATH_ID --region $AWS_REGION
```
**Expected Output**:
- Each subnet is explicitly associated with its target NACL.
- Reachability Analyzer returns `"NetworkPathFound": true` (failure indicator: `false` with `ExplanationCode: "VPC_NACL_EGRESS_DENIED"` or `"VPC_NACL_INGRESS_DENIED"`).

---

## 11. Troubleshooting

### Case 1: Asymmetric Timeout — Inbound Connection Hits Server Yet Client Never Receives Response
- **Symptom**: Client `curl` hangs and times out; server logs show the HTTP request arrived and was processed (`200 OK`), and Security Groups look valid.
- **Diagnosis**: Check VPC Flow Logs for `ACCEPT` inbound followed by `REJECT` outbound, and inspect the subnet's Outbound NACL entries.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=$TARGET_SUBNET_ID" --region us-east-1 \
  --query 'NetworkAcls[0].Entries[?Egress==`true`]' --output table
```
- **Root Cause**: The stateless NACL allows inbound port `443`/`8080`, **but lacks an Outbound rule allowing TCP ephemeral ports `1024-65535`** to the client/caller CIDR!
- **Fix**: Add Outbound rule `ALLOW TCP 1024-65535` to the caller CIDR (e.g., `0.0.0.0/0` for public ALB subnet, or VPC/ALB subnet CIDR for private subnets).
- **Verification**: Re-run `curl` -> immediate `HTTP 200`, and Flow Logs show `ACCEPT` in both directions.

### Case 2: Entire Subnet Loses Connectivity Instantly After Attaching a New Custom NACL
- **Symptom**: Immediately after associating a newly created custom NACL (`prod-app-nacl`), all SSH/SSM, ALB health checks, and RDS connections in that subnet drop dead simultaneously.
- **Diagnosis**: List all entries inside the newly attached NACL.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-acls --network-acl-ids $NEW_NACL_ID --region us-east-1 --query 'NetworkAcls[0].Entries'
```
- **Root Cause**: Unlike the VPC Default NACL (`#100 ALLOW ALL`), a new **custom NACL starts empty (`32767 * DENY ALL` only)**—someone attached the NACL before creating its `ALLOW` rules!
- **Fix**: Immediately add the required inbound and outbound `ALLOW` entries (`create-network-acl-entry`)—or temporarily re-associate back to the Default NACL until rules are prepared.
- **Verification**: SSM Session Manager reconnects and ALB targets return to `healthy`.

### Case 3: Attacker IP Still Reaches Endpoint Despite Adding NACL `DENY` Rule
- **Symptom**: You added `DENY 203.0.113.50/32` at Rule `#200`, yet VPC Flow Logs show traffic from `203.0.113.50` is still `ACCEPT`ed!
- **Diagnosis**: Inspect the rule numbers of all Inbound NACL rules in ascending order.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-acls --network-acl-ids $PUB_NACL_ID --region us-east-1 \
  --query 'sort_by(NetworkAcls[0].Entries[?Egress==`false`], &RuleNumber)' --output table
```
- **Root Cause**: Rule `#100 ALLOW TCP 443 from 0.0.0.0/0` sits **before** Rule `#200 DENY 203.0.113.50/32`! Because NACLs evaluate lowest-to-highest and stop on **first match**, Rule `#100` matches `203.0.113.50` and allows it before `#200` is ever checked!
- **Fix**: Delete Rule `#200` and recreate the `DENY` rule at a lower number such as **`#50`** (`< 100`).
- **Verification**: Flow Logs immediately transition to `REJECT` for `203.0.113.50`.

### Case 4: `DependencyViolation` Deleting a Custom NACL
- **Symptom**: `aws ec2 delete-network-acl` fails with `DependencyViolation: NetworkAcl acl-xxx has a subnet association`.
- **Diagnosis**: Query `Associations` on `$PUB_NACL_ID`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-acls --network-acl-ids $PUB_NACL_ID --region us-east-1 --query 'NetworkAcls[0].Associations'
```
- **Root Cause**: One or more subnets remain bound to this NACL (every subnet must always have 1 NACL).
- **Fix**: Call `replace-network-acl-association` to move every listed subnet back to the VPC Default NACL (or another NACL), then re-run `delete-network-acl`.
- **Verification**: `delete-network-acl` succeeds with exit code `0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions
- **Amazon VPC Network ACLs**: **`$0.00`** (no hourly charge, no per-rule charge, no data-processing charge).

### Dependency-Ordered Cleanup

```bash
# 1. Identify default NACL ID for the VPC
DEFAULT_NACL=$(aws ec2 describe-network-acls --filters "Name=vpc-id,Values=$VPC_ID" "Name=default,Values=true" --region us-east-1 --query 'NetworkAcls[0].NetworkAclId' --output text)

# 2. Re-associate every subnet on the custom NACL back to the default NACL
for ASSOC in $(aws ec2 describe-network-acls --network-acl-ids $PUB_NACL_ID --region us-east-1 --query 'NetworkAcls[0].Associations[*].NetworkAclAssociationId' --output text); do
  aws ec2 replace-network-acl-association --association-id "$ASSOC" --network-acl-id "$DEFAULT_NACL" --region us-east-1
done

# 3. Delete custom NACL
aws ec2 delete-network-acl --network-acl-id $PUB_NACL_ID --region us-east-1
```

---

## 13. Competition Quick Notes

- **Region Check**: Always operate in **`us-east-1`**.
- **Rule of Thumb (`District M2 B21` / `State M1 S1-21`)**: When intermittent or one-way connectivity appears in a scenario or live Day 3 troubleshooting challenge, **never forget stateless NACLs**! Check:
  1. Are **ephemeral ports `1024-65535`** allowed on the **return** path (Inbound + Outbound)?
  2. Does a **lower-numbered `DENY` rule** match before an `ALLOW` rule?
  3. Was a **custom NACL** attached with only `* DENY ALL` (`32767`)?
- **Never Remove Security Groups (`District M2 B21`)**: Always keep stateful SGs for instance access and NACLs for coarse subnet boundaries—review **both** layers together!
- **Rapid Audit One-Liner**:
```bash
aws ec2 describe-network-acls --region us-east-1 --query "NetworkAcls[*].{ID:NetworkAclId,VPC:VpcId,Default:IsDefault,Subnets:Associations[*].SubnetId}" --output table
```

---

## 14. Official References

- [Control Traffic to Subnets Using Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Compare Security Groups and Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html#VPC_Security_Comparison)
- [Network ACL Ephemeral Ports Explained](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html#nacl-ephemeral-ports)
- [AWS CLI v2 `create-network-acl` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-network-acl.html)
- [AWS CLI v2 `create-network-acl-entry` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-network-acl-entry.html)
