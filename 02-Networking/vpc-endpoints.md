# Amazon VPC Endpoints (Gateway & Interface)

## 1. Introduction
**Amazon VPC Endpoints** (`vpce-...`) provide private, scalable connectivity between resources inside an Amazon VPC and supported AWS services (or AWS PrivateLink services) without traversing an Internet Gateway (IGW), NAT Gateway, VPN, or AWS Direct Connect connection. Traffic stays completely inside the private AWS backbone network, eliminating public internet exposure and cutting NAT Gateway data processing charges (`$0.045/GB`).

AWS provides two fundamentally different VPC Endpoint architectures for consuming AWS services:
1. **Gateway Endpoints** (Route-table prefix-list target; **FREE**; **Amazon S3** and **Amazon DynamoDB** only).
2. **Interface Endpoints** (Powered by [AWS PrivateLink](./aws-privatelink.md); places Elastic Network Interfaces with private IPs in your subnets; supports **100+ AWS services** including `ecr.api`, `ecr.dkr`, `ssm`, `ssmmessages`, `ec2messages`, `logs`, `kms`, `secretsmanager`, and also S3 for hybrid access).

### Real-World & Competition Examples
- **Zero-NAT Private Subnets (Cost & Security)**: Private ECS Fargate tasks or private EC2 instances pull Docker images from Amazon ECR (`ecr.api` + `ecr.dkr` + `s3` Gateway), ship logs to CloudWatch (`logs`), read/write DynamoDB (`dynamodb` Gateway), and accept remote shells via SSM Session Manager (`ssm`, `ssmmessages`, `ec2messages`) with **zero Internet Gateway and zero NAT Gateway**.
- **IndiaSkills 2025 (`District M2 B15` & `State M1 S1-15`)**: Mitigating S3 data exfiltration risk by deploying an **S3 VPC Gateway Endpoint** combined with an S3 Bucket Policy that restricts access to `aws:SourceVpc` / `aws:SourceVpce` and explicitly denies direct public internet paths.
- **WSC2024 Day 1 & Day 2 Automated Scoring**:
  - **Day 1 (`Criterion B1`)**: `Is ECR endpoint configured` (`0.50` mark).
  - **Day 2 (`Criterion B2`)**: `Is ECR endpoint configured` (`0.50`), `Is DynamoDB endpoint configured` (`0.50`), and `Is S3 endpoint configured` (`0.50`) — **1.50 easy automated marks** on Day 2 alone, plus lower NAT Gateway costs (`Cost Ratio [CR]`)!

### Gateway vs. Interface Endpoints Comparison
| Feature | Gateway Endpoint | Interface Endpoint (PrivateLink) |
|---|---|---|
| **Supported Services** | **Amazon S3** and **Amazon DynamoDB** ONLY | `ecr.api`, `ecr.dkr`, `ssm`, `ssmmessages`, `ec2messages`, `logs`, `kms`, `secretsmanager`, `sts`, `kinesis-streams`, `s3` (optional hybrid), etc. |
| **Mechanism** | Injects an AWS-managed Prefix List (`pl-xxxx`) route into selected **VPC Route Tables** targeting `vpce-xxxx` | Creates an **Elastic Network Interface (ENI)** with private IPs in selected **Subnets** across AZs |
| **Cost (`us-east-1`)** | **$0.00/hr and $0.00/GB (100% FREE!)** | **`$0.01/hr` per AZ ENI + `$0.01/GB` data processed** |
| **DNS Behavior** | Still resolves to public service IP ranges, routed privately via Route Table prefix list | With **`PrivateDnsEnabled=true`**, resolves standard service DNS (e.g., `api.ecr.us-east-1.amazonaws.com`) to the private ENI IP (`10.x.x.x`) |
| **Security Filtering** | VPC Endpoint Policy + Bucket/Table Policy (`aws:SourceVpce` / `aws:SourceVpc`) + Workload SG Outbound (`pl-xxxx` or `443`) | Dedicated **Endpoint Security Group** (Inbound `TCP 443` from VPC CIDR/SGs) + VPC Endpoint Policy |
| **Cross-VPC / On-Prem Access** | **NO** (only usable from inside the same VPC) | **YES** (accessible over VPC Peering, Transit Gateway, VPN, and Direct Connect!) |

### When to Use vs. When NOT to Use
- **Always use Gateway Endpoints** for **S3 and DynamoDB** in every private VPC—they are **100% free**, save NAT Gateway `$0.045/GB` data processing fees, and allow strict `aws:SourceVpce` / `aws:SourceVpc` bucket policy enforcement.
- **Use Interface Endpoints** when private workloads (ECS Fargate, VPC Lambda, private EC2 without NAT) must reach AWS APIs (`ecr.api`, `ecr.dkr`, `ssm`, `logs`, `secretsmanager`, `kms`) privately, OR when on-premises/TGW-peered networks must reach S3 privately (`com.amazonaws.us-east-1.s3` Interface Endpoint).
- **Do NOT add 20 unused Interface Endpoints** in a low-traffic competition account that already uses a single shared NAT Gateway—each unused Interface Endpoint adds `~$7.30/mo` per AZ (`$14.60/mo` for 2 AZs), hurting your **Cost Ratio `[CR]`**! Deploy only the endpoints actually required by your architecture (`s3`, `dynamodb`, `ecr.api`, `ecr.dkr`, plus `ssm`/`logs` when running private EC2/ECS without NAT).

