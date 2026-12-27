# Amazon S3 Glacier Storage Classes and Deep Archive

## 1. Introduction
Amazon S3 provides three archive storage classes designed for **long-term cold data, backups, and regulatory retention** at a fraction of S3 Standard's price while maintaining **99.999999999% (11 nines) of durability** across **at least three Availability Zones**:

1. **Amazon S3 Glacier Instant Retrieval (`GLACIER_IR`)**: Cold archive accessed roughly once per quarter that still requires **millisecond synchronous `GetObject` speed**.
2. **Amazon S3 Glacier Flexible Retrieval (`GLACIER`)**: Formerly *Amazon S3 Glacier*; ideal for backups and disaster recovery where **minutes-to-hours asynchronous restore (`restore-object`)** is acceptable (`1–5 min` Expedited, `3–5 hrs` Standard, `5–12 hrs` Bulk).
3. **Amazon S3 Glacier Deep Archive (`DEEP_ARCHIVE`)**: AWS's lowest-cost cloud storage (`~$0.00099/GB-mo`), built for **7–10+ year compliance archives** rarely or never accessed (`12 hrs` Standard, `48 hrs` Bulk).

### Complete Glacier Archive Comparison (`us-east-1`)
| Feature | Glacier Instant Retrieval (`GLACIER_IR`) | Glacier Flexible Retrieval (`GLACIER`) | Glacier Deep Archive (`DEEP_ARCHIVE`) |
|---|---|---|---|
| **Storage Price (`us-east-1`)** | **`$0.004 / GB-mo`** | **`$0.0036 / GB-mo`** | **`$0.00099 / GB-mo`** (~$1.01/TB-mo) |
| **AZ Redundancy & Durability** | `>= 3` AZs, `11 nines` | `>= 3` AZs, `11 nines` | `>= 3` AZs, `11 nines` |
| **Availability / SLA** | `99.9%` (`99.0%` SLA) | `99.9%` (`99.0%` SLA) | `99.9%` (`99.0%` SLA) |
| **Access Model** | **Synchronous (Milliseconds)** | **Asynchronous (`restore-object`)** | **Asynchronous (`restore-object`)** |
| **Retrieval Tiers & Speed** | Immediate (`ms`) | **Expedited** (`1–5 min`), **Standard** (`3–5 hrs`), **Bulk** (`5–12 hrs`) | **Standard** (`12 hrs`), **Bulk** (`48 hrs`) *(No Expedited!)* |
| **Retrieval Fee (`us-east-1`)** | `$0.03 / GB` | Expedited `$0.03/GB`, Standard `$0.01/GB`, **Bulk `$0.00/GB` (FREE!)** | Standard `$0.02/GB`, Bulk `$0.0025/GB` |
| **Min Storage Duration** | **`90` days** | **`90` days** | **`180` days** |
| **Min Object Size / Metadata** | **`128 KB`** billable floor | No 128 KB floor; **`40 KB`** metadata (`32 KB` Glacier + `8 KB` Std) | No 128 KB floor; **`40 KB`** metadata (`32 KB` Deep + `8 KB` Std) |

### Real-World & Competition Use Cases
- **`IndiaSkills 2025 District M2 B07` & `State M1 S1-07` (`30 -> Glacier, Expire 365`)**: Transitioning aging application logs to **`GLACIER`** after `30` days and expiring them at `365` days to cut monthly storage spend and carbon footprint—explicitly documenting restore SLA (`Expedited`/`Standard`/`Bulk`) and initiating `aws s3api restore-object` when an audit needs old logs.
- **Healthcare Imaging & Media Archives (`GLACIER_IR`)**: X-rays, MRIs, and news broadcast footage accessed 1–2 times a year that doctors or editors must open in **milliseconds** without waiting 3–12 hours.
- **Financial, Legal & HIPAA Retention (`DEEP_ARCHIVE`)**: Immutable WORM/compliance archives held for 7–10 years replacing physical LTO magnetic tape libraries.

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Traps |
|---|---|
| Up to **95% cheaper** than S3 Standard (`$0.00099/GB` vs `$0.023/GB`) | **90-day / 180-day early deletion penalties**: Deleting before min duration charges the full remainder! |
| `GLACIER` **Bulk retrieval (`5–12 hrs`) is `$0.00/GB` free** for large DR restores | Direct `GetObject` on `GLACIER` / `DEEP_ARCHIVE` fails with `403 InvalidObjectState` until restored |
| `GLACIER_IR` delivers **millisecond** access with zero restore workflow | **40 KB metadata trap**: Storing millions of `1 KB` files in `GLACIER`/`DEEP_ARCHIVE` adds `8 KB` S3 Standard + `32 KB` Glacier overhead per file! |

