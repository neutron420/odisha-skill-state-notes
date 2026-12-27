# Gateway Load Balancer (GWLB)

## 1. Introduction

**AWS Gateway Load Balancer (GWLB)** is a managed **Layer 3 (Network Layer)** transparent network gateway and load balancer within the Elastic Load Balancing (ELB) family. It provides a single entry and exit point for inspecting, routing, and scaling fleets of third-party or custom inline virtual network appliances—such as next-generation firewalls (NGFWs), Intrusion Detection and Prevention Systems (IDS/IPS), Deep Packet Inspection (DPI) engines, DDoS scrubbers, and packet capture brokers—without altering source/destination IP addresses or terminating client transport connections.

Unlike Application Load Balancers (Layer 7) or Network Load Balancers (Layer 4), GWLB operates transparently at **Layer 3** ("bump-in-the-wire"). When traffic routes through a **Gateway Load Balancer Endpoint (`GatewayLoadBalancer` VPC endpoint)**, GWLB encapsulates the original IP packet inside a **GENEVE (Generic Network Virtualization Encapsulation)** header over **UDP port `6081`**, distributes flows across healthy appliances using 5-tuple/3-tuple/2-tuple flow stickiness, receives the inspected packet back over GENEVE, decapsulates it, and returns it across the exact same VPC Endpoint back into the consumer VPC's routing path.

> **Important Architectural Connection**: **AWS Network Firewall** uses **Gateway Load Balancer Endpoints (`vpce-...`)** under the hood as its data-plane insertion mechanism inside firewall subnets. Understanding GWLB directly explains why Network Firewall endpoints appear in VPC route tables as `vpce-...` targets and why Transit Gateway **Appliance Mode** is required for symmetric routing.

### Real-World & Competition Use Cases
- **Centralized Multi-VPC Inspection (Hub-and-Spoke)**: Inspecting East-West (VPC-to-VPC), North-South Egress (`0.0.0.0/0`), and Hybrid (VPN/Direct Connect) traffic through a central Inspection VPC attached to [AWS Transit Gateway](./aws-transit-gateway.md).
- **Transparent Ingress Protection**: Inserting inline firewalls directly behind an [Internet Gateway](./internet-gateway.md) via **IGW Ingress Routing (Edge Association)** before traffic reaches public ALBs, NLBs, or bastion hosts.
- **Compliance & Regulated Traffic Mirroring/Filtering**: Enforcing stateful Suricata/Palo Alto/Fortinet/Check Point policies across multiple AWS accounts via AWS PrivateLink without deploying dedicated firewall appliances in every spoke VPC.
- **Competition Scenarios (IndiaSkills / WSC2024 TP53)**: Inspecting centralized egress traffic in an Egress/Inspection VPC where spoke traffic traverses TGW -> Firewall/GWLBE Subnet -> NAT Gateway -> IGW (`WSC2024 Day 3` multi-VPC inspection architecture).

### Advantages & Disadvantages

| Dimension | Advantages | Disadvantages / Limitations |
| :--- | :--- | :--- |
| **Transparency** | True L3 bump-in-the-wire; preserves original client IP, destination IP, ports, and TLS sessions | Appliances **must** support **GENEVE (UDP `6081`)** decapsulation/re-encapsulation (standard Linux/EC2 without a GENEVE handler drops packets) |
| **Scalability & HA** | Elastic horizontal scaling of appliances across AZs with automatic health checks | Requires careful asymmetric-routing design (TGW Appliance Mode, zonal GWLBEs, cross-zone considerations) |
| **Multi-Account / Multi-VPC** | Powered by PrivateLink (`GatewayLoadBalancer` endpoints); clean separation between Security Provider VPC and Workload Consumer VPCs | Adds hourly and per-GB costs for both GWLB and every GWLB Endpoint |
| **Operational Overhead** | Zero route-table failover scripting (no custom Lambda modifying ENI routes on appliance failure) | GENEVE encapsulation adds ~68 bytes of header overhead; does not perform L7 routing, TLS termination, or HTTP header manipulation |

### When to Use vs. When NOT to Use
- **Use GWLB when**:
  - You are deploying **third-party virtual security appliances** (Palo Alto VM-Series, Fortinet FortiGate, Check Point CloudGuard, Suricata/Snort custom appliances) that natively speak GENEVE on UDP `6081`.
  - You need **transparent Layer 3 inspection** across all IP protocols (TCP, UDP, ICMP, GRE) with zero IP address translation by the load balancer.
  - You want to share a central fleet of inspection appliances across dozens of VPCs or AWS accounts using PrivateLink.
- **Do NOT use GWLB when**:
  - You only need managed L3-L7 stateful/stateless AWS firewall filtering without managing EC2 appliances -> use **[AWS Network Firewall](./aws-network-firewall.md)** instead.
  - You need HTTP/HTTPS path/host routing, WAF integration, or TLS termination -> use **[Application Load Balancer (ALB)](./application-load-balancer.md)**.
  - You need ultra-low-latency L4 TCP/UDP load balancing to application servers (not inline inspection bump-in-the-wire) -> use **[Network Load Balancer (NLB)](./network-load-balancer.md)** or **[AWS PrivateLink](./aws-privatelink.md)**.

---

## 2. Architecture

### Internal Components & Mechanics
1. **Gateway Load Balancer (`gwy`)**: Deployed in a **Service Provider / Inspection VPC** across one or more Availability Zones. Listens for all IP traffic arriving from linked VPC Endpoint Services and forwards encapsulated packets to its Target Group.
2. **GWLB Target Group (`GENEVE:6081`)**: Registers virtual appliance targets by `instance` ID or private `ip`. Health checks run independently over **TCP**, **HTTP**, or **HTTPS** (never GENEVE) to verify appliance health.
3. **GENEVE Encapsulation & TLV Option (`0x0108`)**:
   - GWLB wraps the original client IP packet inside an outer IP/UDP header (destination **UDP `6081`**) plus a GENEVE header containing **AWS Type-Length-Value (TLV)** metadata (Option Class `0x0108`):
     - **VPC Endpoint ID** (`vpce-...`) identifying which consumer VPC/subnet sent the packet.
     - **Attachment ID** identifying the specific PrivateLink attachment.
     - **64-bit Flow Cookie** ensuring the appliance echoes the exact metadata back so GWLB returns the inspected packet to the exact originating GWLB Endpoint.
   - Because original source/destination IPs stay intact inside the inner packet, the appliance inspects the unaltered flow and simply swaps outer source/destination IPs + outer UDP ports to return the packet to GWLB.
4. **VPC Endpoint Service & GWLB Endpoints (`GatewayLoadBalancer`)**:
   - In the **Provider VPC**, a VPC Endpoint Service wraps the GWLB (`--gateway-load-balancer-arns`).
   - In the **Consumer VPC(s)**, you deploy one **GWLB Endpoint (`vpce-...`) per AZ** in dedicated small subnets (e.g., `/28`), then insert `vpce-...` as the next-hop **target** in VPC route tables.
5. **Flow Stickiness & Failover**:
   - Default stickiness uses a **5-tuple hash** (Source IP, Dest IP, Protocol, Source Port, Dest Port), configurable to 3-tuple or 2-tuple.
   - Target failover policy defaults to `no_rebalance` (existing flows stay pinned; drop if target fails; new flows route to healthy targets) or `rebalance` (existing flows move to healthy targets—useful for stateless appliances, risky for stateful firewalls unless session sync exists).

### Architecture Diagram (Ingress + Centralized Inspection Flow)

