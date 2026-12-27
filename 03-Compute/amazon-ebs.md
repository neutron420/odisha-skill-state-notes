# Amazon Elastic Block Store (Amazon EBS)

## 1. Introduction

**Amazon Elastic Block Store (Amazon EBS)** provides persistent, high-performance, network-attached block storage volumes designed for **Amazon EC2** instances within a single Availability Zone (AZ). Unlike ephemeral **EC2 Instance Store** drives—which lose all data upon instance Stop or physical host failure—EBS volumes automatically replicate blocks across multiple storage servers inside the same AZ (`99.999%` durability on `io2`, `99.8%–99.9%` on `gp3`/`gp2`), persist independently of EC2 lifecycle states, and support live performance upgrades, incremental snapshots, and transparent AES-256 KMS encryption.

### Purpose and Real-World Examples
- **EC2 Root Operating System Volumes**: Bootable `/dev/xvda` or `/dev/nvme0n1` disks running Amazon Linux 2, AL2023, Ubuntu, or Windows Server with `gp3` baseline speed.
- **Transactional Databases & Message Queues**: Hosting self-managed PostgreSQL, MySQL, MongoDB, Elasticsearch, or Kafka brokers requiring predictable sub-millisecond to single-digit-millisecond latency (`gp3` or Provisioned IOPS `io2`).
- **Big Data & Sequential Throughput Pipelines**: High-throughput sequential log processing, Kafka/Hadoop ETL nodes (`st1`), or infrequently accessed cold archives (`sc1`).

### Competition & General Use Cases
- **IndiaSkills 2025 District Level Module 2 (`B28` — Predictable EBS IOPS Within Budget)**: Directly tests migrating workloads experiencing storage latency spikes from **`gp2`** (whose IOPS scales linearly at 3 IOPS/GiB and exhausts burst credits on small volumes) to **`gp3`**, which includes **`3,000` IOPS and `125 MB/s` baseline throughput free regardless of volume size**, independently scalable up to `16,000` IOPS and `1,000 MB/s` at ~20% lower per-GiB cost than `gp2`!
- **WorldSkills 2024 TP53 Cost Ratio & Encryption Hygiene**: Selecting `gp3` (not oversized `gp2` or expensive `io2`) keeps Cost Ratio `0.2 <= [CR] <= 1.0`, while enabling **EBS Encryption by Default** protects data at rest without application code changes.
- **Zero-Downtime Storage Expansion**: Scaling full root/data volumes live via Elastic Volumes (`modify-volume` + `growpart` + `xfs_growfs` / `resize2fs`) during live competition workloads without taking services offline (`SRR >= 90%`).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Constraints |
|---|---|---|
| **Persistence & Snapshots** | Survives EC2 Stop/Start/Reboot and Terminate (if `DeleteOnTermination=false`); point-in-time incremental S3-backed snapshots | Strictly **Availability Zone-scoped** — cannot attach a `us-east-1a` volume to an instance in `us-east-1b` without snapshot restore |
| **Performance Control** | `gp3` decouples GiB capacity from IOPS (`3,000`–`16,000`) & MB/s (`125`–`1,000`); `io2 Block Express` scales to `256,000` IOPS | Network-attached storage (slightly higher latency than physically attached NVMe Instance Store); **6-hour cooldown** between `modify-volume` calls |
| **Attachment Model** | Detach from failed EC2 and attach to rescue/replacement EC2 in the same AZ in seconds | Standard EBS (`gp3`, `gp2`, `st1`, `sc1`) attaches to **only ONE EC2 at a time** (Multi-Attach requires `io1`/`io2` + cluster-aware FS) |
| **Encryption** | Transparent AES-256 hardware encryption at rest and in transit over Nitro EBS fabric | Cannot flip encryption `false -> true` directly in place on an existing volume (must snapshot -> encrypted copy/restore -> swap) |

### When to Use vs. When NOT to Use
- **Use Amazon EBS (`gp3` / `io2`) when**: You need durable block storage for an EC2 OS root disk, single-instance transactional database, stateful app data, or encrypted incremental snapshot backups.
- **Do NOT use Amazon EBS when**:
  - Multiple EC2/ECS/EKS tasks across multiple Availability Zones need concurrent shared POSIX file access -> Use **Amazon EFS** (or **Amazon FSx**).
  - Storing static assets, backups, logs, or media blobs -> Use **Amazon S3** (11 9s durability, ~4x cheaper per GB, globally reachable).
  - Needing disposable scratch disks, temp swap, or ultra-low-latency local cache where data loss on Stop is acceptable -> Use **EC2 Instance Store**.

---

## 2. Architecture

### Internal Workings & Volume Type Matrix
EBS volumes operate as distributed, redundant storage clusters inside a single **Availability Zone** connected to EC2 Nitro hosts over dedicated high-speed storage networks (separate from VPC Ethernet traffic!).

