# Amazon Route 53

## 1. Introduction

**Amazon Route 53** is AWS's highly available, globally distributed, authoritative Domain Name System (DNS) web service, domain registrar, and health-checking platform. Its name references the traditional TCP/UDP port `53` used by DNS and U.S. Route 53, symbolizing a reliable routing highway across the internet. Route 53 translates human-readable domain names (such as `app.example.com`) into IPv4/IPv6 addresses (`A`/`AAAA`) or AWS resource endpoints, backs its DNS data plane with a **100% availability SLA**, and routes end-user requests based on health, latency, geography, or weighted percentages.

### Core Concepts & Comparisons

#### Public vs. Private Hosted Zones
| Feature | Public Hosted Zone | Private Hosted Zone (PHZ) |
|---|---|---|
| **Purpose** | Routes internet traffic for public domains (`api.company.com`) | Resolves internal domain names exclusively inside associated Amazon VPCs (`db.internal.corp`) |
| **Visibility** | Globally queryable from any public recursive resolver | Accessible **only** from EC2/ECS/Lambda/ENI workloads inside associated VPCs (or via [Route 53 Resolver](./route-53-resolver.md) Inbound Endpoints) |
| **Delegation Required?** | Yes — registrar `NS` records must point to the 4 assigned Route 53 name servers | No — automatically served by each associated VPC's `+2` DNS resolver |
| **Split-Horizon DNS** | Supports creating both a Public and Private zone with the **exact same domain name** | Internal VPC queries receive private `10.x.x.x` IPs; internet users receive public ALB/CloudFront IPs |
| **VPC Prerequisites** | None | Associated VPCs MUST have `enableDnsSupport=true` and `enableDnsHostnames=true` |

#### Alias Records vs. CNAME Records
| Capability | Route 53 Alias Record | Standard DNS CNAME Record |
|---|---|---|
| **Zone Apex Support (`example.com`)** | **Yes** (works at root apex and subdomains) | **No** (DNS RFC forbids `CNAME` at zone apex alongside `NS`/`SOA`) |
| **Query Cost** | **Free** for queries pointing to AWS resources (ALB, NLB, CloudFront, S3 Website, API Gateway, VPC Endpoints) | Billed as standard DNS queries (`$0.40` per million queries) |
| **DNS Resolution Hop** | Direct — Route 53 resolves target IPs server-side and returns `A`/`AAAA` answers in one lookup | Indirect — client/resolver must perform a second DNS lookup for the canonical hostname |
| **Automatic IP Tracking** | Automatically detects underlying ALB/CloudFront IP changes | Tracks target hostname, but adds resolution latency |
| **Native Health Inheritance** | Supports `EvaluateTargetHealth: true` to inherit ALB/NLB target group health without separate health checks | Requires explicit Route 53 Health Check attachment |

#### Routing Policies
| Policy | Behavior & Mechanics | Primary Use Case |
|---|---|---|
| **Simple** | Returns one or more IPs/values randomly for a single resource | Single-server or single-ALB static DNS mapping (no health checks on single record) |
| **Weighted** | Distributes traffic across multiple records proportionally (`Weight / Sum of All Weights`, range `0–255`) | **Gradual A/B testing and Canary deployments** (`State M1 S1-18` / `District M2 B18`), zero-downtime blue/green cutovers |
| **Failover** | Active-passive routing between `PRIMARY` and `SECONDARY` records driven by health checks | Multi-region Disaster Recovery (DR) or static S3 maintenance fallback page |
| **Latency** | Routes users to the AWS Region providing the lowest network latency from their location | Multi-region global apps (e.g., `us-east-1` vs `eu-west-1` vs `ap-south-1`) |
| **Geolocation** | Routes based strictly on user's continent, country, or US state (plus mandatory `Default` fallback) | Data residency/GDPR compliance, localized content, licensing restrictions |
| **Geoproximity** | Routes by geographic coordinates with an adjustable positive/negative **Bias** (`-99` to `+99`) | Shifting load dynamically across regional datacenters without changing code |
| **Multivalue Answer** | Returns up to 8 healthy records randomly per query | Client-side load balancing with health-check filtering (not a substitute for ELB) |
| **IP-Based** | Routes based on client CIDR blocks uploaded via CIDR collections | Directing specific ISP/enterprise IP blocks to dedicated endpoints |

### Real-World & Competition Use Cases
- **Gradual Canary / A/B Rollout (`IndiaSkills 2025 District M2 B18` & `State M1 S1-18`)**: Split traffic between a stable production ALB (`Weight: 95`) and a new canary ALB (`Weight: 5`), attach health checks (`EvaluateTargetHealth: true`), monitor 5XX/latency KPIs, shift progressively (`80/20` -> `50/50` -> `0/100`), or roll back to `100/0` in seconds.
- **Zero-Downtime Static/Dynamic Edge Routing**: Point zone apex `example.com` via `Alias` directly to [Amazon CloudFront](../12-Other-Important-Services/amazon-cloudfront.md) or an [Application Load Balancer](./application-load-balancer.md).
- **Internal Service Discovery**: Resolve `rds-primary.corp.internal` or `api.service.local` inside isolated VPC tiers via Private Hosted Zones without hardcoding IPs.

### Advantages & Disadvantages
- **Advantages**: 100% Data Plane SLA; zero-cost Alias queries to AWS services; tight integration with ACM DNS validation, ELB, CloudFront, S3, and CloudWatch; DNSSEC signing via AWS KMS; instant API-driven record mutations.
- **Disadvantages**: Control plane depends solely on `us-east-1` (you cannot mutate records during a `us-east-1` control-plane outage, though existing data-plane answers keep serving); external health checkers sit on public IPs (cannot directly probe private VPC endpoints without CloudWatch metric alarms); per-health-check and per-zone monthly charges add up across dozens of unused zones.

### When to Use vs. When NOT to Use
- **Use Route 53** when you need authoritative public DNS, DNS-level multi-region failover/latency/weighted canary routing, apex `Alias` records for AWS services, or VPC-scoped Private Hosted Zones.
- **Do NOT use Route 53 alone** for sub-second packet-level health failover across targets in a single region (use [ALB](./application-load-balancer.md)/[NLB](./network-load-balancer.md) instead, because DNS TTL caching causes client stickiness), for routing TCP traffic with static Anycast IPs across regions (use [AWS Global Accelerator](./aws-global-accelerator.md)), or for forwarding DNS queries between AWS and on-premises data centers (use [Route 53 Resolver](./route-53-resolver.md)).

---

## 2. Architecture

Route 53 separates its **Global Control Plane** (API endpoints strictly hosted in `us-east-1`) from its **Globally Distributed Anycast Data Plane** (hundreds of Edge DNS Locations worldwide).

