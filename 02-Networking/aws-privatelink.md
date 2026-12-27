# AWS PrivateLink

## 1. Introduction
**AWS PrivateLink** provides private, unidirectional, scalable connectivity between **Service Consumer VPCs** and **Service Provider Endpoint Services** (custom microservices, internal enterprise APIs, or AWS Marketplace SaaS products) over the private AWS backbone without using public IP addresses, Internet Gateways, NAT Gateways, VPC Peering, or Transit Gateway.

Whereas [Amazon VPC Endpoints](./vpc-endpoints.md) covers consuming *AWS-owned* services (S3, DynamoDB, ECR, SSM), **AWS PrivateLink Endpoint Services** let *you* expose your own private service—fronted by a **Network Load Balancer (NLB)** (or **Gateway Load Balancer**) in a **Provider VPC**—as a private `vpce-svc-...` service consumable via **Interface Endpoints** (`vpce-...`) across isolated VPCs and AWS accounts.

### Real-World & Competition Examples
- **Overlapping CIDR SaaS / Acquired Company Integration**: Two acquired companies both use `10.0.0.0/16` inside `us-east-1`. Neither [VPC Peering](./vpc-peering.md) nor [AWS Transit Gateway](./aws-transit-gateway.md) can connect identical CIDRs—**AWS PrivateLink** connects them immediately without re-addressing either VPC!
- **Shared Core Microservice Exposure**: A central `Core-Auth-VPC` exposes a private gRPC/HTTPS billing or authentication service via an internal NLB to 200+ consumer VPCs across multiple AWS accounts without opening bidirectional network routing between consumer VPCs.
- **Zero-Trust Unidirectional Isolation**: A payment processing provider allows partner accounts to send API calls into the provider's NLB while mathematically guaranteeing the provider cannot initiate outbound connections back into any partner VPC.

### Advantages vs. Disadvantages
| Dimension | Advantages | Disadvantages / Limitations |
|---|---|---|
| **CIDR Conflicts** | **100% immune to overlapping CIDRs**! Provider and Consumer can share identical `10.0.0.0/16` blocks. | Only supports **TCP** (for NLB-backed Interface Endpoints; UDP requires GWLB/non-PrivateLink patterns). |
| **Security Posture** | **Unidirectional initiation** (Consumer -> Provider only); no transitive routing across consumers; explicit **Allowed Principals** + **Acceptance Required** approval workflow. | Provider cannot initiate requests back to Consumer; Consumer IP visibility requires **Proxy Protocol v2** on the NLB target group (otherwise targets see the NLB private IP!). |
| **Scale & Routing** | Zero VPC Route Table updates; supports thousands of Consumer VPCs cleanly. | Requires an **Internal NLB** (`~$0.0225/hr` + LCU) on the Provider side AND an **Interface Endpoint** (`$0.01/hr/AZ` + `$0.01/GB`) on each Consumer side. |

### When to Use vs. When NOT to Use
- **Use AWS PrivateLink when**:
  - Consumer and Provider VPCs have **overlapping CIDRs** (`10.0.0.0/16` <-> `10.0.0.0/16`).
  - You expose a **client-to-server TCP/HTTP/gRPC API** across different accounts or untrusted partner/tenant VPCs requiring **unidirectional isolation** and **Allowed Principals** governance.
- **Do NOT use AWS PrivateLink when**:
  - Workloads need **bidirectional any-to-any routing** or non-TCP protocols like **NFS (`EFS`)** / **SMB** / **UDP** across non-overlapping VPCs (use [VPC Peering](./vpc-peering.md) or [Transit Gateway](./aws-transit-gateway.md)).
  - Connecting to Amazon S3 or DynamoDB inside the same VPC (use **FREE Gateway VPC Endpoints** in [VPC Endpoints](./vpc-endpoints.md)).

---

## 2. Architecture

