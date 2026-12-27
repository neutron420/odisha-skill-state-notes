# Amazon S3 Encryption

## 1. Introduction

**Amazon S3 Encryption** protects data across two distinct boundaries: **Encryption in Transit** (TLS 1.2 / 1.3 HTTPS connections between clients, AWS services, and S3 endpoints) and **Encryption at Rest** (server-side or client-side AES-256 cryptographic protection of object bytes written to S3 storage media). Since January 2023, Amazon S3 applies **`SSE-S3` (`AES256`)** automatically by default on every newly uploaded object at zero extra cost, while offering **`SSE-KMS`**, **S3 Bucket Keys**, **`DSSE-KMS`**, and **`SSE-C`** for stricter compliance, auditing, and customer-controlled key lifecycles.

### Server-Side Encryption Modes Comparison
| Mode | `SSEAlgorithm` Header | Who Manages Master Key? | S3 Bucket Key Support? | Audit Trail / Key Rotation | Cost (`us-east-1`) | Best Fit |
|---|---|---|---|---|---|---|
| **`SSE-S3`** | `AES256` | Amazon S3 (AWS owned/managed) | N/A (already free) | Minimal (no KMS CloudTrail entry) | **$0.00** | Default general workloads, `State Module 2`, `WSC2024` |
| **`SSE-KMS`** (CMK) | `aws:kms` | Customer via AWS KMS (`aws/s3` or CMK) | **YES** (cuts KMS calls/cost **~99%**) | Full CloudTrail KMS logs + annual CMK rotation + IAM/Key Policy | `$1/mo` per CMK + KMS API calls (`$0.03/10k` reduced ~99% by Bucket Key!) | Regulated production, `State M1 S1-14`, `Day 3 Ch 12` |
| **`DSSE-KMS`** | `aws:kms:dsse` | Customer via AWS KMS (2 independent layers) | **NO** (`BucketKeyEnabled` unsupported!) | Two KMS key calls per object operation | `$1/mo` per CMK + 2x KMS API calls per request | Strict dual-encryption CNSA/gov compliance |
| **`SSE-C`** | `AES256` + client key headers | Customer outside AWS (passed per HTTPS request) | NO | Client-managed; **disabled by default on new buckets** | `$0.00` AWS fee (TLS required) | Legacy zero-AWS-key custody (never use in competitions!) |

### Real-World & Competition Examples
- **IndiaSkills 2025 — State Level Module 2**: Explicit mandatory configuration of **`SSE-S3` (`AES256`)** default encryption on `state-static-<competitor-id>` in `us-east-1`.
- **WorldSkills 2024 TP53 — Day 1 (`Criterion C1` = `1.00` mark) & Day 2 (`Criterion C2` = `1.00` mark)**: Automated CIS checks award **1.00 Security mark per day** (**2.00 marks total**) for S3 Default Encryption enabled on your competition S3 buckets (`us-east-1`).
- **WorldSkills 2024 — Day 3 Challenge 12 (Data Analytics) & `State M1 S1-14`**: Glue Streaming ETL writing to KMS-encrypted S3 requires IAM `kms:GenerateDataKey` / `kms:Decrypt` on the CMK; KMS CMK least privilege (`Restrict kms:Decrypt + annual rotation + CloudTrail`) is directly tested in `State M1 S1-14` & `District M2 B14`.
- **High-Throughput Data Lakes (`10M+` PUTs/GETs/day)**: Enabling **S3 Bucket Keys** alongside `SSE-KMS` drops KMS API charges by up to **99%** and eliminates KMS `ThrottlingException` bursts!

### When to Use vs. When NOT to Use
- **Use `SSE-S3` (`AES256`)** for general web assets, static hosting (`State Module 2`), ALB logs, and cost-sensitive competition environments (`WSC2024` Cost Ratio `[CR]`) where custom key revocation/rotation or KMS audit trails are not explicitly mandated.
- **Use `SSE-KMS` with a Customer-Managed Key (CMK) + S3 Bucket Key = `Enabled`** when you need strict IAM/Key Policy separation of duties (S3 admin cannot read objects without KMS permission!), per-key CloudTrail audit logs, annual cryptographic rotation, or instant key revocation (`kms:DisableKey`).
- **Do NOT use `DSSE-KMS`** for routine workloads (no Bucket Key support -> 2x KMS API cost per object!).
- **Do NOT use `SSE-C`** for general cloud workloads (losing your key destroys data permanently, incompatible with S3 Replication/Console previews, and blocked by default on modern buckets).

---

## 2. Architecture

