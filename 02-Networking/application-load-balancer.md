# Application Load Balancer (ALB)

## 1. Introduction

An **AWS Application Load Balancer (ALB)** is a Layer 7 (HTTP/HTTPS) Elastic Load Balancer engineered for modern web applications, microservices, REST/GraphQL APIs, and containerized workloads (Amazon ECS / Amazon EKS). Operating at OSI Layer 7, an ALB inspects incoming HTTP headers, hostnames, URL paths, query strings, HTTP methods, and cookies to intelligently route each request to different back-end Target Groups (`instance`, `ip`, or `lambda`), terminate TLS certificates using AWS Certificate Manager (ACM), enforce AWS WAF rules, and emit granular per-request access logs to Amazon S3.

### Real-World & Competition Use Cases
- **Multi-Service Microservice Routing**: Route `api.example.com/v1/*` to an ECS Fargate `ip` Target Group, `api.example.com/admin/*` to an EC2 `instance` Target Group, and `/health` to a Lambda or dedicated health endpoint on a **single ALB** (saving `$16.20/month` per eliminated extra ALB!).
- **WSC2024 TP53 Day 2 Web Service (`stub1.zip` on ECS Fargate)**: Expose the Blood Pressure IoT web service behind an ALB in `us-east-1` with **ALB Access Logs enabled to S3 (`B2`: 1.00 mark)**, **AWS WAF (`C1`/`C2`)**, **CloudFront**, and **CloudWatch 5XX Alarms (`D2`: 1.00 mark)**.
- **Actionable Operations Alerting (`District M2 B06` & `State M1 S1-06`)**: Alert on ALB `5XX` error count/rate via CloudWatch Alarms -> deduplicated SNS topic (Email + ChatOps) carrying Runbook and Dashboard links.
- **Stateless Horizontal Scaling (`District M2 B12` & `State M1 S1-12`)**: Keep ALB & web compute tiers completely stateless by **avoiding sticky sessions** and externalizing session data to ElastiCache (Redis) or DynamoDB.

### Advantages & Disadvantages
- **Advantages**: Rich L7 content-based routing; native TLS/SNI offload via free ACM public certs; direct AWS WAF attachment; zero-cost cross-zone load balancing; native WebSockets, HTTP/2, and gRPC support; per-request S3 access logging; security group SG-to-SG chaining.
- **Disadvantages**: Does **not** provide static IP addresses (use NLB -> `alb` target or AWS Global Accelerator if IP allowlisting is required); operates strictly on HTTP/HTTPS (no raw TCP/UDP — use [NLB](./network-load-balancer.md) instead); adds ~1–3 ms L7 proxy parsing latency compared to NLB.

### When to Use vs. When NOT to Use
- **Use ALB** for all HTTP/HTTPS web apps, ECS Fargate / EKS Ingress services, host/path-based microservice routing, OIDC/Cognito user authentication at the edge, or when AWS WAF + S3 Access Logs are required.
- **Do NOT use ALB** for non-HTTP protocols (SMTP, MQTT, raw TCP/UDP, PostgreSQL/MySQL), static public IP requirements without NLB/Global Accelerator, or APIs needing API Keys, Usage Plans, and per-client request throttling (use [Amazon API Gateway](../08-Application-Integration/amazon-api-gateway.md) instead).

---

## 2. Architecture

An internet-facing ALB deploys managed Layer 7 reverse-proxy nodes inside **≥2 Public Subnets** across distinct Availability Zones. Clients connect via DNS to the ALB's public ENIs; the ALB terminates TLS, enforces WAF rules, evaluates Listener Rules in strict ascending priority order, injects `X-Forwarded-*` headers, and opens separate backend connections to healthy targets in Private Subnets.

```mermaid
flowchart LR
    Client["Internet Client"] -->|"HTTPS 443"| IGW["Internet Gateway"]
    IGW -->|"Public Subnet ENIs (AZ-a / AZ-b)"| ALB["Application Load Balancer (L7)"]
    ALB ---|"Inspects L7 Requests"| WAF["AWS WAF v2 Web ACL"]
    ALB -->|"Writes Per-Request Logs (PutObject)"| S3Logs["Amazon S3 Access Logs Bucket (SSE-S3)"]
    ALB -->|"Emits 5XX & Latency Metrics"| CW["CloudWatch Alarm -> SNS Topic"]
    ALB -->|"HTTP:80 -> 301 Redirect HTTPS:443"| ALB
    ALB -->|"Rule Priority 10: /api/*"| TG_ECS["Target Group (type: ip) -> ECS Fargate"]
    ALB -->|"Rule Priority 20: /legacy/*"| TG_EC2["Target Group (type: instance) -> EC2 ASG"]
    ALB -->|"Default Rule: Fixed 404 or Fallback"| TG_Def["Default Target Group / 404 Response"]
```

### Internal Data Flow & Headers
1. **Listener & Priority Rule Evaluation**:
   - Each Listener binds a Port + Protocol (`HTTP:80`, `HTTPS:443`).
   - Rules are evaluated from lowest priority number (`1`) to highest (`50000`), ending with the mandatory **Default Rule** (`last`).
   - First matching rule wins (forward to Target Group / weighted split across multiple Target Groups, redirect `301`/`302`, or return fixed-response `200`/`403`/`404`).
