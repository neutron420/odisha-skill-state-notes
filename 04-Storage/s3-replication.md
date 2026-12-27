# Amazon S3 Replication

## 1. Introduction

**Amazon S3 Replication** is a fully managed, asynchronous data-protection feature that automatically copies objects—along with their metadata, ACLs, tags, and version history—from a **source S3 bucket** to one or more **destination S3 buckets**. Replication happens continuously in the background over AWS's private backbone network without requiring EC2 workers, cron sync jobs, or third-party transfer tools.

### Core Replication Modes: CRR vs. SRR
| Feature | Cross-Region Replication (CRR) | Same-Region Replication (SRR) |
|---|---|---|
| **Region Topology** | Source and Destination in **different AWS Regions** (e.g., `us-east-1` -> `us-west-2`) | Source and Destination in the **same AWS Region** (e.g., both in `us-east-1`) |
| **Primary Use Cases** | Disaster Recovery (DR), cyber-resilience (`District M2 B24`, `State M1 S1-24`), compliance geographic separation, low-latency regional reads | Centralized log aggregation across accounts, dev/test live production cloning, data residency/sovereignty within one Region |
| **Cross-Region Data Transfer Fee** | **Yes** (`$0.02/GB` from `us-east-1` to `us-west-2`) | **No inter-region transfer fee** (`$0.00/GB` transfer; normal S3 PUT/storage fees apply) |
| **Versioning Prerequisite** | **Enabled on BOTH buckets** | **Enabled on BOTH buckets** |

### Real-World & Competition Examples
- **IndiaSkills 2025 (`District M2 B24` & `State M1 S1-24`)**: Protecting critical backups against source-account compromise or regional outage by configuring **Cross-Region Replication (CRR)** from `us-east-1` (Source Account) to a **separate isolated backup AWS account** (`us-west-2`) with **Versioning enabled on both buckets** and **Replica Ownership Override** (`AccessControlTranslation: Owner=Destination` or `BucketOwnerEnforced`). Even if an attacker compromises root/admin credentials in the source account, they cannot delete replicas owned by the backup account!
- **Active-Active Multi-Region Applications**: Combining **Bi-Directional CRR** with **S3 Multi-Region Access Points** for sub-second regional failover.
- **Compliance & Audit Log Consolidation**: Aggregating logs from multiple workload accounts in `us-east-1` into a central security bucket in `us-east-1` via **SRR**.

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Asynchronous, zero-compute replication with optional **15-min SLA (S3 RTC)** | **Does NOT replicate existing objects** created before the rule (use **S3 Batch Replication** for historical backfill) |
| Supports cross-account **Ownership Override** and storage class downgrades (`STANDARD_IA`/`GLACIER` at destination) | Permanent version deletions (`DeleteObjectVersion`) are **never** replicated (safety design!) |
| Can replicate across different AWS accounts, KMS keys, and regions | Requires explicit IAM Replication Role permissions + KMS decrypt/encrypt permissions (`SSE-KMS`) |
| Blocks malicious permanent deletes in destination backup account | Cross-Region transfer + RTC incur additional per-GB charges |

### When to Use vs. When NOT to Use
- **Use S3 Replication** for disaster recovery (`CRR`), ransomware/account-compromise isolation (`Cross-Account CRR + Ownership Override`), multi-region low-latency serving, and strict compliance storage separation (`SRR`).
- **Do NOT use S3 Replication** to sync one-time legacy data alone (use `aws s3 sync` or **S3 Batch Replication**), or for ephemeral scratch files (`Cost Ratio` penalty for cross-region transfer and double storage). Also remember: **Do NOT replicate inside `WSC2024` unless required**—unnecessary cross-region replication doubles S3 storage & egress bills, hurting Cost Ratio `[CR]`!

---

## 2. Architecture

### Cross-Account Cross-Region Replication (CRR) with Ownership Override & S3 RTC
```mermaid
flowchart LR
    subgraph AccountA["Source AWS Account (us-east-1)"]
        SrcBucket["Source S3 Bucket (Versioning: Enabled)"]
        IAMRole["IAM Replication Role (Trust: s3.amazonaws.com)"]
        SrcKMS["Source KMS CMK (Optional SSE-KMS)"]
    end

    subgraph ReplicationEngine["AWS S3 Replication Engine (Private Backbone + TLS)"]
        Engine["Async Replication Worker + Optional S3 RTC (99.99% <= 15m)"]
        BatchRep["S3 Batch Replication (Optional Historical Backfill)"]
    end

    subgraph AccountB["Isolated Backup AWS Account (us-west-2)"]
        DestBucket["Destination S3 Bucket (Versioning: Enabled)"]
        DestPolicy["Dest Bucket Policy (Allow ReplicateObject; DENY DeleteObjectVersion)"]
        DestOwner["Ownership Override: Destination Account Owns Replicas"]
        DestKMS["Destination KMS CMK (us-west-2)"]
    end

    SrcBucket -->|"1. Object PUT / Delete Marker Event"| Engine
    IAMRole -.->|"2. Reads Src + Decrypts SrcKMS"| SrcKMS
    Engine -->|"3. Replicates New Objects & Versions"| DestBucket
    DestPolicy -->|"4. Enforces Write-Only From Source Role"| DestBucket
    DestBucket -->|"5. Transfers Ownership to Account B"| DestOwner
    Engine -.->|"6. Re-Encrypts Under DestKMS"| DestKMS
    BatchRep -.->|"One-Time Pre-Existing Object Sync"| DestBucket
```