| Volume Type | Media | Best Use Case | Capacity Range | Baseline / Max IOPS | Max Throughput | Key Pricing & Competition Note |
|---|---|---|---|---|---|---|
| **`gp3`** *(Default Choice!)* | NVMe SSD | General purpose, boot disks, apps, mid-tier DBs (`District M2 B28`) | `1 GiB – 16 TiB` | **3,000 IOPS free** -> up to `16,000` | **125 MB/s free** -> up to `1,000 MB/s` | **~20% cheaper/GiB than `gp2`**; IOPS & MB/s scale independently of GB! |
| **`gp2`** *(Legacy)* | SSD | Legacy volumes needing migration to `gp3` | `1 GiB – 16 TiB` | `3 IOPS/GiB` (min `100`, max `16,000`); burst to `3,000` via credits | `128 – 250 MB/s` | **Avoid for new builds**; small `<1 TiB` volumes suffer severe latency spikes once burst credits hit 0 (`B28`) |
| **`io2` / `io2 Block Express`** | NVMe SSD | Mission-critical Oracle/SAP/SQL DBs, EBS Multi-Attach, sub-ms latency | `4 GiB – 64 TiB` | Up to `64,000` (`256,000` Block Express) | Up to `1,000 MB/s` (`4,000 MB/s` Block Express) | **99.999% durability**; expensive (charges per provisioned IOPS -> hurts Cost Ratio `[CR]` if unneeded!) |
| **`st1` (Throughput Optimized)** | HDD | Streaming logs, Kafka, Big Data sequential I/O (Non-boot!) | `125 GiB – 16 TiB` | Max `500` IOPS | Up to `500 MB/s` | Cannot be used as EC2 boot volume; sequential I/O only |
| **`sc1` (Cold HDD)** | HDD | Infrequently accessed sequential cold storage (Non-boot!) | `125 GiB – 16 TiB` | Max `250` IOPS | Up to `250 MB/s` | Lowest EBS cost; cannot be used as boot volume |

### Crucial Behavioral Rules
1. **Nitro NVMe Device Naming**: On Nitro EC2 instances (`t3`, `m5`, `c6i`, etc.), AWS presents EBS volumes to Linux as `/dev/nvme0n1`, `/dev/nvme1n1`, `/dev/nvme2n1`—even though the EC2 mapping specifies `/dev/xvda` or `/dev/sdf`! Always verify mappings via `lsblk` or `ebsnvme-id`.
2. **`DeleteOnTermination` Attribute**:
   - **Root Volume (`/dev/xvda`)**: Defaults to **`DeleteOnTermination = true`** (auto-deleted when EC2 terminates).
   - **Secondary Data Volumes (`/dev/sdf`, etc.)**: Default to **`DeleteOnTermination = false`** when attached later or in CLI mappings unless explicitly set `true`—leaving orphaned unattached EBS volumes billing after EC2 termination!
3. **EBS Snapshots**: Stored incrementally in Amazon S3 (managed behind the scenes). Only modified blocks since the last snapshot are copied, while deleting an older snapshot automatically consolidates referenced blocks into newer snapshots so every snapshot remains a complete restore point.

### Amazon EBS Architecture & Elastic Volume Flow

```mermaid
flowchart TD
    subgraph Region["AWS Region (us-east-1)"]
        S3Back["Amazon S3 Managed Snapshot Layer (Incremental + Encrypted)"]
        KMS["AWS KMS (aws/ebs OR Customer-Managed CMK)"]

        subgraph AZA["Availability Zone us-east-1a"]
            EC2["EC2 Nitro Instance"]
            RootVol["Root EBS gp3 (/dev/nvme0n1, 3000 IOPS Baseline, DeleteOnTerm=true)"]
            DataVol["Data EBS gp3 (/dev/nvme1n1, Custom IOPS/MBps, DeleteOnTerm=false)"]
            ClusterA["AZ-1a Redundant EBS Storage Cluster"]
        end

        subgraph AZB["Availability Zone us-east-1b"]
            RestoredVol["New EBS Volume Restored from Snapshot (Cross-AZ Migration)"]
            EC2B["Target EC2 Instance (us-east-1b)"]
        end
    end

    EC2 <-->|"Dedicated Nitro EBS Fabric (AES-256 Encrypted)"| RootVol
    EC2 <-->|"Dedicated Nitro EBS Fabric (AES-256 Encrypted)"| DataVol
    RootVol --- ClusterA
    DataVol --- ClusterA
    KMS -->|"Data Key Encryption"| RootVol
    KMS -->|"Data Key Encryption"| DataVol
    DataVol -->|"CreateSnapshot (Incremental)"| S3Back
    S3Back -->|"CreateVolume in us-east-1b"| RestoredVol
    RestoredVol <--> EC2B
```

---

## 3. Prerequisites

| Requirement | Details & Competition Guidance |
|---|---|
| **Default Region & AZ Match** | `us-east-1`; EBS volume **MUST** be created in the exact same Availability Zone (`us-east-1a`, etc.) as the target EC2 instance |
| **AWS Account & IAM Role** | `LabRole` (IndiaSkills) or `HengHaTeamRole` (WSC2024) |
| **Required IAM Permissions** | `ec2:CreateVolume`, `ec2:AttachVolume`, `ec2:DetachVolume`, `ec2:ModifyVolume`, `ec2:DeleteVolume`, `ec2:CreateSnapshot`, `ec2:CopySnapshot`, `ec2:DeleteSnapshot`, `ec2:EnableEbsEncryptionByDefault`, `ec2:ModifyInstanceAttribute`, `ec2:CreateTags` |
| **KMS Permissions (If Encrypted with CMK)** | `kms:CreateGrant`, `kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKeyWithoutPlaintext`, `kms:DescribeKey` |
| **Local & Guest OS Tools** | AWS CLI v2 (`aws --version >= 2.15`), `lsblk`, `growpart` (`cloud-utils-growpart`), `xfs_growfs` (AL2/AL2023), `resize2fs` (Ubuntu ext4), `mkfs.xfs` / `mkfs.ext4` |

---

## 4. AWS Console: Complete Implementation