### Internal Workings: Provider NLB <-> Consumer Interface ENI
```mermaid
flowchart LR
    subgraph ConsumerVPC["Consumer VPC (10.0.0.0/16 - Overlapping OK!)"]
        App["Consumer App (10.0.10.25)"]
        CEndpoint["Consumer Interface Endpoint ENI (10.0.11.50 - Endpoint-SG: TCP 443)"]
    end

    subgraph PrivateLink["AWS PrivateLink Hyperplane (us-east-1)"]
        Svc["Endpoint Service: com.amazonaws.vpce.us-east-1.vpce-svc-0abc"]
    end

    subgraph ProviderVPC["Provider VPC (10.0.0.0/16 - Identical CIDR OK!)"]
        NLB["Internal Network Load Balancer (NLB-SG: TCP 443)"]
        TG["NLB Target Group (TCP 8080 / Proxy Protocol v2)"]
        Backend["Provider Service (EC2 / ECS / ALB-behind-NLB)"]
    end

    App -->|"1. Connects to Local Private IP 10.0.11.50:443"| CEndpoint
    CEndpoint -->|"2. AWS Hyperplane Encapsulation (Same AZ ID!)"| Svc
    Svc -->|"3. Delivers to Provider NLB (Unidirectional Only)"| NLB
    NLB -->|"4. Forwards to Healthy Targets"| TG --> Backend
```

### Critical Architectural Mechanics
1. **Why Overlapping CIDRs Work**: The Consumer application connects strictly to a **local ENI IP inside the Consumer's own subnet** (`10.0.11.50`). The AWS Hyperplane maps that ENI directly to the Provider's NLB via internal AWS encapsulation, and the NLB forwards traffic to targets using the NLB's own private IP in the Provider VPC—neither VPC's route table ever knows or cares about the other VPC's CIDR!
2. **Physical AZ ID Matching (`use1-az1`, `use1-az2`)**: Across two different AWS accounts, `us-east-1a` in Account A may map to physical AZ `use1-az4`, whereas `us-east-1a` in Account B maps to `use1-az1`! Consumer Interface Endpoint subnets only appear in **Availability Zones where the Provider NLB has active subnets** (matched by physical **AZ ID**, or enable **Cross-Zone Load Balancing** on the Provider NLB so any Consumer AZ can reach healthy targets in any Provider AZ!).
3. **Source IP Preservation & Security**: By default, Provider targets see the **NLB's private IP** as the source IP. To inspect the true Consumer client IP or `vpce-id`, enable **Proxy Protocol v2** on the Provider NLB Target Group (target application must understand Proxy Protocol v2 header!).
4. **Custom Private DNS (`--private-dns-name`)**: Providers can assign a custom private DNS domain (e.g., `api.service.internal`) to their Endpoint Service so Consumers don't have to hardcode `vpce-0123...vpce-svc-0abc.us-east-1.vpce.amazonaws.com`. Before Consumers can enable Private DNS, the Provider must prove domain ownership by adding a generated **TXT verification record** in public DNS (e.g., Route 53).

---

