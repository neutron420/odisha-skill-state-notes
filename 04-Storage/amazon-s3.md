# Amazon Simple Storage Service (Amazon S3)

## 1. Introduction
**Amazon Simple Storage Service (Amazon S3)** is an internet-scale, serverless **object storage** service engineered to store and retrieve virtually unlimited amounts of unstructured data via standard HTTPS/REST APIs from anywhere on the web or privately over AWS VPC Endpoints. Unlike file systems (POSIX hierarchies) or block volumes (raw disk sectors attached to a single VM), S3 stores immutable **objects** inside flat regional containers called **buckets**, designed for **99.999999999% (11 nines) of durability** across multiple physically separated Availability Zones.

### Core Concepts: Buckets, Keys, Prefixes & Metadata
- **Bucket**: A globally unique DNS-compliant container created in a specific AWS Region (e.g., `us-east-1`). Bucket names must be `3–63` characters, strictly lowercase letters, numbers, and hyphens (`a-z`, `0-9`, `-`), never formatted like an IP address (`192.168.1.1`), and avoid dots (`.`) so wildcard TLS certificates validate cleanly.
- **Object Key**: The full unique identifier of an object inside a bucket (up to `1,024` UTF-8 bytes), such as `assets/css/styles.css`. S3 has **no real directories**—slashes (`/`) create logical **prefixes** used by consoles and APIs (`--delimiter "/"`) to emulate folders.
- **Object Anatomy**: Every object consists of its **Key**, **Value** (`0 bytes` up to `5 TB` binary payload), **Version ID** (when [S3 Versioning](./s3-versioning.md) is enabled), **System Metadata** (`Content-Type`, `Content-Length`, `ETag`, `Last-Modified`, `StorageClass`), **User-Defined Metadata** (`x-amz-meta-*`), and up to `10` **Object Tags** (`Key=Value`).
- **Bucket Types**:
  - **General purpose buckets** (default for almost all workloads): Span ≥3 AZs in a Region; support all storage classes ([S3 Standard](./s3-standard.md), [Intelligent-Tiering](./s3-intelligent-tiering.md), [IA](./s3-standard-ia-and-one-zone-ia.md), [Glacier](./s3-glacier-and-deep-archive.md)), Lifecycle, Replication, and Static Hosting.
  - **Directory buckets** (`--bucket` suffix `--<azid>--x-s3`): Used exclusively with **S3 Express One Zone** for single-digit-millisecond, high-request-rate (`hundreds of thousands of TPS`) ML/analytics workloads inside a single AZ.

### Real-World & Competition Use Cases
- **Static Web & CDN Origins (`State Level Module 2`, `District M2 B02/B10`)**: Reconstructing path-style download URLs (`https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip`), serving static websites with accurate MIME `Content-Type` headers, or fronting private buckets with **CloudFront + Origin Access Control (OAC)**.
- **Direct-to-S3 Large Uploads (`District M2 B20`, `State M1 S1-20`)**: Uploading multi-gigabyte (`5 GB+`) mobile/browser videos via **Multipart Upload + Presigned URLs**, completely bypassing application server RAM and bandwidth bottlenecks.
- **Server-Side Filtering (`District M2 B29`)**: Querying subsets of CSV/JSON/Parquet objects using **S3 Select** (`select-object-content`) to minimize network transfer and compute parsing overhead (or Amazon Athena for modern multi-object SQL analytics).
- **Centralized Audit & Security Logs (`WSC2024 Day 2`)**: Storing ALB Access Logs, GuardDuty Findings, CloudTrail trails, and S3 Server Access Logs with `BucketOwnerEnforced` ownership, SSE encryption, Versioning, and Lifecycle archival.

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Limitations |
|---|---|
| **99.999999999% (11 nines)** durability across ≥3 AZs | Not a POSIX filesystem; no random in-place byte writes (any edit rewrites the full object) |
| Infinite horizontal scale (`3,500 PUT` / `5,500 GET` RPS per prefix) | Maximum single PUT size is `5 GB` (objects `> 5 GB` require Multipart Upload up to `5 TB`) |
| Serverless zero capacity provisioning; pay per GB used | Cross-region and internet egress cost `$0.09/GB` (`us-east-1`) unless fronted by CloudFront/VPC Endpoint |
| Native integration with IAM, KMS, EventBridge, Lambda, Athena, CloudFront | Eventual consistency is gone (S3 is now **strongly read-after-write consistent** since Dec 2020), *except* bucket configuration changes (policies, CORS, logging) can still take seconds to propagate globally |

### When to Use vs. When NOT to Use
- **Use Amazon S3** for static web assets, media uploads, backups, data lakes, container image layers, CI/CD artifacts, and audit logs.
- **Do NOT use Amazon S3** for OS boot disks or transactional database storage (use **Amazon EBS** — see [S3 Standard](./s3-standard.md) `District M1 A09` comparison), or shared multi-EC2 POSIX file locking/app installs (use **Amazon EFS** or **Amazon FSx**).

---

## 2. Architecture

### Internal Request Routing, Ownership & Storage Pipeline
```mermaid
flowchart LR
    Client["Client / App / Browser"] -->|"TLS 1.2+ Virtual-Hosted or Path-Style URL"| Endpoint["S3 Regional Front End (us-east-1)"]
    Endpoint -->|"1. AuthN + Policy Check"| Auth["IAM + Bucket Policy + BPA + VPCE Check"]
    Auth -->|"Deny"| Err403["403 AccessDenied"]
    Auth -->|"Allow + BucketOwnerEnforced"| Engine["S3 Metadata & Partition Router"]
    Engine -->|"2. Default Encryption"| Crypto["SSE-S3 AES256 or SSE-KMS Bucket Key"]
    Crypto -->|"3. Erasure-Coded Shards"| AZs["Min 3 Physical Availability Zones"]
    Engine -.->|"Async Best-Effort Delivery"| Logs["Target Logging Bucket (logging.s3.amazonaws.com)"]
```

