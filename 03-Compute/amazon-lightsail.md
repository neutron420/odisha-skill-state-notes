# Amazon Lightsail

## 1. Introduction

**Amazon Lightsail** is a simplified, fixed-price Virtual Private Server (VPS) and lightweight cloud hosting service engineered for developers, small businesses, students, and standalone web workloads requiring predictable flat monthly billing without complex VPC networking, IAM policies, or Elastic Load Balancing configuration. Each Lightsail bundle packages compute (**vCPU + RAM**), **SSD storage**, **generous outbound data transfer** (`1 TB` to `7 TB/month` included), a **firewall**, **DNS management**, and a **Static IP** (free while attached) into one flat monthly fee. Beyond VPS instances, Lightsail also provides fixed-price **Container Services**, **Managed Databases** (MySQL/PostgreSQL), **Object Storage**, **Load Balancers**, and **CDN Distributions**.

### Real-World & Competition Use Cases
- **Predictable Fixed-Budget Hosting & Egress-Heavy Blogs**: Host WordPress, LAMP, Nginx, or Node.js websites where predictable `$5`–`$24/month` billing and `1 TB–5 TB` bundled outbound transfer dramatically undercut raw EC2 egress (`$0.09/GB`).
- **Simple Containerized API Without ECS/EKS Overhead**: Deploy a Docker container image onto a **Lightsail Container Service** (`micro`/`small` power) with an automatic TLS HTTPS endpoint in under 3 minutes.
- **Hybrid Transition via Lightsail VPC Peering**: Connect a legacy Lightsail web node in `us-east-1` privately to an RDS database or S3/internal service inside the Region's **Default VPC** using **Lightsail VPC Peering**.

### Advantages & Disadvantages
- **Advantages**: Flat predictable monthly pricing (starting around `$3.50`–`$5/month` Linux, `$8`–`$12/month` Windows); includes massive outbound bandwidth (`1–7 TB/mo`); instant 1-click OS + app blueprints (WordPress, Ubuntu 24.04, Amazon Linux 2023); zero VPC/Route Table/IGW setup required; simple browser SSH terminal.
- **Disadvantages**: Runs inside an AWS-managed shadow **Lightsail VPC** rather than your custom VPCs; **no direct IAM Instance Profiles** on Lightsail VMs (cannot natively assume an IAM role via IMDS without custom credentials/IAM roles setup via Lightsail bucket/container IAM or STS); **no custom Subnets, NACLs, Security Group-to-Security Group chaining, VPC Flow Logs, or AWS WAF attachment**; **Lightsail VPC Peering ONLY connects to the Region's Default VPC** (cannot peer to custom VPCs!); no true Auto Scaling Groups (manual scaling via snapshot -> larger bundle).

### When to Use vs. When NOT to Use (Lightsail vs. EC2 / ECS)

| Evaluation Dimension | Choose **Amazon Lightsail** | Choose **Amazon EC2 / ASG / ECS Fargate** |
|---|---|---|
| **Architecture Complexity** | Single VPS, WordPress, small DB, simple container | Multi-tier custom VPC (Public + Private App + Private DB Subnets) |
| **Billing Preference** | Fixed flat monthly bundle + `1–7 TB` egress included | Granular per-second compute, Spot discounts (`70–90%`), Reserved Instances |
| **Auto Scaling & HA** | Manual vertical resizing; fixed container scale `1–20` | Dynamic Target Tracking / Step Auto Scaling across Multi-AZs |
| **Security & Compliance** | Basic IP/port firewall; no WAF/SG-chaining/Flow Logs | SG-to-SG chaining, KMS CMKs, IAM Instance Profiles, SSM, GuardDuty, WAF |
| **WorldSkills / IndiaSkills** | **Avoid** unless specifically asked (fails Private Subnet/IAM/VPC rules!) | **Mandatory** for competition Multi-AZ & Zero-Public-IP architectures |

---

## 2. Architecture

Lightsail abstracts underlying EC2 instances, EBS SSD disks, and networking inside an AWS-managed **Lightsail VPC** (`172.26.0.0/16` in `us-east-1`) separate from your account's standard Amazon VPCs. Traffic reaches Lightsail instances through an AWS-managed gateway and instance-level stateful **Lightsail Firewall**, while optional **Lightsail VPC Peering** bridges the Lightsail VPC exclusively to your **Default Amazon VPC**.

