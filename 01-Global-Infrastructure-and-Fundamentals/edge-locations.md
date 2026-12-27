# Edge Locations

## 1. Introduction

**AWS Edge Locations** (Points of Presence / POPs), **Regional Edge Caches (RECs)**, and **AWS Local Zones** form AWS's outer edge delivery and ultra-low-latency perimeter extending beyond core [AWS Regions](./aws-regions.md).

### Core Definitions & Distinctions
- **Edge Locations (POPs)**: Globally distributed facilities (600+ POPs across 100+ cities) located directly inside major metro ISP exchanges. Services operating at Edge Locations include **Amazon CloudFront** (HTTP/HTTPS caching, TLS termination, CloudFront Functions, Lambda@Edge), **Amazon Route 53** (Anycast authoritative DNS), **AWS Global Accelerator** (static Anycast IP ingress onto the AWS private backbone), **AWS WAF**, and **AWS Shield**.
- **Regional Edge Caches (RECs)**: Larger mid-tier CloudFront caching sites deployed globally between Edge Locations and your AWS Origin (such as S3 or ALB). Because RECs possess far greater cache storage than individual Edge POPs, objects evicted from an Edge POP due to infrequent access stay warm inside the REC—dramatically reducing origin fetches (`District M2 B10`, `State M1 S1-10`).
- **AWS Local Zones**: Extensions of a parent AWS Region (e.g., `us-east-1-nyc-1a`, `us-east-1-bos-1a`, `us-east-1-mia-1a` anchored to `us-east-1`) that place actual AWS compute, storage, and database services (EC2, EBS, VPC subnets, ECS, RDS, ALB) inside major metropolitan areas to deliver **single-digit millisecond latency** for workloads that cannot rely on HTTP caching alone (live media rendering, real-time multiplayer gaming, CAD/VDI desktops, or hybrid low-latency migration).

### Competition & Production Use Cases
- **`District M1 A29` (Edge Content Delivery)**: Serving static and dynamic assets from Edge Locations places content physically near global customers, materially cutting latency and origin load.
- **`District M2 B10` (Media Site Origin Offload)**: Configuring CloudFront with **Origin Access Control (OAC)** to S3, enabling automatic compression (`gzip`/`brotli`), and leveraging Regional Edge Caches maximizes cache hit ratios and minimizes S3 origin load.
- **`State M1 S1-10` (Raise Cache Hit Ratio)**: Improving high-load CloudFront + S3 OAC origins by enabling compression, tuning cache behaviors and TTLs, enforcing OAC, and warming critical paths.
- **`State M1 S1-02` vs. State Level Module 2 Distinction**:
  - **`State M1 S1-02` & `District M2 B02`**: Keep S3 **Block Public Access ON**, configure **CloudFront OAC** + narrow Bucket Policy (`cloudfront.amazonaws.com` + `AWS:SourceArn`), and invalidate cache (`/*`).
  - **State Level Module 2** *(explicitly tests direct S3 Static Website Hosting)*: Uses `http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com` directly without CloudFront; never confuse the two patterns!

### Advantages and Disadvantages

| Edge Layer | Advantages | Disadvantages / Trade-offs |
|---|---|---|
| **CloudFront POP + REC** | Sub-30 ms global TLS & cache delivery; free CloudFront-to-S3 origin transfer; built-in AWS Shield Standard DDoS absorption | Cache invalidation propagation takes seconds/minutes; stale content risk if TTLs and Cache-Control headers are misconfigured |
| **AWS Global Accelerator** | Static Anycast IPs; routes TCP/UDP directly onto AWS fiber at nearest Edge POP without DNS TTL lag | Hourly fixed charge (`$0.025/hr`) + Data Transfer-Premium (DT-Premium) fee on top of standard egress |
| **AWS Local Zones** | Single-digit ms latency for stateful compute/DBs without building an entire region | ~25% higher EC2/EBS cost than parent Region; limited instance types and managed services; requires explicit opt-in |

### When to Use Each Edge Layer
- **Use CloudFront POPs + Regional Edge Caches** for: Static websites, SPAs, media streaming, downloadable packages, and public APIs (`API Gateway`/`ALB`) needing edge caching, TLS termination, and WAF/Shield protection (`District M1 A29`, `District M2 B10`, `State M1 S1-10`, **WSC2024 Day 2**).
- **Use AWS Global Accelerator** for: Non-HTTP TCP/UDP protocols (IoT MQTT, gaming, VoIP) or workloads requiring static Anycast IPs and instant sub-minute cross-region failover.
- **Use AWS Local Zones** ONLY when interactive compute/storage must sit within `< 10 ms` of a specific metro area and HTTP edge caching cannot solve the latency requirement.

---

## 2. Architecture

