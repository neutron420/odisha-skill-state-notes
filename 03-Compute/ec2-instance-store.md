# Amazon EC2 Instance Store (Ephemeral NVMe Storage)

## 1. Introduction

**Amazon EC2 Instance Store** provides temporary, physically attached block-level storage located directly on the underlying physical host server running an EC2 instance. Unlike **Amazon EBS**—which attaches across AWS's dedicated storage network and persists independently of the compute host—Instance Store volumes are built from local **NVMe SSDs** (or HDDs on legacy `d2`/`d3` families) wired directly to the host PCIe bus. Because there is no network hop, Instance Store delivers **sub-100-microsecond latency and hundreds of thousands to millions of IOPS**, bundled into the hourly price of specialized EC2 families (`d`-suffix like `m5d`/`c6id`, and storage-optimized `i3en`/`i4i`/`im4gn`). However, its defining constraint is **ephemerality**: data survives an OS reboot, **but is permanently erased whenever the instance is stopped, hibernated, terminated, or suffers underlying physical host failure**.

### Purpose and Real-World Examples
- **High-Speed Scratch, Sort, and Shuffle Space**: Temporary scratch disks for Spark/Hadoop ETL shuffles, video transcoding frame buffers, CI/CD build caches, and ML dataset staging.
- **Ultra-Low-Latency Local Caching**: Local Nginx/Varnish proxy disk caches, CDN edge caches, or in-memory database spill space where cache misses safely fall back to Amazon S3 or RDS.
- **Replicated Distributed Data Stores**: Cassandra, ScyllaDB, Elasticsearch/OpenSearch, or Aerospike clusters where durability is guaranteed by application-level replication across multiple AZs rather than underlying block storage.

### Competition & General Use Cases
- **IndiaSkills 2025 District & State Level (`A01`–`A30` Storage Foundations)**: Distinguishing ephemeral Instance Store (`scratch`/`cache`/`buffers`) from persistent **Amazon EBS** (`gp3`/`io2`), **Amazon EFS** (shared multi-AZ POSIX), and **Amazon S3** (durable object storage) in architectural scenarios and diagram notes.
- **WSC2024 Durability & Cost Ratio Trap**: Never deploy stateful single-node databases or persistent app logs onto an Instance Store without replication—and never waste Cost Ratio `[CR]` launching expensive `m5d`/`i4i` instances when standard `t3`/`m6i` + `gp3` suffices!
- **Instance Lifecycle Trap**: Knowing that **Reboot preserves** Instance Store data while **Stop permanently wipes** it (and prevents `/etc/fstab` boot failures if configured properly).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Constraints |
|---|---|---|
| **Performance** | Ultra-low PCIe NVMe latency (`<100 µs`) and millions of random IOPS (`i4i`, `i3en`) | Cannot scale capacity or IOPS independently without changing the EC2 instance type (`Stop` -> wipes data!) |
| **Cost** | Included in the hourly price of `d`-suffix and `i`-series EC2 instances (`$0` extra GB fee) | `d`/`i`-series instances carry a higher hourly compute price than non-NVMe equivalents (`m6i` vs `m6id`) |
| **Durability & Persistence** | Survives OS warm reboots (`reboot-instances` / `sudo reboot`) | **Permanently lost on Stop, Hibernate, Terminate, or physical host failure** — zero AWS-managed redundancy! |
| **Snapshots & Portability** | Fast local TRIM/reformat on boot | **No EBS Snapshots**, cannot detach/reattach to another EC2 instance, cannot mount cross-AZ |

### When to Use vs. When NOT to Use
- **Use EC2 Instance Store when**: You need ultra-fast temporary **scratch space, local caches, intermediate ETL buffers, swap/temp files**, or nodes in a **multi-AZ replicated cluster** (e.g., Cassandra/Spark) that automatically re-replicates missing nodes.
- **Do NOT use EC2 Instance Store when**:
  - Data must survive an instance **Stop/Start** (for instance resizing, maintenance, or cost-saving night shutdowns) -> Use **Amazon EBS (`gp3`)**.
  - You require automated backups/point-in-time snapshots (`create-snapshot`, AWS Backup) -> Use **Amazon EBS** or **Amazon RDS**.
  - Multiple EC2 instances or ECS tasks need concurrent shared storage -> Use **Amazon EFS** or **Amazon S3**.

---

## 2. Architecture

### Internal Workings & Hardware Isolation
On modern **AWS Nitro** instances (`c5d`, `m5d`, `r5d`, `c6id`, `m6id`, `i4i`, `im4gn`), AWS exposes local physical NVMe SSDs to the guest VM through PCIe pass-through and dedicated Nitro NVMe controllers:

