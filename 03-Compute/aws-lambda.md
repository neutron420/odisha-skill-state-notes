# AWS Lambda

## 1. Introduction

**AWS Lambda** is a serverless, event-driven Function-as-a-Service (FaaS) compute platform that runs application code inside lightweight **Firecracker micro-VMs** without provisioning, patching, or managing EC2 servers or OS clusters. You upload code (ZIP archive or container image up to 10 GB), configure memory (`128 MB` to `10,240 MB`, which proportionally allocates vCPU up to 6 vCPUs) and timeout (up to **15 minutes / `900s`**), and pay strictly per invocation (`$0.20` per 1M requests) and GB-second of execution duration (`1 ms` billing granularity).

### Real-World & Competition Use Cases
- **Serverless REST API Ingestion (`WSC2024 TP53 Day 1`)**: Receive anomalous alphanumeric codes every 2 minutes from **API Gateway** (`AWS_PROXY`) using a **single VPC-bound Lambda function** attached inside **`Data-Ingestion-VPC`**, writing records to **DynamoDB `FeedbackTable`** through a **DynamoDB Gateway Endpoint** with **Active X-Ray Tracing** enabled (`game-lambda-role`).
- **Back-Pressure Queue Smoothing (`District M2 B04` & `State M1 S1-04`)**: Insert **Amazon SQS** between S3 upload bursts and a downstream DB-writing Lambda configured with **Reserved Concurrency = `5`**, SQS Visibility Timeout `>= 6x` Lambda timeout, and a Dead-Letter Queue (`DLQ`) so spikes never overwhelm RDS or trigger `429` throttling drops.
- **Scheduled Idempotent Cleanup (`State M1 S1-13` & `District M2 B13`)**: Run nightly/periodic maintenance jobs via **EventBridge Scheduler** in bounded incremental chunks with custom CloudWatch metrics, duration guards, and retry policies.
- **Near-Real-Time Log Metric Extraction (`State M1 S1-17` & `District M2 B17`)**: Subscribe CloudWatch Logs filters directly to Lambda to parse errors/KPIs and emit custom metrics/EMF alerts.

### Advantages & Disadvantages
- **Advantages**: Zero server/OS patching; automatic sub-second scaling from `0` to `1,000+` concurrent executions; pay-per-millisecond (`0` idle compute cost); native integration with 200+ AWS event sources (API Gateway, S3, SQS, DynamoDB Streams, EventBridge, ALB); built-in Multi-AZ fault tolerance inside the Region.
- **Disadvantages**: Hard **15-minute (`900s`) max execution timeout**; **cold-start latency** (`100 ms`–`2+ seconds` for large runtimes or VPC ENI creation) on inactive functions; stateless ephemeral runtime (`/tmp` up to 10 GB is lost across environment recycles); **VPC-bound Lambda ENIs never receive Public IPs** (requiring NAT Gateway or VPC Endpoints for outbound calls).

### When to Use vs. When NOT to Use
- **Use AWS Lambda** for event-driven APIs, webhook handlers, S3/SQS/DynamoDB stream processors, cron cleanup jobs finishing under 15 minutes, and spiky traffic with idle periods.
- **Do NOT use AWS Lambda** for long-running batch ETL/ML jobs exceeding 15 minutes (use [AWS Batch](./aws-batch.md) or **ECS Fargate**), ultra-low-latency steady-high-RPS workloads where ECS/EC2 costs less than continuous GB-second billing, or persistent stateful WebSocket/TCP servers needing raw socket daemons.

---

## 2. Architecture

Lambda executes inside isolated Firecracker micro-VMs across multiple Availability Zones, invoked via three distinct integration models: **Synchronous (`RequestResponse`)**, **Asynchronous (`Event`)**, and **Event Source Mapping (`Poll-based`)**.

```mermaid
flowchart LR
    subgraph Triggers["Invocation Models"]
        APIGW["API Gateway / ALB (Synchronous)"]
        S3EB["S3 / EventBridge / SNS (Asynchronous)"]
        SQSDDB["SQS / DynamoDB Streams (Event Source Mapping)"]
    end

    APIGW -->|"RequestResponse"| Service["Lambda Control Plane and Hyperplane"]
    S3EB -->|"Internal Retry Queue (2 Retries)"| Service
    SQSDDB -->|"AWS Poller Batches Records"| Service

    subgraph VPC["Amazon VPC (us-east-1 Private Subnets AZ-a and AZ-b)"]
        Service -->|"Attaches Shared Hyperplane ENI (No Public IP)"| Func["Lambda Micro-VM (Init -> Invoke -> Shutdown)"]
        Func -->|"Private Route (Zero Cost)"| DDBEP["DynamoDB / S3 Gateway Endpoint"]
        Func -->|"Private Route"| NAT["NAT Gateway (Public Subnet) or Interface Endpoint"]
    end

    Func -->|"Logs"| CW["CloudWatch Logs"]
    Func -->|"Trace Segments"| XRay["AWS X-Ray"]
    S3EB -.->|"OnFailure"| DLQ["SQS Dead-Letter Queue / Destination"]
```

### Internal Mechanics & Critical Behaviors

