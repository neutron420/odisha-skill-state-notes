# AWS Organizations

## 1. Introduction

**AWS Organizations** is a global AWS account-management and governance service that allows you to centrally consolidate multiple [AWS Accounts](./aws-accounts.md) into a hierarchical tree structure, enforce preventive permission guardrails via **Service Control Policies (SCPs)**, pool usage for **Consolidated Billing** discounts, and automatically enable organization-wide security and networking services such as **Organization CloudTrail** and **AWS Resource Access Manager (RAM)**.

### Purpose and Real-World Examples
- **Centralized Multi-Account Governance (`District M1 A26`)**: Instead of manually configuring IAM guardrails and billing alerts inside 50 separate accounts, an enterprise groups accounts into **Organizational Units (OUs)** (`Security`, `Infrastructure`, `Workloads/Prod`, `Workloads/Dev`) and attaches policies at the OU or Root level.
- **Consolidated Billing & Volume Pooling**: All member accounts roll up into one invoice paid by the **Management Account**. Combined S3 storage, Data Transfer volume tiers, Reserved Instances (RIs), and Savings Plans automatically share across accounts, maximizing discounts.
- **Tamper-Evident Org-Wide Auditing (`State M1 S1-22`, `District M2 B22`)**: One **Organization CloudTrail** configured in the Management Account (or Delegated Admin) automatically logs API activity across **every current and future member account** into a single hardened **Log Archive** S3 bucket with SHA-256 **Log File Integrity Validation**.
- **Seamless Cross-Account Resource Sharing via AWS RAM (`WSC2024 Day 3 Challenges 4, 5, 9`)**: Enabling Organizations integration in AWS RAM lets a central `Network` account share a **Transit Gateway (TGW)** or **VPC Subnets** directly with an entire OU or Organization without manual external-account invitations.

### Advantages and Disadvantages

| Feature / Mode | Advantages | Disadvantages / Trade-offs |
|---|---|---|
| **All Features Mode (Recommended)** | Enables SCPs, Tag Policies, Backup Policies, Trusted Service Access, Delegated Admins, and Consolidated Billing | Cannot downgrade back to Consolidated Billing Only once enabled; requires careful SCP testing so admins aren't accidentally locked out |
| **Consolidated Billing Only Mode** | Aggregates invoices and shares RI/SP volume discounts | Disables SCPs, Org CloudTrail trusted access, and RAM Org sharing — insufficient for enterprise security/compliance |

### When to Use vs. When NOT to Use
- **Use AWS Organizations** whenever managing 2 or more AWS accounts in production, staging, security logging (`State M1 S1-22`, `District M2 B22`), cross-account backup isolation (`State M1 S1-24`), or shared Transit Gateway hub-and-spoke networking (`WSC2024 Day 3`).
- **Do NOT attach SCPs assuming they grant permissions**—SCPs act solely as a *filter/ceiling* and **never apply to the Management Account**.

---

## 2. Architecture

### Hierarchy, Policy Evaluation, and Control Plane
1. **Structural Hierarchy**:
   - **Management Account**: The root account that created the Organization. It pays consolidated bills, manages OUs/SCPs, and is **permanently exempt from all SCPs**. Best practice: run **zero** application workloads inside the Management Account.
   - **Organization Root (`r-xxxx`)**: Top container holding all OUs and root-level accounts.
   - **Organizational Units (`ou-xxxx-xxxxxxxx`)**: Logical folders nested up to **5 levels deep** beneath the Root.
   - **Member Accounts**: Workload, Security, Log Archive, and Network accounts placed inside OUs.
2. **Service Control Policy (SCP) Evaluation Rules**:
   - **Filter, Not Grant**: An IAM action succeeds in a Member Account **only if**: (1) an IAM Identity/Resource policy explicitly allows it, **AND** (2) **every** SCP in the inheritance chain (Root -> Parent OU -> Child OU -> Account) explicitly allows it, **AND** (3) **no** SCP or IAM policy explicitly denies it!
   - **Default `FullAWSAccess` Policy**: AWS attaches `FullAWSAccess` (`"Effect": "Allow", "Action": "*", "Resource": "*"`) at every node by default. If you detach `FullAWSAccess` and attach only a narrow SCP, everything else becomes implicitly denied!
   - **Deny List vs. Allow List Strategy**: Most organizations keep `FullAWSAccess` attached and layer targeted **Deny SCPs** (e.g., Deny leaving Org, Deny disabling CloudTrail, Deny non-`us-east-1` regions, Deny Root User).
3. **Trusted Access & Delegated Administrator**:
   - AWS Organizations uses a global API endpoint strictly in **`us-east-1`** (`organizations.us-east-1.amazonaws.com`).
   - Enabling Trusted Access + **Delegated Administrator** allows a dedicated `Security Tooling` or `Network` member account to centrally manage CloudTrail, GuardDuty, AWS Config, or RAM shares without handing out Management Account credentials.

