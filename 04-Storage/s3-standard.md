# Amazon S3 Standard

## 1. Introduction
**Amazon S3 Standard** (`StorageClass = STANDARD`) is the default general-purpose object storage class in Amazon S3, engineered for **frequently accessed, latency-sensitive ("hot") data**. Every object written without an explicit `--storage-class` header lands automatically in S3 Standard, providing **single-digit millisecond first-byte latency**, high request throughput, **99.999999999% (11 nines) of durability** across **at least three Availability Zones (AZs)**, and **99.99% designed availability** backed by the **Amazon S3 Availability SLA (99.9%)**.

### Object Storage vs. Block Storage (`District M1 A09`)
A foundational cloud architecture distinction tested directly in **IndiaSkills 2025 District Level Module 1 (`A09`)** is choosing between **Object Storage (S3 Standard)** and **Block Storage (Amazon EBS)**:

| Dimension | Object Storage (Amazon S3 Standard) | Block Storage (Amazon EBS `gp3`/`io2`) | File Storage (Amazon EFS / FSx) |
|---|---|---|---|
| **Abstraction** | Immutable objects (`Key + Payload + Rich Metadata`) inside flat buckets | Fixed-size raw disk blocks (`512B/4KB` sectors) formatted with ext4/XFS/NTFS | Shared hierarchical POSIX/SMB directories and files |
| **Access Protocol** | **HTTPS/REST API** (`GET`, `PUT`, `DELETE`, `HEAD`) anywhere via endpoint | Attached directly via NVMe/Nitro virtualization to **EC2 instance(s)** | Network mount over **NFSv4** (`TCP 2049`) or **SMB** (`TCP 445`) |
| **Availability Scope** | **Regional (>= 3 AZs)** automatically replicated | **Single AZ** (must match attached EC2 AZ; Multi-Attach `io2` same-AZ only) | Regional Multi-AZ (`EFS Standard`) or Single-AZ (`EFS One Zone`) |
| **Modification Model** | **Immutable** (modifying 1 byte rewrites the whole object / creates a new version) | **In-place random read/write** (sub-millisecond block updates) | **In-place POSIX file/byte locking** across concurrent hosts |
| **Best Use Cases** | Web assets, user uploads, backups, data lakes, container layers, static sites | OS boot volumes, transactional RDBMS (PostgreSQL/MySQL), Kafka logs | Shared CMS media (`wp-content`), multi-node app configs, HPC scratch |

### Real-World & Competition Use Cases
- **Active Web, Mobile & CDN Origins (`State Module 2`, `District M2 B02/B10`)**: Serving active HTML, CSS, JavaScript, images, and downloadable packages (such as `state-static-<competitor-id>` objects during their initial `< 30 day` hot window and `< 128 KB` files permanently).
- **Short-Lived Build Artifacts & ETL Staging (`WSC2024 Day 1 & Day 2`)**: Storing `DataProcessingAPP`, `DataExtractionAPP`, CI/CD build bundles, and transient processing chunks deleted within `7–30 days`.
- **Small Object Workloads (`< 128 KB`)**: IoT telemetry payloads, JSON configs, thumbnails, and icons where Infrequent Access (`128 KB` billing floor) or Intelligent-Tiering (`128 KB` minimum monitoring eligibility) provide zero savings.

### Advantages vs. Disadvantages
| Advantages | Disadvantages / Limitations |
|---|---|
| **Zero minimum storage duration** (delete after 1 minute with zero penalty) | Highest monthly per-GB storage price among general S3 tiers (`$0.023/GB-mo` in `us-east-1`) |
| **Zero minimum billable object size** (a `2 KB` JSON file bills strictly for `2 KB`) | Not cost-optimal for cold backups or logs rarely read after `30–90` days |
| **Zero per-GB retrieval fee** (reads pay only `$0.0004/1,000 GET` + any external egress) | Not mountable as a native POSIX OS block disk (`EBS`) or shared NFS directory (`EFS`) |
| **Highest availability (`99.99%` designed) & Multi-AZ resilience (`>= 3 AZs`)** | Higher `PUT` request fee than Glacier Bulk? No, standard API pricing applies; still costlier than IA/Glacier for idle TB storage |