## 3. Prerequisites
- **AWS Account & Role**: `us-east-1` (`LabRole` / `HengHaTeamRole` or admin IAM role). Single-account testing uses two VPCs in the same account; cross-account production uses Provider Account + Consumer Account.
- **Required IAM Permissions**:
  - **Provider Account**: `elasticloadbalancing:*` (NLB + Target Group), `ec2:CreateVpcEndpointServiceConfiguration`, `ec2:ModifyVpcEndpointServicePermissions`, `ec2:AcceptVpcEndpointConnections`, `ec2:RejectVpcEndpointConnections`, `ec2:StartVpcEndpointServicePrivateDnsVerification`, `ec2:CreateTags`.
  - **Consumer Account**: `ec2:CreateVpcEndpoint`, `ec2:DescribeVpcEndpointServices`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`.
- **Dependent AWS Resources**:
  - **Provider VPC**: Healthy target workload (EC2/ECS/ALB) + **Internal Network Load Balancer (`--scheme internal`)** with ≥1 healthy target and Security Group allowing inbound TCP from Consumer endpoints/NLB traffic.
  - **Consumer VPC**: `enableDnsSupport=true` and `enableDnsHostnames=true` + Private Subnets in matching AZ IDs + Endpoint Security Group (`TCP 443` or service port).
- **Local Tools**: AWS CLI v2, `nc`, `curl`, `dig`, SSM Session Manager plugin.

---

## 4. AWS Console: Complete Implementation

### Part A: Provider Side — Build NLB & Create Endpoint Service
1. Open the AWS Console in **US East (N. Virginia) `us-east-1`** (Provider Account).
2. **Create Internal NLB** (skip if an internal NLB already fronts your service):
   - Navigate to **EC2 -> Load Balancers -> Create load balancer -> Network Load Balancer -> Create**.
   - **Name**: `provider-service-nlb`, **Scheme**: **Internal**, **IP address type**: `IPv4`.
   - **VPC & Mappings**: Select Provider VPC and **≥2 Private Subnets** in distinct AZs.
   - **Security groups**: Attach `NLB-SG` allowing inbound service port (e.g., `TCP 443` or `8080`) from Consumer VPC CIDR or `0.0.0.0/0` (note: NLB with PrivateLink can restrict inbound source via Security Group when `EnforceInboundPrivateLinkTraffic` is enabled!).
   - **Listeners**: `TCP 443` (or `TLS 443` with ACM cert) -> Target Group (`provider-tg`, healthy targets verified!).
   - *(Best Practice)*: Once created, go to NLB **Attributes -> Edit -> Cross-zone load balancing = Enabled**.
3. **Create VPC Endpoint Service**:
   - Search **VPC** -> left sidebar **Endpoint services** -> **Create endpoint service**.
   - **Name**: `my-internal-api-service`.
   - **Load balancer type**: **Network**.
   - **Available load balancers**: Select `provider-service-nlb`.
   - **Require acceptance for endpoint**: **Checked** *(Recommended: forces manual Provider approval before any allowed principal can pass traffic)*.
   - **Enable private DNS name**: Optional (check and supply `api.internal.corp` if verifying domain ownership via Route 53 TXT record).
   - **Supported IP address types**: `IPv4`.
   - **Tags**: `Name = my-internal-api-service`, `env = production`.
   - Click **Create**. Capture the generated **Service name** (e.g., `com.amazonaws.vpce.us-east-1.vpce-svc-0abc123def456`).
4. **Configure Allowed Principals (Who Can Discover & Connect)**:
   - Select the new Endpoint Service -> **Allow principals** tab -> **Allow principals**.
   - Enter ARN: `arn:aws:iam::<CONSUMER_ACCOUNT_ID>:root` *(or specific IAM Role ARN; use `*` ONLY for public/multi-tenant marketplace services with strict acceptance!)*.
   - Click **Allow principals**.

### Part B: Consumer Side — Create Interface Endpoint to Provider Service
1. Switch to the **Consumer Account** (or stay in same account, **Consumer VPC**) in **`us-east-1`**.
2. Create an Endpoint Security Group (`Consumer-PL-SG`) in **VPC -> Security groups**:
   - **Inbound rule**: Allow `TCP 443` (or service port) from Consumer App Security Group (`App-SG`) or Consumer VPC CIDR (`10.0.0.0/16`).
3. Navigate to **VPC -> Endpoints -> Create endpoint**:
   - **Name tag**: `consume-provider-api-ep`.
   - **Type**: Select **Endpoint services that use NLBs and GWLBs** (formerly "Other endpoint services").
   - **Service settings -> Service name**: Paste `com.amazonaws.vpce.us-east-1.vpce-svc-0abc123def456` -> click **Verify service**.
     - Expect green banner: **`Service name verified`**. *(If error "Service name could not be verified", check Allowed Principals on Provider side or region mismatch!)*
   - **VPC**: Select Consumer VPC.
   - **Subnets**: Select subnets matching the supported AZs displayed by AWS.
   - **Security groups**: Select `Consumer-PL-SG`.
   - **Enable DNS name**: Check ONLY if Provider configured and verified a custom Private DNS name.
4. Click **Create endpoint**. Status starts as **Pending acceptance**.

### Part C: Provider Side — Accept Consumer Connection
1. Return to Provider Account -> **VPC -> Endpoint services -> Select `my-internal-api-service`**.
2. Click the **Endpoint connections** tab.
3. Select the Consumer's `vpce-...` request (`Pending acceptance`) -> **Actions -> Accept endpoint connection request** -> Confirm (`accept`).
4. Wait ~60 seconds until Status transitions to **Available** on both Provider and Consumer sides!

---

## 5. AWS CLI: Complete Implementation

### Set Region Context
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION
```

### 1. Provider Side: Create VPC Endpoint Service Configuration
```bash
# Assumes Internal NLB ($NLB_ARN) is already provisioned with healthy targets
SVC_ID=$(aws ec2 create-vpc-endpoint-service-configuration \
  --network-load-balancer-arns $NLB_ARN \
  --acceptance-required \
  --supported-ip-address-types ipv4 \
  --tag-specifications 'ResourceType=vpc-endpoint-service,Tags=[{Key=Name,Value=provider-api-svc},{Key=env,Value=production}]' \
  --region $AWS_REGION \
  --query 'ServiceConfiguration.ServiceId' --output text)

SVC_NAME=$(aws ec2 describe-vpc-endpoint-service-configurations \
  --service-ids $SVC_ID --region $AWS_REGION \
  --query 'ServiceConfigurations[0].ServiceName' --output text)

echo "Service ID: $SVC_ID | Service Name: $SVC_NAME"
```
- **What it does**: Publishes the internal NLB as an AWS PrivateLink Endpoint Service (`$SVC_NAME`).
- **Parameters**:
  - `--network-load-balancer-arns`: One or more Internal NLB ARNs.
  - `--acceptance-required`: Enforces explicit Provider approval (`--no-acceptance-required` auto-accepts).
  - `--supported-ip-address-types ipv4`: IPv4 traffic (`ipv6` optional if dual-stack).
