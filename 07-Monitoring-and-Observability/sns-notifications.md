# Amazon SNS Notifications (Incident Alerting & Fan-Out)

## 1. Introduction

**Amazon Simple Notification Service (SNS)** is a fully managed, serverless publisher/subscriber (`pub/sub`) messaging service for decoupling event producers from diverse notification endpoints and downstream automation consumers. Within **Monitoring & Observability (Category G)**, Amazon SNS acts as the central **incident alert routing backbone**—connecting [CloudWatch Alarms](./cloudwatch-alarms.md), [EventBridge Rules](./cloudwatch-events-and-eventbridge.md), AWS GuardDuty, and Auto Scaling events to human responders (**Email**, **SMS**, **AWS Chatbot -> Slack / Microsoft Teams**, **PagerDuty HTTPS webhooks**) and automated remediation pipelines (**AWS Lambda**, **Amazon SQS**).

### Standard SNS vs. FIFO SNS Topics (Crucial Observability Rule)
| Feature | Standard SNS Topic | FIFO SNS Topic (`.fifo`) |
|---|---|---|
| **Supported Subscribers** | Email, Email-JSON, SMS, HTTP/HTTPS, AWS Chatbot, Lambda, SQS (Standard), Firehose | **SQS FIFO Queues ONLY** (no Email, SMS, HTTP, Lambda, or Chatbot!) |
| **CloudWatch Alarms Compatible?** | **YES (Mandatory!)** | **NO — CloudWatch Alarms reject FIFO SNS topics!** |
| **Ordering & Throughput** | Best-effort ordering; near-unlimited TPS | Strict FIFO ordering & 5-min deduplication window |
| **Primary Use Case** | Incident alerting, CloudWatch Alarms, multi-protocol fan-out | Financial/transactional ordered messaging into SQS FIFO |

### Real-World & Competition Use Cases
- **Actionable, Low-Noise Operational Alerting (`IndiaSkills District M2 B06` & `State M1 S1-06`)**: Routing **ALB `5XX` rate/count CloudWatch Alarms** to SNS -> **Email + AWS Chatbot (Slack/Microsoft Teams)** while **deduplicating noisy alerts** and **embedding direct Runbook URLs and CloudWatch Dashboard URLs** inside every alarm notification so on-call engineers immediately know *what broke*, *where the graph is*, and *how to mitigate*.
- **Security Incident Escalation**: Forwarding high-severity GuardDuty or CloudTrail integrity alarms from EventBridge to an encrypted SNS Topic fanning out simultaneously to SecOps email, Slack, and an automated Lambda quarantine function.
- **Fan-Out Event Processing**: Publishing one S3/EventBridge notification to SNS, which uses **Subscription Filter Policies** to route `Severity=Critical` alerts to PagerDuty/SMS and `Severity=Info` events to an SQS audit queue.

### Advantages & Disadvantages
- **Advantages**: Zero infrastructure to scale; multi-protocol fan-out (one publish -> Email + Chat + HTTPS + SQS + Lambda); native integration with CloudWatch Alarms and EventBridge; built-in exponential retry policies and per-subscription SQS DLQs; message filtering avoids writing routing Lambda code; supports KMS encryption at rest.
- **Disadvantages**: Email subscriptions require manual recipient confirmation (`PendingConfirmation` drops alerts silently until confirmed!); SMS delivery costs vary heavily by country and require carrier/sandbox setup; raw CloudWatch Alarm JSON emails look verbose unless paired with **AWS Chatbot** or formatted cleanly inside `AlarmDescription`; FIFO topics cannot deliver to humans or Lambda.

### When to Use vs. When NOT to Use
- **Use Amazon SNS** for one-to-many alert fan-out from CloudWatch Alarms, EventBridge security findings, or pub/sub microservice broadcasts.
- **Do NOT use Amazon SNS alone** when consumers need durable pull-based buffering, rate-limiting, or concurrency throttling (`S3 -> SQS -> Lambda` per `B04`/`S1-04` -> put **SQS** downstream of SNS or instead of SNS), or for long-term human email marketing campaigns (use Amazon SES).

---

## 2. Architecture

Amazon SNS receives state-transition payloads from CloudWatch Alarms and EventBridge Rules, evaluates topic access policies and per-subscription filter attributes, encrypts messages at rest via AWS KMS, and dispatches parallel deliveries across configured protocols with automatic retries and DLQ capture.

