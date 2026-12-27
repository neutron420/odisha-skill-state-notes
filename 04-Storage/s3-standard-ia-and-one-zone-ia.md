# Amazon S3 Standard-IA and S3 One Zone-IA

## 1. Introduction
**Amazon S3 Standard-Infrequent Access (`STANDARD_IA`)** and **Amazon S3 One Zone-Infrequent Access (`ONEZONE_IA`)** are low-cost object storage classes engineered for **long-lived (`>= 30 days`) data that is accessed infrequently** (roughly once every 30–90 days or less) yet still requires **millisecond first-byte access latency** when requested—without asynchronous `restore-object` delays.

Both classes drop monthly storage fees substantially compared to [S3 Standard](./s3-standard.md) (`$0.023/GB-mo`), in exchange for three strict pricing & durability rules: a **30-day minimum storage duration charge**, a **128 KB minimum billable object size**, and a **`$0.01/GB` data retrieval fee**.

### Side-by-Side Comparison (`Standard` vs. `Standard-IA` vs. `One Zone-IA` in `us-east-1`)
| Feature | S3 Standard (`STANDARD`) | S3 Standard-IA (`STANDARD_IA`) | S3 One Zone-IA (`ONEZONE_IA`) |
|---|---|---|---|
| **Storage Rate (`us-east-1`)** | `$0.023 / GB-mo` | **`$0.0125 / GB-mo`** (~46% cheaper) | **`$0.0100 / GB-mo`** (~57% cheaper, 20% < Standard-IA) |
| **AZ Redundancy** | **`>= 3` AZs** | **`>= 3` AZs** | **Single AZ (`1` AZ only)** |
| **Durability** | `99.999999999%` (11 nines) | `99.999999999%` (11 nines) | `99.999999999%` *(inside 1 AZ; **lost if AZ destroyed**)* |
| **Designed Availability** | `99.99%` | **`99.9%`** | **`99.5%`** |
| **Availability SLA** | `99.9%` | `99.0%` | `99.0%` |
| **First-Byte Latency** | Milliseconds | Milliseconds | Milliseconds |
| **Min Storage Duration** | `0` days | **`30` days** (pro-rated penalty if deleted early) | **`30` days** (pro-rated penalty if deleted early) |
| **Min Billable Object Size** | `0` bytes | **`128 KB`** (`< 128 KB` billed as `128 KB`) | **`128 KB`** (`< 128 KB` billed as `128 KB`) |
| **Per-GB Retrieval Fee** | **$0.00** | **`$0.01 / GB`** | **`$0.01 / GB`** |
| **PUT / GET Request Rates** | `$0.005` / `$0.0004` per 1k | `$0.01` / `$0.001` per 1k | `$0.01` / `$0.001` per 1k |

### Real-World & Competition Use Cases
- **`IndiaSkills 2025 State Level Module 2` (`assets/` 30-Day Transition)**: Configuring an S3 Lifecycle rule on `state-static-<competitor-id>` that transitions objects under prefix **`assets/`** to **`STANDARD_IA`** after **`30` days**, optimizing long-term storage cost while maintaining Multi-AZ availability (`>= 3` AZs) and instant HTTP downloads.
- **Enterprise Backups & Disaster Recovery Snapshots (`Standard-IA`)**: Daily/weekly database backups, compliance documents, and VM exports older than 30 days that must survive an entire Availability Zone failure yet open immediately during recovery drills.
- **Reproducible Secondary Data (`One Zone-IA`)**: Image thumbnails regenerated easily from originals, Cross-Region Replication (`CRR`) secondary DR replicas in another Region, and processed ETL artifacts whose raw source persists safely in Multi-AZ S3 Standard.

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Traps |
|---|---|
| Slashes storage cost (`46–57%` lower than S3 Standard) with **millisecond access** | **30-day early deletion trap**: Overwriting/deleting an IA object on Day 5 still bills all 30 days! |
| Zero asynchronous restore queues (`GetObject` works immediately) | **`$0.01/GB` retrieval trap**: Reading hot data frequently in IA quickly costs MORE than S3 Standard |
| `One Zone-IA` provides the lowest instant-access rate (`$0.01/GB-mo`) for reproducible copies | **`One Zone-IA` AZ failure risk**: An entire AZ outage makes objects unavailable (`99.5%`) or permanently lost |

