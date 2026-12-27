# Amazon S3 Intelligent-Tiering

## 1. Introduction
**Amazon S3 Intelligent-Tiering** (`StorageClass = INTELLIGENT_TIERING`) is the **only cloud object storage class that automatically optimizes storage costs across access tiers when data access patterns are unknown, unpredictable, or changing**, with **zero retrieval fees**, **zero minimum storage duration charges**, and **no operational overhead**.

By continuously monitoring per-object access timestamps, S3 Intelligent-Tiering automatically shifts objects (`>= 128 KB`) between three synchronous millisecond-latency tiers—and optionally two asynchronous archive tiers—ensuring you never overpay for cold data or get punished by per-GB retrieval fees when an older dataset suddenly becomes hot again.

### Access Tiers at a Glance (`us-east-1`)
| Tier | Activation Condition | Access Latency | Storage Rate (`us-east-1`) | Retrieval Fee |
|---|---|---|---|---|
| **Frequent Access** | Default on upload / auto-promoted on `GET` | Milliseconds | `$0.023 / GB-mo` | **$0.00** |
| **Infrequent Access** | `30` consecutive days with no access | Milliseconds | `$0.0125 / GB-mo` | **$0.00** |
| **Archive Instant Access** | `90` consecutive days with no access | Milliseconds | `$0.004 / GB-mo` | **$0.00** |
| **Archive Access** *(Optional Opt-In)* | `90–730` consecutive days no access | `3–5 hrs` (Standard) / `1–5 min` (Expedited) | `$0.0036 / GB-mo` | **$0.00** *(Standard)* |
| **Deep Archive Access** *(Optional Opt-In)* | `180–730` consecutive days no access | `12 hrs` (Standard) / `48 hrs` (Bulk) | `$0.00099 / GB-mo` | **$0.00** |

### Real-World & Competition Use Cases
- **Data Lakes & ML Feature Stores**: Shared Parquet/CSV datasets where different data science teams query random historical partitions months apart without predictable schedules.
- **User-Generated Content & SaaS Media**: Customer uploads, PDFs, and videos that experience intense traffic right after creation, go quiet for months, and spike unexpectedly when shared again.
- **WSC2024 & IndiaSkills Cost Optimization (`Cost Ratio [CR]`, `District M1 A22`)**: Automating right-sizing across unknown workloads without writing complex custom lifecycle transitions or risking `$0.01–$0.03/GB` Standard-IA/Glacier retrieval bills if judges/load-generators suddenly re-read older objects.

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Limitations |
|---|---|
| **Zero per-GB retrieval fees** across all tiers (except optional Expedited from Archive Access) | Small monthly **monitoring & automation fee** (`$0.0025 per 1,000 objects` for objects `>= 128 KB`) |
| **Zero minimum storage duration** (delete anytime with zero early-deletion charge) | **Objects `< 128 KB` NEVER transition** out of Frequent Access (stay billed at `$0.023/GB-mo`) |
| **Automatic bidirectional promotion**: Any read restores object back to Frequent Access immediately | Optional async Archive/Deep Archive tiers break real-time `GET` until `RestoreObject` completes |
| **99.999999999% (11 nines) durability** across `>= 3` AZs, `99.9%` availability SLA | For 100% predictable "write-once, never-read" backups, direct Lifecycle to Glacier saves the `$0.0025/1,000` fee |

### When to Use vs. When NOT to Use
- **Use S3 Intelligent-Tiering** for medium/large (`>= 128 KB`) datasets whose future read frequency is **unknown, seasonal, or bursty**, and whenever unexpected reads would cause painful Standard-IA (`$0.01/GB`) or Glacier Instant (`$0.03/GB`) retrieval spikes.
- **Do NOT use S3 Intelligent-Tiering** when:
  - Most objects are **smaller than `128 KB`** (they stay permanently in Frequent Access at S3 Standard pricing!).
  - Objects are guaranteed to be **deleted in `< 30 days`** (use [S3 Standard](./s3-standard.md)—they will never reach the 30-day Infrequent threshold).
  - Access pattern is **100% predictable** compliance archival (use [S3 Lifecycle](./s3-lifecycle.md) -> [S3 Glacier / Deep Archive](./s3-glacier-and-deep-archive.md) to avoid the per-object monitoring charge).

