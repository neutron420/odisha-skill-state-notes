# AWS Accounts

## 1. Introduction

An **AWS Account** is the top-level security, identity, API quota, billing, and resource-isolation container in Amazon Web Services. Every resource you create—VPCs, EC2 instances, S3 buckets, KMS keys, and RDS databases—belongs to exactly one 12-digit AWS Account ID.

### Purpose and Real-World Examples
- **Hard Blast Radius Isolation (`District M1 A26`)**: Unlike folders or VPCs, an AWS Account provides a hard isolation boundary across IAM principals, service limits/quotas, API throttling, and billing. Separating `Development`, `Staging`, `Production`, `Shared-Services`, and `Log-Archive` workloads into distinct AWS accounts prevents a compromised dev key or runaway script from touching production data or deleting centralized audit trails.
- **Root User vs. IAM Principals vs. STS Temporary Credentials**:
  - **Account Root User**: The single credential created from the account email/password with unrestricted authority over the entire account (including closing the account, changing support plans, and modifying billing settings). **Must never be used for daily operations or automation**.
  - **IAM Users**: Long-term static credentials inside an account; discouraged for human logins or EC2/app workloads because static keys leak easily.
  - **IAM Federation + AWS STS Temporary Credentials (`District M1 A20`)**: Short-lived dynamic credentials (`AccessKeyId`, `SecretAccessKey`, `SessionToken`) minted via `sts:AssumeRole`, `AssumeRoleWithSAML`, or EC2/ECS/Lambda execution roles—automatically rotated and bounded by session expiration (`15 min` to `12 hours`).

### Competition & Production Use Cases
- **IndiaSkills 2025 (`LabRole`)**: In **State Level Module 2**, competitors sign into a scoped sandbox account governed by **`LabRole`** with an explicit rule: *"No IAM changes beyond provided `LabRole`."* You must inspect `LabRole`'s existing boundaries and pass `LabRole` to services rather than creating new IAM users/roles.
- **WorldSkills 2024 TP53 (`HengHaTeamRole` & `game-*` Roles)**: Competitors operate via temporary STS credentials assumed under **`HengHaTeamRole`**, alongside preconfigured service roles (`game-ec2-profile`, `game-ec2-role`, `game-lambda-role`, `game-ecs-role`, `game-ecs-execution-role`, `game-scheduler-role`, `game-codedeploy-role`, `game-codepipeline-role`).
- **`District M1 A26` (Multi-Account Strategy)**: Separating teams and environments into multiple AWS accounts limits incident blast radius, simplifies budget tracking, and allows tailored Service Control Policies (SCPs).

### Advantages and Disadvantages

| Account Strategy | Advantages | Disadvantages / Trade-offs |
|---|---|---|
| **Multi-Account Architecture** | Hard blast radius isolation; isolated API quotas; clean cost chargeback; immutable cross-account audit/backup protection | Cross-account networking requires VPC Peering, Transit Gateway, or AWS RAM; requires IAM Role switching / IAM Identity Center |
| **Single-Account Architecture** | Simple initial networking inside one VPC; zero cross-account role assumptions | Shared API rate limits; misconfigured wildcard (`*`) IAM policy can destroy production and backups simultaneously |

### When to Use Single vs. Multi-Account
- **Use Multi-Account** for: Every production organization (`Dev` / `Prod` / `Security` / `Log Archive` / `Backup` accounts — `State M1 S1-22`, `S1-24`, `District M1 A26`, `District M2 B22`, `B24`).
- **Use Single-Account (Scoped via STS Roles)** when: Operating inside a pre-provisioned competition sandbox (`LabRole`, `HengHaTeamRole`) where account creation is controlled by event organizers.

---

## 2. Architecture

### Identity, Account Boundary, and STS Session Architecture
1. **Account Root Boundary**: Every AWS API request passes through authentication (`SigV4`) and authorization against the target Account ID. By default, no external AWS account can access your resources without an explicit cross-account Trust Policy (`sts:AssumeRole`) or Resource-Based Policy (S3 Bucket Policy, KMS Key Policy).
2. **Root User Hardening**:
   - Protected by **MFA** (ideally FIDO2 hardware key or virtual authenticator).
   - **Zero Root Access Keys** present (`AccountAccessKeysPresent: 0`).
   - Optionally blocked in member accounts via an AWS Organizations SCP denying `aws:PrincipalArn` ending in `:root`.