### When to Use vs. When NOT to Use
- **Use `Standard-IA`** for irreplaceable primary datasets (`>= 128 KB`, kept `>= 30 days`) read less than ~once per month.
- **Use `One Zone-IA`** **only** for easily recreated data or secondary CRR replicas where losing a single AZ does not cause unrecoverable data loss.
- **Do NOT use either IA class** for:
  - Short-lived temp/staging objects deleted before `30` days (use [S3 Standard](./s3-standard.md)).
  - Tiny objects `< 128 KB` (IA bills every `2 KB` object as `128 KB`—use S3 Standard!).
  - Unpredictable access workloads where retrieval spikes happen unexpectedly (use [S3 Intelligent-Tiering](./s3-intelligent-tiering.md)).

---

## 2. Architecture

### Multi-AZ (`Standard-IA`) vs. Single-AZ (`One Zone-IA`) Placement & Billing Engine
```mermaid
flowchart TB
    Req["PutObject or Lifecycle Transition (30d)"] --> ClassSel{"Storage Class"}
    ClassSel -->|"STANDARD_IA"| MultiAZ["Erase-Coded Shards Across >= 3 AZs (99.9% Avail)"]
    ClassSel -->|"ONEZONE_IA"| SingleAZ["Redundant Devices Inside 1 Selected AZ Only (99.5% Avail)"]
    MultiAZ --> BillFloor["Billing Engine: Size = max(ObjectBytes, 128 KB), Min Days = 30"]
    SingleAZ --> BillFloor
    BillFloor -->|"GetObject (ms latency)"| ReadMeter["Charge $0.01/GB Retrieval + $0.001/1k GET"]
```

### Critical Architectural Mechanics
1. **30-Day Minimum Storage Duration Pro-Rated Billing**:
   - The 30-day clock begins when the object enters `STANDARD_IA` or `ONEZONE_IA` (via upload or Lifecycle transition).
   - If you delete, overwrite (in a non-versioned bucket), or transition the object to Glacier on Day `10`, S3 immediately charges a **pro-rated early deletion fee for the remaining `20` days** (`20/30` of the monthly GB charge).
   - *Versioning nuance*: In a versioned bucket, "deleting" a current version inserts a Delete Marker—the underlying version stays intact in IA (no early deletion penalty until you permanently purge that `VersionId`!).
2. **`128 KB` Minimum Billable Size & S3 Lifecycle Default Protection**:
   - Every IA object smaller than `128 KB` (`131,072` bytes) is billed as `128 KB` in IA storage (`$0.0125/GB * 128 KB`), **plus** S3 Lifecycle automatically skips transitioning objects `< 128 KB` into `STANDARD_IA` or `ONEZONE_IA` by default unless you explicitly override the rule filter with `<ObjectSizeGreaterThan>0</ObjectSizeGreaterThan>`!
3. **Why `One Zone-IA` Cannot Survive an AZ Disaster**:
   - Unlike `Standard` and `Standard-IA`, `One Zone-IA` stores all erasure-coded shards inside multiple racks within a **single Availability Zone**. While protected against multiple simultaneous drive failures (`11 nines` inside that facility), physical destruction of that AZ (fire, flood, prolonged grid/fiber failure) causes permanent unavailability or data loss.
4. **Minimum Transition Days for Lifecycle Chaining**:
   - When transitioning from `STANDARD` -> `STANDARD_IA` (or `ONEZONE_IA`), AWS requires `Days >= 30`! *(Note: You cannot create a Lifecycle rule moving `STANDARD` -> `STANDARD_IA` at `1` day; AWS enforces at least `30` days before moving to IA—unless moving directly from `STANDARD` to `GLACIER_IR`/`GLACIER` or `INTELLIGENT_TIERING`, or unless transitioning from `STANDARD_IA` -> `GLACIER` after an additional `30` days, i.e., `>= 60` total days!)*