```mermaid
flowchart LR
    User["Internet Client"] -->|"HTTPS 443 / HTTP 80"| DNS["Lightsail DNS / Route 53"]
    DNS -->|"Static IP or Managed Endpoint"| LS_LB["Lightsail Load Balancer (Optional TLS) or Direct Instance"]

    subgraph LS_VPC["AWS-Managed Lightsail VPC (us-east-1 Shadow Network)"]
        LS_LB -->|"HTTP 80"| VPS["Lightsail VPS Instance (Stateful Firewall + SSD Disk)"]
        VPS -->|"Port 5432 / 3306"| LS_DB["Lightsail Managed Database (Single or Multi-AZ)"]
        CS["Lightsail Container Service (Auto HTTPS Endpoint)"]
    end

    LS_VPC <-->|"Lightsail VPC Peering (ONLY to Default VPC)"| DefVPC["Account Default VPC (us-east-1)"]
    DefVPC -.->|"Private Access to Default VPC Resources"| RDS_EC2["Default VPC EC2 / RDS"]
```

### Internal Components & Critical Networking Constraints

1. **Lightsail Instances (Bundles & Blueprints)**:
   - **Blueprints**: **OS-only** (`Amazon Linux 2023`, `Ubuntu 24.04 LTS`, `Debian`, `Windows Server`) or **Apps + OS** (`WordPress`, `LAMP`, `Nginx`, `Node.js`, `Plesk`, `Django`).
   - **Bundles**: Tiered bundles pairing fixed `vCPU`, `RAM` (`512 MB` to `32 GB`), `SSD` (`20 GB` to `640 GB`), and **monthly data transfer quota** (`1 TB` to `7 TB` outbound). **Dual-stack (IPv4 + IPv6)** or **IPv6-only** plans (cheapest `$3.50/mo` Linux option!).
2. **Lightsail VPC Peering (`peer-vpc`)**:
   - Disabled by default (`Lightsail` cannot talk privately to standard VPC resources).
   - Enabling VPC Peering in `us-east-1` links the hidden **Lightsail VPC** ONLY to **`us-east-1`'s Default VPC** (`IsDefault: true`) and automatically injects route table entries between them.
   - **CRITICAL LIMITATION**: If you deleted the Default VPC in `us-east-1`, VPC peering fails (`create-default-vpc` needed)! Furthermore, Lightsail **cannot peer directly with a custom non-default VPC (`10.0.0.0/16`)**, and VPC Peering is **non-transitive** (cannot hop `Lightsail -> Default VPC -> Custom VPC`).
3. **Lightsail Container Services**:
   - Deploy Docker images (`Docker Hub` or `Amazon ECR` via IAM pull permissions or local `lightsailctl` push) across `power` sizes (`nano`, `micro`, `small`, `medium`, `large`, `xlarge`) and `scale` (`1`–`20` nodes). Includes an auto-provisioned `*.cs.amazonlightsail.com` HTTPS endpoint with TLS termination!
4. **Lightsail Managed Databases**:
   - Dedicated fixed-price MySQL 8 or PostgreSQL 15/16 plans (`$15/month` Standard Single-AZ or `$30/month` High Availability Multi-AZ standby), automatic 7-day snapshots + PITR, and TLS encrypted connections. Can toggle **Public mode** OFF so only resources inside the Lightsail VPC (or peered Default VPC) connect!
5. **Networking & Storage Add-ons**:
   - **Static IPs**: Free while attached to a running/stopped Lightsail instance (`$0.005/hr` if **unattached**!).
   - **Lightsail Firewall**: Stateful allowlist by IP/CIDR + Protocol + Port (`TCP 22`, `80`, `443`). Note: Lightsail does NOT support Security Group ID references or outbound egress firewalls (all outbound traffic from Lightsail instances is allowed).

---

## 3. Prerequisites

1. **AWS Account & IAM Permissions**:
   - Operator role (`LabRole` / `HengHaTeamRole`) requires `lightsail:*` plus `ec2:DescribeVpcs` and `ec2:ModifyVpcAttribute` / route permissions if enabling `peer-vpc`.
   - *Lab/Competition Note*: Some restricted AWS Academy / Cloud Raiser competition roles explicitly **deny `lightsail:*`** or discourage Lightsail in favor of custom VPC EC2/ECS builds—check IAM permissions before attempting!