```mermaid
flowchart LR
    Internet["Internet Client"] -->|"1. Packet to Public Workload IP"| IGW["Internet Gateway (Consumer VPC)"]
    IGW -->|"2. IGW Edge Route Table -> Target: GWLBE"| GWLBE["GWLB Endpoint (vpce-xxx in Consumer Subnet)"]
    GWLBE -->|"3. PrivateLink Tunnel"| GWLB["Gateway Load Balancer (Provider VPC)"]
    GWLB -->|"4. GENEVE UDP 6081 + AWS TLV 0x0108"| TG["GWLB Target Group (Appliance EC2s)"]
    TG -->|"5. Inspected Packet Returned via GENEVE UDP 6081"| GWLB
    GWLB -->|"6. Decapsulated & Returned"| GWLBE
    GWLBE -->|"7. GWLBE Subnet Route Table -> Local"| AppSub["Public App Subnet (ALB / EC2 Workload)"]
    AppSub -->|"8. Return Traffic -> 0.0.0.0/0 -> GWLBE"| GWLBE
```

### Routing Symmetry Golden Rule
For stateful firewalls behind GWLB, **both forward and return packets MUST traverse the exact same GWLB Endpoint and the exact same appliance instance**.
- **Single-VPC Ingress**: IGW Edge Route Table points `<App_Subnet_CIDR> -> vpce-az1`; App Subnet Route Table points `0.0.0.0/0 -> vpce-az1`; GWLBE Subnet Route Table points `0.0.0.0/0 -> igw-id` (and local VPC CIDR stays `local`). **Never** point the GWLBE subnet's own route table `0.0.0.0/0` back to itself (`vpce-az1`), or you create an instant routing loop!
- **Multi-VPC via Transit Gateway**: Keep Cross-Zone Load Balancing **disabled** on GWLB (recommended for zonal isolation) and enable **Appliance Mode** (`ApplianceModeSupport=enable`) on the Inspection VPC's TGW attachment so TGW pins both directions of a flow to the same AZ's GWLBE.

---

## 3. Prerequisites

1. **AWS Region**: Standardized to `us-east-1` (`N. Virginia`) for IndiaSkills and WorldSkills competitions. All GWLB, Target Group, Endpoint Service, and Consumer GWLBE resources must reside in `us-east-1` (GWLB Endpoints do not span regions).
2. **Account / IAM Role Context**:
   - In AWS Academy / IndiaSkills (`LabRole`) or WSC2024 (`HengHaTeamRole`), verify whether `ec2:CreateVpcEndpointServiceConfiguration` and `elasticloadbalancing:CreateLoadBalancer` are permitted before designing custom appliance labs.
   - Required IAM permissions for full deployment:
     - `elasticloadbalancing:CreateLoadBalancer`, `CreateTargetGroup`, `RegisterTargets`, `ModifyLoadBalancerAttributes`, `ModifyTargetGroupAttributes`, `DescribeLoadBalancers`, `DescribeTargetHealth`, `AddTags`
     - `ec2:CreateVpcEndpointServiceConfiguration`, `ModifyVpcEndpointServicePermissions`, `AcceptVpcEndpointConnections`, `CreateVpcEndpoint`, `CreateRoute`, `ReplaceRoute`, `AssociateRouteTable`
3. **Dependent Network & Compute Resources**:
   - **Provider (Inspection) VPC**: Subnets across `>= 2` Availability Zones (`us-east-1a`, `us-east-1b`) for high availability.
   - **Consumer VPC**: Dedicated **GWLBE Subnet(s)** (e.g., `/28`) separate from Workload/NAT/IGW subnets so route tables do not collide.
   - **Virtual Appliance Instances**: EC2 instances in the Provider VPC running a GENEVE-capable daemon on **UDP `6081`** (e.g., AWS GWLB Tunnel Handler / Suricata / vendor NGFW AMI) AND a health-check endpoint (e.g., Nginx/systemd health probe on **TCP `80`** or **`8080`**).
   - **Security Groups**: Provider Appliance Security Group allowing **Inbound UDP `6081`** and **Inbound TCP health-check port** (e.g., `80`) **only from the GWLB Subnet CIDR(s)** (not `0.0.0.0/0`), plus Outbound `UDP 6081` to GWLB Subnet CIDR(s).
4. **Local Tools**:
   - AWS CLI v2 (`aws --version >= 2.15`), `jq` (for JSON parsing), and SSM Session Manager plugin (`session-manager-plugin`) for testing inside private subnets without SSH port `22`.

---

## 4. AWS Console: Complete Implementation

> Below is the exact end-to-end AWS Console sequence for deploying a **GWLB Inspection Architecture** protecting a Consumer Public Subnet via IGW Ingress Routing in `us-east-1`.

### Phase A — Create the GWLB Target Group
1. Open the AWS Management Console, confirm the top-right region selector is **US East (N. Virginia) `us-east-1`**.
2. In the top search bar, search **`EC2`** -> open **EC2 Dashboard** -> in the left navigation pane under **Load Balancing**, click **Target Groups**.
3. Click **Create target group**:
   - **Target type**: Select **`Instances`** (use `IP addresses` only if targets are non-EC2 IPs or cross-VPC).
   - **Target group name**: Enter `gwlb-appliance-tg`.
   - **Protocol**: Automatically locks to **`GENEVE`** when paired with GWLB (select **`GENEVE`** explicitly; Port automatically sets to **`6081`**—required for GENEVE encapsulation).
   - **IP address type**: **`IPv4`**.
   - **VPC**: Select your **Provider / Inspection VPC** (`inspection-vpc`).
   - **Health checks**:
     - **Protocol**: Select **`TCP`** (or `HTTP` with path `/health` if your appliance exposes an HTTP status endpoint—health checks do NOT use GENEVE).
     - **Port**: Override or leave `Traffic port`? **CRITICAL**: Select **`Override`** and enter `80` (or `8080`) matching the appliance's actual health-check daemon, because appliances typically listen for GENEVE on UDP `6081` and health checks on TCP `80`/`443`!
     - **Healthy threshold**: `3`, **Unhealthy threshold**: `3`, **Timeout**: `5` seconds, **Interval**: `10` seconds (faster failover during competition tests).
   - **Tags**: Add `Name=gwlb-appliance-tg`, `env=prod`, `owner=team`.
4. Click **Next**.
5. On **Register targets**: Select your appliance EC2 instances in the Provider VPC, click **Include as pending below**, then click **Create target group**.
6. *(Optional Failover Tuning)* Open `gwlb-appliance-tg` -> **Attributes** tab -> **Edit** -> under **Target failover**, choose **`No rebalance`** (default for stateful firewalls) or **`Rebalance`** (for stateless IDS/DPI) -> **Save changes**.

### Phase B — Create the Gateway Load Balancer
1. In the left navigation pane under **Load Balancing**, click **Load Balancers** -> **Create load balancer**.
2. Under **Gateway Load Balancer**, click **Create**.
3. Configure **Basic configuration**:
   - **Load balancer name**: `inspection-gwlb` (max 32 chars, alphanumeric + hyphens).
   - **IP address type**: **`IPv4`** (or `Dualstack` if IPv6 consumer inspection is required).
4. Configure **Network mapping**:
   - **VPC**: Select `inspection-vpc`.
   - **Mappings**: Check the Availability Zones (`us-east-1a`, `us-east-1b`) and select the dedicated GWLB subnets in each AZ. GWLB automatically places one ENI per selected subnet.
5. Configure **Listeners and routing**:
   - GWLB has a single implicit IP listener (all ports/protocols). Under **Default action**, select Target Group **`gwlb-appliance-tg`**.
