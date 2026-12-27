# Amazon Elastic File System (Amazon EFS)

## 1. Introduction
**Amazon Elastic File System (Amazon EFS)** is a serverless, fully managed, elastic **NFSv4.0 / NFSv4.1** POSIX-compliant shared file system for AWS compute services and on-premises servers. Unlike [Amazon EBS](../03-Compute/amazon-ebs.md) (block storage bound to a single Availability Zone and normally attached to one EC2 instance) or [Amazon S3](./amazon-s3.md) (object storage accessed via HTTP APIs), EFS mounts directly as a standard Linux POSIX filesystem (`ReadWriteMany` / `RWX`) concurrently across **thousands of EC2 instances, Amazon ECS tasks, Amazon EKS pods, and AWS Lambda functions** spanning multiple Availability Zones.

### Real-World & Competition Examples
- **Container Shared Storage (ECS & EKS)**: Multiple replicas of a microservice running on [Amazon ECS Fargate](../09-Containers-and-Kubernetes/ecs-fargate.md) or [Amazon EKS](../09-Containers-and-Kubernetes/amazon-eks.md) across `us-east-1a` and `us-east-1b` concurrently read/write shared application configs, ML models, or user uploads at `/mnt/efs`.
- **WorldSkills 2024 Day 3 Challenge 8 (`ECS Troubleshooting`)**: Deploying a containerized real-time analytics app across **two isolated VPCs** (`VPC-A` and `VPC-B`) where containers in *both* VPCs require concurrent POSIX access to a single shared EFS file system for configuration files and logs—requiring cross-VPC routing (VPC Peering / Transit Gateway), TCP `2049` Security Group rules, and Mount Target IP / private DNS resolution!
- **Stateful Web Content & CMS (WordPress / Drupal / Jenkins)**: Eliminates EC2 local-disk sync complexity behind an Application Load Balancer when Auto Scaling launches instances across AZs.

### EFS Modes & Storage Classes Comparison

| Dimension | Option | Technical Behavior & Best Fit |
|---|---|---|
| **Storage Classes (Durability)** | **Standard** / **Standard-IA** / **Archive** | **Regional Multi-AZ** (replicated redundantly across >=3 AZs; 99.999999999% durability; 99.99% SLA). IA & Archive slash storage cost with Lifecycle Management. |
| | **One Zone** / **One Zone-IA** | Stored within a **single Availability Zone** (~47% cheaper than Standard; 99.9% SLA). Ideal for dev/test, CI caches, or secondary replicas. |
| **Performance Mode** *(Immutable!)* | **General Purpose** *(Default)* | Lowest per-operation metadata latency (`1–3 ms`). Recommended for virtually all workloads (web serving, CMS, ECS/EKS, CI/CD). **Required for Elastic Throughput and One Zone.** |
| | **Max I/O** *(Previous Gen)* | Scales aggregate IOPS higher for massively parallel big-data/genomics jobs across hundreds of nodes, at the cost of higher per-operation latency. **Cannot use Elastic Throughput or One Zone.** |
| **Throughput Mode** *(Mutable)* | **Elastic** *(Recommended)* | Automatically scales read/write throughput up to `20+ GB/s` (region-dependent) with **pay-per-GB-transferred** pricing. Zero capacity planning for spiky workloads. |
| | **Provisioned** | Fixed guaranteed throughput (`1 MiB/s` to `3,414+ MiB/s` independently of stored GiB) when steady high throughput is cheaper than Elastic pay-per-use. |
| | **Bursting** | Throughput scales solely with stored data size (`50 KiB/s` baseline per GiB + burst credits). Risk of throttling when filesystems are small (`< 100 GiB`)! |

### Advantages & Disadvantages
- **Advantages**: Zero storage pre-provisioning (grows/shrinks dynamically from 0 KB to Petabytes), Multi-AZ concurrent POSIX locking (`ReadWriteMany`), native EFS Access Points, serverless integration with Lambda, ECS Fargate, and EKS CSI Driver, IAM authorization + TLS encryption in transit.
- **Disadvantages**: Higher per-GB cost (`$0.30/GB-mo` Standard vs `$0.08/GB-mo` `gp3` EBS or `$0.023/GB-mo` S3), slightly higher latency than local EBS NVMe block volumes (unsuitable for OLTP relational databases like PostgreSQL/MySQL), and Linux/POSIX only (for Windows SMB/Active Directory, use [Amazon FSx](./amazon-fsx.md)).

### When to Use vs. When NOT to Use
- **Use Amazon EFS** for Multi-AZ shared Linux file storage (`RWX`), shared WordPress/CMS assets, ECS Fargate / EKS persistent shared volumes, ML training data/checkpoints shared by nodes, and AWS Lambda large shared `/mnt` dependencies.
- **Do NOT use Amazon EFS** for Windows SMB shares or Lustre scratch HPC (**use Amazon FSx**), database engine data files like PostgreSQL/MySQL (**use EBS `gp3`/`io2` or Amazon RDS**), or static web/object archives (**use Amazon S3**).

---

## 2. Architecture

