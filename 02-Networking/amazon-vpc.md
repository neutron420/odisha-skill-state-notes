# Amazon Virtual Private Cloud (Amazon VPC)

## 1. Introduction

**Amazon Virtual Private Cloud (Amazon VPC)** is a logically isolated, software-defined virtual network provisioned within an AWS Region where you launch and interconnect AWS compute, storage, container, and database resources with complete control over IP addressing, routing, security boundaries, and network inspection. Under the hood, Amazon VPC runs on AWS's distributed Nitro/Hyperplane software-defined networking (SDN) substrate rather than traditional physical routers, allowing virtual networks to span multiple **Availability Zones (AZs)** within a single Region with deterministic, line-rate isolation.

### Purpose and Real-World Examples
- **Multi-tier Web Applications**: Hosting an internet-facing Application Load Balancer (ALB) in public subnets, containerized microservices (ECS/EKS) or EC2 instances in private application subnets, and Amazon RDS/Aurora databases in isolated private data subnets across two or more Availability Zones.
- **Enterprise Hybrid & Multi-VPC Networks**: Separating workloads by environment or pipeline stage (for example, production, shared-services egress, ingestion, and processing VPCs) and interconnecting them privately via VPC Peering or AWS Transit Gateway.
- **Zero-Internet Serverless & Data Processing**: Binding AWS Lambda functions, AWS Glue jobs, or Amazon ECS tasks inside a VPC so they access private RDS databases, Amazon S3, and DynamoDB over private AWS backbone endpoints without traversing the public internet.

### Competition & General Use Cases
- **WorldSkills 2024 TP53 Day 1 (UnicornTech Batch Anomaly Pipeline)**: Strictly enforces three pre-existing VPCs with exact `Name` tags — `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC`. Competitors must **not** create new VPCs and must **not** modify existing Internet Gateways; they must bind the single ingestion Lambda to `Data-Ingestion-VPC`, run `DataProcessingAPP` in `Data-Processing-VPC`, run `DataExtractionAPP` in `Data-Extraction-VPC`, and establish VPC Peering (`B1`: 1.00 mark) plus VPC Flow Logs (`D1`: 1.00 mark).
- **WorldSkills 2024 TP53 Day 2 (`WSC2024 B2`)**: Criterion `B2` (`Operational Excellence - Day 2`) explicitly verifies `"Does VPC has tag"` (`0.50` marks), alongside VPC Flow Logs (`D2`: 1.00 mark), and S3/DynamoDB/ECR VPC Endpoints (`B2`: 1.50 marks combined).
- **WorldSkills 2024 TP53 Day 3 (Challenges 4, 5, 8, 9)**: Upgrading VPC Peering to Transit Gateway, rebuilding disrupted 5-VPC networks, cross-VPC EFS mounting for ECS, and centralized egress inspection with AWS Network Firewall.
- **IndiaSkills 2025 District & State Level (`A27`, `B05`, `B11`, `S1-05`, `S1-11`)**: Non-overlapping CIDR planning across peered VPCs, private subnet patch egress through NAT Gateways, and layered SG + NACL boundaries.

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Constraints |
|---|---|---|
| **Isolation & Security** | Complete tenant-level virtual network isolation; stateful ENI Security Groups, stateless subnet NACLs, Flow Logs, and PrivateLink | Misconfigured route tables, NACLs, or missing VPC endpoints can silently break AWS API access for VPC-bound compute |
| **Multi-AZ Resilience** | One VPC automatically spans all Availability Zones in an AWS Region | A VPC itself cannot span multiple Regions (cross-region requires VPC Peering, TGW Inter-Region Peering, VPN, or PrivateLink) |
| **Cost Control** | Creating a VPC, subnets, route tables, and IGW is free (`$0/hr`) | Supporting data-plane components (NAT Gateways, Interface VPC Endpoints, Transit Gateways, Flow Logs ingestion) incur hourly and per-GB charges |
| **DNS & Service Discovery** | Integrated Route 53 Resolver (`.2`), Private Hosted Zones, and PrivateLink DNS overrides | Creating a VPC via AWS CLI leaves `enableDnsHostnames=false` by default, breaking PrivateLink private DNS and EFS/RDS hostname resolution if forgotten |

### When to Use vs. When NOT to Use
- **Use a Custom Amazon VPC when**: Deploying any production or competition workload (EC2, RDS, ALB/NLB, ECS, EKS, VPC-attached Lambda, ElastiCache, EFS, Redshift) requiring tiered network isolation, predictable non-overlapping CIDRs, private connectivity, or compliance controls.
- **Do NOT use (or rely on) the Default VPC for production**: Every AWS account comes with a Default VPC (`172.31.0.0/16`) where all default subnets are public with auto-assign public IP enabled and permissive rules — never deploy sensitive databases or production tiers into the Default VPC.
- **Do NOT create extra VPCs when**: Competition rules forbid new VPCs (WSC2024 Day 1), or when simpler multi-tier subnet segmentation inside a single VPC solves isolation cleanly without cross-VPC data transfer charges (`$0.01/GB` per direction across peering/TGW) and operational overhead.

---

## 2. Architecture

### Internal Workings & Core Components
An Amazon VPC is a **regional logical container** built on AWS's Virtualization SDN fabric (AWS Nitro System and Hyperplane):
1. **IPv4 / IPv6 CIDR Blocks**: Up to **5 IPv4 CIDR blocks** by default (1 primary + up to 4 secondary, adjustable up to 50) sized between `/16` and `/28`, plus optional AWS-provided or BYOIP `/56` IPv6 CIDR blocks.
2. **Implicit VPC Router**: Every VPC automatically contains a highly available virtual router operating at `<Subnet_Base> + 1` (e.g., `10.10.1.1`) for every subnet. It evaluates subnet **Route Tables** using Longest Prefix Match (LPM) and includes an unmodifiable `local` route covering the VPC CIDR(s).
3. **AmazonProvidedDNS (Route 53 Resolver)**: Available at `<VPC_Primary_CIDR_Base> + 2` (e.g., `10.10.0.2` and `169.254.169.253`). Its behavior is governed by two critical VPC attributes:
   - **`enableDnsSupport`** (Console: *DNS resolution*): Controls whether the Amazon DNS server at `.2` answers queries for your VPC. Defaults to `true` in both Console and CLI. If `false`, Private Hosted Zones, PrivateLink Private DNS, and public DNS resolution via `.2` all fail.
   - **`enableDnsHostnames`** (Console: *DNS hostnames*): Controls whether EC2 instances with public IPs receive public DNS hostnames (`ec2-x-x-x-x.compute-1.amazonaws.com`) and is **mandatory (`true`)** for Interface VPC Endpoint Private DNS names (`ssm.us-east-1.amazonaws.com` resolving to a private IP) and EFS/RDS DNS integrations. **CRITICAL**: AWS CLI `create-vpc` sets `enableDnsHostnames` to **`false` by default**!
