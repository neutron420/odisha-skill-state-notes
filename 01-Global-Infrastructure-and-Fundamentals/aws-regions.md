# AWS Regions

## 1. Introduction

An **AWS Region** is a geographically isolated physical location around the world where AWS clusters multiple independent, fault-isolated data center groupings known as [Availability Zones](./availability-zones.md). Each AWS Region is completely autonomous—possessing separate power grids, cooling, network transit, and independent control planes—connected to other AWS Regions over AWS's private, redundant, high-speed global fiber backbone.

### Purpose and Real-World Examples
- **Latency Reduction**: Deploying compute and content close to end users minimizes round-trip time (RTT). For example, an Indian fintech API serving Mumbai and Bengaluru users deploys in `ap-south-1` (Mumbai) or `ap-south-2` (Hyderabad), whereas a North American East Coast retail platform deploys in `us-east-1` (N. Virginia).
- **Data Residency and Regulatory Compliance**: Laws such as GDPR (EU), RBI data localization (India), or HIPAA/FedRAMP mandates often dictate that customer data must never leave specific national or regional boundaries. AWS never replicates customer data out of a Region unless explicitly configured by the customer.
- **Fault Isolation & Disaster Recovery (DR)**: Isolating primary workloads in `us-east-1` and asynchronous backups/replicas in `us-west-2` (Oregon) protects against catastrophic regional disruptions or wide-area natural disasters.
- **Service Availability & Pricing Optimization**: Newly released AWS services and features generally launch first in `us-east-1`, which also typically offers the lowest unit pricing across EC2, S3, EBS, and data transfer.

### Competition & Production Use Cases
- **Mandatory Competition Region (`us-east-1`)**: Across **IndiaSkills 2025 (State Level Module 2)**, **District Module 2 (`B01`, `B23`)**, **State Module 1 (`S1-01`, `S1-24`)**, and **WorldSkills 2024 TP53 (Days 1, 2, and 3)**, all competition environments and automated Cloud Raiser grading scripts run strictly in **`us-east-1` (N. Virginia)**.
- **Global vs. Regional Service Architecture**: Knowing which services are Region-scoped (Amazon EC2, Amazon VPC, Amazon S3 bucket storage, Amazon RDS, Amazon DynamoDB, AWS Lambda, AWS KMS keys) versus Global/Control-Plane-scoped (IAM, AWS STS, Amazon Route 53, Amazon CloudFront, AWS Organizations, Billing, and **`us-east-1`-anchored** ACM certificates and CloudFront-scoped AWS WAF Web ACLs).
- **Cross-Region S3 Replication (`State M1 S1-24`, `District M2 B24`)**: Tightening backup and ransomware resilience by replicating objects from `us-east-1` to a separate backup AWS account in another region (such as `us-west-2`) with versioning and destination ownership override enabled.

### Advantages and Disadvantages

| Aspect | Advantages | Disadvantages / Trade-offs |
|---|---|---|
| **Geographic Isolation** | Zero shared regional failure domains; full compliance control over physical data location | Cross-region replication and disaster recovery increase architectural complexity |
| **Performance** | Sub-50 ms user latency when matching user geography | Cross-region synchronous writes add physical speed-of-light RTT (60–150+ ms), hurting database throughput |
| **Pricing & Features** | `us-east-1` offers widest service catalog and lowest baseline compute/storage cost | Inter-region data transfer incurs egress fees (e.g., `$0.02/GB` from `us-east-1` to `us-west-2`); prices vary up to 30–50% across regions |

### When to Use vs. When NOT to Use Multi-Region
- **Use Single-Region (Multi-AZ)** when: your primary requirements are High Availability against data center/AZ failures, low-latency synchronous database replication, lowest cost ratio (`[CR]`), or meeting strict single-country data residency (e.g., **WSC2024 Day 1 & Day 2**, **State Module 2**).
- **Use Multi-Region** when: you must survive an entire regional outage (tight RPO/RTO cross-region DR), serve globally distributed active-active user bases requiring local write/read latency, or isolate immutable cross-account backups geographically (`State M1 S1-24`, `District M2 B24`).
- **Do NOT use Multi-Region** casually for basic High Availability—intra-region Multi-AZ architecture is cheaper, simpler, and faster for 95% of workloads (`District M1 A02`, `A06`).

---

## 2. Architecture

### Internal Workings & Components
1. **Physical Isolation Boundary**: Every AWS Region is built with independent control planes and data planes. An API failure in `eu-west-1` does not cascade to `us-east-1`, except for globally shared control-plane services whose authoritative control plane resides in `us-east-1`.
2. **Default Regions vs. Opt-In Regions**:
   - **Default Regions** (17 regions launched before March 20, 2019, such as `us-east-1`, `us-west-2`, `eu-west-1`, `ap-south-1`): automatically enabled (`ENABLED_BY_DEFAULT`) in every AWS account and cannot be disabled.
   - **Opt-In Regions** (all regions launched on or after March 20, 2019, such as `ap-south-2` Hyderabad, `ap-southeast-3` Jakarta, `me-central-1` UAE, `eu-south-1` Milan, `il-central-1` Tel Aviv): disabled by default (`DISABLED`). You must explicitly enable them via AWS Account Management (`aws account enable-region`) before provisioning resources or accepting STS regional tokens.
