# AWS Backup

## 1. Introduction
**AWS Backup** is a fully managed, policy-driven centralized backup and recovery service that automates, encrypts, audits, and governs backups across AWS compute, storage, and database services—including [Amazon EBS](../03-Compute/amazon-ebs.md), [Amazon EC2](../03-Compute/amazon-ec2.md), [Amazon RDS](../05-Database/amazon-rds.md), [Amazon Aurora](../05-Database/amazon-aurora.md), [Amazon DynamoDB](../05-Database/amazon-dynamodb.md), [Amazon EFS](./amazon-efs.md), [Amazon FSx](./amazon-fsx.md), [Amazon S3](./amazon-s3.md), and AWS Storage Gateway—from a single control plane.

### Real-World & Competition Examples
- **Ransomware & Accidental Deletion Protection**: Organizations store immutable backups inside KMS-encrypted **Backup Vaults** protected by **AWS Backup Vault Lock (Compliance WORM Mode)** and replicate recovery points cross-region and cross-account to an isolated security backup account.
- **WorldSkills 2024 TP53 Main Document (`Page 6`, Cloud Raiser Troubleshooting Demo Task 1: *"Restore the data from Backup vault"*)**:
  - **Scenario**: Application data is compromised/hacked; you must restore an encrypted **Amazon DynamoDB** table from an existing recovery point inside an AWS Backup Vault.
  - **Exact Competition Rules Explicitly Highlighted**:
    1. **Restore WITHOUT overwriting the existing resource**: Enter a **new target table name** (never reuse the original table name during restore!).
    2. **Delegated IAM Role Policy**: Organizational mandate **prohibits default IAM roles** (`AWSBackupDefaultServiceRole`)—you MUST select the designated **delegated IAM role** (e.g., `Backup_App...` mentioned in the task background!).
    3. **Customer-Managed KMS Key**: Explicitly choose the designated KMS key (`DynamoDB_kms_key`) during restore!
- **WSC2024 Day 1 & Day 2 Database Protection**: Centralized backup plans complement native RDS retention (`> 7` days, e.g., `14` days) and DynamoDB PITR/on-demand backups (`Criterion D1`).

### Advantages & Disadvantages
- **Advantages**: Single policy engine across 15+ AWS services using **resource tags** (`Backup=Daily`) or ARNs; supports **WORM Vault Lock** (Compliance mode prevents even AWS root user deletion); **cross-Region and cross-Account copy**; continuous **Point-in-Time Recovery (PITR)** for RDS/S3/DynamoDB/EFS; automated **Backup Audit Manager** compliance reports.
- **Disadvantages**: Service-specific restore metadata quirks (`targetTableName` vs `dbInstanceIdentifier` vs `availabilityZone`); cross-region EBS/RDS/S3 backup copies incur cross-region data transfer charges; continuous backups cannot be copied directly to cold storage without snapshot rules; Vault Lock in **Compliance Mode** is **irreversible** after the grace period expires!

### When to Use vs. When NOT to Use
- **Use AWS Backup** whenever managing multi-service backup compliance, tag-based backup assignment across DynamoDB/RDS/EBS/EFS/FSx/S3, immutable WORM vaults (Vault Lock), or cross-account/cross-region disaster recovery copies.
- **Do NOT use AWS Backup** as a substitute for S3 Versioning/CRR when you need sub-second object replication (`S3 Replication` RTC) or for RDS multi-AZ failover (`Multi-AZ` handles high availability; AWS Backup handles disaster recovery & point-in-time recovery).

---

## 2. Architecture

### Centralized Backup Governance, Vault Lock & Non-Destructive Restore Flow
```mermaid
flowchart TB
    subgraph Workloads["Protected AWS Resources (us-east-1) - Tagged Backup=prod"]
        DDB["DynamoDB Table (FeedbackTable)"]
        RDS["RDS / Aurora Instance"]
        EBS["EBS Volumes / EC2"]
        EFS["EFS / FSx"]
    end

    Plan["Backup Plan (Cron Rule, Window, Retention, Cold Tier, Cross-Region Copy)"]
    Assign["Resource Assignment (Tag Backup=prod + Delegated IAM Role)"]

    subgraph PrimaryVault["Primary Backup Vault (us-east-1) - CMK KMS + Vault Lock WORM"]
        RP1["Recovery Point: DynamoDB / RDS / EBS"]
    end

    subgraph DRVault["Cross-Region / Cross-Account Vault (us-west-2)"]
        RP2["Replicated Immutable Recovery Point"]
    end

    Restore["Non-Destructive Restore Job (New Target Name + Delegated IAM Role + KMS Key)"]
    NewRes["Restored New Resource (e.g., RestoredTable / restored-db / vol-new)"]

    Assign -->|"Matches Resources"| Workloads
    Plan -->|"Triggers Scheduled Snapshot"| Assign
    Workloads -->|"Writes Encrypted Snapshot"| RP1
    RP1 -->|"Async Encrypted Copy"| RP2
    RP1 -->|"Actions -> Restore (Never Overwrite!)"| Restore --> NewRes
```

