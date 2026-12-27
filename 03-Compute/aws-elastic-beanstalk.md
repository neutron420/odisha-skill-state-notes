# AWS Elastic Beanstalk

## 1. Introduction

**AWS Elastic Beanstalk** is a managed Platform-as-a-Service (PaaS) orchestration layer that automatically provisions and manages underlying AWS compute infrastructure—**EC2 Auto Scaling Groups**, **Application/Network/Classic Load Balancers**, **Amazon S3 artifact storage**, **CloudWatch Alarms/Logs**, and **EC2 Security Groups**—around your uploaded application code (Python, Node.js, Java, Go, .NET, PHP, Ruby, or Docker). You focus primarily on application code and `.ebextensions` / `.platform` configuration files while retaining full visibility and control over the underlying EC2/ALB/VPC resources.

### Real-World & Competition Use Cases
- **Rapid Zero-Ops Three-Tier Web Deployment**: Deploy a Python Flask/Django or Node.js web service in `us-east-1` inside custom VPC Public/Private Subnets with an Application Load Balancer (`HTTPS:443`), Auto Scaling Group, and Enhanced Health Monitoring in minutes.
- **Asynchronous Background Job Offloading (Worker Environment Tier)**: Run a **Worker Environment** running the built-in **SQS Daemon (`sqsd`)** alongside your application code so long-running PDF/image/order jobs pull safely from Amazon SQS and support scheduled `cron.yaml` tasks.
- **Zero-Downtime Blue/Green Application Upgrades**: Maintain two independent environments (`prod-blue` and `prod-green`) pointing to an **external decoupled RDS database**, validate `prod-green`, and swap CNAME URLs atomically with zero client downtime.

### Advantages & Disadvantages
- **Advantages**: **Zero additional service fee** for Elastic Beanstalk itself (you pay only for EC2, ALB, EBS, and S3); retains full underlying EC2/VPC/SG/SSM control (unlike black-box PaaS); supports **Web** and **Worker** tiers, **Immutable** and **Blue/Green** deployments, and custom **`.ebextensions`** / **`.platform`** hooks.
- **Disadvantages**: Slower deployment/scaling cadence than ECS Fargate or AWS Lambda (~3–8 minutes for full immutable/ASG launches); legacy `.ebextensions` syntax differs on **Amazon Linux 2 / AL2023** (which prefer `.platform/hooks/` and `.platform/nginx/`); **embedded RDS checkbox anti-pattern** ties database destruction directly to environment termination!

### When to Use vs. When NOT to Use
- **Use Elastic Beanstalk** when migrating traditional monolithic or framework-based web apps (Django, Spring Boot, Express, Laravel, single-container Docker) quickly onto managed ALB + EC2 ASG without writing CloudFormation/Terraform from scratch.
- **Do NOT use Elastic Beanstalk** for complex multi-container microservices (use **Amazon ECS on Fargate** or **Amazon EKS**), purely event-driven serverless workflows (use [AWS Lambda](./aws-lambda.md)), or strict IaC-governed enterprise pipelines where Terraform/CloudFormation directly owns ASG + ALB resources.

---

## 2. Architecture

Elastic Beanstalk organizes deployments into **Applications** containing **Application Versions** (versioned ZIP/WAR bundles stored in an S3 staging bucket), **Saved Configurations**, and running **Environments** (**Web Server** or **Worker** tier).

```mermaid
flowchart LR
    Dev["Developer / CodePipeline"] -->|"Uploads ZIP (Code + .ebextensions + .platform)"| S3["Beanstalk S3 Artifact Bucket"]
    EB["Elastic Beanstalk Control Plane"] -->|"Deploys Version"| Env

    subgraph Env["Web Server Environment (Custom VPC us-east-1)"]
        ALB["Application Load Balancer (Public Subnets AZ-a and AZ-b)"] -->|"HTTP 80/8080"| ASG["EC2 Auto Scaling Group (Private Subnets AZ-a and AZ-b)"]
        ASG -->|"Enhanced Health Agent (eb-health)"| CW["CloudWatch Logs and Enhanced Health Metrics"]
    end

    ASG -->|"TCP 5432 / 3306 (SG Chained)"| RDS["External Decoupled Amazon RDS (Private DB Subnets)"]
    ASG -->|"Reads Runtime Secrets"| SM["AWS Secrets Manager / SSM Parameter Store"]
```

### Core Components & Deployment Policies

1. **Web Server Environment vs. Worker Environment**:
   - **Web Server Environment**: Provisions an ALB/NLB (or single instance) + EC2 ASG + reverse proxy (Nginx on AL2/AL2023) forwarding HTTP/HTTPS requests to your web app (`port 8000` / `5000` / `8080`).
   - **Worker Environment**: Provisions an EC2 ASG **without a public Load Balancer** and launches the AWS **SQS Daemon (`sqsd`)** on every EC2 instance. `sqsd` polls a dedicated Amazon SQS queue and executes HTTP `POST` calls to `http://localhost/` on your app; HTTP `200` deletes the SQS message, while non-`200`/timeouts leave it for retry -> DLQ. Supports `cron.yaml` for periodic scheduled SQS tasks!
