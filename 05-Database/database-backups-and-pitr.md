# AWS Database Backups and Point-in-Time Recovery (PITR)

## 1. Introduction

**AWS Database Backups and Point-in-Time Recovery (PITR)** encompass native managed data protection mechanisms across **Amazon RDS / Aurora** and **Amazon DynamoDB**, as well as centralized policy-driven governance through **AWS Backup Vaults**. While Multi-AZ and Read Replicas protect against *hardware, storage, or Availability Zone failures*, they immediately replicate destructive SQL/NoSQL mistakes (`DROP TABLE`, bad `UPDATE` without `WHERE`, accidental `DeleteItem`, or ransomware corruption). Automated backups, manual snapshots, transaction log shipping, and PITR protect against **logical data corruption and accidental deletion**.

### Core Backup Mechanisms Compared

| Capability | RDS / Aurora Automated Backups | RDS / Aurora Manual DB Snapshots | Amazon DynamoDB PITR | AWS Backup Vault (RDS & DynamoDB) |
|---|---|---|---|---|
| **Trigger & Frequency** | Daily automated snapshot + **transaction logs shipped to S3 every ~5 mins** | User/API/Pipeline-triggered point-in-time snapshot | Continuous background incremental capture (`0` capacity impact) | Scheduled/Continuous Backup Plan rules -> centralized Vault |
| **Granularity** | **Any second** (`EarliestRestorableTime` to `LatestRestorableTime`) | Exact timestamp when snapshot was taken | **Any second** within retention window | Scheduled snapshot timestamp OR **continuous PITR** (`enableContinuousBackup: true`) |
| **Retention Range** | `1`–`35` days (`0` disables backups & Read Replicas!) | **Indefinite** (until manually deleted) | `1`–`35` days (`RecoveryPeriodInDays`, default `35`) | Configurable retention + Cold Storage tiering + **Vault Lock (WORM)** |
| **Survives Source Deletion?** | Deleted with DB unless `--no-delete-automated-backups` retained or final snapshot taken | **Yes** (survives source DB deletion indefinitely) | **Yes** (can restore deleted table within active PITR window) | **Yes** (vault recovery points survive source deletion; cross-account copy supported) |
| **Restore Behavior** | **Non-Overwrite** (creates **new** DB instance/cluster) | **Non-Overwrite** (creates **new** DB instance/cluster) | **Non-Overwrite** (creates **new** DynamoDB table) | **Non-Overwrite** (`start-restore-job` creates **new** DB/table identifier) |

### Critical Competition Rules (`WSC2024` & `IndiaSkills`)
1. **`BackupRetentionPeriod > 7` Rule (`WSC2024 Day 1 Criterion F1` & `Day 2 Criterion F2`)**:
   - On **WSC2024 Day 1** (`UnicornTech` PostgreSQL RDS `DataProcessingAPP`) and **WSC2024 Day 2** (`Healthcare IoT` Provisioned Aurora), the automated CIS sustainability/reliability grading rule checks **`BackupRetentionPeriod > 7`** (`1.00` mark per day!).
   - **TRAP**: Leaving the RDS Console/CLI default (`7` days or `1` day) **FAILS** the check because `7` is NOT strictly greater than `7`! Both days also mention *"Bi-weekly backups sufficient"*—always configure **`--backup-retention-period 14`**!
2. **DynamoDB Backup (`WSC2024 Day 1 Criterion D1` — `1.00` Mark)**:
   - Enable **PITR (`update-continuous-backups`)** AND/OR create an **AWS Backup / On-Demand backup** on `FeedbackTable` (`Day 1`) and `cloudraiser-iot` (`Day 2`).
3. **Non-Overwrite Restore Rule (`WSC2024` & Production Safety)**:
   - Neither native PITR (`restore-db-instance-to-point-in-time`, `restore-table-to-point-in-time`) nor AWS Backup (`start-restore-job`) **ever overwrites** an existing live RDS instance or DynamoDB table in place. Restores **always target a brand-new resource name**, preserving the live/corrupted resource for forensic root-cause inspection before controlled cutover!

### When to Use vs. When NOT to Use
- **Use Automated Backups + PITR** on **every** production and competition database (`RDS`, `Aurora`, `DynamoDB`) for continuous second-by-second rollback capability.
- **Use Manual DB Snapshots** right before schema migrations (`ALTER TABLE`), major version upgrades, or cross-account/cross-region sharing.
- **Use AWS Backup Vaults** when governing backups across multiple AWS accounts, services (`RDS` + `DynamoDB` + `EFS` + `EBS` + `S3`), enforcing WORM **Vault Lock**, or performing audited **non-overwrite restores** from a centralized recovery vault.
- **Do NOT set `BackupRetentionPeriod = 0`** on any RDS instance—it disables PITR **and** blocks Read Replica creation!

---

## 2. Architecture

### Internal Mechanics: S3 Transaction Log Shipping, DynamoDB PITR & AWS Backup Non-Overwrite Restore
1. **Amazon RDS / Aurora Continuous Backup Pipeline**:
   - During the daily **Backup Window**, RDS snapshots the underlying EBS/cluster storage volume into AWS-managed Amazon S3 buckets (on **Multi-AZ** instances, RDS takes this snapshot from the **Standby** with zero Primary I/O freeze!).
   - Throughout the day, every **~5 minutes**, RDS ships archived database transaction logs (**WAL** on PostgreSQL, **binary logs** on MySQL) to Amazon S3.
   - When you execute `restore-db-instance-to-point-in-time --restore-time <T>`, RDS creates a **new DB instance**, hydrates storage from the nearest prior daily snapshot before `<T>`, and replays S3 transaction logs up to exact second `<T>`.
