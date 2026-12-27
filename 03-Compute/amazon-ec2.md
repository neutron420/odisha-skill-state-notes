# Amazon Elastic Compute Cloud (Amazon EC2)

## 1. Introduction

**Amazon Elastic Compute Cloud (Amazon EC2)** provides resizable, on-demand virtual compute servers (instances) inside an **Amazon Virtual Private Cloud (Amazon VPC)** on AWS's Nitro and Xen virtualization infrastructure. Instead of purchasing, cabling, and provisioning physical rack servers weeks in advance, EC2 lets engineers launch virtual machines with exact vCPU, memory, CPU architecture (`x86_64` vs `arm64`), network bandwidth, and storage characteristics in seconds via the AWS Management Console, AWS CLI v2, or Infrastructure-as-Code.

### Purpose and Real-World Examples
- **Stateful & Custom Application Compute**: Running web/API servers, background workers, third-party vendor binaries, or custom Linux/Windows enterprise software requiring OS-level kernel control, custom daemon tuning, or persistent local filesystems.
- **Container Orchestration & Batch Nodes**: Serving as underlying worker nodes for Amazon ECS (EC2 launch type), Amazon EKS self-managed/managed node groups, or AWS Batch EC2 compute environments.
- **Bastion / Utility & Legacy Integration Hosts**: Acting as private build runners, Jenkins/GitLab agents, database administration jump boxes (via SSM Session Manager), or custom NAT/firewall appliances.

### Competition & General Use Cases
- **WorldSkills 2024 TP53 Day 1 (UnicornTech)**: Competitors may run the unmodified pre-compiled `DataProcessingAPP` and `DataExtractionAPP` x86 Linux binaries directly on Amazon Linux 2 (`x86_64`) EC2 instances (or containerized in ECS/AWS Batch) inside `Data-Processing-VPC` and `Data-Extraction-VPC`, using preconfigured `game-ec2-profile` / `game-ec2-role`.
- **WorldSkills 2024 TP53 Day 2 (`WSC2024 C2` Security Mandate)**: Day 2 explicitly prohibits inbound SSH (`port 22`) and `0.0.0.0/0` inbound rules on private/backend Security Groups—**AWS Systems Manager (SSM) Session Manager** is mandatory instead of SSH! Additionally, maintaining right-sized instances keeps Cost Ratio `0.2 <= [CR] <= 1.0` (`2.00` marks/day).
- **IndiaSkills 2025 District & State Level (`A01`–`A30`, `B05`, `B19`)**: Private subnet EC2 patching via NAT Gateway / SSM (`B05`), ALB unhealthy target isolation (`B19`), and right-sizing instance families (`t3`/`t4g`/`m6i`/`c6i`).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Constraints |
|---|---|---|
| **Control & Flexibility** | Full OS root/Administrator access, choice of `x86_64` or `arm64` Graviton, custom kernels, GPUs, NVMe Instance Store | Customer owns OS patching, security hardening, runtime monitoring, and high-availability orchestration (Shared Responsibility Model) |
| **Pricing Options** | On-Demand, Savings Plans, Reserved Instances, Spot Instances (up to 90% discount), per-second billing (Linux/AL2023) | Idle running EC2 instances incur continuous compute + EBS charges; overprovisioning severely hurts WSC2024 Cost Ratio (`[CR]`) |
| **Networking & Security** | Dedicated ENIs, Security Groups, IAM Instance Profiles, IMDSv2 SSRF protection, Nitro hardware packet encryption | Ephemeral non-EIP Public IPv4 releases on **Stop**; misconfigured SGs/IMDSv1 expose workloads or credentials |
| **Lifecycle & Elasticity** | Fast vertical resize (Stop -> Modify Instance Type -> Start) and horizontal scaling via Auto Scaling Groups | Slower startup (tens of seconds to minutes) compared to AWS Lambda millisecond invocations or ECS Fargate tasks |

### When to Use vs. When NOT to Use
- **Use Amazon EC2 when**: You need full OS control, legacy compiled binaries (e.g., WSC2024 `x86_64` binaries), persistent background daemons, specialized GPUs/high-memory/local NVMe storage, or predictable steady-state compute.
- **Do NOT use Amazon EC2 when**:
  - Running short-lived event-driven APIs or queue workers -> Use **AWS Lambda** (e.g., WSC2024 Day 1 single ingestion Lambda).
  - Deploying stateless microservices/containers without OS patching overhead -> Use **Amazon ECS on AWS Fargate** (mandated in WSC2024 Day 2!).
  - Hosting static HTML/CSS/JS websites -> Use **Amazon S3 + CloudFront** (no OS maintenance, lower cost, higher durability).
  - Running relational databases -> Use **Amazon RDS / Aurora** instead of self-managing PostgreSQL/MySQL on EC2 unless specialized engine extensions require EC2.

---

## 2. Architecture

### Internal Workings & Core Components
Modern EC2 instances run on the **AWS Nitro System**, which offloads virtualization, EBS storage controllers, VPC networking (Elastic Network Adapters — ENA), and hardware security (Nitro Security Chip) onto dedicated ASIC cards, giving the guest OS nearly 100% of host CPU and RAM.

1. **Instance Types & CPU Architectures (`x86_64` vs `arm64`)**:
   - Naming convention: `<family><generation><attributes>.<size>` — e.g., `c6i.large` (`c` = compute optimized, `6` = 6th generation, `i` = Intel Xeon, `large` = 2 vCPU / 4 GiB RAM) vs `t4g.micro` (`t` = burstable general purpose, `4` = 4th gen, `g` = **AWS Graviton `arm64`**).
   - **`x86_64` (`t3`, `m6i`, `c6i`, `r6i`)**: Industry-standard Intel/AMD 64-bit architecture. Mandatory when running pre-compiled x86 ELF binaries (such as WSC2024 Day 1 `DataProcessingAPP` / `DataExtractionAPP`) or x86-only commercial agents.
   - **`arm64` / Graviton (`t4g`, `m7g`, `c7g`, `r7g`)**: Custom AWS ARM64 silicon offering up to **40% better price-performance** (`Cost Ratio [CR]` win!) for interpreted/compiled workloads built for ARM64 (`Python`, `Node.js`, `Java`, `Go`, multi-arch Docker images).