2. **Deployment Policies (Availability vs. Speed vs. Cost)**:
   - **All at once**: Updates all instances simultaneously. Fastest, zero extra EC2 cost, **causes full downtime** during restart. Never use in production!
   - **Rolling**: Updates fixed batch size/percentage (`e.g., 25%`) at a time. Reduces healthy capacity temporarily (`75%` available) and mixes old+new app versions during deploy.
   - **Rolling with additional batch**: Launches a brand-new batch first, keeping **100% capacity** online, then rolls remaining batches. Zero downtime with small temporary cost.
   - **Immutable (Recommended for Zero-Downtime Single-Env)**: Launches a **brand-new temporary Auto Scaling Group** with the new app version, waits until every new instance passes ALB/EB health checks, moves new instances into the main ASG, and terminates old instances. **Zero downtime, zero version mixing, and clean instant rollback** (just delete temporary ASG!).
   - **Traffic Splitting (Canary)**: Launches new immutable ASG and shifts e.g. `10%` traffic for an evaluation window before promoting `100%`.
   - **Blue/Green Deployment (`Swap Environment URLs`)**: Provision a parallel environment (`prod-green`), test on `prod-green.us-east-1.elasticbeanstalk.com`, then execute **`swap-environment-cnames`** to swap DNS CNAMEs with `prod-blue` instantaneously.
3. **`.ebextensions` vs. `.platform/hooks/` (AL2 / AL2023 Platform Evolution)**:
   - **`.ebextensions/*.config`** (YAML): Executed sequentially in alphabetical order (`01_packages.config`, `02_alb.config`). Supports `option_settings` (`aws:autoscaling:launchconfiguration` / `aws:ec2:vpc` / `aws:elasticbeanstalk:environment:proxy`), `packages`, `files`, `commands`, and `container_commands` (`leader_only: true` runs DB migrations on exactly ONE instance!).
   - **`.platform/hooks/` (`prebuild`, `predeploy`, `postdeploy`) & `.platform/nginx/conf.d/`**: Introduced on **Amazon Linux 2 and Amazon Linux 2023** platforms for executable shell scripts and clean Nginx/proxy overrides without fighting legacy AL1 YAML ordering!
4. **CRITICAL WARNING — Embedded RDS Anti-Pattern**:
   - Elastic Beanstalk includes a UI wizard option (**Configure database**) that creates an RDS instance *inside* the Elastic Beanstalk CloudFormation stack.
   - **NEVER enable Embedded RDS in production or competitions!**
     1. Terminating or rebuilding the Elastic Beanstalk environment **permanently deletes the embedded RDS database** (risking total data loss!).
     2. Blue/Green deployments (`prod-blue` <-> `prod-green`) **cannot share an embedded RDS instance cleanly** — swapping CNAMEs would split user data across two disconnected databases!
   - **Always decouple RDS**: Provision Amazon RDS independently in Private DB Subnets, pass DB endpoint/Secret ARN via Environment Properties, and link EC2 Instance Security Group -> RDS Security Group.

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - Operator role (`LabRole` / `HengHaTeamRole`) requires `elasticbeanstalk:*`, `ec2:*`, `autoscaling:*`, `elasticloadbalancing:*`, `cloudformation:*`, `s3:*`, `cloudwatch:*`, `iam:PassRole`.
   - **Service Role (`aws-elasticbeanstalk-service-role`)**: Trusted by `elasticbeanstalk.amazonaws.com` with `AWSElasticBeanstalkEnhancedHealth` + `AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy` (created automatically on first Console env creation, or manually via CLI!).
   - **EC2 Instance Profile (`aws-elasticbeanstalk-ec2-role`)**: Trusted by `ec2.amazonaws.com` with `AWSElasticBeanstalkWebTier`, `AWSElasticBeanstalkWorkerTier`, `AWSElasticBeanstalkMulticontainerDocker`, plus `AmazonSSMManagedInstanceCore` and `SecretsManagerReadWrite` (scoped to app secret ARN!).
2. **Default Region**: **`us-east-1` (`N. Virginia`)**.
3. **Dependent AWS Resources**:
   - Custom VPC with ≥2 **Public Subnets** (for ALB) and ≥2 **Private App Subnets** (for EC2 ASG nodes via NAT Gateway / VPC Endpoints), plus isolated Private DB Subnets hosting your **decoupled Amazon RDS** instance!
   - Optional: ACM TLS certificate in `us-east-1` for `HTTPS:443` ALB listener.
4. **Local Tools**: AWS CLI v2 (`aws elasticbeanstalk ...`), `zip`, and optionally the dedicated **`eb` CLI** (`awsebcli`) for local developer workflows.

---

## 4. AWS Console: Complete Implementation

### Task A: Create Application & Decoupled Custom-VPC Web Environment (`us-east-1`)

1. Open AWS Console in **`US East (N. Virginia) us-east-1`** -> search **`Elastic Beanstalk`**.
2. Click **Create application** (or **Applications -> Create application**).
3. **Step 1 — Configure environment**:
   - **Environment tier**: Select **Web server environment** (choose **Worker environment** for background SQS jobs).
   - **Application name**: `state-web-app`
   - **Environment name**: `state-web-prod-blue`
   - **Platform**: Choose **Python** (e.g., `Python 3.11 running on 64bit Amazon Linux 2023`) or **Docker**.
   - **Application code**: Choose **Sample application** initially (or **Upload your code** with your `.zip` containing `application.py` / `requirements.txt` + `.ebextensions/`).
   - **Presets**: Choose **High availability** (ALB + Multi-AZ Auto Scaling) instead of Single instance. Click **Next**.
