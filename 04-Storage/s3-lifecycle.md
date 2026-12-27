# Amazon S3 Lifecycle

## 1. Introduction

**Amazon S3 Lifecycle** is an automated policy engine built into Amazon S3 that transitions objects across storage classes and permanently expires obsolete objects, old noncurrent versions, orphaned Delete Markers, and incomplete multipart upload fragments on a defined schedule. Lifecycle rules let teams lower storage costs and meet data retention/sustainability compliance without writing custom cron jobs or Lambda cleanup scripts.

### Core Action Categories
1. **Transition Actions**: Automatically shift objects down the S3 storage tier hierarchy as access frequency decays (`STANDARD` -> `STANDARD_IA` -> `GLACIER_IR` -> `GLACIER` -> `DEEP_ARCHIVE` or `INTELLIGENT_TIERING`).
2. **Expiration & Hygiene Actions**:
   - **Current Version Expiration** (`Expiration.Days` / `Date`): Soft-deletes (inserts Delete Marker if [Versioning](./s3-versioning.md) is enabled) or permanently deletes (if unversioned) active objects after retention expires.
   - **Noncurrent Version Transitions & Expiration** (`NoncurrentDays` + optional `NewerNoncurrentVersions`): Transitions or permanently purges superseded object versions.
   - **`AbortIncompleteMultipartUpload`** (`DaysAfterInitiation`): Reclaims stalled multipart upload fragments that otherwise silently consume full `STANDARD` storage indefinitely.
   - **`ExpiredObjectDeleteMarker`**: Removes zero-byte orphaned Delete Markers once no historical versions remain beneath them.

### Real-World & Competition Examples
- **IndiaSkills 2025 — State Level Module 2**: Mandatory Lifecycle rule on `state-static-<competitor-id>` transitioning objects under prefix **`assets/`** to **`STANDARD_IA`** after **`30` days** (`0.00` compromise—checked directly by jury!).
- **IndiaSkills 2025 — State Level Module 1 (`S1-07`) & District Module 2 (`B07`)**: Transition audit/application logs after **`30` days** to **S3 Glacier Flexible Retrieval (`GLACIER`)** and expire at **`365` days**, documenting restore SLAs and retrieval tiers (`Expedited`, `Standard`, `Bulk`).
- **WorldSkills 2024 TP53 — Day 1 (`Criterion A1` = `0.50` marks) & Day 2 (`Criterion F2` = `2.00` marks!)**: Automated CIS marking scheme checks `Is lifecycle configuration enabled on S3 bucket`—worth **2.50 combined marks** across Day 1 and Day 2 (2.00 Sustainability marks on Day 2 alone!).

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Operational Trade-Offs |
|---|---|
| Zero compute/maintenance cost to enforce retention & tiering | Runs asynchronously (~24h UTC midnight batch cycle)—not instantaneous |
| Protects against runaway versioning & aborted multipart bills | Moving objects out of `STANDARD_IA`/`GLACIER` early triggers early-deletion penalties |
| Supports Prefix, Object Tag, and Object Size filters (`>= 128 KB`) | Transition requests incur per-1,000-object transition fees (`$0.01–$0.03` per 1,000) |
| Earns direct automated marks in State Module 2 and WSC2024 Day 1/2 | `GLACIER` / `DEEP_ARCHIVE` objects require async `RestoreObject` before reading |

### When to Use vs. When NOT to Use
- **Use S3 Lifecycle** whenever access patterns follow predictable age curves (hot 0–30 days -> infrequent 30–90 days -> archive 90–365 days -> delete), on every versioned bucket (`NoncurrentVersionExpiration`), and on **every bucket accepting multipart uploads** (`AbortIncompleteMultipartUpload`).
- **Do NOT use Lifecycle to force `< 128 KB` objects into `STANDARD_IA` or `ONEZONE_IA`**, because those classes bill a **128 KB minimum per object** (S3 Lifecycle automatically skips transitioning `< 128 KB` objects to IA/Intelligent-Tiering unless overridden by explicit size filters). Use `S3 Standard` or `S3 Glacier Instant Retrieval` / `Express` patterns carefully, or batch tiny logs into larger Parquet/Gzip bundles before transitioning.

---

## 2. Architecture

