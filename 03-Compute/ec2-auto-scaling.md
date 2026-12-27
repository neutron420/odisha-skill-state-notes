# Amazon EC2 Auto Scaling

## 1. Introduction

**Amazon EC2 Auto Scaling** automatically launches, maintains, replaces, and terminates Amazon EC2 instances to match application demand while preserving target availability and minimizing compute cost. Instead of manually provisioning fixed peak capacity 24/7, an **Auto Scaling Group (ASG)** monitors EC2 and Elastic Load Balancing (ELB) health checks, scales horizontally across multiple Availability Zones, replaces unhealthy nodes automatically, and executes metric-driven, scheduled, or predictive scaling policies.

### Real-World & Competition Use Cases
- **Multi-AZ Three-Tier Web/App Tier**: Place an ASG in Private Application Subnets across `us-east-1a` and `us-east-1b` behind an internet-facing [Application Load Balancer](../02-Networking/application-load-balancer.md) in Public Subnets, achieving zero single points of failure (`SPOFs`).
- **IndiaSkills District M1 (`A04` & `A15`) — Elasticity & Metric-Driven Scaling**: Handle unpredictable promotional traffic surges (`A04`) without manual overprovisioning by attaching **Target Tracking** or **Step Scaling** policies (`A15`) driven by CloudWatch metrics (`ASGAverageCPUUtilization`, `ALBRequestCountPerTarget`, or SQS queue depth), then automatically scaling back in when traffic normalizes.
- **Zero-Downtime Rolling AMI/App Releases**: Use **ASG Instance Refresh** with a new **Launch Template** version, health checkpoints, and CloudWatch Alarm rollback to replace instances safely without dropping active client connections.
- **Ultra-Fast Scale-Out for Slow-Booting Java/.NET/Docker Workloads**: Attach an **ASG Warm Pool** (`Stopped` state) so instances execute heavy User Data bootstrap steps ahead of time and join production within 20–40 seconds during sudden load spikes.

### Advantages & Disadvantages
- **Advantages**: Native Multi-AZ capacity balancing (`AZRebalance`); automatic unhealthy instance replacement (EC2 + ELB health checks); zero service fee (you pay only for underlying EC2, EBS, and CloudWatch alarms); supports Spot + On-Demand Mixed Instances Policies; supports Warm Pools and Instance Refresh; seamlessly integrates with ALB/NLB/GWLB, SQS, and CodeDeploy.
- **Disadvantages**: Slower scale-out response (minutes vs milliseconds for AWS Lambda or ~30s for ECS Fargate) unless Warm Pools are configured; stateful workloads require externalizing sessions to ElastiCache/DynamoDB (`District M2 B12` / `State M1 S1-12`); cannot scale instances vertically (changing `t3.small` to `t3.large` requires launching a new Launch Template version + Instance Refresh).

### When to Use vs. When NOT to Use
- **Use EC2 Auto Scaling** when running long-lived virtual-machine workloads, custom OS/kernel services, stateful legacy binaries that scale horizontally behind an ALB/NLB, GPU/high-memory compute fleets, or self-managed ECS EC2 / EKS node groups.
- **Do NOT use EC2 Auto Scaling** for short-lived event-driven microservices (<15 min) where [AWS Lambda](./aws-lambda.md) is cheaper and faster, containerized apps without OS-management needs where **ECS Fargate** fits better, or single-node dev VMs where a standalone [Amazon EC2](./amazon-ec2.md) instance suffices.

---

## 2. Architecture

EC2 Auto Scaling operates as a regional AWS control plane managing three core constructs: a **Launch Template** (versioned instance blueprint), an **Auto Scaling Group** (capacity bounds, Multi-AZ Private Subnets, health check rules, and Target Group attachments), and **Scaling Policies** (CloudWatch-driven Target Tracking, Step, Scheduled, or Predictive actions).

```mermaid
flowchart TB
    Users["Internet Clients"] -->|"HTTPS 443"| ALB["Application Load Balancer (Public Subnets AZ-a and AZ-b)"]
    ALB -->|"L7 Health Check and Traffic (HTTP 8080)"| TG["ALB Target Group (instance type)"]

    subgraph VPC["Amazon VPC (us-east-1) - Private App Subnets"]
        subgraph AZA["Availability Zone us-east-1a"]
            EC2A["EC2 Instances (Private Subnet 1a)"]
        end
        subgraph AZB["Availability Zone us-east-1b"]
            EC2B["EC2 Instances (Private Subnet 1b)"]
        end
        Warm["Warm Pool (Stopped Pre-Initialized Instances)"]
    end

    TG --> EC2A
    TG --> EC2B
    ASG["EC2 Auto Scaling Control Plane (Min 2 / Desired 2 / Max 6)"] -->|"Launches from Latest Version"| LT["EC2 Launch Template (AMI, IMDSv2, gp3 Encrypted, IAM Profile)"]
    ASG -->|"Rebalances and Health-Checks"| EC2A
    ASG -->|"Rebalances and Health-Checks"| EC2B
    Warm -->|"Fast Scale-Out Promotion"| ASG
    CW["CloudWatch Metrics and Alarms (CPU, RequestCountPerTarget)"] -->|"Triggers Target Tracking / Step Policy"| ASG
    ASG -->|"Lifecycle Events"| SNS["SNS Ops Notifications / EventBridge"]
```

### Internal Components & Mechanics

1. **Launch Templates vs. Deprecated Launch Configurations**:
   - **Launch Configurations are legacy and deprecated** (AWS removed console creation entry points for new Launch Configurations and no longer adds new EC2 features to them).
   - **Launch Templates (`aws ec2 create-launch-template`)** support **versioning** (`$Default`, `$Latest`, or explicit version numbers `1`, `2`), **Mixed Instances Policies** (combining On-Demand base + Spot capacity across multiple instance types like `t3.medium`, `t3a.medium`, `m5.large`), **IMDSv2 enforcement** (`HttpTokens=required`), **`gp3` encrypted EBS root/data volumes**, **T2/T3 Unlimited mode**, **Capacity Reservations**, and **Tag Specifications** applied atomically at launch to both instances and EBS volumes.
