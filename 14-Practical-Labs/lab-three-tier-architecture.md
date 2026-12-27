# Practical 6: Complete Three-Tier Web Architecture

> **End-to-End Production Blueprint**: `Internet -> Route 53 -> Application Load Balancer (Public Subnets) -> EC2 Auto Scaling Group (Private App Subnets) -> RDS PostgreSQL Multi-AZ (Private DB Subnets) + NAT Gateway + S3/DynamoDB Endpoints + CloudWatch + KMS`.

---

## 1. Full Multi-AZ Three-Tier Architecture Diagram

```mermaid
flowchart TB
    User["Internet Users"] -->|"DNS + HTTPS 443"| R53["Amazon Route 53 (Alias A Record)"]
    R53 --> IGW["Internet Gateway"]
    subgraph VPC["Production VPC (10.10.0.0/16, us-east-1)"]
        IGW --> ALB["Application Load Balancer (Public Subnets 1a & 1b | ALB-SG: 443/80)"]
        NAT["NAT Gateway (Public Subnet 1a)"] --> IGW
        subgraph AZ1["Availability Zone us-east-1a"]
            App1["EC2 ASG Instance 1 (Private App 10.10.11.0/24 | App-SG: 8080 from ALB-SG)"]
            DB1["RDS Primary (Private DB 10.10.21.0/24 | DB-SG: 5432 from App-SG)"]
        end
        subgraph AZ2["Availability Zone us-east-1b"]
            App2["EC2 ASG Instance 2 (Private App 10.10.12.0/24 | App-SG: 8080 from ALB-SG)"]
            DB2["RDS Synchronous Standby (Private DB 10.10.22.0/24 | Multi-AZ)"]
        end
        ALB -->|"HTTP 8080"| App1 & App2
        App1 & App2 -->|"TCP 5432"| DB1
        DB1 -.->|"Sync Replication"| DB2
        App1 & App2 -.->|"0.0.0.0/0 Outbound"| NAT
    end
    App1 & App2 -->|"S3 Gateway Endpoint"| S3["Amazon S3 (ALB Logs, Assets, Backups)"]
    App1 & App2 -.->|"Logs & Metrics"| CW["CloudWatch + SNS Alarms"]
```

---

## 2. Strict Creation Order (Why Sequence Matters)

1. **Network Layer**: VPC (`enableDnsSupport` + `enableDnsHostnames`) -> 6 Subnets (2 Public, 2 Private App, 2 Private DB) -> IGW -> Public RT -> NAT Gateway -> Private App RT (`0.0.0.0/0 -> NAT`) -> Private DB RT (`local` ONLY) -> S3 Gateway Endpoint -> VPC Flow Logs.
2. **Security Layer (Least Privilege Chaining)**:
   - `ALB-SG`: Inbound `443`/`80` from `0.0.0.0/0` (attached to WAF if required).
   - `App-SG`: Inbound `8080` **only from `ALB-SG`** (NO SSH `22`!).
   - `DB-SG`: Inbound `5432` **only from `App-SG`**.
3. **IAM & Encryption Layer**:
   - Customer-managed KMS Key (optional or AWS-managed `aws/rds` & `aws/ebs`).
   - EC2 IAM Role + Instance Profile (`AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`, least-privilege S3/Secrets Manager read).
4. **Database Tier (Create BEFORE App Tier so App knows DB endpoint!)**:
   - Create **DB Subnet Group** containing `Private DB 1a` & `Private DB 1b`.
   - Create **RDS PostgreSQL** (`--multi-az`, `--no-publicly-accessible`, `--storage-encrypted`, `--deletion-protection`, `--backup-retention-period 14`, `--enable-cloudwatch-logs-exports '["postgresql","upgrade"]'`).
   - Store DB credentials safely in **AWS Secrets Manager** (or SSM SecureString).
5. **Load Balancing Tier**:
   - Create **Target Group** (`--target-type instance`, HTTP port `8080`, health check path `/health`, deregistration delay `30s`).
   - Create **ALB** in both **Public Subnets** with `ALB-SG`, enable **ALB Access Logs** to versioned/encrypted S3 bucket, configure HTTP/HTTPS Listener -> forward to Target Group.
6. **Compute & Scaling Tier**:
   - Create **Launch Template** (AMI AL2023, `t3.micro`/`t3.small`, `EC2AppInstanceProfile`, `App-SG`, encrypted `gp3` EBS, `HttpTokens=required`, User Data starting web app on `8080` + `/health`).
   - Create **Auto Scaling Group** spanning `Private App 1a` & `Private App 1b`, `Min=2`, `Max=6`, `HealthCheckType=ELB`, attach Target Group, attach **Target Tracking Scaling Policy** (e.g., `ALBRequestCountPerTarget` or CPU `60%`).
