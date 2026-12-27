# Amazon CloudFront

## 1. Introduction

**Amazon CloudFront** is AWS's globally distributed **Content Delivery Network (CDN)** that securely delivers static assets, dynamic APIs, streaming media, and web applications with ultra-low latency and high transfer speeds. CloudFront operates across **600+ Edge Points of Presence (POPs)** and **13 Regional Edge Caches (RECs)** worldwide, terminating TLS connections close to end users, caching cacheable objects at the edge, shielding origin infrastructure from traffic spikes, and integrating seamlessly with **AWS WAF** and **AWS Shield** at the global perimeter.

### S3 Origin Types & Why OAC + Private S3 Is the Gold Standard
| Origin Type | Endpoint Format | HTTPS to Origin? | Supports OAC & Block Public Access ON? | Ideal Use Case |
|---|---|---|---|---|
| **S3 REST API Endpoint (Recommended)** | `<bucket>.s3.us-east-1.amazonaws.com` | **Yes (TLS 1.2+)** | **Yes** (SigV4 signed requests via OAC) | Secure static websites, SPAs, docs/media (`District M2 B02/B10`, `State M1 S1-02/S1-10`) |
| **S3 Static Website Endpoint** | `<bucket>.s3-website-us-east-1.amazonaws.com` | **No (HTTP only)** | **No** (Requires public S3 bucket!) | Legacy S3 redirects or direct S3 hosting *without* CloudFront (e.g., `State M2`) |
| **Custom HTTP Origin (ALB / API GW / EC2)** | `prod-alb-123.us-east-1.elb.amazonaws.com` | **Yes (HTTPS)** | N/A (Protect via custom `X-Origin-Verify` header + SG) | Dynamic apps & microservices (`WSC2024 Day 2 E2` ECS + ALB + WAF) |

### Real-World & Competition Use Cases
- **Private S3 Static & Media Hosting (`IndiaSkills District M2 B02/B10` & `State M1 S1-02/S1-10`)**: Serve S3 documentation and media assets cleanly while keeping **S3 Block Public Access ON** across all 4 settings by configuring **Origin Access Control (OAC)** on the S3 REST origin, setting `DefaultRootObject=index.html`, enabling **Gzip/Brotli automatic compression**, and tuning **Cache Policies & TTLs** alongside **Regional Edge Caches** to maximize cache hit ratio and drastically reduce S3 origin load.
- **Global Dynamic Web & IoT Frontend (`WorldSkills 2024 TP53 Day 2 E2` — `0.50` marks)**: Fronting an Amazon ECS Fargate service behind an [Application Load Balancer](../02-Networking/application-load-balancer.md) with CloudFront + **AWS WAF** (`CLOUDFRONT` scope) to accelerate responses, enforce HTTPS, and block Layer-7 attacks at the edge.
- **Single-Page Applications (React / Vue / Angular)**: Mapping S3's default `403`/`404` missing-key responses via CloudFront **Custom Error Responses** to `/index.html` (`200 OK`) so client-side routing works seamlessly on browser refreshes.

### Advantages & Disadvantages
- **Advantages**: Zero S3-to-CloudFront data transfer fee (S3 egress to CloudFront is **$0.00/GB**!); keeps S3 buckets completely private (`BlockPublicAccess=true`); OAC natively supports SSE-KMS encrypted buckets and all AWS regions; built-in AWS Shield Standard DDoS protection + WAF integration; supports Brotli & Gzip compression; Route 53 Alias queries to CloudFront are free.
- **Disadvantages**: Distribution creation/update propagation across 600+ POPs takes ~3–5 minutes; **ACM TLS certificates and AWS WAF Web ACLs for CloudFront MUST reside strictly in `us-east-1`** regardless of where your origin lives; CloudFront CloudWatch Metrics only publish in `us-east-1`; stale cached objects persist until TTL expiry or explicit Cache Invalidation; deleting a distribution requires disabling it first and waiting for deployment.

### When to Use vs. When NOT to Use
- **Use Amazon CloudFront** for almost every internet-facing HTTP/HTTPS workload—static S3 websites, downloadable media/software artifacts, globally distributed APIs, and dynamic ALB/ECS apps needing edge caching, WAF protection, and custom HTTPS domains.
- **Do NOT use Amazon CloudFront** for non-HTTP TCP/UDP protocols such as raw MQTT, SSH, gaming UDP, or database connections (use [AWS Global Accelerator](../02-Networking/aws-global-accelerator.md) or [Network Load Balancer](../02-Networking/network-load-balancer.md)), or for strictly internal private VPC-only apps (use internal ALB / PrivateLink).

---

## 2. Architecture

CloudFront operates a **two-tier global caching hierarchy** (Edge POPs backed by larger Regional Edge Caches) fronted by AWS Shield & AWS WAF, authenticating privately to S3 via SigV4 **Origin Access Control (OAC)** or forwarding dynamic traffic to an ALB over encrypted HTTPS.

```mermaid
flowchart LR
    User["Global End Users (HTTPS Browser / API Client)"] -->|"DNS Alias A/AAAA"| R53["Amazon Route 53"]
    R53 -->|"Anycast Edge IP"| WAF["AWS WAF (CLOUDFRONT Scope, us-east-1) + Shield"]
    WAF --> POP["CloudFront Edge POP (600+ Locations, TLS 1.2+ ACM us-east-1)"]

    POP -->|"Cache Hit (X-Cache: Hit from cloudfront)"| User
    POP -->|"Cache Miss (Static Content)"| REC["Regional Edge Cache (13 Mid-Tier Caches)"]
    REC -->|"Signed SigV4 Request via OAC"| S3["Private S3 REST Origin (Block Public Access ON, SSE-S3/KMS)"]
    POP -->|"Dynamic /post_data (CachingDisabled + AllViewer)"| ALB["Application Load Balancer -> ECS Fargate"]
```