### Part A: Enable Account-Wide EBS Encryption by Default (First-Time Best Practice)
1. Verify Console Region is **`us-east-1` (`N. Virginia`)**.
2. Search **EC2** -> in the top-right of the **EC2 Dashboard**, under **Account attributes**, click **Data protection and security** (or **EBS encryption**).
3. Click **Manage** -> check **Always encrypt new EBS volumes** -> select default KMS key (`aws/ebs` or your CMK) -> click **Update EBS encryption**.
   *(Why: Guarantees every new EC2 launch, snapshot restore, and AMI copy in `us-east-1` encrypts automatically!)*

### Part B: Create, Attach, Format, and Mount a `gp3` Data Volume
1. In **EC2** left navigation under **Elastic Block Store**, click **Volumes** -> **Create volume**.
2. Configure Volume Properties:
   - **Volume type**: **`gp3`** (General Purpose SSD).
   - **Size (GiB)**: `50`
   - **IOPS**: Keep `3000` (included free!) or scale up (e.g., `4000` for heavier DB workloads).
   - **Throughput (MB/s)**: Keep `125` (included free!) or scale up to `1000`.
   - **Availability Zone**: Select the **exact AZ** where your target EC2 instance runs (e.g., `us-east-1a`).
   - **Encryption**: Check **Encrypt this volume** -> choose KMS key (`aws/ebs` or CMK).
   - **Tags**: `Name = app-data-gp3`, `env = prod`, `owner = cloud-team`.
3. Click **Create volume**, wait for **State** = `Available`.
4. Select the new volume -> **Actions** -> **Attach volume**:
   - **Instance**: Pick target running EC2 in `us-east-1a`.
   - **Device name**: Select `/dev/sdf` -> click **Attach volume**.
5. Connect via **SSM Session Manager** to the EC2 instance, verify NVMe device (`lsblk`), format (`sudo mkfs -t xfs /dev/nvme1n1` — **only on brand-new empty volumes, NEVER on snapshot-restored volumes containing data!**), mount to `/data`, and add its UUID to `/etc/fstab` with `defaults,nofail`.

### Part C: Online Volume Expansion (`modify-volume`) Without Downtime
1. Select the attached EBS volume in **EC2 -> Volumes** -> **Actions** -> **Modify volume**.
2. Change **Volume type** (e.g., `gp2` -> **`gp3`**) and/or increase **Size (GiB)** (e.g., `20` -> `40`), **IOPS** (`3000` -> `5000`), or **Throughput** (`125` -> `250`) -> click **Modify** -> confirm.
3. Wait until **Volume state** shows `In-use - optimizing` or `In-use` (OS already sees the new block size immediately!).
4. Inside the EC2 SSM shell, extend the partition (`growpart`) and filesystem (`xfs_growfs` / `resize2fs`) as shown in Section 5 Step 5.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Set Region & Enable EBS Encryption by Default
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION

# Enforce EBS encryption by default in us-east-1
aws ec2 enable-ebs-encryption-by-default --region $AWS_REGION
aws ec2 get-ebs-encryption-by-default --region $AWS_REGION
```
- **What it does**: Enables mandatory automatic AES-256 encryption on all newly created EBS volumes and snapshot copies in `us-east-1`.
- **Expected output**:
```json
{
    "EbsEncryptionByDefault": true
}
```

### Step 1: Create an Encrypted `gp3` Volume in the Instance's Exact AZ
```bash
# Discover the target instance's Availability Zone dynamically
INSTANCE_AZ=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" --region $AWS_REGION --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)

VOL_ID=$(aws ec2 create-volume \
  --volume-type gp3 \
  --size 50 \
  --iops 3000 \
  --throughput 125 \
  --availability-zone "$INSTANCE_AZ" \
  --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=app-data-gp3},{Key=env,Value=prod},{Key=owner,Value=cloud-team}]' \
  --region $AWS_REGION \
  --query 'VolumeId' \
  --output text)

aws ec2 wait volume-available --volume-ids "$VOL_ID" --region $AWS_REGION
echo "Created VOL_ID=$VOL_ID in AZ=$INSTANCE_AZ"
```
- **What it does**: Provisions a 50 GiB `gp3` volume (with 3,000 baseline IOPS and 125 MB/s included free) encrypted at rest in `$INSTANCE_AZ`.
- **Parameters**:
  - `--volume-type gp3`: Optimal price/performance SSD (`District M2 B28`).
  - `--iops 3000 --throughput 125`: Free `gp3` baseline included at no extra IOPS/MBps charge.
  - `--encrypted`: Explicitly requests encryption (optional once default encryption is enabled, good explicit hygiene; pass `--kms-key-id <CMK_ARN>` to enforce a specific CMK).
- **Captured variable**: `$VOL_ID` (e.g., `vol-0abc1234def567890`).

### Step 2: Attach Volume & Set `DeleteOnTermination` Policy
```bash
aws ec2 attach-volume \
  --volume-id "$VOL_ID" \
  --instance-id "$INSTANCE_ID" \
  --device /dev/sdf \
  --region $AWS_REGION

aws ec2 wait volume-in-use --volume-ids "$VOL_ID" --region $AWS_REGION

# Optional: Set DeleteOnTermination=true if you want this data volume auto-deleted when EC2 terminates
# (Leave false for persistent DB data volumes so termination never wipes business data!)
aws ec2 modify-instance-attribute \
  --instance-id "$INSTANCE_ID" \
  --block-device-mappings "[{\"DeviceName\":\"/dev/sdf\",\"Ebs\":{\"DeleteOnTermination\":true}}]" \
  --region $AWS_REGION