2. **Default Region**: **`us-east-1` (`N. Virginia`)** (note: Lightsail maintains its own isolated Availability Zones `us-east-1a`..`us-east-1f` per Region).
3. **Peering Prerequisite (If Connecting to AWS Resources)**:
   - The **Default VPC** in `us-east-1` must exist (`aws ec2 describe-vpcs --filters Name=is-default,Values=true`) and must **not** have an overlapping CIDR with Lightsail (`172.26.0.0/16`).
4. **Local Tools**: AWS CLI v2 (`aws lightsail ...`), plus optional `lightsailctl` plugin if pushing local Docker images directly to Lightsail Container Services.

---

## 4. AWS Console: Complete Implementation

### Task A: Launch a Lightsail Instance, Attach Static IP & Configure Firewall (`us-east-1`)

1. Open AWS Console -> search **`Lightsail`** (opens the dedicated simplified Lightsail Portal at `lightsail.aws.amazon.com`).
2. Verify Region at top-right or inside **Create instance** is **`Virginia (us-east-1)`**.
3. **Instances** tab -> click **Create instance**.
4. **Select your instance location**: Confirm **Virginia (`us-east-1`)**, Zone `A` (click **Change AWS Region and Availability Zone** if needed).
5. **Pick your instance image**:
   - Platform: **Linux/Unix**.
   - Blueprint: **OS Only** -> **Amazon Linux 2023** (or **Ubuntu 24.04 LTS**, or **Apps + OS -> WordPress**).
6. **Optional — Add launch script**: Expand **+ Add launch script** and paste bash startup script (e.g., `dnf install -y nginx && systemctl enable --now nginx`).
7. **SSH key pair**: Use default key or download a dedicated custom `.pem` key (also accessible anytime via the built-in browser SSH terminal!).
8. **Enable Automatic Snapshots**: Optionally check **Enable automatic snapshots** (saves daily backups at fixed `$0.05/GB-month` snapshot cost).
9. **Choose your instance plan**:
   - Select **Dual-stack (IPv4 + IPv6)** (or IPv6-only if no IPv4 needed) -> pick e.g. **`$5 USD/mo`** (`512 MB RAM`, `2 vCPU`, `20 GB SSD`, `1 TB Transfer`) or **`$12 USD/mo`** (`2 GB RAM`, `2 vCPU`, `60 GB SSD`, `3 TB Transfer`).
10. **Identify your instance**: Name **`web-sandbox-01`**; add key-value tags (`env=sandbox`, `owner=team`) -> click **Create instance**.
11. **Attach Static IP & Lock Down Firewall**:
    - Click `web-sandbox-01` -> **Networking** tab -> **Attach static IP** -> Name `web-sandbox-ip` -> **Create and attach**. *(Without a Static IP, stopping and starting a Lightsail instance changes its public IPv4!)*
    - Under **IPv4 Firewall** -> click **+ Add rule** -> add **HTTPS (`TCP 443`)** from `Any IP` (or restrict HTTP `80`); click **Edit/Restrict** on **SSH (`TCP 22`)** and check **Restrict to IP address** (`<YOUR_PUBLIC_IP>/32`) — **NEVER leave SSH open to `0.0.0.0/0`!**

### Task B: Enable Lightsail VPC Peering (to Default VPC) & Deploy Managed DB / Container Service

1. **VPC Peering**: Lightsail Home -> top-right **Account** dropdown -> **Account** -> **Advanced** tab -> check **Enable VPC peering** under **`Virginia (us-east-1)`**. *(Verify Default VPC exists in `us-east-1`!)*
2. **Managed Database**: Lightsail Home -> **Databases** -> **Create database** -> Select **PostgreSQL** (`16`) -> **Standard** (or **High Availability** Multi-AZ) -> **`$15/mo`** plan -> Name `ls-app-db` -> **Create database**. Once created, go to **Networking** tab and disable **Public mode** (`Only Lightsail / peered VPC`).
3. **Container Service**: Lightsail Home -> **Containers** -> **Create container service** -> Power: **Micro (`$10/mo`)**, Scale: `1`, Name `ls-api-svc` -> **Set up deployment** -> specify public image (`nginx:latest` or ECR image), open port `80`, set **Public endpoint** -> **Create container service**.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Context Variables & Create Lightsail VPS Instance