### When to Use vs. When NOT to Use
- **Use S3 Standard** when data is accessed **more than once a month**, lives **fewer than 30 days**, consists largely of objects **smaller than `128 KB`**, or serves high-concurrency web/analytics/CDN workloads requiring maximum `99.99%` availability.
- **Do NOT use S3 Standard** indefinitely for aging application logs, compliance backups, or static assets rarely read after 30 days—transition qualifying `>= 128 KB` objects via [S3 Lifecycle](./s3-lifecycle.md) to [S3 Standard-IA](./s3-standard-ia-and-one-zone-ia.md), [S3 Intelligent-Tiering](./s3-intelligent-tiering.md), or [S3 Glacier](./s3-glacier-and-deep-archive.md).

---

## 2. Architecture

### Multi-AZ Synchronous Durability & Request Scaling Flow
```mermaid
flowchart TB
    Client["Client / CloudFront OAC / VPC Endpoint"] -->|"TLS 1.2+ PutObject / GetObject"| Router["S3 Regional Front End (us-east-1)"]
    Router -->|"Prefix Hash Partitioning (3500 PUT / 5500 GET RPS per Prefix)"| Partition["S3 Index & Partition Layer"]
    Partition -->|"Encrypt (SSE-S3 / SSE-KMS) + Erasure Coding"| Erasure["Data Shards + Parity Shards"]
    Erasure -->|"Synchronous Multi-AZ Commit before 200 OK"| AZ1["Availability Zone A"]
    Erasure -->|"Synchronous Multi-AZ Commit before 200 OK"| AZ2["Availability Zone B"]
    Erasure -->|"Synchronous Multi-AZ Commit before 200 OK"| AZ3["Availability Zone C"]
```

### Internal Mechanics
1. **11 Nines (`99.999999999%`) Durability Guarantee**:
   - Before S3 returns `HTTP 200 OK` on a `PutObject` request, S3 writes redundant erasure-coded shards across devices in **at least 3 physically separated Availability Zones** inside `us-east-1`.
   - Even the **simultaneous loss of an entire Availability Zone** plus an additional drive failure leaves S3 Standard objects completely intact and readable with **zero data loss**, plus continuous background checksum scrubbing repairs bit-rot silently.
2. **Designed Availability (`99.99%`) vs. Availability SLA (`99.9%`)**:
   - **Designed Availability**: `99.99%` over a given year (under ~52 minutes of potential edge/routing turbulence annually).
   - **AWS Availability SLA**: Financially backed monthly uptime commitment—`10%` service credit if Monthly Uptime `< 99.9%`, `25%` credit if `< 99.0%`, and `100%` credit if `< 95.0%`.
3. **Automatic Prefix Partitioning & High-Throughput Scaling**:
   - Each partitioned prefix in an S3 bucket supports at least **`3,500 PUT/COPY/POST/DELETE`** and **`5,500 GET/HEAD` requests per second** natively with no random hash prefix tricks required anymore—S3 auto-splits hot prefixes dynamically as traffic scales across **unlimited prefixes**.
   - **Strong Read-After-Write Consistency**: Immediately after a `200 OK` `PUT` (new object or overwrite) or `DELETE`, every subsequent `GET`, `HEAD`, and `LIST` across all AZs reflects the exact latest state.

---

## 3. Prerequisites
- **AWS Account & Region**: `us-east-1` (`N. Virginia`) using `LabRole`, `HengHaTeamRole`, or IAM role with S3 bucket/object permissions.
- **Required IAM Permissions**: `s3:CreateBucket`, `s3:PutObject`, `s3:GetObject`, `s3:HeadObject`, `s3:ListBucket`, `s3:CopyObject`, `s3:PutBucketVersioning`, `s3:PutEncryptionConfiguration`, `s3:PutBucketPublicAccessBlock`, `s3:PutBucketOwnershipControls`.
- **Dependent Resources**: Target S3 General Purpose bucket (note: Directory buckets belong to S3 Express One Zone, not S3 Standard).
- **Local Tools**: AWS CLI v2 (`aws --version`), `curl`, `jq`.

---

## 4. AWS Console: Complete Implementation

### Step 1–5: Create Bucket & Verify S3 Standard Upload
1. Open AWS Console -> confirm Region = **`US East (N. Virginia) us-east-1`** -> search **S3** -> click **Create bucket**.
2. Enter **Bucket name** (e.g., `hot-app-assets-<competitor-id>`), **Bucket type = General purpose**, **Object Ownership = ACLs disabled (`BucketOwnerEnforced`)**, **Block all public access = ON**, **Bucket Versioning = Enable**, and **Default encryption = `SSE-S3`** -> click **Create bucket**.
3. Open the newly created bucket -> click **Objects** tab -> **Upload** -> **Add files** (e.g., `app-config.json` and `hero-banner.png`).
4. Expand the **Properties** accordion at the bottom of the Upload page -> locate **Storage class** -> confirm **`Standard`** (`Frequently accessed data (more than once a month) with milliseconds access`) is selected by default.
   *Why verify*: Accidentally selecting `Standard-IA` during manual Console upload triggers a **30-day minimum duration charge** and **128 KB minimum object size floor** on tiny files!