```
- **What it does**: Attaches `$VOL_ID` to `$INSTANCE_ID` as `/dev/sdf` and demonstrates explicitly controlling `DeleteOnTermination` (default `false` for secondary volumes vs `true` for root `/dev/xvda`).

### Step 3: Create an Encrypted Incremental Snapshot
```bash
SNAP_ID=$(aws ec2 create-snapshot \
  --volume-id "$VOL_ID" \
  --description "Pre-upgrade backup of app-data-gp3" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=app-data-snap-01},{Key=env,Value=prod}]' \
  --region $AWS_REGION \
  --query 'SnapshotId' \
  --output text)

aws ec2 wait snapshot-completed --snapshot-ids "$SNAP_ID" --region $AWS_REGION
echo "Completed SNAP_ID=$SNAP_ID"
```
- **What it does**: Triggers an asynchronous point-in-time block snapshot stored in S3-backed EBS Snapshot storage and waits until `completed`.
- **Captured variable**: `$SNAP_ID` (e.g., `snap-0123456789abcdef0`).

### Step 4: Live Upgrade / Migration (`gp2` -> `gp3`) & Online Volume Expansion
```bash
# Migrate a legacy gp2 volume OR expand gp3 live with ZERO downtime!
aws ec2 modify-volume \
  --volume-id "$VOL_ID" \
  --volume-type gp3 \
  --size 100 \
  --iops 4000 \
  --throughput 250 \
  --region $AWS_REGION

# Check modification progress (transition: modifying -> optimizing -> completed)
aws ec2 describe-volumes-modifications --volume-ids "$VOL_ID" --region $AWS_REGION \
  --query 'VolumesModifications[0].{State:ModificationState,Progress:Progress,TargetSize:TargetSize,TargetType:TargetVolumeType,TargetIops:TargetIops}'
```
- **What it does**: Upgrades volume size to `100 GiB`, `4,000` IOPS, and `250 MB/s` live without detaching or rebooting the EC2 instance!
- **Expected output**:
```json
{
    "State": "optimizing",
    "Progress": 0,
    "TargetSize": 100,
    "TargetType": "gp3",
    "TargetIops": 4000
}
```
*(Once `State` hits `optimizing` or `completed`, the new `100 GiB` block capacity is already visible inside the guest OS!)*

### Step 5: Extend Partition & Filesystem Inside Linux Guest OS (Run via SSM Session Manager)
```bash
# 1. Inspect block devices & filesystem types (XFS on AL2/AL2023 vs ext4 on Ubuntu)
lsblk -f
df -hT

# 2. Extend Partition 1 on Nitro NVMe root disk (note space before partition number!)
sudo growpart /dev/nvme0n1 1
# (On Xen t2.micro instances, device name is /dev/xvda -> sudo growpart /dev/xvda 1)

# 3a. Extend XFS filesystem (Amazon Linux 2 / AL2023 / RHEL)
sudo xfs_growfs -d /

# 3b. OR extend ext4 filesystem (Ubuntu / Debian)
# sudo resize2fs /dev/nvme0n1p1

