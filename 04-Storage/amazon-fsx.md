# Amazon FSx

## 1. Introduction
**Amazon FSx** is a family of four fully managed, high-performance third-party file system engines operated by AWS without requiring you to provision storage servers, manage RAID arrays, patch storage OS kernels, or configure replication clusters. While [Amazon EFS](./amazon-efs.md) provides serverless Linux NFSv4 shared storage, **Amazon FSx** addresses specialized enterprise NAS, Microsoft Windows SMB/Active Directory, extreme HPC/ML POSIX parallel I/O, and ZFS/ONTAP SAN/NAS workloads:

1. **Amazon FSx for Windows File Server**: Native **Windows NTFS** over **SMB 2.0–3.1.1**, integrated with **Microsoft Active Directory** (AWS Managed AD or Self-Managed AD), Windows ACLs, Distributed File System (DFS) Namespaces, Volume Shadow Copy Service (VSS), and data deduplication.
2. **Amazon FSx for Lustre**: Ultra-fast POSIX parallel file system delivering **sub-millisecond latencies and up to hundreds of GB/s–multi-TB/s throughput** for **HPC, Machine Learning, genomics, and financial modeling**, with native bidirectional **Amazon S3 Data Repository Associations (DRA)**!
3. **Amazon FSx for NetApp ONTAP**: Enterprise multi-protocol storage supporting **NFS (v3/v4.1) + SMB + iSCSI block** simultaneously, with NetApp **SnapMirror**, **FlexClone** (instant zero-capacity clones), **Storage Virtual Machines (SVMs)**, inline deduplication/compression/compaction, and automatic **Capacity Pool tiering**.
4. **Amazon FSx for OpenZFS**: Ultra-low-latency Linux **NFS (v3/v4.0/v4.1/v4.2)** reaching **1,000,000+ IOPS** and sub-millisecond reads, featuring instant copy-on-write ZFS **snapshots**, zero-copy **clones**, and LZ4/ZSTD compression.

### Selection Matrix: Which FSx Engine (or EFS / S3 / EBS) Should You Choose?

| Workload Requirement | Best Choice | Protocol & OS | Key Differentiator |
|---|---|---|---|
| **Windows SMB file shares, user home dirs, SQL Server FCI, `.NET` IIS, AD ACLs** | **FSx for Windows File Server** | SMB `2.0–3.1.1` (TCP `445`), NTFS | Native Windows Server + Active Directory + DFS + VSS + Deduplication |
| **HPC, distributed ML training (`PyTorch`/`SageMaker`), Genomics, S3-backed burst compute** | **FSx for Lustre** | POSIX Lustre client (TCP `988`), optional S3 sync | Sub-ms latency, TB/s aggregate bandwidth, **native bidirectional S3 Data Repository sync** |
| **Multi-protocol NAS + SAN (Linux NFS + Windows SMB + VMware/DB iSCSI) & NetApp migration** | **FSx for NetApp ONTAP** | NFS + SMB + iSCSI | Simultaneous NFS+SMB on same data, SnapMirror, FlexClone, Capacity Pool auto-tiering |
| **Ultra-low-latency Linux NFS (`<0.5 ms`), high IOPS CI/build farms, instant DB/env clones** | **FSx for OpenZFS** | NFS `v3/v4.0/v4.1/v4.2` (TCP `2049`) | Up to `1M+` IOPS, instant ZFS clones/snapshots, no AD required |
| **Serverless Linux container/Lambda/web shared storage (no capacity planning)** | **[Amazon EFS](./amazon-efs.md)** | NFS `v4.0/v4.1` (TCP `2049`) | Serverless pay-per-GB-used, zero minimum capacity, native Lambda & Fargate mount |
| **Single-instance low-latency block volume (`gp3`/`io2`)** | **[Amazon EBS](../03-Compute/amazon-ebs.md)** | NVMe Block | Single-AZ block device (`1–16+ TiB`, DB storage) |

### Advantages & Disadvantages
- **Advantages**: Eliminates storage server administration, hardware swaps, and manual HA failover scripting; delivers dramatically lower latency and higher IOPS than EFS for ZFS/Lustre/ONTAP workloads; seamlessly integrates with [AWS Backup](./aws-backup.md), [AWS KMS](../06-IAM-and-Security/aws-kms.md), and [Amazon S3](./amazon-s3.md).
- **Disadvantages**: Requires upfront **provisioned storage capacity** (minimum `32 GiB` Windows, `64 GiB` OpenZFS, `1024 GiB` ONTAP, `1200 GiB` Lustre) and provisioned throughput (billed even if empty—watch **Cost Ratio `[CR]`** in competitions!); Multi-AZ ONTAP/OpenZFS require VPC route table injection (`RouteTableIds`) outside a single subnet CIDR when clients access the floating endpoint IP.

### When to Use vs. When NOT to Use
- **Use Amazon FSx** when an application requires Windows SMB + Active Directory, HPC/ML Lustre linked to S3, multi-protocol NFS+SMB+iSCSI (ONTAP), or sub-millisecond ZFS clones (`OpenZFS`).
- **Do NOT use Amazon FSx** for general serverless Linux CMS/ECS/Lambda shared storage (**use Amazon EFS**—no minimum provisioned GB idle cost!) or static object hosting (**use Amazon S3**).

