# WSC2024 TP53 Day 2 (Healthcare IoT): Console & CLI Implementation

## Step 1: S3 Hygiene Bucket, GuardDuty + Finding Export, & VPC Endpoints

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export ASSET_BUCKET="wsc2024-day2-assets-${ACCOUNT_ID}"

# 1. Create S3 Bucket with Encryption, Versioning, Lifecycle (2.00 marks!), & Tags
aws s3api create-bucket --bucket $ASSET_BUCKET --region $AWS_REGION
aws s3api put-public-access-block --bucket $ASSET_BUCKET --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket $ASSET_BUCKET --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-bucket-versioning --bucket $ASSET_BUCKET --versioning-configuration Status=Enabled
aws s3api put-bucket-lifecycle-configuration --bucket $ASSET_BUCKET --lifecycle-configuration '{"Rules":[{"ID":"Transition30d","Filter":{"Prefix":""},"Status":"Enabled","Transitions":[{"Days":30,"StorageClass":"STANDARD_IA"}]}]}'

# Download stub1.zip safely without modifying source bucket
mkdir -p ~/day2-assets && cd ~/day2-assets
aws s3 sync s3://tp53-day2-game-assets-2024 . --region $AWS_REGION
aws s3 sync . "s3://${ASSET_BUCKET}/assets/"

# 2. Enable GuardDuty + Tag Detector + Configure Finding Export to S3 (with KMS Key!)
GD_KEY_ARN=$(aws kms create-key --description "GuardDuty Findings KMS Key" --region $AWS_REGION --query 'KeyMetadata.Arn' --output text)
# Ensure KMS Key Policy grants guardduty.amazonaws.com kms:GenerateDataKey
DETECTOR_ID=$(aws guardduty create-detector --enable --finding-publishing-frequency FIFTEEN_MINUTES --tags env=day2 --region $AWS_REGION --query 'DetectorId' --output text)
# Add S3 bucket policy permitting guardduty.amazonaws.com PutObject + GetBucketLocation, then:
aws guardduty create-publishing-destination --detector-id $DETECTOR_ID --destination-type S3 \
  --destination-properties "DestinationArn=arn:aws:s3:::${ASSET_BUCKET},KmsKeyArn=${GD_KEY_ARN}" --region $AWS_REGION

# 3. VPC Tagging, Flow Logs, S3 + DynamoDB Gateway Endpoints, ECR Interface Endpoints
aws ec2 create-tags --resources $VPC_ID --tags Key=env,Value=day2 Key=Name,Value=day2-vpc --region $AWS_REGION
aws ec2 create-flow-logs --resource-type VPC --resource-ids $VPC_ID --traffic-type ALL \
  --log-destination-type s3 --log-destination "arn:aws:s3:::${ASSET_BUCKET}/vpc-flow-logs/" --region $AWS_REGION

aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.us-east-1.s3 --route-table-ids $PRIV_RT --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.us-east-1.dynamodb --route-table-ids $PRIV_RT --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Interface --service-name com.amazonaws.us-east-1.ecr.api --subnet-ids $PRIV_SUB_A $PRIV_SUB_B --security-group-ids $VPCE_SG --private-dns-enabled --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Interface --service-name com.amazonaws.us-east-1.ecr.dkr --subnet-ids $PRIV_SUB_A $PRIV_SUB_B --security-group-ids $VPCE_SG --private-dns-enabled --region $AWS_REGION
```

---

## Step 2: Kinesis Data Stream (1 Shard Encrypted) + DynamoDB `cloudraiser-iot` (48h TTL)

```bash
# 1. Kinesis Data Stream (Provisioned, Shard=1, KMS Encrypted)
aws kinesis create-stream --stream-name bp-monitoring-stream --shard-count 1 \
  --stream-mode-details StreamMode=PROVISIONED --region $AWS_REGION
aws kinesis wait stream-exists --stream-name bp-monitoring-stream --region $AWS_REGION
aws kinesis start-stream-encryption --stream-name bp-monitoring-stream --encryption-type KMS --key-id alias/aws/kinesis --region $AWS_REGION

# 2. DynamoDB Table 'cloudraiser-iot' (Partition Key: No [S], SSE, DelProt, TTL=48h!)
aws dynamodb create-table \
  --table-name cloudraiser-iot \
  --attribute-definitions AttributeName=No,AttributeType=S \
  --key-schema AttributeName=No,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --sse-specification Enabled=true \
  --deletion-protection-enabled \
  --tags Key=env,Value=day2 --region $AWS_REGION
aws dynamodb wait table-exists --table-name cloudraiser-iot --region $AWS_REGION

# Enable TTL (attribute name e.g. 'ttl' storing epoch seconds = now + 48*3600 = 172800)
aws dynamodb update-time-to-live --table-name cloudraiser-iot \
  --time-to-live-specification "Enabled=true,AttributeName=ttl" --region $AWS_REGION