1. **Physical Host Binding**: Each Instance Store volume occupies physical NVMe flash namespaces residing inside the exact physical server chassis hosting your EC2 instance.
2. **Hardware Always-On Encryption**: AWS Nitro hardware encrypts all Instance Store NVMe drives automatically using unique ephemeral XTS-AES-256 keys generated per host/instance lifecycle—never accessible outside the physical hardware.
3. **Why Stop / Hibernate / Terminate Wipes Data**:
   - **OS Reboot (`reboot-instances`)**: The EC2 VM stays pinned to the exact same physical host slot and keeps its ephemeral NVMe encryption key -> **data persists intact**.
   - **Stop / Hibernate / Terminate**: AWS releases your VM's physical compute slot on that host so another AWS customer can use the server later. Upon deallocation, AWS Nitro destroys the ephemeral key and executes NVMe cryptographic erase/block reset -> **100% of data on Instance Store is permanently unrecoverable**, and the next `Start` lands on a fresh, blank NVMe slot (possibly on a different physical server!).
4. **Device Naming & Differentiation**: Because Nitro presents *both* EBS volumes and Instance Store NVMe volumes as `/dev/nvme0n1`, `/dev/nvme1n1`, `/dev/nvme2n1`, you **cannot** tell them apart by `/dev/nvme*` numbering alone!
   - Inspect model string via `sudo nvme list`:
     - EBS displays Model: **`Amazon Elastic Block Store`**
     - Instance Store displays Model: **`Amazon EC2 NVMe Instance Storage`**
   - Note: Most modern EBS-backed AMIs do **NOT** auto-format or mount Instance Store volumes at boot—you format (`mkfs.xfs` / `mdadm` RAID-0) and mount them via **User Data / systemd boot unit** (`cloud-init` `per-boot`), **never** relying on static `/etc/fstab` UUIDs without `nofail`!

### EC2 Instance Store Hardware Path & Lifecycle Persistence

```mermaid
flowchart TD
    subgraph Host["Physical AWS Nitro Server (AZ us-east-1a)"]
        CPU["Guest EC2 VM (e.g., m6id.large / i4i.large)"]
        PCIe["Direct PCIe NVMe Bus (Sub-100us Latency)"]
        NVMe["Physical Local NVMe SSD (Amazon EC2 NVMe Instance Storage)"]
        EBSNic["Nitro EBS Storage Adapter (Network Fabric)"]
    end

    EBS["Amazon EBS gp3 (AZ-Wide Replicated Storage)"]

    CPU <-->|"Local Host Bus (No Network Hop)"| PCIe
    PCIe <-->|"Ephemeral XTS-AES-256"| NVMe
    CPU <-->|"Dedicated Storage Network"| EBSNic
    EBSNic <-->|"Persists Across Stop/Start"| EBS

    Reboot["EC2 Reboot (Same Physical Host)"] -->|"Data SURVIVES"| NVMe
    StopTerm["EC2 Stop / Hibernate / Terminate / Host Failure"] -->|"Cryptographic Erase + Slot Released = WIPED"| NVMe
```

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Supported EC2 Instance Family** | Must choose an instance type that includes physical Instance Store (`c5d`, `m5d`, `r5d`, `c6id`, `m6id`, `c6gd`, `m6gd`, `i3`, `i3en`, `i4i`, `im4gn`, `is4gen`, `d3`). Standard `t3`/`m6i`/`c6i` have **0** Instance Store volumes! |
| **Default Region** | `us-east-1` (`N. Virginia`) |
| **AWS Account & IAM Role** | `LabRole` / `HengHaTeamRole` (`ec2:RunInstances`, `ec2:DescribeInstanceTypes`, `ec2:DescribeInstances`, `ec2:RebootInstances`, `ec2:StopInstances`, `ec2:StartInstances`, `ec2:CreateTags`) |
| **Guest OS Tools** | `nvme-cli` (`sudo dnf install -y nvme-cli` or `apt install -y nvme-cli`), `xfsprogs` / `e2fsprogs`, `mdadm` (optional for RAID-0 across multiple NVMe drives) |
| **Root EBS Volume** | Instance Store-capable Nitro instances still boot from a persistent **EBS `gp3` root volume** (`/dev/nvme0n1`) so OS configs and auto-mount scripts survive Stop/Start |

---

## 4. AWS Console: Complete Implementation

1. **Verify Region**: Confirm top-right Console selector is **`us-east-1` (`N. Virginia`)**.
2. **Verify Instance Store Capacity Before Launch**:
   - Open **EC2** -> **Instance Types** in the left navigation pane.
   - Search `m6id.large` (or `i4i.large` / `c5d.large`).
   - Check the **Instance storage** column -> confirms `1 x 118 GB NVMe SSD` (for `m6id.large`) or `1 x 468 GB NVMe SSD` (for `i4i.large`). *(Notice `t3.micro` shows `EBS only`—zero Instance Store!)*