4. **Step 2 — Configure service access**:
   - **Service role**: Select **Use an existing service role** -> `aws-elasticbeanstalk-service-role` (or let EB create it).
   - **EC2 key pair**: Leave **empty** (use **SSM Session Manager** via EC2 Instance Profile instead of SSH!).
   - **EC2 instance profile**: Select **`aws-elasticbeanstalk-ec2-role`**. Click **Next**.
5. **Step 3 — Set up networking, database, and tags**:
   - **VPC**: Select `prod-vpc` (NEVER rely on Default VPC in competition builds!).
   - **Instance settings -> Public IP address**: **Unchecked** (keeps EC2 instances private inside Private Subnets!).
   - **Instance subnets**: Select Private App Subnets (`prod-priv-app-1a`, `prod-priv-app-1b`).
   - **Load balancer subnets**: Check **Visibility: Public** -> select Public Subnets (`prod-pub-1a`, `prod-pub-1b`).
   - **Database**: **DO NOT check "Enable database"!** Keep RDS completely decoupled outside Elastic Beanstalk!
   - **Tags**: Add `env=production`, `tier=web`, `color=blue`. Click **Next**.
6. **Step 4 — Configure instance traffic and scaling**:
   - **Root volume (boot device)**: Volume type **`gp3`** (`3000` IOPS, `125` MB/s), Size `20` GB, check **Encrypted** (or enforce via `.ebextensions` `BlockDeviceMappings` + EBS Default Encryption).
   - **IMDSv1**: Check **Disable IMDSv1** (enforces **IMDSv2**!).
   - **EC2 security groups**: Attach custom `EB-App-SG` if needed to link to decoupled RDS (`RDS-SG` allows inbound `5432` from EB instance SG).
   - **Capacity -> Auto scaling group**: **Load balanced**, Min `2`, Max `6`, Instance types `t3.small`, `t3a.small`.
   - **Scaling triggers**: Metric `CPUUtilization`, Upper `70%`, Lower `30%`.
   - **Load balancer type**: **Application Load Balancer** (shared or dedicated); configure Listener `HTTPS:443` with ACM cert and disable HTTP:80 or redirect via `.ebextensions` / ALB rules. Click **Next**.
7. **Step 5 — Configure updates, monitoring, and logging**:
   - **Health reporting**: **Enhanced** (provides per-instance CPU, latency percentiles `p99`/`p90`, 2xx/4xx/5xx breakdown).
   - **Platform software -> Managed platform updates**: Enable during off-peak maintenance window (weekly minor/patch updates).
   - **Deployment preferences -> Deployment policy**: Select **Immutable** (or **Rolling with additional batch**).
   - **Instance log streaming to CloudWatch Logs**: **Enabled** (`Retention: 14 days`, Lifecycle: Keep logs on termination for audit/debugging!).
   - **Environment properties**: Add `DB_SECRET_ARN = arn:aws:secretsmanager:us-east-1:<ACCT>:secret:prod/rds` and `ENV = production`.
   - Click **Next** -> **Review** -> **Submit**. Wait ~4–6 minutes for Health = **Ok (Green)**.

### Task B: Blue/Green Deployment via `Swap Environment URLs`

1. Once `state-web-prod-blue` is healthy, go to **Environments** -> click **Clone environment** (or create `state-web-prod-green` with identical VPC/subnets/decoupled RDS secret).
2. Deploy the new `v2` application ZIP to `state-web-prod-green` and verify all routes against `http(s)://state-web-prod-green.us-east-1.elasticbeanstalk.com`.
3. Open `state-web-prod-blue` -> **Actions** -> **Swap environment URLs** -> select `state-web-prod-green` -> **Swap**!
4. DNS swaps within ~60 seconds with zero downtime. Keep `prod-blue` running briefly for instant 1-click rollback before terminating it.

---

## 5. AWS CLI: Complete Implementation

### Step 1: Context Variables, S3 Staging Bucket & Service/EC2 Roles

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)

export VPC_ID="vpc-xxxxxxxxxxxxxxxxx"
export PUB_SUB_A="subnet-xxxxxxxxxxxxxpuba"
export PUB_SUB_B="subnet-xxxxxxxxxxxxxpubb"
export PRIV_SUB_A="subnet-xxxxxxxxxxxxpriva"
export PRIV_SUB_B="subnet-xxxxxxxxxxxxprivb"
export APP_SG_ID="sg-xxxxxxxxxxxxxxxxx"

# Ensure Elastic Beanstalk default S3 storage bucket exists in us-east-1
export EB_S3_BUCKET=$(aws elasticbeanstalk create-storage-location --region $AWS_REGION --query 'S3Bucket' --output text)
echo "EB Storage Bucket: $EB_S3_BUCKET"

