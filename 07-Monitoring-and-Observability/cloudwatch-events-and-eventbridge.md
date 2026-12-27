# Amazon CloudWatch Events and Amazon EventBridge

## 1. Introduction

**Amazon EventBridge** is AWS's serverless, fully managed event bus and scheduling platform for connecting AWS services, custom applications, and third-party SaaS providers using real-time event-driven rules and scalable time-based schedules.

### Evolution from Amazon CloudWatch Events to Amazon EventBridge
1. **Amazon CloudWatch Events (2016)**: Launched inside the CloudWatch suite to emit AWS service state-change events (e.g., EC2 stopped, CodePipeline failed) and trigger scheduled targets (`rate(...)` / `cron(...)`). Its API namespace is **`events`** (`aws events ...`).
2. **Amazon EventBridge (2019)**: AWS evolved and renamed CloudWatch Events into **Amazon EventBridge**, keeping backward compatibility on the **`default` Event Bus** and the `events` API while adding **Custom Event Buses**, **SaaS Partner Event Buses** (Datadog, Auth0, Zendesk, Shopify), **Schema Registry**, **Event Archive & Replay**, **API Destinations** (arbitrary HTTP webhooks with OAuth/API-Key auth), and **EventBridge Pipes**.
3. **Amazon EventBridge Scheduler (2022)**: Launched under the dedicated **`scheduler`** API namespace (`aws scheduler ...`), EventBridge Scheduler is a modern, massively scalable scheduling service supporting **millions of schedules**, **IANA timezones + Daylight Saving Time (`Asia/Kolkata`, `America/New_York`)**, **one-time `at(...)` schedules**, **flexible time windows** (jitter to avoid thundering-herd spikes), and **native per-schedule Dead-Letter Queues (DLQs) and retry policies**—superseding legacy CloudWatch Events `put-rule --schedule-expression` (which is capped at 300 rules per bus and lacks timezone support).

### Real-World & Competition Use Cases
- **WorldSkills 2024 TP53 Day 1 (`B1` — `0.50` marks)**: Triggering periodic extraction/batch jobs via **EventBridge Scheduler** (note: the automated CIS grader specifically checks for **EventBridge Scheduler** schedules, not only legacy EventBridge Rules!).
- **Reliable Nightly Cleanup / Batch Jobs (`IndiaSkills District M2 B13` & `State M1 S1-13`)**: Scheduling nightly AWS Lambda cleanup jobs with **idempotent incremental steps**, **flexible time windows** or bounded timeouts, **exponential-backoff retries**, **SQS DLQ**, and custom CloudWatch duration/error alarms so overruns never fail silently.
- **Security & Ops Event Reaction**: Routing AWS GuardDuty high-severity findings, EC2 Spot interruption warnings (2-minute notice), or CodePipeline state failures from the `default` Event Bus to [Amazon SNS](./sns-notifications.md) or remediation Lambda functions.
- **Microservice Event Choreography**: Decoupling producers (`OrderService`) and consumers (`Billing`, `Inventory`, `Analytics`) using a **Custom Event Bus** with JSON pattern matching and Event Archive/Replay for disaster recovery.

### Advantages & Disadvantages
- **Advantages**: Zero server management; near-real-time sub-second pattern matching; deep AWS native integration (200+ AWS event sources emit to `default` bus at zero cost); EventBridge Scheduler handles timezones, one-time schedules, and jitter out of the box; built-in retries (`up to 24 hours` / `185 attempts`) and SQS DLQs; Archive & Replay.
- **Disadvantages**: At-least-once delivery semantics (targets MUST be idempotent); EventBridge Rule limit of 300 rules per bus (use EventBridge Scheduler for high-scale timers); 256 KB maximum event payload size; no FIFO strict global ordering across bus invocations (use SQS FIFO or Kinesis when strict ordering is mandatory).

### When to Use vs. When NOT to Use
- **Use EventBridge Event Bus** for many-to-many content-based routing of discrete JSON events across AWS services, SaaS apps, and custom microservices.
- **Use EventBridge Scheduler** for ALL cron, rate, and one-time scheduled invocations (especially when timezones, DLQs, or >300 schedules are needed).
- **Do NOT use EventBridge** for high-throughput ordered streaming telemetry (`>1 MB/s` or strict shard ordering -> use Amazon Kinesis), simple buffered work-queue back-pressure (`S3 -> SQS -> Lambda` concurrency capping -> use Amazon SQS), or complex multi-step visual workflow state machines with long-running human approvals (use AWS Step Functions, triggered *by* EventBridge).

---

## 2. Architecture

Amazon EventBridge separates **Event Buses** (pattern-matching reactive routing via `events` API) from **EventBridge Scheduler** (time-driven durable scheduling via `scheduler` API), converging onto a unified target invocation, retry, and Dead-Letter Queue delivery engine.

