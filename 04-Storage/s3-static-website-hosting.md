# Amazon S3 Static Website Hosting

## 1. Introduction
**Amazon S3 Static Website Hosting** enables an Amazon S3 bucket to serve static web assets (`.html`, `.css`, `.js`, fonts, images, client-side SPAs such as React/Vue/Angular) directly over HTTP without running EC2 instances, containers, or web server daemons (`nginx`/`apache`).

In AWS architectures and cloud competitions, **"hosting a static website on S3"** actually encompasses **two distinct endpoint patterns** that behave very differently:

1. **Direct S3 Static Website Endpoint** (`http://<bucket>.s3-website-us-east-1.amazonaws.com`):
   - Exposed when **Static website hosting** is enabled on the bucket.
   - **HTTP only** (does **not** support HTTPS/TLS directly), supports `IndexDocument` resolution inside subdirectories (e.g., `/docs/` -> `/docs/index.html`), custom `ErrorDocument`, and XML/JSON **RoutingRules** (`301`/`302` redirects).
   - **Requires public read access** via Bucket Policy (meaning `BlockPublicPolicy` and `RestrictPublicBuckets` must be set to `false`, while ACL blocks stay `true`).
   - **Competition Case**: Explicitly tested in **IndiaSkills 2025 State Level Module 2** (`state-static-<competitor-id>`).
2. **Amazon CloudFront + OAC on S3 REST Endpoint** (`https://<dist>.cloudfront.net` -> `<bucket>.s3.us-east-1.amazonaws.com`):
   - Keeps **Block Public Access 100% ON** (`all 4 settings = true`), keeps static website hosting **disabled** on S3, and authenticates CloudFront to the S3 **REST API endpoint** using **Origin Access Control (OAC)** (SigV4 signing).
   - Delivers **HTTPS (TLS 1.2+/1.3)**, custom ACM certificates, AWS WAF protection, edge caching, automatic Brotli/Gzip compression, and `SSE-KMS` support.
   - **Competition Case**: Explicitly tested in **IndiaSkills 2025 District Level Module 2 (`B02`, `B10`)**, **State Level Module 1 (`S1-02`, `S1-10`)**, and **WorldSkills 2024 Day 2**.

### S3 Website Endpoint vs. S3 REST Endpoint (+ CloudFront OAC)

| Feature | S3 Static Website Endpoint | S3 REST API Endpoint + CloudFront OAC |
|---|---|---|
| **Endpoint Format (`us-east-1`)** | `http://<bucket>.s3-website-us-east-1.amazonaws.com` | `<bucket>.s3.us-east-1.amazonaws.com` (behind `https://<id>.cloudfront.net`) |
| **Protocol / Encryption in Transit** | **HTTP only** (no native TLS/SSL) | **HTTPS (`TLS 1.2+` / `1.3`)** end-to-end |
| **S3 Block Public Access (BPA)** | `BlockPublicPolicy=false`, `RestrictPublicBuckets=false` required *(keep ACL blocks `true`)* | **ALL 4 BPA settings stay `true` (100% private bucket)** |
| **Access Control** | Public Bucket Policy (`Principal: "*"`, `s3:GetObject`) | Bucket Policy allowing `Principal: {"Service": "cloudfront.amazonaws.com"}` scoped by `AWS:SourceArn` |
| **Subfolder Index Resolution** | Native (`/about/` -> `/about/index.html`) | Only root object via `DefaultRootObject`; subfolders require CloudFront Function |
| **Redirect Rules (`301`/`302`)** | Native S3 RoutingRules & `x-amz-website-redirect-location` | Handled via CloudFront Functions or Lambda@Edge |
| **Error Responses (Missing Key)** | Returns `404 Not Found` + serves `ErrorDocument` (`error.html`) | Returns `403 AccessDenied` (unless `s3:ListBucket` is granted or Custom Error Responses are mapped) |
| **SSE-KMS Support** | **No** (anonymous public visitors cannot hold KMS permissions; use `SSE-S3`) | **Yes** (OAC signs requests and KMS Key Policy grants `kms:Decrypt` to `cloudfront.amazonaws.com`) |
| **AWS WAF / Edge Caching** | Not supported directly | Fully supported (AWS WAF, custom ACM certs, edge compression) |
| **Competition Alignment** | **State Level Module 2** (direct S3 website task) | **District M2 (`B02`, `B10`)**, **State M1 (`S1-02`, `S1-10`)**, **WSC2024 Day 2** |

### Advantages & Disadvantages
- **Advantages**: Virtually unlimited scaling with zero web servers to patch, 99.999999999% (11 nines) object durability, pennies-per-month storage cost, instant deployments via `aws s3 sync`, native versioning and lifecycle tiering.
- **Disadvantages**: Cannot execute server-side code (PHP, Python, Node.js SSR—use [Amazon ECS](../09-Containers-and-Kubernetes/amazon-ecs.md) or [AWS Lambda](../03-Compute/aws-lambda.md) for dynamic backends); direct S3 Website Endpoints lack HTTPS, WAF, and private-origin security unless placed behind [Amazon CloudFront](../12-Other-Important-Services/amazon-cloudfront.md).

### When to Use vs. When NOT to Use
- **Use Direct S3 Website Hosting** when a requirement explicitly asks for the S3 website endpoint (`http://<bucket>.s3-website-us-east-1.amazonaws.com`), HTTP-only redirects, or a simple competition/internal static page without CloudFront.
- **Use Private S3 REST + CloudFront OAC** for **every production public website**, SPA requiring HTTPS, custom domain TLS, AWS WAF, global low latency, or keeping Block Public Access enabled.
- **Do NOT use S3 Static Hosting** for dynamic server-side applications, authenticated database-backed portals without a separate API backend, or sensitive private files (never disable Block Public Access on data buckets!).

---

## 2. Architecture

