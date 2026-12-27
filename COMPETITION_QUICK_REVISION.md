# Competition Quick Revision & Timed Exam Playbook

> Fast-access field manual for live timed AWS competition rounds (no AI allowed).

---

## 1. Golden Rules During a Timed Round
1. **Region First**: Verify `us-east-1` (`N. Virginia`) in BOTH AWS Console top-right bar AND CLI (`aws configure set region us-east-1` or `--region us-east-1`).
2. **Inspect Pre-Built IAM Roles First**: Check `LabRole` (IndiaSkills/AWS Academy) or `HengHaTeamRole` / `game-*` roles (WSC2024). Never waste time creating IAM roles if a restriction says "No IAM changes beyond LabRole" or pre-created `game-*` roles already exist.
3. **Never Modify Source Asset Buckets or Binaries**: Download `s3://tp53-day1-game-assets-2024` or `s3://tp53-day2-game-assets-2024` locally, copy to **your own versioned/encrypted/lifecycle bucket**, and leave binaries untouched.
4. **Never Manually Edit Scored DB / SSM Outputs**: Only let your pipeline/services write to `FeedbackTable`, `DataProcessingAPP`, `cloudraiser-iot`, or Parameter Store.
5. **Check Marking Scheme "Free Marks" Before Submitting** (see checklist below!).

---

## 2. 60-Second Rapid CLI Verification Commands

```bash
# 1. Verify account, caller identity, and region
aws sts get-caller-identity
aws configure get region

# 2. Inventory existing VPCs, Subnets, Route Tables, IGWs
aws ec2 describe-vpcs --query "Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,Name:Tags[?Key=='Name']|[0].Value}" --output table
aws ec2 describe-subnets --query "Subnets[*].{SubnetId:SubnetId,VpcId:VpcId,Cidr:CidrBlock,AZ:AvailabilityZone,Name:Tags[?Key=='Name']|[0].Value}" --output table
aws ec2 describe-route-tables --output table

# 3. Check Security Groups for forbidden 0.0.0.0/0 SSH (Port 22)
aws ec2 describe-security-groups --filters "Name=ip-permission.from-port,Values=22" "Name=ip-permission.cidr,Values=0.0.0.0/0" --query "SecurityGroups[*].{GroupId:GroupId,Name:GroupName}" --output table

# 4. Verify S3 Bucket Hygiene (Encryption, Versioning, Lifecycle, Public Access, Tags)
aws s3api get-bucket-encryption --bucket <BUCKET_NAME>
aws s3api get-bucket-versioning --bucket <BUCKET_NAME>
aws s3api get-bucket-lifecycle-configuration --bucket <BUCKET_NAME>
aws s3api get-public-access-block --bucket <BUCKET_NAME>
aws s3api get-bucket-tagging --bucket <BUCKET_NAME>

# 5. Verify DynamoDB (Encryption, Deletion Protection, PITR/Backup, TTL, Tags)
aws dynamodb describe-table --table-name <TABLE_NAME> --query "Table.{Status:TableStatus,DeletionProtection:DeletionProtectionEnabled,SSE:SSEDescription,Billing:BillingModeSummary}"
aws dynamodb describe-time-to-live --table-name <TABLE_NAME>

# 6. Verify RDS / Aurora (Deletion Protection, Backup Retention > 7, Logs)
aws rds describe-db-instances --query "DBInstances[*].{ID:DBInstanceIdentifier,Engine:Engine,Status:DBInstanceStatus,BackupDays:BackupRetentionPeriod,DelProt:DeletionProtection,MultiAZ:MultiAZ}" --output table
```

---

## 3. Marking Scheme "Easy Marks" Checklist (Derived from WSC2024 Rubric)

Check EVERY box below before calling a task done:

### Cost & Sustainability
- [ ] **Cost Ratio `[CR] <= 1.0`**: Right-sized EC2/RDS/ECS/Redshift; zero unused NAT Gateways/ALBs/idle instances.
- [ ] **S3 Lifecycle Policy**: Enabled on every S3 bucket you own (e.g., transition `assets/` or backups after `30` days).
- [ ] **ECR Lifecycle Policy**: Enabled on every ECR repo (expire untagged / old images).
- [ ] **SSM Parameter Store**: **Intelligent-Tiering** enabled (`--tier Intelligent-Tiering`) if used.
- [ ] **RDS Backup Retention**: Set `> 7` days (use `14` days for bi-weekly sufficiency + F1/F2 sustainability marks).
- [ ] **GuardDuty**: Enabled + **Tagged** + **Finding Export (S3)** enabled (`F2` = 2.00 marks!).
- [ ] **Mandatory Tags**: Tag **VPC**, **Lambda**, **API Gateway**, **DynamoDB**, **Kinesis Analytics**, **GuardDuty**, **S3** (`env`, `owner`, `Name`).