3. **Launch Instance Wizard**:
   - Click **Instances** -> **Launch instances**.
   - **Name**: `cache-ephemeral-01` (add tags `env = lab`, `owner = cloud-team`).
   - **AMI**: Select **Amazon Linux 2023 AMI (64-bit x86)**.
   - **Instance type**: Select `m6id.large` (or `c5d.large` — smallest NVMe Instance Store x86 type if testing live; stop/terminate promptly after testing to protect Cost Ratio `[CR]`!).
   - **Key pair**: Proceed without key pair (using SSM Session Manager).
   - **Network settings**: Private Subnet in custom VPC, SG with zero inbound port `22`, IAM Instance Profile with `AmazonSSMManagedInstanceCore`.
   - **Configure storage**:
     - Keep `8 GiB` `gp3` Root EBS Volume (**Encrypted: Yes**).
     - Notice **Instance store volumes** automatically appear as `ephemeral0` (read-only / included with instance type; **cannot be resized or individually removed**).
   - **Advanced details**:
     - Set **Metadata version** = **V2 only (`HttpTokens=required`)**.
     - **User data**: Add a boot-resilient `systemd` or `cloud-init` script (note: standard User Data runs once on initial launch, whereas a `systemd` service or `#cloud-boothook` formats/mounts blank ephemeral NVMe automatically even after Stop/Start!):
       ```bash
       #!/bin/bash
       set -euxo pipefail
       dnf install -y nvme-cli xfsprogs
       cat << 'SCRIPT' > /usr/local/bin/mount-ephemeral.sh
       #!/bin/bash
       set -euo pipefail
       mkdir -p /mnt/ephemeral
       for dev in $(nvme list -o json | python3 -c "import sys,json; print(' '.join(d['DevicePath'] for d in json.load(sys.stdin)['Devices'] if 'Instance Storage' in d.get('ModelNumber','')))"); do
         if ! blkid "$dev" >/dev/null 2>&1; then
           mkfs.xfs -f "$dev"
         fi
         mountpoint -q /mnt/ephemeral || mount -o noatime "$dev" /mnt/ephemeral
         break
       done
       SCRIPT
       chmod +x /usr/local/bin/mount-ephemeral.sh
       cat << 'UNIT' > /etc/systemd/system/mount-ephemeral.service
       [Unit]
       Description=Format and mount EC2 NVMe Instance Store on every boot
       After=local-fs.target
       [Service]
       Type=oneshot
       ExecStart=/usr/local/bin/mount-ephemeral.sh
       RemainAfterExit=yes
       [Install]
       WantedBy=multi-user.target
       UNIT
       systemctl daemon-reload
       systemctl enable --now mount-ephemeral.service
       ```
4. Click **Launch instance**, wait for **`2/2 checks passed`**, connect via **SSM Session Manager**, and verify `/mnt/ephemeral` with `df -hT`.

---

## 5. AWS CLI: Complete Implementation

### Step 0: Set Region & Inspect Which Instance Types Offer Physical Instance Store
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION

# Query affordable x86/ARM instance types with NVMe Instance Store in us-east-1
aws ec2 describe-instance-types \
  --filters "Name=instance-storage-supported,Values=true" "Name=instance-type,Values=c5d.large,m5d.large,m6id.large,i4i.large,c6gd.medium" \
  --region $AWS_REGION \
  --query "InstanceTypes[*].{Type:InstanceType,vCPU:VCpuInfo.DefaultVCpus,RAM_MiB:MemoryInfo.SizeInMiB,Disks:InstanceStorageInfo.Disks,TotalGB:InstanceStorageInfo.TotalSizeInGB,Encryption:InstanceStorageInfo.EncryptionSupport}" \
  --output table
```
- **What it does**: Confirms exact physical NVMe count, total GB capacity, and hardware encryption support before launching compute.
- **Expected output**:
```text
------------------------------------------------------------------------------------------------
|                                     DescribeInstanceTypes                                    |
+-------------+------------+----------+----------------------------------------------+---------+
|  Encryption |  RAM_MiB   | TotalGB  |                    Type                      |  vCPU   |
+-------------+------------+----------+----------------------------------------------+---------+
|  required   |  4096      |  50      |  c5d.large                                   |  2      |
|  required   |  8192      |  118     |  m6id.large                                  |  2      |
|  required   |  16384     |  468     |  i4i.large                                   |  2      |
+-------------+------------+----------+----------------------------------------------+---------+
```

### Step 1: Launch Instance Store EC2 with IMDSv2 & Boot-Safe Mount Script
```bash
AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --region $AWS_REGION --query 'Parameter.Value' --output text)

