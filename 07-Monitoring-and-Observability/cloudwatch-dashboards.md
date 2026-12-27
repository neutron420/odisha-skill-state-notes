# CloudWatch Dashboards & Synthetics

## 1. Introduction

**Amazon CloudWatch Dashboards** and **Amazon CloudWatch Synthetics** work together to give engineering teams both **passive internal visibility** (unified real-time operational boards) and **proactive external verification** (automated headless-browser journeys running 24/7).

- **CloudWatch Dashboards** are customizable, JSON-defined, 24-column operational canvases that combine **CloudWatch Metrics**, **Metric Math**, **CloudWatch Logs Insights queries**, **Alarm status badges**, and **Markdown Runbook links** across multiple services and regions in a single pane of glass.
- **CloudWatch Synthetics Canaries** are configurable Node.js (`Puppeteer` / `Playwright`) or Python (`Selenium`) scripts running on scheduled headless Chromium browsers inside AWS-managed Lambda environments. Canaries continually verify critical user journeys (login, search, checkout, REST API workflows) even when real customer traffic is zero—capturing **step screenshots**, **HTTP Archive (HAR) waterfall files**, **execution logs**, and linked **AWS X-Ray trace graphs**.

### Real-World & Competition Use Cases
- **Detecting Intermittent Broken User Journeys (`District M2 B27`)**: Deploy a scheduled **CloudWatch Synthetics Canary** probing critical web flows every 5 minutes—automatically capturing step **screenshots + HAR files**, alerting via SNS on failure (`SuccessPercent < 100`), and attaching **AWS X-Ray traces** to pinpoint whether CloudFront, ALB, ECS, or RDS dropped the request!
- **Runbook-Linked Incident Dashboards (`District M2 B06`, `State M1 S1-06`)**: Embed the exact CloudWatch Dashboard URL inside your ALB `5XX` CloudWatch Alarm description so on-call responders jump straight from Slack/Email into correlated ALB `5XX`, `TargetResponseTime` (`p95`), ECS `CPU`/`Memory`, RDS `DatabaseConnections`, and top Logs Insights `5XX` traces.
- **Infrastructure-as-Code Dashboard Provisioning**: Store your dashboard layout as a version-controlled JSON file and deploy it cleanly across environments via `aws cloudwatch put-dashboard`.

### Advantages & Disadvantages
- **Advantages**:
  - **Dashboards**: Sub-minute refresh, cross-region & cross-account widgets, shareable read-only URLs without requiring AWS IAM logins, native Logs Insights + Alarm + Metric Math correlation.
  - **Synthetics Canaries**: Real Chromium DOM rendering (catches JavaScript runtime errors, broken CSS/images, and TLS cert expiry that simple `curl` checks miss); built-in S3 screenshot + HAR forensics; native X-Ray trace injection (`ActiveTracing`).
- **Disadvantages**:
  - **Dashboards**: Static 24-column JSON layout requires explicit dimension strings unless using dynamic Dashboard Variables / search expressions.
  - **Synthetics Canaries**: High-frequency `1-minute` schedules are expensive (`~$51.84/month` per canary!), and VPC-bound canaries take ~15s+ cold-start and require S3/CloudWatch network reachability.

### When to Use vs. When NOT to Use
- **Use CloudWatch Dashboards** for centralized AWS operational war-rooms, SLA/SLI tracking, and IaC-managed single-pane views.
- **Use CloudWatch Synthetics Canaries** to monitor customer-facing web UI journeys, multi-step API auth chains, and external/internal canary checks requiring visual screenshots + HAR timings + X-Ray trace correlation (`B27`).
- **Do NOT use Synthetics Canaries** solely for high-frequency `10-second` TCP ping checks (use **Route 53 Health Checks** instead) or heavy load testing (use **Distributed Load Testing on AWS** / k6 / Locust).

---

## 2. Architecture

CloudWatch Dashboards pull live metrics (`GetMetricData`), Logs Insights query outputs, and Alarm states via regional control-plane APIs, while CloudWatch Synthetics executes scheduled headless Chromium Lambda runners that write **Screenshots + HAR files** to S3, **Logs** to CloudWatch Logs, **Metrics** to `CloudWatchSynthetics`, and **Traces** to AWS X-Ray.

```mermaid
flowchart LR
    subgraph Dashboard["CloudWatch Dashboard (24-Column JSON Grid, us-east-1)"]
        W_Metric["Metric & Math Widgets (ALB 5XX, ECS, RDS)"]
        W_Log["Logs Insights Query Widget (Top Errors)"]
        W_Alarm["Alarm Status & Markdown Runbook Widget"]
    end

    subgraph CanaryEngine["CloudWatch Synthetics Canary (Scheduled / On-Demand)"]
        Schedule["EventBridge Schedule (e.g. rate 5 minutes)"]
        Runner["Managed Headless Chromium Lambda (Active X-Ray Tracing)"]
    end

    subgraph TargetApp["Monitored Web Application"]
        Endpoint["CloudFront / ALB / ECS / API Gateway"]
    end

    subgraph Artifacts["Canary Forensics & Telemetry"]
        S3Art["Amazon S3 Artifact Bucket (Screenshots PNG + HAR JSON)"]
        CWLogs["CloudWatch Logs (/aws/lambda/cwsyn-name)"]
        CWMet["CloudWatch Metrics (CloudWatchSynthetics: SuccessPercent, Duration)"]
        XRay["AWS X-Ray Service Map & Traces"]
        AlarmSNS["CloudWatch Alarm (< 100% Success) -> SNS"]
    end

    Schedule --> Runner
    Runner -->|"HTTPS Journey + X-Amzn-Trace-Id"| Endpoint
    Runner -->|"Screenshots + HAR"| S3Art
    Runner -->|"Execution Logs"| CWLogs
    Runner -->|"SuccessPercent / Duration"| CWMet
    Endpoint & Runner -->|"Distributed Trace Segments"| XRay
    CWMet --> AlarmSNS
    CWMet & CWLogs & AlarmSNS --> Dashboard
```