5. Click **Upload**.
6. To verify or convert an existing object's storage class back to **Standard** (for example, after restoring a Glacier object or reverting an IA test):
   - Open the object -> click **Properties** tab -> **Storage class** -> click **Edit** -> select **Standard** -> click **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### Set Context & Create Standard Bucket
```bash
export AWS_REGION="us-east-1"
export COMP_ID="<YOUR_COMPETITOR_ID>"
export BUCKET_NAME="hot-app-assets-${COMP_ID}"

aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
aws s3api put-bucket-ownership-controls --bucket "$BUCKET_NAME" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'
aws s3api put-public-access-block --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-versioning --bucket "$BUCKET_NAME" --versioning-configuration Status=Enabled
aws s3api put-bucket-tagging --bucket "$BUCKET_NAME" \
  --tagging "TagSet=[{Key=env,Value=production},{Key=owner,Value=${COMP_ID}}]"
```
- **What it does**: Provisions a hardened General Purpose S3 bucket in `us-east-1` where all uploaded objects default to `STANDARD` storage class.

### Upload Objects Explicitly as `STANDARD`, Inspect Metadata & Convert Storage Class
```bash
# Create tiny (<128 KB) JSON config and active image payload
echo '{"featureFlag":true,"region":"us-east-1"}' > config.json

# Upload explicitly specifying --storage-class STANDARD (also the default)
aws s3 cp config.json "s3://${BUCKET_NAME}/config/config.json" \
  --storage-class STANDARD \
  --content-type "application/json" \
  --region "$AWS_REGION"

# Upload via s3api put-object to capture VersionId & ETag directly
VERSION_ID=$(aws s3api put-object \
  --bucket "$BUCKET_NAME" \
  --key "config/app-v2.json" \
  --body config.json \
  --storage-class STANDARD \
  --content-type "application/json" \
  --region "$AWS_REGION" \
  --query 'VersionId' --output text)
echo "Uploaded VersionId: $VERSION_ID"

# Verify StorageClass via head-object (note: AWS omits StorageClass field or returns null/STANDARD for default STANDARD!)
aws s3api head-object \
  --bucket "$BUCKET_NAME" \
  --key "config/app-v2.json" \
  --query '{Size:ContentLength,StorageClass:StorageClass,SSE:ServerSideEncryption,VersionId:VersionId}'
```
- **Critical Output Nuance**: In `head-object` and `list-objects-v2`, AWS S3 often returns `"StorageClass": null` (omitted in `head-object` JSON) when an object is in `STANDARD`, whereas `list-objects-v2` explicitly displays `"StorageClass": "STANDARD"`.
- **Expected output (`list-objects-v2`)**:
  ```bash
  aws s3api list-objects-v2 --bucket "$BUCKET_NAME" --query 'Contents[].{Key:Key,Size:Size,Class:StorageClass}'
  ```
  ```json
  [
      {
          "Key": "config/app-v2.json",
          "Size": 41,
          "Class": "STANDARD"
      },
      {
          "Key": "config/config.json",
          "Size": 41,
          "Class": "STANDARD"
      }
  ]
  ```