---

## 2. Architecture

### Internal Architecture Across the Four FSx Engines
```mermaid
flowchart TB
    subgraph Clients["VPC Compute Clients (Private Subnets)"]
        WinEC2["Windows EC2 / WorkSpaces (AD Joined)"]
        LinHPC["Linux GPU / HPC Cluster (lustre-client)"]
        LinZFS["Linux App / Build Nodes (NFSv4)"]
        Mixed["Mixed Linux + Windows + iSCSI Clients"]
    end

    subgraph FSxManaged["AWS Managed FSx File Systems (ENIs in VPC Private Subnets)"]
        FSxWin["FSx for Windows (Active/Standby Multi-AZ, SMB TCP 445)"]
        FSxLus["FSx for Lustre (MDS + OSS Nodes, TCP 988 & 1018-1023)"]
        FSxZFS["FSx for OpenZFS (ZFS SSD Pool, NFS TCP 2049)"]
        FSxONTAP["FSx for NetApp ONTAP (HA Pair + Floating IP Route, NFS/SMB/iSCSI)"]
    end

    AD["AWS Managed Microsoft AD / Self-Managed AD"]
    S3["Amazon S3 Bucket (Data Repository Association)"]

    WinEC2 -->|"SMB 3.1.1 + Kerberos (TCP 445)"| FSxWin
    FSxWin <-->|"Domain Auth & DNS"| AD
    LinHPC -->|"Parallel Lustre I/O (TCP 988)"| FSxLus
    FSxLus <-->|"DRA Lazy Load & Auto-Export"| S3
    LinZFS -->|"NFSv4.1 / Instant ZFS Clones"| FSxZFS
    Mixed -->|"SVM Multi-Protocol (NFS/SMB/iSCSI)"| FSxONTAP
    FSxONTAP <-->|"User Mapping"| AD
```

### Critical Architectural Mechanics by Engine
1. **FSx for Windows File Server (`SINGLE_AZ_1/2` vs `MULTI_AZ_1`)**:
   - Provisions Windows file servers backed by SSD or HDD storage inside your VPC subnets.
   - In `MULTI_AZ_1`, AWS provisions an **Active** file server in AZ1 and a synchronously replicated **Standby** file server in AZ2, automatically failing over the SMB endpoint in `< 30 seconds` using Windows Continuous Availability (CA) shares.
   - **Active Directory is Mandatory**: Requires either **AWS Directory Service for Microsoft AD** or connectivity to a **Self-Managed AD** (DNS + LDAP + Kerberos reachable from the FSx subnet).
2. **FSx for Lustre (`SCRATCH_1/2` vs `PERSISTENT_1/2` vs `Intelligent-Tiering`)**:
   - Separates metadata (**MDT/MDS**) from striped object storage servers (**OST/OSS**) so thousands of Linux compute nodes read/write parts of the same file in parallel without single-node bottlenecks.
   - **Scratch (`SCRATCH_2`)**: Unreplicated temporary high-speed storage for short-lived HPC/ML jobs; cheaper per GB, zero HA failover.
   - **Persistent (`PERSISTENT_2`)**: Replicated within the AZ with automatic hardware replacement; supports `PerUnitStorageThroughput` (`125`, `250`, `500`, `1000 MB/s/TiB`) or `Intelligent-Tiering`.
   - **S3 Data Repository Association (`DRA`)**: Presents S3 bucket prefixes as native POSIX files/directories—data **lazy-loads** on first file open and automatically **exports** new/modified files back to S3!
3. **FSx for NetApp ONTAP (`SINGLE_AZ_1/2/3` vs `MULTI_AZ_1/2/3`)**:
   - Deploys HA file server pairs running NetApp ONTAP, partitioned logically into **Storage Virtual Machines (SVMs)** and **FlexVol volumes**.
   - **Multi-AZ Floating IP Routing Trap**: Because ONTAP Multi-AZ spans two AZs using a floating cluster endpoint IP outside your VPC CIDR (default `198.19.x.x/16`), FSx **injects a route into your VPC Route Tables (`RouteTableIds`)** pointing that floating IP to the active HA ENI! *Without passing `RouteTableIds` (and without Transit Gateway / peered routing considerations), Multi-AZ ONTAP clients cannot reach the NFS/SMB/management IP!*
   - Two-tier storage: **Primary SSD tier** (hot working set) + **Capacity Pool tier** (virtually unlimited auto-tiered cold blocks at near-S3 cost!).
4. **FSx for OpenZFS (`SINGLE_AZ_1/2` vs `MULTI_AZ_HA_1/2`)**:
   - Uses ZFS Adaptive Replacement Cache (ARC) in NVMe/RAM + SSD pools to serve hot reads up to `21 GB/s` and `1M+ IOPS`, exposing standard Linux NFS exports without requiring Active Directory.
   - `MULTI_AZ_HA` uses a floating IP route in `RouteTableIds` just like ONTAP Multi-AZ.

---