### Internal Workings & 3-Tier Request Flow
1. **Tier 1 — Nearest Edge Location (POP)**: A user resolves `cdn.example.com` via Route 53 latency/GeoDNS to the closest Edge POP. CloudFront terminates TLS 1.2/1.3 at the POP, inspects the request through **AWS WAF** (`CLOUDFRONT` scope in `us-east-1`), optionally executes a lightweight CloudFront Function, and checks the POP's local SSD/memory cache.
   - **Cache Hit**: Returned directly from Edge POP (`X-Cache: Hit from cloudfront`) in ~5–20 ms.
2. **Tier 2 — Regional Edge Cache (REC)**: On an Edge POP miss, CloudFront routes over AWS's private backbone to the nearest Regional Edge Cache. Because RECs sit between dozens of Edge POPs and the origin, popular-to-moderately-used media files are frequently served from the REC (`Hit` without touching S3 or ALB).
   - *Note*: Dynamic/API PUT/POST/DELETE methods and CloudFront Proxy/Dynamic sites bypass REC caching unless explicitly configured.
3. **Tier 3 — AWS Origin (`us-east-1`)**: On a REC miss, CloudFront signs the HTTPS request with **SigV4 Origin Access Control (OAC)** (for S3) or forwards over TLS to an ALB, fetches the object from `us-east-1`, caches it at both the REC and Edge POP, and streams it to the client.
4. **Parallel Extension — AWS Local Zone**: A VPC in parent region `us-east-1` creates a subnet inside an opted-in Local Zone (`us-east-1-nyc-1a`). Traffic enters via the Local Zone's local Internet Gateway (`lzigw`) or AWS Direct Connect without traversing back to Virginia.

```mermaid
flowchart LR
    User["End Users (Global)"] -->|"HTTPS 443 + TLS 1.3"| POP["Edge Location POP (AWS Shield + CloudFront + Edge WAF)"]
    POP -->|"POP Cache Miss (AWS Backbone)"| REC["Regional Edge Cache (REC Mid-Tier Cache)"]
    REC -->|"REC Cache Miss + SigV4 OAC"| OriginS3["Private S3 Origin in us-east-1 (Block Public Access ON)"]
    REC -->|"Dynamic API Route"| OriginALB["ALB Origin in us-east-1 (ECS Fargate / EC2)"]

    subgraph ParentRegion["Parent AWS Region: us-east-1"]
        OriginS3
        OriginALB
        ParentVPC["Parent Region VPC 10.10.0.0/16"]
    end

    ParentVPC -->|"Extends VPC Subnet to Metro"| LZ["AWS Local Zone Subnet (us-east-1-nyc-1a)"]
    MetroUsers["New York Metro Interactive Users"] -->|"Sub-10ms Compute Latency"| LZ
```

---

## 3. Prerequisites

- **Account & Role Context**: `LabRole` or `HengHaTeamRole` (note: State Level Module 2 prohibits IAM modifications beyond `LabRole`, while CloudFront/OAC scenarios like `S1-02`/`S1-10` and WSC2024 Day 2 require CloudFront + S3 bucket policy permissions).
- **Mandatory Control Plane Region**: **`us-east-1`** — ALL CloudFront ACM certificates, `CLOUDFRONT`-scope AWS WAF Web ACLs, and CloudFront CloudWatch metrics operate exclusively in `us-east-1`.
- **Required IAM Permissions**:
  - CloudFront & OAC: `cloudfront:CreateDistribution`, `cloudfront:UpdateDistribution`, `cloudfront:DeleteDistribution`, `cloudfront:CreateOriginAccessControl`, `cloudfront:CreateInvalidation`.
  - Origin Policy & Encryption: `s3:PutBucketPolicy`, `s3:GetBucketPolicy`, `kms:DescribeKey`, `kms:PutKeyPolicy` (if S3 uses SSE-KMS).
  - Local Zones: `ec2:DescribeAvailabilityZones`, `ec2:ModifyAvailabilityZoneGroup`, `ec2:CreateSubnet`.
- **Dependent AWS Resources**:
  - Private S3 bucket in `us-east-1` (using REST endpoint `<bucket>.s3.us-east-1.amazonaws.com`, **NOT** S3 static website endpoint!) or an HTTPS/HTTP ALB.
  - Optional Route 53 Hosted Zone + `us-east-1` ACM certificate for custom CNAMEs (`cdn.example.com`).
- **Local CLI Tools**: AWS CLI v2, `curl`, `dig` / `nslookup`, `jq`.

---

## 4. AWS Console: Complete Implementation

### Task A: Deploy CloudFront + Regional Edge Cache + S3 OAC (`District M2 B10`, `State M1 S1-02`, `S1-10`)
1. **Verify Origin S3 Bucket Security (`S3 Console -> <SRC_BUCKET>`)**:
   - Confirm **Block all public access** is **ON** (all 4 checkboxes enabled — never disable BPA when using CloudFront OAC!).
   - Confirm **Static website hosting** is **Disabled** (OAC requires the S3 REST API origin, not the static website HTTP endpoint).