# Create Service Role & EC2 Instance Profile (skip if already created in IAM)
cat << 'EOF' > /tmp/eb-svc-trust.json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"elasticbeanstalk.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name aws-elasticbeanstalk-service-role --assume-role-policy-document file:///tmp/eb-svc-trust.json 2>/dev/null || true
aws iam attach-role-policy --role-name aws-elasticbeanstalk-service-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSElasticBeanstalkEnhancedHealth
aws iam attach-role-policy --role-name aws-elasticbeanstalk-service-role --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy

cat << 'EOF' > /tmp/eb-ec2-trust.json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name aws-elasticbeanstalk-ec2-role --assume-role-policy-document file:///tmp/eb-ec2-trust.json 2>/dev/null || true
aws iam attach-role-policy --role-name aws-elasticbeanstalk-ec2-role --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier
aws iam attach-role-policy --role-name aws-elasticbeanstalk-ec2-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name aws-elasticbeanstalk-ec2-role 2>/dev/null || true
aws iam add-role-to-instance-profile --instance-profile-name aws-elasticbeanstalk-ec2-role --role-name aws-elasticbeanstalk-ec2-role 2>/dev/null || true
sleep 10
```
- **Explanation**: Provisioning `create-storage-location` retrieves/creates the standard Beanstalk S3 bucket (`elasticbeanstalk-us-east-1-<ACCOUNT_ID>`), and sets up the Service Role + EC2 Instance Profile (with SSM Session Manager access).

### Step 2: Package App with `.ebextensions` & `.platform/hooks/` and Upload Application Version

```bash
mkdir -p /tmp/eb-app/.ebextensions /tmp/eb-app/.platform/hooks/postdeploy
cd /tmp/eb-app

# Simple Python Flask app (application.py is default Elastic Beanstalk WSGI entrypoint)
cat << 'EOF' > application.py
import os
from flask import Flask, jsonify
application = Flask(__name__)

@application.route("/health")
def health():
    return jsonify({"status": "ok"}), 200

@application.route("/")
def index():
    return jsonify({"service": "state-web-app", "version": os.environ.get("APP_VER", "v1")}), 200

if __name__ == "__main__":
    application.run(host="0.0.0.0", port=8000)
EOF
echo "Flask==3.0.3" > requirements.txt

# .ebextensions config: enforce IMDSv2, Encrypted gp3 EBS, CloudWatch Logs streaming & Immutable deploy
cat << 'EOF' > .ebextensions/01-hardening.config
option_settings:
  aws:autoscaling:launchconfiguration:
    DisableIMDSv1: true
    RootVolumeType: gp3
    RootVolumeSize: 20
    RootVolumeIOPS: 3000
    RootVolumeThroughput: 125
  aws:elasticbeanstalk:cloudwatch:logs:
    StreamLogs: true
    DeleteOnTerminate: false
    RetentionInDays: 14
  aws:elasticbeanstalk:command:
    DeploymentPolicy: Immutable
  aws:elasticbeanstalk:environment:process:default:
    HealthCheckPath: /health
    MatcherHTTPCode: 200
EOF

# .platform/hooks/postdeploy executable script (modern AL2/AL2023 hook style)
cat << 'EOF' > .platform/hooks/postdeploy/01-log-marker.sh
#!/bin/bash
echo "Postdeploy completed at $(date -u)" >> /var/log/eb-custom-deploy.log
EOF
chmod +x .platform/hooks/postdeploy/01-log-marker.sh

zip -r -q /tmp/app-v1.zip .
aws s3 cp /tmp/app-v1.zip "s3://${EB_S3_BUCKET}/state-web-app/app-v1.zip" --region $AWS_REGION

aws elasticbeanstalk create-application \
  --application-name state-web-app \
  --description "Production decoupled web app" \
  --region $AWS_REGION

aws elasticbeanstalk create-application-version \
  --application-name state-web-app \
  --version-label "v1.0.0" \
  --source-bundle "S3Bucket=${EB_S3_BUCKET},S3Key=state-web-app/app-v1.zip" \
  --region $AWS_REGION
```
- **Parameters explained**:
  - `.ebextensions/01-hardening.config`: Configures `DisableIMDSv1: true`, `gp3` volume, CloudWatch Log streaming (`RetentionInDays: 14`), `Immutable` deployment policy, and ALB health check `/health`.
  - `chmod +x .platform/hooks/postdeploy/...`: AL2023 strictly skips non-executable `.platform/hooks/` scripts!

### Step 3: Create High-Availability Custom-VPC Environment (`create-environment`)

```bash
# Discover latest Python AL2023 Solution Stack dynamically
export STACK_NAME=$(aws elasticbeanstalk list-available-solution-stacks \
  --query "SolutionStacks[?contains(@, 'Python 3.11 running on 64bit Amazon Linux 2023')]|[0]" \
  --region $AWS_REGION --output text)
echo "Using Solution Stack: $STACK_NAME"