## 3. Prerequisites
- **AWS Region**: `us-east-1` (`N. Virginia`).
- **Required IAM Permissions**:
  - `fsx:CreateFileSystem`, `DescribeFileSystems`, `UpdateFileSystem`, `DeleteFileSystem`, `CreateDataRepositoryAssociation`, `CreateBackup`, `CreateVolume`, `CreateStorageVirtualMachine`, `CreateSnapshot`.
  - Service-linked role: `AWSServiceRoleForAmazonFSx` (created automatically on first FSx creation, or needs `iam:CreateServiceLinkedRole` for `fsx.amazonaws.com`).
  - For Lustre S3 DRA: `iam:PutRolePolicy` / `s3:GetObject`, `s3:PutObject`, `s3:ListBucket` via `AWSServiceRoleForFSxS3Access_...`.
- **Dependent AWS Resources**:
  - VPC with `>= 1` Private Subnet (or `>= 2` Private Subnets across different AZs for `MULTI_AZ`), plus **Route Table ID(s)** for Multi-AZ ONTAP / OpenZFS floating IP injection.
  - **For FSx Windows (and SMB on ONTAP)**: Active Directory (`AWS Managed Microsoft AD` or Self-Managed AD service account + DNS server IPs).
  - **Engine-Specific Security Group Ports**:
    - **FSx Windows**: Inbound **`TCP 445`** (SMB), `TCP 5985` (WinRM remote management), plus AD Kerberos/LDAP ports between FSx ENI and AD DC.
    - **FSx Lustre**: Inbound **`TCP 988`** and **`TCP 1018–1023`** (Lustre LNet traffic) from client SG + **Self-referencing rule (`TCP 988` & `TCP 1018–1023` from FSx SG itself!)** so Lustre MDS/OSS nodes communicate!
    - **FSx NetApp ONTAP**: Inbound `TCP 2049` (`NFS`), `TCP 445` (`SMB`), `TCP 111`/`635`/`4045`/`4046` (`NFSv3/mountd/lockd`), `TCP 3260` (`iSCSI`), `TCP 22`/`443` (ONTAP CLI/REST admin from admin bastion only!).
    - **FSx OpenZFS**: Inbound `TCP 2049` (`NFS`), plus `TCP 111`/`20001–20003` if using `NFSv3` (`NFSv4.x` needs only `TCP 2049`!).

---

## 4. AWS Console: Complete Implementation

### Part A: Create Amazon FSx for Windows File Server (SMB + AD)
1. Open AWS Console in **US East (N. Virginia) `us-east-1`**.
2. Search **FSx** -> click **Create file system** -> select **Amazon FSx for Windows File Server** -> click **Next**.
3. **File system details**:
   - **Creation method**: **Standard create**.
   - **File system name**: `corp-windows-fsx`.
   - **Deployment type**: **Multi-AZ** *(Active/Standby across 2 AZs; choose `Single-AZ 2` only for non-prod cost savings)*.
   - **Storage type**: **SSD** (`32 GiB` min) or **HDD** (`2000 GiB` min). Set **Storage capacity**: `32 GiB`.
   - **Throughput capacity**: **`32 MB/s`** *(independently selectable from `8` to `2048 MB/s`)*.
4. **Network & security**:
   - **VPC**: Select target VPC.
   - **VPC Security Groups**: Select `fsx-windows-sg` (allowing Inbound `TCP 445` from Windows EC2 SG).
   - **Preferred subnet** (`AZ1`) & **Standby subnet** (`AZ2`): Select Private Subnets in two AZs.
5. **Windows authentication**:
   - Select **AWS Managed Microsoft Active Directory** (pick your AD directory) OR **Self-managed Microsoft Active Directory** (enter FQDN, DNS IPs, Service Account username/password, OU).
6. **Encryption**: Select `aws/fsx` or customer-managed KMS key.
7. **Backup and maintenance**: Enable daily automatic backups (e.g., `7–14` days retention) -> click **Next** -> **Create file system** *(provisioning takes ~20–25 minutes for Windows AD domain join)*.

### Part B: Create Amazon FSx for Lustre Linked to Amazon S3
1. In **FSx -> Create file system**, select **Amazon FSx for Lustre** -> click **Next**.
2. **File system details**:
   - **File system name**: `hpc-lustre-s3`.
   - **Deployment and storage type**: Select **Persistent, SSD** (`PERSISTENT_2` for high throughput; or **Scratch, SSD** `SCRATCH_2` for ephemeral burst jobs).
   - **Throughput per unit of storage**: **`125 MB/s/TiB`** (`PERSISTENT_2` supports `125/250/500/1000`).
   - **Storage capacity**: **`1200 GiB`** (minimum increment `1.2 TiB`, then `2.4 TiB` steps).
   - **Data compression**: Enable **LZ4** (reduces storage usage and accelerates network transfer).
3. **Network & security**: Select VPC, **FSx Lustre SG** (with `TCP 988` & `1018–1023` self-referencing + from HPC SG), and Private Subnet.
4. **Data Repository Integration (S3 Sync)**:
   - After creation (for `PERSISTENT_2`), open the file system -> **Data repository** tab -> **Create data repository association** -> specify **File system path** (`/s3-data`), **Data repository path** (`s3://<YOUR_BUCKET>/training-data/`), and **AutoImport / AutoExport** policies (`NEW`, `CHANGED`, `DELETED`).