2. **Multi-AZ Private Subnet Spanning & Capacity Rebalancing**:
   - An ASG configured across `Private-App-1a` and `Private-App-1b` tries to distribute instances **evenly across AZs** (`BalanceAZs`). If one AZ loses capacity or an instance terminates, ASG launches replacements in the healthy AZ and rebalances later.
   - Placing ASG nodes strictly in **Private Subnets** (`MapPublicIpOnLaunch=false`) ensures zero direct internet exposure; outbound package/AWS calls transit a [NAT Gateway](../02-Networking/nat-gateway.md) or [VPC Endpoints](../02-Networking/vpc-endpoints.md).
   - Enabling **Capacity Rebalancing (`--capacity-rebalance`)** proactively launches replacement Spot instances *before* EC2 sends the 2-minute Spot interruption notice.
3. **EC2 vs. ELB Health Checks & Grace Period**:
   - **EC2 Health Check (Default)**: Inspects only AWS hypervisor/system/instance status checks. **Trap**: If Nginx or your Node.js process crashes (`HTTP 502/500` or port `8080` down) while the Linux kernel remains alive, `EC2` reports `Healthy` and broken nodes stay in rotation!
   - **ELB Health Check (Mandatory behind ALB/NLB)**: ASG queries the ALB Target Group health state. If ALB marks a target `unhealthy` after failed `/health` probes, ASG transitions the instance to `Unhealthy`, terminates it, and launches a replacement.
   - **Health Check Grace Period (`--health-check-grace-period`, e.g., `300` seconds)**: Countdown starting when the instance enters `InService`. During this window, ASG ignores `unhealthy` ELB statuses so User Data scripts have time to install packages, start the app, and warm up. Setting this too low (`30s`) causes an endless **boot-kill-reboot loop**!
4. **Scaling Policy Types**:
   - **Target Tracking Scaling**: Pick a metric and target value (e.g., `ASGAverageCPUUtilization = 60` or `ALBRequestCountPerTarget = 800`). ASG automatically creates/manages scale-out and scale-in CloudWatch alarms using proportional control. Best default for 90% of workloads.
   - **Step Scaling**: Define custom CloudWatch Alarms and step adjustments (e.g., CPU `70–85%` -> `+1` instance; CPU `>85%` -> `+3` instances). Ideal when you need **asymmetric scaling** (fast aggressive scale-out, conservative slow scale-in) or custom multi-condition thresholds.
   - **Scheduled Scaling**: Pre-scales capacity ahead of known diurnal peaks or flash sales (`cron` expression in UTC, e.g., `0 8 * * MON-FRI` -> `MinSize=4`) before traffic arrives.
   - **Predictive Scaling**: Analyzes up to 14 days of historical CloudWatch load patterns using ML to forecast daily/weekly peaks and schedule capacity proactively.
5. **Instance Refresh & Warm Pools**:
   - **Instance Refresh**: Performs automated rolling replacements across an ASG whenever you update a Launch Template (new golden AMI, security patch, User Data change). Uses `MinHealthyPercentage` (e.g., `90%`), `MaxHealthyPercentage` (e.g., `110%` to surge-replace safely), `InstanceWarmup`, and **Checkpoints** + **Auto-Rollback** on CloudWatch Alarm breach.
   - **Warm Pools**: Pre-launches EC2 instances up to `MaxGroupPreparedCapacity`, runs User Data initialization, and moves them into **`Stopped`** (paying only EBS volume cost, zero EC2 hourly billing!), **`Running`**, or **`Hibernated`** state. On scale-out, ASG starts a pre-baked Warm Pool instance instead of cold-booting from scratch. Note: Warm Pools do **not** support Spot instances or Mixed Instances Policies containing Spot.

---

## 3. Prerequisites

1. **AWS Account & IAM Permissions**:
   - Console/CLI operator role (`LabRole` / `HengHaTeamRole` / Administrator) requires `autoscaling:*`, `ec2:CreateLaunchTemplate`, `ec2:CreateLaunchTemplateVersion`, `ec2:RunInstances`, `iam:PassRole` (for the EC2 Instance Profile), `elasticloadbalancing:DescribeTargetGroups`, and `cloudwatch:PutMetricAlarm`.
   - Ensure the AWS **Service-Linked Role** `AWSServiceRoleForAutoScaling` exists (created automatically on first ASG creation, or explicitly via `aws iam create-service-linked-role --aws-service-name autoscaling.amazonaws.com`).
2. **Default Region**: **`us-east-1` (`N. Virginia`)**.
3. **Dependent AWS Resources**:
   - **VPC** with ≥2 **Private App Subnets** (`us-east-1a`, `us-east-1b`) having outbound path via NAT Gateway and/or VPC Endpoints (SSM, S3).
   - **Application Load Balancer (ALB)** in ≥2 Public Subnets + **Target Group** (`target-type: instance`, health check `/health`, deregistration delay tuned e.g. `30s`–`60s`).
   - **Security Groups**: `App-SG` permitting inbound app traffic (`8080`) **strictly from `ALB-SG`** (zero SSH port `22` from `0.0.0.0/0`!).
   - **EC2 IAM Instance Profile**: With `AmazonSSMManagedInstanceCore` (for Session Manager access without SSH) and least-privilege app permissions.
4. **Local CLI Tools**: AWS CLI v2 (`aws --version >= 2.15`), `jq` (optional JSON helper).

---

## 4. AWS Console: Complete Implementation

### Task A: Create a Versioned Launch Template (`prod-web-lt`)

1. Open AWS Console, verify top-right Region is **`US East (N. Virginia) us-east-1`**, and search **`EC2`**.
2. Left navigation -> **Instances** -> **Launch Templates** -> click **Create launch template**.
3. **Launch template name and description**:
   - **Launch template name**: `prod-web-lt`
   - **Template version description**: `v1-al2023-imdsv2-gp3-encrypted`
   - Check **Provide guidance to help me set up a template that I can use with EC2 Auto Scaling**.
4. **Application and OS Images (Amazon Machine Image)**:
   - Select **Amazon Linux 2023 AMI** (`64-bit (x86)` or `arm64` matching your app; default `t3.small`/`t3.medium` uses `x86_64`).
5. **Instance type**: Select `t3.small` (or leave blank if overriding via Mixed Instances Policy in the ASG).
6. **Key pair (login)**: Select **Don't include in launch template** (use **AWS Systems Manager Session Manager** instead of SSH keys for zero SSH exposure!).
7. **Network settings**:
   - Do **not** select a Subnet here (subnets belong to the ASG so instances span Multi-AZs cleanly!).
   - **Security groups**: Select `App-SG` (inbound app port from `ALB-SG` only).
   - Expand **Advanced network configuration** -> Verify **Auto-assign public IP** is **Disable** (or omitted for private subnets).