### Core Architectural Components
1. **Backup Vaults (`BackupVault`)**:
   - Logical containers storing encrypted recovery points. Every account has a `Default` vault, though production environments create dedicated vaults encrypted with a **Customer-Managed KMS Key (CMK)**.
   - **Vault Access Policy**: Resource-based IAM policy restricting who can list, start restores, or delete recovery points (`backup:DeleteRecoveryPoint` explicit `Deny`).
   - **AWS Backup Vault Lock**: Enforces WORM immutability (`min-retention-days`, `max-retention-days`):
     - **Governance Mode**: Authorized privileged users (with `backup:PutBackupVaultLockConfiguration` / `DeleteBackupVaultLockConfiguration`) can still alter or remove the lock.
     - **Compliance Mode** *(activated by setting `--changeable-for-days >= 3` cooling-off period)*: Once the cooling-off period expires, **nobody—including the AWS account root user or AWS Support—can reduce retention or delete recovery points before expiry!**
2. **Backup Plans & Rules**:
   - Policy objects containing one or more **Rules** defining:
     - **Schedule**: Cron expression in **UTC** (e.g., `cron(0 2 ? * * *)` = 02:00 UTC daily) or **Continuous backup** (for PITR-supported services: S3, RDS, Aurora, DynamoDB, EFS, FSx ONTAP/OpenZFS).
     - **Backup window**: Start within `X` hours (min `1` hr) and complete within `Y` hours.
     - **Lifecycle**: Transition to **Cold Storage** (supported on EFS, DynamoDB, EBS, FSx, Timestream—remember minimum 90-day cold storage rule!) and **Expire / Delete after `N` days**.
     - **Copy to destination**: Automated **Cross-Region** (e.g., `us-east-1` -> `us-west-2`) and/or **Cross-Account** copy (destination vault in DR account).
3. **Resource Assignments (`BackupSelection`)**:
   - Selects resources for a Backup Plan either **dynamically by Tags** (`Key=Backup, Value=Daily`) or **explicitly by Resource ARNs** (or `All supported resource types` minus exclusions), binding an **IAM Role** (`AWSBackupDefaultServiceRole` or a custom delegated role) to execute backups.
4. **Restore Jobs (Non-Overwriting Design)**:
   - For **DynamoDB**, **RDS**, **Aurora**, and **EBS**, AWS Backup restores into a **brand-new resource** (`targetTableName`, `dbInstanceIdentifier`, or a new unattached EBS volume in a specified AZ). *(Note: EFS supports restoring into a new file system OR into an existing file system inside a timestamped restore directory `aws-backup-restore_<timestamp>` without overwriting live files!)*

---

## 3. Prerequisites
- **AWS Region**: `us-east-1` (`N. Virginia`) primary; `us-west-2` or `us-east-2` if testing Cross-Region backup copies.
- **IAM Roles (Critical Distinction!)**:
  1. **Default Service Role (`AWSBackupDefaultServiceRole`)**: Created automatically in IAM when using Console defaults; attaches AWS-managed policies `AWSBackupServiceRolePolicyForBackup` and `AWSBackupServiceRolePolicyForRestores`.
  2. **Delegated / Custom IAM Role (`Backup_App...` — WSC2024 Main Doc Page 6)**: When an organization disables or prohibits default IAM roles, you must create or select a custom role whose **Trust Policy** allows `backup.amazonaws.com` to `sts:AssumeRole`, with backup/restore permissions + `kms:Decrypt`/`kms:CreateGrant`/`kms:GenerateDataKey` on the CMK, **AND** the operator calling `StartRestoreJob` must hold `iam:PassRole` for that delegated role!
- **Opt-In Settings**: Verify target resource types (`DynamoDB`, `RDS`, `Aurora`, `EBS`, `EFS`, `S3`, `FSx`) are enabled in **AWS Backup -> Settings -> Service opt-in**. *(Note: DynamoDB **Advanced Backup features** enable full AWS Backup Vault storage & cross-region/cold-tier features vs basic DynamoDB-managed snapshots).*
- **Dependent Resources**: Existing KMS CMK (`DynamoDB_kms_key` or `backup-vault-cmk`) and tagged target resources (`DynamoDB`, `RDS`, `EBS`).

---

## 4. AWS Console: Complete Implementation

### Part A: Create KMS-Encrypted Backup Vault + Vault Lock
1. Open AWS Console in **US East (N. Virginia) `us-east-1`**.
2. Search **AWS Backup** -> in the left menu, click **Backup vaults** -> **Create backup vault**.
3. **Backup vault name**: `prod-encrypted-vault`.
4. **Backup vault type**: **Backup vault** *(or `Logically air-gapped vault` for isolated multi-party approval)*.
5. **Encryption key**: Select a **Customer-managed KMS key** (e.g., `alias/backup-vault-cmk`) *(Why: gives you full control over key policy, rotation, and cross-account sharing)*.
6. **Tags**: `env = production`, `owner = team01` -> click **Create backup vault**.
7. *(Optional WORM Immutability)* Click **Backup vault lock** in the left navigation -> **Create vault lock**:
   - Vault: `prod-encrypted-vault`.
   - Mode: Select **Governance mode** for safe testing/labs *(or **Compliance mode** with `3`–`7` day cooling-off period for permanent regulatory WORM!)*.
   - **Retention period**: Minimum `7` days, Maximum `365` days -> **Create vault lock**.