# Note: Most modern EBS-backed AMIs automatically map available instance store devices;
# explicitly mapping VirtualName=ephemeral0 ensures deterministic mapping on older/custom AMIs.
EPHEMERAL_EC2_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type c5d.large \
  --subnet-id "$PRIV_SUB_ID" \
  --security-group-ids "$APP_SG_ID" \
  --iam-instance-profile Name="$EC2_PROFILE_NAME" \
  --metadata-options "HttpEndpoint=enabled,HttpTokens=required,HttpPutResponseHopLimit=1" \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":20,"VolumeType":"gp3","Encrypted":true,"DeleteOnTermination":true}},{"DeviceName":"/dev/sdb","VirtualName":"ephemeral0"}]' \
  --user-data file://ephemeral-userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=cache-ephemeral-01},{Key=env,Value=lab}]' \
  --region $AWS_REGION \
  --query 'Instances[0].InstanceId' \
  --output text)

aws ec2 wait instance-status-ok --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
echo "Launched EPHEMERAL_EC2_ID=$EPHEMERAL_EC2_ID"
```
- **What it does**: Launches a `c5d.large` instance with a `20 GiB` encrypted `gp3` OS root volume AND a `50 GB` local NVMe Instance Store (`ephemeral0`), IMDSv2 enforced, and SSM managed.
- **Captured variable**: `$EPHEMERAL_EC2_ID`.

### Step 2: Differentiate EBS NVMe vs Instance Store NVMe Inside Linux (Run via SSM)
```bash
aws ssm start-session --target "$EPHEMERAL_EC2_ID" --region $AWS_REGION

# Inside SSM shell:
sudo dnf install -y nvme-cli
sudo nvme list
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,MODEL
```
- **Expected output**:
```text
Node             Model                                   Namespace Usage
---------------- --------------------------------------- --------- --------------------------
/dev/nvme0n1     Amazon Elastic Block Store              1          21.47 GB /  21.47 GB
/dev/nvme1n1     Amazon EC2 NVMe Instance Storage        1          50.00 GB /  50.00 GB
```
- **What it proves**: `/dev/nvme0n1` is durable network EBS (`Amazon Elastic Block Store`), whereas `/dev/nvme1n1` is ephemeral local NVMe (`Amazon EC2 NVMe Instance Storage`).

### Step 3: Optional Multi-Disk RAID-0 Striping (For `i3en`/`c5d.4xlarge` with 2+ NVMe Drives)
```bash
# Inside SSM shell when 2+ Instance Store NVMe disks exist (e.g., /dev/nvme1n1 and /dev/nvme2n1):
sudo dnf install -y mdadm
sudo mdadm --create --verbose /dev/md0 --level=0 --raid-devices=2 /dev/nvme1n1 /dev/nvme2n1
sudo mkfs.xfs /dev/md0
sudo mkdir -p /mnt/ephemeral-raid0
sudo mount -o noatime /dev/md0 /mnt/ephemeral-raid0
```
- **What it does**: Combines multiple physical NVMe drives into a single high-throughput RAID-0 array (`level=0`) because durability is unnecessary for ephemeral scratch/cache! *(Remember: rebuild RAID-0 via boot script after Stop/Start!)*

### Step 4: Demonstrate Reboot Survival vs. Stop Wipe (Lifecycle Validation)
```bash
# Inside SSM shell: create marker files on BOTH EBS (/) and Instance Store (/mnt/ephemeral)
echo "ebs-data" | sudo tee /root/marker.txt
echo "ephemeral-data" | sudo tee /mnt/ephemeral/marker.txt

# 1. REBOOT -> Both files survive!
aws ec2 reboot-instances --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
sleep 45
# Re-verify via SSM: cat /root/marker.txt && cat /mnt/ephemeral/marker.txt  --> BOTH EXIST!

