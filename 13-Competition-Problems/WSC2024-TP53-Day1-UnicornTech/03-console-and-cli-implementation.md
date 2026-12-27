# WSC2024 TP53 Day 1 (UnicornTech): Console & CLI Implementation

> Complete step-by-step execution plan in **`us-east-1`** preserving the 3 existing VPCs and preconfigured `game-*` IAM roles.

---

## Step 1: Inventory Existing VPCs, Subnets, Route Tables & Download Game Assets

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

# 1. Inspect the 3 pre-existing VPCs & subnets (DO NOT create new VPCs or alter IGWs!)
aws ec2 describe-vpcs --region $AWS_REGION --query "Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,Name:Tags[?Key=='Name']|[0].Value}" --output table
aws ec2 describe-subnets --region $AWS_REGION --query "Subnets[*].{SubnetId:SubnetId,VpcId:VpcId,Cidr:CidrBlock,AZ:AvailabilityZone,Name:Tags[?Key=='Name']|[0].Value}" --output table
aws ec2 describe-route-tables --region $AWS_REGION --output table

# 2. Download Day 1 Game Assets safely (DO NOT modify source bucket!)
mkdir -p ~/day1-assets && cd ~/day1-assets
aws s3 sync s3://tp53-day1-game-assets-2024 . --region $AWS_REGION
ls -la
cat config.ini

# 3. Create your private S3 backup bucket (Versioning + Encryption + Lifecycle) and upload copies
MY_BUCKET="wsc2024-day1-assets-${ACCOUNT_ID}"
aws s3api create-bucket --bucket $MY_BUCKET --region $AWS_REGION
aws s3api put-public-access-block --bucket $MY_BUCKET --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
aws s3api put-bucket-encryption --bucket $MY_BUCKET --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-bucket-versioning --bucket $MY_BUCKET --versioning-configuration Status=Enabled
aws s3api put-bucket-lifecycle-configuration --bucket $MY_BUCKET --lifecycle-configuration '{"Rules":[{"ID":"Archive30d","Filter":{"Prefix":""},"Status":"Enabled","Transitions":[{"Days":30,"StorageClass":"STANDARD_IA"}]}]}'
aws s3 sync . "s3://${MY_BUCKET}/game-assets/"
```

---

## Step 2: Networking — VPC Peering, Endpoints & VPC Flow Logs

```bash
# Replace placeholders with actual IDs from Step 1
# INGEST_VPC, PROC_VPC, EXTRACT_VPC and their route tables & CIDRs

# 1. Create & Accept VPC Peering (Ingestion <-> Processing, Processing <-> Extraction)
PCX_1_2=$(aws ec2 create-vpc-peering-connection --vpc-id $INGEST_VPC --peer-vpc-id $PROC_VPC --region $AWS_REGION --query 'VpcPeeringConnection.VpcPeeringConnectionId' --output text)
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX_1_2 --region $AWS_REGION

PCX_2_3=$(aws ec2 create-vpc-peering-connection --vpc-id $PROC_VPC --peer-vpc-id $EXTRACT_VPC --region $AWS_REGION --query 'VpcPeeringConnection.VpcPeeringConnectionId' --output text)
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX_2_3 --region $AWS_REGION

# Add bidirectional Peering routes to Route Tables of both VPCs!
aws ec2 create-route --route-table-id $INGEST_RT --destination-cidr-block $PROC_CIDR --vpc-peering-connection-id $PCX_1_2 --region $AWS_REGION
aws ec2 create-route --route-table-id $PROC_RT --destination-cidr-block $INGEST_CIDR --vpc-peering-connection-id $PCX_1_2 --region $AWS_REGION
aws ec2 create-route --route-table-id $PROC_RT --destination-cidr-block $EXTRACT_CIDR --vpc-peering-connection-id $PCX_2_3 --region $AWS_REGION
aws ec2 create-route --route-table-id $EXTRACT_RT --destination-cidr-block $PROC_CIDR --vpc-peering-connection-id $PCX_2_3 --region $AWS_REGION

# 2. Add Gateway Endpoints (S3 & DynamoDB) + ECR Interface Endpoints (ecr.api & ecr.dkr)
aws ec2 create-vpc-endpoint --vpc-id $INGEST_VPC --service-name com.amazonaws.us-east-1.dynamodb --route-table-ids $INGEST_RT --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $PROC_VPC --service-name com.amazonaws.us-east-1.dynamodb --route-table-ids $PROC_RT --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $PROC_VPC --service-name com.amazonaws.us-east-1.s3 --route-table-ids $PROC_RT --region $AWS_REGION

aws ec2 create-vpc-endpoint --vpc-id $PROC_VPC --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.ecr.api --subnet-ids $PROC_SUB_A $PROC_SUB_B \
  --security-group-ids $PROC_VPCE_SG --private-dns-enabled --region $AWS_REGION
aws ec2 create-vpc-endpoint --vpc-id $PROC_VPC --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.ecr.dkr --subnet-ids $PROC_SUB_A $PROC_SUB_B \
  --security-group-ids $PROC_VPCE_SG --private-dns-enabled --region $AWS_REGION

# 3. Enable VPC Flow Logs on all 3 VPCs -> CloudWatch Log Group
aws logs create-log-group --log-group-name /vpc/day1-flow-logs --region $AWS_REGION
# (Using flow logs IAM role or S3 destination)
aws ec2 create-flow-logs --resource-type VPC --resource-ids $INGEST_VPC $PROC_VPC $EXTRACT_VPC \
  --traffic-type ALL --log-destination-type s3 --log-destination "arn:aws:s3:::${MY_BUCKET}/vpc-flow-logs/" --region $AWS_REGION