```bash
export AWS_REGION="us-east-1"

# 1. Inspect available blueprints & bundles (optional discovery)
aws lightsail get-blueprints --region $AWS_REGION \
  --query 'blueprints[?isActive==`true`].{Id:blueprintId,Name:name,Platform:platform}' --output table | head -n 20
aws lightsail get-bundles --region $AWS_REGION \
  --query 'bundles[?isActive==`true` && supportedPlatforms[0]==`LINUX_UNIX`].{Id:bundleId,Price:price,RAM:ramSizeInGb,vCPU:cpuCount,Disk:diskSizeInGb,TransferGB:transferPerMonthInGb}' --output table | head -n 15

# 2. Create Lightsail Instance with User Data installing Nginx
aws lightsail create-instances \
  --instance-names web-sandbox-01 \
  --availability-zone us-east-1a \
  --blueprint-id amazon_linux_2023 \
  --bundle-id micro_3_0 \
  --user-data '#!/bin/bash
dnf install -y nginx
echo "<h1>Lightsail Healthy</h1>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx' \
  --tags key=env,value=sandbox key=owner,value=team \
  --region $AWS_REGION

# Wait ~30s until instance enters 'running' state
sleep 30
aws lightsail get-instance-state --instance-name web-sandbox-01 --region $AWS_REGION
```
- **Parameters explained**:
  - `--blueprint-id amazon_linux_2023`: Uses official Amazon Linux 2023 OS-only image.
  - `--bundle-id micro_3_0`: `1 GB RAM`, `2 vCPU`, `40 GB SSD`, `2 TB transfer` (`~$7/mo` dual-stack; inspect `get-bundles` to confirm exact active bundle ID in `us-east-1`).
- **Expected output**: `get-instance-state` returns `{"state": {"code": 16, "name": "running"}}`.

### Step 2: Allocate/Attach Static IP & Harden Firewall (`put-instance-public-ports`)

```bash
# 1. Allocate & Attach Static IP (free while attached!)
aws lightsail allocate-static-ip --static-ip-name web-sandbox-ip --region $AWS_REGION
aws lightsail attach-static-ip --static-ip-name web-sandbox-ip --instance-name web-sandbox-01 --region $AWS_REGION

export LS_PUBLIC_IP=$(aws lightsail get-static-ip --static-ip-name web-sandbox-ip \
  --query 'staticIp.ipAddress' --output text --region $AWS_REGION)
echo "Lightsail Static IP: $LS_PUBLIC_IP"

# 2. Replace default Firewall rules (Allow HTTP 80, HTTPS 443; restrict SSH 22 to your IP only!)
export MY_ADMIN_CIDR="203.0.113.10/32" # Replace with your actual workstation /32 IP!
aws lightsail put-instance-public-ports \
  --instance-name web-sandbox-01 \
  --port-infos \
    "fromPort=80,toPort=80,protocol=tcp,cidrs=0.0.0.0/0" \
    "fromPort=443,toPort=443,protocol=tcp,cidrs=0.0.0.0/0" \
    "fromPort=22,toPort=22,protocol=tcp,cidrs=${MY_ADMIN_CIDR}" \
  --region $AWS_REGION
```
- **Parameters explained**:
  - `put-instance-public-ports` **overwrites the entire port list atomically**, ensuring SSH `22` is never accidentally left open to `0.0.0.0/0`!
- **Expected output**: Captures **`$LS_PUBLIC_IP`**; instance responds immediately on `http://${LS_PUBLIC_IP}`.

### Step 3: Create Lightsail Container Service & Deployment

```bash
# 1. Provision fixed-price Container Service (micro power, 1 node)
aws lightsail create-container-service \
  --service-name ls-api-svc \
  --power micro \
  --scale 1 \
  --tags key=env,value=sandbox \
  --region $AWS_REGION

# Poll until State == READY (~2-3 minutes)
aws lightsail get-container-services --service-name ls-api-svc \
  --query 'containerServices[0].{State:state,URL:url}' --region $AWS_REGION

# 2. Deploy Container Image with Managed Public HTTPS Endpoint
aws lightsail create-container-service-deployment \
  --service-name ls-api-svc \
  --containers '{"web":{"image":"public.ecr.aws/nginx/nginx:latest","ports":{"80":"HTTP"}}}' \
  --public-endpoint '{"containerName":"web","containerPort":80,"healthCheck":{"healthyThreshold":2,"unhealthyThreshold":2,"timeoutSeconds":5,"intervalSeconds":10,"path":"/","successCodes":"200-399"}}' \
  --region $AWS_REGION
```
- **Expected output**: Provisioning creates an HTTPS URL `https://ls-api-svc.<random>.us-east-1.cs.amazonlightsail.com` with valid AWS-managed TLS certificate!

### Step 4: Create Managed PostgreSQL Database & Enable VPC Peering

