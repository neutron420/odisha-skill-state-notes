# Practical 8: Complete Container Architecture (`ECR -> ECS -> Fargate -> ALB -> CloudWatch`)

> **End-to-End Container Deployment**: Building a Docker image, pushing to a hardened **Amazon ECR** repository (immutable tags, scan-on-push, lifecycle policy, resource policy), configuring an **ECS Cluster with Container Insights**, registering a **Fargate Task Definition** (Execution Role vs Task Role + `awslogs`), deploying an **ECS Service with Auto Scaling (`>= 2` tasks)** behind an **ALB**, and verifying health & logs.

---

## 1. Architecture Diagram

```mermaid
flowchart LR
    Client["Client Browser"] -->|"HTTP/HTTPS"| ALB["Application Load Balancer (Public Subnets | Access Logs ON)"]
    ALB -->|"Target Type: ip (awsvpc)"| Task1["Fargate Task 1 (Private Subnet 1a | ENI + SG)"]
    ALB -->|"Target Type: ip (awsvpc)"| Task2["Fargate Task 2 (Private Subnet 1b | ENI + SG)"]
    Task1 & Task2 -->|"Task Role: App DynamoDB / S3 Calls"| AWSData["DynamoDB / S3 (via VPC Endpoints)"]
    ExecRole["Task Execution Role"] -.->|"Pull Image (ECR Endpoints / NAT)"| ECR["Amazon ECR (Immutable Tags + Lifecycle)"]
    ExecRole -.->|"Push Container Stdout/Stderr"| CW["CloudWatch Logs + Container Insights"]
```

### Critical Role Distinction (`Execution Role` vs `Task Role`)
- **Task Execution Role (`ecsTaskExecutionRole` / `game-ecs-execution-role`)**: Used by the **ECS/Fargate infrastructure agent** to pull container images from ECR, decrypt secrets from Secrets Manager/SSM at startup, and ship container logs to CloudWatch Logs.
- **Task Role (`game-ecs-role`)**: Used by **your application code running inside the container** (e.g., `stub1` querying DynamoDB `cloudraiser-iot`!). Never put application DynamoDB/S3 permissions in the Execution Role alone!

---

## 2. Step-by-Step Implementation (CLI + Console Principles)

### Step 1: Build Docker Image (`linux/amd64` / `x86_64`) & Push to Hardened ECR
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export REPO_NAME="odisha-web-app"

# Create ECR Repository with Immutable Image Tags + Scan on Push + AES256/KMS Encryption
aws ecr create-repository \
  --repository-name $REPO_NAME \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --encryption-configuration encryptionType=AES256 \
  --region $AWS_REGION

# Add Lifecycle Policy (Expire untagged images after 7 days — WSC2024 A2 requirement!)
aws ecr put-lifecycle-policy --repository-name $REPO_NAME --region $AWS_REGION --lifecycle-policy-text '{
  "rules": [{
    "rulePriority": 1,
    "description": "Expire untagged images after 7 days",
    "selection": {"tagStatus": "untagged", "countType": "sinceImagePushed", "countUnit": "days", "countNumber": 7},
    "action": {"type": "expire"}
  }]
}'