2. **User Data & `cloud-init`**:
   - Passed at launch (Base64-encoded in API/CLI, plain text in Console; max **16 KB**).
   - Executed **once** on initial boot as `root` by `cloud-init` (Linux) or `EC2Launch v2` (Windows). Logs write to `/var/log/cloud-init-output.log`.
   - Updating User Data later requires stopping the instance (`modify-instance-attribute`), and re-execution requires `cloud-init` per-always directives or clearing `/var/lib/cloud/instances/`.
3. **Instance Metadata Service v2 (IMDSv2)**:
   - Accessible only locally from inside the instance at link-local IP **`169.254.169.254`**.
   - Exposes instance identity, private/public IPs, User Data, and temporary **IAM Instance Profile STS credentials** (automatically rotated before expiry).
   - **IMDSv1 (Legacy, Vulnerable)** uses simple stateless `GET` requests, making it vulnerable to **Server-Side Request Forgery (SSRF)** attacks where a vulnerable web app fetches `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>`.
   - **IMDSv2 (`HttpTokens=required`)** enforces session-oriented authentication: a caller must first send an HTTP `PUT` request to `/latest/api/token` with header `X-aws-ec2-metadata-token-ttl-seconds`, receive a secret token, and include `X-aws-ec2-metadata-token` on subsequent `GET` requests. AWS Nitro drops `PUT` requests containing `X-Forwarded-For` headers and limits hop count (`HttpPutResponseHopLimit=1` prevents container bridges or open proxies from stealing host credentials unless explicitly set to `2` for Docker-on-EC2 containers).
4. **Access Planes (SSH vs EC2 Instance Connect vs SSM Session Manager)**:
   - **SSH (`TCP 22`)**: Traditional key-pair login (`.pem` private key locally matched to `~/.ssh/authorized_keys`). Requires public IP/Bastion and inbound port `22` — **prohibited on WSC2024 Day 2**.
   - **EC2 Instance Connect**: Pushes a temporary 60-second SSH public key via AWS IAM API (`SendSSHPublicKey`) to instance metadata/daemon. Can work over a public IP or privately through an **EC2 Instance Connect Endpoint (`eice-*`)** without an IGW.
   - **AWS Systems Manager (SSM) Session Manager (Competition Standard)**: The **SSM Agent** inside the EC2 initiates an outbound TLS (`TCP 443`) WebSocket tunnel to AWS Systems Manager (`ssm`, `ssmmessages`, `ec2messages`). Requires **zero inbound ports (`22` stays closed!)**, **zero `.pem` keys**, **zero public IPs**, and logs every session command to CloudWatch Logs / S3.

### Amazon EC2 Internal Architecture & Access Plane

```mermaid
flowchart TD
    Operator["Admin / Operator Workstation"]
    SSH["SSH Client (TCP 22 + .pem Key)"]
    EIC["EC2 Instance Connect (60s Ephemeral Key)"]
    SSMCLI["AWS SSM Session Manager (IAM Auth + HTTPS 443)"]

    Operator --> SSH
    Operator --> EIC
    Operator --> SSMCLI

    subgraph AWS["AWS Region (us-east-1)"]
        SSMSvc["AWS Systems Manager Control Plane"]
        subgraph VPC["Amazon VPC (10.10.0.0/16)"]
            IGW["Internet Gateway (Public Ingress)"]
            VPCE["Interface VPC Endpoints (ssm, ssmmessages, ec2messages)"]
            subgraph Host["AWS Nitro Host (AZ us-east-1a)"]
                subgraph EC2["Amazon EC2 Instance"]
                    ENI["Primary ENI eth0 (Security Group + Private IP)"]
                    Agent["SSM Agent + cloud-init"]
                    IMDS["IMDSv2 169.254.169.254 (HttpTokens=required)"]
                    EBS["EBS gp3 Root Volume (/dev/xvda or /dev/nvme0n1)"]
                    Store["Optional Instance Store (NVMe Ephemeral)"]
                end
            end
        end
    end

    SSH -->|"Blocked if WSC2024 C2 Enforced"| IGW
    EIC -->|"Ephemeral Key via API"| ENI
    IGW --> ENI
    SSMCLI -->|"No Inbound Port 22"| SSMSvc
    Agent <-->|"Outbound HTTPS 443"| VPCE
    VPCE <--> SSMSvc
    Agent -->|"Fetches Short-Lived Role Creds"| IMDS
    EC2 --- EBS
    EC2 --- Store
```

---

## 3. Prerequisites

| Requirement | Details & Competition Guidance |
|---|---|
| **AWS Account & IAM Role** | Practice/IndiaSkills: `LabRole`; WorldSkills TP53: `HengHaTeamRole` or pre-created `game-ec2-profile` / `game-ec2-role` |
| **Default Region** | `us-east-1` (`N. Virginia`) — strictly verify Console header and CLI `--region us-east-1` |
| **IAM Permissions (Launcher)** | `ec2:RunInstances`, `ec2:DescribeInstances`, `ec2:StartInstances`, `ec2:StopInstances`, `ec2:RebootInstances`, `ec2:TerminateInstances`, `ec2:ModifyInstanceMetadataOptions`, `ec2:CreateKeyPair`, `ec2:CreateTags`, `iam:PassRole` |
| **IAM Instance Profile (For EC2)** | Attach `AmazonSSMManagedInstanceCore` (mandatory for SSM Session Manager) plus workload permissions (e.g., `AmazonS3ReadOnlyAccess` or custom least-privilege policy) |
| **Dependent VPC Resources** | Existing VPC (`enableDnsSupport=true`, `enableDnsHostnames=true`), Subnet (Private Subnet + NAT/SSM Endpoints preferred, or Public Subnet for ALB/Bastion), Security Group (with **NO** `0.0.0.0/0` port `22`), and AMI ID |
| **Local CLI Tools** | AWS CLI v2 (`aws --version >= 2.15`), AWS **Session Manager Plugin** (`session-manager-plugin`), OpenSSH client (if SSH is permitted in lab) |