---

## 2. Architecture

### Automatic Tier Transitions, `128 KB` Gate & Access-Driven Promotion
```mermaid
flowchart LR
    Upload["PutObject / Transition"] --> SizeCheck{"Object Size >= 128 KB?"}
    SizeCheck -->|"No (< 128 KB)"| SmallStay["Remains in Frequent Access ($0.023/GB, $0 Monitoring Fee)"]
    SizeCheck -->|"Yes (>= 128 KB, $0.0025/1k/mo)"| Freq["Frequent Access Tier (Day 0, ms latency)"]
    Freq -->|"30 Days No Access"| IA["Infrequent Access Tier ($0.0125/GB, ms latency)"]
    IA -->|"90 Days No Access"| AIA["Archive Instant Access ($0.004/GB, ms latency)"]
    AIA -->|"Optional Config: 90-730d"| Arch["Archive Access ($0.0036/GB, Async Restore)"]
    Arch -->|"Optional Config: 180-730d"| Deep["Deep Archive Access ($0.00099/GB, Async Restore)"]
    IA -->|"GET Request (Instant)"| Freq
    AIA -->|"GET Request (Instant)"| Freq
    Arch -.->|"RestoreObject (No Days)"| Freq
    Deep -.->|"RestoreObject (No Days)"| Freq
```

### Critical Architectural Mechanics
1. **The `128 KB` Minimum Eligible Object Size Rule**:
   - S3 Intelligent-Tiering evaluates object byte length at upload/transition.
   - Any object **strictly smaller than `128 KB` (`131,072` bytes)** is stored in the **Frequent Access** tier indefinitely, is **never moved** to Infrequent or Archive tiers, and incurs **$0.00 monitoring fee**.
   - Only objects **`>= 128 KB`** enter the automated access-tracking engine and pay `$0.0025 per 1,000 objects/month`.
2. **Synchronous Access vs. Asynchronous Archive Opt-In**:
   - By default, **Frequent Access -> Infrequent Access (30d) -> Archive Instant Access (90d)** all serve `GET` requests synchronously in **single-digit milliseconds** with zero application code changes!
   - The deeper **`ARCHIVE_ACCESS`** (`90–730d`) and **`DEEP_ARCHIVE_ACCESS`** (`180–730d`) tiers are **disabled by default** and must be explicitly enabled per bucket (or prefix/tag scope) via an **Intelligent-Tiering Archive Configuration** (`put-bucket-intelligent-tiering-configuration`). Once an object enters these optional async tiers, direct `GetObject` returns `HTTP 403 InvalidObjectState` until restored!
3. **Permanent Promotion Upon Restore / Read**:
   - Reading an object in Infrequent Access or Archive Instant Access resets its inactivity clock and promotes it back to **Frequent Access** at `$0.00` retrieval fee.
   - Restoring an object from optional `ARCHIVE_ACCESS` or `DEEP_ARCHIVE_ACCESS` via `RestoreObject` **permanently moves the object back into Frequent Access** (unlike standalone Glacier, which creates a temporary copy for `N` days—so `Days` **must NOT be passed** in `restore-object` for Intelligent-Tiering!).
4. **Access Timer Behavior**: Standard reads (`GetObject`) and S3 Select (`SelectObjectContent`) count as access events and reset the timer; `HeadObject`, `ListObjects`, `GetObjectTagging`, and Lifecycle metadata operations do **not** reset the inactivity timer.

---