6. Expand **Tags**: Add `Name=inspection-gwlb`, `env=prod`, `owner=team`.
7. Click **Create load balancer** -> click **View load balancer**.
8. Wait until **State** transitions from `Provisioning` to **`Active`**.
9. Open the **Attributes** tab -> click **Edit**:
   - Enable **Deletion protection** (prevents accidental deletion and aligns with evaluation hygiene).
   - Keep **Cross-zone load balancing** **Disabled** if enforcing strict AZ affinity with TGW Appliance Mode; enable ONLY if an AZ might have zero healthy appliances and consumer routes allow cross-AZ flows.

### Phase C — Create the VPC Endpoint Service (PrivateLink Provider)
1. Search **`VPC`** in the top AWS Console search bar -> click **VPC**.
2. In the left navigation pane under **Virtual private cloud**, click **Endpoint services**.
3. Click **Create endpoint service**:
   - **Name**: `gwlb-inspection-service`.
   - **Load balancer type**: Select **`Gateway`**.
   - **Available load balancers**: Select **`inspection-gwlb`**.
   - **Require acceptance for endpoint**: Check **Acceptance required** for multi-account security (or uncheck for automated single-account provisioning).
   - **Supported IP address types**: Check **`IPv4`**.
   - **Tags**: Add `Name=gwlb-inspection-service`, `env=prod`.
4. Click **Create**.
5. Copy the generated **Service name** (format: `com.amazonaws.vpce.us-east-1.vpce-svc-xxxxxxxxxxxxxxxxx`).
6. Open the **Allow principals** tab -> **Allow principals** -> enter `arn:aws:iam::<CONSUMER_ACCOUNT_ID>:root` (needed if consumer VPC is in another AWS account).

### Phase D — Create GWLB Endpoint(s) in the Consumer VPC
1. In **VPC** left menu, click **Endpoints** -> **Create endpoint**.
2. Configure endpoint settings:
   - **Name tag**: `consumer-gwlbe-az1`.
   - **Type**: Select **`Gateway Load Balancer endpoints`** (or **`Endpoint services that use NLBs and GWLBs`** -> verify service name).
   - **Service name**: Paste `com.amazonaws.vpce.us-east-1.vpce-svc-xxxxxxxxxxxxxxxxx` -> click **Verify service**. Expect green banner: *Service name verified*.
   - **VPC**: Select your **Consumer VPC** (`consumer-vpc`).
   - **Subnets**: Select **one dedicated GWLBE subnet** in `us-east-1a` (create a second endpoint `consumer-gwlbe-az2` in `us-east-1b` for multi-AZ—note that unlike Interface Endpoints, each `GatewayLoadBalancer` VPC endpoint maps to **one subnet/AZ** so you can target specific AZ endpoints in route tables!).
   - **Tags**: Add `Name=consumer-gwlbe-az1`, `env=prod`.
3. Click **Create endpoint**.
4. *(If Acceptance required was enabled)* Go back to **VPC -> Endpoint services** -> select `gwlb-inspection-service` -> **Endpoint connections** tab -> select `vpce-...` -> **Actions -> Accept endpoint connection request**. Wait until status becomes **`Available`**.

### Phase E — Insert GWLBE into Consumer VPC Route Tables (IGW Ingress Pattern)
1. In **VPC -> Route tables**, create or select:
   - **`igw-ingress-rt`**:
     - Click **Edge associations** tab -> **Edit edge associations** -> check the **Internet Gateway (`igw-...`)** -> **Save changes**.
     - Click **Routes** tab -> **Edit routes** -> **Add route**:
       - Destination: `<Consumer_Public_App_Subnet_CIDR>` (e.g., `10.20.1.0/24`)
       - Target: **Gateway Load Balancer Endpoint** -> `vpce-...` (`consumer-gwlbe-az1`).
   - **`public-app-rt`** (associated with `10.20.1.0/24`):
     - Edit routes -> set `0.0.0.0/0` target to **Gateway Load Balancer Endpoint** -> `vpce-...` (`consumer-gwlbe-az1`).
   - **`gwlbe-subnet-rt`** (associated with the GWLBE subnet, e.g., `10.20.250.0/28`):
     - Edit routes -> set `0.0.0.0/0` target to **Internet Gateway** -> `igw-...` (NEVER to `vpce-...`!).
2. Verify all three route tables show `Active` status for every route.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Environment & Region Context
```bash
export AWS_REGION="us-east-1"
aws configure set region us-east-1
aws sts get-caller-identity --region us-east-1
```

Assume these existing prerequisites in `us-east-1`:
- Provider VPC: `<INSP_VPC_ID>`, Subnets `<GWLB_SUBNET_A>`, `<GWLB_SUBNET_B>`, Appliance EC2s `<APPLIANCE_ID_A>`, `<APPLIANCE_ID_B>`
- Consumer VPC: `<CONS_VPC_ID>`, IGW `<IGW_ID>`, Public App Subnet `<APP_SUBNET_A>` (`10.20.1.0/24`), GWLBE Subnet `<GWLBE_SUBNET_A>` (`10.20.250.0/28`)

### 5.2 Create Target Group & Register Appliance Targets
```bash
TG_ARN=$(aws elbv2 create-target-group \
  --name gwlb-appliance-tg \
  --protocol GENEVE \
  --port 6081 \
  --vpc-id <INSP_VPC_ID> \
  --target-type instance \
  --health-check-protocol TCP \
  --health-check-port 80 \
  --health-check-interval-seconds 10 \
  --healthy-threshold-count 3 \
  --unhealthy-threshold-count 3 \
  --tags Key=Name,Value=gwlb-appliance-tg Key=env,Value=prod Key=owner,Value=team \
  --region "$AWS_REGION" \
  --query "TargetGroups[0].TargetGroupArn" \
  --output text)
echo "TG_ARN=$TG_ARN"
```
- **What it does**: Creates a GENEVE (`UDP 6081`) target group for GWLB with fast TCP port `80` health checks.
- **Key parameters**:
  - `--protocol GENEVE --port 6081`: Mandatory for GWLB target groups.
  - `--target-type instance`: Registers targets by EC2 instance ID (cannot be changed later).
  - `--health-check-protocol TCP --health-check-port 80`: Decouples health probes from GENEVE port `6081`.
- **Expected output**: `arn:aws:elasticloadbalancing:us-east-1:<ACCOUNT_ID>:targetgroup/gwlb-appliance-tg/<ID>`. Capture in `$TG_ARN`.

Register targets and configure flow stickiness/failover:
```bash
aws elbv2 register-targets \
  --target-group-arn "$TG_ARN" \
  --targets Id=<APPLIANCE_ID_A> Id=<APPLIANCE_ID_B> \
  --region "$AWS_REGION"

aws elbv2 modify-target-group-attributes \
  --target-group-arn "$TG_ARN" \
  --attributes \
    Key=target_failover.on_deregistration,Value=no_rebalance \
    Key=target_failover.on_unhealthy,Value=no_rebalance \
    Key=deregistration_delay.timeout_seconds,Value=60 \
  --region "$AWS_REGION"
```
- **What it does**: Registers appliance instances and sets stateful failover (`no_rebalance`) + 60s flow draining.
- **Expected output snippet**: JSON echoing updated `Attributes` list.