# Authenticate Docker, build x86_64 image, tag with version (never overwrite :latest with IMMUTABLE!), and push
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
docker build --platform linux/amd64 -t ${REPO_NAME}:v1.0.0 .
docker tag ${REPO_NAME}:v1.0.0 ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${REPO_NAME}:v1.0.0
docker push ${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${REPO_NAME}:v1.0.0
```

### Step 2: Create ECS Cluster with Container Insights + CloudWatch Log Group
```bash
aws ecs create-cluster \
  --cluster-name odisha-fargate-cluster \
  --settings name=containerInsights,value=enabled \
  --region $AWS_REGION

aws logs create-log-group --log-group-name /ecs/odisha-web-app --region $AWS_REGION
aws logs put-retention-policy --log-group-name /ecs/odisha-web-app --retention-in-days 14 --region $AWS_REGION
```

### Step 3: Register Fargate Task Definition (`awsvpc`, Logging Enabled)
```bash
cat > task-def.json << EOF
{
  "family": "odisha-web-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::${ACCOUNT_ID}:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::${ACCOUNT_ID}:role/OdishaAppTaskRole",
  "containerDefinitions": [
    {
      "name": "web",
      "image": "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${REPO_NAME}:v1.0.0",
      "essential": true,
      "portMappings": [{"containerPort": 8080, "protocol": "tcp"}],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/odisha-web-app",
          "awslogs-region": "${AWS_REGION}",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
EOF
aws ecs register-task-definition --cli-input-json file://task-def.json --region $AWS_REGION
```

### Step 4: Create ALB Target Group (`--target-type ip`!) & ECS Service with Auto Scaling (`>= 2` tasks)
> **CRITICAL**: Fargate uses `awsvpc` networking, so the ALB Target Group MUST use **`--target-type ip`** (NOT `instance`)!

```bash
TG_ARN=$(aws elbv2 create-target-group --name ecs-web-tg --protocol HTTP --port 8080 \
  --vpc-id $VPC_ID --target-type ip --health-check-path "/health" \
  --region $AWS_REGION --query 'TargetGroups[0].TargetGroupArn' --output text)

# Attach Listener on existing ALB (or create ALB in Public Subnets)
aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN --region $AWS_REGION

# Create ECS Service in Private Subnets (needs NAT Gateway OR ECR Interface + S3 Gateway Endpoints!)
aws ecs create-service \
  --cluster odisha-fargate-cluster \
  --service-name odisha-web-svc \
  --task-definition odisha-web-task \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[${PRIV_SUB_A},${PRIV_SUB_B}],securityGroups=[${ECS_SG}],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=${TG_ARN},containerName=web,containerPort=8080" \
  --region $AWS_REGION

# Register Service Auto Scaling (Min=2, Max=6 -> meets WSC2024 D2 >=2 tasks rule!)
aws application-autoscaling register-scalable-target \
  --service-namespace ecs --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/odisha-fargate-cluster/odisha-web-svc \
  --min-capacity 2 --max-capacity 6 --region $AWS_REGION

aws application-autoscaling put-scaling-policy \
  --service-namespace ecs --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/odisha-fargate-cluster/odisha-web-svc \
  --policy-name cpu-target-tracking --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 65.0,
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ECSServiceAverageCPUUtilization"},
    "ScaleInCooldown": 60, "ScaleOutCooldown": 60
  }' --region $AWS_REGION
```

---

## 3. Verification & Troubleshooting Stopped ECS Tasks

```bash
aws ecs describe-services --cluster odisha-fargate-cluster --services odisha-web-svc --query 'services[0].events[0:5]' --region $AWS_REGION
aws ecs list-tasks --cluster odisha-fargate-cluster --desired-status STOPPED --region $AWS_REGION
aws ecs describe-tasks --cluster odisha-fargate-cluster --tasks <STOPPED_TASK_ARN> --query 'tasks[0].{StoppedReason:stoppedReason,Containers:containers[*].{Name:name,ExitCode:exitCode,Reason:reason}}' --region $AWS_REGION
```

| Symptom / Error | Root Cause | Fix |
|---|---|---|
| `CannotPullContainerError` / ECR timeout | Private subnet lacks NAT Gateway **AND** lacks `ecr.api` + `ecr.dkr` Interface Endpoints + **S3 Gateway Endpoint** (ECR stores layers in S3!) | Add NAT Gateway OR all 3 endpoints (`ecr.api`, `ecr.dkr`, `s3` Gateway) + verify `enableDnsHostnames=true` |
| `ResourceInitializationError: unable to pull secrets or registry auth` | Missing `AmazonECSTaskExecutionRolePolicy` or outbound `443` blocked in SG | Attach execution policy and allow SG outbound `443` |
| Task starts then stops (`Essential container exited with code 1`) | Application crash, missing env var, or wrong CPU arch (`arm64` image on `x86_64` Fargate -> `exec format error`) | Check `/ecs/odisha-web-app` CloudWatch Logs; rebuild with `--platform linux/amd64` |
| ALB Target Group shows `unhealthy` & kills tasks in loop | `ECS_SG` missing inbound TCP `8080` from `ALB_SG`, or wrong health check path | Allow `8080` from `ALB_SG` and raise `healthCheckGracePeriodSeconds` |
