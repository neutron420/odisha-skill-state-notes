# Amazon VPC Peering

## 1. Introduction
**Amazon VPC Peering** is a direct, 1:1 private network routing connection between two Amazon Virtual Private Clouds (VPCs) that enables instances and managed services in either VPC to communicate using private IPv4 or IPv6 addresses as if they were on the same local network. Traffic travels entirely across the private AWS global backbone—never traversing the public Internet, an Internet Gateway (IGW), a NAT Gateway, or a VPN appliance.

### Real-World & Competition Examples
- **Shared Services to Application VPC**: A `Shared-Services-VPC` (`10.0.0.0/16`) hosting CI/CD runners, Active Directory, or monitoring agents peers directly with a `Prod-App-VPC` (`10.10.0.0/16`).
- **Cross-Account Data Replication**: Analytics account VPC (`172.16.0.0/16`) peers with a Production account VPC (`10.20.0.0/16`) in `us-east-1` (or cross-region) to pull read-replica database traffic privately without public egress charges.
- **WSC2024 Day 1 (UnicornTech Anomaly Pipeline)**: Connects the three mandatory pre-existing VPCs in `us-east-1`—`Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC`—so `DataProcessingAPP` and `DataExtractionAPP` communicate privately with PostgreSQL RDS (`DataProcessingAPP` table) across VPC boundaries (`Criterion B1: Does VPC Peering exist = 1.00 mark`).
- **IndiaSkills 2025 (`District M2 B11` & `State M1 S1-11`)**: Troubleshooting failed peering caused by **overlapping CIDR blocks** (`10.0.0.0/16` in both VPCs), requiring CIDR redesign/migration, route updates, and security group updates.

### Advantages vs. Disadvantages
| Dimension | Advantages | Disadvantages / Limitations |
|---|---|---|
| **Cost** | **Zero hourly charge** for the peering connection itself; same-AZ peered traffic is free (cross-AZ same-region is `$0.01/GB` each direction). | Cross-AZ and cross-region data transfer fees still apply (`$0.01/GB` per side cross-AZ within region; `$0.02/GB` inter-region from `us-east-1`). |
| **Performance** | No single point of failure, no bandwidth bottleneck, line-rate AWS backbone latency. | No centralized traffic inspection (cannot insert an inline firewall in the peering path directly). |
| **Scalability** | Simple for 2–4 VPCs with a clean point-to-point mesh. | **Non-transitive routing** (`N*(N-1)/2` connections for `N` VPCs); route tables bloat quickly at scale (default quota: 50 active peerings per VPC, max 125). |
| **Security** | Same-region peering supports **cross-VPC Security Group ID referencing** (`sg-...`). | Cross-region peering does **not** support SG ID referencing (must use CIDR blocks); **strictly fails on overlapping CIDRs**. |

### When to Use vs. When NOT to Use
- **Use VPC Peering when**:
  - You have **2–4 VPCs** with strictly non-overlapping CIDRs and need low-cost, zero-gateway-fee private connectivity (e.g., **WSC2024 Day 1**).
  - You need same-region cross-VPC Security Group ID referencing without paying Transit Gateway hourly attachment (`$0.05/hr`) and data processing (`$0.02/GB`) fees.
- **Do NOT use VPC Peering when**:
  - You have **5+ VPCs** or expect frequent VPC additions (**WSC2024 Day 3 Challenge 4 & Challenge 5** -> use [AWS Transit Gateway](./aws-transit-gateway.md)).
  - VPCs have **overlapping CIDR blocks** (you must either re-IP one VPC or use [AWS PrivateLink](./aws-privatelink.md) for unidirectional client-to-service access).
  - You require **transitive hub-and-spoke routing**, centralized egress/inspection ([AWS Network Firewall](./aws-network-firewall.md)), or edge-to-edge routing through a peer's NAT/IGW/VPN/Direct Connect/Gateway Endpoint.

---

## 2. Architecture

### Internal Mechanics & Routing Constraints
A VPC Peering connection (`pcx-...`) is **not** a physical router or gateway appliance; it is an AWS control-plane and data-plane mapping in the VPC Hyperplane that programs forwarding entries between two VPCs' isolated virtual networks.

```mermaid
flowchart LR
    subgraph VPCA["Data-Ingestion-VPC (10.10.0.0/16)"]
        LambdaA["VPC Lambda / App ENI"]
        RTA["Route Table A: 10.20.0.0/16 -> pcx-12ab"]
    end

    subgraph VPCB["Data-Processing-VPC (10.20.0.0/16)"]
        ProcB["DataProcessingAPP + RDS PostgreSQL"]
        RTB["Route Table B: 10.10.0.0/16 -> pcx-12ab & 10.30.0.0/16 -> pcx-34cd"]
    end

    subgraph VPCC["Data-Extraction-VPC (10.30.0.0/16)"]
        ExtC["DataExtractionAPP"]
        RTC["Route Table C: 10.20.0.0/16 -> pcx-34cd"]
    end

    LambdaA <-->|"pcx-12ab (Active Private Backbone)"| ProcB
    ProcB <-->|"pcx-34cd (Active Private Backbone)"| ExtC
    LambdaA -.->|"BLOCKED: Non-Transitive! Needs direct pcx-56ef"| ExtC
```

