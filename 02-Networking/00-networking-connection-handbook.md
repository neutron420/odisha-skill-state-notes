# Complete AWS Networking Connection Handbook

> **Highest-Priority Practical Reference**: Every AWS networking connection explained end-to-end — what connects to what, why it exists, exact creation order, route table edits, subnet placement, Security Group & NACL rules (inbound + outbound), IAM prerequisites, live connectivity tests, bidirectional packet flows, and CLI build sequences.

---

## 1. Master AWS VPC Traffic Architecture (Bidirectional Overview)

```mermaid
flowchart LR
    User["Internet Client"] -->|"TCP 443 / 80"| IGW["Internet Gateway (IGW)"]
    IGW <-->|"Public Route 0.0.0.0/0"| PubSub["Public Subnet (ALB + NAT GW)"]
    PubSub -->|"ALB -> Target SG (TCP 8080)"| PrivApp["Private App Subnet (EC2 / ECS / Lambda)"]
    PrivApp -->|"App SG -> DB SG (TCP 5432)"| PrivDB["Private DB Subnet (RDS / Aurora)"]
    PrivApp -->|"Egress 0.0.0.0/0"| NAT["NAT Gateway (in Public Subnet)"]
    NAT -->|"SNAT to EIP"| IGW
    PrivApp -->|"Gateway Endpoint (Prefix List)"| S3DDB["Amazon S3 & DynamoDB (Private AWS Backbone)"]
    PrivApp <-->|"TGW Attachment / VPC Peering"| OtherVPC["Spoke / Shared VPC"]
```

### AWS Subnet Golden Rule
- **What makes a subnet "Public"?** Its associated Route Table has a default route `0.0.0.0/0 -> igw-<id>` (and typically `MapPublicIpOnLaunch` or an attached EIP/ALB).
- **What makes a subnet "Private"?** Its associated Route Table has NO route to `igw-<id>`. For outbound internet (e.g., OS updates, external APIs), it routes `0.0.0.0/0 -> nat-<id>` (where the NAT Gateway sits inside a **Public** subnet!). For isolated DB tiers, it has ONLY the `local` VPC route (plus optional VPC Gateway Endpoints).

---

## 2. Exact Dependency Creation Order (Standard Multi-Tier VPC)

Creating resources out of order causes missing target errors or orphaned subnets. Always follow this strict sequence:

1. **Plan Non-Overlapping CIDRs** (e.g., `10.10.0.0/16` for Prod VPC; `10.20.0.0/16` for Shared/Peer VPC). Never overlap CIDRs if peering or attaching to Transit Gateway!
2. **Create VPC** (`enableDnsSupport=true`, `enableDnsHostnames=true` — CRITICAL for PrivateLink, EFS DNS, RDS endpoints!).
3. **Create Internet Gateway (IGW)** and **Attach IGW to VPC**.
4. **Create Subnets across ≥2 Availability Zones**:
   - Public Subnet AZ-a (`10.10.1.0/24`), Public Subnet AZ-b (`10.10.2.0/24`)
   - Private App Subnet AZ-a (`10.10.11.0/24`), Private App Subnet AZ-b (`10.10.12.0/24`)
   - Private DB Subnet AZ-a (`10.10.21.0/24`), Private DB Subnet AZ-b (`10.10.22.0/24`)
5. **Allocate Elastic IP(s) (`vpc` domain)** and **Create NAT Gateway(s)** inside **Public Subnet(s)** (wait until `available`).
6. **Create Route Tables & Explicit Associations**:
   - `Public-RT`: `local` (`10.10.0.0/16`) + `0.0.0.0/0 -> igw-<id>` -> Associate Public Subnets `1.0/24`, `2.0/24`.
   - `Private-App-RT-A` / `-B`: `local` + `0.0.0.0/0 -> nat-<az>` -> Associate Private App Subnets `11.0/24`, `12.0/24`.
   - `Private-DB-RT`: `local` ONLY (no internet route!) -> Associate Private DB Subnets `21.0/24`, `22.0/24`.
