# Practical 5: S3 + CloudFront Complete Integration (Private Origin + OAC)

> **End-to-End Implementation Guide**: Hosting a static/web application on a **completely private Amazon S3 bucket** (Block Public Access ON, encrypted with SSE-S3), fronted globally by **Amazon CloudFront** over **HTTPS**, using **Origin Access Control (OAC)**, proper `DefaultRootObject`, cache policies, cache invalidation, and `403`/`404` troubleshooting.

---

## 1. Architecture & Origin Comparison

```mermaid
flowchart LR
    User["Global User Browser"] -->|"HTTPS 443 (TLS 1.2+)"| CF["Amazon CloudFront Distribution (Edge POP + Cache)"]
    CF -->|"Signed SigV4 via Origin Access Control (OAC)"| S3REST["Amazon S3 REST Endpoint (<bucket>.s3.us-east-1.amazonaws.com)"]
    S3REST -->|"Block Public Access: ALL ON | Bucket Policy: Allow CloudFront SourceArn"| Bucket["Private S3 Bucket (SSE-S3, index.html, assets/)"]
```

### Critical Competition Concepts (Steps 14 & 15)
1. **S3 Website Endpoint vs S3 REST Origin**:
   - **S3 Website Endpoint** (`<bucket>.s3-website-us-east-1.amazonaws.com`): HTTP only (no HTTPS to origin), supports directory index `index.html` in subfolders and S3 redirect rules, **CANNOT use OAC** (requires public bucket!). Used ONLY when static S3 hosting without CloudFront is requested (e.g., *State Module 2*).
   - **S3 REST API Endpoint** (`<bucket>.s3.us-east-1.amazonaws.com`): Supports HTTPS, **supports CloudFront OAC (SigV4 signed requests)**, keeps **Block Public Access completely ON**, and works with SSE-KMS + SSE-S3!
2. **Why Private S3 + OAC Is Preferred (`District M2 B02/B10`, `State M1 S1-02/S1-10`)**:
   - Users **cannot bypass CloudFront** (cannot bypass AWS WAF, HTTPS enforcement, or Edge caching by hitting raw S3 URLs directly).
   - **Block Public Access stays 100% enabled**, preventing accidental public data exposure.
   - OAC replaces legacy OAI (Origin Access Identity), supporting all S3 regions, SSE-KMS decryption, and dynamic PUT/POST signing.

---

## 2. Step-by-Step Console Implementation (Steps 1–12)

1. **Create Private S3 Bucket (`us-east-1`)**:
   - Name: `cf-origin-site-<competitor-id>`.
   - **Block all public access**: Keep **ALL 4 boxes CHECKED (ON)**.
   - **Default encryption**: `SSE-S3` (AES-256) enabled; Versioning enabled.
2. **Upload Website Files**:
   - Upload `index.html`, `error.html`, and `assets/style.css` (verify `Content-Type`: `text/html`, `text/css`).
3. **Create CloudFront Distribution**:
   - Search **CloudFront** -> **Create distribution**.
   - **Origin domain**: Select `cf-origin-site-<competitor-id>.s3.us-east-1.amazonaws.com` (the **REST endpoint** — NEVER click "Use website endpoint"!).
   - **Origin access**: Select **Origin access control settings (recommended)** -> **Create new OAC** -> Signing behavior: **Sign requests (recommended)**, Origin type: `S3` -> **Create**.
   - **Default cache behavior**:
     - Viewer protocol policy: **Redirect HTTP to HTTPS**.
     - Allowed HTTP methods: `GET, HEAD`.
     - **Compress objects automatically**: `Yes` (improves cache transfer & performance per `State M1 S1-10`).
     - Cache policy: **CachingOptimized** (recommended for static assets).
   - **Settings**:
     - Price class: Select appropriate price class (e.g., `Use all edge locations` or `North America and Europe` for cost).
     - **Default root object**: Type **`index.html`** (CRITICAL! Without this, hitting `https://dxxxx.cloudfront.net/` asks S3 for `/` and returns `403 AccessDenied`!).
     - *(Optional WSC2024 Day 2)* Attach **AWS WAF** Web ACL!
   - Click **Create distribution**.
4. **Update S3 Bucket Policy (One-click banner or JSON)**:
   - CloudFront displays a blue banner **"The S3 bucket policy needs to be updated"** -> click **Copy policy** -> go to S3 Bucket -> **Permissions** -> **Bucket policy** -> **Edit** -> paste and **Save**.