# 2. STOP & START -> EBS file survives; Instance Store file is WIPED!
aws ec2 stop-instances --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
aws ec2 wait instance-stopped --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
aws ec2 start-instances --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
aws ec2 wait instance-status-ok --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
# Re-verify via SSM: /root/marker.txt EXISTS; /mnt/ephemeral/marker.txt IS GONE (empty newly formatted NVMe)!
```

### Step 5: Safe Cleanup
```bash
aws ec2 terminate-instances --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
aws ec2 wait instance-terminated --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
```
- **What it does**: Terminates the instance (automatically wiping the local NVMe hardware and deleting the `DeleteOnTermination=true` root EBS volume).

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Understanding the exact persistence matrix across every EC2 state change is the single most tested Instance Store concept in cloud certifications and competitions:

| Operation / Event | Underlying Host Change? | Instance Store Data Fate | Root / Data EBS Fate | Operational Action Needed on Boot |
|---|---|---|---|---|
| **Guest OS Warm Reboot (`sudo reboot` / `reboot-instances`)** | **No** (stays on same physical host) | **SURVIVES** | **SURVIVES** | Re-mounts if systemd script / `nofail` fstab matches existing filesystem |
| **EC2 Stop (`stop-instances`) -> Start (`start-instances`)** | **Yes** (compute slot released & reallocated) | **WIPED PERMANENTLY** | **SURVIVES** | Boot script (`systemd` unit) must re-detect raw NVMe, re-run `mkfs.xfs`, and mount `/mnt/ephemeral` |
| **EC2 Hibernate (`stop-instances --hibernate`)** | **Yes** (RAM flushed to root EBS; host slot released) | **WIPED PERMANENTLY** | **SURVIVES** | Note: Hibernation cannot preserve ephemeral NVMe contents |
| **EC2 Terminate (`terminate-instances`)** | **Yes** (permanent deallocation) | **WIPED PERMANENTLY** | Deleted (`DeleteOnTermination=true`) or preserved (`false`) | Cluster peers re-replicate shards (if distributed DB) |
| **Physical Host NVMe Drive Failure** | Hardware fault on physical chassis | **LOST PERMANENTLY** | **Unaffected** (EBS is AZ-replicated) | Replace EC2 instance (`Auto Scaling` / `EC2 Auto Recovery` cannot recover local NVMe!) |

> **EC2 Auto Recovery Limitation**: AWS EC2 Auto Recovery (`StatusCheckFailed_System`) migrates an instance onto a new physical host preserving Private IP, EIP, and **EBS volumes**, **but Instance Store data is NOT migrated and starts empty!**

---

## 7. Service-to-Service Integration

### Integration 1: EC2 Instance Store + Amazon S3 (Hybrid Tiered Cache / ETL Scratch Pipeline)
- **Source / Destination**: Amazon S3 (Durable Source of Truth) <-> EC2 Instance Store NVMe (`/mnt/ephemeral` local scratch/cache).
- **Purpose**: Applications stream multi-terabyte datasets from Amazon S3 over an **S3 Gateway Endpoint (`$0`)**, sort/process/transcode locally at millions of IOPS on ephemeral NVMe scratch disks, and immediately write final results back to durable **Amazon S3** before termination/scaling.
- **IAM & Network**: EC2 Instance Profile grants `s3:GetObject` / `s3:PutObject`; VPC Route Table uses S3 Gateway Endpoint (`com.amazonaws.us-east-1.s3`).
- **Testing & Troubleshooting**: If an EC2 stops mid-job, simply relaunch/restart and re-fetch source inputs from S3 idempotently—never treat `/mnt/ephemeral` as the durable source of truth!

### Integration 2: EC2 Instance Store + Amazon EBS (Split OS/WAL + Ephemeral Cache Architecture)
- **Source / Destination**: EBS `gp3` (`/dev/nvme0n1` OS + durable configs) + Instance Store (`/dev/nvme1n1` local read-through cache / Linux swap / `/tmp`).
- **Purpose**: Combines EBS durability across Stop/Start (for OS, systemd configs, CloudWatch Agent, and SSM Agent) with microsecond NVMe speed for read caches or temp work directories without paying `io2` IOPS fees.
- **Troubleshooting**: Ensure `/etc/fstab` NEVER mounts ephemeral NVMe without `nofail` (or better, use a `systemd` boot script that checks `blkid` and runs `mkfs.xfs` automatically)—otherwise an instance Stop -> Start leaves a raw unformatted `/dev/nvme1n1` that causes `/etc/fstab` boot failure (`1/2 checks passed`)!

### Service-to-Service Integration Architecture

```mermaid
flowchart LR
    S3Src["Amazon S3 (Durable Source Assets / Checkpoints)"]
    S3EP["S3 Gateway Endpoint (Free AWS Backbone)"]
    EC2["EC2 Instance (c5d / m6id / i4i)"]
    EBS["EBS gp3 Root Disk (OS + systemd Boot Scripts)"]
    NVMe["EC2 Instance Store NVMe (Local Scratch / Cache)"]
    CW["Amazon CloudWatch Agent (Disk Space + I/O Monitoring)"]

    S3Src <-->|"High-Speed Pull & Final Output Push"| S3EP
    S3EP <-->|"TCP 443"| EC2
    EC2 ---|"Persistent Configs"| EBS
    EC2 <-->|"PCIe Sub-100us Scratch I/O"| NVMe
    EC2 -->|"Publishes CWAgent disk_used_percent"| CW