1. **Execution Lifecycle (`Init` -> `Invoke` -> `Shutdown`)**:
   - **Init Phase (Cold Start)**: Downloads deployment package/layer, initializes runtime (Python 3.12 / Node.js 20), and runs global top-level code (SDK clients, DB pools) outside the handler function (`Init` duration capped at 10s unless SnapStart/Provisioned Concurrency is used).
   - **Invoke Phase (Warm Start)**: Runs `lambda_handler(event, context)`. Reused warm containers retain global variables (`boto3` clients, `/tmp` cache) across subsequent calls—reuse connections outside the handler!
   - **Shutdown Phase**: Fires `SIGTERM` (if Extensions API registered) after inactivity before destroying the micro-VM.
2. **VPC Integration & The "No Public IP" Trap**:
   - **Default (Non-VPC) Lambda** runs in an AWS-managed VPC with automatic outbound internet access and native access to public AWS APIs (S3, DynamoDB, SSM), **but cannot reach private RDS/ElastiCache inside your VPC**.
   - **VPC-Attached Lambda (`--vpc-config`)** provisions **AWS Hyperplane ENIs** inside your chosen VPC subnets (shared across functions sharing the exact same `Subnet IDs + Security Group IDs`, slashing legacy cold-start delays).
   - **CRITICAL RULE**: **Lambda VPC ENIs NEVER receive Public IP addresses — even if attached to a Public Subnet!** Placing a VPC-bound Lambda inside a Public Subnet **still breaks all internet/AWS API access** because the Internet Gateway drops packets from private IPs without a public IP!
   - **Correct VPC Pattern**: Attach VPC-bound Lambda exclusively to **Private Subnets (`>=2` AZs)**, then add **free VPC Gateway Endpoints** for **Amazon S3** and **Amazon DynamoDB**, **VPC Interface Endpoints** for Secrets Manager/SSM/SQS/KMS, or route `0.0.0.0/0` through a **NAT Gateway** for external HTTPS endpoints.