### Envelope Encryption Flow: `SSE-S3`, `SSE-KMS` (Standard vs. Bucket Key), and `DSSE-KMS`
```mermaid
flowchart TD
    Client["Client / App / SDK"] -->|"1. HTTPS TLS 1.2+ PUT Object"| S3API["Amazon S3 Endpoint (us-east-1)"]
    S3API -->|"Check Bucket Policy: aws:SecureTransport & Header Rules"| PolicyGate{"Policy Allows Request?"}
    PolicyGate -->|"HTTP or Unauthorized"| Deny["403 AccessDenied"]
    PolicyGate -->|"Authorized"| Mode{"Bucket Default / Header Encryption Mode"}

    Mode -->|"SSE-S3 (AES256)"| SSES3["S3 Internal Key Manager -> Per-Object AES-256 Key (Free)"]
    Mode -->|"SSE-KMS Without Bucket Key"| KMSDirect["Calls AWS KMS GenerateDataKey on Every PUT/GET"]
    Mode -->|"SSE-KMS + Bucket Key Enabled"| BucketKey["1. Fetches Short-Lived Bucket Key From KMS Once -> 2. Derives Per-Object DEKs Locally (~99% Fewer KMS Calls!)"]
    Mode -->|"DSSE-KMS (aws:kms:dsse)"| DSSE["Calls AWS KMS Twice -> Dual Independent AES-GCM Layers"]

    SSES3 --> Disk["Encrypted Object + Metadata Stored on Multi-AZ S3 Media"]
    KMSDirect --> Disk
    BucketKey --> Disk
    DSSE --> Disk
```

### Critical Internal Cryptographic Mechanics
1. **How S3 Bucket Keys Work (Why Costs Drop ~99%)**:
   - *Without Bucket Key*: Every `PutObject` calls `kms:GenerateDataKey`, and every `GetObject` calls `kms:Decrypt` across the network to AWS KMS. At `5,500+` requests/sec (or 100M objects/month), KMS API charges (`$0.03 per 10,000` calls) and regional KMS RPS quotas spike rapidly.
   - *With Bucket Key (`BucketKeyEnabled: true`)*: S3 calls KMS **once** to generate a time-limited **S3 Bucket Key** cached securely inside S3's memory boundary, then derives unique per-object data encryption keys (DEKs) locally inside S3 without calling KMS for every single object!
   - **Important Behavioral Change with Bucket Keys**:
     1. **Encryption Context Changes**: Without Bucket Key, KMS encryption context is `aws:s3:arn: arn:aws:s3:::<BUCKET>/<KEY>`. **With Bucket Key**, KMS encryption context becomes `aws:s3:arn: arn:aws:s3:::<BUCKET>` (bucket ARN, not individual object key!). Any IAM/KMS policy restricting `kms:EncryptionContext:aws:s3:arn` to `bucket/prefix/*` must be updated to `arn:aws:s3:::<BUCKET>`!
     2. **CloudTrail KMS Log Granularity**: KMS CloudTrail events record Bucket Key creation/rotations rather than every individual `GetObject` key decryption (S3 Data Events still log every `GetObject`!).
2. **`DSSE-KMS` (`aws:kms:dsse`) Constraints**:
   - Encrypts plaintext twice with two distinct data keys generated via KMS.
   - **`BucketKeyEnabled` MUST NOT be enabled with `aws:kms:dsse`**—AWS rejects or does not support Bucket Keys on dual-layer KMS encryption!
3. **`SSE-C` Default Blocking on New Buckets**:
   - S3 blocks `SSE-C` by default on newly created general-purpose buckets (`BlockedEncryptionTypes: ["SSE-C"]`). Any `PutObject` supplying `x-amz-server-side-encryption-customer-algorithm` fails with `403 AccessDenied` unless `SSE-C` is explicitly unblocked via `PutBucketEncryption`.
4. **Metadata vs. Object Key Encryption**:
   - S3 server-side encryption encrypts **object payload bytes** (and user-defined metadata in specific contexts), NOT the **object key name** or bucket name—never store secrets/PII/passwords inside S3 object key names (`users/ssn-123-45-6789.json`)!

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - `us-east-1` (`N. Virginia`) using `LabRole` (`State Module 2`), `HengHaTeamRole` (`WSC2024`), or IAM admin role.
  - Observe `State Module 2` constraint: **Use `SSE-S3` (`AES256`)** and do **not** modify IAM policies beyond `LabRole`.
- **Required IAM Permissions**:
  - Bucket encryption settings: `s3:PutEncryptionConfiguration`, `s3:GetEncryptionConfiguration`.
  - Using `SSE-KMS` CMK:
    - Admin creating/rotating CMK: `kms:CreateKey`, `kms:CreateAlias`, `kms:PutKeyPolicy`, `kms:EnableKeyRotation`.
    - Applications reading/writing `SSE-KMS` objects: `kms:GenerateDataKey`, `kms:Decrypt`, `kms:DescribeKey` (in addition to `s3:PutObject` / `s3:GetObject`!).
