# AWS Batch

## 1. Introduction

**AWS Batch** is a fully managed cloud-native batch scheduling and compute orchestration service that dynamically provisions optimal compute capacity (via **AWS Fargate**, **Fargate Spot**, **Amazon EC2**, or **EC2 Spot**) to execute containerized workloads at any scale without installing or operating self-managed job schedulers (like Slurm, Apache Airflow workers, or Jenkins agents). You submit containerized jobs to **Job Queues**, and AWS Batch automatically handles queueing, dependency resolution, retries, scaling up from zero (`0 vCPUs`), and scaling back to zero when queues drain.

### Real-World & Competition Use Cases
- **WSC2024 TP53 Day 1 Scored Pipeline (`UnicornTech` — `A1` + `B1` = `2.00` Marks)**: Execute the unmodified `DataProcessingAPP` and `DataExtractionAPP` binaries (packaged as Amazon Linux 2 x86 Docker images in ECR) inside `Data-Processing-VPC` and `Data-Extraction-VPC`, triggered automatically by **EventBridge Scheduler** (`B1`: `0.50` marks) so AWS Batch shows both active infrastructure (`A1`: `1.00` mark) and successfully executed jobs (`B1`: `1.00` mark).
- **Large-Scale Array ETL & Media Transcoding**: Submit a single **Array Job** (`--array-properties size=500`) where each child container reads `AWS_BATCH_JOB_ARRAY_INDEX` to process a distinct S3 shard or image batch in parallel on **Fargate Spot** or **EC2 Spot** (`SPOT_PRICE_CAPACITY_OPTIMIZED`).
- **Sequential Multi-Stage Data Pipelines**: Chain dependent batch stages (`Extract` -> `Transform` -> `Load`) natively using `--depends-on type=SEQUENTIAL` or `N_TO_N` without standing up extra orchestration servers.
- **Long-Running ML/Bioinformatics Simulations**: Run workloads lasting hours or days (far beyond AWS Lambda's 15-minute hard cap) on GPU/high-memory EC2 instances or Fargate tasks.

### Advantages & Disadvantages
- **Advantages**: Zero AWS Batch control-plane fee (you pay only for underlying Fargate/EC2/EBS compute); automatic scale-to-zero (`minvCpus=0`) eliminates idle compute waste; built-in retry strategies (`evaluateOnExit`), job dependencies, array fan-out (up to `10,000` child jobs), and Spot capacity optimization; integrates natively with EventBridge, Step Functions, ECR, CloudWatch Logs, and Secrets Manager.
- **Disadvantages**: Cold-start container/EC2 provisioning latency (15–45 seconds on Fargate; 1–3 minutes when scaling EC2 nodes from 0) makes it unsuitable for synchronous sub-second HTTP APIs; debugging failed EC2-backed Compute Environments requires checking underlying ECS cluster registration + IAM instance profile + AMI storage limits.

### When to Use vs. When NOT to Use
- **Use AWS Batch** for asynchronous, finite-duration jobs (ETL, scientific simulations, report generation, periodic batch processing >15 min or heavy RAM/vCPU), array parallel processing, or when explicitly required by marking rubrics (`WSC2024 Day 1 A1 + B1`).
- **Do NOT use AWS Batch** for always-on HTTP web APIs behind an ALB (use **Amazon ECS Services** or **EC2 Auto Scaling**), sub-second event triggers <15 min (use [AWS Lambda](./aws-lambda.md)), or complex stateful human-in-the-loop workflow branching (orchestrate Batch jobs from **AWS Step Functions**).

---

## 2. Architecture

AWS Batch separates **where jobs run** (**Compute Environments**), **how jobs wait and prioritize** (**Job Queues**), and **what container runs** (**Job Definitions**). Internally, AWS Batch orchestrates tasks atop an AWS-managed **Amazon ECS** execution layer inside your VPC subnets.

```mermaid
flowchart LR
    Trigger["EventBridge Scheduler / Step Functions / CLI"] -->|"SubmitJob"| JQ["AWS Batch Job Queue (Priority Ordered)"]
    JQ -->|"Schedules Runnable Jobs"| CE1["Managed Fargate Compute Env (Private Subnets AZ-a and AZ-b)"]
    JQ -->|"Optional Overflow"| CE2["Managed EC2 Spot Compute Env (SPOT_PRICE_CAPACITY_OPTIMIZED)"]

    subgraph VPC["Amazon VPC (us-east-1 Private Subnets)"]
        CE1 -->|"Launches Task Using Job Definition"| Task["Batch Container Task (Job Role + Execution Role)"]
        Task -->|"Pulls Image via PrivateLink"| ECR["ECR Interface Endpoints (ecr.api / ecr.dkr)"]
        Task -->|"Reads / Writes Data"| Store["S3 / DynamoDB Endpoints or RDS PostgreSQL"]
    end

    Task -->|"Writes stdout/stderr"| CW["CloudWatch Logs (/aws/batch/job)"]
    BatchCtrl["AWS Batch Control Plane (State Machine)"] -->|"Tracks SUBMITTED -> RUNNING -> SUCCEEDED"| JQ
```

### Core Components & Job Lifecycle

1. **Compute Environments (`FARGATE`, `FARGATE_SPOT`, `EC2`, `SPOT`, or `UNMANAGED`)**:
   - **Fargate / Fargate Spot (`type: MANAGED`)**: Serverless containers—no EC2 AMIs, EBS disks, or `ecsInstanceRole` to manage. Scales smoothly up to `maxvCpus` (no `minvCpus` or `desiredvCpus` needed on Fargate!). Ideal for rapid deployment and competition environments (`WSC2024 Day 1`).
   - **EC2 / Spot (`type: MANAGED`)**: Provisions an ECS-backed EC2 Auto Scaling fleet inside your subnets. Supports GPU instances (`g5`, `p4d`), huge memory, NVMe instance store, `minvCpus=0` scale-to-zero, and custom Launch Templates (for IMDSv2 + `gp3` encrypted volumes).
   - **Allocation Strategies (EC2/Spot)**:
     - **`SPOT_PRICE_CAPACITY_OPTIMIZED`** (Recommended for Spot): Picks Spot pools with lowest interruption risk AND competitive price.
     - **`BEST_FIT_PROGRESSIVE`**: Picks cheapest On-Demand instance types matching pending job `vCPU`/`Memory`.
2. **Job Queues & Fair-Share Scheduling**:
   - Maps priority order (`1`–`1000`) across 1+ Compute Environments (e.g., primary `FARGATE_SPOT` CE priority `1`, fallback `FARGATE` On-Demand CE priority `2`).
   - Optional **Scheduling Policy** enforces fair-share `shareIdentifier` weights across teams so one user cannot starve all vCPUs.
3. **Job Definitions**:
   - Immutable versioned revisions (`my-job-def:1`, `:2`) defining Docker image URI, exact Fargate `vCPU`/`Memory` pairs (e.g., `0.5 vCPU` + `1024 MiB`, `1 vCPU` + `2048 MiB`), `command`, `environment`, `secrets` (from Secrets Manager/SSM), `executionRoleArn`, `jobRoleArn`, `networkConfiguration` (`assignPublicIp: DISABLED`), `retryStrategy`, and `timeout`.
4. **Job State Machine**:
   - `SUBMITTED` -> `PENDING` (waiting on `--depends-on` upstream jobs) -> `RUNNABLE` (ready for scheduler) -> `STARTING` (pulling image / starting container) -> `RUNNING` -> `SUCCEEDED` (`exit 0`) or `FAILED` (non-zero exit or timeout).
5. **Array Jobs & Job Dependencies**:
   - **Array Jobs (`--array-properties size=N`, `2..10000`)**: Spawns `N` child jobs (`<job-id>:0` through `<job-id>:(N-1)`), injecting `AWS_BATCH_JOB_ARRAY_INDEX` into each container environment.
   - **Dependencies (`--depends-on`)**: `SEQUENTIAL` (child starts after parent `SUCCEEDED`) or `N_TO_N` (array index `i` of job B waits strictly for array index `i` of job A!).

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - Operator role (`LabRole` / `HengHaTeamRole`) needs `batch:*`, `ecs:*`, `ec2:Describe*`, `iam:PassRole`, `logs:*`.
   - **Service Role**: `AWSServiceRoleForBatch` (Service-Linked Role) OR explicit `AWSBatchServiceRole` (use `AWSServiceRoleForBatch` if account allows `CreateServiceLinkedRole`; use pre-existing `AWSBatchServiceRole` in restricted Lab accounts).
   - **Task Execution Role (`ecsTaskExecutionRole` or `game-ecs-execution-role` in WSC2024)**: Trusted by `ecs-tasks.amazonaws.com` with `AmazonECSTaskExecutionRolePolicy` (`ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `logs:CreateLogStream`, `logs:PutLogEvents`).
   - **Job Role (`jobRoleArn`, e.g., `game-ecs-role` in WSC2024)**: Trusted by `ecs-tasks.amazonaws.com` granting least-privilege permissions needed by **your container code** (DynamoDB read, S3 read, SSM Parameter Store `PutParameter`).
   - **EC2 Instance Profile (`ecsInstanceRole`)** *(ONLY required for EC2/Spot Compute Environments — NOT used for Fargate!)*: Carries `AmazonEC2ContainerServiceforEC2Role`.
2. **Default Region**: **`us-east-1` (`N. Virginia`)**.
3. **Networking & Container Dependencies**:
   - Private Subnets across `>=2` AZs (`us-east-1a`, `us-east-1b`) + `Batch-SG`.
   - **ECR Interface Endpoints** (`ecr.api`, `ecr.dkr`) + **S3 Gateway Endpoint** (required for ECR image layer pulls in Private Subnets without NAT Gateway!) + `logs` Interface Endpoint (or NAT Gateway) for CloudWatch Logs!
   - CloudWatch Log Group `/aws/batch/job` pre-created (`aws logs create-log-group`) — **Fargate tasks fail at `STARTING` if the target Log Group does not exist unless `awslogs-create-group=true` is added!**

---

## 4. AWS Console: Complete Implementation

### Task A: Create a Managed Fargate Compute Environment & Job Queue (`us-east-1`)

1. Open AWS Console in **`US East (N. Virginia) us-east-1`** -> search **`AWS Batch`**.
2. Left navigation -> **Compute environments** -> click **Create**.
3. **Compute environment configuration**:
   - **Orchestration type**: Select **AWS Fargate** (serverless containers; choose **Amazon EC2** only if you require GPUs, large instance types, or custom AMIs).
   - **Name**: `day1-proc-fargate-ce`
   - **Service role**: Select **`AWSServiceRoleForBatch`** (or pre-existing `AWSBatchServiceRole`).
   - **Tags**: Add `env=production`, `project=wsc2024-day1`.
   - Click **Next**.
4. **Instance configuration**:
   - Check **Use Fargate Spot** only for fault-tolerant retryable batch jobs; for mission-critical deterministic competition jobs (`WSC2024 Day 1`), use standard **Fargate** (`On-Demand`) or attach a Fargate Spot CE + Fargate fallback CE!
   - **Maximum vCPUs**: `16` (caps runaway batch spending!).
   - Click **Next**.
5. **Network configuration**:
   - **VPC**: Select `Data-Processing-VPC` (or `prod-vpc`).
   - **Subnets**: Select `>=2` **Private Subnets** (`priv-sub-1a`, `priv-sub-1b`).
   - **Security groups**: Select `Batch-Proc-SG` (outbound `443` to ECR/DynamoDB/S3/CW Logs & `5432` to `RDS-SG`).
   - Click **Next** -> **Review** -> **Create compute environment**. Wait until Status = **`VALID`** (`ENABLED`).
6. **Create Job Queue**:
   - Left menu -> **Job queues** -> **Create**.
   - **Orchestration type**: **Fargate** -> **Name**: `day1-proc-queue` -> **Priority**: `10`.
   - **Connected compute environments**: Select `day1-proc-fargate-ce` -> **Create job queue**. Verify Status = **`VALID`**.

### Task B: Register Job Definition & Submit a Job

1. Left menu -> **Job definitions** -> **Create**.
2. **General configuration**:
   - **Orchestration type**: **Fargate**.
   - **Job definition name**: `data-processing-app-jd`
   - **Execution timeout**: `300` seconds (guards against hung containers!).
   - **Retry strategies -> Number of attempts**: `3`; optionally add **Evaluate on exit** (`onReason: "CannotPullContainerError*"` -> `EXIT`, status non-zero -> `RETRY`).
   - **Tags**: `env=production`, `app=DataProcessingAPP`. Click **Next**.
3. **Fargate configuration**:
   - **Platform version**: `LATEST` (`1.4.0`).
   - **Assign public IP**: **Unchecked / Disabled** (strictly private subnets using VPC Endpoints / NAT!).
   - **Execution role**: Select **`game-ecs-execution-role`** (or `ecsTaskExecutionRole`).
   - **Job role**: Select **`game-ecs-role`** (application permissions for DynamoDB/S3/SSM!). Click **Next**.
4. **Container configuration**:
   - **Image**: `<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/dataprocessingapp:v1`
   - **Command**: Leave default `Dockerfile` `CMD`/`ENTRYPOINT` or specify `["./DataProcessingAPP"]`.
   - **vCPU / Memory**: `0.5` vCPU / `1024` MiB (`1 GB`) — exact valid Fargate size combination!
   - **Logging**: Driver **`awslogs`**, Options: `awslogs-group=/aws/batch/job`, `awslogs-region=us-east-1`, `awslogs-stream-prefix=dataproc`. Click **Next** -> **Create job definition**.
5. **Submit Test Job**:
   - Left menu -> **Jobs** -> **Submit new job**.
   - **Name**: `dataproc-manual-test`, **Job definition**: `data-processing-app-jd:1`, **Job queue**: `day1-proc-queue`.
   - *(Optional for Array job)*: Under **Array size**, enter `5`.
   - Click **Submit** -> watch status transition `RUNNABLE -> STARTING -> RUNNING -> SUCCEEDED`!

---

## 5. AWS CLI: Complete Implementation

### Step 1: Context Variables, CloudWatch Log Group & IAM Roles

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

# Networking & ECR image (replace with your VPC resources)
export PRIV_SUBNET_A="subnet-xxxxxxxxxxxxxxxxa"
export PRIV_SUBNET_B="subnet-xxxxxxxxxxxxxxxxb"
export BATCH_SG_ID="sg-xxxxxxxxxxxxxxxxx"
export ECR_IMAGE_URI="${ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com/dataprocessingapp:v1"

# Pre-create CloudWatch Log Group with retention (prevents ResourceNotFoundException)
aws logs create-log-group --log-group-name /aws/batch/job --region $AWS_REGION 2>/dev/null || true
aws logs put-retention-policy --log-group-name /aws/batch/job --retention-in-days 14 --region $AWS_REGION

# Create Service-Linked Role if absent (ignored cleanly if already exists)
aws iam create-service-linked-role --aws-service-name batch.amazonaws.com 2>/dev/null || true

# Use existing WSC2024 roles (or create ecsTaskExecutionRole + batchJobRole)
export EXEC_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/ecsTaskExecutionRole"
export JOB_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/batchAppJobRole"
export BATCH_SVC_ROLE="arn:aws:iam::${ACCOUNT_ID}:role/aws-service-role/batch.amazonaws.com/AWSServiceRoleForBatch"
```
- **Explanation**: Ensures `/aws/batch/job` log group exists with a 14-day retention limit and sets reusable execution/job role ARNs (substitute `game-ecs-execution-role` and `game-ecs-role` in `WSC2024 Day 1`).

### Step 2: Create Compute Environments (Fargate & EC2 Spot Examples) + Job Queue

```bash
# Option A: Serverless Fargate Compute Environment (Recommended default & WSC2024 Day 1)
export CE_ARN=$(aws batch create-compute-environment \
  --compute-environment-name day1-proc-fargate-ce \
  --type MANAGED \
  --state ENABLED \
  --service-role "${BATCH_SVC_ROLE}" \
  --compute-resources "{
    \"type\": \"FARGATE\",
    \"maxvCpus\": 16,
    \"subnets\": [\"${PRIV_SUBNET_A}\", \"${PRIV_SUBNET_B}\"],
    \"securityGroupIds\": [\"${BATCH_SG_ID}\"]
  }" \
  --tags env=production,project=wsc2024 \
  --region $AWS_REGION \
  --query 'computeEnvironmentArn' --output text)
echo "Compute Env ARN: $CE_ARN"

# Option B (Reference): Managed EC2 Spot Compute Environment (for GPU/large RAM/cost optimization)
# aws batch create-compute-environment \
#   --compute-environment-name ec2-spot-ce \
#   --type MANAGED --state ENABLED \
#   --compute-resources "{
#     \"type\": \"SPOT\",
#     \"allocationStrategy\": \"SPOT_PRICE_CAPACITY_OPTIMIZED\",
#     \"minvCpus\": 0, \"maxvCpus\": 32, \"desiredvCpus\": 0,
#     \"instanceTypes\": [\"c6i.large\", \"c5.large\", \"m6i.large\"],
#     \"subnets\": [\"${PRIV_SUBNET_A}\", \"${PRIV_SUBNET_B}\"],
#     \"securityGroupIds\": [\"${BATCH_SG_ID}\"],
#     \"instanceRole\": \"arn:aws:iam::${ACCOUNT_ID}:instance-profile/ecsInstanceRole\"
#   }" --region $AWS_REGION

# Wait until Compute Environment becomes VALID before attaching a Job Queue
sleep 5
aws batch describe-compute-environments \
  --compute-environments day1-proc-fargate-ce \
  --query 'computeEnvironments[0].{Status:status,State:state}' --region $AWS_REGION

# Create Priority Job Queue pointing to the Compute Environment
export JQ_ARN=$(aws batch create-job-queue \
  --job-queue-name day1-proc-queue \
  --state ENABLED \
  --priority 10 \
  --compute-environment-order order=1,computeEnvironment="${CE_ARN}" \
  --tags env=production,project=wsc2024 \
  --region $AWS_REGION \
  --query 'jobQueueArn' --output text)
echo "Job Queue ARN: $JQ_ARN"
```
- **Parameters explained**:
  - `--type MANAGED`: AWS Batch manages scaling and provisioning inside your subnets.
  - `maxvCpus: 16`: Hard guard against accidental massive job fan-out billing.
  - `compute-environment-order order=1`: Defines routing order if multiple CEs (e.g., Spot priority `1` + On-Demand priority `2`) are attached.
- **Expected output**: Captures **`$CE_ARN`** and **`$JQ_ARN`**, and `describe-compute-environments` prints `{"Status": "VALID", "State": "ENABLED"}`.

### Step 3: Register Fargate Job Definition (`register-job-definition`)

```bash
cat << EOF > /tmp/batch-jd.json
{
  "jobDefinitionName": "data-processing-app-jd",
  "type": "container",
  "platformCapabilities": ["FARGATE"],
  "retryStrategy": {
    "attempts": 3,
    "evaluateOnExit": [
      {"onStatusReason": "CannotPullContainerError*", "action": "EXIT"},
      {"onExitCode": "*", "action": "RETRY"}
    ]
  },
  "timeout": {"attemptDurationSeconds": 300},
  "containerProperties": {
    "image": "${ECR_IMAGE_URI}",
    "resourceRequirements": [
      {"type": "VCPU", "value": "0.5"},
      {"type": "MEMORY", "value": "1024"}
    ],
    "executionRoleArn": "${EXEC_ROLE_ARN}",
    "jobRoleArn": "${JOB_ROLE_ARN}",
    "networkConfiguration": {"assignPublicIp": "DISABLED"},
    "fargatePlatformConfiguration": {"platformVersion": "LATEST"},
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/aws/batch/job",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "dataproc"
      }
    }
  },
  "tags": {"env": "production", "project": "wsc2024"}
}
EOF

export JD_ARN=$(aws batch register-job-definition \
  --cli-input-json file:///tmp/batch-jd.json \
  --region $AWS_REGION \
  --query 'jobDefinitionArn' --output text)
echo "Job Definition ARN: $JD_ARN"
```
- **Parameters explained**:
  - `platformCapabilities: ["FARGATE"]`: Required for Fargate jobs; enforces strict valid `VCPU`/`MEMORY` pairs (`0.5` vCPU -> `1024`, `2048`, `3072`, or `4096` MiB).
  - `assignPublicIp: "DISABLED"`: Mandatory for Private Subnets; requires ECR VPC Endpoints (`ecr.api`, `ecr.dkr`, `s3`) or NAT Gateway!
  - `evaluateOnExit`: Fails immediately (`EXIT`) on fatal ECR image-pull errors rather than wasting retries, while retrying transient non-zero runtime errors (`RETRY`).
- **Expected output**: `Job Definition ARN: arn:aws:batch:us-east-1:<ACCOUNT_ID>:job-definition/data-processing-app-jd:1` (Capture **`$JD_ARN`**).

### Step 4: Submit Single Job, Array Parallel Job & Sequential Dependent Job

```bash
# 1. Submit single job (Stage 2: DataProcessingAPP)
export JOB1_ID=$(aws batch submit-job \
  --job-name "dataproc-run-1" \
  --job-queue "${JQ_ARN}" \
  --job-definition "${JD_ARN}" \
  --region $AWS_REGION \
  --query 'jobId' --output text)
echo "Submitted Stage 2 Job ID: $JOB1_ID"

# 2. Submit dependent downstream job (Stage 3: DataExtractionAPP runs ONLY after JOB1 SUCCEEDS)
export JOB2_ID=$(aws batch submit-job \
  --job-name "dataextract-run-1" \
  --job-queue "${JQ_ARN}" \
  --job-definition "data-extraction-app-jd:1" \
  --depends-on "jobId=${JOB1_ID},type=SEQUENTIAL" \
  --region $AWS_REGION \
  --query 'jobId' --output text)
echo "Submitted Dependent Stage 3 Job ID: $JOB2_ID"

# 3. Submit Array Parallel Job (4 parallel shards; reads AWS_BATCH_JOB_ARRAY_INDEX 0..3)
export ARRAY_JOB_ID=$(aws batch submit-job \
  --job-name "parallel-shard-batch" \
  --job-queue "${JQ_ARN}" \
  --job-definition "${JD_ARN}" \
  --array-properties size=4 \
  --region $AWS_REGION \
  --query 'jobId' --output text)

# Check status of submitted jobs
aws batch describe-jobs --jobs "${JOB1_ID}" "${JOB2_ID}" \
  --query 'jobs[*].{Name:jobName,Id:jobId,Status:status,Reason:statusReason}' \
  --region $AWS_REGION --output table
```
- **Expected output**: Captures **`$JOB1_ID`**, **`$JOB2_ID`**, **`$ARRAY_JOB_ID`**; `describe-jobs` shows `JOB1` moving through `RUNNABLE` -> `RUNNING` -> `SUCCEEDED` while `JOB2` waits in `PENDING` until `JOB1` succeeds!

### Step 5: Pause Compute Environment / Terminate Stuck Job

```bash
# Cancel a queued job (before RUNNING) or Terminate a RUNNING job
aws batch terminate-job --job-id "${JOB1_ID}" --reason "Manual abort test" --region $AWS_REGION

# Disable a Job Queue or Compute Environment cleanly without deleting it
aws batch update-job-queue --job-queue "${JQ_ARN}" --state DISABLED --region $AWS_REGION
aws batch update-compute-environment --compute-environment "${CE_ARN}" --state DISABLED --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**AWS Batch** is a **serverless regional control plane** that maintains no persistent VMs while idle when configured with `FARGATE` or EC2 `minvCpus=0`. Individual **Jobs** are finite processes (`SUBMITTED` -> `SUCCEEDED`/`FAILED`), while **Compute Environments** and **Job Queues** have **`ENABLED` / `DISABLED`** administrative states:

1. **Enable / Disable Compute Environment & Job Queue (`update-compute-environment`, `update-job-queue`)**:
   - Setting a Job Queue to `DISABLED` pauses dispatching new `RUNNABLE` jobs (`jobs` remain queued) while letting `RUNNING` jobs finish.
   - Setting a Compute Environment to `DISABLED` stops AWS Batch from provisioning new Fargate/EC2 capacity for it.
2. **Scale-to-Zero ("Stop Compute" Equivalent)**:
   - On **Fargate**, compute automatically drops to zero billing the millisecond the job exits.
   - On **EC2/Spot Managed CEs**, set `minvCpus=0` so AWS Batch scales the underlying ECS EC2 Auto Scaling Group down to `0` instances after ~10 minutes of idle queue emptiness!
3. **Cancel vs. Terminate vs. "Restart" a Job**:
   - **`cancel-job`**: Stops jobs still in `SUBMITTED`, `PENDING`, or `RUNNABLE` (never reached container execution).
   - **`terminate-job`**: Sends `SIGTERM` -> `SIGKILL` to `RUNNING` jobs (or cancels queued ones).
   - **"Restart"**: AWS Batch jobs are immutable executions; re-running means calling `submit-job` again (or relying on `retryStrategy.attempts > 1` for automated restarts on transient exit codes).
4. **Deregister & Delete**: Job Definitions are `deregistered` (marked `INACTIVE`); Job Queues and Compute Environments **must be transitioned to `DISABLED` and finish draining (`status == VALID`) BEFORE `delete-job-queue` / `delete-compute-environment` succeeds!**

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    EBS["EventBridge Scheduler (Every 2 Min)"] -->|"batch:SubmitJob (game-scheduler-role)"| JQ["AWS Batch Job Queue"]
    JQ -->|"Runs DataProcessingAPP"| CE1["Batch Fargate CE (Data-Processing-VPC)"]
    CE1 -->|"Reads Raw Codes"| DDB["DynamoDB FeedbackTable (via Peering/Endpoint)"]
    CE1 -->|"Writes Preprocessed Rows (TCP 5432)"| RDS["Amazon RDS PostgreSQL (DataProcessingAPP)"]
    SFN["AWS Step Functions (Or Dependent Batch Job)"] -->|"Triggers Stage 3"| CE2["Batch Fargate CE (Data-Extraction-VPC)"]
    CE2 -->|"Reads PostgreSQL (TCP 5432)"| RDS
    CE2 -->|"Writes Final Secrets/Codes"| SSM["SSM Parameter Store (Intelligent-Tiering)"]
```

### Integration 1: EventBridge Scheduler -> AWS Batch (`WSC2024 Day 1 Scored Pipeline`)
- **Source -> Destination**: **Amazon EventBridge Scheduler** -> **AWS Batch `SubmitJob` API** -> **Fargate Compute Environments** (`Data-Processing-VPC` & `Data-Extraction-VPC`).
- **Purpose**: Automatically runs `DataProcessingAPP` and `DataExtractionAPP` every 2 minutes to process incoming UnicornTech codes end-to-end (`DynamoDB -> RDS -> SSM Parameter Store`), capturing **`A1` (`1.00`) + `B1` (`1.00`) + `EventBridge Scheduler B1` (`0.50`)** = **`2.50` marks**.
- **Prerequisites**: Pre-created Batch Job Queue + Job Definitions (`DataProcessingAPP`, `DataExtractionAPP`), ECR Private Endpoints (`ecr.api`, `ecr.dkr`, `s3`), `Data-Processing-VPC` <-> `Data-Extraction-VPC` VPC Peering, RDS `DataProcessingAPP` table ready.
- **IAM & Network**: EventBridge Scheduler role (`game-scheduler-role`) requires `batch:SubmitJob` on the Job Queue ARN and Job Definition ARN; Batch tasks require `game-ecs-execution-role` (`executionRoleArn`) and `game-ecs-role` (`jobRoleArn`) with `dynamodb:Scan/Query`, `ssm:PutParameter`, and `RDS-SG` TCP `5432` ingress!
- **CLI Command**:
  ```bash
  aws scheduler create-schedule \
    --name unicorntech-batch-dataproc \
    --schedule-expression "rate(2 minutes)" \
    --flexible-time-window '{"Mode":"OFF"}' \
    --target "{
      \"Arn\": \"arn:aws:scheduler:::aws-sdk:batch:submitJob\",
      \"RoleArn\": \"arn:aws:iam::${ACCOUNT_ID}:role/game-scheduler-role\",
      \"Input\": \"{\\\"JobName\\\":\\\"scheduled-dataproc\\\",\\\"JobQueue\\\":\\\"${JQ_ARN}\\\",\\\"JobDefinition\\\":\\\"${JD_ARN}\\\"}\"
    }" --region us-east-1
  ```
- **Testing & Troubleshooting**: Wait 2 minutes, run `aws batch list-jobs --job-queue day1-proc-queue --job-status SUCCEEDED`, and inspect `/aws/batch/job` logs + RDS rows!

### Integration 2: Amazon S3 -> EventBridge Rule -> AWS Batch (`Event-Driven File Processing`)
- **Purpose**: Automatically launches a heavy-duty Batch job (`>15 min` or `>10 GB RAM` impossible on Lambda) whenever a large `.csv`/`.parquet` file lands in S3, passing S3 bucket/key as container environment overrides (`ContainerOverrides`).
- **IAM & Config**: Enable S3 EventBridge Notifications (`aws s3api put-bucket-notification-configuration --notification-configuration '{"EventBridgeConfiguration":{}}'`), create EventBridge Rule matching `Object Created`, target `Batch job queue` with Input Transformer mapping `$.detail.bucket.name` & `$.detail.object.key` to `ContainerOverrides.Environment`.

### Integration 3: AWS Step Functions -> AWS Batch (`Sync Orchestration + Fan-Out`)
- **Purpose**: Step Functions uses the optimized `.sync` integration (`arn:aws:states:::batch:submitJob.sync`) to pause workflow execution until the Batch job reaches `SUCCEEDED`, catching failures cleanly and branching to SNS alerts or Stage 3 extraction!

---

## 8. Security and Encryption

1. **Encryption at Rest**:
   - **ECR Images**: Encrypt ECR repositories using SSE-AES256 or KMS CMK and enforce **Immutable Tags (`IMMUTABLE`)** (`WSC2024 Day 1 B1`).
   - **Fargate Ephemeral Storage**: AES-256 platform-encrypted by default (`20 GiB` default, expandable up to `200 GiB`).
   - **EC2 Compute Environments**: Always specify a **custom EC2 Launch Template** with `"Encrypted": true` `gp3` EBS volumes + **IMDSv2 (`HttpTokens=required`)** (`--compute-resources launchTemplate={launchTemplateId=...}`) so unencrypted EC2 root/Docker volumes are never launched!
   - **CloudWatch Logs**: Associate a KMS CMK with `/aws/batch/job` if compliance mandates CMK log encryption.
2. **Encryption in Transit**:
   - Container image pulls over `ecr.api`/`ecr.dkr` PrivateLink endpoints and AWS API calls (`DynamoDB`, `S3`, `SSM`) enforce TLS 1.2+.
   - Enforce SSL/TLS (`sslmode=require`) when containers connect to RDS PostgreSQL (`TCP 5432`).
3. **IAM & Secret Isolation (Zero Hardcoded Credentials)**:
   - Strictly separate **`executionRoleArn`** (infrastructure control: ECR pull + CloudWatch logs + reading Secrets Manager values at container boot) from **`jobRoleArn`** (application code permissions: DynamoDB/S3/SSM).
   - Inject DB passwords via **`secrets`** (`"valueFrom": "<SecretsManager-ARN>"`) inside `containerProperties` rather than plaintext `environment` variables!
4. **Network Isolation**:
   - Run Fargate/EC2 Batch tasks exclusively in **Private Subnets** (`assignPublicIp: DISABLED`). Never open inbound ports on `Batch-SG` (batch workers initiate outbound connections only!).

### Security Checklist
- **[Mandatory]** Place Batch Compute Environments strictly in **Private Subnets** (`assignPublicIp: DISABLED`) with zero inbound Security Group rules.
- **[Mandatory]** Separate `executionRoleArn` (`ecsTaskExecutionRole`) from least-privilege `jobRoleArn` (`batchAppJobRole`).
- **[Mandatory]** Fetch DB credentials via **Secrets Manager / SSM SecureString** `secrets` injection, never plaintext `environment` variables or container images.
- **[Recommended]** For EC2/Spot Compute Environments, bind an EC2 Launch Template enforcing **IMDSv2 (`HttpTokens=required`)** and **encrypted `gp3` EBS volumes**.
- **[Recommended]** Enable ECR **Image Scanning** (`scanOnPush=true`) and **Immutable Tags** (`IMMUTABLE`).
- **[Competition-Specific]** In `WSC2024 Day 1`, attach **ECR Interface Endpoints** (`ecr.api`, `ecr.dkr`) + **S3 Gateway Endpoint** inside `Data-Processing-VPC` / `Data-Extraction-VPC` (`B1`: `0.50` marks), tag Batch CEs/Queues/Job Definitions, and use `game-ecs-execution-role` / `game-ecs-role`.

---

## 9. Monitoring

- **AWS Batch Console & API Metrics**:
  - Track queue backlog and job execution states (`SUBMITTED`, `PENDING`, `RUNNABLE`, `STARTING`, `RUNNING`, `SUCCEEDED`, `FAILED`).
  - Note: AWS Batch exposes **`Batch` metrics** via **EventBridge Batch Job State Change events** (ideal for triggering SNS alerts immediately when `status == FAILED`!).
- **CloudWatch Logs (`/aws/batch/job`)**:
  - Every job attempt creates a unique log stream `<prefix>/default/<ecs-task-id>` capturing container `stdout` and `stderr`.
- **CloudWatch Alarms & EventBridge Alerts**:
  - Create an EventBridge Rule matching `source: ["aws.batch"]`, `detail-type: ["Batch Job State Change"]`, `detail.status: ["FAILED"]` -> target **SNS Topic** for real-time failure notification!
- **CloudTrail Auditing**:
  - Captures `CreateComputeEnvironment`, `CreateJobQueue`, `RegisterJobDefinition`, `SubmitJob`, `TerminateJob`, and `UpdateComputeEnvironment`.

---

## 10. Verification

```bash
export AWS_REGION="us-east-1"

# 1. Verify Compute Environment & Job Queue are ENABLED and VALID
aws batch describe-compute-environments --compute-environments day1-proc-fargate-ce \
  --query 'computeEnvironments[0].{Name:computeEnvironmentName,Type:computeResources.type,State:state,Status:status,Reason:statusReason}' --region $AWS_REGION
aws batch describe-job-queues --job-queues day1-proc-queue \
  --query 'jobQueues[0].{Name:jobQueueName,State:state,Status:status,Priority:priority}' --region $AWS_REGION

# 2. List SUCCEEDED vs FAILED jobs
aws batch list-jobs --job-queue day1-proc-queue --job-status SUCCEEDED --region $AWS_REGION --output table
aws batch list-jobs --job-queue day1-proc-queue --job-status FAILED --region $AWS_REGION --output table

# 3. Inspect job exit code & CloudWatch Log stream name
aws batch describe-jobs --jobs "${JOB1_ID}" \
  --query 'jobs[0].{Status:status,ExitCode:container.exitCode,Reason:statusReason,LogStream:container.logStreamName}' \
  --region $AWS_REGION

# 4. Tail container logs directly from CloudWatch Logs
aws logs tail /aws/batch/job --since 15m --region $AWS_REGION
```
- **Success indicators**: CE & Queue `State: ENABLED, Status: VALID`, jobs reaching `Status: SUCCEEDED` with `ExitCode: 0`, and CloudWatch logs confirming records processed/inserted.

---

## 11. Troubleshooting

### Case 1: Job Stuck Forever in `RUNNABLE` State
- **Symptom**: `submit-job` succeeds, but job stays in `RUNNABLE` for >5 minutes and never moves to `STARTING`.
- **Diagnosis**: Job Queue or Compute Environment is `DISABLED` or `INVALID`, OR requested `vCPU`/`Memory` exceeds CE `maxvCpus`, OR invalid Fargate vCPU/memory ratio, OR EC2 Compute Environment failed to register ECS container instances.
- **Diagnostic Commands**:
  ```bash
  aws batch describe-compute-environments --compute-environments day1-proc-fargate-ce --query 'computeEnvironments[0].{Status:status,Reason:statusReason,MaxVCPU:computeResources.maxvCpus}' --region us-east-1
  aws batch describe-jobs --jobs "${JOB1_ID}" --query 'jobs[0].{Status:status,Reason:statusReason,Reqs:container.resourceRequirements}' --region us-east-1
  ```
- **Root Cause**: Most frequently: (1) `CE` or `Queue` in `DISABLED` or `INVALID` state (bad service role/subnet), (2) invalid Fargate CPU/Memory combo (e.g., `1 vCPU` + `1024 MiB` — `1 vCPU` requires `2048`–`8192` MiB!), or (3) `ecsInstanceRole` missing on an EC2 Compute Environment.
- **Fix**: Fix CE IAM/subnets, adjust `resourceRequirements` to valid Fargate table values (`0.5 vCPU -> 1024..4096`, `1 vCPU -> 2048..8192`), and verify `Status == VALID`.
- **Verification**: Submit new test job; transitions `RUNNABLE -> STARTING -> RUNNING` within 15–30s.

### Case 2: Job Fails at `STARTING` (`CannotPullContainerError` or ECR Timeout)
- **Symptom**: Job transitions `STARTING -> FAILED` with `CannotPullContainerError: Error response from daemon: Get https://...ecr... timeout` or `AccessDenied`.
- **Diagnosis**: Fargate task in Private Subnet (`assignPublicIp: DISABLED`) cannot reach ECR or S3 (where ECR stores image layers!).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=<VPC_ID> --query 'VpcEndpoints[*].{Service:ServiceName,State:State}' --region us-east-1
  aws batch describe-jobs --jobs "${JOB1_ID}" --query 'jobs[0].attempts[0].container.reason' --region us-east-1
  ```
- **Root Cause**: Missing **any one** of the three required ECR private endpoints (`ecr.api`, `ecr.dkr`, AND **`s3` Gateway Endpoint** for image layers!), OR `VPCE-SG` blocks `443` from `Batch-SG`, OR `executionRoleArn` lacks `AmazonECSTaskExecutionRolePolicy`.
- **Fix**: Verify `ecr.api` + `ecr.dkr` Interface Endpoints (`private-dns-enabled=true`, inbound `443` from `Batch-SG`) + `s3` Gateway Endpoint on Private Route Table (or NAT Gateway), and attach `AmazonECSTaskExecutionRolePolicy` to `executionRoleArn`.
- **Verification**: Re-submit job and confirm `STARTING -> RUNNING`.

### Case 3: Job Fails at `STARTING` (`ResourceInitializationError: unable to pull secrets or registry auth` / CloudWatch Log Group Error)
- **Symptom**: Job dies immediately before running code with `unable to create log stream` or `failed to initialize logging driver`.
- **Diagnosis**: Log group `/aws/batch/job` does not exist or private subnet lacks path to CloudWatch Logs (`logs.us-east-1.amazonaws.com`).
- **Diagnostic Commands**:
  ```bash
  aws logs describe-log-groups --log-group-name-prefix /aws/batch/job --region us-east-1
  ```
- **Root Cause**: `/aws/batch/job` was never created, OR Private Subnet lacks `com.amazonaws.us-east-1.logs` Interface Endpoint (or NAT Gateway).
- **Fix**: Create `/aws/batch/job` log group AND ensure NAT Gateway or `logs` VPC Interface Endpoint is present with `443` allowed.
- **Verification**: Re-submit job; log stream appears under `/aws/batch/job`.

### Case 4: `DataProcessingAPP` Exits Non-Zero (`ExitCode: 1` or `137`) Inside Container
- **Symptom**: Job reaches `RUNNING`, then `FAILED` with `Essential container in task exited` (`ExitCode 1` = app error; `ExitCode 137` = OOMKilled).
- **Diagnosis**: Inspect container stdout/stderr in CloudWatch Logs; `137` means memory limit too small for workload; `1` means config/network/IAM runtime failure (`config.ini`, RDS TCP `5432`, or `jobRoleArn` permissions).
- **Diagnostic Command**:
  ```bash
  aws logs get-log-events --log-group-name /aws/batch/job --log-stream-name "<LOG_STREAM>" --region us-east-1
  ```
- **Fix**: For `137`, bump `MEMORY` in Job Definition (`1024 -> 2048 MiB`). For `1`, fix `jobRoleArn` permissions (`game-ecs-role`), RDS `5432` SG/peering route, or `config.ini` values.
- **Verification**: New job completes with `ExitCode: 0` and `SUCCEEDED`.

---

## 12. Cost and Cleanup

### Cost Model & Traps
- **AWS Batch Orchestration Fee**: **$0.00**.
- **Underlying Compute**:
  - **Fargate**: Per-second vCPU (`~$0.04048/vCPU-hr`) + RAM (`~$0.004445/GB-hr`) from image-pull start until container exit (minimum 1 minute).
  - **Fargate Spot**: Up to **70% discount** over Fargate On-Demand for interruptible batch tasks.
  - **Cost Trap**: Scheduling a Batch job every `2 minutes` via EventBridge Scheduler (`WSC2024 Day 1`) that hangs for `300s` creates overlapping concurrent Fargate containers and inflates **Cost Ratio `[CR]`**! Tune container execution time (`<10s` per run), keep `0.25–0.5 vCPU`, set job timeout (`60–120s`), and clean stale failed jobs.

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Disable Job Queue first (wait ~10s until UPDATING finishes)
aws batch update-job-queue --job-queue day1-proc-queue --state DISABLED --region $AWS_REGION
sleep 15
aws batch delete-job-queue --job-queue day1-proc-queue --region $AWS_REGION

# 2. Disable Compute Environment (wait until status VALID before deleting!)
aws batch update-compute-environment --compute-environment day1-proc-fargate-ce --state DISABLED --region $AWS_REGION
sleep 15
aws batch delete-compute-environment --compute-environment day1-proc-fargate-ce --region $AWS_REGION

# 3. Deregister Job Definition & delete Log Group
aws batch deregister-job-definition --job-definition "${JD_ARN}" --region $AWS_REGION
aws logs delete-log-group --log-group-name /aws/batch/job --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **WSC2024 TP53 Day 1 (`A1` + `B1` = `2.00` Marks)**:
  - **NEVER skip AWS Batch on Day 1!** Running `DataProcessingAPP`/`DataExtractionAPP` purely on EC2 cron loses **`2.00` easy marks** (`A1` *AWS Batch used* `1.00` + `B1` *AWS Batch executed* `1.00`)!
  - Use **Managed Fargate Compute Environments** (`0.5 vCPU / 1024 MiB`) inside `Data-Processing-VPC` / `Data-Extraction-VPC` for speed and zero EC2 AMI overhead.
  - Attach **`game-ecs-execution-role`** (`executionRoleArn`) + **`game-ecs-role`** (`jobRoleArn`), pre-create `/aws/batch/job`, ensure **ECR Endpoints (`ecr.api`, `ecr.dkr`, `s3`)** exist, and trigger via **EventBridge Scheduler** (`B1`: `0.50` marks).
  - Verify at least one job has **`SUCCEEDED`** (`list-jobs --job-status SUCCEEDED`) so `AWS Batch executed` passes automated scoring!
- **Rapid Verification One-Liner**:
  ```bash
  aws batch list-jobs --job-queue day1-proc-queue --job-status SUCCEEDED --region us-east-1 --query 'jobSummaryList[*].{Name:jobName,Status:status,StoppedAt:stoppedAt}' --output table
  ```

---

## 14. Official References

- [AWS Batch User Guide](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)
- [AWS Batch on AWS Fargate](https://docs.aws.amazon.com/batch/latest/userguide/fargate.html)
- [AWS Batch Compute Environments & Allocation Strategies](https://docs.aws.amazon.com/batch/latest/userguide/compute_environments.html)
- [AWS Batch Job Definitions & IAM Roles](https://docs.aws.amazon.com/batch/latest/userguide/job_definitions.html)
- [Array Jobs & Job Dependencies](https://docs.aws.amazon.com/batch/latest/userguide/array_jobs.html)
- [AWS CLI v2 Batch Reference](https://docs.aws.amazon.com/cli/latest/reference/batch/index.html)