### Part B: Create Backup Plan & Assign Resources via Tags
1. In the left menu, click **Backup plans** -> **Create Backup plan**.
2. Choose **Build a new plan**.
3. **Backup plan name**: `prod-daily-cross-region-plan`.
4. **Backup rule configuration**:
   - **Rule name**: `DailyBackupRule`.
   - **Backup vault**: `prod-encrypted-vault`.
   - **Backup frequency**: **Daily** (or **Custom cron expression** `0 2 ? * * *` for 02:00 UTC).
   - **Backup window**: Start within `1 hour`, Complete within `8 hours`.
   - **Lifecycle**: Transition to cold storage: `Never` *(or `After 30 days` — note AWS requires retention `>= ColdStorage + 90` days, so minimum total retention with 30-day cold transition is `120` days!)*; Expire after **`35` days** (or `90` days).
   - **Copy to destination**: Select **US West (Oregon) `us-west-2`** -> select/create destination vault in `us-west-2` -> **Retention period**: `35` days.
5. Click **Create plan**.
6. On the **Assign resources** screen:
   - **Resource assignment name**: `TagBasedProdAssignment`.
   - **IAM role**: Select **Choose an IAM role** and pick your **delegated IAM role** (e.g., `Backup_App_Role`) OR `Default role` (`AWSBackupDefaultServiceRole`) depending on organizational/competition rules.
   - **Resource selection**: Select **Include specific resource types** -> check `DynamoDB`, `RDS`, `Aurora`, `EBS`, `EFS`.
   - **Refine selection using tags**: Key = `Backup`, Condition = `Equals`, Value = `Daily`.
7. Click **Assign resources**.

### Part C: Restore DynamoDB / RDS / EBS WITHOUT Overwriting Existing Resource (`WSC2024 Main Document Page 6`)
1. Open **AWS Backup -> Backup vaults -> `<VAULT_NAME>`** (or **Protected resources**).
2. Under **Recovery points**, select the target **Recovery point ID** -> click **Actions -> Restore**.
3. **Restore settings by resource type** (NEVER overwrite the original!):
   - **For Amazon DynamoDB** *(Exact WSC2024 Page 6 Workflow)*:
     - **Table name**: Enter a **BRAND-NEW table name** (e.g., `FeedbackTable-Restored` — *must NOT match the original table name!*).
     - **Encryption**: Select **Customer managed key** -> pick the exact KMS key required by your task (e.g., `DynamoDB_kms_key`).
     - **IAM role**: Select **Choose an IAM role** -> select the exact **delegated IAM role** mandated by your task (e.g., `Backup_App...`, **NOT** the default role if prohibited!).
     - Click **Restore backup**.
   - **For Amazon RDS**:
     - **DB instance identifier**: Enter a **new unique identifier** (e.g., `appdb-restored-01`).
     - **DB instance class / VPC / Subnet group / Security Groups**: Select target private DB subnet group and DB Security Group.
     - **IAM role**: Select delegated role or `AWSBackupDefaultServiceRole` -> **Restore backup**.
   - **For Amazon EBS**:
     - **Volume type**: `gp3` (recommended!), **Size**: matches or exceeds snapshot size, **Availability Zone**: select the **exact AZ** of the target EC2 instance (e.g., `us-east-1a`), **Encryption**: check **Encrypt** and pick KMS key -> **Restore backup**, then attach the newly created `vol-...` in EC2 Console!

---

## 5. AWS CLI: Complete Implementation

### Setup & Context (`us-east-1`)
```bash
export AWS_REGION="us-east-1"
export DR_REGION="us-west-2"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export VAULT_NAME="prod-encrypted-vault"
export KMS_KEY_ARN="<YOUR_KMS_KEY_ARN>"
export DELEGATED_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/Backup_App_Role"   # Or AWSBackupDefaultServiceRole
```

### 1. Enable AWS Backup Service Opt-In (Including DynamoDB Advanced Backup)
```bash
aws backup update-region-settings \
  --resource-type-opt-in-preference '{"EBS":true,"EC2":true,"RDS":true,"Aurora":true,"DynamoDB":true,"EFS":true,"FSx":true,"S3":true}' \
  --resource-type-management-preference '{"DynamoDB":true,"EFS":true}' \
  --region "$AWS_REGION"
```
- **What it does**: Enables AWS Backup across core storage/DB services and turns on **DynamoDB & EFS Advanced Backup** (required for AWS Backup vaults, cold-tier lifecycle, and cross-region DynamoDB copies).

### 2. Create KMS-Encrypted Backup Vault + Vault Lock
```bash
aws backup create-backup-vault \
  --backup-vault-name "$VAULT_NAME" \
  --encryption-key-arn "$KMS_KEY_ARN" \
  --backup-vault-tags env=production,owner=team01 \
  --region "$AWS_REGION"

# Apply Vault Lock (Governance mode: omit --changeable-for-days; Compliance mode: include --changeable-for-days >= 3!)
aws backup put-backup-vault-lock-configuration \
  --backup-vault-name "$VAULT_NAME" \
  --min-retention-days 7 \
  --max-retention-days 365 \
  --region "$AWS_REGION"
```
- **Parameters explained**:
  - `--encryption-key-arn`: Customer-managed KMS key ARN encrypting all recovery points inside this vault.
  - `--changeable-for-days` *(omitted above)*: Omitting it puts Vault Lock in **Governance mode** (reversible by authorized admins). Supplying `--changeable-for-days 3` activates **Compliance mode** (irreversible after 3 days!).