3. **AWS STS & Execution Roles (`LabRole` / `HengHaTeamRole`)**:
   - **Human / Competition Console & CLI Access**: Corporate IdP (IAM Identity Center / SAML) or lab portal issues short-lived STS credentials via `AssumeRole` (`arn:aws:sts::<ACCOUNT_ID>:assumed-role/HengHaTeamRole/<session>`).
   - **Workload Compute Access**: EC2 fetches temporary credentials from **IMDSv2** (`http://169.254.169.254/latest/meta-data/iam/security-credentials/<INSTANCE_PROFILE>`) using a session `PUT` token; Lambda and ECS receive temporary credentials directly into environment/container credential endpoints—zero long-term keys on disk!
4. **AWS Account Management Service (`account.amazonaws.com`)**: Manages account metadata independently from IAM—including Primary Contact, **Alternate Contacts** (`BILLING`, `OPERATIONS`, `SECURITY`), and **Opt-In Regions** (`aws-regions.md`).

```mermaid
flowchart TD
    Human["Admin / Competition User"] -->|"SSO Federation or Portal"| STS["AWS STS (AssumeRole Short-Lived Session)"]
    Root["Account Root User (MFA Only, Zero Access Keys)"] -.->|"Emergency Break-Glass Only"| AccountBoundary

    subgraph AccountBoundary["AWS Account 12-Digit Boundary (e.g. Prod / Competition Sandbox)"]
        STS -->|"Assumed Role Session (LabRole or HengHaTeamRole)"| IAMAuth["IAM Policy + Session Policy Evaluation"]
        EC2["EC2 Instance (IMDSv2 Hop Limit 1)"] -->|"Instance Profile (game-ec2-profile)"| IAMAuth
        Lambda["Lambda / ECS Task"] -->|"Execution Role (game-lambda-role / game-ecs-role)"| IAMAuth
        IAMAuth -->|"Scoped Least Privilege"| Resources["VPC, S3, DynamoDB, RDS, KMS"]
    end

    AccountBoundary -->|"Cross-Account AssumeRole / CRR / Org Trail"| BackupSec["Isolated Security & Log Archive Accounts (Blast Radius Control)"]
```

---

## 3. Prerequisites

- **AWS Account & Role Context**:
  - In **IndiaSkills State Module 2**, operate strictly within **`LabRole`**—do NOT attempt `iam:CreateRole`, `iam:CreateUser`, or `iam:PutRolePolicy` (`AccessDenied`).
  - In **WorldSkills 2024 TP53**, verify **`HengHaTeamRole`** and pre-created `game-*` roles first before deploying compute services.
- **Default Region**: **`us-east-1`** (`N. Virginia`) for competition consistency and AWS Account Management / IAM global control plane.
- **Required IAM Permissions**:
  - Identity & Role Inspection: `sts:GetCallerIdentity`, `iam:GetAccountSummary`, `iam:GetRole`, `iam:ListRoles`, `iam:ListAttachedRolePolicies`, `iam:GetRolePolicy`, `iam:SimulatePrincipalPolicy`.
  - Root Hardening & Account Contacts: `iam:EnableMFADevice`, `iam:DeleteAccessKey`, `account:GetContactInformation`, `account:PutAlternateContact`, `iam:UpdateAccountPasswordPolicy`.
  - STS Role Assumption: `sts:AssumeRole`, `ec2:ModifyInstanceMetadataOptions`.
- **Dependent Resources**: MFA device (for Root hardening in self-owned accounts); Target IAM Role with Trust Policy (for `sts:AssumeRole`).
- **Local CLI Tools**: AWS CLI v2, `jq`.

---

## 4. AWS Console: Complete Implementation

### Task A: Harden the Root User & Account Settings (Self-Owned / Sandbox Admin Accounts)
1. Sign in (or switch to Root only for initial setup) -> Search **`IAM`** in Console Search -> Open **IAM Dashboard**.
2. Inspect the **Security recommendations** card at the top:
   - Click **Add MFA** for the Root user -> Assign a **Passkey / Hardware FIDO2** or **Authenticator app (TOTP)** MFA device.
   - Verify **Root user has no active access keys**. If any exist, click **Manage security credentials -> Access keys -> Delete**.