- **Captured Variables**: `<SVC_ID>` (`vpce-svc-...`), `<SVC_NAME>` (`com.amazonaws.vpce.us-east-1.vpce-svc-...`).

### 2. Provider Side: Add Allowed Consumer Principals
```bash
CONSUMER_ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text) # Or remote 12-digit Account ID

aws ec2 modify-vpc-endpoint-service-permissions \
  --service-id $SVC_ID \
  --add-allowed-principals "arn:aws:iam::${CONSUMER_ACCOUNT_ID}:root" \
  --region $AWS_REGION
```
- **What it does**: Grants the specified Consumer AWS account permission to verify and attach Interface Endpoints to `$SVC_NAME`.
- **Parameters**: `--add-allowed-principals` accepts root account ARNs (`arn:aws:iam::<ACCOUNT>:root`), specific IAM role/user ARNs, or `*` (never use `*` without strict business need).

### 3. Consumer Side: Create Security Group & Interface VPC Endpoint
```bash
# Ensure Consumer VPC has DNS hostnames & support enabled
aws ec2 modify-vpc-attribute --vpc-id $CONSUMER_VPC_ID --enable-dns-support '{"Value":true}' --region $AWS_REGION
aws ec2 modify-vpc-attribute --vpc-id $CONSUMER_VPC_ID --enable-dns-hostnames '{"Value":true}' --region $AWS_REGION

# Create Consumer Endpoint SG allowing TCP 443 from Consumer App SG
CONSUMER_EP_SG=$(aws ec2 create-security-group \
  --group-name privatelink-consumer-sg \
  --description "Allow TCP 443 from Consumer App tier to PrivateLink ENI" \
  --vpc-id $CONSUMER_VPC_ID \
  --region $AWS_REGION --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $CONSUMER_EP_SG \
  --protocol tcp --port 443 \
  --source-group $CONSUMER_APP_SG \
  --region $AWS_REGION

# Verify which AZs the Provider Endpoint Service supports before choosing subnets!
aws ec2 describe-vpc-endpoint-services \
  --service-names $SVC_NAME --region $AWS_REGION \
  --query 'ServiceDetails[0].AvailabilityZones'

# Create Consumer Interface Endpoint
CONSUMER_VPCE_ID=$(aws ec2 create-vpc-endpoint \
  --vpc-id $CONSUMER_VPC_ID \
  --vpc-endpoint-type Interface \
  --service-name $SVC_NAME \
  --subnet-ids $CONSUMER_SUBNET_A $CONSUMER_SUBNET_B \
  --security-group-ids $CONSUMER_EP_SG \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=consumer-privatelink-ep}]' \
  --region $AWS_REGION \
  --query 'VpcEndpoint.VpcEndpointId' --output text)

echo "Consumer VPCE (Pending Acceptance): $CONSUMER_VPCE_ID"
```
- **What it does**: Allocates PrivateLink ENIs inside Consumer's subnets and opens a pending connection request to `$SVC_NAME`.
- **Note**: Only pass `--private-dns-enabled` if the Provider configured and verified a `--private-dns-name` on `$SVC_ID`.

### 4. Provider Side: Accept Connection & Wait Until Available
```bash
aws ec2 accept-vpc-endpoint-connections \
  --service-id $SVC_ID \
  --vpc-endpoint-ids $CONSUMER_VPCE_ID \
  --region $AWS_REGION

# Wait on Consumer side until state == available
while [ "$(aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $CONSUMER_VPCE_ID --region $AWS_REGION --query 'VpcEndpoints[0].State' --output text)" != "available" ]; do
  sleep 5
done

# Retrieve Consumer Endpoint DNS Name
EP_DNS=$(aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $CONSUMER_VPCE_ID --region $AWS_REGION \
  --query 'VpcEndpoints[0].DnsEntries[0].DnsName' --output text)
echo "PrivateLink Endpoint DNS: $EP_DNS"
```
- **Expected output**: `PrivateLink Endpoint DNS: vpce-0abc...-xyz123.vpce-svc-0abc....us-east-1.vpce.amazonaws.com`.