---

## 4. AWS Console: Complete Implementation

> Exact steps to launch a hardened, IMDSv2-enforced, SSM-managed EC2 instance in `us-east-1`.

1. **Verify Region**: Confirm top-right AWS Console selector shows **US East (N. Virginia) `us-east-1`**.
2. **Open EC2 Console**: In the top search bar, type `EC2` and select **EC2** (*Virtual Servers in the Cloud*).
3. **Launch Wizard**: In the left pane click **Instances**, then click the orange **Launch instances** button.
4. **Name and tags**:
   - **Name**: Enter `app-server-01` — sets `Name` tag automatically.
   - Click **Add additional tags** -> add `env = prod` and `owner = cloud-team` (mandatory for competition auditing).
5. **Application and OS Images (Amazon Machine Image)**:
   - Under **Quick Start**, select **Amazon Linux** -> **Amazon Linux 2023 AMI** (or **Amazon Linux 2 AMI** if running WSC2024 pre-compiled binaries requiring AL2 libraries).
   - **Architecture**: Select **64-bit (x86)** for universal/binary compatibility or **64-bit (Arm)** (`t4g`/`m7g`) for Graviton cost-optimization workloads.
6. **Instance type**:
   - Select `t3.micro` (x86_64, 2 vCPU, 1 GiB RAM) or `t4g.micro` (arm64) for lab/low-traffic workloads, or `c6i.large` / `m6i.large` for production processing — *Why*: Oversizing hurts Cost Ratio `[CR]` on WSC2024.
7. **Key pair (login)**:
   - For **SSM-only zero-SSH security (recommended & WSC2024 Day 2 standard)**: Select **Proceed without a key pair (Not recommended for SSH)** — *Why*: Eliminates static `.pem` private key sprawl when using SSM Session Manager.
   - If lab requires SSH fallback: Choose an existing `.pem` key pair or **Create new key pair** (`RSA` or `ED25519`, `.pem` format).
8. **Network settings** -> Click **Edit**:
   - **VPC**: Select your custom VPC (e.g., `prod-core-vpc`), **NOT** the Default VPC.
   - **Subnet**: Select a **Private Subnet** (e.g., `10.10.11.0/24` in `us-east-1a`) for backend/app instances, or Public Subnet only if strictly needed.
   - **Auto-assign public IP**: Set to **Disable** for private instances / ALB targets.
   - **Firewall (security groups)**: Choose **Select existing security group** -> pick your private app SG (e.g., allowing inbound TCP `80`/`8080` **only from ALB SG**, and **NO** inbound port `22`).
9. **Configure storage**:
   - Keep `8 GiB` (or `20 GiB`) **`gp3`** root volume (`3,000` IOPS, `125 MB/s` baseline).
   - Expand **Advanced** -> click EBS volume -> set **Encrypted** = **Encrypted** (`aws/ebs` or Customer-Managed KMS key) and **Delete on termination** = **Yes** for root volume.
10. **Advanced details** (CRITICAL Security & Automation):
    - **IAM instance profile**: Select your SSM role/profile (e.g., `ec2-ssm-role` or `game-ec2-profile` containing `AmazonSSMManagedInstanceCore`).
    - **Shutdown behavior**: `Stop` (use `Terminate` only for stateless ASG workers).
    - **Termination protection**: Enable (`Enable`) for long-lived production/competition app servers.
    - **Metadata accessible**: `Enabled`.
    - **Metadata version**: Select **V2 only (token required)** (`HttpTokens=required`) — *Why*: Mitigates SSRF credential theft.
    - **Metadata response hop limit**: Leave `1` (set `2` ONLY if running Docker containers on the EC2 host that call IMDSv2).
    - **User data**: Expand and enter bootstrap script (never hardcode DB passwords or access keys here!):
      ```bash
      #!/bin/bash
      set -euxo pipefail
      dnf update -y
      dnf install -y nginx amazon-cloudwatch-agent
      systemctl enable --now nginx
      ```
11. **Summary -> Launch instance**: Review count (`1`), click **Launch instance**, then click the Instance ID link (`i-0...`).
12. **Verify & Connect via SSM**:
    - Wait until **Instance state** = `Running` and **Status check** = **`2/2 checks passed`**.
    - Select the instance -> click **Connect** -> **Session Manager** tab -> click **Connect** to open a browser shell with zero port `22` rules.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Set Region & Verify Caller Identity
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION
```
- **What it does**: Validates AWS CLI v2 credentials and region before launching resources.
- **Expected output**:
```json
{
    "UserId": "AROAEXAMPLEID:competitor",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/HengHaTeamRole/competitor"
}
```
*(Illustrative synthetic account ID `123456789012` shown above.)*

### Step 1: Fetch Latest Amazon Linux 2023 AMI & Create User Data File
```bash
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --region $AWS_REGION \
  --query 'Parameter.Value' \
  --output text)

cat << 'EOF' > userdata.sh
#!/bin/bash
set -euxo pipefail
dnf update -y
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Healthy EC2 behind IMDSv2 + SSM</h1>" > /var/www/html/index.html
EOF