```mermaid
flowchart LR
    subgraph Producers["Event & Schedule Producers"]
        AWSServices["AWS Services (EC2, GuardDuty, S3, CodePipeline)"] -->|"Automatic Zero-Cost Events"| DefaultBus
        CustomApp["Custom Microservices (aws events PutEvents)"] -->|"JSON Envelope"| CustomBus
        TimerEngine["EventBridge Scheduler (cron / rate / at + Timezone)"] -->|"Time Trigger"| SchedulerExec["Scheduler Execution Engine"]
    end

    subgraph EventBridge["Amazon EventBridge (us-east-1)"]
        DefaultBus["Default Event Bus"] --> PatternEngine["Rule & Pattern Matching Engine"]
        CustomBus["Custom Event Bus + Archive/Replay"] --> PatternEngine
        PatternEngine -->|"Input Transformer (Optional)"| TargetRouter["Target Dispatcher (24h Retry + Backoff)"]
        SchedulerExec -->|"Payload + Flexible Window"| TargetRouter
    end

    subgraph Targets["Targets & Resilience"]
        TargetRouter -->|"Invoke"| Lambda["AWS Lambda (Idempotent Handler)"]
        TargetRouter -->|"SubmitJob / RunTask"| BatchECS["AWS Batch / ECS Task"]
        TargetRouter -->|"Publish"| SNS["Amazon SNS / SQS / Step Functions"]
        TargetRouter -->|"Exhausted Retries / 4xx"| DLQ["Amazon SQS Dead-Letter Queue (DLQ)"]
    end
```

### Internal Mechanics
1. **Event Envelope Structure**: Every event entering an Event Bus carries standard top-level fields (`version`, `id`, `detail-type`, `source`, `account`, `time`, `region`, `resources`, and `detail` JSON object).
2. **Pattern Matching Rules**: Rules evaluate JSON patterns in parallel with `O(1)`-like indexed matching. Patterns support exact matching, `prefix`, `suffix`, `equals-ignore-case`, `anything-but`, `numeric` ranges (`> 100`, `<= 500`), `exists`, and CIDR `cidr` matching. Every value to match in a pattern MUST be wrapped in a **JSON array** (e.g., `"state": ["stopped", "terminated"]`).
3. **Input Transformation**: Before invoking a target, a rule can extract fields (`$.detail.instance-id`) via JSONPath and reformat a concise payload (`InputTemplate`), preventing targets from parsing bulky raw AWS envelopes.
4. **Retries & Dead-Letter Queues**: By default, if a target fails transiently (`5xx`, throttling), EventBridge retries exponentially for up to **`24 hours` (`86400s`)** and up to **`185` attempts** (configurable via `RetryPolicy`). Once exhausted—or if permissions fail (`AccessDenied`)—the failed invocation metadata and original event are sent to an **SQS Dead-Letter Queue** (`DeadLetterConfig`).

---

## 3. Prerequisites

1. **AWS Region**: **`us-east-1` (`N. Virginia`)** (Event Buses, Rules, Schedules, and DLQs are regional resources and must reside in the same region as local targets unless cross-region bus routing is configured).
2. **IAM Roles & Trust Policies (CRITICAL Distinction)**:
   - **EventBridge Scheduler (`scheduler.amazonaws.com`)**: Requires an explicit **Execution Role** passed via `--target RoleArn` (e.g., `game-scheduler-role` in WSC2024 Day 1). Its Trust Policy MUST allow **`scheduler.amazonaws.com`** (with `aws:SourceAccount` condition) and its Permissions Policy must allow target invocation (`lambda:InvokeFunction`, `batch:SubmitJob`, `ecs:RunTask`) AND `sqs:SendMessage` to the DLQ!
   - **EventBridge Rules (`events.amazonaws.com`)**:
     - For **Lambda, SNS, SQS**: Usually authorized via **Resource-Based Policy** on the target (`aws lambda add-permission --principal events.amazonaws.com`).
     - For **ECS, AWS Batch, Step Functions, API Destinations**: Requires an IAM **Role ARN** attached to the target trusting **`events.amazonaws.com`** (e.g., `game-cloudwatch-event-role`).
3. **Dependent Resources**: Target AWS Lambda function (idempotent), SQS queue for DLQ, and optionally Custom KMS Key in `us-east-1`.
4. **Local CLI Tools**: **AWS CLI v2** (`aws scheduler` requires AWS CLI v2.9+ — verify with `aws --version`).

---

## 4. AWS Console: Complete Implementation

