# AWS X-Ray

## 1. Introduction

**AWS X-Ray** is AWS's fully managed **distributed tracing service** that helps engineers analyze, debug, and profile microservices, serverless applications, and containerized distributed architectures in production. Unlike isolated CloudWatch Logs (which show what happened inside a single compute node) or aggregate CloudWatch Metrics (which show overall latency or error totals), AWS X-Ray tracks **individual end-to-end requests** as they hop across edge APIs, compute containers/functions, message queues, and databases, automatically rendering a live **Service Map** with latency distributions, fault/error hotspots, and throttles.

### Core Concepts & Anatomy of a Trace
| Term | Definition & Structure | Example |
|---|---|---|
| **Trace ID (`X-Amzn-Trace-Id`)** | Globally unique HTTP header tying every hop of one request together (`Root=1-<8-hex-epoch>-<24-hex-id>;Parent=<16-hex-span>;Sampled=1`) | `Root=1-676f1a2b-3c4d5e6f7a8b9c0d1e2f3a4b;Sampled=1` |
| **Segment** | Primary telemetry document emitted by a service/compute tier recording `start_time`, `end_time`, HTTP request/response status, `fault` (5xx), `error` (4xx), `throttle` (429), and AWS resource IDs | API Gateway stage segment, Lambda invocation segment, ECS app segment |
| **Subsegment** | Nested span inside a Segment measuring downstream SDK calls, SQL queries, HTTP calls, or custom code blocks | DynamoDB `PutItem`, RDS PostgreSQL query, S3 `GetObject`, external REST API |
| **Annotations** | Indexed key-value pairs (max `50` per trace) searchable in X-Ray filter expressions (`annotation.orderId = "ORD-42"`) | `env: "prod"`, `tenantId: "vip-01"` |
| **Metadata** | Non-indexed arbitrary JSON payloads stored for deep debugging inside an individual trace view | Request payload summary, retry count (NEVER secrets!) |
| **Sampling Rules** | Configurable rules controlling what percentage of requests are traced (default rule: **1 request/sec reservoir + 5% additional**) | `100%` on `/checkout` errors, `0%` on `/health` |
| **Service Map (Service Graph)** | Visual topology graph synthesized from Trace Segments showing upstream/downstream nodes, average latency, TPS, and 2XX/4XX/5XX/Throttle rings | `Client -> API Gateway -> Lambda -> DynamoDB` |

### Real-World & Competition Use Cases
- **WorldSkills 2024 TP53 Day 1 (`E1` — `0.50` marks) & Day 2 (`E2` — `0.50` marks)**: Enabling **API Gateway Active X-Ray Tracing** on REST API Stages (`tracingEnabled=true`) and downstream Lambda functions (`Mode=Active`) so automated CIS evaluation verifies end-to-end request observability across UnicornTech Ingestion and Healthcare IoT APIs.
- **ECS Fargate & Microservice Bottleneck Profiling**: Running the `amazon/aws-xray-daemon` (or AWS Distro for OpenTelemetry `ADOT` Collector) as a sidecar container in ECS Fargate tasks to trace `stub1.zip` / Java / Python / Node.js HTTP & database calls.
- **Broken User Journey Root-Cause Analysis (`IndiaSkills District M2 B27`)**: Integrating **CloudWatch Synthetics Canaries** with X-Ray Active Tracing so failed browser canary runs link HAR files + screenshots directly to the exact backend X-Ray Trace ID that threw a `500` or timed out.

### Advantages & Disadvantages
- **Advantages**: Native zero-code tracing support on API Gateway, Lambda, SNS, SQS, Step Functions, App Runner, and ALB header injection; integrated directly into CloudWatch ServiceLens; low overhead via local UDP daemon batching and configurable sampling; Pay-per-trace pricing with generous monthly free tier.
- **Disadvantages**: Capturing downstream subsegments (DynamoDB, RDS SQL, outbound `requests`/`axios`) inside Lambda or ECS still requires instrumenting application code with the **AWS X-Ray SDK** (or **OpenTelemetry / ADOT Lambda Layer**); UDP `127.0.0.1:2000` daemon batching means crashed/OOM processes can drop buffered segments; raw traces expire after **30 days**.

### When to Use vs. When NOT to Use
- **Use AWS X-Ray** whenever you need cross-service request correlation (`API Gateway -> Lambda -> DynamoDB/RDS`), p95/p99 latency breakdown by downstream dependency, or competition scoring (`WSC2024 Day 1 E1` / `Day 2 E2`).
- **Do NOT use AWS X-Ray** for long-term structured audit trails (>30 days -> use CloudTrail / CloudWatch Logs), OS-level RAM/disk infrastructure monitoring (use [CloudWatch Agent](./cloudwatch-agent.md)), or full OpenTelemetry multi-cloud observability if your team already standardizes on OTLP exporting directly to external APM vendors (though AWS ADOT still lets you dual-export to X-Ray!).