### Key Architectural Details
1. **Dashboard JSON Grid & Search Expressions**:
   - Every dashboard uses a **24-column horizontal grid** (`x` = `0..23`, `width` = `1..24`; `y` increases downward automatically).
   - Supports 4 primary widget types: `metric` (line/stacked area/number/gauge), `log` (embedded Logs Insights table/chart), `alarm` (color-coded alarm grid), and `text` (Markdown runbooks, architecture notes, and clickable links).
   - Supports **Metric Search Expressions** like `SEARCH('{AWS/EC2,InstanceId} MetricName="CPUUtilization"', 'Average', 60)` so new autoscaled instances automatically appear on the graph without manual JSON edits!
2. **Synthetics Canary Runtime & Lifecycle (`CREATING -> READY -> RUNNING -> STOPPED`)**:
   - AWS provisions an underlying Lambda function (`cwsyn-<canary-name>-<suffix>`) using a Synthetics runtime (`syn-nodejs-puppeteer-10.0`+, `syn-nodejs-playwright-*`, or `syn-python-selenium-*`).
   - Run `aws synthetics describe-runtime-versions --region us-east-1` before automating deployments because older runtimes are periodically deprecated!
   - When `ActiveTracing=true`, Synthetics injects `X-Amzn-Trace-Id` into HTTP requests—linking browser step errors directly to backend X-Ray traces (`District M2 B27`).

---

## 3. Prerequisites

1. **AWS Account & Role Context**:
   - Operator role (`LabRole` / `HengHaTeamRole`) needs `cloudwatch:PutDashboard`, `cloudwatch:GetDashboard`, `cloudwatch:ListDashboards`, `synthetics:*`, `s3:CreateBucket`, `s3:PutBucketPolicy`, `iam:CreateRole` / `PassRole`, `xray:PutTraceSegments`, and `cloudwatch:PutMetricAlarm`.
   - **Canary Execution Role**: Needs S3 artifact write (`s3:PutObject`, `s3:GetBucketLocation`), CloudWatch Logs (`logs:CreateLogGroup`, `CreateLogStream`, `PutLogEvents`), CloudWatch Metrics (`cloudwatch:PutMetricData` conditioned on `cloudwatch:namespace = CloudWatchSynthetics`), X-Ray (`xray:PutTraceSegments`), and `ec2:CreateNetworkInterface` / `DescribeNetworkInterfaces` / `DeleteNetworkInterface` *if* testing private internal VPC endpoints!
2. **Default Region**: Strictly **`us-east-1` (`N. Virginia`)**.
3. **S3 Artifact Bucket**: Dedicated private bucket in `us-east-1` with **Block Public Access ON**, **SSE-S3/SSE-KMS encryption**, and an **S3 Lifecycle Rule** expiring old screenshots/HAR files after `14–30` days!
4. **Local Tools**: AWS CLI v2 (`>= 2.15`) and `zip` utility (or PowerShell `Compress-Archive`) for packaging Canary Node.js scripts.

---

## 4. AWS Console: Complete Implementation

### Task A: Build a Cross-Service Operational Dashboard (`Prod-Operations`)

1. Open AWS Console in **`US East (N. Virginia) us-east-1`** -> search **`CloudWatch`** -> left pane **Dashboards** -> **Create dashboard**.
2. Name it **`Prod-Operations`** -> **Create dashboard**.
3. **Add Widget 1 — ALB 5XX & p95 Latency (`Line`)**:
   - Select **Line** -> **Metrics** -> choose **ApplicationELB -> Per AppELB Metrics** -> select `HTTPCode_ELB_5XX_Count` (`Sum`, `1m`), `HTTPCode_Target_5XX_Count` (`Sum`, `1m`), and `TargetResponseTime` (`p95`, `1m`, plotted on Right Y-Axis!). Click **Create widget**.
4. **Add Widget 2 — Logs Insights Error Table (`Logs table`)**:
   - Click **`+` (Add widget)** -> **Logs table** -> select `/app/prod/orders-api` -> enter query:
     ```text
     fields @timestamp, endpoint, status, latencyMs
     | filter status >= 500
     | sort @timestamp desc
     | limit 15
     ```
   - Click **Create widget**.
5. **Add Widget 3 — Alarm Status Grid + Markdown Runbook (`Text`)**:
   - Add **Alarm status** widget selecting `ALB-5XX-Actionable-Alert`, `SQS-DLQ-Depth-Alert`, and `Canary-Homepage-Failed`.
   - Add **Text** widget with Markdown links to your incident Runbooks and escalation contacts.
6. Click **Save** (top right) -> optionally click **Actions -> Share dashboard** to generate a read-only external stakeholder link (password or SSO protected).