3. **Concurrency Types**:
   - **Unreserved Concurrency**: Regional account pool (default `1,000` concurrent executions in `us-east-1`, keeping `100` unreserved minimum for other functions).
   - **Reserved Concurrency (`--reserved-concurrent-executions 5`)**: Carves out a dedicated ceiling from the account pool. It simultaneously **guarantees** capacity against noisy neighbors AND **caps max concurrency** (`5`) so downstream RDS/APIs don't melt (`District M2 B04` / `State M1 S1-04`). Setting `Reserved Concurrency = 0` throttles ALL invocations immediately (emergency kill switch!).
   - **Provisioned Concurrency**: Pre-warms `N` execution environments continuously (`Init` already complete) to eliminate cold starts, billed continuously by the hour + invocation duration.

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - Operator role (`LabRole` / `HengHaTeamRole`) needs `lambda:*`, `iam:CreateRole`, `iam:AttachRolePolicy`, `iam:PassRole`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups`, `logs:*`, `xray:*`.
   - **Lambda Execution Role**: Assume-role trust policy for `lambda.amazonaws.com` carrying:
     - `AWSLambdaBasicExecutionRole` (CloudWatch Logs `CreateLogGroup`, `CreateLogStream`, `PutLogEvents`) OR `AWSLambdaVPCAccessExecutionRole` (adds `ec2:CreateNetworkInterface`, `ec2:DescribeNetworkInterfaces`, `ec2:DeleteNetworkInterface`!).
     - `AWSXRayDaemonWriteAccess` (for Active X-Ray Tracing).
     - Least-privilege app permissions (e.g., `dynamodb:PutItem` on `FeedbackTable`, `sqs:ReceiveMessage`/`DeleteMessage` on buffer queue).
   - *Competition Note*: In **WSC2024 TP53 Day 1**, attach the preconfigured role **`game-lambda-role`**!
2. **Default Region**: **`us-east-1` (`N. Virginia`)**.
3. **Networking Dependencies (If VPC-Bound)**:
   - ≥2 Private Subnets in different AZs (`us-east-1a`, `us-east-1b`) with ≥2 free IPs per unique `Subnet + SG` Hyperplane ENI pair.
   - `Lambda-SG` (usually zero inbound rules needed since Lambda initiates outbound requests; outbound `443` to DynamoDB/S3 Prefix Lists, VPC CIDRs, or `5432` to `RDS-SG`).
   - DynamoDB/S3 VPC Gateway Endpoints attached to Private Route Tables (and NAT Gateway if calling external internet APIs).

---

## 4. AWS Console: Complete Implementation

### Task A: Create IAM Execution Role & VPC-Bound Lambda Function (`us-east-1`)

1. **Verify/Create Execution Role** (Skip if using preconfigured `game-lambda-role` in WSC2024 Day 1):
   - Console Search **`IAM`** -> **Roles** -> **Create role** -> Trusted entity: **AWS service** -> Use case: **Lambda** -> Next.
   - Attach **`AWSLambdaVPCAccessExecutionRole`**, **`AWSXRayDaemonWriteAccess`**, plus least-privilege inline/managed policies (`AmazonDynamoDBFullAccess` scoped down to table ARN in production) -> Name: `app-ingest-lambda-role` -> **Create role**.
2. **Create Lambda Function**:
   - Console Search **`Lambda`** (verify **`us-east-1`**) -> **Functions** -> **Create function**.
   - Choose **Author from scratch**.
   - **Function name**: `unicorntech-ingest-fn`
   - **Runtime**: **Python 3.12** (or **Node.js 20.x**), **Architecture**: `x86_64` (or `arm64` Graviton2 for ~20% lower GB-s cost when pure Python/JS!).
   - **Permissions -> Change default execution role**: Select **Use an existing role** -> choose `app-ingest-lambda-role` (or `game-lambda-role`).
   - **Advanced settings** (Expand before clicking Create!):
     - Check **Enable VPC**: Select VPC (`Data-Ingestion-VPC`), select ≥2 **Private Subnets** (`priv-sub-1a`, `priv-sub-1b`), select `Lambda-SG`.
     - Check **Enable tags** -> Add **`env=production`**, **`project=wsc2024`** (**Mandatory for `WSC2024 A2` scoring!**).
   - Click **Create function**.
3. **Configure Code, Timeout, Memory, Environment & X-Ray**:
   - In the **Code** tab, paste your handler in `lambda_function.py`, click **Deploy**.
   - Go to **Configuration** tab -> **General configuration** -> **Edit**:
     - **Memory**: `256 MB` (bump from `128 MB` for faster JSON parsing & proportional vCPU!), **Ephemeral storage**: `512 MB`, **Timeout**: `0 min 30 sec` (never leave at `3 sec` for VPC/DB calls!). **Save**.
   - **Configuration -> Monitoring and operations tools -> Edit**:
     - Under **AWS X-Ray**, toggle **Active tracing** ON -> **Save**.
   - **Configuration -> Environment variables -> Edit**:
     - Add `TABLE_NAME = FeedbackTable`. (Do NOT put plaintext DB passwords here without KMS CMK encryption or Secrets Manager lookup!).
4. **Configure Reserved Concurrency (`District M2 B04` / `State M1 S1-04`)**:
   - Go to **Configuration** -> **Concurrency** -> **Edit**.
   - Select **Reserve concurrency** -> Enter **`5`** -> **Save**.
5. **Attach SQS Trigger with Partial Batch Response (`S3 -> SQS -> Lambda`)**:
   - Click **Add trigger** -> Select **SQS** -> Choose `ingest-buffer-queue` (configured beforehand with `VisibilityTimeout >= 180s` = `6 * 30s Lambda timeout`, plus DLQ redrive!).
   - **Batch size**: `10`; **Maximum concurrency**: leave blank (controlled via function Reserved Concurrency = `5`) or align; check **Report batch item failures** -> **Add**.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Context Variables & IAM Execution Role

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

# Networking & downstream targets (replace with your VPC resources)
export PRIV_SUBNET_A="subnet-xxxxxxxxxxxxxxxxa"
export PRIV_SUBNET_B="subnet-xxxxxxxxxxxxxxxxb"
export LAMBDA_SG_ID="sg-xxxxxxxxxxxxxxxxx"
export DDB_TABLE_ARN="arn:aws:dynamodb:us-east-1:${ACCOUNT_ID}:table/FeedbackTable"

# Create IAM Trust Policy & Execution Role (skip if using preconfigured game-lambda-role)
cat << 'EOF' > /tmp/lambda-trust.json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
EOF

export LAMBDA_ROLE_ARN=$(aws iam create-role \
  --role-name app-ingest-lambda-role \
  --assume-role-policy-document file:///tmp/lambda-trust.json \
  --query 'Role.Arn' --output text)

aws iam attach-role-policy --role-name app-ingest-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
aws iam attach-role-policy --role-name app-ingest-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess

# Least-privilege DynamoDB inline policy scoped strictly to FeedbackTable
cat << EOF > /tmp/ddb-policy.json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:GetItem"],
    "Resource": "${DDB_TABLE_ARN}"
  }]
}
EOF
aws iam put-role-policy --role-name app-ingest-lambda-role \
  --policy-name FeedbackTableWritePolicy \
  --policy-document file:///tmp/ddb-policy.json

sleep 10 # Allow IAM eventual consistency propagation
echo "Lambda Role ARN: $LAMBDA_ROLE_ARN"
```
- **Explanation**: Creates a least-privilege execution role containing VPC ENI management (`AWSLambdaVPCAccessExecutionRole`), X-Ray segment emission, and scoped DynamoDB write access.
- **Expected output**: `Lambda Role ARN: arn:aws:iam::<ACCOUNT_ID>:role/app-ingest-lambda-role` (Capture **`$LAMBDA_ROLE_ARN`**).

### Step 2: Package Code & Create VPC-Bound Lambda with Active X-Ray & Tags (`WSC2024 A2`)