### Critical Architectural Mechanics
1. **Object Ownership (`BucketOwnerEnforced`)**:
   - Historically, cross-account uploads left object ownership with the *uploader's* AWS account, causing `403 AccessDenied` when the bucket owner tried to read objects uploaded by partner accounts or AWS services unless `bucket-owner-full-control` ACLs were passed.
   - Setting **`BucketOwnerEnforced`** (the modern default) **disables ACLs completely** on the bucket: the bucket owner automatically owns **every** object regardless of which AWS account wrote it, and all access control is evaluated purely via **IAM Policies**, **Bucket Policies**, and **VPC Endpoint Policies**. Any `PutObject` passing a non-owner ACL (such as `public-read`) fails immediately with `AccessControlListNotSupported`.
2. **S3 URL Styles (`State Module 2` Mastery)**:
   - **Virtual-Hosted-Style URL (Standard Modern Format)**:
     `https://<bucket-name>.s3.<region>.amazonaws.com/<object-key>`
     Example: `https://state-static-odisha01.s3.us-east-1.amazonaws.com/assets/logo.png`
     *(Legacy global format for `us-east-1`: `https://<bucket-name>.s3.amazonaws.com/<object-key>`)*
   - **Path-Style URL (Legacy / Programmatic Reconstruction)**:
     `https://s3.<region>.amazonaws.com/<bucket-name>/<object-key>`
     Example (`State Module 2`): `https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip`
     *(Notice: In path-style URLs, the bucket name appears **after the first `/`**, NOT before `.s3.`!)*
   - **S3 Static Website Endpoint URL (HTTP Only)**:
     `http://<bucket-name>.s3-website-<region>.amazonaws.com`
     Example: `http://state-static-odisha01.s3-website-us-east-1.amazonaws.com`
     *(Uses `-` instead of `.` in `s3-website-us-east-1`, supports `index.html`/`error.html` redirects, and does **NOT** support HTTPS directly without CloudFront!)*
3. **Multipart Upload Architecture (`District M2 B20` / `State M1 S1-20`)**:
   - Objects `> 100 MB` should (and `> 5 GB` **must**) be split into `5 MB–5 GB` chunks (up to `10,000` parts, max `5 TB` total). Each part uploads independently over parallel HTTPS streams directly from client to S3 using short-lived **Presigned URLs**, eliminating single-point proxy bottlenecks in EC2/ECS/Lambda.
   - Uncompleted multipart parts remain hidden in S3 storage (and **incur normal storage charges!**) until `complete-multipart-upload`, `abort-multipart-upload`, or an automated `AbortIncompleteMultipartUpload` [S3 Lifecycle](./s3-lifecycle.md) rule cleans them up.
4. **S3 Select (`District M2 B29`)**:
   - Executes read-only SQL `SELECT` filters (`CSV`, `JSON`, `Parquet`, optionally `GZIP`/`BZIP2` compressed) directly inside the S3 storage layer, returning only matching bytes over the wire. *(Note: Effective **July 25, 2024**, AWS discontinued `SelectObjectContent` access for **new** AWS accounts while retaining support for existing users; for new workloads use **Amazon Athena** or Parquet column projection).*

---

## 3. Prerequisites
- **AWS Account & IAM Role**: Access in **`us-east-1` (`N. Virginia`)** using `LabRole`, `HengHaTeamRole`, or administrative permissions.
- **Required IAM Permissions**:
  - Bucket setup: `s3:CreateBucket`, `s3:PutBucketOwnershipControls`, `s3:PutBucketPublicAccessBlock`, `s3:PutEncryptionConfiguration`, `s3:PutBucketCORS`, `s3:PutBucketLogging`, `s3:PutBucketPolicy`, `s3:PutBucketTagging`, `s3:PutLifecycleConfiguration`.
  - Data & Multipart ops: `s3:ListBucket` (on bucket ARN `arn:aws:s3:::<BUCKET>`), `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts`, `s3:ListBucketMultipartUploads` (on object ARN `arn:aws:s3:::<BUCKET>/*`).
  - KMS (if using `SSE-KMS`): `kms:GenerateDataKey`, `kms:Decrypt`.
- **Dependent Resources**: Target logging bucket (same Region `us-east-1`) for Server Access Logging; optional VPC S3 Gateway Endpoint (`vpce-...`) for private access.
- **Local Tools**: **AWS CLI v2** (`aws --version`), `curl`, `unzip`, `jq`, and Python `boto3` (if generating `UploadPart` presigned URLs from an application backend).

---

## 4. AWS Console: Complete Implementation

### Step 1–7: Create a Production Bucket with `BucketOwnerEnforced` & Core Hygiene
1. Open the AWS Management Console -> verify top-right Region is **`US East (N. Virginia) us-east-1`** -> search **S3** -> click **Create bucket**.
2. **General configuration**:
   - **AWS Region**: `US East (N. Virginia) us-east-1`.
   - **Bucket type**: **General purpose**.
   - **Bucket name**: Enter a globally unique lowercase DNS-safe name, e.g., `odisha-app-storage-<competitor-id>` *(avoid dots `.` to prevent TLS wildcard mismatches)*.
3. **Object Ownership**:
   - Select **ACLs disabled (recommended)** (`BucketOwnerEnforced`). *Why*: Guarantees the bucket owner always owns all objects uploaded by any AWS account or service and removes legacy ACL complexity.
4. **Block Public Access settings for this bucket**:
   - Keep **Block all public access** checked (`ON`) for private application buckets and CloudFront OAC origins.
   - *(Only for public S3 Static Website Hosting without CloudFront, such as `State Module 2`, uncheck the two bucket-policy blocks while keeping both ACL blocks checked).*
5. **Bucket Versioning**: Select **Enable** *(protects against overwrites and accidental deletions)*.
6. **Tags**: Add required cost/competition tags, e.g., `Key = env`, `Value = production` and `Key = owner`, `Value = <competitor-id>`.
7. **Default encryption**:
   - Keep **Amazon S3 managed keys (SSE-S3)** selected (`AES256`) and **Bucket Key = Enable** (or choose `SSE-KMS` with **Bucket Key = Enable** to cut KMS costs by up to 99%).