### Internal Request Flow & Caching Mechanics
1. **Viewer-to-Edge Connection**: Route 53 resolves your custom domain (`app.example.com`) via a free `Alias` record to CloudFront Anycast DNS. The viewer connects to the nearest **Edge POP**, where TLS terminates using an **ACM Certificate issued in `us-east-1`**, and **AWS WAF** inspects Layer-7 headers/URI/body before caching or origin forwarding occurs.
2. **Cache Key Lookup & Compression**: CloudFront computes a Cache Key from the **Cache Policy** (by default `CachingOptimized` includes *only* path + scheme, ignoring varying headers/cookies/query strings to maximize `CacheHitRate`). If `Compress: true` and the client sends `Accept-Encoding: br, gzip`, CloudFront compresses eligible text/HTML/CSS/JS files at the edge (`Brotli` or `Gzip`) and caches compressed variants separately.
3. **Regional Edge Cache (REC) Mid-Tier**: If the local POP misses, CloudFront checks the regional **REC** (which sits between Edge POPs and AWS origins with much larger SSD storage). Popular static objects evicted from small Edge POPs are served from the REC without ever hitting S3 (`District M2 B10`).
4. **Origin Access Control (OAC) SigV4 Signing**: On an S3 origin miss, CloudFront signs the HTTPS `GET`/`HEAD` request using AWS **Signature Version 4 (`SigV4`)** on behalf of `cloudfront.amazonaws.com` with `AWS:SourceArn` matching your exact Distribution ARN. S3 verifies both **Block Public Access** (still ALL ON!) and the **Bucket Policy** before returning the object—even if encrypted with SSE-KMS!

---

## 3. Prerequisites

1. **CRITICAL `us-east-1` Control-Plane Mandates**:
   - **ACM SSL/TLS Certificates** attached to custom CloudFront domains (`Aliases` / `CNAMEs`) **MUST be created/imported in `us-east-1` (`N. Virginia`)**—certificates in `ap-south-1`, `eu-west-1`, or `us-west-2` will NOT appear in the CloudFront dropdown and will throw `InvalidViewerCertificate` in CLI!
   - **AWS WAFv2 Web ACLs** attached to CloudFront **MUST be created with `--scope CLOUDFRONT --region us-east-1`**.
   - **CloudWatch Metrics** for CloudFront (`AWS/CloudFront`) are emitted strictly in **`us-east-1`**.
2. **IAM Permissions**:
   - Competition roles (`LabRole`, `HengHaTeamRole`) or user roles require `cloudfront:*`, `s3:PutBucketPolicy`, `s3:GetBucketPolicy`, `acm:ListCertificates`, and `wafv2:GetWebACL`.
3. **Origin Prerequisites**:
   - **Static S3 Origin**: Private S3 bucket (all 4 Block Public Access toggles `true`, SSE-S3 or SSE-KMS enabled, `index.html` uploaded with `Content-Type: text/html`).
   - **Dynamic ALB Origin (`WSC2024 Day 2`)**: Running ALB DNS name in `us-east-1` serving healthy ECS Fargate tasks.
4. **Local CLI Tools**: **AWS CLI v2**, `curl`, `openssl s_client`, and `dig`.

---

## 4. AWS Console: Complete Implementation

### Task A: Serve Private S3 Static Site via CloudFront + OAC (`District M2 B02/B10`, `State M1 S1-02/S1-10`)
1. Verify your S3 bucket (`state-static-<competitor-id>` or `cf-docs-prod-<id>`) in **`us-east-1`** has:
   - **Block all public access**: **ON** (all 4 boxes checked!).
   - **Default encryption**: `SSE-S3` (or `SSE-KMS` with key policy updated later).
   - Uploaded `index.html`, `error.html`, and `assets/` with accurate `Content-Type` metadata (`text/html`, `text/css`).
2. In the AWS Console search bar, search **`CloudFront`** and click **Create distribution**.
3. **Origin Settings**:
   - **Origin domain**: Click the search box and select your S3 bucket's **REST endpoint** (`<bucket>.s3.us-east-1.amazonaws.com`).
     - *CRITICAL WARNING*: If CloudFront shows a yellow warning suggesting *"Use website endpoint"*, **IGNORE IT!** Clicking "Use website endpoint" breaks OAC and forces you to disable S3 Block Public Access!
   - **Origin access**: Select **Origin access control settings (recommended)**.
   - Click **Create new OAC** -> keep **Sign requests (recommended)**, Origin type **S3** -> click **Create**.
4. **Default Cache Behavior**:
   - **Viewer protocol policy**: Select **Redirect HTTP to HTTPS** (*Enforces TLS everywhere*).
   - **Allowed HTTP methods**: `GET, HEAD` (add `OPTIONS` if CORS preflight is needed).
   - **Compress objects automatically**: Select **Yes** (*Enables Brotli & Gzip edge compression per `B10`/`S1-10`*).
   - **Cache key and origin requests**: Select **Cache policy and origin request policy (recommended)**:
     - **Cache policy**: Choose **`CachingOptimized`** (`MinTTL: 1s`, `DefaultTTL: 86400s / 24h`, `MaxTTL: 31536000s / 1yr`, Brotli + Gzip enabled, zero headers/cookies/query strings in cache key for maximum hit rate).
     - *(Optional Custom Cache Policy)*: Click **Create policy** if you need specific TTLs (e.g., `DefaultTTL=3600`, `MaxTTL=86400`) or want to include a specific query parameter like `?v=`.