```bash
mkdir -p /tmp/lambda_pkg && cd /tmp/lambda_pkg
cat << 'EOF' > lambda_function.py
import json, os, uuid, boto3
from botocore.exceptions import ClientError

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ.get("TABLE_NAME", "FeedbackTable"))

def lambda_handler(event, context):
    try:
        body_raw = event.get("body") if isinstance(event, dict) and "body" in event else event
        payload = json.loads(body_raw) if isinstance(body_raw, str) else (body_raw or {})
        item_id = str(payload.get("id") or uuid.uuid4())
        message = str(payload.get("message") or json.dumps(payload))

        table.put_item(Item={"id": item_id, "message": message})
        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"status": "ingested", "id": item_id})
        }
    except ClientError as exc:
        print(f"DynamoDB error: {exc.response['Error']['Message']}")
        return {"statusCode": 500, "body": json.dumps({"error": "internal_error"})}
EOF
zip -q function.zip lambda_function.py

export LAMBDA_ARN=$(aws lambda create-function \
  --function-name unicorntech-ingest-fn \
  --runtime python3.12 \
  --role "${LAMBDA_ROLE_ARN}" \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --timeout 30 \
  --memory-size 256 \
  --vpc-config "SubnetIds=${PRIV_SUBNET_A},${PRIV_SUBNET_B},SecurityGroupIds=${LAMBDA_SG_ID}" \
  --tracing-config Mode=Active \
  --environment "Variables={TABLE_NAME=FeedbackTable}" \
  --tags "env=production,project=wsc2024,owner=team" \
  --region $AWS_REGION \
  --query 'FunctionArn' --output text)

aws lambda wait function-active-v2 --function-name unicorntech-ingest-fn --region $AWS_REGION
echo "Created Active Lambda ARN: $LAMBDA_ARN"
```
- **Parameters explained**:
  - `--vpc-config`: Binds Hyperplane ENIs to Private Subnets across 2 AZs.
  - `--tracing-config Mode=Active`: Instructs Lambda to sample and forward traces to AWS X-Ray (`WSC2024 E1/E2`).
  - `--tags`: Satisfies `WSC2024 Day 2 A2` (`0.50` marks) and cost allocation (`District M1 A21`).
  - `wait function-active-v2`: Crucial! VPC-bound functions remain in `Pending` state for 30–60s while ENIs attach—always wait before invoking!
- **Expected output**: `Created Active Lambda ARN: arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:unicorntech-ingest-fn` (Capture **`$LAMBDA_ARN`**).

### Step 3: Set Reserved Concurrency (`5`), Async DLQ/Retries & SQS Trigger (`District M2 B04` / `State M1 S1-04`)

```bash
# 1. Cap Reserved Concurrency at 5 to shield downstream DB/APIs
aws lambda put-function-concurrency \
  --function-name unicorntech-ingest-fn \
  --reserved-concurrent-executions 5 \
  --region $AWS_REGION

# 2. Configure Async Retry Limit & OnFailure Destination (SQS DLQ)
export DLQ_ARN="arn:aws:sqs:us-east-1:${ACCOUNT_ID}:ingest-dlq"
aws lambda put-function-event-invoke-config \
  --function-name unicorntech-ingest-fn \
  --maximum-retry-attempts 2 \
  --maximum-event-age-in-seconds 3600 \
  --destination-config "{\"OnFailure\":{\"Destination\":\"${DLQ_ARN}\"}}" \
  --region $AWS_REGION

# 3. Attach SQS Event Source Mapping (assuming buffer queue VisibilityTimeout >= 180s)
export SQS_QUEUE_ARN="arn:aws:sqs:us-east-1:${ACCOUNT_ID}:ingest-buffer-queue"
export ESM_UUID=$(aws lambda create-event-source-mapping \
  --function-name unicorntech-ingest-fn \
  --event-source-arn "${SQS_QUEUE_ARN}" \
  --batch-size 10 \
  --function-response-types "ReportBatchItemFailures" \
  --region $AWS_REGION \
  --query 'UUID' --output text)
echo "SQS Event Source Mapping UUID: $ESM_UUID"
```
- **Expected output**:
  - `put-function-concurrency` returns `{"ReservedConcurrentExecutions": 5}`.
  - Capture **`$ESM_UUID`** for disabling/deleting the SQS trigger later.

### Step 4: Invoke, Update Code, Publish Version & Create Production Alias

```bash
# Test synchronous invocation and inspect decoded CloudWatch tail logs
aws lambda invoke \
  --function-name unicorntech-ingest-fn \
  --payload '{"body":"{\"id\":\"test-001\",\"message\":\"ALPHA-99\"}"}' \
  --cli-binary-format raw-in-base64-out \
  --log-type Tail \
  --region $AWS_REGION \
  /tmp/lambda-out.json \
  --query 'LogResult' --output text | base64 --decode
cat /tmp/lambda-out.json

# Publish immutable Version and point 'prod' Alias to it (used by CodeDeploy / API Gateway)
export FUNC_VER=$(aws lambda publish-version \
  --function-name unicorntech-ingest-fn \
  --description "Release v1.0" \
  --region $AWS_REGION --query 'Version' --output text)

aws lambda create-alias \
  --function-name unicorntech-ingest-fn \
  --name prod \
  --function-version "${FUNC_VER}" \
  --region $AWS_REGION
```
- **Expected output**: Decoded execution report showing `START`, `END`, `REPORT Duration: 18.42 ms Billed Duration: 19 ms Memory Size: 256 MB Max Memory Used: 64 MB`, and `/tmp/lambda-out.json` returning `{"statusCode": 200, ...}`.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**AWS Lambda is a purely serverless event-driven compute service**: there are **no continuously running VMs to Start, Stop, or Reboot**. Execution environments spin up dynamically upon invocation and freeze/reclaim automatically after idle periods (~5–15 minutes).