3. Click your **Account Name/ID** in the top-right bar -> **Account**:
   - **Alternate Contacts -> Edit**: Configure dedicated group distribution emails for **Billing**, **Operations**, and **Security** (ensures AWS Abuse/Security notices reach your SOC even if one person leaves).
   - **IAM User and Role Access to Billing Information**: Enable **Activate IAM Access** so billing admins do not need the Root account to check Cost Explorer or Budgets.
4. In **IAM -> Account settings -> Password policy -> Edit**: Set custom minimum length `>= 14` characters, require uppercase, lowercase, number, symbol, and password reuse prevention (`24` passwords).

### Task B: Inspect Pre-Provisioned Competition Roles (`LabRole` / `HengHaTeamRole`) & Switch Roles
1. Search **`IAM`** -> Click **Roles** in the left sidebar.
2. Search for **`LabRole`** (IndiaSkills) or **`HengHaTeamRole`** / `game-` (WSC2024).
3. Click the role name:
   - **Permissions tab**: Review attached managed policies and inline policies to know *exactly* what actions are permitted before launching resources.
   - **Trust relationships tab**: Verify which AWS services (`ec2.amazonaws.com`, `lambda.amazonaws.com`, `ecs-tasks.amazonaws.com`) or external account ARNs can assume this role.
4. To jump across accounts in a multi-account setup: Click the top-right **Account Menu -> Switch role**, enter target `<ACCOUNT_ID>` and `<ROLE_NAME>`, pick a color badge (e.g., Red for `Prod`, Green for `Dev`), and click **Switch Role**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Identify Current Account, Role Session, and Security Posture
```bash
aws configure set region us-east-1

# 1. Always run first: Confirm exact Account ID and IAM/STS principal
aws sts get-caller-identity --region us-east-1

# 2. Capture Account ID into variable
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text --region us-east-1)
echo "ACCOUNT_ID=$ACCOUNT_ID"

# 3. Audit Account Security Summary (Verify Root MFA=1 and Root Access Keys=0)
aws iam get-account-summary --query "SummaryMap.{RootMFA:AccountMFAEnabled,RootAccessKeys:AccountAccessKeysPresent,Users:Users,Roles:Roles}" --output table
```
- **What it does**: Confirms whether you are operating as an assumed STS role (`LabRole` / `HengHaTeamRole`), extracts the 12-digit `<ACCOUNT_ID>`, and verifies Root MFA & zero Root access keys.
- **Expected output**:
```text
---------------------------------------------------------
|                   GetAccountSummary                   |
+----------------+-----------------+-------+------------+
|  RootAccessKeys|     RootMFA     | Roles |   Users    |
+----------------+-----------------+-------+------------+
|  0             |  1              |  14   |  0         |
+----------------+-----------------+-------+------------+
```

### 5.2 Configure Alternate Contacts & Strong IAM Password Policy
```bash
# Configure Security and Operations Alternate Contacts via AWS Account Management
aws account put-alternate-contact \
  --alternate-contact-type SECURITY \
  --name "Security Operations Team" \
  --title "Cloud SOC Lead" \
  --email-address "secops@example.com" \
  --phone-number "+1-555-0100" \
  --region us-east-1

aws account put-alternate-contact \
  --alternate-contact-type OPERATIONS \
  --name "Platform Engineering" \
  --title "Cloud Ops Lead" \
  --email-address "cloudops@example.com" \
  --phone-number "+1-555-0101" \
  --region us-east-1

# Enforce strong password policy (if IAM users exist)
aws iam update-account-password-policy \
  --minimum-password-length 14 \
  --require-symbols \
  --require-numbers \
  --require-uppercase-characters \
  --require-lowercase-characters \
  --allow-users-to-change-password \
  --password-reuse-prevention 24
```