---

## 2. Architecture

### Internal Packet Flow: Gateway vs. Interface Endpoints
```mermaid
flowchart LR
    subgraph PrivateSubnets["Private App / ECS / Lambda Subnets (10.10.11.0/24, 10.10.12.0/24)"]
        App["ECS Task / EC2 / VPC Lambda (App-SG)"]
        RT["Private Route Table: pl-s3 -> vpce-gw-s3 & pl-ddb -> vpce-gw-ddb"]
        ENI_ECR["Interface ENIs: ecr.api, ecr.dkr, ssm, logs (Endpoint-SG: TCP 443)"]
    end

    subgraph AWSBackbone["Private AWS Backbone (us-east-1)"]
        S3["Amazon S3 (Bucket Policy: aws:SourceVpce)"]
        DDB["Amazon DynamoDB (FeedbackTable / cloudraiser-iot)"]
        ECR["Amazon ECR Control Plane & Docker Auth"]
        SSM["SSM & CloudWatch Logs"]
    end

    App -->|"1. API/Auth Lookup (Private DNS -> 10.10.x.x:443)"| ENI_ECR --> ECR
    App -->|"2. ECR Image Layers / S3 PUT-GET (Prefix List Route)"| RT -->|"Gateway Endpoint (Free)"| S3
    App -->|"3. DynamoDB Query/PutItem (Prefix List Route)"| RT -->|"Gateway Endpoint (Free)"| DDB
    App -->|"4. Session Manager / Task Logs (Private DNS -> 10.10.x.x:443)"| ENI_ECR --> SSM
```

### Critical Architectural Mechanics
1. **Gateway Endpoint Prefix List Precedence**: When you attach an S3 Gateway Endpoint to `Private-RT`, AWS injects a route `pl-63a5400a -> vpce-0abc...` (`us-east-1` S3 prefix list). Because a prefix list covering S3 public CIDR blocks is **more specific** than `0.0.0.0/0 -> nat-xxx`, S3 traffic automatically bypasses the NAT Gateway and travels over the Gateway Endpoint!
2. **Interface Endpoint Private DNS (`PrivateDnsEnabled`)**: Requires **both** `enableDnsSupport = true` AND `enableDnsHostnames = true` on the VPC. AWS attaches a hidden Route 53 Private Hosted Zone rule inside the VPC so `api.ecr.us-east-1.amazonaws.com`, `logs.us-east-1.amazonaws.com`, and `ssm.us-east-1.amazonaws.com` resolve directly to the Interface Endpoint's private ENI IP addresses across your AZs.
3. **Why ECS Fargate Private ECR Pulls Need 3 Endpoints**:
   - `ecr.api` -> authentication token & `DescribeImages`
   - `ecr.dkr` -> Docker registry manifest & layer pointers
   - **`s3` Gateway Endpoint** -> ECR stores actual compressed Docker image layers in AWS-managed S3 buckets and returns an S3 presigned URL to Fargate/Docker! Without the S3 Gateway Endpoint (or NAT), `ecr.api` and `ecr.dkr` succeed and then the image pull **hangs downloading layers from S3**!

---