# 4. Verify expanded space
df -hT
```
- **What it does**: Expands the partition table entry (`growpart`) and grows the mounted filesystem (`xfs_growfs` or `resize2fs`) online with zero reboot.

### Step 6: Detach & Safe Volume / Snapshot Cleanup
```bash
# Inside OS first: sudo umount /data (prevent dirty filesystem!)
aws ec2 detach-volume --volume-id "$VOL_ID" --region $AWS_REGION
aws ec2 wait volume-available --volume-ids "$VOL_ID" --region $AWS_REGION
aws ec2 delete-volume --volume-id "$VOL_ID" --region $AWS_REGION
aws ec2 delete-snapshot --snapshot-id "$SNAP_ID" --region $AWS_REGION
```
- **What it does**: Cleanly detaches the volume (only after OS `umount`), waits for `available`, deletes the volume, and cleans up the test snapshot.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Amazon EBS volumes are persistent virtual block storage devices independent of EC2 compute states.** Stopping or rebooting an EC2 instance does **NOT** stop or wipe its attached EBS volumes—they continue preserving data and incurring per-GiB monthly charges until explicitly deleted (`delete-volume`) or auto-deleted on termination (`DeleteOnTermination=true`).

| Lifecycle State / Action | Volume Status | Behavior & Operational Rules |
|---|---|---|
| **Create (`create-volume`)** | `creating` -> `available` | Allocated empty (instant use) or hydrated asynchronously from `SnapshotId` (lazy-loaded from S3 on first read unless **Fast Snapshot Restore [FSR]** is enabled) |
| **Attach (`attach-volume`)** | `available` -> `attaching` -> `in-use` | Bound to an EC2 instance in the **exact same AZ**; OS mounts block device (`/dev/nvme*n1`) |
| **EC2 Stop / Start / Reboot** | Remains `in-use` | All EBS blocks persist completely intact across Stop/Start, Hibernate, and Reboot (billing continues!) |
| **Online Modify (`modify-volume`)** | `modifying` -> `optimizing` -> `completed` | Can increase size (`GiB`), change type (`gp2` -> `gp3`), or adjust IOPS/throughput live; **cannot shrink size** and must wait **6 hours** between modifications on the same volume |
| **Detach (`detach-volume`)** | `in-use` -> `detaching` -> `available` | Always unmount inside OS (`umount`) before detaching! If EC2 is stopped, detach succeeds safely; avoid `--force` on mounted root volumes to prevent corruption |
| **EC2 Terminate** | Deleted OR `available` | Root volume (`DeleteOnTermination=true`) auto-deletes; secondary volumes (`DeleteOnTermination=false` default) detach and remain `available` (still billed!) |
| **Delete (`delete-volume`)** | `deleting` -> Deleted | Permanent destruction of volume blocks; snapshots created earlier survive independently |

---

## 7. Service-to-Service Integration

### Integration 1: Amazon EBS <-> Amazon EC2 (Root & Data Storage + Cross-AZ Recovery)
- **Source / Destination**: EBS Volume (`vol-*`) <-> EC2 Instance (`i-*`) in the same AZ.
- **Purpose**: Provides durable OS boot disks, database data volumes, and fast forensic/recovery workflows (detaching a broken EC2's root EBS volume and mounting it to a healthy rescue EC2 in the same AZ to edit `/etc/fstab` or ssh configs!).
- **Prerequisites**: Identical Availability Zone (`us-east-1a`), matching KMS access if encrypted.
- **Testing & Troubleshooting**: Verify `lsblk` shows the attached device; if `mount` fails with *"wrong fs type, bad option, duplicate UUID"* on a rescue EC2 mounting a cloned XFS snapshot, mount using `-o nouuid`: `sudo mount -o nouuid /dev/nvme1n1p1 /mnt/rescue`.

### Integration 2: Amazon EBS -> Amazon Data Lifecycle Manager (DLM) / AWS Backup
- **Source / Destination**: Tagged EBS Volumes (`Backup=Daily`) -> EBS Snapshots (`snap-*` in S3).
- **Purpose**: Automates scheduled incremental snapshot backups, retention pruning (e.g., keep 7 or 14 days), and cross-region disaster recovery copies without custom cron scripts.
- **IAM Permissions**: Service role `AWSDataLifecycleManagerDefaultRole` (or AWS Backup service role) granting `ec2:CreateSnapshot`, `ec2:CreateTags`, `ec2:DeleteSnapshot`, `ec2:DescribeVolumes`.
- **CLI Example (AWS Backup / DLM tag targeting)**:
```bash
aws dlm create-lifecycle-policy \
  --execution-role-arn "arn:aws:iam::123456789012:role/service-role/AWSDataLifecycleManagerDefaultRole" \
  --description "Daily encrypted EBS backup retention 14 days" \
  --state ENABLED \
  --policy-details '{"PolicyType":"EBS_SNAPSHOT_MANAGEMENT","ResourceTypes":["VOLUME"],"TargetTags":[{"Key":"env","Value":"prod"}],"Schedules":[{"Name":"DailySnaps","CopyTags":true,"CreateRule":{"Interval":24,"IntervalUnit":"HOURS","Times":["03:00"]},"RetainRule":{"Count":14}}]}' \
  --region us-east-1
```
*(Replace synthetic account ID `123456789012` with `$ACCOUNT_ID`.)*

### Integration 3: Amazon EBS -> Amazon CloudWatch & EBS Fast Snapshot Restore (FSR)
- **Source / Destination**: EBS Nitro Volume Metrics -> CloudWatch Alarms / Auto-Scaling / FSR Pre-warming.
- **Purpose**: Detects `gp2` burst credit depletion (`BurstBalance`) or `gp3` IOPS/Throughput saturation (`VolumeQueueLength`), and uses **Fast Snapshot Restore** when launching critical ASG fleets from large snapshots so first-read latency does not spike while blocks hydrate lazily from S3.

### Service-to-Service Integration Architecture

```mermaid
flowchart LR
    EC2["EC2 Instance (us-east-1a)"]
    EBS["EBS gp3 Volume (3000 IOPS Baseline, Encrypted)"]
    DLM["Data Lifecycle Manager / AWS Backup"]
    Snap["Incremental EBS Snapshots (S3 Storage Layer)"]
    CW["Amazon CloudWatch (QueueLength + BurstBalance Alarms)"]
    SNS["Amazon SNS Alert Topic"]
    DR["Target Region Snapshot / Restored Volume (us-west-2 / AZ-1b)"]

    EC2 <-->|"Block I/O (Nitro Fabric)"| EBS
    DLM -->|"Scheduled Tag-Based Backup"| Snap
    EBS -->|"Point-in-Time Delta Blocks"| Snap
    Snap -->|"CopySnapshot / Cross-AZ CreateVolume"| DR
    EBS -->|"1-Min / 5-Min Telemetry"| CW
    CW -->|"Threshold Breach"| SNS