## 3. Prerequisites
- **AWS Account & Region**: `us-east-1` (`N. Virginia`) using `LabRole`, `HengHaTeamRole`, or IAM admin role.
- **Required IAM Permissions**:
  - `s3:PutObject`, `s3:GetObject`, `s3:RestoreObject` (if using optional async archive tiers).
  - `s3:PutIntelligentTieringConfiguration`, `s3:GetIntelligentTieringConfiguration`, `s3:ListBucketIntelligentTieringConfigurations`, `s3:DeleteIntelligentTieringConfiguration`.
  - `s3:PutLifecycleConfiguration` (recommended if transitioning existing `STANDARD` objects to `INTELLIGENT_TIERING` immediately at Day 0).
- **Dependent Resources**: General Purpose S3 bucket (`us-east-1`). *(Note: Directory buckets do not support Intelligent-Tiering).*
- **Local Tools**: AWS CLI v2, `dd` or Python (for generating `>= 128 KB` test objects), `jq`.

---

## 4. AWS Console: Complete Implementation

### Part A: Upload Objects Directly into S3 Intelligent-Tiering
1. Open AWS Console -> confirm Region **`us-east-1`** -> search **S3** -> select your bucket (or create a General Purpose bucket with `BucketOwnerEnforced`, BPA ON, Encryption ON, Versioning ON).
2. Click **Objects** tab -> **Upload** -> **Add files** (ensure test payload is `>= 128 KB` to qualify for tiering).
3. Expand **Properties** -> under **Storage class**, select **Intelligent-Tiering** *(Automatic cost savings for data with unknown or changing access patterns)*.
4. Click **Upload**.