5. **Web Application Firewall (WAF)**:
   - Select **Enable security protections** (or **Use existing WAF Web ACL** in `us-east-1` for `WSC2024 Day 2`!).
6. **Settings**:
   - **Price class**: Choose `Use all edge locations (best performance)` (or `Use only North America and Europe` for cost savings).
   - **Alternate domain name (CNAME)** & **Custom SSL certificate**: *(If custom domain is used)* Add `www.example.com` and select your **`us-east-1` ACM Certificate**.
   - **Default root object**: Type **`index.html`** (*CRITICAL! Without this, requests to `/` return `403 AccessDenied`!*).
   - **Standard logging**: Optional S3 log bucket (`cf-access-logs-<id>`).
   - **Description**: Clear description (`Private S3 OAC Docs & Media CDN`).
7. Click **Create distribution**.
8. **Apply the OAC S3 Bucket Policy (MANDATORY)**:
   - Immediately after creation, CloudFront displays a blue banner: **"The S3 bucket policy needs to be updated"**.
   - Click **Copy policy** -> click **Go to S3 bucket permissions to update policy** -> **Edit Bucket policy** -> paste policy -> **Save changes**.
9. **Configure Custom Error Responses (`403` / `404`)**:
   - Return to your CloudFront Distribution -> **Error pages** tab -> **Create custom error response**:
     - **HTTP error code**: `403: Forbidden` -> **Customize error response**: `Yes` -> **Response page path**: `/error.html` (or `/index.html` for React/Vue SPAs!) -> **HTTP Response code**: `404: Not Found` (or `200: OK` for SPAs!) -> **Error caching minimum TTL**: `10` seconds (*Why*: Prevents caching transient errors for 5 minutes!).
     - Repeat for `404: Not Found`.

### Task B: Fronting an ALB + ECS Fargate Dynamic Web Service (`WSC2024 Day 2 E2`)
1. In **CloudFront** -> **Create distribution**:
   - **Origin domain**: Paste your ALB DNS (`<alb-name>.us-east-1.elb.amazonaws.com`).
   - **Protocol**: `HTTPS only` (if ALB has ACM cert) or `HTTP only` (for internal/testing ALB on port 80; viewer-to-CloudFront remains `Redirect HTTP to HTTPS`!).
   - **Add custom header**: Header name **`X-Origin-Verify`**, Value `<random-secret-token>` (*Why*: Configure ALB Listener Rule to forward ONLY requests matching this header so attackers cannot bypass CloudFront + WAF by hitting the ALB DNS directly!).