7. **Create VPC Gateway Endpoints** (`com.amazonaws.us-east-1.s3` and `com.amazonaws.us-east-1.dynamodb`) -> Attach to **Private App & DB Route Tables** (AWS automatically injects managed prefix-list routes `pl-xxxx -> vpce-xxxx`).
8. **Create Security Groups (Chained SG-to-SG!)**:
   - `ALB-SG`: Inbound `443` (`80` redirect) from `0.0.0.0/0`; Outbound TCP `8080` to `App-SG`.
   - `App-SG`: Inbound TCP `8080` **only from `ALB-SG`** (NO `0.0.0.0/0`, NO SSH `22`!); Outbound `443` to `0.0.0.0/0` (or S3/DDB prefix list + VPC endpoints) and `5432` to `DB-SG`.
   - `DB-SG`: Inbound TCP `5432` (PostgreSQL) or `3306` (MySQL) **only from `App-SG`**; Outbound none required (or restricted).
9. **Enable VPC Flow Logs** on the VPC (`ALL` traffic -> CloudWatch Logs group or S3 bucket).

---

## 3. Connection-by-Connection Playbook (All 15 Core Patterns)

### Connection 1: VPC -> Internet Gateway (IGW) -> Public Subnet
- **What connects to what**: Public Subnet resources (ALB, Bastion, NAT Gateway) <-> Public Internet via IGW.
- **Why needed**: Enables bidirectional public IPv4/IPv6 communication and performs 1:1 NAT between an instance's public IP/EIP and its primary private IP.
- **Creation order**: VPC -> IGW -> Attach IGW to VPC -> Public Subnet -> Public Route Table (`0.0.0.0/0 -> igw-xxx`) -> Associate Public Subnet.
- **SG / NACL rules**:
  - **SG** (stateful): Inbound allows required service port (e.g., `443` from `0.0.0.0/0`); return traffic is automatically allowed!
  - **NACL** (stateless): Inbound allows `443` (and if initiating outbound calls, inbound ephemeral `1024-65535`!); Outbound MUST explicitly allow ephemeral `1024-65535` back to `0.0.0.0/0` for responses!
- **Bidirectional Packet Flow**:
  - *Inbound*: Client (`203.0.113.5:51234` -> `<EIP>:443`) -> IGW translates `<EIP>` to `<Private_IP>` -> Public RT allows `local` -> Public NACL checks Inbound `443` -> SG checks Inbound `443` -> App receives packet.
  - *Outbound Response*: App (`<Private_IP>:443` -> `203.0.113.5:51234`) -> SG allows automatically (stateful) -> Public NACL checks **Outbound `1024-65535`** -> Public RT matches `0.0.0.0/0 -> igw-xxx` -> IGW rewrites source `<Private_IP>` to `<EIP>` -> Client receives response.
- **Verify & Troubleshoot**: `aws ec2 describe-internet-gateways`, `aws ec2 describe-route-tables`, `curl -I http://<PUBLIC_IP>`. If timeout: check IGW attached, subnet RT points `0.0.0.0/0 -> igw`, NACL outbound `1024-65535`, public IP exists!

### Connection 2: Private Subnet -> NAT Gateway -> IGW -> Internet (Outbound-Only)
- **What connects to what**: Private Subnet EC2/Lambda/ECS -> NAT Gateway (in Public Subnet) -> IGW -> Internet (`yum`/`apt`/external HTTPS).
- **Why needed**: Allows patches/outbound API calls WITHOUT exposing private instances to inbound internet connections (`District Module 2 B05`, `State Module 1 S1-05`).
- **Creation order**: Public Subnet + IGW Route -> Elastic IP -> NAT Gateway inside **Public Subnet** -> Private Route Table (`0.0.0.0/0 -> nat-xxx`) -> Associate Private Subnet.
- **Common Fatal Mistake**: Putting the NAT Gateway inside a *Private* subnet! A NAT Gateway MUST sit in a **Public** subnet whose own Route Table routes `0.0.0.0/0 -> igw-xxx`.
- **SG / NACL rules**:
  - Private Instance SG: Outbound `443`/`80` to `0.0.0.0/0` (Inbound needs NO public rule!).
  - Public Subnet NACL (where NAT GW lives): Inbound `1024-65535` from Internet + Inbound from Private CIDR; Outbound `443`/`80` to Internet + Outbound `1024-65535` to Private CIDR.