1. **Creation & Initialization (`Pending` -> `Active`)**: Non-VPC functions become `Active` in seconds. VPC-bound functions remain `Pending` (`StateReasonCode: Creating`) while Hyperplane ENIs attach, then transition to `Active`. Wait using `aws lambda wait function-active-v2`.
2. **Inactivity State (`Active` vs `Inactive`)**: After ~14 days without invocation or updates, a **VPC-bound** Lambda's Hyperplane ENI may reclaim, putting the function in `Inactive` state. The next invocation triggers `ResourceNotReadyException` initially while AWS re-provisions ENIs (retryable!).
3. **Disable / Pause ("Stop" Equivalent)**:
   - **Pause Event Polling**: Disable an SQS/DynamoDB/Kinesis trigger without deleting it via `aws lambda update-event-source-mapping --uuid $ESM_UUID --no-enabled`.
   - **Emergency Execution Kill Switch**: Set **Reserved Concurrency = `0`** (`aws lambda put-function-concurrency --reserved-concurrent-executions 0`). Every new invocation immediately fails with `429 TooManyRequestsException` (throttled) instead of running code! Restore normal operation via `delete-function-concurrency` (back to unreserved pool) or setting `5`.
4. **"Restart" Warm Containers**: Update an environment variable or publish a new function version (`update-function-configuration`), forcing AWS Lambda to discard all existing warm micro-VMs and run a fresh `Init` phase on the next invocation.
5. **Delete (`delete-function`)**: Immediately deletes code, configuration, aliases, and versions. Wait for associated Hyperplane ENIs to detach (~10–20 minutes) if deleting the enclosing VPC/Subnets/Security Group!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    subgraph Flow1["Pattern 1: WSC2024 Day 1 Ingestion"]
        APIGW["API Gateway (WAF + X-Ray)"] -->|"AWS_PROXY"| L1["Single VPC Lambda (Data-Ingestion-VPC)"]
        L1 -->|"Gateway Endpoint"| DDB["DynamoDB FeedbackTable"]
    end

    subgraph Flow2["Pattern 2: Buffered Burst Processing (District M2 B04)"]
        S3["Amazon S3 Bucket"] -->|"ObjectCreated"| SQS["Amazon SQS (Visibility >= 6x Timeout)"]
        SQS -->|"Batch ESM + Partial Failures"| L2["Lambda (Reserved Concurrency = 5)"]
        SQS -.->|"MaxReceiveCount Exceeded"| DLQ["SQS DLQ"]
    end

    subgraph Flow3["Pattern 3: Scheduled Cleanup (State M1 S1-13)"]
        EBS["EventBridge Scheduler (Cron)"] -->|"Retry + Backoff"| L3["Idempotent Chunk Cleanup Lambda"]
        L3 -->|"Custom EMF Metrics"| CW["CloudWatch Alarm -> SNS"]
    end
