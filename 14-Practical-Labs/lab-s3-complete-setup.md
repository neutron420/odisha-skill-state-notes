# Practical 2: Complete S3 Bucket Setup

> **End-to-End Implementation Guide**: Creating an Amazon S3 bucket in `us-east-1`, enforcing modern Object Ownership (`BucketOwnerEnforced`), configuring Block Public Access, enabling default encryption (`SSE-S3` and `SSE-KMS`), enabling Versioning, adding Lifecycle transitions, tagging, uploading/downloading/deleting/restoring previous versions, applying least-privilege Bucket Policies & IAM permissions, configuring CORS & Server Access Logging, and troubleshooting `AccessDenied`.

---

## 1. Architecture & Security Evaluation Model

```mermaid
flowchart TB
    Caller["IAM Principal / Client"] -->|"TLS 1.2+ HTTPS"| PolicyEval{"S3 Access Evaluation"}
    PolicyEval -->|"1. Explicit Deny?"| Deny1["DENY (Stops Immediately)"]
    PolicyEval -->|"2. Block Public Access Check"| BPA{"Public Policy / ACL?"}
    BPA -->|"Blocked by BPA"| Deny2["403 AccessDenied"]
    PolicyEval -->|"3. IAM Policy + Bucket Policy Allow?"| Allow["200 OK -> Bucket Engine"]
    Allow --> Enc["Default Encryption (SSE-S3 / SSE-KMS)"]
    Enc --> Ver["Versioning (VersionId + Delete Markers)"]
    Ver --> Life["Lifecycle Rules (Transition / Expire)"]
    Allow -.->|"Logs"| LogBucket["Access Logs Target Bucket"]
```

---

## 2. AWS Console: Complete Setup (Steps 1–17)

1. Open AWS Console -> confirm Region = **`us-east-1` (`N. Virginia`)** -> search **S3** -> click **Create bucket**.
2. **General configuration**:
   - **AWS Region**: `us-east-1`
   - **Bucket type**: `General purpose`
   - **Bucket name**: Globally unique lowercase DNS-safe name, e.g., `odisha-lab-storage-<competitor-id>` (or `state-static-<competitor-id>` in State Module 2).
3. **Object Ownership**: Keep **ACLs disabled (recommended)** (`BucketOwnerEnforced`). *Why*: Eliminates cross-account ACL ownership bugs; all permissions live cleanly in IAM + Bucket Policies.
4. **Block Public Access settings for this bucket**:
   - Keep **Block all public access** checked (`ON`) for private buckets and CloudFront OAC origins!
   - *(Exception ONLY when explicitly hosting a public S3 Static Website without CloudFront, such as State Module 2: uncheck "Block public access to buckets and objects granted through new/any public bucket or access point policies", while keeping ACL blocks ON).*
5. **Bucket Versioning**: Select **Enable**. *Why*: Protects against accidental overwrites and deletions; mandatory in WSC2024 Day 1/2 (`B1`/`B2`) and State Module 2.
6. **Tags**: Add mandatory organization/competition tags, e.g. `env=state-level`, `owner=<competitor-id>`.
7. **Default encryption**:
   - Select **Server-side encryption with Amazon S3 managed keys (`SSE-S3`)** (free, zero KMS API call charges) OR **AWS Key Management Service key (`SSE-KMS`)** with **Bucket Key = Enable** (reduces KMS `GenerateDataKey`/`Decrypt` requests by up to 99%!).
8. Click **Create bucket**.
9. **Lifecycle rule (Management tab)**:
   - Open bucket -> **Management** tab -> **Create lifecycle rule**.
   - Rule name: `transition-assets-30d`, Scope: **Limit the scope using one or more filters** -> Prefix: `assets/` (or apply to all objects if archiving logs).
   - Actions: Check **Transition current versions of objects between storage classes** (`Standard-IA` after `30` days), and **Expire noncurrent versions** (e.g., `90` days) + **Delete expired object delete markers / incomplete multipart uploads (`7` days)**.
10. **Upload, Download, Delete, & Restore Version (Objects tab)**:
    - Click **Upload** -> **Add files** -> expand **Properties** to inspect Storage Class & Encryption -> **Upload**.
    - Upload a v2 of the same filename; toggle **Show versions** ON to see both versions with unique `Version ID`s.
    - Select an object -> **Download**.
    - Select the object (with **Show versions** OFF) -> **Delete** -> notice S3 inserts a **Delete marker** instead of destroying the file!
    - **Restore previous version**: Toggle **Show versions** ON -> select the **Delete marker** object -> **Delete** it permanently -> the previous object version instantly reappears!
11. **Bucket Policy & IAM Permissions (Permissions tab)**:
    - Edit **Bucket policy** to enforce **TLS-only (`aws:SecureTransport = false -> Deny`)** and/or least-privilege role access.
12. **CORS Configuration (Permissions tab)**:
    - Edit **Cross-origin resource sharing (CORS)** only if browser JavaScript on another domain calls S3 assets/presigned uploads directly.
13. **Server Access Logging (Properties tab)**:
    - Create a dedicated target log bucket (or prefix in a logging bucket using S3 Log Delivery service principal `logging.s3.amazonaws.com`), enable **Server access logging** -> enter `s3://<LOG_BUCKET>/s3-access-logs/`.

---

## 3. Complete AWS CLI v2 Implementation