### Key Architectural Rules
1. **Non-Transitive Routing**: If `VPC-A` peers with `VPC-B` (`pcx-12ab`) and `VPC-B` peers with `VPC-C` (`pcx-34cd`), `VPC-A` **cannot** route packets to `VPC-C` through `VPC-B`. If `VPC-A` needs to reach `VPC-C`, you must create a direct `pcx-56ef` between `VPC-A` and `VPC-C` and add routes in both tables.
2. **Symmetric Route Table Updates Required**: Accepting a peering connection does **not** automatically populate VPC route tables. You must manually add `<Peer_CIDR> -> pcx-...` in **both** the Requester VPC route table(s) and the Accepter VPC route table(s).
3. **No Edge-to-Edge Routing**: A peered VPC cannot use its peer's Internet Gateway, NAT Gateway, S3/DynamoDB Gateway VPC Endpoint, Virtual Private Gateway, or Direct Connect connection.
4. **Private DNS Resolution Option**: By default, querying a peer EC2/RDS public DNS hostname returns its **public IP**, causing traffic to fail or hairpin if no IGW exists. Enabling `AllowDnsResolutionFromRemoteVpc` on **both sides** resolves peer public DNS names to their **private IPv4 addresses**.
5. **Non-Overlapping CIDRs (Including Secondary CIDRs)**: If any primary or secondary IPv4/IPv6 CIDR block of the Requester VPC overlaps with the Accepter VPC, the peering request is rejected or fails to activate (`District M2 B11`, `State M1 S1-11`).

---

## 3. Prerequisites
- **AWS Account & IAM Role**: Active AWS account (`us-east-1` competition default) using `LabRole` / `HengHaTeamRole` or an IAM role with Amazon EC2 VPC Peering permissions.
- **Required IAM Permissions**:
  - Requester: `ec2:CreateVpcPeeringConnection`, `ec2:CreateRoute`, `ec2:ModifyVpcPeeringConnectionOptions`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateTags`, `ec2:DescribeVpcs`, `ec2:DescribeVpcPeeringConnections`.
  - Accepter (same or cross-account): `ec2:AcceptVpcPeeringConnection`, `ec2:CreateRoute`, `ec2:ModifyVpcPeeringConnectionOptions`, `ec2:AuthorizeSecurityGroupIngress`.
- **Dependent AWS Resources**:
  - Two existing VPCs with **non-overlapping IPv4/IPv6 CIDRs**.
  - Both VPCs configured with `enableDnsSupport = true` and `enableDnsHostnames = true` (mandatory if using remote private DNS resolution).
  - Subnets, associated Route Tables, and Security Groups in each VPC.
- **Local CLI Tools**: AWS CLI v2 (`aws --version >= 2.x`), `jq` (optional), and SSM Session Manager plugin (`session-manager-plugin`) for private connectivity testing without SSH.

---

## 4. AWS Console: Complete Implementation

### Step 1: Verify Non-Overlapping CIDRs and DNS Settings
1. Open the AWS Management Console and verify the top-right region selector is **US East (N. Virginia) `us-east-1`**.
2. In the top search bar, search **VPC** and click **VPC**.
3. In the left navigation pane, click **Your VPCs**.
4. Inspect both target VPCs (e.g., `Data-Processing-VPC` and `Data-Extraction-VPC`):
   - Confirm **IPv4 CIDR** blocks do **not** overlap (e.g., `10.20.0.0/16` vs `10.30.0.0/16`). Check the **CIDRs** tab for any secondary CIDRs.
   - Select each VPC -> **Actions** -> **Edit VPC settings** -> Ensure **Enable DNS resolution** and **Enable DNS hostnames** are both checked -> **Save**. *(Why: Without both enabled, remote private DNS resolution over peering will fail, breaking RDS/host private resolution.)*

### Step 2: Create the VPC Peering Connection (Requester)
1. In the **VPC** console left pane, under **Virtual private cloud**, click **Peering connections**.
2. Click **Create peering connection**.
3. Configure the parameters:
   - **Name**: `proc-to-extract-peering` *(Why: Clear operational identification and scoring visibility).*
   - **VPC ID (Requester)**: Select `Data-Processing-VPC` (`vpc-xxx`). Verify its CIDR displays below.
   - **Account**: Choose **My account** (or **Another account** and paste the 12-digit Accepter Account ID for cross-account peering).
   - **Region**: Choose **This Region (us-east-1)** (or **Another Region** for inter-region peering).
   - **VPC ID (Accepter)**: Select `Data-Extraction-VPC` (`vpc-yyy`) (or paste the remote `vpc-...` ID if cross-account/cross-region).
   - **Tags**: Add `Name = proc-to-extract-peering`, `env = production`.
4. Click **Create peering connection**. Note the generated ID (`pcx-...`); status will be **Pending acceptance**.

### Step 3: Accept the VPC Peering Connection (Accepter)
1. Stay in **Peering connections** (or log into the Accepter account/region if cross-account/cross-region).
2. Select the `pcx-...` connection in **Pending acceptance** state.
3. Click **Actions** -> **Accept request** -> Click **Accept request** in the confirmation dialog.
4. Wait 5–10 seconds until **Status** changes to **Active**. *(Why: Peering never passes traffic until explicitly accepted by the Accepter.)*

### Step 4: Enable DNS Resolution Across the Peering Connection
1. Select the active `pcx-...` connection.
2. Click **Actions** -> **Edit DNS settings**.
3. Check **Allow requester VPC to resolve DNS of accepter VPC hosts to private IP** AND **Allow accepter VPC to resolve DNS of requester VPC hosts to private IP** *(Note: For cross-account, each account enables its own side; both sides must enable it for bidirectional private DNS resolution).*
4. Click **Save changes**.

### Step 5: Update Route Tables in BOTH VPCs
1. In the left pane, click **Route tables**.
2. Select the route table(s) associated with the active subnets in **Requester VPC** (`Data-Processing-VPC`):
   - Click the **Routes** tab -> **Edit routes** -> **Add route**.
   - **Destination**: Enter the Accepter VPC CIDR (e.g., `10.30.0.0/16`) or specific subnet CIDR.
   - **Target**: Select **Peering Connection** -> choose `pcx-...`.
   - Click **Save changes**.
3. Repeat on the route table(s) associated with the active subnets in **Accepter VPC** (`Data-Extraction-VPC`):
   - **Destination**: Enter the Requester VPC CIDR (`10.20.0.0/16`).
   - **Target**: Select **Peering Connection** -> choose `pcx-...`.
   - Click **Save changes**.
   *(Why: Return packets need an explicit route back across `pcx-...`; updating only one VPC results in asymmetric routing timeouts.)*

### Step 6: Update Security Groups and NACLs
1. Open **Security groups** in the VPC console.
2. Locate the target resource Security Group (e.g., `RDS-Postgres-SG` in `Data-Processing-VPC`):
   - Click **Edit inbound rules** -> **Add rule**.
   - **Type**: `PostgreSQL` (`TCP 5432`).
   - **Source**: In `us-east-1` (same region), you can enter the peer Security Group ID (`sg-...` of `DataExtractionAPP`) **or** the peer subnet/VPC CIDR (`10.30.0.0/16`). *(For cross-region peering, you MUST use the peer CIDR—SG IDs from another region are unsupported.)*
   - Click **Save rules**.
3. Verify the client Security Group's **Outbound rules** allow `TCP 5432` to the RDS Security Group/CIDR, and verify **Network ACLs** on both subnets allow the port + ephemeral return range (`1024-65535`).

---

## 5. AWS CLI: Complete Implementation

### Set Region Context & Verify Identity
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION
```
- **What it does**: Confirms active IAM role (`LabRole` / `HengHaTeamRole`) and account context before mutating VPC routes.
- **Expected output**: JSON containing `UserId`, `Account`, and `Arn`.