2. **Create Origin Access Control (`CloudFront Console -> Security -> Origin access -> Create control setting`)**:
   - **Name**: `oac-s3-media-origin`
   - **Signing behavior**: **Sign requests (recommended)** (`SigV4` authenticates every CloudFront fetch to S3).
   - **Origin type**: **S3**. Click **Create**.
3. **Create CloudFront Distribution (`CloudFront Console -> Distributions -> Create distribution`)**:
   - **Origin domain**: Select `<BUCKET>.s3.us-east-1.amazonaws.com` (the S3 REST endpoint).
   - **Origin access**: Select **Origin access control settings (recommended)** and pick `oac-s3-media-origin`.
   - Click **Copy policy** when CloudFront displays the banner reminding you to update your S3 bucket policy.
   - **Default cache behavior**:
     - **Viewer protocol policy**: **Redirect HTTP to HTTPS** (*Mandatory* encryption in transit).
     - **Allowed HTTP methods**: `GET, HEAD` (or `GET, HEAD, OPTIONS` for CORS).
     - **Cache key and origin requests**: Select **Cache policy and origin request policy (recommended)** -> Cache policy: **`CachingOptimized`** (automatically ignores unnecessary query strings/cookies, maximizes POP + Regional Edge Cache hit ratios, and enables Gzip + Brotli compression).
     - **Compress objects automatically**: **Yes** (`District M2 B10`, `State M1 S1-10`).
   - **Web Application Firewall (WAF)**: Enable AWS WAF security protections (or attach your `CLOUDFRONT`-scoped Web ACL created in `us-east-1`).
   - **Settings**:
     - **Price class**: `Use all edge locations` (or `PriceClass_100` / `PriceClass_200` for cost control).
     - **Default root object**: `index.html` (*Critical*: prevents `403 AccessDenied` when requesting `/`).
   - Click **Create distribution**.
4. **Update S3 Bucket Policy (`S3 Console -> <BUCKET> -> Permissions -> Bucket policy`)**:
   - Paste the copied OAC policy granting `s3:GetObject` strictly to `Service: cloudfront.amazonaws.com` conditioned on `AWS:SourceArn` matching your new distribution ARN. Keep **Block Public Access ON**.

### Task B: Opt Into an AWS Local Zone (for Ultra-Low-Latency Compute)
1. Navigate to **`EC2 Console`** -> Ensure region is **`us-east-1`**.
2. In the left sidebar, click **Zones** (under EC2 Dashboard / Settings) -> **Local Zones** tab.
3. Select a metro Local Zone group (e.g., `us-east-1-nyc-1`) -> **Actions -> Manage** -> Choose **Enabled** -> **Update zone group**.
4. Navigate to **`VPC Console -> Subnets -> Create subnet`**, select your parent `us-east-1` VPC, and select **`us-east-1-nyc-1a`** under Availability Zone.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Create Origin Access Control (OAC)
```bash
aws configure set region us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text --region us-east-1)
ORIGIN_BUCKET="edge-media-${ACCOUNT_ID}-us-east-1"

# Create private S3 origin bucket with BPA ON and SSE-S3
aws s3api create-bucket --bucket "$ORIGIN_BUCKET" --region us-east-1
aws s3api put-public-access-block --bucket "$ORIGIN_BUCKET" --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" --region us-east-1
aws s3api put-bucket-encryption --bucket "$ORIGIN_BUCKET" --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}' --region us-east-1

# Upload sample asset with explicit Cache-Control header to optimize Edge & REC TTLs
echo "<h1>Edge Delivery Verified</h1>" > index.html
aws s3 cp index.html "s3://${ORIGIN_BUCKET}/index.html" --cache-control "public, max-age=86400" --content-type "text/html" --region us-east-1

# Create CloudFront OAC (CloudFront API lives in us-east-1)
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config '{
    "Name": "oac-edge-media",
    "Description": "SigV4 OAC for private S3 origin",
    "SigningProtocol": "sigv4",
    "SigningBehavior": "always",
    "OriginAccessControlOriginType": "s3"
  }' \
  --query "OriginAccessControl.Id" \
  --output text)
echo "OAC_ID=$OAC_ID"
```
- **Parameters**: `SigningProtocol="sigv4"`, `SigningBehavior="always"` ensures CloudFront signs every origin fetch; `OriginAccessControlOriginType="s3"` targets S3 REST endpoints.
- **Capture**: `<OAC_ID>`.