2. **Amazon DynamoDB PITR**:
   - DynamoDB asynchronously captures every mutation (`PutItem`, `UpdateItem`, `DeleteItem`) into encrypted internal logs in S3 without touching your table's WCUs/RCUs. Restoring replays into a **new table name**.
3. **AWS Backup Vault Orchestration (`start-restore-job`)**:
   - AWS Backup invokes service-native continuous backup/snapshot APIs, stores recovery points inside a KMS-encrypted **Backup Vault**, and executes **non-overwrite restores** (`--metadata`) creating fresh target identifiers.

```mermaid
flowchart LR
    subgraph LiveProd["Production Database Tier (us-east-1)"]
        RDS["Amazon RDS / Aurora Primary (BackupRetention=14d)"]
        DDB["Amazon DynamoDB (PITR Enabled 35d)"]
    end

    subgraph S3Managed["AWS-Managed S3 Backup Storage & Vault"]
        DailySnap["Daily Full Volume Snapshot (S3)"]
        TxLogs["5-Min WAL / Binlog Shipping (S3)"]
        Vault["AWS Backup Vault (KMS Encrypted + Optional Vault Lock)"]
    end

    subgraph NonOverwrite["Non-Overwrite Restore Targets (New Endpoints / Names)"]
        NewRDS["Restored New RDS Instance (e.g., day1-postgres-pitr)"]
        NewDDB["Restored New DynamoDB Table (e.g., FeedbackTable-restored)"]
    end

    RDS -->|"Daily Window (From Standby if Multi-AZ)"| DailySnap
    RDS -->|"Continuous ~5-Min Stream"| TxLogs
    DDB -->|"Continuous Zero-RCU/WCU Capture"| Vault
    RDS -->|"AWS Backup Continuous Plan"| Vault
    DailySnap -->|"1. Base Hydration"| NewRDS
    TxLogs -->|"2. Replay Logs to Exact Second T"| NewRDS
    Vault -->|"start-restore-job (Non-Overwrite Metadata)"| NewRDS
    Vault -->|"start-restore-job (TargetTableName)"| NewDDB
```

---

## 3. Prerequisites

| Requirement | Specification & Competition Notes |
|---|---|
| **AWS Region** | **`us-east-1` (`N. Virginia`)** |
| **Account / Role Context** | `LabRole` or `HengHaTeamRole` (inspect IAM boundaries; check whether `AWSBackupDefaultServiceRole` exists) |
| **IAM Permissions Required** | RDS: `rds:ModifyDBInstance`, `rds:CreateDBSnapshot`, `rds:RestoreDBInstanceToPointInTime`, `rds:RestoreDBInstanceFromDBSnapshot`, `rds:DescribeDBSnapshots`; DynamoDB: `dynamodb:UpdateContinuousBackups`, `dynamodb:RestoreTableToPointInTime`, `dynamodb:CreateBackup`; AWS Backup: `backup:CreateBackupVault`, `backup:CreateBackupPlan`, `backup:CreateBackupSelection`, `backup:StartRestoreJob`, `backup:DescribeRestoreJob`, `iam:PassRole` |
| **Dependent Resources** | Existing RDS/Aurora instance, DynamoDB table (`FeedbackTable` / `cloudraiser-iot`), Private [DB Subnet Group](./database-subnet-groups.md) & `DB-SG` (for restored RDS targets!), and KMS CMK / AWS-managed key |
| **Local Tooling** | AWS CLI v2 (`aws --version`), `jq` |

---

## 4. AWS Console: Complete Implementation

### Part A: Configure RDS Automated Backups (`> 7` Days) & Perform PITR Restore
1. Open AWS Management Console, confirm Region = **`US East (N. Virginia) us-east-1`**.
2. Search **`RDS`** -> click **Databases** -> select your DB instance (e.g., `day1-postgres`) -> click **Modify**.
3. Scroll to **Additional configuration -> Backup**:
   - **Backup retention period**: Select **`14` days** *(Why: Must be strictly `> 7` for WSC2024 `F1`/`F2` marks; enables continuous S3 transaction log shipping for PITR)*.
   - **Backup window**: Choose an off-peak UTC window (e.g., `03:00–04:00` UTC).
   - **Copy tags to snapshots**: Check **Enabled** *(Ensures cost allocation & compliance tags carry to automated/manual snapshots)*.
   - Click **Continue** -> **Apply immediately** -> **Modify DB instance**.
4. **Take a Manual DB Snapshot** (pre-change safety checkpoint):
   - Select DB -> **Actions** -> **Take snapshot** -> enter **Snapshot name**: `day1-postgres-pre-migration` -> click **Take snapshot**.