### 1. Capture Existing VPC IDs, CIDRs, and Route Table IDs
```bash
VPC_REQ_ID=$(aws ec2 describe-vpcs --region $AWS_REGION \
  --filters "Name=tag:Name,Values=Data-Processing-VPC" \
  --query 'Vpcs[0].VpcId' --output text)

VPC_REQ_CIDR=$(aws ec2 describe-vpcs --region $AWS_REGION \
  --vpc-ids $VPC_REQ_ID --query 'Vpcs[0].CidrBlock' --output text)

VPC_ACC_ID=$(aws ec2 describe-vpcs --region $AWS_REGION \
  --filters "Name=tag:Name,Values=Data-Extraction-VPC" \
  --query 'Vpcs[0].VpcId' --output text)

VPC_ACC_CIDR=$(aws ec2 describe-vpcs --region $AWS_REGION \
  --vpc-ids $VPC_ACC_ID --query 'Vpcs[0].CidrBlock' --output text)

echo "Req: $VPC_REQ_ID ($VPC_REQ_CIDR) | Acc: $VPC_ACC_ID ($VPC_ACC_CIDR)"
```
- **What it does**: Dynamically fetches VPC IDs and primary IPv4 CIDR blocks without hardcoding.
- **Parameters**: `--filters` matches the `Name` tag; `--query` extracts scalar text for shell variable reuse (`<VPC_REQ_ID>`, `<VPC_ACC_ID>`).
- **Pre-flight overlap check**: Verify `$VPC_REQ_CIDR` and `$VPC_ACC_CIDR` do not overlap before creating the peering connection!

### 2. Ensure DNS Support & DNS Hostnames Are Enabled on Both VPCs
```bash
aws ec2 modify-vpc-attribute --vpc-id $VPC_REQ_ID --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $VPC_REQ_ID --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $VPC_ACC_ID --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $VPC_ACC_ID --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION
```
- **What it does**: Enables VPC-level DNS resolution and public/private DNS hostname assignment.
- **Parameters**: `--enable-dns-support` and `--enable-dns-hostnames` must be issued in separate CLI calls (AWS EC2 API constraint).

### 3. Create (Request) the VPC Peering Connection
```bash
PCX_ID=$(aws ec2 create-vpc-peering-connection \
  --vpc-id $VPC_REQ_ID \
  --peer-vpc-id $VPC_ACC_ID \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=proc-to-extract-peering},{Key=env,Value=wsc2024}]' \
  --query 'VpcPeeringConnection.VpcPeeringConnectionId' --output text)

echo "Created Peering ID: $PCX_ID"
```
- **What it does**: Initiates a peering request from `$VPC_REQ_ID` to `$VPC_ACC_ID`.
- **Parameters**:
  - `--vpc-id`: Requester VPC ID.
  - `--peer-vpc-id`: Accepter VPC ID.
  - *(Cross-account/Cross-region)*: Add `--peer-owner-id <12_DIGIT_ACCOUNT_ID>` and `--peer-region <TARGET_REGION>`.
- **Expected output**: `Created Peering ID: pcx-0123456789abcdef0` (capture `<PCX_ID>`).