---

## 2. Architecture

AWS X-Ray operates through **trace header propagation (`X-Amzn-Trace-Id`)** across network hops paired with **out-of-band asynchronous segment shipping** via the X-Ray Daemon / service-managed agents.

```mermaid
flowchart LR
    Client["Client / CloudWatch Synthetics Canary"] -->|"HTTPS Request"| APIGW["Amazon API Gateway Stage (Active X-Ray Enabled)"]
    APIGW -->|"Injects X-Amzn-Trace-Id (Sampled=1) + Lambda Invoke"| Lambda["AWS Lambda (Mode=Active + X-Ray SDK / ADOT)"]
    Lambda -->|"DynamoDB / RDS Call (Subsegment)"| DB["Amazon DynamoDB / Amazon RDS"]

    subgraph ECSFargate["ECS Fargate Task (awsvpc Network Mode)"]
        AppContainer["App Container + X-Ray SDK"] -->|"UDP 127.0.0.1:2000"| Sidecar["X-Ray Daemon Sidecar (amazon/aws-xray-daemon)"]
    end

    APIGW -.->|"Managed Segment Upload"| XRayAPI["AWS X-Ray Backend (us-east-1)"]
    Lambda -.->|"Lambda Runtime Daemon Upload (HTTPS 443)"| XRayAPI
    Sidecar -.->|"Batched PutTraceSegments (HTTPS 443)"| XRayAPI

    XRayAPI --> ServiceMap["X-Ray Service Map & Analytics"]
    XRayAPI --> ServiceLens["CloudWatch ServiceLens & Groups"]
```

### Internal Mechanics & Data Flow
1. **Header Injection & Propagation**:
   - When **API Gateway Active X-Ray Tracing** is enabled on a Stage, API Gateway generates (or honors an incoming) `X-Amzn-Trace-Id` header, runs the sampling decision, emits its own API Gateway Segment, and passes the `X-Amzn-Trace-Id` header downstream to Lambda, ALB, or HTTP integrations.
   - *(Note: Even ALB automatically injects `X-Amzn-Trace-Id: Root=...` on inbound requests, though ALB itself does not emit an X-Ray segment; your backend app reads `Root=...` so downstream calls stay linked!)*
2. **Lambda Execution Environment**:
   - AWS Lambda runs an embedded X-Ray daemon inside the managed execution sandbox. Setting `TracingConfig: { Mode: "Active" }` instructs Lambda to emit the `AWS::Lambda` (service wrapper) and `AWS::Lambda::Function` (handler execution, `Initialization` cold start vs `Invocation`) segments automatically.
   - Inside handler code, calling `patch_all()` (Python `aws-xray-sdk`), `AWSXRay.captureAWSv3Client(...)` (Node.js), or attaching the **AWS Distro for OpenTelemetry (ADOT) Lambda Layer** instruments `boto3`, `pg`/`psycopg2`, and HTTP clients so downstream DynamoDB/RDS/S3 calls appear as **Subsegments**.
3. **EC2 & ECS Sidecar Daemon**:
   - Because EC2/ECS containers do not share Lambda's sandbox daemon, applications send JSON segments locally over **UDP port `2000`** (`127.0.0.1:2000` in ECS `awsvpc` task localhost or EC2 host) to the `xray` daemon. The daemon polls sampling rules from `xray.us-east-1.amazonaws.com`, buffers segments, and uploads batches via `PutTraceSegments` over HTTPS (`443`).

---

## 3. Prerequisites

1. **AWS Region**: **`us-east-1` (`N. Virginia`)** (X-Ray trace data, Service Map, Sampling Rules, and Groups are strictly regional).
2. **IAM Permissions**:
   - **API Gateway**: Automatically emits trace segments via AWS managed permissions when Stage `tracingEnabled` is enabled; no separate IAM role needed on API Gateway for X-Ray.
   - **Lambda Execution Role (`game-lambda-role` / custom role) & ECS Task Role (`game-ecs-role`) / EC2 Instance Profile**: MUST attach the AWS managed policy **`AWSXRayDaemonWriteAccess`**, which grants:
     - `xray:PutTraceSegments`
     - `xray:PutTelemetryRecords`
     - `xray:GetSamplingRules`
     - `xray:GetSamplingTargets`
     - `xray:GetSamplingStatisticSummaries`
3. **Network & Ports**:
   - **Local Loopback**: UDP port `2000` (`127.0.0.1:2000`) between application and X-Ray daemon (no SG opening needed on loopback inside `awsvpc` ECS task or EC2 localhost).
   - **Outbound Egress**: TCP `443` (HTTPS) to `xray.us-east-1.amazonaws.com` (via NAT Gateway for private subnets, or via Interface VPC Endpoint `com.amazonaws.us-east-1.xray`).