### 5.3 Create Gateway Load Balancer & Configure Attributes
```bash
GWLB_ARN=$(aws elbv2 create-load-balancer \
  --name inspection-gwlb \
  --type gateway \
  --subnets <GWLB_SUBNET_A> <GWLB_SUBNET_B> \
  --ip-address-type ipv4 \
  --tags Key=Name,Value=inspection-gwlb Key=env,Value=prod Key=owner,Value=team \
  --region "$AWS_REGION" \
  --query "LoadBalancers[0].LoadBalancerArn" \
  --output text)
echo "GWLB_ARN=$GWLB_ARN"

aws elbv2 create-listener \
  --load-balancer-arn "$GWLB_ARN" \
  --default-actions Type=forward,TargetGroupArn="$TG_ARN" \
  --region "$AWS_REGION"

aws elbv2 modify-load-balancer-attributes \
  --load-balancer-arn "$GWLB_ARN" \
  --attributes \
    Key=deletion_protection.enabled,Value=true \
    Key=load_balancing.cross_zone.enabled,Value=false \
  --region "$AWS_REGION"
```
- **What it does**: Provisions the GWLB across two AZs, attaches a default forward listener to `$TG_ARN`, enables deletion protection, and disables cross-zone LB for AZ affinity.
- **Key parameters**: `--type gateway` creates a Layer 3 GWLB; `create-listener` binds `$TG_ARN` without specifying port/protocol (GWLB listens on all IP packets).
- **Capture**: `$GWLB_ARN` (`arn:aws:elasticloadbalancing:us-east-1:<ACCOUNT_ID>:loadbalancer/gwy/inspection-gwlb/<ID>`).

Wait for GWLB to reach `active`:
```bash
aws elbv2 wait load-balancer-available --load-balancer-arns "$GWLB_ARN" --region "$AWS_REGION"
```

### 5.4 Create VPC Endpoint Service & Permissions
```bash
SVC_INFO=$(aws ec2 create-vpc-endpoint-service-configuration \
  --gateway-load-balancer-arns "$GWLB_ARN" \
  --acceptance-required \
  --supported-ip-address-types ipv4 \
  --tag-specifications "ResourceType=vpc-endpoint-service,Tags=[{Key=Name,Value=gwlb-inspection-service},{Key=env,Value=prod}]" \
  --region "$AWS_REGION")

SVC_ID=$(echo "$SVC_INFO" | jq -r '.ServiceConfiguration.ServiceId')
SVC_NAME=$(echo "$SVC_INFO" | jq -r '.ServiceConfiguration.ServiceName')
echo "SVC_ID=$SVC_ID SVC_NAME=$SVC_NAME"

# Optional: allow another consumer AWS account principal
aws ec2 modify-vpc-endpoint-service-permissions \
  --service-id "$SVC_ID" \
  --add-allowed-principals "arn:aws:iam::<CONSUMER_ACCOUNT_ID>:root" \
  --region "$AWS_REGION"
```
- **What it does**: Exposes `$GWLB_ARN` as a PrivateLink Endpoint Service and optionally grants cross-account access.
- **Expected output**: `SVC_ID=vpce-svc-0abc123...`, `SVC_NAME=com.amazonaws.vpce.us-east-1.vpce-svc-0abc123...`.

### 5.5 Create Consumer GWLB Endpoint & Accept Connection
```bash
GWLBE_ID=$(aws ec2 create-vpc-endpoint \
  --vpc-id <CONS_VPC_ID> \
  --vpc-endpoint-type GatewayLoadBalancer \
  --service-name "$SVC_NAME" \
  --subnet-ids <GWLBE_SUBNET_A> \
  --tag-specifications "ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=consumer-gwlbe-az1},{Key=env,Value=prod}]" \
  --region "$AWS_REGION" \
  --query "VpcEndpoint.VpcEndpointId" \
  --output text)
echo "GWLBE_ID=$GWLBE_ID"

aws ec2 accept-vpc-endpoint-connections \
  --service-id "$SVC_ID" \
  --vpc-endpoint-ids "$GWLBE_ID" \
  --region "$AWS_REGION"
```
- **What it does**: Creates the `GatewayLoadBalancer` VPC endpoint in `<GWLBE_SUBNET_A>` and accepts the connection on the provider Endpoint Service.
- **Key parameters**: `--vpc-endpoint-type GatewayLoadBalancer` (distinct from `Interface` or `Gateway`); pass only **one** subnet per GWLBE for deterministic per-AZ routing.
- **Capture**: `$GWLBE_ID` (`vpce-0xyz789...`).

### 5.6 Insert Route Tables (IGW Ingress Inspection Example)
```bash
# 1. Create IGW Edge Route Table and associate with IGW
IGW_RT_ID=$(aws ec2 create-route-table \
  --vpc-id <CONS_VPC_ID> \
  --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=igw-ingress-rt}]" \
  --region "$AWS_REGION" \
  --query "RouteTable.RouteTableId" --output text)

aws ec2 associate-route-table \
  --route-table-id "$IGW_RT_ID" \
  --gateway-id <IGW_ID> \
  --region "$AWS_REGION"

aws ec2 create-route \
  --route-table-id "$IGW_RT_ID" \
  --destination-cidr-block 10.20.1.0/24 \
  --vpc-endpoint-id "$GWLBE_ID" \
  --region "$AWS_REGION"

# 2. Route outbound traffic from Public App Subnet -> GWLBE
aws ec2 replace-route \
  --route-table-id <APP_SUBNET_RT_ID> \
  --destination-cidr-block 0.0.0.0/0 \
  --vpc-endpoint-id "$GWLBE_ID" \
  --region "$AWS_REGION"

# 3. Route GWLBE Subnet 0.0.0.0/0 -> IGW (critical!)
aws ec2 replace-route \
  --route-table-id <GWLBE_SUBNET_RT_ID> \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id <IGW_ID> \
  --region "$AWS_REGION"
```
- **What it does**: Forces all IGW-to-App (`10.20.1.0/24`) and App-to-IGW (`0.0.0.0/0`) traffic through `$GWLBE_ID`, while GWLBE itself exits via `<IGW_ID>`.
- **Expected output**: `{"Return": true}` for each `create-route`/`replace-route`.

### 5.7 Verification, Modification & Cleanup Preview
```bash
# Verify GWLB state, target health, and endpoint availability
aws elbv2 describe-load-balancers --load-balancer-arns "$GWLB_ARN" --region "$AWS_REGION"
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --region "$AWS_REGION"
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids "$GWLBE_ID" --region "$AWS_REGION"

# Modify target group failover policy dynamically
aws elbv2 modify-target-group-attributes \
  --target-group-arn "$TG_ARN" \
  --attributes Key=target_failover.on_unhealthy,Value=rebalance \
  --region "$AWS_REGION"
```
*(Full dependency-ordered deletion commands are provided in Section 12.)*

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: AWS Gateway Load Balancer is a **continuously AWS-managed control-plane and elastic data-plane service**. Unlike an EC2 instance or RDS DB instance, a GWLB itself **cannot be "stopped" or "paused" to halt hourly charges**—once created, it stays running across its selected AZs until deleted. However, the **virtual appliance EC2 targets** behind the GWLB follow standard compute Start/Stop/Reboot lifecycles, and GWLB endpoints follow PrivateLink connection states.

```text
GWLB States:
  [Create] --> provisioning --> active (serving traffic)
                                  |-- active_impaired (subset of AZs/targets unhealthy)
                                  |-- failed (provisioning error)
  [Delete] <-- (requires deletion_protection=false & no attached Endpoint Service)

Target Registration States:
  [Register] --> initial (first health checks) --> healthy <--> unhealthy
  [Deregister] --> draining (waits deregistration_delay.timeout_seconds) --> unused

GWLB Endpoint States:
  [Create] --> pendingAcceptance (if acceptance required) --> pending --> available
                 |-- rejected / failed / expired
```