### 5.2 Create CloudFront Distribution (With Compression & `CachingOptimized` for REC)
```bash
# Managed Cache Policy ID for CachingOptimized = 658327ea-f89d-4fab-a63d-7e88639e58f6
cat <<EOF > cf-dist-config.json
{
  "CallerReference": "edge-media-$(date +%s)",
  "Comment": "Competition Edge Delivery with OAC and REC optimization",
  "DefaultRootObject": "index.html",
  "Enabled": true,
  "PriceClass": "PriceClass_All",
  "HttpVersion": "http2and3",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "S3-Private-Origin",
        "DomainName": "${ORIGIN_BUCKET}.s3.us-east-1.amazonaws.com",
        "OriginAccessControlId": "${OAC_ID}",
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-Private-Origin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"], "CachedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] } },
    "Compress": true,
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
  },
  "ViewerCertificate": { "CloudFrontDefaultCertificate": true }
}
EOF

DIST_OUTPUT=$(aws cloudfront create-distribution --distribution-config file://cf-dist-config.json --output json)
DIST_ID=$(echo "$DIST_OUTPUT" | jq -r '.Distribution.Id')
DIST_ARN=$(echo "$DIST_OUTPUT" | jq -r '.Distribution.ARN')
DIST_DOMAIN=$(echo "$DIST_OUTPUT" | jq -r '.Distribution.DomainName')
echo "DIST_ID=$DIST_ID | DIST_DOMAIN=$DIST_DOMAIN"
```
- **What it does**: Provisions a global CloudFront distribution enabling HTTP/2 + HTTP/3, TLS redirect, automatic Brotli/Gzip compression (`Compress: true`), `CachingOptimized` POP + REC caching, and OAC (`S3OriginConfig.OriginAccessIdentity` left empty `""` as required when using `OriginAccessControlId`).
- **Expected output**: JSON containing `Status: "InProgress"`, `Id`, `ARN`, and `DomainName` (`d111111abcdef8.cloudfront.net`).
- **Capture**: `<DIST_ID>`, `<DIST_ARN>`, `<DIST_DOMAIN>`.

### 5.3 Apply Least-Privilege OAC Bucket Policy & Wait for Deployment
```bash
cat <<EOF > s3-oac-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${ORIGIN_BUCKET}/*",
      "Condition": {
        "StringEquals": { "AWS:SourceArn": "${DIST_ARN}" }
      }
    }
  ]
}
EOF

aws s3api put-bucket-policy --bucket "$ORIGIN_BUCKET" --policy file://s3-oac-policy.json --region us-east-1
aws cloudfront wait distribution-deployed --id "$DIST_ID"
```

### 5.4 Invalidate Cache, Opt Into Local Zone, and Manage Distribution
```bash
# Invalidate edge & REC cache after updating origin content (State M1 S1-02)
INVALIDATION_ID=$(aws cloudfront create-invalidation \
  --distribution-id "$DIST_ID" \
  --paths "/*" \
  --query "Invalidation.Id" \
  --output text)

# Inspect and opt into an AWS Local Zone group under us-east-1
aws ec2 describe-availability-zones \
  --all-availability-zones \
  --region us-east-1 \
  --filters "Name=zone-type,Values=local-zone" \
  --query "AvailabilityZones[*].{Zone:ZoneName,Group:GroupName,OptIn:OptInStatus,City:NetworkBorderGroup}" \
  --output table

aws ec2 modify-availability-zone-group \
  --group-name "us-east-1-nyc-1" \
  --opt-in-status opted-in \
  --region us-east-1
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Edge Locations and Regional Edge Caches are globally managed, always-active AWS infrastructure; customers control **Distribution**, **Invalidation**, and **Local Zone Opt-In** states:

```text
[CloudFront Distribution Lifecycle]
CreateDistribution ──▶ InProgress ──▶ Deployed (Enabled: true)
                                          │
                 UpdateDistribution       │ (Set Enabled: false)
                                          ▼
Deleted ◀──(DeleteDistribution)── Deployed (Enabled: false)
```

| Component | State Transitions | Operational Notes |
|---|---|---|
| **CloudFront Distribution** | `InProgress` -> `Deployed` (`Enabled: true` <-> `Enabled: false`) -> `Deleted` | AWS **refuses** `delete-distribution` while `Enabled: true`; you MUST first disable (`Enabled: false`), wait for `Deployed`, then delete with matching `ETag` |
| **Cache Invalidation** | `InProgress` -> `Completed` | Evicts matching keys across all Edge POPs and Regional Edge Caches (typically 30–120 seconds) |
| **Local Zone Group** | `not-opted-in` -> `opted-in` -> `not-opted-in` | Cannot create Local Zone subnets until `OptInStatus == opted-in`; must delete all Local Zone resources before opting out |

---

## 7. Service-to-Service Integration

### Integration 1: Amazon CloudFront (POP + REC) -> Private Amazon S3 via OAC (`District M1 A29`, `District M2 B10`, `State M1 S1-02`, `S1-10`)
- **Source / Destination**: Global CloudFront Edge POPs -> Regional Edge Caches -> Private S3 Bucket (`us-east-1`).
- **Purpose**: Reduce S3 origin load, maximize cache hit ratios via compression + TTLs + RECs, and guarantee zero direct public S3 access (BPA stays `ON`).
- **IAM & Security**: S3 bucket policy grants `s3:GetObject` exclusively to `Service: cloudfront.amazonaws.com` with `StringEquals: { "AWS:SourceArn": "<DIST_ARN>" }`.
- **Network Connectivity**: CloudFront fetches from `<bucket>.s3.us-east-1.amazonaws.com` over HTTPS (`443`) using SigV4 OAC.
- **Testing & Troubleshooting**: Verify `curl -I https://<DIST_DOMAIN>/index.html` returns `200 OK` and `x-cache: Hit from cloudfront` while `curl -I https://<ORIGIN_BUCKET>.s3.us-east-1.amazonaws.com/index.html` returns `403 AccessDenied`.