```mermaid
flowchart LR
    Client["End User / Recursive Resolver"] -->|"DNS Query Port 53 (Anycast)"| Edge["Route 53 Global Anycast Edge DNS"]
    Edge -->|"Public Zone Lookup + DNSSEC RRSIG"| PubZone["Public Hosted Zone (Alias / Weighted / Failover)"]
    Edge -->|"EvaluateTargetHealth / Health Check State"| HC["Global Route 53 Health Checkers Fleet"]
    HC -->|"HTTP / HTTPS / TCP Probes (Public IPs)"| ALB1["Production ALB (Weight 90)"]
    HC -->|"HTTP / HTTPS / TCP Probes"| ALB2["Canary ALB (Weight 10)"]
    HC -.->|"Private Resource State via Metric Alarm"| CW["CloudWatch Alarm (Private VPC Target)"]
    PubZone -->|"90% Alias A Record"| ALB1
    PubZone -->|"10% Alias A Record"| ALB2

    VPCClient["EC2 / ECS / Lambda in VPC"] -->|"DNS Query to VPC+2 (.2)"| VPCRes["VPC+2 Resolver (e.g., 10.10.0.2)"]
    VPCRes -->|"Internal Domain Lookup"| PHZ["Private Hosted Zone (Associated VPCs)"]
    PHZ -->|"Returns Private IP (10.10.21.15)"| VPCClient
```

### Internal Mechanics & Data Flows
1. **Public Resolution Flow**:
   - A client queries its local recursive DNS resolver (e.g., ISP or `1.1.1.1`).
   - If not cached within TTL, the recursive resolver walks the hierarchy (`.` Root -> `.com` TLD -> Route 53 authoritative name servers such as `ns-xxx.awsdns-xx.com`).
   - BGP Anycast routes the query to the geographically closest healthy Route 53 Edge DNS server.
   - If **DNSSEC** is enabled, Route 53 returns the answer along with its `RRSIG` cryptographic signature signed by the Zone-Signing Key (ZSK), chained to the Key-Signing Key (KSK) backed by AWS KMS in `us-east-1` and the `DS` record at the parent TLD.
   - For **Weighted / Failover / Latency** records, Route 53 consults the replicated health state compiled by the distributed Route 53 Health Checker fleet (~15 global checker locations) or `EvaluateTargetHealth` signals from ELB, filtering out unhealthy endpoints before replying.
2. **Private Resolution Flow**:
   - Workloads inside a VPC send DNS packets to the VPC base +2 address (`10.10.0.2`) or `169.254.169.253`.
   - When `enableDnsSupport` and `enableDnsHostnames` are `true`, the VPC resolver checks associated Private Hosted Zones first. If a match exists, it returns the private record without leaving the VPC; otherwise, it recurses to public DNS (unless overridden by a Route 53 Resolver Forwarding Rule).
3. **Health Check Mechanics**:
   - Public endpoint health checks send HTTP/HTTPS/TCP requests from ~15–18 global AWS checker locations every `30s` (standard) or `10s` (fast). Route 53 marks an endpoint **healthy** only when **more than 18%** of health checkers report it healthy; if `<=18%` report healthy, it is marked **unhealthy** (each checker independently enforces `FailureThreshold`, default `3` consecutive failures).
   - Because Route 53 health checkers live on the **public internet**, they CANNOT reach private IPs (`10.x.x.x`). To health-check private targets, create a **CloudWatch Metric Alarm** health check (`Type: CLOUDWATCH_METRIC`) monitoring private target health (e.g., TargetGroup `UnHealthyHostCount` or custom metric).

---

## 3. Prerequisites

1. **AWS Account & IAM Permissions**:
   - Competition roles such as `LabRole` (AWS Academy/IndiaSkills) or `HengHaTeamRole` (WSC2024) must allow `route53:*`, `route53domains:*` (only if registering domains), `cloudwatch:PutMetricAlarm`, and for DNSSEC `kms:CreateKey`, `kms:DescribeKey`, `kms:GetPublicKey`, `kms:Sign`, `kms:CreateGrant`.
   - **IAM Condition Awareness**: Route 53 is a global service whose API endpoint always resides in **`us-east-1`**.
2. **Region Configuration**:
   - While Route 53 Hosted Zones are global resources, **DNSSEC KMS Customer Managed Keys MUST be created in `us-east-1`**, and **CloudWatch Alarms linked to Route 53 Health Checks MUST also reside in `us-east-1`** (`--region us-east-1`).
3. **Dependent AWS Resources**:
   - For **Private Hosted Zones**: An existing VPC with `enableDnsSupport=true` and `enableDnsHostnames=true`.
   - For **Alias / Weighted Routing**: Existing target resources such as two [Application Load Balancers](./application-load-balancer.md), a [CloudFront Distribution](../12-Other-Important-Services/amazon-cloudfront.md), or an S3 Static Website bucket whose name exactly matches the DNS record name.
4. **Local CLI & Diagnostic Tools**:
   - AWS CLI v2 (`aws --version >= 2.x`), `dig` (BIND utilities / `dnsutils`), `nslookup`, `curl`, and `jq` (optional for JSON parsing).

---

## 4. AWS Console: Complete Implementation

### Task A: Create a Public Hosted Zone & Weighted Canary Alias Records (`State M1 S1-18` / `District M2 B18`)

1. Sign in to the AWS Management Console and verify the top-right region selector is **`US East (N. Virginia) us-east-1`** (required when creating accompanying DNSSEC KMS keys and CloudWatch Health Check alarms).
2. In the top search bar, search **`Route 53`** and click **Route 53**.
3. In the left navigation pane, click **Hosted zones**, then click **Create hosted zone**.
4. Configure the Hosted Zone:
   - **Domain name**: Enter your domain (e.g., `example.com`). *Why*: Defines the DNS zone apex for authoritative resolution.
   - **Description**: Optional identifier (e.g., `Production Public DNS - us-east-1`).
   - **Type**: Select **Public hosted zone**. *Why*: Allows public recursive resolvers worldwide to query records once delegated.
   - **Tags**: Add `env=production`, `owner=<competitor-id>`, `Name=prod-public-zone`.