### Task A: Create an EventBridge Scheduler Schedule (`WSC2024 Day 1 B1` / `District M2 B13`)
1. Sign in to the AWS Console in **`us-east-1`**, search **`EventBridge`**, and open **Amazon EventBridge**.
2. In the left navigation pane under **Scheduler**, click **Schedules** -> **Create schedule**.
3. **Specify schedule detail**:
   - **Schedule name**: `nightly-idempotent-cleanup` (or `unicorntech-batch-scheduler` for WSC2024 Day 1).
   - **Schedule group**: `default` (or create a custom group for logical grouping and tagging).
   - **Occurrence**: Select **Recurring schedule**.
   - **Schedule type**: Select **Cron-based schedule** (e.g., `0 2 * * ? *` for 02:00 AM daily) or **Rate-based schedule** (e.g., `rate(5 minutes)`).
   - **Timezone**: Select your operational timezone (e.g., `(UTC+05:30) Asia/Kolkata` or `(UTC+00:00) UTC`). *Why*: Eliminates manual Daylight Saving or UTC offset drift!
   - **Flexible time window**: Select **Off** (for exact start) or **`15 minutes`** (for nightly cleanup batches to smooth midnight API/DB thundering herds).
4. Click **Next**.
5. **Select target**:
   - **Target API**: Choose **Templated targets** -> **AWS Lambda** (`Invoke`) (or **AWS Batch** `SubmitJob`).
   - **Lambda function**: Select your idempotent cleanup function (e.g., `prod-nightly-cleanup-fn`).
   - **Payload**: Pass chunking/cursor parameters JSON (e.g., `{"batchSize": 500, "mode": "incremental"}`).
6. Click **Next**.
7. **Configure Settings**:
   - **Schedule state**: **Enabled**.
   - **Action after schedule completion**: `NONE` (for recurring; `DELETE` for one-time `at()` schedules).
   - **Retry policy**: Enable retries -> **Maximum age of event**: `1 hour` (`3600s`), **Maximum retry attempts**: `3` (prevents stale cleanup runs piling up past dawn!).
   - **Dead-letter queue (DLQ)**: Select **Amazon SQS** -> choose `scheduler-cleanup-dlq`. *Why*: Guarantees zero silent failures per `B13` / `S1-13`.
   - **Encryption**: Optional KMS CMK (`Customize encryption settings`).
   - **Permissions**: Choose **Create new role for this schedule** (or **Use existing role** -> select `game-scheduler-role` which trusts `scheduler.amazonaws.com`).
8. Click **Next** -> review -> **Create schedule**.

### Task B: Create a Pattern-Matching EventBridge Rule on the Default Bus
1. In **Amazon EventBridge** -> left menu **Buses** -> **Rules** -> **Create rule**.
2. **Define rule detail**:
   - **Name**: `alert-ec2-unexpected-stop`
   - **Event bus**: `default`
   - **Rule type**: **Rule with an event pattern** -> **Next**.
3. **Build event pattern**:
   - **Event source**: `AWS events or EventBridge partner events`.
   - **Creation method**: **Use pattern form** (or **Custom pattern (JSON editor)**).
   - **AWS service**: `EC2` -> **Event type**: `EC2 Instance State-change Notification` -> **Specific state(s)**: `stopped`, `terminated`.
   - Confirm generated JSON wraps values in arrays:
     ```json
     {
       "source": ["aws.ec2"],
       "detail-type": ["EC2 Instance State-change Notification"],
       "detail": {
         "state": ["stopped", "terminated"]
       }
     }
     ```
   - Click **Test pattern** (paste sample event) to verify match -> **Next**.
4. **Select target(s)**:
   - **Target type**: `AWS service` -> **SNS topic** -> select `ops-critical-alerts`.
   - Expand **Additional settings**: Configure **Input transformer** (map `$.detail.instance-id` and `$.detail.state` into a human-readable message) + **Retry policy** + **Dead-letter queue** (`events-rule-dlq`) -> **Next**.
5. **Configure tags**: Add `env=production`, `owner=<competitor-id>` -> **Next** -> **Create rule**.

---

## 5. AWS CLI: Complete Implementation

Set your environment variables:
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export LAMBDA_ARN="arn:aws:lambda:us-east-1:${ACCOUNT_ID}:function:prod-nightly-cleanup-fn"
export SNS_ARN="arn:aws:sns:us-east-1:${ACCOUNT_ID}:ops-critical-alerts"
```

### 1. Create SQS Dead-Letter Queue (DLQ) & Capture ARN
```bash
DLQ_URL=$(aws sqs create-queue --queue-name eventbridge-cleanup-dlq --region "$AWS_REGION" --query 'QueueUrl' --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url "$DLQ_URL" --attribute-names QueueArn --region "$AWS_REGION" --query 'Attributes.QueueArn' --output text)
echo "DLQ_ARN=$DLQ_ARN"
```
- **Expected output**: `DLQ_ARN=arn:aws:sqs:us-east-1:<ACCOUNT_ID>:eventbridge-cleanup-dlq`. Capture `<DLQ_ARN>`.

### 2. Create EventBridge Scheduler IAM Execution Role (`scheduler.amazonaws.com`)
*(In WSC2024 Day 1, inspect preconfigured `game-scheduler-role` before creating a new role.)*
```bash
cat > scheduler-trust.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "scheduler.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" }
      }
    }
  ]
}
EOF

cat > scheduler-perm.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "${LAMBDA_ARN}"
    },
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "${DLQ_ARN}"
    }
  ]
}
EOF