8. **Storage (volumes)**:
   - Set **Volume 1 (AMI Root)**: Size **`20` GiB**, Volume type **`gp3`** (`3000` IOPS, `125` MB/s), **Delete on termination**: **Yes**, **Encrypted**: **Yes** (AWS-managed `aws/ebs` or Customer-managed KMS CMK).
9. **Resource tags**:
   - Add tags: `Name=prod-web-asg-node`, `env=production`, `project=state-skill`.
   - Under **Resource types**, check both **Instances** and **Volumes** (ensures EBS volumes inherit cost-allocation tags!).
10. **Advanced details**:
    - **IAM instance profile**: Select `EC2-App-Profile` (contains `AmazonSSMManagedInstanceCore`).
    - **Detailed CloudWatch monitoring**: **Enable** (gives **1-minute metrics** instead of 5-minute basic metrics, making Auto Scaling react 5x faster!).
    - **Metadata accessible**: **Enabled**; **Metadata version**: **V2 only (token required)** (`IMDSv2` — mandatory security defense against SSRF!).
    - **User data**: Paste bootstrap script installing/starting the web server and `/health` endpoint on port `8080`.
11. Click **Create launch template**.

### Task B: Create the Multi-AZ Auto Scaling Group (`prod-web-asg`)

1. EC2 left menu -> **Auto Scaling** -> **Auto Scaling Groups** -> **Create Auto Scaling group**.
2. **Step 1 — Choose launch template**:
   - **Auto Scaling group name**: `prod-web-asg`
   - **Launch template**: Select `prod-web-lt`; **Version**: select **Latest** (or `$Default` if you prefer controlled version promotion before Refresh).
   - Click **Next**.
3. **Step 2 — Choose instance launch options**:
   - **Instance type requirements**: Keep Launch Template setting (`t3.small`) OR select **Override launch template** -> **Combine purchase options and instance types** (e.g., `On-Demand base: 2`, `On-Demand above base: 50%`, `Spot: 50%`, Spot allocation: **Price capacity optimized**, instance types `t3.small`, `t3a.small`, `t3.medium`).
   - **Network -> VPC**: Select `prod-vpc`.
   - **Availability Zones and subnets**: Select **`prod-private-app-1a`** (`us-east-1a`) and **`prod-private-app-1b`** (`us-east-1b`). **Never select public subnets for app tiers!**
   - Click **Next**.
4. **Step 3 — Configure advanced options**:
   - **Load balancing**: Select **Attach to an existing load balancer** -> **Choose from your load balancer target groups** -> select `prod-app-tg` (`HTTP:8080`).
   - **VPC Lattice integration**: None (unless using Lattice).
   - **Health checks -> Additional health check types**: Check **Turn on Elastic Load Balancing health checks**!
   - **Health check grace period**: **`300`** seconds (adjust to boot duration + 60s buffer).
   - **Additional settings**: Check **Enable group metrics collection within CloudWatch** (populates `GroupDesiredCapacity`, `GroupInServiceInstances`, `GroupPendingInstances` for dashboards/alarms!).
   - Click **Next**.
5. **Step 4 — Configure group size and scaling**:
   - **Desired capacity**: `2`, **Min desired capacity**: `2`, **Max desired capacity**: `6`.
   - **Automatic scaling**: Select **Target tracking scaling policy**:
     - **Policy name**: `tt-cpu-60`
     - **Metric type**: **Average CPU utilization** (or **Application Load Balancer request count per target** e.g. `800`)
     - **Target value**: `60`
     - **Instance warmup**: `180` seconds.
   - **Instance scale-in protection**: Leave unchecked unless running stateful batch workers that must finish mid-task.
   - Click **Next**.
6. **Step 5 — Add notifications** (Optional/Recommended):
   - Click **Add notification** -> choose SNS topic `ops-asg-alerts` -> select events **Launch**, **Terminate**, **Fail to launch**, **Fail to terminate**.
7. **Step 6 — Add tags**:
   - Add `env=production`, `owner=<competitor-id>`, `service=web-tier` (ensure **Tag new instances** is checked).
8. **Step 7 — Review** -> click **Create Auto Scaling group**.

### Task C: Configure Warm Pool, Scheduled Scaling & Trigger Instance Refresh

1. Open **Auto Scaling Groups** -> click `prod-web-asg` -> **Instance management** tab -> scroll to **Warm pool** -> **Create warm pool**:
   - **Warm pool instance state**: **Stopped** (saves EC2 compute cost while keeping EBS & bootstrapped app ready).
   - **Pool minimum size**: `1` (or `2`); **Maximum prepared capacity**: **Specify** `4` (or keep default linked to ASG `MaxSize`).
   - Check **Reuse instances on scale-in** (returns scaled-in instances to Warm Pool instead of terminating!). Click **Create**.
2. Go to **Automatic scaling** tab -> **Scheduled actions** -> **Create scheduled action**:
   - **Name**: `morning-prewarm-weekdays`, **Min**: `4`, **Desired**: `4`, **Max**: `8`, **Recurrence**: **Cron** `30 2 * * 1-5` (UTC = `08:00 IST` Mon–Fri), **Time zone**: `UTC` (or `Asia/Kolkata`). Click **Create**.
3. Go to **Instance refresh** tab -> **Start instance refresh** (after publishing Launch Template `v2`):
   - **Minimum healthy percentage**: `90%` (or `100%` with **Maximum healthy percentage**: `120%` so ASG surges new nodes before draining old ones!).
   - **Instance warmup**: `180`s; Check **Enable skip matching**; optionally enable **Rollback on alarm** pointing to ALB `5XX` alarm -> **Start instance refresh**.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Set Context & Pre-Existing Resource Variables

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

# Populate existing networking/ALB values from your VPC & ALB setup
export PRIV_SUBNET_A="subnet-xxxxxxxxxxxxxxxxa"
export PRIV_SUBNET_B="subnet-xxxxxxxxxxxxxxxxb"
export APP_SG_ID="sg-xxxxxxxxxxxxxxxxx"
export TG_ARN="arn:aws:elasticloadbalancing:us-east-1:${ACCOUNT_ID}:targetgroup/prod-app-tg/1234567890abcdef"
export INSTANCE_PROFILE_NAME="EC2-App-Profile"
export SNS_TOPIC_ARN="arn:aws:sns:us-east-1:${ACCOUNT_ID}:ops-asg-alerts"
```
- **Explanation**: Sets strict `us-east-1` context and captures reusable IDs/ARNs without hardcoding credentials or real account IDs.

### Step 2: Create Launch Template with IMDSv2, Encrypted `gp3`, Detailed Monitoring & User Data

```bash
# Resolve latest Amazon Linux 2023 x86_64 AMI dynamically via SSM Public Parameter
export AL2023_AMI=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --region $AWS_REGION --query 'Parameter.Value' --output text)
echo "Resolved AMI: $AL2023_AMI"