cat << EOF > /tmp/eb-options.json
[
  {"Namespace":"aws:elasticbeanstalk:environment","OptionName":"EnvironmentType","Value":"LoadBalanced"},
  {"Namespace":"aws:elasticbeanstalk:environment","OptionName":"LoadBalancerType","Value":"application"},
  {"Namespace":"aws:elasticbeanstalk:environment","OptionName":"ServiceRole","Value":"aws-elasticbeanstalk-service-role"},
  {"Namespace":"aws:elasticbeanstalk:healthreporting:system","OptionName":"SystemType","Value":"enhanced"},
  {"Namespace":"aws:autoscaling:launchconfiguration","OptionName":"IamInstanceProfile","Value":"aws-elasticbeanstalk-ec2-role"},
  {"Namespace":"aws:autoscaling:launchconfiguration","OptionName":"SecurityGroups","Value":"${APP_SG_ID}"},
  {"Namespace":"aws:autoscaling:asg","OptionName":"MinSize","Value":"2"},
  {"Namespace":"aws:autoscaling:asg","OptionName":"MaxSize","Value":"6"},
  {"Namespace":"aws:ec2:instances","OptionName":"InstanceTypes","Value":"t3.small,t3a.small"},
  {"Namespace":"aws:ec2:vpc","OptionName":"VPCId","Value":"${VPC_ID}"},
  {"Namespace":"aws:ec2:vpc","OptionName":"AssociatePublicIpAddress","Value":"false"},
  {"Namespace":"aws:ec2:vpc","OptionName":"Subnets","Value":"${PRIV_SUB_A},${PRIV_SUB_B}"},
  {"Namespace":"aws:ec2:vpc","OptionName":"ELBSubnets","Value":"${PUB_SUB_A},${PUB_SUB_B}"},
  {"Namespace":"aws:ec2:vpc","OptionName":"ELBScheme","Value":"public"},
  {"Namespace":"aws:elasticbeanstalk:application:environment","OptionName":"APP_VER","Value":"v1.0.0"}
]
EOF

export ENV_ID=$(aws elasticbeanstalk create-environment \
  --application-name state-web-app \
  --environment-name state-web-prod-blue \
  --cname-prefix state-web-prod-blue-${ACCOUNT_ID:0:6} \
  --solution-stack-name "${STACK_NAME}" \
  --version-label "v1.0.0" \
  --option-settings file:///tmp/eb-options.json \
  --tags Key=env,Value=production Key=color,Value=blue \
  --region $AWS_REGION \
  --query 'EnvironmentId' --output text)
echo "Environment ID: $ENV_ID"

aws elasticbeanstalk wait environment-updated --environment-names state-web-prod-blue --region $AWS_REGION
```
- **Expected output**: Captures **`$ENV_ID`** (e.g. `e-abc1234567`) and `wait environment-updated` completes once environment reaches `Ready` & `Green`.

### Step 4: Deploy Update, Restart App Server, Rebuild & Blue/Green CNAME Swap

```bash
# 1. Deploy v2.0.0 to Green environment (assume v2.0.0 & state-web-prod-green created identically)
aws elasticbeanstalk update-environment \
  --environment-name state-web-prod-green \
  --version-label "v2.0.0" \
  --region $AWS_REGION

aws elasticbeanstalk wait environment-updated --environment-names state-web-prod-green --region $AWS_REGION

# 2. Zero-downtime Blue/Green DNS swap
aws elasticbeanstalk swap-environment-cnames \
  --source-environment-name state-web-prod-blue \
  --destination-environment-name state-web-prod-green \
  --region $AWS_REGION

# 3. Soft app restart (Nginx + Gunicorn/WSGI reload without replacing EC2 instances)
aws elasticbeanstalk restart-app-server --environment-name state-web-prod-green --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Elastic Beanstalk** provisions stateful running infrastructure (EC2 ASG + ALB) inside your account—there is **no native single "Pause/Stop Environment" button** in Elastic Beanstalk that keeps EBS/ALB free!

1. **Create (`create-environment`)**: Provisions an AWS CloudFormation stack under the hood creating S3 logs, SG, ALB, Target Group, ASG, EC2 nodes, and Enhanced Health monitoring.
2. **Update (`update-environment`)**: Applies new `--version-label` or `--option-settings` using the configured Deployment Policy (`Rolling`, `RollingWithAdditionalBatch`, `Immutable`, `TrafficSplitting`).
3. **Soft Restart App (`restart-app-server`)**: Restarts the web app daemon (Gunicorn/Puma/Node/Docker) across all instances in the environment without recreating EC2 nodes.
4. **Hard Rebuild (`rebuild-environment`)**: Destroys and recreates ALL underlying AWS resources (`ASG`, `ALB`, `EC2`) inside the environment cleanly using current config (useful if manual console edits caused drift!). Remember: **another critical reason never to use embedded RDS**, because `rebuild-environment` impacts attached managed resources!
5. **"Stop" Compute Temporarily (Scale-to-Zero via ASG)**: To park a dev/staging Elastic Beanstalk environment overnight without terminating its ALB URL/CloudFormation stack, run `update-environment` setting `aws:autoscaling:asg:MinSize=0` and `MaxSize=0` (note: ALB hourly fee `$0.0225/hr` continues unless terminated).
6. **Terminate (`terminate-environment`)**: Deletes the CloudFormation stack, EC2 instances, ASG, and ALB, while retaining Application Versions and Saved Configurations unless explicitly deleted via `delete-application`.

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    CP["CodePipeline / CodeBuild"] -->|"Uploads ZIP + CreateApplicationVersion"| EB["Elastic Beanstalk Web Environment"]
    EB -->|"EC2 Nodes (Private Subnets)"| SM["AWS Secrets Manager (RDS Credentials)"]
    EB -->|"TCP 5432 (SG Chained)"| RDS["Decoupled Amazon RDS PostgreSQL (Multi-AZ)"]
    Web["EB Web Environment"] -->|"SendMessage"| SQS["Amazon SQS Queue"]
    SQS -->|"Polled by sqsd Daemon"| Worker["EB Worker Environment (No ALB)"]
    Worker -->|"POST localhost:8000/"| WorkerApp["Background Job Container / Python"]