SCHEDULER_ROLE_ARN=$(aws iam create-role \
  --role-name EventBridgeSchedulerLambdaRole \
  --assume-role-policy-document file://scheduler-trust.json \
  --query 'Role.Arn' --output text)

aws iam put-role-policy \
  --role-name EventBridgeSchedulerLambdaRole \
  --policy-name InvokeLambdaAndSendDLQ \
  --policy-document file://scheduler-perm.json
```
- **Why**: Notice the trust principal is strictly **`scheduler.amazonaws.com`** (with `aws:SourceAccount` anti-confused-deputy guard) and explicitly allows `sqs:SendMessage` to `<DLQ_ARN>` so failed invocations can land in the DLQ.

### 3. Create EventBridge Scheduler Schedule (`WSC2024 Day 1 B1` / `District M2 B13`)
```bash
sleep 10
aws scheduler create-schedule \
  --name "nightly-idempotent-cleanup" \
  --description "Nightly bounded cleanup batch with retries and DLQ" \
  --schedule-expression "cron(0 2 * * ? *)" \
  --schedule-expression-timezone "Asia/Kolkata" \
  --flexible-time-window '{"Mode":"FLEXIBLE","MaximumWindowInMinutes":15}' \
  --state "ENABLED" \
  --target "{
    \"Arn\": \"${LAMBDA_ARN}\",
    \"RoleArn\": \"${SCHEDULER_ROLE_ARN}\",
    \"Input\": \"{\\\"batchSize\\\":500,\\\"mode\\\":\\\"incremental\\\"}\",
    \"RetryPolicy\": {\"MaximumEventAgeInSeconds\": 3600, \"MaximumRetryAttempts\": 3},
    \"DeadLetterConfig\": {\"Arn\": \"${DLQ_ARN}\"}
  }" \
  --region "$AWS_REGION"
```
- **Key parameters**:
  - `--schedule-expression`: Uses 6-field EventBridge cron syntax (`min hour dom month dow year`) — **never put `*` in both `dom` and `dow`; use `?` in one of them**. (For WSC2024 Day 1 2-minute intervals, use `"rate(2 minutes)"` and `--flexible-time-window '{"Mode":"OFF"}'`).
  - `--flexible-time-window`: Spreads load up to 15 minutes after 02:00 AM IST to protect downstream databases.
  - `--target`: Binds Lambda ARN, `scheduler.amazonaws.com` role, JSON payload, bounded retries (`3` attempts / `1h`), and SQS DLQ.
- **Expected output**: `{"ScheduleArn": "arn:aws:scheduler:us-east-1:<ACCOUNT_ID>:schedule/default/nightly-idempotent-cleanup"}`.

### 4. Create Custom Event Bus, Pattern-Matching Rule, Test Pattern, and Publish Events
```bash
# 1. Create Custom Event Bus
BUS_ARN=$(aws events create-event-bus \
  --name "app-orders-bus" \
  --tags Key=env,Value=production \
  --region "$AWS_REGION" \
  --query 'EventBusArn' --output text)

# 2. Validate Event Pattern locally before creating rule
cat > order-pattern.json << 'EOF'
{
  "source": ["com.unicorntech.orders"],
  "detail-type": ["OrderStatusChanged"],
  "detail": {
    "status": ["FAILED", "ANOMALY"],
    "amount": [{"numeric": [">=", 100]}]
  }
}
EOF

aws events test-event-pattern \
  --event-pattern file://order-pattern.json \
  --event '{"source":"com.unicorntech.orders","detail-type":"OrderStatusChanged","detail":{"status":"ANOMALY","amount":250}}' \
  --region "$AWS_REGION"
# Expected output: {"Result": true}

# 3. Create Rule on Custom Event Bus
RULE_ARN=$(aws events put-rule \
  --name "high-value-order-anomaly" \
  --event-bus-name "app-orders-bus" \
  --event-pattern file://order-pattern.json \
  --state "ENABLED" \
  --tags Key=env,Value=production \
  --region "$AWS_REGION" \
  --query 'RuleArn' --output text)

# 4. Grant EventBridge permission to invoke Lambda & attach Target + DLQ
aws lambda add-permission \
  --function-name "prod-nightly-cleanup-fn" \
  --statement-id "AllowEventBridgeOrderRule" \
  --action "lambda:InvokeFunction" \
  --principal "events.amazonaws.com" \
  --source-arn "$RULE_ARN" \
  --region "$AWS_REGION"

aws events put-targets \
  --rule "high-value-order-anomaly" \
  --event-bus-name "app-orders-bus" \
  --targets "[{
    \"Id\": \"OrderAnomalyLambdaTarget\",
    \"Arn\": \"${LAMBDA_ARN}\",
    \"RetryPolicy\": {\"MaximumEventAgeInSeconds\": 3600, \"MaximumRetryAttempts\": 3},
    \"DeadLetterConfig\": {\"Arn\": \"${DLQ_ARN}\"}
  }]" \
  --region "$AWS_REGION"