```bash
# 1. Create Fixed-Price Lightsail Managed PostgreSQL Database
aws lightsail create-relational-database \
  --relational-database-name ls-app-db \
  --availability-zone us-east-1a \
  --relational-database-blueprint-id postgres_16 \
  --relational-database-bundle-id micro_2_0 \
  --master-database-name appdb \
  --master-username dbadmin \
  --master-user-password "<STRONG_DB_PASSWORD>" \
  --no-publicly-accessible \
  --tags key=env,value=sandbox \
  --region $AWS_REGION

# 2. Enable Lightsail VPC Peering to Default VPC in us-east-1
aws lightsail peer-vpc --region $AWS_REGION
aws lightsail is-vpc-peered --region $AWS_REGION
```
- **Expected output**: `is-vpc-peered` returns `{"isPeered": true}` once peered with `us-east-1`'s Default VPC!

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Lightsail runs stateful compute instances, containers, and databases billed on fixed monthly/hourly plans:

1. **Instances (`stop-instance`, `start-instance`, `reboot-instance`)**:
   - **Important Billing Note**: Unlike EC2 where stopping an instance stops hourly compute charges (paying only EBS), **a `Stopped` Lightsail instance STILL accrues its full fixed monthly bundle charge** while reserving your capacity, SSD, and IP allocation! To stop paying for an unused Lightsail instance, create a **Snapshot** (`create-instance-snapshot`) and **Delete** the instance (`delete-instance`)!
   - **Dynamic IP Behavior**: Stopping and starting an instance *without* a Static IP assigns a new dynamic public IPv4 address. With an attached Static IP, the IP stays preserved.
2. **Container Services (`update-container-service --is-disabled`)**:
   - Set `--is-disabled` (`true`/`false`) to temporarily pause public traffic and deployment activity, or delete the service when idle (`delete-container-service`) because disabled Container Services still incur node reservation fees.
3. **Managed Databases (`stop-relational-database`, `start-relational-database`, `reboot-relational-database`)**:
   - Can be stopped for up to **7 consecutive days** (AWS auto-starts stopped DBs after 7 days for maintenance patching!). Like instances, stopped Lightsail DBs continue flat plan billing until deleted.
4. **Snapshot & Scale Up**:
   - Lightsail cannot resize an instance in-place. To scale vertically (`$5 -> $20` bundle), stop the instance cleanly -> take a **Snapshot** -> **`create-instances-from-snapshot`** onto the larger `--bundle-id` -> reattach Static IP -> delete old instance!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    LS_Web["Lightsail Instance (172.26.x.x)"] -->|"Private Peering Route"| LS_Peering["Lightsail VPC Peering (us-east-1)"]
    LS_Peering -->|"Default VPC Route Table"| Def_RDS["Amazon RDS / EC2 in Default VPC"]
    LS_Web -->|"Lightsail Bucket Keys / IAM"| S3["Lightsail Object Storage or Amazon S3"]
    R53["Amazon Route 53 Alias / A Record"] -->|"Routes Custom Domain"| LS_CS["Lightsail Container Service (TLS Endpoint)"]
    LS_Web -->|"Backs Up Daily"| Snap["Lightsail Snapshots (S3-Backed)"]