### 5. Modify & Clean Up (Dependency Order)
```bash
# Consumer deletes its Interface Endpoint FIRST
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $CONSUMER_VPCE_ID --region $AWS_REGION

# Wait ~30s for ENIs to terminate, then delete Consumer SG
aws ec2 delete-security-group --group-id $CONSUMER_EP_SG --region $AWS_REGION

# Provider deletes Endpoint Service Configuration (fails if active connections still exist!)
aws ec2 delete-vpc-endpoint-service-configurations --service-ids $SVC_ID --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
AWS PrivateLink Endpoint Services and Consumer Interface Endpoints are **managed AWS hyperplane constructs**—there is **no Start, Stop, or Reboot** state on the PrivateLink layer itself (though the Provider's underlying EC2/ECS targets behind the NLB can be started/stopped/scaled independently).

| Resource | States & Transitions | Operational Behavior |
|---|---|---|
| **Provider Endpoint Service (`vpce-svc-...`)** | `Active` <-> `Modifying` -> `Deleting` -> `Deleted` | Cannot be deleted while any Consumer `vpce-...` is in `pendingAcceptance` or `available` state; Provider must `reject-vpc-endpoint-connections` first! |
| **Consumer Endpoint Connection (Provider View)** | `pendingAcceptance` -> `available` \| `rejected` | Provider can dynamically revoke an active Consumer anytime via `reject-vpc-endpoint-connections`. |
| **Consumer Interface Endpoint (`vpce-...`)** | `pendingAcceptance` -> `pending` -> `available` \| `rejected` -> `deleting` -> `deleted` | Transitions from `pendingAcceptance` to `pending` -> `available` (~60s) upon Provider acceptance. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    subgraph AccountA["Consumer Account (10.0.0.0/16)"]
        LambdaA["VPC Lambda / ECS Task"]
        EpA["Consumer Interface EP (vpce-111)"]
    end

    subgraph AccountB["Provider Account (10.0.0.0/16 - Overlapping CIDR!)"]
        NLB["Internal NLB (Cross-Zone ON)"]
        ALB["Internal ALB (Path Routing / WAF)"]
        AppB["ECS Microservice / API Backend"]
    end

    LambdaA -->|"HTTPS 443 (vpce-111 DNS)"| EpA
    EpA -->|"PrivateLink Backbone"| NLB
    NLB -->|"TCP 443 Forward (NLB Target Type: ALB)"| ALB
    ALB -->|"L7 HTTP/gRPC Routing"| AppB
```

### Integration 1: Overlapping-CIDR Cross-Account API (`Consumer VPC -> Provider NLB -> Internal ALB -> ECS`)
- **Source -> Destination**: Consumer VPC Lambda / ECS (`10.0.0.0/16`) -> Provider Internal NLB -> Provider Internal ALB (`TargetType=alb`) -> ECS Fargate API (`10.0.0.0/16`).
- **Purpose**: Expose Layer-7 HTTP path routing, AWS WAF protection, and host-header routing (via Internal ALB) to overlapping-CIDR cross-account consumers through PrivateLink (which requires an NLB front-end!).
- **Network & Security**:
  - Consumer `App-SG` -> Outbound `TCP 443` to `Consumer-PL-SG` -> `Consumer-PL-SG` Inbound `TCP 443` from `App-SG`.
  - Provider `NLB-SG` Inbound `TCP 443` (with `EnforceInboundPrivateLinkTraffic` enabled on NLB if restricting by Consumer endpoint/account) -> `ALB-SG` Inbound `TCP 443` from Provider VPC CIDR/NLB -> `ECS-SG` Inbound `TCP 8080` from `ALB-SG`.
- **Testing**: `curl -vk https://<EP_DNS>/health` from Consumer VPC returns HTTP `200 OK` without any VPC Peering or TGW!

### Integration 2: Cross-Region PrivateLink (Consumer in `us-west-2` -> Provider in `us-east-1`)
- **Source -> Destination**: Consumer Interface Endpoint in `us-west-2` (`--supported-regions us-west-2` configured on Provider Endpoint Service in `us-east-1`).
- **Purpose**: Allow cross-region private consumption of an internal service over the AWS backbone without setting up Inter-Region VPC Peering or TGW Peering!
- **Prerequisite**: Add `--supported-regions us-east-1 us-west-2` on `create-vpc-endpoint-service-configuration` (or `modify-vpc-endpoint-service-configuration`).