- **Dependent AWS Resources**:
  - Target S3 general-purpose bucket (`us-east-1`).
  - Optional KMS Customer-Managed Key (`CMK`) in **`us-east-1`** (KMS keys are strictly Regional—cross-region CMKs cannot encrypt a `us-east-1` bucket!).
- **Local Tools**: AWS CLI v2 (`aws --version`), `openssl` (for verifying TLS/testing).

---

## 4. AWS Console: Complete Implementation

### Part A: Configure `SSE-S3` Default Encryption (`State Module 2` & `WSC2024`)
1. Open the AWS Management Console -> verify Region **`US East (N. Virginia) us-east-1`**.
2. Search **S3** -> click your target bucket (`state-static-<competitor-id>`).
3. Click the **Properties** tab -> scroll to **Default encryption** -> click **Edit**.
4. **Encryption type**: Select **Amazon S3 managed keys (`SSE-S3`)** *(Why: Free, zero KMS API charges, meets `State Module 2` and `WSC2024 Day 1/2` CIS encryption checks cleanly)*.
5. **Bucket Key**: (Not applicable/shown grayed for `SSE-S3`).
6. Click **Save changes**.

### Part B: Configure `SSE-KMS` (CMK) + S3 Bucket Key (`99%` Cost Reduction)
1. First create or locate a CMK in **AWS KMS (`us-east-1`)**:
   - Search **Key Management Service (KMS)** -> **Customer managed keys** -> **Create key**.
   - **Key type**: `Symmetric`, **Key usage**: `Encrypt and decrypt` -> **Next**.
   - **Alias**: `alias/s3-prod-data-key` -> **Next**.
   - **Key administrators** & **Key usage permissions**: Select only the specific workload/pipeline IAM roles (e.g., `HengHaTeamRole`, `game-ec2-role`, `glue-service-role` — least privilege per `State M1 S1-14`!) -> **Finish**.
   - Open the newly created key -> **Key rotation** tab -> check **Automatically rotate this KMS key every year** -> **Save**.
2. Open **Amazon S3** -> click your target bucket -> **Properties** tab -> **Default encryption -> Edit**.
3. **Encryption type**: Select **AWS Key Management Service key (`SSE-KMS`)**.
4. **AWS KMS key**: Select **Choose from your AWS KMS keys** -> pick `alias/s3-prod-data-key` (or paste its Key ARN).
5. **Bucket Key**: Select **Enable** *(CRITICAL! Cuts KMS `GenerateDataKey`/`Decrypt` request volume and cost by up to 99%! Never disable unless per-object CloudTrail KMS logging or object-ARN encryption context is legally mandated)*.
6. Click **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### Set Region & Context Variables (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export BUCKET_NAME="state-static-<COMPETITOR_ID>"
export KMS_BUCKET="corp-kms-encrypted-<COMPETITOR_ID>"
```

### 1. Apply Default `SSE-S3` (`AES256`) Configuration
```bash
aws s3api put-bucket-encryption \
  --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        },
        "BucketKeyEnabled": false
      }
    ]
  }' \
  --region "$AWS_REGION"
```
- **What it does**: Sets explicit `SSE-S3` (`AES256`) default encryption on `$BUCKET_NAME`.
- **Parameters**:
  - `--server-side-encryption-configuration`: Inline JSON specifying default algorithm (`AES256`).

### 2. Create Customer-Managed KMS Key (`CMK`) with Annual Rotation (`State M1 S1-14` / `District M2 B14`)
```bash
KMS_KEY_ID=$(aws kms create-key \
  --description "S3 production data encryption CMK (us-east-1)" \
  --key-spec SYMMETRIC_DEFAULT \
  --key-usage ENCRYPT_DECRYPT \
  --tags 'TagKey=env,TagValue=production' \
  --region "$AWS_REGION" \
  --query 'KeyMetadata.KeyId' --output text)

KMS_KEY_ARN=$(aws kms describe-key --key-id "$KMS_KEY_ID" --region "$AWS_REGION" \
  --query 'KeyMetadata.Arn' --output text)

# Create friendly alias
aws kms create-alias \
  --alias-name "alias/s3-prod-cmk-${RANDOM}" \
  --target-key-id "$KMS_KEY_ID" \
  --region "$AWS_REGION"

# Enable automatic annual cryptographic key rotation (365 days)
aws kms enable-key-rotation --key-id "$KMS_KEY_ID" --region "$AWS_REGION"