```mermaid
flowchart TD
    Mgmt["Management Account (Consolidated Billing Owner — Exempt from ALL SCPs)"] --> OrgRoot["Organization Root r-xxxx (SCP: FullAWSAccess + Deny Leave Org)"]

    OrgRoot --> SecOU["Security OU (SCP: Deny Disable CloudTrail & GuardDuty)"]
    OrgRoot --> NetOU["Infrastructure OU"]
    OrgRoot --> WorkOU["Workloads OU (SCP: Region Restriction us-east-1 Only)"]

    SecOU --> LogAcct["Log Archive Account (Centralized S3 Bucket for Org CloudTrail)"]
    SecOU --> SecAcct["Security Tooling Account (Delegated Admin: GuardDuty / Security Hub)"]
    NetOU --> NetAcct["Shared Network Account (Transit Gateway + AWS RAM Share)"]
    WorkOU --> ProdAcct["Prod Account (App VPCs Attached to Shared TGW)"]
    WorkOU --> DevAcct["Dev Account (Isolated Blast Radius)"]

    ProdAcct -.->|"Org Trail Auto-Streams Logs (Integrity Validated)"| LogAcct
    NetAcct -.->|"AWS RAM Org Share (Zero Invitations)"| ProdAcct
```

---

## 3. Prerequisites

- **Account & Role Context**:
  - Must operate from the **Management Account** (using an administrative IAM Role, NOT Root daily) to create OUs, attach SCPs, enable Trusted Access, or designate Delegated Administrators.
  - Delegated Administrator accounts can manage delegated Org CloudTrail/GuardDuty/RAM resources once registered.
  - *(Note: In single-account sandboxes like `LabRole` or `HengHaTeamRole`, AWS Organizations mutations are typically disabled—apply these architectures in Organization-enabled multi-account labs and State M1 diagramming scenarios).*
- **Mandatory Control Plane Region**: **`us-east-1`** (`N. Virginia`) — AWS Organizations API endpoints reside strictly in `us-east-1`.
- **Required IAM Permissions**:
  - Organizations & SCPs: `organizations:CreateOrganization`, `organizations:CreateOrganizationalUnit`, `organizations:EnablePolicyType`, `organizations:CreatePolicy`, `organizations:AttachPolicy`, `organizations:EnableAWSServiceAccess`, `organizations:RegisterDelegatedAdministrator`.
  - Org CloudTrail (`State M1 S1-22`): `cloudtrail:CreateTrail`, `cloudtrail:StartLogging`, `s3:PutBucketPolicy`.
  - Org RAM Sharing (`WSC2024 Day 3`): `ram:EnableSharingWithAwsOrganization`, `ram:CreateResourceShare`, `ec2:DescribeTransitGateways`.
- **Dependent AWS Resources**:
  - Centralized S3 Bucket (`Log Archive` account) with Bucket Policy authorizing `cloudtrail.amazonaws.com` on `AWSLogs/<ORG_ID>/*`.
  - Transit Gateway (`Network` account) for RAM sharing.
- **Local CLI Tools**: AWS CLI v2 (`--region us-east-1`), `jq`.

---

## 4. AWS Console: Complete Implementation

### Task A: Create Organization, OUs, and Attach Preventive SCP Guardrails
1. Sign in to your designated Management Account -> Ensure Region bar displays **`us-east-1`** -> Search **`AWS Organizations`**.
2. Click **Create an organization** (uses **All features** by default).
3. Click **AWS accounts** -> Check the **Root** node -> **Actions -> Organizational unit -> Create new**:
   - Create `Security`, `Infrastructure`, and `Workloads` OUs. Inside `Workloads`, create child OUs `Prod` and `Sandbox`.
4. Move member accounts into their target OUs (**Select account -> Actions -> Move**).
5. Enable Service Control Policies:
   - Left sidebar -> **Policies -> Service control policies -> Enable service control policies**.
6. Click **Create policy**:
   - **Policy name**: `Guardrail-Protect-CloudTrail-And-Root`
   - Paste JSON denying `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`, `cloudtrail:UpdateTrail`, `organizations:LeaveOrganization`, and `"StringLike": {"aws:PrincipalArn": "arn:aws:iam::*:root"}`.
   - Click **Create policy**, select the policy -> **Targets tab -> Attach** -> Select `Security` and `Workloads` OUs (leave `FullAWSAccess` attached!).