### Integration 2: AWS WAF (`CLOUDFRONT` Scope) & ACM (`us-east-1`) -> CloudFront -> ALB (`us-east-1`)
- **Source / Destination**: Edge WAF + ACM TLS (`us-east-1`) -> CloudFront Distribution -> Application Load Balancer (`us-east-1`, e.g., WSC2024 Day 2 ECS Fargate Blood Pressure API).
- **Purpose**: Terminate TLS and block SQLi/XSS/DDoS (`District M2 B26`) at the network edge *before* traffic reaches the `us-east-1` VPC/ALB.
- **Security Tip**: Add a custom origin header (e.g., `X-Origin-Verify: <SECRET_TOKEN>`) in CloudFront and require that exact header in an ALB Listener Rule so attackers cannot bypass CloudFront + Edge WAF by hitting the ALB DNS directly!

### Integration 3: Parent VPC (`us-east-1`) -> AWS Local Zone (`us-east-1-nyc-1a`)
- **Source / Destination**: Parent Region VPC (`us-east-1`) -> Local Zone Subnet (`us-east-1-nyc-1a`) -> Local IGW / EC2 / ECS.
- **Purpose**: Extend VPC routing, Security Groups, and private IP addressing to metro edge locations for single-digit millisecond interactive apps.
- **Network & Limitations**: Cross-subnet traffic between the Local Zone and parent `us-east-1` AZs crosses a regional link (~10 ms depending on metro distance) and incurs cross-zone data transfer charges.

```mermaid
flowchart LR
    Client["Global / Metro Users"] -->|"HTTPS 443"| EdgeWAF["Edge POP: AWS Shield + WAF (Scope CLOUDFRONT in us-east-1)"]
    EdgeWAF -->|"Static Asset"| REC["Regional Edge Cache (Brotli/Gzip + CachingOptimized)"]
    REC -->|"SigV4 OAC (BPA Remains ON)"| S3["Private Amazon S3 (us-east-1)"]
    EdgeWAF -->|"Dynamic API + Custom X-Origin-Verify Header"| ALB["Public ALB (us-east-1)"]
    ALB -->|"Private Subnets"| ECS["ECS Fargate Services"]
    Metro["Metro Edge Traffic"] -->|"Single-Digit ms"| LZ["Local Zone Subnet (us-east-1-nyc-1a)"]
```

---

## 8. Security and Encryption

- **Viewer-to-CloudFront Encryption in Transit**: Set `ViewerProtocolPolicy` to `redirect-to-https` (or `https-only`) and enforce `MinimumProtocolVersion: TLSv1.2_2021` on custom ACM certificates.
- **CloudFront-to-Origin Encryption & Auth**: Use **Origin Access Control (OAC)** with `SigningBehavior: always` (`SigV4`). Unlike legacy OAI, **OAC supports S3 buckets encrypted with SSE-KMS**! If using SSE-KMS on the origin S3 bucket, update the KMS Key Policy in `us-east-1` to allow `Service: cloudfront.amazonaws.com` `kms:Decrypt`, `kms:Encrypt`, and `kms:GenerateDataKey*` conditioned on `AWS:SourceArn: <DIST_ARN>`.
- **Block Public Access Protection (`State M1 S1-02`, `District M2 B02`)**: Keep all 4 S3 Block Public Access settings enabled (`ON`). Public clients authenticate only to CloudFront, never directly to S3.
- **Edge DDoS & Layer-7 Filtering**: **AWS Shield Standard** is automatically active at zero cost across all Edge Locations and Route 53 POPs, mitigating SYN floods and UDP reflection at the edge. Attach **AWS WAF** (`Scope=CLOUDFRONT`, created in `us-east-1`) for SQLi/XSS/rate-limiting (`District M2 B26`).
- **Private Content Access**: Use CloudFront **Signed URLs** or **Signed Cookies** (ECDSA/RSA key groups) when distributing paid or restricted media rather than public S3 URLs.