4. **Subnets (AZ-Scoped)**: Partition the VPC CIDR into AZ-specific segments (`Public`, `Private App`, `Private DB`).
5. **Perimeter & Routing Attachments**: Internet Gateway (`igw-*`), NAT Gateways (`nat-*`), Egress-Only IGW (`eigw-*`), VPC Endpoints (`vpce-*`), VPC Peering (`pcx-*`), Transit Gateway attachments (`tgw-attach-*`), and Virtual Private Gateways (`vgw-*`).
6. **DHCP Options Set**: Assigns domain name, DNS server (`AmazonProvidedDNS` or custom AD/on-prem DNS), and NTP settings to ENIs inside the VPC.

### Amazon VPC Internal Architecture & Traffic Flow

```mermaid
flowchart TD
    Region["AWS Region (us-east-1)"]
    VPC["Amazon VPC (10.10.0.0/16) | Tags + Flow Logs"]
    DNS["AmazonProvidedDNS (10.10.0.2) | enableDnsSupport + enableDnsHostnames"]
    Router["Implicit VPC Router (.1 per Subnet) | LPM + local Route"]

    Region --- VPC
    VPC --- DNS
    VPC --- Router

    subgraph AZA["Availability Zone us-east-1a"]
        PubA["Public Subnet (10.10.1.0/24) | ALB + NAT GW"]
        AppA["Private App Subnet (10.10.11.0/24) | EC2 / ECS / Lambda"]
        DBA["Private DB Subnet (10.10.21.0/24) | RDS Primary"]
    end

    subgraph AZB["Availability Zone us-east-1b"]
        PubB["Public Subnet (10.10.2.0/24) | ALB"]
        AppB["Private App Subnet (10.10.12.0/24) | EC2 / ECS / Lambda"]
        DBB["Private DB Subnet (10.10.22.0/24) | RDS Standby"]
    end

    IGW["Internet Gateway (igw-xxx)"]
    S3EP["S3 / DynamoDB Gateway Endpoint (vpce-xxx)"]
    Peer["VPC Peering (pcx-xxx) / TGW Attachment"]

    IGW <-->|"0.0.0.0/0 Public Ingress/Egress"| Router
    Router <-->|"Public RT"| PubA
    Router <-->|"Public RT"| PubB
    Router <-->|"Private App RT (0.0.0.0/0 -> NAT)"| AppA
    Router <-->|"Private App RT (0.0.0.0/0 -> NAT)"| AppB
    Router <-->|"Private DB RT (local only)"| DBA
    Router <-->|"Private DB RT (local only)"| DBB
    Router <-->|"Prefix List Route"| S3EP
    Router <-->|"Non-Overlapping Peer CIDR"| Peer
```

---

## 3. Prerequisites

- **AWS Account & IAM Role**:
  - Practice/IndiaSkills labs: `LabRole` (verify permissions before making IAM role modifications; State Module 2 forbids IAM edits beyond `LabRole`).
  - WorldSkills TP53: `HengHaTeamRole` (or preconfigured `game-*` roles on Day 1).
- **Target Region**: `us-east-1` (`N. Virginia`). Always verify Console region selector and CLI `--region us-east-1`.
- **Required IAM Permissions** (minimum required to build and inspect VPCs):
  - `ec2:CreateVpc`, `ec2:DescribeVpcs`, `ec2:ModifyVpcAttribute`, `ec2:DeleteVpc`, `ec2:CreateTags`, `ec2:AssociateVpcCidrBlock`
  - Supporting resource permissions: `ec2:CreateSubnet`, `ec2:CreateRouteTable`, `ec2:CreateInternetGateway`, `ec2:AttachInternetGateway`, `ec2:CreateFlowLogs`
  - Flow Logs IAM role assumption/delivery: `iam:PassRole` (for CloudWatch Logs delivery) or `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`
- **Planning Dependencies**:
  - Non-overlapping CIDR range verified against existing VPCs, peered accounts, Transit Gateway tables, and on-premises networks (see [CIDR and Subnetting](./cidr-and-subnetting.md)).
  - Naming and tagging taxonomy (`Name`, `env`, `owner`).
  - **WSC2024 Day 1 Guardrail**: Inspect existing VPCs **before** creating anything — on Day 1, `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` already exist and creating a new VPC is strictly prohibited.
- **Local CLI Tools**: AWS CLI v2 (`aws --version >= 2.15`), `jq` (optional JSON helper), `curl` / `dig` / `nc` for DNS and connectivity validation.

---

## 4. AWS Console: Complete Implementation

> Follow these exact Console steps to create a production-grade VPC in `us-east-1` with DNS resolution, DNS hostnames, tagging, and Flow Logs enabled. *(Skip creation and proceed directly to verification/attributes/tagging if working inside pre-existing WSC2024 Day 1 VPCs!)*