### 4. Accept the VPC Peering Connection & Wait Until Active
```bash
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id $PCX_ID \
  --region $AWS_REGION

aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids $PCX_ID \
  --region $AWS_REGION \
  --query 'VpcPeeringConnections[0].Status'
```
- **What it does**: Transitions `$PCX_ID` from `pending-acceptance` to `active`. *(If cross-account/cross-region, run this in the Accepter account and target Accepter `--region`.)*
- **Expected output**:
```json
{
    "Code": "active",
    "Message": "Active"
}
```

### 5. Enable Remote Private DNS Resolution on Both Sides
```bash
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id $PCX_ID \
  --requester-peering-connection-options '{"AllowDnsResolutionFromRemoteVpc":true}' \
  --accepter-peering-connection-options '{"AllowDnsResolutionFromRemoteVpc":true}' \
  --region $AWS_REGION
```
- **What it does**: Allows private IP resolution of peer public DNS hostnames across `$PCX_ID`.
- **Note**: For cross-account peering, the Requester runs only `--requester-peering-connection-options` and the Accepter runs only `--accepter-peering-connection-options` in their own account.

### 6. Add Bidirectional Routes in Both VPC Route Tables
```bash
# Find all non-main or specific private route tables in each VPC
RT_REQ_ID=$(aws ec2 describe-route-tables --region $AWS_REGION \
  --filters "Name=vpc-id,Values=$VPC_REQ_ID" \
  --query 'RouteTables[0].RouteTableId' --output text)

RT_ACC_ID=$(aws ec2 describe-route-tables --region $AWS_REGION \
  --filters "Name=vpc-id,Values=$VPC_ACC_ID" \
  --query 'RouteTables[0].RouteTableId' --output text)

# Add route in Requester RT -> Accepter CIDR
aws ec2 create-route \
  --route-table-id $RT_REQ_ID \
  --destination-cidr-block $VPC_ACC_CIDR \
  --vpc-peering-connection-id $PCX_ID \
  --region $AWS_REGION

# Add return route in Accepter RT -> Requester CIDR
aws ec2 create-route \
  --route-table-id $RT_ACC_ID \
  --destination-cidr-block $VPC_REQ_CIDR \
  --vpc-peering-connection-id $PCX_ID \
  --region $AWS_REGION
```
- **What it does**: Programs bidirectional forwarding routes across `$PCX_ID`.
- **CRITICAL**: If a VPC has multiple private route tables (e.g., per-AZ route tables `Private-RT-1a` and `Private-RT-1b`), loop over **every** private route table that hosts communicating workloads!

### 7. Update Security Groups for Cross-VPC Access
```bash
# Allow TCP 5432 (PostgreSQL) from Accepter Security Group (Same-Region SG Reference)
aws ec2 authorize-security-group-ingress \
  --group-id $RDS_SG_ID \
  --protocol tcp \
  --port 5432 \
  --source-group $EXTRACTION_APP_SG_ID \
  --region $AWS_REGION

# OR allow from Accepter VPC CIDR (Required for Cross-Region Peering)
aws ec2 authorize-security-group-ingress \
  --group-id $RDS_SG_ID \
  --protocol tcp \
  --port 5432 \
  --cidr $VPC_ACC_CIDR \
  --region $AWS_REGION
```
- **Parameters**: `--source-group` works across peered VPCs **only in the same region**. Use `--cidr` for cross-region peering.

### 8. Verify & Clean Up (Teardown Order)
```bash
# Verify active routes
aws ec2 describe-route-tables --route-table-ids $RT_REQ_ID $RT_ACC_ID --region $AWS_REGION \
  --query 'RouteTables[].Routes[?VpcPeeringConnectionId!=`null`]'

# Cleanup: Delete routes FIRST or AFTER deleting peering (to avoid blackhole routes)
aws ec2 delete-route --route-table-id $RT_REQ_ID --destination-cidr-block $VPC_ACC_CIDR --region $AWS_REGION
aws ec2 delete-route --route-table-id $RT_ACC_ID --destination-cidr-block $VPC_REQ_CIDR --region $AWS_REGION
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id $PCX_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
Amazon VPC Peering is a **continuously AWS-managed control-plane and hyperplane forwarding construct**—it has **no virtual instances, ENIs, or start/stop/reboot states** (unlike EC2, RDS, or NAT appliances).

| Lifecycle State | Trigger / Transition | Operational Impact |
|---|---|---|
| `initiating-request` | `create-vpc-peering-connection` called | Control plane validates VPC existence and CIDR non-overlap. |
| `pending-acceptance` | Request validated | Awaits Accepter approval. **Automatically transitions to `expired` after 7 days (168 hours)** if unaccepted. |
| `provisioning` | `accept-vpc-peering-connection` called | AWS programs hyperplane mappings (usually completes in seconds). |
| `active` | Provisioning complete | Ready to forward traffic **only after** both VPC route tables and SGs are updated. |
| `rejected` | `reject-vpc-peering-connection` called by Accepter | Permanent terminal state; must create a new peering request if needed later. |
| `failed` | Overlapping CIDRs or invalid cross-account parameters | Connection fails during initiation/provisioning; inspect `Status.Message`. |
| `deleting` -> `deleted` | `delete-vpc-peering-connection` called by either side | Traffic drops immediately; remaining route table entries turn into **`blackhole`** state until manually deleted. |

**Modifying Traffic Behavior Without Deleting**: You cannot "pause" or "stop" a peering connection. To temporarily disable traffic across an active peering connection, remove the peering routes from the subnet route table(s) or restrict the Security Group rules; re-add them to re-enable flow.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    subgraph ExtractVPC["Data-Extraction-VPC (10.30.0.0/16)"]
        AppE["DataExtractionAPP (EC2/ECS)"]
        SGE["Extraction-SG"]
    end

    subgraph ProcVPC["Data-Processing-VPC (10.20.0.0/16)"]
        RDS["RDS PostgreSQL (DataProcessingAPP)"]
        SGR["RDS-SG (Port 5432 <- Extraction-SG)"]
    end

    subgraph EFS_VPC["Workload-VPC-B (10.40.0.0/16)"]
        ECSB["ECS Task B"]
    end

    subgraph EFS_A["Shared-VPC-A (10.50.0.0/16)"]
        EFSMT["EFS Mount Target (Port 2049)"]
    end

    AppE -->|"pcx-proc-ext (Private DNS -> 10.20.x.x:5432)"| RDS
    ECSB -->|"pcx-ab (TCP 2049 NFSv4)"| EFSMT
```