### Security Checklist
- **`[Mandatory]`** Keep S3 **Block Public Access (`ALL 4 flags`) enabled** when serving S3 origins through CloudFront OAC (`State M1 S1-02`, `District M2 B02`, `B10`).
- **`[Mandatory]`** Set `ViewerProtocolPolicy = redirect-to-https` (or `https-only`) and `TLSv1.2_2021` minimum policy.
- **`[Mandatory]`** Scope the S3 OAC Bucket Policy with `"StringEquals": {"AWS:SourceArn": "<DIST_ARN>"}` so other customers' CloudFront distributions cannot read your bucket!
- **`[Recommended]`** Attach an AWS WAF Web ACL (`Scope=CLOUDFRONT` in `us-east-1`) and add a shared `X-Origin-Verify` header check when using an ALB origin.
- **`[Recommended]`** If using SSE-KMS on the S3 origin, grant `cloudfront.amazonaws.com` least-privilege `kms:Decrypt`/`kms:GenerateDataKey*` scoped by `AWS:SourceArn`.
- **`[Optional]`** Enable CloudFront Signed URLs / Field-Level Encryption for sensitive form payloads or private assets.
- **`[Competition-Specific]`** Remember the **two distinct competition patterns**: use **CloudFront + OAC (BPA ON)** for `State M1 S1-02`/`S1-10`, `District M2 B02`/`B10`, and **WSC2024 Day 2**; use **S3 Static Website Hosting** *only* when explicitly requested (e.g., **IndiaSkills State Level Module 2**).

---

## 9. Monitoring

- **CloudWatch Metrics (`AWS/CloudFront` — Strictly in `us-east-1`)**:
  - Core metrics (free): `Requests`, `BytesDownloaded`, `BytesUploaded`, `4xxErrorRate`, `5xxErrorRate`, `TotalErrorRate`.
  - Additional real-time metrics (optional fee): **`CacheHitRate`**, **`OriginLatency`** — critical for verifying cache effectiveness (`State M1 S1-10`, `District M2 B10`).
- **Response Header Diagnostics**: Inspect `X-Cache` and `Age` headers in responses:
  - `Hit from cloudfront`: Served directly from Edge POP or REC.
  - `RefreshHit from cloudfront`: Origin confirmed `304 Not Modified`.
  - `Miss from cloudfront`: Fetched from S3/ALB origin.
- **Standard Access Logs & Real-Time Logs**: Configure Standard Logging (`v2` to CloudWatch Logs / S3) or Real-Time Logs (streamed to Kinesis Data Streams) to inspect edge location POP codes (`x-edge-location`, e.g., `BOM52-P1`, `IAD89-C2`) and `x-edge-result-type` (`Hit`, `Miss`, `Error`).
- **CloudTrail Auditing (`us-east-1`)**: Audit `CreateDistribution`, `UpdateDistribution`, `DeleteDistribution`, `CreateInvalidation`, `CreateOriginAccessControl`, and `ModifyAvailabilityZoneGroup`.

---

## 10. Verification

1. **Console Checks**:
   - **CloudFront Console -> Distributions**: Status = **`Deployed`**, State = **`Enabled`**.
   - **Behaviors tab**: `Compress objects automatically` = **Yes**, Cache Policy = `CachingOptimized`.
2. **CLI & HTTP Functional Verification**:
```bash
# 1. Confirm distribution status is Deployed
aws cloudfront get-distribution --id "$DIST_ID" --query "Distribution.{Status:Status,Domain:DomainName,Enabled:DistributionConfig.Enabled}"

# 2. First request (populates POP + REC) and Second request (verifies Cache Hit + Compression)
curl -sI -H "Accept-Encoding: br, gzip" "https://${DIST_DOMAIN}/index.html"
curl -sI -H "Accept-Encoding: br, gzip" "https://${DIST_DOMAIN}/index.html"

# 3. Verify direct S3 bucket access is strictly BLOCKED (must return HTTP 403)
curl -sI "https://${ORIGIN_BUCKET}.s3.us-east-1.amazonaws.com/index.html"
```
- **Expected Output**:
  - CloudFront 1st call: `HTTP/2 200`, `x-cache: Miss from cloudfront`, `content-encoding: br` (or `gzip` for compressible assets > 1 KB).
  - CloudFront 2nd call: `HTTP/2 200`, **`x-cache: Hit from cloudfront`**, `age: <seconds>`.
  - Direct S3 call: **`HTTP/1.1 403 Forbidden`** (confirms private origin security!).
- **Failure Indicators**: `403 AccessDenied` from CloudFront URL, `x-cache: Error from cloudfront`, or direct S3 URL returning `200 OK` (meaning BPA/policy leaked public access!).