```

---

## 8. Security and Encryption

- **Hardware Encryption at Rest (Always-On XTS-AES-256)**:
  - All modern Nitro Instance Store NVMe drives (`c5d`, `m5d`, `m6id`, `c6id`, `i3en`, `i4i`, `im4gn`, `d3`) enforce mandatory hardware **XTS-AES-256** encryption using an ephemeral module-generated key destroyed permanently on Stop/Terminate.
  - Note: Legacy pre-Nitro HDD/SSD instance store types (e.g., `d2`, `i2`) did not have Nitro NVMe hardware encryption—avoid legacy families and encrypt via `dm-crypt` / LUKS if legacy hardware is ever encountered.
- **Cryptographic Sanitization Between AWS Tenants**:
  - When an EC2 stops or terminates, AWS destroys the per-instance encryption key and executes NVMe cryptographic erase before physical SSD blocks are reallocated—no customer can ever read a prior tenant's data.
- **No IAM / Snapshot Sharing Exposure**:
  - Unlike EBS Snapshots or AMIs, Instance Store volumes cannot be snapshotted, exported, or shared via EC2 APIs, eliminating snapshot public-leak risks.
- **Root EBS Companion Hardening**:
  - Because every Nitro Instance Store EC2 still uses an **EBS root volume**, enforce **EBS Encryption by Default**, **IMDSv2 (`HttpTokens=required`)**, and **SSM Session Manager** (no port `22`).

### Security Checklist
- **[Mandatory]** Choose Nitro Instance Store families (`m6id`, `c6id`, `c5d`, `i4i`) so hardware NVMe **XTS-AES-256 encryption** is enforced automatically (`EncryptionSupport: required`).
- **[Mandatory]** Never store unbacked customer PII, compliance audit logs, or single-copy database tables solely on Instance Store without multi-node replication or durable S3/EBS export.
- **[Mandatory]** Enforce **IMDSv2** and **encrypted EBS `gp3` root volumes** on all Instance Store EC2 instances.
- **[Recommended]** Persist intermediate/output checkpoints to **SSE-encrypted Amazon S3** via an **S3 Gateway Endpoint** (`$0`) before shutting down or scaling in nodes.
- **[Recommended]** Use a `systemd` boot service (or `#cloud-boothook`) rather than bare `/etc/fstab` UUID entries so unexpected Stop/Start cycles reformat cleanly without halting OS boot.
- **[Optional]** Layer Linux `dm-crypt` / LUKS with a randomized ephemeral RAM key if internal policy requires OS-level block encryption on top of Nitro hardware encryption.
- **[Competition-Specific]** Verify instance sizing protects **WSC2024 Cost Ratio `[CR] <= 1.0`**: do **not** pick `i4i.large` or `m6id.large` unless local ultra-high-IOPS ephemeral storage is strictly required—standard `t3`/`m6i` + `gp3` is dramatically cheaper!

---

## 9. Monitoring

- **Native EC2 Hypervisor Metrics (`AWS/EC2`)**:
  - Because AWS Nitro exposes Instance Store as direct PCIe NVMe hardware, standard `AWS/EC2` metrics include **`InstanceStoreReadOps`**, **`InstanceStoreWriteOps`**, **`InstanceStoreReadBytes`**, and **`InstanceStoreWriteBytes`** only on legacy Xen families—on Nitro instances, local NVMe throughput and disk fill rate MUST be monitored inside the OS!
- **Unified CloudWatch Agent (`CWAgent` Namespace — Critical!)**:
  - Configure `amazon-cloudwatch-agent` to collect **`disk_used_percent`** (specifically targeting `/mnt/ephemeral`), **`diskio_reads`**, **`diskio_writes`**, **`diskio_io_time`**, and **`mem_used_percent`**.
  - Why: Scratch directories (`/mnt/ephemeral`) filling to `100%` crash ETL pipelines and caching services silently unless CloudWatch Alarms fire at `> 80%`!
- **CloudWatch Alarms & SNS**:
  - Alarm on `CWAgent` `disk_used_percent > 85%` on `/mnt/ephemeral` -> send **Amazon SNS** notification or trigger automated scratch cleanup (`tmpwatch` / cache eviction).
- **AWS CloudTrail**:
  - Audits `RunInstances`, `StopInstances`, `StartInstances`, `RebootInstances`, and `TerminateInstances` (crucial for proving *who* ran `stop-instances` and accidentally wiped ephemeral NVMe cache!).

---

## 10. Verification

### AWS Console Verification
1. Open **EC2 -> Instances** -> select your instance (`c5d.large` / `m6id.large`) -> **Storage** tab:
   - Verify EBS root volume (`/dev/xvda`) shows `gp3`, `Encrypted: Yes`.
   - Under **Instance store volumes** (or Instance Details), verify the expected NVMe device capacity appears.
2. Verify **Monitoring** tab / CloudWatch `CWAgent` shows `/mnt/ephemeral` disk telemetry.

### AWS CLI & Functional Verification Commands
```bash
# 1. Confirm instance type supports Instance Store and check EBS vs Ephemeral mappings
aws ec2 describe-instances --instance-ids "$EPHEMERAL_EC2_ID" --region us-east-1 \
  --query 'Reservations[0].Instances[0].{Type:InstanceType,State:State.Name,IMDS:MetadataOptions.HttpTokens,EBS:BlockDeviceMappings[*].DeviceName}'

aws ec2 describe-instance-types --instance-types c5d.large --region us-east-1 \
  --query 'InstanceTypes[0].InstanceStorageInfo'

# 2. Functional verification inside SSM Session Manager shell:
sudo nvme list
df -hT /mnt/ephemeral
systemctl status mount-ephemeral.service

# 3. Quick sequential & random read/write validation on /mnt/ephemeral
sudo dd if=/dev/zero of=/mnt/ephemeral/test.bin bs=1M count=512 oflag=direct
sudo rm -f /mnt/ephemeral/test.bin
```
- **Healthy Expected Output**:
  - `sudo nvme list` clearly shows `Amazon EC2 NVMe Instance Storage` alongside `Amazon Elastic Block Store`.
  - `df -hT /mnt/ephemeral` shows mounted `xfs` filesystem with expected GB capacity.
  - `mount-ephemeral.service` shows `active (exited)`.