4. **SDK / Runtime Dependencies**:
   - Python: `aws-xray-sdk` (`pip install aws-xray-sdk`) OR managed **ADOT Lambda Layer** (`arn:aws:lambda:us-east-1:901920570463:layer:aws-otel-python-...`).
   - Node.js: `aws-xray-sdk-core` OR ADOT Lambda Layer.
   - Container Sidecar Image: `public.ecr.aws/xray/aws-xray-daemon:latest` (or `amazon/aws-xray-daemon`).

---

## 4. AWS Console: Complete Implementation

### Task A: Enable API Gateway Active X-Ray Tracing (`WSC2024 Day 1 E1` & `Day 2 E2`)
1. Sign in to AWS Console in **`us-east-1`**, search **`API Gateway`**, and click your REST API (e.g., `UnicornTech-Ingest-API` or `Healthcare-Enterprise-API`).
2. In the left navigation pane under your API, click **Stages**.
3. Click your active deployment stage (e.g., **`prod`** or **`v1`**).
4. Scroll to the **Logs and tracing** section (or tab in legacy/new Console) and click **Edit**.
5. Check the box for **X-Ray tracing** (**Active tracing**) -> click **Save changes**.
6. *(Best Practice)* If you also modify stage logging or method settings, click **Deploy API** from **Resources** if prompted; Stage tracing toggle takes effect immediately on the stage.

### Task B: Enable AWS Lambda Active X-Ray Tracing
1. Search **`Lambda`** -> click your ingestion or query function (e.g., `unicorntech-ingest-fn` or `enterprise-get-value-fn`).
2. Click the **Configuration** tab -> left sub-menu **Monitoring and operations tools** -> click **Edit**.
3. Under **AWS X-Ray**, toggle **Active tracing** ON -> click **Save**.
4. Verify IAM Permission: Under **Configuration** -> **Permissions** -> click the **Execution role** link -> verify **`AWSXRayDaemonWriteAccess`** (or equivalent `xray:PutTraceSegments`) is attached!

### Task C: Add X-Ray Sidecar Container in ECS Fargate Task Definition
1. Open **Amazon ECS** -> **Task definitions** -> **Create new revision** of your Fargate task (`awsvpc` network mode).
2. In **Container definitions**, click **Add container**:
   - **Container name**: `xray-daemon`
   - **Image URI**: `public.ecr.aws/xray/aws-xray-daemon:latest`
   - **Essential container**: `Yes`
   - **Port mappings**: Container port **`2000`**, Protocol **`UDP`** (only required locally; in `awsvpc`, containers share `127.0.0.1`).
   - **Resource allocation**: `0.125 vCPU` (`128` CPU units) and `128 MB` memory (very lightweight).
   - **Log configuration**: Enable `awslogs` (required by `WSC2024 Day 2 D2`!).
3. Ensure the **Task Role** (NOT just Execution Role!) has **`AWSXRayDaemonWriteAccess`** attached, then save the revision and update the ECS Service.

### Task D: View Service Map & Traces in CloudWatch Console
1. Search **`CloudWatch`** -> in left navigation under **X-Ray traces**, click **Service map** (or **Application Signals / Service Map**).
2. Select time range (`Last 15 minutes`). Observe interactive nodes (`Client -> API Gateway Stage -> Lambda -> DynamoDB`) with latency metrics and colored health rings (Green = OK, Yellow = 4XX Fault/Throttle, Red = 5XX Fault).
3. Click any node -> **View traces** -> click a Trace ID to inspect the **Segments Timeline** waterfall (showing `Initialization` cold start duration, `Invocation` handler time, and downstream `DynamoDB` subsegment milliseconds).

---

## 5. AWS CLI: Complete Implementation

Set your environment variables:
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export API_ID="<YOUR_REST_API_ID>"
export STAGE_NAME="prod"
export LAMBDA_NAME="<YOUR_LAMBDA_FUNCTION_NAME>"
export LAMBDA_ROLE_NAME="<YOUR_LAMBDA_ROLE_NAME>"
```

### 1. Enable API Gateway Active X-Ray Tracing (`WSC2024 Day 1 E1` & `Day 2 E2`)
```bash
aws apigateway update-stage \
  --rest-api-id "$API_ID" \
  --stage-name "$STAGE_NAME" \
  --patch-operations op=replace,path=/tracingEnabled,value=true \
  --region "$AWS_REGION"