### Task B: Create a CloudWatch Synthetics Canary (`District M2 B27`)

1. In **CloudWatch** (`us-east-1`), left pane expand **Application Signals / Synthetics** -> click **Synthetics Canaries** -> **Create canary**.
2. **Choose Blueprint / Script**:
   - Select **Use a blueprint** -> **Heartbeat monitoring** (single URL) or **GUI workflow builder** (multi-step click/login/form journey!) or **API canary**.
   - **Name**: `prod-checkout-journey` (max 21 chars, lowercase alphanumeric + hyphens/underscores).
   - **Application or endpoint URL**: `https://example.com/` (or your ALB / CloudFront URL).
   - Check **Take screenshots** (enabled by default in GUI/Heartbeat blueprints) and **Visual monitoring** (optional baseline screenshot diffing).
3. **Schedule**:
   - Run **Continuously** every **`5 minutes`** *(avoid `1 minute` unless strictly required—saves 80% cost!)*.
4. **Data retention & S3 Storage**:
   - **Failure data retention**: `31` days; **Success data retention**: `7` days *(prevents endless HAR/PNG growth!)*.
   - **S3 location**: `s3://prod-synthetics-artifacts-<ACCOUNT_ID>/canary/us-east-1/prod-checkout-journey`.
5. **Access permissions & Tracing**:
   - **IAM role**: Choose existing role or **Create a new role**.
   - **Active tracing**: Check **Enable AWS X-Ray active tracing** *(CRITICAL for `District M2 B27` end-to-end trace links!)*.
6. **CloudWatch Alarms**:
   - Add alarm directly: `SuccessPercent < 100` for `2 out of 2` periods -> notify `ops-critical-alerts` SNS topic.
7. Click **Create canary** -> wait ~1–2 min for first run -> inspect **Screenshots**, **HAR file**, **Logs**, and **Traces** tabs!

---

## 5. AWS CLI: Complete Implementation

Set your **`us-east-1`** shell context:

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
DASHBOARD_NAME="Prod-Operations"
```

### Step 1: Create/Update a Cross-Service CloudWatch Dashboard via JSON (`put-dashboard`)

```bash
ALB_DIM="app/prod-web-alb/50dc6c495c0c9188"   # Replace with your exact ALB dimension

cat <<EOF > prod-dashboard.json
{
  "start": "-PT3H",
  "periodOverride": "auto",
  "widgets": [
    {
      "type": "text",
      "x": 0, "y": 0, "width": 24, "height": 2,
      "properties": {
        "markdown": "# Production Platform Operations (us-east-1)\n**Runbooks:** [ALB 5XX Triage](https://wiki.example.com/runbooks/alb-5xx) | [SQS DLQ Redrive](https://wiki.example.com/runbooks/dlq-redrive) | [Canary HAR Forensics](https://wiki.example.com/runbooks/synthetics)"
      }
    },
    {
      "type": "alarm",
      "x": 0, "y": 2, "width": 24, "height": 3,
      "properties": {
        "title": "Critical Incident Alarms",
        "alarms": [
          "arn:aws:cloudwatch:us-east-1:${ACCOUNT_ID}:alarm:ALB-5XX-Actionable-Alert",
          "arn:aws:cloudwatch:us-east-1:${ACCOUNT_ID}:alarm:SQS-DLQ-Depth-Alert"
        ]
      }
    },
    {
      "type": "metric",
      "x": 0, "y": 5, "width": 12, "height": 6,
      "properties": {
        "title": "ALB 5XX Errors & p95 Target Latency",
        "region": "us-east-1",
        "view": "timeSeries",
        "stacked": false,
        "metrics": [
          [ "AWS/ApplicationELB", "HTTPCode_ELB_5XX_Count", "LoadBalancer", "${ALB_DIM}", { "stat": "Sum", "period": 60, "color": "#d62728" } ],
          [ ".", "HTTPCode_Target_5XX_Count", ".", ".", { "stat": "Sum", "period": 60, "color": "#ff7f0e" } ],
          [ ".", "TargetResponseTime", ".", ".", { "stat": "p95", "period": 60, "yAxis": "right", "color": "#1f77b4" } ]
        ]
      }
    },
    {
      "type": "metric",
      "x": 12, "y": 5, "width": 12, "height": 6,
      "properties": {
        "title": "Synthetics Canary Success % & Duration",
        "region": "us-east-1",
        "view": "timeSeries",
        "metrics": [
          [ "CloudWatchSynthetics", "SuccessPercent", "CanaryName", "prod-checkout-journey", { "stat": "Average", "period": 300, "color": "#2ca02c" } ],
          [ ".", "Duration", ".", ".", { "stat": "Average", "period": 300, "yAxis": "right", "color": "#9467bd" } ]
        ]
      }
    },
    {
      "type": "log",
      "x": 0, "y": 11, "width": 24, "height": 6,
      "properties": {
        "title": "Recent 5XX Application Errors (Logs Insights)",
        "region": "us-east-1",
        "view": "table",
        "query": "SOURCE '/app/prod/orders-api' | fields @timestamp, endpoint, status, latencyMs, orderId | filter status >= 500 | sort @timestamp desc | limit 20"
      }
    }
  ]
}
EOF

aws cloudwatch put-dashboard \
  --dashboard-name "$DASHBOARD_NAME" \
  --dashboard-body file://prod-dashboard.json \
  --region $AWS_REGION