5. Click **Create hosted zone**. Note the 4 assigned **NS** records (e.g., `ns-xxx.awsdns-xx.com`) — if managing a real domain at a registrar, update the registrar's authoritative nameservers to these 4 values.
6. Create a **Route 53 Health Check** (for non-Alias or extra monitoring; optional if relying solely on ALB `EvaluateTargetHealth`):
   - Left pane -> **Health checks** -> **Create health check**.
   - **Name**: `canary-alb-health`
   - **What to monitor**: Choose **Endpoint** (or **State of CloudWatch alarm** for private targets).
   - **Specify endpoint by**: **Domain name** -> paste your Canary ALB DNS name (`canary-alb-xxx.us-east-1.elb.amazonaws.com`).
   - **Protocol**: **HTTPS** (port `443`), **Path**: `/health`.
   - Expand **Advanced configuration**: **Request interval**: `Fast (10 seconds)` for rapid canary failure detection; **Failure threshold**: `2`; **String matching** (optional) to verify body contents.
   - Click **Next** -> Optionally create a **CloudWatch alarm** (`Yes`) -> **SNS topic** (`ops-alerts`) -> **Create health check**.
7. Create **Weighted Canary Records** inside the Hosted Zone:
   - Open your Hosted Zone -> click **Create record**.
   - **Record 1 (Stable Production — 95%)**:
     - **Record name**: `app` (creates `app.example.com`; leave blank for zone apex `example.com`).
     - **Record type**: `A - Routes traffic to an IPv4 address and some AWS resources`.
     - Toggle **Alias** ON.
     - **Route traffic to**: **Alias to Application and Classic Load Balancer** -> Region **US East (N. Virginia) [us-east-1]** -> select `prod-alb`.
     - **Routing policy**: **Weighted**.
     - **Weight**: `95`.
     - **Set ID**: `prod-v1-stable` *(mandatory unique string identifying each weighted record)*.
     - **Evaluate target health**: **Yes** *(automatically stops sending traffic if all targets behind `prod-alb` are unhealthy)*.
   - Click **Add another record** -> **Record 2 (Canary New Version — 5%)**:
     - **Record name**: `app`, **Record type**: `A`, **Alias** ON -> `canary-alb` in `us-east-1`.
     - **Routing policy**: **Weighted**, **Weight**: `5`, **Set ID**: `canary-v2-test`.
     - **Evaluate target health**: **Yes** (or attach **Health check ID**: `canary-alb-health`).
   - Click **Create records**.

### Task B: Create a Private Hosted Zone (Internal VPC DNS)

1. In Route 53 -> **Hosted zones** -> **Create hosted zone**.
2. **Domain name**: `corp.internal`.
3. **Type**: **Private hosted zone**.
4. **VPCs to associate with the hosted zone**:
   - **Region**: `US East (N. Virginia) [us-east-1]`.
   - **VPC ID**: Select your target VPC (`prod-vpc`). *Why*: Only workloads inside associated VPCs with DNS support enabled can resolve `*.corp.internal`.
5. Click **Create hosted zone** -> **Create record**:
   - **Record name**: `db-primary` (`db-primary.corp.internal`), **Type**: `CNAME` (to RDS endpoint) or `A` (to internal NLB Alias / private IP), **TTL**: `60`.
   - Click **Create records**.

### Task C: Enable DNSSEC Signing (with `us-east-1` KMS CMK)

1. First open **AWS Key Management Service (KMS)** in **`us-east-1`** -> **Customer managed keys** -> **Create key**:
   - **Key type**: **Asymmetric**.
   - **Key usage**: **Sign and verify**.
   - **Key spec**: **`ECC_NIST_P256`**. *Why*: Route 53 DNSSEC strictly requires NIST P-256 asymmetric ECDSA keys in `us-east-1`.
   - Add Key Policy statement granting principal `dnssec-route53.amazonaws.com` actions `kms:DescribeKey`, `kms:GetPublicKey`, `kms:Sign`, and `kms:CreateGrant` scoped with `aws:SourceAccount` and `aws:SourceArn`.
2. Return to Route 53 -> open your **Public Hosted Zone** -> **DNSSEC signing** tab -> click **Enable DNSSEC signing**.
3. Create Key-Signing Key (KSK): **KSK name**: `prod-ksk-2026`, select your `ECC_NIST_P256` KMS CMK -> click **Create KSK and enable signing**.
4. Copy the generated **DS record** (Key Tag, Algorithm `13`, Digest Type `2` SHA-256, Digest hex) and add it at your domain registrar to complete the chain of trust.

---

## 5. AWS CLI: Complete Implementation

All Route 53 CLI calls target the global endpoint (`us-east-1` internally), while KMS and CloudWatch alarms for Route 53 **must explicitly specify `--region us-east-1`**.

```bash
export AWS_REGION="us-east-1"
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
```

### Step 1: Create Public & Private Hosted Zones

```bash
# 1A. Create Public Hosted Zone
# --caller-reference guarantees idempotency if retried
PUB_ZONE_ID=$(aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference "pub-zone-$(date +%s)" \
  --hosted-zone-config Comment="Competition Public Zone",PrivateZone=false \
  --query 'HostedZone.Id' --output text | sed 's|/hostedzone/||')
echo "PUB_ZONE_ID=$PUB_ZONE_ID"
```
- **Parameters**: `--name` (domain), `--caller-reference` (unique idempotency string), `--hosted-zone-config` (`PrivateZone=false` makes it public).
- **Expected Output**: `/hostedzone/Z0123456789ABCDEF` (stripped to `Z0123456789ABCDEF` into `$PUB_ZONE_ID`).

```bash
# 1B. Verify VPC DNS attributes & Create Private Hosted Zone
VPC_ID="<YOUR_VPC_ID>"
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION

PRIV_ZONE_ID=$(aws route53 create-hosted-zone \
  --name corp.internal \
  --vpc VPCRegion=$AWS_REGION,VPCId=$VPC_ID \
  --caller-reference "priv-zone-$(date +%s)" \
  --hosted-zone-config Comment="Internal Service Discovery",PrivateZone=true \
  --query 'HostedZone.Id' --output text | sed 's|/hostedzone/||')
echo "PRIV_ZONE_ID=$PRIV_ZONE_ID"
```
- **Capture**: `$PUB_ZONE_ID`, `$PRIV_ZONE_ID`.
- **Associate an Additional VPC to Private Hosted Zone**:
```bash
aws route53 associate-vpc-with-hosted-zone \
  --hosted-zone-id "$PRIV_ZONE_ID" \
  --vpc VPCRegion=$AWS_REGION,VPCId="<SECOND_VPC_ID>"
```

### Step 2: Create Route 53 Health Checks (HTTPS Endpoint & Private CloudWatch Alarm)