### Convert an Existing Object Back to `STANDARD` & Cleanup
```bash
# Promote an object from STANDARD_IA back to STANDARD via server-side copy
aws s3 cp "s3://${BUCKET_NAME}/config/config.json" "s3://${BUCKET_NAME}/config/config.json" \
  --storage-class STANDARD \
  --metadata-directive COPY \
  --region "$AWS_REGION"

# Delete test object (inserts DeleteMarker since Versioning is enabled)
aws s3 rm "s3://${BUCKET_NAME}/config/config.json" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
S3 Standard has **no server Start/Stop/Reboot lifecycle**—storage capacity allocates dynamically on the first `PutObject` and scales horizontally without warm-up or provisioned capacity reservations.

| Action | Trigger | Behavior in S3 Standard |
|---|---|---|
| **Create / Activate** | `PutObject` (default or `--storage-class STANDARD`) | Object immediately commits synchronously across `>= 3` AZs; zero provisioning wait. |
| **Modify / Overwrite** | `PutObject` to same key | Creates a brand-new immutable object version (`VersionId`) if versioning is enabled; no partial byte edits. |
| **Transition Out** | S3 Lifecycle rule or `CopyObject --storage-class ...` | Can transition to `STANDARD_IA`, `ONEZONE_IA`, `INTELLIGENT_TIERING`, `GLACIER_IR`, `GLACIER`, or `DEEP_ARCHIVE` after minimum day rules (e.g., `>= 30` days for IA). |
| **Delete** | `DeleteObject` | Zero early-deletion penalty regardless of age (`0` days minimum!). |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Users["Global Users"] -->|"HTTPS GET"| CF["Amazon CloudFront (OAC + CachingOptimized)"]
    CF -->|"Private SigV4 Origin Fetch"| S3Std["S3 Standard Bucket (us-east-1, >= 3 AZs)"]
    EC2App["Private EC2 / ECS / Lambda"] -->|"Upload / Read via Gateway VPCE ($0/GB)"| S3Std
    S3Std -->|"Lifecycle (30d+ >= 128 KB)"| IA["S3 Standard-IA / Intelligent-Tiering"]
    EBSNote["EC2 OS & Postgres DB -> Amazon EBS gp3 (Block Storage)"] -.->|"Offload Static Assets & Backups"| S3Std
```

### Integration 1: Amazon CloudFront + S3 Standard Origin (`District M2 B02/B10`, `State M1 S1-02`)
- **Purpose**: Cache hot static web objects (`HTML`, `CSS`, `JS`, images) in Edge POPs globally to slash user latency, offload `GET` requests from S3, and save `$0.09/GB` internet egress (`CloudFront` gives `1 TB/mo` free egress!).
- **Prerequisites**: Private S3 Standard bucket (`Block all public access = ON`), CloudFront Distribution with **Origin Access Control (OAC)** (`Signing behavior: Sign requests`).
- **IAM / Resource Policy**: Bucket policy allows `s3:GetObject` strictly for `Principal.Service = "cloudfront.amazonaws.com"` with Condition `"StringEquals": {"aws:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>"}`.
- **Testing**: `curl -I https://<dist>.cloudfront.net/index.html` returns `200 OK` and `X-Cache: Hit from cloudfront` on the second request.

### Integration 2: Amazon EC2 / EBS Workloads Offloading Unstructured Data to S3 Standard (`District M1 A09`)
- **Purpose**: Store database dumps (`pg_dump`), user uploads, and shared static assets in **S3 Standard** while keeping only OS root volumes and active PostgreSQL/MySQL data directories on **Amazon EBS `gp3`**.
- **Network & IAM**: Private EC2/ECS instances reach S3 Standard over the free **S3 Gateway Endpoint** (`vpce-...`) using an IAM Instance Profile (`s3:PutObject`, `s3:GetObject`).
- **Benefit**: Eliminates EBS volume capacity exhaustion, makes media instantly durable across `>= 3` AZs, and reduces EBS snapshot bloat.

---

## 8. Security and Encryption
- **Encryption at Rest**: All new objects uploaded to S3 Standard are encrypted at rest by default using **`SSE-S3` (`AES256`)** at zero cost, or optionally **`SSE-KMS`** with **S3 Bucket Keys** enabled (`BucketKeyEnabled: true`) for Customer-Managed Key auditability and CloudTrail logging.
- **Encryption in Transit**: Enforce TLS 1.2+ on every `PutObject`/`GetObject` using a Bucket Policy `Deny` on `aws:SecureTransport = false`.
- **Multi-AZ Key Resilience**: S3 manages object encryption keys redundantly across AZs alongside data shards; for `SSE-KMS`, KMS regional endpoints in `us-east-1` operate Multi-AZ as well.