# 5. Emit a test event onto the Custom Event Bus
aws events put-events \
  --entries "[{
    \"EventBusName\": \"app-orders-bus\",
    \"Source\": \"com.unicorntech.orders\",
    \"DetailType\": \"OrderStatusChanged\",
    \"Detail\": \"{\\\"orderId\\\":\\\"ORD-991\\\",\\\"status\\\":\\\"ANOMALY\\\",\\\"amount\\\":250}\"
  }]" \
  --region "$AWS_REGION"
```
- **Expected output (`put-events`)**: `{"FailedEntryCount": 0, "Entries": [{"EventId": "..."}]}`.

### 5. Disable / Enable / Update / Cleanup
```bash
# Pause an EventBridge Rule cleanly
aws events disable-rule --name "high-value-order-anomaly" --event-bus-name "app-orders-bus" --region "$AWS_REGION"
aws events enable-rule  --name "high-value-order-anomaly" --event-bus-name "app-orders-bus" --region "$AWS_REGION"

# Note: update-schedule requires passing full schedule attributes (read current JSON first via get-schedule)
aws scheduler delete-schedule --name "nightly-idempotent-cleanup" --region "$AWS_REGION"
aws events remove-targets --rule "high-value-order-anomaly" --event-bus-name "app-orders-bus" --ids "OrderAnomalyLambdaTarget" --region "$AWS_REGION"
aws events delete-rule --name "high-value-order-anomaly" --event-bus-name "app-orders-bus" --region "$AWS_REGION"
aws events delete-event-bus --name "app-orders-bus" --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$DLQ_URL" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

EventBridge Event Buses, Rules, and EventBridge Scheduler are **100% serverless AWS-managed control/data planes**—there are no EC2 instances or containers to boot or reboot.

| State / Operation | EventBridge Rule (`aws events`) | EventBridge Scheduler (`aws scheduler`) |
|---|---|---|
| **Create / Enable** | `put-rule --state ENABLED` activates immediate pattern matching | `create-schedule --state ENABLED` starts timer evaluation |
| **Pause / Disable** | `disable-rule` stops matching new events without deleting targets | `update-schedule --state DISABLED` pauses future triggers (NOTE: requires passing ALL mandatory schedule fields!) |
| **Resume** | `enable-rule` resumes matching new events (missed events during pause are NOT auto-backfilled unless using **Event Archive Replay**) | `update-schedule --state ENABLED` resumes next future cron/rate tick |
| **One-Time Auto-Cleanup** | Not natively supported | `--action-after-completion DELETE` auto-deletes `at(...)` one-time schedules after firing |
| **Delete** | Must run `remove-targets` BEFORE `delete-rule`; must delete all rules BEFORE `delete-event-bus` | `delete-schedule` deletes immediately in one call |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Sched["EventBridge Scheduler (rate / cron + Asia/Kolkata)"] -->|"Exec Role (scheduler.amazonaws.com)"| Lambda["Idempotent Cleanup Lambda (Chunked + Time-Bounded)"]
    Lambda -->|"Emit Duration & Error Metrics"| CW["CloudWatch Metrics + Alarm"]
    Sched -.->|"Failed Execution"| DLQ1["SQS Cleanup DLQ"]

    GD["AWS GuardDuty / EC2 Events"] -->|"Default Bus"| Rule["EventBridge Rule (Severity >= 7)"]
    Rule -->|"Input Transformer"| SNS["SNS Ops Alerts -> Chatbot / Email"]

    CustomBus["Custom Event Bus + Archive (30d Retention)"] -->|"Replay / Route"| SFN["AWS Step Functions / SQS"]
