# Amazon Machine Image (AMI)

## 1. Introduction

An **Amazon Machine Image (AMI)** is a regional, immutable virtual machine template containing the operating system, kernel/boot configuration, pre-installed runtime packages, application binaries, block device mappings, and launch permissions required to launch one or more identical **Amazon EC2** instances. Rather than manually installing packages and configuring services via slow User Data scripts every time an instance boots or an Auto Scaling Group scales out, baking a **Golden AMI** produces a deterministic, fast-booting, security-hardened image ready for instant scale-out.

### Purpose and Real-World Examples
- **Golden Image Pipelines (Immutable Infrastructure)**: Pre-baking OS patches, CIS hardening baselines, SSM Agent, CloudWatch Agent, and runtime dependencies into an encrypted Golden AMI via EC2 Image Builder or Packer so Auto Scaling instances join load balancers in under 60 seconds.
- **Disaster Recovery & Multi-Region Deployment**: Copying a hardened production AMI from `us-east-1` (`N. Virginia`) to `us-west-2` (`Oregon`) while re-encrypting its underlying EBS snapshots with a destination-region KMS Customer-Managed Key (CMK).
- **Backup & Forensic Cloning**: Capturing an instant point-in-time clone of a misbehaving or production EC2 instance before applying risky upgrades or performing forensic analysis in an isolated subnet.

### Competition & General Use Cases
- **WorldSkills 2024 TP53 Day 1 (AL2 `x86_64` Compatibility Notes)**: The pre-compiled competition binaries `DataProcessingAPP` and `DataExtractionAPP` (from `s3://tp53-day1-game-assets-2024`) are compiled for **64-bit `x86_64` Linux with Amazon Linux 2 shared libraries** (`glibc` 2.26 / OpenSSL 1.0/1.1). Selecting an **Amazon Linux 2 (`x86_64`)** AMI (or running an AL2 `x86_64` container) avoids `Exec format error` (`arm64`) and missing shared-library failures (`libssl.so.10`/`1.1` on Amazon Linux 2023 or Ubuntu 24.04)!
- **Default OS Username & Package Manager Trap**: Competition labs mix Amazon Linux 2/2023 (`ec2-user`) and Ubuntu (`ubuntu`). Using the wrong username triggers `Permission denied (publickey)` immediately during SSH or EC2 Instance Connect sessions.
- **IndiaSkills 2025 & Auto Scaling Launch Templates**: Replacing slow 5-minute User Data `dnf install` bootstraps with pre-baked Golden AMIs inside Launch Templates so EC2 Auto Scaling passes ALB health checks fast during traffic spikes (`SRR >= 90%`).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Constraints |
|---|---|---|
| **Boot Speed & Consistency** | Eliminates runtime `dnf`/`apt` repo failures and slashes ASG scale-out time from minutes to seconds | Static snapshot in time — requires periodic rebuilds (Golden AMI pipeline) to pick up new OS CVEs |
| **Multi-Region & Sharing** | Easily copied across Regions (`copy-image`) or shared cross-account via Launch Permissions | AMIs are **strictly Region-scoped** (`ami-xxx` in `us-east-1` does not exist in `us-west-2`); cross-account sharing requires CMK encryption (never `aws/ebs`) |
| **Security Baseline** | Enforces IMDSv2 (`HttpTokens=required`), disabled root SSH, pre-configured CloudWatch/SSM agents | Carelessly capturing an AMI without cleaning SSH host keys, bash history, or secrets bakes credentials into the snapshot |
| **Cost & Lifecycle** | Launching from AWS Marketplace/Quick Start OS AMIs adds `$0` image fee (Linux) | Deregistering an AMI (`deregister-image`) **does NOT delete underlying EBS snapshots**—orphaned snapshots silently incur `$0.05/GB-month`! |

### When to Use vs. When NOT to Use
- **Use a Custom Golden AMI when**: Boot time matters (Auto Scaling Groups), workloads run in air-gapped private subnets without package repo access, or legacy/competition software requires exact pinned OS libraries (e.g., WSC2024 AL2 `x86_64` binaries).
- **Use Official AWS / Canonical SSM-Resolved AMIs + Light User Data when**: Running rapid prototypes or single instances where patching latest packages at launch is preferred over maintaining an image pipeline.
- **Do NOT use EC2 AMIs when**: Deploying stateless containers on **Amazon ECS Fargate** or **AWS Lambda**—package dependencies into **Docker images in Amazon ECR** or Lambda container images instead.

---

## 2. Architecture

### Internal Workings & AMI Anatomy
An **Amazon EBS-backed AMI** (the modern standard; legacy S3-backed Instance Store AMIs are deprecated for general workloads) consists of four linked metadata and storage elements managed across EC2 and S3-backed EBS Snapshots:

1. **Root & Data EBS Snapshots (`snap-xxx`)**: Incremental point-in-time block snapshots stored transparently inside AWS-managed Amazon S3 storage. Every EBS-backed AMI references at least one root snapshot (`BlockDeviceMappings`) plus optional secondary volume snapshots.
2. **Block Device Mapping**: Declares how snapshots map to device names (`/dev/xvda` or `/dev/sda1` for root, `/dev/sdf` for data), volume types (`gp3`), sizes, and `DeleteOnTermination` flags when EC2 instances launch.
3. **Launch & Platform Metadata**:
   - **Architecture**: `x86_64` vs `arm64` (must match EC2 instance family—`t3`/`m6i`/`c6i` vs `t4g`/`m7g`).
   - **Virtualization Type**: `hvm` (Hardware Virtual Machine—universal modern requirement; `paravirtual` is legacy).
   - **Boot Mode**: `uefi` or `legacy-bios` (or `uefi-preferred` on AL2023/modern Nitro instances).
   - **ENA Support (`EnaSupport=true`)**: Elastic Network Adapter driver flag required by all Nitro/current-generation instances (`t3`, `m5`, `c6i`, etc.).
   - **IMDS Support (`ImdsSupport=v2.0`)**: Baked into modern AMIs like **Amazon Linux 2023**, enforcing IMDSv2 by default on new launches.
4. **Launch Permissions (`launchPermission`)**: Controls whether the AMI is `Private` (default), shared with specific AWS Account IDs / Organizations / OUs, or `Public` (avoid!).

### Official OS Families Comparison (Competition Quick Reference)

| OS Distribution | Default SSH / Connect User | Package Manager | Default IMDS Behavior | WSC2024 / Competition Notes |
|---|---|---|---|---|
| **Amazon Linux 2023 (AL2023)** | `ec2-user` | `dnf` | **IMDSv2 enforced (`v2.0`)** | Modern default for new AWS workloads; uses OpenSSL 3 / newer `glibc` |
| **Amazon Linux 2 (AL2)** | `ec2-user` | `yum` (`amazon-linux-extras`) | IMDSv1/v2 optional unless locked | **Best match for WSC2024 Day 1 pre-compiled binaries (`DataProcessingAPP`, `DataExtractionAPP`)** |
| **Ubuntu LTS (22.04 / 24.04)** | `ubuntu` | `apt` | Optional unless locked | Canonical Owner ID **`099720109477`**; SSM Agent pre-installed via Snap |
| **Red Hat Enterprise Linux** | `ec2-user` / `cloud-user` | `dnf` / `yum` | Optional | Enterprise licensed AMI (higher hourly OS fee) |
| **Debian** | `admin` | `apt` | Optional | Debian official owner ID `136693071363` |
| **Windows Server** | `Administrator` | `winget` / MSI | Optional | Password encrypted by EC2 using RSA key pair (`.pem`); requires RDP/Fleet Manager |

### AMI Creation, Cross-Region Encrypted Copy, and Instance Launch Flow