# Base64-encode User Data script (starts simple health + web server on port 8080)
cat << 'EOF' > /tmp/userdata.sh
#!/bin/bash
dnf update -y
dnf install -y nginx
cat << 'CONF' > /etc/nginx/conf.d/app.conf
server {
    listen 8080;
    location /health { return 200 "OK\n"; add_header Content-Type text/plain; }
    location / { return 200 "Healthy ASG Node\n"; add_header Content-Type text/plain; }
}
CONF
systemctl enable --now nginx
EOF
USER_DATA_B64=$(base64 -w 0 /tmp/userdata.sh)

# Create Launch Template JSON spec cleanly
cat << EOF > /tmp/lt-data.json
{
  "ImageId": "${AL2023_AMI}",
  "InstanceType": "t3.small",
  "IamInstanceProfile": { "Name": "${INSTANCE_PROFILE_NAME}" },
  "Monitoring": { "Enabled": true },
  "MetadataOptions": {
    "HttpEndpoint": "enabled",
    "HttpTokens": "required",
    "HttpPutResponseHopLimit": 1
  },
  "NetworkInterfaces": [{
    "DeviceIndex": 0,
    "AssociatePublicIpAddress": false,
    "Groups": ["${APP_SG_ID}"]
  }],
  "BlockDeviceMappings": [{
    "DeviceName": "/dev/xvda",
    "Ebs": {
      "VolumeSize": 20,
      "VolumeType": "gp3",
      "Iops": 3000,
      "Throughput": 125,
      "Encrypted": true,
      "DeleteOnTermination": true
    }
  }],
  "UserData": "${USER_DATA_B64}",
  "TagSpecifications": [
    {
      "ResourceType": "instance",
      "Tags": [
        {"Key": "Name", "Value": "prod-web-asg-node"},
        {"Key": "env", "Value": "production"}
      ]
    },
    {
      "ResourceType": "volume",
      "Tags": [
        {"Key": "Name", "Value": "prod-web-asg-vol"},
        {"Key": "env", "Value": "production"}
      ]
    }
  ]
}
EOF

export LT_ID=$(aws ec2 create-launch-template \
  --launch-template-name prod-web-lt \
  --version-description "v1-al2023-imdsv2-gp3" \
  --launch-template-data file:///tmp/lt-data.json \
  --region $AWS_REGION \
  --query 'LaunchTemplate.LaunchTemplateId' --output text)
echo "Created Launch Template ID: $LT_ID"
```
- **Parameters explained**:
  - `HttpTokens=required`: Enforces IMDSv2 session tokens to block SSRF credential theft.
  - `AssociatePublicIpAddress=false`: Keeps nodes strictly private inside VPC subnets.
  - `Monitoring.Enabled=true`: Enables 1-minute CloudWatch EC2 metrics for faster autoscaling reaction.
  - `Encrypted=true` + `VolumeType=gp3`: Encrypts root EBS volume at rest and provides `3000` baseline IOPS (`District M2 B28`).
- **Expected output**: `Created Launch Template ID: lt-0abc1234def567890` (Capture **`$LT_ID`**).

### Step 3: Create Multi-AZ Auto Scaling Group with ELB Health Checks & Notifications

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name prod-web-asg \
  --launch-template "LaunchTemplateId=${LT_ID},Version=\$Latest" \
  --min-size 2 \
  --max-size 6 \
  --desired-capacity 2 \
  --vpc-zone-identifier "${PRIV_SUBNET_A},${PRIV_SUBNET_B}" \
  --target-group-arns "${TG_ARN}" \
  --health-check-type ELB \
  --health-check-grace-period 300 \
  --default-instance-warmup 180 \
  --capacity-rebalance \
  --tags Key=Name,Value=prod-web-asg,PropagateAtLaunch=true Key=env,Value=production,PropagateAtLaunch=true \
  --region $AWS_REGION

# Enable 1-minute ASG Group Metrics in CloudWatch
aws autoscaling enable-metrics-collection \
  --auto-scaling-group-name prod-web-asg \
  --granularity "1Minute" \
  --region $AWS_REGION

# Attach SNS Lifecycle Notifications
aws autoscaling put-notification-configuration \
  --auto-scaling-group-name prod-web-asg \
  --topic-arn "${SNS_TOPIC_ARN}" \
  --notification-types \
    "autoscaling:EC2_INSTANCE_LAUNCH" \
    "autoscaling:EC2_INSTANCE_LAUNCH_ERROR" \
    "autoscaling:EC2_INSTANCE_TERMINATE" \
    "autoscaling:EC2_INSTANCE_TERMINATE_ERROR" \
  --region $AWS_REGION
```
- **Parameters explained**:
  - `--vpc-zone-identifier`: Comma-separated Private App Subnets across two AZs (`us-east-1a`, `us-east-1b`).
  - `--health-check-type ELB --health-check-grace-period 300`: Replaces targets that fail ALB `/health` checks after allowing 300s boot/warmup time.
  - `--launch-template "...,Version=\$Latest"`: Escaped `\$Latest` in bash so shell doesn't expand `$Latest` to empty string!
- **Expected output**: Empty exit code `0` on success; verify with `describe-auto-scaling-groups`.

### Step 4: Configure Target Tracking, Step Scaling & Scheduled Scaling (`District M1 A04/A15`)