### Security Checklist
- **[Mandatory]** Keep **Block Public Access** enabled (`ON`) on private S3 Standard buckets and enforce **`BucketOwnerEnforced`**.
- **[Mandatory]** Enforce **TLS in transit (`aws:SecureTransport = false -> Deny`)** and keep Default Encryption (`SSE-S3` or `SSE-KMS + Bucket Key`) enabled.
- **[Recommended]** Enable **S3 Versioning** on production S3 Standard buckets to prevent irreversible overwrites/deletes (`WSC2024 Day 1 & 2`).
- **[Recommended]** Route VPC compute traffic to S3 Standard via a free **S3 VPC Gateway Endpoint** (`aws:SourceVpce` policy enforcement).
- **[Optional]** Enable CloudTrail Data Events (`GetObject`/`PutObject`) on sensitive PII/financial S3 Standard prefixes.
- **[Competition-Specific]** Never place transactional relational DB files on S3 Standard (`District M1 A09` — use EBS/RDS) and never manually disable BPA to fix CloudFront origin errors (`District M2 B02`, `State M1 S1-02`).

---

## 9. Monitoring
| Metric / Signal | Namespace / Source | Threshold & Meaning |
|---|---|---|
| `BucketSizeBytes` (`StandardStorage`) | `AWS/S3` (Daily, Free) | Tracks total GB billed in S3 Standard; rapid unexpected growth indicates missing Lifecycle transition or orphan multipart parts. |
| `NumberOfObjects` | `AWS/S3` (Daily, Free) | Compare `BucketSizeBytes / NumberOfObjects`! If average object size `< 128 KB`, keep them in **S3 Standard**—moving tiny objects to `STANDARD_IA` **increases** your bill! |
| `AllRequests`, `GetRequests`, `PutRequests` | `AWS/S3` Request Metrics (Opt-in) | If `GetRequests` drops near zero after `30` days for large objects, transition to `STANDARD_IA` or `INTELLIGENT_TIERING`. |
| `FirstByteLatency` & `TotalRequestLatency` | `AWS/S3` Request Metrics | Verifies single-digit ms S3 response times (`5–30 ms` typical) vs network/TLS handshake delays. |
| `5xxErrors` (`HTTP 500/503 SlowDown`) | `AWS/S3` Request Metrics | `503 SlowDown` indicates exceeding `3,500 PUT` or `5,500 GET` RPS on a single prefix—spread keys across multiple prefixes and implement exponential backoff! |

---

## 10. Verification

### Console Checks
1. **S3 -> Bucket -> Objects**: Select any uploaded object -> confirm **Storage class = `Standard`**, **Server-side encryption = `Amazon S3 managed keys (SSE-S3)`** (or `SSE-KMS`).
2. **S3 -> Bucket -> Metrics**: View **Storage class distribution** (or S3 Storage Lens) confirming `100%` intended hot/small objects reside in `Standard`.

### CLI Verification Commands
```bash
# Confirm StorageClass across prefix objects
aws s3api list-objects-v2 --bucket "$BUCKET_NAME" --prefix "config/" \
  --query 'Contents[].{Key:Key,Size:Size,StorageClass:StorageClass}'

# Verify read-after-write consistency & zero retrieval delay (millisecond fetch)
time aws s3 cp "s3://${BUCKET_NAME}/config/app-v2.json" - --region "$AWS_REGION"
```
- **Expected Output**: `StorageClass` shows `"STANDARD"`, and `aws s3 cp` prints `{"featureFlag":true,"region":"us-east-1"}` immediately without `InvalidObjectState` or restore waiting.
- **Failure Indicators**: `StorageClass` unexpectedly shows `STANDARD_IA` or `GLACIER` (wrong upload flag or overly aggressive `0-day` Lifecycle rule).

---

## 11. Troubleshooting

### Scenario 1: Unexpectedly High S3 Bill for Small Files Transitioned Out of S3 Standard
- **Symptom**: After setting a rule moving all objects to `Standard-IA`, the monthly storage bill *increased* instead of dropping.
- **Diagnosis**: Bucket holds millions of tiny `< 128 KB` JSON/thumbnail objects.
- **Diagnostic Command**:
  ```bash
  aws s3api list-objects-v2 --bucket "$BUCKET_NAME" --query 'Contents[?Size < `131072`].[Key,Size,StorageClass]' --output table
  ```