3. **Global vs. Regional Control Planes**:
   - **Global Services Anchored in `us-east-1`**: IAM, AWS Organizations, AWS Billing & Cost Explorer, Amazon Route 53 control plane, Amazon CloudFront distribution management, ACM certificates used with CloudFront, and AWS WAF Web ACLs (`Scope=CLOUDFRONT`) MUST be created/queried via `us-east-1`.
   - **Amazon S3 Namespace vs. Bucket Region**: S3 bucket names are globally unique across standard partitions, **but every S3 bucket physically resides inside one specific Region** (e.g., `us-east-1`).
   - **AWS STS Endpoints**: Legacy global endpoint (`https://sts.amazonaws.com`) issues v1 session tokens valid only in default regions; **regional endpoints** (`https://sts.us-east-1.amazonaws.com` or `https://sts.ap-south-2.amazonaws.com`) issue v2 tokens accepted by both default and opt-in regions.
4. **AWS Global Backbone**: Inter-region VPC Peering, Transit Gateway Inter-Region Peering, S3 Cross-Region Replication (CRR), and DynamoDB Global Tables traverse AWS's private encrypted backbone rather than the public internet.

```mermaid
flowchart LR
    Users["Global Users"] -->|"DNS and Anycast"| GlobalPlane["Global Control and Edge Plane (Route 53, CloudFront, IAM, Org Billing)"]
    GlobalPlane -->|"WAF and ACM Must Live in us-east-1"| PrimaryRegion

    subgraph PrimaryRegion["Primary AWS Region: us-east-1 (Competition Mandate)"]
        IAMSTS["Regional STS Endpoint (sts.us-east-1.amazonaws.com)"]
        VPC1["Amazon VPC (Multi-AZ Subnets)"]
        S3Src["Source Amazon S3 Bucket (Versioning + SSE-S3)"]
        VPC1 -->|"Gateway Endpoint"| S3Src
    end

    subgraph BackupRegion["DR / Backup AWS Region: us-west-2 (Backup Account)"]
        S3Dst["Destination Amazon S3 Bucket (Versioning + Ownership Override)"]
    end

    S3Src -->|"S3 Cross-Region Replication (AWS Private Encrypted Backbone)"| S3Dst
    OptIn["Opt-In Region e.g. ap-south-2 (Disabled Until Account Opt-In)"] -.->|"Requires Regional STS v2 Token"| GlobalPlane
```

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - In **IndiaSkills State Level Module 2**, operate strictly with the pre-provisioned **`LabRole`** ("No IAM changes beyond provided `LabRole`").
  - In **WorldSkills 2024 TP53**, operate under **`HengHaTeamRole`** and preconfigured `game-*` service roles.
  - For Opt-In Region management or Cross-Region Replication setup in your own/sandbox account, you need administrative or scoped IAM permissions.
- **Default Region Setting**: Set **`us-east-1`** (`N. Virginia`) in both Console and CLI before executing any step.
- **Required IAM Permissions**:
  - Region Discovery & Opt-In: `ec2:DescribeRegions`, `account:ListRegions`, `account:EnableRegion`, `account:DisableRegion`, `account:GetRegionOptStatus`.
  - Cross-Region S3 Replication: `s3:CreateBucket`, `s3:PutBucketVersioning`, `s3:PutEncryptionConfiguration`, `s3:PutReplicationConfiguration`, `s3:PutBucketPolicy`, `iam:CreateRole`, `iam:PutRolePolicy`, `iam:PassRole`.
  - Multi-Region Encryption (if SSE-KMS): `kms:CreateKey`, `kms:Encrypt`, `kms:Decrypt`, `kms:ReEncrypt*`, `kms:GenerateDataKey*`.
- **Dependent AWS Resources**:
  - Two distinct S3 buckets in separate regions (`us-east-1` source, `us-west-2` destination) with **S3 Versioning** enabled on both (`State M1 S1-24`, `District M2 B24`).
  - IAM Service Role for S3 Replication (`s3.amazonaws.com` trust policy).
- **Local CLI Tools**: AWS CLI v2 (`>= 2.15`), `jq`, `curl`.

---

## 4. AWS Console: Complete Implementation

### Task A: Verify `us-east-1` and Manage Opt-In Regions
1. Sign in to the AWS Management Console and check the **Region Selector** in the top-right navigation bar. Click it and select **US East (N. Virginia) `us-east-1`**.
   - *Why*: Competition evaluators check `us-east-1` exclusively; deploying into Console's remembered last region (e.g., `ap-south-1` or `us-east-2`) results in zero marks.
2. Click your **Account Name/ID** dropdown in the top-right corner and choose **Account** (or search **`AWS Account`** in the Console Search bar).
3. Scroll to **AWS Regions**. Review the status column:
   - Pre-2019 regions display **Enabled by default** (cannot be disabled).
   - Post-2019 regions (e.g., **Asia Pacific (Hyderabad) `ap-south-2`**) display **Disabled**.
4. To activate an opt-in region, select the row (e.g., `ap-south-2`) and click **Enable**. Confirm the dialog. Activation takes 2–15 minutes while AWS provisions regional IAM/service metadata.
5. In the top Console Search bar, type **`IAM`** or **`Route 53`** or **`CloudFront`** and notice the Region Selector changes to **`Global`**—confirming these services are not bound to a single regional compute zone (though CloudFront ACM/WAF configurations still resolve to `us-east-1`).

