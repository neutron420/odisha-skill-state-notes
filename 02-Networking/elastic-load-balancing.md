# Elastic Load Balancing (ELB Overview)

## 1. Introduction

**AWS Elastic Load Balancing (ELB)** is a managed, highly available traffic-distribution service that automatically distributes incoming application and network traffic across multiple targets—such as Amazon EC2 instances, Amazon ECS containers, IP addresses, AWS Lambda functions, and virtual security appliances—spanning one or more Availability Zones (AZs). ELB provides fault tolerance, continuous active health checking, elastic scaling, and decoupling between front-end client endpoints and dynamic back-end fleets.

AWS offers **three modern Elastic Load Balancer v2 (`elbv2`) types** (plus the retired **Classic Load Balancer**, which must NEVER be used in new architectures or competitions):

### ALB vs. NLB vs. GWLB Comparison Matrix

| Feature / Dimension | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Gateway Load Balancer (GWLB) |
|---|---|---|---|
| **OSI Layer** | **Layer 7** (Application) | **Layer 4** (Transport) | **Layer 3** (Network / IP Packets) |
| **Supported Protocols** | HTTP, HTTPS, HTTP/2, gRPC, WebSockets | TCP, UDP, TCP_UDP, TLS (offload or passthrough) | IP (encapsulated via **GENEVE** on UDP port **`6081`**) |
| **Primary Routing Intelligence** | Host header, URL path, HTTP method, headers, query strings, source IP | 5-tuple / 3-tuple flow hashing (`IP + Port + Protocol`) | 5-tuple symmetric flow stickiness to inline security appliances |
| **Supported Target Types** | `instance`, `ip`, `lambda` | `instance`, `ip`, `alb` (NLB fronting an ALB!) | `instance`, `ip` (e.g., Palo Alto, Suricata, AWS Network Firewall appliances) |
| **Static Public IP / EIP** | **No** (dynamic IPs behind DNS; pair with NLB or Global Accelerator for static IPs) | **Yes** (1 static Elastic IP per AZ, or private IP per AZ) | **No** (accessed via Gateway Load Balancer Endpoints `vpce-` in subnet route tables) |
| **Client Source IP Preservation** | Injects `X-Forwarded-For` HTTP header (TCP source IP becomes ALB private IP) | **Preserves L3/L4 Source IP natively** (`preserve_client_ip.enabled`) | Transparent bump-in-the-wire — preserves full original IP packets inside GENEVE |
| **Security Groups** | **Mandatory** (supports SG-to-SG chaining) | **Optional** (supported at creation or post-creation; note client IP bypass implications) | Not attached to GWLB directly (secured via appliance ENI SG allowing UDP `6081`) |
| **AWS WAF Integration** | **Native direct attachment** (`wafv2`) | No (use ALB or CloudFront behind/in front) | No (GWLB *itself* scales inline inspection firewalls) |
| **Cross-Zone Load Balancing** | **Enabled by default** (cannot be disabled at LB level; **$0** cross-AZ data charge) | **Disabled by default** (can enable per TG; cross-AZ data transfer billed) | **Disabled by default** (can enable; cross-AZ charges apply) |
| **Health Check Protocols** | HTTP, HTTPS, gRPC | TCP, HTTP, HTTPS | TCP, HTTP, HTTPS |
| **Latency & Throughput** | Sub-millisecond to few ms; auto-scales cleanly | Microsecond latency; millions of req/sec & sudden extreme spikes | Line-rate L3 packet forwarding |

### Target Group Types (`instance` vs. `ip` vs. `lambda` vs. `alb`)
| Target Type | Registered Target Identifier | Mandatory / Ideal Use Case |
|---|---|---|
| **`instance`** | EC2 Instance ID (`i-0123...`) | EC2 Auto Scaling Groups; routes traffic to instance's primary private IP on specified port. |
| **`ip`** | IPv4/IPv6 CIDR address (`10.10.11.42`) | **ECS Fargate (`awsvpc` mode)**, **EKS Pod IP routing (AWS Load Balancer Controller)**, on-premises targets over Direct Connect/VPN, or peered VPC IPs. |
| **`lambda`** | Lambda Function ARN (ALB only) | Serverless HTTP backends without API Gateway; supports multi-value headers & health checks (off by default). |
| **`alb`** | Application Load Balancer ARN (NLB only) | Assigning **static Elastic IPs** to an ALB while keeping Layer 7 HTTP routing and WAF behind the NLB! |