5. **Execute RDS Point-in-Time Recovery (Non-Overwrite)**:
   - Select `day1-postgres` -> **Actions** -> **Restore to point in time**.
   - **Restore time**: Select **Latest restorable time** (last ~5 min S3 log ship) or **Custom date and time** (exact second before accidental deletion).
   - **DB instance identifier**: Enter a **new unique name** `day1-postgres-restored` *(Non-overwrite: RDS prevents reusing the live instance's name!)*.
   - **Connectivity**: Select your Private **DB subnet group** (`day1-postgres-subnets`), **Public access = `No`**, and attach your **real `DB-SG`** *(CRITICAL GOTCHA: RDS restore defaults to the VPC `default` SG unless you change it here!)*.
   - Click **Restore to point in time**.

### Part B: Enable DynamoDB PITR & Perform PITR Restore
1. Search **`DynamoDB`** -> click **Tables** -> select `FeedbackTable`.
2. Click the **Backups** tab.
3. Under **Point-in-time recovery (PITR)**, click **Edit**:
   - Check **Turn on point-in-time recovery**.
   - Set **Recovery period**: **`35` days** (or `1`–`35`) -> click **Save changes**.
4. **Restore DynamoDB Table via PITR (Non-Overwrite)**:
   - On **Backups** tab, click **Restore** next to PITR -> enter **New table name**: `FeedbackTable-pitr-restored` -> choose **Custom restore time** -> click **Restore**.
   - *Post-Restore Note*: Re-enable **Deletion protection**, **TTL**, **Streams**, and **Tags** on the newly restored table!

### Part C: AWS Backup Vault Governance & Non-Overwrite Restore (`WSC2024`)
1. Search **`AWS Backup`** -> in left navigation click **Backup vaults** -> **Create backup vault**:
   - **Backup vault name**: `prod-db-backup-vault`
   - **Encryption key**: Select your KMS CMK (or `aws/backup`) -> click **Create backup vault**.
2. Click **Backup plans** -> **Create backup plan** -> **Build a new plan**:
   - Name: `prod-db-daily-pitr-plan`.
   - Rule name: `daily-continuous-pitr`, **Backup vault**: `prod-db-backup-vault`, **Frequency**: `Daily`, check **Enable continuous backup for point-in-time recovery (PITR)**, **Retention**: **`14` days** (or `35` days).
   - Under **Resource assignments**, assign Role (`AWSBackupDefaultServiceRole` or `LabRole` if preconfigured) and select specific RDS / DynamoDB resources (or tag filter `backup=true`).
3. **Perform Non-Overwrite Restore From AWS Backup Vault**:
   - Go to **Backup vaults** -> click `prod-db-backup-vault` -> select the desired **Recovery point** -> click **Restore**.
   - **For RDS**: Select **Custom** restore time (if Continuous) or snapshot recovery point -> enter a **new DB instance identifier** (e.g., `day1-postgres-vault-restore`), verify Private **DB subnet group**, **Public access = No**, and **`DB-SG`** -> click **Restore backup**.
   - **For DynamoDB**: Enter a **New table name** (e.g., `FeedbackTable-vault-restore`), choose IAM restore role and encryption key -> click **Restore backup**.
   - Notice the original DB/table remains **100% untouched** during and after restore!

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Enforce `BackupRetentionPeriod > 7` (`14` Days) on RDS / Aurora

```bash
export AWS_REGION="us-east-1"
export DB_ID="day1-postgres"

# Enforce 14-day retention (> 7 mandatory for WSC2024 F1/F2) and tag copying
aws rds modify-db-instance \
  --db-instance-identifier "$DB_ID" \
  --backup-retention-period 14 \
  --preferred-backup-window "03:00-04:00" \
  --copy-tags-to-snapshot \
  --apply-immediately \
  --region $AWS_REGION

# For Provisioned Aurora Cluster (WSC2024 Day 2):
# aws rds modify-db-cluster --db-cluster-identifier day2-aurora-cluster --backup-retention-period 14 --apply-immediately --region $AWS_REGION
```
**What it does**: Sets automated backup retention to `14` days (enabling continuous transaction log shipping to S3 for PITR and satisfying `WSC2024 F1/F2 > 7` check).
**Expected output snippet**: JSON `DBInstance` object showing `"BackupRetentionPeriod": 14`.

### 5.2 Create Manual DB Snapshot & Inspect Latest Restorable PITR Time

```bash
SNAP_ID="${DB_ID}-manual-$(date -u +%Y%m%d%H%M)"

SNAP_ARN=$(aws rds create-db-snapshot \
  --db-instance-identifier "$DB_ID" \
  --db-snapshot-identifier "$SNAP_ID" \
  --tags Key=purpose,Value=pre-release Key=env,Value=prod \
  --region $AWS_REGION \
  --query "DBSnapshot.DBSnapshotArn" --output text)

aws rds wait db-snapshot-available --db-snapshot-identifier "$SNAP_ID" --region $AWS_REGION
echo "Captured SNAP_ARN=$SNAP_ARN"

# Check LatestRestorableTime for PITR
aws rds describe-db-instances \
  --db-instance-identifier "$DB_ID" \
  --query "DBInstances[0].{BackupDays:BackupRetentionPeriod,LatestRestorable:LatestRestorableTime}" \
  --region $AWS_REGION
```
**Expected output snippet**:
```json
{
    "BackupDays": 14,
    "LatestRestorable": "2026-12-27T07:35:00+00:00"
}
```

### 5.3 Execute RDS Point-in-Time Recovery (Non-Overwrite to New DB Instance)

```bash
RESTORED_DB_ID="${DB_ID}-pitr-restored"

aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier "$DB_ID" \
  --target-db-instance-identifier "$RESTORED_DB_ID" \
  --use-latest-restorable-time \
  --db-instance-class db.t3.micro \
  --db-subnet-group-name day1-postgres-subnets \
  --vpc-security-group-ids "$RDS_SG" \
  --no-publicly-accessible \
  --multi-az \
  --copy-tags-to-snapshot \
  --deletion-protection \
  --region $AWS_REGION

aws rds wait db-instance-available --db-instance-identifier "$RESTORED_DB_ID" --region $AWS_REGION
```
**What it does**: Creates a **brand-new** DB instance `$RESTORED_DB_ID` replayed from S3 snapshots + transaction logs without touching `$DB_ID`.
- `--use-latest-restorable-time` (or `--restore-time "2026-12-27T07:20:00Z"`): Targets either latest S3 log timestamp or exact second before incident.
- `--vpc-security-group-ids` & `--db-subnet-group-name`: **Crucial!** Explicitly preserves Private DB Subnets and `DB-SG` instead of reverting to the default security group!

### 5.4 Enable DynamoDB PITR (`FeedbackTable` / `cloudraiser-iot`) & Restore Non-Overwrite

```bash
DDB_TABLE="FeedbackTable"
RESTORED_DDB_TABLE="${DDB_TABLE}-pitr-restored"

# Enable DynamoDB continuous backups (PITR) with 35-day recovery window
aws dynamodb update-continuous-backups \
  --table-name "$DDB_TABLE" \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true,RecoveryPeriodInDays=35 \
  --region $AWS_REGION

# Verify PITR status & Earliest/LatestRestorableDateTime
aws dynamodb describe-continuous-backups --table-name "$DDB_TABLE" --region $AWS_REGION
```
**Expected output snippet**:
```json
{
    "ContinuousBackupsDescription": {
        "ContinuousBackupsStatus": "ENABLED",
        "PointInTimeRecoveryDescription": {
            "PointInTimeRecoveryStatus": "ENABLED",
            "RecoveryPeriodInDays": 35,
            "EarliestRestorableDateTime": "2026-12-27T07:30:00+00:00",
            "LatestRestorableDateTime": "2026-12-27T07:35:00+00:00"
        }
    }
}
```
```bash
# Restore DynamoDB table via PITR to a NEW table name (Non-Overwrite)
aws dynamodb restore-table-to-point-in-time \
  --source-table-name "$DDB_TABLE" \
  --target-table-name "$RESTORED_DDB_TABLE" \
  --use-latest-restorable-time \
  --region $AWS_REGION

aws dynamodb wait table-exists --table-name "$RESTORED_DDB_TABLE" --region $AWS_REGION
# Re-apply Deletion Protection on the restored table!
aws dynamodb update-table --table-name "$RESTORED_DDB_TABLE" --deletion-protection-enabled --region $AWS_REGION
```

### 5.5 AWS Backup Vault: Create Vault, Plan, Selection & Run Non-Overwrite Restore (`start-restore-job`)

```bash
VAULT_NAME="prod-db-backup-vault"
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BACKUP_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/service-role/AWSBackupDefaultServiceRole"

# 1. Create KMS-encrypted AWS Backup Vault
VAULT_ARN=$(aws backup create-backup-vault \
  --backup-vault-name "$VAULT_NAME" \
  --backup-vault-tags env=prod,owner=db-ops \
  --region $AWS_REGION \
  --query "BackupVaultArn" --output text)

# 2. List recovery points inside the vault and capture RecoveryPointArn
aws backup list-recovery-points-by-backup-vault \
  --backup-vault-name "$VAULT_NAME" \
  --query "RecoveryPoints[*].{Arn:RecoveryPointArn,Type:ResourceType,Status:Status,Created:CreationDate}" \
  --output table --region $AWS_REGION

# Suppose we capture RECOVERY_POINT_ARN for an RDS continuous/snapshot backup or DynamoDB backup:
RECOVERY_POINT_ARN="arn:aws:backup:us-east-1:${ACCOUNT_ID}:recovery-point:11112222-3333-4444-5555-666677778888"

# 3. Inspect original restore metadata first so we override cleanly
aws backup get-recovery-point-restore-metadata \
  --backup-vault-name "$VAULT_NAME" \
  --recovery-point-arn "$RECOVERY_POINT_ARN" \
  --region $AWS_REGION

# 4A. Non-Overwrite Restore of RDS from AWS Backup Vault -> NEW DBInstanceIdentifier
RESTORE_JOB_RDS=$(aws backup start-restore-job \
  --recovery-point-arn "$RECOVERY_POINT_ARN" \
  --iam-role-arn "$BACKUP_ROLE_ARN" \
  --resource-type RDS \
  --metadata '{"DBInstanceIdentifier":"day1-postgres-vault-restored","DBInstanceClass":"db.t3.micro","DBSubnetGroupName":"day1-postgres-subnets","PubliclyAccessible":"false","MultiAZ":"true","UseLatestRestorableTime":"true"}' \
  --copy-source-tags-to-restored-resource \
  --region $AWS_REGION \
  --query "RestoreJobId" --output text)

# 4B. Non-Overwrite Restore of DynamoDB from AWS Backup Vault -> NEW TargetTableName
# RESTORE_JOB_DDB=$(aws backup start-restore-job \
#   --recovery-point-arn "$DDB_RECOVERY_POINT_ARN" \
#   --iam-role-arn "$BACKUP_ROLE_ARN" \
#   --resource-type DynamoDB \
#   --metadata '{"TargetTableName":"FeedbackTable-vault-restored","EncryptionType":"KMS"}' \
#   --region $AWS_REGION \
#   --query "RestoreJobId" --output text)

# 5. Monitor Restore Job until COMPLETED
aws backup describe-restore-job --restore-job-id "$RESTORE_JOB_RDS" --region $AWS_REGION
```
**What it does**: Demonstrates end-to-end AWS Backup vault non-overwrite restore for both RDS (`DBInstanceIdentifier` must be a new name) and DynamoDB (`TargetTableName` must be a new name), capturing `$RESTORE_JOB_RDS` and auditing status until `COMPLETED`.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Backup & PITR subsystems are **continuous AWS-managed control-plane services** (no running instances to start/stop independently), governed by retention and deletion states:

| Lifecycle Action | RDS Automated Backups & PITR | DynamoDB PITR | AWS Backup Vault & Plans |
|---|---|---|---|
| **Enable** | Set `BackupRetentionPeriod` (`1`–`35`, **`14`** in competition) | `update-continuous-backups --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true` | `create-backup-vault` + `create-backup-plan` + `create-backup-selection` |
| **Pause / Stop** | Stopping a DB instance (`stop-db-instance`) pauses new automated snapshots while stopped, but **existing backups remain restorable** within retention | No pause state — runs continuously with zero table throttling | Suspend or update `create-backup-plan` schedule cron |
| **Disable** | Set `BackupRetentionPeriod = 0` (**WARNING**: deletes ALL automated backups for that DB immediately & blocks Read Replicas!) | `PointInTimeRecoveryEnabled=false` (**WARNING**: invalidates recovery window if not re-enabled; wait before re-enabling resets `EarliestRestorableDateTime`) | Delete backup selection / backup plan |
| **Restore (Non-Overwrite)** | `restore-db-instance-to-point-in-time` / `restore-db-instance-from-db-snapshot` -> creates **new** DB | `restore-table-to-point-in-time` -> creates **new** Table | `start-restore-job` -> creates **new** DB / Table |
| **Delete** | Automated backups auto-expire after `BackupRetentionPeriod` (or on DB delete unless `--no-delete-automated-backups`); Manual snapshots deleted via `delete-db-snapshot` | Existing On-Demand backups deleted via `delete-backup` | `delete-recovery-point` -> `delete-backup-vault` (blocked if Vault Lock is in Compliance mode!) |

---

## 7. Service-to-Service Integration

### Integration Architecture Diagram

```mermaid
flowchart LR
    subgraph Sources["Database Sources (us-east-1)"]
        RDS["RDS PostgreSQL / Provisioned Aurora (Retention = 14d)"]
        DDB["DynamoDB FeedbackTable / cloudraiser-iot (PITR Enabled)"]
    end

    subgraph Gov["Centralized Backup & Governance"]
        BackupSvc["AWS Backup Plan (Continuous PITR + Daily Schedule)"]
        VaultPrimary["Primary Vault (us-east-1 | KMS CMK)"]
        VaultDR["Cross-Region Vault (us-west-2 | Copy Action)"]
    end

    subgraph Alerting["Event Auditing & Monitoring"]
        EB["Amazon EventBridge (Backup Job State Change)"]
        SNS["Amazon SNS -> Ops Alerting"]
    end

    subgraph Restored["Non-Overwrite Verified Restore Targets"]
        NewDB["New RDS / New DynamoDB Table (Zero Prod Overwrite)"]
    end

    RDS --> BackupSvc
    DDB --> BackupSvc
    BackupSvc --> VaultPrimary
    VaultPrimary -->|"Encrypted Async Cross-Region Copy"| VaultDR
    BackupSvc -->|"FAILED / COMPLETED Events"| EB --> SNS
    VaultPrimary -->|"start-restore-job"| NewDB
```

### Integration 1: AWS Backup Centralized Protection for RDS + DynamoDB (`WSC2024 Day 1 & Day 2`)
- **Source -> Destination**: RDS (`day1-postgres`, `day2-aurora-cluster`) + DynamoDB (`FeedbackTable`, `cloudraiser-iot`) -> `prod-db-backup-vault`.
- **Purpose**: Unifies retention enforcement (`> 7` days), KMS vault encryption, cross-region replication, and audited non-overwrite restores across both relational and NoSQL databases under one IAM/compliance boundary.
- **IAM Permissions**: `AWSBackupDefaultServiceRole` (`AWSBackupServiceRolePolicyForBackup` + `AWSBackupServiceRolePolicyForRestores`).
- **CLI Setup**:
  ```bash
  aws backup create-backup-plan --backup-plan '{
    "BackupPlanName": "wsc-db-pitr-plan",
    "Rules": [{
      "RuleName": "DailyContinuousPITR14d",
      "TargetBackupVaultName": "prod-db-backup-vault",
      "ScheduleExpression": "cron(0 3 * * ? *)",
      "EnableContinuousBackup": true,
      "Lifecycle": {"DeleteAfterDays": 14}
    }]
  }' --region us-east-1
  ```

### Integration 2: Amazon EventBridge + SNS Alerting on Backup/Restore Job Failures
- **Source -> Destination**: AWS Backup Events (`aws.backup`) -> EventBridge Rule -> Amazon SNS Topic.
- **Purpose**: Immediately alerts engineers if any scheduled snapshot or PITR backup job fails (`FAILED`, `ABORTED`, `EXPIRED`) or if someone initiates an unexpected restore job (`RESTORE_JOB_STARTED`).
- **CLI Command**:
  ```bash
  aws events put-rule \
    --name "aws-backup-job-failure-alert" \
    --event-pattern '{"source":["aws.backup"],"detail-type":["Backup Job State Change","Restore Job State Change"],"detail":{"state":["FAILED","ABORTED","COMPLETED"]}}' \
    --region us-east-1

  aws events put-targets --rule "aws-backup-job-failure-alert" --targets "Id=1,Arn=$SNS_TOPIC_ARN" --region us-east-1
  ```

### Integration 3: Cross-Region Snapshot / Backup Copy for Regional Disaster Recovery
- **Source -> Destination**: `us-east-1` RDS Snapshot / AWS Backup Vault -> `us-west-2` Encrypted Snapshot / DR Vault.
- **Purpose**: Protects against a complete `us-east-1` regional outage or primary account compromise (especially when combined with cross-account Vault Copy).
- **CLI Command (RDS Encrypted Cross-Region Snapshot Copy)**:
  ```bash
  # Run inside destination region (us-west-2), specifying --source-region us-east-1!
  aws rds copy-db-snapshot \
    --source-db-snapshot-identifier "arn:aws:rds:us-east-1:123456789012:snapshot:${SNAP_ID}" \
    --target-db-snapshot-identifier "${SNAP_ID}-west2" \
    --source-region us-east-1 \
    --kms-key-id "$DR_KMS_KEY_ARN" \
    --region us-west-2
  ```

---

## 8. Security and Encryption

- **Encryption at Rest (Snapshots, Transaction Logs & Backup Vaults)**:
  - Automated RDS backups, manual snapshots, and S3 transaction logs inherit the source DB's KMS encryption key (`StorageEncrypted = true`). You **cannot** create an unencrypted snapshot from an encrypted DB, and copying an unencrypted snapshot while specifying `--kms-key-id` encrypts the copy (enabling migration from unencrypted -> encrypted!).
  - DynamoDB PITR encrypts continuous backups using the table's KMS key (AWS-owned, AWS-managed `aws/dynamodb`, or Customer-Managed CMK).
  - **AWS Backup Vault Encryption**: Each vault wraps snapshots/recovery points under a dedicated vault KMS key (`--encryption-key-arn`), adding independent cryptographic isolation from the source workload.
- **Encryption in Transit**: All RDS/Aurora snapshot transfers, transaction log shipping to S3, DynamoDB PITR streams, and AWS Backup cross-region vault copies occur over TLS-encrypted AWS internal networks.
- **Ransomware & Immutable Retention (Vault Lock + Deletion Protection)**:
  - Enable **AWS Backup Vault Lock** (`Compliance` mode after grace period) so even compromised `AdministratorAccess` credentials cannot delete recovery points prematurely.
  - Enable **Deletion Protection** on every source and restored database (`RDS` and `DynamoDB`).
- **Safe Non-Overwrite Cutover**: Restored databases retain separate endpoints/names—never grant automated scripts permission to bypass `DeletionProtection` and wipe live databases during restore testing.

### Security Checklist
- **[Mandatory]** Encrypt all RDS instances, Aurora clusters, DynamoDB tables, and AWS Backup Vaults at rest via KMS (`--storage-encrypted`, `SSE` enabled).
- **[Mandatory]** Retain **Non-Overwrite Restore** semantics—always restore to a new DB identifier or new DynamoDB table name, verify data integrity, then swap traffic cleanly.
- **[Mandatory]** Explicitly specify Private [DB Subnet Group](./database-subnet-groups.md), **`--no-publicly-accessible`**, and real **`DB-SG`** on every RDS PITR / Snapshot restore (never accept the restore default VPC security group!).
- **[Recommended]** Enable **Deletion Protection** on both source and newly restored RDS/DynamoDB targets immediately after restore.
- **[Recommended]** Enable **Copy Tags to Snapshots** (`--copy-tags-to-snapshot`) and AWS Backup `--copy-source-tags-to-restored-resource` so governance tags persist after recovery.
- **[Optional]** Configure **AWS Backup Vault Lock** (WORM compliance) and **Cross-Account Vault Copy** to isolate backup recovery points from primary account compromise.
- **[Competition-Specific]** Set **`BackupRetentionPeriod > 7`** (explicitly **`14`** days) on RDS PostgreSQL (`WSC2024 Day 1 F1`) and Provisioned Aurora (`WSC2024 Day 2 F2`), AND enable **PITR / Backup** on DynamoDB `FeedbackTable` (`WSC2024 Day 1 D1`).

---

## 9. Monitoring

### Key Telemetry & Audit Signals
| Signal / Source | What It Tracks | Actionable Alert |
|---|---|---|
| **RDS `LatestRestorableTime`** (`describe-db-instances`) | Most recent transaction log timestamp safely archived in S3 | Should trail current UTC time by **`<= 5–10` minutes**; larger gaps indicate log-shipping stalls |
| **DynamoDB `PointInTimeRecoveryStatus`** | Confirms continuous backup pipeline is `ENABLED` | Alert via AWS Config (`dynamodb-pitr-enabled`) if disabled |
| **AWS Backup `NumberOfBackupJobsFailed` / `NumberOfRestoreJobsFailed`** (`AWS/Backup`) | Backup & restore health across all DBs | Alarm `> 0` over 1 period -> SNS notification |
| **AWS Backup `NumberOfCopyJobsFailed`** | Cross-region/cross-account DR copy health | Alarm `> 0` -> investigate destination KMS permissions |
| **RDS Event Categories `backup` & `restoration`** | Snapshot creation, completion, PITR start/finish | Subscribe to SNS via `create-event-subscription` |
| **AWS CloudTrail** | `ModifyDBInstance`, `DeleteDBSnapshot`, `UpdateContinuousBackups`, `StartRestoreJob`, `DeleteRecoveryPoint` | Immediate SIEM/SNS alert on any deletion of snapshots or disabling of PITR! |

---

## 10. Verification

### Console Checks
1. **RDS -> Databases -> `<DB_ID>` -> Maintenance & backups**:
   - **Automated backups**: **`Enabled (<14> days)`**, **Latest restorable time** within last `5–10` minutes.
   - **Snapshots**: Manual snapshot shows **Status = `Available`** and **Encrypted = `Yes`**.
2. **DynamoDB -> Tables -> `FeedbackTable` -> Backups**:
   - **Point-in-time recovery**: **`On`**, recovery period **`35 days`**, Earliest & Latest restorable timestamps populated.
3. **AWS Backup -> Jobs -> Restore jobs**:
   - **Status = `Completed`**, restored resource identifier matches non-overwrite target name (`day1-postgres-vault-restored` / `FeedbackTable-vault-restored`).

### CLI Verification Script

```bash
export AWS_REGION="us-east-1"

# 1. Verify RDS BackupRetentionPeriod > 7 (WSC2024 F1/F2) & LatestRestorableTime
aws rds describe-db-instances \
  --db-instance-identifier day1-postgres \
  --query "DBInstances[0].{Id:DBInstanceIdentifier,RetentionDays:BackupRetentionPeriod,LatestPITR:LatestRestorableTime,DelProt:DeletionProtection,Encrypted:StorageEncrypted}" \
  --output json --region $AWS_REGION

# 2. Verify Aurora Cluster Retention > 7 (WSC2024 Day 2 F2)
# aws rds describe-db-clusters --db-cluster-identifier day2-aurora-cluster --query "DBClusters[0].{Id:DBClusterIdentifier,RetentionDays:BackupRetentionPeriod,LatestPITR:LatestRestorableTime,DelProt:DeletionProtection}" --region $AWS_REGION

# 3. Verify DynamoDB PITR & Backups (WSC2024 Day 1 D1)
aws dynamodb describe-continuous-backups --table-name FeedbackTable --region $AWS_REGION
aws dynamodb list-backups --table-name FeedbackTable --region $AWS_REGION

# 4. Verify Restored Non-Overwrite DB / Table Contains Expected Data
# Check item count on restored DynamoDB table:
aws dynamodb describe-table --table-name FeedbackTable-pitr-restored \
  --query "Table.{Name:TableName,Status:TableStatus,Items:ItemCount,DelProt:DeletionProtectionEnabled}" --region $AWS_REGION
```
**Expected Output**: `RetentionDays` = `14` (`> 7`), `LatestPITR` populated within ~5 mins, DynamoDB `PointInTimeRecoveryStatus` = `"ENABLED"`, and restored non-overwrite table/DB contains historical rows while original remains intact.

---

## 11. Troubleshooting

### Case 1: RDS PITR Restore Succeeds, But Application Cannot Connect (`Timeout`)
- **Symptom**: `restore-db-instance-to-point-in-time` finishes (`available`), yet app/SSM connection times out on TCP `5432`/`3306`.
- **Diagnosis**: **Default Parameter/Security Group Trap!** `restore-db-instance-to-point-in-time` reverts `--vpc-security-group-ids` to the VPC `default` SG (and `--db-parameter-group-name` to `default.*`) unless explicitly passed!
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier "$RESTORED_DB_ID" --query "DBInstances[0].{SGs:VpcSecurityGroups[*].VpcSecurityGroupId,ParamGroup:DBParameterGroups[0].DBParameterGroupName,Public:PubliclyAccessible}" --region us-east-1
  ```
- **Root Cause**: Restored instance launched with the VPC `default` SG blocking app tier access (and missing custom `rds.force_ssl` parameter group).
- **Fix**: Run `modify-db-instance --db-instance-identifier $RESTORED_DB_ID --vpc-security-group-ids $RDS_SG --db-parameter-group-name $CUSTOM_PG --apply-immediately`.
- **Verification**: `nc -zv <RESTORED_ENDPOINT> 5432` succeeds immediately from private app subnet.

### Case 2: AWS Backup `start-restore-job` Fails With `InvalidParameterValueException` or `AccessDeniedException`
- **Symptom**: `aws backup start-restore-job` fails immediately or transitions to `FAILED` in `describe-restore-job`.
- **Diagnosis**: Either the `--metadata` JSON keys didn't match the exact schema required by `RDS`/`DynamoDB`, the target `DBInstanceIdentifier` / `TargetTableName` already exists (**violating non-overwrite rule!**), or the IAM role lacks KMS/RDS/DynamoDB restore permissions.
- **Diagnostic Commands**:
  ```bash
  aws backup describe-restore-job --restore-job-id "$RESTORE_JOB_RDS" --query "{Status:Status,StatusMessage:StatusMessage}" --region us-east-1
  aws backup get-recovery-point-restore-metadata --backup-vault-name "$VAULT_NAME" --recovery-point-arn "$RECOVERY_POINT_ARN" --region us-east-1
  ```
- **Root Cause**: Reusing the existing DB/table name (`already exists`), malformed metadata JSON strings (`"true"` vs `true`—note AWS Backup metadata map values MUST all be JSON strings!), or missing `kms:CreateGrant`/`iam:PassRole` on restore IAM role.
- **Fix**: Run `get-recovery-point-restore-metadata` to inspect exact keys, ensure **all metadata values are strings**, supply a **brand-new non-existing target identifier**, and confirm `AWSBackupDefaultServiceRole` (or role with `AWSBackupServiceRolePolicyForRestores`) is passed.
- **Verification**: `describe-restore-job` progresses `PENDING` -> `RUNNING` -> `COMPLETED`.

### Case 3: Restored RDS Database Performs Slowly Right After PITR / Snapshot Restore
- **Symptom**: `day1-postgres-restored` is `available`, but first analytical `SELECT` queries show `200ms+` `ReadLatency` spikes.
- **Diagnosis**: **EBS Snapshot Lazy Loading!** Restored RDS volumes hydrate asynchronously from S3 in the background; reading un-hydrated blocks fetches them synchronously from S3 on demand.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name ReadLatency --dimensions Name=DBInstanceIdentifier,Value="$RESTORED_DB_ID" --start-time $(date -u -d '10 minutes ago' +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) --period 60 --statistics Average --region us-east-1
  ```
- **Root Cause**: Uninitialized blocks still streaming from S3 during initial queries.
- **Fix**: Pre-warm critical hot tables right after restore by running a sequential full-table scan (`SELECT COUNT(*) FROM critical_table;` or `pg_prewarm`) before shifting live production traffic onto the restored endpoint!
- **Verification**: `ReadLatency` drops below `5ms` after pre-warming completes.

### Case 4: `WSC2024` Grader Deducts Mark on `F1` / `F2` (`RDS backup retention > 7 days`)
- **Symptom**: Automated Score Events / Marking Rubric shows `0.00` on `F1` (Day 1) or `F2` (Day 2) even though RDS automated backups are enabled!
- **Diagnosis**: `BackupRetentionPeriod` was left at the default `7` days (or `1` day).
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --query "DBInstances[*].{Id:DBInstanceIdentifier,Days:BackupRetentionPeriod}" --region us-east-1
  aws rds describe-db-clusters --query "DBClusters[*].{Id:DBClusterIdentifier,Days:BackupRetentionPeriod}" --region us-east-1
  ```
- **Root Cause**: Grader evaluates strictly `BackupRetentionPeriod > 7`.
- **Fix**: Set `--backup-retention-period 14 --apply-immediately` on BOTH the RDS DB Instance (Day 1) and Provisioned Aurora DB Cluster (Day 2).
- **Verification**: Output confirms `Days: 14`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
| Cost Component | Free Allowance | Billed Portion & Cost Trap |
|---|---|---|
| **RDS Automated Backups** | **100% of total provisioned DB storage** per region free (while DB instance exists!) | Exceeding allocated DB storage (e.g., high-churn WAL logs + 35d retention on a 20 GB DB using 80 GB backup storage) bills **`$0.095/GB-month`** (`us-east-1`) |
| **RDS Manual Snapshots** | Shares the free backup allowance **only while the source DB exists** | Orphaned manual snapshots after deleting DB instances bill **`$0.095/GB-month`** forever! |
| **DynamoDB PITR** | None | **`$0.20/GB-month`** based on current table size + local secondary indexes (NOT affected by `1` vs `35` days setting!) |
| **AWS Backup Storage** | None | Warm storage (`$0.05/GB-month` EFS/EBS, `$0.10/GB-month` DynamoDB, `$0.095/GB-month` RDS) + Cross-Region copy data transfer |
| **Restored Test Databases** | None | Leaving `*-pitr-restored` RDS instances running doubles compute/storage bills (`[CR]` risk!) — clean up immediately after verification! |

### Dependency-Ordered Safe Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Remove restored test RDS instance & test DynamoDB table (after verifying cutover / test)
aws rds modify-db-instance --db-instance-identifier day1-postgres-pitr-restored --no-deletion-protection --apply-immediately --region $AWS_REGION
aws rds delete-db-instance --db-instance-identifier day1-postgres-pitr-restored --skip-final-snapshot --region $AWS_REGION
aws rds wait db-instance-deleted --db-instance-identifier day1-postgres-pitr-restored --region $AWS_REGION

aws dynamodb update-table --table-name FeedbackTable-pitr-restored --no-deletion-protection-enabled --region $AWS_REGION
aws dynamodb delete-table --table-name FeedbackTable-pitr-restored --region $AWS_REGION

# 2. Delete temporary manual RDS snapshots (when no longer required)
aws rds delete-db-snapshot --db-snapshot-identifier "$SNAP_ID" --region $AWS_REGION

# 3. Clean up AWS Backup Recovery Points -> Selections -> Plan -> Vault (for sandbox cleanup only)
# aws backup delete-recovery-point --backup-vault-name "$VAULT_NAME" --recovery-point-arn "$RECOVERY_POINT_ARN" --region $AWS_REGION
# aws backup delete-backup-vault --backup-vault-name "$VAULT_NAME" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **THE `> 7` DAY RULE (`WSC2024 F1` & `F2` = `2.00` Easy Marks!)**: Never leave `BackupRetentionPeriod` at `1` or `7`! Set **`--backup-retention-period 14`** on Day 1 PostgreSQL RDS and Day 2 Provisioned Aurora Cluster!
- **DynamoDB Backup (`WSC2024 Day 1 D1` = `1.00` Mark)**: Enable PITR (`update-continuous-backups`) on `FeedbackTable` right after creation!
- **Non-Overwrite Restore Reflex**: Always supply a **NEW** `--target-db-instance-identifier`, `--target-table-name`, or AWS Backup `--metadata` target name—never expect AWS to overwrite a corrupted live database in place.
- **Restored RDS Security Group Gotcha**: When restoring RDS via PITR or Snapshot or AWS Backup, ALWAYS verify **`VpcSecurityGroups`**, **`DBSubnetGroupName`**, and **`PubliclyAccessible = false`** so the restored DB doesn't silently attach to the VPC `default` SG!
- **Rapid One-Liners**:
  ```bash
  # Enforce 14-day RDS backups (>7 rule)
  aws rds modify-db-instance --db-instance-identifier <DB_ID> --backup-retention-period 14 --apply-immediately --region us-east-1

  # Enable DynamoDB PITR
  aws dynamodb update-continuous-backups --table-name <TABLE> --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true --region us-east-1

  # RDS Non-Overwrite PITR Restore
  aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier <SRC> --target-db-instance-identifier <NEW_DB> --use-latest-restorable-time --db-subnet-group-name <SUB_GRP> --vpc-security-group-ids <SG_ID> --no-publicly-accessible --region us-east-1
  ```

---

## 14. Official References

- [Introduction to Backups for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Restoring a DB Instance to a Specified Time (RDS PITR)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)
- [Point-in-Time Recovery for Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html)
- [Restoring an Amazon RDS Database Using AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/rds-restore.html)
- [Restoring an Amazon DynamoDB Table Using AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/dynamodb-restore.html)
- [AWS CLI v2 Reference — `restore-db-instance-to-point-in-time`](https://docs.aws.amazon.com/cli/latest/reference/rds/restore-db-instance-to-point-in-time.html)
- [AWS CLI v2 Reference — `start-restore-job`](https://docs.aws.amazon.com/cli/latest/reference/backup/start-restore-job.html)

---

**Related Docs**: [Amazon RDS](./amazon-rds.md) | [Amazon Aurora](./amazon-aurora.md) | [Amazon DynamoDB](./amazon-dynamodb.md) | [RDS Multi-AZ](./rds-multi-az.md) | [Database Subnet Groups](./database-subnet-groups.md)