### Lifecycle Operations Summary
- **Create & Enable**: `create-load-balancer --type gateway` triggers `provisioning` -> `active` (typically 2–4 minutes). Creating the Endpoint Service and accepting the GWLB Endpoint activates data-plane flow forwarding.
- **Modify / Update**: Zero-downtime changes include registering/deregistering targets, updating health check thresholds, toggling `load_balancing.cross_zone.enabled`, adding/removing AZ subnets via `set-subnets` (only when supported without active endpoint conflicts), and modifying route tables to bypass or insert `$GWLBE_ID`.
- **Target Stop / Restart (Graceful Maintenance)**: Before stopping or rebooting a firewall EC2 instance (`aws ec2 stop-instances` / `reboot-instances`), **deregister** the target (`aws elbv2 deregister-targets`) so existing flows drain cleanly without blackholing active sessions, then re-register once booted and passing health checks.
- **Disable Traffic Without Deleting GWLB**: Replace VPC routes pointing to `vpce-...` back to `igw-...` or `nat-...` (instant bypass), or reject the endpoint connection on the Endpoint Service (`reject-vpc-endpoint-connections`).
- **Delete**: Must reverse deletion protection (`deletion_protection.enabled=false`), delete consumer GWLB Endpoints first, delete the Endpoint Service Configuration, then delete the GWLB and Target Group.

---

## 7. Service-to-Service Integration

### Integration 1: GWLB + AWS Transit Gateway (Centralized Hub-and-Spoke Inspection)
- **Source / Destination**: Spoke VPCs (`Spoke-A`, `Spoke-B`) <-> **[AWS Transit Gateway](./aws-transit-gateway.md)** <-> Inspection VPC (`GWLB + GWLBEs`) <-> Internet / On-Premises.
- **Purpose**: Inspect all East-West (Spoke-to-Spoke) and North-South Egress (`0.0.0.0/0`) traffic through a single centralized firewall fleet.
- **Prerequisites**: Dedicated TGW attachment subnets (`/28`) and separate GWLBE subnets (`/28`) in each AZ of the Inspection VPC; **TGW Appliance Mode** enabled on the Inspection VPC attachment.
- **IAM Permissions**: `ec2:ModifyTransitGatewayVpcAttachment`, `ec2:CreateTransitGatewayRoute`, `ec2:CreateRoute`.
- **Network Connectivity & Ports**: TGW forwards inner IP packets directly to Inspection VPC TGW ENIs -> TGW Subnet Route Table sends `0.0.0.0/0` (and spoke CIDRs) -> AZ-local GWLBE (`vpce-az`) -> GWLB (`UDP 6081` GENEVE) -> Appliance -> GWLBE -> NAT Gateway (for egress) or TGW (for East-West).
- **Console / CLI Critical Config**:
  ```bash
  aws ec2 modify-transit-gateway-vpc-attachment \
    --transit-gateway-attachment-id <INSP_TGW_ATTACH_ID> \
    --options ApplianceModeSupport=enable \
    --region us-east-1
  ```
- **Testing & Troubleshooting**: Run `traceroute` / `curl` between Spoke-A and Spoke-B across different AZs; if asymmetric drops occur, verify `ApplianceModeSupport=enable` and confirm each TGW subnet RT routes to the **same-AZ** GWLBE.

### Integration 2: GWLB + AWS Network Firewall (Managed Data-Plane Mechanism)
- **Source / Destination**: Consumer/Egress Subnets <-> **[AWS Network Firewall](./aws-network-firewall.md)** Endpoint (`vpce-...`) <-> AWS-managed GWLB + Suricata Engine.
- **Purpose**: AWS Network Firewall automates GWLB + Endpoint Service + GWLBE creation transparently—every Network Firewall endpoint ID (`vpce-0...`) in your firewall subnet is actually an AWS-managed `GatewayLoadBalancer` VPC endpoint!
- **Prerequisites**: Dedicated Firewall Subnets (`>= /28` per AZ) in your VPC, Stateless/Stateful Rule Groups, Firewall Policy.
- **IAM Permissions**: `network-firewall:*`, `ec2:CreateRoute`, `ec2:AssociateRouteTable`.
- **Network Connectivity & Ports**: Route traffic into the Firewall Endpoint `vpce-...` using identical VPC routing patterns as manual GWLB; AWS manages GENEVE `6081` encapsulation internally.
- **CLI Verification of Underlying Endpoint Type**:
  ```bash
  aws network-firewall describe-firewall --firewall-name prod-nfw --region us-east-1 \
    --query "FirewallStatus.SyncStates"
  ```
- **Testing & Troubleshooting**: If traffic bypasses Suricata rules, verify the `vpce-...` ID returned by `describe-firewall` matches the target in the TGW/IGW/NAT route tables for that **exact Availability Zone**.

### Integration 3: GWLB + Internet Gateway (IGW Ingress Routing)
- **Source / Destination**: Public Internet <-> **[Internet Gateway](./internet-gateway.md)** (Edge Association) <-> GWLBE (`vpce-...`) <-> Public ALB/NLB/EC2 Subnets.
- **Purpose**: Perform inline DPI/IDS inspection on public inbound traffic **before** packets reach internet-facing ALBs or EC2 hosts, preserving original client IP addresses.
- **Prerequisites**: Separate GWLBE Subnet (`10.20.250.0/28`), Public Workload Subnet (`10.20.1.0/24`), and an Edge Route Table attached to `igw-...`.
- **Network Connectivity & Ports**: All protocols/ports allowed by Public Workload SG/NACL pass through GWLBE transparently; GWLBE Subnet NACL must allow both client traffic and return ephemeral traffic (`1024-65535`).
- **Testing & Troubleshooting**: Send `curl -I http://<ALB_DNS_OR_EIP>` and observe packet hits in the appliance logs (`tcpdump` / Suricata `eve.json`). If connection times out, inspect the 3-table route chain (`igw-ingress-rt`, `public-app-rt`, `gwlbe-subnet-rt`).

### Integration Architecture Diagram

```mermaid
flowchart LR
    SpokeA["Spoke VPC A (10.1.0.0/16)"] -->|"1. All Traffic"| TGW["AWS Transit Gateway (Appliance Mode = ON)"]
    SpokeB["Spoke VPC B (10.2.0.0/16)"] <-->|"East-West Return"| TGW
    TGW -->|"2. TGW Subnet -> AZ-Local GWLBE"| GWLBE["GWLB Endpoint (vpce-az1)"]
    GWLBE <-->|"3. PrivateLink + GENEVE UDP 6081"| GWLB["GWLB + Virtual Appliance Fleet"]
    GWLBE -->|"4a. East-West -> TGW"| TGW
    GWLBE -->|"4b. Egress 0.0.0.0/0 -> NAT GW"| NAT["NAT Gateway (Public Subnet)"]
    NAT -->|"5. SNAT -> Internet"| IGW["Internet Gateway"]
```

---

## 8. Security and Encryption

### Encryption in Transit & At Rest
- **End-to-End TLS Preservation**: GWLB operates at Layer 3 and **does not terminate TLS/HTTPS**. Client-to-server HTTPS traffic passes transparently inside GENEVE without exposing private keys to GWLB. (TLS decryption occurs only if you explicitly deploy a forward/reverse TLS-inspecting proxy appliance using certificates stored in AWS Secrets Manager / KMS).
- **GENEVE Data Plane Isolation**: GENEVE traffic between GWLB and GWLBE traverses the **AWS PrivateLink internal hypervisor fabric** (encrypted at the AWS Nitro physical/fabric layer, never traversing the public internet). Between GWLB and your appliance EC2s inside the Provider VPC, traffic stays within private VPC subnets—ensure Nitro-based EC2 instance types (`c5`, `c6i`, `m6i`, `t3`) are used for hardware-accelerated VPC encryption in transit between Nitro instances.
- **At-Rest Encryption (Appliance EBS & Logs)**: Encrypt all virtual appliance EBS root/data volumes using a **Customer-Managed AWS KMS Key (CMK)** or `aws/ebs` KMS key, and store appliance packet captures / Suricata logs in SSE-KMS encrypted S3 buckets or KMS-encrypted CloudWatch Log Groups.