8. Click **Create bucket**.

### Step 8: Configure CORS (For Browser Direct Uploads / Cross-Origin Assets)
1. Open your bucket -> click the **Permissions** tab -> scroll to **Cross-origin resource sharing (CORS)** -> click **Edit**.
2. Paste a scoped CORS JSON array (never leave `AllowedOrigins: ["*"]` on buckets accepting `PUT`/`POST` uploads in production):
   ```json
   [
     {
       "AllowedHeaders": ["*"],
       "AllowedMethods": ["GET", "PUT", "POST", "HEAD"],
       "AllowedOrigins": ["https://app.example.com"],
       "ExposeHeaders": ["ETag", "x-amz-server-side-encryption"],
       "MaxAgeSeconds": 3000
     }
   ]
   ```
   *Why `ExposeHeaders: ["ETag"]`*: Browser JavaScript performing Multipart Uploads via Presigned URLs **cannot read the `ETag` response header** from S3 unless `ETag` is explicitly exposed in CORS, causing `complete-multipart-upload` to fail!
3. Click **Save changes**.

### Step 9: Enable Server Access Logging (`BucketOwnerEnforced` Compatible)
1. Create a second bucket in `us-east-1` named `odisha-app-logs-<competitor-id>` with **Block all public access = ON** and **ACLs disabled (`BucketOwnerEnforced`)**.
2. On the **logging bucket** (`odisha-app-logs-<competitor-id>`), go to **Permissions -> Bucket policy -> Edit** and grant the S3 Log Delivery service principal (`logging.s3.amazonaws.com`) permission to write logs strictly from your source bucket and account (see exact JSON in Section 5).
3. Return to your **source bucket** (`odisha-app-storage-<competitor-id>`) -> **Properties** tab -> scroll to **Server access logging** -> click **Edit**.
4. Select **Enable** -> **Destination**: browse and select `s3://odisha-app-logs-<competitor-id>/s3-access-logs/` -> **Save changes**.
   *Why dedicated target prefix/bucket*: Prevents infinite log recursion (logging a bucket into itself generates an endless cascade of log files and massive S3 bills!).

### Step 10: Upload Objects & Inspect / Fix `Content-Type` Headers
1. Open your bucket -> **Objects** tab -> **Upload** -> add files (`index.html`, `styles.css`, `logo.png`).
2. Before uploading, expand **Properties -> Metadata** to verify `Content-Type` (or upload via CLI `aws s3 sync` which auto-maps extensions).
3. After upload, click an object (e.g., `styles.css`) -> **Properties -> Metadata** -> verify `Key = Content-Type`, `Value = text/css`. If incorrect (e.g., `binary/octet-stream`), click **Edit** under Metadata and set the exact MIME type -> **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### Context Setup
```bash
export AWS_REGION="us-east-1"
export COMP_ID="<YOUR_COMPETITOR_ID>"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export BUCKET_NAME="odisha-app-storage-${COMP_ID}"
export LOG_BUCKET="odisha-app-logs-${COMP_ID}"
```
- **What it does**: Sets `us-east-1` context and dynamically resolves `<ACCOUNT_ID>` via STS without hardcoding credentials.

### 1. Create Bucket, Enforce `BucketOwnerEnforced`, BPA, Encryption & Versioning
```bash
# Create bucket in us-east-1 (DO NOT pass LocationConstraint for us-east-1!)
aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"

# Enforce BucketOwnerEnforced (ACLs disabled)
aws s3api put-bucket-ownership-controls \
  --bucket "$BUCKET_NAME" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'

# Enforce Block Public Access (all 4 flags true)
aws s3api put-public-access-block \
  --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Enable Default Encryption (SSE-S3 + Bucket Key)
aws s3api put-bucket-encryption \
  --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'

# Enable Versioning & Tags
aws s3api put-bucket-versioning --bucket "$BUCKET_NAME" --versioning-configuration Status=Enabled
aws s3api put-bucket-tagging --bucket "$BUCKET_NAME" \
  --tagging "TagSet=[{Key=env,Value=production},{Key=owner,Value=${COMP_ID}}]"
```
- **Parameters**:
  - `--bucket`: Target bucket name (`<BUCKET_NAME>`).
  - `--ownership-controls`: `BucketOwnerEnforced` rejects non-owner ACLs and centralizes ownership.
  - **Us-east-1 Pitfall**: Passing `--create-bucket-configuration LocationConstraint=us-east-1` fails with `InvalidLocationConstraint` because `us-east-1` is the legacy default endpoint!
- **Expected output (`create-bucket`)**:
  ```json
  {
      "Location": "/odisha-app-storage-<COMPETITOR_ID>"
  }
  ```

### 2. Path-Style URL Download (`State Module 2` Reconstruction) & `Content-Type` Upload
```bash
# Reconstruct path-style URL: https://s3.<region>.amazonaws.com/<bucket>/<folder>/<object>.<ext>
SRC_URL="https://s3.${AWS_REGION}.amazonaws.com/public-assets-<org>/mywebsite/package.zip"
curl -fSL "$SRC_URL" -o package.zip

# Upload directory preserving automatic MIME Content-Type detection (.html, .css, .js, .png)
aws s3 sync ./site-build/ "s3://${BUCKET_NAME}/" --region "$AWS_REGION"

# Fix a single object uploaded with wrong Content-Type (self-copy replacing metadata)
aws s3 cp "s3://${BUCKET_NAME}/styles.css" "s3://${BUCKET_NAME}/styles.css" \
  --metadata-directive REPLACE \
  --content-type "text/css" \
  --cache-control "max-age=86400" \
  --region "$AWS_REGION"
```
- **What it does**: Downloads source package via standard S3 path-style URL, syncs static assets with proper MIME headers, and fixes wrong MIME types in-place without re-uploading from disk (`--metadata-directive REPLACE`).