### 5.3 Inspect `LabRole` / `HengHaTeamRole` & Simulate Permissions Safely
```bash
ROLE_NAME="LabRole"   # Or "HengHaTeamRole"

# Inspect Trust Policy and Attached Policies
aws iam get-role --role-name "$ROLE_NAME" --query "Role.{Arn:Arn,MaxSession:MaxSessionDuration,Trust:AssumeRolePolicyDocument}"
aws iam list-attached-role-policies --role-name "$ROLE_NAME" --output table
aws iam list-role-policies --role-name "$ROLE_NAME" --output table

# Dry-run test permissions using IAM Policy Simulator before attempting restricted changes
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::${ACCOUNT_ID}:role/${ROLE_NAME}" \
  --action-names "s3:CreateBucket" "iam:CreateRole" "rds:CreateDBInstance" \
  --query "EvaluationResults[*].{Action:EvalActionName,Decision:EvalDecision}" \
  --output table
```
- **Why this matters in competitions**: Instead of blindly guessing why an API call returns `AccessDenied`, `simulate-principal-policy` immediately reveals which actions `LabRole` / `HengHaTeamRole` allows (`allowed`) vs denies (`implicitDeny` / `explicitDeny`).

### 5.4 Assume a Cross-Account Role via STS & Enforce IMDSv2 on EC2
```bash
TARGET_ACCOUNT_ID="<TARGET_ACCOUNT_ID>"
TARGET_ROLE_NAME="CrossAccountAdminRole"

# Request temporary 1-hour STS credentials
CREDS_JSON=$(aws sts assume-role \
  --role-arn "arn:aws:iam::${TARGET_ACCOUNT_ID}:role/${TARGET_ROLE_NAME}" \
  --role-session-name "prod-audit-session" \
  --duration-seconds 3600 \
  --region us-east-1)

export AWS_ACCESS_KEY_ID=$(echo "$CREDS_JSON" | jq -r '.Credentials.AccessKeyId')
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS_JSON" | jq -r '.Credentials.SecretAccessKey')
export AWS_SESSION_TOKEN=$(echo "$CREDS_JSON" | jq -r '.Credentials.SessionToken')

# Verify session shifted into Target Account
aws sts get-caller-identity --region us-east-1

# Enforce IMDSv2 (blocks SSRF credential theft on EC2 instances)
aws ec2 modify-instance-metadata-options \
  --instance-id "<INSTANCE_ID>" \
  --http-tokens required \
  --http-put-response-hop-limit 1 \
  --http-endpoint enabled \
  --region us-east-1

# Clean up temporary STS session variables when finished
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

An AWS Account cannot be "stopped" or "restarted" like an EC2 instance—its IAM and billing plane runs continuously until formal closure:

```text
[AWS Account Lifecycle]
CreateAccount / SignUp ──▶ ACTIVE ──▶ (CloseAccount) ──▶ PENDING_CLOSURE (90-Day Grace Period) ──▶ CLOSED (Permanent Purge)
                             │                                     │
                             └── (Billing/Abuse) ──▶ SUSPENDED ───┘ (Can Reopen via Root/Support within 90 Days)