## 3. Prerequisites
- **AWS Account & Role**: `us-east-1` using `LabRole`, `HengHaTeamRole`, or IAM admin permissions.
- **Required IAM Permissions**:
  - `ec2:CreateVpcEndpoint`, `ec2:ModifyVpcEndpoint`, `ec2:DeleteVpcEndpoints`, `ec2:DescribeVpcEndpoints`, `ec2:DescribeVpcEndpointServices`, `ec2:DescribePrefixLists`
  - `ec2:ModifyVpcAttribute`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateTags`
  - `s3:PutBucketPolicy` (for locking down S3 buckets via `aws:SourceVpce` / `aws:SourceVpc`).
- **Dependent AWS Resources**:
  - Existing VPC with **`enableDnsSupport = true`** and **`enableDnsHostnames = true`** (mandatory for Interface Endpoint Private DNS).
  - Private Subnet(s) across ≥2 AZs (for Interface Endpoint ENI placement) and Private Route Table(s) (for Gateway Endpoint injection).
- **Local Tools**: AWS CLI v2, SSM Session Manager plugin (`session-manager-plugin`), `dig`/`nslookup`, `curl`.

---

## 4. AWS Console: Complete Implementation

### Part A: Create FREE Gateway Endpoints (Amazon S3 & Amazon DynamoDB)
1. Open the AWS Management Console in **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** -> click **VPC** -> in the left sidebar, click **Endpoints** -> **Create endpoint**.
3. Configure the **Amazon S3 Gateway Endpoint**:
   - **Name tag**: `s3-gateway-endpoint`
   - **Type**: Select **AWS services**.
   - **Services**: Search `s3` -> look at the **Type** column and select **`com.amazonaws.us-east-1.s3`** with **Type = `Gateway`** *(NOT `Interface` unless you intentionally need hybrid/TGW access and accept hourly ENI charges!)*.
   - **VPC**: Select your target VPC (`vpc-...`).
   - **Route tables**: Check **every Private Route Table** used by EC2, ECS, or Lambda subnets *(Why: AWS automatically injects the S3 prefix list route into every checked route table).*
   - **Policy**: Select **Full access** initially (or **Custom** to restrict to specific S3 buckets/principals—see Section 8).
   - **Tags**: `Name = s3-gateway-endpoint`, `env = production`.
4. Click **Create endpoint**.
5. Repeat Steps 2–4 for **Amazon DynamoDB**:
   - Service: **`com.amazonaws.us-east-1.dynamodb`** (**Type = `Gateway`**).
   - Name tag: `dynamodb-gateway-endpoint`.
   - Select the same VPC and Private Route Tables -> **Create endpoint**.

### Part B: Create Interface Endpoints (e.g., `ecr.api`, `ecr.dkr`, `ssm`, `logs`)
1. First, create a dedicated Security Group (`Endpoint-SG`) in **VPC -> Security groups**:
   - **Inbound rule**: Type **HTTPS (`TCP 443`)**, Source **VPC CIDR** (e.g., `10.10.0.0/16`) or specific Workload Security Groups (`App-SG`, `ECS-SG`, `Lambda-SG`). *(Why: Interface Endpoint ENIs drop all traffic on port 443 unless explicitly permitted by their attached SG!)*
2. Go to **VPC -> Endpoints -> Create endpoint**:
   - **Name tag**: `ecr-api-endpoint` (repeat individually for `ecr.dkr`, `logs`, `ssm`, `ssmmessages`, `ec2messages`).
   - **Type**: **AWS services**.
   - **Services**: Search `ecr.api` -> select **`com.amazonaws.us-east-1.ecr.api`** (**Type = `Interface`**).
   - **VPC**: Select your target VPC (confirm `Enable DNS hostnames` & `Enable DNS resolution` are enabled).
   - **Subnets**: Select **≥2 Private Subnets in different AZs** (e.g., `us-east-1a` and `us-east-1b`).
   - **IP address type**: `IPv4`.
   - **Security groups**: Select `Endpoint-SG` (`TCP 443` inbound from VPC CIDR/SGs).
   - **Additional settings**: Keep **Enable DNS name** (**Private DNS**) **CHECKED**! *(Why: Without Private DNS, AWS SDKs/Docker clients resolve `api.ecr.us-east-1.amazonaws.com` to public IPs instead of the private ENI IPs.)*
3. Click **Create endpoint** and wait ~60–90 seconds until **Status** transitions from `Pending` to **Available**.
4. Repeat for **`com.amazonaws.us-east-1.ecr.dkr`** (and `logs`, `ssm`, `ssmmessages`, `ec2messages`, `secretsmanager` as required).

### Part C: Restrict S3 Bucket Policy to Gateway Endpoint (`District M2 B15` / `State M1 S1-15`)
1. Open **Amazon S3 -> Buckets -> `<BUCKET_NAME>` -> Permissions -> Bucket policy -> Edit**.
2. Keep **Block all public access = ON**.
3. Insert an explicit `Deny` policy blocking requests unless `aws:SourceVpce` equals `vpce-<s3-gateway-id>` (or `aws:SourceVpc` equals `vpc-<id>`), carefully handling AWS service/Console requirements (see Section 8 for exact production JSON).

---

## 5. AWS CLI: Complete Implementation

### Set Region Context & Verify VPC DNS Settings
```bash
export AWS_REGION="us-east-1"
VPC_ID=$(aws ec2 describe-vpcs --filters "Name=tag:Name,Values=prod-vpc" --region $AWS_REGION --query 'Vpcs[0].VpcId' --output text)
VPC_CIDR=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID --region $AWS_REGION --query 'Vpcs[0].CidrBlock' --output text)

# Ensure Private DNS prerequisites are enabled on the VPC
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION
```

### 1. Create FREE S3 & DynamoDB Gateway Endpoints
```bash
# Capture Private Route Table IDs (space-separated)
PRIV_RTS=$(aws ec2 describe-route-tables --region $AWS_REGION \
  --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private*" \
  --query 'RouteTables[].RouteTableId' --output text)

# Create S3 Gateway Endpoint
VPCE_S3=$(aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_ID \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids $PRIV_RTS \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=s3-gateway-ep},{Key=env,Value=wsc2024}]' \
  --region $AWS_REGION \
  --query 'VpcEndpoint.VpcEndpointId' --output text)