### When to Use vs. When NOT to Use
- **Use `GLACIER_IR`** when data is read ~once/quarter (`>= 90` days retention, `>= 128 KB`) and **must open immediately**.
- **Use `GLACIER`** (`Flexible Retrieval`) when backups/logs are kept `>= 90` days and `3–5 hr` (or emergency `1–5 min`) asynchronous restores are acceptable.
- **Use `DEEP_ARCHIVE`** when data is retained `>= 180` days (years) and `12–48 hr` retrieval SLAs meet compliance/DR objectives.
- **Do NOT use any Glacier class** for short-lived `< 90 day` data (use [S3 Standard](./s3-standard.md) or [Standard-IA](./s3-standard-ia-and-one-zone-ia.md)), unpredictable access patterns (use [S3 Intelligent-Tiering](./s3-intelligent-tiering.md)), or unbundled millions of `< 10 KB` files (tar/zip small files together first!).

---

## 2. Architecture

### Lifecycle Archival & Asynchronous `restore-object` Pipeline
```mermaid
flowchart LR
    Put["PutObject / S3 Lifecycle (30d)"] --> ClassSwitch{"Target Archive Class"}
    ClassSwitch -->|"GLACIER_IR"| Inst["Glacier Instant (ms Sync GET)"]
    ClassSwitch -->|"GLACIER (90d min)"| Flex["Glacier Flexible (Offline Copy)"]
    ClassSwitch -->|"DEEP_ARCHIVE (180d min)"| Deep["Deep Archive (Offline Copy)"]
    Flex -->|"Direct GetObject"| Err403["403 InvalidObjectState"]
    Deep -->|"Direct GetObject"| Err403
    Flex -->|"1. restore-object (Expedited 1-5m / Std 3-5h / Bulk 5-12h)"| TempCopy["2. Temporary S3 Standard Copy (Expires in N Days)"]
    Deep -->|"1. restore-object (Std 12h / Bulk 48h)"| TempCopy
    TempCopy -->|"3. EventBridge ObjectRestore:Completed -> GetObject"| Client["Client / Audit Tool"]
```

### Critical Architectural Mechanics
1. **Temporary Restored Copy Model (`GLACIER` & `DEEP_ARCHIVE`)**:
   - Calling `restore-object` does **not** move the original object out of Glacier. Instead, S3 stages a **temporary copy** (billed at S3 Standard rates for the requested `--days` lifetime) while your original object stays safely archived in Glacier!
   - Once `Days` expires, S3 deletes only the temporary restored copy automatically—the archived object remains in `GLACIER` / `DEEP_ARCHIVE` until deleted or explicitly copied to another storage class (`copy-object --storage-class STANDARD`).
2. **The `40 KB` Per-Object Metadata Overhead**:
   - Unlike `GLACIER_IR` (which has a `128 KB` billable size floor), `GLACIER` and `DEEP_ARCHIVE` add **`40 KB` of metadata** to every object so S3 can still answer `ListObjectsV2` and `HeadObject` instantaneously:
     - **`8 KB`** charged at **S3 Standard** rate (`$0.023/GB-mo`) for user-defined metadata and S3 key indexing.
     - **`32 KB`** charged at **`GLACIER` or `DEEP_ARCHIVE`** rate to identify and locate the archived payload.
   - *Architectural Lesson*: Archive **aggregated TAR/ZIP/Parquet bundles (`>= 10 MB`)** rather than millions of raw `5 KB` log lines!