### Multi-AZ Mount Targets, Access Points & Cross-VPC Flow
```mermaid
flowchart TB
    subgraph VPC1["Primary Storage VPC (10.10.0.0/16) - us-east-1"]
        subgraph AZ1["us-east-1a"]
            EC2_A["EC2 / ECS Task A (App-SG)"]
            MT1["EFS Mount Target ENI 10.10.11.50 (EFS-SG: TCP 2049)"]
        end
        subgraph AZ2["us-east-1b"]
            EC2_B["EC2 / EKS Pod B (App-SG)"]
            MT2["EFS Mount Target ENI 10.10.12.60 (EFS-SG: TCP 2049)"]
        end
    end

    subgraph VPC2["Remote Workload VPC (10.20.0.0/16) - WSC2024 Day 3 C8"]
        ECS_Remote["ECS Fargate Task in VPC-2 (Remote-ECS-SG)"]
    end

    subgraph EFSBackplane["Amazon EFS File System (fs-0abc1234, General Purpose, Elastic, KMS)"]
        AP1["Access Point: /app-config (UID 1000, GID 1000)"]
        Store["Distributed Multi-AZ Storage & Lifecycle (Standard -> IA)"]
    end

    EC2_A -->|"TLS 1.2 + IAM + NFSv4.1 (TCP 2049)"| MT1
    EC2_B -->|"TLS 1.2 + IAM + NFSv4.1 (TCP 2049)"| MT2
    ECS_Remote -->|"VPC Peering or TGW + Mount Target IP (TCP 2049)"| MT1
    MT1 --> AP1 --> Store
    MT2 --> AP1
```

### Critical Architectural Mechanics
1. **Mount Targets per Availability Zone**:
   - An EFS **Mount Target** is an Elastic Network Interface (ENI) with a private IP address placed inside one subnet per Availability Zone (maximum **1 Mount Target per AZ** per VPC).
   - Inside the *same* VPC, `<file-system-id>.efs.us-east-1.amazonaws.com` resolves dynamically via VPC DNS to the Mount Target IP in the client's **same Availability Zone** (avoiding cross-AZ data transfer charges and minimizing latency!).
2. **Cross-VPC Access Mechanics (`WSC2024 Day 3 Challenge 8`)**:
   - Standard EFS DNS names (`fs-xxxx.efs.us-east-1.amazonaws.com`) **do NOT resolve across VPC Peering or AWS Transit Gateway** because VPC DNS resolves EFS endpoints privately per VPC.
   - To mount EFS from a remote VPC (`VPC-2`), you MUST either:
     1. Mount using the **Mount Target private IP address** (in the matching AZ, e.g., `10.10.11.50`), **OR**
     2. Create an **Amazon Route 53 Private Hosted Zone** associated with `VPC-2` containing `A` records mapping to the Mount Target IPs in `VPC-1` (note: TLS hostname verification with `amazon-efs-utils` must still match if using custom DNS or `-o tls` with IP requires `efs-utils` or `stunnel`/standard NFSv4.1 IP mount unless using Route 53 / `tlsport`).
3. **EFS Access Points**:
   - Application-specific entry points into an EFS file system that enforce a **POSIX UID/GID** (`PosixUser`) and isolate clients into a **dedicated root directory** (`RootDirectory`, e.g., `/ecs/analytics`, auto-created with specified permissions `0755`)—preventing container workloads from running as root (`UID 0`) or traversing another service's files!
4. **Encryption in Transit (`stunnel` TLS Tunnel)**:
   - NFSv4 itself has no built-in TLS. The `amazon-efs-utils` mount helper (and ECS/EKS drivers when `transitEncryption: ENABLED`) spins up a local `stunnel` TLS 1.2 proxy (`127.0.0.1:<local_port>`) forwarding encrypted traffic to Mount Target `TCP 2049`, and injects short-lived **IAM SigV4 authentication tokens** when `-o iam` is enabled.

---

## 3. Prerequisites
- **AWS Region**: `us-east-1` (`N. Virginia`).
- **IAM Permissions**:
  - Control plane: `elasticfilesystem:CreateFileSystem`, `CreateMountTarget`, `CreateAccessPoint`, `PutFileSystemPolicy`, `PutLifecycleConfiguration`, `DescribeFileSystems`, `DescribeMountTargets`, `DeleteFileSystem`.
  - EC2 / ECS / EKS / Lambda client mount permissions (when using IAM authorization): `elasticfilesystem:ClientMount`, `elasticfilesystem:ClientWrite`, `elasticfilesystem:ClientRootAccess` (only if root access required), plus `kms:Decrypt` / `kms:GenerateDataKey` if encrypted with a customer-managed KMS key.
- **Dependent Network Resources**:
  - VPC with `enableDnsSupport = true` and `enableDnsHostnames = true` (mandatory for standard EFS DNS resolution).
  - Private subnets across `>= 2` Availability Zones (`us-east-1a`, `us-east-1b`) for Multi-AZ Mount Targets.
  - **Security Groups**:
    - `App-SG` (Compute): Outbound `TCP 2049` to `EFS-SG`.
    - `EFS-SG` (Mount Targets): **Inbound `TCP 2049`** from `App-SG` (same VPC) and/or remote VPC CIDR / SG (over VPC Peering or Transit Gateway).
- **Client Software (EC2)**: `amazon-efs-utils` (or `nfs-utils` for raw NFSv4.1 mounting).

---

## 4. AWS Console: Complete Implementation