[STS Temporary Credential Lifecycle]
AssumeRole / IMDSv2 ──▶ ACTIVE (15m–12h) ──▶ EXPIRED (Auto-Rotated or Unusable)
```

| Lifecycle State | Operational Capabilities & Constraints |
|---|---|
| **`ACTIVE`** | Normal operations; full API/Console access governed by IAM & SCPs |
| **`SUSPENDED`** | Triggered by missed payments or security/abuse flags; existing resources face termination if unresolved; APIs blocked |
| **`PENDING_CLOSURE` (90 days)** | Entered after `CloseAccount`; recurring billing stops for most services (existing EIPs/S3/volumes may still purge or hold); **can still reopen within 90 days** via AWS Support/Root login |
| **`CLOSED`** | After 90 days, AWS irreversibly purges all data, terminates remaining resources, and permanently retires the 12-digit Account ID (cannot reuse email on standalone closure) |
| **STS Session** | Cannot be manually paused; expires automatically after `DurationSeconds`. Emergency revocation attaches an `AWSRevokeOlderSessions` inline policy denying requests with `aws:TokenIssueTime` earlier than the revocation timestamp |

---

## 7. Service-to-Service Integration

### Integration 1: Corporate IdP / IAM User -> AWS STS (`AssumeRole`) -> Target Workload Accounts (`District M1 A20`, `A26`)
- **Source / Destination**: Identity Account (IAM Identity Center / IdP) -> AWS STS (`sts.us-east-1.amazonaws.com`) -> Target `Dev` / `Prod` / `Security` Accounts.
- **Purpose**: Eliminate credential sprawl and local IAM users per account; enforce SSO + MFA + blast radius separation across environments.
- **IAM & Security**: Target Role Trust Policy specifies `Principal: {"AWS": "arn:aws:iam::<IDENTITY_ACCT>:root"}` + `Condition: {"Bool": {"aws:MultiFactorAuthPresent": "true"}}` (plus `sts:ExternalId` for third-party SaaS vendors to prevent Confused Deputy attacks).
- **Network**: HTTPS (`443`) to `sts.us-east-1.amazonaws.com` (or VPC STS Interface Endpoint `com.amazonaws.us-east-1.sts` inside private VPCs).

### Integration 2: Compute Workload (EC2 / Lambda / ECS) -> IAM Role (`LabRole` / `game-ec2-profile`) -> S3 / DynamoDB / SSM Parameter Store
- **Source / Destination**: EC2 (`IMDSv2`), Lambda, or ECS Task -> IAM Role (`AssumeRole` by `ec2.amazonaws.com` / `lambda.amazonaws.com` / `ecs-tasks.amazonaws.com`) -> Data/Secret services.
- **Purpose**: Zero static `AWS_ACCESS_KEY_ID` keys hardcoded in application code, `.env` files, or Docker images (`District M1 A17`).
- **Troubleshooting**: If EC2 apps fail with `Unable to locate credentials`, inspect `aws ec2 describe-instances --query "Reservations[0].Instances[0].IamInstanceProfile"` and confirm IMDSv2 hop limit (`1` for host, `2` only if container bridge requires reaching `169.254.169.254`—though ECS `awsvpc` Task Roles are safer!).

### Integration 3: AWS Account Management & CloudTrail -> Amazon SNS Security Alerts
- **Source / Destination**: CloudTrail Root Activity Events (`ConsoleLogin`, `Root` API calls) -> CloudWatch Logs Metric Filter -> CloudWatch Alarm -> Amazon SNS -> Security Alternate Contact email/chat.
- **Purpose**: Immediate paging if anyone ever touches the Root User.

```mermaid
flowchart LR
    IdP["Identity Center / IdP (MFA Enforced)"] -->|"AssumeRoleWithSAML"| STS["AWS STS (Regional us-east-1)"]
    STS -->|"Session Token (1h)"| DevAcct["Dev Account (Sandbox Blast Radius)"]
    STS -->|"Session Token (1h + MFA)"| ProdAcct["Prod Account (Hard Isolated)"]
    EC2["EC2 in Prod (IMDSv2 Only)"] -->|"game-ec2-profile"| S3["Private S3 / DynamoDB"]
    RootAlert["Root User Sign-In Event"] -->|"CloudTrail -> Metric Filter -> SNS"| SecOps["Security Alternate Contact"]