### Advantages & Disadvantages
- **Advantages**: Managed multi-AZ availability; automatic unhealthy target removal; zero-downtime rolling deployments via **deregistration delay (connection draining)**; native integration with Auto Scaling, ECS, EKS, ACM, WAF, and CloudWatch.
- **Disadvantages**: Fixed hourly base cost + LCU/NLCU capacity charges even when idle (`Cost Ratio [CR]` risk in labs!); misconfigured health checks or deregistration delays cause `502`/`503`/`504` drops during deployments.

### When to Use vs. When NOT to Use
- **Use ELB** whenever exposing HTTP/HTTPS microservices ([ALB](./application-load-balancer.md)), ultra-high-throughput TCP/UDP/private-link services ([NLB](./network-load-balancer.md)), or inline security inspection appliances ([GWLB](./gateway-load-balancer.md)).
- **Do NOT use ELB** for pure static website assets (use [Amazon CloudFront](../12-Other-Important-Services/amazon-cloudfront.md) + S3 + OAC), pure asynchronous batch jobs (use SQS + Lambda/Batch), or single-function REST APIs requiring usage plans, API keys, and request validation (use [Amazon API Gateway](../08-Application-Integration/amazon-api-gateway.md)).

---

## 2. Architecture

ELB operates as a **Control Plane (`elasticloadbalancing.us-east-1.amazonaws.com`)** and a **Distributed Multi-AZ Data Plane** composed of horizontally scaled load balancer nodes placed inside subnets across selected Availability Zones.

```mermaid
flowchart LR
    Client["Client Traffic"] -->|"DNS -> Multi-AZ LB Nodes"| LBNodes["ELB Data Plane Nodes (AZ-a & AZ-b)"]
    LBNodes -->|"Active Health Probes (Interval / Thresholds)"| TG["Target Group (instance / ip / lambda / alb)"]
    LBNodes -->|"Cross-Zone OFF (AZ-a -> AZ-a only)"| T_A["Targets in AZ-a (e.g., 2 Tasks)"]
    LBNodes -->|"Cross-Zone ON (Distributes across all AZs)"| T_B["Targets in AZ-b (e.g., 8 Tasks)"]
    TG -->|"Draining State (Deregistration Delay)"| Drain["In-Flight Requests Complete Safely"]
```

### Key Architectural Mechanics

#### 1. Cross-Zone Load Balancing Math (Why Uneven Targets Break Without It)
- Suppose you deploy an ELB across **2 AZs** (`us-east-1a` and `us-east-1b`), where `us-east-1a` has **2 targets** and `us-east-1b` has **8 targets** (total 10 targets). Route 53 resolves the ELB DNS name evenly `50%` to the AZ-a ELB node and `50%` to the AZ-b ELB node:
  - **Cross-Zone OFF (NLB/GWLB default)**: AZ-a node splits its `50%` across 2 targets = **`25%` load per target**! AZ-b node splits its `50%` across 8 targets = **`6.25%` load per target**! Targets in AZ-a overload 4× faster.
  - **Cross-Zone ON (ALB default)**: Each ELB node routes evenly across all 10 healthy targets regardless of AZ = **`10%` load per target**!
- **Exception**: If one AZ has **0 healthy targets**, even with Cross-Zone OFF on NLB, **DNS health checking (`Fail Open` / node removal)** removes that AZ's ELB IP from Route 53 DNS if configured, OR you should enable Cross-Zone at the NLB Target Group level when target counts vary per AZ.

#### 2. Health Check Thresholds & State Machine
- Every ELB node independently sends health check probes every **`HealthCheckIntervalSeconds`** (default `30s`, fast `5s–10s` for ECS/rolling deploys).
- **Marking Unhealthy**: Requires `UnhealthyThresholdCount` (default `2`–`3`) consecutive failures (timeout `HealthCheckTimeoutSeconds` or non-matching status code `Matcher`). Time to detect failure ≈ `Interval × UnhealthyThresholdCount`.
- **Marking Healthy**: Requires `HealthyThresholdCount` (default `5` for ALB, `2–3` for NLB) consecutive successes. Time to recover = `Interval × HealthyThresholdCount`.
- **Fail-Open Behavior (Panic Mode)**: If **ALL** targets in a Target Group (or all targets in an AZ when cross-zone is disabled) fail health checks, ELB enters **Fail-Open**: it routes traffic to **all** targets anyway rather than dropping 100% of requests at the LB!

