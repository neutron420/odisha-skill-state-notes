# WSC2024 TP53 Day 2 (Healthcare IoT): Verification & Marking Checklist

## 1. Automated Day 2 Pre-Evaluation Script

```bash
export AWS_REGION="us-east-1"

# 1. Verify NO Security Group allows SSH (22) or 0.0.0.0/0 on protected SGs!
aws ec2 describe-security-groups --filters "Name=ip-permission.from-port,Values=22" --region $AWS_REGION --query "SecurityGroups[*].GroupId"
aws ec2 describe-security-groups --filters "Name=ip-permission.cidr,Values=0.0.0.0/0" --region $AWS_REGION --query "SecurityGroups[*].{ID:GroupId,Name:GroupName}"

# 2. Verify Kinesis Stream = 1 shard + KMS encrypted
aws kinesis describe-stream-summary --stream-name bp-monitoring-stream --region $AWS_REGION --query "StreamDescriptionSummary.{Shards:OpenShardCount,Encryption:EncryptionType}"

# 3. Verify DynamoDB cloudraiser-iot + TTL
aws dynamodb describe-table --table-name cloudraiser-iot --region $AWS_REGION --query "Table.{Status:TableStatus,DelProt:DeletionProtectionEnabled,SSE:SSEDescription.Status}"
aws dynamodb describe-time-to-live --table-name cloudraiser-iot --region $AWS_REGION

# 4. Verify Aurora & Redshift (Provisioned, Backup > 7d, DelProt)
aws rds describe-db-clusters --db-cluster-identifier day2-aurora-cluster --region $AWS_REGION --query "DBClusters[0].{Status:Status,BackupDays:BackupRetentionPeriod,DelProt:DeletionProtection,Mode:EngineMode}"
aws redshift describe-clusters --cluster-identifier day2-redshift --region $AWS_REGION --query "Clusters[0].{Status:ClusterStatus,NodeType:NodeType,Encrypted:Encrypted}"

# 5. Verify ECS Fargate >= 2 running tasks + Container Insights
aws ecs describe-clusters --clusters day2-ecs-cluster --include SETTINGS --region $AWS_REGION --query "clusters[0].settings"
aws ecs describe-services --cluster day2-ecs-cluster --services day2-bp-svc --region $AWS_REGION --query "services[0].{Running:runningCount,Desired:desiredCount,LaunchType:launchType}"

# 6. Verify GuardDuty + Tags + Finding Export
aws guardduty list-publishing-destinations --detector-id <DETECTOR_ID> --region $AWS_REGION

# 7. Verify Live API & Web Service
curl -s "https://<API_URL>/get_value?id=01"
curl -s "https://<CF_OR_ALB_URL>/"
```

---

## 2. Complete `37.00`-Mark Checklist
- [ ] **No EKS**, **No Aurora Serverless**, **No Redshift Serverless**, **No SSH port 22**
- [ ] **No `0.0.0.0/0` inbound** on internal/EC2/DB/ECS SGs (use CloudFront Managed Prefix List on ALB if applicable)
- [ ] **Kinesis Data Stream** (`1` shard, KMS encrypted) -> **Kinesis Data Analytics** (RCF, tagged) -> **`cloudraiser-iot`** (48h TTL, SSE, Deletion Protection) + **Provisioned Redshift**
- [ ] **Provisioned Aurora** (`id, val1..val10`), Deletion Protection ON, Backup retention `14` days (`>7`)
- [ ] **API Gateway** tagged + X-Ray Active (`POST /post_data`, `GET /get_value?id=`), **Lambda** tagged
- [ ] **`stub1.zip` ECS Fargate Service**: Container Insights ON, `awslogs` ON, AutoScaling `>= 2` tasks, **ECR** immutable tags + lifecycle + resource policy + VPC endpoint
- [ ] **ALB** (Access Logs ON) -> **CloudFront** -> **WAF**
- [ ] **GuardDuty** enabled + tagged + **S3 Finding Export** configured
- [ ] **S3** Versioning + Encryption + Lifecycle; **VPC** tagged + Flow Logs + S3 & DynamoDB Gateway Endpoints
- [ ] **CodeBuild + CodeDeploy + CodePipeline (Manual Approval)** green; **CloudWatch Alarm** active