### Task B: Enable Organization CloudTrail With Log File Integrity Validation (`State M1 S1-22`, `District M2 B22`)
1. In Management Account Console (`us-east-1`), search **`CloudTrail`** -> Click **Create trail**.
2. **Trail name**: `org-tamper-evident-trail`.
3. Check **Enable for all accounts in my organization** (*Auto-enables Trusted Access for `cloudtrail.amazonaws.com`*).
4. **Storage location**: Select **Use existing S3 bucket** and enter your hardened centralized **Log Archive** bucket name (`central-org-cloudtrail-logs-<unique>`).
5. **Log file SSE-KMS encryption**: Recommended (**Enabled** with KMS CMK in `us-east-1`).
6. **Additional settings**: Check **Log file validation -> Enabled** (*Mandatory* for `State M1 S1-22` & `District M2 B22` tamper-evidence!).
7. **CloudWatch Logs**: Enable CloudWatch Logs delivery so real-time alarms trigger if any account disables logging or signs in as Root. Click **Next -> Choose Management events (Read + Write) -> Create trail**.

### Task C: Share Transit Gateway Across the Organization via AWS RAM (`WSC2024 Day 3`)
1. Search **`Resource Access Manager (RAM)`** in Management Account -> **Settings** -> Check **Enable sharing with AWS Organizations** -> **Save settings**.
2. Switch to your `Network` account (`us-east-1`) -> **`RAM -> Create resource share`**:
   - **Name**: `org-core-tgw-share`
   - **Select resource type**: **Transit Gateways** -> Select your TGW (`tgw-...`).
   - **Principals**: Choose **Allow sharing only within your organization** -> Add your `Workloads` OU (or entire Organization ARN). Click **Create resource share**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Create Organization, OUs, and Enable SCPs (`--region us-east-1`)
```bash
aws configure set region us-east-1

# 1. Create Organization with ALL features (required for SCPs and Trusted Access)
ORG_ID=$(aws organizations create-organization \
  --feature-set ALL \
  --region us-east-1 \
  --query "Organization.Id" \
  --output text)

# 2. Retrieve Root ID (r-xxxx)
ROOT_ID=$(aws organizations list-roots \
  --region us-east-1 \
  --query "Roots[0].Id" \
  --output text)
echo "ORG_ID=$ORG_ID | ROOT_ID=$ROOT_ID"

# 3. Create Organizational Units (Security, Infrastructure, Workloads)
SEC_OU_ID=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" --name "Security" --region us-east-1 --query "OrganizationalUnit.Id" --output text)
NET_OU_ID=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" --name "Infrastructure" --region us-east-1 --query "OrganizationalUnit.Id" --output text)
WORK_OU_ID=$(aws organizations create-organizational-unit --parent-id "$ROOT_ID" --name "Workloads" --region us-east-1 --query "OrganizationalUnit.Id" --output text)

# 4. Enable Service Control Policies at Organization Root
aws organizations enable-policy-type \
  --root-id "$ROOT_ID" \
  --policy-type SERVICE_CONTROL_POLICY \
  --region us-east-1
```
- **Capture**: `<ORG_ID>`, `<ROOT_ID>`, `<SEC_OU_ID>`, `<NET_OU_ID>`, `<WORK_OU_ID>`.

### 5.2 Create and Attach SCPs (Region Restriction + Anti-Tamper Guardrail)
```bash
cat <<'EOF' > scp-competition-guardrail.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectAuditAndOrgIntegrity",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail",
        "organizations:LeaveOrganization"
      ],
      "Resource": "*"
    },
    {
      "Sid": "EnforceUsEast1AndDrWest2WithGlobalExemptions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "sts:*",
        "organizations:*",
        "account:*",
        "route53:*",
        "cloudfront:*",
        "globalaccelerator:*",
        "waf:*",
        "wafv2:*",
        "support:*",
        "budgets:*",
        "ce:*",
        "aws-portal:*",
        "health:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
EOF

SCP_ID=$(aws organizations create-policy \
  --name "Guardrail-Region-And-Audit-Lock" \
  --description "Lock regional workloads to us-east-1/us-west-2 and protect CloudTrail" \
  --type SERVICE_CONTROL_POLICY \
  --content file://scp-competition-guardrail.json \
  --region us-east-1 \
  --query "Policy.PolicySummary.Id" \
  --output text)

# Attach SCP to Workloads OU (FullAWSAccess remains attached)
aws organizations attach-policy --policy-id "$SCP_ID" --target-id "$WORK_OU_ID" --region us-east-1
```
- **Critical Detail**: Notice `NotAction` exempts IAM, STS, Organizations, Route 53, CloudFront, and Billing—without that exemption, blocking regions outside `us-east-1` could break global operations if a caller hits another regional endpoint!