```bash
# 1. Target Tracking Policy (Average CPU = 60%)
export TT_POLICY_ARN=$(aws autoscaling put-scaling-policy \
  --auto-scaling-group-name prod-web-asg \
  --policy-name tt-cpu-60 \
  --policy-type TargetTrackingScaling \
  --estimated-instance-warmup 180 \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 60.0,
    "DisableScaleIn": false
  }' \
  --region $AWS_REGION \
  --query 'PolicyARN' --output text)
echo "Target Tracking ARN: $TT_POLICY_ARN"

# 2. Step Scaling Policy (Asymmetric burst scale-out for sudden traffic spikes)
export STEP_POLICY_ARN=$(aws autoscaling put-scaling-policy \
  --auto-scaling-group-name prod-web-asg \
  --policy-name step-burst-scale-out \
  --policy-type StepScaling \
  --adjustment-type ChangeInCapacity \
  --metric-aggregation-type Average \
  --estimated-instance-warmup 180 \
  --step-adjustments '[
    {"MetricIntervalLowerBound": 0, "MetricIntervalUpperBound": 15, "ScalingAdjustment": 1},
    {"MetricIntervalLowerBound": 15, "ScalingAdjustment": 3}
  ]' \
  --region $AWS_REGION \
  --query 'PolicyARN' --output text)

# Bind Step Scaling Policy to a High-CPU CloudWatch Alarm (>75% = +1, >90% = +3)
aws cloudwatch put-metric-alarm \
  --alarm-name prod-web-asg-burst-cpu \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 75 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=AutoScalingGroupName,Value=prod-web-asg \
  --alarm-actions "${STEP_POLICY_ARN}" \
  --region $AWS_REGION

# 3. Scheduled Scaling Action (Pre-warm daily weekday traffic at 02:30 UTC)
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name prod-web-asg \
  --scheduled-action-name weekday-morning-prewarm \
  --recurrence "30 2 * * 1-5" \
  --time-zone "UTC" \
  --min-size 4 \
  --desired-capacity 4 \
  --max-size 8 \
  --region $AWS_REGION
```
- **Expected output**: Prints `Target Tracking ARN: arn:aws:autoscaling:us-east-1:<ACCOUNT_ID>:scalingPolicy:...` (Capture **`$TT_POLICY_ARN`** and **`$STEP_POLICY_ARN`**).

### Step 5: Configure Warm Pool & Execute Zero-Downtime Instance Refresh

```bash
# Attach Warm Pool in Stopped state with Instance Reuse on Scale-In
aws autoscaling put-warm-pool \
  --auto-scaling-group-name prod-web-asg \
  --pool-state Stopped \
  --min-size 1 \
  --max-group-prepared-capacity 4 \
  --instance-reuse-policy '{"ReuseOnScaleIn": true}' \
  --region $AWS_REGION

# Suppose you create Launch Template v2 (e.g., new AMI or User Data) -> Roll out with Instance Refresh
export REFRESH_ID=$(aws autoscaling start-instance-refresh \
  --auto-scaling-group-name prod-web-asg \
  --strategy Rolling \
  --preferences '{
    "MinHealthyPercentage": 90,
    "MaxHealthyPercentage": 120,
    "InstanceWarmup": 180,
    "SkipMatching": true,
    "AutoRollback": true,
    "ScaleInProtectedInstances": "Ignore"
  }' \
  --region $AWS_REGION \
  --query 'InstanceRefreshId' --output text)
echo "Started Instance Refresh ID: $REFRESH_ID"

# Monitor Instance Refresh progress
aws autoscaling describe-instance-refreshes \
  --auto-scaling-group-name prod-web-asg \
  --instance-refresh-ids "${REFRESH_ID}" \
  --query 'InstanceRefreshes[0].{Status:Status,PctComplete:PercentageComplete,Reason:StatusReason}' \
  --region $AWS_REGION
```
- **Expected output**:
```json
{
    "Status": "InProgress",
    "PctComplete": 50,
    "Reason": "Waiting for instances to warm up before continuing."
}
```

### Step 6: Manual Scaling, Process Suspension & Safe Modification

```bash
# Temporarily adjust Desired Capacity manually (respecting Min/Max bounds)
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name prod-web-asg \
  --desired-capacity 3 \
  --honor-cooldown \
  --region $AWS_REGION

# Suspend AZRebalance or ScheduledActions during maintenance window
aws autoscaling suspend-processes \
  --auto-scaling-group-name prod-web-asg \
  --scaling-processes AZRebalance ScheduledActions \
  --region $AWS_REGION

# Resume all processes after maintenance
aws autoscaling resume-processes \
  --auto-scaling-group-name prod-web-asg \
  --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**EC2 Auto Scaling** is a **continuously running AWS regional control-plane service** (there is no global "Start/Stop ASG service" switch), while the **EC2 instances it manages** have active VM lifecycles and hourly/per-second billing.

1. **Create & Enable (`create-auto-scaling-group`)**: Immediately initiates instance provisioning up to `DesiredCapacity`, attaches targets to ALB Target Groups, and activates health-check monitoring.
2. **Pause / Disable Scaling (`suspend-processes`)**: You can selectively pause `Launch`, `Terminate`, `HealthCheck`, `ReplaceUnhealthy`, `AZRebalance`, `AlarmNotification`, or `ScheduledActions` without destroying instances—crucial when manually debugging a failing node so ASG doesn't terminate it mid-investigation (`State M1 S1-19`)!
3. **Stop Compute Without Deleting ASG (Scale-to-Zero)**: To stop incurring EC2 compute charges temporarily in dev/test, update `--min-size 0 --desired-capacity 0` (also delete/reduce any Warm Pool via `delete-warm-pool` so EBS costs stop). Remember: EC2 instances inside an active ASG should **never be stopped directly from the EC2 console**, because ASG detects the stopped state as unhealthy (`EC2` health check failure) and **terminates and replaces them automatically**! (Exception: **Standby** state via `enter-standby`, or **Warm Pool** `Stopped` state!).
4. **Standby Mode (`enter-standby` / `exit-standby`)**: Safely removes an instance from the ALB Target Group (`Connection Draining`), pauses health-check replacement, lets you troubleshoot via SSM Session Manager, and restores it cleanly into service.
5. **Restart / Rolling Replacement (`start-instance-refresh` / `terminate-instance-in-auto-scaling-group`)**: Because ASG instances are stateless, "restarting the fleet" cleanly means running **Instance Refresh** (for rolling zero-downtime replacement) or detaching/terminating single unhealthy instances.
6. **Delete (`delete-auto-scaling-group`)**: Deleting an ASG terminates all managed instances and Warm Pool instances (wait for scale-to-0, or pass `--force-delete`), then delete the Launch Template separately.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    ALB["Application Load Balancer (Public Subnets)"] -->|"HTTP 8080 + Target Health"| ASG["EC2 Auto Scaling Group (Private Subnets)"]
    SQS["Amazon SQS Queue"] -->|"ApproximateNumberOfMessagesVisible"| CW["CloudWatch Metric Math (BacklogPerInstance)"]
    CW -->|"Triggers Target Tracking / Step"| ASG
    ASG -->|"Lifecycle Hook (Terminating)"| EB["Amazon EventBridge Rule"]
    EB -->|"Triggers Log Shipper"| SSM["SSM Run Command / Lambda"]
    EC2["ASG EC2 Instance"] -->|"Pulls DB Creds / Config"| SM["Secrets Manager (via VPC Endpoint)"]
```