### Evaluation Pipeline, Current vs. Noncurrent Clocks, and Waterfall Rules
```mermaid
flowchart TD
    Rule["S3 Lifecycle Configuration (Up to 1,000 Rules per Bucket)"] --> Filter["Scope Filter (Prefix / Object Tags / ObjectSizeGreaterThan)"]
    Filter --> CurrentBranch["Current Object Versions (Clock Starts at Creation Date)"]
    Filter --> NoncurrentBranch["Noncurrent Versions (Clock Starts When Superseded)"]
    Filter --> HygieneBranch["Bucket Hygiene Rules (Empty Prefix '')"]

    CurrentBranch -->|"Day 30 (Size >= 128 KB)"| IA["S3 Standard-IA (Min 30d)"]
    IA -->|"Day 60/90+ or Day 30 Direct"| Glacier["S3 Glacier Flexible Retrieval (Min 90d)"]
    Glacier -->|"Day 365 (Must Exceed Last Transition)"| ExpCur["Expire Current Object (Delete Marker if Versioned)"]

    NoncurrentBranch -->|"NoncurrentDays = 30"| NcIA["Transition Noncurrent to Standard-IA / Glacier"]
    NcIA -->|"NoncurrentDays = 90 (Keep NewerNoncurrentVersions = 3)"| NcPurge["Permanent Noncurrent Version Purge"]

    HygieneBranch -->|"DaysAfterInitiation = 7"| AbortMPU["AbortIncompleteMultipartUpload (Delete Stalled Parts)"]
    HygieneBranch -->|"0 Noncurrent Versions Left"| CleanDM["ExpiredObjectDeleteMarker: true (Purge Orphaned Markers)"]
```

### Critical Internal Mechanics
1. **Asynchronous Daily Midnight UTC Evaluation**: S3 evaluates Lifecycle eligibility once daily after `00:00 UTC`. Eligible objects are rounded up to the next midnight UTC; actual transitions/expirations complete asynchronously (often 24–48 hours after rule creation). You are billed at the **new** storage class rate once midnight UTC passes after the eligible day, even if physical movement finishes hours later.
2. **Waterfall Storage Class Ordering**: Transitions must strictly flow downward in temperature:
   - `STANDARD` -> `STANDARD_IA` / `ONEZONE_IA` / `INTELLIGENT_TIERING` / `GLACIER_IR` -> `GLACIER` -> `DEEP_ARCHIVE`.
   - You **cannot** transition from `GLACIER` back up to `STANDARD_IA` via Lifecycle.
   - Moving `STANDARD` -> `STANDARD_IA` requires **`Days >= 30`**. Moving `STANDARD_IA` -> `GLACIER` or `DEEP_ARCHIVE` requires at least `30` days in `STANDARD_IA` (so `60+` days total if chained after `STANDARD_IA` at day 30, OR `30` days directly from `STANDARD` -> `GLACIER` as in `State M1 S1-07`).
   - **Rule Validation**: `Expiration.Days` MUST be strictly greater (`>`) than the highest `Transition.Days` in that same rule!
3. **128 KB Default Size Guard**: By default, S3 Lifecycle **does not transition objects smaller than 128 KB** to `STANDARD_IA`, `ONEZONE_IA`, or `INTELLIGENT_TIERING` to protect customers from paying 128 KB minimum-charge inflation on millions of tiny 1 KB files.
4. **Separate Rule Requirement for `ExpiredObjectDeleteMarker`**: AWS rejects a JSON rule that puts `ExpiredObjectDeleteMarker: true` inside the same `Expiration` block alongside `Days`/`Date`, or pairs `ExpiredObjectDeleteMarker` with object Tag filters. Put `ExpiredObjectDeleteMarker` in its own clean rule with `"Filter": {"Prefix": ""}`!

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - `us-east-1` (`N. Virginia`) using `LabRole` (IndiaSkills State Module 2) or `HengHaTeamRole` (WSC2024 Day 1/2).
  - Observe State Module 2 constraint: **No IAM edits beyond `LabRole`**.
- **Required IAM Permissions**:
  - `s3:PutLifecycleConfiguration`
  - `s3:GetLifecycleConfiguration`
- **Dependent Resources**:
  - Existing S3 bucket (e.g., `state-static-<competitor-id>` or WSC2024 asset/log bucket).
  - [S3 Versioning](./s3-versioning.md) must be `Enabled` (or `Suspended`) for `NoncurrentVersion*` and `ExpiredObjectDeleteMarker` actions to take meaningful effect.
- **Local CLI Tools**: AWS CLI v2 (`aws --version`).

---

## 4. AWS Console: Complete Implementation