- **Failure Indicators**:
  - Only `Amazon Elastic Block Store` appears in `nvme list` -> Launched an EBS-only instance type (`t3`/`m6i`/`c6i`), NOT a `d`/`i` Instance Store type!
  - `/mnt/ephemeral` missing after Stop/Start -> User Data only ran on first boot instead of a `systemd` boot service!

---

## 11. Troubleshooting

### Case 1: Instance Enters Emergency Mode (`1/2 Status Checks Passed`) After Stop & Start
- **Symptom**: Instance worked fine across `reboot`, then failed `InstanceStatus` check immediately after `stop-instances` -> `start-instances`.
- **Diagnosis**: Admin placed an `UUID=<old_uuid>` entry for `/dev/nvme1n1` inside `/etc/fstab` without `nofail`. When `stop-instances` wiped the NVMe drive, `start-instances` returned an unformatted raw block device with no UUID, halting `systemd` boot!
- **Diagnostic Commands**:
```bash
aws ec2 get-console-output --instance-id "$EPHEMERAL_EC2_ID" --latest --region us-east-1 --output text | tail -n 40
```
- **Root Cause**: `mount` waited indefinitely for a wiped filesystem UUID listed in `/etc/fstab`.
- **Fix**: Detach root EBS volume in AWS Console/CLI -> attach to a rescue EC2 in the **same AZ** -> remove the ephemeral line from `/etc/fstab` (or add `nofail`) and install the `systemd` auto-format/mount script from Section 4 -> reattach root EBS to `/dev/xvda` -> start instance.
- **Verification**: Instance passes `2/2` status checks across both `reboot-instances` and `stop-instances` -> `start-instances`, mounting a freshly formatted `/mnt/ephemeral` automatically on every boot.

### Case 2: Data Vanished Overnight After Scheduled Cost-Saving Stop/Start
- **Symptom**: Developers stopped a staging instance overnight to save compute cost; next morning, all database files stored in `/mnt/ephemeral` are completely gone.
- **Diagnosis**: Data was saved to **EC2 Instance Store NVMe** instead of **Amazon EBS**.
- **Diagnostic Commands**:
```bash
# Check CloudTrail for StopInstances event and inspect mount points
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=StopInstances --region us-east-1 --max-results 5
# Inside OS:
df -hT && sudo nvme list
```
- **Root Cause**: Stopping an EC2 instance permanently destroys physical host slot alignment and cryptographically erases all Instance Store volumes.
- **Fix**: Provision an encrypted **Amazon EBS `gp3`** volume for any data that must survive Stop/Start, restore lost data from S3/DB backups onto the EBS volume, and restrict Instance Store strictly to disposable cache/scratch paths.
- **Verification**: Test `stop-instances` -> `start-instances` with a marker file on the new EBS mount and verify 100% persistence.