```mermaid
flowchart TD
    SourceEC2["Source EC2 Instance (us-east-1, Configured + Cleaned)"]
    CreateImg["CreateImage API (Reboot Quiesce OR --no-reboot)"]
    SnapSrc["Source EBS Snapshot (Encrypted with KMS CMK A)"]
    AMISrc["Golden AMI (ami-src in us-east-1)"]

    SourceEC2 --> CreateImg
    CreateImg --> SnapSrc
    SnapSrc --- AMISrc

    subgraph TargetRegion["Destination Region (us-west-2)"]
        CopyAPI["CopyImage API (--encrypted --kms-key-id CMK_B)"]
        SnapDst["Copied EBS Snapshot (Re-encrypted with KMS CMK B)"]
        AMIDst["Target AMI (ami-dst in us-west-2)"]
        LaunchTgt["Launch Multi-Region EC2 / ASG Fleet"]
    end

    AMISrc -->|"Cross-Region AWS Backbone Copy"| CopyAPI
    SnapSrc -->|"Block Re-Encryption"| CopyAPI
    CopyAPI --> SnapDst
    SnapDst --- AMIDst
    AMIDst -->|"run-instances / Launch Template"| LaunchTgt
```

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region** | `us-east-1` (`N. Virginia`) — AMIs and EBS snapshots exist only in the Region where they are created or copied |
| **AWS Account & IAM Role** | `LabRole` (IndiaSkills) or `HengHaTeamRole` (WSC2024) |
| **Required IAM Permissions** | `ec2:DescribeImages`, `ec2:CreateImage`, `ec2:CopyImage`, `ec2:ModifyImageAttribute`, `ec2:RegisterImage`, `ec2:DeregisterImage`, `ec2:EnableImageDeprecation`, `ec2:CreateTags`, `ec2:DeleteSnapshot`, `ssm:GetParameter` |
| **KMS Permissions (For Encrypted AMIs)** | `kms:CreateGrant`, `kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKeyWithoutPlaintext`, `kms:ReEncrypt*`, `kms:DescribeKey` on source & target **Customer-Managed Keys (CMKs)** |
| **Dependent Resources** | Source EC2 instance (running or stopped) with clean OS state, or official SSM Public Parameter path for AWS/Canonical AMIs |
| **Local CLI Tools** | AWS CLI v2 (`aws --version >= 2.15`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Create a Custom Golden AMI from a Hardened EC2 Instance
1. **Verify Region**: Confirm top-right AWS Console selector shows **US East (N. Virginia) `us-east-1`**.
2. **Prepare Source Instance**: Connect via SSM Session Manager to the configured EC2 instance (`app-server-01`) and sanitize state before imaging:
   ```bash
   sudo rm -f /etc/ssh/ssh_host_* ~/.ssh/authorized_keys
   sudo cloud-init clean --logs
   history -c
   ```
   *(Why: Prevents baking duplicate SSH host keys, user access keys, or stale `cloud-init` run markers into cloned instances.)*
3. **Open EC2 Console**: Search `EC2` -> **Instances** -> select your source EC2 instance.
4. **Launch Create Image Wizard**: Click **Actions** -> **Image and templates** -> **Create image**.
5. **Configure Image Settings**:
   - **Image name**: `golden-al2-app-v1-2025` (must be unique per Region per account).
   - **Image description**: `Hardened AL2 x86_64 Golden Image with SSM and CloudWatch Agent`.
   - **No reboot**: Keep **unchecked** (recommended for production consistency — EC2 cleanly stops, syncs/flushes filesystem buffers to EBS, creates snapshot, and restarts; check **Enable** only if zero-downtime live imaging is unavoidable and you accept crash-consistent disk state).
   - **Instance volumes**: Review root volume (`/dev/xvda`), volume size (`20 GiB`), volume type (`gp3`), **Delete on termination** (`Yes`), and **Encrypted** (`Yes`).
   - **Tags**: Select **Tag image and snapshots together** (or add separately) -> add `Name = golden-al2-app-v1`, `env = prod`, `owner = cloud-team`.
6. Click **Create image**.
7. **Verify AMI Availability**:
   - In the left navigation pane under **Images**, click **AMIs** (filter: **Owned by me**).
   - Wait until **Status** transitions from `Pending` to **`Available`** (copy `ami-0...`).

### Part B: Copy & Re-Encrypt an AMI to Another Region (`us-east-1` -> `us-west-2`)
1. In **EC2 -> Images -> AMIs** (`us-east-1`), select your `Available` custom AMI (`golden-al2-app-v1-2025`).
2. Click **Actions** -> **Copy AMI**.
3. Configure Copy Options:
   - **Destination region**: Select **US West (Oregon) `us-west-2`**.
   - **Name**: `golden-al2-app-v1-2025-west2`.
   - **Encrypt target EBS snapshots**: Check **Enable** — *Why*: Mandatory when copying unencrypted AMIs to enforce encryption at rest, or when converting an `aws/ebs`-encrypted AMI to a target CMK!
   - **KMS key**: Select your Customer-Managed KMS Key (`alias/prod-ebs-west2-cmk`) in `us-west-2` (or default `aws/ebs` if cross-account sharing is NOT required).
   - **Copy tags**: Check to preserve metadata tags in the destination region.
4. Click **Copy AMI**, switch the Console Region selector to **`us-west-2`**, open **AMIs**, and wait until Status becomes **`Available`**.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Set Region & Verify Official Latest AMIs (SSM Public Parameters)
```bash
export AWS_REGION="us-east-1"

# Latest Amazon Linux 2023 x86_64 AMI
AL2023_X86=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --region $AWS_REGION --query 'Parameter.Value' --output text)

# Latest Amazon Linux 2 x86_64 AMI (WSC2024 Day 1 Binary Compatibility!)
AL2_X86=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2 --region $AWS_REGION --query 'Parameter.Value' --output text)

# Latest Amazon Linux 2023 arm64 (Graviton) AMI
AL2023_ARM=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 --region $AWS_REGION --query 'Parameter.Value' --output text)

# Latest Ubuntu 22.04 LTS x86_64 AMI (Canonical Official Owner 099720109477)
UBUNTU_X86=$(aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/22.04/stable/current/amd64/hvm/ebs-gp2/ami-id --region $AWS_REGION --query 'Parameter.Value' --output text)

echo "AL2023_X86=$AL2023_X86 | AL2_X86=$AL2_X86 | AL2023_ARM=$AL2023_ARM | UBUNTU_X86=$UBUNTU_X86"
```
- **What it does**: Resolves exact regional AMI IDs programmatically without hardcoding stale AMI IDs that break across Regions or get deprecated.
- **Expected output**:
```text
AL2023_X86=ami-0c101f26f147fa7fd | AL2_X86=ami-051f8a213df8bc089 | AL2023_ARM=ami-0a1b2c3d4e5f67890 | UBUNTU_X86=ami-0fc5d935ebf8bc3bc
```
*(Illustrative AMI IDs shown; live queries return the latest patched build in `us-east-1`.)*

### Step 1: Create a Custom Golden AMI (`create-image`) with Atomic Tags
```bash
GOLDEN_AMI_ID=$(aws ec2 create-image \
  --instance-id "$INSTANCE_ID" \
  --name "golden-al2-app-v1-$(date +%Y%m%d-%H%M)" \
  --description "Hardened AL2 x86_64 Golden AMI" \
  --tag-specifications 'ResourceType=image,Tags=[{Key=Name,Value=golden-al2-app-v1},{Key=env,Value=prod}]' 'ResourceType=snapshot,Tags=[{Key=Name,Value=golden-al2-app-v1-snap},{Key=env,Value=prod}]' \
  --region $AWS_REGION \
  --query 'ImageId' \
  --output text)

echo "Creating GOLDEN_AMI_ID=$GOLDEN_AMI_ID"
aws ec2 wait image-available --image-ids "$GOLDEN_AMI_ID" --region $AWS_REGION
```
- **What it does**: Cleanly reboots/snapshots `$INSTANCE_ID` (omit `--no-reboot` for filesystem consistency; add `--no-reboot` only if live capture is mandatory), creates the AMI, tags both the AMI and underlying EBS snapshot, and waits until `available`.
- **Captured variable**: `$GOLDEN_AMI_ID` (e.g., `ami-0123456789abcdef0`).

### Step 2: Inspect AMI Metadata, Architecture & Backing Snapshot IDs
```bash
aws ec2 describe-images \
  --image-ids "$GOLDEN_AMI_ID" \
  --region $AWS_REGION \
  --query 'Images[0].{ImageId:ImageId,State:State,Arch:Architecture,Virt:VirtualizationType,Imds:ImdsSupport,Boot:BootMode,Ena:EnaSupport,SnapIds:BlockDeviceMappings[*].Ebs.SnapshotId,Encrypted:BlockDeviceMappings[*].Ebs.Encrypted}'
```
- **What it does**: Verifies `State=available`, architecture (`x86_64` vs `arm64`), IMDSv2 flag, ENA support, and captures backing snapshot IDs for retention/cleanup tracking.
- **Expected output**:
```json
{
    "ImageId": "ami-0123456789abcdef0",
    "State": "available",
    "Arch": "x86_64",
    "Virt": "hvm",
    "Imds": "v2.0",
    "Boot": "uefi-preferred",
    "Ena": true,
    "SnapIds": [
        "snap-0987654321fedcba0"
    ],
    "Encrypted": [
        true
    ]
}
```

### Step 3: Copy & Re-Encrypt an AMI Cross-Region (`us-east-1` -> `us-west-2`)
```bash
TARGET_REGION="us-west-2"

COPIED_AMI_ID=$(aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id "$GOLDEN_AMI_ID" \
  --region "$TARGET_REGION" \
  --name "golden-al2-app-v1-west2" \
  --description "Encrypted DR copy from us-east-1" \
  --encrypted \
  --kms-key-id "$TARGET_REGION_CMK_ARN" \
  --copy-image-tags \
  --query 'ImageId' \
  --output text)

echo "Copying to TARGET_REGION=$TARGET_REGION -> COPIED_AMI_ID=$COPIED_AMI_ID"
aws ec2 wait image-available --image-ids "$COPIED_AMI_ID" --region "$TARGET_REGION"
```
- **What it does**: Copies `$GOLDEN_AMI_ID` from `us-east-1` to `us-west-2`, re-encrypts its backing snapshot(s) with `$TARGET_REGION_CMK_ARN` (`--encrypted`), and preserves tags (`--copy-image-tags`).
- **Note**: Remember `--region` specifies the **destination** region (`us-west-2`), while `--source-region` specifies where the source AMI lives (`us-east-1`)!
- **Captured variable**: `$COPIED_AMI_ID`.

### Step 4: Share an Encrypted AMI Cross-Account & Configure Deprecation
```bash
# Share AMI launch permission with another AWS account (only works if snapshot uses Customer-Managed KMS Key, NOT aws/ebs!)
aws ec2 modify-image-attribute \
  --image-id "$GOLDEN_AMI_ID" \
  --launch-permission "Add=[{UserId=210987654321}]" \
  --region $AWS_REGION

# Set automated deprecation timestamp (prevents accidental selection of old AMIs)
aws ec2 enable-image-deprecation \
  --image-id "$GOLDEN_AMI_ID" \
  --deprecate-at "2027-01-01T00:00:00Z" \
  --region $AWS_REGION
```
- **What it does**: Grants launch permissions to a target AWS account (requires also sharing the CMK key policy!) and schedules deprecation metadata.

### Step 5: Safe AMI Deregistration AND Backing Snapshot Cleanup
```bash
# 1. Capture snapshot IDs BEFORE deregistering the AMI!
SNAP_IDS=$(aws ec2 describe-images --image-ids "$GOLDEN_AMI_ID" --region $AWS_REGION --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' --output text)

# 2. Deregister the AMI
aws ec2 deregister-image --image-id "$GOLDEN_AMI_ID" --region $AWS_REGION

# 3. Delete backing EBS snapshots to stop ongoing snapshot storage charges!
for snap in $SNAP_IDS; do
  aws ec2 delete-snapshot --snapshot-id "$snap" --region $AWS_REGION
  echo "Deleted snapshot $snap"
done
```
- **What it does**: Avoids the classic AWS billing leak where `deregister-image` leaves orphaned `snap-*` snapshots charging indefinitely.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**An AMI is a static, immutable template artifact—it has NO running compute state (`Start`/`Stop`/`Reboot` do not apply to AMIs themselves).** Instead, an AMI follows a **creation, availability, deprecation, and deregistration lifecycle**:

| Lifecycle Phase | State / API | Control-Plane Behavior | Operational Impact |
|---|---|---|---|
| **Create / Copy** | `pending` -> `available` | `CreateImage` / `CopyImage` / `RegisterImage` | Backing EBS snapshot(s) created in S3-backed storage; cannot launch instances until `available` |
| **Share / Restrict** | `available` | `ModifyImageAttribute` (`LaunchPermission`) | Grants/revokes cross-account/Org launch access; requires CMK permissions for encrypted snapshots |
| **Deprecate / Disable** | `available` (deprecated) or `disabled` | `EnableImageDeprecation` / `DisableImage` | Deprecated AMIs are hidden from default search and Warn in Console/API; `DisableImage` blocks new launches without deleting snapshots |
| **Re-enable** | `available` | `EnableImage` | Restores a disabled AMI to launchable state |
| **Deregister (Delete)** | `deregistered` | `DeregisterImage` | Permanently removes the AMI ID; **running EC2 instances launched from it continue running unaffected**, and **backing snapshots remain billed until explicitly deleted** (`delete-snapshot`)! |

---

## 7. Service-to-Service Integration

### Integration 1: AMI -> EC2 Auto Scaling Launch Templates
- **Source / Destination**: Custom Golden AMI (`ami-*`) -> EC2 Launch Template -> Auto Scaling Group (ASG).
- **Purpose**: Enables sub-60-second horizontal scale-out with pre-baked packages, SSM Agent, CloudWatch Agent, and security hardening.
- **Prerequisites**: `Available` AMI in `us-east-1` matching Launch Template instance architecture (`x86_64` vs `arm64`).
- **IAM Permissions**: `ec2:CreateLaunchTemplate`, `ec2:CreateLaunchTemplateVersion`, `autoscaling:UpdateAutoScalingGroup`, `iam:PassRole`.
- **Network / Security**: Launch Template sets `MetadataOptions.HttpTokens=required` (IMDSv2) and encrypted EBS block device mapping (`gp3`).
- **CLI Commands**:
```bash
LT_ID=$(aws ec2 create-launch-template \
  --launch-template-name app-golden-lt \
  --launch-template-data "{\"ImageId\":\"$GOLDEN_AMI_ID\",\"InstanceType\":\"t3.micro\",\"MetadataOptions\":{\"HttpEndpoint\":\"enabled\",\"HttpTokens\":\"required\"},\"IamInstanceProfile\":{\"Name\":\"$EC2_PROFILE_NAME\"}}" \
  --region us-east-1 --query 'LaunchTemplate.LaunchTemplateId' --output text)
```
- **Troubleshooting**: ASG fails with `InvalidAMIID.NotFound` -> Launch Template points to an AMI from a different Region or a deregistered AMI; update Launch Template version to `$Latest` with the SSM-resolved or current Golden AMI.

### Integration 2: EC2 Image Builder -> AMI -> AWS Systems Manager Parameter Store
- **Source / Destination**: EC2 Image Builder Pipeline -> Golden AMI -> SSM Parameter Store (`/golden-amis/al2/latest`).
- **Purpose**: Automates monthly OS patching, STIG/CIS security component runs, validation tests, AMI distribution across regions, and dynamic parameter publication so Launch Templates reference `resolve:ssm:/golden-amis/al2/latest` without hardcoded AMI IDs.
- **Prerequisites**: Builder VPC/Subnet with outbound access (or SSM + S3 endpoints), IAM Instance Profile with `EC2InstanceProfileForImageBuilder` and `AmazonSSMManagedInstanceCore`.
- **Testing & Troubleshooting**: Inspect EC2 Image Builder workflow logs in CloudWatch Logs (`/aws/imagebuilder/...`). Common failures include missing `AmazonSSMManagedInstanceCore` on the builder instance profile or private subnet missing S3/SSM endpoints for dnf/yum updates.

### Integration 3: AMI -> AWS KMS & Cross-Account Organization Sharing
- **Source / Destination**: Encrypted AMI (`us-east-1`, Source Account) -> AWS KMS CMK -> Target AWS Account / Region.
- **Purpose**: Centrally distributes standardized, encrypted Golden AMIs across Dev, Staging, and Production accounts in an AWS Organization while guaranteeing encryption at rest.
- **IAM / Key Policy**: Source CMK Key Policy must grant `kms:DescribeKey`, `kms:ReEncrypt*`, `kms:CreateGrant`, and `kms:Decrypt` to the target account ID or `aws:PrincipalOrgID`.

### Service-to-Service Integration Architecture

```mermaid
flowchart LR
    SSMParam["SSM Parameter Store (/aws/service/ami-amazon-linux-latest/...)"]
    ImgBuilder["EC2 Image Builder / Packer Pipeline"]
    GoldenAMI["Encrypted Golden AMI (CMK + Snapshot)"]
    KMS["AWS KMS (CMK Cross-Account Key Policy)"]
    LT["EC2 Launch Template (IMDSv2 + gp3)"]
    ASG["EC2 Auto Scaling Group (Multi-AZ Fleet)"]

    SSMParam -->|"Base OS AMI Resolution"| ImgBuilder
    ImgBuilder -->|"Bakes Hardened Image"| GoldenAMI
    KMS -->|"Encrypts Snapshot & Authorizes Launch"| GoldenAMI
    GoldenAMI -->|"Referenced by Latest Version"| LT
    LT -->|"Launches Standardized Nodes"| ASG
```

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - EBS snapshots backing an AMI inherit the encryption state of the source EC2 volume.
  - Unencrypted public/marketplace AMIs can be automatically encrypted upon EC2 launch (if **EBS Encryption by Default** is enabled in the account) OR proactively encrypted by copying the AMI with `--encrypted --kms-key-id`.
- **AWS-Managed Key (`aws/ebs`) vs. Customer-Managed Key (CMK) Trap**:
  - **NEVER** encrypt an AMI with the default AWS-managed key (`alias/aws/ebs`) if you plan to **share that AMI with another AWS account**! AWS strictly forbids sharing resources encrypted with default `aws/ebs` keys cross-account.
  - Always encrypt shared or compliance-critical Golden AMIs using a **Customer-Managed KMS Key (CMK)** so you control Key Policy access (`kms:CreateGrant`, `kms:Decrypt`) and key rotation (`aws kms enable-key-rotation`).
- **Pre-Bake Sanitization (Credential Hygiene)**:
  - Before running `create-image`, wipe `/root/.bash_history`, `/home/ec2-user/.bash_history`, `/home/*/.ssh/authorized_keys`, `/etc/ssh/ssh_host_*`, temporary `/tmp/*` files, and any `.env` files or AWS CLI credentials.
  - Never bake static passwords or `AWS_SECRET_ACCESS_KEY` into an AMI—all instances launched from the AMI would inherit identical secrets!
- **Public Access Prevention**:
  - AWS provides **Block Public Access for AMIs** (`aws ec2 enable-image-block-public-access --image-block-public-access-state block-new-sharing`) at the account/region level to guarantee nobody accidentally marks a private company AMI containing proprietary binaries as `Public`!

### Security Checklist
- **[Mandatory]** Enable **Block Public Access for AMIs** (`block-new-sharing`) in `us-east-1` (`aws ec2 enable-image-block-public-access`).
- **[Mandatory]** Scrub SSH host keys, `~/.ssh/authorized_keys`, shell history, and application secrets before baking any custom AMI.
- **[Mandatory]** Encrypt backing EBS snapshots of all custom AMIs (`Encrypted=true`), and verify IMDSv2 (`ImdsSupport=v2.0` / `HttpTokens=required`) at launch.
- **[Recommended]** Use a **Customer-Managed KMS Key (CMK)** rather than `aws/ebs` when baking Golden AMIs intended for cross-account distribution or strict key rotation compliance.
- **[Recommended]** Query base AMIs via official **SSM Public Parameters** (`/aws/service/ami-amazon-linux-latest/...`) instead of untrusted Community AMIs (`aws ec2 describe-images` without `--owners amazon` or `099720109477`).
- **[Optional]** Enable **Amazon Inspector** or AWS Systems Manager Patch Manager compliance scans against instances launched from Golden AMIs.
- **[Competition-Specific]** For **WSC2024 Day 1**, verify base AMI / container OS matches **`x86_64` Amazon Linux 2** (`amzn2-ami-hvm-x86_64-gp2`) so pre-compiled `DataProcessingAPP` and `DataExtractionAPP` execute without library errors; remember **never** to bake competition binaries modified in any way.

---

## 9. Monitoring

- **CloudWatch Metrics & EventBridge Rules**:
  - While static AMIs do not emit per-second utilization metrics, **Amazon EventBridge** emits real-time EC2 events for AMI lifecycle actions:
    - `EC2 Image Builder State Change` / `AWS API Call via CloudTrail` (`CreateImage`, `CopyImage`, `ModifyImageAttribute`, `DeregisterImage`).
  - Set an EventBridge Rule alerting via **Amazon SNS** if any principal executes `ModifyImageAttribute` adding `all` (Public AMI exposure!) to `launchPermission`.
- **AWS Config Managed Rules**:
  - `approved-amis-by-id` / `approved-amis-by-tag`: Flags non-compliant EC2 instances launched from unapproved or stale AMIs.
  - `ec2-imdsv2-check`: Flags instances launched from older AMIs that omit IMDSv2 enforcement.
- **AWS CloudTrail Auditing**:
  - Records every `CreateImage`, `CopyImage`, `ModifyImageAttribute`, `DeregisterImage`, and `DeleteSnapshot` API call with exact IAM caller, timestamp, and KMS key ID used.

---

## 10. Verification

### AWS Console Verification
1. Open **EC2** -> **Images** -> **AMIs** -> filter **Owned by me** in `us-east-1`.
2. Select your Golden AMI (`golden-al2-app-v1`):
   - **Status**: `Available`
   - **Architecture**: Matches target EC2 (`x86_64` or `arm64`)
   - **Permissions**: `Private` (unless explicitly shared with trusted account IDs)
   - **Storage tab**: Backing Snapshot (`snap-xxx`) displays **Encrypted: Yes** with expected KMS Key ARN.
3. Click **EC2 -> Images -> AMIs -> Settings -> Block public access for AMIs** -> confirm enabled.

### AWS CLI Verification Commands
```bash
# 1. Verify custom AMI status, architecture, encryption, and permissions
aws ec2 describe-images \
  --image-ids "$GOLDEN_AMI_ID" \
  --region us-east-1 \
  --query 'Images[0].{Id:ImageId,Name:Name,State:State,Public:Public,Arch:Architecture,Imds:ImdsSupport,BlockDevices:BlockDeviceMappings[*].Ebs.{Snap:SnapshotId,Size:VolumeSize,Type:VolumeType,Enc:Encrypted}}'

# 2. Verify launch permissions (ensure NOT public!)
aws ec2 describe-image-attribute \
  --image-id "$GOLDEN_AMI_ID" \
  --attribute launchPermission \
  --region us-east-1

# 3. Verify Account-level AMI Block Public Access status
aws ec2 get-image-block-public-access-state --region us-east-1

# 4. Functional verification: Launch test instance from the AMI and verify SSM connectivity
TEST_ID=$(aws ec2 run-instances --image-id "$GOLDEN_AMI_ID" --instance-type t3.micro --subnet-id "$PRIV_SUB_ID" --security-group-ids "$APP_SG_ID" --metadata-options "HttpTokens=required,HttpEndpoint=enabled" --iam-instance-profile Name="$EC2_PROFILE_NAME" --region us-east-1 --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids "$TEST_ID" --region us-east-1
```
- **Healthy Expected Output**: `State: "available"`, `Public: false`, `Enc: true`, `ImageBlockPublicAccessState: "block-new-sharing"`, and test instance passes `2/2` status checks.
- **Failure Indicators**: `Public: true` -> Security breach risk; `State: "failed"` -> Snapshot/KMS permission issue during copy/create.

---

## 11. Troubleshooting

### Case 1: Cross-Account or Cross-Region EC2 Launch Fails with `Encrypted snapshot is not accessible` / KMS Error
- **Symptom**: Target AWS account tries to launch an instance from a shared encrypted AMI, and launch immediately terminates or fails with `Client.InvalidKMSKey.InvalidState` or unauthorized KMS access.
- **Diagnosis**: AMI was encrypted using the source account's default AWS-managed key (`aws/ebs`), OR target account lacks KMS `Decrypt`/`CreateGrant` permissions on the source CMK.
- **Diagnostic Commands**:
```bash
aws ec2 describe-images --image-ids "$GOLDEN_AMI_ID" --region us-east-1 --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId'
aws ec2 describe-snapshots --snapshot-ids "$SNAP_ID" --region us-east-1 --query 'Snapshots[0].{Encrypted:Encrypted,KmsKeyId:KmsKeyId}'
aws kms describe-key --key-id "$KMS_KEY_ID" --region us-east-1 --query 'KeyMetadata.KeyManager'
```
- **Root Cause**: `KeyManager` returned `AWS` (`aws/ebs` cannot be shared cross-account), or the CMK Key Policy omitted the target account ID.
- **Fix**: Copy the AMI within `us-east-1` specifying `--encrypted --kms-key-id <CMK_ARN>` (`KeyManager=CUSTOMER`), update the CMK Key Policy to grant the target account `kms:Decrypt`, `kms:DescribeKey`, `kms:ReEncrypt*`, and `kms:CreateGrant`, and share the newly copied AMI.
- **Verification**: Target account executes `aws ec2 run-instances --image-id <NEW_CMK_AMI_ID>` and reaches `running`.

### Case 2: Wrong SSH Username Causes `Permission denied (publickey)` on New Instance
- **Symptom**: Instance passes `2/2` status checks and `.pem` key permissions are locked (`400`/`icacls`), yet SSH rejects authentication immediately.
- **Diagnosis**: Connecting with `ec2-user` on an **Ubuntu** AMI (`ubuntu`), or `ubuntu` on an **Amazon Linux** AMI (`ec2-user`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-images --image-ids "$AMI_ID" --region us-east-1 --query 'Images[0].{Name:Name,Description:Description,Platform:PlatformDetails,Owner:OwnerId}'
```
- **Root Cause**: Owner `099720109477` (`Canonical` Ubuntu) provisions `ubuntu`, whereas Owner `137112412989` (`Amazon`) provisions `ec2-user`.
- **Fix**: Connect using the OS-matched user (`ssh -i key.pem ubuntu@<IP>` for Ubuntu, `ec2-user@<IP>` for AL2/AL2023) — or better, use **SSM Session Manager** (`aws ssm start-session`) which does not rely on OS SSH usernames.
- **Verification**: Interactive shell opens successfully.

### Case 3: Instances Launched from Custom AMI Get Stuck `initializing` or Duplicate SSM Managed Node IDs
- **Symptom**: Cloned EC2 instances appear in SSM Fleet Manager overwriting the original source instance ID, or User Data scripts do not run on new clones.
- **Diagnosis**: Source EC2 instance was imaged without cleaning `/var/lib/amazon/ssm` registration state and `cloud-init` cache.
- **Diagnostic Commands**:
```bash
# Inside launched instance via SSM/Console output:
ls -la /var/lib/cloud/instances/
cat /var/lib/amazon/ssm/Vault/Store/RegistrationKey 2>/dev/null
```
- **Root Cause**: Baking a running instance preserved local `cloud-init` semaphore files and cached SSM registration metadata.
- **Fix**: On the source builder instance before `create-image`, stop `amazon-ssm-agent`, clear `/var/lib/amazon/ssm/*`, run `sudo cloud-init clean --logs`, power off (`stop-instances`), and recreate the Golden AMI.
- **Verification**: Two simultaneously launched instances from the refreshed AMI register distinct `i-0...` Managed Node entries in SSM and execute fresh User Data cleanly.

### Case 4: `CopyImage` Fails with `InvalidAMIID.NotFound`
- **Symptom**: Running `aws ec2 copy-image --source-image-id ami-xxx --region us-east-1` returns `InvalidAMIID.NotFound`.
- **Diagnosis**: `--region` and `--source-region` were swapped or set identically to the wrong region.
- **Diagnostic Commands**:
```bash
aws ec2 describe-images --image-ids "$GOLDEN_AMI_ID" --region us-east-1
```
- **Root Cause**: In `copy-image`, `--source-region` is where the AMI *currently exists*, and `--region` is the *destination* region!
- **Fix**: Specify `--source-region us-east-1 --region us-west-2` accurately.
- **Verification**: `copy-image` returns a new `ami-...` ID visible in `us-west-2`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
- **AMI Metadata**: `$0.00` for storing the AMI registration itself.
- **Underlying EBS Snapshots**: Billed continuously at **`~$0.05/GB-month`** (standard tier in `us-east-1`) for the **compressed unique blocks** actually stored inside the backing `snap-xxx` snapshot(s).
- **Cross-Region Copy Data Transfer**: Copying an AMI across AWS Regions incurs **inter-region data transfer charges (`$0.02/GB` from `us-east-1`)** for the snapshot bytes transferred.
- **Orphaned Snapshot Trap**: Running `aws ec2 deregister-image` **only deletes the AMI pointer**, leaving the `snap-xxx` snapshot(s) behind silently billing every month!

### Cost Optimization Best Practices
- Delete obsolete custom AMIs AND their paired EBS snapshots together using automated scripts or **AWS Data Lifecycle Manager (DLM)** AMI policies.
- Use **Amazon EC2 AMI Recycle Bin** or **Deprecation Dates** to prevent teams from accumulating dozens of forgotten `20 GiB`–`100 GiB` test AMIs.
- Avoid creating duplicate unshared AMIs when one Golden AMI + Launch Template User Data parameterization covers multiple environments.

### Safe Dependency-Ordered Cleanup Script
```bash
export AWS_REGION="us-east-1"

# 1. Inspect and save Snapshot IDs BEFORE deregistering the AMI!
SNAP_IDS=$(aws ec2 describe-images --image-ids "$GOLDEN_AMI_ID" --region $AWS_REGION --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' --output text)

# 2. Deregister the AMI
aws ec2 deregister-image --image-id "$GOLDEN_AMI_ID" --region $AWS_REGION

# 3. Delete all backing EBS snapshots
for snap in $SNAP_IDS; do
  aws ec2 delete-snapshot --snapshot-id "$snap" --region $AWS_REGION
  echo "Cleaned up backing snapshot: $snap"
done
```

---

## 13. Competition Quick Notes

- **AL2 `x86_64` vs AL2023 / ARM64 Rule (WSC2024 Day 1)**: Pre-compiled binaries (`DataProcessingAPP`, `DataExtractionAPP`) require **`x86_64` Amazon Linux 2** (`amzn2-ami-hvm-x86_64-gp2` or `public.ecr.aws/amazonlinux/amazonlinux:2`). Never deploy them on `arm64` Graviton unless you enjoy debugging `Exec format error`!
- **Username Reflex**:
  - Amazon Linux 2 / AL2023 -> **`ec2-user`**
  - Ubuntu -> **`ubuntu`**
  - RHEL -> **`ec2-user`** / `cloud-user`
  - Debian -> **`admin`**
- **Never Hardcode Stale AMI IDs**: Fetch dynamically with `aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --region us-east-1`.
- **Encrypted Cross-Region Copy**: Remember `--source-region` = origin, `--region` = destination, and use a **CMK** (`--kms-key-id`) instead of `aws/ebs` if cross-account sharing is needed.
- **60-Second Rapid CLI Verification One-Liner**:
```bash
aws ec2 describe-images --owners self --region us-east-1 --query "Images[*].{ID:ImageId,Name:Name,State:State,Arch:Architecture,Public:Public,Snap:BlockDeviceMappings[0].Ebs.SnapshotId,Enc:BlockDeviceMappings[0].Ebs.Encrypted}" --output table
```
- **Pre-Submission Checklist**:
  - [ ] Deployed in `us-east-1` (`N. Virginia`)
  - [ ] AMI architecture (`x86_64` vs `arm64`) matches EC2 instance type (`t3`/`c6i` vs `t4g`/`m7g`)
  - [ ] **AMI Block Public Access** enabled (`block-new-sharing`) and custom AMIs `Public=false`
  - [ ] All custom AMI backing snapshots encrypted & tagged (`Name`, `env`, `owner`)
  - [ ] Zero hardcoded SSH keys, passwords, or `.env` secrets baked into custom AMIs

---

## 14. Official References

- [Amazon Machine Images (AMI) — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [Create an Amazon EBS-backed Linux AMI — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html)
- [Copy an AMI across Regions — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html)
- [Use encryption with EBS-backed AMIs — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIEncryption.html)
- [Query for the latest Amazon Linux AMI IDs using Systems Manager Parameter Store](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/finding-an-ami.html)
- [Block public access for AMIs — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/sharingamis-intro.html)
- [AWS CLI v2 `create-image` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-image.html)
- [AWS CLI v2 `copy-image` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/copy-image.html)

---
**Related Docs**: [Amazon EC2](./amazon-ec2.md) | [Amazon EBS](./amazon-ebs.md) | [EC2 Instance Store](./ec2-instance-store.md) | [EC2 Auto Scaling](./ec2-auto-scaling.md)