```
- **What it does**: Creates or idempotently updates `Prod-Operations` with Markdown runbook header, live Alarm panel, ALB 5XX + p95 latency dual-axis chart, Synthetics Canary SLI panel, and embedded Logs Insights SQL table.
- **Expected output**: `{"DashboardValidationMessages": []}` (empty array = zero JSON validation errors!).

### Step 2: Create Hardened S3 Artifact Bucket & Canary Execution IAM Role

```bash
CANARY_BUCKET="prod-synthetics-artifacts-${ACCOUNT_ID}"
CANARY_NAME="prod-checkout-journey"
TARGET_URL="https://example.com/"

# 2A. Private Encrypted S3 Bucket + 14-Day Lifecycle Expiration for Screenshots/HARs
aws s3api create-bucket --bucket "$CANARY_BUCKET" --region $AWS_REGION
aws s3api put-public-access-block --bucket "$CANARY_BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --region $AWS_REGION
aws s3api put-bucket-encryption --bucket "$CANARY_BUCKET" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}' \
  --region $AWS_REGION
aws s3api put-bucket-lifecycle-configuration --bucket "$CANARY_BUCKET" \
  --lifecycle-configuration '{"Rules":[{"ID":"ExpireCanaryArtifacts14d","Status":"Enabled","Filter":{"Prefix":"canary/"},"Expiration":{"Days":14}}]}' \
  --region $AWS_REGION