```

---

## 8. Security and Encryption

- **Encryption at Rest (AES-256)**:
  - **Account-Level EBS Encryption by Default**: Enable in `us-east-1` (`aws ec2 enable-ebs-encryption-by-default`) so every EC2 instance launch, `create-volume`, and `copy-snapshot` automatically encrypts at rest—zero performance penalty on Nitro instances!
  - **AWS-Managed Key (`aws/ebs`) vs Customer-Managed KMS Key (CMK)**:
    - `aws/ebs` is zero-config and ideal for single-account workloads.
    - **CMK** is mandatory if you share snapshots/AMIs cross-account, enforce custom key rotation schedules (`aws kms enable-key-rotation`), or require instant cryptographic revocation via KMS Key Policy / `kms:RevokeGrant`.
  - **Encrypting an Existing Unencrypted Volume**: AWS does not convert an unencrypted volume in place. Workflow: Snapshot unencrypted volume -> `aws ec2 copy-snapshot --encrypted --kms-key-id <KEY>` (or create volume directly with `--encrypted` from unencrypted snapshot!) -> attach encrypted volume and retire unencrypted volume.
- **Encryption in Transit**:
  - Data moving between EC2 Nitro instance memory/CPU and EBS storage servers over the AWS storage fabric is encrypted seamlessly using the volume's KMS-derived AES-256 key.
- **Snapshot Public Access Prevention (`Block Public Access for Snapshots`)**:
  - Enable **Block Public Access for EBS Snapshots** (`aws ec2 enable-snapshot-block-public-access --state block-all-sharing`) to prevent accidental exposure of raw filesystem blocks containing secrets or customer PII!
- **Deletion Protection / Recycle Bin**:
  - Configure **Recycle Bin (`rbin`)** rules for EBS Snapshots so accidental `delete-snapshot` calls enter a recoverable retention window (1–365 days) rather than vanishing immediately.

### Security Checklist
- **[Mandatory]** Enable **EBS Encryption by Default** (`aws ec2 enable-ebs-encryption-by-default`) in `us-east-1`.
- **[Mandatory]** Enable **Block Public Access for EBS Snapshots** (`block-all-sharing`) so snapshots are never shared publicly.
- **[Mandatory]** Verify every EC2 root and secondary EBS volume shows `Encrypted: true` before competition evaluation.
- **[Recommended]** Use a **Customer-Managed KMS Key (CMK)** with annual rotation enabled for databases/regulated storage or cross-account AMI/snapshot sharing.
- **[Recommended]** Set **`DeleteOnTermination=false`** on critical stateful data volumes (e.g., self-managed DB storage) so terminating an EC2 does not destroy data, while keeping **`DeleteOnTermination=true`** on disposable stateless root volumes to avoid orphaned billing leaks!
- **[Optional]** Enable **EBS Snapshot Recycle Bin** retention rules to defend against accidental or malicious snapshot deletion.
- **[Competition-Specific]** In **IndiaSkills `District M2 B28`** and **WSC2024**, convert any legacy `gp2` volumes to **`gp3`** (3,000 IOPS baseline, lower cost, encrypted) and tag every EBS volume (`Name`, `env`, `owner`) at instance launch (`--tag-specifications 'ResourceType=volume,...'`).

---

## 9. Monitoring

- **Key CloudWatch Metrics** (`AWS/EBS` namespace — 1-min intervals on Nitro instances for most metrics, 5-min on legacy):
  - `VolumeReadOps` & `VolumeWriteOps`: Total I/O operations completed (`Ops / PeriodSeconds = IOPS`).
  - `VolumeReadBytes` & `VolumeWriteBytes`: Bytes transferred (`Bytes / PeriodSeconds / 1048576 = MB/s`).
  - **`VolumeQueueLength`**: Number of pending I/O requests waiting in the EBS queue. Sustained values `> 1–2` per 1,000 IOPS indicate IOPS/throughput throttling!
  - **`BurstBalance`** *(Critical for legacy `gp2`, `st1`, `sc1`!)*: Percentage of burst credits remaining (`0%–100%`). Dropping to `0%` triggers `District M2 B28` latency spikes! (`gp3` has flat baseline `3,000` IOPS—no burst credit exhaustion!)
  - `VolumeConsumedReadWriteOps` & `VolumeThroughputPercentage`: Tracks utilization against provisioned `gp3`/`io2` limits.
  - **NVMe Driver Metrics (`EBSIOBalance%` / `EBSByteBalance%`)**: Remember EC2 instance types also impose **instance-level EBS bandwidth caps** (e.g., `t3.micro` vs `m6i.large`)!
- **CloudWatch Alarms & SNS Notifications**:
  - Alarm on `BurstBalance < 20%` (for remaining `gp2` volumes -> migrate to `gp3`!) or `VolumeQueueLength > 10` for 5 minutes -> **Amazon SNS** email/Slack alert.
- **AWS CloudTrail Auditing**:
  - Logs `CreateVolume`, `AttachVolume`, `DetachVolume`, `ModifyVolume`, `DeleteVolume`, `CreateSnapshot`, `ModifySnapshotAttribute` (alerts on public sharing!), and `DisableEbsEncryptionByDefault`.

---

## 10. Verification

### AWS Console Verification
1. Open **EC2** -> **Elastic Block Store** -> **Volumes** (`us-east-1`):
   - **Volume type**: **`gp3`** (verify IOPS `>= 3000`, Throughput `>= 125 MB/s`)
   - **State**: `In-use` (attached to expected `i-0...` instance in matching AZ)
   - **Encryption**: **`Encrypted`** (check KMS Key ID/ARN)
   - **Tags**: `Name`, `env`, `owner` present.
2. Select EC2 Instance -> **Storage** tab -> verify **Delete on termination** (`Yes` for stateless root, explicit decision for data volumes).
3. Open **EC2 -> Settings -> EBS encryption** and **Data protection** -> confirm **Always encrypt new EBS volumes** = `Enabled` and **Block public access for snapshots** = `Enabled`.

### AWS CLI & Functional Verification Commands
```bash
# 1. Verify account-level default EBS encryption & snapshot public access block
aws ec2 get-ebs-encryption-by-default --region us-east-1
aws ec2 get-snapshot-block-public-access-state --region us-east-1

# 2. Inventory all EBS volumes for unencrypted or legacy gp2 volumes!
aws ec2 describe-volumes --region us-east-1 \
  --query "Volumes[*].{ID:VolumeId,State:State,AZ:AvailabilityZone,Type:VolumeType,SizeGB:Size,IOPS:Iops,Throughput:Throughput,Encrypted:Encrypted,AttachedTo:Attachments[0].InstanceId,DelOnTerm:Attachments[0].DeleteOnTermination}" \
  --output table