### Access Control, IAM, & Endpoint Policies
- **VPC Endpoint Service Principal Allowlisting**: Configure `--acceptance-required` AND explicitly list trusted consumer principals (`arn:aws:iam::<ACCOUNT_ID>:root`) via `modify-vpc-endpoint-service-permissions`. Never use `*` (allow all AWS accounts) on an Endpoint Service!
- **GWLB Endpoint Policy**: Unlike Interface Endpoints for AWS services, `GatewayLoadBalancer` endpoints do **not** support VPC Endpoint resource policies—traffic control is enforced via **Security Groups on the appliance instances**, **NACLs on GWLBE/App subnets**, and **Route Tables**.
- **Strict Security Group on Virtual Appliance ENIs**:
  - **Inbound**: Allow **ONLY `UDP 6081`** (GENEVE) and **TCP `<health_check_port>`** (e.g., `80` or `443`) sourced **strictly from the GWLB Subnet CIDR(s)** (or GWLB ENI private IPs). **Never** allow `0.0.0.0/0` inbound to appliance management ports (`22`, `443`, `8443`)—use **AWS Systems Manager (SSM) Session Manager** for appliance CLI administration.
  - **Outbound**: Allow `UDP 6081` back to GWLB Subnet CIDR(s), plus `TCP 443` to VPC Endpoints/Secrets Manager/CloudWatch Logs for rule updates and telemetry.
- **Console & CLI KMS/Protection Steps**:
  - Enable GWLB Deletion Protection:
    ```bash
    aws elbv2 modify-load-balancer-attributes \
      --load-balancer-arn "$GWLB_ARN" \
      --attributes Key=deletion_protection.enabled,Value=true \
      --region us-east-1
    ```
  - Enforce IMDSv2 on appliance launch templates:
    ```bash
    aws ec2 modify-instance-metadata-options \
      --instance-id <APPLIANCE_ID_A> \
      --http-tokens required \
      --http-endpoint enabled \
      --region us-east-1
    ```

### Security Checklist
- **[Mandatory]** Restrict Appliance Security Group Inbound `UDP 6081` and health-check port strictly to GWLB Subnet CIDRs (`10.x.x.x/28`), never `0.0.0.0/0`.
- **[Mandatory]** Eliminate SSH port `22` (`0.0.0.0/0`) from appliance and consumer workload Security Groups; manage appliances via **SSM Session Manager**.
- **[Mandatory]** Restrict VPC Endpoint Service allowed principals to specific trusted AWS Account ARNs (never `*`) and enable `--acceptance-required`.
- **[Recommended]** Enforce **IMDSv2** (`HttpTokens=required`) and **KMS-encrypted EBS volumes** on all virtual appliance EC2 instances.
- **[Recommended]** Keep **Cross-Zone Load Balancing disabled** on GWLB when operating behind TGW Appliance Mode so stateful inspection remains strictly AZ-aligned.
- **[Optional]** Enable **VPC Flow Logs** (`ALL` traffic) on both the Inspection VPC and Consumer GWLBE subnets for packet-drop auditing.
- **[Competition-Specific]** Enable **Deletion Protection** on the GWLB, tag all resources (`Name`, `env`, `owner`), and verify `us-east-1` placement.

---

## 9. Monitoring

### Amazon CloudWatch Metrics (`AWS/GatewayELB`)
GWLB emits metrics to CloudWatch under namespace **`AWS/GatewayELB`** at **60-second intervals**, **only while traffic/flows are actively traversing the load balancer** (if zero flows occur, data points are omitted).

| Metric Name | Unit | Key Dimensions | Diagnostic Meaning |
| :--- | :--- | :--- | :--- |
| **`HealthyHostCount`** | Count | `TargetGroup`, `LoadBalancer`, `AvailabilityZone` | Number of healthy appliance instances (`Minimum` < 1 triggers outage alarm) |
| **`UnHealthyHostCount`** | Count | `TargetGroup`, `LoadBalancer`, `AvailabilityZone` | Number of appliances failing TCP/HTTP health checks (`Maximum > 0` = degraded) |
| **`ActiveFlowCount`** | Count | `LoadBalancer`, `AvailabilityZone` | Total concurrent L3 flows currently tracked in GWLB flow table |
| **`NewFlowCount`** | Count | `LoadBalancer`, `AvailabilityZone` | Rate of newly established flows per minute |
| **`ProcessedBytes`** | Bytes | `LoadBalancer`, `AvailabilityZone` | Total bytes forwarded through GWLB (ingress + egress) |
| **`PeakBytesPerSecond`** | Bytes/Sec | `LoadBalancer` | Peak throughput used to drive LCU billing |
| **`ConsumedLCUs`** | Count | `LoadBalancer` | Load Balancer Capacity Units consumed (New flows, Active flows, Processed bytes) |
| **`RejectedFlowCount`** | Count | `LoadBalancer`, `AvailabilityZone` | Flows rejected because no healthy target existed or capacity/table limits hit |
| **`BlackHoleDropCount`** | Count | `LoadBalancer`, `AvailabilityZone` | Packets dropped because flow target became unreachable/unhealthy with `no_rebalance` |

### CloudWatch Alarms & SNS Notifications
Create a critical **Unhealthy Appliance Alarm** linked to an SNS topic:
```bash
SNS_ARN=$(aws sns create-topic --name gwlb-alerts --region us-east-1 --query "TopicArn" --output text)

LB_DIM=$(echo "$GWLB_ARN" | awk -F'loadbalancer/' '{print $2}')
TG_DIM=$(echo "$TG_ARN" | awk -F'targetgroup/' '{print "targetgroup/"$2}')

aws cloudwatch put-metric-alarm \
  --alarm-name "GWLB-No-Healthy-Appliances" \
  --namespace "AWS/GatewayELB" \
  --metric-name "HealthyHostCount" \
  --dimensions Name=LoadBalancer,Value="$LB_DIM" Name=TargetGroup,Value="$TG_DIM" \
  --statistic Minimum \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions "$SNS_ARN" \
  --region us-east-1
```
*(Notice `--treat-missing-data notBreaching` prevents false alarms during zero-traffic periods since `AWS/GatewayELB` omits datapoints when idle, while also creating a separate alarm on `UnHealthyHostCount >= 1` for proactive fault alerting!)*

### Logging & Auditing
- **GWLB Access Logs**: Unlike ALB/NLB, **GWLB itself does NOT generate S3 Access Logs**—traffic logging must happen via **VPC Flow Logs** on the GWLBE/GWLB/Appliance ENIs AND inside the **virtual appliance logs** (e.g., Suricata `eve.json` shipped via CloudWatch Agent to `/aws/firewall/appliance`).
- **AWS CloudTrail Events**: Track control-plane modifications (`CreateLoadBalancer`, `DeleteLoadBalancer`, `DeregisterTargets`, `ModifyVpcEndpointServicePermissions`, `AcceptVpcEndpointConnections`, `CreateRoute`, `ReplaceRoute`).

---

## 10. Verification

### 10.1 Console Verification
1. **EC2 -> Load Balancers -> `inspection-gwlb`**: **State** = `Active`; **Attributes** shows `Deletion protection: Enabled`.
2. **EC2 -> Target Groups -> `gwlb-appliance-tg` -> Targets tab**: All registered appliances show **Health status: `Healthy`** in every AZ.
3. **VPC -> Endpoints -> `consumer-gwlbe-az1`**: **Status** = `Available`, **Endpoint type** = `GatewayLoadBalancer`.
4. **VPC -> Route tables**: Confirm `igw-ingress-rt`, `public-app-rt`, and `gwlbe-subnet-rt` show `Status: active` (never `blackhole`) for `vpce-...` routes.