```

### Integration 1: API Gateway + Single VPC-Bound Lambda + DynamoDB (`WSC2024 Day 1`)
- **Source -> Destination**: **API Gateway Regional REST API** -> **Single Lambda** (in `Data-Ingestion-VPC`) -> **DynamoDB `FeedbackTable`**.
- **Purpose**: Ingest HTTP `POST` equipment codes every 2 minutes inside `Data-Ingestion-VPC` without exposing DynamoDB or Lambda directly.
- **Prerequisites**: API Gateway Regional REST API, `Data-Ingestion-VPC` Private Subnets, **DynamoDB Gateway Endpoint** attached to `Data-Ingestion-VPC` route table (`com.amazonaws.us-east-1.dynamodb`).
- **IAM & Network**: Resource-based permission granting `apigateway.amazonaws.com` `lambda:InvokeFunction` (`aws lambda add-permission`); Lambda Execution Role (`game-lambda-role`) needs VPC ENI + `dynamodb:PutItem` + X-Ray write.
- **CLI Command**:
  ```bash
  aws lambda add-permission \
    --function-name unicorntech-ingest-fn \
    --statement-id apigw-invoke-prod \
    --action lambda:InvokeFunction \
    --principal apigateway.amazonaws.com \
    --source-arn "arn:aws:execute-api:us-east-1:${ACCOUNT_ID}:<API_ID>/*/POST/ingest" \
    --region us-east-1
  ```
- **Testing & Troubleshooting**: Test API Gateway `POST`; if Lambda times out at `30s`, confirm the **DynamoDB Gateway Endpoint** exists on the exact route table bound to Lambda's Private Subnets!

### Integration 2: S3 -> SQS Buffer -> Throttled Lambda (`District M2 B04` & `State M1 S1-04`)
- **Purpose**: Decouples sudden S3 object floods from downstream databases using an SQS buffer + `Reserved Concurrency = 5`.
- **Critical Math**:
  - Set SQS `VisibilityTimeout >= 6 * Lambda Timeout` (e.g., `30s` Lambda -> `>= 180s` SQS Visibility Timeout). Why `6x`? Because when Lambda hits its `5` concurrency ceiling, the internal ESM poller throttles and returns messages to SQS; if Visibility Timeout is too short, messages re-appear, trigger duplicate processing, increment `ApproximateReceiveCount`, and prematurely drop into the **DLQ**!
  - Set `maxReceiveCount` (`3`–`5`) on SQS Redrive Policy pointing to `ingest-dlq`.
  - Alarm on **`ApproximateAgeOfOldestMessage`** on main queue and **`ApproximateNumberOfMessagesVisible > 0`** on DLQ!

### Integration 3: EventBridge Scheduler -> Idempotent Cleanup Lambda (`State M1 S1-13`)
- **Purpose**: Executes predictable nightly cleanup (e.g., purging expired S3/DynamoDB staging records) safely without silent overruns.
- **Design Pattern**: Loop in bounded chunks (`limit=100`), check `context.get_remaining_time_in_millis() < 15000` to stop cleanly before timeout and persist a cursor or trigger continuation, make deletes idempotent, emit CloudWatch Embedded Metric Format (`EMF`) counts (`DeletedCount`, `Errors`), and configure EventBridge retry policy (`MaximumRetryAttempts=3`) + DLQ.

---

## 8. Security and Encryption

1. **Encryption at Rest**:
   - **Deployment Code & `/tmp` Ephemeral Storage**: Always encrypted at rest by AWS with AWS-managed keys (optional Customer-Managed KMS Key supported for `/tmp` & Layers).
   - **Environment Variables**: Always encrypted at rest using the AWS-managed `aws/lambda` KMS key by default; specify `--kms-key-arn <CMK_ARN>` when strict key policy control & CloudTrail auditing (`State M1 S1-14`) of decrypt calls are required.
   - **Sensitive Secrets Rule**: Never store database passwords or third-party API keys directly in Lambda Environment Variables (visible in plaintext inside the Lambda Console/API to anyone with `lambda:GetFunctionConfiguration`!). Fetch secrets at runtime from **AWS Secrets Manager** or **SSM Parameter Store (`SecureString`)** and cache in global memory across warm invokes.
2. **Encryption in Transit**:
   - Lambda invocations and AWS SDK (`boto3`) calls enforce **HTTPS/TLS 1.2+**. Front HTTP endpoints with **API Gateway (TLS + WAF)** or **ALB (ACM TLS 1.3 + WAF)**.
3. **IAM Execution Role & Resource Policy Hygiene**:
   - Give every distinct Lambda function its **own dedicated Execution Role** (least privilege; never share one admin role across functions!).
   - Scope Resource-Based Policies (`add-permission`) tightly using `--source-arn` and `--source-account` so confused-deputy cross-account triggers cannot invoke your function (mandatory for S3 and EventBridge triggers!).
4. **Lambda Function URLs Warning**:
   - Only enable Function URLs with `AuthType=AWS_IAM` (or behind CloudFront OAC with SigV4); never expose unauthenticated `AuthType=NONE` URLs for internal/protected APIs unless intentionally public.

### Security Checklist
- **[Mandatory]** Bind VPC-accessing Lambdas strictly to **Private Subnets** across `>=2` AZs with Gateway/Interface VPC Endpoints or NAT Gateway.
- **[Mandatory]** Never store plaintext secrets in code or Environment Variables — fetch from **Secrets Manager** or **SSM SecureString**.
- **[Mandatory]** Apply least-privilege IAM Execution Roles and scope `add-permission` Resource Policies with `--source-arn` / `--source-account`.
- **[Recommended]** Enable **Active AWS X-Ray Tracing** (`Mode=Active`) and CloudWatch Log Group retention (`e.g., 30 days`) encrypted with KMS if required.
- **[Recommended]** Specify a Customer-Managed KMS Key (`--kms-key-arn`) for Lambda Environment Variables carrying internal identifiers.
- **[Competition-Specific]** Tag Lambda functions at creation (`WSC2024 Day 2 A2`), use `game-lambda-role` in `WSC2024 Day 1`, and verify **strictly ONE VPC-bound Lambda** in `Data-Ingestion-VPC`.

---

## 9. Monitoring

- **Key CloudWatch Metrics (`AWS/Lambda`)**:
  - `Invocations`: Total execution attempts.
  - `Errors` (Sum): Unhandled exceptions, timeouts, out-of-memory crashes (`Runtime.ExitError`).
  - `Throttles` (Sum): Rejections due to hitting Reserved/Unreserved concurrency limits (watch closely on `ReservedConcurrency=5`!).
  - `Duration` (`p50`, `p95`, `Max`): Alerts on approaching `Timeout` (`e.g. > 80%` of timeout).
  - `ConcurrentExecutions` & `ProvisionedConcurrencyUtilization`.
  - `IteratorAge` (for DynamoDB Streams / Kinesis): Rising `IteratorAge` means Lambda cannot keep up with stream throughput!
  - `AsyncEventsDropped` / `DeadLetterErrors`: Alerts immediately if async DLQ destination fails.
- **CloudWatch Logs**:
  - Automatic log group `/aws/lambda/<function-name>`. Always configure explicit log retention (`aws logs put-retention-policy --retention-in-days 14`) to avoid infinite log storage cost.
  - Use **JSON structured logging** (`print(json.dumps({"level":"INFO","id":item_id}))`) so **CloudWatch Logs Insights** can query fields instantly.
- **AWS X-Ray Service Map**:
  - Visualizes latency breakdown across `API Gateway -> Lambda Init -> Lambda Invocation -> DynamoDB PutItem` (`WSC2024 E1/E2`).
- **CloudTrail**:
  - Control plane logs (`CreateFunction20150331`, `UpdateFunctionCode20150331`, `PutFunctionConcurrency`, `AddPermission20150331`) captured automatically; Data Events (`Invoke`) can be enabled optionally for security compliance.

---

## 10. Verification

```bash
export AWS_REGION="us-east-1"