```bash
# 2A. Create HTTPS Endpoint Health Check (Fast 10s interval)
HC_CANARY_ID=$(aws route53 create-health-check \
  --caller-reference "hc-canary-$(date +%s)" \
  --health-check-config '{
    "Type": "HTTPS",
    "FullyQualifiedDomainName": "<CANARY_ALB_DNS>",
    "Port": 443,
    "ResourcePath": "/health",
    "RequestInterval": 10,
    "FailureThreshold": 2,
    "EnableSNI": true
  }' \
  --query 'HealthCheck.Id' --output text)
echo "HC_CANARY_ID=$HC_CANARY_ID"

aws route53 change-tags-for-resource \
  --resource-type healthcheck \
  --resource-id "$HC_CANARY_ID" \
  --add-tags Key=Name,Value=canary-alb-hc Key=env,Value=competition
```
- **Parameters**: `RequestInterval=10` (10s fast probes; use `30` for standard), `FailureThreshold=2` (marks unhealthy after 2 consecutive failures per checker), `EnableSNI=true` (required when backend ALB uses SNI TLS certificates).

```bash
# 2B. Health Check for Private VPC Endpoint (Backed by CloudWatch Alarm in us-east-1)
HC_PRIV_ID=$(aws route53 create-health-check \
  --caller-reference "hc-priv-$(date +%s)" \
  --health-check-config '{
    "Type": "CLOUDWATCH_METRIC",
    "InsufficientDataHealthStatus": "LastKnownStatus",
    "AlarmIdentifier": {
      "Region": "us-east-1",
      "Name": "Private-TargetGroup-Unhealthy-Alarm"
    }
  }' \
  --query 'HealthCheck.Id' --output text)
```
- **Why**: Route 53 health checkers sit on the public internet and cannot probe `10.x.x.x` directly; linking a CloudWatch Alarm bridges private VPC target health into Route 53 failover.

### Step 3: Create Weighted Canary Alias Records (`State M1 S1-18` / `District M2 B18`)

Retrieve the ELB Canonical Hosted Zone ID (`Z35SXDOTRQ7XT7` in `us-east-1`) and DNS names dynamically:
```bash
PROD_ALB_DNS="<PROD_ALB_DNS_NAME>"
PROD_ALB_ZONE_ID="Z35SXDOTRQ7XT7"
CANARY_ALB_DNS="<CANARY_ALB_DNS_NAME>"
CANARY_ALB_ZONE_ID="Z35SXDOTRQ7XT7"

cat <<EOF > weighted-canary.json
{
  "Comment": "A/B Canary rollout 95% Stable / 5% Canary",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "prod-v1-stable",
        "Weight": 95,
        "AliasTarget": {
          "HostedZoneId": "$PROD_ALB_ZONE_ID",
          "DNSName": "$PROD_ALB_DNS",
          "EvaluateTargetHealth": true
        }
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "canary-v2-test",
        "Weight": 5,
        "HealthCheckId": "$HC_CANARY_ID",
        "AliasTarget": {
          "HostedZoneId": "$CANARY_ALB_ZONE_ID",
          "DNSName": "$CANARY_ALB_DNS",
          "EvaluateTargetHealth": true
        }
      }
    }
  ]
}
EOF

CHANGE_ID=$(aws route53 change-resource-record-sets \
  --hosted-zone-id "$PUB_ZONE_ID" \
  --change-batch file://weighted-canary.json \
  --query 'ChangeInfo.Id' --output text)
aws route53 wait resource-record-sets-changed --id "$CHANGE_ID"
```
- **What it does**: Creates or updates (`UPSERT`) weighted Alias records pointing `app.example.com` 95% to `prod-alb` and 5% to `canary-alb`, waiting until all global edge DNS locations report `INSYNC`.
- **Expected Output**: `wait resource-record-sets-changed` exits `0` once `ChangeInfo.Status == "INSYNC"` (typically 15–60 seconds).

#### Modify Weights (Shift to 50/50 or Instant Rollback 100/0)
```bash
# Instant rollback: set canary weight to 0 and stable weight to 100, then run UPSERT
sed -i 's/"Weight": 95/"Weight": 100/; s/"Weight": 5/"Weight": 0/' weighted-canary.json
aws route53 change-resource-record-sets --hosted-zone-id "$PUB_ZONE_ID" --change-batch file://weighted-canary.json
```

### Step 4: Create Failover, Latency, and Geolocation Records

```bash
# Failover Primary & Secondary (Active-Passive DR)
cat <<EOF > failover-records.json
{
  "Comment": "Active-Passive Failover",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "dr.example.com",
        "Type": "A",
        "SetIdentifier": "primary-us-east-1",
        "Failover": "PRIMARY",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7XT7",
          "DNSName": "$PROD_ALB_DNS",
          "EvaluateTargetHealth": true
        }
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "dr.example.com",
        "Type": "A",
        "SetIdentifier": "secondary-static-fallback",
        "Failover": "SECONDARY",
        "TTL": 60,
        "ResourceRecords": [{ "Value": "203.0.113.50" }]
      }
    }
  ]
}
EOF
aws route53 change-resource-record-sets --hosted-zone-id "$PUB_ZONE_ID" --change-batch file://failover-records.json
```

### Step 5: Enable DNSSEC Signing (with `us-east-1` KMS CMK)

```bash
cat <<EOF > dnssec-kms-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableIAMRootPermissions",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowRoute53DNSSECService",
      "Effect": "Allow",
      "Principal": { "Service": "dnssec-route53.amazonaws.com" },
      "Action": ["kms:DescribeKey", "kms:GetPublicKey", "kms:Sign"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" },
        "ArnLike": { "aws:SourceArn": "arn:aws:route53:::hostedzone/*" }
      }
    },
    {
      "Sid": "AllowRoute53DNSSECCreateGrant",
      "Effect": "Allow",
      "Principal": { "Service": "dnssec-route53.amazonaws.com" },
      "Action": "kms:CreateGrant",
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${ACCOUNT_ID}" },
        "ArnLike": { "aws:SourceArn": "arn:aws:route53:::hostedzone/*" },
        "Bool": { "kms:GrantIsForAWSResource": "true" }
      }
    }
  ]
}
EOF

KMS_KEY_ARN=$(aws kms create-key \
  --region us-east-1 \
  --key-spec ECC_NIST_P256 \
  --key-usage SIGN_VERIFY \
  --policy file://dnssec-kms-policy.json \
  --description "Route 53 DNSSEC KSK Key" \
  --query 'KeyMetadata.Arn' --output text)

# Create KSK and enable DNSSEC on the Public Hosted Zone
aws route53 create-key-signing-key \
  --hosted-zone-id "$PUB_ZONE_ID" \
  --key-management-service-arn "$KMS_KEY_ARN" \
  --name "prod_ksk_2026" \
  --status ACTIVE \
  --caller-reference "ksk-$(date +%s)"

aws route53 enable-hosted-zone-dnssec --hosted-zone-id "$PUB_ZONE_ID"
aws route53 get-dnssec --hosted-zone-id "$PUB_ZONE_ID"
```

### Step 6: Verification & Cleanup Commands