### Request Routing & MIME Rendering Flow (Both Patterns)
```mermaid
flowchart TB
    Client["Client Browser"] -->|"Pattern A: HTTP GET :80 (State Module 2)"| S3Web["S3 Website Endpoint (bucket.s3-website-us-east-1.amazonaws.com)"]
    Client -->|"Pattern B: HTTPS GET :443 (District B02 / State S1-02)"| CF["Amazon CloudFront + AWS WAF + ACM TLS"]

    CF -->|"Signed SigV4 via OAC"| S3REST["S3 REST Endpoint (bucket.s3.us-east-1.amazonaws.com)"]

    subgraph Bucket["Amazon S3 Bucket (us-east-1) - SSE-S3 & Versioning ON"]
        BPA["Block Public Access + Bucket Policy Gate"]
        Objs["Objects: index.html (text/html), error.html, assets/style.css (text/css)"]
        Life["Lifecycle Rule: assets/ -> STANDARD_IA after 30 days"]
    end

    S3Web -->|"Evaluates Public s3:GetObject Policy (BPA Policy=false)"| BPA
    S3REST -->|"Evaluates CloudFront SourceArn Policy (All BPA=true)"| BPA
    BPA --> Objs
    Objs -.->|"Async Storage Class Transition"| Life
```

### Internal Components & Mechanics
1. **Endpoint Resolution**:
   - The **S3 Website Endpoint** uses a dedicated regional web-hosting control plane (`s3-website-us-east-1.amazonaws.com`) that inspects URL paths, appends `index.html` on trailing slashes (`/` or `/blog/`), evaluates RoutingRules, and serves `error.html` on `4xx` errors.
   - The **S3 REST API Endpoint** (`s3.us-east-1.amazonaws.com`) treats keys strictly as object identifiers—it does **not** automatically rewrite `/blog/` to `/blog/index.html` and requires HTTPS/SigV4 when accessed privately via CloudFront OAC.
2. **`Content-Type` (MIME) Header Mechanism**:
   - Every S3 object stores system metadata including `Content-Type` (e.g., `text/html`, `text/css`, `application/javascript`, `image/png`, `image/svg+xml`).
   - Modern browsers enforce strict MIME checking (`X-Content-Type-Options` / CSS parser rules): if `assets/style.css` is uploaded as `binary/octet-stream` or `application/octet-stream` instead of `text/css`, the browser **refuses to apply the stylesheet** even though HTTP returns `200 OK`!
   - `aws s3 sync` and `aws s3 cp` automatically inspect file extensions via local MIME mappings, whereas custom API uploads or extensionless files require explicit `--content-type`.
3. **DNS & Custom Domain Binding**:
   - For direct S3 Website Hosting with a custom domain (`www.example.com`), the **bucket name MUST exactly match the domain name** (`www.example.com`) and Route 53 points an Alias `A` record to `s3-website-us-east-1.amazonaws.com`.
   - With CloudFront + OAC, the bucket name is independent of the custom domain, and ACM issues the TLS certificate in `us-east-1`.

---

## 3. Prerequisites
- **AWS Region**: **`us-east-1` (`N. Virginia`)** (mandatory in State Module 2 and WSC2024).
- **AWS Account / Role Constraints**:
  - **IndiaSkills State Module 2**: Operate strictly using the provided **`LabRole`**—**zero IAM role/user/policy modifications** are permitted.
  - **WSC2024**: Use `HengHaTeamRole` / competition account permissions in `us-east-1`.
- **Required IAM Permissions**:
  - S3 Bucket & Website setup: `s3:CreateBucket`, `s3:PutBucketWebsite`, `s3:GetBucketWebsite`, `s3:PutBucketPolicy`, `s3:PutBucketPublicAccessBlock`, `s3:PutEncryptionConfiguration`, `s3:PutBucketVersioning`, `s3:PutLifecycleConfiguration`, `s3:PutBucketTagging`, `s3:PutBucketOwnershipControls`, `s3:PutObject`, `s3:GetObject`, `s3:ListBucket`.
  - CloudFront + OAC (Pattern B): `cloudfront:CreateDistribution`, `cloudfront:CreateOriginAccessControl`, `cloudfront:CreateInvalidation`.
- **Bucket Naming Rule**: Globally unique, DNS-compliant lowercase (`3–63` chars, no underscores, e.g., `state-static-<competitor-id>`).
- **Local Tools**: AWS CLI v2, `curl`, `unzip` (or PowerShell `Expand-Archive`), text editor (`sed` / VS Code / Notepad).

---

## 4. AWS Console: Complete Implementation

> Below is the exact Console workflow for **Direct S3 Static Website Hosting** (aligned with **IndiaSkills 2025 State Level Module 2**). For the **Private S3 + CloudFront OAC** Console flow (`District M2 B02/B10`, `State M1 S1-02`), see [Practical Lab: S3 + CloudFront OAC](../14-Practical-Labs/lab-s3-cloudfront.md).

### Step 1: Prepare Local Website Package
1. Download the source archive from the regional path-style S3 URL (e.g., `https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip`).
2. Extract the archive locally and edit `index.html` (plus any secondary `.html` files), replacing `COMPETITOR_ID_HERE` with your exact `<competitor-id>`.
3. Confirm relative links inside HTML (e.g., `href="assets/style.css"`, `src="assets/logo.png"`) match the extracted directory structure.

### Step 2: Create and Harden the S3 Bucket (`us-east-1`)
1. Open the AWS Management Console and verify top-right Region is **US East (N. Virginia) `us-east-1`**.
2. Search **S3** -> click **S3** -> click **Create bucket**.
3. **General configuration**:
   - **AWS Region**: `US East (N. Virginia) us-east-1`.
   - **Bucket name**: `state-static-<competitor-id>` *(Why: exact global DNS name required by competition grading).*