### Integration 1: Application Load Balancer + EC2 Auto Scaling (`Web Tier HA`)
- **Source -> Destination**: Internet -> **ALB** (Public Subnets) -> **ALB Target Group** -> **ASG EC2 Instances** (Private App Subnets).
- **Purpose**: Distributes L7 HTTP/HTTPS traffic across healthy Multi-AZ nodes, terminates ACM TLS certificates, and feeds application-level health checks back to ASG.
- **Prerequisites**: ALB + Target Group (`target-type: instance`) created; `ALB-SG` and `App-SG` created; ASG `HealthCheckType=ELB`.
- **IAM & Network**: Service-linked role `AWSServiceRoleForAutoScaling` registers/deregisters EC2 instances with the Target Group automatically; `App-SG` allows inbound TCP `<APP_PORT>` strictly from `ALB-SG`.
- **Console Steps**: Create Target Group (`instance`) -> Create ALB (`Public Subnets`) -> Attach Target Group in ASG **Load balancing** settings -> Enable **ELB health checks**.
- **CLI Commands**:
  ```bash
  aws autoscaling attach-load-balancer-target-groups \
    --auto-scaling-group-name prod-web-asg \
    --target-group-arns "${TG_ARN}" --region us-east-1
  aws autoscaling update-auto-scaling-group \
    --auto-scaling-group-name prod-web-asg \
    --health-check-type ELB --health-check-grace-period 300 --region us-east-1
  ```
- **Testing & Troubleshooting**: Verify `TargetHealth.State == healthy` via `aws elbv2 describe-target-health`; if targets flap, inspect Security Group port, `/health` HTTP `200` response, and increase `--health-check-grace-period`.

### Integration 2: Amazon SQS Queue-Depth Scaling (`Backlog-Per-Instance`)
- **Source -> Destination**: **Amazon SQS Queue** -> **CloudWatch Metric Math** -> **ASG Target Tracking Policy** -> **Worker EC2 ASG**.
- **Purpose**: Dynamically scales worker EC2 nodes proportional to unprocessed queue messages rather than CPU (vital when jobs are I/O-bound!).
- **Prerequisites**: SQS queue `worker-jobs-queue`; Worker ASG enabled with Group Metrics (`GroupInServiceInstances`).
- **IAM & Network**: EC2 Instance Profile allows `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`; Private Subnets reach SQS via NAT Gateway or SQS VPC Interface Endpoint (`com.amazonaws.us-east-1.sqs`).
- **CLI Command (Custom Metric Math Target Tracking)**:
  ```bash
  aws autoscaling put-scaling-policy \
    --auto-scaling-group-name worker-asg \
    --policy-name sqs-backlog-per-instance \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{
      "CustomizedMetricSpecification": {
        "Metrics": [
          {"Id": "m1", "MetricStat": {"Metric": {"Namespace": "AWS/SQS", "MetricName": "ApproximateNumberOfMessagesVisible", "Dimensions": [{"Name": "QueueName", "Value": "worker-jobs-queue"}]}, "Stat": "Average"}, "ReturnData": false},
          {"Id": "m2", "MetricStat": {"Metric": {"Namespace": "AWS/AutoScaling", "MetricName": "GroupInServiceInstances", "Dimensions": [{"Name": "AutoScalingGroupName", "Value": "worker-asg"}]}, "Stat": "Average"}, "ReturnData": false},
          {"Id": "e1", "Expression": "m1 / m2", "Label": "BacklogPerInstance", "ReturnData": true}
        ]
      },
      "TargetValue": 50.0
    }' --region us-east-1
  ```
- **Testing**: Push 250 test messages into SQS; verify `BacklogPerInstance` exceeds `50` and ASG scales from `2` to `5` instances.

### Integration 3: Lifecycle Hooks + EventBridge + SSM (`Graceful Shutdown & Log Capture`)
- **Purpose**: Holds a terminating EC2 instance in `Terminating:Wait` for up to 3600s so an EventBridge-triggered SSM Run Command or Lambda flushes final logs to S3 and completes long transactions before termination.
- **CLI Command**:
  ```bash
  aws autoscaling put-lifecycle-hook \
    --lifecycle-hook-name graceful-drain-logs \
    --auto-scaling-group-name prod-web-asg \
    --lifecycle-transition autoscaling:EC2_INSTANCE_TERMINATING \
    --heartbeat-timeout 300 \
    --default-result CONTINUE \
    --region us-east-1
  ```

---

## 8. Security and Encryption

1. **Encryption at Rest**:
   - Always configure `"Encrypted": true` on every `BlockDeviceMappings` entry in the Launch Template (or enable **EBS Default Encryption** account-wide in `us-east-1` via `aws ec2 enable-ebs-encryption-by-default`).
   - Use **Customer-Managed KMS Keys (CMK)** when compliance or auditing (`State M1 S1-14`) is required; grant the AWS Service-Linked Role **`AWSServiceRoleForAutoScaling`** permission in the KMS Key Policy (`kms:Encrypt`, `kms:Decrypt`, `kms:ReEncrypt*`, `kms:GenerateDataKey*`, `kms:DescribeKey`, and `kms:CreateGrant` with `kms:GrantIsForAWSResource: true`) — **without this KMS grant, ASG silently fails to launch encrypted EC2 instances!**
2. **Encryption in Transit**:
   - Terminate public HTTPS (`TLS 1.2/1.3` via ACM) at the ALB; optionally use internal HTTPS (`ALB -> Target`) if compliance mandates end-to-end TLS inside the VPC.
   - Enforce **IMDSv2 (`HttpTokens=required`)** in the Launch Template so local metadata API calls require a `PUT` session token and resist SSRF attacks.