echo "Resolved AMI_ID=$AMI_ID"
```
- **What it does**: Dynamically fetches the newest official `us-east-1` AL2023 `x86_64` AMI ID via SSM Public Parameter Store and writes an idempotent startup script.
- **Captured variable**: `$AMI_ID` (e.g., `ami-0c101f26f147fa7fd`).

### Step 2: Launch Hardened EC2 Instance (IMDSv2 + Encrypted `gp3` + SSM Profile + Tags)
```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --subnet-id "$PRIV_SUB_ID" \
  --security-group-ids "$APP_SG_ID" \
  --no-associate-public-ip-address \
  --iam-instance-profile Name="$EC2_PROFILE_NAME" \
  --metadata-options "HttpEndpoint=enabled,HttpTokens=required,HttpPutResponseHopLimit=1" \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":20,"VolumeType":"gp3","Encrypted":true,"DeleteOnTermination":true}}]' \
  --user-data file://userdata.sh \
  --disable-api-termination \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=app-server-01},{Key=env,Value=prod},{Key=owner,Value=cloud-team}]' 'ResourceType=volume,Tags=[{Key=Name,Value=app-server-01-root},{Key=env,Value=prod}]' \
  --region $AWS_REGION \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "Launched INSTANCE_ID=$INSTANCE_ID"
```
- **What it does**: Provisions a private EC2 instance enforcing IMDSv2, encrypted 20 GiB `gp3` root volume, termination protection, SSM role attachment, and instance/volume tags.
- **Key Parameters**:
  - `--no-associate-public-ip-address`: Ensures no ephemeral public IP is exposed on a private app instance.
  - `--metadata-options "HttpEndpoint=enabled,HttpTokens=required,HttpPutResponseHopLimit=1"`: Enforces IMDSv2 exclusively.
  - `--iam-instance-profile Name="$EC2_PROFILE_NAME"`: Binds IAM role for SSM & AWS API access (zero static keys on disk).
  - `--disable-api-termination`: Prevents accidental `terminate-instances` deletion.
- **Captured variable**: `$INSTANCE_ID` (e.g., `i-0abc1234def567890`).

### Step 3: Wait for Health Checks & Verify Registration
```bash
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID" --region $AWS_REGION

aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --region $AWS_REGION \
  --query 'Reservations[0].Instances[0].{Id:InstanceId,State:State.Name,Type:InstanceType,Arch:Architecture,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,IMDS:MetadataOptions.HttpTokens}'
```
- **What it does**: Blocks until both System and Instance Status Checks pass (`2/2`), then inspects state and IMDSv2 enforcement.
- **Expected output**:
```json
{
    "Id": "i-0abc1234def567890",
    "State": "running",
    "Type": "t3.micro",
    "Arch": "x86_64",
    "PrivateIP": "10.10.11.42",
    "PublicIP": null,
    "IMDS": "required"
}
```

### Step 4: Connect Without SSH Using SSM Session Manager
```bash
aws ssm start-session --target "$INSTANCE_ID" --region $AWS_REGION
```
- **What it does**: Establishes an interactive encrypted shell session over HTTPS (`443`) using IAM credentials and the local `session-manager-plugin`, requiring zero open inbound ports.

### Step 5: Enforce IMDSv2 Retroactively & Resize Instance Type
```bash
# Enforce IMDSv2 on any existing EC2 (zero downtime!)
aws ec2 modify-instance-metadata-options \
  --instance-id "$INSTANCE_ID" \
  --http-tokens required \
  --http-endpoint enabled \
  --region $AWS_REGION