### Integration 1: Cross-VPC Amazon RDS PostgreSQL Access (`WSC2024 Day 1`)
- **Source -> Destination**: `DataExtractionAPP` (EC2/ECS in `Data-Extraction-VPC`) -> PostgreSQL RDS instance (in `Data-Processing-VPC`).
- **Purpose**: Allow Stage 3 binary (`DataExtractionAPP`) to query preprocessed anomaly messages from `DataProcessingAPP` table without public RDS exposure (`PubliclyAccessible=false`).
- **Prerequisites**: Non-overlapping CIDRs; active `pcx-...` with `AllowDnsResolutionFromRemoteVpc=true` on both sides so the RDS endpoint (`mydb.xxxx.us-east-1.rds.amazonaws.com`) resolves to RDS's private IP (`10.20.x.x`) instead of failing DNS or resolving externally.
- **IAM & Network**: No IAM cross-VPC policy needed for TCP connection (standard RDS DB password or IAM DB auth); `TCP 5432` allowed inbound on `RDS-SG` from `Extraction-SG` (same region) or `10.30.0.0/16`; bidirectional routes in both VPCs' private route tables.
- **Testing**: From `DataExtractionAPP` via SSM Session Manager:
  ```bash
  nslookup <RDS_ENDPOINT>           # Must return 10.20.x.x (private IP!)
  nc -zv <RDS_ENDPOINT> 5432        # Must return succeeded!
  ```
- **Troubleshooting**: If `nslookup` returns a public IP or `NXDOMAIN`, verify `enableDnsHostnames=true` on `Data-Processing-VPC` and `AllowDnsResolutionFromRemoteVpc=true` on both sides of `pcx-...`.

### Integration 2: Cross-VPC Shared Amazon EFS (`WSC2024 Day 3 Challenge 8` Pattern)
- **Source -> Destination**: Compute/ECS tasks in `VPC-B` (`10.40.0.0/16`) -> EFS Mount Targets in `VPC-A` (`10.50.0.0/16`).
- **Purpose**: Share a single centralized POSIX filesystem across isolated VPCs.
- **Prerequisites & Network**: Active VPC Peering (`pcx-...`); bidirectional routes; **NOTE**: EFS DNS name (`fs-xxx.efs.us-east-1.amazonaws.com`) does NOT resolve across VPC peering reliably via default public DNS unless you mount by **EFS Mount Target IP** directly (`mount -t nfs4 <MOUNT_TARGET_IP>:/ /mnt/efs`) or configure a Route 53 Private Hosted Zone!
- **Security**: `EFS-SG` in `VPC-A` allows Inbound `TCP 2049` (NFS) from `VPC-B` CIDR (`10.40.0.0/16`) or `VPC-B` Task SG ID.
- **Testing**: `nc -zv <EFS_MOUNT_TARGET_IP> 2049` and `df -hT` after mounting.

### Integration 3: Cross-VPC VPC Lambda -> Private EC2 / Internal ALB
- **Source -> Destination**: VPC-attached AWS Lambda (in `Data-Ingestion-VPC`) -> Internal ALB / EC2 API (in `Data-Processing-VPC`).
- **Prerequisites & Network**: Lambda attached to Private Subnets of `Data-Ingestion-VPC`; Peering `pcx-...` active; Lambda's private subnet route table points `<Proc_CIDR> -> pcx-...`; Target VPC route table points `<Ingest_CIDR> -> pcx-...`; Internal ALB SG allows `TCP 80/443` from `Lambda-SG`.

---

## 8. Security and Encryption
- **Encryption in Transit**: VPC Peering encapsulates and encrypts inter-AZ and inter-region AWS network traffic at the physical/network layer on modern AWS Nitro infrastructure, **and** supports TLS/SSL inside application connections (e.g., PostgreSQL `sslmode=require`, HTTPS `TLS 1.3`). Always enforce TLS at the application layer in regulated/competition environments.
- **Encryption at Rest**: Not applicable to the peering link itself (stateless forwarding plane), but downstream targets (RDS KMS, EBS KMS, EFS KMS) must remain encrypted.
- **Security Group Referencing vs. CIDR Least Privilege**:
  - Within `us-east-1`, reference the exact peer **Security Group ID** (`--source-group sg-xxxx`) rather than an entire `/16` peer VPC CIDR whenever possible.
  - Never open `0.0.0.0/0` or SSH (`TCP 22`) on peered subnets (`WSC2024 Day 2 C2`).