```

---

## 8. Security and Encryption

- **Root User Protection**: Enable MFA on the Root User, delete all Root access keys immediately, store Root credentials offline in a vault, and attach an AWS Organizations SCP blocking `:root` principal actions in member accounts.
- **IMDSv2 Enforcement**: Configure EC2 instances with `HttpTokens=required` (`IMDSv2`). IMDSv2 mandates a session `PUT` request with an `X-aws-ec2-metadata-token-ttl-seconds` header, defeating Server-Side Request Forgery (SSRF) attacks that try to steal `LabRole` or `game-ec2-profile` temporary tokens via `GET`.
- **Confused Deputy Prevention**: Always include `aws:SourceAccount` and `aws:SourceArn` (or `aws:PrincipalOrgID`) inside IAM Trust Policies and S3/KMS/SNS Resource Policies.
- **Credential & Secret Hygiene (`District M1 A17`, `A19`)**: Store database passwords, API tokens, and third-party keys encrypted in **AWS Secrets Manager** or **SSM Parameter Store (`SecureString` with KMS)**—NEVER in IAM user access keys, source code, or EC2 user-data scripts in plaintext.
- **KMS Key Policies & Account Boundaries**: Remember that enabling an IAM policy granting `kms:*` does **NOT** work unless the KMS Key Policy itself delegates access to the account root (`arn:aws:iam::<ACCOUNT_ID>:root`). Without that delegation statement, even an account Administrator can lock themselves out of a CMK!

### Security Checklist
- **`[Mandatory]`** Enable MFA on the Account Root User and verify **zero** Root Access Keys exist (`AccountAccessKeysPresent == 0`).
- **`[Mandatory]`** Use **IAM Roles / STS temporary credentials** for every compute workload (EC2 Instance Profiles, Lambda Execution Roles, ECS Task Roles); never embed long-lived IAM user keys in code (`District M1 A17`).
- **`[Mandatory]`** Enforce **IMDSv2 (`HttpTokens: required`)** on all new EC2 Launch Templates and instances (prevents SSRF credential exfiltration).
- **`[Recommended]`** Separate Production, Non-Production, Shared Services, Security, and Log Archive into distinct **AWS Accounts** (`District M1 A26`).
- **`[Recommended]`** Configure `SECURITY`, `OPERATIONS`, and `BILLING` Alternate Contacts via AWS Account Management (`aws account put-alternate-contact`).
- **`[Recommended]`** Enable **IAM Access Analyzer** (`account` or `organization` zone of trust) to automatically uncover unintended public or cross-account access.
- **`[Optional]`** Set an IAM Permissions Boundary on developer self-service roles so developers can create Lambda/ECS execution roles without escalating to `AdministratorAccess`.
- **`[Competition-Specific]`** In **IndiaSkills State Module 2**, strictly follow *"No IAM changes beyond provided `LabRole`."* In **WSC2024**, never modify preconfigured `game-*` role names or expose `HengHaTeamRole` credentials; use SSM Session Manager instead of SSH keys (Day 2 rule).

---

## 9. Monitoring

- **Root User Usage Alerting**: Create a CloudWatch Logs Metric Filter on the CloudTrail log group matching:
  `{ $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" }`
  Attach a CloudWatch Alarm (`Sum >= 1` within `5 minutes`) -> **Amazon SNS** topic alerting Security immediately.
- **IAM & STS CloudTrail Events**: Track `ConsoleLogin`, `AssumeRole` (inspect `userIdentity.sessionContext.sessionIssuer.arn` and `sourceIdentity`), `CreateAccessKey`, `AttachUserPolicy`, `UpdateAssumeRolePolicy`, and `PutAlternateContact`.
- **IAM Credential Report**: Periodically run `aws iam generate-credential-report` + `get-credential-report` to detect stale passwords, unused IAM access keys `> 90 days`, and missing user MFA.
- **AWS IAM Access Analyzer**: Continuously monitors S3 buckets, KMS keys, IAM Roles, SQS queues, and Lambda functions for unintended external cross-account or public policies.

---

## 10. Verification

1. **Console Checks**:
   - **IAM Dashboard -> Security recommendations**: Green checkmarks for Root MFA enabled and Zero Root access keys.
   - **IAM -> Roles -> `LabRole` / `HengHaTeamRole`**: Confirm expected permissions and trust policies match competition specifications.
2. **CLI Verification Commands**:
```bash
# 1. Verify current assumed identity and account ID
aws sts get-caller-identity --region us-east-1

# 2. Verify Root MFA & zero Root access keys
aws iam get-account-summary --query "SummaryMap.{RootMFA:AccountMFAEnabled,RootKeys:AccountAccessKeysPresent,MFADevices:MFADevicesInUse}"

# 3. Verify Alternate Contacts configured
aws account get-alternate-contact --alternate-contact-type SECURITY --region us-east-1

# 4. Generate and inspect IAM Credential Report
aws iam generate-credential-report
aws iam get-credential-report --query "Content" --output text | base64 -d | head -n 5
```
- **Expected Output**: `AccountMFAEnabled: 1`, `AccountAccessKeysPresent: 0`, `sts get-caller-identity` displays `assumed-role/<ROLE_NAME>/<SESSION>`.
- **Failure Indicators**: `AccountAccessKeysPresent: 1`, `AccountMFAEnabled: 0`, `AccessDenied` due to using the wrong profile/session, or `InvalidClientTokenId` from expired credentials.

---

## 11. Troubleshooting

### Scenario 1: `AccessDenied` When Trying to Create an IAM Role in Competition Sandbox
- **Symptom**: Running `aws iam create-role` or creating a new Lambda role via Console fails with `User: arn:aws:sts::...:assumed-role/LabRole/... is not authorized to perform: iam:CreateRole`.
- **Diagnosis**: Competition sandbox intentionally restricts IAM mutations (`State Module 2`: "No IAM changes beyond provided `LabRole`").
- **Diagnostic Commands**:
```bash
aws sts get-caller-identity
aws iam simulate-principal-policy --policy-source-arn "arn:aws:iam::${ACCOUNT_ID}:role/LabRole" --action-names iam:CreateRole iam:PassRole
```
- **Root Cause**: Attempting to create new IAM roles/policies instead of attaching the pre-provided `LabRole` or `game-*` role.
- **Fix**: Pass the ARN of the pre-existing `LabRole` (or `game-lambda-role`, `game-ecs-role`, `game-ec2-profile`) when creating compute services.
- **Verification**: Service creation succeeds using `--role arn:aws:iam::<ACCOUNT_ID>:role/LabRole`.

### Scenario 2: `ExpiredToken` During Long CLI / Terraform Execution
- **Symptom**: Previously working commands suddenly fail with `An error occurred (ExpiredToken) when calling the ... operation: The security token included in the request is expired`.
- **Diagnosis**: STS temporary credentials have a finite lifetime (`MaxSessionDuration`, often 1 hour in lab portals).
- **Diagnostic Commands**:
```bash
env | grep AWS_
aws sts get-caller-identity
```
- **Root Cause**: `AWS_SESSION_TOKEN` in shell memory or `~/.aws/credentials` exceeded its expiration timestamp.
- **Fix**: Re-authenticate / refresh temporary STS credentials from AWS SSO (`aws sso login`) or the lab portal, or `unset` stale environment variables so CLI falls back to the active AWS profile/instance profile.
- **Verification**: `aws sts get-caller-identity` returns valid JSON immediately.

### Scenario 3: Cross-Account `AssumeRole` Fails With `AccessDenied`
- **Symptom**: Calling `aws sts assume-role --role-arn arn:aws:iam::<TARGET>:role/TargetRole` fails with `AccessDenied`.
- **Diagnosis**: Trust policy, IAM caller permission, `ExternalId`, MFA requirement, or SCP mismatch.
- **Diagnostic Commands**:
```bash
# Run in source account: verify caller has sts:AssumeRole permission
aws sts get-caller-identity
# Run in target account: inspect target role Trust Policy
aws iam get-role --role-name TargetRole --query "Role.AssumeRolePolicyDocument" --profile target-acct
```
- **Root Cause**: Missing `sts:AssumeRole` permission in source account IAM policy, target role Trust Policy missing source account/role ARN, missing `--external-id` / `--serial-number` MFA parameter, or an Organizations SCP blocking `sts:AssumeRole`.
- **Fix**: Align both the source IAM identity policy (`Allow sts:AssumeRole`) and target Trust Policy (`Principal` + matching conditions), and pass `--external-id` / MFA token if required.
- **Verification**: `aws sts assume-role` returns temporary `Credentials` JSON.

### Scenario 4: Container Inside EC2 Fails to Reach Instance Metadata (`169.254.169.254`)
- **Symptom**: Docker container on EC2 cannot fetch IAM credentials under IMDSv2 (`401 Unauthorized` or timeout).
- **Diagnosis**: IMDSv2 defaults to `HttpPutResponseHopLimit = 1`, which drops the `PUT` token packet at the Docker virtual bridge network hop (`1` hop to host + `1` hop to container = `2`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-instances --instance-ids "<INSTANCE_ID>" --region us-east-1 --query "Reservations[0].Instances[0].MetadataOptions"
```
- **Root Cause**: `HttpPutResponseHopLimit: 1` blocks container-bridged IMDSv2 requests.
- **Fix**: Prefer migrating containers to **Amazon ECS with `awsvpc` Task IAM Roles** (eliminating host IMDS exposure altogether), or set `--http-put-response-hop-limit 2` strictly if host-bridged Docker containers must use the EC2 instance role.
- **Verification**: Container SDK retrieves credentials cleanly via IMDSv2 (`HttpTokens: required` remains enforced).

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
- **AWS Account Creation & IAM**: **$0.00** (creating multiple accounts, IAM roles, IAM users, and STS role assumptions are completely free!).
- **Billing Trap**: Forgotten sandbox/dev accounts containing idle NAT Gateways (`$32.40/mo`), unattached EIPs (`$3.60/mo`), running RDS/Redshift clusters, or orphaned EBS snapshots silently accumulate charges.
- **Pre-Closure Trap**: Calling `CloseAccount` while Route 53 domain registrations or AWS Marketplace subscriptions are active causes surprise residual charges or registration renewal failures.

### Safe Session & Account Hygiene Commands
```bash
# 1. Clear temporary STS environment variables from local shell
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE

# 2. Revoke all active STS sessions issued before NOW for a compromised role (Emergency)
cat <<EOF > revoke-older-sessions.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "DateLessThan": { "aws:TokenIssueTime": "$(date -u +%Y-%m-%dT%H:%M:%SZ)" }
      }
    }
  ]
}
EOF
# Attach only during emergency incident response:
# aws iam put-role-policy --role-name "<COMPROMISED_ROLE>" --policy-name "AWSRevokeOlderSessions" --policy-document file://revoke-older-sessions.json