### Part A: Create State Module 2 Rule (`assets/` -> `STANDARD_IA` after 30 Days)
1. Open the AWS Management Console -> confirm Region **`US East (N. Virginia) us-east-1`**.
2. Search **S3** -> click your target bucket (`state-static-<competitor-id>`).
3. Click the **Management** tab -> under **Lifecycle rules**, click **Create lifecycle rule**.
4. **Lifecycle rule name**: Enter `AssetsToStandardIA30Days`.
5. **Choose a rule scope**:
   - Select **Limit the scope of this rule using one or more filters**.
   - **Prefix**: Enter **`assets/`** *(Why: Targets only objects inside the `assets/` folder per State Module 2, leaving root `index.html` and `error.html` in fast `S3 Standard`!)*.
   - *(Optional production hygiene)*: Leave Object tags empty unless filtering by tag; note that `AbortIncompleteMultipartUpload` and `ExpiredObjectDeleteMarker` should go in a bucket-wide rule.
6. **Lifecycle rule actions**:
   - Check **Transition current versions of objects between storage classes**.
   - *(Best practice on versioned buckets)*: Also check **Expire noncurrent versions of objects** (separate or combined if needed—note: keep State Module 2 rule crystal clear on `assets/`!).
7. **Transition current versions of objects between storage classes**:
   - **Choose storage class transitions**: Select **Standard-IA**.
   - **Days after object creation**: Enter **`30`**.
   - Acknowledge the AWS warning about small object sizes (`128 KB` minimum billable size) and 30-day minimum storage duration.
8. **Review Transition and expiration actions** timeline at the bottom -> click **Create rule**.

### Part B: Create State M1 `S1-07` & Bucket Hygiene Rules (`30->Glacier->365`, Noncurrent, Multipart Abort)
1. Repeat **Create lifecycle rule**:
   - **Name**: `Logs30dGlacier365dExpire`
   - **Scope**: Prefix `logs/` (or **Apply to all objects in the bucket** if dedicated log bucket).
   - **Actions**:
     - Check **Transition current versions of objects between storage classes**: **Glacier Flexible Retrieval (formerly Glacier)** at **`30`** days.
     - Check **Expire current versions of objects**: **`365`** days after object creation *(Why: Matches `State M1 S1-07` exact specification `30->Glacier->365 expire`!)*.
   - Check the Glacier transition acknowledgment box -> **Create rule**.
2. Create a third bucket-wide hygiene rule (`GlobalMultipartAndVersionCleanup`):
   - **Scope**: **Apply to all objects in the bucket** (check acknowledgment).
   - **Actions**:
     - Check **Permanently delete noncurrent versions of objects**: `90` days after becoming noncurrent; **Number of newer versions to retain**: `3`.
     - Check **Delete expired object delete markers or incomplete multipart uploads**: Check **Delete incomplete multipart uploads** (`7` days). *(Note: Console lets you add Delete expired object delete markers automatically unless Expiration days is set in the same rule; if grayed out, create a tiny separate rule solely for **Delete expired object delete markers**!)*
   - Click **Create rule**.

---

## 5. AWS CLI: Complete Implementation

### Set Region & Bucket Context
```bash
export AWS_REGION="us-east-1"
export BUCKET_NAME="state-static-<COMPETITOR_ID>"
```

### 1. Apply State Module 2 Rule + Full Hygiene Lifecycle (`lifecycle.json`)
```bash
cat > lifecycle.json << 'EOF'
{
  "Rules": [
    {
      "ID": "AssetsToStandardIA30Days",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "assets/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        }
      ]
    },
    {
      "ID": "CleanupNoncurrentAndMultipart",
      "Status": "Enabled",
      "Filter": {
        "Prefix": ""
      },
      "NoncurrentVersionTransitions": [
        {
          "NoncurrentDays": 30,
          "StorageClass": "STANDARD_IA"
        }
      ],
      "NoncurrentVersionExpiration": {
        "NoncurrentDays": 90,
        "NewerNoncurrentVersions": 3
      },
      "AbortIncompleteMultipartUpload": {
        "DaysAfterInitiation": 7
      }
    },
    {
      "ID": "CleanupExpiredDeleteMarkers",
      "Status": "Enabled",
      "Filter": {
        "Prefix": ""
      },
      "Expiration": {
        "ExpiredObjectDeleteMarker": true
      }
    }
  ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
  --bucket "$BUCKET_NAME" \
  --lifecycle-configuration file://lifecycle.json \
  --region "$AWS_REGION"
```
- **What it does**: Atomically configures 3 rules:
  1. `AssetsToStandardIA30Days`: Transitions `assets/*` current objects to `STANDARD_IA` at 30 days (`State Module 2` exact requirement).
  2. `CleanupNoncurrentAndMultipart`: Moves noncurrent versions to `STANDARD_IA` at 30 days, expires noncurrent versions after 90 days while retaining 3 newest noncurrent backups, and aborts stalled multipart uploads after 7 days.
  3. `CleanupExpiredDeleteMarkers`: Removes orphaned Delete Markers in its own dedicated rule (required by S3 API schema!).