---

## 3. Prerequisites
- **AWS Account & Region**: `us-east-1` (`N. Virginia`) using `LabRole`, `HengHaTeamRole`, or admin IAM permissions.
- **Required IAM Permissions**: `s3:PutObject`, `s3:GetObject`, `s3:CopyObject`, `s3:PutLifecycleConfiguration`, `s3:GetLifecycleConfiguration`, `s3:ListBucket`.
- **Dependent Resources**: General Purpose S3 bucket (`us-east-1`). *(Directory buckets do not support Standard-IA or One Zone-IA).*
- **Local Tools**: AWS CLI v2, `dd` or Python, `jq`.

---

## 4. AWS Console: Complete Implementation

### Part A: Configure `State Module 2` 30-Day `assets/` -> `Standard-IA` Lifecycle Rule
1. Open AWS Console -> confirm Region **`US East (N. Virginia) us-east-1`** -> search **S3** -> open your target bucket (e.g., `state-static-<competitor-id>` or `app-media-<competitor-id>`).
2. Click the **Management** tab -> under **Lifecycle rules**, click **Create lifecycle rule**.
3. **Lifecycle rule name**: `assets-to-standard-ia-30d`.
4. **Choose a rule scope**:
   - Select **Limit the scope of this rule using one or more filters**.
   - **Prefix**: Enter **`assets/`** *(exact prefix with trailing slash so only assets under `assets/` transition!)*.
   - *(Optional production hygiene: under **Object size**, specify Minimum object size `131072` bytes / `128 KB` if you want the rule to explicitly document the `128 KB` boundary, though AWS S3 Lifecycle already skips `< 128 KB` objects by default).*
5. **Lifecycle rule actions**:
   - Check **Transition current versions of objects between storage classes**.
   - *(Best practice if Versioning is enabled)*: Also check **Transition noncurrent versions of objects between storage classes** and **Expire noncurrent versions of objects** (e.g., `90` days) plus **Delete expired object delete markers or incomplete multipart uploads** (`7` days).
6. **Transition current versions of objects between storage classes**:
   - **Choose storage class transitions**: Select **Standard-IA**.
   - **Days after object creation**: Enter **`30`** *(minimum allowed by AWS for `STANDARD -> STANDARD_IA`)*.
   - Review the **Acknowledge** warning about the **30-day minimum storage duration** and **`$0.01/GB` retrieval fee** -> check **I acknowledge**.
7. Click **Create rule**.

### Part B: Upload Directly as `Standard-IA` or `One Zone-IA` (When Already Cold)
1. Open the bucket -> **Objects** tab -> **Upload** -> **Add files** (use payloads `>= 128 KB`!).
2. Expand **Properties -> Storage class**:
   - Choose **Standard-IA** for Multi-AZ resilient backups/assets, OR
   - Choose **One Zone-IA** *only* for reproducible secondary caches/thumbnails (read and acknowledge the single-AZ risk banner).
3. Click **Upload**.

---

## 5. AWS CLI: Complete Implementation

### Set Context & Create Hardened Bucket
```bash
export AWS_REGION="us-east-1"
export COMP_ID="<YOUR_COMPETITOR_ID>"
export BUCKET_NAME="state-static-${COMP_ID}"

aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
aws s3api put-bucket-ownership-controls --bucket "$BUCKET_NAME" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'
aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-versioning --bucket "$BUCKET_NAME" --versioning-configuration Status=Enabled
```

### 1. Apply `State Module 2` Lifecycle Rule (`assets/` -> `STANDARD_IA` at 30 Days)
```bash
cat > lifecycle-ia.json << 'EOF'
{
  "Rules": [
    {
      "ID": "AssetsToStandardIA30Days",
      "Filter": { "Prefix": "assets/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" }
      ]
    },
    {
      "ID": "CleanupIncompleteMultipart",
      "Filter": { "Prefix": "" },
      "Status": "Enabled",
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
  --bucket "$BUCKET_NAME" \
  --lifecycle-configuration file://lifecycle-ia.json \
  --region "$AWS_REGION"
```
- **What it does**: Creates two rules—`AssetsToStandardIA30Days` automatically transitions objects (`>= 128 KB`) under `assets/` from `STANDARD` to `STANDARD_IA` 30 days after creation, and `CleanupIncompleteMultipart` aborts abandoned uploads after 7 days.
- **Verify configuration**:
  ```bash
  aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET_NAME" --region "$AWS_REGION"
  ```