### Part C: Create Amazon FSx for NetApp ONTAP or OpenZFS
- **NetApp ONTAP**: Select **Amazon FSx for NetApp ONTAP** -> **Standard create** -> Deployment: **Multi-AZ** -> SSD capacity `1024 GiB` -> Throughput `384 MB/s` (or `128/256/512+`) -> select Preferred & Standby subnets **AND** check **VPC Route Tables** (`RouteTableIds`) -> enter `fsxadmin` password -> create **SVM** (`svm01`) and **FlexVol** volumes (`vol_nfs`, `vol_smb`) with **Capacity Pool tiering (`AUTO`)**.
- **OpenZFS**: Select **Amazon FSx for OpenZFS** -> **Single-AZ 2** or **Multi-AZ (HA)** -> Storage `64 GiB` -> Throughput `160 MB/s` -> select VPC/Subnets/(Route tables if Multi-AZ) & `TCP 2049` SG -> configure root volume compression (`ZSTD`/`LZ4`) and NFS exports (`*` or VPC CIDR).

---

## 5. AWS CLI: Complete Implementation

### Setup & Context (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export VPC_ID="<VPC_ID>"
export PRIV_SUB1="<PRIVATE_SUBNET_A>"
export PRIV_SUB2="<PRIVATE_SUBNET_B>"
export PRIV_RT_IDS="<PRIVATE_ROUTE_TABLE_ID>"   # Needed for Multi-AZ ONTAP/OpenZFS
export APP_SG_ID="<COMPUTE_SG_ID>"
```

### 1. Create Security Groups (Windows `445`, Lustre `988/1018-1023`, OpenZFS/ONTAP `2049`)
```bash
# Example: FSx for Lustre SG (MUST include self-referencing rule!)
LUSTRE_SG=$(aws ec2 create-security-group --group-name "fsx-lustre-sg" \
  --description "FSx Lustre 988 and 1018-1023" --vpc-id "$VPC_ID" --region "$AWS_REGION" \
  --query 'GroupId' --output text)

for PORT_RANGE in "988 988" "1018 1023"; do
  FROM=$(echo $PORT_RANGE | awk '{print $1}')
  TO=$(echo $PORT_RANGE | awk '{print $2}')
  aws ec2 authorize-security-group-ingress --group-id "$LUSTRE_SG" --protocol tcp --port "$FROM-$TO" --source-group "$APP_SG_ID" --region "$AWS_REGION"
  aws ec2 authorize-security-group-ingress --group-id "$LUSTRE_SG" --protocol tcp --port "$FROM-$TO" --source-group "$LUSTRE_SG" --region "$AWS_REGION"
done
```
- **Why self-referencing matters**: Lustre metadata servers (MDS) and object storage servers (OSS) communicate internally over `TCP 988` and `1018–1023`; omitting the self-referencing SG rule causes Lustre creation or mounts to fail!

### 2. Create FSx for Lustre (`PERSISTENT_2`) + S3 Data Repository Association
```bash
LUSTRE_FS_ID=$(aws fsx create-file-system \
  --file-system-type LUSTRE \
  --storage-capacity 1200 \
  --storage-type SSD \
  --subnet-ids "$PRIV_SUB1" \
  --security-group-ids "$LUSTRE_SG" \
  --lustre-configuration "DeploymentType=PERSISTENT_2,PerUnitStorageThroughput=125,DataCompressionType=LZ4" \
  --tags Key=Name,Value=hpc-lustre-s3 \
  --region "$AWS_REGION" \
  --query 'FileSystem.FileSystemId' --output text)
echo "LUSTRE_FS_ID=$LUSTRE_FS_ID"

# Wait until Lifecycle == AVAILABLE, then link Amazon S3 bucket via Data Repository Association:
aws fsx create-data-repository-association \
  --file-system-id "$LUSTRE_FS_ID" \
  --file-system-path "/s3-data" \
  --data-repository-path "s3://<YOUR_BUCKET>/training-data/" \
  --s3 '{"AutoImportPolicy":{"Events":["NEW","CHANGED","DELETED"]},"AutoExportPolicy":{"Events":["NEW","CHANGED","DELETED"]}}' \
  --region "$AWS_REGION"
```
- **Captured Variables**: `<LUSTRE_FS_ID>`, `MountName` (retrieved via `describe-file-systems` -> `LustreConfiguration.MountName`).

### 3. Create FSx for OpenZFS (`SINGLE_AZ_2` or `MULTI_AZ_HA_1`)
```bash
# Assumes ZFS_SG allows TCP 2049 from $APP_SG_ID
ZFS_FS_ID=$(aws fsx create-file-system \
  --file-system-type OPENZFS \
  --storage-capacity 64 \
  --storage-type SSD \
  --subnet-ids "$PRIV_SUB1" \
  --security-group-ids "$ZFS_SG" \
  --open-zfs-configuration "DeploymentType=SINGLE_AZ_2,ThroughputCapacity=160,RootVolumeConfiguration={DataCompressionType=ZSTD,NfsExports=[{ClientConfigurations:[{Clients:'10.0.0.0/16',Options:['rw','crossmnt','no_root_squash']}]}]}" \
  --tags Key=Name,Value=linux-openzfs \
  --region "$AWS_REGION" \
  --query 'FileSystem.FileSystemId' --output text)