---

## 11. Troubleshooting

### Scenario 1: CloudFront Returns `403 AccessDenied` on S3 Origin (`State M1 S1-02`)
- **Symptom**: `https://<DIST_DOMAIN>/` or `https://<DIST_DOMAIN>/index.html` returns XML `<Code>AccessDenied</Code>`.
- **Diagnosis**: Misconfigured S3 endpoint type, missing OAC bucket policy, missing `DefaultRootObject`, or missing KMS decrypt permission.
- **Diagnostic Commands**:
```bash
aws cloudfront get-distribution-config --id "$DIST_ID" --query "DistributionConfig.{DefaultRoot:DefaultRootObject,Origins:Origins.Items[0]}"
aws s3api get-bucket-policy --bucket "$ORIGIN_BUCKET" --region us-east-1
aws s3api get-bucket-encryption --bucket "$ORIGIN_BUCKET" --region us-east-1
```
- **Root Cause**: Most frequently: (a) S3 bucket policy lacks `"AWS:SourceArn": "<DIST_ARN>"`, (b) `DefaultRootObject` is empty so `/` requests list-bucket (`s3:ListBucket`) instead of `index.html`, or (c) bucket uses SSE-KMS without granting `cloudfront.amazonaws.com` `kms:Decrypt`.
- **Fix**: Set `DefaultRootObject: "index.html"`, attach exact OAC bucket policy referencing `<DIST_ARN>`, add KMS key policy statement for `cloudfront.amazonaws.com` if SSE-KMS is enabled, and verify Origin Domain is `<bucket>.s3.us-east-1.amazonaws.com` (NOT `s3-website`).
- **Verification**: Run `curl -sI https://${DIST_DOMAIN}/` -> returns `HTTP/2 200`.

### Scenario 2: Low Cache Hit Ratio & High S3 Origin Load (`State M1 S1-10`, `District M2 B10`)
- **Symptom**: `X-Cache` constantly reads `Miss from cloudfront` and S3 `GetObject` request costs spike.
- **Diagnosis**: Cache policy forwards unnecessary query strings, cookies, or `User-Agent` headers, or objects have `Cache-Control: no-cache` / missing TTLs.
- **Diagnostic Commands**:
```bash
aws cloudfront get-distribution-config --id "$DIST_ID" --query "DistributionConfig.DefaultCacheBehavior.{CachePolicyId:CachePolicyId,Compress:Compress,MinTTL:MinTTL}"
curl -sI "https://${DIST_DOMAIN}/index.html" | grep -iE "cache-control|x-cache|age|vary"
```
- **Root Cause**: Using `CachingDisabled` or forwarding all headers (`Vary: *` / all cookies) fragments cache keys per user so neither Edge POPs nor Regional Edge Caches can share cached responses.
- **Fix**: Switch Cache Policy to **`CachingOptimized`**, enable **`Compress: true`**, strip unneeded query parameters/cookies from the cache key, set sensible `Cache-Control: public, max-age=86400` on S3 assets, and warm critical URLs.
- **Verification**: Subsequent `curl -I` requests return `x-cache: Hit from cloudfront` and CloudWatch `CacheHitRate` climbs above 90%.

### Scenario 3: Updated S3 Object Still Serves Old Version
- **Symptom**: After uploading a new `index.html` to S3, users still receive the old HTML.
- **Diagnosis**: Edge POPs and Regional Edge Caches serve the cached copy until its TTL expires.
- **Diagnostic Commands**:
```bash
curl -sI "https://${DIST_DOMAIN}/index.html" | grep -iE "age|etag|x-cache"
aws cloudfront list-invalidations --distribution-id "$DIST_ID"
```
- **Root Cause**: Normal TTL caching behavior without cache invalidation or versioned asset filenames.
- **Fix**: Run `aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/*"` (or adopt versioned filenames like `app.v2.js` for zero-invalidation deployments).
- **Verification**: Wait for invalidation status `Completed`; next `curl -I` displays `x-cache: Miss from cloudfront` with updated `etag`, then `Hit from cloudfront`.