### 3. Create Backup Plan (`Cron` + `Retention` + `Cross-Region Copy`)
```bash
# Ensure destination vault exists in us-west-2 first:
aws backup create-backup-vault --backup-vault-name "${VAULT_NAME}-dr" --region "$DR_REGION"

cat > backup-plan.json << EOF
{
  "BackupPlanName": "prod-daily-cross-region-plan",
  "Rules": [
    {
      "RuleName": "DailyBackupRule",
      "TargetBackupVaultName": "${VAULT_NAME}",
      "ScheduleExpression": "cron(0 2 ? * * *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 480,
      "Lifecycle": {
        "DeleteAfterDays": 35
      },
      "CopyActions": [
        {
          "DestinationBackupVaultArn": "arn:aws:backup:${DR_REGION}:${ACCOUNT_ID}:backup-vault:${VAULT_NAME}-dr",
          "Lifecycle": { "DeleteAfterDays": 35 }
        }
      ]
    }
  ]
}
EOF

PLAN_ID=$(aws backup create-backup-plan \
  --backup-plan file://backup-plan.json \
  --backup-plan-tags env=production \
  --region "$AWS_REGION" \
  --query 'BackupPlanId' --output text)
echo "PLAN_ID=$PLAN_ID"
```
- **Captured Variable**: `<PLAN_ID>`.

### 4. Create Resource Assignment (Tag-Based + Explicit ARN)
```bash
cat > selection.json << EOF
{
  "SelectionName": "TagAndArnSelection",
  "IamRoleArn": "${DELEGATED_ROLE_ARN}",
  "Resources": ["*"],
  "ListOfTags": [
    { "ConditionType": "STRINGEQUALS", "ConditionKey": "Backup", "ConditionValue": "Daily" }
  ]
}
EOF

SELECTION_ID=$(aws backup create-backup-selection \
  --backup-plan-id "$PLAN_ID" \
  --backup-selection file://selection.json \
  --region "$AWS_REGION" \
  --query 'SelectionId' --output text)
echo "SELECTION_ID=$SELECTION_ID"
```
- **To assign explicit ARNs instead of `"*"` + tags**, list `"Resources": ["arn:aws:dynamodb:us-east-1:<ACCT>:table/FeedbackTable", "arn:aws:rds:us-east-1:<ACCT>:db:mydb"]` and omit `ListOfTags`.

### 5. Run On-Demand Backup & Non-Overwriting Restores (`DynamoDB` / `RDS` / `EBS`)
```bash
# Optional: Trigger immediate on-demand backup of a DynamoDB table
BACKUP_JOB_ID=$(aws backup start-backup-job \
  --backup-vault-name "$VAULT_NAME" \
  --resource-arn "arn:aws:dynamodb:${AWS_REGION}:${ACCOUNT_ID}:table/FeedbackTable" \
  --iam-role-arn "$DELEGATED_ROLE_ARN" \
  --lifecycle DeleteAfterDays=30 \
  --region "$AWS_REGION" \
  --query 'BackupJobId' --output text)

# List recovery points in vault and capture <RECOVERY_POINT_ARN>
aws backup list-recovery-points-by-backup-vault \
  --backup-vault-name "$VAULT_NAME" \
  --region "$AWS_REGION" \
  --query 'RecoveryPoints[*].{ARN:RecoveryPointArn,ResourceType:ResourceType,Status:Status,Created:CreationDate}' --output table

# Inspect required restore metadata keys for the recovery point:
aws backup get-recovery-point-restore-metadata \
  --backup-vault-name "$VAULT_NAME" \
  --recovery-point-arn "<RECOVERY_POINT_ARN>" \
  --region "$AWS_REGION"

# A. Restore DynamoDB to a NEW table (NEVER overwrite existing!) using delegated role + KMS key:
aws backup start-restore-job \
  --recovery-point-arn "<DDB_RECOVERY_POINT_ARN>" \
  --iam-role-arn "$DELEGATED_ROLE_ARN" \
  --metadata "targetTableName=FeedbackTable-Restored,encryptionType=KMS,kmsMasterKeyArn=${KMS_KEY_ARN}" \
  --region "$AWS_REGION"

# B. Restore RDS to a NEW DB instance identifier:
aws backup start-restore-job \
  --recovery-point-arn "<RDS_RECOVERY_POINT_ARN>" \
  --iam-role-arn "$DELEGATED_ROLE_ARN" \
  --metadata "dbInstanceIdentifier=appdb-restored-01,dbInstanceClass=db.t3.small,publiclyAccessible=false" \
  --region "$AWS_REGION"

# C. Restore EBS snapshot as a NEW encrypted gp3 volume in us-east-1a:
aws backup start-restore-job \
  --recovery-point-arn "<EBS_RECOVERY_POINT_ARN>" \
  --iam-role-arn "$DELEGATED_ROLE_ARN" \
  --metadata "volumeType=gp3,size=50,availabilityZone=us-east-1a,encrypted=true,kmsKeyId=${KMS_KEY_ARN}" \
  --region "$AWS_REGION"
```
- **Captured Variables**: `<BACKUP_JOB_ID>`, `<RECOVERY_POINT_ARN>`, `<RESTORE_JOB_ID>`.