3. **Network & Identity Security**:
   - Launch ASG instances strictly in **Private Subnets** (`AssociatePublicIpAddress=false`), zero SSH port `22` inbound (`0.0.0.0/0` forbidden; use **SSM Session Manager**!), and SG-to-SG chaining (`ALB-SG -> App-SG`).
   - Attach least-privilege IAM Instance Profiles; never hardcode AWS keys inside User Data (User Data is base64-readable to anyone with `ec2:DescribeLaunchTemplateVersions` — pull secrets at runtime from **AWS Secrets Manager** or **SSM Parameter Store SecureString**!).

### Security Checklist
- **[Mandatory]** Enforce IMDSv2 (`HttpTokens=required`, `HttpPutResponseHopLimit=1`) in Launch Templates.
- **[Mandatory]** Encrypt all EBS volumes in Launch Template (`Encrypted=true`) and enable account-wide EBS default encryption in `us-east-1`.
- **[Mandatory]** Place ASG instances exclusively in **Private Subnets** across `>=2` AZs with zero `0.0.0.0/0` SSH (`22`) ingress.
- **[Mandatory]** Store DB passwords/API keys in **Secrets Manager / SSM SecureString**, never inside Launch Template User Data.
- **[Recommended]** Grant `AWSServiceRoleForAutoScaling` explicit `kms:CreateGrant` access in custom KMS CMK Key Policies.
- **[Recommended]** Use **SSM Session Manager** (`AmazonSSMManagedInstanceCore`) instead of EC2 Key Pairs.
- **[Competition-Specific]** Tag both `instance` and `volume` resources in Launch Template `TagSpecifications` (`WSC2024` / `District M1 A21` cost-allocation hygiene).

---

## 9. Monitoring

- **ASG Group Metrics (1-Minute via `enable-metrics-collection`)** (`AWS/AutoScaling`):
  - `GroupMinSize`, `GroupMaxSize`, `GroupDesiredCapacity`, `GroupInServiceInstances`, `GroupPendingInstances`, `GroupTerminatingInstances`, `GroupWarmPoolDesiredCapacity`, `GroupWarmPoolRunningCapacity`.
- **EC2 Metrics (`AWS/EC2`) & CloudWatch Agent Metrics (`CWAgent`)**:
  - `CPUUtilization`, `NetworkIn`/`NetworkOut`, `StatusCheckFailed`. Note: EC2 hypervisor **does NOT expose OS RAM or Disk usage** natively — install **CloudWatch Agent** via Launch Template User Data or golden AMI to emit `mem_used_percent` and `disk_used_percent`!
- **CloudWatch Alarms & Dashboards**:
  - Alarm when `GroupInServiceInstances < MinSize` for 3 minutes -> SNS Alert (detects capacity exhaustion or broken User Data loops!).
  - Alarm on ALB `HTTPCode_ELB_5XX_Count` & `UnHealthyHostCount > 0` (`State M1 S1-06`).
- **CloudTrail Events**:
  - Logs `CreateAutoScalingGroup`, `UpdateAutoScalingGroup`, `PutScalingPolicy`, `StartInstanceRefresh`, `TerminateInstanceInAutoScalingGroup`, and `CreateLaunchTemplateVersion` for auditability.

---

## 10. Verification

```bash
export AWS_REGION="us-east-1"

# 1. Inspect ASG configuration, health check type, grace period, and instance health
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names prod-web-asg \
  --query 'AutoScalingGroups[0].{Min:MinSize,Max:MaxSize,Desired:DesiredCapacity,HealthType:HealthCheckType,Grace:HealthCheckGracePeriod,Subnets:VPCZoneIdentifier,Instances:Instances[*].{Id:InstanceId,AZ:AvailabilityZone,Life:LifecycleState,Health:HealthStatus}}' \
  --region $AWS_REGION

# 2. Verify recent scaling activities (launches, terminations, errors)
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name prod-web-asg \
  --max-items 5 \
  --query 'Activities[*].{Time:StartTime,Status:StatusCode,Desc:Description,Cause:Cause}' \
  --region $AWS_REGION --output table

# 3. Verify ALB Target Group sees all ASG nodes as healthy
aws elbv2 describe-target-health \
  --target-group-arn "${TG_ARN}" \
  --query 'TargetHealthDescriptions[*].{Id:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}' \
  --region $AWS_REGION --output table

# 4. Verify Warm Pool status
aws autoscaling describe-warm-pool \
  --auto-scaling-group-name prod-web-asg --region $AWS_REGION
```
- **Success indicators**: Instances spread across `us-east-1a` and `us-east-1b`, `LifecycleState: InService`, `HealthStatus: Healthy`, ALB Target Group `State: healthy`, scaling activities `StatusCode: Successful`.
- **Failure indicators**: Rapid cycling of `Terminating` -> `Pending` instances in `describe-scaling-activities` or `StatusCode: Failed` (usually KMS CMK permission error, invalid subnet IP exhaustion, or grace period too short).

---

## 11. Troubleshooting

### Case 1: Boot-Kill-Reboot Endless Termination Loop
- **Symptom**: Instances launch, enter `InService`, and are immediately terminated 60–90 seconds later repeatedly.
- **Diagnosis**: `ELB` health check is failing before the instance finishes User Data installation, or `/health` endpoint returns non-`200`.
- **Diagnostic Commands**:
  ```bash
  aws autoscaling describe-scaling-activities --auto-scaling-group-name prod-web-asg --max-items 5 --region us-east-1
  aws elbv2 describe-target-health --target-group-arn "${TG_ARN}" --region us-east-1
  ```
- **Root Cause**: `--health-check-grace-period` (`e.g. 30s`) is shorter than User Data execution time, OR `App-SG` blocks ALB health check traffic on `<APP_PORT>`, OR `/health` path returns `404`/`502`.
- **Fix**: Increase `--health-check-grace-period 300`, verify `App-SG` allows inbound `<APP_PORT>` from `ALB-SG`, and fix `/health` endpoint.
- **Verification**: Observe new instances reach `TargetHealth.State: healthy` and stay `InService` beyond grace period.

### Case 2: ASG Fails to Launch Encrypted Instances (`Client.InvalidKMSKey.InvalidState` or `UnauthorizedOperation`)
- **Symptom**: `describe-scaling-activities` shows `StatusCode: Failed` — `"The volume ... could not be attached"` or instance immediately terminates during launch.
- **Diagnosis**: Launch Template uses a Customer-Managed KMS CMK for EBS encryption, but `AWSServiceRoleForAutoScaling` lacks `kms:CreateGrant` permission on that key.
- **Diagnostic Commands**:
  ```bash
  aws autoscaling describe-scaling-activities --auto-scaling-group-name prod-web-asg --query 'Activities[0].StatusMessage' --region us-east-1
  aws kms get-key-policy --key-id "<KMS_KEY_ID>" --policy-name default --region us-east-1
  ```