```

### Integration 1: EventBridge Scheduler -> AWS Lambda / AWS Batch (`WSC2024 Day 1 B1` & `District M2 B13`)
- **Purpose**: Execute periodic processing (`DataExtractionAPP` / `AWS Batch`) or nightly database/S3 cleanup reliably without overrunning Lambda's 15-minute ceiling.
- **Best-Practice Design (`State M1 S1-13`)**: Make Lambda **idempotent** (safe to re-run on retry via conditional writes or checkpoints), process **bounded incremental chunks** per invocation (pass `batchSize` cursor or store state in DynamoDB/SSM), emit custom CloudWatch metrics (`ItemsCleaned`, `BatchDurationMs`), and attach both a CloudWatch Alarm on `Errors > 0` / `Duration > 80%` and an SQS DLQ.
- **Testing**: Temporarily change expression to `rate(2 minutes)` or invoke target Lambda directly with the exact Scheduler JSON input and verify CloudWatch Logs + zero DLQ messages.

### Integration 2: EventBridge Default Bus (GuardDuty / CodePipeline) -> Amazon SNS
- **Purpose**: Turn security findings (`GuardDuty Finding` with `"severity": [{"numeric": [">=", 7]}]`) or CI/CD failures (`CodePipeline Pipeline Execution State Change` with `"state": ["FAILED"]`) into instant team chat/email notifications.
- **IAM & Policy**: Attach a Resource Policy on the SNS Topic allowing `events.amazonaws.com` to call `sns:Publish` scoped by `aws:SourceArn` of the EventBridge rule.
- **Security**: Use `InputTransformer` so only concise, non-sensitive summary fields go to chat channels.

### Integration 3: Custom Event Bus + Archive & Replay -> SQS / Step Functions
- **Purpose**: Audit domain events and recover from downstream consumer bugs by replaying historical events (`aws events start-replay`) from a 7–30 day Event Archive back onto a rule/target.
- **Testing**: Run `aws events put-events`, verify `aws events describe-archive` shows `EventCount` incrementing, and validate SQS consumer processes `replay-name` safely using idempotency keys.

---

## 8. Security and Encryption

- **Encryption at Rest**:
  - **Custom Event Buses**: Support Customer-Managed KMS Keys (`aws events create-event-bus --kms-key-identifier <KMS_ARN>`) to encrypt event payloads buffered inside the bus and Event Archives!
  - **EventBridge Scheduler**: Supports `--kms-key-arn` to encrypt schedule definitions and target input payloads at rest.
  - **SQS DLQs**: Enable SSE-SQS or SSE-KMS on all DLQs attached to rules/schedules.
- **Encryption in Transit**: All API communication (`PutEvents`, target HTTP webhook API Destinations, SDK calls) strictly uses **TLS 1.2+ (HTTPS)**.
- **IAM & Confused-Deputy Protection**:
  - Always include `"StringEquals": {"aws:SourceAccount": "<ACCOUNT_ID>"}` and/or `"ArnLike": {"aws:SourceArn": "arn:aws:scheduler:us-east-1:<ACCOUNT_ID>:schedule/..."}` in trust policies (`scheduler.amazonaws.com` / `events.amazonaws.com`) and target resource policies (Lambda, SNS, SQS).
  - Never grant `"Resource": "*"` on EventBridge Custom Bus resource policies (`events:PutEvents`)—scope strictly to `"aws:PrincipalOrgID"` or explicit account ARNs.
- **Secret Hygiene**: NEVER hardcode DB passwords, API tokens, or secrets inside EventBridge Scheduler `Input` JSON or `PutEvents` payloads! Pass references (e.g., Secrets Manager ARN or SSM Parameter name) and fetch secrets inside Lambda/ECS at runtime.

### Security Checklist
- **[Mandatory]** Attach `aws:SourceAccount` / `aws:SourceArn` conditions on IAM trust policies and Lambda/SNS/SQS resource policies allowing `scheduler.amazonaws.com` or `events.amazonaws.com`.
- **[Mandatory]** Attach an SQS Dead-Letter Queue (`DeadLetterConfig`) to every critical production Rule and Schedule so failed deliveries are captured safely.
- **[Recommended]** Encrypt Custom Event Buses, EventBridge Schedules, and DLQs with Customer-Managed KMS Keys (`CMK`) where sensitive business payloads are processed.
- **[Recommended]** Never embed credentials or PHI/PII inside schedule `Input` JSON or unencrypted SNS notifications.
- **[Optional]** Enable EventBridge **Archive** (e.g., 14–30 days) on Custom Event Buses for compliance auditing and replay recovery.
- **[Competition-Specific]** In `WSC2024 Day 1`, use the pre-provisioned `game-scheduler-role` / `game-cloudwatch-event-role` and ensure **EventBridge Scheduler** (`scheduler`) is created in **`us-east-1`** to score `B1` (`0.50` marks).

---

## 9. Monitoring

- **Key CloudWatch Metrics**:
  - **`AWS/Events` (Event Buses & Rules)**:
    - `MatchedEvents`: Confirms incoming events actually matched your JSON pattern.
    - `Invocations` vs `FailedInvocations`: Any `FailedInvocations > 0` indicates target failure or IAM permissions error.
    - `DeadLetterInvocations`: Events routed to SQS DLQ (or failed DLQ deliveries!).
    - `ThrottledRules`: Rule invocation quota exceeded.
  - **`AWS/Scheduler` (EventBridge Scheduler)**:
    - `InvocationAttemptCount`: Total scheduled trigger attempts.
    - `TargetErrorCount`: Target returned error (`4xx`/`5xx`) or IAM failure.
    - `SentToDeadLetterCount` & `SentToDeadLetterFailedCount`: Alerts immediately if even the DLQ rejected the message (e.g., KMS permission missing on DLQ!).
    - `InvocationDroppedCount`: Maximum retry age expired before successful delivery.
- **CloudWatch Alarms**: Create alarms on `FailedInvocations > 0`, `TargetErrorCount > 0`, and `ApproximateNumberOfMessagesVisible > 0` on the SQS DLQ.
- **CloudTrail Auditing**: Control-plane mutations (`CreateSchedule`, `UpdateSchedule`, `PutRule`, `PutTargets`, `DeleteRule`, `CreateEventBus`) are captured in CloudTrail automatically.

---

## 10. Verification

1. **Verify Scheduler Exists & Is Enabled**:
   ```bash
   aws scheduler get-schedule --name "nightly-idempotent-cleanup" --region us-east-1 \
     --query '{State:State,Expr:ScheduleExpression,TZ:ScheduleExpressionTimezone,DLQ:Target.DeadLetterConfig.Arn}'
   ```
   - **Pass Indicator**: `State` = `"ENABLED"`, `DLQ` populated, valid `Expr` and `TZ`.
2. **Verify EventBridge Rule Pattern & Targets**:
   ```bash
   aws events describe-rule --name "high-value-order-anomaly" --event-bus-name "app-orders-bus" --region us-east-1
   aws events list-targets-by-rule --rule "high-value-order-anomaly" --event-bus-name "app-orders-bus" --region us-east-1
   ```
   - **Pass Indicator**: `State: "ENABLED"` and `Targets` shows Lambda ARN + `DeadLetterConfig`.
3. **End-to-End Functional Test**:
   - Publish test event with `aws events put-events` (expect `"FailedEntryCount": 0`), then verify:
     1. Target Lambda CloudWatch Log Group received the exact JSON payload (`aws logs tail`).
     2. CloudWatch `AWS/Events` `FailedInvocations` == `0`.
     3. SQS DLQ `ApproximateNumberOfMessagesVisible` == `0`.

---

## 11. Troubleshooting

### Issue 1: EventBridge Scheduler Never Invokes Lambda (`TargetErrorCount` / `SentToDeadLetterCount` Spikes)
- **Symptom**: Schedule exists and is `ENABLED`, `InvocationAttemptCount` increments at the cron time, **but** Lambda shows zero invocations in its CloudWatch Logs.
- **Diagnosis**: IAM Role attached to the Schedule either trusts `events.amazonaws.com` (legacy Rule principal) instead of **`scheduler.amazonaws.com`**, OR lacks `lambda:InvokeFunction` permission.
- **Diagnostic Commands**:
  ```bash
  aws scheduler get-schedule --name "nightly-idempotent-cleanup" --query 'Target.RoleArn' --region us-east-1
  aws iam get-role --role-name EventBridgeSchedulerLambdaRole --query 'Role.AssumeRolePolicyDocument'
  aws sqs receive-message --queue-url "$DLQ_URL" --message-attribute-names All --region us-east-1
  ```
- **Root Cause**: Wrong trust principal (`events.amazonaws.com` instead of `scheduler.amazonaws.com`) or missing `lambda:InvokeFunction` / `kms:Decrypt` if target/input encrypted.
- **Fix**: Update Role Trust Policy to `scheduler.amazonaws.com` and verify inline/managed policies grant `lambda:InvokeFunction` on the exact function ARN.
- **Verification**: Check `AWS/Scheduler` `TargetErrorCount` drops to `0` and Lambda logs new invocation.

### Issue 2: Nightly Cleanup Lambda Overruns & Fails Silently (`District M2 B13` / `State M1 S1-13`)
- **Symptom**: Nightly cleanup works on small test data, then starts timing out at 15 minutes in production with duplicate side effects or lost cleanup batches.
- **Diagnosis**: Single monolithic Lambda execution exceeds the hard 15-minute Lambda timeout; EventBridge retries invoke the non-idempotent function repeatedly, causing chaos with zero alerting.
- **Diagnostic Commands**:
  ```bash
  aws logs filter-log-events --log-group-name "/aws/lambda/prod-nightly-cleanup-fn" --filter-pattern "Task timed out" --region us-east-1
  aws cloudwatch get-metric-statistics --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=prod-nightly-cleanup-fn --start-time "$(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" --period 3600 --statistics Sum --region us-east-1
  ```
- **Root Cause**: Unbounded work inside one Lambda invocation, missing idempotency, missing DLQ, and missing error/duration alarms.
- **Fix**: Refactor Lambda to process **bounded incremental chunks** (or dispatch to Step Functions / AWS Batch), make every delete/update **idempotent**, set `RetryPolicy` + SQS DLQ, and attach CloudWatch Alarms on `Errors > 0` and `Duration`.
- **Verification**: Trigger scheduled run on a multi-chunk test dataset; confirm bounded execution time, custom progress metrics emitted, and clean CloudWatch Alarm `OK` state.

### Issue 3: `ValidationException` When Creating a Cron Schedule
- **Symptom**: `aws scheduler create-schedule` or `put-rule` fails with `Parameter ScheduleExpression is not valid`.
- **Diagnosis**: Standard Unix 5-field cron (`0 2 * * *`) fails because AWS EventBridge/Scheduler requires **6 fields** (`Minutes Hours Day-of-month Month Day-of-week Year`) AND **forbids `*` in BOTH Day-of-month and Day-of-week simultaneously**!
- **Diagnostic Command**: Check expression syntax against AWS 6-field rules.
- **Root Cause**: Used 5-field Unix cron or `cron(0 2 * * * *)` instead of `?`.
- **Fix**: Replace one wildcard with `?`, e.g., `cron(0 2 * * ? *)` (daily 02:00) or `cron(0 2 ? * MON-FRI *)` (weekdays 02:00).
- **Verification**: Re-run `create-schedule` -> returns `ScheduleArn` without `ValidationException`.

### Issue 4: EventBridge Rule Created, But `MatchedEvents` Remains Zero
- **Symptom**: `put-events` returns `FailedEntryCount: 0`, yet the target never fires and `MatchedEvents` is `0`.
- **Diagnosis**: Rule was placed on the `default` bus while events were published to a custom bus (or vice versa), OR an Event Pattern attribute wasn't wrapped in a JSON array (`"status": "FAILED"` instead of `"status": ["FAILED"]`).
- **Diagnostic Command**:
  ```bash
  aws events test-event-pattern --event-pattern file://order-pattern.json --event file://sample-event.json --region us-east-1
  ```
- **Root Cause**: Bus mismatch or invalid pattern value syntax.
- **Fix**: Ensure `--event-bus-name` matches on `put-rule`, `put-targets`, and `put-events`, and wrap all matchable values in JSON arrays `["..."]`.
- **Verification**: `test-event-pattern` returns `{"Result": true}` and live `put-events` increments `MatchedEvents`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
- **Default Bus AWS Events & Scheduled Rules**: **$0.00** (AWS-emitted events and EventBridge scheduled rules are free; you only pay for invoked targets!).
- **Custom & Partner Events (`PutEvents`)**: **$1.00 per million custom events** published (billed in 64 KB chunks).
- **EventBridge Scheduler**: **14 million free invocations/month** under AWS Free Tier, then **$1.00 per million invocations**.
- **Event Archive & Replay**: $0.10/GB ingested + $0.02/GB-month stored + $0.10/GB replayed.
- **Cost Trap**: Infinite recursion loops (`Lambda` emits event -> `EventBridge Rule` triggers the same `Lambda` -> emits event -> `$1,000+` bill in hours!), OR 1-minute Scheduler rules left running across abandoned dev accounts invoking ECS/Lambda continuously. Always inspect source filtering (`anything-but`) to avoid self-triggering loops!

### Dependency-Ordered Cleanup
```bash
# 1. Delete EventBridge Scheduler schedules
aws scheduler delete-schedule --name "nightly-idempotent-cleanup" --region us-east-1