3. **Glacier Vaults vs. S3 Glacier Storage Classes**:
   - Modern AWS architectures store everything inside standard **Amazon S3 buckets** using `GLACIER_IR`, `GLACIER`, or `DEEP_ARCHIVE` storage classes (managed via S3 APIs, Lifecycle, Versioning, and Replication), rather than legacy standalone **Amazon S3 Glacier Vaults** (`aws glacier` CLI).
4. **Expedited Retrieval Provisioned Capacity**:
   - On-demand Expedited (`1–5 min`) requests are best-effort and can fail with `ServiceUnavailable` during regional demand bursts unless you purchase **S3 Glacier Provisioned Capacity** units (`$100/mo` per unit guaranteeing `150 MB/s` throughput, `3` Expedited requests every 5 minutes).

---

## 3. Prerequisites
- **AWS Account & Region**: `us-east-1` (`N. Virginia`) using `LabRole`, `HengHaTeamRole`, or administrative permissions.
- **Required IAM Permissions**:
  - `s3:PutObject`, `s3:GetObject`, `s3:HeadObject`, **`s3:RestoreObject`**, `s3:PutLifecycleConfiguration`, `s3:GetLifecycleConfiguration`, `s3:CopyObject`.
  - If using `SSE-KMS`: `kms:GenerateDataKey`, `kms:Decrypt` (needed during both archival upload AND `RestoreObject`!).
- **Dependent Resources**: General Purpose S3 bucket (`us-east-1`).
- **Local Tools**: AWS CLI v2, `jq`.

---

## 4. AWS Console: Complete Implementation

### Part A: Configure `State M1 S1-07` Lifecycle (`30 -> Glacier Flexible, Expire 365`)
1. Open AWS Console -> confirm Region **`US East (N. Virginia) us-east-1`** -> search **S3** -> open your target log/archive bucket (e.g., `audit-archive-<competitor-id>`).
2. Click the **Management** tab -> **Lifecycle rules** -> **Create lifecycle rule**.
3. **Lifecycle rule name**: `archive-logs-30d-expire-365d`.
4. **Rule scope**: Limit scope -> Prefix: **`logs/`** (or apply to all objects if dedicated log bucket).
5. **Lifecycle rule actions**:
   - Check **Transition current versions of objects between storage classes**.
   - Check **Expire current versions of objects**.
   - *(If Versioning enabled)*: Check **Permanently delete noncurrent versions of objects** (`90` days) and **Delete expired object delete markers or incomplete multipart uploads** (`7` days).
6. **Transition current versions**:
   - **Storage class**: Select **Glacier Flexible Retrieval** *(or `Glacier Deep Archive` for 180+ day compliance, or `Glacier Instant Retrieval` if millisecond reads are needed!)*.
   - **Days after object creation**: **`30`**.
   - Read and acknowledge the `90-day` minimum duration & `40 KB` metadata notice.
7. **Expire current versions of objects**:
   - **Days after object creation**: **`365`**.
8. Click **Create rule**.

### Part B: Initiate & Download a `Restore` via AWS Console (`District M2 B07` / `State M1 S1-07`)
1. Open the bucket -> **Objects** tab -> click the archived object (its **Storage class** column reads **Glacier Flexible Retrieval** or **Glacier Deep Archive**).
2. Notice the **Download** / **Open** buttons are disabled or fail with `InvalidObjectState`. Click **Object actions -> Initiate restore** (or click the **Initiate restore** button in the banner).
3. **Restore settings**:
   - **Number of days that the restored copy is available**: Enter **`7`** *(keep short to minimize temporary S3 Standard duplicate billing!)*.
   - **Retrieval tier**:
     - For `Glacier Flexible Retrieval`: Choose **Bulk** (`5–12 hours`, `$0.00/GB`), **Standard** (`3–5 hours`), or **Expedited** (`1–5 minutes`, urgent only).
     - For `Glacier Deep Archive`: Choose **Standard** (`12 hours`) or **Bulk** (`48 hours`).
4. Click **Initiate restore**.
5. Once complete (check object **Properties -> Restore status**: `Restoration complete, expires on ...`), click **Download**!

---

## 5. AWS CLI: Complete Implementation