- **Verify & Troubleshoot**: From private instance via SSM Session Manager: `curl -I https://aws.amazon.com` and `curl -s https://checkip.amazonaws.com` (returns NAT Gateway's EIP!).

### Connection 3: VPC Peering (`VPC-A` <-> `VPC-B`)
- **What connects to what**: Two VPCs (same or cross-region, same or cross-account) via private AWS backbone.
- **Why needed**: Private low-latency communication without internet/NAT hops (e.g., WSC2024 Day 1 peering between `Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`).
- **Strict Constraints**:
  1. **CIDRs MUST NOT OVERLAP** (`District Module 2 B11`, `State Module 1 S1-11`).
  2. **Non-Transitive**: If A peers with B, and B peers with C, A CANNOT reach C through B! You must create A<->C peering or upgrade to **Transit Gateway**.
- **Creation order**: Verify non-overlapping CIDRs -> `create-vpc-peering-connection` -> `accept-vpc-peering-connection` -> Update **BOTH** VPC-A and VPC-B Route Tables (`<Peer_CIDR> -> pcx-xxx`) -> Update Security Groups (cross-VPC SG references work only within same Region; cross-region requires peer CIDR!). Optional: enable `AllowDnsResolutionFromRemoteVpc`.
- **Verify**: `aws ec2 describe-vpc-peering-connections --filters Name=status-code,Values=active`; test `nc -zv <PEER_PRIVATE_IP> <PORT>` from SSM session.

### Connection 4: AWS Transit Gateway (`Spoke VPCs` <-> `TGW` <-> `Shared/Egress VPC`)
- **What connects to what**: Hub-and-spoke transitive routing across 3–5,000+ VPCs, VPNs, and Direct Connect (`WSC2024 Day 3 Challenge 4, 5, 9`).
- **Creation order**:
  1. Create Transit Gateway (`create-transit-gateway`).
  2. Designate dedicated small **TGW attachment subnets** (e.g., `/28`) in each AZ of every VPC.
  3. Create `create-transit-gateway-vpc-attachment` for each VPC (enable **Appliance Mode** if attaching a firewall/inspection VPC!).
  4. Wait until attachments are `available`.
  5. Configure **TGW Route Tables** (Propagation or Static Routes) for segmentation (e.g., Spoke RT -> Egress Firewall RT) AND **VPC Subnet Route Tables** (`<Remote_CIDR>` or `0.0.0.0/0` -> `tgw-xxx`).
  6. Update Security Groups across spoke workloads to permit spoke CIDRs.
- **Bidirectional Symmetry Trap**: For stateful inspection VPCs (Challenge 9), enabling **Appliance Mode** (`ApplianceModeSupport=enable`) ensures return traffic returns through the exact same AZ firewall ENI as outbound traffic!

### Connection 5: VPC Endpoints (Gateway vs Interface / PrivateLink)
- **Gateway Endpoints (FREE — S3 & DynamoDB only)**:
  - **How it works**: Injects a Prefix List (`pl-xxx -> vpce-xxx`) directly into selected VPC Route Tables!
  - **Why critical**: Lambda inside a VPC, or private EC2 instances without NAT, get private encrypted access to S3 & DynamoDB at zero NAT per-GB charge (`State Module 1 S1-15`, `WSC2024 Day 2` criteria `B2`).
  - **IAM / Bucket Policy lock-down**: Restrict bucket access with condition `"StringEquals": {"aws:SourceVpce": "vpce-xxx"}` or `"aws:SourceVpc": "vpc-xxx"`.
- **Interface Endpoints (AWS PrivateLink — ENI with Private IP)**:
  - **Supported services**: `ecr.api`, `ecr.dkr`, `ssm`, `ssmmessages`, `ec2messages`, `logs`, `kms`, `secretsmanager`, `kinesis-streams`, `execute-api`, or custom NLB PrivateLink services.
  - **Prerequisites**: VPC `enableDnsHostnames=true` + `enableDnsSupport=true`, Private Subnets across ≥2 AZs, Endpoint Security Group allowing **Inbound TCP `443`** from VPC CIDR or Workload SGs, and `private-dns-enabled=true`!
- **Verify**: `nslookup s3.us-east-1.amazonaws.com` or `nslookup api.ecr.us-east-1.amazonaws.com` from inside VPC -> Private IP (`10.x.x.x`) for Interface Endpoints; check Route Table for Gateway Endpoints.

### Connection 6: Centralized Egress VPC with AWS Network Firewall + TGW
- **What connects to what**: Spoke VPCs -> Transit Gateway -> Egress VPC (TGW Subnets -> Firewall Subnets [GWLB Endpoints] -> Public NAT/IGW Subnets) -> Internet (`WSC2024 Day 3 Challenge 9`).
- **Critical Route Tables in Egress VPC**:
  1. **Egress TGW Attachment Subnet RT**: `0.0.0.0/0 -> vpce-<firewall-endpoint-in-that-AZ>` (NOT directly to NAT!).
  2. **Egress Firewall Subnet RT**: `0.0.0.0/0 -> nat-<gw-in-that-AZ>` AND `<Spoke_Supernet> -> tgw-<id>` (return traffic!).
  3. **Egress Public (NAT/IGW) Subnet RT**: `0.0.0.0/0 -> igw-<id>` AND `<Spoke_Supernet> -> vpce-<firewall-endpoint-in-that-AZ>` (CRITICAL: return traffic from internet to NAT GW MUST route back through the Firewall Endpoint before going to TGW!).
  4. **TGW Attachment Setting**: `ApplianceModeSupport=enable`!

### Connection 7: Internet -> ALB -> Private EC2 / ECS Fargate -> Private RDS
- **ALB**: Placed in **Public Subnets** (≥2 AZs). Listener `HTTPS:443` (ACM Cert) forwards to Target Group (`HTTP:8080`, health check `/health`).
- **Target Group**: `ip` target type (for Fargate `awsvpc`) or `instance` target type (for EC2 ASG).
- **Security Group Chain**:
  - `ALB-SG`: Inbound `443`/`80` from `0.0.0.0/0` (or CloudFront Managed Prefix List!); Outbound `8080` to `App-SG`.
  - `App-SG`: Inbound `8080` from `ALB-SG`; Outbound `5432` to `DB-SG` + `443` for AWS APIs.
  - `DB-SG`: Inbound `5432` from `App-SG`.
- **NACL check**: Ensure Public NACL allows `80`/`443` inbound and `1024-65535` outbound, AND Private NACL allows ALB subnet CIDRs on `8080` inbound and `1024-65535` outbound to ALB subnet CIDRs!

### Connection 8: Route 53 -> CloudFront / ALB / API Gateway
- **Public Hosted Zone**: `Alias` (`A`/`AAAA`) record pointing apex domain (`example.com`) or subdomain (`app.example.com`) directly to CloudFront distribution or ALB DNS (free Alias queries, tracks ALB IP changes automatically).
- **Weighted / Failover Rollout** (`State Module 1 S1-18`): Associate Route 53 Health Checks to each ALB target record; start weight `95/5` (or `90/10`), monitor ALB 5XX/latency, shift gradually or revert instantly.
- **Private Hosted Zone**: Associate with one or more VPCs (`enableDnsSupport` + `enableDnsHostnames` ON) for internal service discovery (e.g., `db.internal.corp`).

### Connection 9: AWS Lambda in VPC -> RDS / DynamoDB / S3 / Internet
- **Lambda VPC Attachment**: Attach Lambda to **≥2 Private Subnets** + a `Lambda-SG`.
- **CRITICAL Rule**: Lambda VPC ENIs **NEVER receive public IPs**, even if placed in a public subnet! Therefore, a Lambda attached to a public subnet CANNOT reach the internet!
- **To reach AWS services / Internet from VPC Lambda**:
  - Route `0.0.0.0/0 -> NAT Gateway` from Lambda's Private Subnets, AND/OR
  - Add **S3 & DynamoDB Gateway Endpoints** + required **Interface Endpoints** (`secretsmanager`, `ssm`, `logs`) to Lambda's Route Table.
- **IAM Prerequisite**: `AWSLambdaVPCAccessExecutionRole` (`ec2:CreateNetworkInterface`, `DescribeNetworkInterfaces`, `DeleteNetworkInterface`) + downstream service permissions (`dynamodb:PutItem`, etc.).

### Connection 10: Hybrid Connectivity (Route 53 Resolver + VPN / Direct Connect)
- **Site-to-Site VPN**: Virtual Private Gateway (VGW) or Transit Gateway (`tgw`) <-> Customer Gateway (CGW, on-prem public IP) with 2 IPsec tunnels + BGP ASN for failover.
- **Route Propagation**: Enable Route Propagation on VPC Route Tables for VGW (or static/BGP routes on TGW) so on-prem CIDRs (`192.168.0.0/16`) route automatically.
- **Hybrid DNS**: Route 53 Resolver **Inbound Endpoint** (on-prem DNS forwards `*.aws.internal` to AWS) and **Outbound Endpoint + Forwarding Rule** (AWS VPC forwards `*.corp.local` to on-prem DNS over VPN/DX).

---

## 4. Complete End-to-End CLI Build Sequence (Production 2-AZ VPC Template)

> Copy-pasteable, region-locked (`us-east-1`) CLI foundation capturing every ID cleanly into shell variables.

```bash
export AWS_REGION="us-east-1"

# 1. Create VPC with DNS Hostnames enabled
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.10.0.0/16 --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=prod-vpc},{Key=env,Value=competition}]' \
  --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION

# 2. Create & Attach Internet Gateway
IGW_ID=$(aws ec2 create-internet-gateway --region $AWS_REGION \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=prod-igw}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID --region $AWS_REGION

# 3. Create Public & Private Subnets across 2 AZs
PUB_SUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.10.1.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-public-1a}]' --query 'Subnet.SubnetId' --output text)
PUB_SUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.10.2.0/24 --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-public-1b}]' --query 'Subnet.SubnetId' --output text)
PRIV_SUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.10.11.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-app-1a}]' --query 'Subnet.SubnetId' --output text)
PRIV_SUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.10.12.0/24 --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=prod-private-app-1b}]' --query 'Subnet.SubnetId' --output text)

# 4. Allocate EIP & Create NAT Gateway in Public Subnet A
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --region $AWS_REGION --query 'AllocationId' --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_SUB_A --allocation-id $EIP_ALLOC --region $AWS_REGION \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=prod-nat-1a}]' --query 'NatGateway.NatGatewayId' --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID --region $AWS_REGION

# 5. Create Route Tables, Routes, and Subnet Associations
PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --region $AWS_REGION \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-public-rt}]' --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID --region $AWS_REGION
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_SUB_A --region $AWS_REGION
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_SUB_B --region $AWS_REGION

PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --region $AWS_REGION \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=prod-private-rt}]' --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PRIV_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID --region $AWS_REGION
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_SUB_A --region $AWS_REGION
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_SUB_B --region $AWS_REGION

# 6. Add Free S3 & DynamoDB Gateway Endpoints to Private Route Table
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids $PRIV_RT --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.us-east-1.dynamodb \
  --route-table-ids $PRIV_RT --region $AWS_REGION
```

---

## 5. Fast Networking Diagnostic Checklist (When Traffic Fails)

| Step | Layer | Diagnostic Command / Check | Common Root Cause |
|---|---|---|---|
| **1** | **DNS** | `nslookup <host>` / `dig <host>` | `enableDnsHostnames` off; missing Private Hosted Zone VPC association; `private-dns-enabled` off on Interface Endpoint |
| **2** | **Route Table** | `aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<SUBNET_ID>` | Missing `0.0.0.0/0 -> igw/nat`; missing peer CIDR `pcx`; blackhole route after deleted peer/NAT; forgot return route in destination VPC! |
| **3** | **NAT / IGW** | Check NAT Subnet RT & EIP | NAT Gateway accidentally created in a **Private** subnet; NAT still `pending` or `failed`; Lambda in public subnet expecting public IP |
| **4** | **NACL (Stateless)** | `aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=<SUBNET_ID>` | Explicit `DENY` rule with lower rule number; missing **ephemeral `1024-65535`** on return path (inbound or outbound!) |
| **5** | **Security Group** | `aws ec2 describe-security-groups --group-ids <SG_ID>` | Missing SG-to-SG ingress rule; wrong port (`5432` vs `3306`); egress locked down without `443`/DB port |
| **6** | **AWS Reachability Analyzer** | `aws ec2 create-network-insights-path` + `start-network-insights-analysis` | Pinpoints exact blocked ENI/SG/NACL/Route rule without guessing! |
| **7** | **VPC Flow Logs** | Query CloudWatch Logs Insights for `REJECT` (`action = "REJECT"`) | Confirms whether traffic arrived at ENI and was dropped by SG/NACL vs never routed there at all |