### Step 1: Create EFS Security Group
1. Open AWS Console in **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** -> **Security groups** -> **Create security group**.
3. Name: `efs-mount-target-sg`, VPC: select your target VPC.
4. **Inbound rules**: Add rule -> Type: **`NFS` (`TCP 2049`)** -> Source: select your compute Security Group (`app-sg` / `ecs-sg`) **and** if cross-VPC via Peering/TGW, add another rule allowing `NFS (TCP 2049)` from the remote VPC's subnet/CIDR (`10.20.0.0/16`).
5. **Tags**: `Name = efs-mount-target-sg`, `env = production` -> **Create security group**.

### Step 2: Create the Amazon EFS File System
1. Search **EFS** -> click **Elastic File System** -> click **Create file system** -> click **Customize** *(Why: Customize exposes Performance Mode, Throughput Mode, Encryption, Lifecycle, and Mount Targets explicitly instead of hiding defaults).*
2. **Step 1 — File system settings**:
   - **Name**: `shared-app-efs`
   - **Storage class**: **Standard** (Multi-AZ Regional) *(or `One Zone` for single-AZ cost-sensitive dev)*.
   - **Automatic backups**: Keep **Enable automatic backups** checked (integrates with [AWS Backup](./aws-backup.md)).
   - **Lifecycle management**:
     - **Transition into IA**: e.g., `30 days since last access`.
     - **Transition into Archive**: `None` (or `90 days` for rarely read cold files).
     - **Transition out of IA**: `On first access` (automatically moves hot files back to Standard).
   - **Encryption**: Check **Enable encryption of data at rest**; choose `aws/elasticfilesystem` (AWS-managed) or a customer-managed KMS key.
   - **Performance settings**:
     - **Throughput mode**: **Elastic** *(recommended for auto-scaling throughput)*.
     - **Performance mode**: **General Purpose** *(Note: Max I/O is disabled when Elastic throughput is selected)*.
   - **Tags**: `Name = shared-app-efs`, `env = production`.
   - Click **Next**.
3. **Step 2 — Network access**:
   - **VPC**: Select your storage VPC (`vpc-...`).
   - **Mount targets**: Verify **every Availability Zone** (e.g., `us-east-1a`, `us-east-1b`) has a **Private Subnet** selected and **Security group = `efs-mount-target-sg`** *(remove the `default` SG!)*.
   - Click **Next**.
4. **Step 3 — File system policy (optional)**:
   - Either keep empty initially or click **Edit** -> select policy options such as **Prevent root access by default** and **Enforce in-transit encryption for all clients** (see Section 8 JSON).
   - Click **Next**.
5. **Step 4 — Review and create**: Verify all settings -> click **Create**.

### Step 3: Create an EFS Access Point (For Container / App Isolation)
1. Open the newly created file system -> click **Access points** tab -> **Create access point**.
2. **Name**: `ecs-app-ap`.
3. **Root directory path**: `/ecs-app-data`.
4. **POSIX user**: User ID `1000`, Group ID `1000`.
5. **Root directory creation permissions**: Owner UID `1000`, Owner GID `1000`, Permissions `0755`. *(Why: EFS automatically creates `/ecs-app-data` owned by `1000:1000` on first mount so non-root ECS/EKS containers can write immediately without manual `chown` from a bastion!)*
6. Click **Create access point**.

### Step 4: Verify Mount Targets & Attach to EC2
1. Click the **Network** tab on the file system -> wait ~60s until all Mount Targets show **Mount target state = Available** and note each AZ's **IP address** (critical for cross-VPC mounts!).
2. Click the **Attach** button (top-right) to copy exact `Mount via DNS` or `Mount via IP` commands for `amazon-efs-utils` or raw `nfs4`.

---

## 5. AWS CLI: Complete Implementation