echo "Captured KMS_KEY_ID=$KMS_KEY_ID | KMS_KEY_ARN=$KMS_KEY_ARN"
```
- **What it does**: Creates a symmetric AES-256 KMS CMK in `us-east-1`, assigns an alias, enables automatic yearly rotation, and captures `<KMS_KEY_ID>` and `<KMS_KEY_ARN>`.
- **Expected output**: `Captured KMS_KEY_ID=1234abcd-... | KMS_KEY_ARN=arn:aws:kms:us-east-1:<ACCOUNT_ID>:key/1234abcd-...`.

### 3. Apply `SSE-KMS` Default Encryption + S3 Bucket Key (`BucketKeyEnabled: true`)
```bash
aws s3api create-bucket --bucket "$KMS_BUCKET" --region "$AWS_REGION"

aws s3api put-bucket-encryption \
  --bucket "$KMS_BUCKET" \
  --server-side-encryption-configuration "{
    \"Rules\": [
      {
        \"ApplyServerSideEncryptionByDefault\": {
          \"SSEAlgorithm\": \"aws:kms\",
          \"KMSMasterKeyID\": \"${KMS_KEY_ARN}\"
        },
        \"BucketKeyEnabled\": true
      }
    ]
  }" \
  --region "$AWS_REGION"
```
- **What it does**: Enforces `SSE-KMS` with your CMK (`<KMS_KEY_ARN>`) and turns on **S3 Bucket Keys** (`BucketKeyEnabled: true`) to minimize KMS costs and throttling.

### 4. Apply `DSSE-KMS` (Dual-Layer KMS Encryption — Notice `BucketKeyEnabled` Omitted!)
```bash
# Dual-layer encryption (ONLY when regulatory policy demands two independent KMS layers)
# CRITICAL: Do NOT set BucketKeyEnabled=true with aws:kms:dsse!
aws s3api put-bucket-encryption \
  --bucket "$KMS_BUCKET" \
  --server-side-encryption-configuration "{
    \"Rules\": [
      {
        \"ApplyServerSideEncryptionByDefault\": {
          \"SSEAlgorithm\": \"aws:kms:dsse\",
          \"KMSMasterKeyID\": \"${KMS_KEY_ARN}\"
        }
      }
    ]
  }" \
  --region "$AWS_REGION"
```

### 5. Verify Bucket Encryption & Upload/Inspect Object Metadata
```bash
# Inspect bucket default encryption config
aws s3api get-bucket-encryption --bucket "$KMS_BUCKET" --region "$AWS_REGION"

# Upload test file and confirm object headers reflect BucketKeyEnabled and KMS key
echo "encrypted payload" > secret.txt
aws s3 cp secret.txt "s3://${KMS_BUCKET}/secret.txt" --region "$AWS_REGION"

aws s3api head-object \
  --bucket "$KMS_BUCKET" \
  --key "secret.txt" \
  --region "$AWS_REGION" \
  --query '{SSE:ServerSideEncryption,KMSKey:SSEKMSKeyId,BucketKey:BucketKeyEnabled}'
```
- **Expected output snippet**:
  ```json
  {
      "SSE": "aws:kms",
      "KMSKey": "arn:aws:kms:us-east-1:<ACCOUNT_ID>:key/1234abcd-...",
      "BucketKey": true
  }
  ```

### 6. Re-Encrypt Existing Unencrypted/Old-Key Objects In Place (`copy-object`)
```bash
# Changing bucket default encryption affects NEW uploads only!
# Force-upgrade existing objects to SSE-KMS + BucketKeyEnabled via self-copy:
aws s3 cp "s3://${KMS_BUCKET}/legacy.txt" "s3://${KMS_BUCKET}/legacy.txt" \
  --sse aws:kms \
  --sse-kms-key-id "$KMS_KEY_ARN" \
  --metadata-directive COPY \
  --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

S3 Default Encryption is a **stateless bucket property and cryptographic data-plane setting**—there is **no Start, Stop, or Reboot** lifecycle.