```

### Integration 1: Lightsail VPC Peering -> Default VPC Amazon RDS / EC2
- **Source -> Destination**: **Lightsail Instance** (`172.26.0.0/16`) -> **Lightsail VPC Peering** -> **Default VPC** (`172.31.0.0/16`) **RDS / EC2**.
- **Purpose**: Allows a lightweight Lightsail web frontend to connect over private AWS backbone networking to an RDS/EC2 service living inside `us-east-1`'s Default VPC (without traversing public IPs!).
- **Prerequisites**: Default VPC must exist in `us-east-1`; CIDRs must not overlap (`172.26.0.0/16` vs `172.31.0.0/16`).
- **Security Config**: On the Default VPC RDS/EC2 **Security Group**, add an inbound rule allowing the **Lightsail VPC CIDR** (`172.26.0.0/16`, or specific Lightsail private IP `/32`) on TCP `5432`/`3306`.
- **CLI Commands**:
  ```bash
  aws lightsail peer-vpc --region us-east-1
  # Verify route automatically added to Default VPC route table
  aws ec2 describe-route-tables --filters Name=vpc-id,Values=<DEFAULT_VPC_ID> --region us-east-1
  ```
- **Troubleshooting**: Remember peering **NEVER connects to custom non-default VPCs (`10.0.0.0/16`)**! If your RDS lives in a custom VPC, migrate the app from Lightsail into an EC2/ECS Private Subnet inside that custom VPC!

### Integration 2: Amazon Route 53 + Lightsail Static IP / Container Service
- **Purpose**: Map custom domain names (`app.example.com`) to a Lightsail Static IP (`A` record) or Lightsail Load Balancer / Container Service (`CNAME` record, plus custom ACM-style TLS validation inside Lightsail Container Service `create-certificate`).

### Integration 3: Exporting Lightsail Snapshots to Amazon EC2 (`Graduation Path`)
- **Purpose**: When a Lightsail prototype outgrows fixed bundles and requires **EC2 Auto Scaling**, **Private Subnets**, **IAM Instance Profiles**, or **WAF**, export the Lightsail Snapshot directly to an EC2 AMI (`aws lightsail export-snapshot`) and launch it inside a custom VPC!

---

## 8. Security and Encryption

1. **Encryption at Rest**:
   - **Lightsail Instances & Block Storage**: Underlying SSD volumes are platform-encrypted at rest by AWS (KMS CMK selection is **not** exposed on Lightsail VPS disks — use EC2/EBS when CMK control is mandatory!).
   - **Lightsail Managed Databases**: Storage and automated snapshots are encrypted at rest by default (`AES-256` AWS-managed key).
   - **Lightsail Object Storage Buckets**: Server-side encrypted by default with Block Public Access configurable per bucket.
2. **Encryption in Transit**:
   - Enable TLS/HTTPS on **Lightsail Load Balancers** (free managed TLS certs via DNS validation), **Lightsail Container Services** (automatic HTTPS endpoint), **Lightsail CDN Distributions**, and **Lightsail Managed Databases** (download AWS RDS/Lightsail CA bundle and enforce `sslmode=require`!).
3. **Firewall & Credential Hygiene**:
   - Restrict SSH (`TCP 22`) and RDP (`TCP 3389`) strictly to your admin `/32` IP — never leave `0.0.0.0/0` open!
   - Prefer the Lightsail Console **Browser SSH** (authenticated via IAM Console session) instead of sharing static `.pem` private keys across teams.
   - Disable **Public mode** (`--no-publicly-accessible`) on Lightsail Managed Databases so databases are reachable strictly inside the Lightsail VPC / peered Default VPC.

### Security Checklist
- **[Mandatory]** Restrict Lightsail Firewall SSH (`22`) / RDP (`3389`) strictly to trusted `/32` admin IPs (never `0.0.0.0/0`).
- **[Mandatory]** Keep `--no-publicly-accessible` (Public mode OFF) on Lightsail Managed Databases and enforce TLS (`sslmode=require`).
- **[Mandatory]** Terminate HTTPS (`443`) using Lightsail Load Balancer / Container Service / CDN TLS certificates rather than serving unencrypted HTTP logins.
- **[Recommended]** Enable **Automatic Snapshots** on stateful Lightsail instances/databases for daily point-in-time recovery.
- **[Recommended]** Export Lightsail workloads to **EC2/ECS inside a custom VPC** (`export-snapshot`) if IAM Instance Profiles, Security Group chaining, WAF, or CMK encryption are required.
- **[Competition-Specific]** Never substitute Lightsail for EC2/ECS in IndiaSkills/WorldSkills tasks requiring custom VPCs (`10.0.0.0/16`), Private Subnets, zero public IPs, or IAM Instance Profiles!

---

## 9. Monitoring

- **Built-In Lightsail Metrics (`Metrics` Tab & `get-instance-metric-data`)**:
  - **Instances**: `CPUUtilization`, `NetworkIn`, `NetworkOut`, `StatusCheckFailed`, `StatusCheckFailed_Instance`, `StatusCheckFailed_System`, `BurstCapacityPercentage` (vital! Lightsail instances use burstable CPU credits like EC2 `T`-series!).
  - **Databases**: `CPUUtilization`, `DatabaseConnections`, `FreeStorageSpace`, `DiskQueueDepth`, `NetworkReceiveThroughput`, `NetworkTransmitThroughput`.
  - **Container Services**: `CPUUtilization`, `MemoryUtilization`, plus per-container `stdout`/`stderr` log viewer (`get-container-log`).
- **Lightsail Alarms**:
  - Configure built-in threshold alarms directly on instance/database metrics (`put-alarm`) delivering email/SMS notifications (`contact-protocols Email`).
- **CloudTrail Auditing**:
  - Logs all Lightsail control-plane API calls (`CreateInstances`, `PeerVpc`, `PutInstancePublicPorts`, `DeleteInstance`, `CreateContainerService`) inside CloudTrail in `us-east-1`.

---

## 10. Verification

```bash
export AWS_REGION="us-east-1"