### Task B: Configure Cross-Account, Cross-Region S3 Replication (`State M1 S1-24` & `District M2 B24`)
1. **Destination Backup Account (`us-west-2`)**:
   - Search **`S3`** -> Switch Region or select **US West (Oregon) `us-west-2`** during bucket creation -> Click **Create bucket**.
   - **Bucket name**: `backup-resilience-dest-<unique-id>` (globally unique).
   - **AWS Region**: `US West (Oregon) us-west-2` (physical isolation from `us-east-1`).
   - **Object Ownership**: Select **ACLs disabled (recommended) — Bucket owner enforced** (ensures backup account automatically owns all replicated objects).
   - **Block Public Access**: Keep **Block all public access** checked (`ON`).
   - **Bucket Versioning**: Select **Enable** (*Mandatory* for S3 Replication).
   - **Default encryption**: **Amazon S3 managed keys (SSE-S3)** + **Bucket Key: Enable**.
   - Click **Create bucket**, open the bucket -> **Permissions** -> **Bucket policy** -> Add policy allowing the source account's replication IAM role `s3:ReplicateObject`, `s3:ReplicateDelete`, `s3:ObjectOwnerOverrideToBucketOwner`, `s3:GetObjectVersionTagging`, and `s3:ReplicateTags`.
2. **Source Account (`us-east-1`)**:
   - In S3 Console, click **Create bucket** in **`US East (N. Virginia) us-east-1`**.
   - Enable **Bucket Versioning** and **SSE-S3** encryption; keep **Block all public access** `ON`.
   - Open the source bucket -> **Management** tab -> **Replication rules** -> **Create replication rule**.
   - **Replication rule name**: `crr-us-east-1-to-backup-us-west-2`.
   - **Status**: **Enabled**.
   - **Rule scope**: **Apply to all objects in the bucket** (or target prefix).
   - **Destination**: Select **Specify a bucket in another account**. Enter `<BACKUP_ACCOUNT_ID>` and `backup-resilience-dest-<unique-id>`.
   - Check **Change object ownership to destination bucket owner** (*Crucial* for `State M1 S1-24` & `District M2 B24` so a compromised source account cannot retain ownership/control over replicated backups).
   - **IAM role**: Choose **Create new role** (or select existing scoped replication role).
   - **Additional replication options**: Leave **Delete marker replication** **UNCHECKED** so malicious/accidental deletes in `us-east-1` do NOT hide backups in the isolated backup account.
   - Click **Save**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Configure CLI Context & Regional STS Endpoint
```bash
# Set default region to us-east-1 and enforce regional STS endpoints (v2 tokens)
aws configure set region us-east-1
aws configure set sts_regional_endpoints regional

# Verify active identity, account ID, and configured region
aws sts get-caller-identity --region us-east-1
aws configure get region
```
- **What it does**: Sets the CLI target region to `us-east-1`, switches STS from legacy global (`sts.amazonaws.com`) to regional (`sts.us-east-1.amazonaws.com`) so credentials work seamlessly across opt-in regions, and prints your active IAM/STS identity.
- **Expected output**:
```json
{
    "UserId": "AROAEXAMPLEID123456:competitor-session",
    "Account": "111122223333",
    "Arn": "arn:aws:sts::111122223333:assumed-role/HengHaTeamRole/competitor-session"
}
us-east-1
```
- **Capture**: Record `Account` as `<SOURCE_ACCOUNT_ID>`.

### 5.2 Inspect Regions & Enable/Disable an Opt-In Region
```bash
# List all AWS regions and their EC2 opt-in status
aws ec2 describe-regions \
  --all-regions \
  --region us-east-1 \
  --query "Regions[*].{Region:RegionName,Status:OptInStatus,Endpoint:Endpoint}" \
  --output table

# Query AWS Account Management API for disabled (opt-in) regions
aws account list-regions \
  --region us-east-1 \
  --region-opt-status-contains DISABLED ENABLED ENABLED_BY_DEFAULT \
  --output table

# Enable an opt-in region (e.g., ap-south-2 Hyderabad)
OPT_IN_REGION="ap-south-2"
aws account enable-region --region-name "$OPT_IN_REGION" --region us-east-1

# Poll opt-in status until ENABLED
aws account get-region-opt-status --region-name "$OPT_IN_REGION" --region us-east-1
```
- **Parameters**: `--all-regions` includes disabled opt-in regions (omitting it lists only enabled regions); `aws account enable-region` triggers asynchronous regional enablement.
- **Expected output (`get-region-opt-status`)**:
```json
{
    "RegionName": "ap-south-2",
    "RegionOptStatus": "ENABLING"
}
```
*(Transitions to `"ENABLED"` once AWS finishes regional provisioning.)*

### 5.3 Build Cross-Account, Cross-Region S3 Replication (`us-east-1` -> `us-west-2`)
```bash
SOURCE_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text --region us-east-1)
BACKUP_ACCOUNT_ID="<BACKUP_ACCOUNT_ID>"
SRC_BUCKET="crr-src-${SOURCE_ACCOUNT_ID}-us-east-1"
DST_BUCKET="crr-dst-${BACKUP_ACCOUNT_ID}-us-west-2"

# 1. Create Source Bucket in us-east-1 (Note: us-east-1 omits LocationConstraint)
aws s3api create-bucket \
  --bucket "$SRC_BUCKET" \
  --region us-east-1

aws s3api put-public-access-block \
  --bucket "$SRC_BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --region us-east-1

aws s3api put-bucket-versioning \
  --bucket "$SRC_BUCKET" \
  --versioning-configuration Status=Enabled \
  --region us-east-1

aws s3api put-bucket-encryption \
  --bucket "$SRC_BUCKET" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}' \
  --region us-east-1
```
- **Critical Note**: Creating an S3 bucket in `us-east-1` **forbids** `--create-bucket-configuration LocationConstraint=us-east-1` (returns `InvalidLocationConstraint`), whereas every other region (like `us-west-2`) **requires** `LocationConstraint`.