### 6. Modify Plan & Cleanup
```bash
# Check Restore Job status:
aws backup describe-restore-job --restore-job-id "<RESTORE_JOB_ID>" --region "$AWS_REGION"

# Cleanup (must delete Selections -> Plan -> Recovery Points -> Vault; fails if Compliance Vault Lock active!):
aws backup delete-backup-selection --backup-plan-id "$PLAN_ID" --selection-id "$SELECTION_ID" --region "$AWS_REGION"
aws backup delete-backup-plan --backup-plan-id "$PLAN_ID" --region "$AWS_REGION"
aws backup delete-recovery-point --backup-vault-name "$VAULT_NAME" --recovery-point-arn "<RECOVERY_POINT_ARN>" --region "$AWS_REGION"
aws backup delete-backup-vault --backup-vault-name "$VAULT_NAME" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
AWS Backup is a **serverless orchestration control plane**—there are no continuously running backup appliance VMs to start, stop, or reboot. Operations proceed asynchronously via **Backup Jobs**, **Copy Jobs**, and **Restore Jobs**.

| Object / Job | State Transitions | Operational Behavior |
|---|---|---|
| **Backup Job** | `CREATED` -> `PENDING` -> `RUNNING` -> `COMPLETED` / `ABORTED` / `FAILED` | Triggered by Backup Plan cron window or `start-backup-job`. Uses crash-consistent (or VSS application-consistent for Windows EC2) snapshots. |
| **Recovery Point** | `CREATING` -> `COMPLETED` -> `EXPIRED` / `DELETED` | Immutable snapshot object inside a Backup Vault. Transitions automatically to cold tier or deletes per Lifecycle days. |
| **Restore Job** | `PENDING` -> `RUNNING` -> `COMPLETED` / `FAILED` | Always spawns a **new resource** (DynamoDB table, RDS instance, EBS volume) without mutating the original source resource. |

**Temporarily Pausing Automated Backups**: Delete or update the **Backup Selection** (`delete-backup-selection`) or remove the `Backup=Daily` resource tag—existing Recovery Points in the Vault remain safely preserved!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Org["AWS Organizations (Delegated Admin)"] -->|"Cross-Account Policies"| Plan["Backup Plan + Tag Selection"]
    Plan -->|"Delegated Role (Backup_App_Role)"| Source["Primary Account: DynamoDB / RDS / EBS"]
    Source -->|"KMS CMK (DynamoDB_kms_key)"| VaultA["Primary Vault (us-east-1) + Vault Lock"]
    VaultA -->|"Cross-Account & Cross-Region Copy"| VaultB["DR Security Account Vault (us-west-2)"]
    VaultA -->|"Job Events (FAILED / EXPIRED)"| EB["Amazon EventBridge -> SNS Alert"]
```

### Integration 1: Delegated Custom IAM Role + KMS CMK for Non-Destructive DynamoDB/RDS/EBS Restore (`WSC2024 Main Doc Page 6`)
- **Source -> Destination**: Backup Vault Recovery Point -> New DynamoDB Table / RDS Instance / EBS Volume.
- **Purpose**: Satisfy zero-trust security mandates prohibiting `AWSBackupDefaultServiceRole` while preventing accidental overwrite of live production tables/databases during incident recovery.
- **Prerequisites**:
  1. Custom IAM Role (`Backup_App_Role`) trusting `backup.amazonaws.com` with `AWSBackupServiceRolePolicyForBackup` & `AWSBackupServiceRolePolicyForRestores` (or scoped least-privilege `dynamodb:RestoreTableFromBackup`, `dynamodb:CreateTable`, `rds:RestoreDBInstanceFromDBSnapshot`, `ec2:CreateVolume`, `kms:CreateGrant`, `kms:Decrypt`, `kms:GenerateDataKey`).
  2. Operator/Automation IAM identity has `iam:PassRole` restricted to `Backup_App_Role`.
  3. KMS Key Policy on `DynamoDB_kms_key` allows `Backup_App_Role` (and `dynamodb.amazonaws.com` via `kms:ViaService`) to use `Decrypt`, `Encrypt`, `GenerateDataKey*`, and `CreateGrant`.
- **Testing**: Run `start-restore-job` with `targetTableName=RestoredTable` -> `describe-restore-job` reaches `COMPLETED` -> `aws dynamodb scan --table-name RestoredTable` matches original pre-incident items while original table remains untouched!