### Part B: Automate Day-0 Transition via S3 Lifecycle (Recommended Best Practice!)
Instead of modifying every application SDK `PutObject` call to pass `--storage-class INTELLIGENT_TIERING`, configure an S3 Lifecycle rule so all `>= 128 KB` objects move automatically into Intelligent-Tiering at upload/Day 0:
1. Open your bucket -> click **Management** tab -> **Lifecycle rules** -> **Create lifecycle rule**.
2. **Lifecycle rule name**: `auto-intelligent-tiering-day0`.
3. **Rule scope**: Choose **Apply to all objects in the bucket** (or scope to prefix `datalake/`) and check acknowledgment.
4. **Lifecycle rule actions**: Check **Transition current versions of objects between storage classes** (and optionally **Transition noncurrent versions**).
5. **Transition current versions**:
   - **Storage class transitions**: Select **Intelligent-Tiering**.
   - **Days after object creation**: **`0`**. *(Why `0`: Immediately transitions eligible `>= 128 KB` objects after midnight UTC on day 0 without double-paying S3 Standard for days; objects `< 128 KB` are automatically skipped by S3 Lifecycle's `128 KB` default floor!)*
6. Click **Create rule**.

### Part C: Enable Optional Asynchronous Archive Tiers (`Archive Access` & `Deep Archive Access`)
1. Open your bucket -> click **Properties** tab -> scroll to **Intelligent-Tiering Archive configurations** -> click **Create configuration**.
2. **Configuration name**: `datalake-async-archive`.
3. **Configuration scope**: Choose **Limit the scope** (`Prefix: datalake/`) or **This configuration applies to all objects in the bucket**.
4. **Archive rule actions**:
   - Check **Archive Access tier** -> **Days until transition**: **`90`** (minimum `90`, max `730`).
   - Check **Deep Archive Access tier** -> **Days until transition**: **`180`** (minimum `180`, max `730`).
5. Click **Create**.

---

## 5. AWS CLI: Complete Implementation

### Set Context & Create Bucket
```bash
export AWS_REGION="us-east-1"
export COMP_ID="<YOUR_COMPETITOR_ID>"
export BUCKET_NAME="datalake-int-tier-${COMP_ID}"

aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
aws s3api put-bucket-ownership-controls --bucket "$BUCKET_NAME" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'
aws s3api put-public-access-block --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-versioning --bucket "$BUCKET_NAME" --versioning-configuration Status=Enabled
```

### 1. Upload Objects (`>= 128 KB` vs `< 128 KB`) with `INTELLIGENT_TIERING`
```bash
# Create a 256 KB test file (eligible for automatic tiering!) and a 10 KB tiny file
dd if=/dev/zero of=dataset-256kb.parquet bs=1024 count=256
dd if=/dev/zero of=tiny-10kb.json bs=1024 count=10

aws s3 cp dataset-256kb.parquet "s3://${BUCKET_NAME}/datalake/dataset-256kb.parquet" \
  --storage-class INTELLIGENT_TIERING --region "$AWS_REGION"

aws s3 cp tiny-10kb.json "s3://${BUCKET_NAME}/datalake/tiny-10kb.json" \
  --storage-class INTELLIGENT_TIERING --region "$AWS_REGION"
```
- **What it does**: Uploads both objects under `INTELLIGENT_TIERING`. S3 monitors `dataset-256kb.parquet` (`>= 128 KB`), while `tiny-10kb.json` stays permanently in **Frequent Access** with **$0.00 monitoring charge**.

### 2. Attach Day-0 Lifecycle Rule to Auto-Move Existing/New Uploads
```bash
cat > lifecycle-int.json << 'EOF'
{
  "Rules": [
    {
      "ID": "Day0ToIntelligentTiering",
      "Filter": { "Prefix": "datalake/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 0, "StorageClass": "INTELLIGENT_TIERING" }
      ],
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
EOF
aws s3api put-bucket-lifecycle-configuration \
  --bucket "$BUCKET_NAME" \
  --lifecycle-configuration file://lifecycle-int.json \
  --region "$AWS_REGION"
```

### 3. Enable Optional Asynchronous Archive Access & Deep Archive Access Tiers
```bash
cat > int-archive-config.json << 'EOF'
{
  "Id": "datalake-async-archive",
  "Filter": { "Prefix": "datalake/" },
  "Status": "Enabled",
  "Tierings": [
    { "Days": 90, "AccessTier": "ARCHIVE_ACCESS" },
    { "Days": 180, "AccessTier": "DEEP_ARCHIVE_ACCESS" }
  ]
}
EOF
aws s3api put-bucket-intelligent-tiering-configuration \
  --bucket "$BUCKET_NAME" \
  --id "datalake-async-archive" \
  --intelligent-tiering-configuration file://int-archive-config.json \
  --region "$AWS_REGION"
```
- **Parameters**:
  - `--id`: Configuration identifier (`datalake-async-archive`).
  - `Tierings`: Enables automatic async archiving after `90` (`ARCHIVE_ACCESS`) and `180` (`DEEP_ARCHIVE_ACCESS`) consecutive days of zero reads.
- **Verify configuration**:
  ```bash
  aws s3api get-bucket-intelligent-tiering-configuration --bucket "$BUCKET_NAME" --id "datalake-async-archive"
  ```
- **Expected output**:
  ```json
  {
      "IntelligentTieringConfiguration": {
          "Id": "datalake-async-archive",
          "Filter": {
              "Prefix": "datalake/"
          },
          "Status": "Enabled",
          "Tierings": [
              { "Days": 90, "AccessTier": "ARCHIVE_ACCESS" },
              { "Days": 180, "AccessTier": "DEEP_ARCHIVE_ACCESS" }
          ]
      }
  }
  ```

### 4. Inspect Active Access Tier via `head-object` & Restore Async Archived Object
```bash
# Check exact current Intelligent-Tiering sub-tier (x-amz-archive-status appears once in Archive tiers!)
aws s3api head-object \
  --bucket "$BUCKET_NAME" \
  --key "datalake/dataset-256kb.parquet" \
  --query '{StorageClass:StorageClass,ArchiveStatus:ArchiveStatus,Size:ContentLength}'

# If ArchiveStatus shows ARCHIVE_ACCESS or DEEP_ARCHIVE_ACCESS, restore WITHOUT Days!
aws s3api restore-object \
  --bucket "$BUCKET_NAME" \
  --key "datalake/dataset-256kb.parquet" \
  --restore-request '{}' \
  --region "$AWS_REGION"
```
- **Critical Output / Parameter Explanation**:
  - `ArchiveStatus` is omitted while in Frequent, Infrequent, or Archive Instant Access (all immediately readable!), and equals `"ARCHIVE_ACCESS"` or `"DEEP_ARCHIVE_ACCESS"` when archived asynchronously.
  - Passing `"Days": 7` inside `--restore-request` for an `INTELLIGENT_TIERING` object **fails with `InvalidRequest`**! Omit `Days` (`'{}'`) so S3 moves the object back into the **Frequent Access** tier permanently upon completion.

### 5. Disable Optional Archive Configuration & Cleanup
```bash
# Delete the optional async archive configuration (existing objects remain in bucket)
aws s3api delete-bucket-intelligent-tiering-configuration \
  --bucket "$BUCKET_NAME" \
  --id "datalake-async-archive" \
  --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
S3 Intelligent-Tiering is a **continuously AWS-managed serverless tiering engine**—there is **no Start, Stop, or Reboot** state.

| Operation | Mechanism | Result |
|---|---|---|
| **Enable Tiering** | Upload with `INTELLIGENT_TIERING` or Day-0 Lifecycle transition | Objects `>= 128 KB` begin tracking inactivity timer immediately (`Day 0` -> `Day 30` IA -> `Day 90` Archive Instant). |
| **Enable Async Tiers** | `put-bucket-intelligent-tiering-configuration` (`Status=Enabled`) | Activates 90–730d `ARCHIVE_ACCESS` and 180–730d `DEEP_ARCHIVE_ACCESS` transitions. |
| **Disable / Pause Async Archival** | Set `Status=Disabled` or `delete-bucket-intelligent-tiering-configuration` | Prevents future transitions to async archive tiers; objects already archived require `RestoreObject`. |
| **Exit Intelligent-Tiering** | `aws s3 cp --storage-class STANDARD` or Lifecycle transition to `GLACIER` / `DEEP_ARCHIVE` | Immediate transition with **$0.00 early-deletion penalty** (`0` min duration!). |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Ingest["Glue ETL / Lambda / Kinesis Firehose"] -->|"Write Parquet (>= 128 KB)"| S3Int["S3 Bucket (INTELLIGENT_TIERING)"]
    S3Int -->|"Query via Glue Data Catalog"| Athena["Amazon Athena (Serverless SQL)"]
    Athena -->|"GetObject on Cold Partition"| AutoPromote["Auto-Promote to Frequent Access ($0 Retrieval Fee!)"]
    S3Int -->|"Optional Async Archive (90d+)"| EB["EventBridge / S3 Notification (ObjectRestore:Completed)"]
    EB -->|"Notify Pipeline"| App["Downstream Analytics App"]
```

### Integration 1: Amazon Athena + AWS Glue Data Lake over S3 Intelligent-Tiering
- **Purpose**: Query years of partitioned Parquet tables (`year=2024/month=01/...`) at minimal storage cost without worrying about per-GB retrieval surprises when analysts run ad-hoc historical scans!
- **Prerequisites**: Partitioned Parquet files `>= 128 KB` stored in `INTELLIGENT_TIERING` **WITHOUT** optional async `ARCHIVE_ACCESS` / `DEEP_ARCHIVE_ACCESS` enabled on active query prefixes (because Athena skips or fails on un-restored async archived objects!).
- **IAM & Network**: Athena execution role requires `s3:GetObject`, `s3:ListBucket`, and `glue:GetTable`; traffic uses the free S3 regional backbone.
- **Verification**: Run an Athena `SELECT` query against a 95-day-old partition (sitting in **Archive Instant Access** at `$0.004/GB-mo`). The query completes in seconds with **$0.00 retrieval fee**, and the queried Parquet files automatically promote back to **Frequent Access**!

### Integration 2: S3 Lifecycle + S3 Event Notifications (`ObjectRestore:Completed`) for Async Archive Tiers
- **Purpose**: Automatically trigger downstream processing Lambda/SNS alerts when a `RestoreObject` request finishes pulling data out of optional `ARCHIVE_ACCESS` (`3–5 hrs`) or `DEEP_ARCHIVE_ACCESS` (`12 hrs`).
- **Setup**: Enable Amazon EventBridge notifications on the bucket (`put-bucket-notification-configuration --notification-configuration '{"EventBridgeConfiguration":{}}'`) and match `detail-type = "Object Restore Completed"`.

---

## 8. Security and Encryption
- **Encryption at Rest**: Full compatibility with **`SSE-S3` (`AES256`)** and **`SSE-KMS`** (with **S3 Bucket Keys** enabled). Objects preserve their encryption algorithm and KMS key ID seamlessly as S3 moves them across Frequent, Infrequent, Archive Instant, and Async Archive tiers!
- **Encryption in Transit**: Enforce TLS 1.2+ via `aws:SecureTransport = false -> Deny` Bucket Policy.
- **Public Access & Ownership**: Enforce `BucketOwnerEnforced` and keep **Block Public Access = ON** on internal data lakes.
- **Pitfall with Bucket-Wide Async Archive**: If an application uses public/CloudFront reads (`s3:GetObject`), **never enable optional `ARCHIVE_ACCESS` on live serving prefixes**, or objects untouched for 90 days will suddenly start throwing `403 InvalidObjectState`!

### Security Checklist
- **[Mandatory]** Keep **Block Public Access ON** (`BucketOwnerEnforced`) and enforce **TLS (`aws:SecureTransport`)**.
- **[Mandatory]** Enable default **`SSE-S3`** or **`SSE-KMS` (with S3 Bucket Key)**—encryption remains intact across all tier transitions.
- **[Recommended]** Scope optional async `ARCHIVE_ACCESS` / `DEEP_ARCHIVE_ACCESS` configurations strictly to offline/backup prefixes (`archive/`) rather than live API/Athena prefixes.
- **[Recommended]** Enable **Versioning** paired with `NoncurrentVersionExpiration` in Lifecycle so noncurrent versions don't silently accumulate monitoring fees across millions of old versions.
- **[Optional]** Enable EventBridge / CloudTrail logging for `PutIntelligentTieringConfiguration` and `RestoreObject` actions.
- **[Competition-Specific]** Keep Cost Ratio `[CR]` low in WSC2024/IndiaSkills by checking object counts (`BucketSizeBytes / NumberOfObjects >= 128 KB`) before choosing Intelligent-Tiering vs S3 Standard.

---

## 9. Monitoring
| Telemetry Source | Metric / Field | Meaning |
|---|---|---|
| **Amazon CloudWatch (`AWS/S3`)** | `BucketSizeBytes` filtered by `StorageType` (`IntelligentTieringFAStorage`, `IntelligentTieringIAStorage`, `IntelligentTieringAAStorage`, `IntelligentTieringDAAStorage`, `IntelligentTieringAIAStorage`) | Displays exact GB residing in Frequent (`FA`), Infrequent (`IA`), Archive Instant (`AIA`), Archive (`AA`), and Deep Archive (`DAA`) tiers! |
| **Amazon S3 Storage Lens** | **Intelligent-Tiering breakdown**, `% objects < 128 KB`, **Monitoring fee estimates** | Immediately reveals if small `< 128 KB` files are stuck in Frequent Access or if millions of small versions bloat monitoring charges. |
| **S3 Inventory** | Daily CSV/Parquet report including `StorageClass` and `IntelligentTieringAccessTier` column | Audits exact tier placement (`FREQUENT`, `INFREQUENT`, `ARCHIVE_INSTANT_ACCESS`, `ARCHIVE_ACCESS`, `DEEP_ARCHIVE_ACCESS`) object-by-object. |

---

## 10. Verification

### Console Checks
1. **S3 -> Bucket -> Objects**: Select an object -> confirm **Storage class = `Intelligent-Tiering`** and **Access tier** shows `Frequent access` (or `Infrequent` / `Archive instant` after `30`/`90` days).
2. **S3 -> Bucket -> Properties**: Scroll to **Intelligent-Tiering Archive configurations** -> verify Status = **Enabled** (if async tiers were configured).

### CLI Verification Commands
```bash
# 1. Verify StorageClass on uploaded objects
aws s3api list-objects-v2 --bucket "$BUCKET_NAME" --prefix "datalake/" \
  --query 'Contents[].{Key:Key,Size:Size,Class:StorageClass}'

# 2. Verify Lifecycle Day-0 transition rule & Intelligent-Tiering Archive Config
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET_NAME"
aws s3api list-bucket-intelligent-tiering-configurations --bucket "$BUCKET_NAME"

# 3. Verify synchronous read succeeds immediately in Frequent/IA/AIA tiers
aws s3api get-object --bucket "$BUCKET_NAME" --key "datalake/dataset-256kb.parquet" /tmp/out.parquet
```
- **Expected Output**: `Class` equals `"INTELLIGENT_TIERING"`, and `get-object` downloads `/tmp/out.parquet` in milliseconds.
- **Failure Indicators**: `InvalidObjectState` on `get-object` (object entered optional async `ARCHIVE_ACCESS`/`DEEP_ARCHIVE_ACCESS` and needs `restore-object`); `StorageClass` stays `STANDARD` after 24–48h post-Lifecycle (object is `< 128 KB`!).

---

## 11. Troubleshooting

### Scenario 1: Objects Never Move Out of Frequent Access (`Stay at $0.023/GB-mo`)
- **Symptom**: After `30–90+` days, CloudWatch `IntelligentTieringIAStorage` stays `0` while `IntelligentTieringFAStorage` holds 100% of data.
- **Diagnosis**: Objects are `< 128 KB` OR a scheduled Lambda/health-check/virus-scanner calls `GetObject` more frequently than every `30` days!
- **Diagnostic Command**:
  ```bash
  aws s3api list-objects-v2 --bucket "$BUCKET_NAME" \
    --query '{SmallObjects:length(Contents[?Size<`131072`]),LargeObjects:length(Contents[?Size>=`131072`])}'
  ```
- **Root Cause**: S3 Intelligent-Tiering strictly excludes objects `< 128 KB` from transitioning, and *any* `GetObject` call (even from a backup sync script or crawler!) resets the `30`-day inactivity clock back to `0`.
- **Fix**: Bundle tiny files into larger Parquet/TAR archives (`>= 1 MB`) during ingestion, and verify scheduled scanners use `HeadObject` / S3 Inventory instead of `GetObject`.
- **Verification**: `IntelligentTieringIAStorage` climbs after `30` untouched days.

### Scenario 2: `InvalidRequest` When Calling `restore-object` on Archived Intelligent-Tiering Object
- **Symptom**: Running `aws s3api restore-object --restore-request '{"Days":7}'` fails with `InvalidRequest: Days parameter cannot be specified for INTELLIGENT_TIERING`.
- **Diagnosis**: Used standalone Glacier `restore-object` syntax (`Days`) on an `INTELLIGENT_TIERING` object in `ARCHIVE_ACCESS` or `DEEP_ARCHIVE_ACCESS`.
- **Root Cause**: Intelligent-Tiering restores objects permanently back to the **Frequent Access** tier rather than creating a temporary copy for `N` days.
- **Fix**: Omit `Days`:
  ```bash
  aws s3api restore-object --bucket "$BUCKET_NAME" --key "datalake/dataset-256kb.parquet" --restore-request '{}'
  ```
- **Verification**: Command returns `202 Accepted`; after `3–5 hrs` (`ARCHIVE_ACCESS`), `head-object` no longer shows `ArchiveStatus` and `get-object` succeeds.

### Scenario 3: High Monitoring Fee (`$0.0025 / 1,000 objects`) Due to Small-File Explosion or Versions
- **Symptom**: Monthly bill shows significant `Monitoring & Automation` line items.
- **Diagnosis**: Bucket holds tens of millions of `130 KB–200 KB` objects or unpruned noncurrent versions.
- **Fix**: Compact small files (`128 KB–1 MB`) into larger `10–128 MB` Parquet files, and set `NoncurrentVersionExpiration` via [S3 Lifecycle](./s3-lifecycle.md) (or expire/move known cold archives directly to Glacier).

---

## 12. Cost and Cleanup

### Pricing Breakdown (`us-east-1`)
- **Monitoring & Automation Fee**: **`$0.0025 per 1,000 objects per month`** (charged only on objects `>= 128 KB` in Frequent, Infrequent, and Archive Instant Access tiers; `$0.00` for `< 128 KB` objects).
- **Storage Rates**: Mirrors Standard (`$0.023/GB`), Standard-IA (`$0.0125/GB`), Glacier Instant (`$0.004/GB`), Glacier Flexible (`$0.0036/GB`), and Deep Archive (`$0.00099/GB`) automatically based on current tier.
- **Retrieval Fees**: **`$0.00/GB`** across ALL tiers (except Expedited requests on optional Archive Access!).
- **Cost Optimization Trap**: Never store 50 million `150 KB` log snippets in Intelligent-Tiering without compaction—at `150 KB` each, monitoring costs `$0.0025/1,000`, which adds ~70% overhead relative to storage!

### Safe Cleanup
```bash
aws s3api delete-bucket-intelligent-tiering-configuration \
  --bucket "$BUCKET_NAME" --id "datalake-async-archive" --region "$AWS_REGION" 2>/dev/null || true

python3 - << EOF
import boto3
boto3.resource("s3", region_name="us-east-1").Bucket("${BUCKET_NAME}").object_versions.delete()
EOF
aws s3api delete-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
```

---

## 13. Competition Quick Notes
- **Core Trigger Phrase in Exams**: *"Unknown, unpredictable, or changing access patterns"* + *"no retrieval fees"* -> **S3 Intelligent-Tiering**!
- **Key Numbers to Memorize**:
  - **`128 KB`** = Minimum eligible object size (smaller objects stay in Frequent Access and pay `$0` monitoring fee).
  - **`30 days`** -> Infrequent Access (`$0.0125/GB`, ms access).
  - **`90 days`** -> Archive Instant Access (`$0.004/GB`, ms access!).
  - **`90–730 days`** (opt-in) -> Archive Access (`$0.0036/GB`, async restore).
  - **`180–730 days`** (opt-in) -> Deep Archive Access (`$0.00099/GB`, async restore).
  - **`$0.0025 / 1,000 objects/mo`** monitoring fee; **`$0.00/GB` retrieval fee**; **`0` day** min storage duration!
- **CLI Gotcha**: Remember `restore-object` on Intelligent-Tiering **cannot** include `Days`!

---

## 14. Official References
- [How S3 Intelligent-Tiering Works (Tiers, 128 KB Eligibility, Access Tracking)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)
- [Managing S3 Intelligent-Tiering (`put-bucket-intelligent-tiering-configuration`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering.html)
- [Restoring Archived Objects (`INTELLIGENT_TIERING` vs Glacier)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)
- [AWS CLI Reference — `put-bucket-intelligent-tiering-configuration`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-intelligent-tiering-configuration.html)
- [Amazon S3 Pricing (`us-east-1`)](https://aws.amazon.com/s3/pricing/)