# 2B. Create Canary IAM Execution Role (Lambda Trust + Least-Privilege S3/Logs/Metrics/X-Ray)
cat <<EOF > canary-trust.json
{
  "Version": "2012-10-17",
  "Statement": [{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]
}
EOF

cat <<EOF > canary-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::${CANARY_BUCKET}/*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::${CANARY_BUCKET}"
    },
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:us-east-1:${ACCOUNT_ID}:log-group:/aws/lambda/cwsyn-${CANARY_NAME}-*:*"
    },
    {
      "Effect": "Allow",
      "Action": ["cloudwatch:PutMetricData"],
      "Resource": "*",
      "Condition": {"StringEquals": {"cloudwatch:namespace": "CloudWatchSynthetics"}}
    },
    {
      "Effect": "Allow",
      "Action": ["xray:PutTraceSegments", "xray:PutTelemetryRecords"],
      "Resource": "*"
    }
  ]
}
EOF

CANARY_ROLE_ARN=$(aws iam create-role \
  --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}" \
  --assume-role-policy-document file://canary-trust.json \
  --query 'Role.Arn' --output text)
aws iam put-role-policy \
  --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}" \
  --policy-name "CanaryLeastPrivilegePolicy" \
  --policy-document file://canary-policy.json
sleep 10
```
- **Capture & reuse**: `$CANARY_BUCKET` and `$CANARY_ROLE_ARN`.

### Step 3: Package Headless Chromium Journey Script, Create Canary with X-Ray Active Tracing, & Start (`District M2 B27`)

First, inspect available Synthetics Puppeteer runtimes in `us-east-1` (`aws synthetics describe-runtime-versions --region us-east-1 --query 'RuntimeVersions[?starts_with(VersionName, \`syn-nodejs-puppeteer\`)].VersionName'`). Package the script under `nodejs/node_modules/journeyCanary.js` (standard Puppeteer module layout):

```bash
mkdir -p canary-pkg/nodejs/node_modules
cat <<'EOF' > canary-pkg/nodejs/node_modules/journeyCanary.js
const synthetics = require('Synthetics');
const log = require('SyntheticsLogger');

const journeyBlueprint = async function () {
    const url = process.env.TARGET_URL || 'https://example.com/';
    const page = await synthetics.getPage();

    // Step 1: Load application homepage & verify HTTP < 400 + capture screenshot & HAR
    await synthetics.executeStep('loadHomepage', async function () {
        const response = await page.goto(url, { waitUntil: 'networkidle0', timeout: 30000 });
        if (!response || response.status() >= 400) {
            throw new Error(`Homepage returned HTTP ${response ? response.status() : 'no response'}`);
        }
        await page.waitForSelector('body', { timeout: 10000 });
        await synthetics.takeScreenshot('homepage', 'loaded');
    });

    log.info('Canary journey completed cleanly');
};

exports.handler = async () => {
    return await journeyBlueprint();
};
EOF

(cd canary-pkg && zip -r ../canary-journey.zip nodejs/)
aws s3 cp canary-journey.zip "s3://${CANARY_BUCKET}/code/canary-journey.zip" --region $AWS_REGION

# Pick active supported Node.js Puppeteer runtime dynamically (e.g., syn-nodejs-puppeteer-10.0)
RUNTIME_VER=$(aws synthetics describe-runtime-versions --region $AWS_REGION \
  --query 'RuntimeVersions[?starts_with(VersionName, `syn-nodejs-puppeteer-`)] | [-1].VersionName' --output text)
echo "Using Synthetics Runtime: $RUNTIME_VER"

aws synthetics create-canary \
  --name "$CANARY_NAME" \
  --code S3Bucket="$CANARY_BUCKET",S3Key="code/canary-journey.zip",Handler="journeyCanary.handler" \
  --artifact-s3-location "s3://${CANARY_BUCKET}/canary/us-east-1/${CANARY_NAME}" \
  --execution-role-arn "$CANARY_ROLE_ARN" \
  --schedule Expression="rate(5 minutes)" \
  --run-config TimeoutInSeconds=60,MemoryInMB=1000,ActiveTracing=true,EnvironmentVariables="{TARGET_URL=${TARGET_URL}}" \
  --success-retention-period-in-days 7 \
  --failure-retention-period-in-days 31 \
  --runtime-version "$RUNTIME_VER" \
  --tags env=prod,purpose=synthetic-journey \
  --region $AWS_REGION

# Wait until status=READY, then start scheduled runs
aws synthetics start-canary --name "$CANARY_NAME" --region $AWS_REGION
```
- **What each parameter means**:
  - `--run-config ActiveTracing=true`: Enables **AWS X-Ray** trace capture on every browser request (`District M2 B27`)!
  - `--schedule Expression="rate(5 minutes)"`: Runs every 5 minutes (balances rapid outage detection vs cost).
  - `--success-retention-period-in-days 7 --failure-retention-period-in-days 31`: Retains failure screenshots/HARs longer for root-cause postmortems while cleaning up noise.

### Step 4: Create Canary Failure Alarm (`SuccessPercent < 100`) & Cleanup

```bash
SNS_ARN="<YOUR_OPS_SNS_TOPIC_ARN>"

aws cloudwatch put-metric-alarm \
  --alarm-name "Canary-CheckoutJourney-Failed" \
  --alarm-description "CRITICAL: Synthetics Canary ${CANARY_NAME} failed! Inspect S3 Screenshots/HAR & X-Ray Traces. Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=${DASHBOARD_NAME}" \
  --namespace "CloudWatchSynthetics" \
  --metric-name "SuccessPercent" \
  --dimensions Name=CanaryName,Value="$CANARY_NAME" \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --datapoints-to-alarm 2 \
  --threshold 100 \
  --comparison-operator LessThanThreshold \
  --treat-missing-data breaching \
  --alarm-actions "$SNS_ARN" \
  --region $AWS_REGION
```
*(Notice `--treat-missing-data breaching`: if a Canary stops running completely due to role/runtime failure, missing datapoints immediately page on-call!)*

**Cleanup Commands**:
```bash
aws synthetics stop-canary --name "$CANARY_NAME" --region $AWS_REGION
sleep 10
aws synthetics delete-canary --name "$CANARY_NAME" --delete-lambda --region $AWS_REGION
aws cloudwatch delete-alarms --alarm-names "Canary-CheckoutJourney-Failed" --region $AWS_REGION
aws cloudwatch delete-dashboards --dashboard-names "$DASHBOARD_NAME" --region $AWS_REGION
aws iam delete-role-policy --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}" --policy-name "CanaryLeastPrivilegePolicy"
aws iam delete-role --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}"
aws s3 rb "s3://${CANARY_BUCKET}" --force --region $AWS_REGION
rm -rf canary-pkg canary-journey.zip canary-trust.json canary-policy.json prod-dashboard.json
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

- **CloudWatch Dashboards**: Static JSON document resources (`put-dashboard` creates/overwrites, `delete-dashboards` deletes). There is no running runtime state to start or stop—dashboards execute queries only when opened in browser or via `GetMetricWidgetImage`.
- **CloudWatch Synthetics Canaries**: Stateful scheduled Lambda containers with explicit lifecycle states:
  - **`CREATING` -> `READY`**: Provisioning underlying Lambda function (`cwsyn-*`), EventBridge rule, and S3 artifact binding.
  - **`STARTING` -> `RUNNING`**: Activating recurring schedule (or immediate run); executes headless Chromium journeys.
  - **`STOPPING` -> `STOPPED`**: Paused cleanly via `aws synthetics stop-canary` (`0` ongoing run charges while preserving canary script/artifacts for later restart!).
  - **`UPDATING`**: Applying new ZIP code, schedule, or VPC subnets via `aws synthetics update-canary` (must wait until `READY` or `STOPPED` before starting).
  - **`DELETING`**: `delete-canary --delete-lambda` removes both the canary resource and its underlying managed Lambda function cleanly.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Canary["CloudWatch Synthetics Canary (Headless Chromium)"] -->|"Step Requests + Trace Header"| Edge["CloudFront + WAF -> ALB -> ECS / Lambda"]
    Edge -->|"Backend Trace Segments"| XRay["AWS X-Ray Service Map"]
    Canary -->|"Screenshots + HAR Files"| S3["Amazon S3 (Encrypted + 14d Lifecycle)"]
    Canary -->|"SuccessPercent < 100"| CWAlarm["CloudWatch Alarm -> SNS + Runbook"]
    CWAlarm & XRay & Metrics["RDS / SQS / ALB Metrics"] --> Dashboard["CloudWatch Dashboard (Prod-Operations)"]
```

### Integration 1: Synthetics Canaries + AWS X-Ray (`District M2 B27`)
- **Source -> Destination**: CloudWatch Synthetics (`ActiveTracing=true`) -> [AWS X-Ray](./aws-x-ray.md) across CloudFront / API Gateway / ALB / Lambda / ECS / RDS.
- **Purpose**: Bridge **black-box external symptoms** (screenshot shows spinner/502 + HAR reveals `30.0s` TTFB on `POST /checkout`) with **white-box internal trace spans** (X-Ray trace shows DynamoDB throttling or RDS deadlock!).
- **Prerequisites**: Execution role needs `xray:PutTraceSegments` + `xray:PutTelemetryRecords`; backend API Gateway/Lambda/App must also enable X-Ray Active Tracing / X-Ray SDK propagation so traces stitch end-to-end.

### Integration 2: Synthetics Canaries + Secrets Manager (Authenticated Login Journeys)
- **Source -> Destination**: Canary Script -> [AWS Secrets Manager](../06-IAM-and-Security/aws-secrets-manager.md).
- **Purpose**: Test authenticated login/checkout user flows **without hardcoding passwords or API tokens inside Canary ZIP files or Environment Variables**!
- **IAM & Code**: Grant the Canary Execution Role `secretsmanager:GetSecretValue` strictly on the test-account secret ARN (`prod/canary-test-user`), and fetch credentials inside the Puppeteer script via `@aws-sdk/client-secrets-manager`.

### Integration 3: CloudWatch Dashboards + Logs Insights + CloudWatch Alarms (`District M2 B06`)
- **Source -> Destination**: CloudWatch Logs Insights + CloudWatch Alarms -> Dashboard JSON -> Alarm Description URL.
- **Purpose**: Give incident responders immediate **1-click situational awareness**—seeing real-time error rate graphs, exact stack traces/order IDs from Logs Insights, and runbook links on one screen.

---

## 8. Security and Encryption

- **S3 Artifact Bucket Security**: Enable **Block Public Access ON** and **SSE-S3 (`AES256`)** (or **SSE-KMS**) on the Canary S3 artifact bucket. Screenshots and HAR files frequently capture HTML error dumps, internal headers, or session cookies—never expose them publicly!
- **Credential Hygiene in Canaries**: **Never store test user passwords or API keys in plain text inside Canary scripts or Lambda Environment Variables**; retrieve rotating synthetic credentials at runtime from **AWS Secrets Manager** (or SSM SecureString).
- **Network Isolation (VPC Canaries)**: To probe internal private ALBs/APIs without exposing them to the public internet, attach the Canary to **Private Subnets** (`--vpc-config SubnetIds=...,SecurityGroupIds=...`) with outbound `443` access via NAT Gateway or VPC Interface Endpoints (`s3`, `logs`, `monitoring`, `xray`, `sts`).
- **Dashboard Sharing Governance**: Disable public unauthenticated dashboard links for internal operational dashboards containing sensitive IP/architecture details; use IAM SSO or explicit email/password sharing with expiry if external partners need read-only visibility.

### Security Checklist
- **[Mandatory]** Keep **Block Public Access ON** and encryption (`SSE-S3`/`SSE-KMS`) enabled on the Synthetics S3 artifact bucket.
- **[Mandatory]** Never hardcode credentials or API keys in Canary scripts; fetch synthetic login secrets from Secrets Manager / encrypted SSM Parameter Store.
- **[Mandatory]** Scope Canary Execution Role IAM policies strictly to the specific S3 artifact bucket, `/aws/lambda/cwsyn-<NAME>-*` Log Group, and `cloudwatch:namespace = CloudWatchSynthetics`.
- **[Recommended]** Set `ActiveTracing=true` for X-Ray correlation and configure `success-retention-period-in-days` / S3 Lifecycle expiration to avoid storing stale HAR/screenshot data forever.
- **[Recommended]** Protect sensitive operational dashboards with IAM/SSO access control instead of anonymous public dashboard links.
- **[Optional]** Deploy VPC-attached Canaries in Private Subnets to monitor internal microservice endpoints with zero public exposure.
- **[Competition-Specific]** For `District M2 B27`, confirm Canary captures **Screenshots + HAR files + X-Ray Traces**, triggers a CloudWatch Alarm (`SuccessPercent < 100`, `--treat-missing-data breaching`) -> SNS, and runs at `5-minute` cadence (not `1-minute`) to preserve `[CR]` cost efficiency.

---

## 9. Monitoring

Track both your application journeys and Canary health itself:
- **`CloudWatchSynthetics` Namespace Metrics (`Dimension: CanaryName`)**:
  - **`SuccessPercent`**: Percentage of passed runs (`0%` or `100%` per run). Alarm `< 100` with `--treat-missing-data breaching`.
  - **`Duration`**: Total milliseconds taken by the headless Chromium workflow—alarm on p95 creep (`> 10000 ms`) before full timeouts occur!
  - **`Failed`** / **`Failed requests`** / **`4xx`** / **`5xx`** HTTP counts captured inside HAR network waterfalls.
- **Canary Underlying Lambda Metrics (`AWS/Lambda`, `FunctionName: cwsyn-<name>-...`)**: Track `Errors` and `Throttles` if script execution itself fails to initialize.
- **CloudTrail Events**: Audit `PutDashboard`, `DeleteDashboards`, `CreateCanary`, `StopCanary`, and `DeleteCanary`.

---

## 10. Verification

### Console Checks
1. **CloudWatch -> Dashboards -> `Prod-Operations`**: All 5 widgets render cleanly (`ALB 5XX`, `Canary Success%`, `Alarm Status`, `Logs Insights`, `Markdown Runbook`) with no red `"Invalid dimension"` or `"Error querying logs"` banners.
2. **CloudWatch -> Synthetics Canaries -> `prod-checkout-journey`**: Status **`Running`**, **Last run** **`Passed`**, and clicking the latest run displays **Screenshots** (PNG rendered), **HAR file** (HTTP waterfall JSON), **Logs**, and **Traces** (clickable X-Ray trace ID)!

### CLI Verification Commands
```bash
# 1. Verify Dashboard JSON exists and loads cleanly
aws cloudwatch list-dashboards --region us-east-1 --output table
aws cloudwatch get-dashboard --dashboard-name "Prod-Operations" --region us-east-1 --query 'DashboardArn'

# 2. Verify Synthetics Canary status, X-Ray ActiveTracing, and latest run outcome
aws synthetics get-canary --name "prod-checkout-journey" --region us-east-1 \
  --query 'Canary.{Name:Name,State:Status.State,Runtime:RuntimeVersion,ActiveTracing:RunConfig.ActiveTracing,ArtifactBucket:ArtifactS3Location}'

aws synthetics get-canary-runs --name "prod-checkout-journey" --max-results 3 --region us-east-1 \
  --query 'CanaryRuns[*].{RunId:Id,State:Status.State,Reason:Status.StateReason,Artifact:ArtifactS3Location}' --output table

# 3. Verify Screenshots + HAR files landed in S3 artifact bucket
aws s3 ls "s3://${CANARY_BUCKET}/canary/us-east-1/${CANARY_NAME}/" --recursive
```
- **Failure Indicators**: `Status.State` stuck in `ERROR` or `FAILED`; `ActiveTracing: false`; S3 bucket missing `.png` and `.har` artifacts; Dashboard widget displaying empty graphs.

---

## 11. Troubleshooting

### Issue 1: Synthetics Canary Fails with `AccessDenied` Writing Screenshots / HARs to S3
- **Symptom**: `get-canary-runs` reports `FAILED` with `AccessDenied: Access Denied` when uploading artifacts.
- **Diagnosis**: Canary Execution Role lacks `s3:PutObject` or `s3:GetBucketLocation` on the exact bucket/prefix, OR S3 KMS key policy rejects the Canary role.
- **Diagnostic Commands**:
  ```bash
  aws synthetics get-canary-runs --name "$CANARY_NAME" --max-results 1 --region us-east-1 --query 'CanaryRuns[0].Status'
  aws iam get-role-policy --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}" --policy-name "CanaryLeastPrivilegePolicy"
  ```
- **Root Cause**: Missing `s3:GetBucketLocation` on the bucket ARN itself (not `/*`!) or missing `kms:GenerateDataKey` if bucket uses SSE-KMS.
- **Fix**: Grant `s3:GetBucketLocation` on `arn:aws:s3:::<BUCKET>` + `s3:PutObject`/`GetObject` on `arn:aws:s3:::<BUCKET>/*` (plus KMS permissions if SSE-KMS), then wait or run `start-canary`.
- **Verification**: Next Canary run transitions to `PASSED` and `.png` + `.har` files appear in S3.

### Issue 2: VPC-Attached Canary Times Out (`Task timed out after 60.00 seconds`)
- **Symptom**: Canary placed inside Private Subnets to probe an internal ALB hangs at initialization or cannot report metrics/artifacts.
- **Diagnosis**: Even though the target URL is internal, the Canary runtime **MUST still reach AWS APIs** (`s3`, `logs`, `monitoring`, `xray`) over HTTPS `443`!
- **Diagnostic Commands**:
  ```bash
  aws synthetics get-canary --name "$CANARY_NAME" --region us-east-1 --query 'Canary.VpcConfig'
  aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<SUBNET_ID> --region us-east-1
  ```
- **Root Cause**: Private Subnet lacks a **NAT Gateway** route (`0.0.0.0/0 -> nat-...`) AND lacks **VPC Endpoints** (`S3 Gateway` + `logs`/`monitoring`/`xray` Interface Endpoints), or Canary SG blocks outbound `443`.
- **Fix**: Ensure Canary SG allows outbound TCP `443` and Private Subnet routes through NAT Gateway (or deploy S3 Gateway + CloudWatch/X-Ray Interface Endpoints).
- **Verification**: Execution finishes in `< 10s` with `PASSED` status and full S3/Logs output.

### Issue 3: Dashboard Widget Shows `"No data available"` While Metrics Exist
- **Symptom**: `Prod-Operations` renders empty lines even though `aws cloudwatch list-metrics` shows healthy ALB/Canary metrics.
- **Diagnosis**: Dashboard widget JSON specifies wrong `region` (`us-west-2` instead of `us-east-1`), wrong metric `Dimensions`, or invalid shorthand `.` inheritance across rows.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-dashboard --dashboard-name "Prod-Operations" --region us-east-1 --output text
  ```
- **Root Cause**: In CloudWatch Dashboard JSON `metrics` arrays, `"."` inherits the value from the **previous row** at the same index—if an earlier row had different dimensions or fewer columns, `.` resolves to the wrong string! Also, check `"region": "us-east-1"` inside widget `properties`.
- **Fix**: Replace shorthand `"."` with explicit `Namespace`, `MetricName`, and exact `Name`/`Value` pairs verified via `list-metrics`, and re-upload via `put-dashboard`.
- **Verification**: `get-dashboard` shows clean explicit dimensions and widgets populate immediately in Console.

### Issue 4: Synthetics Canary Triggers Huge Monthly Cost Spike (`[CR]` Cost Penalty)
- **Symptom**: CloudWatch Synthetics charges exceed `$50+/month` per canary in Cost Explorer or destroy WSC2024 `[CR]` cost ratio.
- **Diagnosis**: Canary created with `rate(1 minute)` (`43,200 runs/month × $0.0012 = $51.84/mo` per canary + Lambda/S3 artifact PUTs) or multiple multi-step canaries running every minute.
- **Diagnostic Commands**:
  ```bash
  aws synthetics describe-canaries --region us-east-1 --query 'Canaries[*].{Name:Name,Schedule:Schedule.Expression,State:Status.State}' --output table
  ```
- **Root Cause**: Overly aggressive `1-minute` synthetic browser execution frequency + `Never expire` S3 artifact storage.
- **Fix**: Update schedule (`aws synthetics update-canary --schedule Expression="rate(5 minutes)"` or `rate(15 minutes)` — drops cost `80%–93%`!) and enforce 7–14 day S3 artifact lifecycle expiration.
- **Verification**: `describe-canaries` confirms `rate(5 minutes)` and S3 lifecycle rule removes older PNG/HAR objects.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **CloudWatch Dashboards**: First **3 dashboards** (up to 50 metrics total) **FREE/month**; additional dashboards **`$3.00 / dashboard / month`**.
- **CloudWatch Synthetics Canaries**: First **100 canary runs/month** free tier; then **`$0.0012 / canary run`** (plus negligible underlying S3 artifact storage and X-Ray traces if beyond 100k traces).
  - *Math Check*:
    - `rate(1 minute)` = `43,200` runs/month = **`$51.84 / month`** per canary!
    - `rate(5 minutes)` = `8,640` runs/month = **`$10.37 / month`** per canary!
    - `rate(15 minutes)` = `2,880` runs/month = **`$3.46 / month`** per canary!

### Cost Optimization Best Practices
1. Keep **Dashboard count `<= 3`** in small/competition accounts to stay inside the Free Tier (`$0/mo`) using clean multi-widget rows instead of creating 10 tiny separate dashboards.
2. Run Synthetics Canaries at **`rate(5 minutes)`** or **`rate(15 minutes)`** unless strict SLA requires 1-minute probing, and **stop** dev/staging canaries outside working hours (`stop-canary`).
3. Always configure `success-retention-period-in-days 7` and an **S3 Lifecycle Rule** expiring old `.png` and `.har` artifacts!

### Safe Dependency-Ordered Cleanup
```bash
aws synthetics stop-canary --name "$CANARY_NAME" --region us-east-1
sleep 10
aws synthetics delete-canary --name "$CANARY_NAME" --delete-lambda --region us-east-1
aws cloudwatch delete-alarms --alarm-names "Canary-CheckoutJourney-Failed" --region us-east-1
aws cloudwatch delete-dashboards --dashboard-names "$DASHBOARD_NAME" --region us-east-1
aws iam delete-role-policy --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}" --policy-name "CanaryLeastPrivilegePolicy"
aws iam delete-role --role-name "CloudWatchSyntheticsExecRole-${CANARY_NAME}"
aws s3 rb "s3://${CANARY_BUCKET}" --force --region us-east-1
```

---

## 13. Competition Quick Notes

- **`District M2 B27` (Intermittent Broken User Journeys)**: Always choose **CloudWatch Synthetics Canaries**! Required architecture points:
  1. Scheduled headless Chromium journey (`syn-nodejs-puppeteer-*` / Playwright / Selenium).
  2. Captures **Screenshots** + **HAR waterfall files** in encrypted private S3 bucket (`SSE-S3`/`SSE-KMS` + Lifecycle).
  3. Enables **AWS X-Ray Active Tracing (`ActiveTracing=true`)** for end-to-end trace links across Edge -> Compute -> DB.
  4. Attaches CloudWatch Alarm on `SuccessPercent < 100` (`--treat-missing-data breaching`) -> SNS + Runbook!
- **`District M2 B06` & `State M1 S1-06`**: Embed your **CloudWatch Dashboard URL** (`https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=...`) directly inside every critical Alarm's description!
- **Dashboard Free Tier (`<= 3` Dashboards)**: Consolidate ALB, ECS/EC2, RDS, SQS, Canary, and Logs Insights widgets into `1–2` rich JSON dashboards (`put-dashboard`) to protect WSC2024's `[CR]` cost ratio (`$0.00` vs `$3.00+`).
- **Rapid CLI One-Liners**:
  ```bash
  aws cloudwatch list-dashboards --region us-east-1 --output table
  aws synthetics describe-runtime-versions --region us-east-1 --output table
  aws synthetics get-canary-runs --name "<CANARY_NAME>" --max-results 5 --region us-east-1 --output table
  ```

---

## 14. Official References

- [Using Amazon CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
- [CloudWatch Dashboard Body Structure and Syntax (JSON Reference)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/CloudWatch-Dashboard-Body-Structure.html)
- [Using Synthetic Monitoring (CloudWatch Synthetics Canaries)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)
- [CloudWatch Synthetics Runtime Versions (Node.js Puppeteer)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Library_nodejs_puppeteer.html)
- [Integrating CloudWatch Synthetics with AWS X-Ray Traces](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_XRay.html)
- [AWS CLI v2 Synthetics & CloudWatch Dashboards Reference](https://docs.aws.amazon.com/cli/latest/reference/synthetics/index.html)