```
- **What it does**: Activates X-Ray active tracing on the REST API Stage so API Gateway generates/propagates `X-Amzn-Trace-Id` headers and emits stage segments.
- **Key parameters**: `--patch-operations op=replace,path=/tracingEnabled,value=true` flips the stage's tracing boolean cleanly without overwriting throttling or log settings.
- **Expected output**:
  ```json
  {
    "stageName": "prod",
    "tracingEnabled": true,
    "deploymentId": "abc123",
    "cacheClusterEnabled": false
  }
  ```

### 2. Attach `AWSXRayDaemonWriteAccess` & Enable Lambda Active Tracing
```bash
# Attach required IAM permissions to Lambda's execution role
aws iam attach-role-policy \
  --role-name "$LAMBDA_ROLE_NAME" \
  --policy-arn "arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess"

# Enable Active Tracing on Lambda
aws lambda update-function-configuration \
  --function-name "$LAMBDA_NAME" \
  --tracing-config Mode=Active \
  --region "$AWS_REGION"
```
- **Expected output**: Function JSON including `"TracingConfig": {"Mode": "Active"}`.
- **Note**: Remember to patch AWS SDK calls inside Lambda code (e.g., Python `from aws_xray_sdk.core import patch_all; patch_all()`) so DynamoDB/RDS subsegments appear!

### 3. Configure KMS Encryption at Rest & Custom Sampling Rule / Group
```bash
# Optional: Encrypt X-Ray traces at rest using KMS CMK
export KMS_KEY_ARN="arn:aws:kms:us-east-1:${ACCOUNT_ID}:key/<KMS_KEY_ID>"
aws xray put-encryption-config \
  --type "KMS" \
  --key-id "$KMS_KEY_ARN" \
  --region "$AWS_REGION"

# Create a Sampling Rule that SKIPS noisy /health checks (0% cost) while keeping higher priority
cat > xray-skip-health.json << 'EOF'
{
  "SamplingRule": {
    "RuleName": "SkipHealthChecks",
    "Priority": 100,
    "FixedRate": 0.0,
    "ReservoirSize": 0,
    "ServiceName": "*",
    "ServiceType": "*",
    "Host": "*",
    "HTTPMethod": "GET",
    "URLPath": "/health*",
    "ResourceARN": "*",
    "Version": 1
  }
}
EOF
aws xray create-sampling-rule --cli-input-json file://xray-skip-health.json --region "$AWS_REGION"

# Create an X-Ray Group to isolate 5XX faults or slow requests (>2s) & emit CloudWatch metric
aws xray create-group \
  --group-name "Prod-Critical-Faults" \
  --filter-expression 'fault = true OR responsetime > 2' \
  --insights-configuration InsightsEnabled=true,NotificationsEnabled=false \
  --region "$AWS_REGION"
```
- **Expected output (`create-group`)**: Returns `GroupARN` (`arn:aws:xray:us-east-1:<ACCOUNT_ID>:group/Prod-Critical-Faults/...`).

### 4. Query Service Graph & Trace Summaries via CLI
```bash
START_TIME=$(date -u -d '15 minutes ago' +%s)
END_TIME=$(date -u +%s)

# List recent trace summaries
aws xray get-trace-summaries \
  --start-time "$START_TIME" \
  --end-time "$END_TIME" \
  --sampling \
  --region "$AWS_REGION"

# Fetch Service Graph JSON (API Gateway -> Lambda -> DynamoDB)
aws xray get-service-graph \
  --start-time "$START_TIME" \
  --end-time "$END_TIME" \
  --region "$AWS_REGION" \
  --query 'Services[*].{Name:Name,Type:Type,Edges:Edges[*].ReferenceId,Summary:SummaryStatistics}'
```

### 5. Disable / Revert / Cleanup
```bash
# Disable X-Ray tracing on API Gateway Stage & Lambda
aws apigateway update-stage --rest-api-id "$API_ID" --stage-name "$STAGE_NAME" --patch-operations op=replace,path=/tracingEnabled,value=false --region "$AWS_REGION"
aws lambda update-function-configuration --function-name "$LAMBDA_NAME" --tracing-config Mode=PassThrough --region "$AWS_REGION"

# Delete custom Sampling Rule & X-Ray Group (reset encryption to NONE if deleting KMS key)
aws xray delete-sampling-rule --rule-name "SkipHealthChecks" --region "$AWS_REGION"
aws xray delete-group --group-name "Prod-Critical-Faults" --region "$AWS_REGION"
aws xray put-encryption-config --type "NONE" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

The AWS X-Ray backend and Service Map are **fully managed serverless regional services** with zero control-plane servers to boot or shut down. Operational lifecycle controls occur at the **instrumentation and daemon** layers:

| Layer | Enable / Start | Disable / Stop | Behavior / Impact |
|---|---|---|---|
| **API Gateway Stage** | `tracingEnabled=true` | `tracingEnabled=false` | Immediately begins or stops emitting stage segments & setting `Sampled=1` headers |
| **AWS Lambda** | `Mode=Active` | `Mode=PassThrough` | **`Active`**: Lambda samples requests that have no upstream trace header; **`PassThrough`**: Lambda ONLY emits segments if an upstream caller (like API Gateway) already initiated a sampled trace |
| **ECS / EC2 X-Ray Daemon** | Task sidecar running / `systemctl start xray` | Stop sidecar / `systemctl stop xray` | Stopping daemon halts UDP `2000` trace shipping immediately; application continues running normally (UDP is fire-and-forget) |
| **Sampling Rules** | `create-sampling-rule` (`FixedRate > 0`) | `update-sampling-rule` (`FixedRate: 0, ReservoirSize: 0`) | Instantly throttles/mutes trace volume without code redeployment or container restarts |
| **Data Retention** | Automatic | **30-day rolling TTL** | AWS X-Ray automatically expires traces older than 30 days (no manual delete API needed for individual traces) |

---

## 7. Service-to-Service Integration

```mermaid
flowchart TB
    Canary["CloudWatch Synthetics Canary (Scheduled Browser Check)"] -->|"Active Tracing Enabled"| APIGW["API Gateway (tracingEnabled=true)"]
    APIGW -->|"X-Amzn-Trace-Id"| Lambda["AWS Lambda (Mode=Active + aws-xray-sdk patch_all)"]
    Lambda -->|"Auto-Instrumented Subsegment"| DDB["DynamoDB (FeedbackTable / cloudraiser-iot)"]
    Lambda -->|"SQL Subsegment"| RDS["Amazon RDS PostgreSQL / Aurora"]

    APIGW -->|"OR VPC Link / ALB"| ECS["ECS Fargate Task (App -> 127.0.0.1:2000 -> xray-daemon)"]
    ECS -->|"VPC Interface Endpoint (com.amazonaws.us-east-1.xray)"| XRay["AWS X-Ray Service (us-east-1)"]
    Lambda --> XRay
    Canary --> XRay
```

### Integration 1: API Gateway + Lambda + DynamoDB / RDS (`WSC2024 Day 1 E1` & `Day 2 E2`)
- **Purpose**: Provide complete waterfall latency tracing across REST ingestion (`POST /post_data`), Lambda handler execution, and DynamoDB/Aurora persistence.
- **Prerequisites**: API Gateway Stage `tracingEnabled=true`, Lambda `TracingConfig.Mode=Active`, Lambda Role has `AWSXRayDaemonWriteAccess`, Lambda code initializes `aws_xray_sdk.core.patch_all()` (Python) or ADOT layer outside the handler so cold starts are minimized.
- **Verification**: Send `POST`/`GET` requests -> open X-Ray Service Map -> confirm 4 connected nodes (`Client -> API Gateway -> Lambda -> DynamoDB`) appear within 30–60 seconds.

### Integration 2: ECS Fargate + X-Ray Daemon Sidecar + VPC Endpoint
- **Purpose**: Trace containerized Python/Go/Java web services (such as `stub1.zip` or backend microservices) inside private subnets without exposing tasks to the internet.
- **Network**: Containers in `awsvpc` mode share `localhost` (`127.0.0.1:2000/udp`); the sidecar container sends outbound TLS `443` traffic via NAT Gateway or an Interface VPC Endpoint (`com.amazonaws.us-east-1.xray`) whose SG allows port `443` from the ECS Task SG.
- **Config**: Pass environment variable `AWS_XRAY_DAEMON_ADDRESS=127.0.0.1:2000` (and `AWS_XRAY_CONTEXT_MISSING=LOG_ERROR` so unit/local tests never crash if daemon is absent!).

### Integration 3: CloudWatch Synthetics Canaries -> Backend X-Ray Traces (`District M2 B27`)
- **Purpose**: Eliminate guesswork during intermittent customer journey failures by pairing synthetic headless-Chrome screenshots + HAR network waterfall files directly with backend X-Ray Trace IDs.
- **Configuration**: When creating a CloudWatch Synthetics Canary (`CreateCanary`), set `ActiveTracing: true` in `RunConfig` (and ensure the Canary execution role includes `AWSXRayDaemonWriteAccess`).
- **Verification**: Click any failed Canary run in CloudWatch -> Synthetics -> click the linked **Traces** tab to jump straight into the offending backend API/Lambda error!

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - Default: AWS X-Ray encrypts all stored trace segments using an **AWS-owned AES-256 key**.
  - Customer-Managed KMS Key (`CMK`): Run `aws xray put-encryption-config --type KMS --key-id <ARN>` so X-Ray encrypts trace segments and service graph payloads with your KMS CMK, enabling auditability in CloudTrail and instant cryptographic revocation. Ensure the KMS Key Policy permits `xray.amazonaws.com` (and authorized IAM principals calling `PutTraceSegments` / `BatchGetTraces`) to use the key.