### 3. Configure CORS & Server Access Logging (ACLs-Disabled Modern Pattern)
```bash
# Apply CORS configuration
cat > cors.json << 'EOF'
{
  "CORSRules": [
    {
      "AllowedHeaders": ["*"],
      "AllowedMethods": ["GET", "PUT", "POST", "HEAD"],
      "AllowedOrigins": ["https://app.example.com"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
EOF
aws s3api put-bucket-cors --bucket "$BUCKET_NAME" --cors-configuration file://cors.json

# Create dedicated logging bucket with BucketOwnerEnforced & BPA ON
aws s3api create-bucket --bucket "$LOG_BUCKET" --region "$AWS_REGION"
aws s3api put-bucket-ownership-controls --bucket "$LOG_BUCKET" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'
aws s3api put-public-access-block --bucket "$LOG_BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Grant S3 Log Delivery service principal write access to target log bucket
cat > log-bucket-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ServerAccessLogsPolicy",
      "Effect": "Allow",
      "Principal": { "Service": "logging.s3.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${LOG_BUCKET}/s3-access-logs/*",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::${BUCKET_NAME}" },
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$LOG_BUCKET" --policy file://log-bucket-policy.json

# Enable Server Access Logging on source bucket
cat > logging.json << EOF
{
  "LoggingEnabled": {
    "TargetBucket": "${LOG_BUCKET}",
    "TargetPrefix": "s3-access-logs/"
  }
}
EOF
aws s3api put-bucket-logging --bucket "$BUCKET_NAME" --bucket-logging-status file://logging.json
```

### 4. Multipart Upload + Presigned URLs Workflow (`District M2 B20` / `State M1 S1-20`)
> **CLI vs. SDK Reality Check**: `aws s3 presign` in AWS CLI v2 generates presigned URLs **only for `GetObject`**! For mobile/browser clients uploading chunks directly to S3 via **`UploadPart` Presigned URLs**, your backend (Lambda/ECS/EC2) calls the AWS SDK (`boto3` `generate_presigned_url('upload_part', ...)` or AWS SDK v3 `getSignedUrl(client, new UploadPartCommand(...))`), while `aws s3api` drives the full server-side or test Multipart Upload lifecycle shown below.

```bash
# Step A: Initiate Multipart Upload (capture UPLOAD_ID)
UPLOAD_ID=$(aws s3api create-multipart-upload \
  --bucket "$BUCKET_NAME" \
  --key "uploads/mobile-video-5gb.mp4" \
  --content-type "video/mp4" \
  --checksum-algorithm SHA256 \
  --region "$AWS_REGION" \
  --query 'UploadId' --output text)
echo "Captured UPLOAD_ID: $UPLOAD_ID"

# Step B: Backend Python snippet generating a 15-minute Presigned URL for Part 1
python3 - << EOF
import boto3
s3 = boto3.client("s3", region_name="${AWS_REGION}")
url = s3.generate_presigned_url(
    ClientMethod="upload_part",
    Params={
        "Bucket": "${BUCKET_NAME}",
        "Key": "uploads/mobile-video-5gb.mp4",
        "UploadId": "${UPLOAD_ID}",
        "PartNumber": 1,
    },
    ExpiresIn=900,
)
print("Presigned Part 1 URL:", url)
EOF

# Step C: Upload parts via CLI (or mobile client HTTP PUT to Presigned URL)
# Create sample 6 MB split chunks (min part size = 5 MB except final part!)
dd if=/dev/urandom of=part1.bin bs=1M count=6
dd if=/dev/urandom of=part2.bin bs=1M count=4

ETAG1=$(aws s3api upload-part \
  --bucket "$BUCKET_NAME" \
  --key "uploads/mobile-video-5gb.mp4" \
  --part-number 1 \
  --body part1.bin \
  --upload-id "$UPLOAD_ID" \
  --query 'ETag' --output text)

ETAG2=$(aws s3api upload-part \
  --bucket "$BUCKET_NAME" \
  --key "uploads/mobile-video-5gb.mp4" \
  --part-number 2 \
  --body part2.bin \
  --upload-id "$UPLOAD_ID" \
  --query 'ETag' --output text)

# Step D: Complete Multipart Upload atomically
cat > parts.json << EOF
{
  "Parts": [
    { "ETag": ${ETAG1}, "PartNumber": 1 },
    { "ETag": ${ETAG2}, "PartNumber": 2 }
  ]
}
EOF
aws s3api complete-multipart-upload \
  --bucket "$BUCKET_NAME" \
  --key "uploads/mobile-video-5gb.mp4" \
  --upload-id "$UPLOAD_ID" \
  --multipart-upload file://parts.json \
  --region "$AWS_REGION"
```
- **Expected output (`complete-multipart-upload`)**: Returns `Location`, `Bucket`, `Key`, and final composite `ETag` (formatted `"<md5>-2"`, where `-2` indicates 2 parts).
- **Orphan Part Cleanup**: Always attach `AbortIncompleteMultipartUpload` (`DaysAfterInitiation: 7`) via Lifecycle so failed client uploads don't bill infinitely, or manually run `aws s3api abort-multipart-upload --bucket "$BUCKET_NAME" --key ... --upload-id "$UPLOAD_ID"`.

### 5. S3 Select Query (`District M2 B29`)
```bash
# Upload sample CSV
printf "id,department,salary\n1,cloud,95000\n2,sales,62000\n3,cloud,110000\n" > staff.csv
aws s3 cp staff.csv "s3://${BUCKET_NAME}/analytics/staff.csv"

# Run SQL filter directly inside S3 (returns only matching rows/columns)
aws s3api select-object-content \
  --bucket "$BUCKET_NAME" \
  --key "analytics/staff.csv" \
  --expression "SELECT s.id, s.salary FROM s3object s WHERE s.department = 'cloud'" \
  --expression-type SQL \
  --input-serialization '{"CSV":{"FileHeaderInfo":"USE"},"CompressionType":"NONE"}' \
  --output-serialization '{"CSV":{}}' \
  output-filtered.csv

cat output-filtered.csv
```
- **Expected output (`output-filtered.csv`)**:
  ```text
  1,95000
  3,110000
  ```