| Action / State | Trigger | Runtime Behavior |
|---|---|---|
| **Applied / Modified** | `PutBucketEncryption` | Immediately governs all **new** `PUT` / `COPY` / `CompleteMultipartUpload` requests; **does NOT retroactively re-encrypt existing objects**! |
| **Bucket Key Toggled** | `BucketKeyEnabled: true \| false` | New uploads immediately adopt or stop using S3 Bucket Keys; existing objects keep the `BucketKeyEnabled` state recorded when uploaded. |
| **KMS Key Disabled / Pending Deletion** | `aws kms disable-key` / `schedule-key-deletion` | **Instant cryptographic kill switch**: Every `GetObject` (and new `PutObject`) referencing that CMK fails immediately with `AccessDenied` / `KMS.DisabledException`! |
| **Reset to Default (`SSE-S3`)** | `DeleteBucketEncryption` (or `PutBucketEncryption` `AES256`) | Reverts future uploads to default free `SSE-S3` (`AES256`)—AWS no longer permits unencrypted objects in general-purpose buckets. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    KinesisGlue["Kinesis / AWS Glue Streaming ETL (WSC2024 Day 3 Ch 12)"] -->|"1. PutObject (Needs kms:GenerateDataKey)"| S3KMS["S3 Bucket (SSE-KMS + Bucket Key Enabled)"]
    S3KMS -->|"2. Cached Bucket Key"| KMS["AWS KMS CMK (us-east-1, Rotation Enabled)"]
    CF["Amazon CloudFront (OAC SigV4)"] -->|"3. GetObject (Needs kms:Decrypt in Key Policy!)"| S3KMS
    CloudTrail["AWS CloudTrail"] -->|"4. Audits KMS Decrypt / GenerateDataKey + S3 Data Events"| SecLogs["Security Audit Log Bucket (SSE-S3)"]