- **Encryption in Transit**: All communication between API Gateway, Lambda, X-Ray Daemon, and `xray.us-east-1.amazonaws.com` uses **TLS 1.2+**. Local loopback UDP `127.0.0.1:2000` never leaves the host/task ENI boundary.
- **Private VPC Path**: Deploy an Interface VPC Endpoint (`com.amazonaws.us-east-1.xray`, Private DNS enabled) so ECS/EC2 X-Ray daemons transmit trace segments purely over the AWS internal backbone.
- **Trace Data Sanitization (CRITICAL)**: X-Ray traces capture HTTP headers, URL query parameters, and SDK payloads. **NEVER** store passwords, JWT/Bearer tokens, API keys, PII, or unparameterized SQL strings containing secrets inside X-Ray **Annotations**, **Metadata**, or **Subsegments**! Configure SDK SQL parameter sanitization (`record_params=False`) and scrub `Authorization` headers.

### Security Checklist
- **[Mandatory]** Grant only `AWSXRayDaemonWriteAccess` (write-only trace ingestion + sampling read) to Lambda/ECS Task Roles — never grant `AWSXRayFullAccess` (which allows reading every trace across the account) to workload roles!
- **[Mandatory]** Sanitize all sensitive headers (`Authorization`, `Cookie`), PII, and SQL literals before emitting subsegments or custom X-Ray annotations/metadata.
- **[Recommended]** Configure X-Ray Encryption at Rest with a KMS Customer-Managed Key (`put-encryption-config --type KMS`) for regulated healthcare/financial workloads.
- **[Recommended]** Use a VPC Interface Endpoint (`com.amazonaws.us-east-1.xray`) for private ECS/EC2 subnets to avoid NAT Gateway traversal.
- **[Optional]** Restrict X-Ray read access (`xray:BatchGetTraces`, `xray:GetTraceSummaries`) strictly to SRE/DevOps IAM roles via IAM policies.
- **[Competition-Specific]** In `WSC2024 Day 1 E1` & `Day 2 E2`, activate X-Ray tracing directly on the **API Gateway Stage** in `us-east-1` (`tracingEnabled=true`) and verify `game-lambda-role` includes X-Ray write permissions.

---

## 9. Monitoring

- **Monitoring X-Ray with CloudWatch (`AWS/X-Ray` Namespace)**:
  - Creating an **X-Ray Group** (`aws xray create-group`) automatically publishes `ApproximateTraceCount` metrics to CloudWatch every minute for that filter expression (e.g., `fault = true` -> trigger an alarm when server faults spike!).
  - **CloudWatch ServiceLens**: Unifies X-Ray Traces, Service Maps, CloudWatch Logs, and CloudWatch Metrics in a single drill-down pane—allowing you to jump directly from a red X-Ray trace segment to the exact correlated Lambda/ECS CloudWatch Log lines via `TraceId`.
- **Daemon Telemetry Monitoring**:
  - The X-Ray Daemon periodically sends `PutTelemetryRecords` reporting `SegmentsSentCount`, `SegmentsRejectedCount`, `BackendConnectionErrors`, and `SegmentsSpilloverCount` (dropped when local buffer overflows). Inspect ECS container logs (`awslogs`) for daemon errors if segments go missing.
- **CloudTrail Auditing**:
  - Management actions (`UpdateStage`, `UpdateFunctionConfiguration`, `PutEncryptionConfig`, `CreateSamplingRule`, `CreateGroup`) appear in CloudTrail; high-volume `PutTraceSegments` calls are data-plane operations not recorded in management event trails.

---

## 10. Verification

1. **Verify API Gateway Stage & Lambda Configuration**:
   ```bash
   aws apigateway get-stage --rest-api-id "$API_ID" --stage-name "$STAGE_NAME" \
     --query '{Stage:stageName,Tracing:tracingEnabled}' --region us-east-1
   aws lambda get-function-configuration --function-name "$LAMBDA_NAME" \
     --query '{Function:FunctionName,Tracing:TracingConfig.Mode}' --region us-east-1
   ```
   - **Pass Indicator**: `Tracing: true` on API Gateway Stage; `Tracing: "Active"` on Lambda.
2. **Verify Trace Header Propagation via HTTP Call**:
   ```bash
   curl -i -s "https://${API_ID}.execute-api.us-east-1.amazonaws.com/${STAGE_NAME}/get_value?id=01" | grep -i "x-amzn-trace-id"
   ```
   - **Pass Indicator**: Response headers return `X-Amzn-Trace-Id: Root=1-...` (or X-Ray Service Map shows incoming requests within 30s).