```mermaid
flowchart LR
    subgraph Detection["Detection & Deduplication Layer"]
        ALB["Application Load Balancer (5XX / Latency)"] -->|"Metric Stream"| CWAlarm["CloudWatch Metric / Composite Alarm (State-Change Only)"]
        EB["EventBridge Rule (GuardDuty / Pipeline Failed)"] -->|"Input Transformer"| SNSTopic
        CWAlarm -->|"OK -> ALARM (Includes Runbook & Dashboard URLs)"| SNSTopic
    end

    subgraph SNS["Amazon SNS Standard Topic (KMS CMK Encrypted)"]
        SNSTopic["SNS Topic + Access Policy + Delivery Retry Policy"] -->|"FilterPolicy: Severity=Critical"| SubChat["AWS Chatbot -> Slack / MS Teams"]
        SNSTopic -->|"FilterPolicy: All"| SubEmail["Ops On-Call Email (Confirmed)"]
        SNSTopic -->|"FilterPolicy: Severity=Critical"| SubHTTPS["PagerDuty / Webhook (HTTPS + SigV2)"]
        SNSTopic -->|"FilterPolicy: Audit"| SubSQS["SQS Audit / Remediation Queue"]
    end

    SubHTTPS -.->|"Failed 4xx/5xx After Retries"| DLQ["SQS Subscription DLQ"]
```

### Deduplication & Anti-Alert-Fatigue Mechanics (`District M2 B06` / `State M1 S1-06`)
Why does sending raw error log lines straight to Slack/Email cause incident paralysis, and how do CloudWatch + SNS solve it?
1. **State-Transition Triggering**: CloudWatch Alarms publish to SNS **ONLY on state transitions** (`OK -> ALARM`, `ALARM -> OK`), **NOT** on every minute while an outage persists. One 30-minute outage produces **1 alert**, not 30 duplicate pages!
2. **M-of-N Evaluation & Composite Alarms**: Configure `3 out of 5` datapoints (or a **Composite Alarm** requiring BOTH `ALB_5XX > 10` AND `HealthyHostCount < 2`) to eliminate single-packet flap noise.
3. **SNS Subscription Filter Policies**: Attach JSON `FilterPolicy` rules per subscription so critical pages go to PagerDuty/Slack while low-priority warnings route silently to an email digest or SQS log queue.
4. **Actionable Context (`Runbook` + `Dashboard` Links)**: Embed direct Markdown/URL links to your **CloudWatch Dashboard** and **Incident Runbook** directly inside `AlarmDescription`—CloudWatch automatically renders `AlarmDescription` inside both SNS emails and AWS Chatbot Slack/Teams cards!

---

## 3. Prerequisites

1. **AWS Region**: **`us-east-1` (`N. Virginia`)** (CloudWatch Alarms can ONLY publish to SNS topics located in the **exact same region**!).
2. **IAM & KMS Key Policy Permissions (CRITICAL Pitfall!)**:
   - **Topic Access Policy**: Must allow `cloudwatch.amazonaws.com` (and `events.amazonaws.com` if used with EventBridge) to call `sns:Publish`, scoped by `"aws:SourceAccount"`.
   - **KMS Key Policy (Mandatory When Using SSE-KMS CMK on SNS!)**: When an SNS Topic specifies `KmsMasterKeyId`, CloudWatch Alarms and EventBridge **DO NOT** merely call `sns:Publish`—AWS services themselves invoke AWS KMS under the hood! Your KMS Key Policy **MUST explicitly grant `cloudwatch.amazonaws.com` and `events.amazonaws.com`** permissions `kms:GenerateDataKey*` and `kms:Decrypt`—otherwise CloudWatch Alarms transition to `ALARM` **and silently fail to notify anyone**!
3. **Subscriber Readiness**:
   - **Email / Email-JSON**: Recipient MUST click the **`Confirm subscription`** link in the initial email (`PendingConfirmation` drops notifications!).
   - **HTTPS Webhook**: Endpoint must use valid public TLS (`https://`) and automatically process the initial `Type: SubscriptionConfirmation` POST by calling `SubscribeURL` (or manual confirmation via `aws sns confirm-subscription`).
   - **AWS Chatbot**: Pre-authorize your Slack workspace or Microsoft Teams tenant in the AWS Chatbot console (`us-east-1` global UI).

---

## 4. AWS Console: Complete Implementation

### Task A: Create a KMS-Encrypted Standard SNS Topic with CloudWatch Access Policy
1. Sign in to AWS Console in **`us-east-1`**.
2. First, prepare a Customer Managed KMS Key (optional for basic labs; **mandatory** for encrypted SNS alerts):
   - Search **`Key Management Service (KMS)`** -> **Customer managed keys** -> **Create key** (`Symmetric`, `Encrypt and decrypt`) -> Alias: `alias/ops-sns-alerts`.
   - Under **Key policy**, add a statement allowing service principals `cloudwatch.amazonaws.com` and `events.amazonaws.com` to call `kms:GenerateDataKey*` and `kms:Decrypt` (conditioned on `aws:SourceAccount`).