# 3. Verify guest OS sees expanded filesystem size (inside SSM Session Manager)
lsblk
df -hT /
```
- **Healthy Expected Output**:
  - `EbsEncryptionByDefault: true`, `State: "block-all-sharing"`.
  - Every active volume shows `Type: gp3`, `IOPS >= 3000`, `Encrypted: True`.
  - Inside OS, `df -hT /` reflects full expanded GiB capacity (`100G`).
- **Failure Indicators**:
  - `Encrypted: False` -> Volume created before default encryption was enabled (must snapshot & re-create encrypted!).
  - `lsblk` shows `100G` disk while `df -h` still shows `20G` -> Forgot `growpart` + `xfs_growfs`/`resize2fs` inside Linux OS!

---

## 11. Troubleshooting

### Case 1: Storage Latency Spikes & `BurstBalance` Dropping to 0% on `gp2` (`District M2 B28`)
- **Symptom**: Database queries or app writes slow down drastically during sustained I/O, while CloudWatch shows `BurstBalance` hitting `0%` and `VolumeQueueLength` spiking.
- **Diagnosis**: A small `gp2` volume (e.g., `100 GiB` = only `300` baseline IOPS) exhausted its 5.4 million I/O burst credit bucket and got throttled down to `300` IOPS.
- **Diagnostic Commands**:
```bash
aws ec2 describe-volumes --volume-ids "$VOL_ID" --region us-east-1 --query 'Volumes[0].{Type:VolumeType,Size:Size,Iops:Iops}'
aws cloudwatch get-metric-statistics --namespace AWS/EBS --metric-name BurstBalance --dimensions Name=VolumeId,Value="$VOL_ID" --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" --period 300 --statistics Minimum --region us-east-1
```
- **Root Cause**: `gp2` couples baseline performance strictly to volume capacity (`3 IOPS/GiB`), causing burst exhaustion on `<1 TiB` volumes.
- **Fix**: Run zero-downtime migration from `gp2` to **`gp3`** (instant `3,000` sustained baseline IOPS + `125 MB/s` free, cheaper per GiB!):
```bash
aws ec2 modify-volume --volume-id "$VOL_ID" --volume-type gp3 --iops 3000 --throughput 125 --region us-east-1
```
- **Verification**: `VolumeType` changes to `gp3`, `VolumeQueueLength` drops back near `0`, and `p95` latency stabilizes immediately.

### Case 2: Expanded EBS Volume (`modify-volume` Complete), But `df -h` Still Shows Old Disk Size (`Disk Full`)
- **Symptom**: CloudWatch/Console shows EBS volume is `100 GiB`, yet application writes fail with `No space left on device` and `df -h` still reports `20G`.
- **Diagnosis**: AWS expanded the virtual block device, but the OS partition table and Linux filesystem (`XFS` or `ext4`) were never extended.
- **Diagnostic Commands**:
```bash
# Inside EC2 SSM shell:
lsblk
df -hT
```
- **Root Cause**: `modify-volume` only expands the underlying physical/virtual block container; guest OS kernel requires `growpart` + `xfs_growfs` (or `resize2fs`).
- **Fix**:
```bash
sudo growpart /dev/nvme0n1 1   # Use /dev/xvda 1 on non-Nitro instances; check lsblk!
sudo xfs_growfs -d /           # For XFS (AL2/AL2023); use 'sudo resize2fs /dev/nvme0n1p1' for ext4 (Ubuntu)
```
- **Verification**: `df -hT` immediately reflects `100G` available without rebooting.

### Case 3: Cannot Attach EBS Volume (`InvalidVolume.ZoneMismatch`)
- **Symptom**: `aws ec2 attach-volume` fails with `The volume 'vol-xxx' is not in the same availability zone as instance 'i-yyy'`.
- **Diagnosis**: Volume resides in e.g. `us-east-1a`, while the target EC2 instance runs in `us-east-1b`.
- **Diagnostic Commands**:
```bash
aws ec2 describe-volumes --volume-ids "$VOL_ID" --query 'Volumes[0].AvailabilityZone' --region us-east-1
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --region us-east-1
```
- **Root Cause**: EBS volumes are strictly AZ-scoped storage arrays and cannot be hot-attached across Availability Zones.
- **Fix**: Create a snapshot of `$VOL_ID` (`create-snapshot`) -> wait until `completed` -> create a new `gp3` volume from that snapshot specifying `--availability-zone us-east-1b` -> attach the new volume to `$INSTANCE_ID` -> delete the old `us-east-1a` volume once verified.
- **Verification**: New volume attaches cleanly in `us-east-1b` with `State: in-use`.

### Case 4: `modify-volume` Rejected with `VolumeModificationRateExceeded`
- **Symptom**: Trying to expand a volume or bump IOPS again fails with `You've reached the maximum modification rate per volume limit`.
- **Diagnosis**: Volume was already modified within the last **6 hours** (AWS Elastic Volumes cooldown limit).
- **Diagnostic Commands**:
```bash
aws ec2 describe-volumes-modifications --volume-ids "$VOL_ID" --region us-east-1
```
- **Root Cause**: AWS enforces a mandatory 6-hour cooldown after a modification completes before another `modify-volume` call is permitted on the same volume.
- **Fix**: Wait for the 6-hour window to expire, OR if urgent downtime-sensitive expansion is needed, snapshot the volume -> restore a larger/faster `gp3` volume from the snapshot -> swap volumes during a brief maintenance window.
- **Verification**: `ModificationState` shows `completed` and 6 hours elapsed before next `modify-volume`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps (`us-east-1` Approximate On-Demand Rates)
- **`gp3`**: **`~$0.08/GB-month`** (includes `3,000` IOPS + `125 MB/s` **free**!). Additional IOPS cost `~$0.005/provisioned IOPS-month`, additional throughput costs `~$0.04/MBps-month`.
- **`gp2`**: `~$0.10/GB-month` (25% costlier per GiB than `gp3` with slower small-volume baseline!).
- **`io2`**: `~$0.125/GB-month` + **`~$0.065/provisioned IOPS-month`** (huge Cost Ratio `[CR]` trap — provisioning `10,000` unused `io2` IOPS costs **`$650/month`**!).
- **EBS Snapshots**: `~$0.05/GB-month` for stored compressed incremental data; Fast Snapshot Restore (FSR) adds **`~$0.75/hour per AZ`** per snapshot (`~$540/month` per AZ—avoid in cost-sensitive environments!).
- **Orphaned Unattached Volumes Trap**: Terminating an EC2 instance leaves secondary EBS volumes (`DeleteOnTermination=false`) in `available` state, billing forever!