- **Real-World Note**: If `select-object-content` returns `AccessDenied` / feature unavailable in an AWS account created after July 25, 2024, execute the same SQL predicate pushdown via **Amazon Athena** over partitioned Parquet data in S3.

### 6. Modify, Presign Read URL & Cleanup
```bash
# Generate temporary 1-hour Presigned GET URL for private object sharing
aws s3 presign "s3://${BUCKET_NAME}/analytics/staff.csv" --expires-in 3600 --region "$AWS_REGION"

# Delete single object or recursively clean non-versioned objects
aws s3 rm "s3://${BUCKET_NAME}/analytics/staff.csv"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
Amazon S3 is a **continuously AWS-managed serverless regional storage platform**—there is **no EC2/RDS-style Start, Stop, or Reboot** state for buckets or objects.

| Lifecycle Operation | S3 Mechanism | Operational Effect |
|---|---|---|
| **Create** | `create-bucket` | Bucket metadata propagates across `us-east-1` within seconds; immediately accepts reads/writes. |
| **Configure / Modify** | `put-bucket-*` APIs | Updates Encryption, Versioning, Ownership, CORS, Logging, or Lifecycle rules live without downtime. |
| **Disable Access Temporarily** | Attach `Deny` Bucket Policy (`s3:*`) or enable all 4 **Block Public Access** flags | Immediately blocks client/public operations without deleting underlying data. |
| **Disable Features** | `delete-bucket-cors`, `put-bucket-logging` (empty `{}`), `put-bucket-versioning Status=Suspended` | Note: Versioning can only be **Suspended**, never turned off back to `Unversioned` once enabled! |
| **Delete** | Empty **all** objects, **all** noncurrent versions, **all** delete markers, and **abort** multipart uploads -> `delete-bucket` | Bucket deletion fails with `BucketNotEmpty` if even 1 delete marker or orphan multipart upload remains. Bucket names may take time before becoming available globally again. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart TB
    Mobile["Mobile / Web Client"] -->|"1. Request Upload URLs"| API["API Gateway + Lambda"]
    API -->|"2. CreateMultipartUpload + Presigned Part URLs"| S3["Amazon S3 Bucket (CORS + BucketOwnerEnforced)"]
    Mobile -->|"3. Parallel HTTPS PUT Parts (ETag + SHA256)"| S3
    S3 -->|"4. S3 Event Notification (ObjectCreated)"| SQS["Amazon SQS + Lambda Processor"]
    Edge["CloudFront CDN (OAC)"] -->|"5. Private Origin GetObject"| S3
    VPCApp["Private EC2 / ECS Fargate"] -->|"6. Private Traffic via Gateway VPCE (Free)"| S3
```

### Integration 1: Mobile Client -> API Gateway/Lambda -> S3 Multipart Presigned Uploads (`District M2 B20`, `State M1 S1-20`)
- **Purpose**: Offload 5 GB+ client uploads directly to S3 in parallel chunks while authenticating users in Lambda without buffering gigabytes inside Lambda memory/NAT.
- **Prerequisites**: Target S3 bucket (`BucketOwnerEnforced`, `AbortIncompleteMultipartUpload` lifecycle rule = `7` days), CORS configured (with `ExposeHeaders: ["ETag"]` for browser clients).
- **IAM Permissions**: Lambda execution role needs `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` on `arn:aws:s3:::<BUCKET>/*` (and `kms:GenerateDataKey` if `SSE-KMS` is enabled—note: SSE-KMS presigned URLs require passing encryption parameters or bucket default encryption!).
- **Network & Security**: Direct TLS 1.2+ HTTPS (`TCP 443`) to S3 regional endpoint; presigned URLs expire quickly (`15 min`), scope exact `Key` and `PartNumber`, and enforce `Content-MD5` / `SHA256` checksums.
- **Testing & Troubleshooting**: Use `curl -X PUT -T part1.bin "<PRESIGNED_URL>" -i` and inspect response headers for `200 OK` and `ETag`. If `SignatureDoesNotMatch` occurs, verify headers sent in `PUT` match signed headers and check Lambda clock/IAM STS token lifetime (remember STS temporary credentials expire early if `ExpiresIn` exceeds remaining role session lifetime!).

### Integration 2: Amazon CloudFront + S3 Origin Access Control (OAC) (`District M2 B02/B10`, `State M1 S1-02`)
- **Purpose**: Serve global static websites and media over HTTPS at low latency while keeping **S3 Block Public Access = ON** (`BlockPublicPolicy=true`).
- **Prerequisites**: Private S3 bucket (`Block all public access = ON`), CloudFront distribution using **S3 REST regional endpoint** (`<bucket>.s3.us-east-1.amazonaws.com` — **NOT** the `-website-` endpoint!).
- **Security**: OAC uses SigV4 signing (`cloudfront.amazonaws.com` service principal) constrained by `aws:SourceArn` matching the exact CloudFront distribution ARN.
- **Testing**: Direct S3 URL returns `403 AccessDenied`, while `https://<dist>.cloudfront.net/index.html` returns `200 OK` with `X-Cache: Hit from cloudfront`.

### Integration 3: Private VPC Workload -> S3 Gateway Endpoint (`District M2 B15`, `State M1 S1-15`)
- **Purpose**: Route S3 traffic privately over the AWS backbone at `$0.00/GB` (bypassing NAT `$0.045/GB`) and block credential exfiltration from outside the VPC.
- **Setup & Testing**: Create `com.amazonaws.us-east-1.s3` **Gateway Endpoint** in [Amazon VPC Endpoints](../02-Networking/vpc-endpoints.md), bind to private subnet Route Tables, and attach a Bucket Policy denying requests where `aws:SourceVpce != "<VPCE_ID>"`.

---