3. Search **`Simple Notification Service (SNS)`** -> **Topics** -> **Create topic**.
4. Configure fields:
   - **Type**: Select **Standard** (*Never select FIFO for CloudWatch Alarms!*).
   - **Name**: `ops-critical-alerts`
   - **Display name**: `OpsAlert` (*Appears as SMS sender/email label; max 10 chars for SMS*).
   - **Encryption**: Expand **Encryption** -> Enable **Encryption** -> choose **AWS KMS key** -> select `alias/ops-sns-alerts` (or AWS-managed `alias/aws/sns` note: AWS-managed `alias/aws/sns` **does NOT allow third-party AWS services like CloudWatch Alarms to publish**, so for CloudWatch Alarms + encrypted SNS you **MUST use a Customer Managed Key** with service principal permissions, OR leave SNS SSE-KMS disabled if restricted by `LabRole`!).
   - **Access policy**: Ensure CloudWatch Alarms (`cloudwatch.amazonaws.com`) in your account can publish.
   - **Delivery status logging**: Optional (configure IAM role to log HTTP/Lambda/SQS delivery outcomes to CloudWatch Logs).
   - **Tags**: `env=production`, `owner=<competitor-id>`.
5. Click **Create topic**.

### Task B: Add Multi-Channel Subscriptions & Dead-Letter Queue
1. Inside `ops-critical-alerts`, click **Create subscription**:
   - **Protocol**: **`Email`** -> **Endpoint**: `oncall-team@example.com` -> **Create subscription**.
   - Open inbox immediately and click **`Confirm subscription`** (Status flips from `Pending confirmation` to **`Confirmed`**).
2. *(Optional Chat Integration — AWS Chatbot for Slack / Microsoft Teams)*:
   - Search **`AWS Chatbot`** -> **Configure new client** -> choose **Slack** (or **Microsoft Teams**) -> authorize workspace -> **Configure new channel** -> select your `#ops-alerts` channel, attach an IAM role (`ReadOnlyAccess` + CloudWatch read), and select SNS topic **`ops-critical-alerts`**!
3. *(Optional SQS Audit/Redrive Subscriber + Filter Policy)*:
   - Create a subscription with Protocol **`Amazon SQS`** -> select `ops-alerts-audit-sqs` -> expand **Subscription filter policy** -> switch to JSON and set `{"severity": ["CRITICAL", "HIGH"]}` -> expand **Redrive policy (dead-letter queue)** and attach an SQS DLQ.