### Critical Architectural Rules
1. **Versioning Prerequisite (Hard Requirement)**: Both the source and destination buckets MUST have **`Status: Enabled`** under [S3 Versioning](./s3-versioning.md). If either bucket is `Unversioned` or `Suspended`, S3 rejects `PutBucketReplication` or halts ongoing replication.
2. **Existing Objects vs. Newly Uploaded Objects**:
   - Standard live S3 Replication replicates **only objects uploaded *after* the replication configuration is saved** (and new versions/updates of old keys).
   - To backfill objects that existed *before* enabling replication, enable **S3 Batch Replication** (`s3control create-job` with `S3ReplicateObject`) during setup.
3. **Cross-Account Ownership Override (`AccessControlTranslation` vs. `BucketOwnerEnforced`)**:
   - By default, when Account A replicates an object to Account B (when ACLs are active on Account B's bucket), **Account A still owns the replica** and Account B cannot even read it!
   - **Modern Approach (`BucketOwnerEnforced`)**: Setting `ObjectOwnership = BucketOwnerEnforced` (ACLs disabled) on Account B's destination bucket **automatically transfers ownership** of all incoming replicas to Account B without needing `AccessControlTranslation` or `s3:ObjectOwnerOverrideToBucketOwner`.
   - **Explicit Override (`AccessControlTranslation`)**: When ACLs are enabled (`BucketOwnerPreferred` / `ObjectWriter`), you MUST specify `"Account": "<DEST_ACCOUNT_ID>"` and `"AccessControlTranslation": {"Owner": "Destination"}` in the source rule, AND grant `s3:ObjectOwnerOverrideToBucketOwner` in both the IAM Replication Role and Account B's destination bucket policy (`District M2 B24` / `State M1 S1-24`).
4. **Delete Marker Replication & Permanent Delete Immunity**:
   - **Delete Marker Replication**: In V2 replication rules (rules using `Filter`), `DeleteMarkerReplication` MUST be declared (`Enabled` or `Disabled`). By default in the Console, S3 sets `DeleteMarkerReplication: Disabled` so accidental `aws s3 rm` on the source bucket does **not** hide backups in the destination! (Note: If your rule filters by object `Tag`, AWS prohibits Delete Marker replication and requires `Status: Disabled`.)
   - **Permanent Delete (`DeleteObjectVersion`)**: Even if `DeleteMarkerReplication` is `Enabled`, deleting a specific `VersionId` (`s3:DeleteObjectVersion`) on the source bucket is **NEVER replicated** to the destination bucket! This guarantees ransomware or rogue deletions cannot wipe replicated versions.
5. **Replication Time Control (S3 RTC)**:
   - Standard replication usually completes in seconds to minutes but carries **no SLA**.
   - Enabling **S3 RTC** (`ReplicationTime: {Status: Enabled, Time: {Minutes: 15}}` + paired `Metrics` block) provides an AWS-backed SLA to replicate **99.99% of objects within 15 minutes** (most in seconds) and exposes real-time CloudWatch latency/pending-bytes metrics.
6. **Chained / One-Hop Constraint**: S3 does **not** chain replicas transitively (`Bucket A -> Bucket B -> Bucket C` fails—objects replicated into `Bucket B` have `ReplicationStatus: REPLICA` and do not replicate onward to `Bucket C`). Configure multiple destination rules directly from `Bucket A` instead!

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - Same-account SRR/CRR works inside a single account (`LabRole` / `HengHaTeamRole` if IAM role creation is allowed; recall `State Module 2` prohibits IAM changes, whereas **Replication** creates or reuses a service IAM role!).
  - Cross-account CRR requires **two AWS accounts**: Source Account (`<SRC_ACCOUNT_ID>`, e.g., `us-east-1`) and Backup Destination Account (`<DEST_ACCOUNT_ID>`, e.g., `us-west-2`).
- **Default Region Context**: Source bucket in **`us-east-1`**; destination bucket in `us-west-2` (for CRR) or `us-east-1` (for SRR).
- **Required IAM Permissions**:
  - Setup admin: `s3:PutReplicationConfiguration`, `s3:GetReplicationConfiguration`, `iam:CreateRole`, `iam:PutRolePolicy`, `iam:PassRole`.
  - Destination admin (cross-account): `s3:PutBucketPolicy`, `s3:PutBucketVersioning`, `s3:PutBucketOwnershipControls`.
  - Replication Service Role (assumed by `s3.amazonaws.com`):
    - Source: `s3:GetReplicationConfiguration`, `s3:ListBucket`, `s3:GetObjectVersionForReplication`, `s3:GetObjectVersionAcl`, `s3:GetObjectVersionTagging` (+ `kms:Decrypt` if source uses SSE-KMS).
    - Destination: `s3:ReplicateObject`, `s3:ReplicateDelete`, `s3:ReplicateTags`, `s3:ObjectOwnerOverrideToBucketOwner` (+ `kms:Encrypt` / `kms:GenerateDataKey` if destination uses SSE-KMS).
- **Dependent AWS Resources**: Two S3 buckets with **Bucket Versioning = Enabled** on BOTH.
- **Local Tools**: AWS CLI v2 (`aws --version`).

---

## 4. AWS Console: Complete Implementation

### Part A: Prepare Destination Bucket in Backup Account (`<DEST_ACCOUNT_ID>`, `us-west-2`)
1. Sign in to the **Backup AWS Account (`<DEST_ACCOUNT_ID>`)** -> switch Region to **`US West (Oregon) us-west-2`**.
2. Search **S3** -> click **Create bucket**:
   - **Bucket name**: `backup-replica-<competitor-id>-west2`.
   - **AWS Region**: `us-west-2`.
   - **Object Ownership**: Keep **ACLs disabled (recommended)** (`BucketOwnerEnforced`) *(Why: Automatically gives the backup account full ownership of all incoming replicas! If a compliance spec requires ACLs, choose `ACLs enabled -> Bucket owner preferred` and check Ownership Override in Part C)*.
   - **Block Public Access**: Keep **ALL 4 boxes checked (ON)**.
   - **Bucket Versioning**: Select **Enable** *(Mandatory prerequisite!)*.
   - **Default encryption**: `SSE-S3` (or destination `us-west-2` KMS CMK).
   - Click **Create bucket**.
3. Open `backup-replica-<competitor-id>-west2` -> **Permissions** -> **Bucket policy** -> **Edit**:
   - Paste the cross-account destination bucket policy granting `s3:ReplicateObject`, `s3:ReplicateDelete`, `s3:ReplicateTags` (and `s3:ObjectOwnerOverrideToBucketOwner` if ACLs enabled) **only** to the Source Account's Replication Role ARN (`arn:aws:iam::<SRC_ACCOUNT_ID>:role/s3-crr-replication-role`), plus `s3:GetBucketVersioning` and `s3:PutBucketVersioning` check permissions if needed (see Section 5 JSON) -> **Save changes**.

### Part B: Enable Versioning & Configure Replication Rule on Source Bucket (`<SRC_ACCOUNT_ID>`, `us-east-1`)
1. Sign in to the **Source AWS Account (`<SRC_ACCOUNT_ID>`)** -> switch Region to **`US East (N. Virginia) us-east-1`**.
2. Open your source S3 bucket (`prod-source-<competitor-id>`) -> **Properties** -> verify **Bucket Versioning = Enabled** (enable it if not already enabled).
3. Click the **Management** tab -> scroll to **Replication rules** -> click **Create replication rule**.
4. **Replication rule name**: `CRR-CrossAccount-Backup`.
5. **Status**: Keep **Enabled**.
6. **Source bucket -> Choose a rule scope**:
   - Select **Apply to all objects in the bucket** (or **Limit the scope** using prefix `critical/`).
7. **Destination**:
   - Select **Specify a bucket in another account** *(for CRR Cross-Account)* or **Choose a bucket in this account** *(for same-account CRR/SRR)*.
   - **Account ID**: Enter **`<DEST_ACCOUNT_ID>`**.
   - **Bucket name**: Enter **`backup-replica-<competitor-id>-west2`**.
   - *(If destination uses ACLs)* Check **Change object ownership to destination bucket owner** *(Why: Configures `AccessControlTranslation: Owner=Destination` so source account admins cannot hijack or lock out the backup account!)*.
8. **IAM role**:
   - Select **Create new role** (Console auto-creates `s3crr_role_for_...` with exact trust and source/dest permissions!) OR **Choose from existing IAM roles** (`s3-crr-replication-role`).
9. **Encryption** *(if source objects use SSE-KMS)*:
   - Check **Replicate objects encrypted with AWS Key Management Service (AWS KMS)** -> select the destination `us-west-2` KMS key.
10. **Destination storage class** *(Optional cost saver)*:
    - Check **Change the storage class for the replicated objects** -> select **Standard-IA** (for long-term backup archives).
11. **Additional replication options**:
    - **Replication Time Control (S3 RTC)**: Check ONLY if a strict **15-minute SLA** and CloudWatch replication latency metrics are required (adds `$0.015/GB` fee!).
    - **Replication metrics and notifications**: Check to monitor pending bytes/operations in CloudWatch.
    - **Delete marker replication**: Leave **UNCHECKED** for immutable/cyber-resilient backups (so accidental deletes on source don't hide replicas), or **CHECK** if you want exact mirror sync of soft deletes!
12. Click **Save**.
13. When prompted **"Replicate existing objects?"**:
    - Choose **No, do not replicate existing objects** (standard ongoing replication), OR **Yes, replicate existing objects** to trigger an **S3 Batch Replication** job immediately!

---

## 5. AWS CLI: Complete Implementation

### Set Context Variables (`us-east-1` -> `us-west-2`)
```bash
export SRC_REGION="us-east-1"
export DEST_REGION="us-west-2"
export SRC_ACCOUNT_ID="<SOURCE_ACCOUNT_ID>"
export DEST_ACCOUNT_ID="<DEST_ACCOUNT_ID>"
export SRC_BUCKET="prod-source-<COMPETITOR_ID>"
export DEST_BUCKET="backup-replica-<COMPETITOR_ID>-west2"
export REPL_ROLE_NAME="s3-crr-replication-role"
```

### 1. Create & Enable Versioning on Both Source and Destination Buckets
```bash
# Source bucket (run in Source Account context, us-east-1)
aws s3api create-bucket --bucket "$SRC_BUCKET" --region "$SRC_REGION"
aws s3api put-bucket-versioning --bucket "$SRC_BUCKET" \
  --versioning-configuration Status=Enabled --region "$SRC_REGION"

# Destination bucket (run in Destination Account context, us-west-2!)
# Note: Non-us-east-1 buckets REQUIRE --create-bucket-configuration LocationConstraint!
aws s3api create-bucket --bucket "$DEST_BUCKET" --region "$DEST_REGION" \
  --create-bucket-configuration LocationConstraint="$DEST_REGION"
aws s3api put-bucket-versioning --bucket "$DEST_BUCKET" \
  --versioning-configuration Status=Enabled --region "$DEST_REGION"
aws s3api put-bucket-ownership-controls --bucket "$DEST_BUCKET" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerPreferred"}]}' --region "$DEST_REGION"
```
- **What it does**: Creates both buckets and enables Versioning on both.
- **Note**: Setting `BucketOwnerPreferred` shows explicit `AccessControlTranslation` (`Owner: Destination`) below; if you use `BucketOwnerEnforced`, ownership override happens automatically with zero ACL rules!

### 2. Create the IAM Replication Role in Source Account (`<SRC_ACCOUNT_ID>`)
```bash
cat > repl-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

REPL_ROLE_ARN=$(aws iam create-role \
  --role-name "$REPL_ROLE_NAME" \
  --assume-role-policy-document file://repl-trust.json \
  --query 'Role.Arn' --output text)

cat > repl-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetReplicationConfiguration",
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::${SRC_BUCKET}"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObjectVersionForReplication",
        "s3:GetObjectVersionAcl",
        "s3:GetObjectVersionTagging"
      ],
      "Resource": "arn:aws:s3:::${SRC_BUCKET}/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ReplicateObject",
        "s3:ReplicateDelete",
        "s3:ReplicateTags",
        "s3:ObjectOwnerOverrideToBucketOwner"
      ],
      "Resource": "arn:aws:s3:::${DEST_BUCKET}/*"
    }
  ]
}
EOF

aws iam put-role-policy \
  --role-name "$REPL_ROLE_NAME" \
  --policy-name "S3CrossAccountReplicationPolicy" \
  --policy-document file://repl-policy.json

echo "Captured REPL_ROLE_ARN=$REPL_ROLE_ARN"
```
- **What it does**: Creates the IAM role assumed by S3 (`s3.amazonaws.com`) and grants read permissions on `$SRC_BUCKET` plus write/ownership-override permissions on `$DEST_BUCKET`.
- **Expected output**: `Captured REPL_ROLE_ARN=arn:aws:iam::<SOURCE_ACCOUNT_ID>:role/s3-crr-replication-role` (capture `<REPL_ROLE_ARN>`).

### 3. Apply Destination Bucket Policy in Backup Account (`<DEST_ACCOUNT_ID>`)
```bash
# Run in Destination Account context!
cat > dest-bucket-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSourceReplicationRoleWithOwnerOverride",
      "Effect": "Allow",
      "Principal": { "AWS": "${REPL_ROLE_ARN}" },
      "Action": [
        "s3:ReplicateObject",
        "s3:ReplicateDelete",
        "s3:ReplicateTags",
        "s3:ObjectOwnerOverrideToBucketOwner"
      ],
      "Resource": "arn:aws:s3:::${DEST_BUCKET}/*"
    },
    {
      "Sid": "AllowReplicationVersioningCheck",
      "Effect": "Allow",
      "Principal": { "AWS": "${REPL_ROLE_ARN}" },
      "Action": [
        "s3:GetBucketVersioning",
        "s3:PutBucketVersioning"
      ],
      "Resource": "arn:aws:s3:::${DEST_BUCKET}"
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "$DEST_BUCKET" \
  --policy file://dest-bucket-policy.json \
  --region "$DEST_REGION"
```
- **What it does**: Authorizes `<REPL_ROLE_ARN>` from Account A to push replicas into Account B's bucket and transfer ownership to Account B—while granting **zero `s3:DeleteObjectVersion`** permissions!

### 4. Apply Replication Configuration on Source Bucket (Cross-Account + Ownership Override + Optional RTC)
```bash
cat > replication.json << EOF
{
  "Role": "${REPL_ROLE_ARN}",
  "Rules": [
    {
      "ID": "CRR-CrossAccount-OwnerOverride-RTC",
      "Priority": 1,
      "Status": "Enabled",
      "Filter": {
        "Prefix": ""
      },
      "DeleteMarkerReplication": {
        "Status": "Disabled"
      },
      "Destination": {
        "Bucket": "arn:aws:s3:::${DEST_BUCKET}",
        "Account": "${DEST_ACCOUNT_ID}",
        "StorageClass": "STANDARD_IA",
        "AccessControlTranslation": {
          "Owner": "Destination"
        },
        "ReplicationTime": {
          "Status": "Enabled",
          "Time": { "Minutes": 15 }
        },
        "Metrics": {
          "Status": "Enabled",
          "EventThreshold": { "Minutes": 15 }
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-replication \
  --bucket "$SRC_BUCKET" \
  --replication-configuration file://replication.json \
  --region "$SRC_REGION"
```
- **What it does**: Activates Cross-Account CRR with Destination Ownership Override, `STANDARD_IA` storage class at destination, `DeleteMarkerReplication: Disabled`, and S3 RTC (`15` min SLA + metrics).
- **Parameters explained**:
  - `Priority`: Required when multiple overlapping rules exist (`V2` schema).
  - `DeleteMarkerReplication`: Required when `Filter` is specified; `Disabled` protects backup bucket against accidental `aws s3 rm`.
  - `Account` + `AccessControlTranslation`: Forces replica object ownership to `$DEST_ACCOUNT_ID`.
  - `ReplicationTime` + `Metrics`: Always paired together with `Minutes: 15` for S3 RTC.

### 5. Verify Rule & Test Live Object Replication Status
```bash
# View active replication configuration
aws s3api get-bucket-replication --bucket "$SRC_BUCKET" --region "$SRC_REGION"

# Upload a test object and inspect ReplicationStatus (PENDING -> COMPLETED)
echo "critical backup payload" > backup-test.txt
aws s3 cp backup-test.txt "s3://${SRC_BUCKET}/critical/backup-test.txt" --region "$SRC_REGION"

# Poll source object header until ReplicationStatus == COMPLETED (usually 15-60 seconds)
aws s3api head-object \
  --bucket "$SRC_BUCKET" \
  --key "critical/backup-test.txt" \
  --region "$SRC_REGION" \
  --query '{ReplicationStatus:ReplicationStatus,VersionId:VersionId}'
```
- **Expected output snippet**:
  ```json
  {
      "ReplicationStatus": "COMPLETED",
      "VersionId": "mK8xLp2Qz..."
  }
  ```
  *(On the destination bucket, `head-object` for the same key + `VersionId` returns `"ReplicationStatus": "REPLICA"`!)*

### 6. Disable Rule Temporarily or Delete Replication Configuration
```bash
# Delete replication configuration (stops future replication; keeps existing replicas intact)
aws s3api delete-bucket-replication --bucket "$SRC_BUCKET" --region "$SRC_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

S3 Replication is an **event-driven, serverless AWS-managed replication pipeline**—there are **no servers to Start, Stop, or Reboot**. Operational control occurs through rule statuses and Versioning states:

| State / Action | Trigger | Operational Impact |
|---|---|---|
| **Rule `Enabled`** | `PutBucketReplication` (`Status: "Enabled"`) | Every new `PUT`, `COPY`, `CompleteMultipartUpload`, or Delete Marker (if enabled) enters the async replication queue (`ReplicationStatus: PENDING` -> `COMPLETED` or `FAILED`). |
| **Rule `Disabled`** | Re-put JSON with `Status: "Disabled"` | Pauses replication for new uploads while keeping the rule definition; existing replicas remain in the destination bucket. |
| **Deleted** | `DeleteBucketReplication` | Removes all replication rules from the source bucket. |
| **Broken / Suspended Prerequisite** | Suspending Versioning on either bucket | Halts replication immediately and flips objects to `FAILED`. |
| **Historical Backfill** | S3 Batch Replication job (`s3control create-job`) | Scans existing un-replicated objects (`Status: null` or `FAILED`) and drives them through the replication engine once. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Src["Source S3 Bucket (us-east-1, SSE-KMS SrcCMK)"] -->|"1. Async CRR + RTC"| Dest["Backup Account S3 Bucket (us-west-2, DestCMK)"]
    Src -->|"2. Replication Events"| EB["Amazon EventBridge"]
    EB -->|"s3:Replication:OperationFailed / MissedThreshold"| SNS["Amazon SNS Admin Alert"]
    Dest -->|"3. Lifecycle Rules on Replicas"| Glacier["Destination Glacier / Deep Archive"]
```

### Integration 1: S3 Replication + AWS KMS (`SSE-KMS` Cross-Region & Cross-Account)
- **Source -> Destination**: Source S3 Bucket encrypted with `us-east-1` CMK -> Destination S3 Bucket encrypted with `us-west-2` CMK.
- **Purpose**: Replicate KMS-encrypted sensitive data across Regions (`KMS` keys are strictly **Regional**—a `us-east-1` CMK cannot encrypt objects in `us-west-2`!).
- **Required Configuration**:
  1. Add `"SourceSelectionCriteria": {"SseKmsEncryptedObjects": {"Status": "Enabled"}}` and `"Destination.EncryptionConfiguration": {"ReplicaKmsKeyID": "arn:aws:kms:us-west-2:<DEST_ACCOUNT_ID>:key/<DEST_KEY_ID>"}` to `replication.json`.
  2. Grant the IAM Replication Role `kms:Decrypt` (with `kms:ViaService: s3.us-east-1.amazonaws.com`) on the source CMK policy, and `kms:Encrypt` / `kms:GenerateDataKey` (with `kms:ViaService: s3.us-west-2.amazonaws.com`) on the destination CMK policy!
- **Troubleshooting**: Without `SourceSelectionCriteria`, S3 silently **skips** replicating `SSE-KMS` objects (`ReplicationStatus` stays omitted or fails)!

### Integration 2: S3 Replication + EventBridge + CloudWatch Alarms (Failure & SLA Alerting)
- **Source -> Destination**: S3 Event Notifications (EventBridge enabled) -> EventBridge Rule -> SNS Topic (`Email` / `Slack`).
- **Purpose**: Receive instant notifications on `Object Replication Failed` (`s3:Replication:OperationFailedReplication`) or `Replication Operation Missed Threshold` (`s3:Replication:OperationMissedThreshold` when using S3 RTC).
- **CLI Enablement**:
  ```bash
  aws s3api put-bucket-notification-configuration --bucket "$SRC_BUCKET" \
    --notification-configuration '{"EventBridgeConfiguration":{}}' --region us-east-1
  ```

### Integration 3: S3 Replication + Destination Lifecycle Archiving
- **Source -> Destination**: Hot `S3 Standard` primary bucket in `us-east-1` -> Replicated directly into `STANDARD_IA` (via `Destination.StorageClass`) in Backup Account `us-west-2` -> Destination [S3 Lifecycle](./s3-lifecycle.md) transitions replicas to `GLACIER` after 30 days.
- **Purpose**: Keep primary workloads blazingly fast on `S3 Standard` while storing offsite DR/cyber-recovery replicas at ~80% lower storage cost!

---

## 8. Security and Encryption

- **Encryption in Transit**: All S3 replication traffic travels across internal AWS network links encrypted via **TLS**.
- **Encryption at Rest**:
  - `SSE-S3` (`AES256`) objects replicate automatically and stay encrypted at destination using destination's `SSE-S3` / default encryption.
  - `SSE-KMS` objects require explicit `SourceSelectionCriteria.SseKmsEncryptedObjects.Status = Enabled` + `ReplicaKmsKeyID` + KMS Key Policy grants (`kms:Decrypt` on source CMK, `kms:Encrypt` on destination CMK).
  - `SSE-C` objects are **NOT** supported for S3 Replication (because AWS does not hold the customer-provided key!).
- **Cross-Account Blast-Radius Isolation (`District M2 B24`, `State M1 S1-24`)**:
  - Destination backup bucket policy allows **only** `s3:ReplicateObject`, `s3:ReplicateDelete` (omit `s3:ReplicateDelete` if you also want to block Delete Marker replication at the policy level!), `s3:ReplicateTags`, and `s3:ObjectOwnerOverrideToBucketOwner`.
  - Never grant `s3:DeleteObjectVersion` or `s3:*` to the source account!
  - Combine with **Destination Ownership Override** (`BucketOwnerEnforced` or `AccessControlTranslation: Destination`) and **Block Public Access ON** on both buckets.

### Security Checklist
- **[Mandatory]** Enable **Versioning** on **both** source and destination buckets before applying replication rules.
- **[Mandatory]** Keep **Block Public Access ON** on both source and destination backup buckets.
- **[Recommended]** In Cross-Account DR/Backup (`District M2 B24`, `State M1 S1-24`), enforce **Destination Ownership Override** (`BucketOwnerEnforced` or `AccessControlTranslation: Owner=Destination`), set `DeleteMarkerReplication: Disabled`, and omit `s3:DeleteObjectVersion` from source credentials.
- **[Recommended]** Enable `SourceSelectionCriteria.SseKmsEncryptedObjects` and distinct Regional destination CMKs whenever replicating `SSE-KMS` encrypted objects.
- **[Optional]** Pair destination backup buckets with **S3 Object Lock** (Compliance mode) for immutable regulatory WORM protection.
- **[Competition-Specific]** For `State M1 S1-24` and `District M2 B24`, explicitly highlight **Cross-Region + Cross-Account + Versioning on BOTH buckets + Ownership Override**!

---

## 9. Monitoring

| Telemetry Source | Metric / Event | Meaning & Alarm Threshold |
|---|---|---|
| **CloudWatch (`AWS/S3` Replication)** *(requires Metrics/RTC enabled)* | `OperationsPendingReplication`, `BytesPendingReplication`, `ReplicationLatency` | Tracks queue backlog and seconds behind source. Alarm if `ReplicationLatency > 900` (15 min) or `OperationsFailedReplication > 0`. |
| **CloudWatch (`AWS/S3`)** | `OperationsFailedReplication` | Non-zero value indicates IAM/KMS permission failures, suspended versioning, or destination bucket deletion—page immediately! |
| **Object Metadata (`HeadObject`)** | `ReplicationStatus`: `PENDING`, `COMPLETED`, `FAILED`, `REPLICA` | Per-object ground-truth indicator (`FAILED` means rule/IAM/KMS blocked that specific object). |
| **EventBridge S3 Events** | `s3:Replication:OperationFailedReplication`, `s3:Replication:OperationMissedThreshold`, `s3:Replication:OperationReplicatedAfterThreshold` | Real-time alerting on failures and RTC SLA misses. |

---

## 10. Verification

### 1. Console Checks
1. Source Bucket -> **Management -> Replication rules**: Confirm Rule Status = **Enabled**, Destination Bucket ARN & Account ID match, and IAM role exists.
2. Upload a fresh test file (`verify-crr.txt`) -> inspect its **Properties -> Replication status**: should transition from `PENDING` to **`COMPLETED`**.
3. Switch to Backup Account (`us-west-2`) -> open Destination Bucket -> confirm `verify-crr.txt` appears with **identical `VersionId`**, **Owner = Destination Account**, and **Replication status = `REPLICA`**.

### 2. CLI Verification Commands
```bash
# 1. Confirm Versioning is Enabled on BOTH buckets
aws s3api get-bucket-versioning --bucket "$SRC_BUCKET" --region "$SRC_REGION"
aws s3api get-bucket-versioning --bucket "$DEST_BUCKET" --region "$DEST_REGION"

# 2. Confirm Replication rule is Enabled
aws s3api get-bucket-replication --bucket "$SRC_BUCKET" --region "$SRC_REGION"

# 3. Check per-object replication status on source
aws s3api head-object --bucket "$SRC_BUCKET" --key "critical/backup-test.txt" --region "$SRC_REGION" \
  --query '{ReplicationStatus:ReplicationStatus,VersionId:VersionId}'
```

### 3. Expected Output & Failure Indicators
- **Expected Output**: Source `head-object` shows `"ReplicationStatus": "COMPLETED"`; Destination `head-object` shows `"ReplicationStatus": "REPLICA"` with matching `VersionId` and `ETag`.
- **Failure Indicators**:
  - `ReplicationStatus: "FAILED"` -> Inspect IAM Replication Role, destination bucket policy, or KMS key policy (`kms:Decrypt`/`kms:Encrypt`).
  - `ReplicationStatus` is `null` / omitted -> Object was uploaded *before* replication was enabled (needs S3 Batch Replication), OR rule `Filter` didn't match key prefix, OR object used `SSE-KMS` without `SourceSelectionCriteria` enabled!

---

## 11. Troubleshooting

### Scenario 1: `InvalidRequest` — Versioning Must Be Enabled on Source and Destination
- **Symptom**: `put-bucket-replication` fails with `Versioning must be 'Enabled' on the bucket to apply a replication configuration` (or destination bucket error).
- **Diagnosis**: One or both buckets have Versioning `Unversioned` or `Suspended`.
- **Diagnostic Commands**:
  ```bash
  aws s3api get-bucket-versioning --bucket "$SRC_BUCKET" --region "$SRC_REGION"
  aws s3api get-bucket-versioning --bucket "$DEST_BUCKET" --region "$DEST_REGION"
  ```
- **Root Cause**: S3 Replication strictly requires `"Status": "Enabled"` on both source and destination buckets.
- **Fix**: Run `put-bucket-versioning --versioning-configuration Status=Enabled` on **both** buckets, then retry `put-bucket-replication`.
- **Verification**: Both `get-bucket-versioning` calls return `{"Status": "Enabled"}`.

### Scenario 2: Cross-Account Destination Bucket Cannot Read Replicated Objects (`AccessDenied`)
- **Symptom**: Replicas arrive in Account B's destination bucket, yet IAM users/roles in Account B get `403 AccessDenied` when trying to read them!
- **Diagnosis**: Destination bucket had ACLs enabled (`ObjectWriter` / `BucketOwnerPreferred`) without `AccessControlTranslation: {"Owner": "Destination"}`, so **Source Account A still owns the replicated objects**!
- **Diagnostic Commands**:
  ```bash
  aws s3api get-object-acl --bucket "$DEST_BUCKET" --key "critical/backup-test.txt" --region "$DEST_REGION"
  aws s3api get-bucket-ownership-controls --bucket "$DEST_BUCKET" --region "$DEST_REGION"
  ```
- **Root Cause**: Cross-account writes retain uploader ownership unless Ownership Override is enabled.
- **Fix**: Switch destination bucket to `BucketOwnerEnforced` (`put-bucket-ownership-controls ... ObjectOwnership=BucketOwnerEnforced`) **OR** add `"AccessControlTranslation": {"Owner": "Destination"}` + `s3:ObjectOwnerOverrideToBucketOwner` permissions and re-upload/re-replicate.
- **Verification**: `head-object` / `get-object` from Account B succeeds with `200 OK` and `Owner` matches Account B.

### Scenario 3: `ReplicationStatus` Is `FAILED` for `SSE-KMS` Encrypted Objects
- **Symptom**: Unencrypted/`SSE-S3` files replicate fine, but `SSE-KMS` files show `ReplicationStatus: FAILED` (or stay un-replicated).
- **Diagnosis**: Missing `SourceSelectionCriteria.SseKmsEncryptedObjects`, missing `ReplicaKmsKeyID`, or IAM/KMS policy lacks `kms:Decrypt` / `kms:Encrypt` for the Replication Role.
- **Diagnostic Commands**:
  ```bash
  aws s3api get-bucket-replication --bucket "$SRC_BUCKET" --region "$SRC_REGION"
  aws s3api head-object --bucket "$SRC_BUCKET" --key "<KMS_OBJECT>" --region "$SRC_REGION" --query '{SSE:ServerSideEncryption,KMSKey:SSEKMSKeyId,RepStatus:ReplicationStatus}'
  ```
- **Root Cause**: By default, S3 skips KMS-encrypted objects unless explicitly enabled and granted KMS cryptographic permissions on both regional keys.
- **Fix**: Enable `SseKmsEncryptedObjects: {Status: Enabled}` + `Destination.EncryptionConfiguration.ReplicaKmsKeyID` + grant Replication Role `kms:Decrypt` on source key and `kms:Encrypt`/`kms:GenerateDataKey` on destination key; re-copy failed objects or run Batch Replication.
- **Verification**: Re-uploaded KMS object transitions from `PENDING` -> `COMPLETED`.

### Scenario 4: Pre-Existing Objects Never Replicate After Rule Creation
- **Symptom**: Bucket had 500 existing objects before enabling CRR; new uploads replicate, but none of the 500 old objects appear in the destination bucket.
- **Diagnosis**: S3 live replication only captures *new* write events occurring after rule creation.
- **Diagnostic Commands**:
  ```bash
  aws s3api head-object --bucket "$SRC_BUCKET" --key "<OLD_KEY>" --region "$SRC_REGION" --query 'ReplicationStatus'
  ```
  *(Returns `null`.)*
- **Root Cause**: Standard S3 Replication is not retroactive.
- **Fix**: Create an **S3 Batch Replication** job (via Console **Create batch operations job** prompt or `aws s3control create-job` with `S3ReplicateObject`), or run a one-time `aws s3 sync` for unversioned latest state if acceptable.
- **Verification**: Batch job completes with `0` failed tasks and old objects show `ReplicationStatus: COMPLETED`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Cost Component | Rate (`us-east-1` -> `us-west-2` CRR) | SRR (`us-east-1` -> `us-east-1`) |
|---|---|---|
| **Destination Storage** | Full destination tier rate (e.g., `$0.023/GB` Standard or `$0.0125/GB` Standard-IA) | Same (`$0.023/GB` or `$0.0125/GB`) |
| **Replication PUT Requests** | `$0.005` per `1,000` objects replicated | `$0.005` per `1,000` objects replicated |
| **Inter-Region Data Transfer** | **`$0.02 / GB`** out from `us-east-1` | **`$0.00 / GB`** |
| **S3 RTC (Optional 15-min SLA)** | **`$0.015 / GB`** replicated | **`$0.015 / GB`** replicated |

**Cost Optimization Tips**:
- Use **CRR** only for buckets requiring geographic DR or compliance isolation; use **SRR** when keeping copies in the same Region is sufficient (`$0.00/GB` transfer!).
- Replicate directly to **`STANDARD_IA`** or **`GLACIER_IR`** at the destination (`Destination.StorageClass`) to cut backup storage bills by ~45–80%.
- Do **not** enable S3 RTC unless a hard 15-minute SLA is explicitly required (`$0.015/GB` surcharge!).

### Safe Dependency-Ordered Cleanup
```bash
# 1. Remove replication configuration from Source Bucket first
aws s3api delete-bucket-replication --bucket "$SRC_BUCKET" --region "$SRC_REGION"

# 2. Delete Source IAM Replication Role inline policy & role
aws iam delete-role-policy --role-name "$REPL_ROLE_NAME" --policy-name "S3CrossAccountReplicationPolicy"
aws iam delete-role --role-name "$REPL_ROLE_NAME"

# 3. Remove Destination Bucket Policy (in Destination Account)
aws s3api delete-bucket-policy --bucket "$DEST_BUCKET" --region "$DEST_REGION"

# 4. Purge all versions & delete markers on both buckets before calling delete-bucket (see s3-versioning.md Section 12)
```

---

## 13. Competition Quick Notes

- **IndiaSkills 2025 (`District M2 B24` & `State M1 S1-24`)**:
  - Exam Scenario: *"Cross-account S3 replication `us-east-1` -> resilient backup against account compromise"*.
  - Exact winning architectural answer:
    1. Enable **CRR** to an **isolated backup AWS account** in a **second Region** (`us-west-2`).
    2. Enable **Bucket Versioning on BOTH buckets**.
    3. Enable **Replica Ownership Override** (`BucketOwnerEnforced` or `AccessControlTranslation: Owner=Destination`).
    4. Restrict destination policy to `s3:ReplicateObject` only (**NO `s3:DeleteObjectVersion`** from source!) and set `DeleteMarkerReplication: Disabled`.
- **WorldSkills 2024 (`WSC2024`) Caution**:
  - Do **NOT** create unneeded Cross-Region Replication setups on `WSC2024 Day 1/2` buckets unless specifically asked—it adds extra storage and cross-region transfer fees that degrade your **Cost Ratio `[CR]`**!
- **Common Exam Mistakes**:
  1. Enabling Versioning on source only and forgetting destination (`PutBucketReplication` fails!).
  2. Forgetting `AccessControlTranslation` / `BucketOwnerEnforced` in cross-account replication (destination account gets `AccessDenied` reading replicas!).
  3. Assuming enabling CRR copies old objects automatically (it doesn't—you need **S3 Batch Replication**!).
  4. Expecting `DeleteObjectVersion` to replicate (permanent version deletions NEVER replicate!).

---

## 14. Official References
- [Replicating Objects Across Buckets (`CRR` & `SRR`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [Replication Requirements and Walkthrough — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-walkthrough-properties.html)
- [Changing Replica Ownership (`AccessControlTranslation` & `BucketOwnerEnforced`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-change-owner.html)
- [Replicating Encrypted Objects (`SSE-KMS`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-encrypt-options.html)
- [S3 Replication Time Control (`S3 RTC`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-time-control.html)
- [AWS CLI Reference — `put-bucket-replication`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-replication.html)