# 2. Remove Targets -> Delete Rules -> Delete Custom Bus
aws events remove-targets --rule "high-value-order-anomaly" --event-bus-name "app-orders-bus" --ids "OrderAnomalyLambdaTarget" --region us-east-1
aws events delete-rule --name "high-value-order-anomaly" --event-bus-name "app-orders-bus" --region us-east-1
aws events delete-event-bus --name "app-orders-bus" --region us-east-1

# 3. Delete SQS DLQ & IAM Role
aws sqs delete-queue --queue-url "$DLQ_URL" --region us-east-1
aws iam delete-role-policy --role-name EventBridgeSchedulerLambdaRole --policy-name InvokeLambdaAndSendDLQ
aws iam delete-role --role-name EventBridgeSchedulerLambdaRole
```

---

## 13. Competition Quick Notes

- **`WSC2024 Day 1 B1` (`0.50` marks)**: The CIS marking script explicitly checks for **EventBridge Scheduler** (`aws scheduler list-schedules`) in **`us-east-1`**, NOT just legacy `aws events put-rule`! Use the pre-provisioned `game-scheduler-role` (trusting `scheduler.amazonaws.com`) to trigger your Stage 3 extraction or AWS Batch job cleanly.
- **`IndiaSkills District M2 B13` & `State M1 S1-13`**: Remember all four pillars of reliable scheduled Lambdas: **(1) EventBridge Schedule**, **(2) Idempotent incremental chunks** (bounded duration), **(3) Retries with exponential backoff + SQS DLQ**, and **(4) Custom CloudWatch metrics & alarms**.
- **6-Field Cron Gotcha**: Always check `cron(min hour dom month dow year)` uses `?` in either `dom` or `dow`.
- **Verification One-Liner**:
  ```bash
  aws scheduler list-schedules --region us-east-1 --output table && aws events list-rules --region us-east-1 --output table
  ```

---

## 14. Official References

- [What Is Amazon EventBridge?](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [What Is Amazon EventBridge Scheduler?](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [Amazon EventBridge Event Patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html)
- [Event Retry Policy and Using Dead-Letter Queues](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html)
- [AWS CLI v2 Reference — `scheduler` & `events`](https://docs.aws.amazon.com/cli/latest/reference/scheduler/index.html)
- [Related Handbook Guides: SNS Notifications](./sns-notifications.md) | [CloudWatch Agent](./cloudwatch-agent.md)