# 1. Verify Instance state, bundle, Private/Public/Static IP, and Firewall ports
aws lightsail get-instance --instance-name web-sandbox-01 \
  --query 'instance.{Name:name,State:state.name,Bundle:bundleId,PublicIP:publicIpAddress,PrivateIP:privateIpAddress,StaticIP:isStaticIp,Ports:networking.ports[*].{From:fromPort,Proto:protocol,CIDRs:cidrs}}' \
  --region $AWS_REGION

# 2. Verify VPC Peering active status
aws lightsail is-vpc-peered --region $AWS_REGION

# 3. Verify Container Service readiness & HTTPS endpoint URL
aws lightsail get-container-services --service-name ls-api-svc \
  --query 'containerServices[0].{State:state,Power:power,Scale:scale,URL:url}' --region $AWS_REGION

# 4. Verify Managed Database availability & Public mode disabled
aws lightsail get-relational-database --relational-database-name ls-app-db \
  --query 'relationalDatabase.{Name:name,State:state,Public:publiclyAccessible,Endpoint:masterEndpoint.address}' \
  --region $AWS_REGION

# 5. Functional HTTP test against Static IP
curl -sf "http://${LS_PUBLIC_IP}/"
```
- **Success indicators**: `State: running`, `isStaticIp: true`, SSH `22` restricted to `/32` CIDR, `isPeered: true`, `curl` returns `<h1>Lightsail Healthy</h1>`.

---

## 11. Troubleshooting

### Case 1: Lightsail Instance Public IP Changed After Stop/Start
- **Symptom**: Website/SSH stops responding at old IP after stopping and starting the Lightsail instance.
- **Diagnosis**: Dynamic public IPv4 addresses are released on instance stop unless a **Static IP** was attached.
- **Diagnostic Command**:
  ```bash
  aws lightsail get-instance --instance-name web-sandbox-01 --query 'instance.{PublicIP:publicIpAddress,IsStatic:isStaticIp}' --region us-east-1
  ```
- **Root Cause**: `IsStatic: false` (no Lightsail Static IP attached).
- **Fix**: Allocate and attach a Lightsail Static IP (`allocate-static-ip` + `attach-static-ip`), and update DNS `A` record to the new Static IP.
- **Verification**: Stop/start instance again; confirm `PublicIP` stays identical (`IsStatic: true`).

### Case 2: Lightsail `peer-vpc` Fails or Cannot Reach Custom VPC RDS (`10.0.0.0/16`)
- **Symptom**: `aws lightsail peer-vpc` fails with `Default VPC does not exist`, OR peering succeeds (`isPeered: true`) yet Lightsail cannot connect to RDS inside custom VPC `10.0.0.0/16`.
- **Diagnosis**: Lightsail VPC Peering **strictly connects ONLY to the Region's Default VPC** (`IsDefault: true`), never custom VPCs!
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpcs --filters Name=is-default,Values=true --region us-east-1
  aws lightsail is-vpc-peered --region us-east-1
  ```
- **Root Cause**: Either the Default VPC was deleted, OR the target RDS resides in a non-default custom VPC (`10.0.0.0/16`), which Lightsail peering cannot reach.
- **Fix**: If Default VPC was deleted and needed, restore it via `aws ec2 create-default-vpc`. If connecting to a custom VPC architecture (`10.0.0.0/16`), **graduate the app from Lightsail to EC2/ECS inside the custom VPC** via `aws lightsail export-snapshot`!
- **Verification**: Private connection succeeds between Lightsail (`172.26.x.x`) and Default VPC target (`172.31.x.x`) after SG allows `172.26.0.0/16`.

### Case 3: CPU Exhaustion / Sudden Severe Slowdown (`BurstCapacityPercentage` Near `0%`)
- **Symptom**: Lightsail WordPress/app becomes sluggish for hours despite normal RAM usage.
- **Diagnosis**: Lightsail bundles use burstable CPU credits (`10%–20%` baseline sustained CPU per core). Sustained load drained the burst capacity bucket down to baseline throttle!
- **Diagnostic Command**:
  ```bash
  aws lightsail get-instance-metric-data --instance-name web-sandbox-01 --metric-name BurstCapacityPercentage \
    --period 300 --start-time $(date -u -d '2 hours ago' +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
    --unit Percent --statistics Average --region us-east-1
  ```