## 8. Security and Encryption
- **Encryption at Rest**:
  - **`SSE-S3` (`AES256`)**: Free, AWS-managed keys rotated automatically by Amazon S3. Applied by default to all new buckets since Jan 2023. Ideal for static assets, logs, and cost-sensitive competition workloads.
  - **`SSE-KMS`**: Uses AWS KMS CMKs (AWS-managed `aws/s3` or Customer-Managed Key `CMK`) giving CloudTrail audit trails of every `Decrypt`/`GenerateDataKey` call and dual Key Policy + IAM authorization. **Always enable S3 Bucket Keys (`BucketKeyEnabled: true`)** with `SSE-KMS` to generate short-lived bucket-level keys inside S3, cutting KMS API request costs by up to **99%**!
  - **`SSE-C`**: Customer provides raw AES-256 key in every HTTPS header (never stored by S3; losing key = permanent data loss).
- **Encryption in Transit (TLS)**: S3 accepts both HTTP and HTTPS on REST endpoints unless explicitly blocked. Always enforce TLS 1.2+ via a Bucket Policy `Deny` on `"Bool": {"aws:SecureTransport": "false"}`!
- **Public Access Prevention & Ownership**: Keep **Block Public Access** ON (`BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets = true`) and **`BucketOwnerEnforced`** enabled on every non-website bucket.
- **CLI Commands (Enforce `SSE-KMS` + Bucket Key + TLS-Only Policy)**:
  ```bash
  aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" \
    --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"<KMS_KEY_ARN>"},"BucketKeyEnabled":true}]}'

  cat > tls-policy.json << EOF
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyInsecureHTTPTransport",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:*",
        "Resource": ["arn:aws:s3:::${BUCKET_NAME}", "arn:aws:s3:::${BUCKET_NAME}/*"],
        "Condition": { "Bool": { "aws:SecureTransport": "false" } }
      }
    ]
  }
  EOF
  aws s3api put-bucket-policy --bucket "$BUCKET_NAME" --policy file://tls-policy.json
  ```

### Security Checklist
- **[Mandatory]** Enable **Block Public Access (all 4 flags)** on all private buckets and CloudFront OAC origins (never disable BPA globally just to fix a `403` error).
- **[Mandatory]** Enforce **`BucketOwnerEnforced`** (`ACLs disabled`) so bucket policies and IAM govern 100% of access without cross-account ACL ownership bugs.
- **[Mandatory]** Keep Default Encryption enabled (`SSE-S3` or `SSE-KMS` with **Bucket Key = true**) and enforce **TLS in transit (`aws:SecureTransport: false -> Deny`)** via Bucket Policy.
- **[Recommended]** Enable **S3 Versioning** and configure a Lifecycle rule aborting incomplete multipart uploads after `7` days (`AbortIncompleteMultipartUpload`).
- **[Recommended]** Restrict private data buckets via **S3 VPC Gateway Endpoint** (`aws:SourceVpce`) and enable **Server Access Logging** to an isolated logging bucket.
- **[Optional]** Enable **S3 Object Lock** (WORM compliance) or **MFA Delete** for immutable forensic/audit archives.
- **[Competition-Specific]** In **State Module 2**, keep `BlockPublicAcls=true` and `IgnorePublicAcls=true` ON even when enabling public static website `s3:GetObject` Bucket Policy, and keep IAM untouched (`LabRole` only!). In **WSC2024 Day 1 & Day 2**, always configure **Encryption**, **Versioning**, and **Lifecycle** on your S3 bucket for automated CIS marks!

---

## 9. Monitoring
| Telemetry Source | Metrics / Events | Purpose & Alerting |
|---|---|---|
| **Amazon CloudWatch (`AWS/S3`)** | `BucketSizeBytes`, `NumberOfObjects` (Daily Storage Metrics, free); **Request Metrics** (opt-in paid, 1-min granularity: `AllRequests`, `4xxErrors`, `5xxErrors`, `FirstByteLatency`, `BytesUploaded`) | Track bucket growth, detect sudden spikes in `4xxErrors` (misconfigured policies/presigned expirations) or `5xxErrors`. |
| **S3 Server Access Logs** | Detailed text logs (`requester`, `operation`, `key`, `http_status`, `error_code`, `bytes_sent`, `tls_version`) | Forensic request-level auditing (free feature—pay only for log storage in `$LOG_BUCKET`). |
| **AWS CloudTrail** | **Management Events** (free: `CreateBucket`, `PutBucketPolicy`, `DeleteBucketPublicAccessBlock`) + **Data Events** (opt-in paid: `GetObject`, `PutObject`, `DeleteObject`) | Detect tampering with BPA/bucket policies; alarm via EventBridge/CloudWatch Metric Filter on `PutBucketPublicAccessBlock`! |
| **S3 Storage Lens** | Account/Organization-wide dashboard showing unencrypted buckets, incomplete multipart upload bytes, noncurrent version bloat, and BPA gaps | Built-in free default dashboard identifying wasted storage and Cost Ratio `[CR]` leaks immediately. |

---

## 10. Verification

### Console Checks
1. **S3 -> Bucket -> Properties**: Confirm **AWS Region = `us-east-1`**, **Versioning = Enabled**, **Default encryption = Enabled (`SSE-S3` or `SSE-KMS` + Bucket Key)**, and **Server access logging = Enabled** pointing to `$LOG_BUCKET`.
2. **S3 -> Bucket -> Permissions**: Confirm **Object Ownership = Bucket owner enforced** and **Block public access** matches intended security posture.