echo "ZFS_FS_ID=$ZFS_FS_ID"
```

### 4. Create FSx for NetApp ONTAP (`MULTI_AZ_1` + SVM + FlexVol)
```bash
ONTAP_FS_ID=$(aws fsx create-file-system \
  --file-system-type ONTAP \
  --storage-capacity 1024 \
  --storage-type SSD \
  --subnet-ids "$PRIV_SUB1" "$PRIV_SUB2" \
  --security-group-ids "$ONTAP_SG" \
  --ontap-configuration "DeploymentType=MULTI_AZ_1,PreferredSubnetId=${PRIV_SUB1},ThroughputCapacity=512,RouteTableIds=${PRIV_RT_IDS},FsxAdminPassword=<STRONG_ADMIN_PASSWORD>" \
  --tags Key=Name,Value=corp-ontap-multi-protocol \
  --region "$AWS_REGION" \
  --query 'FileSystem.FileSystemId' --output text)
echo "ONTAP_FS_ID=$ONTAP_FS_ID"

# After ONTAP_FS_ID becomes AVAILABLE, create SVM & Volume:
SVM_ID=$(aws fsx create-storage-virtual-machine \
  --file-system-id "$ONTAP_FS_ID" --name "svm01" \
  --region "$AWS_REGION" --query 'StorageVirtualMachine.StorageVirtualMachineId' --output text)

aws fsx create-volume \
  --volume-type ONTAP \
  --name "vol_shared" \
  --ontap-configuration "JunctionPath=/shared,SizeInMegabytes=102400,StorageEfficiencyEnabled=true,StorageVirtualMachineId=${SVM_ID},TieringPolicy={Name=AUTO}" \
  --region "$AWS_REGION"
```

### 5. Create FSx for Windows File Server (`MULTI_AZ_1` with AWS Managed AD)
```bash
WIN_FS_ID=$(aws fsx create-file-system \
  --file-system-type WINDOWS \
  --storage-capacity 32 \
  --storage-type SSD \
  --subnet-ids "$PRIV_SUB1" "$PRIV_SUB2" \
  --security-group-ids "$WIN_SG" \
  --windows-configuration "DeploymentType=MULTI_AZ_1,PreferredSubnetId=${PRIV_SUB1},ThroughputCapacity=32,ActiveDirectoryId=<DIRECTORY_ID>,AutomaticBackupRetentionDays=14" \
  --tags Key=Name,Value=corp-windows-smb \
  --region "$AWS_REGION" \
  --query 'FileSystem.FileSystemId' --output text)
echo "WIN_FS_ID=$WIN_FS_ID"
```

### 6. Modify, Scale & Cleanup
```bash
# Scale storage or throughput capacity online (e.g., Windows / ONTAP / OpenZFS):
aws fsx update-file-system \
  --file-system-id "$WIN_FS_ID" \
  --windows-configuration "ThroughputCapacity=64" \
  --region "$AWS_REGION"

# Verify status & DNS name:
aws fsx describe-file-systems --file-system-ids "$LUSTRE_FS_ID" --region "$AWS_REGION" \
  --query 'FileSystems[0].{Id:FileSystemId,Type:FileSystemType,State:Lifecycle,DNS:DNSName,MountName:LustreConfiguration.MountName}'

# Cleanup (ONTAP requires deleting Volumes -> SVMs before File System):
aws fsx delete-file-system --file-system-id "$LUSTRE_FS_ID" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
Amazon FSx provisions **dedicated managed file servers** running continuously inside AWS-managed infrastructure—there is **no Start or Stop** button to pause hourly compute/storage billing while keeping data intact!

| Lifecycle State | Meaning & Operational Impact |
|---|---|
| `CREATING` | Provisioning storage, ENIs, and domain joins (~5–10 min Lustre/OpenZFS; ~20–25 min Windows AD). |
| `AVAILABLE` | Active and serving clients. Billed continuously for provisioned GB + throughput capacity. |
| `UPDATING` | Non-disruptive online storage expansion or throughput capacity change in progress. |
| `MISCONFIGURED` | Typically indicates broken AD DNS/credentials (Windows) or unreachable S3/KMS permissions. Inspect `FailureDetails`. |
| `DELETING` | Tears down file servers and snapshots/volumes (optionally takes a final backup via `--windows-configuration FinalBackupTags=...` / `--skip-final-backup`). |

**How to Save Cost / Pause Dev Environments**: Take a final **FSx Backup / AWS Backup recovery point** and **delete** the FSx file system—then restore a new FSx file system (`aws fsx create-file-system-from-backup`) when needed!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    S3["Amazon S3 Bucket (Raw ML Dataset & Outputs)"] <-->|"1. DRA AutoImport / AutoExport"| Lus["FSx for Lustre (PERSISTENT_2)"]
    Lus -->|"2. High-Speed POSIX Mount"| Sage["Amazon SageMaker / EKS GPU Pods"]
    AD["AWS Managed Microsoft AD"] <-->|"3. Kerberos + NTFS ACLs"| WinFSX["FSx for Windows File Server"]
    WinEC2["Windows Fleet / AppStream 2.0"] -->|"SMB 3.1.1 (TCP 445)"| WinFSX
    ONTAP["FSx for NetApp ONTAP"] -->|"4. Multi-AZ SnapMirror / Cross-Protocol"| Hybrid["On-Prem NetApp / Linux NFS + Windows SMB"]
    Backup["AWS Backup"] -.->|"Scheduled Encrypted Snapshots"| WinFSX