2. **TLS Termination & Proxy Headers**:
   - On `HTTPS:443`, ALB decrypts TLS using an ACM certificate (supporting SNI for multiple domain certs on one listener) and forwards plain HTTP (or re-encrypted HTTPS) to backend targets.
   - Because ALB initiates a brand-new TCP connection to the target, the target sees the **ALB node's private IP** as the TCP source IP. ALB preserves original client metadata in HTTP headers:
     - `X-Forwarded-For`: Original client IP (appended).
     - `X-Forwarded-Proto`: `https` (or `http`).
     - `X-Forwarded-Port`: `443` (or `80`).
     - `X-Amzn-Trace-Id`: Distributed tracing correlation header.
3. **Sticky Sessions Warning (`District M2 B12` & `State M1 S1-12`)**:
   - ALB supports `lb_cookie` (`AWSALB`, duration-based) and `app_cookie` (`AWSALBAPP`).
   - **Why Stickiness Is an Anti-Pattern**: Sticky sessions pin all requests from a user's browser to one specific EC2/ECS task. When Auto Scaling adds new instances, old users stay stuck on overloaded existing nodes (uneven load!). When rolling updates or AZ failures occur, pinned targets drain/die and users immediately lose carts/auth sessions!
   - **Well-Architected Fix**: **Disable stickiness (`stickiness.enabled=false`)** and externalize session state to **Amazon ElastiCache (Redis)** or **Amazon DynamoDB** so any healthy target can serve any request seamlessly.

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - Role (`LabRole` / `HengHaTeamRole`) must permit `elasticloadbalancing:*`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `acm:ListCertificates` (or `RequestCertificate`), `wafv2:AssociateWebACL`, `s3:CreateBucket` / `PutBucketPolicy`, and `cloudwatch:PutMetricAlarm`.
2. **Default Region**: Strictly **`us-east-1`** (`--region us-east-1`).
3. **Networking Dependencies**:
   - VPC with ≥2 **Public Subnets** across distinct AZs (`us-east-1a`, `us-east-1b`) whose Route Table points `0.0.0.0/0 -> igw-<id>` (for internet-facing ALBs), plus ≥2 Private App Subnets for targets.
   - Existing ACM TLS certificate in `us-east-1` (for `HTTPS:443` listeners; self-signed cert imported into ACM works only for internal/test labs when no custom public domain exists).
   - Chained Security Groups: `ALB-SG` (inbound `443`/`80` from `0.0.0.0/0` or CloudFront Prefix List) -> `Target-SG` (inbound `<APP_PORT>` strictly from `ALB-SG`).

---

## 4. AWS Console: Complete Implementation

### Task A: Create ALB, Listeners (`80` -> `443` Redirect + Host/Path Rules), and Target Groups

1. Open AWS Console in **`US East (N. Virginia) us-east-1`** -> search **`EC2`** -> left menu **Load Balancing** -> **Load Balancers** -> **Create load balancer**.
2. Click **Create** under **Application Load Balancer**.
3. **Basic configuration**:
   - **Load balancer name**: `prod-web-alb` (max 32 chars, alphanumeric + hyphens).
   - **Scheme**: **Internet-facing** (public DNS + public IPs in Public Subnets) or **Internal** (private IPs only).
   - **IP address type**: `IPv4` (or `Dualstack`).
4. **Network mapping**:
   - **VPC**: Select `prod-vpc`.
   - **Availability Zones and subnets**: Check **`us-east-1a`** -> choose `prod-public-1a`; check **`us-east-1b`** -> choose `prod-public-1b`. *Never place an internet-facing ALB in private subnets without an IGW route!*
5. **Security groups**:
   - Remove the `default` SG and select **`ALB-SG`** (Inbound TCP `443` and `80` from `0.0.0.0/0`, Outbound TCP `8080` to `App-SG`).
6. **Listeners and routing**:
   - Listener 1: Protocol **`HTTPS`**, Port **`443`**, Default action: **Forward to target group** -> select `fargate-app-tg` (or `ec2-app-tg`).
   - **Secure listener settings**: Security policy **`ELBSecurityPolicy-TLS13-1-2-2021-06`**, Default SSL/TLS certificate: **From ACM** -> pick your `us-east-1` cert.
   - Click **Add listener**: Protocol **`HTTP`**, Port **`80`**, Default action: **Redirect to URL** -> `HTTPS`, Port `443`, Status code **`301 - Permanently moved`**.
7. **Tags & Review**: Add tags `Name=prod-web-alb`, `env=production`, `owner=<competitor-id>` -> click **Create load balancer**.
8. **Add Path/Host Routing Rules**:
   - Open `prod-web-alb` -> **Listeners and rules** tab -> click **`HTTPS:443`** -> **Add rule**.
   - **Condition**: **Add condition** -> **Path** `/api/v1/*` (and/or **Host header** `api.example.com`).
   - **Action**: **Forward to target group** -> `api-tg`. Set **Priority**: `10` -> **Create**.

### Task B: Enable ALB Access Logs to Amazon S3 (`WSC2024 Day 2` B2 1.00-Mark Check)

1. Open **Amazon S3** -> **Create bucket** in **`us-east-1`**:
   - **Bucket name**: `prod-alb-access-logs-<account-id>` (globally unique).
   - **Block Public Access**: Keep **Block all public access ON**.
   - **Default encryption**: **Server-side encryption with Amazon S3 managed keys (`SSE-S3`)** — *CRITICAL: Do NOT select SSE-KMS! ALB Access Logs only support `SSE-S3`!*
   - **Bucket Versioning**: **Enable** + add Lifecycle rule expiring/transitioning logs after 30 days (for WSC2024 sustainability/cost compliance).