### Case 3: Wrong NVMe Device Formatted (`/dev/nvme1n1` vs `/dev/nvme0n1` Swap Order!)
- **Symptom**: Automated bootstrap script hardcoded `mkfs.xfs -f /dev/nvme1n1`, which worked on one launch, but failed or wiped a secondary EBS volume on another launch.
- **Diagnosis**: Linux Nitro kernel probes PCIe NVMe namespaces asynchronously during boot—`/dev/nvme1n1` is **NOT guaranteed** to stay consistent across boots when multiple EBS + Instance Store NVMe devices exist!
- **Diagnostic Commands**:
```bash
sudo nvme list
sudo /sbin/ebsnvme-id /dev/nvme1n1 2>/dev/null || echo "Not an EBS volume"
```
- **Root Cause**: Hardcoding `/dev/nvme1n1` instead of matching the device `ModelNumber == "Amazon EC2 NVMe Instance Storage"`!
- **Fix**: Always query `nvme list` / `lsblk -o NAME,MODEL` dynamically (as shown in Section 4's `mount-ephemeral.sh` script) to verify `"Amazon EC2 NVMe Instance Storage"` before ever running `mkfs`!
- **Verification**: Confirm `mkfs` touches only `Amazon EC2 NVMe Instance Storage` and never touches EBS volumes.

### Case 4: `InsufficientInstanceCapacity` or Missing `/dev/nvme1n1` on Instance Launch
- **Symptom**: Launched `t3.large` expecting Instance Store, or `i4i.large` fails with `InsufficientInstanceCapacity` in `us-east-1e`.
- **Diagnosis**: `t3` is EBS-only (zero Instance Store), or a specific AZ lacks spare physical storage-optimized hardware.
- **Diagnostic Commands**:
```bash
aws ec2 describe-instance-type-offerings --location-type availability-zone --filters "Name=instance-type,Values=m6id.large,i4i.large" --region us-east-1 --output table
```
- **Root Cause**: Not every instance family includes Instance Store, and not every AZ carries every specialized Nitro hardware chassis (`us-east-1e` often lacks newer `6`/`7` gen families).
- **Fix**: Use `describe-instance-type-offerings` to pick an AZ supporting the desired `d`/`i` family (e.g., `us-east-1a`, `us-east-1b`, `us-east-1c`).
- **Verification**: Instance launches cleanly and `nvme list` displays the expected local NVMe SSD.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
- **Bundled NVMe Cost**: Instance Store capacity itself has **`$0.00/GB` separate storage billing**, because its cost is baked into the hourly EC2 compute rate (`m6id.large` costs more per hour than EBS-only `m6i.large`).
- **Cost Ratio `[CR]` Billing Trap**: Launching a storage-optimized `i3en` or `m6id` instance when an application only uses 5 GB of local temp files wastes compute budget compared to `t3`/`m6i` + an `$0.08/GB-month` `gp3` EBS volume!
- **Stopped Instances**: While stopping an Instance Store EC2 pauses the compute/NVMe hourly rate (charging only for the attached EBS root volume), remember **all local NVMe data is wiped on Stop**!

### Cost Optimization Best Practices
- Only choose `d`/`i` Instance Store families when your workload genuinely saturates `gp3` (`>16,000` IOPS / `>1,000 MB/s`) or needs ultra-low latency local scratch/cache where `io2` would cost significantly more!
- Terminate ephemeral batch/ETL nodes via **EC2 Auto Scaling / Spot Instances / AWS Batch** immediately upon pushing outputs to S3.

### Safe Dependency-Ordered Cleanup Script
```bash
export AWS_REGION="us-east-1"

# 1. Confirm no unbacked data remains on /mnt/ephemeral (push final artifacts to S3 first!)
# 2. Terminate instance (automatically zeroes physical NVMe and deletes DeleteOnTermination=true EBS root)
aws ec2 terminate-instances --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
aws ec2 wait instance-terminated --instance-ids "$EPHEMERAL_EC2_ID" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Exam & Architecture Memory Hook**:
  - **Reboot** (`reboot-instances`) -> Instance Store **SURVIVES**.
  - **Stop / Hibernate / Terminate / Host Failure** -> Instance Store **WIPED PERMANENTLY**!
- **Use Cases vs Anti-Patterns**:
  - **Use**: Local cache, scratch space, temp buffers, swap, multi-AZ replicated clusters (Cassandra/Spark/Kafka).
  - **Never Use**: Durable OS state, single-node databases, logs you cannot afford to lose, or snapshots (`create-snapshot` works ONLY on EBS!).
- **Nitro Device Identification Trap**: Always verify `Amazon EC2 NVMe Instance Storage` via `sudo nvme list` before formatting—never assume `/dev/nvme1n1` blindly!
- **Boot Safety Trap**: Never hardcode Instance Store in `/etc/fstab` without `nofail` (use a `systemd` script that formats & mounts cleanly on every boot).
- **60-Second Rapid CLI Verification One-Liner**:
```bash
aws ec2 describe-instances --region us-east-1 --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].{ID:InstanceId,Type:InstanceType,AZ:Placement.AvailabilityZone,RootDevice:RootDeviceType}" --output table
```
- **Pre-Submission Checklist**:
  - [ ] Instance Store used **strictly** for ephemeral cache/scratch/replicated data (durable assets stored in EBS/S3/RDS)
  - [ ] Instance type (`d`/`i` family vs `t3`/`m6i`) justified against Cost Ratio `[CR] <= 1.0`
  - [ ] Auto-mount script handles Stop/Start gracefully without breaking boot (`no` naked `/etc/fstab` UUID traps)
  - [ ] Root EBS volume encrypted + IMDSv2 enforced + SSM enabled (no port `22`)

---

## 14. Official References

- [Amazon EC2 instance store — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)
- [SSD instance store volumes — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ssd-instance-store.html)
- [Instance store temporary block storage & persistence behavior](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/add-instance-store-volumes.html)
- [Amazon EBS and NVMe on Linux instances (`ebsnvme-id`, `nvme-cli`)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvme-ebs-volumes.html)
- [AWS CLI v2 `describe-instance-types` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/describe-instance-types.html)
- [AWS CLI v2 `run-instances` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/run-instances.html)

---
**Related Docs**: [Amazon EC2](./amazon-ec2.md) | [Amazon EBS](./amazon-ebs.md) | [AMI](./amazon-machine-image.md) | [Elastic Network Interface](./elastic-network-interface.md)