```bash
# 2. In Backup Account (profile: backup-acct), create Destination Bucket in us-west-2
aws s3api create-bucket \
  --bucket "$DST_BUCKET" \
  --region us-west-2 \
  --create-bucket-configuration LocationConstraint=us-west-2 \
  --profile backup-acct

aws s3api put-public-access-block \
  --bucket "$DST_BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --region us-west-2 \
  --profile backup-acct

aws s3api put-bucket-ownership-controls \
  --bucket "$DST_BUCKET" \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]' \
  --region us-west-2 \
  --profile backup-acct

aws s3api put-bucket-versioning \
  --bucket "$DST_BUCKET" \
  --versioning-configuration Status=Enabled \
  --region us-west-2 \
  --profile backup-acct
```

```bash
# 3. Create IAM Replication Role in Source Account
cat <<'EOF' > crr-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

REPL_ROLE_ARN=$(aws iam create-role \
  --role-name "S3-CRR-Backup-Role" \
  --assume-role-policy-document file://crr-trust-policy.json \
  --query "Role.Arn" \
  --output text)

cat <<EOF > crr-role-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [ "s3:GetReplicationConfiguration", "s3:ListBucket" ],
      "Resource": "arn:aws:s3:::${SRC_BUCKET}"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObjectVersionForReplication",
        "s3:GetObjectVersionAcl",
        "s3:GetObjectVersionTagging"
      ],
      "Resource": "arn:aws:s3:::${SRC_BUCKET}/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ReplicateObject",
        "s3:ReplicateDelete",
        "s3:ReplicateTags",
        "s3:ObjectOwnerOverrideToBucketOwner"
      ],
      "Resource": "arn:aws:s3:::${DST_BUCKET}/*"
    }
  ]
}
EOF

aws iam put-role-policy \
  --role-name "S3-CRR-Backup-Role" \
  --policy-name "S3-CRR-Permissions" \
  --policy-document file://crr-role-policy.json
```
- **Capture**: `<REPL_ROLE_ARN>` (`arn:aws:iam::<SOURCE_ACCOUNT_ID>:role/S3-CRR-Backup-Role`).

```bash
# 4. Apply Destination Bucket Policy in Backup Account
cat <<EOF > dst-bucket-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCrossAccountReplicationAndOwnershipOverride",
      "Effect": "Allow",
      "Principal": { "AWS": "${REPL_ROLE_ARN}" },
      "Action": [
        "s3:ReplicateObject",
        "s3:ReplicateDelete",
        "s3:ReplicateTags",
        "s3:ObjectOwnerOverrideToBucketOwner"
      ],
      "Resource": "arn:aws:s3:::${DST_BUCKET}/*"
    },
    {
      "Sid": "AllowDestinationVersioningCheck",
      "Effect": "Allow",
      "Principal": { "AWS": "${REPL_ROLE_ARN}" },
      "Action": [ "s3:GetBucketVersioning", "s3:PutBucketVersioning" ],
      "Resource": "arn:aws:s3:::${DST_BUCKET}"
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "$DST_BUCKET" \
  --policy file://dst-bucket-policy.json \
  --region us-west-2 \
  --profile backup-acct

# 5. Configure S3 CRR on Source Bucket (us-east-1 -> us-west-2)
cat <<EOF > replication-config.json
{
  "Role": "${REPL_ROLE_ARN}",
  "Rules": [
    {
      "ID": "CRR-CrossAccount-Backup",
      "Priority": 1,
      "Filter": { "Prefix": "" },
      "Status": "Enabled",
      "Destination": {
        "Bucket": "arn:aws:s3:::${DST_BUCKET}",
        "Account": "${BACKUP_ACCOUNT_ID}",
        "AccessControlTranslation": { "Owner": "Destination" },
        "StorageClass": "STANDARD_IA"
      },
      "DeleteMarkerReplication": { "Status": "Disabled" }
    }
  ]
}
EOF

aws s3api put-bucket-replication \
  --bucket "$SRC_BUCKET" \
  --replication-configuration file://replication-config.json \
  --region us-east-1
```

### 5.4 Modify, Verify, and Clean Up
```bash
# Test object upload and inspect ReplicationStatus
echo "resilience-test" > sample.txt
aws s3 cp sample.txt "s3://${SRC_BUCKET}/sample.txt" --region us-east-1
aws s3api head-object --bucket "$SRC_BUCKET" --key sample.txt --region us-east-1 --query "{ReplicationStatus:ReplicationStatus,VersionId:VersionId}"

# Disable replication rule cleanly if pausing CRR
sed 's/"Status": "Enabled"/"Status": "Disabled"/' replication-config.json > replication-disabled.json
aws s3api put-bucket-replication --bucket "$SRC_BUCKET" --replication-configuration file://replication-disabled.json --region us-east-1

# Disable opt-in region if no longer needed (must have zero resources in region)
aws account disable-region --region-name "$OPT_IN_REGION" --region us-east-1
```
- **Expected output (`head-object`)**: `ReplicationStatus` starts as `"PENDING"` and transitions to `"COMPLETED"` (destination object reports `"REPLICA"`).

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