- **Expected output**:
  ```json
  {
      "Rules": [
          {
              "ID": "AssetsToStandardIA30Days",
              "Filter": { "Prefix": "assets/" },
              "Status": "Enabled",
              "Transitions": [
                  { "Days": 30, "StorageClass": "STANDARD_IA" }
              ]
          },
          {
              "ID": "CleanupIncompleteMultipart",
              "Filter": { "Prefix": "" },
              "Status": "Enabled",
              "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
          }
      ]
  }
  ```

### 2. Direct Upload to `STANDARD_IA` and `ONEZONE_IA` (Testing & Verification)
```bash
# Generate 200 KB files (> 128 KB minimum billable threshold!)
dd if=/dev/zero of=archive-bundle.bin bs=1024 count=200
dd if=/dev/zero of=reproducible-thumb.bin bs=1024 count=200

# Upload primary infrequently accessed backup directly to Multi-AZ Standard-IA
aws s3 cp archive-bundle.bin "s3://${BUCKET_NAME}/backups/archive-bundle.bin" \
  --storage-class STANDARD_IA \
  --region "$AWS_REGION"

# Upload reproducible derivative cache directly to Single-AZ One Zone-IA
aws s3 cp reproducible-thumb.bin "s3://${BUCKET_NAME}/cache/reproducible-thumb.bin" \
  --storage-class ONEZONE_IA \
  --region "$AWS_REGION"

# Confirm both StorageClasses via list-objects-v2
aws s3api list-objects-v2 --bucket "$BUCKET_NAME" \
  --query 'Contents[].{Key:Key,Size:Size,Class:StorageClass}'
```
- **Expected output**:
  ```json
  [
      { "Key": "backups/archive-bundle.bin", "Size": 204800, "Class": "STANDARD_IA" },
      { "Key": "cache/reproducible-thumb.bin", "Size": 204800, "Class": "ONEZONE_IA" }
  ]
  ```

### 3. Convert Existing Object Between `STANDARD_IA`, `ONEZONE_IA`, and `STANDARD`
```bash
# Move an object from STANDARD_IA to ONEZONE_IA (only if object age >= 30 days to avoid early deletion fee!)
aws s3 cp "s3://${BUCKET_NAME}/backups/archive-bundle.bin" "s3://${BUCKET_NAME}/backups/archive-bundle.bin" \
  --storage-class ONEZONE_IA \
  --metadata-directive COPY \
  --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
`Standard-IA` and `One Zone-IA` are **continuously managed S3 storage classes** with no Start/Stop/Reboot instance controls.

| Operation | Trigger | Cost & Availability Impact |
|---|---|---|
| **Transition In** | `--storage-class STANDARD_IA`/`ONEZONE_IA` or Lifecycle (`Days >= 30`) | Lifecycle batch transition executes asynchronously within ~24–48 hours after Day `30` (`00:00 UTC`); storage rate drops immediately upon completion. |
| **Modify / Overwrite** | `PutObject` or `CopyObject` | If replaced `< 30` days after entering IA (non-versioned or permanently deleting version), **pro-rated 30-day early deletion penalty applies**! |
| **Temporarily Pause Lifecycle** | `put-bucket-lifecycle-configuration` with `"Status": "Disabled"` | Halts future transitions without affecting objects already stored in IA. |
| **Delete** | `DeleteObject` (non-versioned) or `DeleteObject --version-id` | Safe without penalty once object age in IA is `>= 30` days. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    SrcSite["State Module 2 Bucket (assets/)"] -->|"Day 0-29: S3 Standard (Hot)"| Life["S3 Lifecycle Rule (Days: 30)"]
    Life -->|"Day 30+ (>= 128 KB)"| StdIA["S3 Standard-IA (>= 3 AZs, $0.0125/GB)"]
    StdIA -->|"HTTPS Static Web / CloudFront OAC"| Users["End Users (Instant ms GET)"]
    Primary["Primary Bucket (us-east-1)"] -->|"S3 Cross-Region Replication (CRR)"| DR["DR Bucket (us-west-2): ONEZONE_IA ($0.01/GB)"]
```