```bash
# List all records in the hosted zone
aws route53 list-resource-record-sets --hosted-zone-id "$PUB_ZONE_ID" --output table

# Check live health check status
aws route53 get-health-check-status --health-check-id "$HC_CANARY_ID"

# Cleanup (See Section 12 for strict dependency ordering)
aws route53 disable-hosted-zone-dnssec --hosted-zone-id "$PUB_ZONE_ID"
aws route53 deactivate-key-signing-key --hosted-zone-id "$PUB_ZONE_ID" --name "prod_ksk_2026"
aws route53 delete-key-signing-key --hosted-zone-id "$PUB_ZONE_ID" --name "prod_ksk_2026"
# Delete non-NS/SOA records first, then:
aws route53 delete-health-check --health-check-id "$HC_CANARY_ID"
aws route53 delete-hosted-zone --id "$PUB_ZONE_ID"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Amazon Route 53 is a **fully managed, serverless, globally distributed control/data plane**. Unlike EC2 or RDS instances, there are **no servers to Start, Stop, or Reboot**. Instead, Route 53 operates through explicit configuration state transitions:

| Lifecycle Action | Resource | Behavior & Operational Impact |
|---|---|---|
| **Create** | Hosted Zone / Health Check | Allocates 4 authoritative NS servers (Public) or binds to VPC `+2` resolver (Private). Zone begins answering immediately (`INSYNC` within 60s). |
| **Update (`UPSERT`)** | Record Sets | Atomically updates routing weights, targets, or TTLs. Existing recursive resolvers cache previous answers until old TTL expires — **always lower TTL to `60s` prior to planned cutovers!** |
| **Disable / Invert** | Health Check | `update-health-check --disabled` stops probes and forces health status to healthy (useful during planned maintenance), while `--inverted` flips pass/fail logic. |
| **Activate / Deactivate** | DNSSEC KSK | Transitions Key-Signing Key between `ACTIVE`, `INACTIVE`, and `ACTION_NEEDED`. **Never delete or deactivate a KSK while a matching DS record remains at the registrar**, or DNSSEC-validating resolvers (`8.8.8.8`, `1.1.1.1`) will reject the entire domain (`SERVFAIL`). |
| **Disable** | DNSSEC Signing | `disable-hosted-zone-dnssec` stops signing zone records (only run AFTER removing DS records from registrar and waiting for parent DS TTL expiry). |
| **Delete** | Hosted Zone | Only permitted after **every non-`NS` and non-`SOA` record set** is deleted and DNSSEC is disabled. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart TD
    User["Clients / Browsers"] -->|"HTTPS Query"| R53["Amazon Route 53 (Public Hosted Zone)"]
    R53 -->|"Alias A (Weighted 95/5)"| ALB_P["ALB Stable (us-east-1)"]
    R53 -->|"Alias A (Weighted 5%)"| ALB_C["ALB Canary (us-east-1)"]
    R53 -->|"Alias A (Apex)"| CF["Amazon CloudFront"]
    R53 -->|"Alias A (Bucket = Domain)"| S3Web["Amazon S3 Static Website"]
    R53 -->|"CNAME Validation Record"| ACM["AWS Certificate Manager (ACM)"]
    R53 -->|"HealthCheckStatus Metric (us-east-1)"| CW["Amazon CloudWatch Alarm"]
    CW -->|"ALARM State"| SNS["Amazon SNS Topic -> Email / Chat"]
```

### Integration 1: Route 53 -> Application Load Balancer (Weighted Canary + ACM DNS Validation)
- **Source -> Destination**: Route 53 Public Hosted Zone -> [Application Load Balancer](./application-load-balancer.md) (and [ACM](../06-IAM-and-Security/aws-certificate-manager.md)).
- **Purpose**: Provide TLS-encrypted custom domain routing (`app.example.com`) with automated certificate renewal and gradual A/B canary traffic shifting (`State M1 S1-18`).
- **Prerequisites**: Public Hosted Zone active and delegated; ACM certificate requested in `us-east-1` with DNS Validation; two ALBs (`prod-alb`, `canary-alb`) running in ≥2 Public Subnets with HTTPS `:443` listeners.
- **IAM Permissions**: `route53:ChangeResourceRecordSets`, `acm:RequestCertificate`, `elasticloadbalancing:DescribeLoadBalancers`.
- **Network / Ports**: DNS UDP/TCP `53` to Route 53 Anycast edges; HTTPS TCP `443` to ALB Security Groups.
- **Security**: Enable `EvaluateTargetHealth=true` on both Weighted Alias records; attach AWS WAF to both ALBs; keep ACM DNS validation `CNAME` record permanently in Route 53 so AWS renews certificates automatically before expiry.
- **Console / CLI**: Request ACM cert -> click **Create records in Route 53** -> wait for `ISSUED` -> attach cert to both ALBs -> run `change-resource-record-sets` with `Weight: 95` and `Weight: 5`.
- **Testing**: `dig +short app.example.com` returns ALB public IPs; run 100 `curl -s https://app.example.com/version` calls to confirm ~95/5 distribution.
- **Troubleshooting**: If ACM stays `Pending validation`, verify Registrar NS records match Route 53 Hosted Zone NS records (`dig NS example.com`).

### Integration 2: Route 53 -> Amazon S3 Static Website Hosting (Apex Alias)
- **Source -> Destination**: Route 53 Public Hosted Zone -> [Amazon S3 Static Website Hosting](../04-Storage/s3-static-website-hosting.md).
- **Purpose**: Host static assets or a failover "Site Under Maintenance" page directly at a custom domain or zone apex (`example.com`).
- **Prerequisites**: S3 bucket name **MUST identically match the DNS record name** (e.g., bucket `www.example.com` for `www.example.com`). Static Website Hosting enabled on the bucket (`index.html`), public read policy for `s3:GetObject` (or better: front private S3 with [CloudFront + OAC](../12-Other-Important-Services/amazon-cloudfront.md) for HTTPS!).
- **Network / Ports**: S3 static website endpoints serve **HTTP (`80`) only**; use CloudFront if HTTPS (`443`) is required.
- **CLI**: Point Alias target to S3 website endpoint `s3-website-us-east-1.amazonaws.com` using S3 `us-east-1` Hosted Zone ID **`Z3AQBSTGFYJSTF`**.
- **Troubleshooting**: If S3 returns `404 NoSuchBucket`, your S3 bucket name does not exactly match the requested `Host` header (`www.example.com`).