### 5.3 Deploy Organization CloudTrail With Integrity Validation (`State M1 S1-22`, `District M2 B22`)
```bash
MGMT_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text --region us-east-1)
LOG_BUCKET="org-cloudtrail-archive-${MGMT_ACCOUNT_ID}-us-east-1"
TRAIL_NAME="org-tamper-evident-trail"

# 1. Enable Trusted Access for CloudTrail in AWS Organizations
aws organizations enable-aws-service-access --service-principal cloudtrail.amazonaws.com --region us-east-1

# 2. Prepare centralized Log Archive S3 Bucket (ideally in isolated Log Archive account)
aws s3api create-bucket --bucket "$LOG_BUCKET" --region us-east-1
aws s3api put-public-access-block --bucket "$LOG_BUCKET" --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" --region us-east-1
aws s3api put-bucket-encryption --bucket "$LOG_BUCKET" --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}' --region us-east-1

# 3. Apply Organization CloudTrail Bucket Policy (Requires BOTH Account and OrgID paths!)
cat <<EOF > org-trail-bucket-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AWSCloudTrailAclCheck",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::${LOG_BUCKET}",
      "Condition": {
        "StringEquals": { "AWS:SourceArn": "arn:aws:cloudtrail:us-east-1:${MGMT_ACCOUNT_ID}:trail/${TRAIL_NAME}" }
      }
    },
    {
      "Sid": "AWSCloudTrailWriteMgmtAndOrg",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": [
        "arn:aws:s3:::${LOG_BUCKET}/AWSLogs/${MGMT_ACCOUNT_ID}/*",
        "arn:aws:s3:::${LOG_BUCKET}/AWSLogs/${ORG_ID}/*"
      ],
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "AWS:SourceArn": "arn:aws:cloudtrail:us-east-1:${MGMT_ACCOUNT_ID}:trail/${TRAIL_NAME}"
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-policy --bucket "$LOG_BUCKET" --policy file://org-trail-bucket-policy.json --region us-east-1

# 4. Create Multi-Region Organization Trail with Log File Integrity Validation
TRAIL_ARN=$(aws cloudtrail create-trail \
  --name "$TRAIL_NAME" \
  --s3-bucket-name "$LOG_BUCKET" \
  --is-multi-region-trail \
  --is-organization-trail \
  --enable-log-file-validation \
  --include-global-service-events \
  --region us-east-1 \
  --query "TrailARN" \
  --output text)

aws cloudtrail start-logging --name "$TRAIL_NAME" --region us-east-1
echo "TRAIL_ARN=$TRAIL_ARN"
```
- **Capture**: `<TRAIL_ARN>`.

### 5.4 Enable AWS RAM Org Sharing & Share a Transit Gateway
```bash
# 1. Enable RAM sharing across AWS Organizations (run from Management Account)
aws organizations enable-aws-service-access --service-principal ram.amazonaws.com --region us-east-1
aws ram enable-sharing-with-aws-organization --region us-east-1

# 2. Share Transit Gateway with Workloads OU (run in Network/Owner Account)
TGW_ARN="arn:aws:ec2:us-east-1:<NETWORK_ACCOUNT_ID>:transit-gateway/<TGW_ID>"
WORK_OU_ARN=$(aws organizations describe-organizational-unit --organizational-unit-id "$WORK_OU_ID" --region us-east-1 --query "OrganizationalUnit.Arn" --output text)

SHARE_ARN=$(aws ram create-resource-share \
  --name "org-core-tgw-share" \
  --resource-arns "$TGW_ARN" \
  --principals "$WORK_OU_ARN" \
  --no-allow-external-principals \
  --region us-east-1 \
  --query "resourceShare.resourceShareArn" \
  --output text)
echo "SHARE_ARN=$SHARE_ARN"
```
- **Parameters**: `--no-allow-external-principals` locks sharing strictly inside your AWS Organization; passing `$WORK_OU_ARN` automatically grants TGW attachment rights to every account inside `Workloads`.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

AWS Organizations is a continuous global control-plane service (`us-east-1`), while its sub-resources maintain explicit administrative states:

```text
[Organization Feature Mode]
CONSOLIDATED_BILLING ──(EnableAllFeatures + Handshake)──▶ ALL (Irreversible Upgrade)

[Policy Types at Root]
DISABLED ──(enable-policy-type)──▶ ENABLED ──(disable-policy-type)──▶ DISABLED

[Org CloudTrail Lifecycle]
Created ──(start-logging)──▶ IsLogging: true ──(stop-logging)──▶ IsLogging: false ──(delete-trail)──▶ Deleted
```