# Vertical resize (Stop -> Modify Instance Type -> Start)
aws ec2 stop-instances --instance-ids "$INSTANCE_ID" --region $AWS_REGION
aws ec2 wait instance-stopped --instance-ids "$INSTANCE_ID" --region $AWS_REGION
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --instance-type '{"Value": "t3.small"}' --region $AWS_REGION
aws ec2 start-instances --instance-ids "$INSTANCE_ID" --region $AWS_REGION
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID" --region $AWS_REGION
```
- **What it does**: Upgrades an existing instance to IMDSv2 live, then performs a clean Stop -> Resize -> Start workflow.

### Step 6: Disable Termination Protection & Clean Termination
```bash
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-termination --region $AWS_REGION
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID" --region $AWS_REGION
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID" --region $AWS_REGION
```
- **What it does**: Safely lifts `--disable-api-termination` and waits until the instance reaches `terminated`.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Unlike serverless control-plane resources (VPCs or IAM), **Amazon EC2 instances are active virtualized machines with explicit compute lifecycle transitions** that directly govern billing, IP persistence, RAM state, and storage survival.

| State / Action | AWS CLI / Transition | Private IPv4 | Auto-Assigned Public IPv4 (Non-EIP) | Elastic IP (EIP) | EBS Volumes | Instance Store (NVMe) | Hourly Compute Billing |
|---|---|---|---|---|---|---|---|
| **Launch (`run-instances`)** | `pending` -> `running` | Allocated | Allocated (if enabled) | Attached manually | Created & attached | Allocated clean | **Billed** (compute + EBS) |
| **Reboot (`reboot-instances`)** | `running` (OS warm reset) | **Preserved** | **Preserved** | **Preserved** | **Preserved** | **Preserved** | **Continuous** |
| **Stop (`stop-instances`)** | `stopping` -> `stopped` | **Preserved** | **RELEASED PERMANENTLY!** | **Preserved** (stays attached) | **Preserved** | **WIPED PERMANENTLY!** | **Paused** (`$0` compute; EBS still billed) |
| **Start (`start-instances`)** | `pending` -> `running` | **Preserved** | **NEW IP Assigned!** | **Preserved** | **Preserved** | Empty fresh block | **Resumed** (min 60s on Linux if stopped/started) |
| **Hibernate (`stop-instances --hibernate`)** | `stopping` -> `stopped` | **Preserved** | **RELEASED!** | **Preserved** | **Preserved** (RAM written to encrypted root EBS) | **WIPED!** | **Paused** (EBS still billed) |
| **Terminate (`terminate-instances`)** | `shutting-down` -> `terminated` | Released | Released | Detached (still billed `$0.005/hr` if kept!) | Deleted if `DeleteOnTermination=true` | **WIPED!** | **Stopped permanently** |

> **Critical Public IP Release Trap**: Never rely on an auto-assigned Public IPv4 for DNS `A` records or external allowlists! As soon as you **Stop** an EC2 instance (even briefly to resize its instance type), AWS releases the non-EIP public IPv4 back to the regional pool and assigns a **brand-new** public IPv4 upon **Start**. Use an **Elastic IP**, an **ALB + Route 53 Alias**, or **SSM Session Manager** instead.

---

## 7. Service-to-Service Integration

### Integration 1: EC2 -> AWS Systems Manager (SSM Session Manager & Parameter Store)
- **Source / Destination**: Private EC2 Instance (`SSM Agent`) -> AWS Systems Manager Control Plane (`us-east-1`).
- **Purpose**: Provides zero-SSH browser/CLI shell access, port forwarding, OS patching (`Patch Manager`), and secret/config retrieval (`Parameter Store`) without opening TCP `22` (`WSC2024 Day 2` compliance).
- **Prerequisites**: VPC with `enableDnsSupport=true` and `enableDnsHostnames=true`; outbound HTTPS (`TCP 443`) path via NAT Gateway OR 3 Interface VPC Endpoints (`com.amazonaws.us-east-1.ssm`, `ssmmessages`, `ec2messages`).
- **IAM Permissions**: Attach `AmazonSSMManagedInstanceCore` to the EC2 Instance Profile (plus `ssm:GetParameter` / `kms:Decrypt` for reading `SecureString` parameters).
- **Network / Security**: Instance SG requires **zero inbound rules** and outbound `TCP 443` to `0.0.0.0/0` (NAT) or Endpoint SG (`TCP 443` inbound from EC2 SG).
- **Console Steps**: Create Role for EC2 -> attach `AmazonSSMManagedInstanceCore` -> attach to EC2 (**Actions -> Security -> Modify IAM role**) -> wait 2–3 minutes -> **EC2 -> Connect -> Session Manager**.
- **CLI Verification & Testing**:
```bash
aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$INSTANCE_ID" --region us-east-1
aws ssm start-session --target "$INSTANCE_ID" --region us-east-1
```
- **Troubleshooting**: If instance does not show up under *Managed Nodes* (`PingStatus != Online`), verify `systemctl status amazon-ssm-agent`, check Instance Profile attachment (`aws ec2 describe-iam-instance-profile-associations`), and test `nc -zv ssm.us-east-1.amazonaws.com 443`.

### Integration 2: Application Load Balancer (ALB) -> EC2 Target Group
- **Source / Destination**: Internet / CloudFront -> ALB (Public Subnets) -> EC2 Instances (Private App Subnets).
- **Purpose**: Terminates TLS (`HTTPS 443`), enforces AWS WAF inspection, distributes requests across Multi-AZ EC2 targets, and removes the need for public IPs on application instances.
- **IAM Permissions**: AWS Service-Linked Role `AWSServiceRoleForElasticLoadBalancing` (auto-managed).
- **Network / Security**:
  - ALB SG: Inbound `TCP 80/443` from `0.0.0.0/0` (or CloudFront Managed Prefix List), Outbound `TCP <APP_PORT>` to `EC2-SG`.
  - EC2 SG: Inbound `TCP <APP_PORT>` **strictly referencing `ALB-SG`** (never `0.0.0.0/0`!).
- **CLI Commands**:
```bash
aws elbv2 register-targets --target-group-arn "$TG_ARN" --targets Id="$INSTANCE_ID",Port=80 --region us-east-1
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --region us-east-1
```
- **Troubleshooting**: Target state `unhealthy` with `Request timed out` -> check EC2 SG inbound rule from `ALB-SG`, verify web server listens on `0.0.0.0:<APP_PORT>` (not `127.0.0.1`), and confirm health check path (`/health` vs `/`) returns HTTP `200`.

### Integration 3: EC2 -> Amazon S3 (via IAM Instance Profile + S3 Gateway Endpoint)
- **Source / Destination**: EC2 (`aws s3` / SDK) -> S3 Bucket (`us-east-1`).
- **Purpose**: Downloads application bundles (`tp53-day1-game-assets-2024`) or uploads backups/logs privately over the AWS backbone without embedding IAM access keys (`AWS_ACCESS_KEY_ID`) in the instance.
- **IAM & Network**: EC2 Instance Profile grants `s3:GetObject` / `s3:PutObject`; VPC Route Table routes S3 prefix list via free **S3 Gateway Endpoint (`vpce-*`)**.
- **Testing**: Run `aws s3 ls s3://<MY_BUCKET>` inside the SSM shell — never run `aws configure` with hardcoded keys on an EC2 instance!

### Service-to-Service Integration Architecture

```mermaid
flowchart LR
    ALB["Application Load Balancer (Public Subnets + WAF + ACM TLS)"]
    EC2["EC2 Instance (Private Subnet + IMDSv2 + IAM Profile)"]
    SSM["AWS Systems Manager (Session Manager + Parameter Store)"]
    S3EP["S3 Gateway Endpoint (Free Backbone Route)"]
    S3["Amazon S3 Bucket (Encrypted Assets / Logs)"]
    CW["Amazon CloudWatch (Agent Metrics + Logs)"]

    ALB -->|"App Port from ALB-SG Only"| EC2
    EC2 <-->|"TCP 443 (ssm/ssmmessages/ec2messages)"| SSM
    EC2 -->|"TCP 443 via Route Table Prefix"| S3EP
    S3EP -->|"Private AWS Backbone"| S3
    EC2 -->|"TCP 443 Unified CW Agent"| CW
```

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - Enable **Account-level EBS Encryption by Default** in `us-east-1` (`aws ec2 enable-ebs-encryption-by-default`) so every EC2 root and data volume automatically encrypts via `aws/ebs` or a designated Customer-Managed KMS Key (CMK).
  - Never leave unencrypted root EBS volumes or store raw database dumps on unencrypted Instance Store without OS-level/application encryption.
