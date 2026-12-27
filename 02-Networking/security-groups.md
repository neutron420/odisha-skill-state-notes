# Amazon VPC Security Groups

## 1. Introduction

An **Amazon VPC Security Group (SG)** acts as a **stateful, allow-only virtual firewall** operating directly at the **Elastic Network Interface (ENI)** level of AWS resources—including EC2 instances, Application Load Balancers (ALBs), RDS/Aurora databases, VPC-attached Lambda functions, ECS Fargate tasks, and VPC Interface Endpoints.

### Core Evaluation Rules
1. **Stateful Connection Tracking**: When an inbound rule permits a request (for example, TCP `443` from `ALB-SG`), the return response packet is **automatically permitted** regardless of outbound rules—and vice versa for outbound-initiated connections. *(Exception: changes to rules take effect almost immediately, though established tracked flows persist until idle timeout or deletion depending on connection state.)*
2. **Allow-Only (Zero Explicit `DENY` Rules)**: You can **only** define `ALLOW` rules in a Security Group. Anything not matched by an explicit allow rule is **implicitly denied**. If you must explicitly block specific malicious IP addresses/CIDRs, use **Network ACLs** or **AWS WAF** instead.
3. **Evaluates ALL Rules Collectively**: Unlike Network ACLs, Security Group rules have **no rule numbers or evaluation order**—AWS evaluates the union of all rules across all Security Groups attached to an ENI before deciding to allow or drop traffic.

### SG-to-SG Referencing (`ALB-SG -> App-SG -> DB-SG`)
Instead of allowing broad IP subnets (e.g., `10.10.1.0/24`), AWS lets a Security Group rule reference another **Security Group ID** as its source or destination:
- `ALB-SG` allows HTTPS (`443`) from CloudFront Prefix List (or authorized ingress) -> outbound `8080` to `App-SG`.
- `App-SG` allows TCP `8080` **only from `ALB-SG`** (zero direct internet/CIDR access!).
- `DB-SG` allows PostgreSQL (`5432`) / MySQL (`3306`) **only from `App-SG`**.
**Why it matters**: Even if an ALB scales its IP nodes dynamically, or ECS Fargate / Auto Scaling launches 50 new private ENIs across multiple AZs, AWS automatically tracks ENI membership in `ALB-SG` and `App-SG` in real time—and prevents compromised instances in the same subnet (but different SG) from reaching the database!

### Competition Compliance Highlights
- **`WSC2024 C2` Automated Security Checks (2.00 Marks!)**:
  1. **No inbound rule allowing SSH (`22`)** in any Security Group (`1.00` mark) -> Use **AWS Systems Manager (SSM) Session Manager** (outbound TCP `443` only, zero open inbound SSH ports!).
  2. **No inbound rule allowing `0.0.0.0/0`** on protected/restricted Security Groups (`1.00` mark) -> Restrict backend tiers with **SG-to-SG referencing** (`ALB-SG -> App-SG -> DB-SG`), and restrict internet-facing ALBs behind CloudFront using the **CloudFront Managed Prefix List** (`com.amazonaws.global.cloudfront.origin-facing`).
- **`District M2 B21` & `State M1 S1-21`**: Use **stateful Security Groups** for fine-grained instance/ENI access and **stateless Network ACLs** for coarse subnet-level boundaries—always inspect **both** layers when diagnosing intermittent connectivity.

### Advantages & Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| **Stateful**: Zero need to open ephemeral return ports (`1024-65535`) | **Allow-only**: Cannot block a specific attacker IP (`DENY` impossible) |
| **Dynamic SG-to-SG Chaining**: Tracks dynamic ALB/ECS/Lambda/ASG IPs automatically | Cross-VPC SG referencing works **within the same Region over VPC Peering only**—does **NOT** work across Transit Gateway or cross-Region peering |
| **Zero Cost & Instant Updates**: Free VPC control-plane feature; up to 5 SGs per ENI (default) | Default limit of **60 inbound + 60 outbound rules per SG** (note: CloudFront prefix list counts as **55 rules**!) |

### When to Use vs. When NOT to Use
- **Use Security Groups when**: Controlling ingress/egress for EC2, ALB, RDS, ElastiCache, Lambda ENIs, ECS tasks, and VPC Interface Endpoints—this is your **primary instance/workload firewall**.
- **Do NOT rely solely on Security Groups when**:
  - Blocking known abusive source IPs -> Add a **Network ACL `DENY`** rule or **AWS WAF IP Set**.
  - Inspecting HTTP payloads (SQLi/XSS, `District M2 B26`) -> Attach **AWS WAF**.
  - Securing **Network Load Balancers (NLB)** without SG support (older NLBs) or **NAT Gateways** (which do not support SGs) -> Filter at the **target SG** and **Subnet NACL**.