### CLI Verification Suite
```bash
# 1. Verify ownership, BPA, encryption, versioning, logging, CORS, and tagging
aws s3api get-bucket-ownership-controls --bucket "$BUCKET_NAME"
aws s3api get-public-access-block --bucket "$BUCKET_NAME"
aws s3api get-bucket-encryption --bucket "$BUCKET_NAME"
aws s3api get-bucket-versioning --bucket "$BUCKET_NAME"
aws s3api get-bucket-logging --bucket "$BUCKET_NAME"
aws s3api get-bucket-cors --bucket "$BUCKET_NAME"
aws s3api get-bucket-tagging --bucket "$BUCKET_NAME"

# 2. Verify object Content-Type & Encryption headers
aws s3api head-object --bucket "$BUCKET_NAME" --key "index.html" \
  --query '{ContentType:ContentType,SSE:ServerSideEncryption,Size:ContentLength,ETag:ETag}'

# 3. Verify no dangling incomplete multipart uploads exist
aws s3api list-multipart-uploads --bucket "$BUCKET_NAME"

# 4. Verify TLS enforcement (HTTP must fail with 403 AccessDenied!)
curl -I "http://${BUCKET_NAME}.s3.${AWS_REGION}.amazonaws.com/index.html"
```
- **Expected Output (`head-object`)**:
  ```json
  {
      "ContentType": "text/html",
      "SSE": "AES256",
      "Size": 1842,
      "ETag": "\"9b2cf535f27731c974343645a3985328\""
  }
  ```
- **Failure Indicators**: `ContentType` = `binary/octet-stream` (broken CSS/HTML browser rendering); `list-multipart-uploads` returns stale uploads (leaking hidden storage fees); `get-public-access-block` returns `NoSuchPublicAccessBlockConfiguration` on private buckets.

---

## 11. Troubleshooting

### Scenario 1: Browser Downloads `index.html` or Ignores `styles.css` (`Content-Type` Mismatch)
- **Symptom**: Static site loads raw HTML without CSS styling, or clicking a page triggers a file download instead of rendering in Chrome/Edge. Browser DevTools console logs: `Refused to apply style ... because its MIME type ('binary/octet-stream') is not a supported stylesheet MIME type`.
- **Diagnosis**: Object was uploaded with missing or `binary/octet-stream` / `application/octet-stream` `Content-Type` metadata.
- **Diagnostic Command**:
  ```bash
  aws s3api head-object --bucket "$BUCKET_NAME" --key "assets/styles.css" --query 'ContentType'
  ```
- **Root Cause**: Custom scripts or `aws s3 cp` from a system without MIME extensions defaulted metadata to `binary/octet-stream`.
- **Fix**: Replace metadata in-place with `--metadata-directive REPLACE`:
  ```bash
  aws s3 cp "s3://${BUCKET_NAME}/assets/styles.css" "s3://${BUCKET_NAME}/assets/styles.css" \
    --metadata-directive REPLACE --content-type "text/css"
  ```
- **Verification**: `head-object` returns `"text/css"`, and `curl -I` shows `Content-Type: text/css`.

### Scenario 2: Cross-Account / Service PutObject Fails with `AccessControlListNotSupported`
- **Symptom**: Application or AWS service returns `400 Bad Request: AccessControlListNotSupported: The bucket does not allow ACLs`.
- **Diagnosis**: Target bucket has **`BucketOwnerEnforced`** (`ACLs disabled`), while the client code still passes `--acl public-read` or `x-amz-acl: bucket-owner-full-control` / `private`.
- **Diagnostic Command**:
  ```bash
  aws s3api get-bucket-ownership-controls --bucket "$BUCKET_NAME"
  ```
- **Root Cause**: Client SDK/CLI still sets an ACL header that is prohibited under modern `BucketOwnerEnforced`.
- **Fix**: Remove the `--acl` parameter from the client `PutObject` call and grant permissions strictly through the **Bucket Policy** or **IAM Role** (for S3 Server Access Logging, use `logging.s3.amazonaws.com` Bucket Policy instead of legacy `LogDelivery` ACLs!). *Never revert `BucketOwnerEnforced` unless legacy third-party tooling cannot be modified.*
- **Verification**: Re-run `aws s3 cp` without `--acl` and confirm `200 OK` + ownership belongs to bucket account.

### Scenario 3: Presigned Multipart Upload Fails in Browser with CORS or Missing `ETag` Error
- **Symptom**: Browser `PUT` to S3 presigned URL fails with `No 'Access-Control-Allow-Origin' header` OR upload succeeds yet JavaScript receives `null` when reading `response.headers.get('ETag')`, breaking `CompleteMultipartUpload`.
- **Diagnosis**: Missing S3 CORS rule (`PUT` method / origin mismatch) or missing `"ETag"` in `ExposeHeaders`.
- **Diagnostic Command**:
  ```bash
  aws s3api get-bucket-cors --bucket "$BUCKET_NAME"
  curl -i -X OPTIONS "https://${BUCKET_NAME}.s3.${AWS_REGION}.amazonaws.com/" \
    -H "Origin: https://app.example.com" \
    -H "Access-Control-Request-Method: PUT"
  ```
- **Root Cause**: Browsers block cross-origin `PUT` preflight without explicit `AllowedMethods: ["PUT"]`, and browsers hide non-safelisted headers like `ETag` unless listed in `ExposeHeaders`.
- **Fix**: Add `"PUT"` to `AllowedMethods`, match exact scheme+host in `AllowedOrigins`, and add `"ETag"` to `ExposeHeaders` via `put-bucket-cors`.
- **Verification**: `OPTIONS` preflight returns `200 OK` with `Access-Control-Allow-Methods: GET, PUT, POST, HEAD` and `Access-Control-Expose-Headers: ETag`.

### Scenario 4: `SignatureDoesNotMatch` or Premature Expiration on Presigned URLs
- **Symptom**: Client receives `403 Forbidden: Request has expired` or `SignatureDoesNotMatch` despite generating a 6-hour presigned URL.
- **Diagnosis**: Backend generated presigned URL using **temporary IAM Role STS credentials** (Lambda/EC2 Instance Profile) whose underlying STS token expired before the URL expiration, OR client added unsigned headers (`Content-Type`, `x-amz-acl`) not included in signature calculation.
- **Diagnostic Command**:
  ```bash
  aws sts get-caller-identity
  ```