```

### Kinesis Data Analytics (`RANDOM_CUT_FOREST`)
1. Create Kinesis Data Analytics (SQL Legacy or Studio/Flink) application consuming `bp-monitoring-stream` -> **tag the application** (`B2` = `1.00` mark!).
2. Apply AWS `RANDOM_CUT_FOREST` anomaly SQL template over `(systolic, diastolic)` computing `ANOMALY_SCORE`:
   ```sql
   CREATE OR REPLACE STREAM "TEMP_STREAM" (
      "no" VARCHAR(64),
      "systolic" DOUBLE,
      "diastolic" DOUBLE,
      "ANOMALY_SCORE" DOUBLE
   );
   CREATE OR REPLACE PUMP "STREAM_PUMP" AS INSERT INTO "TEMP_STREAM"
   SELECT STREAM "no", "systolic", "diastolic", "ANOMALY_SCORE"
   FROM TABLE(
      RANDOM_CUT_FOREST(
         CURSOR(SELECT STREAM "no", "systolic", "diastolic" FROM "SOURCE_SQL_STREAM_001"),
         100, 256, 100000, 1
      )
   );
   ```
3. Route anomalies via Lambda destination/output stream -> write `{No, Systolic, Diastolic, Score, ttl: int(time.time()) + 172800}` to `cloudraiser-iot` AND deliver historical anomaly records via Kinesis Data Firehose -> S3 -> **Provisioned Redshift** (`COPY`).

---

## Step 3: Provisioned Amazon Aurora & Provisioned Amazon Redshift (NO Serverless!)

```bash
# 1. Aurora MySQL/PostgreSQL Provisioned Cluster (BackupRetentionPeriod=14 > 7, DeletionProtection=true)
aws rds create-db-subnet-group --db-subnet-group-name day2-aurora-subnets \
  --db-subnet-group-description "Private Aurora Subnets" --subnet-ids $DB_SUB_A $DB_SUB_B --region $AWS_REGION

aws rds create-db-cluster --db-cluster-identifier day2-aurora-cluster \
  --engine aurora-mysql --master-username admin --master-user-password "<STRONG_PW>" \
  --db-subnet-group-name day2-aurora-subnets --vpc-security-group-ids $AURORA_SG \
  --backup-retention-period 14 --deletion-protection --storage-encrypted --region $AWS_REGION

aws rds create-db-instance --db-instance-identifier day2-aurora-writer \
  --db-cluster-identifier day2-aurora-cluster --db-instance-class db.t3.medium \
  --engine aurora-mysql --region $AWS_REGION

# 2. Provisioned Redshift Cluster (Smallest single dc2.large / ra3.xlplus node matching Cost Ratio)
aws redshift create-cluster-subnet-group --cluster-subnet-group-name day2-rs-subnets \
  --description "Private Redshift Subnets" --subnet-ids $DB_SUB_A $DB_SUB_B --region $AWS_REGION
aws redshift create-cluster --cluster-identifier day2-redshift --node-type dc2.large --number-of-nodes 1 \
  --master-username rsadmin --master-user-password "<STRONG_PW>" \
  --cluster-subnet-group-name day2-rs-subnets --vpc-security-group-ids $RS_SG \
  --no-publicly-accessible --encrypted --region $AWS_REGION
```

Create the Enterprise Operation table in Aurora:
```sql
CREATE TABLE IF NOT EXISTS enterprise_ops (
    id VARCHAR(64) PRIMARY KEY,
    val1 VARCHAR(255), val2 VARCHAR(255), val3 VARCHAR(255), val4 VARCHAR(255), val5 VARCHAR(255),
    val6 VARCHAR(255), val7 VARCHAR(255), val8 VARCHAR(255), val9 VARCHAR(255), val10 VARCHAR(255)
);
```
Notice how `POST /post_data` updates a specific column dynamically (`{"id": "01", "column": "val1", "value": "456"}` -> whitelist `column` against `val1..val10` before `INSERT ... ON DUPLICATE KEY UPDATE` to avoid SQLi!), and `GET /get_value?id=01` queries that row and returns the exact 11-key JSON object!

---

## Step 4: Containerize `stub1.zip` -> ECR -> ECS Fargate (`>= 2` tasks) -> ALB (Access Logs) -> CloudFront + WAF -> CI/CD

1. **ECR Repository**: `IMMUTABLE` tags, Resource Policy restricting to account/ECS role, Lifecycle Policy (`untagged` expire 7 days). Build `stub1.zip` on `linux/amd64` Amazon Linux 2 base image (`--platform linux/amd64`) and push.
2. **ALB + Access Logs**: Create ALB in Public Subnets, create S3 bucket policy permitting ELB Account ID `127311923021` (`us-east-1` ELB service account!) to write `AWSLogs/<ACCOUNT_ID>/*`, and enable `access_logs.s3.enabled=true` on the ALB (`B2` = `1.00` mark!).
3. **ECS Fargate Service**: Cluster with `containerInsights=enabled`, Task Definition with `awslogs`, `desired-count 2`, Application Auto Scaling `min-capacity 2`, `max-capacity 4` (`D2` = `2.50` marks + `A2` = `1.00` + `F2` = `1.00`!).
4. **CloudFront + WAF**: Point CloudFront distribution at ALB DNS (`E2` = `0.50`) and attach Regional/CloudFront WAF Web ACL (`C2`/`B2`).
5. **CloudWatch Alarms**: Create ALB 5XX / Target Response Time alarms (`D2` = `1.00`).
6. **CodeBuild + CodeDeploy + CodePipeline**: Create ECS Blue-Green or Rolling deployment pipeline with a **Manual Approval stage** (`B2` + `C2` = `2.00` marks!).
