# Network Load Balancer (NLB)

## 1. Introduction

An **AWS Network Load Balancer (NLB)** is a Layer 4 (Transport Layer) Elastic Load Balancer engineered for extreme throughput, ultra-low microsecond latency, volatile traffic spikes, and non-HTTP network protocols (`TCP`, `UDP`, `TCP_UDP`, and `TLS`). Built on AWS Hyperplane distributed packet-forwarding technology, an NLB handles millions of requests per second while maintaining **one static IPv4 address (Elastic IP or static private IP) per Availability Zone**, preserving the client's original Layer 3 source IP address natively, enabling **AWS PrivateLink** endpoint services, and fronting Application Load Balancers (`alb` target type) when static public IPs are mandatory.

> **Important Architectural Distinction — NLB Static IPs vs. Anycast**: An NLB provides **one static IP per enabled Availability Zone** inside a single AWS Region (regional DNS round-robin across those zonal IPs). If you need **global Anycast static IPs** (the same 2 IPv4 addresses routed over the AWS global backbone from edge locations closest to users across multiple Regions), pair or front your NLB/ALB with [AWS Global Accelerator](./aws-global-accelerator.md).

### Real-World & Competition Use Cases
- **High-Throughput / Non-HTTP Workloads**: Load balance MQTT IoT brokers, gRPC streams, FIX financial trading sockets, multiplayer UDP gaming servers, SMTP relays, or custom TCP database proxies with sub-millisecond latency.
- **Static Public IP Requirement for HTTP Apps**: Front an [Application Load Balancer](./application-load-balancer.md) using an NLB (`--target-type alb`) so partner firewalls can allowlist 2 static Elastic IPs while keeping Layer 7 ALB routing + AWS WAF intact!
- **End-to-End TLS Passthrough & Mutual TLS (mTLS)**: Listen on **`TCP:443`** so encrypted TLS client handshakes and client X.509 certificates pass straight through untouched to backend servers without terminating TLS on the load balancer.
- **AWS PrivateLink SaaS Provider (`WSC2024` / Enterprise Multi-VPC)**: Expose an internal service securely across overlapping-CIDR customer VPCs or separate AWS accounts via `create-vpc-endpoint-service-configuration` backed by an internal NLB.

### Advantages & Disadvantages
- **Advantages**: Microsecond forwarding latency; handles sudden multi-million-RPS traffic bursts with zero pre-warming; static EIPs per AZ; native client source IP preservation (`preserve_client_ip`); supports `TCP`, `UDP`, `TCP_UDP`, `TLS`; only ELB type that powers **AWS PrivateLink** services; supports **Security Groups** natively (can restrict ingress directly on NLB).
- **Disadvantages**: No Layer 7 inspection (cannot route on URL paths/hostnames, inject `X-Forwarded-For`, or attach AWS WAF directly); Cross-Zone Load Balancing is **disabled by default** (and incurs cross-AZ data transfer fees if enabled); TCP/UDP listeners do NOT generate S3 request access logs (only `TLS` listeners emit connection access logs—use [VPC Flow Logs](./vpc-flow-logs.md) for TCP/UDP flow auditing).

### When to Use vs. When NOT to Use
- **Use NLB** for TCP/UDP/mTLS-passthrough traffic, ultra-low-latency streaming, static per-AZ Elastic IP requirements, `ALB` static IP fronting, or creating an **AWS PrivateLink** provider endpoint service.
- **Do NOT use NLB** when you need URL path/host routing, HTTP-to-HTTPS `301` redirects, AWS WAF attachment, OIDC/Cognito authentication, or free cross-zone load balancing across uneven targets (use [ALB](./application-load-balancer.md)), or when scaling Layer 3 inline firewall/IDS virtual appliances (use [GWLB](./gateway-load-balancer.md)).

---

## 2. Architecture

NLB runs on AWS Hyperplane nodes distributed across each enabled Availability Zone, placing one Network Interface (ENI) per AZ inside your chosen subnets and routing flows via 5-tuple hashing (`Source IP + Source Port + Dest IP + Dest Port + Protocol`).

```mermaid
flowchart LR
    Client["Client (203.0.113.25)"] -->|"TCP/UDP/TLS -> Static EIP (AZ-a / AZ-b)"| NLB["Network Load Balancer (Layer 4 Hyperplane)"]
    NLB ---|"Optional Ingress Enforcement"| NLBSG["NLB Security Group"]
    NLB -->|"TCP:443 TLS Passthrough OR TLS:443 Offload"| TG["Target Group (instance / ip / alb)"]
    TG -->|"preserve_client_ip=true (Src IP = 203.0.113.25)"| EC2["EC2 / ECS Tasks (Private Subnets)"]
    TG -->|"proxy_protocol_v2=true (PPv2 TLV Header)"| PLApp["PrivateLink Backend (Reads Client IP + vpce-id)"]
    ConsumerVPC["Consumer VPC Interface Endpoint (vpce-xxx)"] -->|"AWS PrivateLink Backbone"| NLB
```

### Critical Architectural Behaviors