# 1. Verify State=Active, VPC subnets, X-Ray Active, Reserved Concurrency, and Tags
aws lambda get-function \
  --function-name unicorntech-ingest-fn \
  --query '{State:Configuration.State,Runtime:Configuration.Runtime,Timeout:Configuration.Timeout,Memory:Configuration.MemorySize,Vpc:Configuration.VpcConfig.VpcId,Subnets:Configuration.VpcConfig.SubnetIds,Tracing:Configuration.TracingConfig.Mode,Reserved:Concurrency.ReservedConcurrentExecutions,Tags:Tags}' \
  --region $AWS_REGION

# 2. Verify Event Source Mapping (SQS) State=Enabled and BatchResponseType
aws lambda list-event-source-mappings \
  --function-name unicorntech-ingest-fn \
  --query 'EventSourceMappings[*].{UUID:UUID,Source:EventSourceArn,State:State,BatchSize:BatchSize,Resp:FunctionResponseTypes}' \
  --region $AWS_REGION

# 3. Verify recent CloudWatch Logs output
aws logs tail /aws/lambda/unicorntech-ingest-fn --since 15m --region $AWS_REGION
```
- **Expected output**: `State: "Active"`, `Tracing: "Active"`, `Reserved: 5`, non-empty `Tags` (`WSC2024 A2`), and `logs tail` showing clean `200` execution reports with zero `Task timed out` or `ERROR` lines.

---

## 11. Troubleshooting

### Case 1: VPC-Bound Lambda Times Out Calling DynamoDB / S3 / External API (`Task timed out after 30.00 seconds`)
- **Symptom**: Function runs cleanly outside VPC, but hangs until timeout immediately after attaching `--vpc-config` (even if placed in a Public Subnet!).
- **Diagnosis**: VPC-attached Lambda ENIs **never receive Public IPs**, so they cannot talk via an Internet Gateway even inside a Public Subnet.
- **Diagnostic Commands**:
  ```bash
  aws lambda get-function-configuration --function-name unicorntech-ingest-fn --query 'VpcConfig' --region us-east-1
  aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=<VPC_ID> --region us-east-1
  aws ec2 describe-route-tables --filters Name=vpc-id,Values=<VPC_ID> --region us-east-1
  ```
- **Root Cause**: Lambda is missing a route to DynamoDB/S3 **Gateway Endpoint** (or NAT Gateway for internet/other APIs), OR `Lambda-SG` blocks outbound TCP `443`.
- **Fix**: Move Lambda to **Private Subnets**, attach **DynamoDB/S3 Gateway Endpoints** to those Private Subnet Route Tables (and NAT Gateway / Interface Endpoints if calling external/SSM APIs), and allow outbound `443` on `Lambda-SG`.
- **Verification**: Re-invoke Lambda; DynamoDB `put_item` completes in `<50 ms`.

### Case 2: SQS Messages Unexpectedly Sent to DLQ During Reserved Concurrency = 5 (`State M1 S1-04` / `District M2 B04`)
- **Symptom**: Burst traffic lands in SQS, Lambda throttles (`Throttles > 0`), and valid messages land in the DLQ after a few minutes without actual code crashes.
- **Diagnosis**: SQS `VisibilityTimeout` is too short relative to Lambda timeout + concurrency throttling retries.
- **Diagnostic Commands**:
  ```bash
  aws sqs get-queue-attributes --queue-url <QUEUE_URL> --attribute-names VisibilityTimeout RedrivePolicy --region us-east-1
  aws lambda get-function-configuration --function-name unicorntech-ingest-fn --query 'Timeout' --region us-east-1
  ```
- **Root Cause**: `VisibilityTimeout` (`30s`) `< 6 * Lambda Timeout` (`180s`), causing SQS to re-deliver throttled batches repeatedly until `maxReceiveCount` trips DLQ redrive.
- **Fix**: Set SQS `VisibilityTimeout >= 6 * Lambda Timeout` (`180s`), keep `ReservedConcurrentExecutions = 5`, enable `ReportBatchItemFailures`, and redrive DLQ messages back to the main queue.
- **Verification**: Replay burst messages; confirm `Throttles` drain smoothly without valid messages entering DLQ.

### Case 3: `ResourceConflictException` or `Pending` Function Fails Update Immediately After Creation
- **Symptom**: Calling `update-function-code` or `invoke` right after creating a VPC-bound Lambda fails with `"The operation cannot be performed at this time. An update is in progress"`.
- **Diagnosis**: Hyperplane ENI provisioning takes 30–60 seconds asynchronously after `create-function`.
- **Diagnostic Command**:
  ```bash
  aws lambda get-function-configuration --function-name unicorntech-ingest-fn --query '{State:State,LastUpdate:LastUpdateStatus,Reason:StateReason}' --region us-east-1
  ```
- **Root Cause**: Script issued mutating/invoke CLI calls before function transitioned from `Pending` to `Active`.
- **Fix**: Always insert `aws lambda wait function-active-v2 --function-name <name>` (and `function-updated-v2` after config changes) in automation scripts.
- **Verification**: Command returns cleanly once `State == Active` and `LastUpdateStatus == Successful`.

### Case 4: `AccessDeniedException` on `ec2:CreateNetworkInterface` During Deployment
- **Symptom**: `create-function` or `update-function-configuration` with `--vpc-config` fails immediately citing `The provided execution role does not have permissions to call CreateNetworkInterface on EC2`.
- **Diagnosis**: Execution role only has `AWSLambdaBasicExecutionRole`, missing VPC ENI management permissions.
- **Diagnostic Command**:
  ```bash
  aws iam list-attached-role-policies --role-name app-ingest-lambda-role
  ```
- **Root Cause**: Missing `AWSLambdaVPCAccessExecutionRole`.
- **Fix**: Attach `arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole` to the Lambda execution role.
- **Verification**: Re-run `create-function` / `update-function-configuration` and wait for `Active`.

---

## 12. Cost and Cleanup

### Cost Model & Optimization
- **Requests**: `$0.20` per `1,000,000` requests (`1M` requests/month free forever under AWS Free Tier).
- **Duration**: `$0.0000166667` per GB-second (`x86_64`) or ~20% cheaper on **`arm64` (Graviton2)** (`400,000` GB-seconds/month free).
- **Cost Traps**:
  1. **Provisioned Concurrency** bills hourly even with zero traffic — do **not** enable it on low-traffic dev/competition functions unless cold start SLA mandates it!
  2. **NAT Gateway Charges**: Routing heavy S3/DynamoDB traffic through a NAT Gateway costs `$0.045/GB` data processing — attach **free Gateway VPC Endpoints** for S3 and DynamoDB!
  3. **Infinite Log Retention**: Never leave `/aws/lambda/*` logs at `Never Expire` — set `14` or `30` days retention.
  4. **Recursive Loop Trap**: A Lambda writing back to the **same S3 bucket/SQS queue** that triggers it creates an infinite billing loop (enable Lambda recursive-loop detection, on by default, and enforce prefix/suffix filters!).

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Delete Event Source Mapping (SQS trigger) & Event Invoke Config
aws lambda delete-event-source-mapping --uuid "${ESM_UUID}" --region $AWS_REGION
aws lambda delete-function-event-invoke-config --function-name unicorntech-ingest-fn --region $AWS_REGION

# 2. Remove Reserved Concurrency & Alias, then Delete Function
aws lambda delete-function-concurrency --function-name unicorntech-ingest-fn --region $AWS_REGION
aws lambda delete-alias --function-name unicorntech-ingest-fn --name prod --region $AWS_REGION
aws lambda delete-function --function-name unicorntech-ingest-fn --region $AWS_REGION

# 3. Delete CloudWatch Log Group & custom IAM Role (note: VPC ENIs detach ~15m asynchronously)
aws logs delete-log-group --log-group-name /aws/lambda/unicorntech-ingest-fn --region $AWS_REGION
aws iam delete-role-policy --role-name app-ingest-lambda-role --policy-name FeedbackTableWritePolicy
aws iam detach-role-policy --role-name app-ingest-lambda-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
aws iam detach-role-policy --role-name app-ingest-lambda-role --policy-arn arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess
aws iam delete-role --role-name app-ingest-lambda-role
```

---

## 13. Competition Quick Notes

- **WSC2024 Day 1 (`UnicornTech`)**:
  - **Single VPC-Bound Lambda Rule**: Deploy **exactly ONE** Lambda function attached inside **`Data-Ingestion-VPC`** (using preconfigured `game-lambda-role`). Creating multiple Lambdas or running it outside `Data-Ingestion-VPC` breaks official compliance!
  - **DynamoDB Endpoint Mandatory**: Because `Data-Ingestion-VPC` Lambda gets **NO public IP**, attach a **DynamoDB Gateway Endpoint** to its Private Subnet route table so `FeedbackTable` writes succeed without NAT costs.
  - **X-Ray Tracing**: Enable `--tracing-config Mode=Active` on both **API Gateway** and **Lambda**.
- **WSC2024 Day 2 (`A2`)**: Tag every Lambda function (`--tags env=prod,project=wsc2024`) to earn **`0.50` marks**!
- **District M2 (`B04`) & State M1 (`S1-04`, `S1-13`)**:
  - Buffer S3 bursts with **SQS**, set Lambda **Reserved Concurrency = `5`**, SQS **VisibilityTimeout `>= 6x` Lambda Timeout**, attach **DLQ**, and alarm on `ApproximateAgeOfOldestMessage`.
  - Scheduled EventBridge cleanup Lambdas must run in **idempotent bounded incremental chunks** with retry/backoff and CloudWatch metrics.
- **Rapid Verification One-Liner**:
  ```bash
  aws lambda list-functions --region us-east-1 --query 'Functions[*].{Name:FunctionName,Runtime:Runtime,Timeout:Timeout,Tracing:TracingConfig.Mode,Vpc:VpcConfig.VpcId}' --output table
  ```

---

## 14. Official References

- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Configuring Lambda Functions in a VPC (Hyperplane ENIs)](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [Managing Lambda Reserved & Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Using AWS X-Ray with AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html)
- [Lambda Execution Environment Lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
- [AWS CLI v2 Lambda Reference](https://docs.aws.amazon.com/cli/latest/reference/lambda/index.html)