### Cost Optimization Best Practices
- **Convert every `gp2` volume to `gp3`** instantly with zero downtime (`modify-volume`) for ~20% GB savings + `3,000` baseline IOPS.
- Right-size provisioned IOPS/throughput to actual CloudWatch consumption rather than over-allocating `io2`.
- Audit `available` (unattached) EBS volumes and orphaned snapshots weekly.

### Safe Dependency-Ordered Cleanup Script
```bash
export AWS_REGION="us-east-1"

# 1. List any orphaned unattached EBS volumes ('available')
aws ec2 describe-volumes --filters "Name=status,Values=available" --region $AWS_REGION \
  --query "Volumes[*].{ID:VolumeId,Size:Size,Type:VolumeType,Name:Tags[?Key=='Name']|[0].Value}" --output table

# 2. Detach (if attached and unmounted cleanly) and delete unused test volume
# aws ec2 detach-volume --volume-id "$VOL_ID" --region $AWS_REGION
# aws ec2 wait volume-available --volume-ids "$VOL_ID" --region $AWS_REGION
aws ec2 delete-volume --volume-id "$VOL_ID" --region $AWS_REGION

# 3. Delete associated test snapshot (must not be referenced by any active AMI!)
aws ec2 delete-snapshot --snapshot-id "$SNAP_ID" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **`District M2 B28` Golden Rule**: Whenever you see **"storage latency spikes within budget"** or `gp2` burst exhaustion -> migrate immediately to **`gp3`** (`3,000` IOPS + `125 MB/s` baseline included free, ~20% cheaper than `gp2`!).
- **Always Check Encryption**: Run `aws ec2 enable-ebs-encryption-by-default --region us-east-1` at the start of any build, and verify every attached volume has `Encrypted: true`.
- **Online Resize Sequence (Memorize!)**:
  1. `aws ec2 modify-volume --volume-id $VOL_ID --size <NEW_GB> --volume-type gp3`
  2. `lsblk` -> identify partition (`nvme0n1p1` vs `xvda1`) and filesystem (`xfs` vs `ext4`)
  3. `sudo growpart /dev/nvme0n1 1`
  4. `sudo xfs_growfs -d /` *(AL2/AL2023)* OR `sudo resize2fs /dev/nvme0n1p1` *(Ubuntu)*
- **`DeleteOnTermination` Trap**: Root `/dev/xvda` defaults to `true`, secondary volumes default to `false`. Set intentionally so data is neither accidentally lost nor left billing as orphaned volumes.
- **60-Second Rapid CLI Verification One-Liner**:
```bash
aws ec2 describe-volumes --region us-east-1 --query "Volumes[*].{ID:VolumeId,State:State,AZ:AvailabilityZone,Type:VolumeType,Size:Size,IOPS:Iops,MBps:Throughput,Enc:Encrypted,Instance:Attachments[0].InstanceId,DelOnTerm:Attachments[0].DeleteOnTermination}" --output table
```
- **Pre-Submission Checklist**:
  - [ ] Deployed in `us-east-1` matching attached EC2 instance's AZ
  - [ ] `gp3` selected (`3,000` IOPS / `125 MB/s` baseline) — no wasteful `io2` unless required
  - [ ] Account-wide **EBS Encryption by Default** + **Block Public Access for Snapshots** enabled
  - [ ] Every EBS volume encrypted (`Encrypted: true`) and tagged (`Name`, `env`, `owner`)
  - [ ] No orphaned `available` (unattached) EBS volumes skewing Cost Ratio `[CR]`

---

## 14. Official References

- [Amazon EBS features and volume types (`gp3`, `gp2`, `io2`, `st1`, `sc1`)](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Amazon EBS encryption — Amazon EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html)
- [Modify an EBS volume using Elastic Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/request-modify.html)
- [Extend a Linux file system after resizing a volume](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html)
- [Amazon EBS snapshots — Amazon EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Block public access for EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/block-public-access-snapshots.html)
- [AWS CLI v2 `create-volume` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-volume.html)
- [AWS CLI v2 `modify-volume` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/modify-volume.html)

---
**Related Docs**: [Amazon EC2](./amazon-ec2.md) | [AMI](./amazon-machine-image.md) | [EC2 Instance Store](./ec2-instance-store.md) | [Elastic Network Interface](./elastic-network-interface.md)