# Create DynamoDB Gateway Endpoint
VPCE_DDB=$(aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_ID \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.us-east-1.dynamodb \
  --route-table-ids $PRIV_RTS \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=ddb-gateway-ep},{Key=env,Value=wsc2024}]' \
  --region $AWS_REGION \
  --query 'VpcEndpoint.VpcEndpointId' --output text)

echo "S3 GW EP: $VPCE_S3 | DDB GW EP: $VPCE_DDB"
```
- **What it does**: Creates both Gateway Endpoints and injects managed prefix-list routes (`pl-... -> $VPCE_S3` and `$VPCE_DDB`) directly into `$PRIV_RTS`.
- **Parameters**:
  - `--vpc-endpoint-type Gateway`: Explicit Gateway type (free!).
  - `--route-table-ids`: Accepts one or more Route Table IDs to modify immediately.
- **Expected output**: `S3 GW EP: vpce-0abc111... | DDB GW EP: vpce-0def222...` (capture `<VPCE_S3>`, `<VPCE_DDB>`).

### 2. Create Dedicated Security Group for Interface Endpoints
```bash
EP_SG_ID=$(aws ec2 create-security-group \
  --group-name vpc-endpoints-sg \
  --description "Allow HTTPS TCP 443 from VPC private workloads to Interface Endpoints" \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=vpc-endpoints-sg}]' \
  --region $AWS_REGION \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $EP_SG_ID \
  --protocol tcp \
  --port 443 \
  --cidr $VPC_CIDR \
  --region $AWS_REGION