- **Parameters**:
  - `--bucket`: Target bucket name.
  - `--lifecycle-configuration`: Local JSON file URI (`file://lifecycle.json`). Replaces ALL existing lifecycle rules on the bucket!

### 2. Apply `State M1 S1-07` / `WSC2024` Log Archive Rule (`30->Glacier->365 Expire`)
```bash
export LOG_BUCKET="<YOUR_LOG_OR_ARCHIVE_BUCKET>"

cat > archive-lifecycle.json << 'EOF'
{
  "Rules": [
    {
      "ID": "ArchiveLogs30dGlacier365dExpire",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "logs/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    },
    {
      "ID": "AbortStalledMultipart7d",
      "Status": "Enabled",
      "Filter": {
        "Prefix": ""
      },
      "AbortIncompleteMultipartUpload": {
        "DaysAfterInitiation": 7
      }
    }
  ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
  --bucket "$LOG_BUCKET" \
  --lifecycle-configuration file://archive-lifecycle.json \
  --region "$AWS_REGION"
```
- **StorageClass API Enum Values** (Memorize exact CLI spelling!):
  - `STANDARD_IA` (Standard-Infrequent Access)
  - `ONEZONE_IA` (One Zone-IA)
  - `INTELLIGENT_TIERING`
  - `GLACIER_IR` (Glacier Instant Retrieval)
  - `GLACIER` (Glacier Flexible Retrieval)
  - `DEEP_ARCHIVE` (Glacier Deep Archive)

### 3. Inspect & Verify Applied Lifecycle Rules
```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket "$BUCKET_NAME" \
  --region "$AWS_REGION"
```
- **What it does**: Retrieves the full active Lifecycle configuration JSON from S3.
- **Expected output snippet**:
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
          }
      ]
  }
  ```

### 4. Disable a Single Rule Temporarily vs. Delete Entire Lifecycle Configuration
- **Temporarily Disable**: Edit `"Status": "Disabled"` in `lifecycle.json` and re-run `put-bucket-lifecycle-configuration` (S3 keeps the rule definition stored without running it).
- **Delete All Rules**:
  ```bash
  aws s3api delete-bucket-lifecycle \
    --bucket "$BUCKET_NAME" \
    --region "$AWS_REGION"
  ```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

S3 Lifecycle is a **serverless AWS-managed batch evaluation engine**—there is **no Compute server to Start, Stop, or Reboot**. Lifecycle operates exclusively via rule state and configuration updates:

| Operation / State | Trigger | Operational Effect |
|---|---|---|
| **Created & `Enabled`** | `PutBucketLifecycleConfiguration` (`Status: "Enabled"`) | S3 queues rule evaluation for the next daily `00:00 UTC` sweep; eligible objects transition/expire within 24–48 hours. |
| **Modified (`Updated`)** | `PutBucketLifecycleConfiguration` (Overwrites full rule array) | **WARNING**: `PutBucketLifecycleConfiguration` replaces ALL rules on the bucket—always read existing rules via `get-bucket-lifecycle-configuration` before appending new ones! |
| **Temporarily Disabled** | Re-put JSON with `Status: "Disabled"` | Pauses future transitions/expirations for that rule while preserving the rule metadata; objects already transitioned remain in their current storage class. |
| **Deleted** | `DeleteBucketLifecycle` | Removes all Lifecycle rules from the bucket immediately. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    ALB["ALB / CloudFront / VPC Flow Logs"] -->|"Write Logs Under logs/"| S3Logs["S3 Archive Bucket (Lifecycle: 30d GLACIER, 365d Expire)"]
    S3Logs -->|"Restore Request (Expedited / Standard / Bulk)"| AppAudit["Security / Audit Reader"]
    Mobile["Mobile Client Multipart Presigned Upload"] -->|"Partial Stalled Upload Parts"| S3Assets["S3 App Bucket (AbortIncompleteMultipartUpload: 7d)"]
    S3Logs -->|"s3:LifecycleExpiration / Transition Events"| EB["Amazon EventBridge"] --> SNS["Amazon SNS Notification"]
```