### Task C: Connect Actionable ALB `5XX` CloudWatch Alarm (`District M2 B06` / `State M1 S1-06`)
1. Search **`CloudWatch`** -> **Alarms** -> **All alarms** -> **Create alarm**.
2. **Select metric**: **ApplicationELB** -> **Per AppELB Metrics** -> check **`HTTPCode_ELB_5XX_Count`** (or **`HTTPCode_Target_5XX_Count`**) for your production ALB -> **Select metric**.
3. **Specify metric and conditions**:
   - **Statistic**: `Sum`, **Period**: `1 minute`.
   - **Threshold**: `Static` -> **Greater** than `5`.
   - **Additional configuration**: Datapoints to alarm **`2 out of 3`** (prevents transient single-spike false alarms!); **Missing data treatment**: `Treat missing data as good (not breaching)` (so zero-traffic periods with zero 5XX don't alarm!).
4. **Configure actions**:
   - **In alarm**: Select an existing SNS topic -> **`ops-critical-alerts`**.
   - Click **Add notification** -> **OK**: Select **`ops-critical-alerts`** (sends recovery resolution alert so team knows incident cleared!).
5. **Add name and description** (CRITICAL for `B06` / `S1-06`!):
   - **Alarm name**: `ALB-Prod-High-5XX-Actionable`
   - **Alarm description**: Include direct clickable Runbook & CloudWatch Dashboard URLs:
     ```markdown
     CRITICAL: Production ALB 5XX errors exceeded threshold (>=5/min for 2 of 3 periods).
     - Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Prod-Overview
     - Runbook: https://internal-wiki.example.com/runbooks/alb-5xx-triage
     Immediate Check: Inspect TargetGroup UnHealthyHostCount and ECS/EC2 application logs.
     ```
6. Click **Next** -> **Create alarm**.

---

## 5. AWS CLI: Complete Implementation

Set your environment variables:
```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export ALB_DIMENSION="app/prod-web-alb/1234567890abcdef"
```

### 1. Create KMS Customer-Managed Key (CMK) Allowing CloudWatch & EventBridge
*(Important: If using a competition role without `kms:CreateKey` permission, skip KMS CMK creation and create a standard unencrypted SNS topic—never use AWS-managed `alias/aws/sns` with CloudWatch Alarms because its fixed key policy blocks `cloudwatch.amazonaws.com`!)*

```bash
cat > sns-kms-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountRootAdmin",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudWatchAndEventBridgeUseKeyForSNS",
      "Effect": "Allow",
      "Principal": { "Service": ["cloudwatch.amazonaws.com", "events.amazonaws.com"] },
      "Action": ["kms:Decrypt", "kms:GenerateDataKey*"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" }
      }
    }
  ]
}
EOF

KMS_KEY_ID=$(aws kms create-key \
  --description "CMK for SNS operational alert topic encryption" \
  --policy file://sns-kms-policy.json \
  --region "$AWS_REGION" \
  --query 'KeyMetadata.KeyId' --output text)

aws kms enable-key-rotation --key-id "$KMS_KEY_ID" --region "$AWS_REGION"
aws kms create-alias --alias-name "alias/ops-sns-alerts" --target-key-id "$KMS_KEY_ID" --region "$AWS_REGION"
```
- **Expected output**: Captures `<KMS_KEY_ID>` and enables annual automatic key rotation.

### 2. Create KMS-Encrypted Standard SNS Topic & Apply Least-Privilege Access Policy
```bash
TOPIC_ARN=$(aws sns create-topic \
  --name "ops-critical-alerts" \
  --attributes "DisplayName=OpsAlert,KmsMasterKeyId=${KMS_KEY_ID}" \
  --tags Key=env,Value=production Key=owner,Value=platform-ops \
  --region "$AWS_REGION" \
  --query 'TopicArn' --output text)

echo "TOPIC_ARN=$TOPIC_ARN"
```
- **Expected output**: `TOPIC_ARN=arn:aws:sns:us-east-1:<ACCOUNT_ID>:ops-critical-alerts`. Capture `<TOPIC_ARN>`.

Attach a strict Topic Policy allowing ONLY your account's CloudWatch Alarms & EventBridge Rules to publish:
```bash
cat > sns-topic-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountOwnerFullControl",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": ["SNS:*"],
      "Resource": "${TOPIC_ARN}"
    },
    {
      "Sid": "AllowCloudWatchAlarmsAndEventBridgePublish",
      "Effect": "Allow",
      "Principal": { "Service": ["cloudwatch.amazonaws.com", "events.amazonaws.com"] },
      "Action": "SNS:Publish",
      "Resource": "${TOPIC_ARN}",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" }
      }
    }
  ]
}
EOF

aws sns set-topic-attributes \
  --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy \
  --attribute-value file://sns-topic-policy.json \
  --region "$AWS_REGION"
```

### 3. Subscribe Email + SQS with Filter Policy & Subscription DLQ
```bash
# 1. Subscribe Email (Recipient MUST click link in email to confirm!)
aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol "email" \
  --notification-endpoint "oncall-team@example.com" \
  --region "$AWS_REGION"

# 2. Create SQS Audit Queue + DLQ for failed HTTP/SQS deliveries
AUDIT_Q_URL=$(aws sqs create-queue --queue-name ops-alerts-audit-sqs --region "$AWS_REGION" --query 'QueueUrl' --output text)
AUDIT_Q_ARN=$(aws sqs get-queue-attributes --queue-url "$AUDIT_Q_URL" --attribute-names QueueArn --region "$AWS_REGION" --query 'Attributes.QueueArn' --output text)
DLQ_URL=$(aws sqs create-queue --queue-name sns-delivery-dlq --region "$AWS_REGION" --query 'QueueUrl' --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url "$DLQ_URL" --attribute-names QueueArn --region "$AWS_REGION" --query 'Attributes.QueueArn' --output text)

# Allow SNS Topic to send to Audit Queue and DLQ
for Q in "$AUDIT_Q_URL:$AUDIT_Q_ARN" "$DLQ_URL:$DLQ_ARN"; do
  Q_URL="${Q%%:arn*}"
  Q_ARN="${Q#*:}"
  aws sqs set-queue-attributes --queue-url "$Q_URL" --region "$AWS_REGION" --attributes "{\"Policy\":\"{\\\"Version\\\":\\\"2012-10-17\\\",\\\"Statement\\\":[{\\\"Effect\\\":\\\"Allow\\\",\\\"Principal\\\":{\\\"Service\\\":\\\"sns.amazonaws.com\\\"},\\\"Action\\\":\\\"sqs:SendMessage\\\",\\\"Resource\\\":\\\"${Q_ARN}\\\",\\\"Condition\\\":{\\\"ArnEquals\\\":{\\\"aws:SourceArn\\\":\\\"${TOPIC_ARN}\\\"}}}]}\"}"
done

# Subscribe SQS Audit Queue with DLQ RedrivePolicy
SUB_ARN=$(aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol "sqs" \
  --notification-endpoint "$AUDIT_Q_ARN" \
  --attributes "{\"RedrivePolicy\":\"{\\\"deadLetterTargetArn\\\":\\\"${DLQ_ARN}\\\"}\"}" \
  --region "$AWS_REGION" \
  --query 'SubscriptionArn' --output text)
```

### 4. Create CloudWatch ALB 5XX Alarm Embedding Runbook & Dashboard URLs (`B06` / `S1-06`)
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "ALB-Prod-High-5XX-Actionable" \
  --alarm-description "CRITICAL: ALB 5XX >= 5 in 2/3 mins. Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Prod-Overview | Runbook: https://wiki.example.com/runbooks/alb-5xx" \
  --namespace "AWS/ApplicationELB" \
  --metric-name "HTTPCode_ELB_5XX_Count" \
  --dimensions Name=LoadBalancer,Value="$ALB_DIMENSION" \
  --statistic "Sum" \
  --period 60 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 5 \
  --comparison-operator "GreaterThanOrEqualToThreshold" \
  --treat-missing-data "notBreaching" \
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```
- **What it does**: Creates a low-noise M-of-N (`2 out of 3`) alarm with `notBreaching` missing-data handling and actionable Runbook/Dashboard URLs routed to encrypted SNS on both breach (`ALARM`) and recovery (`OK`).

### 5. Test Immediately, Mute/Modify, and Cleanup
```bash
# Force ALARM state transition to verify end-to-end SNS -> Email/Chatbot/SQS delivery immediately!
aws cloudwatch set-alarm-state \
  --alarm-name "ALB-Prod-High-5XX-Actionable" \
  --state-value "ALARM" \
  --state-reason "Game-day verification test of Runbook & Dashboard alert payload" \
  --region "$AWS_REGION"

# Reset back to OK after verification
aws cloudwatch set-alarm-state \
  --alarm-name "ALB-Prod-High-5XX-Actionable" \
  --state-value "OK" \
  --state-reason "Verification complete" \
  --region "$AWS_REGION"

# Temporarily mute notifications during scheduled maintenance without deleting alarm:
aws cloudwatch disable-alarm-actions --alarm-names "ALB-Prod-High-5XX-Actionable" --region "$AWS_REGION"
aws cloudwatch enable-alarm-actions  --alarm-names "ALB-Prod-High-5XX-Actionable" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Amazon SNS is a **fully serverless regional pub/sub service**; topics have no running VM lifecycle (`start`/`stop`/`reboot` do not exist). Lifecycle management revolves around **subscriptions, alarm actions, and deletion**:

| State / Phase | Mechanism | Behavioral Notes |
|---|---|---|
| **Topic Created** | `create-topic` | Immediately ready to accept `Publish` API calls and `Subscribe` requests |
| **Subscription Pending** | `subscribe` (Email / HTTP / Cross-account SQS) | Email/HTTP stays in `PendingConfirmation` (`3 days` auto-expiry if unconfirmed); zero alerts delivered until confirmed |
| **Subscription Confirmed** | Recipient clicks confirm link or `confirm-subscription` | Actively receives messages matching its `FilterPolicy` |
| **Mute / Maintenance Window** | `aws cloudwatch disable-alarm-actions` (preferred) | Alarms still evaluate metrics visually on dashboards, while SNS alert dispatch pauses cleanly without dropping subscribers |
| **Unsubscribe / Delete** | `unsubscribe` -> `delete-topic` | Deleting a topic removes all subscriptions permanently (does not delete downstream SQS queues or KMS keys) |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    CW["CloudWatch Composite Alarm (5XX AND Latency)"] -->|"ALARM / OK"| SNS["Encrypted Standard SNS Topic"]
    EB["EventBridge Rule (GuardDuty High Finding)"] -->|"Input Transformer JSON"| SNS

    SNS -->|"AWS Chatbot Integration"| Slack["Slack / Microsoft Teams (#ops-alerts)"]
    SNS -->|"Email Protocol"| Email["SRE On-Call Distribution List"]
    SNS -->|"FilterPolicy: AutoRemediate=true"| Lambda["Auto-Remediation Lambda"]
    SNS -->|"FilterPolicy: Archive=true"| SQS["SQS Audit Queue (SSE-SQS)"]
```

### Integration 1: CloudWatch Alarms -> SNS -> AWS Chatbot (Slack / Teams) + Email (`District M2 B06` / `State M1 S1-06`)
- **Purpose**: Deliver human-readable, richly formatted incident cards with **CloudWatch graph snapshots**, **Dashboard URL**, and **Runbook URL** directly into team chat channels without exposing AWS Console credentials to every developer.
- **Configuration**: Configure AWS Chatbot workspace client in `us-east-1`, subscribe the Chatbot configuration to your Standard SNS topic, and populate `AlarmDescription` with explicit `Dashboard:` and `Runbook:` links.
- **Testing**: Run `aws cloudwatch set-alarm-state --state-value ALARM` and confirm both the Slack/Teams card and the confirmed email display the Runbook URL and Dashboard link.

### Integration 2: EventBridge Rules (GuardDuty / RDS / CodePipeline) -> Encrypted SNS
- **Purpose**: Convert real-time security findings or deployment approvals (`CodePipeline Manual Approval` in `WSC2024 Day 1/2`!) into instant SNS notifications.
- **Security**: Always grant `events.amazonaws.com` `kms:GenerateDataKey*` and `kms:Decrypt` inside the SNS KMS Key Policy and allow `events.amazonaws.com` `sns:Publish` inside the SNS Topic Policy.

### Integration 3: SNS Topic Fan-Out -> Multiple SQS Queues with Message Filtering
- **Purpose**: Publish once and selectively route messages via `FilterPolicy` attributes (or `FilterPolicyScope: MessageBody`) so downstream Lambda/ECS SQS workers only wake up for events relevant to them, while attaching an SQS DLQ on every subscription.

---

## 8. Security and Encryption

- **Encryption at Rest (SSE-SNS vs. SSE-KMS)**:
  - By default (`KmsMasterKeyId` omitted), SNS encrypts messages only in transit unless SSE is enabled.
  - Attaching a **Customer-Managed KMS Key (`KmsMasterKeyId`)** encrypts every published message payload at rest inside SNS buffers using AES-256-GCM.
  - **CRITICAL WARNING**: **NEVER** pick the AWS-managed key `alias/aws/sns` on a topic triggered by CloudWatch Alarms, EventBridge, or S3! AWS-managed KMS keys have immutable policies that forbid AWS service principals (`cloudwatch.amazonaws.com`, `events.amazonaws.com`) from calling `kms:GenerateDataKey*`, causing silent delivery failure! Always use a **Customer-Managed KMS Key** with explicit service principal permissions + `"aws:SourceAccount"`.
- **Encryption in Transit**:
  - SNS API endpoints strictly enforce **HTTPS (TLS 1.2+)**.
  - For HTTP/S webhooks, **ALWAYS use `https://`** endpoints (never `http://`), and have your webhook server validate the SNS cryptographic message signature (`SignatureVersion: "2"`, SHA-256, checking `SigningCertURL` matches `^https://sns\.[a-z0-9-]+\.amazonaws\.com/`).
  - For private VPC publishers (EC2/ECS/Lambda in VPC), deploy an **SNS Interface VPC Endpoint** (`com.amazonaws.us-east-1.sns`) to keep `Publish` traffic off the public internet.
- **Access Control (Topic Policy)**:
  - Never leave `"Principal": "*"` without strict `"Condition"` blocks (`aws:SourceAccount`, `aws:SourceOwner`, or `aws:PrincipalOrgID`). Keep `sns:Subscribe` restricted to topic owners/admins unless explicitly validating public opt-in workflows.

### Security Checklist
- **[Mandatory]** Use a **Standard** SNS topic (not `.fifo`) for CloudWatch Alarms and restrict Topic Policy `sns:Publish` strictly to authorized AWS service principals (`cloudwatch.amazonaws.com`, `events.amazonaws.com`) with `aws:SourceAccount` conditions.
- **[Mandatory]** Require **`https://`** (never unencrypted `http://`) and verify `SignatureVersion: 2` (`SHA256`) on any webhook subscriber endpoint.
- **[Recommended]** Enable **KMS CMK encryption** (`KmsMasterKeyId`) on SNS topics carrying sensitive incident/security metadata AND explicitly grant `kms:GenerateDataKey*` + `kms:Decrypt` to `cloudwatch.amazonaws.com` / `events.amazonaws.com` in the KMS Key Policy!
- **[Recommended]** Attach **SQS Dead-Letter Queues (`RedrivePolicy`)** to HTTPS/SQS/Lambda subscriptions and configure SNS Delivery Status Logging for failed deliveries.
- **[Optional]** Deploy a VPC Interface Endpoint (`com.amazonaws.us-east-1.sns`) for private-subnet publishers.
- **[Competition-Specific]** For `District M2 B06` and `State M1 S1-06`, ensure `AlarmDescription` embeds **Runbook & Dashboard URLs**, use `M-of-N` / Composite alarms to prevent alert storms, and confirm all email subscriptions so alerts aren't stuck in `PendingConfirmation`.

---

## 9. Monitoring

- **Key CloudWatch Metrics (`AWS/SNS` Namespace)**:
  - `NumberOfMessagesPublished`: Confirms CloudWatch/EventBridge actually published to the topic.
  - `NumberOfNotificationsDelivered`: Confirms subscribers accepted delivery.
  - `NumberOfNotificationsFailed`: **CRITICAL** — any spike > `0` indicates expired endpoints, HTTP 5xx webhooks, unconfirmed/bounced addresses, or missing SQS/Lambda permissions!
  - `NumberOfNotificationsFilteredOut`: Tracks messages dropped cleanly by `FilterPolicy`.
  - `NumberOfNotificationsRedrivenToDlq` / `NumberOfNotificationsFailedToRedriveToDlq`: Confirms DLQ capture health.
- **Delivery Status Logging**: Enable SNS Delivery Status Logs for HTTP/Lambda/SQS protocols so per-delivery response status codes (`200 OK` vs `403`/`500`) write directly to CloudWatch Log Groups (`/aws/sns/us-east-1/<ACCOUNT_ID>/<TOPIC>`).
- **CloudTrail Auditing**: Tracks `CreateTopic`, `SetTopicAttributes`, `Subscribe`, `ConfirmSubscription`, `Unsubscribe`, and `DeleteTopic`.

---

## 10. Verification

1. **Verify Topic Attributes & KMS Encryption**:
   ```bash
   aws sns get-topic-attributes --topic-arn "$TOPIC_ARN" --region us-east-1 \
     --query 'Attributes.{TopicArn:TopicArn,KmsKey:KmsMasterKeyId,SubscriptionsConfirmed:SubscriptionsConfirmed,SubscriptionsPending:SubscriptionsPending}'
   ```
   - **Pass Indicator**: `SubscriptionsConfirmed >= 1`, `SubscriptionsPending == "0"`, and `KmsKey` populated (if CMK configured).
2. **Verify All Subscriptions Are Confirmed**:
   ```bash
   aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" --region us-east-1 \
     --query 'Subscriptions[*].{Protocol:Protocol,Endpoint:Endpoint,Arn:SubscriptionArn}'
   ```
   - **Pass Indicator**: No subscription shows `"SubscriptionArn": "PendingConfirmation"`.
3. **End-to-End Alarm Delivery Test**:
   - Execute `aws cloudwatch set-alarm-state --alarm-name "ALB-Prod-High-5XX-Actionable" --state-value ALARM --state-reason "E2E Verify" --region us-east-1`.
   - **Pass Indicator**: Email/Slack/SQS receives the message within ~5–15 seconds containing both **Dashboard URL** and **Runbook URL**, AND `aws cloudwatch describe-alarm-history --alarm-name "ALB-Prod-High-5XX-Actionable"` shows action execution succeeded without KMS/SNS errors!

---

## 11. Troubleshooting

### Issue 1: CloudWatch Alarm Enters `ALARM`, Yet Zero SNS Emails or Slack Alerts Arrive (KMS Silent Failure!)
- **Symptom**: CloudWatch Alarm turns red (`ALARM`), **but** no email, Slack message, or SQS item arrives, and `AWS/SNS` `NumberOfMessagesPublished` stays at `0`.
- **Diagnosis**: The SNS topic uses KMS encryption (`alias/aws/sns` OR a KMS CMK) whose Key Policy does NOT authorize `cloudwatch.amazonaws.com` to call `kms:GenerateDataKey*` and `kms:Decrypt`.
- **Diagnostic Command**:
  ```bash
  aws cloudwatch describe-alarm-history \
    --alarm-name "ALB-Prod-High-5XX-Actionable" \
    --history-item-type "Action" \
    --max-records 5 \
    --region us-east-1
  ```
- **Root Cause**: `HistorySummary` displays `Failed to execute action arn:aws:sns:...: null (Service: AWSKMS; Status Code: 400; Error Code: AccessDeniedException)`.
- **Fix**: Replace `alias/aws/sns` with a **Customer-Managed KMS Key** and add `"Principal": {"Service": ["cloudwatch.amazonaws.com", "events.amazonaws.com"]}` with `kms:GenerateDataKey*` + `kms:Decrypt` in the KMS Key Policy!
- **Verification**: Re-run `set-alarm-state --state-value ALARM`; inspect `describe-alarm-history` (`Successfully executed action`) and confirm email/Slack arrives.

### Issue 2: Email Subscription Never Receives Notifications (`PendingConfirmation`)
- **Symptom**: `aws sns list-subscriptions-by-topic` shows `"SubscriptionArn": "PendingConfirmation"`.
- **Diagnosis**: Email subscriber never clicked the confirmation URL sent by `no-reply@sns.amazonaws.com` (or corporate spam filter quarantined it, or an automated test email inbox cannot click confirmation links).
- **Diagnostic Command**:
  ```bash
  aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" --region us-east-1
  ```
- **Root Cause**: SNS enforces double opt-in for Email/HTTP to prevent spam abuse.
- **Fix**: Check spam/quarantine and click **Confirm subscription** (or re-issue `aws sns subscribe` to trigger a fresh confirmation email), or use an **SQS / AWS Chatbot** subscriber when no human inbox can click confirm links.
- **Verification**: `SubscriptionsConfirmed` increments and `SubscriptionArn` becomes a full ARN (`arn:aws:sns:...:<UUID>`).

### Issue 3: Incident Alert Fatigue / Constant Pager Storms (`District M2 B06` / `State M1 S1-06`)
- **Symptom**: Operations Slack channel is flooded with dozens of raw error alerts without guidance on remediation.
- **Diagnosis**: Alerts trigger on 1-minute transient blips (`EvaluationPeriods=1`), every log occurrence invokes SNS directly via Lambda instead of aggregated metrics, or notifications lack Runbook & Dashboard URLs.
- **Diagnostic Command**:
  ```bash
  aws cloudwatch describe-alarms --alarm-names "ALB-Prod-High-5XX-Actionable" --region us-east-1 \
    --query 'MetricAlarms[0].{EvalPeriods:EvaluationPeriods,Datapoints:DatapointsToAlarm,Desc:AlarmDescription}'
  ```
- **Root Cause**: Missing aggregation/M-of-N thresholds, missing Composite Alarm correlation, and missing actionable context in `AlarmDescription`.
- **Fix**: Configure CloudWatch Metric Alarms (`2 out of 3` or `3 out of 5` datapoints) or Composite Alarms, use `TreatMissingData: notBreaching`, rely on CloudWatch state-transition deduplication, apply SNS `FilterPolicy` routing by severity, and embed Runbook + Dashboard URLs in `AlarmDescription`.
- **Verification**: Simulate brief single-datapoint error; verify alarm stays `OK` without paging; simulate sustained breach; verify a single consolidated alert arrives with clickable Runbook & Dashboard links.

### Issue 4: CloudWatch `put-metric-alarm` Fails When Attaching `.fifo` SNS Topic
- **Symptom**: CLI/Console returns `ValidationError: Invalid SNS topic ARN` or action unsupported.
- **Diagnosis**: Selected an SNS **FIFO** topic (`*.fifo`) as `--alarm-actions`.
- **Root Cause**: CloudWatch Alarms only support **Standard** SNS topics.
- **Fix**: Recreate the SNS topic as **Standard** (`--name ops-critical-alerts` without `.fifo` or `FifoTopic=true`).
- **Verification**: `put-metric-alarm` succeeds with exit code `0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
- **SNS API Publishes**: First 1,000,000 requests/month FREE; **$0.50 per 1 million publishes** thereafter (64 KB chunks).
- **Deliveries by Protocol**:
  - **SQS & Lambda**: **$0.00** SNS delivery fee (you pay standard SQS/Lambda invocation fees).
  - **HTTP/HTTPS**: First 100,000 FREE, then **$0.06 per 100,000**.
  - **Email / Email-JSON**: First 1,000 FREE/month, then **$2.00 per 100,000**.
  - **SMS**: Billed per message segment per country (e.g., ~$0.00645 US, higher internationally!).
- **Cost Traps**: (1) Putting an unthrottled Lambda error loop into an **SMS** SNS topic (can incur massive international SMS charges—always set an AWS SNS Account `MonthlySpendLimit`!); (2) KMS CMK API charges (`$0.03 per 10,000 requests`) on very high-volume custom pub/sub workloads (negligible for CloudWatch Alarms, significant for millions of microservice messages).

### Dependency-Ordered Cleanup
```bash
# 1. Delete CloudWatch Alarm
aws cloudwatch delete-alarms --alarm-names "ALB-Prod-High-5XX-Actionable" --region us-east-1

# 2. Delete Subscriptions (non-pending) and SNS Topic
aws sns unsubscribe --subscription-arn "$SUB_ARN" --region us-east-1
aws sns delete-topic --topic-arn "$TOPIC_ARN" --region us-east-1

# 3. Delete Audit SQS Queue & DLQ
aws sqs delete-queue --queue-url "$AUDIT_Q_URL" --region us-east-1
aws sqs delete-queue --queue-url "$DLQ_URL" --region us-east-1

# 4. Schedule KMS Key Deletion (if created specifically for this lab; 7-day minimum wait)
aws kms delete-alias --alias-name "alias/ops-sns-alerts" --region us-east-1
aws kms schedule-key-deletion --key-id "$KMS_KEY_ID" --pending-window-in-days 7 --region us-east-1
```

---

## 13. Competition Quick Notes

- **`IndiaSkills District M2 B06` & `State M1 S1-06` (Actionable Operational Alerting)**:
  - Monitor ALB `5XX` rate/count with `M-of-N` (`2 of 3`) or Composite Alarms so alerts **deduplicate** naturally on state transitions (`OK <-> ALARM`).
  - Route to a **Standard** SNS topic fanning out to **Email + AWS Chatbot (Slack/Microsoft Teams)**.
  - **MANDATORY**: Embed both a **Runbook URL** and a **CloudWatch Dashboard URL** directly inside the CloudWatch `AlarmDescription`!
- **KMS Gotcha**: NEVER attach `alias/aws/sns` to an SNS topic fed by CloudWatch Alarms or EventBridge—use a **Customer-Managed KMS Key** granting `cloudwatch.amazonaws.com` & `events.amazonaws.com` `kms:GenerateDataKey*` + `kms:Decrypt`!
- **Fast Verification One-Liner**:
  ```bash
  aws cloudwatch set-alarm-state --alarm-name <ALARM_NAME> --state-value ALARM --state-reason "Competition verification" --region us-east-1
  ```

---

## 14. Official References

- [What Is Amazon SNS?](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [Encryption at Rest in Amazon SNS (KMS Key Policies for CloudWatch / EventBridge)](https://docs.aws.amazon.com/sns/latest/dg/sns-server-side-encryption.html)
- [Using Amazon CloudWatch Alarms with Amazon SNS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [AWS Chatbot with Amazon SNS & CloudWatch Alarms](https://docs.aws.amazon.com/chatbot/latest/adminguide/what-is.html)
- [Related Handbook Guides: CloudWatch Agent](./cloudwatch-agent.md) | [CloudWatch Events & EventBridge](./cloudwatch-events-and-eventbridge.md) | [Practical Lab 4](../14-Practical-Labs/lab-ec2-cloudwatch.md)