### Set Context & Create Archive Bucket
```bash
export AWS_REGION="us-east-1"
export COMP_ID="<YOUR_COMPETITOR_ID>"
export BUCKET_NAME="audit-archive-${COMP_ID}"

aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
aws s3api put-bucket-ownership-controls --bucket "$BUCKET_NAME" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'
aws s3api put-public-access-block --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-versioning --bucket "$BUCKET_NAME" --versioning-configuration Status=Enabled
```

### 1. Apply `State M1 S1-07` Lifecycle Rule (`30 -> GLACIER`, `Expire 365`)
```bash
cat > lifecycle-glacier.json << 'EOF'
{
  "Rules": [
    {
      "ID": "LogsToGlacier30dExpire365d",
      "Filter": { "Prefix": "logs/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 90 }
    },
    {
      "ID": "ComplianceToDeepArchive180d",
      "Filter": { "Prefix": "compliance/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 1, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 2555 }
    }
  ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
  --bucket "$BUCKET_NAME" \
  --lifecycle-configuration file://lifecycle-glacier.json \
  --region "$AWS_REGION"
```
- **What it does**: Moves `logs/` objects to Glacier Flexible Retrieval (`GLACIER`) at Day `30` and deletes them at Day `365`; moves `compliance/` objects directly into `DEEP_ARCHIVE` at Day `1` and retains them `7 years` (`2555` days).

### 2. Upload Objects Directly to `GLACIER_IR`, `GLACIER`, and `DEEP_ARCHIVE`
```bash
dd if=/dev/zero of=xray-image-256kb.dcm bs=1024 count=256
echo "2025-01-01 audit bundle" > audit-log-bundle.tar.gz

# 1. Glacier Instant Retrieval (ms synchronous read!)
aws s3 cp xray-image-256kb.dcm "s3://${BUCKET_NAME}/imaging/xray-image-256kb.dcm" \
  --storage-class GLACIER_IR --region "$AWS_REGION"

# 2. Glacier Flexible Retrieval (async restore required!)
aws s3 cp audit-log-bundle.tar.gz "s3://${BUCKET_NAME}/logs/audit-log-bundle.tar.gz" \
  --storage-class GLACIER --region "$AWS_REGION"

# 3. Glacier Deep Archive (async restore required!)
aws s3 cp audit-log-bundle.tar.gz "s3://${BUCKET_NAME}/compliance/tax-2025.tar.gz" \
  --storage-class DEEP_ARCHIVE --region "$AWS_REGION"
```

### 3. Complete `restore-object` Workflow (`District M2 B07` / `State M1 S1-07`)
```bash
# Step A: Verify GLACIER_IR reads IMMEDIATELY without restore-object
aws s3 cp "s3://${BUCKET_NAME}/imaging/xray-image-256kb.dcm" ./downloaded-xray.dcm

# Step B: Observe direct GetObject failure on GLACIER object (Expected InvalidObjectState!)
aws s3 cp "s3://${BUCKET_NAME}/logs/audit-log-bundle.tar.gz" ./fail-test.tar.gz || true
# Expected stderr: fatal error: An error occurred (InvalidObjectState) when calling the GetObject operation: Object in storage class GLACIER is not valid for this operation

# Step C: Initiate restore-object (Tier = Expedited | Standard | Bulk)
# Note: Use "Standard" (3-5h) or "Bulk" (5-12h, FREE/GB!) for Glacier Flexible;
# Use "Standard" (12h) or "Bulk" (48h) for Deep Archive (Expedited is NOT valid on Deep Archive!).
aws s3api restore-object \
  --bucket "$BUCKET_NAME" \
  --key "logs/audit-log-bundle.tar.gz" \
  --restore-request '{"Days":7,"GlacierJobParameters":{"Tier":"Bulk"}}' \
  --region "$AWS_REGION"
```
- **What each parameter means**:
  - `--restore-request '{"Days":7,...}'`: Keeps the temporary S3 Standard copy readable for `7` days before auto-expiring.
  - `"Tier":"Bulk"`: `5–12 hours` (`$0.00/GB` retrieval fee in `GLACIER`!). Swap `"Bulk"` for `"Expedited"` (`1–5 min`) or `"Standard"` (`3–5 hrs`).
- **Expected output (`restore-object`)**: Empty HTTP `202 Accepted` (first request) or `200 OK` (if restore is already active; calling `restore-object` again on an already-restored object extends `Days`!).