AWS Regions are physical infrastructure partitions managed continuously by AWS; customers **cannot** "start", "stop", or "restart" an AWS Region. However, **Opt-In Regions** and **Cross-Region Replication configurations** expose explicit operational states:

```text
[Opt-In Region Lifecycle]
DISABLED ──(EnableRegion)──▶ ENABLING ──(AWS Provisioning Complete)──▶ ENABLED
   ▲                                                                     │
   └───────────(Cleanup Complete)─────── DISABLING ◀──(DisableRegion)────┘

[Default Regions (e.g., us-east-1, us-west-2, ap-south-1)]
ENABLED_BY_DEFAULT (Permanent — cannot be disabled)
```

| Entity | Lifecycle Operations | Operational Behavior |
|---|---|---|
| **Default Region (`us-east-1`)** | Always active (`ENABLED_BY_DEFAULT`) | Cannot be stopped or disabled; billing occurs strictly per resource provisioned inside the region |
| **Opt-In Region (`ap-south-2`)** | `EnableRegion`, `DisableRegion` | Disabling an opt-in region fails or leaves orphaned billing if resources/subscriptions remain; IAM propagation takes 2–15 min on enable |
| **S3 Replication Rule** | `Status: Enabled` / `Disabled` / `DeleteBucketReplication` | Only new uploads after enabling replicate automatically; pre-existing objects require **S3 Batch Replication** |
| **STS Regional Settings** | `legacy` (`sts.amazonaws.com`) <-> `regional` (`sts.us-east-1.amazonaws.com`) | Changing to regional tokens eliminates `AuthFailure` when calling opt-in regions |

---

## 7. Service-to-Service Integration

### Integration 1: Amazon S3 (`us-east-1`) -> Backup Account Amazon S3 (`us-west-2`) via CRR
- **Source / Destination**: Source S3 Bucket (`us-east-1`) -> Destination S3 Bucket (`us-west-2`, Backup Account).
- **Purpose**: Geographic DR and ransomware/account-compromise protection (`State M1 S1-24`, `District M2 B24`).
- **Prerequisites**: Versioning `Enabled` on both buckets; IAM Replication Role; Destination Bucket Policy granting `s3:ReplicateObject` and `s3:ObjectOwnerOverrideToBucketOwner`.
- **IAM & Network**: Runs automatically over AWS's private backbone via HTTPS/TLS; no VPC NAT Gateway or public internet exposure required.
- **Security**: `AccessControlTranslation: Owner=Destination` (`BucketOwnerEnforced`), `DeleteMarkerReplication: Disabled`, SSE-S3 or SSE-KMS with cross-account destination KMS key grants.
- **Console / CLI / Test**: Covered in Sections 4 and 5 (`head-object` -> `COMPLETED` on source, `REPLICA` on destination).
- **Troubleshooting**: If status reads `FAILED`, inspect destination bucket policy, verify destination versioning is `Enabled`, and confirm `kms:Decrypt` (source key) + `kms:Encrypt` (dest key) if SSE-KMS is enabled.

### Integration 2: ACM & AWS WAF (`us-east-1`) -> Amazon CloudFront (Global Edge) -> Origin (`any region`)
- **Source / Destination**: AWS Certificate Manager & AWS WAF (`us-east-1`) -> Amazon CloudFront Edge Locations -> Origin ALB/S3 (`us-east-1` or any region).
- **Purpose**: CloudFront operates as a global edge network, but its control plane is anchored in **`us-east-1`**. All TLS certificates (`ACM`) and CloudFront WAF Web ACLs (`Scope=CLOUDFRONT`) MUST be created in **`us-east-1`**.
- **Prerequisites**: Public DNS domain (Route 53) for ACM DNS validation; Origin reachable over HTTPS (`ALB`) or OAC (`S3`).
- **IAM Permissions**: `acm:RequestCertificate`, `wafv2:CreateWebACL`, `cloudfront:CreateDistribution`.
- **Network Connectivity & Ports**: TLS 1.2/1.3 on TCP `443` from Viewer -> CloudFront Edge -> Origin.
- **Console / CLI Steps**:
```bash
# Request ACM cert strictly in us-east-1 for CloudFront custom domain
aws acm request-certificate \
  --domain-name "app.example.com" \
  --validation-method DNS \
  --region us-east-1

# Create CloudFront-scoped WAF Web ACL strictly in us-east-1
aws wafv2 create-web-acl \
  --name "cf-edge-waf" \
  --scope CLOUDFRONT \
  --region us-east-1 \
  --default-action Allow={} \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=cfEdgeWaf
```
- **Troubleshooting**: Creating the ACM cert or WAF Web ACL in `ap-south-1` or `us-west-2` causes CloudFront to hide the certificate in the dropdown and fail CLI calls with `InvalidViewerCertificate` or `WAFInvalidParameterException`.

### Integration 3: AWS Organizations SCP Region Guardrail -> Member Account Regions
- **Source / Destination**: Management Account SCP (`organizations.us-east-1.amazonaws.com`) -> Member Accounts.
- **Purpose**: Enforce regional data residency and prevent rogue/accidental resource deployments outside `us-east-1` (while exempting global control planes).
- **IAM/SCP Snippet**: Deny actions where `aws:RequestedRegion` is not `us-east-1` (or `us-west-2` DR), using `NotAction` for `iam:*`, `sts:*`, `organizations:*`, `route53:*`, `cloudfront:*`, `support:*`, `budgets:*`, `aws-portal:*`.