### Setup & Context (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export VPC_ID="<VPC_ID>"
export SUBNET_AZ1="<PRIVATE_SUBNET_A>"
export SUBNET_AZ2="<PRIVATE_SUBNET_B>"
export APP_SG_ID="<APP_OR_ECS_SG_ID>"
```

### 1. Create Security Group for EFS Mount Targets (`TCP 2049`)
```bash
EFS_SG_ID=$(aws ec2 create-security-group \
  --group-name "efs-mount-target-sg" \
  --description "Allow NFSv4 TCP 2049 from compute tier" \
  --vpc-id "$VPC_ID" \
  --region "$AWS_REGION" \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id "$EFS_SG_ID" \
  --protocol tcp --port 2049 \
  --source-group "$APP_SG_ID" \
  --region "$AWS_REGION"

# For Cross-VPC access (e.g., WSC2024 Day 3 Challenge 8), also allow remote VPC CIDR:
aws ec2 authorize-security-group-ingress \
  --group-id "$EFS_SG_ID" \
  --protocol tcp --port 2049 \
  --cidr "10.20.0.0/16" \
  --region "$AWS_REGION"
echo "EFS_SG_ID=$EFS_SG_ID"
```
- **What it does**: Creates `<EFS_SG_ID>` permitting NFS `TCP 2049` strictly from `$APP_SG_ID` and (if cross-VPC) remote VPC CIDR `10.20.0.0/16`.

### 2. Create Encrypted EFS File System (`General Purpose` + `Elastic` Throughput)
```bash
EFS_ID=$(aws efs create-file-system \
  --creation-token "shared-app-efs-$(date +%s)" \
  --performance-mode generalPurpose \
  --throughput-mode elastic \
  --encrypted \
  --backup \
  --tags Key=Name,Value=shared-app-efs Key=env,Value=production \
  --region "$AWS_REGION" \
  --query 'FileSystemId' --output text)
echo "EFS_ID=$EFS_ID"
```
- **Parameters explained**:
  - `--creation-token`: Idempotency token preventing duplicate file systems on retries.
  - `--performance-mode`: `generalPurpose` (immutable; required for `elastic` throughput) or `maxIO`.
  - `--throughput-mode`: `elastic` (auto-scaling; or `bursting` / `provisioned --provisioned-throughput-in-mibps <value>`).
  - `--encrypted`: Enables AES-256 encryption at rest (omit `--kms-key-id` for default `aws/elasticfilesystem`, or supply custom KMS ARN).
  - `--backup`: Turns on AWS Backup automated daily backups for this file system.
- **Expected output**: `EFS_ID=fs-0abc123456789def0`. Wait for `LifeCycleState == available`.

### 3. Configure EFS Lifecycle Management Policy
```bash
aws efs put-lifecycle-configuration \
  --file-system-id "$EFS_ID" \
  --lifecycle-policies \
    '[{"TransitionToIA":"AFTER_30_DAYS"},{"TransitionToPrimaryStorageClass":"AFTER_1_ACCESS"}]' \
  --region "$AWS_REGION"
```
- **What it does**: Moves files untouched for `30` days to `Standard-IA` (~92% cheaper storage!) and promotes them back to `Standard` immediately on first read.

### 4. Create Mount Targets in Each Availability Zone
```bash
MT1_ID=$(aws efs create-mount-target \
  --file-system-id "$EFS_ID" \
  --subnet-id "$SUBNET_AZ1" \
  --security-groups "$EFS_SG_ID" \
  --region "$AWS_REGION" \
  --query 'MountTargetId' --output text)

MT2_ID=$(aws efs create-mount-target \
  --file-system-id "$EFS_ID" \
  --subnet-id "$SUBNET_AZ2" \
  --security-groups "$EFS_SG_ID" \
  --region "$AWS_REGION" \
  --query 'MountTargetId' --output text)

# Capture Mount Target private IPs (essential for cross-VPC mounting!)
aws efs describe-mount-targets --file-system-id "$EFS_ID" --region "$AWS_REGION" \
  --query 'MountTargets[*].{Id:MountTargetId,AZ:AvailabilityZoneName,IP:IpAddress,State:LifeCycleState}' --output table
```
- **Expected output**:
  ```text
  ------------------------------------------------------------
  |                   DescribeMountTargets                   |
  +------------+--------------------+---------------+--------+
  |     AZ     |        IP          |      Id       | State  |
  +------------+--------------------+---------------+--------+
  | us-east-1a | 10.10.11.50        | fsmt-0111aaaa | available |
  | us-east-1b | 10.10.12.60        | fsmt-0222bbbb | available |
  +------------+--------------------+---------------+--------+
  ```
- **Captured Variables**: `<EFS_ID>`, `<MT1_IP>`, `<MT2_IP>`.

### 5. Create EFS Access Point
```bash
EFS_AP_ID=$(aws efs create-access-point \
  --file-system-id "$EFS_ID" \
  --posix-user Uid=1000,Gid=1000 \
  --root-directory "Path=/ecs-app-data,CreationInfo={OwnerUid=1000,OwnerGid=1000,Permissions=0755}" \
  --tags Key=Name,Value=ecs-app-ap \
  --region "$AWS_REGION" \
  --query 'AccessPointId' --output text)
echo "EFS_AP_ID=$EFS_AP_ID"
```
- **Captured Variable**: `<EFS_AP_ID>` (`fsap-...`).

### 6. Modify Throughput / Mount from EC2 / Cleanup
```bash
# Dynamically switch throughput mode later (Performance Mode cannot change, Throughput Mode CAN!)
aws efs update-file-system \
  --file-system-id "$EFS_ID" \
  --throughput-mode provisioned \
  --provisioned-throughput-in-mibps 256 \
  --region "$AWS_REGION"

# Mount inside Amazon Linux 2 / AL2023 EC2 using amazon-efs-utils with TLS + IAM + Access Point:
sudo yum install -y amazon-efs-utils
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls,iam,accesspoint=$EFS_AP_ID $EFS_ID:/ /mnt/efs

# Persist across reboots in /etc/fstab:
# <EFS_ID>:/ /mnt/efs efs _netdev,noresvport,tls,iam,accesspoint=<EFS_AP_ID> 0 0

# Cleanup (must delete Access Points & Mount Targets BEFORE deleting File System!)
aws efs delete-access-point --access-point-id "$EFS_AP_ID" --region "$AWS_REGION"
aws efs delete-mount-target --mount-target-id "$MT1_ID" --region "$AWS_REGION"
aws efs delete-mount-target --mount-target-id "$MT2_ID" --region "$AWS_REGION"
# Wait until describe-mount-targets returns empty list, then:
aws efs delete-file-system --file-system-id "$EFS_ID" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
Amazon EFS is a **continuously running, serverless managed file system**—there is **no Start, Stop, or Reboot** operation for an EFS file system.

| State (`LifeCycleState`) | Resource | Operational Impact |
|---|---|---|
| `creating` | File System / Mount Target / Access Point | Provisioning metadata and ENIs (~30–60s). Mounts fail until `available`. |
| `available` | File System / Mount Target | Ready for concurrent NFSv4.1 client mounts. *(Zero idle compute fees when empty under Elastic/Bursting!)* |
| `updating` | File System | Throughput mode or provisioned MiB/s change in progress (non-disruptive to active mounts). |
| `deleting` | Mount Target / File System | Tearing down ENIs and permanently erasing data. |

**Temporarily Disabling Client Access Without Deleting Data**:
1. Attach an explicit `Deny` statement in the **EFS File System Policy** (`put-file-system-policy`) OR remove `TCP 2049` inbound rules from `efs-mount-target-sg` (blocks new NFS sessions immediately without destroying files!).
2. On client EC2 instances, run `sudo umount /mnt/efs` (or `umount -l` if stale) to release mounts cleanly.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    subgraph VPC1["VPC-1: Storage & App (10.10.0.0/16)"]
        ECS1["ECS Fargate Task (VPC-1)"]
        MT1["EFS Mount Target 10.10.11.50 (TCP 2049)"]
        EFS["EFS fs-0abc1234 + Access Point fsap-0999"]
    end

    subgraph VPC2["VPC-2: Isolated Workload (10.20.0.0/16)"]
        ECS2["ECS Fargate Task / EKS Pod (VPC-2)"]
        R53["Route 53 PHZ (Optional DNS -> 10.10.11.50)"]
    end

    Link["VPC Peering / Transit Gateway (Bidirectional Routes)"]

    ECS1 -->|"Native EFS ID + TLS + IAM"| MT1
    ECS2 -->|"Cross-VPC TCP 2049 via Link"| Link -->|"Mount Target IP / R53 PHZ"| MT1
    MT1 --> EFS
    Lambda["VPC Lambda Function"] -->|"Mount via Access Point"| MT1
```

### Integration 1: Cross-VPC EFS Access with Amazon ECS & EKS (`WSC2024 Day 3 Challenge 8`)
- **Source -> Destination**: Containers in `VPC-2` (`10.20.0.0/16`) -> Amazon EFS Mount Targets in `VPC-1` (`10.10.0.0/16`).
- **Purpose**: Share configuration files and centralized logs across isolated workload VPCs without duplicating state.
- **Prerequisites**:
  1. **Bidirectional L3 Routing**: Active **VPC Peering** (`pcx-...`) or **AWS Transit Gateway** (`tgw-...`) between `VPC-1` and `VPC-2`, with symmetric routes in **both** VPCs' subnet Route Tables (`10.20.0.0/16 -> pcx/tgw` in `VPC-1` AND `10.10.0.0/16 -> pcx/tgw` in `VPC-2`)!
  2. **Security Group Rule (`TCP 2049`)**: `EFS-SG` in `VPC-1` allows Inbound `TCP 2049` from `VPC-2` CIDR (`10.20.0.0/16`) *(Note: Security Group ID cross-referencing works across same-Region VPC Peering, whereas **Transit Gateway requires CIDR-based SG rules** because SG ID referencing does not span TGW!)*.
  3. **Same-AZ Placement (Best Practice)**: Mount the `VPC-1` Mount Target IP residing in the **exact same Availability Zone ID** (e.g., `use1-az1`) as the `VPC-2` ECS task/EKS pod to minimize latency and cross-AZ costs.
  4. **DNS / Mount Target IP Resolution**:
     - **Option A (Amazon ECS Cross-VPC)**: Standard `efsVolumeConfiguration` only uses `<fs-id>.efs.<region>.amazonaws.com` (which fails cross-VPC unless resolved!). Fix by creating a **Route 53 Private Hosted Zone** for `<fs-id>.efs.us-east-1.amazonaws.com` (or `efs.us-east-1.amazonaws.com`) associated with `VPC-2` containing `A` records pointing to `VPC-1` Mount Target IPs (`10.10.11.50`), **OR** mount via EC2/container host `dockerVolumeConfiguration` / user-data passing the Mount Target IP directly!
     - **Option B (Amazon EKS EFS CSI Driver)**: EFS CSI Driver `v1.3.2+` supports API-based cross-VPC/cross-account resolution via `DescribeMountTargets` (requires IAM permission on the CSI Controller role!), OR define an `IP` / `mounttargetip=<MT1_IP>` parameter inside the Kubernetes `StorageClass` / `PersistentVolume` (`csi.volumeAttributes.mountTargetIp` or `mountOptions: ["tls"]`).
- **IAM Permissions**: ECS Task Role (or EKS Pod IRSA / Node Role) needs `elasticfilesystem:ClientMount`, `elasticfilesystem:ClientWrite`; if cross-account, EFS File System Policy must also allow that external AWS Account / Role.
- **ECS Task Definition Snippet (Same-VPC or Route 53 PHZ Resolved)**:
  ```json
  "volumes": [
    {
      "name": "shared-efs",
      "efsVolumeConfiguration": {
        "fileSystemId": "fs-0abc123456789def0",
        "transitEncryption": "ENABLED",
        "authorizationConfig": {
          "accessPointId": "fsap-0123456789abcdef0",
          "iam": "ENABLED"
        }
      }
    }
  ]
  ```
- **Testing**: Exec into containers in both `VPC-1` and `VPC-2` (`aws ecs execute-command` / `kubectl exec`), run `touch /mnt/efs/from-vpc2.txt`, and verify visibility from `VPC-1`.

### Integration 2: AWS Lambda + EFS (Large ML Models / Shared Libraries)
- **Source -> Destination**: VPC-attached [AWS Lambda](../03-Compute/aws-lambda.md) -> Amazon EFS Access Point.
- **Purpose**: Bypass Lambda's `/tmp` limit and `250 MB` deployment package ceiling with shared gigabytes of read/write POSIX data.
- **Setup**: Attach Lambda to the same VPC Private Subnets, ensure Lambda SG allows Outbound `TCP 2049` to `EFS-SG`, and set `FileSystemConfigs` (`Arn: <ACCESS_POINT_ARN>`, `LocalMountPath: /mnt/data`). Note: **Lambda requires an EFS Access Point** (cannot mount raw EFS root!).

---

## 8. Security and Encryption
- **Encryption at Rest**: Enabled at file system creation (`--encrypted`), using AES-256 via AWS-managed key (`aws/elasticfilesystem`) or Customer-Managed KMS Key (CMK). Cannot be toggled after creation!
- **Encryption in Transit**: Enforced via **TLS 1.2** using `amazon-efs-utils` (`-o tls`) or ECS/EKS `transitEncryption: ENABLED`.
- **IAM Authorization & EFS File System Policy**:
  - Combine **IAM Identity Policies** on EC2/ECS/Lambda roles (`elasticfilesystem:ClientMount`, `elasticfilesystem:ClientWrite`) with an **EFS File System Policy** (`put-file-system-policy`) that explicitly **denies** unencrypted (non-TLS) mounts and disables root access (`UID 0`) unless explicitly required:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "EnforceTLSAndNoRoot",
        "Effect": "Deny",
        "Principal": { "AWS": "*" },
        "Action": "*",
        "Resource": "arn:aws:efs:us-east-1:<ACCOUNT_ID>:file-system/<EFS_ID>",
        "Condition": {
          "Bool": { "aws:SecureTransport": "false" }
        }
      },
      {
        "Sid": "AllowIAMClientMountWrite",
        "Effect": "Allow",
        "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:role/<WORKLOAD_ROLE>" },
        "Action": [
          "elasticfilesystem:ClientMount",
          "elasticfilesystem:ClientWrite"
        ],
        "Resource": "arn:aws:efs:us-east-1:<ACCOUNT_ID>:file-system/<EFS_ID>"
      }
    ]
  }
  ```

### Security Checklist
- **[Mandatory]** Enable **Encryption at Rest** (`--encrypted`) at creation time (cannot be added afterward without migrating to a new EFS file system!).
- **[Mandatory]** Restrict `efs-mount-target-sg` Inbound `TCP 2049` strictly to workload Security Groups (or exact remote VPC CIDR over Peering/TGW)—never `0.0.0.0/0`.
- **[Mandatory]** Enforce **TLS encryption in transit** (`aws:SecureTransport: true` in File System Policy + `-o tls` / `transitEncryption: ENABLED`).
- **[Recommended]** Use **EFS Access Points** with non-root `PosixUser` (`UID 1000`, `GID 1000`) and IAM authorization (`-o iam`) for multi-tenant containers and microservices.
- **[Recommended]** Enable **AWS Backup** (`--backup`) on the file system for point-in-time recovery against ransomware or `rm -rf` accidents.
- **[Optional]** Use a Customer-Managed KMS Key (CMK) with annual rotation for compliance-regulated workloads.
- **[Competition-Specific]** In **WSC2024 Day 3 Challenge 8**, verify **TCP `2049`** SG rules allow the **remote VPC's CIDR/SG**, verify **bidirectional Peering/TGW routes** exist, and verify **no SSH port 22** rules are opened while debugging!

---

## 9. Monitoring
Monitor EFS under CloudWatch Namespace **`AWS/EFS`**:

| CloudWatch Metric | Healthy Target | What Abnormal Values Indicate |
|---|---|---|
| **`ClientConnections`** | Equals expected count of mounted EC2/ECS/EKS nodes | Drops to `0` if clients crashed, were unmounted, or SG/network broke. |
| **`PercentIOLimit`** | `< 80%` *(General Purpose mode only)* | Approaching `100%` means you are hitting General Purpose IOPS ceiling—optimize metadata calls, reduce small-file `stat` loops, or evaluate Max I/O/OpenZFS. |
| **`BurstCreditBalance`** | `> 0` *(Bursting mode only)* | Hitting **`0`** throttles throughput down to baseline (`50 KiB/s` per GiB)—**switch immediately to `Elastic` or `Provisioned` throughput!** |
| **`PermittedThroughput`** vs **`TotalIOBytes`** | `TotalIOBytes/60 < PermittedThroughput` | When `MeteredIOBytes` saturates `PermittedThroughput`, client I/O throttles (`DataReadIOBytes` + `DataWriteIOBytes` + `MetadataIOBytes`). |
| **`StorageBytes`** | Tracks `Standard`, `IA`, and `Archive` distribution | Confirms Lifecycle transitions to `Standard-IA` are reducing cost. |

- **Auditing**: **AWS CloudTrail** logs all control-plane calls (`CreateFileSystem`, `CreateMountTarget`, `PutFileSystemPolicy`, `DeleteFileSystem`) plus IAM-authorized `ClientMount` events.

---

## 10. Verification

### 1. Console Checks
1. **EFS -> File systems -> `<EFS_ID>`**:
   - **File system state** = `Available`, **Encrypted** = `Yes`, **Throughput mode** = `Elastic` (or `Provisioned`), **Performance mode** = `General Purpose`.
2. **Network tab**: Mount Targets exist in all active AZs, **Mount target state** = `Available`, Security Group = `efs-mount-target-sg` (NOT `default`).
3. **Access points tab**: Access Point shows `Access point state = Available` with `UID/GID 1000` and `/ecs-app-data`.

### 2. CLI & Live Mount Verification Commands
```bash
# 1. Verify File System, Mount Targets, Lifecycle, and File System Policy
aws efs describe-file-systems --file-system-id "$EFS_ID" --region us-east-1 \
  --query 'FileSystems[0].{State:LifeCycleState,Encrypted:Encrypted,Perf:PerformanceMode,Thru:ThroughputMode,MountTargets:NumberOfMountTargets}'
aws efs describe-mount-targets --file-system-id "$EFS_ID" --region us-east-1
aws efs describe-lifecycle-configuration --file-system-id "$EFS_ID" --region us-east-1

# 2. Test TCP 2049 reachability from client EC2/Container (local VPC or cross-VPC!)
nc -zv <MOUNT_TARGET_IP_OR_DNS> 2049

# 3. Verify active mount & cross-node POSIX sharing
df -hT | grep efs
mount | grep nfs4
echo "hello-$(hostname)-$(date)" | sudo tee -a /mnt/efs/healthcheck.log
cat /mnt/efs/healthcheck.log
```
- **Failure Indicators**: `nc -zv` hangs (`Connection timed out`) -> SG missing `TCP 2049` or Peering/TGW route missing; `mount.nfs4: access denied by server` -> EFS File System Policy or IAM auth failure; `mount.nfs4: Failed to resolve server` -> VPC `enableDnsHostnames` off or cross-VPC DNS missing!

---

## 11. Troubleshooting

### Scenario 1: Mount Hangs Indefinitely (`Connection Timed Out`) — Same-VPC or Cross-VPC
- **Symptom**: `mount -t efs ...` or ECS task startup hangs and times out with `mount.nfs4: Connection timed out` or `ResourceInitializationError`.
- **Diagnosis**: Security Group blocking `TCP 2049`, Mount Target missing in the client's AZ, or cross-VPC Peering/TGW routes missing (`WSC2024 Day 3 Challenge 8`).
- **Diagnostic Commands**:
  ```bash
  aws efs describe-mount-targets --file-system-id "$EFS_ID" --region us-east-1 \
    --query 'MountTargets[*].{AZ:AvailabilityZoneName,IP:IpAddress,SG:MountTargetId}'
  aws efs describe-mount-target-security-groups --mount-target-id "$MT1_ID" --region us-east-1
  # From client host:
  nc -zv <MOUNT_TARGET_IP> 2049
  ```
- **Root Cause**: Either `efs-mount-target-sg` did not permit `TCP 2049` from the client SG / remote VPC CIDR (`10.20.0.0/16`), OR the Peering/TGW route table lacked a return route back to `10.20.0.0/16`!
- **Fix**: Add Inbound `TCP 2049` on `efs-mount-target-sg` from the client SG / remote VPC CIDR, confirm symmetric routes in both VPCs' route tables, and confirm Network ACLs allow `TCP 2049` + ephemeral `1024–65535`.
- **Verification**: `nc -zv <MOUNT_TARGET_IP> 2049` returns `succeeded!` immediately and container/EC2 mounts cleanly.

### Scenario 2: Cross-VPC Mount Fails with `Failed to resolve server fs-xxxx.efs.us-east-1.amazonaws.com`
- **Symptom**: Works in `VPC-1`, fails in `VPC-2` over Peering/Transit Gateway with DNS resolution error.
- **Diagnosis**: AWS EFS automatic DNS names only resolve inside the EFS file system's native VPC (`VPC-1`).
- **Diagnostic Commands**:
  ```bash
  dig +short ${EFS_ID}.efs.us-east-1.amazonaws.com
  ```
- **Root Cause**: `VPC-2` DNS Resolver has no private DNS entries for `VPC-1`'s EFS mount targets.
- **Fix**: Either mount directly via the same-AZ **Mount Target IP** (`sudo mount -t nfs4 -o nfsvers=4.1 <MT_IP>:/ /mnt/efs`), OR create a **Route 53 Private Hosted Zone** for `${EFS_ID}.efs.us-east-1.amazonaws.com` associated with `VPC-2` mapping an `A` record to `<MT_IP>` (or use EKS EFS CSI Driver `v1.3.2+` API-based resolution).
- **Verification**: `dig` resolves to `<MT_IP>` (`10.10.x.x`) and mount succeeds.

### Scenario 3: `mount.nfs4: access denied by server` or `Permission denied` Inside Mounted Folder
- **Symptom**: TCP `2049` succeeds, yet mount fails with `access denied`, or non-root container (`UID 1000`) gets `Permission denied` writing to `/mnt/efs`.
- **Diagnosis**: Either File System Policy enforces TLS/IAM while client mounted without `-o tls,iam`, OR container `UID 1000` tries to write to an EFS root owned by `root:root (0:0)` with `0755`.
- **Diagnostic Commands**:
  ```bash
  aws efs describe-file-system-policy --file-system-id "$EFS_ID" --region us-east-1
  ls -ldn /mnt/efs
  ```
- **Root Cause**: Missing `-o tls,iam` / missing `elasticfilesystem:ClientMount` IAM permission, OR mounting EFS root `/` instead of an Access Point configured with `CreationInfo` `UID=1000, GID=1000`.
- **Fix**: Attach an **EFS Access Point** (`Uid=1000, Gid=1000, Permissions=0755`), mount with `tls,iam,accesspoint=$EFS_AP_ID`, and ensure the workload IAM role grants `ClientMount` + `ClientWrite`.
- **Verification**: Container writes a test file under `/mnt/efs` successfully as `UID 1000`.

### Scenario 4: Severe Slowdown on Small File System (`BurstCreditBalance = 0`)
- **Symptom**: EFS latency spikes from `2 ms` to `500+ ms` and throughput stalls at ~`1 MB/s` on a `20 GiB` file system.
- **Diagnosis**: File system was created in legacy `Bursting` throughput mode and exhausted all burst credits.
- **Diagnostic Commands**:
  ```bash
  aws efs describe-file-systems --file-system-id "$EFS_ID" --query 'FileSystems[0].{ThruMode:ThroughputMode,SizeBytes:SizeInBytes.Value}'
  ```
- **Root Cause**: A `20 GiB` Bursting file system receives only `20 * 50 KiB/s = 1 MiB/s` baseline once burst credits hit `0`.
- **Fix**: Switch immediately (non-disruptively!) to **Elastic** throughput:
  ```bash
  aws efs update-file-system --file-system-id "$EFS_ID" --throughput-mode elastic --region us-east-1
  ```
- **Verification**: `ThroughputMode` reports `elastic` (`updating` -> `available`) and I/O latency returns to normal.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Component | Pricing (`us-east-1`) | Cost Optimization & Billing Traps |
|---|---|---|
| **Standard Storage** | `$0.30 / GB-month` | Enable **Lifecycle Management** (`30 days -> Standard-IA`) to drop cold data to `$0.016 / GB-month`! *(Note: IA & Archive charge small per-GB read/write access fees).* |
| **One Zone Storage** | `$0.16 / GB-month` (`$0.0133` One Zone-IA) | ~47% cheaper for single-AZ dev/CI workloads where Multi-AZ isn't required. |
| **Elastic Throughput** | `$0.03/GB` read, `$0.06/GB` write | **Zero idle cost!** Best default for spiky/unpredictable workloads. If sustained high throughput > 24/7, compare against `Provisioned` (`$6.00 / MiB/s-month`). |
| **Cross-AZ Mount Traffic** | `$0.01/GB` in + `$0.01/GB` out (`$0.02/GB` total) | **Billing Trap**: Always mount the Mount Target in the **same AZ** as the compute resource! |

### Safe Dependency-Ordered Cleanup
1. Unmount from all EC2 instances (`umount /mnt/efs`) and stop ECS tasks / delete EKS pods/PVCs referencing `$EFS_ID`.
2. Delete Access Points: `aws efs delete-access-point --access-point-id $EFS_AP_ID`.
3. Delete all Mount Targets: `aws efs delete-mount-target --mount-target-id $MT_ID` (wait ~30s until `describe-mount-targets` returns `[]`).
4. Delete File System: `aws efs delete-file-system --file-system-id $EFS_ID`.
5. Delete Security Group: `aws ec2 delete-security-group --group-id $EFS_SG_ID`.

---

## 13. Competition Quick Notes
- **WSC2024 Day 3 Challenge 8 (`ECS Troubleshooting`)**:
  - Two isolated VPCs sharing EFS -> verify **VPC Peering or Transit Gateway bidirectional routes**, verify **`EFS-SG` Inbound `TCP 2049`** permits the remote VPC CIDR/SG, verify Mount Targets exist in active AZs, and resolve cross-VPC EFS via **Mount Target IP** or **Route 53 Private Hosted Zone**!
- **Key Architectural Decisions**:
  - Always use **`General Purpose` + `Elastic` throughput** unless sustained high throughput justifies `Provisioned` (`Max I/O` cannot use `Elastic`!).
  - Use **EFS Access Points + `tls` + `iam`** for ECS Fargate and EKS containers—and remember **Lambda requires an Access Point**.
  - Never disable encryption at rest or open `TCP 2049` to `0.0.0.0/0`.

---

## 14. Official References
- [What Is Amazon EFS?](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Amazon EFS Performance & Throughput Modes](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [Mounting EFS File Systems from Another VPC or AWS Account](https://docs.aws.amazon.com/efs/latest/ug/efs-mount-helper.html#mount-fs-cross-account-vpc)
- [Working with Amazon EFS Access Points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)
- [Using EFS with Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/efs-volumes.html)
- [AWS CLI Reference — `aws efs create-file-system`](https://docs.aws.amazon.com/cli/latest/reference/efs/create-file-system.html)
- Related Handbook Guides: [EFS Integration with ECS & EKS](../09-Containers-and-Kubernetes/efs-integration-with-ecs-eks.md) | [Amazon FSx](./amazon-fsx.md) | [AWS Backup](./aws-backup.md)