```bash
export AWS_REGION="us-east-1"
export BUCKET_NAME="odisha-lab-storage-<COMPETITOR_ID>"
export LOG_BUCKET="odisha-lab-logs-<COMPETITOR_ID>"

# 1-3. Create Bucket in us-east-1 & enforce BucketOwnerEnforced
aws s3api create-bucket --bucket $BUCKET_NAME --region $AWS_REGION
aws s3api put-bucket-ownership-controls --bucket $BUCKET_NAME \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'

# 4. Enforce Full Block Public Access
aws s3api put-public-access-block --bucket $BUCKET_NAME \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 5. Enable Default Encryption (SSE-S3) — or swap AES256 for aws:kms + KMSMasterKeyID + BucketKeyEnabled
aws s3api put-bucket-encryption --bucket $BUCKET_NAME \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'

# 6. Enable Versioning
aws s3api put-bucket-versioning --bucket $BUCKET_NAME --versioning-configuration Status=Enabled

# 7. Configure Lifecycle Policy (assets/ -> STANDARD_IA at 30 days; abort incomplete MPU at 7 days)
cat > lifecycle.json << 'EOF'
{
  "Rules": [
    {
      "ID": "AssetsToStandardIA30Days",
      "Filter": { "Prefix": "assets/" },
      "Status": "Enabled",
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" }
      ],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 90 }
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
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET_NAME --lifecycle-configuration file://lifecycle.json

# 8. Apply Mandatory Tags
aws s3api put-bucket-tagging --bucket $BUCKET_NAME \
  --tagging 'TagSet=[{Key=env,Value=state-level},{Key=owner,Value=<COMPETITOR_ID>}]'

# 9-12. Upload, Download, Soft Delete, and Restore Previous Version
echo "version 1" > test.txt
aws s3 cp test.txt s3://$BUCKET_NAME/docs/test.txt
echo "version 2" > test.txt
aws s3 cp test.txt s3://$BUCKET_NAME/docs/test.txt
aws s3 cp s3://$BUCKET_NAME/docs/test.txt ./downloaded-test.txt

# Delete creates a Delete Marker
aws s3 rm s3://$BUCKET_NAME/docs/test.txt
# List all versions + delete markers
aws s3api list-object-versions --bucket $BUCKET_NAME --prefix docs/test.txt
# Restore by deleting the DeleteMarker's VersionId
aws s3api delete-object --bucket $BUCKET_NAME --key docs/test.txt --version-id <DELETE_MARKER_VERSION_ID>

# 13. Apply Bucket Policy Denying Insecure HTTP (Enforce TLS in transit)
cat > bucket-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceTLS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::${BUCKET_NAME}",
        "arn:aws:s3:::${BUCKET_NAME}/*"
      ],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET_NAME --policy file://bucket-policy.json

# 14. Configure CORS (if browser apps fetch or PUT presigned URLs)
cat > cors.json << 'EOF'
{
  "CORSRules": [
    {
      "AllowedHeaders": ["*"],
      "AllowedMethods": ["GET", "HEAD"],
      "AllowedOrigins": ["https://example.com"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
EOF
aws s3api put-bucket-cors --bucket $BUCKET_NAME --cors-configuration file://cors.json
```

---

## 4. Verification & AccessDenied Troubleshooting

### Verification Commands
```bash
aws s3api get-bucket-encryption --bucket $BUCKET_NAME
aws s3api get-bucket-versioning --bucket $BUCKET_NAME
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET_NAME
aws s3api get-public-access-block --bucket $BUCKET_NAME
aws s3api get-bucket-tagging --bucket $BUCKET_NAME
aws s3 ls s3://$BUCKET_NAME --recursive
```

### Troubleshooting `403 AccessDenied` (Step 18)
| Symptom | Root Cause | Diagnostic Command | Fix |
|---|---|---|---|
| `PutObject` fails with `AccessDenied` | Missing IAM permission (`s3:PutObject`) OR explicit `Deny` in Bucket Policy (`aws:SecureTransport`, `aws:SourceVpc`) | `aws sts get-caller-identity` & `aws s3api get-bucket-policy --bucket $BUCKET_NAME` | Grant `s3:PutObject` on `arn:aws:s3:::<BUCKET>/*` (note `/*`!) and ensure HTTPS/VPC Endpoint match |
| SSE-KMS encrypted object fails `GetObject` with `AccessDenied` | Caller has `s3:GetObject` but lacks **`kms:Decrypt`** on the CMK | `aws s3api head-object --bucket $BUCKET_NAME --key <KEY>` | Add `kms:Decrypt` and `kms:GenerateDataKey` to caller's IAM role AND KMS Key Policy |
| Public website policy blocked with `403` when applying | **Block Public Access** (`BlockPublicPolicy=true`) prevents saving public bucket policies | `aws s3api get-public-access-block --bucket $BUCKET_NAME` | Use CloudFront OAC with BPA ON; ONLY if S3 static website is required, disable `BlockPublicPolicy`/`RestrictPublicBuckets` while keeping ACL blocks `true` |
| `ListObjects` returns `AccessDenied` while `GetObject` works | `s3:ListBucket` acts on **bucket ARN** (`arn:aws:s3:::<BUCKET>`), NOT `/*` | Inspect IAM policy `Resource` array | Include BOTH `"arn:aws:s3:::<BUCKET>"` (for `ListBucket`) and `"arn:aws:s3:::<BUCKET>/*"` (for object actions) |

---

## 5. Safe Cleanup (Must Empty All Object Versions First!)
Deleting a versioned S3 bucket fails with `BucketNotEmpty` until every object version AND delete marker is removed:
```bash
# Empty current objects
aws s3 rm s3://$BUCKET_NAME --recursive
# Delete all object versions & delete markers cleanly via Python or jq + delete-objects
aws s3api list-object-versions --bucket $BUCKET_NAME --output json \
  --query '{Objects: [Versions[], DeleteMarkers[]][].{Key:Key,VersionId:VersionId}}' > delete-list.json
# Once empty:
aws s3api delete-bucket --bucket $BUCKET_NAME --region $AWS_REGION
```