```mermaid
flowchart LR
    OrgSCP["AWS Organizations SCP (Region Guardrail in us-east-1)"] -->|"Allows Only us-east-1, us-west-2, and Global Control Plane"| MemberAcct["Member Account"]
    ACM["ACM Certificate & WAF CLOUDFRONT (Must Live in us-east-1)"] -->|"Attached to Global Distribution"| CF["Amazon CloudFront Edge Network"]
    CF -->|"Origin Fetch (TLS 443)"| SrcS3["Source S3 Bucket (us-east-1)"]
    SrcS3 -->|"Cross-Account CRR (Ownership Override)"| DstS3["Backup S3 Bucket (us-west-2)"]
```

---

## 8. Security and Encryption

- **Encryption in Transit**: All regional AWS API endpoints enforce TLS 1.2+; S3 Cross-Region Replication encrypts data in flight across AWS's private fiber backbone. Enforce HTTPS-only S3 bucket policies (`"Bool": {"aws:SecureTransport": "false"}` -> Explicit `Deny`).
- **Encryption at Rest & Regional KMS Keys**:
  - AWS KMS Customer Managed Keys (CMKs) are **strictly regional** by default unless explicitly created as **KMS Multi-Region Keys (`mrk-...`)**.
  - When copying encrypted EBS snapshots, AMIs, or RDS snapshots to another region, AWS decrypts using the source region's KMS key and re-encrypts using a destination region's KMS key.
  - When replicating SSE-KMS S3 objects via CRR, you MUST explicitly enable `SourceSelectionCriteria.SseKmsEncryptedObjects.Status = Enabled` and supply `Destination.EncryptionConfiguration.ReplicaKmsKeyID` pointing to a KMS key in the **destination region**.
- **Public Access & Ransomware Prevention**: Keep **S3 Block Public Access** enabled on both primary and cross-region backup buckets. Configure `AccessControlTranslation: Owner=Destination` and `DeleteMarkerReplication: Disabled` so compromise of the source account cannot overwrite or logically wipe replicated backups (`State M1 S1-24`, `District M2 B24`).
- **Account-Level Region Governance**: Use AWS Organizations SCPs with `aws:RequestedRegion` to prohibit unauthorized cryptocurrency mining or data exfiltration into unused/opt-in regions.

### Security Checklist
- **`[Mandatory]`** Deploy and keep default encryption enabled (`SSE-S3` or `SSE-KMS`) on regional storage services (S3, EBS, RDS, DynamoDB) and enforce TLS (`aws:SecureTransport`).
- **`[Mandatory]`** Configure `AccessControlTranslation` (`Destination` owner) and `BucketOwnerEnforced` on cross-account S3 CRR targets so source compromise cannot revoke backup ownership.
- **`[Recommended]`** Set `aws configure set sts_regional_endpoints regional` so STS v2 tokens validate cleanly across all regions without weakening security.
- **`[Recommended]`** Disable `DeleteMarkerReplication` on compliance/DR replication rules (`State M1 S1-24`) or add S3 Object Lock (`Compliance`/`Governance` mode) on the backup bucket.
- **`[Recommended]`** Attach an AWS Organizations SCP restricting `aws:RequestedRegion` to approved regions (while preserving global service `NotAction` exemptions).
- **`[Optional]`** Enable S3 Replication Time Control (`RTC`) if an SLA mandates 99.99% of objects replicate within 15 minutes.
- **`[Competition-Specific]`** Deploy ALL competition resources strictly in **`us-east-1`** unless a scenario explicitly asks for DR replication to another region (`State M1 S1-24`, `District M2 B24`). Never disable S3 Block Public Access to "fix" cross-region replication errors.

---

## 9. Monitoring

- **CloudWatch Metrics (Cross-Region S3 CRR)**: Enable Replication Metrics on the rule (`Destination.Metrics.Status = Enabled`) to collect:
  - `BytesPendingReplication`: Backlog size awaiting replication.
  - `OperationsPendingReplication`: Count of queued objects.
  - `OperationsFailedReplication`: Failed object replications (e.g., KMS/permission mismatch).
  - `ReplicationLatency`: Maximum replication lag in seconds.
- **CloudWatch Alarms & SNS**: Create an alarm in `us-east-1` on `OperationsFailedReplication >= 1` for 1 period -> Publish to an SNS Topic notifying ops email/chat (`District M2 B06`).
- **AWS CloudTrail Events**: Monitor management events in `us-east-1` for:
  - `EnableRegion`, `DisableRegion` (Source: `account.amazonaws.com`)
  - `PutBucketReplication`, `DeleteBucketReplication` (Source: `s3.amazonaws.com`)
  - `CopySnapshot`, `CopyDBSnapshot`, `CopyImage` (unauthorized cross-region data exfiltration alerts!)
- **AWS Health Dashboard**: Check the public **Service Health Dashboard** and account-specific **AWS Health Dashboard** filtered by region (`us-east-1`) for regional control-plane or service impairments.

---

## 10. Verification

1. **Console Checks**:
   - Top-right Region Bar confirms **`N. Virginia (us-east-1)`**.
   - S3 Source Bucket -> **Management -> Replication rules** displays Status = **Enabled**.
   - Uploaded test object -> **Properties -> Replication status** reads **`COMPLETED`** (source) and **`REPLICA`** (destination).