4. **Object Ownership**:
   - Keep **ACLs disabled (recommended)** (`BucketOwnerEnforced`). *(Why: legacy object ACLs are error-prone and unnecessary when managing public reads via a single Bucket Policy).*
5. **Block Public Access settings for this bucket**:
   - Uncheck **Block all public access**.
   - **Keep CHECKED (`true`)**:
     - `Block public access to buckets and objects granted through new access control lists (ACLs)`
     - `Block public access to buckets and objects granted through any access control lists (ACLs)`
   - **Uncheck (`false`) ONLY**:
     - `Block public access to buckets and objects granted through new public bucket or access point policies`
     - `Block public and cross-account access to buckets and objects through any public bucket or access point policies`
   - Check the acknowledgment box confirming public bucket policies will be permitted. *(Why: S3 Static Website endpoints require anonymous `s3:GetObject` via Bucket Policy, while keeping ACL blocks ON protects against accidental ACL exposure).*
6. **Bucket Versioning**: Select **Enable**. *(Why: protects against accidental overwrites/deletions and fulfills hygiene scoring).*
7. **Tags**: Click **Add tag** twice:
   - Key: `env` | Value: `state-level`
   - Key: `owner` | Value: `<competitor-id>`
8. **Default encryption**:
   - Encryption key type: **Amazon S3 managed keys (`SSE-S3`)**. *(Why: S3 Website Endpoint visitors cannot authenticate to KMS, so `SSE-S3` provides encryption at rest seamlessly with zero `403` errors).*
   - Bucket Key: Enabled (optional for `SSE-S3`, default on).
9. Click **Create bucket**.

### Step 3: Enable Static Website Hosting
1. Open bucket `state-static-<competitor-id>` -> click the **Properties** tab.
2. Scroll to the bottom (**Static website hosting**) -> click **Edit**.
3. Select **Enable**.
4. **Hosting type**: Select **Host a static website**.
5. **Index document**: Type `index.html`.
6. **Error document - optional**: Type `error.html`.
7. *(Optional)* **Redirection rules**: Leave empty unless specific HTTP `301`/`302` path rewrites are required.
8. Click **Save changes**.
9. Scroll back to **Static website hosting** and copy the **Bucket website endpoint**:
   - `http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com`

### Step 4: Configure Lifecycle Rule (`assets/` -> `STANDARD_IA` after 30 days)
1. Click the **Management** tab -> under **Lifecycle rules**, click **Create lifecycle rule**.
2. **Lifecycle rule name**: `assets-to-ia-30d`.
3. **Choose a rule scope**: Select **Limit the scope of this rule using one or more filters**.
4. **Prefix**: Type **`assets/`**.
5. **Lifecycle rule actions**: Check **Transition current versions of objects between storage classes**.
6. Under **Transition current versions of objects between storage classes**:
   - **Storage class transitions**: Select **Standard-IA**.
   - **Days after object creation**: Type **`30`**.
7. Check the small-object warning acknowledgment if displayed (S3 warns objects `< 128 KB` still pay for 128 KB in `STANDARD_IA`—see Section 12).
8. Click **Create rule**.

### Step 5: Upload Website Files & Verify `Content-Type` Headers
1. Click the **Objects** tab -> click **Upload**.
2. Drag and drop **only** the extracted website files and subfolders (`index.html`, `error.html`, `assets/`, CSS, images — **do NOT upload `package.zip`**).
3. Click **Upload**, wait for `Succeeded`, and click **Close**.
4. Click `index.html` -> scroll to **Metadata** -> verify `Key: Content-Type` has `Value: text/html`. Repeat for `assets/*.css` (`text/css`), `.js` (`application/javascript`), `.png` (`image/png`), `.svg` (`image/svg+xml`).
   - *If wrong*: Select the object -> **Actions -> Edit metadata** -> change `Content-Type` -> **Save changes**.

### Step 6: Apply Least-Privilege Public Read Bucket Policy
1. Click the **Permissions** tab -> scroll to **Bucket policy** -> click **Edit**.
2. Paste the following policy (allowing **only** `s3:GetObject`, never `s3:*` or `s3:ListBucket`):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObjectForStaticWebsite",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::state-static-<competitor-id>/*"
       }
     ]
   }
   ```
3. Click **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### Setup & Context (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export COMP_ID="<competitor-id>"               # Lowercase DNS-safe ID (e.g., odisha01)
export ORG="<org>"                             # Organization hint from brief
export BUCKET="state-static-${COMP_ID}"

aws sts get-caller-identity --region "$AWS_REGION"
```
- **What it does**: Sets deterministic environment variables and verifies active credentials (`LabRole` / `HengHaTeamRole`) in `us-east-1`.
- **Expected output**:
  ```json
  {
    "UserId": "AROAEXAMPLE:session",
    "Account": "111122223333",
    "Arn": "arn:aws:sts::111122223333:assumed-role/LabRole/session"
  }
  ```

### 1. Reconstruct Path-Style URL, Download, Extract & Personalize
```bash
SRC_URL="https://s3.${AWS_REGION}.amazonaws.com/public-assets-${ORG}/mywebsite/package.zip"
mkdir -p ./site-build && cd ./site-build
curl -fSL "$SRC_URL" -o package.zip
unzip -o package.zip

# Replace COMPETITOR_ID_HERE across all HTML files and verify zero leftovers
find . -type f -name "*.html" -exec sed -i "s/COMPETITOR_ID_HERE/${COMP_ID}/g" {} +
grep -rn "COMPETITOR_ID_HERE" . || echo "All placeholders replaced."
```
- **What it does**: Fetches the package via regional path-style URL (`https://s3.us-east-1.amazonaws.com/...`), extracts it, replaces the competition placeholder, and asserts no unreplaced tokens remain.