---

## 2. Architecture

### ENI Hypervisor Enforcement & Chained Tier Evaluation
Security Group rules are enforced outside the guest operating system by the **AWS Nitro / Hypervisor packet filter** directly attached to each ENI (`eni-xxx`). Even if a compromised EC2 OS disables `iptables` or `ufw`, Nitro drops unauthorized packets before they ever reach the instance kernel.

```mermaid
flowchart LR
    CF["Amazon CloudFront / WAF"] -->|"TCP 443 (Managed Prefix List)"| ALB["ALB ENIs (ALB-SG)"]
    subgraph VPC["Amazon VPC (10.10.0.0/16 - us-east-1)"]
        subgraph PubSub["Public Subnets (AZ-a / AZ-b)"]
            ALB
        end
        subgraph PrivApp["Private App Subnets (AZ-a / AZ-b)"]
            App["App EC2 / ECS Fargate (App-SG)"]
            App2["App Peer Node (Self-Ref App-SG)"]
        end
        subgraph PrivDB["Private DB Subnets (AZ-a / AZ-b)"]
            RDS["RDS PostgreSQL / Aurora (DB-SG)"]
        end
        subgraph PrivVPCE["Interface Endpoints (VPCE-SG)"]
            SSM["SSM / ECR / Logs Endpoints (TCP 443)"]
        end
    end

    ALB -->|"Stateful Allow: TCP 8080 from ALB-SG"| App
    App <-->|"Self-Ref Allow: App-SG -> App-SG"| App2
    App -->|"Stateful Allow: TCP 5432 from App-SG"| RDS
    App -->|"Outbound TCP 443"| SSM
```