#### 1. Client Source IP Preservation (`preserve_client_ip.enabled`) & Security Group Trap
| Target Group Type & Protocol | Default `preserve_client_ip` | What Source IP Does Target See? | Required Backend Target Security Group Inbound Rule |
|---|---|---|---|
| **`instance`** (`TCP`, `TLS`) | **`true`** (can be toggled) | **Original Client IP** (`203.0.113.25`) | Must allow **Client CIDR / `0.0.0.0/0`** on target port (plus NLB subnet CIDRs for health checks!) |
| **`ip`** (`TCP`, `TLS`) | **`false`** (can be enabled) | **NLB Private Node IP** (`false`) or **Client IP** (`true`) | If `false`: allow **NLB SG** or NLB subnet CIDRs. If `true`: allow **Client CIDR** + NLB subnet CIDRs! |
| **`instance` / `ip`** (`UDP`, `TCP_UDP`) | **`true`** (cannot be disabled) | **Original Client IP** | Must allow **Client CIDR** + NLB subnet CIDRs |
| **`alb`** (`TCP`) | **`false`** (always NLB IP) | **NLB Private IP** | ALB SG allows NLB SG / NLB subnet CIDRs |

> **Hairpinning / Loopback Trap**: If a backend target registered behind an NLB attempts to send traffic **back through that same NLB**, and `preserve_client_ip.enabled=true`, the packet arrives back at the target with `Source IP == Target IP` (loopback conflict) and **times out silently**! Fix: Disable `preserve_client_ip.enabled` (`false`) and enable **`proxy_protocol_v2.enabled=true`** instead if the app needs client IP visibility.

#### 2. Proxy Protocol v2 (`proxy_protocol_v2.enabled`) & AWS PrivateLink TLV
- Prepends a binary Proxy Protocol v2 header to every TCP connection containing original `src_ip`, `dst_ip`, `src_port`, `dst_port`, plus AWS-specific Type-Length-Value (**TLV**) metadata (such as **`PP2_SUBTYPE_AWS_VPCE_ID`** when traffic arrives over AWS PrivateLink!).
- **CRITICAL**: Your backend software (Nginx `listen 80 proxy_protocol;`, HAProxy `accept-proxy`, Envoy) **MUST explicitly support and enable Proxy Protocol v2**—otherwise raw binary PPv2 bytes corrupt HTTP/TLS parsing and break connections!

#### 3. TLS Passthrough vs. TLS Termination
- **`TCP:443` Listener (Passthrough)**: NLB forwards encrypted TCP segments untouched directly to targets. Ideal for **mutual TLS (mTLS)**, zero-trust compliance where load balancer cannot hold private keys, or custom TLS protocols.
- **`TLS:443` Listener (Termination)**: NLB decrypts TLS using an ACM certificate (supports SNI and ALPN negotiation `h2,http/1.1`), optionally logs TLS handshake metadata to S3, and opens plain `TCP` or re-encrypted `TLS` connections to targets.