- **Encryption in Transit**:
  - Enforce HTTPS (`TLS 1.2/1.3`) from external clients to ALB/CloudFront and use SSL/TLS connections (`rds.force_ssl=1`) from EC2 to RDS/ElastiCache.
  - Nitro-generation EC2 instances (`t3`, `t4g`, `m6i`, `c6i`, `m7g`) automatically encrypt inter-instance VPC traffic at line rate in hardware.
- **IAM & Credential Management (Zero Hardcoded Secrets!)**:
  - **NEVER** store `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in `~/.aws/credentials`, `.env`, or User Data scripts. Attach an **IAM Instance Profile** so SDKs pull short-lived rotating STS credentials via **IMDSv2**.
  - Fetch database passwords and API tokens dynamically at runtime from **AWS Secrets Manager** or **SSM Parameter Store (`SecureString`)**.
- **Public Access Prevention & Network Hardening**:
  - Place compute/backend EC2s in **Private Subnets** with `--no-associate-public-ip-address`.
  - Disable SSH (`port 22`) entirely and manage exclusively via **SSM Session Manager** (`WSC2024 Day 2`).
  - Enforce **IMDSv2 (`HttpTokens=required`)** on every instance to block SSRF credential exfiltration.

### Security Checklist
- **[Mandatory]** Enforce **IMDSv2 (`HttpTokens=required`)** on all EC2 instances and launch templates (`aws ec2 modify-instance-metadata-options`).
- **[Mandatory]** Eliminate all `0.0.0.0/0` inbound rules on TCP `22` (SSH) and TCP `3389` (RDP); use **SSM Session Manager** instead.
- **[Mandatory]** Use **IAM Instance Profiles** for AWS API calls—never bake long-term IAM User access keys into EC2 User Data or code.
- **[Mandatory]** Encrypt all attached EBS volumes at rest (`Encrypted=true`) using `aws/ebs` or a least-privilege KMS CMK.
- **[Recommended]** Launch backend EC2 instances in **Private Subnets** without Public IPv4 addresses behind an ALB or NLB.
- **[Recommended]** Enable **Termination Protection (`--disable-api-termination`)** on stateful/singleton instances and ensure `SourceDestCheck=true` (unless routing traffic as a firewall/NAT instance).
- **[Optional]** Enable **Amazon Inspector** EC2 vulnerability scanning (via SSM Agent) for automated CVE package auditing.
- **[Competition-Specific]** In **WSC2024 Day 2 (`C2`)**, automated checks deduct **`1.00` mark** for any Security Group allowing inbound SSH (`22`) and **`1.00` mark** for `0.0.0.0/0` inbound on restricted backend SGs. Use SSM Session Manager exclusively and tag every instance (`Name`, `env`, `owner`).

---

## 9. Monitoring

- **Amazon EC2 Built-in CloudWatch Metrics** (`AWS/EC2` namespace, 5-min Basic Monitoring free or 1-min Detailed Monitoring paid):
  - `CPUUtilization`, `CPUCreditBalance` / `CPUSurplusCreditBalance` (critical on burstable `t2`/`t3`/`t4g` instances—watch for CPU throttling!).
  - `NetworkIn`, `NetworkOut`, `NetworkPacketsIn`, `NetworkPacketsOut`.
  - `StatusCheckFailed` (`0` = healthy; `1` = failure), `StatusCheckFailed_Instance` (OS/kernel/network issue), `StatusCheckFailed_System` (AWS host hardware issue).
- **Unified CloudWatch Agent (OS-Level Telemetry — Required for RAM & Disk!)**:
  - Hypervisor metrics CANNOT see inside the OS for **RAM (`mem_used_percent`)** or **Disk space (`disk_used_percent`)**!
  - Install `amazon-cloudwatch-agent` with `CloudWatchAgentServerPolicy` on the IAM Instance Profile to collect memory/disk metrics in `CWAgent` namespace and stream `/var/log/messages`, `/var/log/cloud-init-output.log`, and application logs to **CloudWatch Logs**.
- **CloudWatch Alarms & Auto-Recovery**:
  - Create alarms on `StatusCheckFailed_System >= 1` for 2 consecutive periods with **EC2 Action: Recover this instance** (migrates instance automatically to healthy AWS hardware preserving Private IP, EIP, and EBS).
  - Alarm on `CPUUtilization > 80%` or `StatusCheckFailed >= 1` routed to an **Amazon SNS Topic**.
- **AWS CloudTrail Auditing**:
  - Logs `RunInstances`, `StopInstances`, `StartInstances`, `TerminateInstances`, `ModifyInstanceMetadataOptions`, `ModifyInstanceAttribute`, and `StartSession` (SSM) for forensic accountability.

---

## 10. Verification

### AWS Console Verification
1. Open **EC2** -> **Instances** -> select your instance:
   - **Instance state**: `Running`
   - **Status check**: **`2/2 checks passed`**
   - **IMDSv2**: Under **Details -> Instance metadata** -> `V2 only (token required)`
   - **IAM Role**: Populated with expected Instance Profile (`AmazonSSMManagedInstanceCore`)
   - **Tags**: `Name`, `env`, `owner` visible under **Tags** tab.
2. Click **Security** tab -> verify Inbound Rules contain **no** `0.0.0.0/0` port `22`.
3. Click **Storage** tab -> confirm all EBS volumes show **Encrypted: Yes** (`gp3`).

### AWS CLI & Functional Verification Commands
```bash
# 1. Verify EC2 state, architecture, IAM profile, and IMDSv2 enforcement
aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --region us-east-1 \
  --query 'Reservations[0].Instances[0].{State:State.Name,Arch:Architecture,Type:InstanceType,Profile:IamInstanceProfile.Arn,IMDS:MetadataOptions.HttpTokens,PrivIP:PrivateIpAddress,PubIP:PublicIpAddress}'