```bash
# Step D: Poll restore progress via head-object
aws s3api head-object \
  --bucket "$BUCKET_NAME" \
  --key "logs/audit-log-bundle.tar.gz" \
  --query '{StorageClass:StorageClass,RestoreStatus:Restore}' \
  --region "$AWS_REGION"
```
- **Expected outputs during & after restore**:
  - While restoring: `{"StorageClass": "GLACIER", "RestoreStatus": "ongoing-request=\"true\""}`
  - Once complete: `{"StorageClass": "GLACIER", "RestoreStatus": "ongoing-request=\"false\", expiry-date=\"Fri, 03 Jan 2027 00:00:00 GMT\""}`

```bash
# Step E: Download restored object (MUST include --force-glacier-transfer in aws s3 cp!)
aws s3 cp "s3://${BUCKET_NAME}/logs/audit-log-bundle.tar.gz" ./restored-bundle.tar.gz \
  --force-glacier-transfer \
  --region "$AWS_REGION"

# Step F (Optional): Permanently promote restored object back to S3 Standard
aws s3 cp "s3://${BUCKET_NAME}/logs/audit-log-bundle.tar.gz" "s3://${BUCKET_NAME}/logs/audit-log-bundle.tar.gz" \
  --storage-class STANDARD \
  --force-glacier-transfer \
  --metadata-directive COPY \
  --region "$AWS_REGION"
```
- **CRITICAL CLI TIP (`--force-glacier-transfer`)**: Without `--force-glacier-transfer`, high-level `aws s3 cp` or `aws s3 sync` skips `GLACIER` / `DEEP_ARCHIVE` objects with a warning even *after* restoration completes! (`aws s3api get-object` downloads restored objects directly without that flag).

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
S3 Glacier storage classes are **AWS-managed offline/online archive tiers**—there is no Start/Stop/Reboot compute lifecycle, only **Archival, Restore Job Activation, Expiration, and Deletion**.

| State | Operational Behavior |
|---|---|
| **Active (`GLACIER_IR`)** | Always online; milliseconds `GetObject` just like Standard-IA (`90`-day minimum). |
| **Archived (`GLACIER` / `DEEP_ARCHIVE`)** | Payload stored offline; `HeadObject` and `ListObjectsV2` work immediately, while `GetObject` returns `403 InvalidObjectState`. |
| **Restore In-Progress** | `restore-object` queued (`ongoing-request="true"`); cannot cancel an in-flight restore job once accepted. |
| **Temporarily Restored** | `ongoing-request="false"`; readable via `GetObject` for `--days` duration alongside original archived copy. |
| **Expired / Deleted** | Temporary restored copy disappears automatically after `Days`; original object removed via Lifecycle `Expiration` or `DeleteObject` (early deletion penalties apply before `90` / `180` days!). |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    EC2Logs["EC2 / ALB / GuardDuty / CloudTrail"] -->|"Upload Logs (S3 Standard)"| Bucket["S3 Archive Bucket"]
    Bucket -->|"Lifecycle 30d -> GLACIER, 365d -> Expire"| Archive["Glacier Flexible / Deep Archive"]
    Admin["Auditor / Recovery Script"] -->|"1. restore-object (Tier: Bulk/Standard)"| Archive
    Archive -->|"2. ObjectRestore:Completed Event"| EB["Amazon EventBridge"]
    EB -->|"3. Trigger Lambda / Email"| SNS["Amazon SNS / Lambda Downloader"]