### 2. Create Bucket, Ownership Controls, BPA, Encryption, Versioning, Lifecycle & Tags
```bash
# Create bucket in us-east-1 (note: us-east-1 omits CreateBucketConfiguration LocationConstraint)
aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION"

# Disable ACLs (BucketOwnerEnforced)
aws s3api put-bucket-ownership-controls --bucket "$BUCKET" --region "$AWS_REGION" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}'

# Keep ACL blocks ON; unblock ONLY public policy for direct S3 static website endpoint
aws s3api put-public-access-block --bucket "$BUCKET" --region "$AWS_REGION" \
  --public-access-block-configuration \
  "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false"

# Enable SSE-S3 (AES256) default encryption
aws s3api put-bucket-encryption --bucket "$BUCKET" --region "$AWS_REGION" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'

# Enable Versioning
aws s3api put-bucket-versioning --bucket "$BUCKET" --region "$AWS_REGION" \
  --versioning-configuration Status=Enabled

# Add mandatory competition tags
aws s3api put-bucket-tagging --bucket "$BUCKET" --region "$AWS_REGION" \
  --tagging "TagSet=[{Key=env,Value=state-level},{Key=owner,Value=${COMP_ID}}]"
```
- **Parameters explained**:
  - `--ownership-controls`: Sets `BucketOwnerEnforced`, disabling legacy ACLs completely.
  - `--public-access-block-configuration`: `BlockPublicAcls=true,IgnorePublicAcls=true` prevents ACL leaks; `BlockPublicPolicy=false,RestrictPublicBuckets=false` permits the public read Bucket Policy required by the direct S3 website endpoint.
  - `--server-side-encryption-configuration`: Configures `AES256` (`SSE-S3`), compatible with anonymous public web visitors.

### 3. Configure Lifecycle Rule (`assets/` -> `STANDARD_IA` at 30 Days)
```bash
cat > lifecycle.json << 'EOF'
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
EOF

aws s3api put-bucket-lifecycle-configuration \
  --bucket "$BUCKET" \
  --lifecycle-configuration file://lifecycle.json \
  --region "$AWS_REGION"
```

### 4. Enable Static Website Hosting (`index.html` / `error.html`)
```bash
# Simple command:
aws s3 website "s3://${BUCKET}/" \
  --index-document index.html \
  --error-document error.html \
  --region "$AWS_REGION"

# Equivalent s3api command supporting RoutingRules (e.g., 301 redirect /old.html -> /index.html):
cat > website.json << 'EOF'
{
  "IndexDocument": { "Suffix": "index.html" },
  "ErrorDocument": { "Key": "error.html" },
  "RoutingRules": [
    {
      "Condition": { "KeyPrefixEquals": "old/" },
      "Redirect": { "ReplaceKeyPrefixWith": "assets/", "HttpRedirectCode": "301" }
    }
  ]
}
EOF
aws s3api put-bucket-website --bucket "$BUCKET" --website-configuration file://website.json --region "$AWS_REGION"
```
- **Captured Variable**: `<WEBSITE_ENDPOINT>` = `http://<BUCKET>.s3-website-us-east-1.amazonaws.com`.

### 5. Upload Website Files & Enforce Explicit `Content-Type` Headers
```bash
# Sync site files excluding build artifacts
aws s3 sync . "s3://${BUCKET}/" \
  --exclude "package.zip" \
  --exclude "lifecycle.json" \
  --exclude "website.json" \
  --exclude "policy.json" \
  --region "$AWS_REGION"

# Explicit MIME override example if an asset lacks a standard extension or had octet-stream:
aws s3 cp ./index.html "s3://${BUCKET}/index.html" --content-type "text/html; charset=utf-8" --region "$AWS_REGION"
aws s3 cp ./error.html "s3://${BUCKET}/error.html" --content-type "text/html; charset=utf-8" --region "$AWS_REGION"

# Fix Content-Type IN PLACE on an already-uploaded CSS file without re-uploading from disk:
aws s3api copy-object \
  --bucket "$BUCKET" \
  --copy-source "${BUCKET}/assets/style.css" \
  --key "assets/style.css" \
  --content-type "text/css" \
  --metadata-directive REPLACE \
  --region "$AWS_REGION"
```
- **Why `--metadata-directive REPLACE` matters**: S3 object metadata is immutable after PUT; `copy-object` onto itself with `REPLACE` updates `Content-Type` without downloading/re-uploading bytes!

### 6. Attach Narrow Public Read Bucket Policy & Verify
```bash
cat > policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObjectForStaticWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET}/*"
    }
  ]
}
EOF

aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://policy.json --region "$AWS_REGION"
aws s3api get-bucket-website --bucket "$BUCKET" --region "$AWS_REGION"
echo "WEBSITE URL: http://${BUCKET}.s3-website-${AWS_REGION}.amazonaws.com"
```
- **Expected `get-bucket-website` output**:
  ```json
  {
    "IndexDocument": { "Suffix": "index.html" },
    "ErrorDocument": { "Key": "error.html" },
    "RoutingRules": [ ... ]
  }
  ```