3. **Verify Real Traces & Service Graph Populated**:
   ```bash
   aws xray get-trace-summaries \
     --start-time "$(date -u -d '10 minutes ago' +%s)" \
     --end-time "$(date -u +%s)" \
     --region us-east-1 --query 'TraceSummaries[0:3].{Id:Id,Duration:Duration,Http:Http.HttpStatus,Fault:HasFault}'
   ```
   - **Pass Indicator**: Non-empty list of Trace IDs with HTTP status codes (`200`) and subsecond/measured `Duration`.

---

## 11. Troubleshooting

### Issue 1: API Gateway Appears in Service Map, Lambda Shows Missing or No Downstream DB Subsegments
- **Symptom**: Service Map shows `Client -> API Gateway -> Lambda`, **but** clicking Lambda shows empty execution internals and DynamoDB/RDS does not appear at all.
- **Diagnosis**: Lambda either lacks `AWSXRayDaemonWriteAccess`, has `TracingConfig.Mode` left as `PassThrough` when called directly, OR application code never patched AWS SDK / DB libraries (`patch_all()`).
- **Diagnostic Commands**:
  ```bash
  aws lambda get-function-configuration --function-name "$LAMBDA_NAME" --query '{Role:Role,Tracing:TracingConfig}' --region us-east-1
  aws iam list-attached-role-policies --role-name "$LAMBDA_ROLE_NAME"
  aws logs filter-log-events --log-group-name "/aws/lambda/${LAMBDA_NAME}" --filter-pattern "xray" --region us-east-1
  ```
- **Root Cause**: Missing `AWSXRayDaemonWriteAccess` policy or missing SDK patching (`aws-xray-sdk` / ADOT layer).
- **Fix**: Attach `AWSXRayDaemonWriteAccess` to the Lambda role, set `Mode=Active`, and add `patch_all()` (or attach ADOT Lambda Layer with `AWS_LAMBDA_EXEC_WRAPPER=/opt/otel-instrument`).
- **Verification**: Invoke API endpoint again; confirm `DynamoDB` or `RDS` node connects to `Lambda` on the X-Ray Service Graph.