### 10.2 AWS CLI Verification Commands
```bash
# 1. Verify GWLB active state and subnets
aws elbv2 describe-load-balancers \
  --load-balancer-arns "$GWLB_ARN" \
  --query "LoadBalancers[0].{Name:LoadBalancerName,Type:Type,State:State.Code,AZs:AvailabilityZones[*].ZoneName}" \
  --region us-east-1

# 2. Verify Target Group health
aws elbv2 describe-target-health \
  --target-group-arn "$TG_ARN" \
  --query "TargetHealthDescriptions[*].{Instance:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}" \
  --output table --region us-east-1

# 3. Verify GWLB Endpoint connection state
aws ec2 describe-vpc-endpoints \
  --vpc-endpoint-ids "$GWLBE_ID" \
  --query "VpcEndpoints[0].{Id:VpcEndpointId,Type:VpcEndpointType,State:State,Subnet:SubnetIds}" \
  --region us-east-1

# 4. Run VPC Reachability Analyzer (optional deep verification)
aws ec2 create-network-insights-path \
  --source <IGW_ID> \
  --destination <APP_EC2_ENI_ID> \
  --protocol tcp \
  --destination-port 80 \
  --region us-east-1
```
- **Healthy Output Indicator**: `State.Code` is `active`, every target shows `State: healthy`, `VpcEndpoints[0].State` is `available`.
- **Failure Indicator**: Target `State: unhealthy` (`Target.Timeout` or `Target.FailedHealthChecks`), Endpoint `State: pendingAcceptance`, or Route Table target showing `blackhole`.

### 10.3 Functional Packet-Level Test (On Appliance via SSM)
```bash
# Run on appliance EC2 via SSM Session Manager to verify GENEVE encapsulation on UDP 6081
sudo tcpdump -i any -nn udp port 6081 -c 10
```
- **Expected Result**: You observe bidirectional UDP `6081` packets between the GWLB ENI private IP (`10.x.x.x`) and the Appliance ENI IP (`10.x.y.y`) whenever test traffic (`curl http://<APP_PUBLIC_IP>`) hits the Consumer VPC.

---

## 11. Troubleshooting

### Case 1: All Registered Appliance Targets Stuck in `unhealthy` (`Target.Timeout`)
- **Symptom**: `HealthyHostCount = 0`, `UnHealthyHostCount >= 1`, consumer traffic times out or drops (`RejectedFlowCount` spikes).
- **Diagnosis**: GWLB health checks use **TCP/HTTP/HTTPS** (not GENEVE). Either the appliance health-check listener is down, the Target Group health-check port wasn't overridden from `6081`, or the Appliance Security Group blocks the GWLB ENI subnet.
- **Diagnostic Commands**:
  ```bash
  aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --region us-east-1
  aws elbv2 describe-target-groups --target-group-arns "$TG_ARN" --query "TargetGroups[0].{HCProto:HealthCheckProtocol,HCPort:HealthCheckPort}" --region us-east-1
  aws ec2 describe-security-groups --group-ids <APPLIANCE_SG_ID> --region us-east-1
  ```
- **Root Cause**: Target group health-check port defaulted to `Traffic port` (`6081` TCP), or Appliance SG only permitted `UDP 6081` without permitting `TCP 80` (health check) from GWLB subnet CIDRs.
- **Fix**:
  ```bash
  aws elbv2 modify-target-group \
    --target-group-arn "$TG_ARN" \
    --health-check-protocol TCP \
    --health-check-port 80 \
    --region us-east-1
  aws ec2 authorize-security-group-ingress \
    --group-id <APPLIANCE_SG_ID> \
    --protocol tcp --port 80 --cidr <GWLB_SUBNET_CIDR> \
    --region us-east-1
  ```
- **Verification**: Re-run `describe-target-health`; status changes from `initial` -> `healthy` within 30 seconds.

### Case 2: Asymmetric Routing Drops Stateful Firewall Traffic Across Availability Zones
- **Symptom**: TCP SYN reaches the workload, SYN-ACK leaves, but connection hangs or firewall logs "out-of-state / unseen SYN" drops in multi-AZ TGW architectures.
- **Diagnosis**: Forward packet enters Inspection VPC via `us-east-1a` GWLBE -> Firewall-A, while return packet enters via `us-east-1b` GWLBE -> Firewall-B (which lacks the TCP state table entry).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids <INSP_TGW_ATTACH_ID> --query "TransitGatewayVpcAttachments[0].Options" --region us-east-1
  aws elbv2 describe-load-balancer-attributes --load-balancer-arn "$GWLB_ARN" --region us-east-1
  ```
- **Root Cause**: TGW `ApplianceModeSupport` was left `disable` (default!), OR GWLB `load_balancing.cross_zone.enabled` was set to `true` while consumer route tables routed per-AZ.
- **Fix**: Enable `ApplianceModeSupport=enable` on the Inspection VPC TGW attachment and set `load_balancing.cross_zone.enabled=false` on the GWLB.
- **Verification**: Repeat cross-AZ `curl` / `nc -zv` tests; verify via `tcpdump` on Firewall-A that both request and reply GENEVE packets hit the identical appliance.

### Case 3: Total Blackhole / Infinite Routing Loop in Consumer VPC
- **Symptom**: Enabling GWLBE routes causes zero internet reachability and `ProcessedBytes` spikes abnormally or drops completely.
- **Diagnosis**: The GWLBE Subnet's own Route Table was mistakenly configured with `0.0.0.0/0 -> vpce-...` (or shared the Public App Subnet's route table!).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --filters "Name=vpc-id,Values=<CONS_VPC_ID>" --query "RouteTables[*].{ID:RouteTableId,Subnets:Associations[*].SubnetId,Routes:Routes[*].{Dst:DestinationCidrBlock,Gw:GatewayId,Ep:VpcEndpointId}}" --output table --region us-east-1
  ```
- **Root Cause**: GWLBE subnet and Public App subnet shared a single route table (`0.0.0.0/0 -> vpce-xxx`), trapping inspected egress packets returning from GWLBE back into GWLBE.
- **Fix**: Create a **separate dedicated route table** (`gwlbe-subnet-rt`) for the GWLBE subnet with `0.0.0.0/0 -> igw-...` (for ingress pattern) or `0.0.0.0/0 -> nat-...` (for egress pattern), leaving `public-app-rt` pointing `0.0.0.0/0 -> vpce-...`.
- **Verification**: `curl -I http://<PUBLIC_APP_IP>` succeeds immediately; VPC Flow Logs show clean `ACCEPT` entries on IGW, GWLBE, and App ENIs.

### Case 4: Appliance Receives GENEVE Packets (`UDP 6081`) but Silently Drops Inner Traffic
- **Symptom**: `tcpdump` on the appliance shows incoming `UDP 6081` packets from GWLB, yet zero packets return back to GWLB (`ActiveFlowCount` climbs, client times out).
- **Diagnosis**: The OS/software inside the EC2 appliance does not decapsulate GENEVE (`0x0108` TLV cookie) and re-encapsulate with swapped outer src/dst IPs & UDP ports, OR OS `ip_forward` / `rp_filter` / local firewall (`iptables`/`nftables`) drops GENEVE packets.
- **Diagnostic Commands**:
  ```bash
  # On appliance EC2 via SSM:
  ss -ulnp | grep 6081
  sysctl net.ipv4.ip_forward net.ipv4.conf.all.rp_filter
  sudo iptables -L -v -n
  ```