```

### Integration 1: S3 `SSE-KMS` + CloudFront Origin Access Control (`OAC`)
- **Source -> Destination**: CloudFront Distribution -> Private S3 Bucket encrypted with **`SSE-KMS`**.
- **Purpose**: Serve KMS-encrypted assets securely over CloudFront edge POPs without making S3 public.
- **Crucial Requirement**: Legacy OAI could **not** read `SSE-KMS` objects; modern **OAC** CAN, **provided** you add this statement to the **KMS Key Policy** (in addition to the S3 Bucket Policy!):
  ```json
  {
    "Sid": "AllowCloudFrontServicePrincipalSSEKMS",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": [ "kms:Decrypt", "kms:Encrypt", "kms:GenerateDataKey*" ],
    "Resource": "*",
    "Condition": {
      "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>" }
    }
  }
  ```
- **Troubleshooting**: Missing this KMS Key Policy statement causes CloudFront to return `403 AccessDenied` even when the S3 Bucket Policy is 100% correct!

### Integration 2: S3 `SSE-KMS` + AWS Glue / Kinesis / Lambda ETL (`WSC2024 Day 3 Ch 12`)
- **Source -> Destination**: AWS Glue Streaming ETL / Kinesis Firehose / Lambda -> KMS-encrypted S3 Bucket.
- **Purpose**: End-to-end encryption of streaming analytics data at rest.
- **IAM & Key Policy**: The Glue/Lambda execution role MUST hold `kms:Decrypt`, `kms:GenerateDataKey*`, and `kms:DescribeKey` on `<KMS_KEY_ARN>` **in both** the IAM Role policy AND the KMS CMK Key Policy!
- **Note on S3 Bucket Keys**: With `BucketKeyEnabled=true`, ensure IAM policy conditions on `kms:EncryptionContext:aws:s3:arn` specify `arn:aws:s3:::<BUCKET>` (bucket ARN) rather than `arn:aws:s3:::<BUCKET>/*`!

### Integration 3: S3 Encryption + Bucket Policy Enforcement (`PutObject` Header Guardrail)
- **Purpose**: Prevent any client from uploading with an unapproved encryption algorithm or wrong KMS key (e.g., enforcing `SSE-KMS` with a specific CMK instead of letting a caller force `AES256`!).
- **Policy Guardrail**:
  ```json
  {
    "Sid": "DenyIncorrectEncryptionHeader",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::${KMS_BUCKET}/*",
    "Condition": {
      "StringNotEquals": {
        "s3:x-amz-server-side-encryption": "aws:kms"
      }
    }
  }
  ```
  *(Note: When `PutBucketEncryption` is already configured on the bucket, clients omitting `x-amz-server-side-encryption` still inherit the bucket default cleanly unless you explicitly deny missing headers—be careful with AWS Console/services that omit explicit headers and rely on bucket default encryption!)*

---

## 8. Security and Encryption

- **Encryption in Transit (`TLS 1.2+`)**: Always pair default encryption at rest with an S3 Bucket Policy `Deny` on `"Bool": {"aws:SecureTransport": "false"}` (see [S3 Bucket Policies](./s3-bucket-policies.md)), except on plain-HTTP S3 Static Website endpoints (`State Module 2`).
- **AWS-Managed Key (`aws/s3`) vs. Customer-Managed Key (`CMK`)**:
  - `aws/s3` cannot have its Key Policy edited (cannot be shared cross-account for CRR/analytics!) and cannot be manually disabled.
  - **CMK** gives full control over Key Policy, cross-account sharing, CloudTrail auditing, annual rotation (`aws kms enable-key-rotation`), and emergency key disablement.
- **Least-Privilege KMS Key Policy (`State M1 S1-14`, `District M2 B14`)**: Separate **Key Administrators** (`kms:Create*`, `kms:PutKeyPolicy`, `kms:ScheduleKeyDeletion` — NO `kms:Decrypt`!) from **Key Users** (workload roles granted ONLY `kms:Decrypt`, `kms:GenerateDataKey*`).
- **Secret Management**: Never hardcode `SSE-C` customer keys or KMS key IDs inside source code; retrieve CMK ARNs cleanly via AWS SSM Parameter Store or environment config, and store application secrets in AWS Secrets Manager.
- **Public Access Prevention**: Keep **Block Public Access ON** on encrypted buckets (`SSE-KMS` objects cannot even be read anonymously because anonymous callers lack `kms:Decrypt`!).

### Security Checklist
- **[Mandatory]** Confirm Default Encryption (`SSE-S3` or `SSE-KMS`) is explicitly enabled and verified on every S3 bucket (`State Module 2`, `WSC2024 Day 1 C1 & Day 2 C2`).
- **[Mandatory]** Enforce TLS in transit (`aws:SecureTransport: false -> Deny`) on all non-website S3 buckets.
- **[Recommended]** Whenever using `SSE-KMS` (`aws:kms`), **enable S3 Bucket Keys (`BucketKeyEnabled: true`)** to reduce KMS API calls/cost by ~99% and avoid KMS throttling.
- **[Recommended]** For `SSE-KMS` CMKs (`S1-14` / `B14`), enable **annual key rotation**, separate Key Admins from Key Users, restrict `kms:Decrypt` strictly to required roles, and audit KMS calls via **CloudTrail**.
- **[Optional]** Leave `SSE-C` blocked (AWS default) unless an explicit regulatory workflow mandates customer-supplied ephemeral keys.
- **[Competition-Specific]** In **State Module 2**, use **`SSE-S3` (`AES256`)** (`no KMS/IAM edits needed beyond LabRole!`); in **WSC2024 Day 1 (`C1`) & Day 2 (`C2`)**, verify `get-bucket-encryption` succeeds on all created buckets for **1.00 mark/day**.

---

## 9. Monitoring

| Telemetry Source | Signal / Metric / Event | Purpose & Alerting Action |
|---|---|---|
| **Amazon S3 Storage Lens** | `% Encrypted Objects`, `SSE-S3 Bytes`, `SSE-KMS Bytes`, `BucketKeyEnabled` coverage | Quickly spots legacy unencrypted objects or buckets missing S3 Bucket Keys. |
| **AWS CloudTrail (KMS Events)** | `GenerateDataKey`, `Decrypt`, `DisableKey`, `ScheduleKeyDeletion` | Audits who decrypted sensitive objects; trigger high-severity SNS alert on `DisableKey` or `ScheduleKeyDeletion`! |
| **CloudWatch Metrics (`AWS/KMS`)** | `KeyExpiration`, KMS throttle errors (`ThrottlingException` in CloudTrail/App logs) | High `GenerateDataKey`/`Decrypt` rates confirm S3 Bucket Keys are disabled and should be enabled immediately! |
| **AWS Config** | `s3-bucket-server-side-encryption-enabled`, `kms-cmk-not-scheduled-for-deletion`, `cmk-backing-key-rotation-enabled` | Automated governance compliance checks across `us-east-1`. |

---

## 10. Verification

### 1. Console Checks
1. **Amazon S3 -> `<BUCKET_NAME>` -> Properties -> Default encryption**: Confirm **Encryption type** reads `Amazon S3 managed keys (SSE-S3)` or `AWS Key Management Service key (SSE-KMS)` and **Bucket Key** reads **Enabled** (for `SSE-KMS`).
2. **Objects -> `<OBJECT>` -> Properties -> Server-side encryption settings**: Confirm individual object reports `AES256` or `aws:kms` + `Bucket Key = Enabled`.

### 2. CLI Verification Commands
```bash
# 1. Check Bucket-level Default Encryption & Bucket Key state
aws s3api get-bucket-encryption --bucket "$BUCKET_NAME" --region us-east-1

# 2. Check object-level encryption header and Bucket Key status
aws s3api head-object --bucket "$BUCKET_NAME" --key "index.html" --region us-east-1 \
  --query '{ServerSideEncryption:ServerSideEncryption,SSEKMSKeyId:SSEKMSKeyId,BucketKeyEnabled:BucketKeyEnabled}'

# 3. Verify KMS CMK automatic annual rotation is enabled (if using SSE-KMS)
aws kms get-key-rotation-status --key-id "$KMS_KEY_ID" --region us-east-1
```

### 3. Expected Output & Failure Indicators
- **Expected Output (`SSE-S3`)**:
  ```json
  {
      "ServerSideEncryptionConfiguration": {
          "Rules": [
              {
                  "ApplyServerSideEncryptionByDefault": {
                      "SSEAlgorithm": "AES256"
                  },
                  "BucketKeyEnabled": false
              }
          ]
      }
  }
  ```
- **Failure Indicators**:
  - `BucketKeyEnabled: false` under `aws:kms` -> High unnecessary KMS API charges!
  - `KeyRotationEnabled: false` on a production CMK -> Fails `State M1 S1-14` / `District M2 B14` audit!
  - `AccessDenied` mentioning `kms:GenerateDataKey` or `kms:Decrypt` -> Missing IAM or KMS Key Policy grant.

---

## 11. Troubleshooting

### Scenario 1: `AccessDenied` Reading or Writing `SSE-KMS` Objects Despite Full `s3:*` IAM Permission
- **Symptom**: Application role or Lambda with `AmazonS3FullAccess` receives `An error occurred (AccessDenied) when calling PutObject/GetObject: User is not authorized to perform: kms:GenerateDataKey (or kms:Decrypt)`.
- **Diagnosis**: Bucket uses an `SSE-KMS` Customer-Managed Key (`CMK`), and S3 permissions alone never grant KMS cryptographic access.
- **Diagnostic Commands**:
  ```bash
  aws s3api get-bucket-encryption --bucket "$KMS_BUCKET" --region us-east-1
  aws kms get-key-policy --key-id "$KMS_KEY_ID" --policy-name default --region us-east-1 --output text | jq .
  ```
- **Root Cause**: A KMS CMK requires **both** IAM permission on the caller role **and** an explicit `Allow` in the CMK Key Policy (or root-account delegation `arn:aws:iam::<ACCOUNT_ID>:root` in the Key Policy + IAM role policy).
- **Fix**: Add `kms:Decrypt`, `kms:GenerateDataKey*`, and `kms:DescribeKey` for the workload ARN to both the IAM Role and the CMK Key Policy.
- **Verification**: `aws s3 cp` and `head-object` succeed cleanly.

### Scenario 2: `InvalidArgument` — Enabling `BucketKeyEnabled` with `DSSE-KMS` (`aws:kms:dsse`)
- **Symptom**: `put-bucket-encryption` fails when passing `"SSEAlgorithm": "aws:kms:dsse"` together with `"BucketKeyEnabled": true`.
- **Diagnosis**: Attempting to combine S3 Bucket Keys with dual-layer `DSSE-KMS`.
- **Diagnostic Commands**:
  ```bash
  aws s3api get-bucket-encryption --bucket "$KMS_BUCKET" --region us-east-1
  ```
- **Root Cause**: S3 Bucket Keys are supported **only** with single-layer `SSE-KMS` (`aws:kms`), never `DSSE-KMS` (`aws:kms:dsse`).
- **Fix**: Either switch to `"SSEAlgorithm": "aws:kms"` with `"BucketKeyEnabled": true` (recommended for 99% cost savings), or omit `BucketKeyEnabled` / set `false` when `aws:kms:dsse` is strictly required.
- **Verification**: `put-bucket-encryption` exits `0` and `get-bucket-encryption` returns the active rule.

### Scenario 3: `AccessDenied` Using `SSE-C` on a Newly Created S3 Bucket
- **Symptom**: `aws s3api put-object --sse-customer-algorithm AES256 --sse-customer-key ...` returns `403 AccessDenied` even with Admin permissions.
- **Diagnosis**: Modern S3 buckets disable `SSE-C` encryption by default (`BlockedEncryptionTypes: ["SSE-C"]`).
- **Diagnostic Commands**:
  ```bash
  aws s3api get-bucket-encryption --bucket "$BUCKET_NAME" --region us-east-1
  ```
- **Root Cause**: AWS default security hardening blocks customer-provided (`SSE-C`) uploads unless explicitly opted in.
- **Fix**: Use `SSE-S3` or `SSE-KMS` (recommended); if a legacy app truly requires `SSE-C`, explicitly unblock `SSE-C` via `PutBucketEncryption` (`BlockedEncryptionTypes: ["NONE"]`) and use HTTPS only.
- **Verification**: `get-bucket-encryption` confirms allowed encryption types.

### Scenario 4: CloudFront OAC Fails With `403 AccessDenied` After Switching Origin Bucket From `SSE-S3` to `SSE-KMS`
- **Symptom**: CloudFront site worked with `SSE-S3`, then immediately began serving `403 AccessDenied` XML after upgrading the S3 bucket to `SSE-KMS`.
- **Diagnosis**: CloudFront OAC's service principal (`cloudfront.amazonaws.com`) lacks `kms:Decrypt` permission in the CMK's Key Policy!
- **Diagnostic Commands**:
  ```bash
  aws kms get-key-policy --key-id "$KMS_KEY_ID" --policy-name default --region us-east-1
  ```
- **Root Cause**: `SSE-KMS` requires explicit KMS Key Policy permission for `cloudfront.amazonaws.com` conditioned on `AWS:SourceArn`.
- **Fix**: Update the CMK Key Policy to allow `cloudfront.amazonaws.com` `kms:Decrypt`, `kms:Encrypt`, and `kms:GenerateDataKey*` with `"AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>"` (as shown in Section 7).
- **Verification**: `curl -I https://<DIST_DOMAIN>/` returns `HTTP/2 200` (invalidate `/index.html` if a 403 error was cached!).

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Component | Cost (`us-east-1`) | Optimization Strategy |
|---|---|---|
| **`SSE-S3` (`AES256`)** | **$0.00** | Always free—use by default unless CMK auditing/control is required! |
| **KMS Customer-Managed Key (CMK)** | **`$1.00 / month`** per key | Reuse one well-scoped CMK per environment instead of creating 20 CMKs; delete unused CMKs cleanly (prevents Cost Ratio `[CR]` drag!). |
| **KMS API Calls (`SSE-KMS` without Bucket Key)** | `$0.03 per 10,000` calls | **Turn ON S3 Bucket Keys (`BucketKeyEnabled: true`)** -> cuts KMS API costs by up to **99%**! |
| **`DSSE-KMS` (`aws:kms:dsse`)** | `$1/mo` + **2x KMS API calls** (no Bucket Key) | Avoid unless strict dual-layer cryptographic compliance mandates it. |

### Safe Dependency-Ordered Cleanup
1. **WARNING**: Never schedule KMS key deletion (`schedule-key-deletion`) while any S3 objects (including **noncurrent versions** or **Glacier archives**) encrypted with that CMK still need to be read!
2. First re-encrypt or delete all objects/versions encrypted under `<KMS_KEY_ID>` inside `$KMS_BUCKET`.
3. Revert bucket encryption or delete the bucket:
   ```bash
   # Revert bucket default encryption to free SSE-S3
   aws s3api put-bucket-encryption --bucket "$KMS_BUCKET" \
     --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}' \
     --region us-east-1

   # Schedule CMK deletion (AWS enforces a mandatory 7-to-30 day waiting period!)
   aws kms schedule-key-deletion --key-id "$KMS_KEY_ID" --pending-window-in-days 7 --region us-east-1
   ```

---

## 13. Competition Quick Notes

- **IndiaSkills 2025 — State Level Module 2**:
  - Enable **`SSE-S3` (`AES256`)** on `state-static-<competitor-id>` (`us-east-1`). Do **not** create KMS CMKs or edit IAM policies (`LabRole` only!).
- **WorldSkills 2024 TP53 (`Day 1 C1` = `1.00` mark, `Day 2 C2` = `1.00` mark)**:
  - Verify `aws s3api get-bucket-encryption` is explicitly configured (`AES256` or `aws:kms` + BucketKey) on every S3 bucket you deploy—worth **2.00 easy Security marks**!
  - Use **`SSE-S3` (`AES256`)** unless KMS is specifically requested so you avoid unnecessary `$1/mo` CMK + KMS API billing against your **Cost Ratio `[CR]`**!
- **IndiaSkills (`State M1 S1-14`, `District M2 B14`) & `WSC2024 Day 3 Ch 12`**:
  - KMS CMK Best Practices = Least-privilege `kms:Decrypt` in Key Policy + IAM Policy, **annual key rotation (`enable-key-rotation`)**, CloudTrail auditing, and **S3 Bucket Keys enabled (`BucketKeyEnabled: true`)** whenever pairing S3 with `SSE-KMS`.
- **Rapid CLI One-Liner (`SSE-S3` Verification/Apply)**:
  ```bash
  aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" --region us-east-1 \
    --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
  ```

---

## 14. Official References
- [Protecting Data Using Server-Side Encryption — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html)
- [Setting Default Server-Side Encryption Behavior — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-encryption.html)
- [Reducing KMS Costs Using Amazon S3 Bucket Keys — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)
- [Using Dual-Layer Server-Side Encryption (`DSSE-KMS`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingDSSEncryption.html)
- [Using Server-Side Encryption with Customer-Provided Keys (`SSE-C`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html)
- [AWS CLI Reference — `put-bucket-encryption`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-encryption.html)