### Issue 2: ECS Fargate App Logs `Failed to send segment to 127.0.0.1:2000: connection refused`
- **Symptom**: Containerized app fails to emit traces (or throws unhandled `SegmentNotFoundException` / UDP error if context-missing isn't configured).
- **Diagnosis**: X-Ray sidecar container is not present in the same `awsvpc` Task Definition, OR crashed on startup due to missing IAM permissions or outbound HTTPS block.
- **Diagnostic Commands**:
  ```bash
  aws ecs describe-tasks --cluster <CLUSTER> --tasks <TASK_ARN> --region us-east-1 \
    --query 'tasks[0].containers[*].{Name:name,LastStatus:lastStatus,Reason:reason}'
  ```
- **Root Cause**: Missing `xray-daemon` container in task definition, missing `AWSXRayDaemonWriteAccess` on ECS **Task Role** (confused with Execution Role!), or private subnet missing NAT / `xray` VPC Interface Endpoint.
- **Fix**: Add `public.ecr.aws/xray/aws-xray-daemon:latest` container on UDP `2000` in the same task definition, attach `AWSXRayDaemonWriteAccess` to `taskRoleArn`, set `AWS_XRAY_CONTEXT_MISSING=LOG_ERROR`, and verify HTTPS `443` egress.
- **Verification**: Inspect `xray-daemon` CloudWatch logs (`Successfully sent batch of X segments`) and verify ECS service appears in Service Map.

### Issue 3: Traces Missing Completely Because Sampling Rate or Header Was Stripped
- **Symptom**: Requests succeed (`200 OK`) via CloudFront/ALB/API Gateway, yet zero traces appear in `get-trace-summaries` after 2 minutes.
- **Diagnosis**: Either a high-priority custom sampling rule matches `*` with `FixedRate: 0`, OR an intermediate proxy/WAF/API integration stripped `X-Amzn-Trace-Id`, OR caller looked in the wrong AWS region (e.g., `us-west-2` instead of `us-east-1`).
- **Diagnostic Commands**:
  ```bash
  aws xray get-sampling-rules --region us-east-1
  aws apigateway get-stage --rest-api-id "$API_ID" --stage-name "$STAGE_NAME" --query 'tracingEnabled' --region us-east-1
  ```
- **Root Cause**: Restrictive sampling rule (`FixedRate: 0`), `tracingEnabled: false`, or inspecting wrong region.
- **Fix**: Verify `us-east-1`, ensure `tracingEnabled=true`, and ensure Default sampling rule (`Priority: 10000`, `ReservoirSize: 1`, `FixedRate: 0.05`) is intact.
- **Verification**: Re-send 5 requests and run `aws xray get-trace-summaries --region us-east-1`.

### Issue 4: KMS `AccessDeniedException` Dropping Traces After Enabling CMK Encryption
- **Symptom**: After running `put-encryption-config --type KMS`, new traces stop appearing in the Service Map.
- **Diagnosis**: KMS Key Policy does not allow X-Ray or the emitting IAM roles to generate data keys / decrypt with the CMK.
- **Diagnostic Command**:
  ```bash
  aws xray get-encryption-config --region us-east-1
  aws kms get-key-policy --key-id <KMS_KEY_ID> --policy-name default --region us-east-1
  ```
- **Root Cause**: Missing KMS Key Policy permissions for X-Ray encryption operations.
- **Fix**: Add KMS Key Policy statement granting `xray.amazonaws.com` (or account root delegation with IAM policy) `kms:GenerateDataKey*` and `kms:Decrypt*` with `kms:EncryptionContext:aws:xray:arn`, or temporarily revert to `--type NONE` while debugging.
- **Verification**: New requests immediately appear in `get-trace-summaries`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
- **Free Tier**: First **100,000 traces recorded/month FREE** and first **1,000,000 traces retrieved or scanned/month FREE**.
- **Standard Pricing**: **$5.00 per 1 million traces recorded** ($0.000005/trace) and **$0.50 per 1 million traces retrieved or scanned**.
- **X-Ray Insights (Optional Anomaly Detection)**: Additional **$1.00 per 1 million traces** analyzed when enabled on an X-Ray Group.
- **Cost Trap**: Overriding the default `5%` sampling rule with `FixedRate: 1.0` (`100%` tracing) on a busy production API receiving millions of `/health` probes or IoT telemetry posts will rapidly burn trace quotas! Always create a `Priority: 100` rule setting `FixedRate: 0` on `/health*` and `/ping*` endpoints.

### Dependency-Ordered Cleanup
```bash
# 1. Disable Active Tracing on API Gateway & Lambda
aws apigateway update-stage --rest-api-id "$API_ID" --stage-name "$STAGE_NAME" --patch-operations op=replace,path=/tracingEnabled,value=false --region us-east-1
aws lambda update-function-configuration --function-name "$LAMBDA_NAME" --tracing-config Mode=PassThrough --region us-east-1

# 2. Delete custom X-Ray Groups & Sampling Rules
aws xray delete-group --group-name "Prod-Critical-Faults" --region us-east-1
aws xray delete-sampling-rule --rule-name "SkipHealthChecks" --region us-east-1

# 3. Reset KMS Encryption Config (before scheduling KMS key deletion)
aws xray put-encryption-config --type "NONE" --region us-east-1

# 4. Detach policy if created solely for testing
aws iam detach-role-policy --role-name "$LAMBDA_ROLE_NAME" --policy-arn "arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess"
```

---

## 13. Competition Quick Notes

- **`WSC2024 Day 1 E1` (`0.50` marks) & `Day 2 E2` (`0.50` marks)**: The CIS rubric specifically verifies **API Gateway Active X-Ray Tracing** in **`us-east-1`** (`tracingEnabled: true` on the REST API Stage!). Run this 1-liner right after deploying your API Stage:
  ```bash
  aws apigateway update-stage --rest-api-id <API_ID> --stage-name prod --patch-operations op=replace,path=/tracingEnabled,value=true --region us-east-1
  ```
- **Pair with Lambda + API Gateway Tags**: In Day 1 (`A1`: `0.50` marks) and Day 2 (`A2`: `0.50` marks), remember to also tag your API Gateway Stage and Lambda function!
- **`IndiaSkills District M2 B27`**: When debugging intermittent broken user journeys, combine **CloudWatch Synthetics Canaries** (screenshots + HAR network capture) with **X-Ray Active Tracing** so failed journey alerts link directly to backend traces.
- **Common Mistakes**: Enabling X-Ray only on Lambda while leaving API Gateway Stage `tracingEnabled=false` (loses the `E1`/`E2` CIS mark!); forgetting `AWSXRayDaemonWriteAccess` on ECS Task Role; using `AWS_XRAY_CONTEXT_MISSING=RUNTIME_ERROR` in containers so app crashes if daemon restarts.

---

## 14. Official References

- [What Is AWS X-Ray?](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html)
- [Tracing Requests with API Gateway and AWS X-Ray](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-xray.html)
- [Using AWS X-Ray with AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html)
- [Running the X-Ray Daemon on Amazon ECS](https://docs.aws.amazon.com/xray/latest/devguide/xray-daemon-ecs.html)
- [AWS X-Ray Encryption at Rest (KMS)](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-encryption.html)
- [Related Handbook Guides: CloudWatch Agent](./cloudwatch-agent.md) | [CloudWatch Events & EventBridge](./cloudwatch-events-and-eventbridge.md)