- **IAM Least Privilege**: Restrict `ec2:CreateVpcPeeringConnection` and `ec2:AcceptVpcPeeringConnection` using IAM condition keys like `ec2:PeerVpcId` or `aws:PrincipalOrgID` to prevent unauthorized peering to external attacker accounts.

### Security Checklist
- **[Mandatory]** Verify **non-overlapping CIDRs** before peering and reject unexpected cross-account peering requests immediately.
- **[Mandatory]** Restrict Security Group inbound/outbound rules across peered VPCs to specific required ports (e.g., `5432`, `443`, `2049`) and source SG IDs / narrow subnet CIDRs—never `All Traffic` from `0.0.0.0/0`.
- **[Mandatory]** Never allow inbound SSH (`22`) across or outside peered VPCs; use AWS Systems Manager Session Manager instead.
- **[Recommended]** Enable **VPC Flow Logs** on **both** peered VPCs (`ALL` traffic) so dropped cross-VPC packets (`REJECT`) are visible in CloudWatch Logs.
- **[Recommended]** Use **VPC Reachability Analyzer** before deploying application binaries to verify SG, NACL, and Route Table alignment across `pcx-...`.
- **[Optional]** Restrict IAM peering permissions with `aws:ResourceTag` or `aws:PrincipalOrgID` conditions in multi-account organizations.
- **[Competition-Specific]** On **WSC2024 Day 1**, create peering **between the existing 3 VPCs** (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`) without creating any new VPCs, modifying IGWs, or breaking `Criteria B1 (Does VPC Peering exist)`.

---

## 9. Monitoring
VPC Peering does not emit dedicated per-peering CloudWatch namespace metrics (because it has no gateway appliance bottleneck), so observability relies on **VPC Flow Logs**, **EC2/ENI metrics**, **CloudTrail**, and **VPC Reachability Analyzer**.

| Signal Source | What to Monitor | Actionable Use |
|---|---|---|
| **VPC Flow Logs** | `action = "REJECT"`, `srcaddr`, `dstaddr`, `dstport`, `pkt-srcaddr` | Confirms whether cross-VPC traffic is reaching the destination ENI and getting dropped by SG/NACL, or never arriving (route issue). |
| **AWS CloudTrail** | `CreateVpcPeeringConnection`, `AcceptVpcPeeringConnection`, `DeleteVpcPeeringConnection`, `CreateRoute`, `DeleteRoute` | Audits unauthorized peering creation, silent deletions, or blackhole-inducing route changes. |
| **Amazon CloudWatch Alarms** | Metric filter on VPC Flow Logs for sudden spikes in `REJECT` count to DB port (`5432`) -> SNS Topic notification | Alerts operators immediately if a deployment breaks Security Group rules across peered VPCs. |
| **VPC Reachability Analyzer** | Path from source ENI (`DataExtractionAPP`) to destination ENI (`RDS`) | Proves exact hop-by-hop routing across `pcx-...` and highlights missing return routes or SG blocks. |
| **AWS Network Manager / Transit Monitor** | Not applicable to Peering (use when migrated to TGW). | — |

---

## 10. Verification

### 1. Console Checks
1. **VPC -> Peering connections**: Confirm **Status** = **Active** (green), **DNS** tab shows **Requester DNS resolution** = **Enabled** and **Accepter DNS resolution** = **Enabled**.
2. **VPC -> Route tables**: Check **both** VPCs' active subnet route tables for `<Peer_CIDR> -> pcx-...` with status **Active** (NOT **Blackhole**).

### 2. CLI Verification Commands
```bash
# 1. Confirm Peering Connection is active and DNS options are enabled
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids $PCX_ID --region $AWS_REGION \
  --query 'VpcPeeringConnections[0].{Id:VpcPeeringConnectionId,Status:Status.Code,ReqDNS:RequesterVpcInfo.PeeringOptions.AllowDnsResolutionFromRemoteVpc,AccDNS:AccepterVpcInfo.PeeringOptions.AllowDnsResolutionFromRemoteVpc}'

# 2. Check for any blackhole routes across all route tables in the region
aws ec2 describe-route-tables --region $AWS_REGION \
  --query 'RouteTables[].Routes[?State==`blackhole`]'

# 3. Run VPC Reachability Analyzer between two ENIs across the peering connection
PATH_ID=$(aws ec2 create-network-insights-path \
  --source $SOURCE_ENI_ID --destination $DEST_ENI_ID \
  --protocol tcp --destination-port 5432 --region $AWS_REGION \
  --query 'NetworkInsightsPath.NetworkInsightsPathId' --output text)

ANALYSIS_ID=$(aws ec2 start-network-insights-analysis \
  --network-insights-path-id $PATH_ID --region $AWS_REGION \
  --query 'NetworkInsightsAnalysis.NetworkInsightsAnalysisId' --output text)

aws ec2 describe-network-insights-analyses --network-insights-analysis-ids $ANALYSIS_ID \
  --region $AWS_REGION --query 'NetworkInsightsAnalyses[0].{Status:Status,NetworkPathFound:NetworkPathFound,Explanations:Explanations}'
```
- **Expected Passing Output**:
  - `Status`: `"active"`, `ReqDNS`: `true`, `AccDNS`: `true`
  - `blackhole` array: `[]` (empty)
  - `NetworkPathFound`: `true`

### 3. Live Connectivity Test (Inside VPC via SSM Session Manager)
```bash
# Test DNS resolution (must resolve to private IP 10.x.x.x, NOT public IP!)
dig +short <PEER_RDS_OR_EC2_HOSTNAME>

# Test TCP connectivity
nc -zv <PEER_PRIVATE_IP> 5432
```
- **Failure Indicators**: `nc` hangs (timeout = route table/SG/NACL block) vs `Connection refused` (network reached host, but DB/app daemon isn't listening on that port or bound only to `127.0.0.1`).

---

## 11. Troubleshooting

### Scenario 1: Peering Request Fails or Stuck Due to Overlapping CIDRs (`District M2 B11`, `State M1 S1-11`)
- **Symptom**: `create-vpc-peering-connection` fails or transitions to `failed` with `"The CIDR blocks of the VPCs overlap"` / connectivity fails deterministically between two environments.
- **Diagnosis**: Primary or secondary IPv4/IPv6 CIDRs intersect (e.g., both VPCs use `10.0.0.0/16`, or `10.0.0.0/16` overlaps with `10.0.1.0/24`).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpcs --vpc-ids $VPC_REQ_ID $VPC_ACC_ID --region us-east-1 \
    --query 'Vpcs[].{VpcId:VpcId,Cidr:CidrBlock,Assoc:CidrBlockAssociationSet[].CidrBlock}'
  ```
- **Root Cause**: AWS VPC Peering strictly prohibits overlapping CIDRs; DNS-only changes, extra peering connections, or extra static routes **cannot** bypass CIDR overlap.
- **Fix**: Redesign one VPC with a non-overlapping CIDR (e.g., migrate `VPC-B` to `10.20.0.0/16`), recreate subnets/resources in the new non-overlapping VPC (or attach a non-overlapping secondary CIDR and migrate subnets if feasible), create the peering connection, and update route tables + Security Groups. *(If re-IP is impossible and traffic is client-to-server TCP, replace peering with [AWS PrivateLink](./aws-privatelink.md).)*
- **Verification**: `describe-vpc-peering-connections` returns `Status.Code: active` and `nc -zv` succeeds.

### Scenario 2: Connection Times Out Even Though Peering Status is `active`
- **Symptom**: `pcx-...` shows `active`, SG allows the peer port, yet `curl`/`psql`/`nc` hangs and times out.
- **Diagnosis**: Missing return route in the destination VPC subnet's route table, or route added only to the `main` route table instead of the subnet's explicit private route table.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --region us-east-1 \
    --filters "Name=association.subnet-id,Values=$REQ_SUBNET_ID,$ACC_SUBNET_ID" \
    --query 'RouteTables[].{RT:RouteTableId,Routes:Routes[].{Dst:DestinationCidrBlock,Target:VpcPeeringConnectionId,State:State}}'
  ```
- **Root Cause**: VPC Peering requires explicit routes in **both** VPCs' active subnet route tables (`<Peer_CIDR> -> pcx-...`).
- **Fix**: Run `aws ec2 create-route` on whichever subnet route table is missing the peer CIDR target `$PCX_ID`.
- **Verification**: Re-run Reachability Analyzer (`NetworkPathFound: true`) and `nc -zv`.

### Scenario 3: `VPC-A` Cannot Reach `VPC-C` Through `VPC-B`
- **Symptom**: `VPC-A` (`10.10.0.0/16`) reaches `VPC-B` (`10.20.0.0/16`), and `VPC-B` reaches `VPC-C` (`10.30.0.0/16`), but `VPC-A` -> `VPC-C` times out even after adding `10.30.0.0/16 -> pcx-AB` in `VPC-A`.
- **Diagnosis**: Attempting transitive routing over VPC Peering.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-peering-connections --region us-east-1 \
    --filters "Name=status-code,Values=active" \
    --query 'VpcPeeringConnections[].{Id:VpcPeeringConnectionId,Req:RequesterVpcInfo.VpcId,Acc:AccepterVpcInfo.VpcId}'
  ```
- **Root Cause**: AWS VPC Peering is strictly **non-transitive**; traffic from `VPC-A` destined for `10.30.0.0/16` is dropped at the peering boundary of `VPC-B`.
- **Fix**: Either create a direct peering connection `pcx-AC` between `VPC-A` and `VPC-C` and update both route tables, OR migrate all VPCs to [AWS Transit Gateway](./aws-transit-gateway.md) (`WSC2024 Day 3 Challenge 4`).
- **Verification**: Verify direct `pcx-AC` is `active` and traffic passes directly between `VPC-A` and `VPC-C`.

### Scenario 4: RDS Hostname Resolves to Public IP (or Unreachable) Over Cross-VPC Peering
- **Symptom**: Application in `Data-Extraction-VPC` times out connecting to `mydb.xxxx.us-east-1.rds.amazonaws.com`, and `nslookup` shows a public IP (`54.x.x.x`) instead of `10.20.x.x`.
- **Diagnosis**: `AllowDnsResolutionFromRemoteVpc` is disabled on the peering connection, or `enableDnsHostnames` is disabled on the RDS VPC.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids $PCX_ID --region us-east-1 \
    --query 'VpcPeeringConnections[0].{ReqOpt:RequesterVpcInfo.PeeringOptions,AccOpt:AccepterVpcInfo.PeeringOptions}'
  ```
- **Root Cause**: Without remote private DNS resolution enabled on both sides, Route 53 returns the public DNS A-record instead of the peer private IP.
- **Fix**: Enable `enableDnsSupport` and `enableDnsHostnames` on both VPCs, and run `modify-vpc-peering-connection-options` setting `AllowDnsResolutionFromRemoteVpc=true` for both requester and accepter.
- **Verification**: Wait 60 seconds for DNS cache TTL, re-run `dig +short <RDS_ENDPOINT>`, and confirm it returns `10.20.x.x`.

### Scenario 5: Blackhole Route After Peering Replacement
- **Symptom**: Old peering was deleted and recreated (`pcx-new`), yet traffic still fails.
- **Diagnosis**: Stale route entry still points to deleted `pcx-old` in `blackhole` state.
- **Diagnostic Commands**: `aws ec2 describe-route-tables --region us-east-1 --query 'RouteTables[].Routes[?State==\`blackhole\`]'`
- **Root Cause**: Deleting a peering connection does not automatically remove its static routes from VPC route tables.
- **Fix**: Use `aws ec2 replace-route --route-table-id $RT_ID --destination-cidr-block $PEER_CIDR --vpc-peering-connection-id $PCX_NEW` on all affected route tables.
- **Verification**: Confirm zero `blackhole` routes remain and test `nc -zv`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Component | Pricing | Competition Trap |
|---|---|---|
| **VPC Peering Connection** | **$0.00/hour** (Free to create/maintain) | None—cheaper than TGW (`$0.05/hr/attachment`) for 2–3 VPCs! |
| **Same-AZ Data Transfer** | **$0.00/GB** (Free within same AZ across peered VPCs) | Place high-chatty peered tiers (`DataProcessingAPP` & `RDS`) in the **same AZ** when single-AZ cost-optimized, or keep AZ-local routing! |
| **Cross-AZ Data Transfer** | **$0.01/GB** egress + **$0.01/GB** ingress (`$0.02/GB` total per cross-AZ hop) | Cross-AZ traffic between peered VPCs incurs `$0.01/GB` on each side. |
| **Inter-Region Data Transfer** | **$0.02/GB** outbound from `us-east-1` | Avoid unintended cross-region peering; keep all competition builds in `us-east-1`. |

### Safe Dependency-Ordered Cleanup
1. **Update or remove Security Group rules** referencing the peer SG ID (`sg-...`) — *Note: AWS blocks deleting a Security Group if another VPC's SG still references it!*
2. **Delete peering routes** in both VPC route tables (`delete-route` for `<Peer_CIDR>`).
3. **Delete the peering connection**: `aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id $PCX_ID --region us-east-1`.

---

## 13. Competition Quick Notes
- **IndiaSkills (`District M2 B11`, `State M1 S1-11`)**: Overlapping CIDRs **cannot** be fixed by DNS, extra peering connections, or static routes—you MUST assign a non-overlapping CIDR to one VPC, update routes, and update Security Groups.
- **WSC2024 Day 1 (`UnicornTech`)**:
  - **Do NOT create extra VPCs** and **do NOT modify existing IGWs**.
  - Peer the pre-existing `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` cleanly in `us-east-1` (`B1: Does VPC Peering exist = 1.00 mark`).
  - Remember non-transitivity: if `Data-Ingestion-VPC` needs to talk to `Data-Extraction-VPC` directly, it needs its own `pcx-...`; otherwise peer `Ingestion<->Processing` and `Processing<->Extraction` (or full 3-way mesh = 3 `pcx` connections!).
- **Rapid 60-Second CLI Sequence**:
  ```bash
  PCX=$(aws ec2 create-vpc-peering-connection --vpc-id $V1 --peer-vpc-id $V2 --region us-east-1 --query 'VpcPeeringConnection.VpcPeeringConnectionId' --output text)
  aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX --region us-east-1
  aws ec2 modify-vpc-peering-connection-options --vpc-peering-connection-id $PCX --requester-peering-connection-options '{"AllowDnsResolutionFromRemoteVpc":true}' --accepter-peering-connection-options '{"AllowDnsResolutionFromRemoteVpc":true}' --region us-east-1
  aws ec2 create-route --route-table-id $RT1 --destination-cidr-block $CIDR2 --vpc-peering-connection-id $PCX --region us-east-1
  aws ec2 create-route --route-table-id $RT2 --destination-cidr-block $CIDR1 --vpc-peering-connection-id $PCX --region us-east-1
  ```
- **Evaluation Checklist**: Active `pcx-...` status | Non-overlapping CIDRs | Bidirectional route tables updated | Same-region SG rules (no `0.0.0.0/0` or `SSH 22`) | Remote DNS enabled | VPC Flow Logs enabled.

---

## 14. Official References
- [Amazon VPC Peering User Guide](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [VPC Peering Configurations & Invalid Configurations (Non-Transitive / Overlapping CIDRs)](https://docs.aws.amazon.com/vpc/latest/peering/invalid-peering-configurations.html)
- [Work with VPC Peering Connections (DNS Resolution & Route Tables)](https://docs.aws.amazon.com/vpc/latest/peering/working-with-vpc-peering.html)
- [AWS CLI Reference — `create-vpc-peering-connection`](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-peering-connection.html)
- [VPC Peering Quotas & Limitations](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-quotas.html)