```

### Integration 1: EventBridge + SNS/Lambda Automated Restore Notification Pipeline
- **Purpose**: Avoid polling `head-object` for `3–48 hours` when restoring Glacier or Deep Archive backups! Trigger an email or automated ETL/Lambda loader the exact second `RestoreObject` finishes.
- **Prerequisites**: Enable EventBridge notifications on the S3 bucket (`aws s3api put-bucket-notification-configuration --bucket $BUCKET_NAME --notification-configuration '{"EventBridgeConfiguration":{}}'`).
- **IAM & Event Rule**: Create an EventBridge rule matching `source = ["aws.s3"]` and `detail-type = ["Object Restore Completed"]` (and `"Object Restore Expired"`), routing to an **SNS Topic** or **AWS Lambda**.
- **Testing**: Trigger a restore -> once finished, EventBridge delivers JSON containing `detail.bucket.name`, `detail.object.key`, and `detail.restore-expiry-time`.

### Integration 2: GuardDuty / CloudTrail / ALB Access Logs -> S3 Lifecycle Archival (`WSC2024 Day 2`, `District M2 B07`)
- **Purpose**: Store verbose security and access logs cost-effectively (`Cost Ratio [CR]`) by transitioning logs after 30 days to `GLACIER_IR` or `GLACIER` and expiring old compliance artifacts at 365 days.
- **Security**: Keep `SSE-S3` or `SSE-KMS` (with Bucket Key) enabled and `Block all public access = ON`; verify target IAM roles (`guardduty.amazonaws.com`, `delivery.logs.amazonaws.com`, `cloudtrail.amazonaws.com`) retain `s3:PutObject`.

---

## 8. Security and Encryption
- **Encryption at Rest**: All three Glacier classes support **`SSE-S3` (`AES256`)** and **`SSE-KMS`** (with **S3 Bucket Keys** enabled). *Important*: If an object is encrypted with a Customer-Managed KMS Key (`SSE-KMS`), **do NOT disable or schedule deletion of that KMS CMK while objects remain in Glacier/Deep Archive**, or every future `RestoreObject` will fail permanently!
- **WORM Compliance (`S3 Object Lock`)**: Combine `GLACIER` or `DEEP_ARCHIVE` with **S3 Object Lock** (Governance or Compliance mode) to guarantee even the AWS root user cannot delete regulatory records before retention expires (`WSC2024` / compliance best practice).
- **Encryption in Transit**: Enforce `aws:SecureTransport = false -> Deny` on all archive buckets.

### Security Checklist
- **[Mandatory]** Keep **Block Public Access = ON** and **`BucketOwnerEnforced`** enabled on all archive buckets.
- **[Mandatory]** Enable default **`SSE-S3`** or **`SSE-KMS` (+ Bucket Key)** and enforce **TLS in transit (`aws:SecureTransport`)**.
- **[Mandatory]** **Never delete or revoke a KMS CMK** protecting archived Glacier/Deep Archive objects (`RestoreObject` requires active `kms:Decrypt`!).
- **[Recommended]** Restrict `s3:RestoreObject` (especially costly **Expedited** restores!) using IAM conditions or S3 Bucket Policies so unauthorized users cannot rack up `$0.03/GB` Expedited retrieval bills.
- **[Optional]** Enable **S3 Object Lock (`COMPLIANCE` mode)** for immutable regulatory retention (`1–10+` years).
- **[Competition-Specific]** In **`State M1 S1-07`** / **`District M2 B07`**, clearly document **both** the cost savings AND the restore latency (`3–5h` Standard / `5–12h` Bulk / `1–5m` Expedited) + `90`/`180`-day minimum duration trade-offs!

---

## 9. Monitoring
| Signal Source | Metric / Event | Meaning & Action |
|---|---|---|
| **Amazon CloudWatch (`AWS/S3`)** | `BucketSizeBytes` (`GlacierInstantRetrievalStorage`, `GlacierStorage`, `GlacierStagingStorage`, `DeepArchiveStorage`, `DeepArchiveStagingStorage`) | `GlacierStagingStorage` > `0` shows temporary restored S3 Standard copies currently accruing billing until `Days` expires! |
| **AWS Cost Explorer** | `EarlyDelete-Glacier`, `EarlyDelete-GDA`, `Requests-Glacier-Tier1/2/3`, `Retrieval-Glacier` | Detects objects prematurely deleted before `90` / `180` days or costly Expedited bursts. |
| **AWS CloudTrail** | `RestoreObject`, `PutBucketLifecycleConfiguration` | Audits who initiated restores (especially expensive Expedited jobs) and tracks lifecycle modifications. |
| **Amazon EventBridge** | `Object Restore Initiated`, `Object Restore Completed`, `Object Restore Expired` | Real-time tracking without polling `head-object`. |

---

## 10. Verification

### Console Checks
1. **S3 -> Bucket -> Objects**: Confirm **Storage class** shows `Glacier Instant Retrieval`, `Glacier Flexible Retrieval`, or `Glacier Deep Archive`.
2. **Object -> Properties -> Restore status**: Verify restore shows **In progress** -> **Restoration complete** with exact expiry timestamp.
3. **S3 -> Bucket -> Management -> Lifecycle rules**: Verify `30d -> GLACIER` and `365d -> Expire` rules are **Enabled**.

### CLI Verification Commands
```bash
# 1. Confirm StorageClasses across prefixes
aws s3api list-objects-v2 --bucket "$BUCKET_NAME" \
  --query 'Contents[].{Key:Key,Size:Size,Class:StorageClass}' --output table