---

## 8. Security and Encryption
- **Encryption in Transit**: PrivateLink traffic runs entirely across the encrypted AWS physical/Nitro backbone. Always pair PrivateLink with **application-layer TLS (`HTTPS 443` / `TLS 1.3`)** terminated at the Provider NLB (using an ACM certificate) or end-to-end at the Provider ALB/backend!
- **Allowed Principals & Manual Acceptance**: Never set Allowed Principals to `*` unless operating a public SaaS offering, and keep `--acceptance-required` enabled for internal enterprise/competition workloads so unauthorized accounts cannot bind to your service silently.
- **Consumer Endpoint Policy**: Attach a VPC Endpoint Policy on the Consumer `vpce-...` restricting which IAM roles or users inside the Consumer VPC can call the endpoint (when using AWS APIs or SigV4-authenticated services).
- **NLB Security Group (`EnforceInboundPrivateLinkTraffic`)**: Modern NLBs support Security Groups directly; attach an SG to the Provider NLB allowing **only** the required service port (`443`) and enable `EnforceInboundPrivateLinkTraffic` (`modify-load-balancer-attributes` or NLB SG settings) so PrivateLink traffic is strictly filtered by the NLB SG!

### Security Checklist
- **[Mandatory]** Enable **`--acceptance-required`** and restrict **Allowed Principals** to exact Consumer AWS Account IDs or IAM Role ARNs (`arn:aws:iam::<ACCOUNT_ID>:root`).
- **[Mandatory]** Restrict `Consumer-PL-SG` Inbound to **only** the service port (`TCP 443`) from specific Consumer workload Security Groups—never `0.0.0.0/0` or `SSH 22`.
- **[Mandatory]** Terminate **TLS (`HTTPS 443`)** on the Provider NLB/ALB/Target with an ACM/private PKI certificate so payload traffic is encrypted end-to-end.
- **[Recommended]** Attach a **Security Group** directly to the Provider NLB and enable `EnforceInboundPrivateLinkTraffic`.
- **[Recommended]** Enable **VPC Flow Logs** on both Provider NLB subnets and Consumer Endpoint ENI subnets.
- **[Optional]** Enable **Proxy Protocol v2** on the NLB Target Group when the Provider backend needs to audit true Consumer client IPs and `vpce-id`s.

---

## 9. Monitoring
| Component | Metric / Log Source | Key Signal to Monitor |
|---|---|---|
| **Consumer Interface Endpoint** | CloudWatch `AWS/PrivateLinkEndpoints` | `ActiveConnections`, `NewConnections`, `BytesProcessed`, `PacketsDropped` (per endpoint & subnet). |
| **Provider Endpoint Service** | CloudWatch `AWS/PrivateLinkServices` | `ActiveConnections`, `NewConnections`, `BytesProcessed`, `RSTPacketsSent` (resets indicate unhealthy or rejecting Provider NLB targets!). |
| **Provider NLB** | CloudWatch `AWS/NetworkELB` | `HealthyHostCount` (must be `>= 1` in active AZs!), `UnHealthyHostCount`, `TCP_Target_Reset_Count`. |
| **CloudTrail** | `CreateVpcEndpoint`, `AcceptVpcEndpointConnections`, `ModifyVpcEndpointServicePermissions` | Audits cross-account service exposure and connection approvals. |
| **VPC Flow Logs** | Provider NLB ENIs + Consumer Endpoint ENIs | Confirms `ACCEPT` vs `REJECT` on port `443` / target port. |

---

## 10. Verification

### 1. Console Checks
1. **Provider -> VPC -> Endpoint services**: Under **Endpoint connections**, Consumer `vpce-...` shows **State = Available**.
2. **Provider -> EC2 -> Load Balancers -> Target Groups**: Target Group shows **Healthy** targets (`HealthyHostCount >= 1`).
3. **Consumer -> VPC -> Endpoints**: Endpoint shows **Status = Available**; **Subnets** tab shows `Available` ENIs with private IPs in Consumer VPC.