| Construct | Operational States / Transitions | Notes |
|---|---|---|
| **Organization** | `CONSOLIDATED_BILLING` -> `ALL`; `DeleteOrganization` | `DeleteOrganization` succeeds **only** after all member accounts are removed/closed |
| **Member Account Creation** | `IN_PROGRESS` -> `SUCCEEDED` / `FAILED`; `CloseAccount` -> `PENDING_CLOSURE` (90d) -> `CLOSED` | New org-created accounts auto-provision a default `OrganizationAccountAccessRole` |
| **SCP / Tag Policy** | Created -> Attached (`attach-policy`) -> Detached (`detach-policy`) -> Deleted (`delete-policy`) | AWS limits custom SCPs to 5 per target (Root/OU/Account) and max 5,120 bytes per SCP |
| **Trusted Access** | `enable-aws-service-access` <-> `disable-aws-service-access` | Must remain enabled while Org CloudTrail, GuardDuty Org Admin, or RAM Org Sharing operates |

---

## 7. Service-to-Service Integration

### Integration 1: AWS Organizations + CloudTrail + Centralized S3 Log Archive (`State M1 S1-22`, `District M2 B22`)
- **Source / Destination**: All Organization Member Accounts -> Organization CloudTrail (`us-east-1`) -> Centralized S3 Bucket (`Log Archive` account).
- **Purpose**: Provide tamper-evident, organization-wide forensic audit logs across all regions using SHA-256 digest files (`EnableLogFileValidation`).
- **Security**: SCP protects the trail against `StopLogging`/`DeleteTrail`; S3 bucket enables BPA, Versioning, SSE-KMS/SSE-S3, and optional Object Lock (`Compliance` mode).
- **Testing**: Run `aws cloudtrail validate-logs --trail-arn "$TRAIL_ARN" --start-time "$(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ)" --region us-east-1` (on Linux/WSL) or pass an ISO UTC timestamp.

### Integration 2: AWS Organizations + AWS RAM + Transit Gateway (`WSC2024 Day 3 Challenges 4, 5, 9`)
- **Source / Destination**: Shared `Network` Account Transit Gateway -> AWS RAM (`ram.amazonaws.com`) -> `Workloads` OU Spoke Accounts.
- **Purpose**: Build scalable hub-and-spoke multi-VPC/multi-account routing and centralized egress inspection (`Challenge 9`) without manually duplicating Transit Gateways or accepting individual RAM invitations.
- **Network Connectivity**: Once shared via RAM, Spoke accounts immediately see `<TGW_ID>` in their VPC Console (`Transit gateways`) and create VPC Attachments inside their local VPC subnets.

### Integration 3: AWS Organizations + AWS Billing / Cost Explorer + Tag Policies
- **Source / Destination**: Member Account Usage -> Consolidated Billing Engine -> Management Account Invoice & AWS Budgets.
- **Purpose**: Aggregate volume discounts (S3, Data Transfer), share Reserved Instances & Savings Plans across accounts, and standardize cost-allocation tags (`env`, `owner`) via Organizations Tag Policies (`District M1 A21`, `A26`).

```mermaid
flowchart LR
    Org["AWS Organizations (us-east-1 Control Plane)"] -->|"Trusted Access: cloudtrail.amazonaws.com"| OrgCT["Organization Multi-Region CloudTrail (Log File Validation ON)"]
    OrgCT -->|"Encrypted Audit + SHA-256 Digests"| LogS3["Log Archive Account S3 Bucket (BPA ON + Object Lock)"]
    Org -->|"Trusted Access: ram.amazonaws.com"| RAM["AWS Resource Access Manager (No External Principals)"]
    TGW["Shared Network Account Transit Gateway"] -->|"Shared to Workloads OU"| RAM
    RAM -->|"VPC Attachments"| SpokeVPCs["Prod & Dev Account VPCs"]
    Org -->|"Consolidated Billing Rollup"| Billing["Shared RI/SP Discounts & Cost Explorer"]
```

---

## 8. Security and Encryption

- **Preventive Guardrails via SCPs**: Lock down high-risk organizational actions: prevent leaving the Org, prevent deleting CloudTrail/GuardDuty/Config, prevent disabling S3 account-level Block Public Access (`s3:PutAccountPublicAccessBlock`), block Root User actions in member accounts, and restrict allowed AWS Regions (`aws:RequestedRegion`).
- **Condition Key `aws:PrincipalOrgID`**: Simplify cross-account resource policies (S3 buckets, KMS keys, ECR repositories, SQS queues, VPC Endpoint policies) by granting access to `"StringEquals": {"aws:PrincipalOrgID": "<ORG_ID>"}` rather than hardcoding 50 individual account IDs!
- **Tamper-Evident Log Integrity (`State M1 S1-22`, `District M2 B22`)**: Enabling `--enable-log-file-validation` causes CloudTrail to deliver hourly **SHA-256 signed Digest files** alongside `.json.gz` logs. Each digest signs the previous digest and hashes every log file delivered in that hour—any modification, deletion, or insertion is mathematically detected by `aws cloudtrail validate-logs`.
- **Encryption at Rest & In Transit**: Encrypt Organization CloudTrail logs in S3 with a dedicated Customer Managed KMS Key (`--kms-key-id`) whose key policy restricts `kms:Decrypt` strictly to Security/Forensic roles and `kms:GenerateDataKey*` to `cloudtrail.amazonaws.com` scoped by `aws:SourceArn`. All Organizations/CloudTrail/RAM API calls require TLS 1.2+.