### Integration 1: ALB Access Logs / VPC Flow Logs + S3 Lifecycle (`WSC2024 Day 2` & `State M1 S1-07`)
- **Source -> Destination**: Application Load Balancer Access Logs / VPC Flow Logs -> Dedicated S3 Logs Bucket (`SSE-S3`, Lifecycle `30d -> GLACIER -> 365d Expire`).
- **Purpose**: Satisfy `WSC2024 Day 2` (`ALB Access Logs` + `VPC Flow Logs` + `S3 Lifecycle 2.00 marks`) without accumulating unbounded S3 Standard storage charges over long retention windows (`State M1 S1-07`, `District M2 B07`).
- **Prerequisites**: Bucket policy allowing `delivery.logs.amazonaws.com` (VPC Flow Logs) or Elastic Load Balancing regional account ID `127311923021` (`us-east-1` ALB logs) `s3:PutObject`.
- **Restore Workflow (`District M2 B07` / `State M1 S1-07`)**: Because `GLACIER` objects are offline, reading an archived log requires issuing `RestoreObject`:
  ```bash
  aws s3api restore-object \
    --bucket "$LOG_BUCKET" \
    --key "logs/2025/audit.log.gz" \
    --restore-request '{"Days":7,"GlacierJobParameters":{"Tier":"Standard"}}' \
    --region us-east-1
  ```
  - **Retrieval Tiers**: `Expedited` (`1–5 min`, costly), `Standard` (`3–5 hours`, default balanced), `Bulk` (`5–12 hours`, lowest cost).

### Integration 2: S3 Multipart Presigned Uploads + `AbortIncompleteMultipartUpload` (`District M2 B20`, `State M1 S1-20`)
- **Source -> Destination**: Mobile/Web Client uploading 5 GB files via presigned multipart URLs -> S3 Bucket.
- **Purpose**: When clients close browsers or lose mobile signal mid-upload, uploaded 5 MB–100 MB parts linger invisibly in S3 (hidden from `aws s3 ls`!) while billing full `S3 Standard` GB/month.
- **CLI Verification of Hidden Stalled Parts**:
  ```bash
  aws s3api list-multipart-uploads --bucket "$BUCKET_NAME" --region us-east-1
  ```
- **Fix**: Adding `"AbortIncompleteMultipartUpload": {"DaysAfterInitiation": 7}` automatically aborts abandoned uploads and deletes unmerged parts at zero extra cost.

### Integration 3: S3 Lifecycle Events -> Amazon EventBridge -> SNS
- **Source -> Destination**: S3 Lifecycle Engine -> Amazon EventBridge (enable S3 EventBridge delivery on bucket Properties) -> Amazon SNS email/chat alert.
- **Purpose**: Emit automated alerts (`Object Restore Initiated`, `Object Restore Completed`, `Lifecycle Expiration`) when compliance logs transition or are restored by investigators.

---

## 8. Security and Encryption