### Integration 3: Route 53 Health Checks -> CloudWatch Alarms -> SNS Notifications
- **Source -> Destination**: Route 53 Health Check -> [CloudWatch Alarms](../07-Monitoring-and-Observability/cloudwatch-alarms.md) -> [Amazon SNS](../08-Application-Integration/amazon-sns.md).
- **Purpose**: Trigger immediate incident notifications when `HealthCheckStatus` drops to `0` (`Unhealthy`), or feed private VPC CloudWatch alarms into Route 53 failover.
- **Prerequisites**: SNS topic in **`us-east-1`**; Route 53 Health Check ID.
- **CLI**:
```bash
aws cloudwatch put-metric-alarm \
  --region us-east-1 \
  --alarm-name "Route53-Canary-HealthCheck-Down" \
  --namespace "AWS/Route53" \
  --metric-name "HealthCheckStatus" \
  --dimensions Name=HealthCheckId,Value="$HC_CANARY_ID" \
  --statistic Minimum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions "<SNS_TOPIC_ARN>"
```
- **Testing**: Temporarily break `/health` on canary targets or test with `aws cloudwatch set-alarm-state --region us-east-1 --alarm-name "Route53-Canary-HealthCheck-Down" --state-value ALARM --state-reason "Drill"` and confirm SNS email arrival.

---

## 8. Security and Encryption

- **Encryption in Transit & Integrity (DNSSEC)**:
  - Standard DNS over UDP/TCP `53` is unencrypted plaintext. Enabling **Route 53 DNSSEC Signing** cryptographically signs DNS responses (`RRSIG`) so validating recursive resolvers detect DNS cache poisoning and BGP/MITM tampering.
  - Route 53 uses an **AWS-managed Zone-Signing Key (ZSK)** rotated automatically, paired with a **Customer-managed Key-Signing Key (KSK)** stored in **AWS KMS (`us-east-1`)** using asymmetric **`ECC_NIST_P256`** (`SIGN_VERIFY`).
  - For encrypted recursive client-to-resolver queries, Route 53 Resolver Endpoints also support **DNS over HTTPS (DoH)**.
- **Encryption at Rest (DNS Logs)**:
  - Route 53 Public DNS Query Logs sent to CloudWatch Logs or S3 (via Resolver Query Logging) should enforce KMS or SSE-S3 encryption at rest.
- **Key Policy & Least Privilege IAM**:
  - Restrict `dnssec-route53.amazonaws.com` in the KMS Key Policy using **`aws:SourceAccount`** and **`aws:SourceArn`** (`arn:aws:route53:::hostedzone/*`) to prevent confused-deputy attacks.
  - Scope IAM permissions by Hosted Zone ARN (`arn:aws:route53:::hostedzone/<ZONE_ID>`) rather than `*` where teams manage separate domains.
- **Public Access Prevention & Zone Isolation**:
  - Keep internal hostnames (`db.corp.internal`, admin portals) strictly inside **Private Hosted Zones** so internal topology never leaks into public DNS enumeration.
  - Prevent **Dangling DNS / Subdomain Takeover**: Whenever deleting an Elastic IP, S3 bucket, CloudFront distribution, or Elastic Beanstalk environment, **delete its Route 53 DNS record FIRST** so an attacker cannot claim the orphaned AWS resource/IP and hijack your subdomain.

### Security Checklist
- **[Mandatory]** Remove orphaned Route 53 records before deleting target AWS resources (prevent subdomain takeover).
- **[Mandatory]** Keep internal service names inside Private Hosted Zones (`PrivateZone=true`), never in Public Hosted Zones.
- **[Mandatory]** Scope DNSSEC KMS key policies with `aws:SourceAccount` and `aws:SourceArn` conditions.
- **[Recommended]** Enable DNSSEC signing on production Public Hosted Zones (`ECC_NIST_P256` KMS CMK in `us-east-1`) and publish `DS` record at registrar.
- **[Recommended]** Enable Public DNS Query Logging (`create-query-logging-config`) to a CloudWatch Logs group in `us-east-1` with KMS encryption and retention policy.
- **[Optional]** Enable Route 53 Registrar Transfer Lock (`enable-domain-transfer-lock`) on registered domains.
- **[Competition-Specific]** Never expose internal database endpoints or unencrypted HTTP endpoints in public DNS records; always inspect `us-east-1` CloudWatch/KMS alignment.

---

## 9. Monitoring

### Key CloudWatch Metrics (`Namespace: AWS/Route53`, Region: `us-east-1`)
| Metric | Dimension | Healthy Baseline | Meaning / Alert Trigger |
|---|---|---|---|
| `HealthCheckStatus` | `HealthCheckId` | `1` | `0` = Unhealthy (`<=18%` of global health checkers pass). Trigger **SNS Critical Alarm** immediately (`Minimum < 1`). |
| `HealthCheckPercentageHealthy` | `HealthCheckId` | `100%` | Percentage of global checkers seeing healthy responses. Alert if `< 80%` for early regional degradation warning! |
| `ConnectionTime` | `HealthCheckId` | `< 500 ms` | TCP connection setup latency from checkers to target. Rising values warn of SYN backlog saturation. |
| `SSLHandshakeTime` | `HealthCheckId` | `< 500 ms` | TLS handshake time; spikes indicate CPU exhaustion or certificate issues. |
| `TimeToFirstByte` | `HealthCheckId` | `< 1000 ms` | App responsiveness from global edge probes. |
| `DNSQueries` | `HostedZoneId` | Workload-dependent | Total DNS query volume per minute (useful for detecting DDoS DNS flood or unexpected traffic drop). |

### Query Logging, Dashboards & CloudTrail
- **Public DNS Query Logging**: Records every DNS query received by Route 53 edge locations (`query-timestamp`, `hosted-zone-id`, `query-name`, `query-type`, `response-code`, `protocol`, `edge-location`, `resolver-ip`) into a **`us-east-1` CloudWatch Logs group** (note: CloudWatch Log Group Resource Policy must grant `route53.amazonaws.com` `logs:CreateLogStream` and `logs:PutLogEvents`).
- **CloudTrail Auditing**: Route 53 control-plane API events (`ChangeResourceRecordSets`, `CreateHostedZone`, `DeleteHostedZone`, `EnableHostedZoneDNSSEC`, `AssociateVPCWithHostedZone`) are logged in **`us-east-1` CloudTrail** for forensic audit.
- **CloudWatch Dashboard**: Pin `HealthCheckStatus` (`Minimum`), `HealthCheckPercentageHealthy` (`Average`), and `DNSQueries` (`Sum`) alongside ALB `HTTPCode_ELB_5XX_Count` during canary rollouts.

---

## 10. Verification

### Console Checks
1. **Hosted Zone -> Records**: Verify all records appear with accurate types (`A` Alias vs `CNAME`), expected `Weight` values, and `Evaluate target health = Yes`.
2. **Health checks**: Status shows green **Healthy** and `% healthy` shows `100%` across checkers.
3. **DNSSEC signing tab**: Status displays **Signing** with `ACTIVE` KSK and valid chain of trust if DS is published.