### Integration 1: S3 Static Website / CloudFront + `assets/` 30-Day Lifecycle (`State Module 2`)
- **Purpose**: Serve active website assets (`assets/`) in `S3 Standard` during initial launch traffic, then automatically transition aging media (`>= 128 KB`, e.g., high-res banners/PDFs) after 30 days to **`Standard-IA`** to cut storage costs by `46%` while keeping millisecond browser download speed.
- **Configuration**: Keep `index.html`, `error.html`, and tiny `< 128 KB` CSS/JS files unaffected (Lifecycle skips `< 128 KB` automatically!), while large assets under `assets/` transition seamlessly to `STANDARD_IA`.
- **CloudFront Shielding Bonus**: When fronted by CloudFront, Edge caching absorbs `90%+` of repeat `GET` requests, slashing IA `$0.01/GB` retrieval charges!

### Integration 2: S3 Cross-Region Replication (`CRR`) into `ONEZONE_IA` (`District M2 B24`, `State M1 S1-24`)
- **Purpose**: Store a secondary DR copy in a distant Region (`us-west-2`) at minimal instant-access cost (`$0.01/GB-mo`). Because the primary copy remains safely in Multi-AZ `us-east-1` (`Standard`/`Standard-IA`), using `One Zone-IA` on the DR replica saves 20% over `Standard-IA` with zero real durability risk (losing 1 AZ in DR still leaves primary `us-east-1` intact!).
- **Setup**: In your [S3 Replication](./s3-replication.md) rule destination configuration, set `StorageClass: "ONEZONE_IA"`.

---

## 8. Security and Encryption
- **Encryption at Rest**: Both `Standard-IA` and `One Zone-IA` fully support **`SSE-S3` (`AES256`)** and **`SSE-KMS`** (with **S3 Bucket Keys** enabled). Encryption keys persist identically across Lifecycle transitions from `STANDARD` -> `STANDARD_IA`.
- **Encryption in Transit**: Enforce TLS 1.2+ (`aws:SecureTransport: false -> Deny` Bucket Policy).
- **Public Access Controls**:
  - Private backups in `Standard-IA` / `One Zone-IA`: Keep **Block all public access = ON** and **`BucketOwnerEnforced`**.
  - Public static websites (`State Module 2`): Keep ACL blocks `true` (`BlockPublicAcls=true`, `IgnorePublicAcls=true`) and allow `s3:GetObject` only via Bucket Policy (or keep all 4 BPA flags `true` if fronted by CloudFront OAC!).

### Security Checklist
- **[Mandatory]** Maintain **`BucketOwnerEnforced`** and default **`SSE-S3`** or **`SSE-KMS` (+ Bucket Key)** across all IA buckets.
- **[Mandatory]** Enforce TLS (`aws:SecureTransport = false -> Deny`) for data in transit (note: `State Module 2` public HTTP static website endpoint serves `http://` intentionally—do NOT attach a TLS-deny policy to an HTTP-only S3 website endpoint or browsers get `403`!).
- **[Recommended]** **Never** store sole primary/irreplaceable production backups in **`One Zone-IA`**—always require **`Standard-IA`** (`>= 3` AZs) for primary data!
- **[Recommended]** Enable **S3 Versioning** paired with `NoncurrentVersionExpiration` so overwritten objects don't trigger accidental early deletion charges or accumulate forever.
- **[Optional]** Enable S3 Server Access Logging to monitor retrieval surges (`$0.01/GB` anomaly detection).
- **[Competition-Specific]** In **State Module 2**, verify Lifecycle prefix is literally **`assets/`** (not `/assets/` with a leading slash!), transition days = **`30`**, storage class = **`STANDARD_IA`**, and tags = `env=state-level`, `owner=<competitor-id>`.