- **Encryption Compatibility Across Transitions**:
  - Objects encrypted with **`SSE-S3` (`AES256`)** or **`SSE-KMS`** retain their exact server-side encryption when S3 Lifecycle transitions them to `STANDARD_IA`, `GLACIER`, or `DEEP_ARCHIVE`—**zero decryption or unencrypted staging occurs**.
  - **Critical KMS Trap**: If objects in `GLACIER` are encrypted with an `SSE-KMS` CMK, the caller running `RestoreObject` (and subsequent `GetObject`) still requires `kms:Decrypt` permission on that CMK! Never delete or revoke a CMK used by archived Glacier objects.
  - **`SSE-C` Restriction**: S3 Lifecycle transitions and S3 Inventory **cannot** transition objects encrypted with `SSE-C` (because AWS does not store the customer's key) unless transitioning in ways allowed—actually `SSE-C` objects remain un-re-encrypted and must not lose client keys.
- **Encryption in Transit**: Enforce TLS (`aws:SecureTransport: false -> Deny`) in the [Bucket Policy](./s3-bucket-policies.md) so `RestoreObject` and `PutLifecycleConfiguration` calls always execute over HTTPS.
- **IAM Least Privilege on Lifecycle (`PutLifecycleConfiguration`)**:
  - **High-Risk Permission**: `s3:PutLifecycleConfiguration` is an indirect **mass-deletion weapon**! Any compromised principal with `s3:PutLifecycleConfiguration` can inject `"Expiration": {"Days": 1}` across `"Prefix": ""` and wipe an entire bucket within 24–48 hours!
  - Always restrict `s3:PutLifecycleConfiguration` strictly to infrastructure deployment roles (`LabRole` / `HengHaTeamRole` / Terraform admin), **never** to EC2/ECS/Lambda application runtime roles (`game-ec2-role`, `game-lambda-role`).
- **Public Access Prevention**: Lifecycle policies do not grant public access, and Block Public Access should remain `ON` on all internal log/archive buckets.

### Security Checklist
- **[Mandatory]** Restrict `s3:PutLifecycleConfiguration` strictly to admin/infrastructure roles—**never** grant it to application runtime roles (`game-lambda-role`, `game-ec2-role`).
- **[Mandatory]** Enforce `AbortIncompleteMultipartUpload` (`DaysAfterInitiation: 7`) on every bucket accepting uploads to eliminate hidden orphaned upload parts.
- **[Recommended]** Retain KMS CMKs indefinitely (`aws:kms` key policy + disable delete) whenever objects under that key have transitioned to `GLACIER` / `DEEP_ARCHIVE`.
- **[Recommended]** Enable **S3 Object Lock** (Compliance/Governance mode) on immutable audit buckets so even a malicious Lifecycle `Expiration` rule cannot purge records before the retention date!
- **[Optional]** Stream S3 Lifecycle transition/expiration audit events to CloudWatch/SNS via EventBridge for regulatory log retention proof.
- **[Competition-Specific]** Verify `assets/` -> `STANDARD_IA` (`30` days) on `state-static-<competitor-id>` (`State Module 2`), `30->GLACIER->365 expire` (`State M1 S1-07`), and **any valid Lifecycle rule enabled** on `WSC2024 Day 1 (A1)` & `Day 2 (F2)` buckets (**2.00 marks** on Day 2!).

---

## 9. Monitoring

| Telemetry Source | Metric / Field / Tool | What It Monitors & Alert Trigger |
|---|---|---|
| **Amazon S3 Storage Lens** | `IncompleteMultipartUploadBytes`, `% Storage by Storage Class` (`Standard` vs `StandardIA` vs `Glacier`) | Immediately confirms whether Lifecycle transitions actually shifted GB out of `S3 Standard` and flags orphaned multipart uploads. |
| **CloudWatch Metrics (`AWS/S3`)** | `BucketSizeBytes` (Dimensions: `StorageType=StandardStorage`, `StandardIAStorage`, `GlacierStorage`) | Visualizes storage migration across tiers over days 0–365 on a CloudWatch Dashboard. |
| **AWS CloudTrail (Management)** | `PutBucketLifecycle`, `DeleteBucketLifecycle` | Triggers immediate SNS security alert if someone modifies expiration days or deletes Lifecycle rules. |
| **Amazon EventBridge (S3 Events)** | `Object Restore Initiated`, `Object Restore Completed`, `Lifecycle Expiration` | Tracks asynchronous Glacier restores (`Standard` 3–5h) and confirms automated cleanups. |

---

## 10. Verification

### 1. Console Checks
1. Open **Amazon S3 -> `<BUCKET_NAME>` -> Management -> Lifecycle rules**.
2. Confirm:
   - Rule **Status** = **`Enabled`** (NOT `Disabled`!).
   - **Scope** displays `Prefix: assets/` (State Module 2) or `Prefix: logs/` / `Whole bucket`.
   - **Current version actions** displays exact transition/expiration days (`Day 30 -> Standard-IA`, or `Day 30 -> Glacier`, `Day 365 -> Expire`).

### 2. CLI Verification Commands
```bash
# 1. Verify exact active JSON rules, prefixes, statuses, and days
aws s3api get-bucket-lifecycle-configuration \
  --bucket "$BUCKET_NAME" \
  --region us-east-1 \
  --query 'Rules[].{ID:ID,Status:Status,Filter:Filter,Transitions:Transitions,Expiration:Expiration,NoncurrentExp:NoncurrentVersionExpiration,AbortMPU:AbortIncompleteMultipartUpload}'

# 2. Check if any stalled multipart uploads currently exist
aws s3api list-multipart-uploads --bucket "$BUCKET_NAME" --region us-east-1
```

### 3. Expected Output & Failure Indicators
- **Expected Output**: Every rule lists `"Status": "Enabled"`, exact `"Prefix": "assets/"` (State Module 2), `"Days": 30`, `"StorageClass": "STANDARD_IA"`.
- **Failure Indicators**:
  - `An error occurred (NoSuchLifecycleConfiguration)` -> Zero lifecycle rules exist (loses **2.00 marks** in WSC2024 Day 2 `F2` and fails State Module 2!).
  - Rule has `"Prefix": "/assets/"` (leading slash!) -> **WRONG!** S3 object keys do NOT start with `/` (`assets/style.css`, NOT `/assets/style.css`)—leading slash matches zero objects!

---

## 11. Troubleshooting

### Scenario 1: `InvalidRequest` — `Expiration.Days` Must Be Greater Than `Transition.Days`
- **Symptom**: `put-bucket-lifecycle-configuration` fails with `An error occurred (InvalidRequest) when calling the PutBucketLifecycleConfiguration operation: 'Days' in Expiration must be greater than 'Days' in Transition`.
- **Diagnosis**: Attempting to expire current objects at day `30` while transitioning them at day `30` (or day `90` > day `60`).
- **Diagnostic Commands**:
  ```bash
  jq '.Rules[] | {ID, Transitions, Expiration}' lifecycle.json
  ```
- **Root Cause**: S3 enforces strict chronological ordering: `Transition Days < Expiration Days`.
- **Fix**: Ensure Expiration is strictly greater (e.g., `Transition Days: 30` -> `Expiration Days: 365` per `State M1 S1-07`).
- **Verification**: Re-run `put-bucket-lifecycle-configuration` and confirm exit code `0`.

### Scenario 2: `InvalidArgument` — Cannot Combine `ExpiredObjectDeleteMarker` with `Days`/`Tag` Filters
- **Symptom**: `put-bucket-lifecycle-configuration` fails with `ExpiredObjectDeleteMarker cannot be specified with Days, Date or Tag Filters`.
- **Diagnosis**: `ExpiredObjectDeleteMarker: true` was placed in the same rule containing `Expiration.Days` or `Filter.Tag`.
- **Diagnostic Commands**:
  ```bash
  jq '.Rules[] | select(.Expiration.ExpiredObjectDeleteMarker == true)' lifecycle.json
  ```
- **Root Cause**: S3 schema forbids combining `ExpiredObjectDeleteMarker` with timed current-version expiration or object tags inside one rule object.
- **Fix**: Isolate `ExpiredObjectDeleteMarker: true` into its own standalone rule with `"Filter": {"Prefix": ""}` (as shown in Section 5).
- **Verification**: `aws s3api get-bucket-lifecycle-configuration` displays the clean separate rule.

### Scenario 3: Objects in `assets/` Still Show `S3 Standard` After 31 Days
- **Symptom**: Objects under `assets/` are 35 days old yet `head-object` still shows `StorageClass` omitted (`STANDARD`).
- **Diagnosis**: Either the objects are **smaller than 128 KB**, OR the Lifecycle filter had a leading slash (`"/assets/"`), OR the `00:00 UTC` + 24–48h processing window hasn't completed yet.
- **Diagnostic Commands**:
  ```bash
  aws s3api list-objects-v2 --bucket "$BUCKET_NAME" --prefix "assets/" --region us-east-1 \
    --query 'Contents[].{Key:Key,Size:Size,StorageClass:StorageClass,LastModified:LastModified}'
  aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET_NAME" --region us-east-1
  ```
- **Root Cause**: By default, S3 Lifecycle **skips objects `< 128 KB`** (`131,072` bytes) for `STANDARD_IA`/`ONEZONE_IA`/`INTELLIGENT_TIERING` because those storage classes enforce a 128 KB minimum billable size! Or a leading `/` prevented prefix matching.
- **Fix**: Fix prefix to `"assets/"` (no leading slash). For `< 128 KB` assets where you strictly want IA transitions anyway (rare), add `"ObjectSizeGreaterThan": 0` in the `Filter.And` block, though keeping `< 128 KB` files in `STANDARD` is usually cheaper!
- **Verification**: Objects `>= 128 KB` show `"StorageClass": "STANDARD_IA"` after the next UTC lifecycle sweep.

### Scenario 4: `InvalidObjectState` When Downloading Archived `GLACIER` Object
- **Symptom**: `aws s3 cp s3://<LOG_BUCKET>/logs/old.gz .` fails with `An error occurred (InvalidObjectState): Operation is not valid for the object's storage class`.
- **Diagnosis**: The Lifecycle rule already moved the object into `GLACIER` (or `DEEP_ARCHIVE`), which is offline tape/cold storage.
- **Diagnostic Commands**:
  ```bash
  aws s3api head-object --bucket "$LOG_BUCKET" --key "logs/old.gz" --region us-east-1 \
    --query '{StorageClass:StorageClass,Restore:Restore}'
  ```
- **Root Cause**: Objects in `GLACIER` and `DEEP_ARCHIVE` cannot be read directly via `GetObject` until an asynchronous `RestoreObject` temporary copy is staged. *(Contrast with `GLACIER_IR`, which supports millisecond direct reads!)*
- **Fix**: Run `aws s3api restore-object --bucket "$LOG_BUCKET" --key "logs/old.gz" --restore-request '{"Days":3,"GlacierJobParameters":{"Tier":"Standard"}}'`, wait until `head-object` `Restore` reports `ongoing-request="false"`, then download.
- **Verification**: `head-object` returns `Restore: ongoing-request="false", expiry-date="..."` and `aws s3 cp` succeeds.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps (`us-east-1`)
| Storage Class / Action | Monthly Storage (`us-east-1`) | Min Duration Charge | Min Object Size | Transition Fee (per 1,000 objects) |
|---|---|---|---|---|
| **S3 Standard** | `$0.023 / GB` | None | None | N/A |
| **S3 Standard-IA** | `$0.0125 / GB` | **30 days** | **128 KB** | `$0.01` |
| **S3 Glacier Instant (`GLACIER_IR`)** | `$0.004 / GB` | **90 days** | **128 KB** | `$0.02` |
| **S3 Glacier Flexible (`GLACIER`)** | `$0.0036 / GB` | **90 days** | 40 KB metadata overhead | `$0.03` |
| **S3 Glacier Deep Archive (`DEEP_ARCHIVE`)** | `$0.00099 / GB` | **180 days** | 40 KB metadata overhead | `$0.05` |

**Key Cost Traps**:
1. **Early Deletion Penalty**: Deleting/overwriting a `STANDARD_IA` object after 5 days still bills the remaining 25 days (`30-day` min); deleting a `GLACIER` object after 10 days bills 80 extra days (`90-day` min)!
2. **Small-Object Transition Explosion**: Transitioning 10 million 2 KB JSON logs into `GLACIER` costs `10,000 x $0.03 = $300` in one-time transition API fees alone—way more than storing 20 GB in `S3 Standard` (`$0.46/mo`)! Always batch/compress tiny files before archiving.
3. **Competition Cost Ratio `[CR]`**: Enable Lifecycle on WSC2024 Day 1 (`A1`) & Day 2 (`F2`) buckets to claim **2.50 easy marks** with `$0.00` extra infrastructure charge while keeping `[CR]` strictly inside `0.2 <= [CR] <= 1.0`.

### Safe Cleanup
```bash
# Remove Lifecycle rules from a bucket (does not delete existing objects)
aws s3api delete-bucket-lifecycle --bucket "$BUCKET_NAME" --region us-east-1
```

---

## 13. Competition Quick Notes

- **IndiaSkills 2025 — State Level Module 2**:
  - Bucket: `state-static-<competitor-id>` (`us-east-1`).
  - Rule Scope Prefix: **`assets/`** (NO leading slash!).
  - Action: Transition **current versions** to **`STANDARD_IA`** after **`30` days**.
- **IndiaSkills 2025 — State M1 (`S1-07`) & District M2 (`B07`)**:
  - Transition logs after **`30` days** -> **`GLACIER`**; document restore SLA & retrieval tiers (`Expedited` 1–5m, `Standard` 3–5h, `Bulk` 5–12h); expire at **`365` days**.
- **WorldSkills 2024 TP53 (`Day 1 A1` = `0.50` marks, `Day 2 F2` = `2.00` marks!)**:
  - Create at least one `Enabled` Lifecycle rule on your competition S3 bucket (`AbortIncompleteMultipartUpload` + `NoncurrentVersionExpiration` + optional `STANDARD_IA` 30d transition). Worth **2.00 marks** on Day 2 Sustainability `F2`!
- **Rapid CLI One-Liner (Quick Hygiene Rule)**:
  ```bash
  aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET_NAME" --region us-east-1 \
    --lifecycle-configuration '{"Rules":[{"ID":"AssetsIA30d","Status":"Enabled","Filter":{"Prefix":"assets/"},"Transitions":[{"Days":30,"StorageClass":"STANDARD_IA"}]},{"ID":"AbortMPU7d","Status":"Enabled","Filter":{"Prefix":""},"AbortIncompleteMultipartUpload":{"DaysAfterInitiation":7}}]}'
  ```

---

## 14. Official References
- [Managing Your Storage Lifecycle — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Transitioning Objects Using Amazon S3 Lifecycle (Minimum Sizes & Durations)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)
- [Expiring Objects and Delete Markers — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html)
- [Restoring Archived Objects (`RestoreObject`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)
- [AWS CLI Reference — `put-bucket-lifecycle-configuration`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-lifecycle-configuration.html)
- [AWS CLI Reference — `get-bucket-lifecycle-configuration`](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-lifecycle-configuration.html)