### 7. Disable Website Hosting & Cleanup
```bash
# Disable static website endpoint only (keeps bucket & objects intact)
aws s3api delete-bucket-website --bucket "$BUCKET" --region "$AWS_REGION"

# Full cleanup (remove policy, empty all object versions & delete markers, delete bucket)
aws s3api delete-bucket-policy --bucket "$BUCKET" --region "$AWS_REGION"
aws s3 rm "s3://${BUCKET}" --recursive --region "$AWS_REGION"
# If versioning was enabled, delete all noncurrent versions & delete markers before delete-bucket!
aws s3api delete-bucket --bucket "$BUCKET" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
S3 Static Website Hosting is a **serverless, continuously AWS-managed HTTP request-handling feature** attached to an S3 bucket. There are **no compute instances, web servers, or containers to start, stop, or reboot**.

| Lifecycle State | Trigger Action | Operational Behavior |
|---|---|---|
| **Disabled (Default)** | New bucket created | Requests to `<bucket>.s3-website-us-east-1.amazonaws.com` return `404 NoSuchWebsiteConfiguration`. |
| **Enabled** | `put-bucket-website` / `aws s3 website` | S3 Website Endpoint immediately becomes active and serves `IndexDocument`, `ErrorDocument`, and `RoutingRules` (provided Bucket Policy allows `s3:GetObject`). |
| **Updated** | Re-run `put-bucket-website` / `aws s3 sync` | Changes take effect immediately (`s3 sync` updates objects atomically; if CloudFront fronts the bucket, create an invalidation `/*`). |
| **Temporarily Disabled** | `delete-bucket-website` or re-enable `BlockPublicPolicy=true` | Immediately cuts off the S3 website endpoint (`404` or `403`) without deleting stored files or versions. |
| **Deleted** | Empty all object versions/delete markers -> `delete-bucket` | Permanently deletes bucket configuration and releases global bucket name. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    R53["Amazon Route 53 (Alias Record)"] -->|"1. Custom Domain HTTPS"| CF["Amazon CloudFront + AWS WAF + ACM Cert"]
    R53 -->|"2. Exact-Name Custom Domain HTTP"| S3Web["S3 Website Endpoint (www.example.com)"]
    CF -->|"OAC SigV4 Signed Requests"| S3Priv["Private S3 REST Origin (All BPA = ON)"]
    CP["CodePipeline / GitHub Actions"] -->|"3. aws s3 sync + create-invalidation"| S3Priv
    CP -.->|"Invalidate Edge Cache"| CF
    S3Priv -->|"Server Access Logs"| LogBkt["Central Logging S3 Bucket"]
```

### Integration 1: Private S3 REST Origin + CloudFront + OAC + WAF (`District M2 B02/B10`, `State M1 S1-02/S1-10`)
- **Source -> Destination**: Internet Client -> **Amazon CloudFront** (with **AWS WAF** & **ACM** cert) -> **Amazon S3 REST Endpoint**.
- **Purpose**: Serve static web assets globally over HTTPS with edge caching and compression while keeping **Block Public Access 100% enabled** on S3.
- **Prerequisites**: Private S3 bucket in `us-east-1` (static website hosting **OFF**, BPA **ALL ON**), CloudFront distribution with `DefaultRootObject = "index.html"` and `Compress = true`.
- **IAM / Resource Policy**:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowCloudFrontOACReadOnly",
        "Effect": "Allow",
        "Principal": { "Service": "cloudfront.amazonaws.com" },
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::<BUCKET_NAME>/*",
        "Condition": {
          "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>" }
        }
      }
    ]
  }
  ```
- **Network / Ports**: Viewer -> CloudFront on `TCP 443` (`Redirect HTTP to HTTPS`); CloudFront -> S3 REST API over AWS backbone (`HTTPS 443`).
- **Testing**: `curl -I https://<DIST_DOMAIN>/` returns `200 OK`; `curl -I https://<BUCKET>.s3.us-east-1.amazonaws.com/index.html` returns `403 AccessDenied`.
- **Troubleshooting**: If CloudFront returns `403`, confirm `OriginDomainName` is `<bucket>.s3.us-east-1.amazonaws.com` (REST, **not** `s3-website-`), `DefaultRootObject` is `index.html`, and `AWS:SourceArn` matches the exact distribution ARN.

### Integration 2: Amazon Route 53 Custom Domain Alias (Direct S3 Website vs. CloudFront)
- **Source -> Destination**: [Amazon Route 53](../02-Networking/amazon-route-53.md) Hosted Zone -> S3 Website Endpoint (or CloudFront Distribution).
- **Purpose**: Serve `http://www.example.com` directly from S3 (HTTP only) OR `https://www.example.com` via CloudFront + [ACM](../06-IAM-and-Security/aws-certificate-manager.md).
- **Critical Prerequisite (Direct S3)**: Bucket name **MUST identically match** the Route 53 record name (`www.example.com` bucket for `www.example.com` DNS record), and the Alias target uses the S3 website endpoint (`s3-website-us-east-1.amazonaws.com`).
- **CLI Setup (Route 53 Alias to CloudFront)**: Create an `A` Alias record pointing to `<DIST_DOMAIN>` using CloudFront's fixed hosted zone ID **`Z2FDTNDATAQYW2`**.

### Integration 3: CI/CD Automated Static Site Deployment (CodePipeline / CodeBuild -> S3 + CloudFront)
- **Source -> Destination**: AWS CodeBuild -> Amazon S3 Bucket -> CloudFront Invalidation.
- **Purpose**: Build SPA bundles (`npm run build`), push hashed assets (`Cache-Control: public, max-age=31536000, immutable`) and `index.html` (`Cache-Control: no-cache`) with accurate `Content-Type` headers, and invalidate `/index.html`.
- **IAM Permissions**: CodeBuild role requires `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket` on `<BUCKET>`, plus `cloudfront:CreateInvalidation` on `<DIST_ID>`.
- **CLI Command**:
  ```bash
  aws s3 sync ./dist "s3://${BUCKET}/" --delete --exclude "index.html" --cache-control "public,max-age=31536000,immutable"
  aws s3 cp ./dist/index.html "s3://${BUCKET}/index.html" --content-type "text/html" --cache-control "no-cache,no-store,must-revalidate"
  aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/index.html"
  ```

---

## 8. Security and Encryption
- **Encryption at Rest**:
  - **Direct S3 Website Endpoint**: Use **`SSE-S3` (`AES256`)** default encryption. Do **not** use `SSE-KMS` on a public anonymous S3 website bucket—anonymous web users cannot be granted `kms:Decrypt`!
  - **CloudFront + OAC Architecture**: Both `SSE-S3` and **`SSE-KMS` (CMK)** are supported! For `SSE-KMS`, update the KMS Key Policy to grant `kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKey*` to `Principal: {"Service": "cloudfront.amazonaws.com"}` conditioned on `AWS:SourceArn` matching the CloudFront distribution.
- **Encryption in Transit**:
  - Direct S3 Website Endpoints (`s3-website-us-east-1.amazonaws.com`) support **HTTP only** (`80`). Do **not** attach a Bucket Policy denying `aws:SecureTransport: false` on a direct S3 Website bucket—it will break public website access with `403 Forbidden`!
  - For **HTTPS enforcement**, always place **CloudFront + ACM** in front of the **private S3 REST origin** (`Redirect HTTP to HTTPS`) AND enforce `aws:SecureTransport: true` on the S3 REST bucket policy!
- **Public Access Prevention & ACL Hardening**:
  - Never recommend disabling Block Public Access for general data buckets or CloudFront-backed sites (`District M2 B02`).
  - Only when explicitly building a **direct S3 Website Endpoint** without CloudFront (e.g., `State Level Module 2`), keep `BlockPublicAcls=true` + `IgnorePublicAcls=true` + `BucketOwnerEnforced`, unblock **only** `BlockPublicPolicy=false` + `RestrictPublicBuckets=false`, and scope the Bucket Policy strictly to `"Action": "s3:GetObject"` (never `"s3:*"` and never `"s3:ListBucket"`).

### Security Checklist
- **[Mandatory]** Keep `BucketOwnerEnforced` (ACLs disabled) and `BlockPublicAcls=true`, `IgnorePublicAcls=true` on **every** S3 static website bucket.
- **[Mandatory]** For production / CloudFront architectures (`District M2 B02`, `State M1 S1-02`), keep **ALL 4 Block Public Access settings ON** (`true`) and allow access exclusively via **CloudFront OAC** (`cloudfront.amazonaws.com` + `AWS:SourceArn`).
- **[Mandatory]** Enable **Default Encryption (`SSE-S3` for direct website hosting; `SSE-S3` or `SSE-KMS` for CloudFront OAC)** and **Bucket Versioning**.
- **[Recommended]** Grant **only `s3:GetObject`** (never `s3:ListBucket` or `s3:PutObject`) in a direct website bucket policy so anonymous users cannot enumerate bucket keys.
- **[Recommended]** Enable **S3 Server Access Logs** (to a separate private logging bucket) or **CloudFront Standard/Real-Time Logs** + **AWS WAF** on CloudFront distributions.
- **[Optional]** Configure **CORS** (`put-bucket-cors`) only if web fonts or scripts loaded from another origin make cross-origin XHR/fetch requests.
- **[Competition-Specific]** In **State Level Module 2**, make **zero IAM modifications** beyond `LabRole`, keep `SSE-S3`, `Versioning=Enabled`, `assets/` 30-day `STANDARD_IA` lifecycle, exact tags (`env=state-level`, `owner=<competitor-id>`), and ensure `COMPETITOR_ID_HERE` is replaced in HTML.

---

## 9. Monitoring
| Telemetry Source | Metrics / Logs to Monitor | Purpose & Alerting Action |
|---|---|---|
| **Amazon S3 CloudWatch Metrics** (`AWS/S3`) | `BucketSizeBytes`, `NumberOfObjects`, plus Request Metrics (`AllRequests`, `4xxErrors`, `5xxErrors`, `BytesDownloaded`) | Request metrics require enabling a 1-minute filter in S3 Metrics; spikes in `4xxErrors` indicate broken CSS/image paths or missing `index.html`. |
| **S3 Server Access Logs** | HTTP status (`200`, `403`, `404`), Request-URI, `Referer`, `User-Agent`, `TotalTime` | Audit direct website requests and detect `404` broken asset links or hotlinking. *(Deliver logs to a separate private bucket to avoid infinite log-recursion costs!)* |
| **CloudFront Metrics & Logs** (`AWS/CloudFront`) | `Requests`, `4xxErrorRate`, `5xxErrorRate`, `CacheHitRate` *(enable Additional Metrics)* | Monitor edge cache efficiency (`State M1 S1-10`) and alarm via SNS if `5xxErrorRate > 1%` or `4xxErrorRate` spikes. |
| **AWS CloudTrail** | `PutBucketPolicy`, `PutBucketWebsite`, `PutPublicAccessBlock`, `DeleteBucket` | Management events (enabled by default) alert security teams if anyone accidentally disables Block Public Access or modifies website policies. |

---

## 10. Verification

### 1. Console Checks
1. **S3 -> `<BUCKET>` -> Properties**: Verify **Static website hosting** = `Enabled`, Index = `index.html`, Error = `error.html`, and note exact endpoint URL.
2. **S3 -> `<BUCKET>` -> Permissions**: Verify Bucket policy allows only `s3:GetObject` on `arn:aws:s3:::<BUCKET>/*`; verify **Bucket Versioning = Enabled** and **Default encryption = SSE-S3**.
3. **S3 -> `<BUCKET>` -> Management**: Verify lifecycle rule transitions prefix `assets/` to `Standard-IA` after `30` days.
4. **Browser Render Check**: Open `http://<BUCKET>.s3-website-us-east-1.amazonaws.com` in an incognito browser -> open DevTools **Network** tab -> confirm `200 OK` on HTML, CSS (`Content-Type: text/css`), and images (`image/png`/`jpeg`/`svg+xml`), and confirm `error.html` renders on a missing path (`/nonexistent-page`).

### 2. CLI Verification Commands
```bash
# 1. Verify Bucket Hygiene (Website config, BPA, Encryption, Versioning, Lifecycle, Tags)
aws s3api get-bucket-website --bucket "$BUCKET" --region us-east-1
aws s3api get-public-access-block --bucket "$BUCKET" --region us-east-1
aws s3api get-bucket-encryption --bucket "$BUCKET" --region us-east-1
aws s3api get-bucket-versioning --bucket "$BUCKET" --region us-east-1
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET" --region us-east-1
aws s3api get-bucket-tagging --bucket "$BUCKET" --region us-east-1

# 2. Verify MIME Content-Type headers on uploaded objects
aws s3api head-object --bucket "$BUCKET" --key "index.html" --query '{ContentType:ContentType,SSE:ServerSideEncryption}'
aws s3api head-object --bucket "$BUCKET" --key "assets/style.css" --query '{ContentType:ContentType,SSE:ServerSideEncryption}'

# 3. Live HTTP Endpoint Tests (Index, Personalization, CSS MIME, Custom 404 Error Page)
SITE_URL="http://${BUCKET}.s3-website-us-east-1.amazonaws.com"
curl -s -o /dev/null -w "HTTP:%{http_code} MIME:%{content_type}\n" "${SITE_URL}/"
curl -s "${SITE_URL}/" | grep -i "${COMP_ID}"
curl -s -o /dev/null -w "CSS HTTP:%{http_code} MIME:%{content_type}\n" "${SITE_URL}/assets/style.css"
curl -s -o /dev/null -w "404 Test HTTP:%{http_code}\n" "${SITE_URL}/nonexistent-test-page"
```
- **Expected Passing Output**:
  - `HTTP:200 MIME:text/html` (and grep matches `<COMP_ID>`, zero `COMPETITOR_ID_HERE`)
  - `CSS HTTP:200 MIME:text/css`
  - `404 Test HTTP:404` with `error.html` HTML body returned
  - Failure indicator: `HTTP:403` (missing public policy or BPA `BlockPublicPolicy=true`), `MIME:application/octet-stream` (broken CSS/JS styling), or `HTTP:200` returning raw XML `ListBucketResult` (misconfigured policy/URL).

---

## 11. Troubleshooting

### Scenario 1: S3 Website Endpoint Returns `403 Forbidden` (`AccessDenied`)
- **Symptom**: Navigating to `http://<bucket>.s3-website-us-east-1.amazonaws.com` fails with `403 Forbidden` (`Code: AccessDenied`).
- **Diagnosis**: Block Public Access is blocking the public bucket policy (`BlockPublicPolicy=true` or `RestrictPublicBuckets=true`), the Bucket Policy is missing / misses `/*` on the Resource ARN, or objects were encrypted with `SSE-KMS` instead of `SSE-S3`.
- **Diagnostic Commands**:
  ```bash
  aws s3api get-public-access-block --bucket "$BUCKET" --region us-east-1
  aws s3api get-bucket-policy --bucket "$BUCKET" --region us-east-1
  aws s3api head-object --bucket "$BUCKET" --key "index.html" --query 'ServerSideEncryption'
  ```
- **Root Cause**: Most frequently, `BlockPublicPolicy=true` prevented saving the policy or blocks public evaluation, or the Bucket Policy used `arn:aws:s3:::bucket` without `/*` (missing object-level ARN).
- **Fix**: Keep ACL blocks `true`, set `BlockPublicPolicy=false,RestrictPublicBuckets=false` (if direct S3 website hosting), apply `Resource: "arn:aws:s3:::<bucket>/*"`, and ensure objects use `AES256` (`SSE-S3`). *(If using CloudFront instead, keep all BPA `true` and use OAC on the S3 REST endpoint!)*
- **Verification**: `curl -I http://<bucket>.s3-website-us-east-1.amazonaws.com/` returns `HTTP/1.1 200 OK`.

### Scenario 2: HTML Loads Without Styling or Images Broken (`Content-Type` Mismatch)
- **Symptom**: Page text appears unstyled in the browser; DevTools Console logs `Refused to apply style from '.../style.css' because its MIME type ('binary/octet-stream') is not a supported stylesheet MIME type`.
- **Diagnosis**: Objects were uploaded without proper MIME detection (e.g., programmatic upload or missing `.css` MIME map).
- **Diagnostic Commands**:
  ```bash
  aws s3api head-object --bucket "$BUCKET" --key "assets/style.css" --query 'ContentType'
  ```
- **Root Cause**: S3 saved the object with `binary/octet-stream` or `application/octet-stream` instead of `text/css`.
- **Fix**: Update metadata in place using `--metadata-directive REPLACE`:
  ```bash
  aws s3api copy-object --bucket "$BUCKET" --copy-source "${BUCKET}/assets/style.css" \
    --key "assets/style.css" --content-type "text/css" --metadata-directive REPLACE --region us-east-1
  ```
- **Verification**: `head-object` returns `"text/css"` and browser renders full styling after hard refresh (`Ctrl+Shift+R`).

### Scenario 3: CloudFront + OAC Returns `403 AccessDenied` on Root URL `/` (`District M2 B02`, `State M1 S1-02`)
- **Symptom**: Direct `https://<dist>.cloudfront.net/` returns XML `<Code>AccessDenied</Code>`, even though `https://<dist>.cloudfront.net/index.html` works!
- **Diagnosis**: CloudFront **Default root object** was left blank, OR the Origin pointed to the S3 Website endpoint instead of the S3 REST endpoint (`<bucket>.s3.us-east-1.amazonaws.com`), OR the S3 Bucket Policy lacks `AWS:SourceArn` for that distribution.
- **Diagnostic Commands**:
  ```bash
  aws cloudfront get-distribution --id "$DIST_ID" \
    --query 'Distribution.DistributionConfig.{DefaultRootObject:DefaultRootObject,Origins:Origins.Items[*].{Domain:DomainName,OAC:OriginAccessControlId}}'
  ```
- **Root Cause**: Without `DefaultRootObject="index.html"`, CloudFront forwards `/` to S3's REST endpoint, which interprets `/` as a `ListBucket` call rather than `GetObject` (`index.html`), triggering `AccessDenied`.
- **Fix**: Set `DefaultRootObject = "index.html"` on the CloudFront distribution, verify Origin Domain is `<bucket>.s3.us-east-1.amazonaws.com`, and verify Bucket Policy allows `cloudfront.amazonaws.com` with `AWS:SourceArn`.
- **Verification**: `curl -I https://<dist>.cloudfront.net/` returns `HTTP/2 200`.

### Scenario 4: CloudFront Serves Stale Website Content After `aws s3 sync`
- **Symptom**: Updated `index.html` or CSS in S3, yet visitors still see the old version for up to 24 hours.
- **Diagnosis**: CloudFront edge POPs cache objects for the Cache Policy's `DefaultTTL` (86,400 seconds / 24h in `CachingOptimized`).
- **Diagnostic Commands**:
  ```bash
  curl -sI https://<dist>.cloudfront.net/index.html | grep -iE "x-cache|age|cache-control"
  ```
- **Root Cause**: `X-Cache: Hit from cloudfront` indicates edge cache served a stale object prior to TTL expiry.
- **Fix**: Run `aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/index.html" "/assets/*"` (first `1,000` invalidation paths/month are free!).
- **Verification**: Subsequent `curl -I` shows `X-Cache: RefreshHit from cloudfront` or `Miss from cloudfront` with updated content.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Cost Component | Pricing (`us-east-1`) | Billing Traps & Optimization |
|---|---|---|
| **S3 Standard Storage** | `$0.023 / GB-month` | Tiny static sites (`< 100 MB`) cost `< $0.01/mo`. |
| **S3 `STANDARD_IA` Transition** | `$0.0125 / GB-month` + `$0.01 / 1,000` transition requests | **Small-object & 30-day minimum trap**: `STANDARD_IA` bills a minimum of **128 KB per object** and **30 days** storage! For tiny CSS/icons (`< 128 KB`), transitioning to `STANDARD_IA` costs *more* in transition fees/minimum billable size in real production—only apply `assets/` -> `STANDARD_IA` when explicitly required by a compliance/competition specification (`State Module 2`) or for media files `>= 128 KB`! |
| **S3 Versioning** | Each noncurrent version billed at full size | Add a Lifecycle rule to expire noncurrent versions after 30–90 days and abort incomplete multipart uploads after 7 days. |
| **Data Transfer Out (Egress)** | First `100 GB/month` free to internet (AWS Free Tier), then `$0.09/GB` | **CloudFront Advantage**: CloudFront gives `1 TB/month` free egress globally AND S3 -> CloudFront origin fetch is **$0.00/GB**! |

### Safe Dependency-Ordered Cleanup
1. Delete any CloudFront distribution (disable first -> wait `Deployed` -> `aws cloudfront delete-distribution`) and Route 53 Alias record if used.
2. Delete the S3 Bucket Policy (`aws s3api delete-bucket-policy`).
3. Remove **all object versions and delete markers** (required because Versioning is enabled!):
   ```bash
   aws s3api list-object-versions --bucket "$BUCKET" --region us-east-1 \
     --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json > del_versions.json
   # (Run delete-objects for both Versions and DeleteMarkers, or empty via Console "Empty bucket")
   ```
4. Delete the empty bucket: `aws s3api delete-bucket --bucket "$BUCKET" --region us-east-1`.

---

## 13. Competition Quick Notes
- **IndiaSkills 2025 — State Level Module 2 Exact Checklist**:
  - **Region**: `us-east-1` strictly. **IAM**: Zero changes beyond `LabRole`.
  - **Path-Style URL Derivation**: `https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip`.
  - **Personalization**: Replace every `COMPETITOR_ID_HERE` in `.html` files.
  - **Bucket Name**: `state-static-<competitor-id>` (lowercase exact).
  - **Bucket Settings**: `BucketOwnerEnforced`, `BlockPublicAcls=true, IgnorePublicAcls=true, BlockPublicPolicy=false, RestrictPublicBuckets=false`, **`SSE-S3` (`AES256`)**, **`Versioning=Enabled`**, **Lifecycle**: prefix `assets/` -> `STANDARD_IA` at **`30` days**, **Tags**: `env=state-level` & `owner=<competitor-id>`.
  - **Website Config**: Index `index.html`, Error `error.html`, Policy `s3:GetObject` only, verify MIME `Content-Type` on HTML/CSS/images, submit `http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com`.
- **IndiaSkills District M2 (`B02`, `B10`) & State M1 (`S1-02`, `S1-10`)**:
  - **NEVER** turn off Block Public Access when CloudFront is in the diagram! Keep ALL 4 BPA flags `true`, use **S3 REST endpoint** + **CloudFront OAC** + `DefaultRootObject=index.html` + `Compress=true` + caching.
- **Common Exam Traps**:
  1. Confusing `s3-website-us-east-1.amazonaws.com` (HTTP only, direct website) with `s3.us-east-1.amazonaws.com` (REST endpoint for CloudFront OAC).
  2. Uploading `package.zip` or `policy.json` into the website bucket during `aws s3 sync .` without `--exclude`.
  3. Leaving `COMPETITOR_ID_HERE` unreplaced or failing to verify `text/css` MIME `Content-Type`.

---

## 14. Official References
- [Hosting a Static Website Using Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Configuring Permissions for S3 Website Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)
- [Key Differences Between S3 Website Endpoints and REST API Endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html)
- [Restricting Access to Amazon S3 Content Using CloudFront Origin Access Control (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS CLI Reference — `aws s3 website` & `put-bucket-website`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-website.html)
- Related Handbook Guides: [Amazon S3](./amazon-s3.md) | [S3 Bucket Policies & BPA](./s3-bucket-policies.md) | [S3 Encryption](./s3-encryption.md) | [Practical Lab: S3 + CloudFront OAC](../14-Practical-Labs/lab-s3-cloudfront.md)