---

## 9. Monitoring
| Metric / Signal | Source | What to Watch |
|---|---|---|
| `BucketSizeBytes` (`StandardIAStorage`, `OneZoneIAStorage`) | `AWS/S3` (CloudWatch) | Confirms Lifecycle successfully moved eligible `assets/` objects after Day 30. |
| `StorageLens` -> **Average Object Size & % `< 128 KB`** | Amazon S3 Storage Lens | Flags buckets where `< 128 KB` objects were forced into IA (paying `128 KB` floor penalty). |
| **AWS Cost Explorer (`UsageType: Retrieval-SIA` / `EarlyDelete-SIA`)** | AWS Billing / Cost Explorer | `EarlyDelete-SIA` > `$0` means objects are being overwritten/deleted before `30` days; high `Retrieval-SIA` means hot data was prematurely moved to IA! |

---

## 10. Verification

### Console Checks
1. **S3 -> Bucket -> Management -> Lifecycle rules**: Verify `assets-to-standard-ia-30d` shows **Status = Enabled**, **Scope = Prefix `assets/`**, **Current version actions = Transition to Standard-IA after `30` days**.
2. **S3 -> Bucket -> Objects**: Click a direct-uploaded test object -> verify **Storage class = `Standard-IA`** (or `One Zone-IA`).

### CLI Verification Commands
```bash
# 1. Verify Lifecycle Rule Prefix, Days, and Target StorageClass cleanly
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET_NAME" \
  --query 'Rules[?ID==`AssetsToStandardIA30Days`].[Status,Filter.Prefix,Transitions[0].Days,Transitions[0].StorageClass]' \
  --output table

# 2. Verify direct-uploaded IA object StorageClass & immediate ms read
aws s3api head-object --bucket "$BUCKET_NAME" --key "backups/archive-bundle.bin" \
  --query '{StorageClass:StorageClass,Size:ContentLength,SSE:ServerSideEncryption}'
```
- **Expected Output (`get-bucket-lifecycle-configuration`)**:
  ```text
  ------------------------------------------------------------
  |            GetBucketLifecycleConfiguration               |
  +----------+----------+-----+------------------------------+
  |  Enabled |  assets/ |  30 |  STANDARD_IA                 |
  +----------+----------+-----+------------------------------+
  ```
- **Failure Indicators**: Prefix shows `"/assets/"` (leading slash mismatch—S3 keys do NOT start with `/`, so the rule will NEVER match!), or `Days` is `< 30`.

---

## 11. Troubleshooting

### Scenario 1: `InvalidArgument` When Creating Lifecycle Rule (`Days` < 30 for `STANDARD_IA`)
- **Symptom**: `aws s3api put-bucket-lifecycle-configuration` fails with `An error occurred (InvalidArgument): 'Days' in Transition action must be >= 30 for storageClass 'STANDARD_IA'`.
- **Diagnosis**: Attempted to transition objects from `STANDARD` to `STANDARD_IA` or `ONEZONE_IA` earlier than `30` days after creation.
- **Root Cause**: AWS enforces a strict minimum object age of **30 days** before Lifecycle can transition objects from Standard into Infrequent Access.
- **Fix**: Set `"Days": 30` (or higher). If instant optimization is needed from Day 0, transition to `INTELLIGENT_TIERING` (`Days: 0`) instead!