2. **CLI Verification Commands**:
```bash
# Confirm active CLI region and STS endpoint behavior
aws configure get region
aws sts get-caller-identity --region us-east-1

# Confirm S3 CRR status on source bucket
aws s3api get-bucket-replication --bucket "$SRC_BUCKET" --region us-east-1

# Confirm object actually landed in us-west-2 backup account with Destination ownership
aws s3api head-object \
  --bucket "$DST_BUCKET" \
  --key sample.txt \
  --region us-west-2 \
  --profile backup-acct \
  --query "{ReplicationStatus:ReplicationStatus,SSE:ServerSideEncryption,StorageClass:StorageClass}"
```
- **Expected Output**:
```json
{
    "ReplicationStatus": "REPLICA",
    "SSE": "AES256",
    "StorageClass": "STANDARD_IA"
}
```
- **Failure Indicators**: `ReplicationStatus: "FAILED"`, `NoSuchReplicationConfiguration`, `InvalidLocationConstraint`, or CLI returning resources from `us-east-2` / `ap-south-1` instead of `us-east-1`.

---

## 11. Troubleshooting

### Scenario 1: `AuthFailure` or `InvalidClientTokenId` in an Opt-In Region
- **Symptom**: Commands targeting `ap-south-2` or `me-central-1` fail with `AuthFailure: AWS was not able to validate the provided access credentials` or `InvalidClientTokenId`.
- **Diagnosis**: Either the region is still `DISABLED` in AWS Account Management, or the caller is using a legacy global STS v1 token (`sts.amazonaws.com`) which opt-in regions reject.
- **Diagnostic Commands**:
```bash
aws account get-region-opt-status --region-name ap-south-2 --region us-east-1
aws configure get sts_regional_endpoints
```
- **Root Cause**: Global STS tokens (`sts.amazonaws.com`) are not valid in post-2019 opt-in regions, or regional activation has not finished.
- **Fix**: Enable the region via `aws account enable-region --region-name ap-south-2` and switch CLI/SDK to regional STS (`aws configure set sts_regional_endpoints regional`), then re-authenticate/assume role against `sts.ap-south-2.amazonaws.com` or `sts.us-east-1.amazonaws.com`.
- **Verification**: Re-run `aws ec2 describe-availability-zones --region ap-south-2`; receives `200 OK` zone list.

### Scenario 2: CloudFront Rejects ACM Certificate or WAF Web ACL
- **Symptom**: CloudFront console dropdown does not show a newly issued `Issued` ACM certificate, or CLI throws `InvalidViewerCertificate` / `WAFInvalidParameterException`.
- **Diagnosis**: The ACM certificate or WAFv2 Web ACL was created in a non-`us-east-1` region (e.g., `ap-south-1` or `us-west-2` alongside the origin).
- **Diagnostic Commands**:
```bash
aws acm list-certificates --region us-east-1
aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1
```
- **Root Cause**: CloudFront's global control plane requires TLS certificates and `CLOUDFRONT`-scoped WAF Web ACLs to exist strictly in `us-east-1`.
- **Fix**: Re-request the ACM certificate and create the WAF Web ACL with `--region us-east-1` (and `--scope CLOUDFRONT` for WAF).
- **Verification**: Attach ARN to CloudFront distribution; `aws cloudfront get-distribution` succeeds cleanly.

### Scenario 3: Cross-Account S3 CRR Shows `ReplicationStatus: FAILED`
- **Symptom**: Object uploads to `us-east-1` remain `FAILED` instead of replicating to the backup account in `us-west-2`.
- **Diagnosis**: Permissions mismatch across the IAM Replication Role, destination bucket policy, `AccessControlTranslation`, or KMS key policy.
- **Diagnostic Commands**:
```bash
aws s3api head-object --bucket "$SRC_BUCKET" --key sample.txt --region us-east-1
aws s3api get-bucket-versioning --bucket "$DST_BUCKET" --region us-west-2 --profile backup-acct
aws s3api get-bucket-policy --bucket "$DST_BUCKET" --region us-west-2 --profile backup-acct
```
- **Root Cause**: Destination bucket lacks `s3:ObjectOwnerOverrideToBucketOwner` in its bucket policy, destination bucket versioning is disabled, or source objects use SSE-KMS without `SourceSelectionCriteria.SseKmsEncryptedObjects` and cross-account KMS grants.
- **Fix**: Enable versioning on destination, add `s3:ObjectOwnerOverrideToBucketOwner` to both IAM Role and destination bucket policy, and configure destination KMS key permissions if encrypted with KMS.
- **Verification**: Upload a fresh file (`sample2.txt`) and confirm `ReplicationStatus` becomes `"COMPLETED"` within 1–2 minutes.