# 2. Verify 2/2 Status Checks
aws ec2 describe-instance-status \
  --instance-ids "$INSTANCE_ID" \
  --region us-east-1 \
  --query 'InstanceStatuses[0].{System:SystemStatus.Status,Instance:InstanceStatus.Status}'

# 3. Verify SSM Managed Node Online status
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --region us-east-1 \
  --query 'InstanceInformationList[0].{Ping:PingStatus,Platform:PlatformName,Agent:AgentVersion}'

# 4. Inside SSM shell: Verify IMDSv2 rejects IMDSv1 (must return 401 Unauthorized) and accepts Token
curl -i -s http://169.254.169.254/latest/meta-data/instance-id
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```
- **Healthy Expected Output**:
  - `System: "ok"`, `Instance: "ok"`, `Ping: "Online"`, `IMDS: "required"`.
  - Unauthenticated `curl` to `169.254.169.254` returns **`HTTP/1.1 401 Unauthorized`**; authenticated `curl` returns `i-0abc1234def567890`.
- **Failure Indicators**:
  - Unauthenticated `curl` returns `200 OK` -> IMDSv1 is still enabled!
  - `Ping` is empty or `ConnectionLost` -> SSM Agent lacks TCP `443` network path or IAM Instance Profile.

---

## 11. Troubleshooting

### Case 1: Instance Launches `running` (`2/2` Passed) But Fails SSM Session Manager Connection
- **Symptom**: **Connect -> Session Manager** is greyed out with *"We weren't able to connect to your instance. Common reasons..."* or `TargetNotConnected` in CLI.
- **Diagnosis**: SSM Agent cannot authenticate or reach SSM endpoints over TCP `443`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-iam-instance-profile-associations --filters "Name=instance-id,Values=$INSTANCE_ID" --region us-east-1
aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$INSTANCE_ID" --region us-east-1
aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" --query "VpcEndpoints[*].{Service:ServiceName,PrivateDns:PrivateDnsEnabled,State:State}" --region us-east-1
```
- **Root Cause**: Missing `AmazonSSMManagedInstanceCore` IAM role, missing outbound `443` via NAT Gateway / `ssm` + `ssmmessages` + `ec2messages` Interface Endpoints, or VPC `enableDnsHostnames=false` breaking PrivateLink DNS.
- **Fix**: Attach Instance Profile with `AmazonSSMManagedInstanceCore`; add NAT Gateway route OR create the 3 Interface Endpoints with Private DNS enabled + `enableDnsHostnames=true` + SG allowing TCP `443` from EC2 SG; reboot or wait 2 minutes.
- **Verification**: `aws ssm describe-instance-information` returns `PingStatus: "Online"` and `aws ssm start-session --target $INSTANCE_ID` opens shell.

### Case 2: `1/2 Checks Passed` (Instance Status Check Failed) After Editing OS Config or Rebooting
- **Symptom**: `SystemStatus` is `ok`, but `InstanceStatus` is `impaired` (`1/2 checks passed`); instance is unreachable via SSM and network.
- **Diagnosis**: OS-level kernel panic, corrupted `/etc/fstab` (e.g., missing EBS/Instance Store device), exhausted RAM/disk, or network interface misconfiguration inside the guest OS.
- **Diagnostic Commands**:
```bash
aws ec2 get-console-output --instance-id "$INSTANCE_ID" --latest --region us-east-1 --output text | tail -n 50
aws ec2 get-console-screenshot --instance-id "$INSTANCE_ID" --region us-east-1
```
- **Root Cause**: Guest OS failed to mount a filesystem in `/etc/fstab` (dropping into emergency rescue shell) or network configuration broke `eth0` DHCP.
- **Fix**: Connect via **EC2 Serial Console** (if enabled) OR stop the impaired instance -> detach its root EBS volume -> attach it as `/dev/sdf` to a healthy rescue EC2 in the **same AZ** -> mount and fix `/etc/fstab` (add `nofail` on secondary/ephemeral mounts!) -> detach and reattach to original instance as `/dev/xvda` -> start instance.
- **Verification**: `aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID` exits `0` (`2/2 checks passed`).

### Case 3: `Exec format error` or Missing Shared Library When Running Compiled Binaries on EC2
- **Symptom**: Running `./DataProcessingAPP` or a downloaded vendor binary fails immediately with `cannot execute binary file: Exec format error` or `libssl.so.1.1: cannot open shared object file`.
- **Diagnosis**: CPU architecture mismatch (`x86_64` ELF binary executed on `t4g` `arm64` Graviton instance) or Amazon Linux 2023 OpenSSL 3 library mismatch against an AL2 binary.
- **Diagnostic Commands**:
```bash
uname -m
file ./DataProcessingAPP
ldd ./DataProcessingAPP
```
- **Root Cause**: Binary was compiled for `x86_64` on **Amazon Linux 2** (glibc 2.26 / OpenSSL 1.0/1.1), while instance was launched as `arm64` or AL2023 without AL2 compatibility container.
- **Fix**: Launch an **`x86_64` Amazon Linux 2** AMI (e.g., `t3.small`) OR run inside an **`x86_64` `public.ecr.aws/amazonlinux/amazonlinux:2`** Docker container on an `x86_64` host.
- **Verification**: `uname -m` returns `x86_64` and `ldd ./DataProcessingAPP` shows zero `not found` libraries.