### Security Checklist
- **`[Mandatory]`** Enable AWS Organizations in **All Features** mode and leave `FullAWSAccess` attached alongside scoped **Deny SCPs** (never leave member accounts ungoverned).
- **`[Mandatory]`** Enable a multi-region **Organization CloudTrail** with **Log File Integrity Validation (`EnableLogFileValidation`)** writing to a separate centralized Log Archive account (`State M1 S1-22`, `District M2 B22`).
- **`[Mandatory]`** Protect the Organization Trail, GuardDuty, S3 Block Public Access, and Root User via an attached OU/Root **SCP**.
- **`[Recommended]`** Delegate security and networking administration (`GuardDuty`, `Config`, `CloudTrail`, `RAM`) to dedicated **Delegated Administrator** accounts so engineers never sign into the Management Account for daily work.
- **`[Recommended]`** Configure `--no-allow-external-principals` on AWS RAM Organization shares (`WSC2024 Day 3` TGW sharing) and use `aws:PrincipalOrgID` in internal shared S3/ECR policies.
- **`[Optional]`** Enable S3 Object Lock (`Governance` or `Compliance`) on the centralized CloudTrail Log Archive bucket for strict WORM immutability.
- **`[Competition-Specific]`** Remember `State M1 S1-22` & `District M2 B22` exact requirements: **Org trail + Log file validation + Central Log Archive bucket + Monitor integrity check failures**. Never place workloads inside the Management Account.

---

## 9. Monitoring

- **CloudTrail Integrity Validation Monitoring (`State M1 S1-22`, `District M2 B22`)**: Schedule an EventBridge + CodeBuild/Lambda/SSM Automation job running `aws cloudtrail validate-logs` hourly/daily and pushing a custom CloudWatch metric / SNS alert if any digest or log file returns `INVALID` or `DELETED`.
- **Organization Governance CloudTrail Alarms**: Monitor the Management Account CloudTrail stream for high-severity org changes:
  - `AttachPolicy`, `DetachPolicy`, `UpdatePolicy`
  - `DisablePolicyType`, `DisableAWSServiceAccess`
  - `CreateAccount`, `InviteAccountToOrganization`, `RemoveAccountFromOrganization`, `CloseAccount`
  - `StopLogging`, `DeleteTrail` (should be blocked by SCP, alarm immediately if attempted!)
- **Consolidated Billing & Anomaly Detection**: Enable **AWS Cost Anomaly Detection** and **AWS Budgets** in the Management Account with per-OU / per-account cost thresholds sending SNS alerts (`District M1 A21`, `A26`).

---

## 10. Verification

1. **Console Checks**:
   - **AWS Organizations -> Policies -> Service control policies**: Status = **Enabled**; target OUs show `FullAWSAccess` + custom guardrail SCP attached.
   - **CloudTrail -> Trails -> `org-tamper-evident-trail`**: **Organization trail** = **Yes**, **Multi-region trail** = **Yes**, **Log file validation** = **Enabled**, **Logging** = **Logging**.
   - **RAM -> Shared by me -> Resource shares**: Transit Gateway share status = **Active**, `Allow external accounts` = **No**.
2. **CLI Verification Commands**:
```bash
# 1. Verify Organization mode & Root/OUs
aws organizations describe-organization --region us-east-1
aws organizations list-organizational-units-for-parent --parent-id "$ROOT_ID" --region us-east-1 --output table

# 2. Verify effective SCPs attached to Workloads OU
aws organizations list-policies-for-target --target-id "$WORK_OU_ID" --filter SERVICE_CONTROL_POLICY --region us-east-1 --output table

# 3. Verify Organization CloudTrail logging & run cryptographic Integrity Validation
aws cloudtrail get-trail-status --name "$TRAIL_NAME" --region us-east-1 --query "{IsLogging:IsLogging,LatestDeliveryTime:LatestDeliveryTime,LatestDigestTime:LatestDigestDeliveryTime}"
aws cloudtrail validate-logs --trail-arn "$TRAIL_ARN" --start-time "2026-01-01T00:00:00Z" --region us-east-1

# 4. Verify AWS RAM sharing with Organization
aws ram get-resource-shares --resource-owner SELF --region us-east-1 --query "resourceShares[*].{Name:name,Status:status,External:allowExternalPrincipals}" --output table
```
- **Expected Output**: `FeatureSet: "ALL"`, `IsLogging: true`, `validate-logs` reports `Results requested ... valid` with **0 invalid/deleted files**, and RAM share displays `Status: "ACTIVE"`, `External: false`.
- **Failure Indicators**: `FeatureSet: "CONSOLIDATED_BILLING"`, `IsLogging: false`, `validate-logs` flagging missing/modified hash digests, or `AccessDenied` caused by missing `FullAWSAccess` on an OU.