- **Root Cause**: `gwlbtun` (AWS GWLB tunnel handler) or vendor GENEVE driver was stopped, or `rp_filter=1` dropped asymmetric interface packets, or outbound SG on appliance lacked `UDP 6081` to GWLB subnet CIDR.
- **Fix**: Start the GENEVE tunnel service (`systemctl restart gwlbtun`), set `net.ipv4.ip_forward=1` and `net.ipv4.conf.all.rp_filter=0` (or `2`), and allow outbound `UDP 6081` in the Appliance Security Group.
- **Verification**: `tcpdump -i any -nn udp port 6081` displays **both** inbound and outbound GENEVE packets with identical flow cookie, and client request succeeds.

### Case 5: Large Payloads / TLS Handshakes Hang (Path MTU / GENEVE Overhead)
- **Symptom**: Small ICMP pings and small HTTP GETs succeed, while large HTTPS responses or file transfers stall indefinitely.
- **Diagnosis**: GENEVE adds **~68 bytes** (outer IP + UDP + GENEVE + AWS TLV headers) to the inner packet; if GWLB/Appliance interface MTU is 1500 instead of AWS VPC's 9001/8500 jumbo MTU, or ICMP Type 3 Code 4 (`Fragmentation Needed`) is blocked by NACLs/SGs, PMTUD breaks.
- **Diagnostic Commands**:
  ```bash
  # Test with Don't Fragment bit set from client/test instance:
  ping -M do -s 1472 <TARGET_IP>
  ip link show eth0   # Check appliance MTU (AWS Nitro supports 9001)
  ```
- **Root Cause**: Appliance NIC or GENEVE virtual interface (`gwi-*`) set to non-jumbo MTU or restrictive NACL dropping ICMP fragmentation notices.
- **Fix**: Ensure appliance physical NIC uses AWS VPC jumbo MTU (`9001`), set virtual tunnel interface MTU appropriately (`8500` or `<= 8900`), and permit ICMP `Fragmentation Needed` in NACLs/SGs.
- **Verification**: `curl` of a >10 MB payload completes cleanly with zero packet retransmissions.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1` Typical Model)
1. **Gateway Load Balancer**: Charged **per hour** (or partial hour) that the GWLB exists + **LCU (Load Balancer Capacity Unit)** charges based on the highest of: New Flows/sec, Active Flows/min, or Processed Bytes (GB/hr).
2. **Gateway Load Balancer Endpoints (`vpce-...`)**: Charged **per endpoint per AZ per hour** + **per GB of data processed** through the GWLB Endpoint (AWS PrivateLink pricing).
3. **Compute & Cross-AZ Data Transfer**: Underlying virtual appliance EC2 instance hours, EBS volumes, and cross-AZ traffic if cross-zone LB is enabled.

### Cost Optimization & Competition `[CR]` Traps
- **Trap 1 — Idle GWLB + Multi-AZ Endpoints**: A GWLB + 2 GWLBEs incur hourly fixed fees 24/7 even with 0 traffic. In competition environments, deploy only in the required AZs and avoid duplicate GWLBs per spoke VPC (centralize in one Inspection VPC!).
- **Trap 2 — Unnecessary Cross-Zone LB**: Enabling cross-zone load balancing on GWLB adds inter-AZ data transfer charges AND risks stateful routing failures. Keep it **disabled** and place one GWLBE + one appliance in each active AZ.
- **Trap 3 — Paying Third-Party Appliance + GWLB Fees When Managed Firewall Fits**: If custom NGFW vendor features aren't required, compare cost vs. AWS Network Firewall.

### Safe Dependency-Ordered Cleanup
Deleting out of order fails (`ResourceInUse` errors because Endpoint Service references GWLB, and GWLB references Target Group). Execute strictly in this order:

```bash
# 1. Restore Consumer VPC routes (point back to IGW/NAT before deleting GWLBE to avoid outage)
aws ec2 replace-route --route-table-id <APP_SUBNET_RT_ID> --destination-cidr-block 0.0.0.0/0 --gateway-id <IGW_ID> --region us-east-1
aws ec2 delete-route --route-table-id <IGW_RT_ID> --destination-cidr-block 10.20.1.0/24 --region us-east-1

# 2. Delete Consumer GWLB Endpoint(s) (wait ~60s for ENI cleanup)
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids "$GWLBE_ID" --region us-east-1
sleep 30

# 3. Delete Endpoint Service Configuration
aws ec2 delete-vpc-endpoint-service-configurations --service-ids "$SVC_ID" --region us-east-1

# 4. Disable GWLB Deletion Protection & Delete GWLB
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$GWLB_ARN" --attributes Key=deletion_protection.enabled,Value=false --region us-east-1
aws elbv2 delete-load-balancer --load-balancer-arn "$GWLB_ARN" --region us-east-1
aws elbv2 wait load-balancers-deleted --load-balancer-arns "$GWLB_ARN" --region us-east-1

# 5. Delete Target Group (and optionally terminate appliance EC2s)
aws elbv2 delete-target-group --target-group-arn "$TG_ARN" --region us-east-1
```

---

## 13. Competition Quick Notes

- **Golden Fact**: GWLB = **Layer 3** + **GENEVE (UDP `6081`)** + **GWLB Endpoints (`GatewayLoadBalancer`)**. Health checks do **NOT** use GENEVE—always override health-check port to **TCP `80`/`443`**!
- **Under the Hood of Network Firewall**: Every AWS Network Firewall endpoint (`vpce-...`) is a managed GWLB Endpoint; all routing rules (separate firewall subnet RT, IGW edge association, TGW **Appliance Mode**) work identically.
- **Top 4 Exam/Competition Mistakes**:
  1. Putting `0.0.0.0/0 -> vpce-...` inside the GWLBE's own subnet route table (causes instant routing loop!).
  2. Forgetting **TGW Appliance Mode** (`ApplianceModeSupport=enable`) in multi-AZ centralized inspection VPCs (breaks stateful flows).
  3. Leaving Appliance SG allowing `UDP 6081` only and forgetting the **TCP health-check port** from the GWLB subnet CIDR.
  4. Registering multiple subnets to a single `GatewayLoadBalancer` endpoint (AWS requires **1 subnet per GWLBE** so route tables can point to a specific AZ endpoint).
- **Rapid Execution Sequence**: Target Group (`GENEVE:6081`, TCP `80` HC) -> GWLB (`--type gateway`) -> Listener -> Endpoint Service -> GWLBE (`GatewayLoadBalancer`) -> Accept Connection -> Insert 3 Route Tables (`IGW/TGW`, `Workload`, `GWLBE`).
- **Key CLI One-Liners**:
  ```bash
  aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --region us-east-1
  aws ec2 describe-vpc-endpoints --filters "Name=vpc-endpoint-type,Values=GatewayLoadBalancer" --region us-east-1
  ```
- **Competition Evaluation Checklist**:
  - [ ] Deployed in **`us-east-1`**
  - [ ] GWLB **Deletion Protection** enabled
  - [ ] Tags (`Name`, `env`, `owner`) applied to GWLB, Target Group, Endpoint Service, and GWLBE
  - [ ] Zero `0.0.0.0/0` SSH (`22`) on appliance instances (SSM used)
  - [ ] **VPC Flow Logs** active on Inspection & Consumer VPCs

---

## 14. Official References

- [Gateway Load Balancers Documentation (Official Guide)](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [Target Groups for Gateway Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/target-groups.html)
- [Gateway Load Balancer Endpoints & Routing](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/gateway-load-balancer-endpoints.html)
- [CloudWatch Metrics for Gateway Load Balancers (`AWS/GatewayELB`)](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/load-balancer-cloudwatch-metrics.html)
- [AWS CLI `elbv2` Command Reference](https://docs.aws.amazon.com/cli/latest/reference/elbv2/index.html)
- [AWS CLI `ec2` VPC Endpoint Service Commands](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-endpoint-service-configuration.html)