#### 4. NLB Security Groups & Long-Lived Flow Handling
- NLB supports attaching **Security Groups** (`--security-groups`) at creation or post-creation (`set-security-groups`). Remember: when `preserve_client_ip=true`, if you evaluate SG rules on PrivateLink traffic, enable `--enforce-security-group-inbound-rules-on-private-link-traffic on` if you want NLB SG to gate PrivateLink consumers!
- NLB uses a fixed **350-second TCP idle timeout** (cannot be modified, unlike ALB's configurable idle timeout) and **120-second UDP idle timeout**.
- Enable `deregistration_delay.connection_termination.enabled=true` and `target_failover.on_deregistration=rebalance` / `target_failover.on_unhealthy=rebalance` for **UDP/long-lived TCP** workloads so clients aren't pinned to dead/draining targets!

---

## 3. Prerequisites

1. **AWS Account & IAM Roles**:
   - `LabRole` / `HengHaTeamRole` requires `elasticloadbalancing:*`, `ec2:AllocateAddress`, `ec2:DescribeAddresses`, `ec2:CreateSecurityGroup`, `ec2:CreateVpcEndpointServiceConfiguration` (for PrivateLink), and `acm:ListCertificates` (for TLS termination).
2. **Default Region**: Strictly **`us-east-1`** (`--region us-east-1`).
3. **VPC & Subnets**:
   - For **Internet-facing NLB**: ≥2 **Public Subnets** across distinct AZs (`us-east-1a`, `us-east-1b`) + **1 Elastic IP (`--domain vpc`) per AZ** if using static public IPs.
   - For **Internal / PrivateLink NLB**: ≥2 **Private Subnets** across distinct AZs.
   - Note: Each subnet needs ≥8 available IP addresses; once an NLB is created with an EIP/private IP mapping, you can add AZs later (`set-subnets`) but removing subnets requires recreating or updating mappings carefully.

---

## 4. AWS Console: Complete Implementation

### Task A: Create an Internet-Facing NLB with Static EIPs & TLS Passthrough (`TCP:443`)

1. First allocate **2 Elastic IPs** (one per AZ):
   - Open **EC2** (`us-east-1`) -> **Network & Security** -> **Elastic IPs** -> **Allocate Elastic IP address** -> **Amazon's pool of IPv4 addresses** -> tag `Name=nlb-eip-1a` -> **Allocate** (repeat for `nlb-eip-1b`).
2. In **EC2** left menu -> **Load Balancing** -> **Load Balancers** -> **Create load balancer**.
3. Click **Create** under **Network Load Balancer**.
4. **Basic configuration**:
   - **Load balancer name**: `prod-l4-nlb`.
   - **Scheme**: **Internet-facing** (or **Internal** for PrivateLink / intra-VPC).
   - **IP address type**: `IPv4`.
5. **Network mapping**:
   - **VPC**: Select `prod-vpc`.
   - **Mappings**:
     - Select **`us-east-1a`** -> Public Subnet `prod-public-1a` -> **IPv4 address**: choose **Use an Elastic IP** -> pick `nlb-eip-1a`.
     - Select **`us-east-1b`** -> Public Subnet `prod-public-1b` -> **IPv4 address**: choose **Use an Elastic IP** -> pick `nlb-eip-1b`.
6. **Security groups**:
   - Select `nlb-ingress-sg` (Inbound TCP `443` from `0.0.0.0/0` or allowlisted partner IPs; Outbound TCP `443`/`8080` to backend target CIDRs/SG).
   - *(Note: Once you create an NLB without Security Groups, AWS historically prevented attaching SGs afterward—always attach a Security Group at creation time!)*
7. **Listeners and routing**:
   - **Option 1 — TLS Passthrough**: Protocol **`TCP`**, Port **`443`** -> **Forward to** `l4-passthru-tg` (`TCP:443`, `instance` or `ip` target group).
   - **Option 2 — TLS Termination**: Protocol **`TLS`**, Port **`443`**, Security Policy **`ELBSecurityPolicy-TLS13-1-2-2021-06`**, Default SSL/TLS certificate from **ACM**, **ALPN policy**: `HTTP2Preferred` (or `None`) -> Forward to `tcp-backend-tg` (`TCP:8080`).
8. **Tags & Create**: Tag `Name=prod-l4-nlb`, `env=production` -> **Create load balancer**.
9. **Post-Create Attributes**:
   - Open `prod-l4-nlb` -> **Attributes** tab -> **Edit** -> enable **Deletion protection**; keep **Cross-zone load balancing** **Disabled** unless AZ target counts are unbalanced (to avoid cross-AZ charges).

### Task B: Expose an Internal NLB as an AWS PrivateLink Endpoint Service

1. Create an **Internal** NLB (`prod-internal-nlb`) in Private Subnets across `us-east-1a` & `us-east-1b`.
2. Open **VPC Console** (`us-east-1`) -> **Virtual private cloud** -> **Endpoint services** -> **Create endpoint service**.
3. **Name**: `saas-privatelink-svc`, **Load balancer type**: **Network**, select `prod-internal-nlb`.
4. **Additional settings**: Check **Acceptance required** (recommended for multi-tenant security) -> **Create**.
5. Copy the generated **Service name** (`com.amazonaws.vpce.us-east-1.vpce-svc-xxxxxxxx`) and add trusted Consumer AWS Account ARNs under **Allow principals**.

---

## 5. AWS CLI: Complete Implementation

All commands explicitly pass **`--region us-east-1`**.

```bash
export AWS_REGION="us-east-1"
VPC_ID="<YOUR_VPC_ID>"
PUB_SUB_A="<PUBLIC_SUBNET_A_ID>"
PUB_SUB_B="<PUBLIC_SUBNET_B_ID>"
PRIV_SUB_A="<PRIVATE_SUBNET_A_ID>"
PRIV_SUB_B="<PRIVATE_SUBNET_B_ID>"
```

### Step 1: Allocate Static Elastic IPs (Per AZ) & Create NLB Security Group

```bash
EIP_A=$(aws ec2 allocate-address --domain vpc --region $AWS_REGION \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=nlb-eip-1a}]' \
  --query 'AllocationId' --output text)
EIP_B=$(aws ec2 allocate-address --domain vpc --region $AWS_REGION \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=nlb-eip-1b}]' \
  --query 'AllocationId' --output text)

NLB_SG=$(aws ec2 create-security-group \
  --group-name prod-nlb-sg \
  --description "NLB Layer 4 Ingress SG" \
  --vpc-id "$VPC_ID" --region $AWS_REGION \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$NLB_SG" --protocol tcp --port 443 --cidr 0.0.0.0/0 --region $AWS_REGION
```

### Step 2: Create Target Group (`TCP` + Client IP Preservation & Health Check)

```bash
# Instance target group preserves Client Source IP by default for TCP
NLB_TG_ARN=$(aws elbv2 create-target-group \
  --name "nlb-tcp-443-tg" \
  --protocol TCP \
  --port 443 \
  --vpc-id "$VPC_ID" \
  --target-type ip \
  --health-check-protocol TCP \
  --health-check-port traffic-port \
  --health-check-interval-seconds 10 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 2 \
  --tags Key=Name,Value=nlb-tcp-443-tg \
  --region $AWS_REGION \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Explicitly enable Client IP Preservation on IP target group (off by default for ip targets!)
# Also enable connection termination on deregistration delay expiration
aws elbv2 modify-target-group-attributes \
  --target-group-arn "$NLB_TG_ARN" \
  --attributes \
    Key=preserve_client_ip.enabled,Value=true \
    Key=deregistration_delay.timeout_seconds,Value=30 \
    Key=deregistration_delay.connection_termination.enabled,Value=true \
  --region $AWS_REGION
```
- **Parameters**:
  - `preserve_client_ip.enabled=true`: Makes `ip` targets see the actual client IP rather than the NLB node IP (set `false` + `proxy_protocol_v2.enabled=true` if targets need loopback/hairpinning!).
  - `deregistration_delay.connection_termination.enabled=true`: Cleanly sends TCP RST/FIN to lingering connections once the 30s drain window closes.

### Step 3: Create Internet-Facing NLB with Static EIP Mappings & TLS Passthrough Listener

```bash
NLB_ARN=$(aws elbv2 create-load-balancer \
  --name "prod-l4-nlb" \
  --type network \
  --scheme internet-facing \
  --ip-address-type ipv4 \
  --security-groups "$NLB_SG" \
  --subnet-mappings \
    SubnetId="$PUB_SUB_A",AllocationId="$EIP_A" \
    SubnetId="$PUB_SUB_B",AllocationId="$EIP_B" \
  --tags Key=Name,Value=prod-l4-nlb Key=env,Value=competition \
  --region $AWS_REGION \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

NLB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$NLB_ARN" --region $AWS_REGION --query 'LoadBalancers[0].DNSName' --output text)
echo "NLB_ARN=$NLB_ARN"
echo "NLB_DNS=$NLB_DNS"

# Create Layer 4 TCP:443 Passthrough Listener
NLB_LISTENER_ARN=$(aws elbv2 create-listener \
  --load-balancer-arn "$NLB_ARN" \
  --protocol TCP \
  --port 443 \
  --default-actions Type=forward,TargetGroupArn="$NLB_TG_ARN" \
  --region $AWS_REGION \
  --query 'Listeners[0].ListenerArn' --output text)

# Enable Deletion Protection (keep Cross-Zone OFF unless needed)
aws elbv2 modify-load-balancer-attributes \
  --load-balancer-arn "$NLB_ARN" \
  --attributes \
    Key=deletion_protection.enabled,Value=true \
    Key=load_balancing.cross_zone.enabled,Value=false \
  --region $AWS_REGION
```

### Step 4: (Alternative) Internal NLB + AWS PrivateLink Endpoint Service Configuration

```bash
# 4A. Create Internal NLB (Static Private IPs optional via PrivateIPv4Address)
INT_NLB_ARN=$(aws elbv2 create-load-balancer \
  --name "internal-svc-nlb" \
  --type network \
  --scheme internal \
  --security-groups "$NLB_SG" \
  --subnets "$PRIV_SUB_A" "$PRIV_SUB_B" \
  --tags Key=Name,Value=internal-svc-nlb \
  --region $AWS_REGION \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# 4B. Create PrivateLink Endpoint Service pointing to Internal NLB
VPCE_SVC_ID=$(aws ec2 create-vpc-endpoint-service-configuration \
  --network-load-balancer-arns "$INT_NLB_ARN" \
  --acceptance-required \
  --tag-specifications 'ResourceType=vpc-endpoint-service,Tags=[{Key=Name,Value=saas-privatelink-svc}]' \
  --region $AWS_REGION \
  --query 'ServiceConfiguration.ServiceId' --output text)
echo "VPCE_SVC_ID=$VPCE_SVC_ID"

# Allow a Consumer AWS Account to connect
aws ec2 modify-vpc-endpoint-service-permissions \
  --service-id "$VPCE_SVC_ID" \
  --add-allowed-principals "arn:aws:iam::<CONSUMER_ACCOUNT_ID>:root" \
  --region $AWS_REGION
```

### Step 5: Configure TLS Termination Listener (`TLS:443`) + S3 Connection Logs (Optional)

```bash
# Replace TCP listener with TLS:443 offload if NLB terminates TLS via ACM
TLS_LISTENER_ARN=$(aws elbv2 create-listener \
  --load-balancer-arn "$NLB_ARN" \
  --protocol TLS \
  --port 8443 \
  --ssl-policy "ELBSecurityPolicy-TLS13-1-2-2021-06" \
  --certificates CertificateArn="<ACM_CERT_ARN_US_EAST_1>" \
  --alpn-policy "HTTP2Preferred" \
  --default-actions Type=forward,TargetGroupArn="$NLB_TG_ARN" \
  --region $AWS_REGION \
  --query 'Listeners[0].ListenerArn' --output text)
```

### Step 6: Verification & Cleanup

```bash
aws elbv2 describe-load-balancers --load-balancer-arns "$NLB_ARN" --region $AWS_REGION --query 'LoadBalancers[0].{State:State.Code,AZs:AvailabilityZones}'
aws elbv2 describe-target-health --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION --output table

# Cleanup
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$NLB_ARN" --attributes Key=deletion_protection.enabled,Value=false --region $AWS_REGION
aws elbv2 delete-load-balancer --load-balancer-arn "$NLB_ARN" --region $AWS_REGION
sleep 20
aws elbv2 delete-target-group --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION
aws ec2 release-address --allocation-id "$EIP_A" --region $AWS_REGION
aws ec2 release-address --allocation-id "$EIP_B" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

- **NLB Hyperplane Data Plane**: Managed continuously once provisioned (`provisioning` -> `active` -> `active_impaired` -> `failed`). **Cannot be paused or stopped**; incurs fixed hourly charges and consumes static EIPs until deleted.
- **Zero-Prewarm Scaling**: Unlike legacy load balancers, NLB handles millions of concurrent TCP/UDP flows instantaneously without pre-warming tickets.
- **Target Failover & Connection Termination**:
  - Standard TCP (`preserve_client_ip`) relies on target draining (`deregistration_delay.timeout_seconds`).
  - For UDP or persistent TCP/SIP/MQTT streams, configuring `target_failover.on_deregistration=rebalance` and `target_failover.on_unhealthy=rebalance` forces the NLB to immediately redirect existing 5-tuple flows to healthy targets instead of continuing to forward packets to an unhealthy UDP node!

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    Partner["External Partner Allowlist"] -->|"Static EIP (AZ-a/AZ-b)"| NLB["Network Load Balancer (L4)"]
    NLB -->|"Target Group (type: alb)"| ALB["Application Load Balancer (L7 + WAF)"]
    ALB -->|"HTTP/8080"| App["ECS / EC2 Targets"]

    Consumer["Consumer VPC App"] -->|"Private IP (10.50.1.15)"| VPCE["Interface VPC Endpoint (PrivateLink)"]
    VPCE -->|"AWS Private Backbone"| IntNLB["Provider Internal NLB"]
    IntNLB -->|"PPv2 TLV (vpce-id) + TCP"| SaaS["Provider Microservice"]
```

### Integration 1: NLB (`alb` Target Type) -> Application Load Balancer (Static IP Fronting)
- **Source -> Destination**: Internet-Facing NLB (Static EIPs) -> Target Group (`--target-type alb`) -> Internal/Public [ALB](./application-load-balancer.md).
- **Purpose**: Satisfy third-party enterprise firewall rules requiring fixed IPv4 allowlists while preserving ALB Layer 7 host/path routing, AWS WAF protection, and S3 Access Logs.
- **Prerequisites**: NLB and ALB in the **same VPC** and **same AZs**; ALB must have an active listener matching the NLB Target Group port (`443` or `80`).
- **Network / Security**: NLB Listener `TCP:443` forwards to `alb` TG (`TCP:443` health check `HTTP:80` or `HTTPS:443`); `ALB-SG` allows port `443` from the NLB Security Group / NLB Subnet CIDRs (or client CIDRs if needed—note `alb` TG sets client IP preservation off, so ALB sees NLB node IPs!).
- **CLI**: `aws elbv2 create-target-group --name nlb-to-alb-tg --target-type alb --protocol TCP --port 443 --vpc-id "$VPC_ID" --region us-east-1` -> register `$ALB_ARN`.

### Integration 2: AWS PrivateLink (Consumer VPC Endpoint -> Provider Internal NLB)
- **Source -> Destination**: Consumer VPC Interface Endpoint (`com.amazonaws.vpce.us-east-1.vpce-svc-...`) -> Provider Internal NLB -> Backend Target Group.
- **Purpose**: Expose private APIs or databases across 100+ VPCs or accounts **even when consumer and provider VPC CIDRs overlap** (e.g., both `10.0.0.0/16`!), with zero Internet Gateway or NAT Gateway traversal.
- **Network / Security**:
  - Enable `proxy_protocol_v2.enabled=true` on the provider NLB Target Group if the provider needs to verify which consumer `vpce-xxxx` ID sent each request!
  - Set `--enforce-security-group-inbound-rules-on-private-link-traffic on` on the NLB if using NLB Security Groups to gate PrivateLink traffic.

### Integration 3: AWS Global Accelerator -> NLB / ALB (Global Anycast + Static IPs)
- **Source -> Destination**: [AWS Global Accelerator](./aws-global-accelerator.md) (2 Global Anycast IPv4s) -> Regional NLB (or ALB).
- **Purpose**: Upgrade from NLB's *regional per-AZ* static IPs to **2 global Anycast static IPs** that onboard client TCP/UDP traffic at the nearest AWS Edge Location and ride the congested-free AWS private fiber backbone to `us-east-1` (or multi-region failover!).

---

## 8. Security and Encryption

- **TLS Security**:
  - For **TLS Passthrough (`TCP:443`)**: Backend servers enforce cipher suites, TLS 1.3, and mutual TLS (mTLS) client certificate verification directly—NLB never holds keys or decrypts payload.
  - For **TLS Offload (`TLS:443`)**: Use ACM certificates + `ELBSecurityPolicy-TLS13-1-2-2021-06` (blocks SSLv3, TLS 1.0, TLS 1.1).
- **Security Group Awareness (`preserve_client_ip` Nuance)**:
  - Always attach an explicit **NLB Security Group** at creation time (`--security-groups`) to restrict allowed source CIDRs at the NLB boundary!
  - Remember: if `preserve_client_ip.enabled=true`, your **backend target Security Group** sees the **raw client IP**, NOT the NLB SG! Restrict your backend target SG strictly to the same authorized client CIDRs + NLB subnet CIDRs (for health checks), OR attach SG at the NLB (`--security-groups`) AND disable `preserve_client_ip` (using PPv2 if client IP is needed) so backend targets can chain strictly to `NLB-SG`!
- **PrivateLink Endpoint Acceptance & IAM Principal Whitelisting**: Keep `--acceptance-required` enabled on `create-vpc-endpoint-service-configuration` and grant access only to verified Consumer Account ARNs (`arn:aws:iam::<ACCOUNT>:root`).

### Security Checklist
- **[Mandatory]** Attach an explicit Security Group (`--security-groups`) when creating the NLB (never leave NLB wide open on unnecessary ports).
- **[Mandatory]** Enable Deletion Protection (`deletion_protection.enabled=true`) on production NLBs.
- **[Mandatory]** Account for `preserve_client_ip.enabled` in backend Target Security Groups (and enable VPC Flow Logs on NLB subnets for L4 audit visibility!).
- **[Recommended]** Require endpoint acceptance (`--acceptance-required`) and restrict allowed principals on AWS PrivateLink Endpoint Services.
- **[Recommended]** Use `ELBSecurityPolicy-TLS13-1-2-2021-06` (or newer) on any NLB `TLS` termination listener, or `TCP:443` passthrough for strict end-to-end mTLS.
- **[Optional]** Enable S3 access logs on `TLS` NLB listeners (`access_logs.s3.enabled=true`, SSE-S3 bucket) to audit TLS cipher/client handshake negotiations.
- **[Competition-Specific]** In `WSC2024` / `IndiaSkills` architectures requiring strict zero-`0.0.0.0/0` backend SGs, place backends behind an internal NLB/PrivateLink or ALB SG chain, and inspect NLB `preserve_client_ip` settings whenever PrivateLink or loopback flows fail!

---

## 9. Monitoring

### Key CloudWatch Metrics (`Namespace: AWS/NetworkELB`, Region: `us-east-1`)
| Metric | Meaning | Alert / Diagnostic Threshold |
|---|---|---|
| `HealthyHostCount` / `UnHealthyHostCount` | Healthy vs failing backend targets per AZ | Alarm on `UnHealthyHostCount >= 1` -> SNS! |
| `TCP_ELB_Reset_Count` | TCP RST packets sent **by NLB** (e.g., idle 350s timeout hit or connection to unhealthy target) | Sudden spikes warn of client idle timeouts or target crashes |
| `TCP_Target_Reset_Count` | TCP RST packets sent **by backend targets** (app rejected connection, port closed, or app crash) | Alarm on spike -> backend app failure |
| `TCP_Client_Reset_Count` | Client aborted connections early | Diagnostic indicator of client-side timeouts |
| `ActiveFlowCount` & `NewFlowCount` | Concurrent active L4 flows and new flows/sec | Capacity & DDoS anomaly monitoring |
| `ProcessedBytes` & `ConsumedLCUs` | Traffic volume (bytes) and NLB Capacity Units (NLCUs) | Cost & bandwidth tracking |
| `ClientTLSNegotiationErrorCount` / `TargetTLSNegotiationErrorCount` | TLS handshake errors on `TLS` listeners | Certificate/cipher mismatch |

### VPC Flow Logs & CloudTrail
- **Critical**: Raw `TCP`/`UDP` NLB listeners do **not** emit S3 Access Logs (only `TLS` listeners do). Always enable **VPC Flow Logs** on the NLB subnets (`ALL` traffic to CloudWatch Logs / S3) to inspect rejected TCP SYNs, source IPs, and ephemeral return drops!
- **CloudTrail**: Tracks `CreateLoadBalancer`, `ModifyTargetGroupAttributes`, `CreateVpcEndpointServiceConfiguration`, and `AcceptVpcEndpointConnections`.

---

## 10. Verification

### Console Checks
1. **EC2 -> Load Balancers -> `prod-l4-nlb`**: State **`active`**, Type **`network`**, Network mapping shows assigned **Static EIPs** per AZ.
2. **Target Groups -> `nlb-tcp-443-tg`**: Targets show **`healthy`**; **Attributes** confirm `Preserve client IP addresses` and `Proxy protocol v2` match your app configuration.

### CLI & Connectivity Verification Commands
```bash
# 1. Confirm NLB active state and per-AZ static IP addresses
aws elbv2 describe-load-balancers --load-balancer-arns "$NLB_ARN" --region $AWS_REGION \
  --query "LoadBalancers[0].{State:State.Code,DNS:DNSName,AZs:AvailabilityZones[*].{Zone:ZoneName,IPs:LoadBalancerAddresses}}"

# 2. Confirm DNS returns the exact Static Elastic IPs allocated
dig +short "$NLB_DNS"

# 3. Verify Target Group attributes & target health
aws elbv2 describe-target-group-attributes --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION --output table
aws elbv2 describe-target-health --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION --output table

# 4. Test raw L4 TCP / TLS Passthrough connectivity directly against static EIP and DNS
nc -zv "$NLB_DNS" 443
openssl s_client -connect "${NLB_DNS}:443" -servername app.example.com </dev/null 2>/dev/null | head -n 15
```

---

## 11. Troubleshooting

### Issue 1: Connection Times Out Through NLB When `preserve_client_ip=true`
- **Symptom**: `nc -zv <NLB_DNS> 443` hangs and times out, even though the target application is listening and works locally.
- **Diagnosis**: Backend Target Security Group allows traffic ONLY from the NLB Security Group or VPC CIDR—forgetting that `preserve_client_ip=true` leaves the **external client's public IP** as the packet source IP!
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-group-attributes --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION
  aws ec2 describe-security-groups --group-ids "<TARGET_SG_ID>" --region $AWS_REGION
  ```
- **Root Cause**: When client IP preservation is enabled (`default true` for `instance` targets), packets reaching the target still carry `src = <Client_Public_IP>`. A Target SG permitting only `10.10.0.0/16` or `NLB-SG` drops every packet!
- **Fix**: Either (A) update Target SG inbound rule to allow authorized Client CIDRs (and keep NLB SG restrictive!), OR (B) for `ip` targets, set `preserve_client_ip.enabled=false` (and use `proxy_protocol_v2` if the app needs client IP) so traffic arrives from NLB node private IPs!
- **Verification**: `nc -zv $NLB_DNS 443` succeeds immediately and VPC Flow Logs show `ACCEPT`.

### Issue 2: Hairpinning / Loopback Connection Failure (Target Calls Its Own NLB)
- **Symptom**: An app on EC2-1 connects to the NLB DNS name; when NLB hashes the flow back to EC2-1, the connection hangs indefinitely; connections that land on EC2-2 work intermittently!
- **Diagnosis**: Classic **NAT loopback / hairpinning failure** caused by `preserve_client_ip.enabled=true`!
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-group-attributes --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION | grep preserve_client_ip
  ```
- **Root Cause**: EC2-1 sends packet `src=EC2-1 -> dst=NLB`. With client IP preserved, NLB sends `src=EC2-1 -> dst=EC2-1` back onto the same host interface; Linux kernel drops/misroutes packets where source IP matches its own local IP!
- **Fix**: Set `preserve_client_ip.enabled=false` on the Target Group (`ip` target type), or stop targets from calling their own NLB (use internal service discovery or separate internal tier). Enable `proxy_protocol_v2.enabled=true` if client IP visibility is still required.
- **Verification**: Repeat 20 requests from EC2-1 to `$NLB_DNS` — 100% succeed regardless of which target NLB selects.

### Issue 3: Enabling `proxy_protocol_v2` Immediately Breaks HTTP/TLS Traffic (`Bad Request` / `TLS Alert`)
- **Symptom**: Immediately after setting `proxy_protocol_v2.enabled=true`, clients fail with `400 Bad Request`, `ERR_SSL_PROTOCOL_ERROR`, or `TCP_Target_Reset_Count` spikes.
- **Diagnosis**: Backend web server (Nginx, Apache, Node.js, Envoy) is not configured to strip/parse the 16+ byte binary Proxy Protocol v2 preamble before reading HTTP/TLS bytes.
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-group-attributes --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION | grep proxy_protocol_v2
  # Inspect raw TCP arrival on target via tcpdump (sudo tcpdump -i eth0 -nn -A port 443 -c 5)
  ```
- **Root Cause**: NLB prepends binary PPv2 header (`\x0d\x0a\x0d\x0a\x00\x0d\x0aQUIT\x0a...`), which non-PPv2 backends misinterpret as corrupt HTTP/TLS ClientHello bytes!
- **Fix**: Either enable `proxy_protocol` parsing on the target listener (e.g., Nginx `listen 443 ssl proxy_protocol;`) **OR** set `proxy_protocol_v2.enabled=false` if the backend does not support PPv2.
- **Verification**: `curl -I https://$NLB_DNS` returns `200 OK` and backend access logs record real client IPs cleanly.

### Issue 4: Health Checks Fail on `ip` Targets Using `preserve_client_ip=true` Across Subnets
- **Symptom**: Targets work when tested directly, yet NLB marks them `unhealthy` (`Target.Timeout`).
- **Diagnosis**: Backend Target SG allows client IPs (`203.0.113.0/24`), but forgot to allow the **NLB Subnet CIDRs** (`10.10.1.0/24`, `10.10.2.0/24`) from which NLB health check probes originate!
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-health --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION
  ```
- **Root Cause**: Even with `preserve_client_ip=true`, **active NLB health checks originate from NLB node private IPs inside the NLB's subnets**, not from external clients.
- **Fix**: Add NLB Subnet CIDRs (or VPC CIDR) inbound rule on the health check port to the Target Security Group.
- **Verification**: Target Health state flips from `unhealthy` -> `healthy`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **NLB Fixed**: `$0.0225/hour` (`~$16.20/month`).
- **NLB Capacity Units (NLCU)**: `$0.006` per NLCU-hour (cheaper per GB than ALB! 1 NLCU = 800 new TCP/TLS flows/sec, 100k active flows/min, 1 GB/hour [TCP/UDP] or 0.4 GB/hour [TLS]).
- **Elastic IPs**: **$0.005/hour** (`~$3.60/month`) per public IPv4 address! *(Remember AWS charges for EVERY public IPv4 address—attached or unattached—so 2 EIPs on an NLB add `~$7.20/month` on top of NLB base cost!)*
- **Cross-Zone Load Balancing**: **$0.00** if disabled (default); **`$0.01/GB`** regional cross-AZ transfer if enabled!

### Cost Traps & Optimization
- **Trap 1 — Unreleased Elastic IPs After Deleting NLB**: Deleting an NLB **detaches** the Elastic IPs without releasing them! Unattached EIPs keep costing `$3.60/month` each and burn AWS EIP quotas (default 5/region). Always run `aws ec2 release-address`!
- **Trap 2 — Enabling Cross-Zone Unnecessarily on High-Bandwidth NLBs**: If pushing 10 TB/month through an NLB with Cross-Zone ON across 2 balanced AZs, half the traffic crosses AZs (`5 TB × $0.01 = $50/mo` wasted). Keep Cross-Zone **OFF** whenever each AZ holds balanced target capacity!
- **Trap 3 — Using NLB Where ALB Alone Suffices**: Don't stack `NLB -> ALB` unless a partner explicitly requires static allowlisted Elastic IPs (adds an extra `$16.20/mo` + `$7.20/mo` EIPs).

### Safe Dependency-Ordered Cleanup
```bash
# 1. Delete PrivateLink Endpoint Service (if created; consumer VPC endpoints must be rejected/deleted first)
aws ec2 delete-vpc-endpoint-service-configurations --service-ids "$VPCE_SVC_ID" --region $AWS_REGION

# 2. Disable deletion protection & delete NLB
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$NLB_ARN" --attributes Key=deletion_protection.enabled,Value=false --region $AWS_REGION
aws elbv2 delete-load-balancer --load-balancer-arn "$NLB_ARN" --region $AWS_REGION
sleep 20

# 3. Delete Target Group & Release Elastic IPs (mandatory to stop $0.005/hr IPv4 charges!)
aws elbv2 delete-target-group --target-group-arn "$NLB_TG_ARN" --region $AWS_REGION
aws ec2 release-address --allocation-id "$EIP_A" --region $AWS_REGION
aws ec2 release-address --allocation-id "$EIP_B" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Layer 4 vs Layer 7 Decision Rule**: Need TCP/UDP, TLS passthrough (mTLS), static per-AZ Elastic IPs, millions of RPS with zero pre-warm, or **AWS PrivateLink** provider? Choose **NLB**! Need HTTP path/host routing, WAF, or S3 HTTP access logs? Choose **ALB**!
- **Client IP Preservation Golden Rules**:
  - `instance` target (`TCP`/`TLS`): `preserve_client_ip` = **ON by default** -> Target SG sees **Client IP**!
  - `ip` target (`TCP`/`TLS`): `preserve_client_ip` = **OFF by default** -> Target SG sees **NLB Node IP** (unless toggled ON)!
  - Hairpinning (target calling its own NLB) **BREAKS** when `preserve_client_ip=true`! Disable it and use `proxy_protocol_v2` instead.
- **Cross-Zone Default**: **OFF by default** on NLB (opposite of ALB!).
- **EIP Cleanup Trap**: Always `release-address` after `delete-load-balancer`!
- **Rapid CLI One-Liners**:
  ```bash
  aws elbv2 describe-load-balancers --region us-east-1 --query "LoadBalancers[?Type=='network'].{Name:LoadBalancerName,Scheme:Scheme,State:State.Code}" --output table
  aws elbv2 describe-target-group-attributes --target-group-arn <TG_ARN> --region us-east-1 --output table
  aws ec2 describe-addresses --region us-east-1 --output table
  ```

---

## 14. Official References

- [What Is a Network Load Balancer?](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Target Groups for Your Network Load Balancers (`preserve_client_ip` & `proxy_protocol_v2`)](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-target-groups.html)
- [Security Groups for Your Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-security-groups.html)
- [Create a TLS Listener for Your Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/create-tls-listener.html)
- [Share Services Through AWS PrivateLink (Endpoint Services)](https://docs.aws.amazon.com/vpc/latest/privatelink/configure-endpoint-service.html)
- [AWS CLI v2 ELBv2 Reference](https://docs.aws.amazon.com/cli/latest/reference/elbv2/index.html)