### CLI & DNS Verification Commands
```bash
# 1. Confirm record synchronization status across all global edge servers
aws route53 list-resource-record-sets --hosted-zone-id "$PUB_ZONE_ID" \
  --query "ResourceRecordSets[?Name=='app.example.com.'].{SetId:SetIdentifier,Weight:Weight,Target:AliasTarget.DNSName,EvalHealth:AliasTarget.EvaluateTargetHealth}" --output table

# 2. Check authoritative name servers assigned to your zone
NS_SERVER=$(aws route53 get-hosted-zone --id "$PUB_ZONE_ID" --query 'DelegationSet.NameServers[0]' --output text)

# 3. Query Route 53 authoritative server directly (bypasses ISP cache!)
dig @"$NS_SERVER" app.example.com A +noall +answer

# 4. Query public recursive resolver and verify DNSSEC (ad flag = Authenticated Data)
dig @1.1.1.1 app.example.com A +dnssec

# 5. Verify Weighted Canary distribution across 20 queries (non-cached direct NS test)
for i in $(seq 1 20); do dig @"$NS_SERVER" app.example.com A +short | tr '\n' ' '; echo ""; done

# 6. Verify Health Check checker consensus
aws route53 get-health-check-status --health-check-id "$HC_CANARY_ID" \
  --query "HealthCheckObservations[*].{Region:Region,Status:StatusReport.Status}" --output table
```

### Expected Output vs. Failure Indicators
- **Healthy**: `dig` returns `status: NOERROR` with ALB IP addresses; `get-health-check-status` prints `Success: HTTP Status Code 200` across checkers.
- **Failure Indicators**: `status: NXDOMAIN` (missing record or registrar NS mismatch), `status: SERVFAIL` (broken DNSSEC DS/KSK chain or all health checks unhealthy with zero fallback), or `100%` of queries hitting a single target despite weighted setup (recursive resolver caching TTL — query `@$NS_SERVER` directly or inspect `SetIdentifier`/`Weight`).

---

## 11. Troubleshooting

### Issue 1: Public Domain Returns `NXDOMAIN` or Old IP Outside VPC
- **Symptom**: `dig @8.8.8.8 app.example.com` returns `NXDOMAIN` or points to an outdated server, even though the record exists in Route 53.
- **Diagnosis**: Registrar authoritative `NS` delegation does not match the 4 Route 53 Hosted Zone name servers, or old NS TTL hasn't expired.
- **Diagnostic Commands**:
  ```bash
  aws route53 get-hosted-zone --id "$PUB_ZONE_ID" --query 'DelegationSet.NameServers'
  dig +trace app.example.com
  ```
- **Root Cause**: A hosted zone was recreated (getting 4 new `awsdns-*` servers), or registrar `NS` records still point to a third-party DNS provider.
- **Fix**: Update the domain registrar's NS records to match the exact 4 `DelegationSet.NameServers` in Route 53 (never edit the `NS` record inside the Route 53 zone alone — update the registrar!).
- **Verification**: `dig NS example.com @8.8.8.8 +short` matches Route 53 `DelegationSet.NameServers` and `dig app.example.com` resolves cleanly.

### Issue 2: Private Hosted Zone (`corp.internal`) Does Not Resolve Inside EC2/Lambda
- **Symptom**: `nslookup db.corp.internal` inside an EC2 instance returns `** server can't find db.corp.internal: NXDOMAIN`.
- **Diagnosis**: VPC DNS attributes are disabled, the VPC is not associated with the PHZ, or the instance uses a custom DHCP Options Set pointing to a non-AWS DNS IP.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsSupport --region us-east-1
  aws ec2 describe-vpc-attribute --vpc-id "$VPC_ID" --attribute enableDnsHostnames --region us-east-1
  aws route53 get-hosted-zone --id "$PRIV_ZONE_ID" --query 'VPCs'
  ```
- **Root Cause**: `enableDnsHostnames` or `enableDnsSupport` is `false`, or the VPC was omitted from `VPCs` during PHZ creation.
- **Fix**:
  ```bash
  aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support '{"Value":true}' --region us-east-1
  aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames '{"Value":true}' --region us-east-1
  aws route53 associate-vpc-with-hosted-zone --hosted-zone-id "$PRIV_ZONE_ID" --vpc VPCRegion=us-east-1,VPCId="$VPC_ID"
  ```
- **Verification**: `dig db.corp.internal` from EC2 returns the private `10.x.x.x` IP via `10.x.0.2`.

### Issue 3: Weighted Canary Keeps Routing to Unhealthy ALB (`502`/`503` Errors)
- **Symptom**: One ALB's backend targets are all unhealthy, yet Route 53 continues returning that ALB's DNS/IP to clients.
- **Diagnosis**: `EvaluateTargetHealth` is `false` on the Alias record, or no Route 53 Health Check is linked, OR all records in the weighted group are unhealthy (triggering Route 53's "fail-open across all records" rule!).
- **Diagnostic Commands**:
  ```bash
  aws route53 list-resource-record-sets --hosted-zone-id "$PUB_ZONE_ID" --query "ResourceRecordSets[?Name=='app.example.com.']"
  aws elbv2 describe-target-health --target-group-arn "<CANARY_TG_ARN>" --region us-east-1
  ```
- **Root Cause**: `EvaluateTargetHealth` was left `false` (default in CLI if omitted!), so Route 53 ignores ALB target health and keeps returning the unhealthy ALB.
- **Fix**: Set `"EvaluateTargetHealth": true` in the Alias record JSON and execute `change-resource-record-sets` (`UPSERT`). Ensure at least one other weighted record remains healthy.
- **Verification**: When all targets in canary TG fail, `dig @ns-xxx.awsdns-xx.com app.example.com` stops returning canary ALB IPs.

### Issue 4: Route 53 Health Check Stays `Unhealthy` for an Internal Load Balancer or Private Target
- **Symptom**: Health check shows `Connection timed out` across all Route 53 checker regions for an internal NLB/ALB or private EC2.
- **Diagnosis**: Public Route 53 Health Checkers cannot reach private VPC CIDRs (`10.0.0.0/8`), or a Security Group blocks Route 53 health checker public IPs.
- **Diagnostic Commands**:
  ```bash
  aws route53 get-health-check-status --health-check-id "$HC_ID"
  aws route53 get-checker-ip-ranges --query 'CheckerIpRanges'
  ```
- **Root Cause**: Route 53 endpoint health checks originate from public internet checker IPs, not inside your VPC.
- **Fix**: For private VPC resources, switch to a **`CLOUDWATCH_METRIC` Health Check** driven by an internal CloudWatch Alarm (e.g., `AWS/ApplicationELB` `HealthyHostCount < 1`), OR for public endpoints add Route 53 Checker IP ranges (`get-checker-ip-ranges`) to the target Security Group/WAF allowlist.
- **Verification**: `get-health-check-status` reports `Healthy` synchronized with the CloudWatch alarm state.

### Issue 5: DNSSEC KSK Creation Fails (`InvalidKMSKeyException` or `KeySigningKeyInParentZone`)
- **Symptom**: `create-key-signing-key` fails with KMS access or invalid key spec errors.
- **Diagnosis**: KMS key created in wrong region (e.g., `us-west-2`), wrong key spec (symmetric `SYMMETRIC_DEFAULT` or RSA instead of `ECC_NIST_P256`), or missing `dnssec-route53.amazonaws.com` policy statements.
- **Diagnostic Commands**:
  ```bash
  aws kms describe-key --key-id "$KMS_KEY_ARN" --region us-east-1 --query 'KeyMetadata.{Spec:KeySpec,Usage:KeyUsage,State:KeyState}'
  aws kms get-key-policy --key-id "$KMS_KEY_ARN" --policy-name default --region us-east-1
  ```
- **Fix**: Create an Asymmetric **`ECC_NIST_P256` / `SIGN_VERIFY`** KMS key specifically in **`us-east-1`** and attach the exact `dnssec-route53.amazonaws.com` policy shown in Section 5.
- **Verification**: `aws route53 get-dnssec --hosted-zone-id "$PUB_ZONE_ID"` displays `ServeSignature: SIGNING`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1` Typical Rates)
- **Hosted Zones**: `$0.50` per hosted zone per month (first 25 zones; `$0.10` after 25). *Note*: Deleted zones created for <12 hours are still pro-rated or billed depending on query activity—avoid creating dozens of unused test zones.
- **DNS Queries**:
  - **Alias queries to AWS resources** (ALB, NLB, CloudFront, S3 Website, API Gateway, VPC Endpoints): **$0.00 (FREE)**.
  - Standard queries (`A`, `AAAA`, `CNAME`, `MX`, `TXT`): `$0.40` per million queries (first 1B/month).
