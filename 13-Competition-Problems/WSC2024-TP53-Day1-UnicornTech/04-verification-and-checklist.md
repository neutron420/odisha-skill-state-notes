# WSC2024 TP53 Day 1 (UnicornTech): Verification, Troubleshooting & Checklist

## 1. Pre-Evaluation Verification Commands

```bash
export AWS_REGION="us-east-1"

# Verify DynamoDB FeedbackTable item count & hygiene
aws dynamodb describe-table --table-name FeedbackTable --query 'Table.{Status:TableStatus,ItemCount:ItemCount,DelProt:DeletionProtectionEnabled,SSE:SSEDescription.Status}' --region $AWS_REGION
aws dynamodb list-backups --table-name FeedbackTable --region $AWS_REGION

# Verify RDS PostgreSQL status, deletion protection, backup >= 14 days, CloudWatch log exports
aws rds describe-db-instances --db-instance-identifier day1-postgres --query 'DBInstances[0].{Status:DBInstanceStatus,BackupDays:BackupRetentionPeriod,DelProt:DeletionProtection,Logs:EnabledCloudwatchLogsExports}' --region $AWS_REGION

# Verify SSM Parameter Store parameters populated automatically (DO NOT edit manually!)
aws ssm describe-parameters --region $AWS_REGION --query 'Parameters[*].{Name:Name,Tier:Tier,LastMod:LastModifiedDate}' --output table

# Verify VPC Peering, Endpoints, and Flow Logs
aws ec2 describe-vpc-peering-connections --region $AWS_REGION --query 'VpcPeeringConnections[*].{Id:VpcPeeringConnectionId,Status:Status.Code}'
aws ec2 describe-vpc-endpoints --region $AWS_REGION --query 'VpcEndpoints[*].{Id:VpcEndpointId,Service:ServiceName,Type:VpcEndpointType,State:State}'
aws ec2 describe-flow-logs --region $AWS_REGION --query 'FlowLogs[*].{Id:FlowLogId,Resource:ResourceId,Status:FlowLogStatus}'
```

---

## 2. Day 1 Troubleshooting Matrix

| Symptom | Likely Root Cause | Fix |
|---|---|---|
| Lambda times out writing to `FeedbackTable` | Lambda bound to `Data-Ingestion-VPC` lacks DynamoDB Gateway Endpoint or NAT | Attach **DynamoDB Gateway Endpoint** to `Data-Ingestion-VPC` route table! |
| `DataProcessingAPP` cannot connect to RDS | Missing bidirectional VPC Peering route OR `RDS-SG` missing port `5432` from `Data-Processing-VPC` CIDR/SG | Verify peering route in BOTH route tables + TCP `5432` inbound on `RDS-SG` |
| `DataExtractionAPP` fails writing Parameter Store | Missing IAM `ssm:PutParameter` on task/instance role OR private subnet lacks `ssm` endpoint/NAT | Use `game-ecs-role` / `game-ec2-profile` + NAT or `ssm` Interface Endpoint |
| `0` marks on `Batch` / `Scheduler` / `Pipeline` | Built EC2 cron only instead of AWS Batch + EventBridge Scheduler + CodePipeline | Configure AWS Batch job execution + EventBridge Scheduler + CodePipeline with Manual Approval |

---

## 3. Day 1 Final Scoring Checklist (`29.00` Marks)
- [ ] **No new VPCs created**; IGWs unmodified; exact 3 VPC names intact
- [ ] **Single Lambda** inside `Data-Ingestion-VPC`; API Gateway tagged, X-Ray active, WAF attached, endpoint submitted to Cloud Raiser
- [ ] **`FeedbackTable`** encrypted, deletion protection ON, tagged, backup/PITR enabled
- [ ] **RDS PostgreSQL** (NOT serverless), table `DataProcessingAPP` created, deletion protection ON, backup retention `> 7` days (`14`), logs exported
- [ ] **`DataProcessingAPP` & `DataExtractionAPP`** unmodified binaries running via AWS Batch / ECS on schedule (`EventBridge Scheduler`)
- [ ] **SSM Parameter Store** Intelligent-Tiering enabled; values flowing automatically without manual tampering
- [ ] **VPC Peering**, **VPC Flow Logs**, **ECR Endpoint + Immutable Tags + Resource Policy**, **S3 Lifecycle + Versioning + Encryption**, **CodePipeline (Manual Approval) + CodeDeploy** all green
- [ ] **Cost Ratio `0.2 <= [CR] <= 1.0`** (no idle oversized EC2/RDS!)