### 2. CLI Verification Commands
```bash
# 1. Provider: Check service details & connected consumer endpoints
aws ec2 describe-vpc-endpoint-connections --region $AWS_REGION \
  --filters "Name=service-id,Values=$SVC_ID" \
  --query 'VpcEndpointConnections[].{EndpointId:VpcEndpointId,Owner:VpcEndpointOwner,State:VpcEndpointState}'

# 2. Provider: Verify NLB targets are healthy
aws elbv2 describe-target-health --target-group-arn $TG_ARN --region $AWS_REGION \
  --query 'TargetHealthDescriptions[].{Target:Target.Id,Port:Target.Port,Health:TargetHealth.State}'

# 3. Consumer: Verify Endpoint is available and fetch DNS + Private ENI IPs
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $CONSUMER_VPCE_ID --region $AWS_REGION \
  --query 'VpcEndpoints[0].{State:State,DNS:DnsEntries[].DnsName,ENIs:NetworkInterfaceIds}'
```

### 3. Live Connectivity Test (From Consumer VPC via SSM Session Manager)
```bash
dig +short $EP_DNS                 # Must resolve to Consumer VPC private IP(s) (10.0.11.50)!
nc -zv $EP_DNS 443                 # Must succeed!
curl -sk https://$EP_DNS/health    # Must return healthy response from Provider backend!
```

---

## 11. Troubleshooting

### Scenario 1: Consumer Fails with `"Service name could not be verified"`
- **Symptom**: Creating the Consumer Interface Endpoint fails during service verification (`InvalidServiceName` / `"Service name could not be verified"`).
- **Diagnosis**: Consumer account is not listed in Provider's Allowed Principals, OR Consumer is in a different AWS Region without cross-region support enabled, OR typo in `vpce-svc-...`.
- **Diagnostic Commands**:
  ```bash
  # Run on Provider side:
  aws ec2 describe-vpc-endpoint-service-permissions --service-id $SVC_ID --region us-east-1
  ```
- **Root Cause**: Provider Endpoint Service denies discovery by default to all accounts not explicitly listed in `AllowedPrincipals`.
- **Fix**: Run `aws ec2 modify-vpc-endpoint-service-permissions --service-id $SVC_ID --add-allowed-principals "arn:aws:iam::${CONSUMER_ACCOUNT_ID}:root" --region us-east-1`.
- **Verification**: Re-run `aws ec2 describe-vpc-endpoint-services --service-names $SVC_NAME --region us-east-1` from the Consumer account—returns `ServiceDetails`.

### Scenario 2: Connection Resets or Hangs After Endpoint Status Is `Available`
- **Symptom**: `dig +short $EP_DNS` resolves to a Consumer private IP, Endpoint state is `available`, yet `curl` times out or returns `Connection reset by peer`.
- **Diagnosis**: Either `Consumer-PL-SG` blocks `TCP 443` inbound from Consumer App, OR Provider NLB Target Group has **0 healthy targets**, OR **Cross-Zone Load Balancing** is disabled on the NLB while Consumer is hitting an AZ where Provider NLB has no healthy targets!
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-health --target-group-arn $TG_ARN --region us-east-1
  aws elbv2 describe-load-balancer-attributes --load-balancer-arn $NLB_ARN --region us-east-1 \
    --query 'Attributes[?Key==`load_balancing.cross_zone.enabled`]'
  ```
- **Root Cause**: When Cross-Zone Load Balancing is `false` on an NLB (AWS default!), traffic hitting Consumer ENI in AZ-1 only forwards to Provider NLB targets in that exact physical AZ ID; if zero healthy targets exist in that AZ, NLB resets/drops the flow!
- **Fix**: Ensure healthy targets exist in every NLB AZ AND enable Cross-Zone Load Balancing (`aws elbv2 modify-load-balancer-attributes --load-balancer-arn $NLB_ARN --attributes Key=load_balancing.cross_zone.enabled,Value=true`), plus verify `Consumer-PL-SG` and `NLB-SG` allow `TCP 443`.
- **Verification**: `curl -sk https://$EP_DNS/health` returns `200 OK` consistently across all Consumer subnets.