### Default vs. Custom Security Group Defaults
- **VPC `default` Security Group**: Allows **all inbound traffic from itself (`self`)** and **all outbound traffic (`0.0.0.0/0`)**. *Never attach the `default` SG to production workloads.*
- **Newly Created Custom Security Group**: Starts with **NO inbound rules** (blocks all incoming traffic) and **one default outbound rule (`All traffic -> 0.0.0.0/0`)**. For high-security environments, revoke the default `0.0.0.0/0` egress rule and explicitly permit only required destination SGs/ports (`5432`, `443`).

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region** | `us-east-1` (`N. Virginia`) — Security Groups are **VPC-scoped** (cannot be attached across VPCs unless peered in same Region for rule referencing) |
| **IAM Permissions** | `LabRole` / `HengHaTeamRole` with `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:AuthorizeSecurityGroupEgress`, `ec2:RevokeSecurityGroup*`, `ec2:ModifyNetworkInterfaceAttribute`, `ec2:DescribeSecurityGroups` |
| **Dependent VPC Resources** | Existing VPC (`$VPC_ID`); optionally look up AWS Managed Prefix List ID for CloudFront (`com.amazonaws.global.cloudfront.origin-facing`) |
| **Quotas (`us-east-1`)** | Default **2,500 SGs per VPC**, **60 inbound + 60 outbound rules per SG**, **5 SGs per ENI** (`(SGs per ENI) × (rules per SG) <= 1,000`) |
| **Local Tooling** | AWS CLI v2 (`aws --version`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Create Chained 3-Tier Security Groups (`ALB-SG -> App-SG -> DB-SG`)
1. Open the AWS Management Console, verify the top-right region is **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** in the top search bar -> under **Security**, click **Security groups** (also accessible from **EC2 -> Network & Security -> Security Groups**).
3. Click **Create security group** to create **`ALB-SG`**:
   - **Security group name**: `prod-alb-sg` (immutable after creation!).
   - **Description**: `Allow HTTPS from CloudFront/Clients to ALB and egress to App-SG` (required, ASCII only).
   - **VPC**: Select your target VPC (`vpc-xxx`).
   - **Inbound rules -> Add rule**:
     - **Type**: `HTTPS` (`TCP`, Port `443`)
     - **Source**: Choose **Custom**, and select the **CloudFront Managed Prefix List** (`pl-...` for `com.amazonaws.global.cloudfront.origin-facing`)—or restricted client CIDR if no CloudFront is used. *(Avoid leaving `0.0.0.0/0` if `WSC2024 C2` restriction applies!)*
     - **Description**: `HTTPS from CloudFront origin-facing IPs`
   - **Outbound rules**: Remove default `All traffic` if enforcing strict egress (you will add `TCP 8080 -> App-SG` right after `App-SG` is created).
   - **Tags**: `Name = prod-alb-sg`, `env = prod`.
   - Click **Create security group**.
4. Create **`App-SG`**:
   - **Security group name**: `prod-app-sg`, **Description**: `Allow TCP 8080 only from prod-alb-sg; no SSH`, **VPC**: same VPC.
   - **Inbound rules -> Add rule**:
     - **Type**: `Custom TCP`, **Port range**: `8080`
     - **Source**: **Custom** -> type `sg-` and select **`prod-alb-sg`** (`sg-...`). *(DO NOT add Port `22` or `0.0.0.0/0`!)*
   - **Outbound rules**: Remove `All traffic` if locking down egress -> add **HTTPS (`443`)** to `0.0.0.0/0` (for NAT/SSM/AWS APIs) or to `VPCE-SG` + S3/DynamoDB Prefix Lists.
   - Click **Create security group**.
5. Create **`DB-SG`**:
   - **Security group name**: `prod-db-sg`, **Description**: `Allow PostgreSQL 5432 strictly from prod-app-sg`, **VPC**: same VPC.
   - **Inbound rules -> Add rule**:
     - **Type**: `PostgreSQL` (`TCP`, Port `5432`)
     - **Source**: **Custom** -> select **`prod-app-sg`** (`sg-...`).
   - **Outbound rules**: Delete the default `All traffic 0.0.0.0/0` outbound rule (databases rarely initiate outbound connections—removing outbound access prevents reverse shells and data exfiltration!).
   - Click **Create security group**.
6. Return to **`prod-alb-sg`** -> **Outbound rules** -> **Edit outbound rules** -> replace `All traffic` with `Custom TCP`, port `8080`, Destination **`prod-app-sg`**, and return to **`prod-app-sg`** to add Outbound `PostgreSQL (5432)` -> **`prod-db-sg`**.

### Part B: Attach Security Groups to Resources
- **EC2**: **EC2 -> Instances -> select instance -> Actions -> Security -> Change security groups** -> select `prod-app-sg` -> **Save**.
- **ALB**: **EC2 -> Load Balancers -> select ALB -> Security tab -> Edit**.
- **RDS**: **RDS -> Databases -> Modify -> Connectivity -> Security group** -> select `prod-db-sg` (remove `default`).

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Look Up CloudFront Managed Prefix List

```bash
export AWS_REGION="us-east-1"

# Look up AWS-managed CloudFront origin-facing Prefix List ID in us-east-1
CF_PREFIX_LIST=$(aws ec2 describe-managed-prefix-lists \
  --filters "Name=prefix-list-name,Values=com.amazonaws.global.cloudfront.origin-facing" \
  --region $AWS_REGION \
  --query 'PrefixLists[0].PrefixListId' \
  --output text)

echo "Captured CF_PREFIX_LIST=$CF_PREFIX_LIST"
```
**What it does**: Dynamically retrieves the region-specific Managed Prefix List ID (`pl-...`) for CloudFront origin-facing IPs so `ALB-SG` never needs `0.0.0.0/0` when behind CloudFront.
**Expected output snippet**:
```text
Captured CF_PREFIX_LIST=pl-3b927c52
```

### 5.2 Create `ALB-SG`, `App-SG`, and `DB-SG`

```bash
ALB_SG=$(aws ec2 create-security-group \
  --group-name prod-alb-sg \
  --description "Allow HTTPS from CloudFront to ALB and egress to App-SG" \
  --vpc-id $VPC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=prod-alb-sg},{Key=env,Value=prod}]' \
  --query 'GroupId' --output text)

APP_SG=$(aws ec2 create-security-group \
  --group-name prod-app-sg \
  --description "Allow TCP 8080 from ALB-SG only; zero SSH" \
  --vpc-id $VPC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=prod-app-sg},{Key=env,Value=prod}]' \
  --query 'GroupId' --output text)

DB_SG=$(aws ec2 create-security-group \
  --group-name prod-db-sg \
  --description "Allow PostgreSQL 5432 from App-SG only" \
  --vpc-id $VPC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=prod-db-sg},{Key=env,Value=prod}]' \
  --query 'GroupId' --output text)

echo "Captured ALB_SG=$ALB_SG | APP_SG=$APP_SG | DB_SG=$DB_SG"
```
**Expected output snippet**:
```text
Captured ALB_SG=sg-01111111111111111 | APP_SG=sg-02222222222222222 | DB_SG=sg-03333333333333333
```

### 5.3 Authorize Strict Chained Rules (Ingress & Egress) & Revoke Default Outbound

```bash
# 1. ALB-SG Inbound: HTTPS 443 strictly from CloudFront Managed Prefix List (no 0.0.0.0/0!)
aws ec2 authorize-security-group-ingress \
  --group-id $ALB_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,PrefixListIds=[{PrefixListId=$CF_PREFIX_LIST,Description='CloudFront Origin Facing'}]" \
  --region $AWS_REGION

# Revoke wide-open default egress on ALB-SG, then allow only port 8080 -> APP_SG
aws ec2 revoke-security-group-egress --group-id $ALB_SG --protocol -1 --cidr 0.0.0.0/0 --region $AWS_REGION
aws ec2 authorize-security-group-egress \
  --group-id $ALB_SG --protocol tcp --port 8080 --source-group $APP_SG --region $AWS_REGION

# 2. APP-SG Inbound: TCP 8080 ONLY from ALB-SG (NO port 22, NO 0.0.0.0/0!)
aws ec2 authorize-security-group-ingress \
  --group-id $APP_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=8080,ToPort=8080,UserIdGroupPairs=[{GroupId=$ALB_SG,Description='Traffic from ALB'}]" \
  --region $AWS_REGION

# Revoke default egress on APP-SG, then allow 5432 -> DB-SG and 443 -> 0.0.0.0/0 (for SSM/AWS APIs)
aws ec2 revoke-security-group-egress --group-id $APP_SG --protocol -1 --cidr 0.0.0.0/0 --region $AWS_REGION
aws ec2 authorize-security-group-egress --group-id $APP_SG --protocol tcp --port 5432 --source-group $DB_SG --region $AWS_REGION
aws ec2 authorize-security-group-egress --group-id $APP_SG --protocol tcp --port 443 --cidr 0.0.0.0/0 --region $AWS_REGION

# 3. DB-SG Inbound: PostgreSQL 5432 ONLY from APP-SG; zero outbound rules!
aws ec2 authorize-security-group-ingress \
  --group-id $DB_SG \
  --ip-permissions "IpProtocol=tcp,FromPort=5432,ToPort=5432,UserIdGroupPairs=[{GroupId=$APP_SG,Description='PostgreSQL from App Tier'}]" \
  --region $AWS_REGION
aws ec2 revoke-security-group-egress --group-id $DB_SG --protocol -1 --cidr 0.0.0.0/0 --region $AWS_REGION
```
**What each parameter means**:
- `PrefixListIds=[{PrefixListId=...}]`: Binds an AWS-managed or custom Prefix List instead of `0.0.0.0/0`.
- `UserIdGroupPairs=[{GroupId=...}]` (or `--source-group`): Enables dynamic **SG-to-SG referencing**.
- `--protocol -1`: Selects "All protocols" (`-1`) when revoking the default outbound `0.0.0.0/0` rule.
**Expected output snippet**: Each `authorize-*` command outputs `"Return": true` and lists the created `SecurityGroupRules` including their unique rule ID (`sgr-...`).

### 5.4 Modify Existing Rule Descriptions / Attach to ENI / Verify / Delete

```bash
# Attach APP_SG to an existing EC2 instance or specific ENI (replaces SG list on the ENI!)
aws ec2 modify-network-interface-attribute \
  --network-interface-id $ENI_ID \
  --groups $APP_SG \
  --region $AWS_REGION

# Inspect all rules across our 3 Security Groups in table format
aws ec2 describe-security-group-rules \
  --filters "Name=group-id,Values=$ALB_SG,$APP_SG,$DB_SG" \
  --region $AWS_REGION \
  --query 'SecurityGroupRules[*].{SG:GroupId,RuleID:SecurityGroupRuleId,Egress:IsEgress,Proto:IpProtocol,From:FromPort,To:ToPort,Cidr:CidrIpv4,RefSG:ReferencedGroupInfo.GroupId,Prefix:PrefixListId}' \
  --output table

# Cleanup (must detach SGs from ALL ENIs/ALBs/RDS and remove cross-SG references first!)
aws ec2 revoke-security-group-egress --group-id $ALB_SG --protocol tcp --port 8080 --source-group $APP_SG --region $AWS_REGION
aws ec2 revoke-security-group-ingress --group-id $APP_SG --protocol tcp --port 8080 --source-group $ALB_SG --region $AWS_REGION
aws ec2 revoke-security-group-egress --group-id $APP_SG --protocol tcp --port 5432 --source-group $DB_SG --region $AWS_REGION
aws ec2 revoke-security-group-ingress --group-id $DB_SG --protocol tcp --port 5432 --source-group $APP_SG --region $AWS_REGION
aws ec2 delete-security-group --group-id $DB_SG --region $AWS_REGION
aws ec2 delete-security-group --group-id $APP_SG --region $AWS_REGION
aws ec2 delete-security-group --group-id $ALB_SG --region $AWS_REGION
```
**Important Cleanup Note**: If `ALB-SG` or `App-SG` is still referenced inside another SG's rule OR still attached to a running/stopped ENI/RDS/Lambda, `delete-security-group` fails with `DependencyViolation`. Break cross-SG rule references first!

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Security Groups are **VPC control-plane policy objects** managed continuously by AWS Nitro/Hyperplane. They have **no Start, Stop, Enable, Disable, or Restart operations**.

| Lifecycle Stage | Operational Behavior | CLI / Console Action |
|---|---|---|
| **Creation** | Immediately active; starts with **0 inbound rules** (deny all inbound) and **1 default outbound `0.0.0.0/0` allow rule**. | `create-security-group` |
| **Rule Modification** | Rules (`authorize-*` / `revoke-*` / `modify-security-group-rules`) propagate globally across ENIs within seconds. *(Note: existing established connections may persist until closed or rules explicitly change state tracking.)* | `authorize-security-group-*`, `revoke-security-group-*` |
| **Association / Detachment** | Attached to ENIs at launch or dynamically via `modify-network-interface-attribute` / `modify-instance-attribute`. An SG stays attached even when an EC2 instance is **stopped**. | `modify-network-interface-attribute` |
| **Deletion** | Succeeds only when **zero ENIs** use the SG AND **zero other SGs reference** it (and you cannot delete a VPC's built-in `default` SG). | `delete-security-group` |

---

## 7. Service-to-Service Integration

### Integration 1: CloudFront -> WAF -> ALB -> Private ECS Fargate / EC2 -> Private RDS (`WSC2024 Day 2` Pattern)
- **Source -> Destination**: Users -> CloudFront (Edge + WAF) -> Public ALB (`ALB-SG`) -> Private ECS Fargate / EC2 (`App-SG`) -> Private Aurora/RDS (`DB-SG`).
- **Purpose**: End-to-end zero-SSH, zero-`0.0.0.0/0` backend isolation satisfying `WSC2024 C2` automated security checks.
- **Prerequisites**: ALB in Public Subnets, ECS/EC2 and RDS in Private Subnets, CloudFront Origin Custom Header (`X-Origin-Verify`) + `ALB-SG` restricted to CloudFront Managed Prefix List.
- **Network Connectivity & Ports**: CloudFront -> `ALB-SG` (`443`) -> `App-SG` (`8080`) -> `DB-SG` (`5432` or `3306`).
- **Testing & Troubleshooting**: Verify direct request to ALB DNS fails (`timeout` from non-CloudFront IP) while CloudFront URL returns `200 OK`; verify RDS fails from anywhere except `App-SG`.

### Integration 2: Private Compute -> VPC Interface Endpoints (`VPCE-SG`) + SSM Session Manager (Zero-SSH Pattern)
- **Source -> Destination**: Private EC2 / ECS (`App-SG`) -> VPC Interface Endpoints (`ssm`, `ssmmessages`, `ec2messages`, `ecr.api`, `ecr.dkr`, `logs`) attached to **`VPCE-SG`**.
- **Purpose**: Replaces insecure inbound SSH (`22`) with IAM-authenticated **SSM Session Manager** over private AWS backbone (`443`) and pulls ECR images privately.
- **Security Group Config**:
  - `App-SG`: **ZERO inbound SSH (`22`) rules!** Outbound TCP `443` to `VPCE-SG` (or VPC CIDR).
  - `VPCE-SG`: Inbound TCP `443` from `App-SG` (or VPC CIDR `10.10.0.0/16`).
- **IAM Prerequisite**: EC2 Instance Profile attaches `AmazonSSMManagedInstanceCore`.

### Integration 3: Cross-VPC Security Group Referencing (Intra-Region VPC Peering Only)
- **Source -> Destination**: `VPC-A` (`sg-aaa`, e.g., `Data-Ingestion-VPC`) -> VPC Peering (`pcx-xxx`) -> `VPC-B` (`sg-bbb`, e.g., `Data-Processing-VPC`).
- **Purpose**: Lets `Data-Processing-VPC` allow traffic strictly from `sg-aaa` in `Data-Ingestion-VPC` without exposing full CIDRs (`WSC2024 Day 1`).
- **Constraint**: Works **ONLY** for VPC Peering in the **same Region**. Over **AWS Transit Gateway** (`WSC2024 Day 3 Challenge 4/5`) or cross-Region peering, SG referencing fails—you must use **subnet/VPC CIDRs** or **Customer-Managed Prefix Lists** instead!

```mermaid
flowchart LR
    Internet["Internet Users"] -->|"HTTPS 443"| CF["Amazon CloudFront + AWS WAF"]
    CF -->|"443 (Prefix List pl-3b927c52)"| ALBSG["ALB-SG (Public Subnets)"]
    ALBSG -->|"8080 (SG-to-SG Ref)"| APPSG["App-SG (Private App Subnets - Zero SSH 22)"]
    APPSG -->|"5432 (SG-to-SG Ref)"| DBSG["DB-SG (Private DB Subnets - Zero Egress)"]
    APPSG -->|"443 Outbound"| VPCESG["VPCE-SG (SSM / ECR / Logs Interface Endpoints)"]
    Admin["Engineer (IAM Auth)"] -->|"SSM Session Manager (No Port 22)"| VPCESG
```

---

## 8. Security and Encryption

### Security Boundaries & Controls
- **Encryption in Transit**: Security Groups operate at L3/L4 and do **not** encrypt payloads or inspect TLS. Opening port `443` rather than `80` enforces HTTPS-only connectivity at the port level, while TLS termination and certificates are managed by CloudFront, ALB (ACM), or RDS (`rds.force_ssl=1`).
- **IAM Controls over SG Changes**: Restrict `ec2:AuthorizeSecurityGroupIngress` and `ec2:AuthorizeSecurityGroupEgress` using IAM conditions or Service Control Policies (SCPs) to block opening `0.0.0.0/0` on management ports (`22`, `3389`).
- **Never Open `0.0.0.0/0` to Troubleshoot**: During timed exams or production incidents, never open `All Traffic 0.0.0.0/0` or `SSH 22` as a "temporary test"—in competitions like `WSC2024`, forgetting to revert it costs automatic `C2` marks, and automated scanners exploit exposed ports within seconds!

### Security Checklist
- **[Mandatory]** Ensure **zero Security Groups** permit inbound **SSH (`22`)** or **RDP (`3389`)** from `0.0.0.0/0` (prefer zero port `22` rules anywhere; use SSM Session Manager!).
- **[Mandatory]** Use **SG-to-SG referencing** (`ALB-SG -> App-SG -> DB-SG`) for all internal application and database tiers; never open `3306`, `5432`, `6379`, or `1433` to `0.0.0.0/0` or entire VPC CIDRs unless traversing TGW.
- **[Mandatory]** Remove unused rules on the VPC `default` Security Group and never attach the `default` SG to workloads.
- **[Recommended]** Restrict outbound (egress) rules on database (`DB-SG`) and backend application SGs rather than leaving `All traffic 0.0.0.0/0`.
- **[Recommended]** Put **ALB behind CloudFront** and restrict `ALB-SG` inbound TCP `443` to `com.amazonaws.global.cloudfront.origin-facing` (`pl-3b927c52` in `us-east-1`).
- **[Optional]** Enable **AWS Config** rules `incoming-ssh-disabled`, `restricted-common-ports`, and `vpc-default-security-group-closed` for continuous drift detection.
- **[Competition-Specific]** Verify compliance with **`WSC2024 C2`**: zero inbound port `22` rules and zero `0.0.0.0/0` inbound rules on protected resources (`2.00` marks).

---

## 9. Monitoring

### Auditing, Drift Detection, and Traffic Logs
Security Groups do not emit standalone CloudWatch metrics; instead, AWS monitors SG behavior via **VPC Flow Logs**, **AWS CloudTrail**, **AWS Config**, and **Amazon GuardDuty**:

1. **VPC Flow Logs**: Every packet dropped by a Security Group appears as **`REJECT`** in Flow Logs (`action="REJECT"`). Crucial insight: **Because SGs are stateful**, if Flow Logs show inbound `ACCEPT` on port `8080` yet outbound response shows `REJECT`, the drop is caused by a **Network ACL**, NOT the Security Group!
2. **AWS CloudTrail**: Logs every rule modification (`AuthorizeSecurityGroupIngress`, `RevokeSecurityGroupIngress`, `CreateSecurityGroup`, `ModifyNetworkInterfaceAttribute`). Create an **EventBridge Rule** or **CloudWatch Metric Filter** on CloudTrail logs to alert via SNS whenever `0.0.0.0/0` or port `22` is authorized!
3. **AWS Config**: Managed rules (`restricted-ssh`, `vpc-sg-open-only-to-authorized-ports`, `ec2-security-group-attached-to-eni`).
4. **Amazon GuardDuty**: Detects port scanning (`Recon:EC2/PortProbeUnprotectedPort`) and anomalous outbound connections even when SG rules allow traffic.

```bash
# Audit CloudTrail for recent Security Group rule modifications in us-east-1
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --max-results 10 \
  --region us-east-1
```

---

## 10. Verification

### Console Checks
1. **VPC -> Security groups**: Inspect **Inbound rules** and **Outbound rules** tabs for `prod-alb-sg`, `prod-app-sg`, and `prod-db-sg`. Confirm **Source** shows `sg-...` or `pl-...`, never `0.0.0.0/0` on `App-SG`/`DB-SG` and zero port `22`.
2. **EC2 -> Instances -> Security tab**: Confirm attached SG matches `prod-app-sg` and NOT `default`.

### CLI Audit & Connectivity Verification

```bash
# 1. Automated WSC2024 C2 Audit: Check for ANY SG allowing inbound SSH (Port 22)
aws ec2 describe-security-groups \
  --filters "Name=ip-permission.from-port,Values=22" \
  --region us-east-1 \
  --query 'SecurityGroups[*].{GroupId:GroupId,Name:GroupName,VpcId:VpcId}' --output table

# 2. Automated WSC2024 C2 Audit: Check for ANY SG allowing inbound 0.0.0.0/0
aws ec2 describe-security-groups \
  --filters "Name=ip-permission.cidr,Values=0.0.0.0/0" \
  --region us-east-1 \
  --query 'SecurityGroups[*].{GroupId:GroupId,Name:GroupName,Ports:IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]].FromPort}' --output table

# 3. Run AWS VPC Reachability Analyzer between ALB ENI and App EC2 ENI on TCP 8080
PATH_ID=$(aws ec2 create-network-insights-path \
  --source $ALB_ENI_ID --destination $APP_ENI_ID \
  --protocol tcp --destination-port 8080 --region us-east-1 \
  --query 'NetworkInsightsPath.NetworkInsightsPathId' --output text)
aws ec2 start-network-insights-analysis --network-insights-path-id $PATH_ID --region us-east-1
```
**Expected Output**:
- Query 1 (`port 22`) returns **empty** (`[]`).
- Query 2 (`0.0.0.0/0`) returns **empty** (or strictly authorized public ingress if explicitly required without CloudFront).
- Reachability Analyzer returns `"NetworkPathFound": true` (failure indicator: `"NetworkPathFound": false` with exact blocking `SecurityGroupRuleId` explanation!).

---

## 11. Troubleshooting

### Case 1: ALB Health Checks Fail (`502 Bad Gateway` / `Target.Timeout`) Against Private EC2/ECS
- **Symptom**: ALB Target Group shows all targets `Unhealthy (Request timed out)`.
- **Diagnosis**: Verify `App-SG` inbound rules and `ALB-SG` outbound rules on the target health check port (`8080`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$ALB_SG,$APP_SG" --region us-east-1 --output table
```
- **Root Cause**: Either `App-SG` expects the ALB Subnet CIDR or forgot to reference `$ALB_SG` on port `8080`, OR someone restricted `ALB-SG` outbound rules and forgot to allow outbound TCP `8080` to `$APP_SG`.
- **Fix**: Add Inbound TCP `8080` from `$ALB_SG` on `App-SG`, and ensure `ALB-SG` allows Outbound TCP `8080` to `$APP_SG`.
- **Verification**: Target Group health status transitions from `initial` to `healthy` within 30–60 seconds.

### Case 2: Cross-VPC Traffic Fails Over Transit Gateway Despite SG-to-SG Reference
- **Symptom**: `App-SG` in `VPC-B` references `sg-aaa` in `VPC-A` connected via **AWS Transit Gateway**, yet packets time out (`REJECT` in Flow Logs).
- **Diagnosis**: Inspect how `VPC-A` and `VPC-B` are interconnected (`describe-transit-gateway-vpc-attachments` vs `describe-vpc-peering-connections`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$APP_SG" --region us-east-1
```
- **Root Cause**: Cross-VPC SG referencing is **only supported over intra-Region VPC Peering**—it does **NOT** resolve across AWS Transit Gateway!
- **Fix**: Replace the cross-VPC SG reference with the explicit source subnet/VPC CIDR (e.g., `10.1.0.0/16`) or a shared Customer-Managed Prefix List.
- **Verification**: Re-test `nc -zv <TARGET_IP> <PORT>` via SSM Session Manager -> `Connection succeeded!`.

### Case 3: `RulesPerSecurityGroupLimitExceeded` When Adding CloudFront Prefix List
- **Symptom**: `authorize-security-group-ingress` with `pl-3b927c52` fails with `RulesPerSecurityGroupLimitExceeded`.
- **Diagnosis**: Count total rules currently inside `ALB-SG`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$ALB_SG" --region us-east-1 --query 'length(SecurityGroupRules)'
```
- **Root Cause**: `com.amazonaws.global.cloudfront.origin-facing` carries a weight of **55 rules** toward the default **60-rule** SG limit. If `ALB-SG` already had 6+ inbound rules, adding the prefix list exceeds 60!
- **Fix**: Place the CloudFront prefix list in its own clean Security Group (`prod-alb-cf-sg`, <= 5 other rules) and attach multiple SGs (up to 5 per ENI) to the ALB, OR request a rule quota increase.
- **Verification**: `authorize-security-group-ingress` returns `"Return": true`.

### Case 4: `DependencyViolation` Deleting an Unused Security Group
- **Symptom**: `aws ec2 delete-security-group` throws `DependencyViolation: resource sg-xxx has a dependent object`.
- **Diagnosis**: Check which ENIs (including hidden requester-managed ENIs for Lambda, RDS, NAT, or terminated-pending ECS tasks) or sibling Security Groups still reference `$SG_ID`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-interfaces --filters "Name=group-id,Values=$SG_ID" --region us-east-1 --query 'NetworkInterfaces[*].{ENI:NetworkInterfaceId,Desc:Description,Status:Status}'
aws ec2 describe-security-groups --filters "Name=ip-permission.group-id,Values=$SG_ID" --region us-east-1 --query 'SecurityGroups[*].GroupId'
```
- **Root Cause**: Another SG's inbound/outbound rule still references `$SG_ID`, or a Lambda ENI / RDS instance / stopped EC2 instance is still bound to it.
- **Fix**: Revoke all cross-SG rules referencing `$SG_ID` first, detach `$SG_ID` from ENIs/RDS/ALBs (or wait for Lambda ENIs to clean up after updating Lambda VPC config), then delete.
- **Verification**: `delete-security-group` exits `0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions
- **Amazon VPC Security Groups**: **`$0.00`** (completely free AWS VPC control-plane feature—no hourly, per-rule, or per-GB processing fee!).
- **Related Optional Tooling**: VPC Reachability Analyzer costs `$0.10` per analysis; VPC Flow Logs incur CloudWatch/S3 storage charges.

### Dependency-Ordered Cleanup

```bash
# 1. Detach custom SGs from ENIs/EC2 (assign temporary/default SG before deleting)
# 2. Revoke all cross-SG references between ALB_SG, APP_SG, and DB_SG
aws ec2 revoke-security-group-egress --group-id $ALB_SG --protocol tcp --port 8080 --source-group $APP_SG --region us-east-1
aws ec2 revoke-security-group-ingress --group-id $APP_SG --protocol tcp --port 8080 --source-group $ALB_SG --region us-east-1
aws ec2 revoke-security-group-egress --group-id $APP_SG --protocol tcp --port 5432 --source-group $DB_SG --region us-east-1
aws ec2 revoke-security-group-ingress --group-id $DB_SG --protocol tcp --port 5432 --source-group $APP_SG --region us-east-1

# 3. Delete Security Groups
aws ec2 delete-security-group --group-id $DB_SG --region us-east-1
aws ec2 delete-security-group --group-id $APP_SG --region us-east-1
aws ec2 delete-security-group --group-id $ALB_SG --region us-east-1
```

---

## 13. Competition Quick Notes

- **Region Check**: Always verify **`us-east-1`**.
- **Zero-Mark Elimination Alert (`WSC2024 C2`, 2.00 Marks)**: Before submitting ANY Day 1/2/3 architecture, run the two 1-liner audits below to guarantee **zero inbound SSH (`22`)** and **zero unauthorized `0.0.0.0/0` inbound rules** across all Security Groups!
- **Layered Defense (`District M2 B21` / `State M1 S1-21`)**: Stateful SGs enforce instance/ENI access (`ALB-SG -> App-SG -> DB-SG`); stateless NACLs enforce coarse subnet boundaries. Never delete SGs and rely solely on NACLs, and never open `0.0.0.0/0` to "fix" intermittent connectivity—always inspect both SGs and NACLs!
- **Rapid 10-Second Audit One-Liners**:
```bash
# Find ANY Security Group exposing Port 22 or 0.0.0.0/0
aws ec2 describe-security-groups --region us-east-1 --filters "Name=ip-permission.from-port,Values=22" --query "SecurityGroups[*].[GroupId,GroupName]" --output table
aws ec2 describe-security-groups --region us-east-1 --filters "Name=ip-permission.cidr,Values=0.0.0.0/0" --query "SecurityGroups[*].[GroupId,GroupName]" --output table
```

---

## 14. Official References

- [Amazon VPC Security Groups Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Control Traffic to Your AWS Resources Using Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [AWS-Managed Prefix Lists (CloudFront Origin-Facing)](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-aws-managed-prefix-lists.html)
- [AWS CLI v2 `create-security-group` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-security-group.html)
- [AWS Config Managed Rules for Security Groups (`restricted-ssh`)](https://docs.aws.amazon.com/config/latest/developerguide/restricted-ssh.html)