### Case 4: User Data Script Did Not Execute or Silently Failed Mid-Way
- **Symptom**: Expected web server or software installed by User Data is missing after boot.
- **Diagnosis**: Syntax error in User Data script, missing `#!/bin/bash` shebang, or lack of outbound `443` / NAT / S3 Gateway Endpoint for `dnf`/`yum` repos during first boot.
- **Diagnostic Commands**:
```bash
# Inside SSM shell:
sudo cat /var/log/cloud-init-output.log
sudo cat /var/log/cloud-init.log | grep -i error
```
- **Root Cause**: Private subnet EC2 without NAT Gateway / S3 Gateway Endpoint (for AL2/AL2023 S3-hosted yum/dnf repos!) cannot download packages, causing `dnf install` to time out or exit non-zero.
- **Fix**: Attach an **S3 Gateway Endpoint** (`com.amazonaws.us-east-1.s3` — AL2023/AL2 package repos live in S3!) or NAT Gateway to the private subnet route table, verify script syntax (`bash -n userdata.sh`), and redeploy or re-run `/var/lib/cloud/instance/scripts/part-001`.
- **Verification**: `/var/log/cloud-init-output.log` ends cleanly with `Cloud-init v... finished` and `systemctl is-active httpd` returns `active`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
- **Compute Hours**: Billed per second (60-second minimum) for Linux/AL2023/Ubuntu (`On-Demand`, `Spot`, `Savings Plans`); Windows/RHEL billed per hour or with OS license surcharge.
- **Stopped Instances**: Compute cost drops to `$0/hr`, **BUT** attached EBS volumes (`gp3`/`io2`), Elastic IPs (`$0.005/hr`), and EBS Snapshots continue billing continuously!
- **Public IPv4 Billing**: `$0.005/hr` (`~$3.65/mo`) for **every** public IPv4 (auto-assigned OR Elastic IP). Private instances behind ALBs/SSM save both public IPv4 fees and attack surface!
- **Data Transfer**: Internet egress (`~$0.09/GB`), Cross-AZ traffic (`$0.01/GB` in/out).
- **WSC2024 Cost Ratio (`[CR]`) Trap**: Leaving oversized (`m5.4xlarge`) or forgotten idle EC2 instances running pushes `[CR] > 1.0`, forfeiting up to **`2.00` marks/day**!

### Cost Optimization Best Practices
- Right-size compute (`t3.micro`/`t3.small` or `t4g` Graviton when ARM-compatible).
- Use **Spot Instances** in ASGs / AWS Batch for fault-tolerant batch pipelines (`60–90%` savings).
- Stop dev/test instances outside working hours via EventBridge Scheduler + Lambda/SSM Automation.
- Attach **S3 & DynamoDB Gateway Endpoints (`$0`)** to avoid NAT Gateway `$0.045/GB` data charges.

### Safe Dependency-Ordered Cleanup Script
```bash
export AWS_REGION="us-east-1"

# 1. Deregister from ALB Target Group if registered
# aws elbv2 deregister-targets --target-group-arn "$TG_ARN" --targets Id="$INSTANCE_ID" --region $AWS_REGION

# 2. Lift termination protection and terminate EC2 instance
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-termination --region $AWS_REGION
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID" --region $AWS_REGION
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID" --region $AWS_REGION

# 3. Clean up any unattached Elastic IPs or secondary EBS volumes with DeleteOnTermination=false
# aws ec2 release-address --allocation-id "$EIP_ALLOC_ID" --region $AWS_REGION
# aws ec2 delete-volume --volume-id "$DATA_VOL_ID" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **SSM Session Manager Over SSH (WSC2024 Day 2 Rule)**: Never open TCP `22` to `0.0.0.0/0` (costs `-1.00` mark on `C2`!). Attach `AmazonSSMManagedInstanceCore` (`game-ec2-profile`) and use `aws ssm start-session`.
- **IMDSv2 Default Check**: Always pass `--metadata-options "HttpEndpoint=enabled,HttpTokens=required"` on launch and verify `HttpTokens=required`.
- **AL2 x86 Compatibility (WSC2024 Day 1)**: Pre-compiled competition binaries (`DataProcessingAPP`, `DataExtractionAPP`) require **`x86_64`** (`t3`/`c6i`/`m6i`), **NOT** Graviton `arm64`, and Amazon Linux 2 shared libraries.
- **Stop vs Reboot Public IP Rule**: Stopping an instance releases non-EIP public IPv4 addresses—never submit an ephemeral EC2 public IP to Cloud Raiser **Inputs** if you plan to Stop/Start the instance!
- **60-Second Rapid CLI Verification One-Liner**:
```bash
aws ec2 describe-instances --region us-east-1 --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].{ID:InstanceId,Name:Tags[?Key=='Name']|[0].Value,Type:InstanceType,Arch:Architecture,IMDS:MetadataOptions.HttpTokens,PrivIP:PrivateIpAddress,PubIP:PublicIpAddress}" --output table
```
- **Pre-Submission Checklist**:
  - [ ] Deployed in `us-east-1` (`N. Virginia`) inside custom VPC (not Default VPC)
  - [ ] Tagged (`Name`, `env`, `owner`) on both EC2 instance and EBS volumes
  - [ ] `HttpTokens=required` (**IMDSv2** enforced)
  - [ ] Root & data EBS volumes **encrypted** (`gp3` preferred)
  - [ ] **Zero** `0.0.0.0/0` inbound TCP `22` SSH rules; SSM `PingStatus=Online`
  - [ ] Instance right-sized to keep Cost Ratio `0.2 <= [CR] <= 1.0`

---

## 14. Official References

- [What is Amazon EC2? — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Configure the Instance Metadata Service (IMDSv2) — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Run commands when you launch an EC2 instance with user data — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Connect to your Linux instance using AWS Systems Manager Session Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/session-manager.html)
- [Connect to your Linux instance using EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-methods.html)
- [Instance lifecycle (Start, Stop, Hibernate, Reboot, Terminate) — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [AWS CLI v2 `run-instances` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/run-instances.html)
- [AWS CLI v2 `modify-instance-metadata-options` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/modify-instance-metadata-options.html)

---
**Related Docs**: [AMI](./amazon-machine-image.md) | [Amazon EBS](./amazon-ebs.md) | [EC2 Instance Store](./ec2-instance-store.md) | [Elastic Network Interface](./elastic-network-interface.md) | [Practical Lab 1](../14-Practical-Labs/lab-ec2-complete-setup.md)