```

### Integration 1: FSx for Lustre + Amazon S3 Data Repository Association (`ML / HPC`)
- **Source -> Destination**: Amazon S3 Bucket (`s3://ml-datasets/train/`) <-> FSx for Lustre (`/s3-data`).
- **Purpose**: Train SageMaker, AWS Batch, or EKS GPU jobs at tens of GB/s against S3 datasets without manually copying terabytes onto EBS before training, while automatically exporting model checkpoints back to S3.
- **Mount Command (Amazon Linux 2 / AL2023)**:
  ```bash
  sudo amazon-linux-extras install -y lustre   # (or dnf install -y lustre-client on AL2023)
  sudo mkdir -p /fsx
  sudo mount -t lustre -o noatime,flock <LUSTRE_DNS_NAME>@tcp:/<MOUNT_NAME> /fsx
  ```
- **Verification**: Run `ls /fsx/s3-data` -> metadata appears instantaneously; `cat` / read loads file contents on demand from S3; writing `/fsx/s3-data/checkpoint.pt` exports automatically to S3.

### Integration 2: FSx for Windows File Server + AWS Managed Microsoft AD
- **Source -> Destination**: Domain-joined Windows EC2 / ECS Windows / WorkSpaces -> FSx Multi-AZ SMB Share (`\\<FSX_DNS>\share`).
- **Network & Ports**: `TCP 445` (SMB) to FSx SG; FSx ENIs require DNS/Kerberos/LDAP (`TCP/UDP 53, 88, 389, 445, 464, 636, 3268`) to AD Domain Controllers.
- **Mount Command (Windows PowerShell)**:
  ```powershell
  New-PSDrive -Name "Z" -PSProvider FileSystem -Root "\\amznfsx1234abcd.corp.example.com\share" -Persist
  ```

### Integration 3: Multi-Protocol NAS/SAN with Amazon FSx for NetApp ONTAP + EKS/EC2
- **Source -> Destination**: Linux EKS pods (`NFSv4.1` via Trident CSI driver) + Windows App servers (`SMB`) -> Single ONTAP `svm01` FlexVol.
- **Key Prerequisite**: Verify `RouteTableIds` on Multi-AZ ONTAP includes **all VPC Route Tables** of consuming subnets so the floating cluster IP (`198.19.x.x`) routes cleanly to the active ENI; if accessing over Transit Gateway / VPN, choose a floating IP range (`EndpointIpAddressRange`) that does not overlap and use static/TGW routes or AWS Client VPN!

---

## 8. Security and Encryption
- **Encryption at Rest**: **Mandatory / Default ON** across all 4 FSx file systems using AES-256 (`aws/fsx` AWS-managed key or a Customer-Managed KMS Key specified at creation via `--kms-key-id`). Backups inherit the file system's KMS encryption.
- **Encryption in Transit**:
  - **FSx for Windows**: SMB `3.0 / 3.1.1` encryption enforced natively (can enforce `RejectUnencryptedAccess` via FSx PowerShell remote admin).
  - **FSx for Lustre**: Supports in-transit encryption automatically for `PERSISTENT_2` (and `SCRATCH_2`/`PERSISTENT_1`) on supported Nitro EC2 instances (transparent Nitro hardware encryption between Nitro instances and FSx!).
  - **FSx for ONTAP**: SMB3 encryption + Kerberos v5 (`krb5p`) for NFSv4.1 + IPSec/TLS for management/SnapMirror.
  - **FSx for OpenZFS**: Transparent Nitro encryption in transit on supported Nitro instances + Kerberos (`sec=krb5p`) for NFS.
- **Access & Authentication**: AD Kerberos + NTFS ACLs (Windows/ONTAP SMB), POSIX UID/GID + NFS export rules / Kerberos (OpenZFS/ONTAP/Lustre), and IAM policies controlling FSx APIs + `aws:SourceIp` / VPC Security Groups.

### Security Checklist
- **[Mandatory]** Encrypt every FSx file system at rest with AWS KMS (`--kms-key-id` CMK for sensitive/regulated data).
- **[Mandatory]** Restrict FSx Security Group inbound rules (`TCP 445` Windows; `TCP 988/1018-1023` Lustre; `TCP 2049` OpenZFS/ONTAP) strictly to authorized application Security Groups—never `0.0.0.0/0`.
- **[Recommended]** Deploy FSx exclusively inside **Private Subnets** (zero public IPs) and protect ONTAP `fsxadmin` / Windows PowerShell remote admin (`TCP 5985`) to an admin bastion / SSM session only.
- **[Recommended]** Enable SMB encryption (`Set-SmbServerConfiguration -EncryptData $true` / `RejectUnencryptedAccess`) on Windows File Server and ONTAP SVMs.
- **[Optional]** Store self-managed AD service account secrets in [AWS Secrets Manager](../06-IAM-and-Security/aws-secrets-manager.md) and enable FSx **File Access Auditing** (Windows) to CloudWatch Logs / Kinesis Firehose.
- **[Competition-Specific]** Never launch FSx in a competition unless explicitly needed by the brief (Windows SMB / AD / Lustre / ONTAP / OpenZFS)—FSx has minimum provisioned capacity charges (`32 GiB` to `1.2 TiB`) that will hurt **Cost Ratio `[CR]`** if left idle!