- **Root Cause**: Heavy sustained CPU usage exhausted Lightsail burst credits on a `micro`/`nano` bundle.
- **Fix**: Snapshot instance and migrate onto a larger bundle (`medium`/`large`), attach caching (CloudFront / Lightsail CDN), or graduate to EC2 compute-optimized (`c6i`/`m6i`) Auto Scaling.
- **Verification**: `BurstCapacityPercentage` stabilizes above `50%` and response latency recovers.

---

## 12. Cost and Cleanup

### Pricing Model & Billing Traps
- **Flat Monthly Bundles (Pro-Rated Hourly)**: Instances (`$3.50`–`$160+/mo`), Container Services (`$7`–`$160+/mo`), Managed DBs (`$15`–`$230+/mo`), Load Balancers (`$18/mo`), Object Storage (`$1`–`$5+/mo`).
- **Billing Traps**:
  1. **Stopped Instances/Databases STILL Bill Monthly/Hourly!** Stopping a Lightsail instance does **not** pause charges — only **deleting** it stops instance billing!
  2. **Unattached Static IPs**: Free while attached; **billed `$0.005/hr` (~`$3.60/mo`)** if left detached (`release-static-ip` immediately!).
  3. **Forgotten Snapshots**: Charged `$0.05/GB-month` indefinitely even after deleting the instance.
  4. **Data Transfer Overage**: Exceeding the bundle's `1 TB–7 TB` outbound transfer triggers `$0.09/GB` overage charges (note: inbound traffic is free).

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Detach & Release Static IP (avoid unattached IP hourly fee!)
aws lightsail detach-static-ip --static-ip-name web-sandbox-ip --region $AWS_REGION
aws lightsail release-static-ip --static-ip-name web-sandbox-ip --region $AWS_REGION

# 2. Delete Instance, Container Service & Managed Database (use --skip-final-snapshot only in throwaway labs)
aws lightsail delete-instance --instance-name web-sandbox-01 --region $AWS_REGION
aws lightsail delete-container-service --service-name ls-api-svc --region $AWS_REGION
aws lightsail delete-relational-database --relational-database-name ls-app-db --skip-final-snapshot --region $AWS_REGION

# 3. Disable Lightsail VPC Peering if no longer needed
aws lightsail unpeer-vpc --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Know When NOT to Use Lightsail**: In **IndiaSkills** & **WorldSkills (WSC2024 TP53)** labs, architectures require **custom non-default VPCs (`10.0.0.0/16`)**, **Multi-AZ Private Subnets**, **zero public IPs on App/DB nodes**, **Security Group chaining**, **IAM Instance Profiles**, **VPC Endpoints**, **Flow Logs**, and **WAF** — **Lightsail CANNOT satisfy these requirements!** Always use **EC2 + ASG**, **ECS Fargate**, **AWS Batch**, or **AWS Lambda** for competition workloads unless a prompt explicitly mandates Lightsail.
- **VPC Peering Trap**: Remember for MCQ/Architecture questions (`District`/`State` exams) that **Lightsail VPC Peering ONLY connects to the Region's Default VPC** (`us-east-1`) — never a custom VPC!
- **Static IP & Stopped Billing Trap**: Stopping a Lightsail instance does NOT stop billing, and detaching a Static IP starts hourly billing (`release-static-ip`!).
- **Rapid Verification One-Liner**:
  ```bash
  aws lightsail get-instances --region us-east-1 --query 'instances[*].{Name:name,State:state.name,Bundle:bundleId,PublicIP:publicIpAddress,Static:isStaticIp}' --output table
  ```

---

## 14. Official References

- [Amazon Lightsail Documentation](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html)
- [VPC Peering with Amazon Lightsail](https://docs.aws.amazon.com/lightsail/latest/userguide/lightsail-how-to-set-up-vpc-peering-with-aws-resources.html)
- [Lightsail Container Services Documentation](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-container-services.html)
- [Lightsail Managed Databases Documentation](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-creating-a-database.html)
- [Exporting Lightsail Snapshots to Amazon EC2](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-exporting-snapshots-to-amazon-ec2.html)
- [AWS CLI v2 Lightsail Reference](https://docs.aws.amazon.com/cli/latest/reference/lightsail/index.html)