2. Open the bucket -> **Permissions** tab -> **Bucket policy** -> **Edit** and paste the `us-east-1` ELB Regional Service Account (`127311923021`) policy:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "ALBAccessLogsPutObjectUsEast1",
         "Effect": "Allow",
         "Principal": {
           "AWS": "arn:aws:iam::127311923021:root"
         },
         "Action": "s3:PutObject",
         "Resource": "arn:aws:s3:::prod-alb-access-logs-<ACCOUNT_ID>/alb-logs/AWSLogs/<ACCOUNT_ID>/*"
       }
     ]
   }
   ```
   *(Note: If you also enable ALB **Connection Logs** [mTLS troubleshooting], add a second statement granting `delivery.logs.amazonaws.com` `s3:PutObject` scoped with `aws:SourceAccount` and `aws:SourceArn`.)*
3. Return to **EC2 -> Load Balancers -> `prod-web-alb`** -> **Attributes** tab -> **Edit**:
   - **Deletion protection**: **Enable** (`ON`).
   - Scroll to **Monitoring** -> **Access logs**: Toggle **Enable**.
   - **S3 URI**: `s3://prod-alb-access-logs-<ACCOUNT_ID>/alb-logs`. *(Do NOT append `/AWSLogs/...`; ALB appends that automatically!)*
   - Click **Save changes** (AWS immediately writes an `ELBAccessLogTestFile` to S3 to validate permissions—if the bucket policy or KMS encryption is invalid, the console throws an immediate error!).

### Task C: Create Actionable CloudWatch 5XX Alarm -> SNS (`District M2 B06` / `State M1 S1-06`) & Attach WAF

1. **SNS**: Open **Amazon SNS** (`us-east-1`) -> **Topics** -> **Create topic** (`Standard`, name `alb-ops-alerts`) -> **Create subscription** (Protocol `Email` -> confirm email; optionally add a Lambda/ChatOps subscription for Slack/Teams).
2. **CloudWatch**: Open **CloudWatch** (`us-east-1`) -> **Alarms** -> **All alarms** -> **Create alarm** -> **Select metric** -> **ApplicationELB** -> **Per AppELB Metrics** -> choose **`HTTPCode_ELB_5XX_Count`** (or create a Metric Math expression combining `HTTPCode_ELB_5XX_Count + HTTPCode_Target_5XX_Count` divided by `RequestCount * 100` for `% 5XX Error Rate`!).
   - **Statistic**: `Sum` (for count) or `Average` (for % rate), **Period**: `1 minute`, **Threshold**: `> 5` (or `> 1%`) for `2 out of 2` datapoints.
   - **Treat missing data as**: **`notBreaching`** *(prevents noisy false alarms during zero-traffic night windows!)*.
   - **Alarm description**: Include actionable **Runbook URL** and **CloudWatch Dashboard URL** (`District M2 B06`).
   - **Notification**: Send to `alb-ops-alerts` SNS topic.
3. **WAF**: Open **AWS WAF & Shield** (`us-east-1`) -> **Web ACLs** -> **Create web ACL** (Resource type: **Regional resources**, Associated AWS resources -> **Add AWS resources** -> select `prod-web-alb`), add **AWS Managed Rules** (`AWSManagedRulesCommonRuleSet`, `AWSManagedRulesSQLiRuleSet`), and save.

---