### Security
- [ ] **S3 Default Encryption** enabled (`SSE-S3` or `SSE-KMS`).
- [ ] **DynamoDB Encryption** & **Deletion Protection** enabled.
- [ ] **RDS Deletion Protection** enabled & **Config/Audit Logs** exported to CloudWatch.
- [ ] **Kinesis Data Streams** KMS encryption enabled + provisioned `1` shard (if specified).
- [ ] **No SSH (`22`)** and **No `0.0.0.0/0`** on private/backend Security Groups (use **SSM Session Manager**).
- [ ] **AWS WAF** attached to ALB / API Gateway / CloudFront.
- [ ] **ECR Resource Policy** & **Immutable Image Tags (`IMMUTABLE`)** enabled.
- [ ] **CodePipeline** includes a **Manual Approval** stage (`0.50` marks/day!).

### Reliability & Performance
- [ ] **VPC Flow Logs** enabled (`ACCEPT`/`ALL` to CloudWatch Logs or S3).
- [ ] **VPC Endpoints** created: **S3 Gateway**, **DynamoDB Gateway**, **ECR Interface (`ecr.api`, `ecr.dkr`)**.
- [ ] **ALB Access Logs** enabled -> S3 bucket (with proper ELB Regional Account bucket policy).
- [ ] **ECS Fargate**: **Container Insights** enabled + Task Definition **`awslogs`** driver enabled + AutoScaling **min tasks `>= 2`**.
- [ ] **API Gateway Active X-Ray Tracing** enabled.
- [ ] **DynamoDB TTL** enabled (`48 hours` = `172800` seconds for `cloudraiser-iot`).
- [ ] **CloudWatch Alarms** active + linked to **SNS** notifications.

---

## 4. State-Level Module 2 S3 Path Derivation Formula

Given components:
- Region: `us-east-1`
- Bucket: `public-assets-<org>`
- Folder: `mywebsite`
- Object: `package` + `.zip`

**Standard S3 Path-Style URL**:
```text
https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip
```
*(Legacy global path-style: `https://s3.amazonaws.com/public-assets-<org>/mywebsite/package.zip` — regional form `s3.us-east-1.amazonaws.com` is the modern AWS standard).*

**Static Website Hosting Endpoint (`us-east-1`)**:
```text
http://state-static-<competitor-id>.s3-website-us-east-1.amazonaws.com
```
*(Note: S3 Website Hosting uses `http://` and `.s3-website-us-east-1.amazonaws.com`, NOT `s3.us-east-1.amazonaws.com`!)*

---

## 5. Zero-Clue Troubleshooting Reflexes (Day 3 Survival Guide)

1. **EC2 Unreachable / Timeout**: Route Table (`0.0.0.0/0 -> IGW/NAT`) -> Subnet Public/Private -> NACL inbound + ephemeral `1024-65535` outbound -> SG inbound -> OS firewall/service listening.
2. **EKS Node `NotReady`**: Check `kubectl describe node`, EC2 IAM Node Role (`AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`), VPC CNI (`aws-node` pods), SG on port `443`/ephemeral to cluster SG, or `kubelet` status via SSM.
3. **S3 `403 AccessDenied`**: Check **both** IAM Role policy AND Bucket Policy (explicit `Deny`?), **Block Public Access** settings, KMS Key Policy (`kms:Decrypt`/`kms:GenerateDataKey` if SSE-KMS), and Bucket Ownership (`BucketOwnerEnforced`).
4. **CloudFront `403`**: Check S3 Origin type (REST API endpoint for OAC, NOT Website endpoint!), OAC attached, Bucket Policy allows `cloudfront.amazonaws.com` with `AWS:SourceArn` matching distribution ARN, and `DefaultRootObject` set to `index.html`.
5. **Lambda in VPC Can't Reach DynamoDB/S3/Internet**: Lambda ENI gets NO public IP! Add S3/DynamoDB **VPC Gateway Endpoints** to Lambda's route table, or place Lambda in a **private subnet routing `0.0.0.0/0` to a NAT Gateway**.
6. **CodePipeline / CodeDeploy Failure**: Check CodeBuild/CodeDeploy IAM Service Role, `buildspec.yml` / `appspec.yml` path & indentation, artifact S3 bucket KMS permissions, EC2 `codedeploy-agent` status (`systemctl status codedeploy-agent`), and target group health check grace period.