# 2. Check Restore status on an archived object
aws s3api head-object --bucket "$BUCKET_NAME" --key "logs/audit-log-bundle.tar.gz" \
  --query '{Class:StorageClass,Restore:Restore,SSE:ServerSideEncryption}'

# 3. Verify Lifecycle 30d -> GLACIER & 365d Expiration
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET_NAME"
```
- **Expected Output (`head-object` when restore finishes)**:
  ```json
  {
      "Class": "GLACIER",
      "Restore": "ongoing-request=\"false\", expiry-date=\"Fri, 03 Jan 2027 00:00:00 GMT\"",
      "SSE": "AES256"
  }
  ```
- **Failure Indicators**: `Restore` is `null` (nobody initiated `restore-object`); `aws s3 cp` skips the file without `--force-glacier-transfer`.

---

## 11. Troubleshooting

### Scenario 1: `InvalidObjectState` When Downloading Archived Object
- **Symptom**: `aws s3 cp` or app `GetObject` fails with `An error occurred (InvalidObjectState): Operation is not valid for the object's storage class`.
- **Diagnosis**: Object resides in `GLACIER` or `DEEP_ARCHIVE` and has not been restored yet (or its temporary restored copy expired after `Days`).
- **Diagnostic Command**:
  ```bash
  aws s3api head-object --bucket "$BUCKET_NAME" --key "logs/audit-log-bundle.tar.gz" --query '{Class:StorageClass,Restore:Restore}'
  ```
- **Fix**: Run `aws s3api restore-object` with appropriate `Tier` (`Bulk`/`Standard`/`Expedited` for `GLACIER`; `Standard`/`Bulk` for `DEEP_ARCHIVE`), wait for `ongoing-request="false"`, then download with `--force-glacier-transfer`. *(If real-time ms access is mandatory without restore steps, migrate data to `GLACIER_IR`!)*

### Scenario 2: `InvalidRequest` When Requesting `Expedited` Restore on `DEEP_ARCHIVE`
- **Symptom**: Calling `restore-object` with `"Tier": "Expedited"` fails on an object in `DEEP_ARCHIVE` with `MalformedXML` / `InvalidArgument: Expedited retrieval is not supported for DEEP_ARCHIVE`.
- **Diagnosis**: Attempted `1–5 minute` Expedited tier on `DEEP_ARCHIVE`.
- **Root Cause**: `DEEP_ARCHIVE` supports **only `Standard` (`12 hours`) and `Bulk` (`48 hours`)**! Only `GLACIER` (Flexible Retrieval) and `INTELLIGENT_TIERING` (`ARCHIVE_ACCESS`) support `Expedited`.
- **Fix**: Change `"Tier"` to `"Standard"` (`12h`) or `"Bulk"` (`48h`).

### Scenario 3: `aws s3 cp` Skips Restored Glacier File Silently (`warning: Skipping file ... Object is of storage class GLACIER`)
- **Symptom**: `head-object` confirms `ongoing-request="false"`, yet `aws s3 cp` or `aws s3 sync` refuses to copy or download the object.
- **Diagnosis**: AWS CLI high-level `s3` commands skip Glacier-class objects by default unless explicitly overridden.
- **Root Cause**: Safety safeguard preventing accidental mass downloads of un-restored archives.
- **Fix**: Append **`--force-glacier-transfer`** to `aws s3 cp` / `aws s3 sync` (or use `aws s3api get-object`!).