```
- **What it does**: Creates `<EP_SG_ID>` permitting **only** `TCP 443` from inside `$VPC_CIDR` (never `0.0.0.0/0`, never `TCP 22`!).

### 3. Create Interface Endpoints (`ecr.api`, `ecr.dkr`, `logs`, `ssm`, `ssmmessages`, `ec2messages`)
```bash
PRIV_SUBS=$(aws ec2 describe-subnets --region $AWS_REGION \
  --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=*private-app*" \
  --query 'Subnets[].SubnetId' --output text)

for SVC in ecr.api ecr.dkr logs ssm ssmmessages ec2messages; do
  EP_ID=$(aws ec2 create-vpc-endpoint \
    --vpc-id $VPC_ID \
    --vpc-endpoint-type Interface \
    --service-name "com.amazonaws.${AWS_REGION}.${SVC}" \
    --subnet-ids $PRIV_SUBS \
    --security-group-ids $EP_SG_ID \
    --private-dns-enabled \
    --tag-specifications "ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=${SVC}-ep},{Key=env,Value=wsc2024}]" \
    --region $AWS_REGION \
    --query 'VpcEndpoint.VpcEndpointId' --output text)
  echo "Created Interface EP ($SVC): $EP_ID"
done
```
- **What it does**: Creates Multi-AZ ENIs with Private DNS enabled for ECR, CloudWatch Logs, and SSM Session Manager.
- **Parameters**:
  - `--subnet-ids`: One private subnet per Availability Zone (each subnet must be in a distinct AZ!).
  - `--private-dns-enabled`: Mandatory so AWS SDK/Docker/SSM agent calls resolve automatically to private ENI IPs.
- **Verification wait**: Interface endpoints take ~60 seconds to become `available`.

### 4. Modify Route Tables / Policies on Existing Endpoints & Clean Up
```bash
# Add another Route Table to an existing Gateway Endpoint
aws ec2 modify-vpc-endpoint \
  --vpc-endpoint-id $VPCE_S3 \
  --add-route-table-ids $EXTRA_RT_ID \
  --region $AWS_REGION

# Verify all endpoints in VPC are 'available'
aws ec2 describe-vpc-endpoints --region $AWS_REGION \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'VpcEndpoints[].{Id:VpcEndpointId,Service:ServiceName,Type:VpcEndpointType,State:State,PrivateDNS:PrivateDnsEnabled}'

# Cleanup (Deletes Interface ENIs and auto-removes Gateway Prefix List routes)
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE_S3 $VPCE_DDB --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
VPC Endpoints are **continuously managed AWS data-plane endpoints**—there is **no Start, Stop, or Reboot** lifecycle for either Gateway or Interface endpoints.

| State | Trigger | Operational Impact |
|---|---|---|
| `pending` | `create-vpc-endpoint` called | Gateway activates in seconds; Interface allocates ENIs & Private Hosted Zone DNS (~60–90s). |
| `available` | Provisioning complete | Ready to forward traffic (Gateway via route table prefix list; Interface via private ENI IP + DNS). |
| `failed` | Invalid subnet AZs, Private DNS conflict (e.g., duplicate Interface Endpoint for the same service already has `PrivateDnsEnabled=true` in the VPC) | Inspect `LastError` via `describe-vpc-endpoints`. |
| `deleting` -> `deleted` | `delete-vpc-endpoints` called | Gateway route table prefix list entries are removed; Interface ENIs and Private DNS overrides are torn down immediately. |

**Temporarily Disabling Traffic**: To disable access without deleting an endpoint, either restrict the Interface Endpoint's **Security Group** / **Endpoint Policy** (e.g., attach a `Deny` policy), or remove the route table association from a Gateway Endpoint (`modify-vpc-endpoint --remove-route-table-ids ...`).

---

## 7. Service-to-Service Integration

```mermaid
flowchart TB
    subgraph PrivVPC["Private Isolated VPC (No NAT / No IGW)"]
        ECS["ECS Fargate Task (stub1.zip)"]
        EC2["Private EC2 (DataProcessingAPP)"]
        Lambda["VPC Lambda (Data-Ingestion-VPC)"]
    end

    subgraph Gateways["Gateway Endpoints (FREE)"]
        S3EP["vpce-s3 (Prefix List pl-63a5400a)"]
        DDBEP["vpce-ddb (Prefix List pl-02cd2c6b)"]
    end

    subgraph Interfaces["Interface Endpoints (PrivateLink ENIs)"]
        ECREP["ecr.api + ecr.dkr (TCP 443)"]
        LOGEP["logs (TCP 443)"]
        SSMEP["ssm + ssmmessages + ec2messages (TCP 443)"]
    end

    ECS -->|"Auth + Image Manifest"| ECREP --> ECRSvc["Amazon ECR"]
    ECS -->|"Image Layer Blobs"| S3EP --> S3Svc["Amazon S3"]
    ECS -->|"Container Logs"| LOGEP --> CWLogs["CloudWatch Logs"]
    ECS -->|"Query BP Scores"| DDBEP --> DDBSvc["DynamoDB (cloudraiser-iot)"]
    Lambda -->|"PutItem"| DDBEP
    EC2 -->|"Remote Shell (No SSH 22!)"| SSMEP --> SSMSvc["AWS Systems Manager"]
```

### Integration 1: S3 Gateway Endpoint + Bucket Policy Exfiltration Lock-Down (`District M2 B15` & `State M1 S1-15`)
- **Source -> Destination**: Private EC2 / VPC Lambda / ECS inside `VPC` -> Amazon S3 Bucket (`sensitive-data-bucket`).
- **Purpose**: Guarantee S3 objects can **only** be read/written through the private VPC Gateway Endpoint, blocking stolen IAM credentials from downloading data over the public internet.
- **Prerequisites**: S3 Gateway Endpoint (`$VPCE_S3`) attached to source subnet Route Tables; Block Public Access ON.
- **Exact S3 Bucket Policy (With Safe Anti-Lockout Guard)**:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyAccessOutsideSpecifiedVPCE",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:*",
        "Resource": [
          "arn:aws:s3:::sensitive-data-bucket",
          "arn:aws:s3:::sensitive-data-bucket/*"
        ],
        "Condition": {
          "StringNotEquals": {
            "aws:SourceVpce": "vpce-0abc111222333444"
          },
          "Bool": {
            "aws:ViaAWSService": "false"
          }
        }
      }
    ]
  }
  ```
  *(Note: Adding `"Bool": {"aws:ViaAWSService": "false"}` allows AWS services like CloudFormation, Athena, or KMS/GuardDuty acting on your behalf to continue operating while blocking all direct internet IAM user/role API calls outside `$VPCE_S3`! If the competition explicitly requires zero exception—even blocking external Console clicks—omit `aws:ViaAWSService`, or add your deployment role ARN in `ArnNotLike` under `aws:PrincipalArn` so you don't lock yourself out of editing the bucket policy!)*
- **Testing**: `aws s3 ls s3://sensitive-data-bucket` from your local laptop (public internet) MUST return **`AccessDenied`**, while the exact same command inside the private VPC subnet succeeds!