- **Root Cause**: `Standard-IA` bills every object at a **128 KB minimum** (`$0.0125/GB * 128 KB`), so storing a `4 KB` file in `Standard-IA` costs `16x` more than keeping it in **S3 Standard** (`$0.023/GB * 4 KB`)!
- **Fix**: Keep objects `< 128 KB` permanently in **S3 Standard** (rely on S3 Lifecycle's default `128 KB` floor or add explicit `ObjectSizeGreaterThan: 131072` filters on IA transitions).
- **Verification**: Check S3 Storage Lens / Cost Explorer confirming tiny objects remain in `STANDARD`.

### Scenario 2: `503 SlowDown` Under High Concurrency Prefix Burst
- **Symptom**: Data ingestion pipeline receives `HTTP 503 SlowDown: Please reduce your request rate` during heavy parallel writes.
- **Diagnosis**: Application exceeds `3,500 PUT/s` or `5,500 GET/s` against a single unpartitioned key prefix before S3 auto-partitions it.
- **Diagnostic Command**: Enable CloudWatch Request Metrics for the prefix and inspect `5xxErrors`.
- **Root Cause**: Instant massive spike (e.g., `20,000 PUT/s`) hit a brand-new prefix faster than S3 backend partition splitting completed, OR SDK retry policy lacked exponential backoff + jitter.
- **Fix**: Distribute concurrent writes across `4–16` logical top-level prefixes (e.g., `ingest/00/`, `ingest/01/`, ...), configure AWS SDK adaptive retry mode (`retry_mode = adaptive`), and front heavy read traffic with CloudFront.
- **Verification**: `5xxErrors` drops to `0` under sustained load testing.

### Scenario 3: `AccessDenied` When Reading Newly Uploaded S3 Standard Object
- **Symptom**: Object upload succeeds (`200 OK`), yet reading the object via app/browser fails with `403 AccessDenied`.
- **Diagnosis**: Missing `s3:GetObject` IAM/Bucket Policy permission, missing `kms:Decrypt` (if bucket defaults to `SSE-KMS`), or client trying to access a private object without CloudFront OAC / Presigned URL.
- **Diagnostic Command**:
  ```bash
  aws s3api head-object --bucket "$BUCKET_NAME" --key "config/app-v2.json" --query '{SSE:ServerSideEncryption,KMSKey:SSEKMSKeyId}'
  ```
- **Fix**: Grant caller `s3:GetObject` on `arn:aws:s3:::<BUCKET>/*` plus `kms:Decrypt` if `SSE` is `aws:kms`, or serve via CloudFront OAC / Presigned GET URL.

---

## 12. Cost and Cleanup

### Pricing (`us-east-1`)
| Component | Rate (`us-east-1`) | Notes |
|---|---|---|
| **Storage (First 50 TB/mo)** | **`$0.023 / GB-month`** | `$0.022/GB` next 450 TB; `$0.021/GB` over 500 TB |
| **PUT / COPY / POST / LIST** | **`$0.005 / 1,000 requests`** | Avoid redundant tiny-object overwrites |
| **GET / SELECT / HEAD** | **`$0.0004 / 1,000 requests`** | **$0.00 / GB retrieval fee** |
| **Early Deletion / Min Size** | **$0.00 / None** | Ideal for `< 30 day` and `< 128 KB` data |

### Safe Cleanup
```bash
# Empty all current objects, versions, and delete markers, then remove bucket
python3 - << EOF
import boto3
boto3.resource("s3", region_name="us-east-1").Bucket("${BUCKET_NAME}").object_versions.delete()
EOF
aws s3api delete-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
```

---

## 13. Competition Quick Notes
- **`District M1 A09` Rule**: Object Storage (`S3 Standard`) = unstructured objects + metadata over **HTTP/HTTPS APIs**; Block Storage (`Amazon EBS`) = raw attachable volumes for **OS filesystems & transactional DBs**.
- **Rule of Thumb (`30 Days` & `128 KB`)**:
  - Data deleted in **`< 30 days`** -> Keep in **S3 Standard** (Standard-IA charges a 30-day minimum!).
  - Files smaller than **`< 128 KB`** -> Keep in **S3 Standard** (IA bills 128 KB min; Intelligent-Tiering ignores `< 128 KB`!).
  - Data read **`> 1x/month`** or needing **`99.99%`** availability -> **S3 Standard**!
- **CloudFront + S3 Standard**: Always use **REST endpoint** + **OAC** with **Block Public Access ON** (`District M2 B02/B10`, `State M1 S1-02`).

---

## 14. Official References
- [Amazon S3 Storage Classes Overview (Durability, Availability, Minimums)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Amazon S3 Availability SLA](https://aws.amazon.com/s3/sla/)
- [Best Practices Design Patterns: Optimizing Amazon S3 Performance (`3,500 PUT` / `5,500 GET` RPS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [Amazon S3 Pricing (`us-east-1`)](https://aws.amazon.com/s3/pricing/)
- [AWS CLI Reference — `aws s3 cp`](https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html)