---

## 11. Troubleshooting

### Scenario 1: Member Account Admin Gets `AccessDenied` Despite `AdministratorAccess`
- **Symptom**: An IAM role with `AdministratorAccess` in a member account receives `AccessDenied` when calling `ec2:RunInstances` or `s3:CreateBucket`.
- **Diagnosis**: An SCP in the OU/Root inheritance chain either lacks `FullAWSAccess` (implicit deny) or contains an explicit `Deny` matching the region/service.
- **Diagnostic Commands**:
```bash
# Run from Management Account to inspect ALL SCPs on the account and its parent OUs
aws organizations list-parents --child-id "<MEMBER_ACCOUNT_ID>" --region us-east-1
aws organizations list-policies-for-target --target-id "<MEMBER_ACCOUNT_ID>" --filter SERVICE_CONTROL_POLICY --region us-east-1
aws organizations list-policies-for-target --target-id "<PARENT_OU_ID>" --filter SERVICE_CONTROL_POLICY --region us-east-1
```
- **Root Cause**: Someone detached `FullAWSAccess` when attaching an allow-list SCP, or the region-restriction SCP was applied without `us-east-1` / `NotAction` global exemptions.
- **Fix**: Re-attach `FullAWSAccess` (`p-FullAWSAccess`) at every level and ensure Deny SCPs include proper `NotAction` / region exemptions.
- **Verification**: Member account Admin calls `ec2:DescribeInstances` cleanly.

### Scenario 2: Management Account Still Executes Actions Blocked by an SCP
- **Symptom**: A region-lock or root-denial SCP attached at the Organization Root fails to block actions performed inside the Management Account.
- **Diagnosis**: Expected AWS Organizations architectural rule: **SCPs never restrict the Management Account**!
- **Diagnostic Commands**:
```bash
aws organizations describe-organization --region us-east-1 --query "Organization.MasterAccountId"
aws sts get-caller-identity --query Account --output text
```
- **Root Cause**: Testing or deploying workloads inside the Management Account expecting SCPs to enforce guardrails there.
- **Fix**: Move all application workloads into **Member Accounts** inside governed OUs; use IAM permissions directly for the tiny set of Management Account administrators.
- **Verification**: Same restricted action executed inside a Member Account fails cleanly with `explicit deny in a service control policy`.

### Scenario 3: `create-trail --is-organization-trail` Fails With `InsufficientS3BucketPolicyException`
- **Symptom**: Creating an Org CloudTrail throws `InsufficientS3BucketPolicyException: Incorrect S3 bucket policy is detected for bucket`.
- **Diagnosis**: S3 Bucket Policy authorizes only the Management Account's prefix (`AWSLogs/<MGMT_ACCOUNT_ID>/*`) and omits the Organization prefix (`AWSLogs/<ORG_ID>/*`), or omits `s3:x-amz-acl: bucket-owner-full-control`.
- **Diagnostic Commands**:
```bash
aws s3api get-bucket-policy --bucket "$LOG_BUCKET" --region us-east-1
```
- **Root Cause**: Organization trails deliver member account logs under `AWSLogs/<ORG_ID>/<MEMBER_ACCOUNT_ID>/CloudTrail/...`.
- **Fix**: Add `"arn:aws:s3:::<LOG_BUCKET>/AWSLogs/<ORG_ID>/*"` to the bucket policy's `s3:PutObject` `Resource` array with `s3:x-amz-acl: bucket-owner-full-control`.
- **Verification**: `aws cloudtrail create-trail --is-organization-trail ...` succeeds and `LatestDeliveryTime` populates.