7. **DNS & Monitoring Tier**:
   - Route 53 Alias `A` record -> ALB DNS name.
   - CloudWatch Alarms on `HTTPCode_ELB_5XX_Count`, `UnHealthyHostCount`, RDS `CPUUtilization`/`FreeStorageSpace` -> SNS Topic.

---

## 3. Core AWS CLI Build Snippet (ALB + ASG + RDS Multi-AZ)

```bash
export AWS_REGION="us-east-1"

# 1. DB Subnet Group & RDS Multi-AZ PostgreSQL (Private, Encrypted, 14-day backup, Deletion Protection ON)
aws rds create-db-subnet-group \
  --db-subnet-group-name prod-db-subnets \
  --db-subnet-group-description "Private DB Subnets across 2 AZs" \
  --subnet-ids $DB_SUB_A $DB_SUB_B --region $AWS_REGION

aws rds create-db-instance \
  --db-instance-identifier prod-postgres-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --allocated-storage 20 \
  --storage-type gp3 \
  --storage-encrypted \
  --master-username appadmin \
  --master-user-password "<STRONG_SECRET_FROM_SECRETS_MANAGER>" \
  --vpc-security-group-ids $DB_SG \
  --db-subnet-group-name prod-db-subnets \
  --multi-az \
  --no-publicly-accessible \
  --backup-retention-period 14 \
  --deletion-protection \
  --enable-cloudwatch-logs-exports '["postgresql","upgrade"]' \
  --region $AWS_REGION

# 2. Target Group & ALB
TG_ARN=$(aws elbv2 create-target-group --name prod-app-tg --protocol HTTP --port 8080 \
  --vpc-id $VPC_ID --target-type instance \
  --health-check-path "/health" --health-check-interval-seconds 15 \
  --region $AWS_REGION --query 'TargetGroups[0].TargetGroupArn' --output text)

ALB_ARN=$(aws elbv2 create-load-balancer --name prod-web-alb --subnets $PUB_SUB_A $PUB_SUB_B \
  --security-groups $ALB_SG --scheme internet-facing --type application \
  --region $AWS_REGION --query 'LoadBalancers[0].LoadBalancerArn' --output text)

aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN --region $AWS_REGION

# 3. Launch Template & Auto Scaling Group across Private App Subnets
aws ec2 create-launch-template --launch-template-name prod-app-lt --region $AWS_REGION \
  --launch-template-data "{
    \"ImageId\":\"${AMI_ID}\",
    \"InstanceType\":\"t3.micro\",
    \"IamInstanceProfile\":{\"Name\":\"EC2AppInstanceProfile\"},
    \"SecurityGroupIds\":[\"${APP_SG}\"],
    \"MetadataOptions\":{\"HttpTokens\":\"required\",\"HttpEndpoint\":\"enabled\"},
    \"BlockDeviceMappings\":[{\"DeviceName\":\"/dev/xvda\",\"Ebs\":{\"VolumeSize\":8,\"VolumeType\":\"gp3\",\"Encrypted\":true}}]
  }"

aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name prod-app-asg \
  --launch-template LaunchTemplateName=prod-app-lt,Version='$Latest' \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "${PRIV_SUB_A},${PRIV_SUB_B}" \
  --target-group-arns $TG_ARN \
  --health-check-type ELB --health-check-grace-period 180 \
  --region $AWS_REGION
```

---

## 4. Verification & Common Three-Tier Pitfalls
- **Verify Target Health**: `aws elbv2 describe-target-health --target-group-arn $TG_ARN`. All targets must show `State: healthy`.
- **Pitfall 1 (`502 Bad Gateway` / `504 Gateway Timeout`)**: App SG missing inbound rule from `ALB-SG` on port `8080`, or app bound to `127.0.0.1` instead of `0.0.0.0:8080`.
- **Pitfall 2 (ALB returns `503` / Targets `unhealthy`)**: `/health` path returns non-200 (e.g., 302 redirect or 404), OR ASG `HealthCheckGracePeriod` is too short so ASG terminates instances before User Data finishes booting!
- **Pitfall 3 (App cannot reach RDS)**: `DB-SG` missing inbound TCP `5432` from `App-SG`, or RDS accidentally put in public subnet/wrong VPC.
- **Pitfall 4 (DB Read Bottleneck during Analytics)**: Keep Multi-AZ for Primary HA, and add an **RDS Read Replica** routing read-only analytics away from OLTP writes (`District M2 B01/B09`, `State M1 S1-01/S1-09`)!