## 5. AWS CLI: Complete Implementation

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
VPC_ID="<YOUR_VPC_ID>"
PUB_SUB_A="<PUBLIC_SUBNET_A_ID>"
PUB_SUB_B="<PUBLIC_SUBNET_B_ID>"
ACM_CERT_ARN="<ACM_CERT_ARN_IN_US_EAST_1>"
```

### Step 1: Create Chained Security Groups (`ALB-SG` -> `App-SG`)

```bash
ALB_SG=$(aws ec2 create-security-group \
  --group-name prod-alb-sg \
  --description "Allow HTTPS/HTTP inbound to ALB" \
  --vpc-id "$VPC_ID" --region $AWS_REGION \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" --protocol tcp --port 443 --cidr 0.0.0.0/0 --region $AWS_REGION
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" --protocol tcp --port 80 --cidr 0.0.0.0/0 --region $AWS_REGION

# App-SG allows port 8080 ONLY from ALB-SG (zero 0.0.0.0/0 exposure!)
APP_SG=$(aws ec2 create-security-group \
  --group-name prod-app-sg \
  --description "Allow app traffic strictly from ALB" \
  --vpc-id "$VPC_ID" --region $AWS_REGION \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" --protocol tcp --port 8080 --source-group "$ALB_SG" --region $AWS_REGION
```

### Step 2: Create ALB & Target Groups (With Stickiness Explicitly Disabled)

```bash
# Create Primary Target Group (ensure stickiness stays disabled)
TG_WEB_ARN=$(aws elbv2 create-target-group \
  --name "prod-web-tg" \
  --protocol HTTP --port 8080 \
  --vpc-id "$VPC_ID" --target-type ip \
  --health-check-path "/health" --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 --unhealthy-threshold-count 2 \
  --region $AWS_REGION \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Ensure stickiness is disabled (stateless best practice per B12 / S1-12) and fast drain
aws elbv2 modify-target-group-attributes \
  --target-group-arn "$TG_WEB_ARN" \
  --attributes \
    Key=stickiness.enabled,Value=false \
    Key=deregistration_delay.timeout_seconds,Value=30 \
  --region $AWS_REGION

# Create Application Load Balancer
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name "prod-web-alb" \
  --type application \
  --scheme internet-facing \
  --ip-address-type ipv4 \
  --subnets "$PUB_SUB_A" "$PUB_SUB_B" \
  --security-groups "$ALB_SG" \
  --tags Key=Name,Value=prod-web-alb Key=env,Value=competition \
  --region $AWS_REGION \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" --region $AWS_REGION --query 'LoadBalancers[0].DNSName' --output text)
echo "ALB_ARN=$ALB_ARN"
echo "ALB_DNS=$ALB_DNS"
```
- **Capture**: `$ALB_ARN`, `$ALB_DNS`, `$TG_WEB_ARN`.

### Step 3: Create Listeners (`HTTPS:443` + `HTTP:80` Redirect) & Path/Host Rules

```bash
# 3A. HTTPS:443 Listener with ACM Cert & TLS 1.3 Policy
HTTPS_LISTENER_ARN=$(aws elbv2 create-listener \
  --load-balancer-arn "$ALB_ARN" \
  --protocol HTTPS --port 443 \
  --ssl-policy "ELBSecurityPolicy-TLS13-1-2-2021-06" \
  --certificates CertificateArn="$ACM_CERT_ARN" \
  --default-actions Type=forward,TargetGroupArn="$TG_WEB_ARN" \
  --region $AWS_REGION \
  --query 'Listeners[0].ListenerArn' --output text)

# 3B. HTTP:80 Listener permanently redirecting (301) to HTTPS:443
HTTP_LISTENER_ARN=$(aws elbv2 create-listener \
  --load-balancer-arn "$ALB_ARN" \
  --protocol HTTP --port 80 \
  --default-actions 'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}' \
  --region $AWS_REGION \
  --query 'Listeners[0].ListenerArn' --output text)

# 3C. Add L7 Path + Host Routing Rule (Priority 10)
API_TG_ARN="<API_TARGET_GROUP_ARN>"
aws elbv2 create-rule \
  --listener-arn "$HTTPS_LISTENER_ARN" \
  --priority 10 \
  --conditions 'Field=host-header,Values=api.example.com' 'Field=path-pattern,Values=/api/v1/*' \
  --actions Type=forward,TargetGroupArn="$API_TG_ARN" \
  --region $AWS_REGION
```

### Step 4: Configure S3 Access Logs Bucket & Enable ALB Access Logs (`WSC2024 Day 2` B2)

```bash
LOG_BUCKET="prod-alb-access-logs-${ACCOUNT_ID}"
LOG_PREFIX="alb-logs"

# 4A. Create S3 bucket in us-east-1 with SSE-S3 (NOT KMS!), BPA ON, and Versioning
aws s3api create-bucket --bucket "$LOG_BUCKET" --region $AWS_REGION
aws s3api put-public-access-block --bucket "$LOG_BUCKET" \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --region $AWS_REGION
aws s3api put-bucket-encryption --bucket "$LOG_BUCKET" \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}' \
  --region $AWS_REGION
aws s3api put-bucket-versioning --bucket "$LOG_BUCKET" --versioning-configuration Status=Enabled --region $AWS_REGION

# 4B. Apply us-east-1 ELB Regional Service Account (127311923021) Bucket Policy
cat <<EOF > alb-log-bucket-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ALBAccessLogsUsEast1",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::127311923021:root"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${LOG_BUCKET}/${LOG_PREFIX}/AWSLogs/${ACCOUNT_ID}/*"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$LOG_BUCKET" --policy file://alb-log-bucket-policy.json --region $AWS_REGION

# 4C. Enable ALB Access Logs + Deletion Protection + Drop Invalid Headers
aws elbv2 modify-load-balancer-attributes \
  --load-balancer-arn "$ALB_ARN" \
  --attributes \
    Key=access_logs.s3.enabled,Value=true \
    Key=access_logs.s3.bucket,Value="$LOG_BUCKET" \
    Key=access_logs.s3.prefix,Value="$LOG_PREFIX" \
    Key=deletion_protection.enabled,Value=true \
    Key=routing.http.drop_invalid_header_fields.enabled,Value=true \
  --region $AWS_REGION
```
- **What it does**: Creates a hardened SSE-S3 bucket, grants the `us-east-1` ELB log delivery account (`127311923021`) `s3:PutObject`, enables ALB access logs (`ELBAccessLogTestFile` immediately lands in S3!), enables deletion protection, and strips malformed HTTP headers (`drop_invalid_header_fields`).

### Step 5: Create Actionable CloudWatch 5XX Alarm -> SNS (`District M2 B06` / `State M1 S1-06`) & Attach WAF

```bash
SNS_ARN=$(aws sns create-topic --name "alb-ops-alerts" --region $AWS_REGION --query 'TopicArn' --output text)
aws sns subscribe --topic-arn "$SNS_ARN" --protocol email --notification-endpoint "ops-team@example.com" --region $AWS_REGION

# Extract ALB dimension string (format: app/<name>/<id>)
ALB_DIM=$(echo "$ALB_ARN" | awk -F'loadbalancer/' '{print $2}')

aws cloudwatch put-metric-alarm \
  --region $AWS_REGION \
  --alarm-name "ALB-5XX-Actionable-Alert" \
  --alarm-description "CRITICAL: ALB 5XX errors detected. Runbook: https://wiki.corp.internal/runbooks/alb-5xx | Dashboard: https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards:name=Prod-ALB" \
  --namespace "AWS/ApplicationELB" \
  --metric-name "HTTPCode_ELB_5XX_Count" \
  --dimensions Name=LoadBalancer,Value="$ALB_DIM" \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_ARN" \
  --ok-actions "$SNS_ARN"

# Attach Regional AWS WAF v2 Web ACL
aws wafv2 associate-web-acl \
  --web-acl-arn "<REGIONAL_WAF_ACL_ARN>" \
  --resource-arn "$ALB_ARN" \
  --region $AWS_REGION
```

### Step 6: Verification & Cleanup

```bash
aws elbv2 describe-load-balancer-attributes --load-balancer-arn "$ALB_ARN" --region $AWS_REGION --output table
aws s3 ls "s3://${LOG_BUCKET}/${LOG_PREFIX}/AWSLogs/${ACCOUNT_ID}/" --recursive

# Cleanup (must disable deletion protection and disassociate WAF first!)
aws wafv2 disassociate-web-acl --resource-arn "$ALB_ARN" --region $AWS_REGION
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" --attributes Key=deletion_protection.enabled,Value=false --region $AWS_REGION
aws elbv2 delete-load-balancer --load-balancer-arn "$ALB_ARN" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

- **ALB Load Balancer**: Continuously managed Layer 7 proxy cluster (`provisioning` -> `active` -> `active_impaired`). **Cannot be started/stopped on demand**; billed hourly until deleted. AWS automatically scales ALB capacity units (LCUs) seamlessly in response to traffic surges (and supports Capacity Unit Reservation for planned massive spikes).
- **Listeners & Rules**: Active immediately upon creation; can be updated dynamically (`modify-listener`, `modify-rule`, `set-rule-priorities`) with zero dropped connections on untouched rules.
- **Access Logs & WAF**: Can be toggled dynamically via `modify-load-balancer-attributes` and `associate-web-acl` / `disassociate-web-acl` without restarting the ALB.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    User["Clients"] -->|"HTTPS 443"| CF["Amazon CloudFront + WAF"]
    CF -->|"Origin Request (CF Prefix List + X-Origin-Verify)"| ALB["ALB (Public Subnets)"]
    ALB -->|"L7 Forward (HTTP 8080)"| ECS["ECS Fargate Service (Private Subnets)"]
    ECS <-->|"Externalized Sessions"| Redis["Amazon ElastiCache Redis / DynamoDB"]
    ALB -->|"Access Logs"| S3["S3 Log Bucket (127311923021)"]
    ALB -->|"5XX Metric"| CW["CloudWatch Alarm -> SNS"]
```

### Integration 1: CloudFront -> ALB (Origin Lockdown via Managed Prefix List + Custom Header)
- **Source -> Destination**: [Amazon CloudFront](../12-Other-Important-Services/amazon-cloudfront.md) -> ALB (`HTTPS:443`).
- **Purpose**: Cache static responses at Edge Locations, terminate edge WAF/Shield Advanced, and prevent attackers from bypassing CloudFront to hit the ALB directly (`WSC2024 Day 2`).
- **Network / Security**:
  1. Replace `0.0.0.0/0` on `ALB-SG` port `443` with AWS Managed Prefix List **`com.amazonaws.global.cloudfront.origin-facing`** (lookup Prefix List ID via `aws ec2 describe-managed-prefix-lists --region us-east-1`).
  2. Configure CloudFront Origin Custom Header `X-Origin-Verify: <RandomSecret>` AND add an ALB Listener Rule checking HTTP header `X-Origin-Verify` equals `<RandomSecret>` before forwarding (Default Rule returns `403 Forbidden`)!
- **Troubleshooting**: If CloudFront gets `502` from ALB, verify ALB ACM certificate covers the CloudFront origin domain name AND `ALB-SG` allows the CloudFront Managed Prefix List!

### Integration 2: ALB -> ECS Fargate + Externalized Session Store (`District M2 B12` / `State M1 S1-12`)
- **Source -> Destination**: ALB -> [ECS Fargate](../09-Containers-and-Kubernetes/ecs-fargate.md) (`ip` Target Group) <-> [ElastiCache Redis](../05-Database/amazon-elasticache.md) / [DynamoDB](../05-Database/amazon-dynamodb.md).
- **Purpose**: Achieve true zero-downtime rolling updates and horizontal autoscaling (`Tasks >= 2`) without sticky sessions.
- **Configuration**: Disable ALB stickiness (`stickiness.enabled=false`); store session tokens in ElastiCache Redis or DynamoDB TTL table; verify rolling restart (`aws ecs update-service --force-new-deployment`) causes zero user logouts!

### Integration 3: ALB -> S3 Access Logs -> Athena Analytics
- **Source -> Destination**: ALB -> [Amazon S3](../04-Storage/amazon-s3.md) -> [Amazon Athena](../11-Data-Analytics/amazon-athena.md).
- **Purpose**: Query gzipped ALB access logs (`client_ip`, `target_processing_time`, `elb_status_code`, `target_status_code`, `request_url`) using SQL during incident investigation without managing ELK clusters.

---

## 8. Security and Encryption

- **TLS Offload & Policies**: Enforce HTTPS (`443`) using ACM certificates and `ELBSecurityPolicy-TLS13-1-2-2021-06` (disables weak TLS 1.0/1.1 and RC4/3DES ciphers). Redirect all port `80` HTTP traffic to `HTTPS:443` with `301`.
- **HTTP Header Hygiene**: Enable `routing.http.drop_invalid_header_fields.enabled=true` and `routing.http.desync_mitigation_mode=defensive` (or `strictest`) to prevent HTTP request smuggling.
- **S3 Access Log Bucket Security**: Enforce `Block Public Access ON` and `SSE-S3` (`AES256`) default encryption. **Never disable Block Public Access** on the log bucket, and **never configure SSE-KMS** on ALB access log buckets (ALB access logs only write with `SSE-S3`).
- **WAF Attachment**: Attach a Regional `AWS WAF v2` Web ACL with `AWSManagedRulesCommonRuleSet`, `AWSManagedRulesSQLiRuleSet`, and Rate-Based Rules.
- **Target Isolation**: Target SGs accept traffic **only from `ALB-SG`**.

### Security Checklist
- **[Mandatory]** Enforce `HTTPS:443` with ACM TLS 1.2+/1.3 security policy and `HTTP:80 -> HTTPS:443` redirect.
- **[Mandatory]** Chain Backend Target SG inbound rule strictly to `ALB-SG` (zero `0.0.0.0/0` on backend EC2/ECS).
- **[Mandatory]** Keep `Block Public Access` enabled and `SSE-S3 (AES256)` enabled on the ALB S3 access logs bucket.
- **[Mandatory]** Enable `deletion_protection.enabled=true` on production ALBs.
- **[Recommended]** Attach AWS WAF v2 Web ACL and enable `routing.http.drop_invalid_header_fields.enabled=true`.
- **[Recommended]** Restrict ALB SG ingress to CloudFront Managed Prefix List + `X-Origin-Verify` header when fronted by CloudFront.
- **[Optional]** Enable ALB OIDC / Amazon Cognito listener authentication for internal admin tools.
- **[Competition-Specific]** Enable **ALB Access Logs to S3** using `127311923021` (`us-east-1` ELB account) for `WSC2024 Day 2` Criterion `B2` (`1.00` mark), disable sticky sessions (`District M2 B12` / `State M1 S1-12`), and configure CloudWatch `5XX` Alarm -> SNS with Runbook/Dashboard links (`District M2 B06` / `State M1 S1-06`).

---

## 9. Monitoring

### Key CloudWatch Metrics (`Namespace: AWS/ApplicationELB`, Region: `us-east-1`)
| Metric | Meaning | Actionable Alert Threshold |
|---|---|---|
| `HTTPCode_ELB_5XX_Count` | `502`/`503`/`504` generated **by the ALB itself** (bad target response, timeout, no healthy targets) | `>= 5` in 1 min (`Sum`) -> High-priority SNS page |
| `HTTPCode_Target_5XX_Count` | `500`/`502`/`503` returned **by your backend app** | `>= 5` in 1 min (`Sum`) -> App incident alarm |
| `HTTPCode_ELB_4XX_Count` / `Target_4XX` | Client `4xx` errors (spikes in `403` indicate WAF blocks; `404` broken deploys) | Monitor rate spikes |
| `TargetResponseTime` | Latency (`p95`/`p99`) from ALB sending request to target finishing response | `p95 > 1.0s` -> Scale-out or DB triage |
| `HealthyHostCount` / `UnHealthyHostCount` | Number of healthy vs failing targets per AZ/TargetGroup | `UnHealthyHostCount >= 1` -> SNS alert |
| `RejectedConnectionCount` / `ClientTLSNegotiationErrorCount` | Client TLS handshake failures or connection drops | `> 0` spike -> Cert/TLS policy mismatch |
| `RequestCount` & `ConsumedLCUs` | Total requests and ALB capacity scaling units | Baseline & capacity planning |

### ALB Access Logs Fields (S3 Gzipped Files Delivered Every ~5 Min)
Each log line includes: `type`, `time`, `elb`, `client:port`, `target:port`, `request_processing_time`, `target_processing_time`, `response_processing_time`, `elb_status_code`, `target_status_code`, `received_bytes`, `sent_bytes`, `"request"`, `"user_agent"`, `ssl_cipher`, `ssl_protocol`, `target_group_arn`, `trace_id`, `domain_name`, `actions_executed` (e.g., `waf,forward`).

---

## 10. Verification

### Console Checks
1. **ALB -> Description / Attributes**: Status **`active`**, Scheme `internet-facing`, **Access logs** `Enabled` pointing to `s3://<LOG_BUCKET>/<PREFIX>`, **Deletion protection** `Enabled`.
2. **ALB -> Listeners and rules**: `HTTP:80` redirects `301` to `HTTPS:443`; `HTTPS:443` has ACM cert + path/host rules; **Integrated services -> AWS WAF** lists attached Web ACL.
3. **Target Group -> Attributes**: Stickiness **`Off`**; Targets **`healthy`**.

### CLI & Functional Verification Commands
```bash
# 1. Verify ALB Access Logs, Deletion Protection, and Invalid Header Drop
aws elbv2 describe-load-balancer-attributes --load-balancer-arn "$ALB_ARN" --region $AWS_REGION --output table

# 2. Verify ELBAccessLogTestFile AND live traffic log files exist in S3
aws s3 ls "s3://${LOG_BUCKET}/${LOG_PREFIX}/AWSLogs/${ACCOUNT_ID}/" --recursive

# 3. Verify HTTP -> HTTPS 301 Redirect & HTTPS 200 Response
curl -I "http://${ALB_DNS}/"
curl -I -k "https://${ALB_DNS}/health"

# 4. Verify WAF association & CloudWatch Alarm state
aws wafv2 get-web-acl-for-resource --resource-arn "$ALB_ARN" --region $AWS_REGION
aws cloudwatch describe-alarms --alarm-names "ALB-5XX-Actionable-Alert" --region $AWS_REGION \
  --query "MetricAlarms[0].{State:StateValue,Actions:AlarmActions}"
```

---

## 11. Troubleshooting

### Issue 1: Enabling ALB Access Logs Fails with `Access Denied for bucket`
- **Symptom**: `modify-load-balancer-attributes` throws `ValidationError: Access Denied for bucket: <LOG_BUCKET>. Please check S3bucket permission`.
- **Diagnosis**: Bucket policy principal, resource ARN, region account ID, or bucket encryption type violates ALB Access Log constraints.
- **Diagnostic Commands**:
  ```bash
  aws s3api get-bucket-policy --bucket "$LOG_BUCKET" --region $AWS_REGION
  aws s3api get-bucket-encryption --bucket "$LOG_BUCKET" --region $AWS_REGION
  ```
- **Root Cause**: Most commonly: (1) S3 bucket uses **SSE-KMS** instead of **SSE-S3 (`AES256`)**; (2) Bucket policy Resource path omits `/AWSLogs/<ACCOUNT_ID>/*` or includes an extra trailing slash when prefix is empty; (3) Wrong ELB account ID used instead of **`127311923021`** for `us-east-1`; or (4) Explicit Deny on `aws:SecureTransport` without `StringEquals` / legacy account check.
- **Fix**: Switch bucket encryption to `AES256` (`SSE-S3`), verify exact Resource `arn:aws:s3:::<BUCKET>/<PREFIX>/AWSLogs/<ACCOUNT_ID>/*` (or `arn:aws:s3:::<BUCKET>/AWSLogs/<ACCOUNT_ID>/*` if no prefix), and grant `arn:aws:iam::127311923021:root` `s3:PutObject`.
- **Verification**: `modify-load-balancer-attributes` succeeds and `ELBAccessLogTestFile` appears immediately in S3.

### Issue 2: Clients Receive `502 Bad Gateway` from ALB (`HTTPCode_ELB_5XX_Count`)
- **Symptom**: Client sees `502 Bad Gateway` and `HTTPCode_ELB_5XX_Count` increments (while `HTTPCode_Target_5XX_Count` stays `0`).
- **Diagnosis**: ALB connected to the target, but the target returned a malformed HTTP response, closed the TCP socket prematurely, or failed backend TLS handshake.
- **Diagnostic Commands**:
  ```bash
  # Download latest ALB access log from S3 and inspect elb_status_code vs target_status_code
  aws s3 cp "s3://${LOG_BUCKET}/${LOG_PREFIX}/AWSLogs/${ACCOUNT_ID}/elasticloadbalancing/us-east-1/" ./logs --recursive
  zgrep " 502 " ./logs/*.log.gz | head -n 10
  ```
- **Root Cause**: Backend idle keep-alive timeout (`< 60s`, e.g., Node.js default `5s` or Gunicorn `2s`) is **shorter** than ALB's default `60s` idle timeout—causing race-condition TCP FIN resets! Or backend returned invalid headers / crashed mid-request.
- **Fix**: Increase backend server HTTP keep-alive timeout to **`>= 65 seconds`** (strictly higher than ALB's `60s` `idle_timeout.timeout_seconds`!), or inspect backend crash logs in CloudWatch Logs.
- **Verification**: `502` entries disappear from S3 access logs and `HTTPCode_ELB_5XX_Count` drops to `0`.

### Issue 3: Clients Receive `504 Gateway Timeout`
- **Symptom**: Request hangs for `60` seconds, then ALB returns `504 Gateway Timeout`.
- **Diagnosis**: Target accepted connection (or dropped packets silently if Target SG egress/NACL broken, OR app query took `> 60s`).
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-load-balancer-attributes --load-balancer-arn "$ALB_ARN" --region $AWS_REGION
  zgrep " 504 " ./logs/*.log.gz | head -n 10
  ```
- **Root Cause**: App endpoint took longer than ALB `idle_timeout.timeout_seconds` (`60s`), OR NACL blocked ephemeral return traffic.
- **Fix**: Optimize slow DB queries / offload long jobs to SQS async workers, or increase ALB `idle_timeout.timeout_seconds` (up to `4000s`) if legitimately long-running report downloads are required.
- **Verification**: `TargetResponseTime` drops below timeout and `504` stops.

### Issue 4: Users Randomly Logged Out After Rolling Update or Scale-Out (`District M2 B12` / `State M1 S1-12`)
- **Symptom**: Users lose login sessions or hit mismatched UI states whenever ECS/ASG rotates instances, or one backend CPU spikes while others stay idle.
- **Diagnosis**: Application stores sessions in local instance RAM/disk and relies on ALB sticky sessions (`stickiness.enabled=true`).
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-group-attributes --target-group-arn "$TG_WEB_ARN" --region $AWS_REGION | grep stickiness
  ```
- **Root Cause**: Sticky sessions bind clients to specific containers/EC2s; when targets terminate or scale out, session continuity breaks and load skews.
- **Fix**: Refactor application to store session state in **Amazon ElastiCache (Redis)** or **Amazon DynamoDB**, then set `stickiness.enabled=false` on the Target Group.
- **Verification**: Execute a rolling ECS/ASG deployment under active traffic (`curl` with session cookie) — zero session drops occur.

### Issue 5: ALB Listener Returns `404` or Routes to Wrong Target Group
- **Symptom**: Requests to `/api/v1/users` hit the default frontend Target Group instead of `api-tg`.
- **Diagnosis**: A broader Listener Rule (e.g., `/*`) has a lower priority number (`5`) than `/api/v1/*` (`10`), or path pattern lacks trailing `*` (`/api/v1` matches exact string only, not `/api/v1/users`).
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-rules --listener-arn "$HTTPS_LISTENER_ARN" --region $AWS_REGION --output table
  ```
- **Root Cause**: Priority ordering or exact vs wildcard path-pattern mismatch.
- **Fix**: Reorder rules with `aws elbv2 set-rule-priorities` so most-specific paths (`/api/v1/*`) have lowest priority integers (`1`, `5`, `10`).
- **Verification**: `curl -I https://$ALB_DNS/api/v1/users` hits `api-tg`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **ALB Fixed**: `$0.0225/hour` (`~$16.20/month`).
- **ALB Capacity Units (LCU)**: `$0.008` per LCU-hour (billed on the single highest dimension: 25 new connections/sec, 3,000 active connections/min, 1 GB/hour processed [0.4 GB if TLS], or 1,000 rule evaluations/sec).
- **Access Logs S3 Bucket**: Standard S3 storage (`$0.023/GB/month`) + PUT requests; zero ALB export fee.
- **AWS WAF**: `$5.00/month` per Web ACL + `$1.00/month` per rule + `$0.60` per million requests.

### Cost Traps & Optimization
- **Trap 1 — One ALB per Microservice**: Consolidate microservices behind **one shared ALB** using Host/Path Listener Rules (`$16.20/mo` instead of `$16.20 × 10`).
- **Trap 2 — Unbounded S3 Access Logs Growth**: Always attach an **S3 Lifecycle Rule** transitioning logs to `STANDARD_IA` after 30 days and expiring after 90–365 days!
- **Trap 3 — Sticky Sessions Preventing Scale-In**: Removing sticky sessions allows ASG/ECS to drain and terminate idle tasks evenly during off-peak hours.

### Safe Dependency-Ordered Cleanup
```bash
aws wafv2 disassociate-web-acl --resource-arn "$ALB_ARN" --region $AWS_REGION
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" --attributes Key=deletion_protection.enabled,Value=false --region $AWS_REGION
aws elbv2 delete-load-balancer --load-balancer-arn "$ALB_ARN" --region $AWS_REGION
sleep 20
aws elbv2 delete-target-group --target-group-arn "$TG_WEB_ARN" --region $AWS_REGION
aws cloudwatch delete-alarms --alarm-names "ALB-5XX-Actionable-Alert" --region $AWS_REGION
aws sns delete-topic --topic-arn "$SNS_ARN" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **WSC2024 Day 2 ALB Access Logs Checklist (`B2` = 1.00 mark)**:
  - Log Bucket Encryption MUST be **`SSE-S3 (AES256)`** (KMS breaks it!).
  - Bucket Policy MUST allow **`arn:aws:iam::127311923021:root`** (`us-east-1` ELB account) `s3:PutObject` on `arn:aws:s3:::<BUCKET>/<PREFIX>/AWSLogs/<ACCOUNT_ID>/*`.
  - Confirm `ELBAccessLogTestFile` appears in S3 right after enabling!
- **Sticky Sessions Exam Rule (`District M2 B12` & `State M1 S1-12`)**: Never use sticky sessions for horizontal scaling — externalize state to **ElastiCache / DynamoDB** and keep ALB stateless!
- **5XX Monitoring Exam Rule (`District M2 B06` & `State M1 S1-06`)**: Alarm on `HTTPCode_ELB_5XX_Count` + `HTTPCode_Target_5XX_Count` -> deduplicated **SNS Topic** (Email + Chat) with **Runbook URL** and **Dashboard URL** inside alarm description!
- **Node/App Keep-Alive Timeout Rule**: Always ensure backend keep-alive timeout (`>= 65s`) exceeds ALB idle timeout (`60s`) to kill phantom `502` errors!
- **Rapid CLI One-Liners**:
  ```bash
  aws elbv2 describe-load-balancers --region us-east-1 --output table
  aws elbv2 describe-load-balancer-attributes --load-balancer-arn <ALB_ARN> --region us-east-1 --output table
  aws elbv2 describe-rules --listener-arn <LISTENER_ARN> --region us-east-1 --output table
  ```

---

## 14. Official References

- [What Is an Application Load Balancer?](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Enable Access Logs for Your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/enable-access-logging.html)
- [Listeners and Rules for Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html)
- [Sticky Sessions for Your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/sticky-sessions.html)
- [CloudWatch Metrics for Your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [AWS CLI v2 ELBv2 Reference](https://docs.aws.amazon.com/cli/latest/reference/elbv2/index.html)