### Scenario 2: Objects Under `assets/` Still Show `STANDARD` After Day 30
- **Symptom**: 35 days have passed since upload, yet `assets/styles.css` (`12 KB`) and `assets/icon.png` (`45 KB`) remain in `STANDARD`.
- **Diagnosis**: Either the objects are **smaller than `128 KB`** (skipped automatically by S3 Lifecycle's `128 KB` default rule!), OR the Lifecycle prefix was typed as **`/assets/`** (with a leading slash) instead of **`assets/`**.
- **Diagnostic Command**:
  ```bash
  aws s3api list-objects-v2 --bucket "$BUCKET_NAME" --prefix "assets/" \
    --query 'Contents[].{Key:Key,Size:Size,Class:StorageClass}'
  aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET_NAME"
  ```
- **Root Cause**: S3 object keys never begin with a leading `/` (so `/assets/` matches zero objects), and AWS S3 Lifecycle intentionally excludes `< 128 KB` objects from transitioning to `STANDARD_IA` because they would cost **more** under the `128 KB` billing floor!
- **Fix**: Ensure Lifecycle Prefix is **`assets/`** (no leading `/`), and intentionally leave `< 128 KB` web assets in `STANDARD` (only override with `ObjectSizeGreaterThan: 0` if a specific compliance rule forces it).

### Scenario 3: Surprise Monthly Charges (`EarlyDelete-SIA` or High Retrieval Costs)
- **Symptom**: Cost Explorer shows unexpected S3 charges under `EarlyDelete-SIA` or `Retrieval-SIA`.
- **Diagnosis**: Ephemeral logs/builds (`< 30 days`) were uploaded with `--storage-class STANDARD_IA`, OR an automated nightly job reads every IA object (`GetObject`) instead of `HeadObject`.
- **Fix**: Upload `< 30 day` objects to `STANDARD`; switch frequent-read datasets back to `STANDARD` or `INTELLIGENT_TIERING`; use `HeadObject`/`S3 Inventory` instead of `GetObject` for audits.

---

## 12. Cost and Cleanup

### Pricing Summary (`us-east-1`)
- **Storage**: `Standard-IA` = **`$0.0125 / GB-mo`**; `One Zone-IA` = **`$0.0100 / GB-mo`**.
- **Retrieval Fee**: **`$0.01 / GB`** for both classes.
- **Billing Traps**:
  1. `EarlyDelete-SIA` / `EarlyDelete-OZIA`: Any object deleted/overwritten before **`30` days** pays the remainder of 30 days.
  2. `128 KB` floor: 1 million `10 KB` files (`10 GB` actual) bill as `128 GB` (`12.8x` cost!) in IA!
  3. Frequent reads: Reading an IA object `>= 2` times per month (`$0.0125 + 2 * $0.01 = $0.0325/GB`) costs **more** than `S3 Standard` (`$0.023/GB`)!

### Safe Cleanup
```bash
# Warning: Deleting IA objects < 30 days old in your own account triggers pro-rated early-delete billing (negligible for tiny lab files)
python3 - << EOF
import boto3
boto3.resource("s3", region_name="us-east-1").Bucket("${BUCKET_NAME}").object_versions.delete()
EOF
aws s3api delete-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
```

---

## 13. Competition Quick Notes
- **`State Module 2` Mandatory Lifecycle Config**:
  - Prefix = **`assets/`** (NO leading `/`), Transition = **`STANDARD_IA`** after **`30` days**.
- **Key Numbers to Memorize**:
  - **`30` days** minimum storage duration charge + **`30` days** minimum Lifecycle transition delay from Standard.
  - **`128 KB`** minimum billable object size (and default Lifecycle exclusion threshold).
  - **`$0.01 / GB`** retrieval fee on BOTH `Standard-IA` and `One Zone-IA`.
  - **Durability / Availability**: `Standard-IA` = `>= 3` AZs, `99.9%` availability (`$0.0125/GB`); `One Zone-IA` = **`1` AZ** (**lost if AZ fails!**), `99.5%` availability (`$0.01/GB`).
- **Exam Decision Rule**: If asked for cheapest millisecond-access storage for **reproducible** thumbnails/CRR copies -> **`One Zone-IA`**; for **irreplaceable** primary infrequent data -> **`Standard-IA`**!

---

## 14. Official References
- [Amazon S3 Storage Classes (`Standard-IA` & `One Zone-IA`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Transitioning Objects Using Amazon S3 Lifecycle (Minimum `30` Days & `128 KB` Default Filter)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)
- [Amazon S3 Availability SLA](https://aws.amazon.com/s3/sla/)
- [AWS CLI Reference — `put-bucket-lifecycle-configuration`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-lifecycle-configuration.html)
- [Amazon S3 Pricing (`us-east-1`)](https://aws.amazon.com/s3/pricing/)