### Scenario 4: Competition Grader Reports Zero / Missing Resources
- **Symptom**: You built VPCs, S3 buckets, or RDS databases in Console, yet Cloud Raiser / Jury script reports resources missing.
- **Diagnosis**: Resources were accidentally deployed in the Console's default/previous region (e.g., `ap-south-1` or `us-east-2`) instead of `us-east-1`.
- **Diagnostic Commands**:
```bash
for r in us-east-1 us-east-2 us-west-2 ap-south-1; do
  echo "=== $r ==="
  aws ec2 describe-vpcs --region "$r" --query "Vpcs[*].VpcId" --output text
done
```
- **Root Cause**: Neglecting to verify the active Region before creating resources.
- **Fix**: Re-deploy in `us-east-1` and terminate/delete mistaken resources in other regions to protect Cost Ratio (`[CR]`).
- **Verification**: Run all grading checks explicitly with `--region us-east-1`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
- **Regions Themselves**: `$0.00` — enabling an opt-in region costs nothing until you create resources there.
- **Regional Price Variance**: `us-east-1` and `us-west-2` generally have the lowest compute/storage rates; regions such as `sa-east-1` (São Paulo) or `ap-northeast-1` (Tokyo) can cost 20–50% more.
- **Inter-Region Data Transfer Trap (`District M1 A10`)**:
  - Transferring data between `us-east-1` and `us-west-2` (via S3 CRR, VPC Peering, TGW Inter-Region Peering, or RDS Cross-Region Read Replicas) costs **`$0.02/GB`** outbound from source region (and up to `$0.09/GB` from Asia/South America regions).
  - Enabling **S3 Replication Time Control (RTC)** adds `$0.015/GB` on top of standard replication transfer fees.
  - **Cost Ratio (`[CR]`) Impact**: Orphaned resources left in another region (NAT Gateways at `$32.40/mo`, EIPs at `$3.60/mo`, idle EBS volumes) inflate account spend and penalize your WSC2024 Cost Ratio (`[CR] > 1.0`).

### Safe Dependency-Ordered Cleanup
```bash
# 1. Remove replication configuration on source bucket
aws s3api delete-bucket-replication --bucket "$SRC_BUCKET" --region us-east-1

# 2. Empty ALL object versions and delete markers from both versioned buckets
for b_info in "${SRC_BUCKET}:us-east-1:" "${DST_BUCKET}:us-west-2:--profile backup-acct"; do
  IFS=":" read -r b r p <<< "$b_info"
  VERS=$(aws s3api list-object-versions --bucket "$b" --region "$r" $p --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)
  [ "$(echo "$VERS" | jq '.Objects | length')" -gt 0 ] && aws s3api delete-objects --bucket "$b" --region "$r" $p --delete "$VERS"
  DELS=$(aws s3api list-object-versions --bucket "$b" --region "$r" $p --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}' --output json)
  [ "$(echo "$DELS" | jq '.Objects | length')" -gt 0 ] && aws s3api delete-objects --bucket "$b" --region "$r" $p --delete "$DELS"
done

# 3. Delete empty buckets and IAM Replication Role
aws s3api delete-bucket --bucket "$SRC_BUCKET" --region us-east-1
aws s3api delete-bucket --bucket "$DST_BUCKET" --region us-west-2 --profile backup-acct
aws iam delete-role-policy --role-name "S3-CRR-Backup-Role" --policy-name "S3-CRR-Permissions"
aws iam delete-role --role-name "S3-CRR-Backup-Role"
```

---

## 13. Competition Quick Notes

- **Golden `us-east-1` Rule**: Before creating *any* resource in IndiaSkills or WSC2024, run `aws configure set region us-east-1` and verify **N. Virginia (`us-east-1`)** in the Console top-right bar.
- **Global vs. Regional Cheat Reference**:
  - **Global / `us-east-1` Home**: IAM, STS, Route 53, CloudFront, CloudFront ACM Certs, CloudFront WAF, Organizations, Billing.
  - **Strictly Regional**: VPC, EC2, EBS, NAT GW, ALB/NLB, RDS/Aurora, DynamoDB, Lambda, ECS/EKS, S3 Bucket Location, KMS CMKs, Regional WAF (`REGIONAL`), Regional ACM.
- **State M1 `S1-24` & District M2 `B24` Exact Answer Pattern**: Cross-account + cross-region S3 CRR (`us-east-1` -> backup account in another region) requires **Versioning ON** on both buckets + **Ownership override (`Destination`)** + **Delete Marker Replication OFF** for resilience against both regional failure and source account compromise.
- **Rapid Multi-Region Audit One-Liner**:
```bash
aws resourcegroupstaggingapi get-resources --region us-east-1 --query "ResourceTagMappingList[*].ResourceARN" --output table
```
- **Competition Evaluation Checklist**:
  - [ ] Every provisioned resource exists in `us-east-1` (unless explicitly replicating to a DR region).
  - [ ] CLI/SDK uses regional STS endpoints (`sts_regional_endpoints = regional`).
  - [ ] CloudFront ACM certificates and `CLOUDFRONT` WAF ACLs reside in `us-east-1`.
  - [ ] S3 Cross-Region Replication uses versioning, encryption, and destination ownership override without disabling Block Public Access.
  - [ ] Zero orphaned resources exist in unintended regions (`us-east-2`, `ap-south-1`, etc.) to protect `[CR]`.

---

## 14. Official References

- [AWS Global Infrastructure — Regions and Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [Managing AWS Regions (Opt-In Regions) — AWS Account Management](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html)
- [AWS STS — Managing Regions and Endpoints](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_enable-regions.html)
- [Amazon S3 — Replicating Objects Across Regions and Accounts](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-walkthrough-2.html)
- [AWS CLI v2 Reference — `account` Commands](https://docs.aws.amazon.com/cli/latest/reference/account/index.html)
- [AWS Service Endpoints and Global Services](https://docs.aws.amazon.com/general/latest/gr/rande.html)