### Scenario 4: Shocking Early Deletion Charge (`EarlyDelete-Glacier` / `EarlyDelete-GDA`)
- **Symptom**: Deleting a `10 TB` backup bucket 10 days after archiving to `DEEP_ARCHIVE` triggers a full 180-day bill (`170 remaining days * $0.00099/GB`).
- **Diagnosis**: Deleted/expired objects before completing `90` (`GLACIER_IR`/`GLACIER`) or `180` (`DEEP_ARCHIVE`) days.
- **Fix**: Always ensure Lifecycle `Expiration.Days` is strictly **`>= Transition.Days + 90`** (or `+ 180` for Deep Archive), and never put `< 90 day` short-lived objects into Glacier!

---

## 12. Cost and Cleanup

### Cost Optimization & Billing Traps (`us-east-1`)
1. **Small-Object `40 KB` Trap**: Archiving `10 million` tiny `1 KB` files (`10 GB`) in `GLACIER` adds `10M * 8 KB = 80 GB` of S3 Standard overhead (`$1.84/mo`) + `10M * 32 KB = 320 GB` of Glacier overhead (`$1.15/mo`) + `10M` transition PUTs (`$300` one-time lifecycle transition fee at `$0.03/1,000`!)—**always tar/compress tiny logs into large `10–100 MB` archives BEFORE uploading!**
2. **Lifecycle Transition Request Fee**: Transitioning into `GLACIER_IR` (`$0.02/1k`), `GLACIER` (`$0.03/1k`), or `DEEP_ARCHIVE` (`$0.05/1k`) charges per object transitioned—upload large cold archives **directly** with `--storage-class DEEP_ARCHIVE` / `GLACIER` when you already know they are cold!
3. **Temporary Restore Copy Cost**: Setting `--days 30` instead of `--days 2` keeps a temporary S3 Standard copy (`$0.023/GB-mo`) running 15x longer than needed!
4. **FREE Bulk Retrieval**: In `GLACIER` (Flexible Retrieval), choosing **`Bulk` (`5–12h`)** makes per-GB retrieval **`$0.00/GB`**!

### Safe Cleanup
```bash
# Warning: Deleting objects before 90d (GLACIER/GLACIER_IR) or 180d (DEEP_ARCHIVE) incurs pro-rated early deletion charges in live accounts
python3 - << EOF
import boto3
boto3.resource("s3", region_name="us-east-1").Bucket("${BUCKET_NAME}").object_versions.delete()
EOF
aws s3api delete-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
```

---

## 13. Competition Quick Notes
- **Glacier Three-Class Cheat Sheet**:
  - **`GLACIER_IR`**: **Milliseconds** synchronous access, `90d` min, `128 KB` floor, `$0.004/GB`, `$0.03/GB` retrieval.
  - **`GLACIER` (Flexible)**: Async `restore-object`, `90d` min, `40 KB` metadata, `$0.0036/GB` — **Expedited (`1–5m`)**, **Standard (`3–5h`)**, **Bulk (`5–12h`, `$0/GB`!)**.
  - **`DEEP_ARCHIVE`**: Async `restore-object`, **`180d` min**, `40 KB` metadata, **`$0.00099/GB`** — **Standard (`12h`)**, **Bulk (`48h`)** *(NO Expedited!)*.
- **`District M2 B07` & `State M1 S1-07`**:
  - Lifecycle: `30` days -> `GLACIER`, `365` days -> `Expire`.
  - Trade-off: Huge storage savings vs restore latency + retrieval cost; restore using `aws s3api restore-object --bucket ... --key ... --restore-request '{"Days":7,"GlacierJobParameters":{"Tier":"Standard"}}'` and download using `--force-glacier-transfer`!

---

## 14. Official References
- [Amazon S3 Archive Storage Classes (`Glacier Instant`, `Flexible`, `Deep Archive`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-archive)
- [Restoring an Archived Object (`restore-object` & Retrieval Tiers)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)
- [S3 Glacier 40 KB Metadata Overhead & Billing Considerations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)
- [AWS CLI Reference — `restore-object`](https://docs.aws.amazon.com/cli/latest/reference/s3api/restore-object.html)
- [Amazon S3 Pricing (`us-east-1`)](https://aws.amazon.com/s3/pricing/)