### Integration 2: Private ECS Fargate Pulling from Amazon ECR (`WSC2024 Day 1 & Day 2`)
- **Source -> Destination**: Private ECS Fargate tasks -> Amazon ECR + S3 + CloudWatch Logs.
- **Required Endpoints**:
  1. `com.amazonaws.us-east-1.ecr.api` (Interface, `PrivateDnsEnabled=true`)
  2. `com.amazonaws.us-east-1.ecr.dkr` (Interface, `PrivateDnsEnabled=true`)
  3. `com.amazonaws.us-east-1.s3` (**Gateway** attached to ECS task subnets' Route Table — **CRITICAL for image layer pulls!**)
  4. `com.amazonaws.us-east-1.logs` (Interface, `PrivateDnsEnabled=true` — required for `awslogs` driver!)
- **IAM & SG**: `game-ecs-execution-role` needs `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `logs:CreateLogStream`, `logs:PutLogEvents`. Workload `ECS-SG` needs Outbound `TCP 443` to `Endpoint-SG` + S3 Prefix List (`pl-63a5400a`). `Endpoint-SG` needs Inbound `TCP 443` from `ECS-SG`.

### Integration 3: Zero-SSH EC2 Management via SSM Session Manager (`WSC2024 Day 2` & `Day 3 Quest`)
- **Source -> Destination**: Private EC2 (`game-ec2-role` with `AmazonSSMManagedInstanceCore`) -> AWS Systems Manager.
- **Required Interface Endpoints**: `ssm`, `ssmmessages`, `ec2messages` (all with `PrivateDnsEnabled=true` and `Endpoint-SG` allowing `TCP 443` from EC2 SG).
- **Result**: Full interactive shell via `aws ssm start-session --target <INSTANCE_ID>` with **zero SSH port 22 inbound rules** (`WSC2024 Day 2 C2 = 1.00 mark`).

---

## 8. Security and Encryption
- **Encryption in Transit**: All traffic through both Gateway and Interface Endpoints uses **TLS 1.2 / 1.3 (`HTTPS TCP 443`)** end-to-end across the private AWS backbone. Never downgrade to unencrypted HTTP when writing S3/AWS SDK calls; in S3 bucket policies, always pair `aws:SourceVpce` with `"Bool": {"aws:SecureTransport": "false"}` `Deny`!
- **VPC Endpoint Policies (Resource-Level Controls)**: By default, a new VPC Endpoint has a `Full Access` policy (`"Effect": "Allow", "Principal": "*", "Action": "*", "Resource": "*"`). Attach a **custom VPC Endpoint Policy** on the S3 Gateway Endpoint to prevent a compromised EC2 inside your VPC from exfiltrating data to an *external attacker's* S3 bucket via your private endpoint!
  - Include `"arn:aws:s3:::prod-app-bucket/*"` AND remember to include `arn:aws:s3:::prod-us-east-1-starport-layer-bucket/*` (ECR layers) and `arn:aws:s3:::amazonlinux-2-repos-us-east-1/*` (Amazon Linux `yum` repos) if private instances use ECR or `yum`!
- **Endpoint Security Group (Interface Only)**: Attach a tightly scoped SG allowing **only Inbound `TCP 443`** from workload Security Groups or VPC CIDR.

### Security Checklist
- **[Mandatory]** Keep **S3 Block Public Access ON** on private buckets and enforce `aws:SourceVpce` / `aws:SourceVpc` + `aws:SecureTransport` in bucket policies (`District M2 B15`, `State M1 S1-15`).
- **[Mandatory]** Configure `Endpoint-SG` on all Interface Endpoints to allow **only Inbound `TCP 443`** from trusted internal Security Groups or VPC CIDR—never `0.0.0.0/0` or `SSH 22`.
- **[Recommended]** Apply a custom **VPC Endpoint Policy** on S3/DynamoDB/ECR endpoints restricting `PrincipalOrgID` or specific bucket/table ARNs to stop exfiltration to rogue AWS accounts.
- **[Recommended]** Enable **VPC Flow Logs** to monitor rejected (`REJECT`) port `443` attempts to Interface Endpoint ENIs.
- **[Optional]** Enable **S3 Access Logs** / **CloudTrail Data Events** to prove via audit trail that `sourceIPAddress` / `vpcEndpointId` matches `$VPCE_S3`.
- **[Competition-Specific]** On **WSC2024 Day 1 & Day 2**, verify **`s3` (Gateway)**, **`dynamodb` (Gateway)**, and **`ecr.api` + `ecr.dkr` (Interface)** endpoints exist in `us-east-1` and are `available` (`Criteria B1 & B2` scoring checks!).

---

## 9. Monitoring
Interface Endpoints emit dedicated CloudWatch metrics under **`AWS/PrivateLinkEndpoints`**; Gateway Endpoints are monitored via **VPC Flow Logs**, **S3 Server Access Logs**, and **AWS CloudTrail**.

| Signal Source | Metric / Field | Operational Purpose |
|---|---|---|
| **CloudWatch (`AWS/PrivateLinkEndpoints`)** | `ActiveConnections`, `NewConnections`, `BytesProcessed`, `PacketsDropped` | Tracks live Interface Endpoint utilization; `PacketsDropped > 0` signals congestion or connection resets. |
| **VPC Flow Logs** | `interface-id` (Interface ENI), `pkt-srcaddr`, `dstport=443`, `action=REJECT` | Immediately reveals if Workload SG outbound or `Endpoint-SG` inbound blocked `TCP 443`. |
| **AWS CloudTrail** | `vpcEndpointId` (`vpce-...`) inside S3/DynamoDB/ECR API events | Proves API calls actually traversed the private endpoint (`"vpcEndpointId": "vpce-0abc..."`) instead of public internet/NAT. |
| **VPC Route Tables** | `pl-63a5400a` (`S3`), `pl-02cd2c6b` (`DynamoDB`) | Confirms Gateway Endpoint prefix lists are active in all required private subnet route tables. |

---

## 10. Verification

### 1. Console Checks
1. **VPC -> Endpoints**: Every endpoint shows **Status = Available**; Interface Endpoints show **Private DNS enabled = Yes** and ENIs in ≥2 AZs.
2. **VPC -> Route tables**: Private route tables display `pl-... -> vpce-...` with status **Active**.

### 2. CLI Verification Commands
```bash
# 1. List all VPC Endpoints in VPC and check state + Private DNS
aws ec2 describe-vpc-endpoints --region us-east-1 \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'VpcEndpoints[].{Id:VpcEndpointId,Service:ServiceName,Type:VpcEndpointType,State:State,PrivateDNS:PrivateDnsEnabled,RouteTables:RouteTableIds}'

# 2. Confirm Gateway Endpoint prefix list routes are injected into Private Route Tables
aws ec2 describe-route-tables --route-table-ids $PRIV_RTS --region us-east-1 \
  --query 'RouteTables[].{RT:RouteTableId,EndpointRoutes:Routes[?starts_with(GatewayId, `vpce-`)]}'
```

### 3. Live In-VPC Tests (Via SSM Session Manager)
```bash
# 1. Interface Endpoint Private DNS check (MUST resolve to 10.x.x.x Private IP!)
dig +short api.ecr.us-east-1.amazonaws.com
dig +short ssm.us-east-1.amazonaws.com

# 2. Port 443 reachability to Interface Endpoint ENI
nc -zv api.ecr.us-east-1.amazonaws.com 443

# 3. Functional S3 & DynamoDB Gateway Endpoint tests
aws s3 ls --region us-east-1
aws dynamodb list-tables --region us-east-1
```
- **Failure Indicators**: `dig` returns public IPs (`54.x.x.x` / `3.x.x.x`) -> Private DNS is off or VPC `enableDnsHostnames` is false; `nc -zv` hangs -> `Endpoint-SG` blocks TCP `443`.

---

## 11. Troubleshooting

### Scenario 1: Private ECS Fargate Fails to Pull ECR Image (`CannotPullContainerError` / Timeout)
- **Symptom**: `ecr.api` and `ecr.dkr` Interface Endpoints exist, yet ECS task fails with `ResourceInitializationError: unable to pull secrets or registry auth` or times out downloading image layers.
- **Diagnosis**: Missing **S3 Gateway Endpoint** on ECS subnet route table, OR missing `TCP 443` outbound rule to the S3 prefix list on the ECS task Security Group, OR missing `logs` / `secretsmanager` endpoint if task uses `awslogs` / secrets.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
    --query 'VpcEndpoints[].{Svc:ServiceName,Type:VpcEndpointType,RTs:RouteTableIds,PrivateDNS:PrivateDnsEnabled}'
  ```
- **Root Cause**: ECR stores Docker image layers in Amazon S3; `ecr.api` + `ecr.dkr` only handle metadata/auth, so layer downloads hang without an **S3 Gateway Endpoint** (or NAT).
- **Fix**: Create `com.amazonaws.us-east-1.s3` **Gateway Endpoint** associated with the ECS tasks' subnet route table(s), and ensure `ECS-SG` permits outbound `TCP 443` to `pl-63a5400a` (or `0.0.0.0/0`).
- **Verification**: Start a new ECS task and confirm `RUNNING` status and CloudWatch logs stream.

### Scenario 2: Private DNS Resolves to Public IP on Interface Endpoint
- **Symptom**: `dig +short ssm.us-east-1.amazonaws.com` returns public IP `52.x.x.x` inside the VPC, causing SSM Agent / SDK calls to time out without NAT.
- **Diagnosis**: VPC `enableDnsHostnames` or `enableDnsSupport` is `false`, OR `PrivateDnsEnabled` is `false` on the Interface Endpoint.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames --region us-east-1
  aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsSupport --region us-east-1
  ```
- **Root Cause**: AWS blocks or disables Private DNS hosted zone overrides unless **both** VPC DNS flags are `true`.
- **Fix**: Set both `enableDnsSupport=true` and `enableDnsHostnames=true` on the VPC, then run `aws ec2 modify-vpc-endpoint --vpc-endpoint-id $EP_ID --private-dns-enabled --region us-east-1`.
- **Verification**: `dig +short ssm.us-east-1.amazonaws.com` returns private ENI IPs (`10.x.x.x`).

### Scenario 3: `AccessDenied` Even Inside VPC After Applying `aws:SourceVpce` S3 Bucket Policy
- **Symptom**: Private EC2/Lambda receives `403 AccessDenied` accessing S3 despite having an S3 Gateway Endpoint.
- **Diagnosis**: Either the instance's subnet route table is **not** associated with the S3 Gateway Endpoint (so traffic went out via NAT Gateway using a public IP instead of `vpce-...`!), OR the `aws:SourceVpce` ID in the bucket policy has a typo / belongs to a different endpoint.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$SUBNET_ID" --region us-east-1 \
    --query 'RouteTables[0].Routes'
  ```
- **Root Cause**: Without the `pl-63a5400a -> vpce-...` route in that specific subnet's Route Table, traffic takes `0.0.0.0/0 -> nat-...` to S3's public endpoint, so AWS evaluates `aws:SourceVpce` as absent and triggers the `Deny` statement!
- **Fix**: Attach `$VPCE_S3` to the subnet's exact Route Table using `modify-vpc-endpoint --add-route-table-ids $RT_ID`.
- **Verification**: `aws s3 ls s3://<bucket>` inside the subnet succeeds while public laptop access stays `AccessDenied`.

### Scenario 4: `Endpoint-SG` Drops Interface Endpoint Connections (`Connection Timed Out`)
- **Symptom**: `dig +short logs.us-east-1.amazonaws.com` returns `10.10.11.45` (private IP!), yet `nc -zv 10.10.11.45 443` times out.
- **Diagnosis**: Security Group attached to the Interface Endpoint ENIs lacks Inbound `TCP 443` from the workload subnet/SG, or NACL blocks `443` / ephemeral `1024-65535`.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $EP_ID --region us-east-1 --query 'VpcEndpoints[0].Groups'
  aws ec2 describe-security-groups --group-ids $EP_SG_ID --region us-east-1 --query 'SecurityGroups[0].IpPermissions'
  ```
- **Root Cause**: Default VPC Security Group only allows inbound from *itself* (`self`), blocking workloads attached to `App-SG` or `ECS-SG`.
- **Fix**: Add `TCP 443` inbound from `$VPC_CIDR` (or workload SGs) on `$EP_SG_ID`.
- **Verification**: `nc -zv 10.10.11.45 443` returns `succeeded!`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Endpoint Type | Hourly Cost | Data Processing | Optimization Strategy |
|---|---|---|---|
| **S3 Gateway Endpoint** | **$0.00/hr** | **$0.00/GB** | **ALWAYS deploy!** Eliminates `$0.045/GB` NAT Gateway fees for S3 traffic. |
| **DynamoDB Gateway Endpoint** | **$0.00/hr** | **$0.00/GB** | **ALWAYS deploy!** Eliminates `$0.045/GB` NAT Gateway fees for DynamoDB traffic. |
| **Interface Endpoint** (`ecr`, `ssm`, `logs`, etc.) | **$0.01/hr per AZ** (`~$7.30/mo` per AZ) | **$0.01/GB** | Only create Interface Endpoints actually used by private subnets without NAT (or required by scoring checks!). |

### Safe Dependency-Ordered Cleanup
1. Remove any S3 Bucket Policy `Deny` conditions referencing `aws:SourceVpce` **before** deleting the S3 Gateway Endpoint (otherwise you may block access!).
2. Delete VPC Endpoints: `aws ec2 delete-vpc-endpoints --vpc-endpoint-ids <EP_IDs> --region us-east-1`.
3. Wait ~30 seconds for ENIs to detach, then delete `Endpoint-SG`: `aws ec2 delete-security-group --group-id $EP_SG_ID --region us-east-1`.

---

## 13. Competition Quick Notes
- **IndiaSkills (`District M2 B15`, `State M1 S1-15`)**:
  - S3 data exfiltration defense = **S3 Gateway Endpoint** + **Bucket Policy** restricting access to `aws:SourceVpce` / `aws:SourceVpc` + explicit `Deny` for non-VPC paths + monitoring via CloudTrail/VPC Flow Logs.
- **WSC2024 Day 1 & Day 2 Automated Marks (`1.50+` Marks!)**:
  - **Day 1 (`B1`)**: Configure **ECR endpoint** (`ecr.api` + `ecr.dkr`) + S3 Gateway Endpoint (`0.50` mark).
  - **Day 2 (`B2`)**: Configure **ECR endpoint** (`0.50`), **DynamoDB Gateway endpoint** (`0.50`), and **S3 Gateway endpoint** (`0.50`) in `us-east-1`!
  - **Day 2 (`C2`)**: Pair `ssm` + `ssmmessages` + `ec2messages` endpoints if using private EC2 so you have **ZERO SSH port 22** rules (`1.00` mark)!
- **Rapid Checklist**: Both VPC DNS flags `true` -> `S3` & `DynamoDB` **Gateway** on all private route tables -> `Endpoint-SG` allowing `TCP 443` -> `ecr.api` & `ecr.dkr` **Interface** (`--private-dns-enabled`) -> S3 Bucket Policy `aws:SourceVpce` if locking down bucket.

---

## 14. Official References
- [AWS PrivateLink and VPC Endpoints Overview](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [Gateway VPC Endpoints (S3 & DynamoDB)](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Interface VPC Endpoints (AWS PrivateLink)](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- [Control Access to S3 Using VPC Endpoints (`aws:SourceVpce` / `aws:SourceVpc`)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html)
- [Amazon ECR Interface VPC Endpoints (`ecr.api` + `ecr.dkr` + S3 Gateway)](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [AWS CLI Reference — `create-vpc-endpoint`](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-endpoint.html)