```

---

## Step 3: Databases — DynamoDB `FeedbackTable` & RDS PostgreSQL (`DataProcessingAPP`)

```bash
# 1. Create DynamoDB Table 'FeedbackTable' (id: S HASH, message: S RANGE)
aws dynamodb create-table \
  --table-name FeedbackTable \
  --attribute-definitions AttributeName=id,AttributeType=S AttributeName=message,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH AttributeName=message,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --sse-specification Enabled=true \
  --deletion-protection-enabled \
  --tags Key=env,Value=day1 Key=project,Value=unicorntech \
  --region $AWS_REGION

aws dynamodb wait table-exists --table-name FeedbackTable --region $AWS_REGION
aws dynamodb update-continuous-backups --table-name FeedbackTable --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true --region $AWS_REGION

# 2. Create RDS DB Subnet Group in Data-Processing-VPC & PostgreSQL RDS (NON-SERVERLESS!)
aws rds create-db-subnet-group \
  --db-subnet-group-name day1-postgres-subnets \
  --db-subnet-group-description "Subnets in Data-Processing-VPC" \
  --subnet-ids $PROC_SUB_A $PROC_SUB_B --region $AWS_REGION

aws rds create-db-instance \
  --db-instance-identifier day1-postgres \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --allocated-storage 20 \
  --storage-type gp3 \
  --storage-encrypted \
  --db-name unicorndb \
  --master-username postgres \
  --master-user-password "<DB_PASSWORD>" \
  --vpc-security-group-ids $RDS_SG \
  --db-subnet-group-name day1-postgres-subnets \
  --backup-retention-period 14 \
  --deletion-protection \
  --no-publicly-accessible \
  --enable-cloudwatch-logs-exports '["postgresql","upgrade"]' \
  --region $AWS_REGION

aws rds wait db-instance-available --db-instance-identifier day1-postgres --region $AWS_REGION
RDS_ENDPOINT=$(aws rds describe-db-instances --db-instance-identifier day1-postgres --query 'DBInstances[0].Endpoint.Address' --output text --region $AWS_REGION)
```

Connect from a compute instance (via SSM) inside `Data-Processing-VPC` and execute the **exact required DDL**:
```sql
CREATE TABLE IF NOT EXISTS DataProcessingAPP (
    id SERIAL PRIMARY KEY,
    message VARCHAR(255)
);
```

---

## Step 4: Stage 1 — Single VPC-Bound Lambda + API Gateway + WAF + X-Ray

1. **Lambda (`Data-Ingestion-VPC`)**:
   - Write Python handler parsing `POST` body (`id`, `message` — inspect Cloud Raiser payload format on first event or API docs in assets) and calling `dynamodb.Table('FeedbackTable').put_item(...)`.
   - Attach **preconfigured role `game-lambda-role`**, bind `--vpc-config SubnetIds=$INGEST_SUB_A,$INGEST_SUB_B,SecurityGroupIds=$LAMBDA_SG`, enable `--tracing-config Mode=Active`.
2. **API Gateway + WAF**:
   - Create Regional REST API, attach `AWS_PROXY` to the single Lambda, deploy `prod` stage, enable **Active X-Ray Tracing** and **Tags**.
   - Create **AWS WAFv2** Regional Web ACL with Managed Rules (`AWSManagedRulesCommonRuleSet`) + Rate Limit rule (`aws wafv2 associate-web-acl` -> API Gateway stage ARN).
   - Submit the API Gateway Invoke URL into Cloud Raiser **Inputs**!

---

## Step 5: Stages 2 & 3 — Containerizing `DataProcessingAPP` & `DataExtractionAPP`, ECR, ECS / AWS Batch, EventBridge Scheduler, SSM Parameter Store & CI/CD

1. **SSM Parameter Store (`Intelligent-Tiering`)**:
   - Verify/enable Parameter Store **Intelligent-Tiering** in **Systems Manager -> Parameter Store -> Settings** (required for `F1` 1.00 mark!).
2. **Configure `config.ini` & Build Docker Images**:
   - Update `config.ini` with `FeedbackTable`, `$RDS_ENDPOINT`, DB credentials, and SSM Parameter Store target parameters (keep binaries `DataProcessingAPP` and `DataExtractionAPP` **100% unmodified**!).
   - Build x86 Amazon Linux 2 Docker images (`FROM public.ecr.aws/amazonlinux/amazonlinux:2`), push to **Amazon ECR** (`IMMUTABLE` tags + Resource Policy + Lifecycle Policy).
3. **Run Stages 2 & 3 via AWS Batch + ECS + EventBridge Scheduler**:
   - Deploy **AWS Batch** Compute Environment (`FARGATE` or `EC2` inside `Data-Processing-VPC` / `Data-Extraction-VPC`) + Job Queue + Job Definitions (`A1` + `B1` = `2.00` marks!) AND/OR **ECS Service** (`E1` = `0.50` marks).
   - Trigger via **EventBridge Scheduler** (`game-scheduler-role`) every 1–2 minutes (`B1` = `0.50` marks) so anomalous codes continuously flow `API Gateway -> Lambda -> FeedbackTable -> DataProcessingAPP -> RDS DataProcessingAPP -> DataExtractionAPP -> SSM Parameter Store`.
4. **CI/CD Pipeline**:
   - Create **CodePipeline** (`game-codepipeline-role`) + **CodeDeploy** (`game-codedeploy-role`) for the Lambda/app code with a **Manual Approval stage** (`B1` + `C1` = `1.50` marks)!