- **Root Cause**: KMS CMK Key Policy omits `arn:aws:iam::<ACCOUNT_ID>:role/aws-service-role/autoscaling.amazonaws.com/AWSServiceRoleForAutoScaling`.
- **Fix**: Add KMS Key Policy statement granting `AWSServiceRoleForAutoScaling` `kms:Encrypt`, `kms:Decrypt`, `kms:ReEncrypt*`, `kms:GenerateDataKey*`, `kms:DescribeKey`, and `kms:CreateGrant` (conditioned on `kms:GrantIsForAWSResource=true`).
- **Verification**: Observe next scaling activity status becomes `Successful` and encrypted EBS volume attaches.

### Case 3: Target Tracking Policy Never Scales Out Under High Load
- **Symptom**: Traffic rises sharply, but ASG stays at `DesiredCapacity = 2`.
- **Diagnosis**: Check whether `MaxSize` is already reached, scaling processes (`Launch`) are suspended, or `MetricName` is missing/wrongly scoped.
- **Diagnostic Commands**:
  ```bash
  aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names prod-web-asg --query 'AutoScalingGroups[0].{Desired:DesiredCapacity,Max:MaxSize,Suspended:SuspendedProcesses}' --region us-east-1
  aws cloudwatch describe-alarms --alarm-name-prefix "TargetTracking-prod-web-asg" --region us-east-1
  ```
- **Root Cause**: Common traps: (1) `SuspendedProcesses` contains `Launch` or `AlarmNotification`, (2) `ALBRequestCountPerTarget` uses malformed `ResourceLabel` (`app/<alb-name>/<id>/targetgroup/<tg-name>/<id>`), or (3) `Desired == MaxSize`.
- **Fix**: Run `aws autoscaling resume-processes`, raise `MaxSize`, or correct the `ResourceLabel` format.
- **Verification**: Trigger test load and confirm CloudWatch alarm transitions to `ALARM` and `DesiredCapacity` increments.

### Case 4: Launch Template Update Not Affecting Running Instances
- **Symptom**: Created Launch Template `v2` with updated User Data/AMI, but existing ASG nodes remain on `v1`.
- **Diagnosis**: Updating a Launch Template never modifies already-running instances automatically; ASG only uses the new version for *future* launches unless refreshed.
- **Diagnostic Commands**:
  ```bash
  aws autoscaling describe-auto-scaling-instances --query 'AutoScalingInstances[?AutoScalingGroupName==`prod-web-asg`].{Id:InstanceId,LTVer:LaunchTemplate.Version}' --region us-east-1
  ```
- **Root Cause**: ASG was pointed to fixed version `1` instead of `$Latest`/`$Default`, or `start-instance-refresh` was never triggered.
- **Fix**: Update ASG to `Version=\$Latest` (or explicit `"2"`), then run `aws autoscaling start-instance-refresh --auto-scaling-group-name prod-web-asg`.
- **Verification**: Run `describe-auto-scaling-instances` after refresh finishes and confirm all instances report `LTVer: "2"`.

---

## 12. Cost and Cleanup

### Cost Drivers & Billing Traps
- **EC2 Auto Scaling Control Plane**: **$0.00/month** (free orchestration).
- **Underlying Resources**: EC2 instances (On-Demand vs Spot savings up to 70–90%), EBS `gp3` volumes (billed even for **`Stopped` Warm Pool** instances!), Detailed Monitoring (`$2.10/instance/month` for first 7 metrics if >10 metrics enabled — keep custom alarms lean), and cross-AZ data transfer (`$0.01/GB` each direction if traffic crosses AZs).
- **Cost Trap**: Scaling `Desired=0` while leaving a **Warm Pool** (`MinSize > 0`) keeps EBS volumes and `Running` warm instances incurring charges! Always tear down Warm Pools when parking environments.

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Remove Warm Pool and Scheduled Actions first
aws autoscaling delete-warm-pool --auto-scaling-group-name prod-web-asg --force-delete --region $AWS_REGION
aws autoscaling delete-scheduled-action --auto-scaling-group-name prod-web-asg --scheduled-action-name weekday-morning-prewarm --region $AWS_REGION

# 2. Delete CloudWatch Alarms & ASG (force-delete terminates instances & scaling policies)
aws cloudwatch delete-alarms --alarm-names prod-web-asg-burst-cpu --region $AWS_REGION
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name prod-web-asg --force-delete --region $AWS_REGION

# 3. Wait until ASG is fully deleted before deleting Launch Template
aws ec2 delete-launch-template --launch-template-name prod-web-lt --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Use Launch Templates ONLY**: Never build Launch Configurations (deprecated, fails modern security/IMDSv2 checks).
- **Mandatory ASG Settings**:
  1. **Multi-AZ Private Subnets** (`us-east-1a` + `us-east-1b`), zero public IPs (`AssociatePublicIpAddress=false`).
  2. **ELB Health Checks ON** + realistic **`HealthCheckGracePeriod`** (`180`–`300s`).
  3. **IMDSv2 (`HttpTokens=required`)** + **`gp3` Encrypted EBS** + **SSM Profile** (no SSH port `22`).
  4. **Stateless Session Warning (`District M2 B12` / `State M1 S1-12`)**: Never rely on local disk or ALB sticky sessions inside an ASG — store sessions in **ElastiCache Redis** or **DynamoDB** so scale-in and Instance Refresh cause zero user logouts!
  5. **Rapid CLI One-Liner Check**:
     ```bash
     aws autoscaling describe-auto-scaling-groups --region us-east-1 --query 'AutoScalingGroups[*].{Name:AutoScalingGroupName,Min:MinSize,Max:MaxSize,Desired:DesiredCapacity,Health:HealthCheckType}' --output table
     ```

---

## 14. Official References

- [Amazon EC2 Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [EC2 Launch Templates Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
- [Health Checks for Auto Scaling Instances](https://docs.aws.amazon.com/autoscaling/ec2/userguide/healthchecks.html)
- [Target Tracking, Step, and Scheduled Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
- [Warm Pools for Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [Replacing Instances Using Instance Refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)
- [AWS CLI v2 Auto Scaling Reference](https://docs.aws.amazon.com/cli/latest/reference/autoscaling/index.html)