- **Root Cause**: S3 enforces the **earliest** expiration between the presigned `ExpiresIn` and the signing IAM Role STS session expiry (~1h for Lambda, ~6h max for role sessions); any unsigned header modification breaks SigV4 HMAC.
- **Fix**: Keep presigned URL lifetimes short (`<= 15 minutes` for uploads), ensure backend signs exact `ContentType` if client sends it, and ensure client sends zero extra un-signed `x-amz-*` headers.
- **Verification**: `curl -X PUT` with exact signed headers succeeds with `200 OK`.

### Scenario 5: Bucket Deletion Fails with `BucketNotEmpty` Despite `aws s3 rm --recursive`
- **Symptom**: Running `aws s3api delete-bucket` fails with `An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty`.
- **Diagnosis**: Bucket has Versioning enabled (`aws s3 rm` only inserts **Delete Markers**!), or has **incomplete multipart uploads** lingering.
- **Diagnostic Commands**:
  ```bash
  aws s3api list-object-versions --bucket "$BUCKET_NAME" --query '{Versions:length(Versions),DeleteMarkers:length(DeleteMarkers)}'
  aws s3api list-multipart-uploads --bucket "$BUCKET_NAME"
  ```
- **Root Cause**: Delete markers, noncurrent object versions, and uncompleted multipart chunks still occupy the bucket.
- **Fix**: Permanently delete every version and delete marker (Section 12) and abort any active multipart uploads before calling `delete-bucket`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Dimension | Approximate Rate (`us-east-1`) | Billing Trap / Optimization |
|---|---|---|
| **Storage (GB-month)** | Varies by tier (`$0.023` Standard down to `$0.00099` Deep Archive) | **Trap**: Orphan incomplete multipart uploads & unbounded noncurrent versions accumulate silently -> enable `AbortIncompleteMultipartUpload` (`7d`) + `NoncurrentVersionExpiration`! |
| **API Requests** | `PUT/COPY/POST/LIST`: `$0.005 / 1,000` req; `GET/SELECT`: `$0.0004 / 1,000` req | **Trap**: Listing millions of objects or polling S3 in tight loops spikes request charges; use S3 Event Notifications instead of polling! |
| **Data Transfer Out (Internet)** | First `100 GB/mo` free (account-wide aggregate), then `$0.09/GB` (`IN` is `$0.00`) | **Optimization**: Front S3 with **CloudFront** (`1 TB/mo` free egress) and use free **S3 VPC Gateway Endpoints** inside VPCs (`$0.00/GB` vs NAT `$0.045/GB`). |
| **KMS API Requests (`SSE-KMS`)** | `$0.03 / 10,000` KMS requests | **Optimization**: Always enable **S3 Bucket Keys** (`BucketKeyEnabled: true`) to slash KMS fees up to `99%`! |

### Safe Dependency-Ordered Cleanup
```bash
# 1. Disable server access logging first so logs stop arriving
aws s3api put-bucket-logging --bucket "$BUCKET_NAME" --bucket-logging-status '{}'

# 2. Abort all incomplete multipart uploads
aws s3api list-multipart-uploads --bucket "$BUCKET_NAME" --query 'Uploads[].[Key,UploadId]' --output text | \
while read -r KEY UID; do
  [ -n "$UID" ] && aws s3api abort-multipart-upload --bucket "$BUCKET_NAME" --key "$KEY" --upload-id "$UID"
done

# 3. Delete ALL object versions and delete markers permanently
python3 - << EOF
import boto3
s3 = boto3.resource("s3", region_name="us-east-1")
bucket = s3.Bucket("${BUCKET_NAME}")
bucket.object_versions.delete()
EOF

# 4. Delete the now-empty bucket
aws s3api delete-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
```

---

## 13. Competition Quick Notes
- **`State Module 2` Path-Style URL Reconstruction**:
  - Hints: Region `us-east-1`, Bucket `public-assets-<org>`, Folder `mywebsite`, File `package`, Type `.zip` -> **`https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip`**.
  - Target bucket **`state-static-<competitor-id>`**: `BucketOwnerEnforced` + keep ACL blocks `true` (only disable the 2 bucket-policy BPA flags for public static website) + `SSE-S3` + **Versioning** + **`assets/` -> `STANDARD_IA` at 30 days** + tags `env=state-level`, `owner=<competitor-id>` + **valid MIME `Content-Type` headers** + **NO IAM edits beyond `LabRole`**!
- **`District M2 B20` / `State M1 S1-20` (5 GB Mobile Uploads)**: Always choose **Multipart Upload with Presigned URLs** (`create-multipart-upload` -> presigned `upload_part` URLs -> parallel part upload + SHA-256/MD5 checksums -> `complete-multipart-upload`).
- **`District M2 B29` (Filter Large CSV/JSON)**: Choose **S3 Select** (`select-object-content`) for single-object server-side filtering (and remember Amazon Athena for modern/new accounts).
- **`WSC2024 Day 1 & Day 2` Automated S3 Marks**: Ensure your S3 bucket in `us-east-1` has **Encryption** (`1.00`), **Versioning** (`0.50`), **Lifecycle Configuration** (`0.50` Day 1 / **`2.00` Day 2!**), **S3 Gateway Endpoint** (`0.50`), and **GuardDuty Finding Export / ALB Access Logs** pointing to S3 (`1.00–2.00`)!
- **Golden CLI One-Liner (Verify Hygiene Fast)**:
  `aws s3api get-bucket-encryption --bucket $B && aws s3api get-bucket-versioning --bucket $B && aws s3api get-public-access-block --bucket $B`

---

## 14. Official References
- [Amazon S3 User Guide — What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Controlling Ownership of Objects (`BucketOwnerEnforced`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)
- [Virtual Hosting of Buckets (Virtual-Hosted vs Path-Style URLs)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html)
- [Uploading and Copying Objects Using Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Using Presigned URLs (`GetObject` & `UploadPart`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Cross-Origin Resource Sharing (CORS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html)
- [Enabling Amazon S3 Server Access Logging (`logging.s3.amazonaws.com`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-server-access-logging.html)
- [AWS CLI Reference — `s3api`](https://docs.aws.amazon.com/cli/latest/reference/s3api/index.html)