```

### Integration 1: Decoupled Amazon RDS + Secrets Manager + Elastic Beanstalk
- **Source -> Destination**: **EB Web/Worker EC2 Instances** (Private App Subnets) -> **AWS Secrets Manager** -> **External Amazon RDS** (Private DB Subnets).
- **Purpose**: Safely persists relational data independently of Elastic Beanstalk's lifecycle so **Blue/Green swaps**, **environment rebuilds**, and **terminations** never destroy your database!
- **IAM & Network**: Attach Secrets Manager read permission (`secretsmanager:GetSecretValue` scoped to specific Secret ARN) to `aws-elasticbeanstalk-ec2-role`; configure `RDS-SG` inbound TCP `5432` strictly from EB's instance Security Group (`APP_SG_ID`).
- **Testing & Troubleshooting**: Retrieve `DB_SECRET_ARN` via `boto3` inside `application.py` on startup; check `/var/log/web.stdout.log` if DB connection times out (usually missing `RDS-SG` rule or missing Secrets Manager VPC Endpoint/NAT!).

### Integration 2: Elastic Beanstalk Web Tier -> Amazon SQS -> Elastic Beanstalk Worker Tier
- **Purpose**: Web tier responds instantly (`HTTP 202`) by pushing heavy report generation/email jobs to SQS, while an EB **Worker Environment** (`EnvironmentType=Worker`) runs `sqsd` to pull messages, invoke `http://localhost/`, and execute periodic jobs via `cron.yaml`.
- **CLI Snippet (Create Worker Environment)**:
  ```bash
  aws elasticbeanstalk create-environment \
    --application-name state-web-app \
    --environment-name state-worker-prod \
    --tier Name=Worker,Type=SQS/HTTP \
    --solution-stack-name "${STACK_NAME}" \
    --version-label "v1.0.0" \
    --option-settings Namespace=aws:elasticbeanstalk:sqsd,OptionName=WorkerQueueURL,Value="https://sqs.us-east-1.amazonaws.com/${ACCOUNT_ID}/worker-jobs" \
    --region us-east-1
  ```

### Integration 3: CodePipeline -> Elastic Beanstalk (`Automated CI/CD Deploy`)
- **Purpose**: Automates Git/CodeCommit push -> CodeBuild test/zip -> Elastic Beanstalk deployment action (with optional Manual Approval stage prior to deploy!).

---

## 8. Security and Encryption

1. **Encryption at Rest**:
   - Enable **account-wide EBS Default Encryption** in `us-east-1` (`aws ec2 enable-ebs-encryption-by-default`) because Elastic Beanstalk's `aws:autoscaling:launchconfiguration` namespace historically lacks a direct `RootVolumeEncrypted` option on some platforms — **enabling EBS Default Encryption guarantees every Beanstalk EC2 root volume is encrypted automatically!**
   - S3 staging bucket created by Beanstalk uses SSE-S3 encryption by default; verify **Block Public Access** stays ON on `elasticbeanstalk-us-east-1-*`.
2. **Encryption in Transit**:
   - Attach an **ACM TLS certificate** to the Beanstalk ALB Listener (`Port 443`, `Protocol HTTPS`, `SSLPolicy ELBSecurityPolicy-TLS13-1-2-2021-06`) via `.ebextensions/02-https.config` (`aws:elbv2:listener:443`) and redirect `HTTP:80` -> `HTTPS:443`!
3. **Hardening EC2 Nodes & Secrets**:
   - Enforce **`DisableIMDSv1: true`** (`IMDSv2`), place EC2 nodes in **Private Subnets** (`AssociatePublicIpAddress: false`), leave **EC2 Key Pair empty** (use SSM Session Manager), and never store DB passwords in plaintext `Environment Properties` (`aws:elasticbeanstalk:application:environment`)—pass the **Secrets Manager ARN** instead!

### Security Checklist
- **[Mandatory]** Never use Elastic Beanstalk's **Embedded RDS** feature in production or competitions — provision RDS externally.
- **[Mandatory]** Enable **EBS Default Encryption** in `us-east-1` and enforce **`DisableIMDSv1: true`** via `.ebextensions` or Console.
- **[Mandatory]** Place EC2 instances in **Private Subnets** (`AssociatePublicIpAddress: false`) with zero SSH `0.0.0.0/0` inbound rules.
- **[Mandatory]** Store DB credentials in **AWS Secrets Manager / SSM SecureString**, never plaintext EB environment properties.
- **[Recommended]** Terminate TLS 1.3/1.2 on ALB Listener `443` via ACM and enable **Enhanced Health Reporting** + CloudWatch Log streaming (`DeleteOnTerminate: false`).
- **[Optional]** Attach **AWS WAF** directly to the Elastic Beanstalk-managed ALB ARN for SQLi/XSS/rate-limit protection.