2. **Default Cache Behavior (Dynamic APIs `/post_data`, `/get_value`)**:
   - **Allowed HTTP methods**: `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
   - **Cache policy**: **`CachingDisabled`** (*CRITICAL for dynamic POST/GET APIs so stale blood-pressure/enterprise data is never cached!*).
   - **Origin request policy**: **`AllViewer`** (forwards client `Host`, query strings `?id=01`, headers, and cookies to ALB/ECS).
   - *(Tip)*: Add a second Cache Behavior for `/static/*` or `*.css` using **`CachingOptimized`** so static frontend files cache at the edge while APIs stay dynamic!

### Task C: Run a Cache Invalidation
1. Open your Distribution -> **Invalidations** tab -> **Create invalidation**.
2. Enter object paths one per line: `/index.html` (or `/*` to purge entire edge cache — note `/*` counts as just **1** path out of 1,000 free monthly paths!).
3. Click **Create invalidation** -> wait ~30–60 seconds until Status = `Completed`.

---

## 5. AWS CLI: Complete Implementation

Set your environment variables:
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export BUCKET_NAME="cf-private-site-<COMPETITOR_ID>"
```

### 1. Create Private Encrypted S3 Origin (Block Public Access ALL ON) & Upload Site
```bash
aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"

aws s3api put-public-access-block --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

aws s3api put-bucket-encryption --bucket "$BUCKET_NAME" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}'

echo "<h1>Private S3 + CloudFront OAC Verified</h1>" > index.html
echo "<h1>404 - Page Not Found</h1>" > error.html
aws s3 cp index.html "s3://${BUCKET_NAME}/index.html" --content-type "text/html"
aws s3 cp error.html "s3://${BUCKET_NAME}/error.html" --content-type "text/html"
```

### 2. Create Origin Access Control (OAC)
```bash
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config "Name=oac-${BUCKET_NAME},Description=SigV4 OAC for private S3 REST origin,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3" \
  --query 'OriginAccessControl.Id' --output text)

echo "OAC_ID=$OAC_ID"
```
- **Key parameters**:
  - `SigningProtocol=sigv4` & `SigningBehavior=always`: Instructs CloudFront to cryptographically sign every origin request using AWS SigV4.
  - `OriginAccessControlOriginType=s3`: Targets S3 REST endpoints cleanly.
- **Expected output**: `OAC_ID=E2XXXXXXXXXXXX`. Capture `<OAC_ID>`.

### 3. Create Custom Cache Policy (Optional — or Use Managed `CachingOptimized`)
```bash
# Managed CachingOptimized ID: 658327ea-f89d-4fab-a63d-7e88639e58f6
# Managed CachingDisabled ID:  4135ea2d-6df8-44a3-9df3-4b5a84be39ad
# Custom policy example (1h default TTL, 24h max TTL, Brotli+Gzip enabled):
CACHE_POLICY_ID=$(aws cloudfront create-cache-policy \
  --cache-policy-config '{
    "Name": "StaticDocs-1h-Brotli",
    "DefaultTTL": 3600,
    "MaxTTL": 86400,
    "MinTTL": 60,
    "ParametersInCacheKeyAndForwardedToOrigin": {
      "EnableAcceptEncodingGzip": true,
      "EnableAcceptEncodingBrotli": true,
      "HeadersConfig": {"HeaderBehavior": "none"},
      "CookiesConfig": {"CookieBehavior": "none"},
      "QueryStringsConfig": {"QueryStringBehavior": "none"}
    }
  }' --query 'CachePolicy.Id' --output text)

echo "CACHE_POLICY_ID=$CACHE_POLICY_ID"
```

### 4. Create CloudFront Distribution (With OAC, Compression, `DefaultRootObject`, Custom Errors, Optional WAF/ACM)
```bash
cat > cf-distribution.json << EOF
{
  "CallerReference": "cf-oac-$(date +%s)",
  "Comment": "Private S3 OAC Distribution - us-east-1",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "PriceClass": "PriceClass_All",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "S3PrivateOrigin",
        "DomainName": "${BUCKET_NAME}.s3.${AWS_REGION}.amazonaws.com",
        "OriginAccessControlId": "${OAC_ID}",
        "S3OriginConfig": {
          "OriginAccessIdentity": ""
        }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3PrivateOrigin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": {
      "Quantity": 2,
      "Items": ["GET", "HEAD"],
      "CachedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] }
    },
    "Compress": true,
    "CachePolicyId": "${CACHE_POLICY_ID}"
  },
  "CustomErrorResponses": {
    "Quantity": 2,
    "Items": [
      {
        "ErrorCode": 403,
        "ResponsePagePath": "/error.html",
        "ResponseCode": "404",
        "ErrorCachingMinTTL": 10
      },
      {
        "ErrorCode": 404,
        "ResponsePagePath": "/error.html",
        "ResponseCode": "404",
        "ErrorCachingMinTTL": 10
      }
    ]
  }
}
EOF

DIST_OUT=$(aws cloudfront create-distribution --distribution-config file://cf-distribution.json --output json)
DIST_ID=$(echo "$DIST_OUT" | jq -r '.Distribution.Id')
DIST_DOMAIN=$(echo "$DIST_OUT" | jq -r '.Distribution.DomainName')
echo "DIST_ID=$DIST_ID | DIST_DOMAIN=$DIST_DOMAIN"
```
- **Note on optional WAF & ACM (`us-east-1`)**: To attach AWS WAF or custom ACM certificate in `cf-distribution.json`, add `"WebACLId": "arn:aws:wafv2:us-east-1:${ACCOUNT_ID}:global/webacl/<NAME>/<ID>"` and `"Aliases": {"Quantity":1,"Items":["www.example.com"]}` + `"ViewerCertificate": {"ACMCertificateArn":"arn:aws:acm:us-east-1:${ACCOUNT_ID}:certificate/<UUID>","SSLSupportMethod":"sni-only","MinimumProtocolVersion":"TLSv1.2_2021"}`.
- **Expected output**: Returns `DIST_ID` (e.g., `E1ABCXYZ12345`) and `DIST_DOMAIN` (`d1234abcd.cloudfront.net`). Capture both!

### 5. Apply OAC Bucket Policy, Wait for Deployment & Test Invalidation
```bash
cat > s3-oac-bucket-policy.json << EOF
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

aws s3api put-bucket-policy --bucket "$BUCKET_NAME" --policy file://s3-oac-bucket-policy.json

# Wait until global edge deployment finishes (~3-5 mins)
aws cloudfront wait distribution-deployed --id "$DIST_ID"

# Create Cache Invalidation after updating index.html
aws cloudfront create-invalidation \
  --distribution-id "$DIST_ID" \
  --paths "/index.html" "/error.html"
```
- **Expected output (`create-invalidation`)**: JSON showing `"Status": "InProgress"` and an `Invalidation.Id`.

### 6. Modify Distribution (`ETag` Pattern), Disable, and Delete
```bash
# Modifying or disabling REQUIRES fetching current Config + ETag!
aws cloudfront get-distribution-config --id "$DIST_ID" > dist-cfg-full.json
ETAG=$(jq -r '.ETag' dist-cfg-full.json)

# Flip Enabled -> false (required before deletion!)
jq '.DistributionConfig | .Enabled = false' dist-cfg-full.json > dist-disable.json
aws cloudfront update-distribution --id "$DIST_ID" --if-match "$ETAG" --distribution-config file://dist-disable.json

aws cloudfront wait distribution-deployed --id "$DIST_ID"

# Fetch NEW ETag after disable completes, then delete distribution
NEW_ETAG=$(aws cloudfront get-distribution --id "$DIST_ID" --query 'ETag' --output text)
aws cloudfront delete-distribution --id "$DIST_ID" --if-match "$NEW_ETAG"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

A CloudFront Distribution is a **globally replicated edge configuration**—not a regional VM you boot or ssh into. Every mutation increments an **optimistic-locking `ETag`** and propagates asynchronously across 600+ Edge POPs:

| Lifecycle State | Trigger / API | Duration | Operational Effect |
|---|---|---|---|
| **Creating (`InProgress`)** | `create-distribution` (`Enabled: true`) | ~3–5 minutes | Config replicates globally across Edge POPs and Regional Edge Caches |
| **Active (`Deployed`, `Enabled: true`)** | Propagation complete | Continuous | Serves live viewer traffic, applies WAF, caches assets, emits metrics to `us-east-1` |
| **Updating (`InProgress`)** | `update-distribution --if-match <ETAG>` | ~2–5 minutes | Existing POPs keep serving old config seamlessly until new config converges (zero downtime!) |
| **Cache Purge (`Invalidating`)** | `create-invalidation` | ~15–60 seconds | Evicts matching cached keys from all Edge POPs & RECs (causes temporary origin fetch on next request) |
| **Disabled (`Deployed`, `Enabled: false`)** | `update-distribution` (`Enabled: false`) | ~3–5 minutes | Stops serving all content (`403 Forbidden` to viewers) and stops incurring request/egress fees; **MANDATORY prerequisite before deletion** |
| **Deleted** | `delete-distribution --if-match <ETAG>` | Immediate | Permanently frees the distribution ID and custom CNAME bindings (note: S3 origin & OAC remain untouched until deleted separately) |

---

## 7. Service-to-Service Integration

```mermaid
flowchart TB
    R53["Amazon Route 53 (Alias A/AAAA)"] --> WAF["AWS WAF Web ACL (CLOUDFRONT Scope, us-east-1)"]
    WAF --> CF["Amazon CloudFront + ACM Cert (us-east-1)"]

    CF -->|"Path: /assets/* or / (OAC SigV4)"| S3["Private S3 REST Origin (SSE-KMS + BPA ON)"]
    S3 -.->|"Decrypts via KMS Key Policy (cloudfront.amazonaws.com)"| KMS["AWS KMS CMK (us-east-1)"]

    CF -->|"Path: /post_data & /get_value (X-Origin-Verify)"| ALB["Application Load Balancer (SG Restricted)"]
    ALB -->|"Target Group"| ECS["ECS Fargate Tasks (WSC2024 Day 2 E2)"]
```

### Integration 1: Private S3 Origin + OAC + SSE-KMS (`District M2 B02/B10`, `State M1 S1-02/S1-10`)
- **Purpose**: Achieve defense-in-depth static/media hosting where S3 **Block Public Access stays 100% ON**, objects are encrypted at rest, and only your exact CloudFront Distribution can fetch objects.
- **CRITICAL SSE-KMS Gotcha**: If S3 objects use **SSE-KMS** (`CMK`) instead of `SSE-S3`, the S3 bucket policy alone is **NOT enough**—you MUST also add a statement to the **KMS Key Policy** allowing `cloudfront.amazonaws.com` to call `kms:Decrypt`, `kms:Encrypt`, and `kms:GenerateDataKey*` conditioned on `"AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>"`! Without this KMS policy statement, CloudFront receives `403 AccessDenied` from S3!
- **Testing**: `curl -I https://<DIST_DOMAIN>/index.html` returns `200 OK`; `curl -I https://<BUCKET>.s3.us-east-1.amazonaws.com/index.html` returns `403 AccessDenied`.

### Integration 2: CloudFront + ALB + ECS Fargate + AWS WAF (`WSC2024 Day 2 E2`)
- **Purpose**: Front containerized microservices (`stub1.zip` Blood Pressure / Enterprise API behind ALB) with global edge TLS, DDoS protection, and WAF rules.
- **Preventing ALB Bypass**:
  1. Inject secret custom origin header `X-Origin-Verify: <RANDOM_SECRET>` in CloudFront Origin settings and configure ALB Listener Rule (`HTTP Header X-Origin-Verify == <RANDOM_SECRET> -> Forward to Target Group`; default rule -> `403 Fixed Response`).
  2. Restrict ALB Security Group ingress port `80`/`443` exclusively to the AWS-managed prefix list **`com.amazonaws.global.cloudfront.origin-facing`** (note: NEVER open `0.0.0.0/0` on protected resources in `WSC2024 Day 2 C2`!).

### Integration 3: Route 53 Alias + ACM (`us-east-1`) + Response Headers Policy
- **Purpose**: Serve `https://www.example.com` with free Route 53 Apex/Subdomain Alias queries and automated security headers (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`) injected directly at the CloudFront edge without modifying S3 or backend code!

---

## 8. Security and Encryption

- **Viewer-to-CloudFront Encryption (In Transit)**:
  - Always set `ViewerProtocolPolicy` to **`redirect-to-https`** (or `https-only` for strict APIs).
  - Enforce `MinimumProtocolVersion`: **`TLSv1.2_2021`** (disables deprecated SSLv3, TLS 1.0, and TLS 1.1).
  - Issue custom domain certificates via **AWS Certificate Manager (ACM) strictly in `us-east-1`**.
- **CloudFront-to-Origin Encryption**:
  - S3 REST origins automatically communicate over HTTPS when configured (`https-only` / S3 default); S3 Website endpoints only support unencrypted HTTP (`http-only`)!
  - ALB/custom origins should use `https-only` with matching SAN certificates when public TLS is active on the ALB.
- **S3 Origin Access Security (`OAC` + Block Public Access)**:
  - Always use **Origin Access Control (OAC)**—never legacy OAI—and keep all four **S3 Block Public Access** flags (`BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets`) set to **`true`**.
  - Scope the S3 Bucket Policy (and KMS Key Policy if SSE-KMS is used) using `"Condition": {"StringEquals": {"AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>"}}` to defeat cross-tenant confused-deputy access.
- **Perimeter Defense & Access Control**:
  - Attach an **AWS WAFv2 Web ACL** (`--scope CLOUDFRONT`, `--region us-east-1`) with `AWSManagedRulesCommonRuleSet` and rate-limiting rules.
  - Use **CloudFront Signed URLs** or **Signed Cookies** for private/paid downloads rather than exposing static buckets.
  - Use **Geographic Restrictions** (allowlist/blocklist countries) when compliance requires regional content blocking.

### Security Checklist
- **[Mandatory]** Keep **S3 Block Public Access ALL ON** (`true`) and access S3 origins exclusively via **CloudFront Origin Access Control (OAC)** targeting the S3 **REST** endpoint.
- **[Mandatory]** Enforce `ViewerProtocolPolicy: redirect-to-https` and `MinimumProtocolVersion: TLSv1.2_2021` with an **ACM Certificate in `us-east-1`**.
- **[Mandatory]** Scope S3 Bucket Policies (and SSE-KMS Key Policies) with `"AWS:SourceArn"` matching your exact CloudFront Distribution ARN.
- **[Recommended]** Attach an **AWS WAFv2 (`CLOUDFRONT` scope, `us-east-1`)** Web ACL and a CloudFront **Response Headers Policy** (`SecurityHeadersPolicy`).
- **[Recommended]** For ALB origins, enforce both the AWS managed prefix list `com.amazonaws.global.cloudfront.origin-facing` on the ALB Security Group AND a secret `X-Origin-Verify` header rule on the ALB Listener.
- **[Optional]** Enable CloudFront Standard Logs (to a private encrypted S3 bucket with lifecycle expiration) or Real-Time Logs (to Kinesis Data Streams).
- **[Competition-Specific]** In `District M2 B02/B10` and `State M1 S1-02/S1-10`, **NEVER disable Block Public Access** to fix `403` errors; in `WSC2024 Day 2 E2`, connect CloudFront + WAF in front of your ALB and submit the CloudFront HTTPS URL in Cloud Raiser Inputs.

---

## 9. Monitoring

- **CRITICAL Region Note**: CloudFront CloudWatch Metrics (`AWS/CloudFront`) are published **ONLY in `us-east-1` (`N. Virginia`)**!
- **Core Metrics (`AWS/CloudFront`)**:
  - `Requests`: Total HTTP/HTTPS requests served.
  - `BytesDownloaded` & `BytesUploaded`: Viewer data transfer volume.
  - `4xxErrorRate` & `5xxErrorRate`: Percentage of client (`403`/`404`) and origin (`502`/`504`) errors.
  - **`CacheHitRate`** *(Additional Metric — enable under CloudFront -> Telemetry -> Monitoring)*: Percentage of requests served from Edge POP/REC without hitting the origin (target `> 85%–95%` for static sites!).
  - `OriginLatency`: Time taken by S3/ALB to respond on cache misses.
- **CloudWatch Alarms**: Alert via [SNS](./sns-notifications.md) when `5xxErrorRate > 1%` for 3 consecutive minutes or `CacheHitRate < 70%` on static distributions.
- **Access Logs & CloudTrail**:
  - Enable **Standard Logging** (v1 to S3 or v2 to CloudWatch Logs/S3/Firehose) for request-level debugging (`x-edge-result-type`: `Hit`, `Miss`, `Error`).
  - CloudTrail records control-plane calls (`CreateDistribution`, `UpdateDistribution`, `CreateInvalidation`, `CreateOriginAccessControl`) in `us-east-1`.

---

## 10. Verification

1. **Verify Distribution Deployed & OAC/Compression Enabled**:
   ```bash
   aws cloudfront get-distribution --id "$DIST_ID" \
     --query 'Distribution.{Status:Status,Domain:DomainName,Enabled:DistributionConfig.Enabled,Root:DistributionConfig.DefaultRootObject,Compress:DistributionConfig.DefaultCacheBehavior.Compress}'
   ```
   - **Pass Indicator**: `Status: "Deployed"`, `Enabled: true`, `Root: "index.html"`, `Compress: true`.
2. **Verify Edge Caching (`Miss` -> `Hit`), TLS, & Compression**:
   ```bash
   # Request 1 (Edge POP caches compressed object)
   curl -I -s -H "Accept-Encoding: br, gzip" "https://${DIST_DOMAIN}/" | grep -iE "HTTP/|x-cache|content-encoding|via"
   # Request 2 (Served straight from Edge POP!)
   curl -I -s -H "Accept-Encoding: br, gzip" "https://${DIST_DOMAIN}/" | grep -iE "HTTP/|x-cache|content-encoding|age"
   ```
   - **Pass Indicator**: `HTTP/2 200`, `content-encoding: br` (or `gzip`), 1st request `x-cache: Miss from cloudfront`, 2nd request **`x-cache: Hit from cloudfront`** with incrementing `age:` header!
3. **Verify Private S3 Origin Cannot Be Bypassed**:
   ```bash
   curl -I -s "https://${BUCKET_NAME}.s3.us-east-1.amazonaws.com/index.html" | head -n 1
   ```
   - **Pass Indicator**: Returns **`HTTP/1.1 403 Forbidden`** (`AccessDenied`), confirming Block Public Access is intact and direct origin bypass is impossible!

---

## 11. Troubleshooting

### Issue 1: `403 AccessDenied` on Root `/` While `/index.html` Works
- **Symptom**: `https://dxxxx.cloudfront.net/index.html` loads `200 OK`, **but** `https://dxxxx.cloudfront.net/` returns XML `<Error><Code>AccessDenied</Code></Error>`.
- **Diagnosis**: `DefaultRootObject` was left empty when creating the distribution, so CloudFront requests `/` (an S3 list operation) instead of `/index.html`, and S3 denies `s3:ListBucket`!
- **Diagnostic Command**:
  ```bash
  aws cloudfront get-distribution-config --id "$DIST_ID" --query 'DistributionConfig.DefaultRootObject'
  ```
- **Root Cause**: Empty `DefaultRootObject` (and note: `DefaultRootObject` applies *only* to root `/`, not subdirectories like `/docs/` unless a CloudFront Function rewrites `/docs/` -> `/docs/index.html`!).
- **Fix**: Set `DefaultRootObject` to **`index.html`** (via Console **Settings -> Edit** or `update-distribution`).
- **Verification**: Wait for `Deployed` status -> `curl -I https://${DIST_DOMAIN}/` returns `HTTP/2 200`.

### Issue 2: `403 AccessDenied` on ALL Paths With S3 + OAC (`District M2 B02` / `State M1 S1-02`)
- **Symptom**: Every object (`/index.html`, `/assets/logo.png`) returns `403 AccessDenied` through CloudFront.
- **Diagnosis**: One of four common misconfigurations:
  1. Origin domain was set to S3 **Website Endpoint** (`s3-website-us-east-1`) instead of **REST Endpoint** (`s3.us-east-1`).
  2. S3 **Bucket Policy** omits `"Service": "cloudfront.amazonaws.com"` or has wrong `AWS:SourceArn` Distribution ID.
  3. Objects inside S3 are encrypted with **SSE-KMS (CMK)**, and the KMS Key Policy does NOT allow `cloudfront.amazonaws.com` `kms:Decrypt`!
  4. Object doesn't exist in S3 (remember: without `s3:ListBucket`, S3 returns `403`, NOT `404`, for missing keys!).
- **Diagnostic Commands**:
  ```bash
  aws cloudfront get-distribution-config --id "$DIST_ID" --query 'DistributionConfig.Origins.Items[0].{Domain:DomainName,OAC:OriginAccessControlId}'
  aws s3api get-bucket-policy --bucket "$BUCKET_NAME" --query Policy --output text
  aws s3api head-object --bucket "$BUCKET_NAME" --key "index.html" --query '{SSE:ServerSideEncryption,KMS:SSEKMSKeyId}'
  ```
- **Fix**: Ensure REST Origin (`<bucket>.s3.us-east-1.amazonaws.com`), attach OAC ID, apply exact `AWS:SourceArn` bucket policy, and add `cloudfront.amazonaws.com` `kms:Decrypt` to KMS Key Policy if `ServerSideEncryption == "aws:kms"`.
- **Verification**: `curl -I https://${DIST_DOMAIN}/index.html` returns `HTTP/2 200`.

### Issue 3: Newly Uploaded `index.html` Still Shows Old Content
- **Symptom**: After `aws s3 cp index.html s3://$BUCKET_NAME/`, browsers still see yesterday's version (`x-cache: Hit from cloudfront`).
- **Diagnosis**: CloudFront Edge POPs and Regional Edge Caches hold cached objects until `DefaultTTL` (`86400s` = 24 hours in `CachingOptimized`) expires.
- **Diagnostic Command**:
  ```bash
  curl -I -s "https://${DIST_DOMAIN}/index.html" | grep -iE "x-cache|age|etag"
  ```
- **Root Cause**: Active edge cache TTL hasn't expired yet.
- **Fix**: Run `aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/index.html"` (for production CI/CD, use content-hashed filenames like `app.9f8a2b.js` so only `/index.html` ever needs invalidation!).
- **Verification**: Next `curl -I` shows `x-cache: RefreshHit from cloudfront` or `Miss from cloudfront` with updated `etag` and `age: 0`.

### Issue 4: `InvalidViewerCertificate` When Attaching Custom SSL Certificate
- **Symptom**: Console hides your ACM certificate or CLI `create-distribution` fails with `InvalidViewerCertificate: The specified SSL certificate doesn't exist, isn't in us-east-1 region, isn't valid, or doesn't include a valid certificate chain`.
- **Diagnosis**: ACM Certificate was created in another region (e.g., `ap-south-1`), or isn't `ISSUED` yet, or doesn't cover the domain listed in `Aliases`.
- **Diagnostic Command**:
  ```bash
  aws acm list-certificates --region us-east-1 --query 'CertificateSummaryList[*].{Domain:DomainName,Status:Status,Arn:CertificateArn}'
  ```
- **Root Cause**: Certificate created outside `us-east-1` or mismatching SAN domain.
- **Fix**: Request and DNS-validate the ACM Certificate specifically in **`--region us-east-1`** covering both `example.com` and `*.example.com`.
- **Verification**: `update-distribution` attaches the `us-east-1` ACM ARN cleanly and HTTPS handshake succeeds (`openssl s_client -connect www.example.com:443 -servername www.example.com`).

### Issue 5: Dynamic API `POST`/`GET` Caching Stale Data (`WSC2024 Day 2`)
- **Symptom**: `GET /get_value?id=01` returns outdated values after `POST /post_data` updated Aurora, OR `POST` fails with `403`/`405`.
- **Diagnosis**: Default Cache Behavior allowed only `GET, HEAD` or attached `CachingOptimized` instead of `CachingDisabled` + `AllViewer`.
- **Fix**: Set Allowed Methods to `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`, Cache Policy to **`CachingDisabled`**, and Origin Request Policy to **`AllViewer`** on API paths.
- **Verification**: Repeated `GET /get_value?id=01` requests return `x-cache: Miss from cloudfront` and reflect live Aurora updates immediately.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
- **AWS Free Tier**: **1 TB/month of Data Transfer Out**, **10,000,000 HTTP/HTTPS requests/month**, and **2,000,000 CloudFront Function invocations/month** FREE!
- **Standard Data Transfer Out**: ~$0.085/GB in US/Europe (higher in Asia/South America; selecting `PriceClass_100` restricts POPs to US/EU to limit egress cost when regional users are concentrated there, whereas `PriceClass_All` uses all global POPs).
- **Origin-to-CloudFront Transfer**: **S3, EC2, and ALB data transfer INTO CloudFront is $0.00/GB (FREE!)**—making CloudFront + S3 often **cheaper** than serving raw S3 directly (`$0.09/GB`)!
- **Invalidation Cost**: First **1,000 invalidation paths/month are FREE**; **$0.005 per path** thereafter. **Pro Tip**: Invalidating `/*` counts as **1 single path**, whereas invalidating 500 individual filenames counts as 500 paths!
- **Cost Traps**: Leaving an unused distribution active with high traffic or forgotten Real-Time Logs streaming to Kinesis Data Streams (`24/7` shard charges) or expensive WAF Bot Control rule groups.

### Dependency-Ordered Cleanup
```bash
# 1. Disable CloudFront Distribution first (CANNOT delete an Enabled distribution!)
aws cloudfront get-distribution-config --id "$DIST_ID" > dist-cfg.json
ETAG=$(jq -r '.ETag' dist-cfg.json)
jq '.DistributionConfig | .Enabled = false' dist-cfg.json > dist-off.json
aws cloudfront update-distribution --id "$DIST_ID" --if-match "$ETAG" --distribution-config file://dist-off.json

# 2. Wait ~3-5 mins for global disabled state propagation
aws cloudfront wait distribution-deployed --id "$DIST_ID"

# 3. Delete Distribution using new ETag
DEL_ETAG=$(aws cloudfront get-distribution --id "$DIST_ID" --query 'ETag' --output text)
aws cloudfront delete-distribution --id "$DIST_ID" --if-match "$DEL_ETAG"

# 4. Delete Origin Access Control (OAC) & Custom Cache Policy
OAC_ETAG=$(aws cloudfront get-origin-access-control --id "$OAC_ID" --query 'ETag' --output text)
aws cloudfront delete-origin-access-control --id "$OAC_ID" --if-match "$OAC_ETAG"

CP_ETAG=$(aws cloudfront get-cache-policy --id "$CACHE_POLICY_ID" --query 'ETag' --output text)
aws cloudfront delete-cache-policy --id "$CACHE_POLICY_ID" --if-match "$CP_ETAG"

# 5. Empty & Delete S3 Bucket (if no longer needed)
aws s3 rm "s3://${BUCKET_NAME}" --recursive
aws s3api delete-bucket --bucket "$BUCKET_NAME" --region us-east-1
```

---

## 13. Competition Quick Notes

- **`IndiaSkills District M2 B02 & B10` / `State M1 S1-02 & S1-10`**:
  1. Keep **S3 Block Public Access ALL ON** (`true`)!
  2. Pick S3 **REST** Endpoint (`<bucket>.s3.us-east-1.amazonaws.com`) — **NEVER** click "Use website endpoint"!
  3. Attach **Origin Access Control (OAC)** + update S3 Bucket Policy with `cloudfront.amazonaws.com` & `AWS:SourceArn`.
  4. Set **`DefaultRootObject=index.html`**.
  5. Enable **Automatic Compression (`Compress: true`)**, **Regional Edge Caches** (built-in), and **`CachingOptimized`** TTL tuning!
  6. Add **Custom Error Responses (`403`/`404`)** and run an invalidation (`/*`) after content updates.
- **`WSC2024 Day 2 E2` (`0.50` marks)**: Front your ECS Fargate ALB with **CloudFront + AWS WAF** (`CachingDisabled` + `AllViewer` for APIs `/post_data` and `/get_value`), wait for `Deployed`, and submit the CloudFront HTTPS URL in Cloud Raiser Inputs!
- **Universal `us-east-1` Rule**: ACM certificates, AWS WAF `CLOUDFRONT` Web ACLs, and CloudWatch CloudFront Metrics ALL live strictly in **`us-east-1`**.
- **Rapid Verification One-Liner**:
  ```bash
  curl -I -s -H "Accept-Encoding: br, gzip" "https://<DIST_DOMAIN>/" | grep -iE "HTTP/|x-cache|content-encoding"
  ```

---

## 14. Official References

- [What Is Amazon CloudFront?](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Restricting Access to an Amazon S3 Origin Using Origin Access Control (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Understanding CloudFront Cache Policies & TTLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
- [Using Custom Error Pages and Error Caching](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/GeneratingCustomErrorResponses.html)
- [Requirements for Using SSL/TLS Certificates with CloudFront (`us-east-1` ACM)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)
- [Related Handbook Guides: Practical Lab 5 — S3 + CloudFront OAC](../14-Practical-Labs/lab-s3-cloudfront.md) | [Amazon Route 53](../02-Networking/amazon-route-53.md) | [Application Load Balancer](../02-Networking/application-load-balancer.md)
