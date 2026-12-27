# Amazon S3 Bucket Policies & Block Public Access

## 1. Introduction

**Amazon S3 Bucket Policies** are resource-based JSON access control policies attached directly to an S3 bucket to govern who can access the bucket and its objects, under which network or encryption conditions, and across which AWS accounts or services. Paired with **Amazon S3 Block Public Access (BPA)**—a protective override layer enforced at both the account and bucket levels—Bucket Policies form the primary security perimeter for Amazon S3 data governance.

### Resource-Based Bucket Policies vs. IAM Identity Policies
| Dimension | S3 Bucket Policy (Resource-Based) | IAM Policy (Identity-Based) |
|---|---|---|
| **Attached To** | The S3 bucket (`arn:aws:s3:::<BUCKET>`) | An IAM User, Group, or Role (`LabRole`, `HengHaTeamRole`) |
| **`Principal` Element** | **Mandatory** (`*`, IAM Role ARN, AWS Account, or Service like `cloudfront.amazonaws.com`) | **Omitted** (implicitly the attached IAM entity) |
| **Same-Account Access** | **Union** (`Allow` in *either* IAM policy OR Bucket policy grants access, unless explicit `Deny` exists) | **Union** with Bucket policy |
| **Cross-Account / Service Access** | **Intersection** (`Allow` required in BOTH Principal's IAM policy AND Target Bucket policy; or Service Principal + `AWS:SourceArn`) | Cannot alone grant cross-account bucket access without Bucket Policy |
| **Max Policy Size** | **20 KB** (`20,480` bytes) | Managed policy: `6,144` chars; Inline role policy: `10,240` chars |
| **Network/Transport Guardrails** | Ideal for bucket-wide invariants (`aws:SecureTransport`, `aws:SourceVpce`, `aws:SourceVpc`, OAC) | Ideal for per-application least privilege |

### Real-World & Competition Examples
- **IndiaSkills 2025 (`District M2 B15` & `State M1 S1-15`)**: Preventing S3 data exfiltration even if IAM credentials leak by deploying an **S3 VPC Gateway Endpoint** (`vpce-...`) and attaching a Bucket Policy that explicitly denies all `s3:*` calls unless `aws:SourceVpce` (or `aws:SourceVpc`) matches your private VPC.
- **IndiaSkills 2025 (`District M2 B02`, `State M1 S1-02`) & `WSC2024 Day 2`**: Serving a static/web frontend safely with **all 4 Block Public Access settings ON** by granting read access strictly to **CloudFront Origin Access Control (OAC)** via `"Principal": {"Service": "cloudfront.amazonaws.com"}` and `"AWS:SourceArn"`.
- **IndiaSkills 2025 — State Level Module 2**: Hosting a direct S3 Static Website (`state-static-<competitor-id>`) safely by keeping ACL blocks `true`, setting `BlockPublicPolicy=false` / `RestrictPublicBuckets=false` on that single bucket, and attaching a minimal `s3:GetObject`-only Bucket Policy.

### When to Use vs. When NOT to Use
- **Use S3 Bucket Policies** for cross-account access, AWS service grants (CloudFront OAC, ALB logs, CloudTrail, VPC Flow Logs), bucket-wide security invariants (`aws:SecureTransport`, `aws:SourceVpce`, mandatory encryption headers), and static website public read.
- **Use IAM Policies** for per-user/per-microservice role permissions inside the same AWS account when dozens of distinct IAM roles need varied prefix permissions (`20 KB` Bucket Policy limit fills up fast if listing 50 roles!).
- **Do NOT use S3 ACLs**—keep `BucketOwnerEnforced` (`ACLs disabled`) active on every modern bucket!

---

## 2. Architecture

### S3 Policy Evaluation Order & Block Public Access (BPA) Precedence
```mermaid
flowchart TD
    Req["Incoming S3 Request (IAM / Cross-Account / Service / Public)"] --> TLSCheck{"Explicit Deny Check (SCP / IAM / Bucket Policy: SecureTransport, SourceVpce)?"}
    TLSCheck -->|"Matches ANY Explicit Deny"| Block1["403 AccessDenied (Explicit Deny Always Wins!)"]
    TLSCheck -->|"No Explicit Deny"| BPACheck{"Block Public Access (Account Level Overrides Bucket Level)"}
    BPACheck -->|"Public Policy + BlockPublicPolicy / RestrictPublicBuckets = true"| Block2["403 AccessDenied (BPA Overrides Allow!)"]
    BPACheck -->|"Not Blocked by BPA"| CrossAcct{"Same Account or Cross-Account / Service?"}
    CrossAcct -->|"Same Account"| UnionEval{"Allow in IAM Policy OR Bucket Policy?"}
    CrossAcct -->|"Cross-Account"| IntersectEval{"Allow in Caller IAM AND Dest Bucket Policy?"}
    CrossAcct -->|"Service Principal (CloudFront OAC + AWS:SourceArn)"| ServiceEval{"Bucket Policy Allows Service + SourceArn?"}
    UnionEval -->|"Yes"| Allow["200 OK — Request Authorized"]
    IntersectEval -->|"Yes"| Allow
    ServiceEval -->|"Yes"| Allow
    UnionEval -->|"No"| Block3["403 AccessDenied (Implicit Default Deny)"]
    IntersectEval -->|"No"| Block3
    ServiceEval -->|"No"| Block3
```

### Critical Precedence Mechanics
1. **Explicit `Deny` Always Wins**: An explicit `Deny` in an AWS Organizations SCP, IAM Permissions Boundary, IAM Policy, VPC Endpoint Policy, or S3 Bucket Policy **cannot** be overridden by any `Allow`.
2. **Account-Level BPA Overrides Bucket-Level BPA**: S3 Block Public Access has four flags:
   - `BlockPublicAcls`: Rejects new `PUT` calls specifying public ACLs.
   - `IgnorePublicAcls`: Ignores any existing public ACLs on bucket/objects.
   - `BlockPublicPolicy`: **Rejects `PutBucketPolicy`** (`403 AccessDenied`) if the policy grants public access.
   - `RestrictPublicBuckets`: Runtime block—denies public/cross-account requests even if a public policy was attached previously.
   - If **Account-level BPA** has `BlockPublicPolicy=true`, you **cannot** apply a public bucket policy on *any* bucket in that account even if you uncheck BPA on that specific bucket!
3. **Why CloudFront OAC Is NOT Considered "Public" by BPA**: A policy allowing `"Service": "cloudfront.amazonaws.com"` conditioned on `"StringEquals": {"AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>"}` restricts access to a single specific AWS resource ARN, so BPA allows it cleanly with **all 4 BPA boxes ON**!
4. **Static Website Hosting Exception (`State Module 2`)**: S3 Static Website endpoints (`<bucket>.s3-website-us-east-1.amazonaws.com`) serve **HTTP only** (never HTTPS) and require `Principal: "*"` (`s3:GetObject`)—therefore NEVER attach an `aws:SecureTransport: false -> Deny` statement on a direct S3 Website endpoint bucket, or public browsers will get `403 Forbidden`! Use `aws:SecureTransport` on private/REST buckets and CloudFront origins.

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - `us-east-1` (`N. Virginia`) using `LabRole` (IndiaSkills) or `HengHaTeamRole` (WSC2024).
  - Verify whether **Account-level Block Public Access** (`aws s3control get-public-access-block`) is turned on before attempting public website hosting (`State Module 2`).
- **Required IAM Permissions**:
  - `s3:PutBucketPolicy`, `s3:GetBucketPolicy`, `s3:DeleteBucketPolicy`, `s3:GetBucketPolicyStatus`
  - `s3:PutBucketPublicAccessBlock`, `s3:GetBucketPublicAccessBlock`
  - `s3:PutBucketOwnershipControls`
- **Dependent AWS Resources**:
  - Target S3 bucket (`BucketOwnerEnforced`).
  - For VPC Endpoint lockdown (`B15`/`S1-15`): Active S3 VPC Gateway Endpoint (`vpce-...`) attached to private route tables.
  - For OAC (`B02`/`S1-02`): Active CloudFront Distribution (`<DIST_ID>`) + Origin Access Control (`OAC`).
- **Local Tools**: AWS CLI v2 (`aws --version`), `jq`.

---

## 4. AWS Console: Complete Implementation

### Part A: Enforce Full Block Public Access + `aws:SecureTransport` + `aws:SourceVpce` (`District M2 B15`, `State M1 S1-15`)
1. Open the AWS Console in **`us-east-1`** -> search **S3** -> click your private data bucket (`corp-private-data-<competitor-id>`).
2. Click the **Permissions** tab -> check **Object Ownership**: confirm **Bucket owner enforced (ACLs disabled)**.
3. Under **Block public access (bucket settings)** -> click **Edit**:
   - Confirm **Block all public access** (all 4 sub-checkboxes) is **CHECKED (ON)** -> **Save changes**.
4. Under **Bucket policy** -> click **Edit**.
5. Paste the combined **TLS Enforcement (`aws:SecureTransport`) + VPC Endpoint Lockdown (`aws:SourceVpce`)** JSON policy (from Section 5 below), substituting your exact `<BUCKET_NAME>`, `<VPCE_ID>`, and optionally your admin role ARN in `ArnNotLike` (so you don't lock out Console management!).
6. Click **Save changes** -> review any AWS Policy Analyzer warnings before closing.

### Part B: Configure CloudFront OAC Bucket Policy (Keeping BPA 100% ON — `B02` / `S1-02`)
1. Ensure **Block all public access** remains **ALL 4 CHECKED (ON)**.
2. Create a CloudFront Distribution pointing to `<BUCKET>.s3.us-east-1.amazonaws.com` (REST endpoint) with **Origin Access Control (OAC)** enabled.
3. Click **Copy policy** on the CloudFront creation banner -> navigate to S3 Bucket -> **Permissions -> Bucket policy -> Edit** -> paste the `cloudfront.amazonaws.com` + `AWS:SourceArn` policy -> **Save changes**.

### Part C: Configure Static Website Hosting Bucket Policy (`State Module 2` Exception Only)
1. Open `state-static-<competitor-id>` -> **Permissions -> Block public access -> Edit**.
2. Uncheck **Block all public access**, keep the **top two ACL checkboxes CHECKED** (`Block public access ... through new ACLs` and `... any ACLs`), and **uncheck ONLY the bottom two Bucket Policy checkboxes** -> **Save changes** -> type `confirm`.
3. Under **Bucket policy -> Edit**, paste the `s3:GetObject`-only policy (`Principal: "*"`, `Resource: "arn:aws:s3:::state-static-<competitor-id>/*"` — do NOT include `s3:ListBucket` or `s3:PutObject`!) -> **Save changes**.

---

## 5. AWS CLI: Complete Implementation

### Set Region & Resource Context
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export BUCKET_NAME="corp-private-data-<COMPETITOR_ID>"
export VPCE_ID="vpce-<YOUR_S3_GATEWAY_ENDPOINT_ID>"
export VPC_ID="vpc-<YOUR_VPC_ID>"
```
- **What it does**: Captures `<ACCOUNT_ID>`, `<BUCKET_NAME>`, `<VPCE_ID>`, and `<VPC_ID>` dynamically for `us-east-1` policy generation.

### 1. Enforce `BucketOwnerEnforced` & Maximum Bucket-Level Block Public Access
```bash
aws s3api put-bucket-ownership-controls \
  --bucket "$BUCKET_NAME" \
  --ownership-controls '{"Rules":[{"ObjectOwnership":"BucketOwnerEnforced"}]}' \
  --region "$AWS_REGION"

aws s3api put-public-access-block \
  --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --region "$AWS_REGION"
```
- **What it does**: Disables all ACLs (`BucketOwnerEnforced`) and locks all 4 Block Public Access gates `true`.

### 2. Policy Template A: TLS Enforcement (`aws:SecureTransport`) + VPC Endpoint Lockdown (`aws:SourceVpce` — `B15` / `S1-15`)
```bash
# Capture your current IAM caller ARN so you keep Console/CLI management ability if desired
CALLER_ARN=$(aws sts get-caller-identity --query 'Arn' --output text)

cat > vpce-tls-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureHTTPRequests",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::${BUCKET_NAME}",
        "arn:aws:s3:::${BUCKET_NAME}/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "DenyObjectDataAccessOutsideVPCEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::${BUCKET_NAME}",
        "arn:aws:s3:::${BUCKET_NAME}/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "${VPCE_ID}"
        },
        "Bool": {
          "aws:ViaAWSService": "false"
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "$BUCKET_NAME" \
  --policy file://vpce-tls-policy.json \
  --region "$AWS_REGION"
```
- **What it does**:
  1. `DenyInsecureHTTPRequests`: Blocks any plain-HTTP request (`aws:SecureTransport == false`) across bucket and object actions.
  2. `DenyObjectDataAccessOutsideVPCEndpoint`: Blocks **all** data reads/writes/listings unless traffic enters directly through `<VPCE_ID>` (or `aws:SourceVpc == <VPC_ID>` if multiple endpoints/VPCs exist).
  - *Anti-Lockout Design Note*: Scoping the second statement to data actions (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket`) leaves `s3:PutBucketPolicy` / `s3:GetBucketPolicy` accessible to authorized AWS admins from the Console, while `"aws:ViaAWSService": "false"` lets AWS services (CloudFormation, Athena, CloudTrail) work when acting on your behalf! (If strict exam rules require blocking even `s3:*` outside VPC for non-admins, add `"ArnNotLike": {"aws:PrincipalArn": "arn:aws:iam::${ACCOUNT_ID}:role/HengHaTeamRole"}` inside `Condition`.)

### 3. Policy Template B: CloudFront Origin Access Control (`OAC` with `AWS:SourceArn`)
```bash
export CF_DIST_ID="<CLOUDFRONT_DISTRIBUTION_ID>"

cat > oac-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET_NAME}/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::${ACCOUNT_ID}:distribution/${CF_DIST_ID}"
        }
      }
    },
    {
      "Sid": "DenyInsecureHTTPRequests",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::${BUCKET_NAME}",
        "arn:aws:s3:::${BUCKET_NAME}/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "$BUCKET_NAME" \
  --policy file://oac-policy.json \
  --region "$AWS_REGION"
```
- **What it does**: Allows CloudFront distribution `<CF_DIST_ID>` to fetch objects privately while **Block Public Access stays 100% ON**.

### 4. Policy Template C: State Level Module 2 Public Static Website Policy
```bash
export STATIC_BUCKET="state-static-<COMPETITOR_ID>"

aws s3api put-public-access-block \
  --bucket "$STATIC_BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false" \
  --region "$AWS_REGION"

cat > static-site-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObjectForStaticWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${STATIC_BUCKET}/*"
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "$STATIC_BUCKET" \
  --policy file://static-site-policy.json \
  --region "$AWS_REGION"
```

### 5. Inspect, Validate Public Status, and Remove Policy
```bash
# View attached policy
aws s3api get-bucket-policy --bucket "$BUCKET_NAME" --region "$AWS_REGION" --output text | jq .

# Check whether AWS evaluates the bucket as publicly accessible
aws s3api get-bucket-policy-status --bucket "$BUCKET_NAME" --region "$AWS_REGION"

# Check effective Block Public Access configuration
aws s3api get-public-access-block --bucket "$BUCKET_NAME" --region "$AWS_REGION"

# Delete bucket policy
aws s3api delete-bucket-policy --bucket "$BUCKET_NAME" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

S3 Bucket Policies and Block Public Access are **real-time IAM authorization metadata evaluated synchronously on every API request**—there is **no Start, Stop, or Reboot** state.

| State / Action | Trigger | Propagation & Runtime Behavior |
|---|---|---|
| **Applied / Modified** | `PutBucketPolicy` / `PutPublicAccessBlock` | Takes effect globally within **seconds** (`PutBucketPolicy` replaces the entire existing JSON document—never appends!). |
| **Evaluated** | Every `GET`/`PUT`/`LIST`/`DELETE` HTTP request | S3 authorization engine checks Explicit `Deny` -> BPA overrides -> IAM/Bucket `Allow`. |
| **Temporarily Relaxed / Updated** | Re-put updated JSON policy | Requires `s3:PutBucketPolicy` (warning: if a bucket policy locked out your own principal on `s3:*`, **only the AWS Account Root User** can delete the broken bucket policy!). |
| **Deleted** | `DeleteBucketPolicy` | Removes the resource policy immediately; bucket reverts to IAM-only (private by default). |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    PrivateEC2["Private EC2 / Lambda / ECS (No Public Internet)"] -->|"1. Prefix List Route"| S3VPCE["S3 VPC Gateway Endpoint (vpce-xxx)"]
    S3VPCE -->|"2. aws:SourceVpce Matches"| PrivateS3["Private S3 Bucket (BPA ALL ON + TLS Only)"]
    ExternalAttacker["Stolen IAM Key on Public Internet"] -->|"3. Missing aws:SourceVpce -> EXPLICIT DENY"| PrivateS3
    CloudFront["Amazon CloudFront (OAC SigV4)"] -->|"4. AWS:SourceArn Matches"| PrivateS3
    ALB["Application Load Balancer"] -->|"5. ELB Regional Account PutObject"| LogS3["S3 Logs Bucket (BPA ALL ON)"]
```

### Integration 1: S3 Bucket Policy + VPC Gateway Endpoint (`District M2 B15`, `State M1 S1-15`)
- **Source -> Destination**: Workloads inside `VPC` via `vpce-...` (`com.amazonaws.us-east-1.s3`) -> Private S3 Bucket (`$BUCKET_NAME`).
- **Purpose**: Stop data exfiltration when IAM Access Keys or temporary EC2 role tokens are stolen and used from outside the corporate VPC.
- **Network & IAM**: Attach Gateway Endpoint (`$VPCE_ID`) to all private route tables (see [VPC Endpoints](../02-Networking/vpc-endpoints.md)); pair with `"StringNotEquals": {"aws:SourceVpce": "$VPCE_ID"}` `Deny` in Bucket Policy (or `"aws:SourceVpc": "$VPC_ID"` if using multiple endpoints in the same VPC).
- **Testing**: Run `aws s3 cp s3://$BUCKET_NAME/secret.txt .` from inside the private EC2 (`200 OK`) vs. from CloudShell/laptop (`403 AccessDenied`).

### Integration 2: S3 Bucket Policy + CloudFront OAC (`District M2 B02`, `State M1 S1-02`, `WSC2024 Day 2`)
- **Source -> Destination**: CloudFront Distribution -> Private S3 REST Origin (`<BUCKET>.s3.us-east-1.amazonaws.com`).
- **Purpose**: Keep **all 4 Block Public Access settings ON** while serving public HTTPS content globally at edge POPs with WAF protection.
- **Important KMS Detail**: If the OAC bucket uses **`SSE-KMS`**, you MUST **also** add a statement to the **KMS Key Policy** allowing `cloudfront.amazonaws.com` `kms:Decrypt`, `kms:Encrypt`, and `kms:GenerateDataKey*` conditioned on `AWS:SourceArn`! Otherwise CloudFront returns `403 AccessDenied` from KMS!

### Integration 3: S3 Bucket Policy + ELB / ALB Access Logs & VPC Flow Logs (`WSC2024 Day 2`)
- **Source -> Destination**: `WSC2024 Day 2` ALB -> S3 Access Logs Bucket (`us-east-1` ELB account `127311923021`).
- **Purpose**: ALB Access Logs (`1.00` mark on Day 2 `B2`) fail to initialize unless the destination S3 bucket policy grants `"AWS": "arn:aws:iam::127311923021:root"` `s3:PutObject` (and `delivery.logs.amazonaws.com` for VPC Flow Logs).

---

## 8. Security and Encryption

- **Encryption in Transit Enforcement (`aws:SecureTransport`)**: Every bucket serving REST/SDK traffic must include `"Bool": {"aws:SecureTransport": "false"}` -> `Effect: Deny` on `s3:*` (remember exception: direct S3 static website endpoints like `State Module 2` serve plain HTTP!).
- **Encryption at Rest Enforcement (`s3:x-amz-server-side-encryption`)**: Beyond setting bucket default encryption, strict compliance policies can also `Deny` any `s3:PutObject` missing `"s3:x-amz-server-side-encryption": "aws:kms"` (or `"AES256"`) or enforce a specific CMK via `"s3:x-amz-server-side-encryption-aws-kms-key-id"`.
- **VPC / Organization Perimeter Conditions**:
  - `aws:SourceVpce` / `aws:SourceVpc`: Locks bucket reads/writes to private VPC routes.
  - `aws:PrincipalOrgID`: Restricts cross-account access strictly to accounts inside your AWS Organization (`o-xxxxxxxxxx`).
- **Confused Deputy Prevention**: Always pair AWS service principals (`cloudfront.amazonaws.com`, `delivery.logs.amazonaws.com`, `logging.s3.amazonaws.com`) with **`AWS:SourceArn`** and/or **`AWS:SourceAccount`** so another AWS customer's CloudFront distribution cannot abuse your bucket policy!
- **Never Disable Block Public Access to "Fix" 403 Errors**: If a CloudFront origin returns `403`, fix the OAC policy `AWS:SourceArn`, `DefaultRootObject: index.html`, or KMS key policy—**never** turn off Block Public Access on a CloudFront origin bucket!

### Security Checklist
- **[Mandatory]** Keep **all 4 Block Public Access settings ON** (`true`) on every private bucket, backup bucket, log bucket, and CloudFront OAC origin.
- **[Mandatory]** Include explicit **`aws:SecureTransport: false -> Deny`** on all REST/private S3 buckets to reject plaintext HTTP connections.
- **[Mandatory]** Always include **`AWS:SourceArn`** / **`AWS:SourceAccount`** whenever allowing an AWS service principal (`cloudfront.amazonaws.com`, `delivery.logs.amazonaws.com`).
- **[Recommended]** Enforce **`aws:SourceVpce`** / **`aws:SourceVpc`** (`B15` / `S1-15`) on sensitive internal data buckets to prevent credential exfiltration over the public internet.
- **[Recommended]** Keep `BucketOwnerEnforced` (`ACLs disabled`) on every bucket so permissions live solely in audited JSON Bucket/IAM policies.
- **[Optional]** Enable **IAM Access Analyzer for S3** in `us-east-1` to continuously flag buckets shared externally or publicly.
- **[Competition-Specific]** In **State Module 2**, allow `BlockPublicPolicy=false, RestrictPublicBuckets=false` **only** on `state-static-<competitor-id>`, keep ACL blocks `true`, grant **only `s3:GetObject`** (no `s3:ListBucket`!), and make **zero** IAM role changes (`LabRole` only!).

---

## 9. Monitoring

| Telemetry Source | Signal / Metric / Event | Purpose & Alert Trigger |
|---|---|---|
| **IAM Access Analyzer** | External/Public Bucket Findings | Continuously evaluates Bucket Policies + BPA + ACLs; flags unintended public or cross-account access within minutes. |
| **AWS Config** | `s3-bucket-public-read-prohibited`, `s3-bucket-public-write-prohibited`, `s3-bucket-ssl-requests-only` | Automated compliance checks for BPA and `aws:SecureTransport` policies. |
| **AWS CloudTrail (Management)** | `PutBucketPolicy`, `DeleteBucketPolicy`, `PutBucketPublicAccessBlock`, `PutAccountPublicAccessBlock` | Trigger immediate SNS security alert whenever anyone weakens BPA or modifies a Bucket Policy! |
| **S3 Server Access Logs / CloudTrail Data Events** | `HTTP status = 403`, `ErrorCode = AccessDenied`, `vpcEndpointId` | Audits blocked unauthorized HTTP/non-VPC attempts (`aws:SourceVpce` / `aws:SecureTransport` working as designed!). |

---

## 10. Verification

### 1. Console Checks
1. **Permissions -> Block public access**: Verify status badge reads **Off** (for private/OAC buckets, badge shows **Block all public access: On**; for State Module 2 static site, top 2 ACL boxes checked, bottom 2 policy boxes unchecked).
2. **Permissions -> Bucket overview**: Check the **Access** badge (`Bucket and objects not public`, `Only authorized users of this account`, or `Public` for State Module 2).

### 2. CLI Verification Commands
```bash
# 1. Confirm Block Public Access flags
aws s3api get-public-access-block --bucket "$BUCKET_NAME" --region us-east-1

# 2. Check if AWS considers the bucket public via Bucket Policy
aws s3api get-bucket-policy-status --bucket "$BUCKET_NAME" --region us-east-1

# 3. Print formatted Bucket Policy JSON
aws s3api get-bucket-policy --bucket "$BUCKET_NAME" --region us-east-1 --output text | jq .
```

### 3. Live Functional & Negative Security Tests
```bash
# Test 1: Plain HTTP request MUST FAIL with 403 AccessDenied on TLS-enforced buckets
curl -i "http://${BUCKET_NAME}.s3.us-east-1.amazonaws.com/test.txt"
# Expected: HTTP/1.1 403 Forbidden (AccessDenied)

# Test 2: Public Internet access MUST FAIL when aws:SourceVpce lockdown is active
aws s3 ls "s3://${BUCKET_NAME}/" --region us-east-1
# Expected from outside VPC: An error occurred (AccessDenied) when calling ListObjectsV2

# Test 3: Inside Private VPC (via SSM Session Manager) -> MUST SUCCEED
aws s3 ls "s3://${BUCKET_NAME}/" --region us-east-1
```
- **Failure Indicators**: `curl http://...` returns `200 OK` (TLS enforcement missing); `get-bucket-policy-status` returns `IsPublic: true` on an internal/CloudFront OAC bucket; `aws s3 ls` from public internet succeeds on a VPC-locked bucket!

---

## 11. Troubleshooting

### Scenario 1: `AccessDenied` Calling `PutBucketPolicy` When Applying a Public Static Website Policy
- **Symptom**: `aws s3api put-bucket-policy` fails with `An error occurred (AccessDenied) when calling the PutBucketPolicy operation`.
- **Diagnosis**: `BlockPublicPolicy=true` is enabled at the **Bucket** level OR at the **Account** level (`s3control`).
- **Diagnostic Commands**:
  ```bash
  aws s3api get-public-access-block --bucket "$STATIC_BUCKET" --region us-east-1
  aws s3control get-public-access-block --account-id "$ACCOUNT_ID" --region us-east-1
  ```
- **Root Cause**: BPA blocks attaching any policy with `Principal: "*"` while `BlockPublicPolicy=true`.
- **Fix**: If truly deploying a public S3 Static Website (`State Module 2`), set `BlockPublicPolicy=false, RestrictPublicBuckets=false` (while keeping `BlockPublicAcls=true, IgnorePublicAcls=true`). If building a web app with CloudFront (`B02`/`S1-02`), keep BPA `true` and switch to a **CloudFront OAC policy** instead!
- **Verification**: `put-bucket-policy` exits `0` and static endpoint returns `200 OK`.

### Scenario 2: Accidentally Locked Yourself Out of Your Own S3 Bucket (`Deny` `s3:*` Outside `aws:SourceVpce`)
- **Symptom**: After attaching a strict `"StringNotEquals": {"aws:SourceVpce": "vpce-..."}` `Deny` for `s3:*`, you receive `403 AccessDenied` in the AWS Console trying to view or edit the bucket policy!
- **Diagnosis**: The `Deny` statement applied to `s3:*` without exempting `PutBucketPolicy`/`DeleteBucketPolicy` or your admin role ARN, and your browser/CloudShell runs outside `$VPCE_ID`.
- **Diagnostic Commands**:
  ```bash
  # Test from an EC2 inside the VPC if one exists:
  aws s3api get-bucket-policy --bucket "$BUCKET_NAME" --region us-east-1
  ```
- **Root Cause**: Explicit `Deny` on `s3:*` blocks even the bucket owner's IAM user/role outside `$VPCE_ID`.
- **Fix**: Execute `aws s3api delete-bucket-policy --bucket "$BUCKET_NAME"` **either** from an EC2/SSM instance inside the allowed VPC/VPCE, **or** (in production) signed in as the **AWS Account Root User** (Root can always delete a bucket policy!). Prevent this in advance by scoping `Deny` to data actions (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket`) or exempting your deployment role via `ArnNotEquals`.
- **Verification**: `get-bucket-policy` / Console Permissions tab becomes accessible again.

### Scenario 3: CloudFront OAC Returns `403 AccessDenied` Even With Bucket Policy Attached
- **Symptom**: `https://dxxxx.cloudfront.net/` returns `403 AccessDenied` XML (`<Code>AccessDenied</Code>`) despite applying the OAC bucket policy.
- **Diagnosis**: Missing `DefaultRootObject: index.html` in CloudFront, OR wrong `AWS:SourceArn` distribution ID, OR bucket uses `SSE-KMS` without granting `cloudfront.amazonaws.com` `kms:Decrypt` on the KMS key policy, OR CloudFront origin points to S3 *Website* endpoint instead of *REST* endpoint!
- **Diagnostic Commands**:
  ```bash
  aws cloudfront get-distribution --id "$CF_DIST_ID" --query 'Distribution.DistributionConfig.{DefaultRootObject:DefaultRootObject,Origin:Origins.Items[0]}'
  aws s3api get-bucket-policy --bucket "$BUCKET_NAME" --output text | jq .
  ```
- **Root Cause**: Hitting `/` without `DefaultRootObject` asks S3 for key `""` (triggers `ListBucket` check, which OAC denies with `403` instead of `404`!); or `SSE-KMS` blocked CloudFront decryption.
- **Fix**: Set CloudFront `DefaultRootObject = index.html`, confirm Origin Domain is `<BUCKET>.s3.us-east-1.amazonaws.com`, verify `AWS:SourceArn`, and grant KMS CMK policy permissions if using `SSE-KMS`.
- **Verification**: `curl -I https://<DIST_DOMAIN>/` returns `HTTP/2 200`.

### Scenario 4: `InvalidPolicy` — `Action Does Not Apply to Any Resource(s) in Statement`
- **Symptom**: `put-bucket-policy` fails with `Action does not apply to any resource(s) in statement`.
- **Diagnosis**: Mixing bucket-level actions (`s3:ListBucket`) with object-level ARN `arn:aws:s3:::bucket/*` only, OR object-level actions (`s3:GetObject`) with bucket-level ARN `arn:aws:s3:::bucket` only!
- **Root Cause**: S3 validates action-to-ARN matching strictly: `s3:ListBucket` requires `arn:aws:s3:::bucket` (no `/*`), whereas `s3:GetObject`/`s3:PutObject` requires `arn:aws:s3:::bucket/*`.
- **Fix**: Include **both** ARNs (`"arn:aws:s3:::<BUCKET>"` and `"arn:aws:s3:::<BUCKET>/*"`) when mixing bucket & object actions, or separate statements cleanly.
- **Verification**: `put-bucket-policy` returns exit code `0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions
- **S3 Bucket Policies & Block Public Access are 100% FREE (`$0.00`)**—there is zero charge for evaluating policies or BPA rules.
- **Cost Impact on `403` Denied Requests**: Note that blocked `403 AccessDenied` requests generated *by an authenticated IAM principal inside your account* or unauthorized external requests still count negligibly unless under massive DDoS—pair CloudFront + AWS WAF in front of public/OAC sites (`WSC2024 Day 2`) so WAF blocks floods at the edge before S3 charges `GET` fees!

### Safe Cleanup
```bash
# 1. Remove Bucket Policy
aws s3api delete-bucket-policy --bucket "$BUCKET_NAME" --region us-east-1

# 2. Restore maximum Block Public Access before leaving or repurposing bucket
aws s3api put-public-access-block --bucket "$BUCKET_NAME" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --region us-east-1
```

---

## 13. Competition Quick Notes

- **IndiaSkills 2025 (`District M2 B15` & `State M1 S1-15`)**:
  - S3 exfiltration mitigation = **S3 VPC Gateway Endpoint** + Bucket Policy `Deny` on `StringNotEquals: {"aws:SourceVpce": "<VPCE_ID>"}` (or `aws:SourceVpc`) + `aws:SecureTransport` + Block Public Access **ON**.
- **IndiaSkills 2025 (`District M2 B02`, `State M1 S1-02`)**:
  - Never disable Block Public Access to fix CloudFront -> S3 errors! Keep **BPA 100% ON**, use **CloudFront OAC** + `cloudfront.amazonaws.com` + `AWS:SourceArn`, and set `DefaultRootObject: index.html`.
- **IndiaSkills 2025 — State Level Module 2**:
  - Direct S3 Static Website hosting **requires** `BlockPublicPolicy=false, RestrictPublicBuckets=false` (keep ACL flags `true`!) + `s3:GetObject`-only Bucket Policy (`Principal: "*"`, `Resource: "arn:aws:s3:::state-static-<id>/*"`). Do **NOT** attach `aws:SecureTransport: false -> Deny` on this direct website bucket!
- **Rapid CLI One-Liner (TLS Enforcement Check/Apply)**:
  ```bash
  aws s3api get-bucket-policy-status --bucket "$BUCKET_NAME" --region us-east-1
  ```

---

## 14. Official References
- [Bucket Policies Overview & IAM Policy Comparison — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-iam-policies.html)
- [Bucket Policy Examples (TLS `SecureTransport`, `aws:SourceVpce`, `aws:SourceVpc`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
- [Blocking Public Access to Your Amazon S3 Storage — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Restricting Access to Amazon S3 Content Using Origin Access Control (OAC) — Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Controlling Ownership of Objects (`BucketOwnerEnforced`) — Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)
- [AWS CLI Reference — `put-bucket-policy`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-policy.html)