### Scenario 4: Region-Restriction SCP Breaks IAM, Route 53, or CloudFront
- **Symptom**: After attaching a `StringNotEquals aws:RequestedRegion` Deny SCP, developers in member accounts cannot manage IAM roles, Route 53 records, or CloudFront distributions.
- **Diagnosis**: Global services execute against `us-east-1` (`aws:RequestedRegion == "us-east-1"`), or if `us-east-1` was omitted/blocked, global APIs fail immediately.
- **Diagnostic Commands**:
```bash
aws organizations describe-policy --policy-id "$SCP_ID" --region us-east-1 --query "Policy.Content" --output text
```
- **Root Cause**: Region-restriction SCP used `"Action": "*"` instead of `"NotAction": ["iam:*", "sts:*", "route53:*", "cloudfront:*", ...]` or failed to include `"us-east-1"`.
- **Fix**: Update the SCP using `NotAction` for global services and include `"us-east-1"` in `aws:RequestedRegion`.
- **Verification**: IAM and Route 53 calls succeed while `ap-southeast-3` / `eu-west-2` compute deployments remain blocked.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Benefits
- **AWS Organizations & SCPs & AWS RAM**: **$0.00** (completely free governance plane!).
- **Consolidated Billing Cost Savings**: Pooling usage across accounts lowers effective per-GB S3 and data-transfer unit pricing and shares Reserved Instances / Savings Plans across member accounts automatically.
- **Organization CloudTrail Cost Trap**: The **first copy of management events** (Read/Write) across an Org Trail is **free**; creating a *second* management-event trail (`$2.00 per 100,000 events`) or enabling **S3/Lambda Data Events** (`$0.10 per 100,000 events`) incurs high volume charges.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Delete RAM Resource Shares (run in Network/Owner Account)
aws ram delete-resource-share --resource-share-arn "$SHARE_ARN" --region us-east-1

# 2. Stop and Delete Organization CloudTrail (run in Management Account)
aws cloudtrail stop-logging --name "$TRAIL_NAME" --region us-east-1
aws cloudtrail delete-trail --name "$TRAIL_NAME" --region us-east-1

# 3. Detach and Delete custom SCPs, then disable SCP policy type
aws organizations detach-policy --policy-id "$SCP_ID" --target-id "$WORK_OU_ID" --region us-east-1
aws organizations delete-policy --policy-id "$SCP_ID" --region us-east-1
aws organizations disable-policy-type --root-id "$ROOT_ID" --policy-type SERVICE_CONTROL_POLICY --region us-east-1

# 4. Delete empty OUs (only after moving/removing any member accounts)
for ou in "$SEC_OU_ID" "$NET_OU_ID" "$WORK_OU_ID"; do
  aws organizations delete-organizational-unit --organizational-unit-id "$ou" --region us-east-1
done

# 5. Disable Trusted Access and Delete empty Organization (only when zero member accounts remain)
aws organizations disable-aws-service-access --service-principal cloudtrail.amazonaws.com --region us-east-1
aws organizations disable-aws-service-access --service-principal ram.amazonaws.com --region us-east-1
aws organizations delete-organization --region us-east-1
```

---

## 13. Competition Quick Notes

- **`State M1 S1-22` & `District M2 B22` Exact Solution**:
  - Enable **Organization CloudTrail** (`--is-organization-trail --is-multi-region-trail`) + **Log File Integrity Validation (`--enable-log-file-validation`)** + Centralized **Log Archive** S3 bucket + Monitor integrity check results (`aws cloudtrail validate-logs`).
- **`District M1 A26` Exact Solution**: Multi-account strategy isolates blast radius across teams/environments, separates budgets, and applies tailored SCP guardrails.
- **AWS RAM + Transit Gateway (`WSC2024 Day 3 Challenges 4, 5, 9`)**: Enable RAM Org sharing so a hub Transit Gateway shares smoothly to spoke accounts/OUs without external principals.
- **Top 3 Exam Traps**:
  1. **SCPs NEVER grant permissions** (only restrict maximum available permissions) and **NEVER apply to the Management Account**.
  2. **Organizations API lives exclusively in `us-east-1`**.
  3. **Region-blocking SCPs MUST use `NotAction` exemptions** for IAM/STS/Route53/CloudFront/Billing.
- **Rapid Audit One-Liner**:
```bash
aws organizations describe-organization --region us-east-1 && aws cloudtrail describe-trails --region us-east-1 --query "trailList[*].{Name:Name,Org:IsOrganizationTrail,Validation:LogFileValidationEnabled,MultiRegion:IsMultiRegionTrail}" --output table
```
- **Competition Evaluation Checklist**:
  - [ ] Architecture separates `Management`, `Security / Log Archive`, `Network`, and `Workload` accounts (`A26`).
  - [ ] SCPs use Deny guardrails while preserving `FullAWSAccess` and global service exemptions.
  - [ ] Organization CloudTrail is multi-region with **Log File Integrity Validation** enabled (`S1-22`, `B22`).
  - [ ] AWS RAM Organization sharing enabled (`--no-allow-external-principals`) for Transit Gateway / Subnets.
  - [ ] Consolidated Billing & Cost Anomaly alerts configured at the Management Account.

---

## 14. Official References

- [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [Service Control Policies (SCPs) Evaluation & Examples](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Creating an Organization Trail — AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
- [Validating CloudTrail Log File Integrity](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-enabling.html)
- [Sharing AWS Resources Within AWS Organizations — AWS RAM](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html)
- [AWS CLI v2 Reference — `organizations` Commands](https://docs.aws.amazon.com/cli/latest/reference/organizations/index.html)