### Scenario 4: `InvalidViewerCertificate` or WAF Web ACL Not Found
- **Symptom**: Attaching an ACM certificate or WAF Web ACL to CloudFront fails.
- **Diagnosis**: Certificate or WAF Web ACL was created outside `us-east-1` or WAF scope was set to `REGIONAL` instead of `CLOUDFRONT`.
- **Diagnostic Commands**:
```bash
aws acm list-certificates --region us-east-1
aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1
```
- **Root Cause**: CloudFront exclusively consumes ACM certificates and `CLOUDFRONT`-scoped WAF Web ACLs stored in `us-east-1`.
- **Fix**: Recreate the ACM certificate and `CLOUDFRONT` WAF Web ACL explicitly with `--region us-east-1`.
- **Verification**: `aws cloudfront update-distribution` attaches both ARNs without error.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps (`[CR]` Optimization)
- **CloudFront Always-Free Tier**: Includes **1 TB/month** of outbound data transfer and **10,000,000 HTTP/HTTPS requests/month** free!
- **Origin Fetch Savings**: Data transfer **from AWS Origins (S3, EC2, ALB) TO CloudFront is $0.00/GB**! Putting CloudFront in front of S3 actually *lowers* egress costs (`$0.085/GB` CloudFront vs `$0.09/GB` direct S3 after Free Tier) while slashing S3 GET request costs.
- **Invalidation Cost Trap**: First **1,000 invalidation paths per month** are free; `$0.005` per path thereafter. Always invalidate wildcard `/*` (counts as **1 path**) rather than listing 5,000 individual file keys!
- **Local Zone Surcharge**: EC2 and EBS inside AWS Local Zones typically cost ~25% more than `us-east-1` parent region rates; never deploy Local Zones unless single-digit millisecond metro latency is explicitly required.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Disable CloudFront Distribution first (required before delete!)
ETAG=$(aws cloudfront get-distribution-config --id "$DIST_ID" --query "ETag" --output text)
aws cloudfront get-distribution-config --id "$DIST_ID" --query "DistributionConfig" --output json \
  | jq '.Enabled = false' > cf-disable.json

NEW_ETAG=$(aws cloudfront update-distribution --id "$DIST_ID" --if-match "$ETAG" --distribution-config file://cf-disable.json --query "ETag" --output text)
aws cloudfront wait distribution-deployed --id "$DIST_ID"

# 2. Delete Disabled Distribution & OAC
aws cloudfront delete-distribution --id "$DIST_ID" --if-match "$NEW_ETAG"
OAC_ETAG=$(aws cloudfront get-origin-access-control --id "$OAC_ID" --query "ETag" --output text)
aws cloudfront delete-origin-access-control --id "$OAC_ID" --if-match "$OAC_ETAG"

# 3. Empty and delete origin S3 bucket, and opt out of Local Zone if enabled
aws s3 rm "s3://${ORIGIN_BUCKET}" --recursive --region us-east-1
aws s3api delete-bucket --bucket "$ORIGIN_BUCKET" --region us-east-1
aws ec2 modify-availability-zone-group --group-name "us-east-1-nyc-1" --opt-in-status not-opted-in --region us-east-1
```

---

## 13. Competition Quick Notes

- **Three Competition Questions Mastered**:
  - **`District M1 A29`**: Edge content delivery places content near global users to reduce latency and origin load.
  - **`District M2 B10`**: Large media assets -> CloudFront + OAC to S3 + Compression + Regional Edge Caches.
  - **`State M1 S1-10`**: Raise hit ratio -> Enable compression, tune cache behaviors/TTLs, use OAC, warm critical paths.
  - **`State M1 S1-02`**: S3 BPA ON + CloudFront OAC + OAC Bucket Policy + `/*` cache invalidation.
- **S3 Origin Endpoint Trap**: For OAC, always use `<bucket>.s3.us-east-1.amazonaws.com` (REST endpoint), **NEVER** `<bucket>.s3-website-us-east-1.amazonaws.com`.
- **CloudFront Home Region Rule**: ACM certificates, `CLOUDFRONT` WAF ACLs, and CloudWatch CloudFront metrics live exclusively in **`us-east-1`**.
- **Rapid Verification One-Liner**:
```bash
curl -sI -H "Accept-Encoding: br, gzip" "https://${DIST_DOMAIN}/index.html" | grep -iE "^HTTP|x-cache|content-encoding|age"
```
- **Competition Evaluation Checklist**:
  - [ ] S3 Block Public Access stays **ON** when behind CloudFront OAC (`S1-02`, `B02`, `B10`).
  - [ ] Compression (`Compress: true`) and `CachingOptimized` enabled to leverage POPs + Regional Edge Caches.
  - [ ] `ViewerProtocolPolicy` redirects HTTP to HTTPS (`redirect-to-https`).
  - [ ] `DefaultRootObject` set to `index.html`.
  - [ ] CloudFront WAF (`Scope=CLOUDFRONT`) and ACM cert provisioned in `us-east-1` (WSC2024 Day 2).

---

## 14. Official References

- [How CloudFront Delivers Content (Edge Locations & Regional Edge Caches)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [Restricting Access to an Amazon S3 Origin with Origin Access Control (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS Local Zones User Guide](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-local-zones.html)
- [AWS CLI v2 Reference — `cloudfront` Commands](https://docs.aws.amazon.com/cli/latest/reference/cloudfront/index.html)
- [AWS CloudFront Locations and IP Ranges](https://aws.amazon.com/cloudfront/features/#Global_Edge_Network)