---

## 9. Monitoring
Monitor FSx in CloudWatch under **`AWS/FSx`**:

| CloudWatch Metric | Engine(s) | Threshold / Action |
|---|---|---|
| **`FreeStorageCapacity` / `StorageCapacityUtilization`** | Windows, Lustre, OpenZFS, ONTAP | Alarm when free capacity `< 15%` to trigger online storage expansion (or enable ONTAP Capacity Pool tiering). |
| **`DataReadBytes` / `DataWriteBytes` & `NetworkThroughputUtilization`** | All 4 | Alarm if sustained throughput nears provisioned `ThroughputCapacity` (`>= 85%`) and scale throughput online. |
| **`CPUUtilization` / `MemoryUtilization`** | Windows, ONTAP, OpenZFS | High `CPUUtilization` indicates small-file metadata saturation or deduplication overhead—increase throughput capacity (which scales underlying server CPU/RAM!). |
| **`MetadataIops`** / **`DataReadOperations`** | Lustre, OpenZFS | Track metadata pressure on MDS/ZFS pools. |
| **File Access Auditing** | Windows | Logs file/folder reads, writes, and permission changes directly to CloudWatch Logs for compliance forensics. |

---

## 10. Verification

### 1. Console Checks
1. **FSx -> File systems -> `<FS_ID>`**: Status = **`Available`**.
2. Check **Network & security** tab: Confirm ENIs, Security Groups, and (for Multi-AZ ONTAP/OpenZFS) **Route tables** show the floating IP route injected.
3. For Lustre + S3: Check **Data repository** tab -> Association status = **`AVAILABLE`**.

### 2. CLI & Client Verification Commands
```bash
# 1. Inspect FSx File System health, DNS, and configuration
aws fsx describe-file-systems --file-system-ids "$FS_ID" --region us-east-1

# 2. Verify Lustre Data Repository Associations
aws fsx describe-data-repository-associations --region us-east-1 \
  --filters Name=file-system-id,Values="$LUSTRE_FS_ID"

# 3. Client Mount & Read/Write Verification (Linux Lustre / OpenZFS / ONTAP):
df -hT /fsx
lfs check servers        # (Lustre only: confirms MDS & all OSS nodes respond healthy!)
dd if=/dev/zero of=/fsx/testfile bs=1M count=256 oflag=direct
rm /fsx/testfile
```
- **Failure Indicators**: `Lifecycle: MISCONFIGURED` (check `FailureDetails.Message`), `mount.lustre: Connection timed out` (missing `TCP 988/1018-1023` SG rules), or ONTAP floating IP unreachable (missing `RouteTableIds`).

---

## 11. Troubleshooting

### Scenario 1: FSx for Windows Creation Fails (`MISCONFIGURED` / AD Join Error)
- **Symptom**: File system creation stalls and enters `FAILED` / `MISCONFIGURED` with `"Unable to join Active Directory domain"`.
- **Diagnosis**: FSx subnet cannot reach AD Domain Controllers over DNS (`53`), Kerberos (`88`), or LDAP (`389`), OR service account lacks `Create Computer Objects` permission in the specified OU.
- **Diagnostic Commands**:
  ```bash
  aws fsx describe-file-systems --file-system-ids "$WIN_FS_ID" --region us-east-1 \
    --query 'FileSystems[0].FailureDetails'
  ```
- **Root Cause**: Security Group on AD controllers or FSx ENIs blocked AD ports (`53, 88, 389, 445`), or wrong OU distinguished name (`OU=...`) / expired service account password.
- **Fix**: Verify bidirectional AD ports between FSx subnet and AD DC Security Groups, test DNS lookup of the AD domain from a host in the same subnet, verify delegated OU permissions, and recreate/update configuration.
- **Verification**: `Lifecycle` becomes `AVAILABLE` and `New-PSDrive` mounts `\\<DNS>\share`.

### Scenario 2: FSx for Lustre Mount Hangs or `lfs check` Fails
- **Symptom**: Linux client `mount -t lustre` hangs indefinitely (`Input/output error` or `Connection timed out`).
- **Diagnosis**: Missing `TCP 988` or `TCP 1018–1023` inbound rules, or missing **self-referencing rule** on `fsx-lustre-sg`, or `lustre-client` kernel module mismatch.
- **Diagnostic Commands**:
  ```bash
  nc -zv <LUSTRE_DNS_NAME> 988
  aws ec2 describe-security-groups --group-ids "$LUSTRE_SG" --query 'SecurityGroups[0].IpPermissions'
  ```