# 3. Audit all tagged/running resources before finishing a lab or closing an account
aws resourcegroupstaggingapi get-resources --region us-east-1 --query "ResourceTagMappingList[*].ResourceARN" --output table
```

---

## 13. Competition Quick Notes

- **First 15 Seconds of Any Competition**: Always run `aws sts get-caller-identity` and `aws iam list-roles --query "Roles[*].RoleName" --output table` so you know immediately whether you are running as `LabRole`, `HengHaTeamRole`, or have `game-*` service roles pre-built!
- **`District M1 A26` Key Principle**: Multi-account strategies separate environments and teams to limit blast radius, simplify budgets, and apply tailored guardrails via policies.
- **`District M1 A17` & `A20`**: Apply Least Privilege (`A17`) and adopt Identity Federation / SSO with temporary credentials (`A20`) to eliminate credential sprawl.
- **Golden Negative Constraints**:
  - **State Module 2**: *No IAM changes beyond provided `LabRole`.*
  - **WSC2024 Day 2**: *Never enable SSH port 22*; use SSM Session Manager (`game-ec2-profile` / `AmazonSSMManagedInstanceCore`).
- **Rapid Audit One-Liner**:
```bash
aws sts get-caller-identity && aws iam get-role --role-name LabRole --query "Role.AssumeRolePolicyDocument" 2>/dev/null || aws iam list-roles --query "Roles[?starts_with(RoleName,'game-') || RoleName=='HengHaTeamRole'].RoleName" --output table
```
- **Competition Evaluation Checklist**:
  - [ ] Active role and Account ID verified with `aws sts get-caller-identity`.
  - [ ] Zero hardcoded IAM Access Keys in code, scripts, Git repos, or container images.
  - [ ] EC2 instances use Instance Profiles + IMDSv2 (`HttpTokens=required`).
  - [ ] Pre-created `LabRole` or `game-*` roles used properly without unauthorized IAM alterations.
  - [ ] Multi-account separation applied when designing backup/logging resilience (`State M1 S1-22`, `S1-24`).

---

## 14. Official References

- [AWS Account Management Reference Guide](https://docs.aws.amazon.com/accounts/latest/reference/welcome-first-time-user.html)
- [Security Best Practices in IAM (Root User, Temporary Credentials, Roles)](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Using Temporary Security Credentials (AWS STS)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [Configure IMDSv2 on Amazon EC2 Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [AWS CLI v2 Reference — `sts` and `account` Commands](https://docs.aws.amazon.com/cli/latest/reference/sts/index.html)