### Integration 2: Cross-Account & Cross-Region Immutable Backup Copy (Ransomware Isolation)
- **Source -> Destination**: Primary Workload Account (`us-east-1`) Backup Vault -> Isolated Security/Audit Account (`us-west-2`) Backup Vault.
- **Purpose**: Even if an attacker compromises admin credentials in the primary account, they cannot delete backups stored in the separate DR account protected by Compliance Vault Lock.
- **Prerequisites**:
  1. Enable **Cross-account backup** in AWS Organizations (or AWS Backup Settings).
  2. Destination Vault Access Policy allows `backup:CopyIntoBackupVault` from the source account/Org (`aws:PrincipalOrgID`).
  3. Source Vault CMK KMS Key Policy allows the **destination account** to decrypt during cross-account re-encryption (AWS Backup re-encrypts the copied recovery point using the destination vault's CMK!).

### Integration 3: EventBridge + SNS Real-Time Backup Failure & Vault Lock Alerting
- **Source -> Destination**: AWS Backup Job state changes -> **Amazon EventBridge** -> **Amazon SNS** -> Operations Email/Slack.
- **Purpose**: Immediately page engineers if any scheduled `BACKUP_JOB_STATE_CHANGE` or `COPY_JOB_STATE_CHANGE` enters `FAILED` or `ABORTED`.
- **CLI Rule**: Match `"source": ["aws.backup"]`, `"detail-type": ["Backup Job State Change"]`, `"detail": {"state": ["FAILED", "ABORTED", "EXPIRED"]}`.

---

## 8. Security and Encryption
- **Encryption at Rest**:
  - **Backup Vault Encryption**: Every recovery point stored in an AWS Backup Vault is encrypted with AWS KMS. Note a critical AWS Backup nuance: **EBS and RDS backups inside a vault retain the source snapshot's KMS encryption** (or are re-encrypted during cross-region/cross-account copy), whereas **DynamoDB, EFS, Timestream, and S3 backups in AWS Backup** are encrypted directly with the **Backup Vault's KMS key**!
  - Always use a **Customer-Managed KMS Key (CMK)** rather than the default `aws/backup` AWS-managed key if you ever plan to share/copy backups **cross-account** (AWS-managed keys `aws/backup` CANNOT be shared with other AWS accounts!).
- **Encryption in Transit**: All AWS Backup API calls, snapshot data transfers, and cross-region copies travel over **TLS 1.2+** inside the AWS backbone.
- **Vault Access Policies & Vault Lock (WORM)**:
  - Attach a Vault Access Policy explicitly denying `backup:DeleteRecoveryPoint` and `backup:UpdateRecoveryPointLifecycle` to prevent malicious deletion even before Compliance Vault Lock completes its cooling-off period.
- **Delegated IAM Roles (`iam:PassRole`)**: Restrict `iam:PassRole` on custom backup/restore roles strictly to `backup.amazonaws.com` (`"StringEquals": {"iam:PassedToService": "backup.amazonaws.com"}`).

### Security Checklist
- **[Mandatory]** Encrypt production Backup Vaults with a **Customer-Managed KMS Key (CMK)** (required for cross-account copies and strict key-policy isolation).
- **[Mandatory]** Never overwrite existing live production tables/DBs during restore—always pass a **new target identifier** (`targetTableName`, `dbInstanceIdentifier`) and validate data before cutover!
- **[Mandatory]** Enforce least-privilege Vault Access Policy denying unauthorized `backup:DeleteRecoveryPoint` and `backup:PutBackupVaultAccessPolicy`.
- **[Recommended]** Enable **AWS Backup Vault Lock** (**Governance** in dev/testing; **Compliance** in production after confirming retention policy!).
- **[Recommended]** Enable **Cross-Region** (and ideally **Cross-Account**) copy actions for tier-1 databases (`RDS`, `Aurora`, `DynamoDB`).
- **[Optional]** Enable **AWS Backup Audit Manager** frameworks to track continuous backup compliance and generate CloudTrail-backed auditor reports.
- **[Competition-Specific]** In **WSC2024 Main Document Page 6 (`Restore from Backup vault`)**, strictly follow ALL 4 rules: (1) enter a **different** new DynamoDB table name, (2) select the **delegated IAM role** (`Backup_App...`) instead of `AWSBackupDefaultServiceRole`, (3) select the specified **KMS key** (`DynamoDB_kms_key`), and (4) wait for asynchronous restore completion!

---

## 9. Monitoring
Monitor AWS Backup via CloudWatch Namespace **`AWS/Backup`**, EventBridge events, and CloudTrail:

| Monitoring Channel | Key Signals / Metrics | Alerting Action |
|---|---|---|
| **CloudWatch (`AWS/Backup`)** | `NumberOfBackupJobsFailed`, `NumberOfBackupJobsAborted`, `NumberOfCopyJobsFailed`, `NumberOfRestoreJobsFailed` | Create CloudWatch Alarm (`>= 1` in 5–15 min) -> SNS alert whenever any backup, copy, or restore fails. |
| **EventBridge (`aws.backup`)** | `Backup Job State Change`, `Restore Job State Change`, `Copy Job State Change`, `Recovery Point State Change` | Real-time push notifications to SNS / Lambda / Chatbot on `FAILED`, `EXPIRED`, or unauthorized `DELETED` events. |
| **AWS Backup Dashboard** | Protected vs Unprotected resources, 24h job status matrix | Quick visual audit verifying `0` failed jobs across Backup Plans. |
| **AWS CloudTrail** | `StartRestoreJob`, `DeleteRecoveryPoint`, `DeleteBackupVault`, `PutBackupVaultLockConfiguration` | Audit trail showing exact IAM role/user that triggered restores or attempted recovery point deletions. |

---

## 10. Verification

### 1. Console Checks
1. **AWS Backup -> Backup vaults -> `<VAULT_NAME>`**: Verify KMS key ARN, Vault Lock status (`Governance` or `Compliance`), and Recovery Points showing **`Completed`**.
2. **AWS Backup -> Jobs -> Restore jobs**: Confirm job status **`Completed`** and click **Target resource ID** to verify the brand-new restored DynamoDB table / RDS instance / EBS volume exists alongside (and without overwriting) the original!

### 2. CLI Verification Commands
```bash
# 1. Verify Vault encryption & Vault Lock status
aws backup describe-backup-vault --backup-vault-name "$VAULT_NAME" --region us-east-1

# 2. Verify Backup Plans, Rules, and Resource Assignments
aws backup list-backup-plans --region us-east-1
aws backup list-backup-selections --backup-plan-id "$PLAN_ID" --region us-east-1

# 3. Verify recent Backup & Restore job statuses
aws backup list-backup-jobs --by-backup-vault-name "$VAULT_NAME" --region us-east-1 \
  --query 'BackupJobs[*].{Id:BackupJobId,Type:ResourceType,State:State,Msg:StatusMessage}'
aws backup list-restore-jobs --region us-east-1 \
  --query 'RestoreJobs[*].{Id:RestoreJobId,Type:ResourceType,Status:Status,CreatedResource:CreatedResourceArn}'

# 4. Verify restored DynamoDB table is ACTIVE & populated independently of original:
aws dynamodb describe-table --table-name "FeedbackTable-Restored" --region us-east-1 \
  --query 'Table.{Status:TableStatus,Items:ItemCount,SSE:SSEDescription.KMSMasterKeyArn}'
```
- **Failure Indicators**: `State: FAILED` (inspect `StatusMessage` for missing `iam:PassRole`, missing KMS grant, or invalid metadata), or `TargetTableName` colliding with existing table!

---

## 11. Troubleshooting

### Scenario 1: Restore Fails Immediately (`AccessDenied` / `KMSAccessDeniedException`)
- **Symptom**: `start-restore-job` fails with `"User is not authorized to perform: iam:PassRole"` or `"The ciphertext refers to a customer master key that does not exist or you are not allowed to access"`.
- **Diagnosis**: Delegated IAM role lacked KMS permissions/Key Policy grant on `DynamoDB_kms_key`, OR caller lacked `iam:PassRole` on `Backup_App_Role`, OR someone accidentally selected `AWSBackupDefaultServiceRole` when org SCP/policy forbids it!
- **Diagnostic Commands**:
  ```bash
  aws backup describe-restore-job --restore-job-id "$RESTORE_JOB_ID" --region us-east-1
  aws kms get-key-policy --key-id "$KMS_KEY_ARN" --policy-name default --region us-east-1
  ```
- **Root Cause**: Missing `kms:Decrypt`, `kms:GenerateDataKey*`, `kms:CreateGrant` for the delegated IAM role in the KMS Key Policy, or missing `iam:PassRole` on the caller's IAM role.
- **Fix**: Ensure you select the exact **delegated IAM role** (`Backup_App...`) and **KMS key** (`DynamoDB_kms_key`), verify Key Policy permits that role, and confirm caller `iam:PassRole`.
- **Verification**: Re-submit `start-restore-job` and confirm `Status` reaches `COMPLETED`.

### Scenario 2: DynamoDB / RDS Restore Rejected (`ResourceAlreadyExists` / Invalid Metadata)
- **Symptom**: Restore fails or Console blocks submission because the target resource name matches the existing table/DB identifier.
- **Diagnosis**: AWS Backup cannot overwrite an existing DynamoDB table or RDS instance in-place.
- **Diagnostic Commands**:
  ```bash
  aws backup get-recovery-point-restore-metadata \
    --backup-vault-name "$VAULT_NAME" \
    --recovery-point-arn "<RECOVERY_POINT_ARN>" --region us-east-1
  ```
- **Root Cause**: `targetTableName` or `dbInstanceIdentifier` matched the original live resource name.
- **Fix**: Pass a **brand-new unique name** (`targetTableName=FeedbackTable-Restored` or `dbInstanceIdentifier=appdb-restored-01`). If your app hardcodes the original name, test the restored table first, then swap/rename or update application connection strings/SSM parameters!
- **Verification**: `describe-restore-job` shows `Status: COMPLETED` and `CreatedResourceArn` points to the new resource.

### Scenario 3: Scheduled Backup Plan Runs Zero Jobs (`0` Protected Resources)
- **Symptom**: Morning check shows Backup Plan exists, yet zero recovery points were created overnight.
- **Diagnosis**: Tag key/value mismatch on resources (case-sensitive!), resource type not opted-in under AWS Backup Settings (especially `DynamoDB` or `S3`), or missing `BackupSelection`.
- **Diagnostic Commands**:
  ```bash
  aws backup describe-region-settings --region us-east-1
  aws backup get-backup-selection --backup-plan-id "$PLAN_ID" --selection-id "$SELECTION_ID" --region us-east-1
  ```
- **Root Cause**: Tag was `backup=daily` while Selection checked `Backup=Daily` (AWS tags are **case-sensitive**!), OR DynamoDB/EFS advanced opt-in was `false`.
- **Fix**: Standardize exact tag case (`Backup=Daily`) and enable service opt-in via `update-region-settings`.
- **Verification**: Run `aws backup list-protected-resources --region us-east-1` or wait for next window / test `start-backup-job`.

### Scenario 4: Cannot Delete Backup Vault (`InvalidRequestException: Vault is locked` or Non-Empty)
- **Symptom**: Cleanup script fails deleting a Backup Vault with `InvalidRequestException` or `AccessDenied`.
- **Diagnosis**: Vault still contains Recovery Points, OR **Vault Lock in Compliance Mode** is active and un-expired retention locks every recovery point!
- **Diagnostic Commands**:
  ```bash
  aws backup describe-backup-vault --backup-vault-name "$VAULT_NAME" --region us-east-1 --query '{Locked:Locked,MinDays:MinRetentionDays,LockDate:LockDate}'
  aws backup list-recovery-points-by-backup-vault --backup-vault-name "$VAULT_NAME" --region us-east-1
  ```
- **Root Cause**: Compliance Vault Lock blocks deletion of recovery points until `DeleteAfterDays` expires; Governance mode blocks deletion only until you run `delete-backup-vault-lock-configuration`.
- **Fix**: If Governance mode, run `aws backup delete-backup-vault-lock-configuration --backup-vault-name $VAULT_NAME`; then delete all recovery points before `delete-backup-vault`. *(In Compliance mode post-grace-period, wait until retention expires naturally!)*
- **Verification**: `list-backup-vaults` no longer lists `$VAULT_NAME`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Resource Type | Warm Storage (`us-east-1`) | Cold Storage & Minimum Retention Trap |
|---|---|---|
| **EBS Snapshots / EC2 AMIs** | `$0.05 / GB-month` (incremental) | No cold tier; incremental after first snapshot. |
| **Amazon EFS** | `$0.05 / GB-month` | Cold: `$0.01 / GB-month` *(Trap: **90-day minimum storage duration** in cold tier + `$0.01/GB` restore fee!)* |
| **Amazon DynamoDB** | `$0.10 / GB-month` | Cold: `$0.03 / GB-month` *(requires Advanced DynamoDB Backup + 90-day minimum).* |
| **Amazon RDS / Aurora** | `$0.095 / GB-month` | Cross-Region copy incurs `$0.02 / GB` transfer (`us-east-1` -> `us-west-2`). |
| **Amazon S3 (AWS Backup)** | `$0.05 / GB-month` + `$0.0025/GB` restore | Only use AWS Backup for S3 when centralized vaulting/WORM/audit governance is required alongside/instead of S3 Versioning + Object Lock + CRR. |

### Safe Dependency-Ordered Cleanup
1. Delete Backup Selections (`delete-backup-selection`) for each Backup Plan.
2. Delete Backup Plans (`delete-backup-plan`).
3. Remove Governance Vault Lock if set (`delete-backup-vault-lock-configuration`).
4. Delete all Recovery Points inside the vault (`delete-recovery-point`) in both primary (`us-east-1`) and DR (`us-west-2`) vaults.
5. Delete the Backup Vaults (`delete-backup-vault`).

---

## 13. Competition Quick Notes
- **WSC2024 Main Document (`Page 6`) Backup Restore Checklist**:
  1. Open **AWS Backup -> Backup vaults -> Select recovery point -> Actions -> Restore**.
  2. **CRITICAL**: Enter a **brand-new Table name** (NEVER overwrite the original table!).
  3. **CRITICAL**: Select the **delegated IAM role** specified in the scenario (e.g., `Backup_App...`)—do **not** use `AWSBackupDefaultServiceRole` if the prompt prohibits default roles!
  4. **CRITICAL**: Choose the exact **KMS key** specified in the scenario (e.g., `DynamoDB_kms_key`).
  5. Note that restore jobs are asynchronous (`PENDING` -> `RUNNING` -> `COMPLETED`) and take a few minutes—monitor under **Jobs -> Restore jobs** before pointing apps or checking score!
- **WSC2024 Day 1 & Day 2**: Remember **RDS Backup Retention `> 7` days** (`14` days recommended) and **DynamoDB Backup enabled** (`Criterion D1`)!
- **Vault Lock Trap**: **Never** enable Compliance Vault Lock with `--changeable-for-days` in a temporary lab unless explicitly requested—use **Governance mode** so vaults can still be cleaned up!

---

## 14. Official References
- [What Is AWS Backup?](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Restoring a Backup (`restore-resource`)](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-resource.html)
- [AWS Backup Vault Lock (Governance & Compliance WORM)](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [Using AWS Backup to Back Up and Restore Amazon DynamoDB](https://docs.aws.amazon.com/aws-backup/latest/devguide/dynamodb-backup.html)
- [IAM Permissions & Delegated Roles for AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/iam-service-roles.html)
- [AWS CLI Reference — `aws backup start-restore-job`](https://docs.aws.amazon.com/cli/latest/reference/backup/start-restore-job.html)
- Related Handbook Guides: [Amazon DynamoDB](../05-Database/amazon-dynamodb.md) | [Amazon RDS](../05-Database/amazon-rds.md) | [Amazon EBS](../03-Compute/amazon-ebs.md) | [AWS KMS](../06-IAM-and-Security/aws-kms.md)