---

## 9. Monitoring

- **Enhanced Health Reporting (`SystemType: enhanced`)**:
  - Installs the Elastic Beanstalk health agent on every EC2 node, reporting per-instance status (`Ok`, `Info`, `Warning`, `Degraded`, `Severe`), application HTTP `2xx`/`3xx`/`4xx`/`5xx` rates, latency percentiles (`p99`, `p90`, `p50`), CPU load, and memory usage (`HealthStatus`, `ApplicationRequests5xx`, `ApplicationLatencyP99`) in CloudWatch (`AWS/ElasticBeanstalk`)!
- **CloudWatch Logs Streaming**:
  - Streams `/var/log/eb-engine.log`, `/var/log/eb-hooks.log`, `/var/log/web.stdout.log`, `/var/log/nginx/error.log`, and `/var/log/nginx/access.log` directly to `/aws/elasticbeanstalk/<env-name>/...`!
- **CloudWatch Alarms & Managed Notifications**:
  - Configure `aws:elasticbeanstalk:sns:topics:Notification Endpoint` to send email/SNS alerts on environment health state degradation (`Ok -> Degraded/Severe`).
- **CloudTrail Auditing**:
  - Logs `CreateEnvironment`, `UpdateEnvironment`, `SwapEnvironmentCNAMEs`, `TerminateEnvironment`, and underlying CloudFormation/EC2 API calls.

---

## 10. Verification

```bash
export AWS_REGION="us-east-1"

# 1. Check Environment Status, Health, HealthStatus (Green/Yellow/Red), CNAME & Running Version
aws elasticbeanstalk describe-environments \
  --environment-names state-web-prod-blue \
  --query 'Environments[0].{Name:EnvironmentName,Status:Status,Health:Health,HealthStatus:HealthStatus,Version:VersionLabel,CNAME:CNAME}' \
  --region $AWS_REGION

# 2. Inspect Enhanced Instance-Level Health Metrics
aws elasticbeanstalk describe-environment-health \
  --environment-name state-web-prod-blue \
  --attribute-names All \
  --region $AWS_REGION

# 3. View recent Environment Events (diagnose deploy failures fast!)
aws elasticbeanstalk describe-events \
  --environment-name state-web-prod-blue \
  --max-items 10 \
  --query 'Events[*].{Time:EventDate,Severity:Severity,Msg:Message}' \
  --region $AWS_REGION --output table

# 4. Functional HTTP endpoint check against CNAME
EB_CNAME=$(aws elasticbeanstalk describe-environments --environment-names state-web-prod-blue --query 'Environments[0].CNAME' --output text --region $AWS_REGION)
curl -sf "http://${EB_CNAME}/health"
```
- **Success indicators**: `Status: Ready`, `Health: Green`, `HealthStatus: Ok`, `curl` returns `{"status":"ok"}`.

---

## 11. Troubleshooting

### Case 1: Environment Health Turns `Red` / `Severe` Immediately After Deploying Code
- **Symptom**: Deployment fails or rolls back; `Health: Red`, `100.0 % of the requests are failing with HTTP 5xx`.
- **Diagnosis**: Web server failed to start, listens on wrong port (AL2023 Nginx proxies to `port 8000` by default unless `PORT` configured!), or health check path `/health` returns `404`.
- **Diagnostic Commands**:
  ```bash
  aws elasticbeanstalk describe-events --environment-name state-web-prod-blue --severity ERROR --region us-east-1
  aws logs tail "/aws/elasticbeanstalk/state-web-prod-blue/var/log/web.stdout.log" --since 15m --region us-east-1
  ```
- **Root Cause**: Missing dependency in `requirements.txt`, wrong WSGI entrypoint (`application.py` / `application` callable missing in Python), or app bound to `127.0.0.1` instead of `0.0.0.0` / wrong port.
- **Fix**: Fix `application.py` / `Procfile` (`web: gunicorn --bind 127.0.0.1:8000 application:application`), verify `/health` returns `200`, and redeploy new application version.
- **Verification**: Deployment finishes cleanly and `HealthStatus` returns to `Ok`.

### Case 2: `.platform/hooks/` Script Silently Ignored or Fails Deployment on AL2023
- **Symptom**: Deployment fails with `Permission denied` in `eb-hooks.log` or custom Nginx/setup script never executes.
- **Diagnosis**: On Amazon Linux 2 / AL2023, scripts inside `.platform/hooks/` MUST carry executable permissions (`chmod +x`) and Unix LF line endings (not Windows CRLF!).
- **Diagnostic Command**:
  ```bash
  aws logs tail "/aws/elasticbeanstalk/state-web-prod-blue/var/log/eb-hooks.log" --since 15m --region us-east-1
  ```
- **Root Cause**: Zip created on Windows stripped POSIX `+x` mode bits or saved `\r\n` (`^M`) line endings.
- **Fix**: Convert line endings (`dos2unix`), apply `chmod +x .platform/hooks/*/*`, and package ZIP preserving permissions (or use a Linux/WSL zip build inside CodeBuild).
- **Verification**: Check `eb-hooks.log` for exit code `0` on `postdeploy` hook.