#### 3. Deregistration Delay (Connection Draining) & Flapping Targets (`District M2 B19` / `State M1 S1-19`)
- When Auto Scaling scales in, ECS updates a task, or an operator isolates an unhealthy/flapping EC2 instance, ELB transitions that target from `healthy` to **`draining`**.
- During `deregistration_delay.timeout_seconds` (default `300s`), ELB **stops sending new requests** to the draining target while letting existing in-flight HTTP/TCP requests finish cleanly!
- **Competition Rule (`District M2 B19` / `State M1 S1-19`)**: If one backend instance flaps on health checks:
  - **NEVER** disable health checks or blindly raise `UnhealthyThresholdCount` to hide flapping!
  - **DO**: Drain and deregister the unhealthy target from the Target Group (`deregister-targets`), wait for `draining` to finish, capture application logs/metrics, fix the root cause (e.g., memory leak, GC pause, broken dependency), and re-register (`register-targets`) only once health checks pass consistently.

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - Permissions required for `LabRole` / `HengHaTeamRole`: `elasticloadbalancing:*`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups`, `ec2:CreateSecurityGroup`, `iam:CreateServiceLinkedRole` (specifically `AWSServiceRoleForElasticLoadBalancing`, which usually pre-exists).
2. **Region**: All ELBv2 commands and resources must run in **`us-east-1`** (`--region us-east-1`).
3. **VPC & Subnets**:
   - At least **2 Subnets in 2 distinct Availability Zones** (for ALB, AWS requires ≥2 AZs; NLB/GWLB allow 1 AZ in test setups, though ≥2 AZs is mandatory for High Availability!).
   - Each subnet requires at least **8 free IP addresses** (minimum recommended `/27` or larger) so ELB nodes can scale seamlessly.
4. **Target Workload**: EC2 instances, ECS Fargate tasks, or Lambda functions listening on the target port (`80`/`8080`/`443`).

---

## 4. AWS Console: Complete Implementation

### Task A: Create & Tune a Target Group (`instance` vs. `ip` vs. `lambda`)

1. Open the AWS Management Console in **`US East (N. Virginia) us-east-1`**, search **`EC2`**, and select **EC2**.
2. In the left navigation bar under **Load Balancing**, click **Target Groups** -> **Create target group**.
3. **Step 1 — Specify group details**:
   - **Choose a target type**:
     - Select **Instances** for EC2 instances (`instance`).
     - Select **IP addresses** for ECS Fargate `awsvpc` tasks or EKS pods (`ip`).
     - Select **Lambda function** for serverless ALB backend (`lambda`).
     - Select **Application Load Balancer** if creating an NLB Target Group pointing to an ALB (`alb`).
   - **Target group name**: `app-targets-tg` (max 32 chars).
   - **Protocol / Port**: `HTTP` / `8080` (for ALB) or `TCP` / `443` (for NLB).
   - **IP address type**: `IPv4`.
   - **VPC**: Select your target VPC (`prod-vpc`).
   - **Protocol version** *(ALB HTTP/HTTPS only)*: `HTTP1` (or `gRPC` / `HTTP2`).
4. **Health checks**:
   - **Health check protocol**: `HTTP` (dedicated lightweight endpoint, NOT a heavy database-backed homepage!).
   - **Health check path**: `/health` (or `/healthz`).
   - Expand **Advanced health check settings**:
     - **Health check port**: `Traffic port` (or override with an internal admin health port like `8081`).
     - **Healthy threshold**: `2` (fast recovery during rolling deploys; default `5` takes `5 × 30s = 2.5 minutes`!).
     - **Unhealthy threshold**: `2` (removes failed instances quickly).
     - **Timeout**: `5` seconds (must be strictly `< Interval`).
     - **Interval**: `15` seconds (balance between fast failure detection and low app probe noise).
     - **Success codes**: `200` (or `200-299`).
5. Click **Next** -> **Step 2 — Register targets**:
   - Select running EC2 instances (or type private IPs for `ip` targets) -> click **Include as pending below** -> **Create target group**.
6. **Configure Target Group Attributes (Deregistration Delay & Cross-Zone)**:
   - Open `app-targets-tg` -> **Attributes** tab -> click **Edit**.
   - **Deregistration delay**: Change from `300` seconds to **`30` seconds** (for stateless HTTP APIs/ECS rolling deploys) or keep `300s` for long-lived WebSocket/file upload sessions.
   - **Cross-zone load balancing** *(for NLB/GWLB Target Groups)*: Select **On** if target counts vary across AZs, or **Use load balancer setting**.
   - **Load balancing algorithm** *(ALB only)*: **Least outstanding requests** (better than Round Robin when request latencies vary!).
   - Click **Save changes**.

---

## 5. AWS CLI: Complete Implementation

All commands use **`--region us-east-1`** and capture ARNs for downstream listener rules.

```bash
export AWS_REGION="us-east-1"
VPC_ID="<YOUR_VPC_ID>"
```

### Step 1: Create Target Groups (`instance`, `ip`, and `lambda`)

```bash
# 1A. Instance Target Group (for EC2 / ASG behind ALB)
TG_INSTANCE_ARN=$(aws elbv2 create-target-group \
  --name "ec2-app-tg" \
  --protocol HTTP \
  --port 8080 \
  --vpc-id "$VPC_ID" \
  --target-type instance \
  --health-check-protocol HTTP \
  --health-check-path "/health" \
  --health-check-interval-seconds 15 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 2 \
  --matcher HttpCode=200 \
  --tags Key=Name,Value=ec2-app-tg Key=env,Value=competition \
  --region $AWS_REGION \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
echo "TG_INSTANCE_ARN=$TG_INSTANCE_ARN"

# 1B. IP Target Group (Required for ECS Fargate awsvpc / EKS Pod IPs)
TG_IP_ARN=$(aws elbv2 create-target-group \
  --name "fargate-app-tg" \
  --protocol HTTP \
  --port 8080 \
  --vpc-id "$VPC_ID" \
  --target-type ip \
  --health-check-protocol HTTP \
  --health-check-path "/health" \
  --health-check-interval-seconds 15 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 2 \
  --region $AWS_REGION \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
echo "TG_IP_ARN=$TG_IP_ARN"

# 1C. Lambda Target Group (Serverless HTTP target behind ALB)
TG_LAMBDA_ARN=$(aws elbv2 create-target-group \
  --name "lambda-api-tg" \
  --target-type lambda \
  --region $AWS_REGION \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
# Note: Lambda target groups require resource permission for elasticloadbalancing.amazonaws.com!
aws lambda add-permission \
  --function-name "<LAMBDA_FUNCTION_NAME>" \
  --statement-id "AllowALBInvoke" \
  --action "lambda:InvokeFunction" \
  --principal "elasticloadbalancing.amazonaws.com" \
  --source-arn "$TG_LAMBDA_ARN" \
  --region $AWS_REGION
```
- **Parameters**:
  - `--target-type`: `instance`, `ip`, `lambda`, or `alb`.
  - `--health-check-interval-seconds`: `5–300` (must be strictly greater than `--health-check-timeout-seconds`).
  - `--matcher`: Comma-separated HTTP codes or ranges (e.g., `HttpCode=200,204` or `HttpCode=200-299`).

### Step 2: Tune Deregistration Delay, Algorithm & Cross-Zone Attributes

```bash
# Reduce deregistration delay to 30s for faster ECS/ASG deployments & use least_outstanding_requests
aws elbv2 modify-target-group-attributes \
  --target-group-arn "$TG_INSTANCE_ARN" \
  --attributes \
    Key=deregistration_delay.timeout_seconds,Value=30 \
    Key=load_balancing.algorithm.type,Value=least_outstanding_requests \
  --region $AWS_REGION
```
- **Parameters**:
  - `deregistration_delay.timeout_seconds`: `0–3600` seconds (default `300`).
  - `load_balancing.algorithm.type`: `round_robin` (default) or `least_outstanding_requests` (prevents queuing behind slow instances; also consider `weighted_random` with anomaly mitigation).
  - For NLB Target Groups, additionally support `Key=load_balancing.cross_zone.enabled,Value=true`.

### Step 3: Register, Drain, and Deregister Targets (`District M2 B19` / `State M1 S1-19`)

```bash
# Register EC2 instance(s)
aws elbv2 register-targets \
  --target-group-arn "$TG_INSTANCE_ARN" \
  --targets Id="<EC2_INSTANCE_ID_1>",Port=8080 Id="<EC2_INSTANCE_ID_2>",Port=8080 \
  --region $AWS_REGION

# Check live target health states (initial / healthy / unhealthy / draining / unused)
aws elbv2 describe-target-health \
  --target-group-arn "$TG_INSTANCE_ARN" \
  --region $AWS_REGION \
  --query "TargetHealthDescriptions[*].{Target:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason,Desc:TargetHealth.Description}" --output table

# Isolate a flapping instance cleanly (enters 'draining' for deregistration_delay, then removes)
aws elbv2 deregister-targets \
  --target-group-arn "$TG_INSTANCE_ARN" \
  --targets Id="<FLAPPING_INSTANCE_ID>",Port=8080 \
  --region $AWS_REGION
```

### Step 4: Modify Health Checks & Cleanup

```bash
# Update health check settings dynamically on an existing Target Group
aws elbv2 modify-target-group \
  --target-group-arn "$TG_INSTANCE_ARN" \
  --health-check-path "/readyz" \
  --healthy-threshold-count 3 \
  --region $AWS_REGION

# Cleanup (Must detach from any Listener / Rule BEFORE deleting Target Group!)
aws elbv2 delete-target-group --target-group-arn "$TG_INSTANCE_ARN" --region $AWS_REGION
aws elbv2 delete-target-group --target-group-arn "$TG_IP_ARN" --region $AWS_REGION
aws elbv2 delete-target-group --target-group-arn "$TG_LAMBDA_ARN" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

- **Load Balancers (ALB / NLB / GWLB)**: Managed regional data-plane nodes that remain **`active`** continuously once provisioned (`provisioning` -> `active` -> `active_impaired` / `failed`). **ELB load balancers cannot be "stopped" or "paused"**—they incur continuous hourly charges until explicitly deleted (`delete-load-balancer`).
- **Target Group Target Lifecycle States**:
  1. **`initial`**: Target registered; awaiting first `HealthyThresholdCount` probes.
  2. **`healthy`**: Passing probes; receiving active client traffic.
  3. **`unhealthy`**: Exceeded `UnhealthyThresholdCount`; removed from active routing (unless Fail-Open triggers because 0 targets remain healthy).
  4. **`draining`**: Target deregistered (manually, by ASG scale-in, or ECS rolling update); receives **no new connections**, completes existing connections up to `deregistration_delay.timeout_seconds`.
  5. **`unused`**: Target Group is not referenced by any Load Balancer Listener/Rule, OR target sits in an AZ not enabled on the Load Balancer!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    ASG["EC2 Auto Scaling Group"] -->|"Auto-registers / drains instances"| TG1["Target Group (type: instance)"]
    ECS["Amazon ECS Service (Fargate awsvpc)"] -->|"Auto-registers ENI Private IPs"| TG2["Target Group (type: ip)"]
    ALB["Application Load Balancer"] -->|"Forwards L7 HTTP/HTTPS"| TG1
    ALB -->|"Forwards L7 HTTP/HTTPS"| TG2
    NLB["Network Load Balancer (Static EIPs)"] -->|"Target Group (type: alb)"| ALB
```

### Integration 1: ELB Target Group + EC2 Auto Scaling Group (ELB Health Check Coupling)
- **Source -> Destination**: Target Group (`instance`) <-> [EC2 Auto Scaling](../03-Compute/ec2-auto-scaling.md).
- **Purpose**: Replace unhealthy instances automatically and drain in-flight HTTP traffic cleanly before instance termination.
- **Prerequisites**: ASG `HealthCheckType` changed from `EC2` (default!) to **`ELB`**, plus `HealthCheckGracePeriod` >= app startup time (e.g., `180s`–`300s`).
- **Warning**: If `HealthCheckType` stays `EC2`, ASG never replaces an instance whose web server crashed while the Linux kernel stays alive! Conversely, if `HealthCheckGracePeriod` is too short (`0s`), ASG terminates instances in an infinite boot-kill loop before the app starts!
- **CLI**: `aws autoscaling update-auto-scaling-group --auto-scaling-group-name <ASG> --health-check-type ELB --health-check-grace-period 180 --region us-east-1`.

### Integration 2: ELB Target Group (`ip`) + Amazon ECS Fargate (`awsvpc`)
- **Source -> Destination**: ALB/NLB Target Group (`ip`) -> [ECS Services (Fargate)](../09-Containers-and-Kubernetes/ecs-services.md).
- **Purpose**: Route traffic directly to each Fargate task's ENI private IP with zero host port conflicts (`WSC2024 Day 2` blood pressure web service).
- **Prerequisites**: Target Group `--target-type ip` (ECS Fargate rejects `instance` TGs!), ECS Task Security Group allows container port (e.g., `8080`) **only from ALB SG**, and ECS Service `healthCheckGracePeriodSeconds` configured for slow container startups.
- **Troubleshooting**: If ECS tasks immediately deregister during deploy, check `describe-tasks` stoppedReason vs ALB Target Group health check path/port/timeout!

### Integration 3: Network Load Balancer (`alb` target type) -> Application Load Balancer
- **Source -> Destination**: [NLB](./network-load-balancer.md) -> Target Group (`alb`) -> [ALB](./application-load-balancer.md).
- **Purpose**: Give an ALB **static Elastic IPs** (required by partner IP allowlists) while preserving Layer 7 host/path routing and AWS WAF inspection on the ALB.
- **Prerequisites**: NLB Listener `TCP:443` forwards to Target Group (`--target-type alb`, Protocol `TCP`, Port `443`) pointing to the ALB ARN; ALB Security Group allows TCP `443` from the NLB private subnet CIDRs (or client CIDRs if NLB client IP preservation is active).
- **Note**: TLS can terminate on the ALB (pass-through on NLB `TCP:443`) so ACM SNI and `X-Forwarded-For` work cleanly via Proxy Protocol or ALB handling.

---

## 8. Security and Encryption

- **TLS Termination & Security Policies**: Always use modern TLS policies (`ELBSecurityPolicy-TLS13-1-2-2021-06` or newer) with ACM certificates on HTTPS/TLS listeners; redirect HTTP `:80` to HTTPS `:443`.
- **SG-to-SG Isolation (Least Privilege)**: Back-end target Security Groups should allow inbound traffic on the application port **only from the ALB Security Group ID** (never `0.0.0.0/0`!). *(For NLB with `preserve_client_ip=true`, target SG must allow the client CIDR or VPC CIDR—see [NLB Security Groups](./network-load-balancer.md)).*
- **Deletion Protection (`deletion_protection.enabled`)**: Enable on every production/competition Load Balancer so accidental CLI/Console deletion fails safely.
- **Desync Mitigation Mode**: Keep ALB `routing.http.desync_mitigation_mode` at **`defensive`** (default) or **`strictest`** to block HTTP request smuggling attacks.
- **Backend Encryption**: Use `HTTPS` or `TLS` protocol on the Target Group when compliance mandates end-to-end encryption in transit between ELB nodes and targets.

### Security Checklist
- **[Mandatory]** Never attach `0.0.0.0/0` inbound rules on backend EC2/ECS target Security Groups behind an ALB — chain exclusively to the ALB Security Group.
- **[Mandatory]** Enable Deletion Protection (`deletion_protection.enabled=true`) on production Load Balancers.
- **[Mandatory]** Terminate TLS with ACM certificates on HTTPS/TLS listeners using TLS 1.2+ policies; avoid plain unencrypted HTTP in production.
- **[Recommended]** Disable Cross-Zone Load Balancing on NLB unless target AZ imbalance requires it (prevents unintended cross-AZ transfer costs), while leaving ALB Cross-Zone enabled.
- **[Recommended]** Keep ALB HTTP desync mitigation mode at `defensive` or `strictest`.
- **[Optional]** Enable end-to-end TLS (`HTTPS` Target Group protocol) for regulated healthcare/financial workloads.
- **[Competition-Specific]** Verify Target Group `HealthCheckGracePeriod` and `deregistration_delay` so ECS/EC2 deployments pass grading availability checks (`SRR >= 90%` in WSC2024!) without `502`/`503` drops.

---

## 9. Monitoring

- **Key ELB Target Health & Connection Metrics (`AWS/ApplicationELB` / `AWS/NetworkELB`, Region: `us-east-1`)**:
  - `HealthyHostCount` & `UnHealthyHostCount` (Dimension: `TargetGroup`, `LoadBalancer`) — alert immediately when `UnHealthyHostCount >= 1` or `HealthyHostCount < 2`!
  - `TargetResponseTime` (ALB) — measures backend processing latency (`p95`/`p99`).
  - `HTTPCode_ELB_5XX_Count` vs `HTTPCode_Target_5XX_Count` (ALB) — distinguishes ELB-generated `502`/`503`/`504` failures from application-returned `500` errors.
  - `ActiveConnectionCount`, `NewConnectionCount`, `ProcessedBytes`, `ConsumedLCUs` / `ConsumedLCUs` (NLCUs).
  - `TargetTLSNegotiationErrorCount` — diagnoses backend TLS cert mismatches.
- **Health Check & CloudTrail Auditing**:
  - CloudTrail logs `CreateLoadBalancer`, `CreateTargetGroup`, `ModifyTargetGroupAttributes`, `DeregisterTargets`, `RegisterTargets`, and `DeleteLoadBalancer`.
  - Pair CloudWatch Alarms on `UnHealthyHostCount > 0` and `HTTPCode_ELB_5XX_Count` with an SNS Topic for instant incident response.

---

## 10. Verification

### Console Checks
1. **EC2 -> Load Balancers**: Load Balancer state is **`active`** (green); Listeners show expected ports (`80 -> redirect 443`, `443 -> forward`).
2. **EC2 -> Target Groups -> Targets tab**: All registered targets show **`healthy`** (not `unhealthy`, `initial`, or `unused`).
3. **Target Groups -> Attributes tab**: Confirm `Deregistration delay`, `Load balancing algorithm`, and `Cross-zone load balancing`.

### CLI Verification Commands
```bash
# 1. Inspect Load Balancers & States
aws elbv2 describe-load-balancers --region us-east-1 \
  --query "LoadBalancers[*].{Name:LoadBalancerName,Type:Type,Scheme:Scheme,State:State.Code,DNS:DNSName}" --output table

# 2. Inspect Target Group Health + Failure Reasons
aws elbv2 describe-target-health --target-group-arn "$TG_INSTANCE_ARN" --region us-east-1 \
  --query "TargetHealthDescriptions[*].{Id:Target.Id,AZ:Target.AvailabilityZone,State:TargetHealth.State,Reason:TargetHealth.Reason,Description:TargetHealth.Description}" --output table

# 3. Inspect Target Group Attributes (Deregistration Delay, Algorithm, Cross-Zone)
aws elbv2 describe-target-group-attributes --target-group-arn "$TG_INSTANCE_ARN" --region us-east-1 --output table

# 4. Verify ALB DNS resolves across multiple AZs
dig +short "<LB_DNS_NAME>"
```

### Expected Output vs. Failure Indicators
- **Healthy**: `State.Code == "active"`, `TargetHealth.State == "healthy"`, DNS returns ≥2 IPs (one per enabled AZ).
- **Failure Indicators**: `TargetHealth.State == "unused"` (TG not wired to listener OR target sits in an AZ disabled on the LB!), `Elb.InitialHealthChecking` stuck (SG/NACL blocking probes), `Target.Timeout` (port wrong or app dead), `Target.ResponseCodeMismatch` (`302` redirect on `/health` when `200` expected!).

---

## 11. Troubleshooting

### Issue 1: Targets Marked `unhealthy` with `Target.Timeout`
- **Symptom**: `describe-target-health` shows `State: unhealthy`, `Reason: Target.Timeout`.
- **Diagnosis**: ELB health check probe never received a TCP/HTTP response within `HealthCheckTimeoutSeconds`.
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-health --target-group-arn "$TG_INSTANCE_ARN" --region us-east-1
  aws ec2 describe-security-groups --group-ids "<TARGET_SG_ID>" "<LB_SG_ID>" --region us-east-1
  ```
- **Root Cause**: Target SG lacks inbound rule from ALB SG on the health check port; Subnet NACL blocks ephemeral `1024-65535` return traffic or health check port; app is bound only to `127.0.0.1` instead of `0.0.0.0`; or application overloaded (`CPU 100%`).
- **Fix**: Bind app to `0.0.0.0:<PORT>`, allow ALB SG -> Target SG on `<PORT>` (or VPC CIDR if NLB with client IP preservation disabled / client CIDR if enabled), and verify NACL rules.
- **Verification**: Target transitions from `initial` -> `healthy` within `Interval × HealthyThresholdCount`.

### Issue 2: Targets Marked `unhealthy` with `Target.ResponseCodeMismatch` (e.g., `302` or `404`)
- **Symptom**: `describe-target-health` shows `Reason: Target.ResponseCodeMismatch`, `Description: Health checks failed with these codes: [302]` or `[404]`.
- **Diagnosis**: Target web server responded, so network/SG works, but returned a redirect (`302` to `/login`) or `404 Not Found` instead of `200`.
- **Diagnostic Commands**:
  ```bash
  # Test locally via SSM Session Manager on target EC2
  curl -i http://localhost:8080/health
  ```
- **Root Cause**: App enforces HTTPS/auth redirect (`301`/`302`) on `/`, or `/health` endpoint doesn't exist.
- **Fix**: Point Target Group `HealthCheckPath` to an unauthenticated `/health` endpoint returning HTTP `200 OK` (or adjust `Matcher` temporarily only if intentional, e.g., `200,302`—prefer dedicated `200` `/health` route!).
- **Verification**: `curl -i http://localhost:8080/health` returns `200 OK` and Target Group marks target `healthy`.

### Issue 3: Targets Stuck in `unused` State (`Reason: Target.NotInUse` or `Target.InvalidState`)
- **Symptom**: Targets never become `healthy` or `unhealthy`; `TargetHealth.State` says **`unused`**.
- **Diagnosis**: Either the Target Group is not linked to any Listener/Rule on a Load Balancer, **OR** the target EC2/IP resides in an Availability Zone (e.g., `us-east-1c`) that is **not enabled** on the Load Balancer!
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-load-balancers --load-balancer-arns "<LB_ARN>" --region us-east-1 --query 'LoadBalancers[0].AvailabilityZones'
  aws elbv2 describe-listeners --load-balancer-arn "<LB_ARN>" --region us-east-1
  ```
- **Root Cause**: Target placed in `us-east-1c` while ALB/NLB only has subnets in `us-east-1a` and `us-east-1b`, or forgot to attach TG to Listener rule.
- **Fix**: Enable the missing AZ subnet on the Load Balancer (`set-subnets`) or launch targets inside the enabled AZs (`us-east-1a`/`us-east-1b`), and verify Listener forwards to `$TG_ARN`.
- **Verification**: `describe-target-health` moves from `unused` -> `initial` -> `healthy`.

### Issue 4: Flapping Backend Instance Causes Intermittent `502`/`504` Errors (`District M2 B19` / `State M1 S1-19`)
- **Symptom**: One instance repeatedly flips `healthy` <-> `unhealthy`; users see occasional `502 Bad Gateway` errors.
- **Diagnosis**: Instance suffers intermittent memory exhaustion, deadlocked worker threads, or downstream DB lockups.
- **Diagnostic Commands**:
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/ApplicationELB --metric-name UnHealthyHostCount \
    --dimensions Name=TargetGroup,Value="<TG_DIM>" --start-time "$(date -u -d '30 min ago' +%Y-%m-%dT%H:%M:%SZ)" \
    --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" --period 60 --statistics Maximum --region us-east-1
  ```
- **Root Cause**: Leaving a flapping node in rotation or blindly masking it by increasing `UnhealthyThresholdCount` exposes end users to errors.
- **Fix**: Immediately run `aws elbv2 deregister-targets` on the flapping instance (allows graceful draining), inspect CloudWatch Logs / SSM diagnostics (`dmesg`, `free -m`, app logs), remediate root cause, and run `register-targets` only after verifying stable `/health` responses.
- **Verification**: `UnHealthyHostCount == 0` continuously and `HTTPCode_ELB_5XX_Count == 0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **ALB**: `~$0.0225/hour` (`~$16.20/month` fixed) + `$0.008` per LCU-hour (max of new connections, active connections, processed GB, or rule evaluations). Cross-AZ data transfer between ALB and targets = **$0.00**.
- **NLB**: `~$0.0225/hour` (`~$16.20/month` fixed) + `$0.006` per NLCU-hour. Enabling Cross-Zone on NLB incurs `$0.01/GB` cross-AZ transfer fees!
- **GWLB**: `~$0.0125/hour` (`~$9.00/month` fixed) + `$0.004` per GLCU-hour + GWLB Endpoint hourly charges (`$0.01/hr` per AZ).
- **Target Groups**: **$0.00** (free by themselves; you only pay for Load Balancers and Targets).

### Cost Traps & Optimization
- **Trap 1 — Multiple ALBs for Microservices**: Creating 5 separate ALBs costs `~$81/month` fixed! Use **1 shared ALB** with **Host/Path-based Listener Rules** routing to 5 Target Groups!
- **Trap 2 — Idle Classic/Application/Network Load Balancers**: Even with zero traffic, every running ELB bills `~$16.20/month` and drags down WSC2024 **Cost Ratio `[CR]`**!
- **Trap 3 — Unnecessary NLB Cross-Zone Load Balancing**: Keep Cross-Zone OFF on NLB when each AZ already runs balanced targets.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Disable deletion protection (if enabled)
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "<LB_ARN>" \
  --attributes Key=deletion_protection.enabled,Value=false --region us-east-1

# 2. Delete Load Balancer (automatically deletes its Listeners & Rules)
aws elbv2 delete-load-balancer --load-balancer-arn "<LB_ARN>" --region us-east-1

# 3. Wait ~15-30 seconds for LB ENIs to release, then delete Target Groups
aws elbv2 delete-target-group --target-group-arn "$TG_INSTANCE_ARN" --region us-east-1
```

---

## 13. Competition Quick Notes

- **Target Type Memory Rule**:
  - EC2 / ASG = **`instance`**
  - ECS Fargate (`awsvpc`) / EKS Pods = **`ip`**
  - Serverless function behind ALB = **`lambda`**
  - ALB behind Static EIPs via NLB = **`alb`**
- **Flapping Instance Exam Rule (`District M2 B19` & `State M1 S1-19`)**: Never disable health checks or raise thresholds to suppress alerts—**drain/deregister the unhealthy target, diagnose via logs/metrics, fix, and re-register once healthy**!
- **Deregistration Delay Trap**: Default `300s` (5 minutes) makes CodeDeploy/ECS blue-green swaps painfully slow during timed exams! Lower `deregistration_delay.timeout_seconds` to **`30`** for stateless REST services.
- **Cross-Zone Defaults**: **ALB = ON (Free)**; **NLB = OFF (Paid cross-AZ if ON)**; **GWLB = OFF**.
- **Rapid CLI One-Liners**:
  ```bash
  aws elbv2 describe-load-balancers --region us-east-1 --output table
  aws elbv2 describe-target-groups --region us-east-1 --output table
  aws elbv2 describe-target-health --target-group-arn <TG_ARN> --region us-east-1 --output table
  ```

---

## 14. Official References

- [What Is Elastic Load Balancing?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Elastic Load Balancing Features & Product Comparison](https://aws.amazon.com/elasticloadbalancing/features/)
- [Target Groups for Your Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [Health Checks for Your Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health.html)
- [AWS CLI v2 ELBv2 Reference](https://docs.aws.amazon.com/cli/latest/reference/elbv2/index.html)