- **Health Checks**:
  - AWS endpoints (ELB/S3/CloudWatch alarms inside same account): `$0.50/month` per health check.
  - Non-AWS/External endpoints: `$0.75/month` per health check (plus `$1.00–$2.00/mo` add-ons for HTTPS, fast `10s` intervals, or string matching).
- **DNSSEC KMS CMK**: `$1.00/month` per KMS Customer Managed Key + API signing calls.

### Cost Traps & Optimization
- **Trap 1 — Paying for `CNAME` instead of `Alias`**: Using a `CNAME` for `www.example.com -> my-alb.elb.amazonaws.com` charges query fees and adds latency; switching to an **Alias `A` record** makes queries **free** and works at the apex!
- **Trap 2 — Orphaned Health Checks**: Deleting a Hosted Zone does **NOT** delete Route 53 Health Checks! Each orphaned fast-interval HTTPS health check silently bills `$2.75+/month`.
- **Trap 3 — Excessive Health Checks for ALB Targets**: Using `EvaluateTargetHealth=true` on ALB Alias records eliminates needing a paid Route 53 Health Check per ALB in many single-protocol cases.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Disable DNSSEC and delete KSK (ONLY if DS record removed from registrar first!)
aws route53 disable-hosted-zone-dnssec --hosted-zone-id "$PUB_ZONE_ID"
aws route53 deactivate-key-signing-key --hosted-zone-id "$PUB_ZONE_ID" --name "prod_ksk_2026"
aws route53 delete-key-signing-key --hosted-zone-id "$PUB_ZONE_ID" --name "prod_ksk_2026"

# 2. Schedule deletion of KMS CMK in us-east-1 (minimum 7-day wait)
aws kms schedule-key-deletion --key-id "$KMS_KEY_ARN" --pending-window-in-days 7 --region us-east-1

# 3. Delete all non-NS and non-SOA records from the Hosted Zone (use DELETE action in change-batch)
aws route53 change-resource-record-sets --hosted-zone-id "$PUB_ZONE_ID" --change-batch file://delete-records.json

# 4. Delete Hosted Zone & Health Checks
aws route53 delete-hosted-zone --id "$PUB_ZONE_ID"
aws route53 delete-health-check --health-check-id "$HC_CANARY_ID"
```

---

## 13. Competition Quick Notes

- **Weighted Canary Rollout (`State M1 S1-18` & `District M2 B18`)**:
  - Always start with a small canary weight (e.g., `95` stable / `5` canary or `90/10`), **enable `EvaluateTargetHealth: true` + Health Checks**, monitor CloudWatch KPIs (5XX, p95 latency), and keep instant rollback ready by updating canary weight to `0` (`UPSERT`). Never flip `100%` immediately or lock static `50/50` without health checks!
- **Apex & AWS Target Rule**: Never try to put a `CNAME` at `example.com` (zone apex) — Route 53 rejects it; use an **Alias (`A`/`AAAA`)** record instead.
- **Private Hosted Zone Trap**: Always check VPC **`enableDnsSupport=true`** AND **`enableDnsHostnames=true`**, plus **VPC Association**, whenever private DNS fails.
- **DNSSEC Region Trap**: Even though Route 53 is global, the DNSSEC KMS key (`ECC_NIST_P256`, `SIGN_VERIFY`) **must** live in **`us-east-1`**.
- **Rapid Verification One-Liners**:
  ```bash
  aws route53 list-hosted-zones --output table
  aws route53 list-health-checks --output table
  aws route53 list-resource-record-sets --hosted-zone-id <ZONE_ID> --output table
  ```
- **Evaluation Checklist**:
  - [ ] Public vs Private Hosted Zone selected appropriately (`PrivateZone` matches security boundary).
  - [ ] Alias records used for ALB/CloudFront/S3 targets with `EvaluateTargetHealth=true`.
  - [ ] Weighted records have unique `SetIdentifier` values and Health Checks attached.
  - [ ] CloudWatch Alarms on `HealthCheckStatus` configured in `us-east-1` -> SNS.
  - [ ] All hosted zones and health checks tagged (`Name`, `env`, `owner`).

---

## 14. Official References

- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Choosing a Routing Policy — Route 53 Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Choosing Between Alias and Non-Alias Records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [Working with Private Hosted Zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html)
- [Configuring DNSSEC Signing in Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec.html)
- [AWS CLI v2 Route 53 Command Reference](https://docs.aws.amazon.com/cli/latest/reference/route53/index.html)