### Case 3: Instances Stuck Waiting on Initialization in Private Subnets (ALB Target `Unhealthy` / Timeout)
- **Symptom**: EC2 instances launch in Private Subnets, never join ALB, and CloudFormation times out after ~20 minutes.
- **Diagnosis**: Private Subnet lacks outbound route to S3/CloudFormation/CloudWatch/pip/npm registries because no **NAT Gateway** (or required VPC Endpoints) exists!
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --filters Name=vpc-id,Values=${VPC_ID} --region us-east-1
  aws elasticbeanstalk describe-events --environment-name state-web-prod-blue --max-items 15 --region us-east-1
  ```
- **Root Cause**: Beanstalk EC2 instances in Private Subnets need internet/AWS API access to download the application ZIP from S3, install `pip`/`npm` packages, and signal CloudFormation!
- **Fix**: Ensure Private App Subnet Route Tables point `0.0.0.0/0 -> nat-<id>` (and attach an S3 Gateway Endpoint).
- **Verification**: Launch succeeds and `cURL` against ALB DNS returns HTTP `200`.

### Case 4: `Immutable` Deployment Fails Because `MaxSize` or IP Address Limit Hit
- **Symptom**: `Failed to deploy application` citing `InsufficientFreeAddressesInSubnet` or quota errors during `Immutable` deploy.
- **Diagnosis**: `Immutable` temporarily **doubles** running EC2 count (old ASG + new ASG simultaneously) until health checks pass.
- **Fix**: Ensure Private App Subnets (`/24` recommended = 251 usable IPs) have spare IP headroom and account EC2 vCPU limits comfortably cover `2 x MaxSize`.

---

## 12. Cost and Cleanup

### Cost Model & Traps
- **Elastic Beanstalk Service Fee**: **$0.00**.
- **Underlying Resources**: EC2 instances, EBS `gp3` volumes, ALB (`~$16.20/mo` + LCU), NAT Gateway (`~$32.40/mo` if created solely for EB), and S3 staging bucket versions.
- **Cost Traps**:
  1. Leftover orphaned **Application Versions** accumulate `.zip` files in S3 indefinitely unless an **Application Version Lifecycle Policy** (`MaxCountRule` / `MaxAgeRule`) or S3 Lifecycle policy is configured!
  2. Running an ALB for every tiny microservice (`$16.20/mo` each) — share an ALB across environments using `LoadBalancerIsShared=true` where appropriate.

### Safe Dependency-Ordered Cleanup

```bash
export AWS_REGION="us-east-1"

# 1. Terminate both Blue & Green Environments cleanly (deletes underlying CloudFormation/ASG/ALB/EC2)
aws elasticbeanstalk terminate-environment --environment-name state-web-prod-blue --region $AWS_REGION
aws elasticbeanstalk terminate-environment --environment-name state-web-prod-green --region $AWS_REGION 2>/dev/null || true

aws elasticbeanstalk wait environment-terminated --environment-names state-web-prod-blue --region $AWS_REGION

# 2. Delete Application (also deletes saved versions; pass --terminate-env-by-force if needed)
aws elasticbeanstalk delete-application --application-name state-web-app --terminate-env-by-force --region $AWS_REGION

# 3. Clean up S3 artifact objects & CloudWatch Log Groups if no longer needed
aws s3 rm "s3://${EB_S3_BUCKET}/state-web-app/" --recursive --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **NEVER Check "Enable Database" (Embedded RDS) inside Elastic Beanstalk**: Always deploy **Amazon RDS independently** in Private DB Subnets and pass Secrets Manager ARN via environment properties. Evaluators penalize coupled DB lifecycles and Blue/Green data loss!
- **Deployment Policy Choice**: Choose **`Immutable`** for zero-downtime clean rollbacks in single-environment setups, or **Blue/Green (`swap-environment-cnames`)** for zero-risk production releases.
- **Security Hygiene**: Disable IMDSv1 (`DisableIMDSv1: true`), keep EC2 nodes in Private Subnets (`AssociatePublicIpAddress: false`), leave SSH Key Pair empty (use SSM), and enable **EBS Default Encryption** in `us-east-1`.
- **Platform Hooks Warning**: Remember `.ebextensions` uses YAML (`option_settings`), whereas AL2/AL2023 custom scripts belong in executable `.platform/hooks/postdeploy/*.sh`!
- **Rapid Verification One-Liner**:
  ```bash
  aws elasticbeanstalk describe-environments --region us-east-1 --query 'Environments[*].{Name:EnvironmentName,Status:Status,Health:Health,Version:VersionLabel,CNAME:CNAME}' --output table
  ```

---

## 14. Official References

- [AWS Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- [Deployment Policies and Settings](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html)
- [Blue/Green Deployments with Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.CNAMESwap.html)
- [Customizing with `.ebextensions`](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ebextensions.html)
- [Extending Amazon Linux 2 / AL2023 Platforms (`.platform/hooks`)](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-linux-extend.html)
- [Decoupling RDS Databases from Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/AWSHowTo.RDS.html)
- [AWS CLI v2 Elastic Beanstalk Reference](https://docs.aws.amazon.com/cli/latest/reference/elasticbeanstalk/index.html)