1. **Confirm Region**: In the top-right AWS Console navigation bar, verify the Region is set to **US East (N. Virginia) `us-east-1`**.
2. **Open VPC Console**: In the top AWS Console search bar, type `VPC` and select **VPC** (Isolated Cloud Resources).
3. **Inspect Existing VPCs First** (Critical Competition Habit):
   - In the left navigation pane, click **Your VPCs**.
   - Check if pre-built competition VPCs already exist (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`) and inspect their CIDR blocks and `Name` tags.
4. **Create a Custom VPC (`VPC only` path for full granular control)**:
   - Click the orange **Create VPC** button.
   - **Resources to create**: Select **VPC only** *(select "VPC and more" only if you want AWS to auto-generate standard subnets/IGW/NAT in one wizard, though "VPC only" gives deterministic naming and CIDR control)*.
   - **Name tag**: Enter e.g. `prod-core-vpc` — *Why*: Sets the mandatory `Name` tag required for console visibility and satisfies `WSC2024 B2` VPC tagging checks.
   - **IPv4 CIDR block**: Select **IPv4 CIDR manual input** and enter `10.10.0.0/16` — *Why*: Provides 65,536 private RFC 1918 addresses without overlapping the Default VPC (`172.31.0.0/16`) or peer VPCs (`10.20.0.0/16`).
   - **IPv6 CIDR block**: Choose **No IPv6 CIDR block** unless dual-stack IPv6 is required (otherwise choose **Amazon-provided IPv6 CIDR block** for a `/56` prefix).
   - **Tenancy**: Select **Default** — *Why*: Dedicated tenancy incurs `$2/hr` regional fee plus higher per-instance dedicated hardware costs unless regulatory rules mandate single-tenant physical hardware.
   - **Tags**: Verify `Name = prod-core-vpc` is listed; click **Add new tag** to add `env = production` and `owner = cloud-team`.
   - Click **Create VPC**.
5. **Enable `enableDnsSupport` and `enableDnsHostnames` (CRITICAL)**:
   - On the newly created VPC summary page (or under **Your VPCs** -> select VPC -> **Actions** -> **Edit VPC settings**):
   - Under **DNS settings**, verify **Enable DNS resolution** (`enableDnsSupport`) is checked.
   - Check **Enable DNS hostnames** (`enableDnsHostnames`) — *Why*: **Unchecked by default** on "VPC only"! Required so EC2 instances get DNS names and Interface VPC Endpoints (ECR, SSM, Logs, Secrets Manager) plus EFS/RDS private DNS names resolve inside the VPC.
   - Click **Save**.
6. **Enable VPC Flow Logs** (Required for WSC2024 `D1`/`D2` reliability marks):
   - Select your VPC -> click the **Flow logs** tab -> click **Create flow log**.
   - **Name**: `prod-core-vpc-flowlogs`
   - **Filter**: Select **All** (`ACCEPT` + `REJECT`) — *Why*: Capturing both accepted and rejected traffic allows troubleshooting Security Group/NACL drops AND verifying expected traffic paths.
   - **Maximum aggregation interval**: `1 minute` (faster diagnostics) or `10 minutes` (lower log volume).
   - **Destination**: Choose **Send to CloudWatch Logs** (for real-time Logs Insights queries) or **Send to an Amazon S3 bucket** (for lower long-term cost).
   - Select/create the target Log Group (`/aws/vpc/flowlogs/prod-core-vpc`) and IAM Role (with `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`), then click **Create flow log**.
7. **Verify**: On **Your VPCs**, confirm **State** is `Available`, **DNS resolution** is `Enabled`, **DNS hostnames** is `Enabled`, **Tags** show all required keys, and **Flow logs** show `Active`.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Configure Region and Verify Identity
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION
```
- **What it does**: Confirms which IAM principal (`LabRole` / `HengHaTeamRole`) and AWS account you are operating in before making changes.
- **Expected output**:
```json
{
    "UserId": "AROAEXAMPLEID:session-name",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/HengHaTeamRole/session-name"
}
```
*(Illustrative synthetic account ID `123456789012` shown above.)*

### Step 1: Inventory Existing VPCs (Mandatory First Check)
```bash
aws ec2 describe-vpcs \
  --region $AWS_REGION \
  --query "Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,IsDefault:IsDefault,Name:Tags[?Key=='Name']|[0].Value,Tags:Tags}" \
  --output table
```
- **What it does**: Lists every VPC in `us-east-1` with its ID, primary CIDR, default status, `Name` tag, and all tags.
- **Parameters**: `--query` uses JMESPath to prevent wall-of-JSON; `--output table` produces scannable columns.
- **Competition check**: On WSC2024 Day 1, confirm `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` exist and capture their `$VPC_ID`s rather than creating new ones!

### Step 2: Create a Custom VPC with Mandatory Tags
```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.10.0.0/16 \
  --instance-tenancy default \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=prod-core-vpc},{Key=env,Value=competition},{Key=owner,Value=team}]' \
  --region $AWS_REGION \
  --query 'Vpc.VpcId' \
  --output text)

echo "Created VPC_ID=$VPC_ID"
```
- **What it does**: Creates a new VPC with CIDR `10.10.0.0/16`, default shared tenancy, and atomic tags (`Name`, `env`, `owner`) at creation time.
- **Parameters**:
  - `--cidr-block 10.10.0.0/16`: Primary IPv4 address block (`/16` = 65,536 IPs).
  - `--instance-tenancy default`: Standard multi-tenant EC2 hardware (avoids `$2/hr` Dedicated VPC fee).
  - `--tag-specifications`: Tags the VPC atomically (critical for `WSC2024 B2` VPC tagging mark).
- **Captured variable**: `$VPC_ID` (e.g., `vpc-0abc1234def567890`).
- **Expected output**: `Created VPC_ID=vpc-0abc1234def567890`

### Step 3: Enable DNS Support and DNS Hostnames
```bash
aws ec2 modify-vpc-attribute \
  --vpc-id "$VPC_ID" \
  --enable-dns-support '{"Value":true}' \
  --region $AWS_REGION

aws ec2 modify-vpc-attribute \
  --vpc-id "$VPC_ID" \
  --enable-dns-hostnames '{"Value":true}' \
  --region $AWS_REGION
```
- **What it does**: Explicitly turns on both `enableDnsSupport` and `enableDnsHostnames`. Note AWS API constraint: you can only modify ONE VPC attribute per `modify-vpc-attribute` call!
- **Parameters**:
  - `--enable-dns-support '{"Value":true}'`: Enables AmazonProvidedDNS at `.2`.
  - `--enable-dns-hostnames '{"Value":true}'`: Overrides CLI default (`false`) so PrivateLink Private DNS, EFS, RDS, and EC2 DNS hostnames resolve.
- **Expected output**: Exit code `0` (empty stdout on success).

### Step 4: Verify VPC Attributes
```bash
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsSupport --region $AWS_REGION
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsHostnames --region $AWS_REGION
```
- **What it does**: Queries the exact boolean state of both DNS attributes.
- **Expected output**:
```json
{
    "EnableDnsSupport": {
        "Value": true
    },
    "VpcId": "vpc-0abc1234def567890"
}
{
    "EnableDnsHostnames": {
        "Value": true
    },
    "VpcId": "vpc-0abc1234def567890"
}
```

### Step 5: Associate a Secondary IPv4 CIDR Block (Modification / Expansion)
```bash
CIDR_ASSOC_ID=$(aws ec2 associate-vpc-cidr-block \
  --vpc-id "$VPC_ID" \
  --cidr-block 10.11.0.0/16 \
  --region $AWS_REGION \
  --query 'CidrBlockAssociation.AssociationId' \
  --output text)

echo "Associated Secondary CIDR Association ID=$CIDR_ASSOC_ID"
```
- **What it does**: Expands an active VPC without downtime by attaching a non-overlapping secondary IPv4 CIDR block (`10.11.0.0/16`), ideal when EKS pod networking or microservice subnets exhaust the original `/16` or need separate CGNAT (`100.64.0.0/10`) pod ranges.
- **Captured variable**: `$CIDR_ASSOC_ID` (e.g., `vpc-cidr-assoc-0123456789abcdef0`).

### Step 6: Tag an Existing Pre-Built VPC (WSC2024 Day 1 / Day 2 Compliance)
```bash
aws ec2 create-tags \
  --resources "$VPC_ID" \
  --tags Key=env,Value=wsc2024 Key=owner,Value=competitor \
  --region $AWS_REGION
```
- **What it does**: Adds/updates tags on an existing VPC **without** altering its `Name` tag (never overwrite `Data-Ingestion-VPC`, `Data-Processing-VPC`, or `Data-Extraction-VPC`!).

### Step 7: Safe Cleanup (Disassociate Secondary CIDR and Delete VPC)
```bash
# Disassociate secondary CIDR (only possible after subnets in 10.11.0.0/16 are deleted)
aws ec2 disassociate-vpc-cidr-block --association-id "$CIDR_ASSOC_ID" --region $AWS_REGION

# Delete VPC (only succeeds after ALL dependent subnets, IGWs, endpoints, SGs, custom RTs are removed)
aws ec2 delete-vpc --vpc-id "$VPC_ID" --region $AWS_REGION
```
- **What it does**: Removes secondary CIDR associations and deletes the custom VPC cleanly once all child dependencies are removed.
- **Expected output**: Empty stdout, exit code `0`. (If any subnet, ENI, IGW, or endpoint remains, AWS returns `DependencyViolation`.)

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Amazon VPC is an AWS-managed software-defined networking (SDN) control-plane and logical isolation boundary — it has NO `Start`, `Stop`, or `Reboot` states.** Once created, a VPC remains continuously active (`available`) 24/7 across all Availability Zones in the Region with zero hourly control-plane charge. However, attached compute and data-plane gateways inside the VPC (EC2 instances, NAT Gateways, Interface Endpoints, RDS instances) do have active lifecycles and billing timers.

| Lifecycle Phase | AWS State | Control-Plane Operation | Operational Notes |
|---|---|---|---|
| **Create** | `pending` -> `available` | `CreateVpc` | Almost instantaneous (`< 2s`); creates default Main Route Table, default Network ACL, and `default` Security Group |
| **Configure / Enable Features** | `available` | `ModifyVpcAttribute`, `CreateFlowLogs`, `AssociateVpcCidrBlock` | Enable `enableDnsSupport`, `enableDnsHostnames`, Flow Logs, secondary IPv4/IPv6 CIDRs without downtime |
| **Start / Stop / Reboot** | *Not Applicable* | None | Cannot "stop" a VPC; to pause costs, stop/terminate EC2/RDS and delete NAT Gateways / Interface Endpoints inside it |
| **Update** | `available` | `CreateTags`, `ModifyVpcTenancy` (dedicated -> default only!), `AssociateDhcpOptions` | Note: Primary CIDR cannot be resized in place; tenancy can downgrade (`dedicated` -> `default`) via CLI/API, not upgrade (`default` -> `dedicated`) |
| **Monitor** | `available` | Flow Logs (`ACTIVE`), CloudTrail, Reachability Analyzer | Inspect `ACCEPT`/`REJECT` traffic and `Enable`/`Modify`/`Delete` API events |
| **Delete** | Deleted | `DeleteVpc` | Must first remove all ENIs, EC2/RDS/NAT/ALB resources, VPC Endpoints, Peering, TGW Attachments, Subnets, Custom Route Tables, Custom NACLs, Custom SGs, and detach IGW |

---

## 7. Service-to-Service Integration

### Integration 1: Amazon VPC -> VPC Flow Logs -> Amazon CloudWatch Logs / Amazon S3
- **Purpose**: Captures IP packet metadata (`srcaddr`, `dstaddr`, `srcport`, `dstport`, `protocol`, `action` = `ACCEPT`/`REJECT`) for every ENI in the VPC for debugging and WSC2024 Day 1 (`D1`) / Day 2 (`D2`) reliability marks.
- **Prerequisites**: Active VPC, CloudWatch Log Group or S3 bucket, IAM Role (`vpc-flow-logs.amazonaws.com` trust policy) when publishing to CloudWatch Logs.
- **IAM Permissions**: Role needs `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogGroups`, `logs:DescribeLogStreams`.
- **Network Connectivity / Ports**: AWS Hyperplane out-of-band capture; consumes **no VPC bandwidth** and requires no Security Group/NACL rules.
- **Console Steps**: Open **VPC** -> **Your VPCs** -> select VPC -> **Flow logs** tab -> **Create flow log** -> Filter `All`, Aggregation `1 minute`, Destination `CloudWatch Logs` or `S3` -> **Create**.
- **CLI Commands**:
```bash
aws logs create-log-group --log-group-name /aws/vpc/flowlogs/prod-core-vpc --region $AWS_REGION
FLOW_LOG_ID=$(aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids "$VPC_ID" \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs/prod-core-vpc \
  --deliver-logs-permission-arn "arn:aws:iam::<ACCOUNT_ID>:role/vpc-flowlogs-role" \
  --max-aggregation-interval 60 \
  --region $AWS_REGION \
  --query 'FlowLogIds[0]' --output text)
```
- **Testing & Troubleshooting**: Trigger traffic inside the VPC (`curl` or `nc`), wait 1–2 minutes, verify log streams appear in `/aws/vpc/flowlogs/prod-core-vpc`. If `AccessDenied`, check the IAM role trust policy (`vpc-flow-logs.amazonaws.com`) and S3 bucket policy if writing to S3.

### Integration 2: Amazon VPC -> VPC Endpoints (S3/DynamoDB Gateway & ECR/SSM Interface)
- **Purpose**: Gives VPC-isolated compute (Lambda bound to `Data-Ingestion-VPC`, private ECS Fargate tasks, private EC2 instances) encrypted access to AWS APIs over the AWS backbone without NAT Gateway charges or public internet traversal.
- **Prerequisites**: VPC with **`enableDnsSupport=true` AND `enableDnsHostnames=true`** (mandatory for Interface Endpoint Private DNS!), Route Tables for Gateway Endpoints, Private Subnets + Security Group allowing inbound TCP `443` for Interface Endpoints.
- **Network Connectivity / Ports**: TCP `443` (HTTPS).
- **Console Steps**: **VPC** -> **Endpoints** -> **Create endpoint** -> select `com.amazonaws.us-east-1.s3` (`Gateway`, attach to Private Route Tables) and `com.amazonaws.us-east-1.ecr.dkr` / `ecr.api` / `ssm` (`Interface`, select 2+ Private Subnets, SG allowing `443` from VPC CIDR, enable Private DNS).
- **CLI Commands**:
```bash
# Gateway Endpoint (Free) for S3
aws ec2 create-vpc-endpoint \
  --vpc-id "$VPC_ID" \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids "$PRIV_RT_ID" \
  --region $AWS_REGION
```
- **Testing & Troubleshooting**: Run `nslookup ecr.us-east-1.amazonaws.com` from an EC2/SSM session inside the VPC — must return a `10.10.x.x` private IP if `enableDnsHostnames=true` and `private-dns-enabled=true`; otherwise it returns a public IP and times out without NAT!

### Integration 3: Amazon VPC <-> VPC Peering / AWS Transit Gateway
- **Purpose**: Interconnects multiple VPCs privately (for example, WSC2024 Day 1 peering across `Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`, or Day 3 Challenges 4/5/9 TGW hubs).
- **Prerequisites**: **Strictly non-overlapping CIDRs** across all connected VPCs; `AllowDnsResolutionFromRemoteVpc` enabled if resolving peer Private Hosted Zones.
- **Network Connectivity / Ports**: Bidirectional routes on both VPC route tables (`<Remote_CIDR> -> pcx-*` or `tgw-*`) plus Security Group rules permitting peer CIDR (or same-Region peer SG ID).
- **Testing & Troubleshooting**: Check peering status `active`, route table propagation, and run Reachability Analyzer (`create-network-insights-path`).

### Service-to-Service Integration Architecture

```mermaid
flowchart LR
    VPC["Amazon VPC (enableDnsSupport + enableDnsHostnames)"]
    FL["VPC Flow Logs (ALL Traffic)"]
    CW["CloudWatch Logs / S3 Archive"]
    GW["Gateway Endpoints (S3 & DynamoDB)"]
    IF["Interface Endpoints (ECR, SSM, KMS, Logs)"]
    PEER["VPC Peering / Transit Gateway"]
    OtherVPC["Peer / Spoke VPCs (Non-Overlapping CIDR)"]

    VPC -->|"Hyperplane Out-of-Band Capture"| FL
    FL -->|"PutLogEvents / S3 PutObject"| CW
    VPC -->|"Route Table Prefix List (TCP 443)"| GW
    VPC -->|"Private ENI + Private DNS (TCP 443)"| IF
    VPC <-->|"Non-Transitive (pcx) / Hub-Spoke (tgw)"| PEER
    PEER <-->|"Private AWS Backbone"| OtherVPC
```

---

## 8. Security and Encryption

Amazon VPC operates under the **AWS Shared Responsibility Model**: AWS secures the underlying physical network, Hyperplane isolation, and packet encryption between Nitro-based EC2 instances across regions and within AZs (Nitro instances automatically encrypt VPC traffic in transit between supported Nitro instance types using hardware-offloaded AES-256-GCM!). Customers remain responsible for virtual network segmentation, routing boundaries, encryption at rest for Flow Logs/assets, and TLS inside applications.

- **Encryption in Transit**:
  - Enable TLS 1.2/1.3 (`HTTPS` port `443`) on all ALBs, API Gateways, RDS connections (`rds.force_ssl = 1`), and VPC Endpoint API calls.
  - VPC traffic between Nitro-based EC2 instances (e.g., `c5`, `m5`, `t3`, `c6i`, `m6i`, Graviton) is automatically hardware-encrypted by AWS Nitro at line rate without customer overhead.
- **Encryption at Rest (Supporting VPC Artifacts)**:
  - **VPC Flow Logs to S3**: Encrypt the destination S3 bucket with SSE-S3 (`AES256`) or a Customer-Managed KMS Key (`SSE-KMS` with Key Policy granting `delivery.logs.amazonaws.com` `kms:GenerateDataKey*`).
  - **VPC Flow Logs to CloudWatch Logs**: Associate a KMS CMK with the CloudWatch Log Group (`aws logs associate-kms-key`) whose Key Policy permits `logs.us-east-1.amazonaws.com`.
- **Resource & IAM Policies**:
  - Restrict VPC modification APIs (`ec2:CreateVpc`, `ec2:DeleteVpc`, `ec2:ModifyVpcAttribute`, `ec2:CreateRoute`) via least-privilege IAM policies or Service Control Policies (SCPs) in AWS Organizations (for example, denying `ec2:CreateInternetGateway` in isolated compliance accounts).
  - Attach **VPC Endpoint Policies** (resource policies) to S3/ECR/DynamoDB endpoints to restrict which principals and buckets/repos are reachable from inside the VPC.
- **Public Access Prevention**:
  - Never deploy databases or backend tiers in subnets routing to an IGW.
  - Never use the Default VPC (`172.31.0.0/16`) for production workloads.
  - Keep `MapPublicIpOnLaunch` set to `false` on private subnets (and prefer `false` even on public subnets unless an instance explicitly requires an auto-assigned public IP rather than an ALB/EIP).

### Security Checklist
- **[Mandatory]** Enable `enableDnsSupport=true` and `enableDnsHostnames=true` on custom VPCs so PrivateLink private DNS resolves internally rather than leaking API calls over the internet.
- **[Mandatory]** Keep the VPC **Main Route Table** isolated (`local` route only) so any newly created subnet is private by default until explicitly associated with a custom route table.
- **[Mandatory]** Enable **VPC Flow Logs** (`ALL` traffic) encrypted at rest in CloudWatch Logs or S3 for forensic auditing and intrusion detection.
- **[Recommended]** Deploy AWS-managed or Customer-Managed KMS keys on S3 buckets and CloudWatch Log Groups storing VPC Flow Logs, with automatic annual key rotation enabled.
- **[Recommended]** Attach **VPC Gateway Endpoints** (`s3`, `dynamodb`) with restrictive `aws:SourceVpc` / `aws:SourceVpce` bucket policies to prevent data exfiltration from private subnets.
- **[Optional]** Enable **Amazon GuardDuty** in `us-east-1` (automatically analyzes VPC Flow Logs and DNS logs out-of-band without needing Flow Logs enabled separately, though WSC2024 Day 2 scores both GuardDuty + Flow Logs!).
- **[Competition-Specific]** Tag every VPC (`Name`, `env`, `owner`) for `WSC2024 B2` (`0.50` marks); on WSC2024 Day 1 preserve `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` without creating extra VPCs or modifying IGWs; eliminate all `0.0.0.0/0` inbound SSH (`22`) rules across every VPC Security Group (`WSC2024 C2`).

---

## 9. Monitoring

- **VPC Flow Logs (Core Telemetry)**:
  - Captures ENI-level IP packet flow summaries (`version`, `account-id`, `interface-id`, `srcaddr`, `dstaddr`, `srcport`, `dstport`, `protocol`, `packets`, `bytes`, `start`, `end`, `action`, `log-status`).
  - Use **CloudWatch Logs Insights** to identify dropped traffic instantly:
    ```text
    fields @timestamp, srcAddr, dstAddr, dstPort, protocol, action
    | filter action = "REJECT"
    | stats count(*) as rejectedCount by srcAddr, dstAddr, dstPort
    | sort rejectedCount desc
    | limit 20
    ```
- **Amazon CloudWatch Metrics & Alarms**:
  - While the VPC object itself has no standalone compute metrics, monitor attached gateways and services: `NATGateway` (`BytesOutToDestination`, `ErrorPortAllocation`, `PacketsDropCount`), `TransitGateway` (`BytesIn`, `BytesOut`, `PacketDropCountBlackhole`), and custom **CloudWatch Metric Filters** on VPC Flow Logs (e.g., alert on spike in `REJECT` connections to port `22` or `3389`).
  - Create CloudWatch Alarms routed to an **Amazon SNS Topic** for operational paging.
- **AWS CloudTrail Auditing**:
  - Tracks all VPC control-plane mutations (`CreateVpc`, `DeleteVpc`, `ModifyVpcAttribute`, `AssociateVpcCidrBlock`, `CreateFlowLogs`, `CreateRoute`, `ReplaceRoute`) with caller IAM identity and source IP.
- **AWS VPC Reachability Analyzer**:
  - Static configuration verification engine that models routes, NACLs, Security Groups, IGWs, NAT Gateways, Peering, and Transit Gateway paths hop-by-hop without sending real packets.
- **Amazon GuardDuty**:
  - Consumes VPC Flow Logs and Route 53 Resolver DNS query logs natively to detect port scanning, SSH brute force, crypto mining DNS queries, and unauthorized VPC egress.

---

## 10. Verification

### AWS Console Verification
1. Open **VPC** -> **Your VPCs** -> select your VPC:
   - **State**: `Available`
   - **IPv4 CIDR**: Matches planned non-overlapping range (e.g., `10.10.0.0/16`)
   - **DNS resolution**: `Enabled` (`enableDnsSupport = true`)
   - **DNS hostnames**: `Enabled` (`enableDnsHostnames = true`)
   - **Tags**: `Name`, `env`, `owner` present
2. Click **Flow logs** tab -> Status is `Active`, Filter is `All`.
3. Click **CIDRs** tab -> Verify primary and any secondary CIDRs are `associated`.

### AWS CLI Verification Commands
```bash
# 1. Inspect VPC state, CIDRs, and tags
aws ec2 describe-vpcs \
  --vpc-ids "$VPC_ID" \
  --region us-east-1 \
  --query "Vpcs[0].{VpcId:VpcId,State:State,PrimaryCidr:CidrBlock,SecondaryCidrs:CidrBlockAssociationSet[*].CidrBlock,Tags:Tags}"

# 2. Verify BOTH DNS attributes are true
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsSupport --region us-east-1
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsHostnames --region us-east-1

# 3. Verify VPC Flow Logs are ACTIVE
aws ec2 describe-flow-logs \
  --filter "Name=resource-id,Values=$VPC_ID" \
  --region us-east-1 \
  --query "FlowLogs[*].{Id:FlowLogId,Status:FlowLogStatus,Traffic:TrafficType,Dest:LogDestinationType,Error:DeliverLogsErrorMessage}"

# 4. Functional DNS resolution test from inside an EC2 instance (via SSM Session Manager)
# Expected: Resolves via VPC+2 (e.g., 10.10.0.2) without timeout
dig +short amazonaws.com
```
- **Healthy Expected Output**:
  - `FlowLogStatus` = `ACTIVE`, `DeliverLogsErrorMessage` = `null`
  - `EnableDnsSupport.Value` = `true` and `EnableDnsHostnames.Value` = `true`
- **Failure Indicators**:
  - `EnableDnsHostnames.Value: false` -> PrivateLink DNS overrides and EC2 public DNS names fail.
  - `DeliverLogsErrorMessage: "Access error"` -> Flow Logs IAM role or S3 bucket policy lacks permissions.

---

## 11. Troubleshooting

### Case 1: Interface VPC Endpoints (ECR/SSM/Secrets Manager) Still Try to Connect via Public Internet and Time Out
- **Symptom**: Private EC2 or ECS Fargate tasks fail to pull ECR images or fail SSM agent registration with connection timeouts despite Interface Endpoints being `available`.
- **Diagnosis**: Private DNS on the Interface Endpoint is either disabled or blocked because the VPC lacks `enableDnsHostnames = true`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsSupport --region us-east-1
aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsHostnames --region us-east-1
aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" --query "VpcEndpoints[*].{Id:VpcEndpointId,Service:ServiceName,PrivateDns:PrivateDnsEnabled,State:State}" --region us-east-1
```
- **Root Cause**: `aws ec2 create-vpc` sets `enableDnsHostnames` to **`false`** by default. AWS refuses to enable `PrivateDnsEnabled` on Interface Endpoints unless both `enableDnsSupport` and `enableDnsHostnames` are `true`.
- **Fix**:
```bash
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support '{"Value":true}' --region us-east-1
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames '{"Value":true}' --region us-east-1
aws ec2 modify-vpc-endpoint --vpc-endpoint-id "$VPCE_ID" --private-dns-enabled --region us-east-1
```
- **Verification**: Run `nslookup api.ecr.us-east-1.amazonaws.com` inside the VPC and confirm it resolves to a private `10.x.x.x` IP from the endpoint subnet.

### Case 2: `DependencyViolation` When Attempting to Delete a VPC
- **Symptom**: `aws ec2 delete-vpc --vpc-id $VPC_ID` fails with `An error occurred (DependencyViolation): The vpc 'vpc-...' has dependencies and cannot be deleted.`
- **Diagnosis**: One or more dependent objects (ENIs, Subnets, IGWs, NAT Gateways, VPC Endpoints, Peering connections, Custom Route Tables, Custom Security Groups, or orphaned Lambda Hyperplane ENIs) still reference the VPC.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-interfaces --filters "Name=vpc-id,Values=$VPC_ID" --query "NetworkInterfaces[*].{Id:NetworkInterfaceId,Status:Status,Desc:Description}" --region us-east-1
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[*].SubnetId" --region us-east-1
aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID" --query "InternetGateways[*].InternetGatewayId" --region us-east-1
aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" --query "VpcEndpoints[*].VpcEndpointId" --region us-east-1
```
- **Root Cause**: Residual Lambda-in-VPC ENIs, un-detached IGW, NAT Gateway still deleting (`deleting` state takes 1–2 minutes), or custom Security Groups referencing each other.
- **Fix**: Remove workloads/Lambda VPC configs first -> delete NAT Gateways & wait -> delete VPC Endpoints & Peering -> detach/delete IGW -> delete Subnets -> delete custom Route Tables & custom Security Groups -> retry `delete-vpc`.
- **Verification**: `aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --region us-east-1` returns `InvalidVpcID.NotFound`.

### Case 3: VPC Flow Logs Show `Access error` or Zero Log Streams Appear
- **Symptom**: VPC Flow Logs created in Console/CLI show `DeliverLogsErrorMessage` or no log streams appear in CloudWatch Logs after generating traffic.
- **Diagnosis**: IAM Role passed to Flow Logs lacks `logs:CreateLogStream`/`PutLogEvents` or trusts the wrong AWS service principal, OR S3 bucket policy denies `delivery.logs.amazonaws.com`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-flow-logs --filter "Name=resource-id,Values=$VPC_ID" --region us-east-1
aws iam get-role --role-name vpc-flowlogs-role --query "Role.AssumeRolePolicyDocument"
```
- **Root Cause**: Trust policy omitted `"Service": "vpc-flow-logs.amazonaws.com"` or `log-group-name` lacked CloudWatch Logs permissions.
- **Fix**: Update the IAM Role trust policy to allow `vpc-flow-logs.amazonaws.com` and attach `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`, `logs:DescribeLogGroups`, `logs:DescribeLogStreams`. Recreate Flow Log if stuck in permanent error state.
- **Verification**: `DeliverLogsStatus` changes to `SUCCESS` and new ENI log streams appear within 1–2 minutes of traffic.

### Case 4: Custom VPC Exceeds Subnet Capacity or Exhausts Primary CIDR
- **Symptom**: Creating a new subnet or launching EKS worker nodes fails with `InsufficientFreeAddressesInSubnet` or `InvalidSubnet.Range` because the initial `/24` or `/16` CIDR is full.
- **Diagnosis**: Primary VPC CIDR has no remaining unallocated space (`create-subnet` cannot allocate non-overlapping ranges).
- **Diagnostic Commands**:
```bash
aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --query "Vpcs[0].CidrBlockAssociationSet" --region us-east-1
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[*].{Id:SubnetId,Cidr:CidrBlock,AvailIPs:AvailableIpAddressCount}" --output table --region us-east-1
```
- **Root Cause**: AWS does **not** allow resizing an existing VPC CIDR block in place.
- **Fix**: Associate a **secondary IPv4 CIDR block** (e.g., `100.64.0.0/16` or `10.11.0.0/16` following AWS RFC 1918 association rules) using `aws ec2 associate-vpc-cidr-block`, then create new subnets inside that secondary block.
- **Verification**: `CidrBlockAssociationSet` displays both CIDRs as `associated`, and new subnets create cleanly inside the secondary CIDR.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
- **Core VPC Control Plane**: `$0.00/hour` for creating and running VPCs, Subnets, Route Tables, Internet Gateways, Network ACLs, Security Groups, and Gateway VPC Endpoints (S3/DynamoDB).
- **Hidden / Associated VPC Data-Plane Costs (Cost Ratio `[CR]` Traps!)**:
  1. **NAT Gateways**: `~$0.045/hr` (`~$32.40/mo` per AZ) + `$0.045/GB` data processed (always delete unused NAT Gateways and use free S3/DynamoDB Gateway Endpoints!).
  2. **Interface VPC Endpoints (PrivateLink)**: `~$0.01/hr` per AZ (`~$7.20/mo` per ENI) + `$0.01/GB` processed.
  3. **VPC Flow Logs**: CloudWatch Logs ingestion (`$0.50/GB`) + storage (`$0.03/GB-mo`); sending high-volume Flow Logs to **Amazon S3** with a Lifecycle policy cuts storage cost dramatically while retaining compliance marks!
  4. **Dedicated VPC Tenancy**: `$2.00/hour` per Region (`~$1,440/mo`) even if only one small instance runs! Always verify `InstanceTenancy = default`.
  5. **Cross-AZ & Cross-VPC Peering/TGW Data Transfer**: `$0.01/GB` each direction across AZs or peered VPCs; Transit Gateway adds `$0.05/hr` per VPC attachment + `$0.02/GB`.

### Cost Optimization Best Practices
- Use **S3 and DynamoDB Gateway Endpoints (`$0`)** so bulk data transfers never traverse paid NAT Gateways (`$0.045/GB`).
- Share a single NAT Gateway across environments in non-HA/cost-constrained labs, or centralize NAT in a Shared Egress VPC when operating 4+ VPCs (`District M2 B30`).
- Route VPC Flow Logs to S3 with Lifecycle expiration/transition instead of infinite CloudWatch Logs retention when high throughput occurs.

### Safe Dependency-Ordered Cleanup Script
```bash
# Always delete in strict reverse dependency order (NEVER run on WSC2024 Day 1 pre-existing VPCs!)
export AWS_REGION="us-east-1"
# 1. Terminate/delete EC2, RDS, ECS, ALB, Lambda VPC attachments
# 2. Delete Flow Logs
for fl in $(aws ec2 describe-flow-logs --filter "Name=resource-id,Values=$VPC_ID" --query "FlowLogs[*].FlowLogId" --output text --region $AWS_REGION); do
  aws ec2 delete-flow-logs --flow-log-ids "$fl" --region $AWS_REGION
done
# 3. Delete VPC Endpoints & NAT Gateways (wait until deleted, then release EIPs)
# 4. Detach & delete Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID" --region $AWS_REGION
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID" --region $AWS_REGION
# 5. Delete Subnets -> Custom Route Tables -> Custom NACLs -> Custom Security Groups
# 6. Delete VPC
aws ec2 delete-vpc --vpc-id "$VPC_ID" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **WSC2024 Day 1 Strict VPC Rule**: Three pre-existing VPCs exist in `us-east-1`: **`Data-Ingestion-VPC`**, **`Data-Processing-VPC`**, and **`Data-Extraction-VPC`**.
  - **DO NOT** create any new VPCs.
  - **DO NOT** rename these VPCs.
  - **DO NOT** modify existing Internet Gateways.
  - **DO** bind the single ingestion Lambda function to `Data-Ingestion-VPC`, deploy `DataProcessingAPP` in `Data-Processing-VPC`, deploy `DataExtractionAPP` in `Data-Extraction-VPC`, peer them (`B1`: 1.00 mark), add S3/DynamoDB/ECR endpoints, and enable VPC Flow Logs (`D1`: 1.00 mark).
- **WSC2024 `B2` Tagging Check**: Automated rubric `B2` (`Operational Excellence - Day 2`) checks **`Does VPC has tag`** (`0.50` free marks). Always verify tags exist on every active VPC (`Name`, `env`, `owner`) using `describe-vpcs`.
- **CLI Default Trap (`enableDnsHostnames`)**: `aws ec2 create-vpc` enables `enableDnsSupport=true` but leaves `enableDnsHostnames=false`. Always run `modify-vpc-attribute --enable-dns-hostnames '{"Value":true}'` immediately after creating any custom VPC.
- **60-Second Competition Verification One-Liner**:
```bash
aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[*].{ID:VpcId,CIDR:CidrBlock,Default:IsDefault,Tenancy:InstanceTenancy,Name:Tags[?Key=='Name']|[0].Value,TagCount:length(Tags||\`[]\`)}" --output table
```
- **Pre-Submission Checklist**:
  - [ ] Deployed in `us-east-1` (`N. Virginia`)
  - [ ] Exact competition VPC names preserved (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC` on Day 1)
  - [ ] Every active VPC has `Name` + `env`/`owner` tags (`WSC2024 B2`)
  - [ ] Both `enableDnsSupport` and `enableDnsHostnames` set to `true`
  - [ ] VPC Flow Logs (`ALL`) active and delivering cleanly (`WSC2024 D1`/`D2`)
  - [ ] `InstanceTenancy` is `default` (protecting Cost Ratio `[CR] <= 1.0`)

---

## 14. Official References

- [What is Amazon VPC? — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [How Amazon VPC works — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [VPC CIDR blocks — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
- [DNS attributes for your VPC — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns.html)
- [Logging IP traffic using VPC Flow Logs — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Amazon VPC quotas — Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [AWS CLI v2 `create-vpc` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-vpc.html)
- [AWS CLI v2 `modify-vpc-attribute` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/modify-vpc-attribute.html)