### Scenario 3: Cross-Account Subnet AZ Mismatch Error During Consumer Creation
- **Symptom**: Consumer cannot select `us-east-1a` when creating Interface Endpoint because `describe-vpc-endpoint-services` lists only `us-east-1b`, `us-east-1c` in Consumer's account.
- **Diagnosis**: AZ **names** (`us-east-1a`) randomize across AWS accounts; only physical **AZ IDs** (`use1-az1`) align.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-availability-zones --region us-east-1 \
    --query 'AvailabilityZones[].{Name:ZoneName,ZoneId:ZoneId}'
  ```
- **Root Cause**: Consumer selected a subnet whose physical `ZoneId` does not match any AZ where the Provider NLB has an ENI.
- **Fix**: Create/select Consumer subnets in the AZ names matching the `AvailabilityZones` returned by `describe-vpc-endpoint-services --service-names $SVC_NAME` in the Consumer account (or expand Provider NLB to additional AZs).
- **Verification**: `create-vpc-endpoint` succeeds cleanly in the supported Consumer AZs.

### Scenario 4: Provider Cannot Delete Endpoint Service Configuration (`InvalidParameter`)
- **Symptom**: `delete-vpc-endpoint-service-configurations` fails with error stating active or pending endpoint connections exist.
- **Diagnosis**: One or more Consumer `vpce-...` endpoints are still attached (`available` or `pendingAcceptance`).
- **Diagnostic Commands**: `aws ec2 describe-vpc-endpoint-connections --filters "Name=service-id,Values=$SVC_ID" --region us-east-1`
- **Root Cause**: AWS protects Consumers from dangling endpoint service definitions while active connections remain.
- **Fix**: Reject/close all connections on Provider side (`aws ec2 reject-vpc-endpoint-connections --service-id $SVC_ID --vpc-endpoint-ids ...`) or have Consumers delete their endpoints first, then delete the service configuration.
- **Verification**: `delete-vpc-endpoint-service-configurations` returns empty `Unsuccessful` array.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Component | Pricing | Cost Trap |
|---|---|---|
| **Provider Endpoint Service Configuration** | **$0.00/hr** (Free!) | Only the underlying **NLB** (`$0.0225/hr` + LCU) costs money. |
| **Consumer Interface VPC Endpoint** | **$0.01/hr per AZ ENI** + **$0.01/GB** | Creating Interface Endpoints in 4 AZs costs `4 * $7.30 = ~$29.20/mo` idle—use 2 AZs for HA or 1 AZ in strict non-HA cost-ratio labs! |
| **Cross-Region PrivateLink** | Cross-region data transfer (`$0.02/GB` from `us-east-1`) + endpoint hourly | Keep Consumer & Provider in `us-east-1` unless cross-region is explicitly required. |

### Safe Dependency-Ordered Cleanup
1. **Consumer**: Delete Interface Endpoint (`aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $CONSUMER_VPCE_ID`), then delete `Consumer-PL-SG`.
2. **Provider**: Reject any remaining connections (`reject-vpc-endpoint-connections`), delete Endpoint Service (`delete-vpc-endpoint-service-configurations`), then delete Internal NLB + Target Group if no longer needed.

---

## 13. Competition Quick Notes
- **Core Architectural Differentiator (Exam & Scenario Favorite)**:
  - **Overlapping CIDRs across two VPCs?** -> **AWS PrivateLink** (VPC Peering and Transit Gateway BOTH fail!).
  - **Unidirectional Partner/SaaS access across accounts without route table edits?** -> **AWS PrivateLink**.
  - **Provider backs Endpoint Service with**: **Network Load Balancer (NLB)** (for Interface Endpoints) or **Gateway Load Balancer (GWLB)** (for inline security appliances like AWS Network Firewall).
- **3-Minute CLI Checklist**:
  1. Provider NLB (`--scheme internal`, Cross-Zone ON, healthy targets) -> `create-vpc-endpoint-service-configuration --acceptance-required` -> `modify-vpc-endpoint-service-permissions --add-allowed-principals`.
  2. Consumer SG (`TCP 443`) -> `describe-vpc-endpoint-services` (check AZs!) -> `create-vpc-endpoint --vpc-endpoint-type Interface`.
  3. Provider `accept-vpc-endpoint-connections` -> verify `State == available` -> test `curl` / `nc` against Consumer Endpoint DNS!

---

## 14. Official References
- [What is AWS PrivateLink?](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Share Your Services Through AWS PrivateLink (Endpoint Services)](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html)
- [Manage Endpoint Connections & Permissions (`AllowedPrincipals`, Acceptance)](https://docs.aws.amazon.com/vpc/latest/privatelink/configure-endpoint-service.html)
- [AWS CLI Reference — `create-vpc-endpoint-service-configuration`](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-endpoint-service-configuration.html)
- [AWS CLI Reference — `accept-vpc-endpoint-connections`](https://docs.aws.amazon.com/cli/latest/reference/ec2/accept-vpc-endpoint-connections.html)