- **Root Cause**: Administrator allowed `TCP 988` from client SG only and forgot `TCP 1018–1023` or the self-referencing rule on `$LUSTRE_SG`.
- **Fix**: Add `TCP 988` and `TCP 1018–1023` inbound from both `$APP_SG_ID` AND `$LUSTRE_SG` itself.
- **Verification**: `nc -zv <LUSTRE_DNS_NAME> 988` succeeds and `mount -t lustre` completes in `< 2s`.

### Scenario 3: Multi-AZ ONTAP / OpenZFS Clients Time Out Reaching Floating IP
- **Symptom**: Single-AZ clients work or `describe-file-systems` succeeds, yet clients fail to mount `198.19.x.x` floating IP on Multi-AZ ONTAP/OpenZFS.
- **Diagnosis**: Client subnet's Route Table was omitted from `RouteTableIds` during creation, OR client connects across Transit Gateway / VPC Peering where AWS `198.19.x.x` VPC-local floating IP routes are non-transitive!
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --route-table-ids "$PRIV_RT_IDS" --query 'RouteTables[0].Routes'
  ```
- **Root Cause**: Multi-AZ floating IP routes only propagate automatically into VPC Route Tables registered in `RouteTableIds` (and require Transit Gateway / AWS Client VPN routing considerations when accessed outside the VPC).
- **Fix**: Add the client subnet's route table to the FSx file system (`aws fsx update-file-system --ontap-configuration AddRouteTableIds=...`), or for cross-VPC access use an AWS **Transit Gateway** with static route / ONTAP **Single-AZ** ENI IP!
- **Verification**: Route table shows `198.19.x.x/32 -> eni-...` and `showmount -e <SVM_NFS_IP>` lists `/shared`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1` Approximate Patterns)
| Engine | Key Billing Dimensions | Optimization & Cost Traps |
|---|---|---|
| **FSx Windows** | Provisioned SSD/HDD GB-mo + Provisioned `MB/s`-mo + Backup GB-mo | Use **HDD** (`$0.013/GB-mo` vs `$0.13/GB-mo` SSD) for large cold file archives, enable **Windows Data Deduplication** (often cuts footprint 50–60%!), and right-size `ThroughputCapacity`. |
| **FSx Lustre** | Provisioned TiB (`SCRATCH_2` cheaper than `PERSISTENT_2`) + `PerUnitStorageThroughput` | **Use `SCRATCH_2` + S3 DRA** for temporary HPC/ML runs and delete the FSx file system after `AutoExport` completes to S3! |
| **FSx ONTAP** | Primary SSD GB-mo + Throughput `MB/s`-mo + **Capacity Pool GB-mo** | Enable **`AUTO` Tiering Policy** on FlexVols so cold data auto-tiers from SSD to cheap Capacity Pool storage + enable **inline deduplication/compression**. |
| **FSx OpenZFS** | Provisioned SSD GB-mo + Provisioned `MB/s`-mo | Enable **`ZSTD` or `LZ4` compression** on volumes and use zero-copy clones instead of duplicating test datasets. |

### Safe Dependency-Ordered Cleanup
1. Unmount shares/exports from all Windows/Linux EC2/ECS/EKS nodes.
2. Delete any Data Repository Associations (Lustre) or Volumes & SVMs (ONTAP: `delete-volume` -> `delete-storage-virtual-machine`).
3. Delete FSx File System (`aws fsx delete-file-system --file-system-id <FS_ID>`).
4. Delete manual FSx backups if no longer needed (`aws fsx delete-backup`) and Security Groups (`aws ec2 delete-security-group`).

---

## 13. Competition Quick Notes
- **Core Selection Rule of Thumb**:
  - Windows + AD + SMB -> **FSx for Windows File Server** (`TCP 445`)
  - HPC / ML + S3 POSIX sync -> **FSx for Lustre** (`TCP 988`, `1018–1023`, S3 DRA)
  - Mixed Linux NFS + Windows SMB + iSCSI + NetApp -> **FSx for NetApp ONTAP** (floating IP `RouteTableIds` in Multi-AZ!)
  - Ultra-fast Linux NFS + ZFS clones -> **FSx for OpenZFS** (`TCP 2049`)
  - General serverless container/Lambda/web Linux shared storage -> **[Amazon EFS](./amazon-efs.md)** (don't deploy expensive FSx when EFS is specified!).
- **Cost Ratio Warning**: Never leave idle FSx file systems provisioned in **WSC2024 Day 1/2** unless required—minimum capacity (`1.2 TiB` Lustre / `1 TiB` ONTAP) carries significant hourly cost that reduces your **Cost Ratio `[CR]`** score!

---

## 14. Official References
- [What Is Amazon FSx for Windows File Server?](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html)
- [What Is Amazon FSx for Lustre?](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)
- [FSx for Lustre Data Repository Associations (Amazon S3)](https://docs.aws.amazon.com/fsx/latest/LustreGuide/data-repository-associations.html)
- [What Is Amazon FSx for NetApp ONTAP?](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/what-is.html)
- [What Is Amazon FSx for OpenZFS?](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/what-is.html)
- [AWS CLI Reference — `aws fsx create-file-system`](https://docs.aws.amazon.com/cli/latest/reference/fsx/create-file-system.html)
- Related Handbook Guides: [Amazon EFS](./amazon-efs.md) | [Amazon S3](./amazon-s3.md) | [AWS Backup](./aws-backup.md)