5. **Verify Distribution Deployed**:
   - Wait until CloudFront Distribution **Status** = `Deployed` (takes ~3–5 minutes).
   - Test `https://<DISTRIBUTION_DOMAIN>/` in browser (`index.html` loads over HTTPS!) and test direct S3 URL `https://<BUCKET>.s3.us-east-1.amazonaws.com/index.html` -> **MUST return `403 AccessDenied`** (proving bucket is truly private!).

---

## 3. Complete AWS CLI v2 Implementation

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export BUCKET_NAME="cf-origin-site-<COMPETITOR_ID>"

# 1-2. Create private encrypted S3 bucket & upload site
aws s3api create-bucket --bucket $BUCKET_NAME --region $AWS_REGION
aws s3api put-public-access-block --bucket $BUCKET_NAME \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket $BUCKET_NAME \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

echo "<h1>Hello via CloudFront + OAC!</h1>" > index.html
aws s3 cp index.html s3://$BUCKET_NAME/index.html --content-type "text/html"

# 3. Create Origin Access Control (OAC)
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config "Name=oac-${BUCKET_NAME},Description=OAC for S3,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3" \
  --query 'OriginAccessControl.Id' --output text)

# 4. Create CloudFront Distribution referencing OAC and DefaultRootObject=index.html
# Managed CachingOptimized policy ID: 658327ea-f89d-4fab-a63d-7e88639e58f6
cat > cf-dist.json << EOF
{
  "CallerReference": "lab5-$(date +%s)",
  "Comment": "Private S3 + CloudFront OAC Lab",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "S3Origin",
        "DomainName": "${BUCKET_NAME}.s3.${AWS_REGION}.amazonaws.com",
        "OriginAccessControlId": "${OAC_ID}",
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3Origin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] },
    "Compress": true,
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
  }
}
EOF

DIST_ID=$(aws cloudfront create-distribution --distribution-config file://cf-dist.json --query 'Distribution.Id' --output text)
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID --query 'Distribution.DomainName' --output text)

# 5. Apply Least-Privilege S3 Bucket Policy Scoped to This Exact Distribution ARN
cat > s3-oac-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET_NAME}/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::${ACCOUNT_ID}:distribution/${DIST_ID}"
        }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET_NAME --policy file://s3-oac-policy.json

# 6. Wait for Deployment and Verify
aws cloudfront wait distribution-deployed --id $DIST_ID
curl -I "https://${DIST_DOMAIN}/"

# 7. Create Cache Invalidation after updating index.html
aws cloudfront create-invalidation --distribution-id $DIST_ID --paths "/*"
```

---

## 4. Troubleshooting `403`, `404`, and Cache Issues (Step 13)

| Error / Symptom | Root Cause | Diagnostic Check | Fix |
|---|---|---|---|
| **`403 AccessDenied` on root `/` only** (`/index.html` works!) | `DefaultRootObject` is blank in CloudFront! | `aws cloudfront get-distribution-config --id $DIST_ID` | Set `DefaultRootObject` = `index.html` (and configure Custom Error Response for SPAs!) |
| **`403 AccessDenied` on all paths** | S3 Bucket Policy missing `cloudfront.amazonaws.com` `SourceArn`, OR OAC not attached to Origin, OR used **Website endpoint** instead of **REST endpoint**, OR object is **SSE-KMS** without granting `cloudfront.amazonaws.com` `kms:Decrypt` in KMS Key Policy! | Inspect Origin DomainName, OAC ID, Bucket Policy, and Object Encryption (`head-object`) | Use `<bucket>.s3.us-east-1.amazonaws.com`, attach OAC, fix `AWS:SourceArn`, grant KMS `Decrypt` if CMK used |
| **`403` vs `404` for missing keys** | By default without `s3:ListBucket`, S3 returns `403 AccessDenied` for non-existent objects (security by design!). For React/Vue SPAs, refreshing `/dashboard` triggers `403`/`404`. | Test `curl -I https://$DIST_DOMAIN/nonexistent` | Add **CloudFront Custom Error Responses**: map HTTP `403` and `404` -> `/index.html` with HTTP response code `200` (for SPAs) or `/error.html` (`404`) |
| **Updated S3 file still serves old version** | Edge POP cached old object until TTL expires | Check `X-Cache: Hit from cloudfront` header via `curl -I` | Run `create-invalidation --paths "/index.html"` (or `/*` sparingly; first 1,000 paths/month free) or use versioned asset filenames (`app.v2.js`) |
