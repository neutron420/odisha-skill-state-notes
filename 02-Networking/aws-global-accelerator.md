# AWS Global Accelerator

## 1. Introduction

**AWS Global Accelerator** is a global networking service that improves the **availability, latency, jitter, and security** of internet-facing applications by providing **two static Anycast IPv4 addresses** (or dual-stack two IPv4 + two IPv6 addresses) advertised simultaneously from **AWS Edge Locations** worldwide. Instead of traversing unpredictable public ISP hops all the way to a single AWS Region, user traffic enters the closest AWS Edge Location within milliseconds and rides the congestion-free, redundant **AWS global private backbone** to regional endpoints—such as **Application Load Balancers (ALBs)**, **Network Load Balancers (NLBs)**, **Amazon EC2 instances**, or **Elastic IP addresses**.

Global Accelerator eliminates **DNS caching delays** during regional failover or blue/green migrations. Because the client connects to the exact same two static Anycast IPs regardless of which Region handles the traffic, shifting traffic via **Traffic Dials** (`0%–100%`) or failing over away from an unhealthy Region takes seconds rather than waiting on client/ISP DNS TTL expiration.

### Real-World & Competition Use Cases
- **Instant Multi-Region Active-Active & Disaster Failover**: Routing global users to `us-east-1` (Primary) and `us-west-2` / `eu-west-1` (Secondary) behind a single static pair of IPs without DNS propagation lag.
- **Zero-Downtime Blue/Green Regional Cutover**: Using **Traffic Dials** to shift `90% -> 50% -> 0%` from an old stack/Region to a new Region (`State-Level` traffic shifting equivalent for L3/L4/L7 non-HTTP or multi-region workloads).
- **Non-HTTP TCP/UDP Global Acceleration**: Accelerating multiplayer gaming (UDP), IoT MQTT brokers, VoIP/SIP, financial FIX trading protocols, or SSH/SFTP bastions where [Amazon CloudFront](../12-Other-Important-Services/amazon-cloudfront.md) (HTTP/HTTPS CDN) cannot operate.
- **Firewall / Partner IP Allowlisting**: Giving enterprise B2B partners **two immutable static IP addresses** even when underlying regional ALBs scale horizontally and change dynamic IPs.

### Advantages & Disadvantages

| Dimension | Advantages | Disadvantages / Limitations |
| :--- | :--- | :--- |
| **Performance** | TCP termination at the nearest AWS Edge POP reduces TCP handshake RTT; avoids noisy public internet BGP routes | Does **not** cache static/dynamic HTTP objects at Edge Locations (use CloudFront for edge caching) |
| **Failover Speed** | Instantaneous (<30s) cross-region failover independent of DNS TTL caches | Control plane and CloudWatch metrics live strictly in **`us-west-2`** (Oregon), which surprises engineers working in `us-east-1` |
| **Protocol Support** | Works with **TCP and UDP** across custom port ranges (`1–65535`), plus HTTP/HTTPS | Does not terminate TLS/HTTPS or inspect HTTP headers/cookies (no native AWS WAF on the accelerator itself—attach WAF on downstream ALB) |
| **Security** | Built-in **AWS Shield Standard** DDoS protection at the edge + optional **Client IP Preservation** | Client IP Preservation **bypasses VPC NACLs, GWLB, and Network Firewall** on ingress—only Security Groups filter inbound traffic |

### When to Use vs. When NOT to Use
- **Use AWS Global Accelerator when**:
  - You need **static Anycast IPs** across multiple AWS Regions with sub-minute failover unaffected by DNS caching.
  - Your workload uses **non-HTTP protocols** (custom TCP, UDP, WebSockets, gaming, MQTT, VoIP) or requires fixed IP allowlisting by external clients.
  - You need **Blue/Green regional or AZ traffic shifting** via Traffic Dials and Endpoint Weights (`0–255`).
- **Do NOT use AWS Global Accelerator when**:
  - Your application is purely HTTP/HTTPS content delivery needing **edge caching**, **Lambda@Edge / CloudFront Functions**, or **edge AWS WAF** -> use **[Amazon CloudFront](../12-Other-Important-Services/amazon-cloudfront.md)**.
  - You only have a single Region and DNS-based failover/weighted routing meets your RTO -> **[Amazon Route 53](./amazon-route-53.md)** is far cheaper.
  - You need private internal connectivity from on-premises -> use **[AWS VPN](./aws-vpn.md)** or **[AWS Direct Connect](./aws-direct-connect.md)**.

---

## 2. Architecture

### Core Components & Traffic Mechanics
1. **Standard Accelerator & Static Anycast IPs**:
   - AWS provisions **two static IPv4 addresses** from independent network zones (fault-isolated edge IP pools) or accepts your **Bring Your Own IP (BYOIP)** `/24` prefix.
   - BGP Anycast advertises both IPs from every AWS Global Accelerator Edge Location globally; clients naturally route to the topologically closest Edge Location.
2. **Edge TCP Termination**:
   - For TCP listeners, the AWS Edge POP performs **TCP termination** near the user—splitting the connection into **Segment 1** (Client <-> Edge POP, low-RTT handshake) and **Segment 2** (Edge POP <-> Regional Endpoint over AWS private backbone). UDP flows traverse the backbone directly without connection termination.
3. **Listeners**:
   - Define the inbound port ranges (`1–65535`) and transport protocol (`TCP` or `UDP`), plus **Client Affinity**:
     - `NONE` (default): 5-tuple hashing distributes flows across healthy endpoints.
     - `SOURCE_IP`: Pins a client source IP to a specific endpoint (essential for stateful gaming, VoIP, or multi-port protocols).
4. **Endpoint Groups (Regional Containers)**:
   - Each Listener maps to one or more **Endpoint Groups**, each bound to a specific AWS Region (e.g., `us-east-1`, `eu-west-1`).
   - **Traffic Dial (`0.0` to `100.0`, default `100`)**: Caps the percentage of optimal traffic sent to that Region. If an Endpoint Group's dial is set to `20%`, only 20% of traffic that would naturally route to that Region enters it; the remaining 80% is redistributed across other healthy Endpoint Groups!
   - **Health Checks**: Continuous TCP, HTTP, or HTTPS probes from AWS Global Accelerator health checkers determine whether endpoints in the Region are healthy.
5. **Endpoints & Weights (`0–255`)**:
   - Inside each Endpoint Group, attach **ALBs**, **NLBs**, **EC2 instances**, or **Elastic IPs** with relative **Weights (`0–255`)** (default `128`; setting weight `0` drains traffic while keeping the endpoint registered).
   - **Client IP Preservation** (`true`/`false`): Supported for ALBs, NLBs, and EC2 instances (NOT Elastic IPs). Preserves the real client IP in TCP/UDP packet headers (for EC2/NLB) and `X-Forwarded-For` (for ALB).

### Architecture Diagram (Anycast Backbone + Traffic Dials + Regional Failover)

```mermaid
flowchart LR
    UserUS["US Client"] -->|"Anycast IP 1/2"| EdgeUS["AWS Edge POP (East Coast)"]
    UserEU["EU Client"] -->|"Anycast IP 1/2"| EdgeEU["AWS Edge POP (Europe)"]
    EdgeUS -->|"AWS Global Backbone (TCP Segment 2)"| Listener["Global Accelerator Listener (TCP 443)"]
    EdgeEU -->|"AWS Global Backbone (TCP Segment 2)"| Listener
    Listener -->|"Traffic Dial: 100% (Primary)"| EG1["Endpoint Group: us-east-1"]
    Listener -->|"Traffic Dial: 0% -> 100% on Failover"| EG2["Endpoint Group: us-west-2"]
    EG1 -->|"Weight 200 (Blue)"| ALB1["ALB Blue (us-east-1)"]
    EG1 -->|"Weight 55 (Green)"| ALB2["ALB Green (us-east-1)"]
    EG2 -->|"Weight 128"| ALB3["ALB DR (us-west-2)"]
```

---

## 3. Prerequisites

1. **Control-Plane Region Rule (CRITICAL)**:
   - Even when your ALBs/NLBs/EC2s reside in **`us-east-1`** (`N. Virginia`), the **AWS Global Accelerator control plane, API endpoint, and CloudWatch Metrics exist exclusively in `us-west-2` (`Oregon`)**!
   - Every `aws globalaccelerator ...` CLI call and CloudWatch metric query **must** pass `--region us-west-2` (while your ELB/VPC commands for endpoints in `us-east-1` pass `--region us-east-1`).
2. **Account / Role Context**:
   - In IndiaSkills / AWS Academy (`LabRole`) or WSC2024 (`HengHaTeamRole`), verify IAM permissions include `globalaccelerator:*` and `iam:CreateServiceLinkedRole` (AWS creates `AWSServiceRoleForGlobalAccelerator` on first accelerator provisioning).
   - Required IAM permissions:
     - `globalaccelerator:CreateAccelerator`, `UpdateAccelerator`, `CreateListener`, `CreateEndpointGroup`, `UpdateEndpointGroup`, `DescribeAccelerator`, `TagResource`
     - `elasticloadbalancing:DescribeLoadBalancers` (for ALB/NLB endpoint attachment)
     - `ec2:DescribeInstances`, `ec2:DescribeAddresses`, `ec2:DescribeSecurityGroups`
3. **Dependent Regional Resources (in `us-east-1` / secondary Regions)**:
   - One or more healthy **ALBs**, **NLBs**, **EC2 instances**, or **Elastic IPs** in target Regions (e.g., `ALB_BLUE_ARN` and `ALB_GREEN_ARN` in `us-east-1`).
   - **Security Group Requirement on Endpoints**:
     - If **Client IP Preservation** is enabled on an ALB or EC2 endpoint, the endpoint's Security Group **must allow inbound traffic from the actual client IPs** (e.g., `0.0.0.0/0` on TCP `443`)—allowing only an internal VPC CIDR blocks external traffic!
     - Also allow Global Accelerator **health-check IP ranges** (or `0.0.0.0/0` on health-check port) if using strict IP allowlists, unless attaching an ALB/NLB whose internal health check evaluates backend targets.
4. **Optional Custom Domain & TLS**:
   - Route 53 **Alias** record (or CNAME to the accelerator's `*.awsglobalaccelerator.com` DNS name) + **ACM Certificate** attached directly to the downstream **ALB** or TLS-terminating **NLB** matching your custom domain!

---

## 4. AWS Console: Complete Implementation

> Note: When you open **Global Accelerator** in the AWS Console, the top-right region selector automatically displays **Global** (targeting `us-west-2` behind the scenes).

### Phase A — Create the Standard Accelerator
1. Open the AWS Console -> search **`Global Accelerator`** in the top search bar -> open **AWS Global Accelerator**.
2. Click **Create accelerator**.
3. Configure **Accelerator details**:
   - **Accelerator name**: `prod-global-app-ga` (alphanumeric, hyphens, periods).
   - **Accelerator type**: Select **`Standard`** (routes via health checks, traffic dials, and endpoint weights across ALB/NLB/EC2/EIP; choose `Custom routing` only for deterministic port-to-EC2-IP mapping).
   - **IP address type**: Select **`IPv4`** (gives 2 static IPv4 Anycast IPs) or **`Dual-stack`** (gives 2 IPv4 + 2 IPv6 Anycast IPs).
   - **IP address pool**: Leave **`Amazon's pool of IP addresses`** (unless bringing a verified BYOIP `/24` prefix).
   - **Tags**: Add `Name=prod-global-app-ga`, `env=prod`, `owner=team`.
4. Click **Next**.

### Phase B — Add Listener
1. On **Add listeners**:
   - **Ports**: Enter **`443`** (add additional ranges like `80` in another row or comma-separated if supporting HTTP->HTTPS redirect on ALB).
   - **Protocol**: Select **`TCP`** (use `UDP` for DNS/gaming/VoIP).
   - **Client affinity**: Select **`None`** for stateless HTTP/HTTPS workloads behind ALB; select **`Source IP`** if stateful UDP/TCP sessions require sticky routing to one backend target.
2. Click **Next**.

### Phase C — Add Endpoint Groups (Primary `us-east-1` & Failover `us-west-2`)
1. On **Add endpoint groups**:
   - **Endpoint group 1 (Primary)**:
     - **Region**: Select **`us-east-1` (`US East (N. Virginia)`)**.
     - **Traffic dial**: Set to **`100`** (accepts 100% of optimal traffic).
     - Expand **Configure health checks**:
       - **Health check port**: Leave default (uses listener port `443`) or override to `80` if ALB listens on HTTP health check.
       - **Health check protocol**: Select **`HTTPS`** (or **`TCP`** for quick L4 reachability).
       - **Health check path**: `/health` (for HTTP/HTTPS probes).
       - **Health check interval**: **`10` seconds** (fastest failover) or `30` seconds.
       - **Threshold count**: **`3`** consecutive checks.
   - Click **Add endpoint group** for **Endpoint group 2 (Secondary / DR)**:
     - **Region**: Select **`us-west-2` (`US West (Oregon)`)**.
     - **Traffic dial**: Set to **`0`** for **Active-Passive** standby (or **`100`** for **Active-Active** closest-region routing). Note: Even at `0`, Global Accelerator continues health-checking endpoints in `us-west-2`—ready for instant manual or automated cutover!
2. Click **Next**.

### Phase D — Add Endpoints (Blue/Green ALBs)
1. Under **Endpoint group `us-east-1`**:
   - Click **Add endpoint**:
     - **Endpoint type**: **`Application Load Balancer`**.
     - **Endpoint**: Select your Blue ALB (`prod-alb-blue`).
     - **Weight**: **`200`** (receives `200 / 255` = ~78% of `us-east-1` traffic, or `255` vs `0` for `100%` Blue).
     - **Preserve client IP address**: Check **`Preserve client IP addresses`** (recommended so ALB/WAF/logs see the real visitor IP).
   - *(Optional Blue/Green Canary)* Click **Add endpoint**:
     - Select **`prod-alb-green`**, Weight **`55`** (~22% canary), Preserve client IP **Checked**.
2. Under **Endpoint group `us-west-2`**:
   - Click **Add endpoint**: Select DR ALB (`dr-alb-west`), Weight **`128`**, Preserve client IP **Checked**.
3. Click **Create accelerator**.
4. Wait ~2–3 minutes until **Status** changes from `In progress` to **`Deployed`**. Record the two **Static IP addresses** (e.g., `75.2.x.x`, `99.83.x.x`) and DNS name (`a1b2c3d4e5f6.awsglobalaccelerator.com`).

---

## 5. AWS CLI: Complete Implementation

### 5.1 Environment & Dual-Region Context
```bash
# CRITICAL: Global Accelerator API commands MUST use --region us-west-2
export GA_REGION="us-west-2"
export APP_REGION_PRIMARY="us-east-1"

aws sts get-caller-identity --region "$APP_REGION_PRIMARY"
```

Capture existing ALB ARNs in `us-east-1` and `us-west-2`:
```bash
ALB_BLUE_ARN=$(aws elbv2 describe-load-balancers --names prod-alb-blue --region us-east-1 --query "LoadBalancers[0].LoadBalancerArn" --output text)
ALB_GREEN_ARN=$(aws elbv2 describe-load-balancers --names prod-alb-green --region us-east-1 --query "LoadBalancers[0].LoadBalancerArn" --output text)
```

### 5.2 Create the Standard Accelerator
```bash
GA_ARN=$(aws globalaccelerator create-accelerator \
  --name prod-global-app-ga \
  --ip-address-type IPV4 \
  --enabled \
  --tags Key=Name,Value=prod-global-app-ga Key=env,Value=prod Key=owner,Value=team \
  --region "$GA_REGION" \
  --query "Accelerator.AcceleratorArn" \
  --output text)
echo "GA_ARN=$GA_ARN"
```
- **What it does**: Creates an enabled Global Accelerator and allocates two static Anycast IPv4 addresses.
- **Key parameters**:
  - `--ip-address-type IPV4` (or `DUAL_STACK`).
  - `--enabled` (or `--no-enabled` to provision without accepting traffic yet).
  - `--region us-west-2`: Mandatory control-plane region!
- **Expected output**: `arn:aws:globalaccelerator::<ACCOUNT_ID>:accelerator/<ACCELERATOR_UUID>`. Capture in `$GA_ARN`.

Retrieve the assigned Static Anycast IPs and DNS Name:
```bash
aws globalaccelerator describe-accelerator \
  --accelerator-arn "$GA_ARN" \
  --region "$GA_REGION" \
  --query "Accelerator.{Status:Status,DnsName:DnsName,Ips:IpSets[*].IpAddresses}"
```
- **Expected output snippet**:
```json
{
  "Status": "DEPLOYED",
  "DnsName": "a1b2c3d4e5f67890.awsglobalaccelerator.com",
  "Ips": [["75.2.xxx.xxx", "99.83.xxx.xxx"]]
}
```

### 5.3 Create Listener (TCP 443 & TCP 80)
```bash
LISTENER_ARN=$(aws globalaccelerator create-listener \
  --accelerator-arn "$GA_ARN" \
  --port-ranges FromPort=443,ToPort=443 FromPort=80,ToPort=80 \
  --protocol TCP \
  --client-affinity NONE \
  --region "$GA_REGION" \
  --query "Listener.ListenerArn" \
  --output text)
echo "LISTENER_ARN=$LISTENER_ARN"
```
- **What it does**: Creates a TCP listener on ports `443` and `80` with `NONE` client affinity.
- **Key parameters**: `--port-ranges` accepts up to 10 disjoint ranges per listener; `--client-affinity SOURCE_IP` pins client IP to one endpoint.
- **Capture**: `$LISTENER_ARN`.

### 5.4 Create Endpoint Group with Blue/Green Weights & Traffic Dial
```bash
EG_EAST_ARN=$(aws globalaccelerator create-endpoint-group \
  --listener-arn "$LISTENER_ARN" \
  --endpoint-group-region us-east-1 \
  --traffic-dial-percentage 100.0 \
  --health-check-port 443 \
  --health-check-protocol HTTPS \
  --health-check-path "/health" \
  --health-check-interval-seconds 10 \
  --threshold-count 3 \
  --endpoint-configurations \
    EndpointId="$ALB_BLUE_ARN",Weight=230,ClientIPPreservationEnabled=true \
    EndpointId="$ALB_GREEN_ARN",Weight=25,ClientIPPreservationEnabled=true \
  --region "$GA_REGION" \
  --query "EndpointGroup.EndpointGroupArn" \
  --output text)
echo "EG_EAST_ARN=$EG_EAST_ARN"
```
- **What it does**: Registers `us-east-1` with a `100%` Traffic Dial and splits regional traffic ~90% Blue (`230`) / ~10% Green (`25`) with real client IP preservation enabled.
- **Key parameters**:
  - `--endpoint-group-region us-east-1`: Target Region where the ALBs live (while `--region us-west-2` calls the GA API).
  - `--traffic-dial-percentage`: `0.0` to `100.0` controlling regional ingress percentage.
  - `Weight=0..255`: Relative traffic share among endpoints inside this Region.
  - `ClientIPPreservationEnabled=true`: Passes real client IP to ALB/NLB/EC2.
- **Capture**: `$EG_EAST_ARN`.

Create a standby Endpoint Group in `us-west-2` (initially at `0%` Traffic Dial for controlled failover):
```bash
EG_WEST_ARN=$(aws globalaccelerator create-endpoint-group \
  --listener-arn "$LISTENER_ARN" \
  --endpoint-group-region us-west-2 \
  --traffic-dial-percentage 0.0 \
  --health-check-port 443 \
  --health-check-protocol HTTPS \
  --health-check-path "/health" \
  --health-check-interval-seconds 10 \
  --threshold-count 3 \
  --endpoint-configurations EndpointId=<ALB_WEST_ARN>,Weight=128,ClientIPPreservationEnabled=true \
  --region "$GA_REGION" \
  --query "EndpointGroup.EndpointGroupArn" \
  --output text)
echo "EG_WEST_ARN=$EG_WEST_ARN"
```

### 5.5 Modification, Blue/Green Traffic Shift, Disable & Verify
```bash
# 1. Blue/Green shift: promote Green to 100% (255) and drain Blue (0) inside us-east-1
aws globalaccelerator update-endpoint-group \
  --endpoint-group-arn "$EG_EAST_ARN" \
  --endpoint-configurations \
    EndpointId="$ALB_BLUE_ARN",Weight=0,ClientIPPreservationEnabled=true \
    EndpointId="$ALB_GREEN_ARN",Weight=255,ClientIPPreservationEnabled=true \
  --region "$GA_REGION"

# 2. Regional Failover Drill: dial us-east-1 down to 0% and us-west-2 up to 100%
aws globalaccelerator update-endpoint-group \
  --endpoint-group-arn "$EG_EAST_ARN" --traffic-dial-percentage 0.0 --region "$GA_REGION"
aws globalaccelerator update-endpoint-group \
  --endpoint-group-arn "$EG_WEST_ARN" --traffic-dial-percentage 100.0 --region "$GA_REGION"

# 3. Verify health state of every endpoint
aws globalaccelerator describe-endpoint-group \
  --endpoint-group-arn "$EG_EAST_ARN" \
  --region "$GA_REGION" \
  --query "EndpointGroup.EndpointDescriptions[*].{Id:EndpointId,Weight:Weight,Health:HealthState,Reason:HealthReason}"
```
*(Full cleanup steps are in Section 12.)*

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: AWS Global Accelerator is a **continuously AWS-managed global Anycast edge network service**. It has an explicit **Enabled / Disabled** operational toggle (`--enabled` / `--no-enabled`), rather than EC2-style start/stop compute states. **Crucial Billing Fact**: Even if you set `Enabled=false`, the Global Accelerator remains allocated (holding its two static Anycast IPv4 addresses) and **continues incurring its hourly charge** until deleted!

```text
Accelerator Lifecycle:
  [Create (--enabled)] --> IN_PROGRESS (propagating Anycast IPs globally, ~2-3 min) --> DEPLOYED (Enabled=true)
                               |-- update-accelerator --no-enabled --> DEPLOYED (Enabled=false: drops all client traffic!)
                               |-- update-accelerator --enabled    --> DEPLOYED (Enabled=true: resumes routing immediately)
  [Delete] <-- requires Enabled=false first, then delete Endpoint Groups -> Listeners -> Accelerator!
```

### Lifecycle Operations Summary
- **Create & Deploy**: Provisioning takes 2–3 minutes while BGP Anycast routes propagate across AWS Edge Locations worldwide (`Status: IN_PROGRESS` -> `DEPLOYED`).
- **Enable / Disable (`update-accelerator`)**: Disabling an accelerator immediately stops forwarding traffic through Edge Locations while **preserving the exact two Static Anycast IPs** so you can re-enable later without changing partner allowlists or DNS.
- **Traffic Dial & Weight Draining**: Instead of disabling the whole accelerator, set an Endpoint's `Weight=0` or an Endpoint Group's `--traffic-dial-percentage 0` to gracefully shift traffic away from a Region or deployment without disrupting other active endpoints.
- **Delete**: An accelerator **cannot be deleted while `Enabled=true`**, nor while Listeners or Endpoint Groups still exist. You must disable it (`--no-enabled`), wait for `DEPLOYED`, delete Endpoint Groups, delete Listeners, and finally delete the Accelerator.

---

## 7. Service-to-Service Integration

### Integration 1: Global Accelerator + Application Load Balancer (ALB) + AWS WAF
- **Source / Destination**: Global Users -> Global Accelerator Static Anycast IPs -> Regional **[Application Load Balancer](./application-load-balancer.md)** -> EC2 / ECS Fargate targets.
- **Purpose**: Combines Anycast global backbone acceleration and instant multi-region failover with L7 host/path routing, ACM TLS termination, and **[AWS WAF](../06-IAM-and-Security/aws-waf.md)** filtering at the regional ALB.
- **Prerequisites**: ALB deployed in public subnets (or internal ALB? Wait: Global Accelerator supports both **internet-facing** AND **internal** ALBs when `ClientIPPreservation` is used, though internet-facing is standard for public apps and internal ALBs preserve VPC isolation!).
- **Network Connectivity & Security**: Enable `ClientIPPreservationEnabled=true` so the ALB receives the real client IP in `X-Forwarded-For` and evaluates WAF IP-rate-limiting / geo-blocking accurately. **Important**: ALB Security Group must permit inbound TCP `443` from `0.0.0.0/0` (or expected client CIDRs), because preserved client IPs appear as the source IP!
- **Testing & Troubleshooting**: Query `https://<GA_DNS_OR_DOMAIN>` and inspect `X-Forwarded-For` header echoed by backend or ALB Access Logs (`client_ip` field). If ALB returns `403`, check attached AWS WAF WebACL rules.

### Integration 2: Global Accelerator + Network Load Balancer (NLB) / EC2 Direct (Non-HTTP Gaming/IoT)
- **Source / Destination**: Global IoT/Gaming Clients -> Global Accelerator (UDP/TCP custom ports) -> Regional **[Network Load Balancer](./network-load-balancer.md)** or EC2 instance.
- **Purpose**: Delivers ultra-low jitter (<15ms edge ingress) for UDP/TCP non-HTTP streams with optional `SOURCE_IP` client affinity.
- **Network Connectivity & Security**: Enable `ClientIPPreservationEnabled=true` on NLB/EC2 so backend game servers read real client IPs at Layer 3/4.
- **Testing & Troubleshooting**: Test with `nc -uz <GA_ANYCAST_IP> <UDP_PORT>` or `iperf3` across regions; ensure EC2/NLB SG allows UDP/TCP ports from client CIDRs AND Global Accelerator health-check probes (`TCP`/`HTTP` on health-check port).

### Integration 3: Global Accelerator + Amazon Route 53 (DNS Alias + Failover Hygiene)
- **Source / Destination**: Client DNS Lookup -> **[Amazon Route 53](./amazon-route-53.md)** Alias Record (`A`/`AAAA`) -> Global Accelerator (`*.awsglobalaccelerator.com`).
- **Purpose**: Maps clean custom domains (`api.example.com` and apex `example.com`) to Global Accelerator's two static Anycast IPs at **zero Route 53 Alias query cost** (and enables dual-stack `A` + `AAAA` records).
- **CLI Integration Command**:
  ```bash
  # Route 53 Hosted Zone ID for Global Accelerator Alias is fixed globally: Z2BJ6XQ5FK7U4H
  aws route53 change-resource-record-sets \
    --hosted-zone-id <HOSTED_ZONE_ID> \
    --change-batch '{
      "Changes":[{
        "Action":"UPSERT",
        "ResourceRecordSet":{
          "Name":"app.example.com",
          "Type":"A",
          "AliasTarget":{
            "HostedZoneId":"Z2BJ6XQ5FK7U4H",
            "DNSName":"a1b2c3d4e5f67890.awsglobalaccelerator.com",
            "EvaluateTargetHealth":true
          }
        }
      }]
    }' --region us-east-1
  ```
- **Testing & Troubleshooting**: Run `dig +short app.example.com` -> returns the exact 2 Global Accelerator Static Anycast IPv4 addresses.

### Integration Architecture Diagram

```mermaid
flowchart LR
    Client["Global Clients (TCP/UDP)"] -->|"1. DNS Alias (Z2BJ6XQ5FK7U4H)"| R53["Amazon Route 53"]
    Client -->|"2. Anycast IPs (AWS Shield Standard)"| GA["AWS Global Accelerator Edge POP"]
    GA -->|"3a. Preserved Client IP + TLS"| ALB["Regional ALB + AWS WAF (us-east-1)"]
    GA -->|"3b. Preserved Client IP (UDP/TCP)"| NLB["Regional NLB (us-east-1 / us-west-2)"]
    ALB -->|"4a. X-Forwarded-For + HTTP/S"| App["ECS / EC2 Web Tier"]
    NLB -->|"4b. Direct L4 Socket"| Game["Game / MQTT / IoT Servers"]
```

---

## 8. Security and Encryption

### Encryption in Transit & At Rest
- **End-to-End TLS Transparency**: Global Accelerator operates as a transparent L3/L4 accelerator (with Edge TCP termination that forwards TLS ClientHello/ServerHello bytes intact without holding TLS private keys). **Always enforce HTTPS/TLS 1.2+ on your downstream ALB/NLB** with an AWS Certificate Manager (ACM) certificate—do not send plaintext HTTP across the internet.
- **AWS Backbone Physical/Fabric Encryption**: Traffic between AWS Edge Locations and regional endpoints traverses AWS's private global backbone network with physical/link-layer encryption across AWS-controlled links.
- **Flow Logs Encryption at Rest**: When enabling Global Accelerator Flow Logs to S3, enforce **SSE-S3 or SSE-KMS** default bucket encryption + **S3 Block Public Access**, and attach a bucket policy scoped to `delivery.logs.amazonaws.com` with `aws:SourceAccount` and `aws:SourceArn`.

### DDoS Protection, Access Control & Inspection Caveat
- **Built-in AWS Shield Standard**: Automatically active at all Global Accelerator Edge Locations against L3/L4 volumetric SYN floods, UDP reflection, and amplification attacks. Upgrade to **AWS Shield Advanced** for DDoS Response Team (DRT) support and cost protection.
- **CRITICAL Inspection Bypass Caveat**: When **`ClientIPPreservationEnabled=true`** is configured on ALB/NLB/EC2 endpoints, Global Accelerator injects traffic directly to the endpoint ENI via AWS fabric mapping—**bypassing VPC Network ACLs, AWS Network Firewall, and GWLB inspection routes**! Always lock down the **Security Group** on the ALB/NLB/EC2 endpoint itself (and attach **AWS WAF** directly to the ALB!).
- **Internal ALB Pattern (Maximum Security)**: You can place an **internal** ALB inside private subnets (no public IPs on the ALB!) and expose it exclusively via Global Accelerator (`ClientIPPreservationEnabled=true`) so traffic can *only* enter through Global Accelerator's Edge Shield perimeter and never hit the ALB directly via public IPs.

### Console & CLI Security / Flow Logs Setup
```bash
# Enable Global Accelerator Flow Logs (must run with --region us-west-2; bucket must be in us-east-1 or us-west-2 per delivery support)
aws globalaccelerator update-accelerator-attributes \
  --accelerator-arn "$GA_ARN" \
  --flow-logs-enabled \
  --flow-logs-s3-bucket <GA_FLOW_LOGS_BUCKET> \
  --flow-logs-s3-prefix "ga-flow-logs/" \
  --region us-west-2
```
*(Note: The target S3 bucket for Global Accelerator Flow Logs must reside in **`us-west-2`** to match the Global Accelerator control plane!)*

### Security Checklist
- **[Mandatory]** Terminate **HTTPS (TLS 1.2/1.3)** using **ACM certificates** on downstream ALBs/NLBs—never rely on unencrypted port `80` in production.
- **[Mandatory]** Restrict downstream ALB/NLB/EC2 **Security Groups** to only the required listener ports (`443`/`80`) and account for preserved real client IPs (never rely on NACLs alone when Client IP Preservation is active).
- **[Mandatory]** Enable **S3 Default Encryption + Block Public Access** on any Flow Logs destination bucket (`us-west-2`) and scope bucket policy with `aws:SourceAccount` / `aws:SourceArn`.
- **[Recommended]** Attach **AWS WAF** to downstream ALBs for Layer 7 SQLi/XSS/rate-limiting protection (using `X-Forwarded-For` / real client IP preserved by Global Accelerator).
- **[Recommended]** Use **internal ALBs** behind Global Accelerator when you want zero direct public ALB exposure bypassing Edge Shield.
- **[Optional]** Use **BYOIP** if enterprise security policies require customer-owned IP blocks rather than AWS-assigned Anycast IPs.
- **[Competition-Specific]** Tag the Accelerator (`Name`, `env`, `owner`), set `--region us-west-2` explicitly in scripts, and configure `https` health checks on `/health`.

---

## 9. Monitoring

### Amazon CloudWatch Metrics (`AWS/GlobalAccelerator`)
> **CRITICAL**: All Global Accelerator CloudWatch metrics are published strictly to **`us-west-2` (US West - Oregon)** regardless of which Regions your Endpoint Groups run in!

| Metric Name | Unit | Key Dimensions | Diagnostic Meaning |
| :--- | :--- | :--- | :--- |
| **`NewFlowCount`** | Count | `Accelerator`, `Listener`, `EndpointGroup`, `DestinationEdge`, `SourceRegion`, `TransportProtocol` | Total new TCP/UDP connections established per period |
| **`ProcessedBytesIn`** | Bytes | Same as above + `AcceleratorIPAddress` | Total incoming bytes from clients (includes TCP/IP headers) |
| **`ProcessedBytesOut`** | Bytes | Same as above | Total outgoing bytes returned to clients |
| **`HealthyEndpointCount`** *(check console / DescribeEndpointGroup)* | — | — | Note: Global Accelerator exposes endpoint health state directly via `DescribeEndpointGroup` API & Flow Logs; monitor downstream ALB **`HealthyHostCount`** / **`HTTPCode_ELB_5XX_Count`** in `us-east-1` (`AWS/ApplicationELB`) alongside GA `NewFlowCount`! |

### Querying Metrics & Setting CloudWatch Alarms (`us-west-2`)
```bash
# Query ProcessedBytesIn in us-west-2
aws cloudwatch get-metric-statistics \
  --namespace "AWS/GlobalAccelerator" \
  --metric-name "ProcessedBytesIn" \
  --dimensions Name=Accelerator,Value="$(basename "$GA_ARN")" \
  --start-time "$(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 \
  --statistics Sum \
  --region us-west-2

# Create Traffic Drop Alarm + SNS in us-west-2
SNS_WEST_ARN=$(aws sns create-topic --name ga-alerts-west --region us-west-2 --query "TopicArn" --output text)

aws cloudwatch put-metric-alarm \
  --alarm-name "GA-Traffic-Drop-Zero" \
  --namespace "AWS/GlobalAccelerator" \
  --metric-name "NewFlowCount" \
  --dimensions Name=Accelerator,Value="$(basename "$GA_ARN")" \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions "$SNS_WEST_ARN" \
  --region us-west-2
```

### Flow Logs & CloudTrail Auditing
- **Global Accelerator Flow Logs**: Capture source IP, destination IP (Accelerator IP), endpoint IP, ports, protocol, bytes, packets, and action (`ACCEPT` / `REJECT`—useful to spot dropped packets when no healthy endpoints exist!). Delivered to S3 in `us-west-2`.
- **AWS CloudTrail (`us-west-2`)**: Audits `CreateAccelerator`, `UpdateAccelerator`, `UpdateEndpointGroup` (tracks Traffic Dial & Weight shifts), `DeleteAccelerator`, and `ProvisionByoipCidr`.

---

## 10. Verification

### 10.1 Console Verification
1. Open **Global Accelerator Console**: Confirm **Status** = `Deployed`, **Enabled** = `Yes`, and note the 2 Static Anycast IPs + DNS name.
2. Open **Listeners -> Endpoint groups**: Every endpoint inside active Endpoint Groups shows **Health status: `Healthy`**.
3. Open **Monitoring** tab: Graphs show `NewFlowCount`, `ProcessedBytesIn`, and `ProcessedBytesOut` (sourced from `us-west-2`).

### 10.2 CLI Verification Commands
```bash
# 1. Verify Accelerator status and Anycast IPs
aws globalaccelerator describe-accelerator \
  --accelerator-arn "$GA_ARN" \
  --region us-west-2 \
  --query "Accelerator.{Name:Name,Status:Status,Enabled:Enabled,Dns:DnsName,IPs:IpSets[0].IpAddresses}"

# 2. Verify Endpoint Group Traffic Dial and Endpoint Health States
aws globalaccelerator describe-endpoint-group \
  --endpoint-group-arn "$EG_EAST_ARN" \
  --region us-west-2 \
  --query "EndpointGroup.{Region:EndpointGroupRegion,Dial:TrafficDialPercentage,Endpoints:EndpointDescriptions[*].{Id:EndpointId,Weight:Weight,Health:HealthState,Reason:HealthReason}}"
```
- **Expected Output**: `Status: "DEPLOYED"`, `Enabled: true`, `Health: "HEALTHY"` for all active endpoints.
- **Failure Indicators**: `Health: "UNHEALTHY"` (`HealthReason` explains timeout/HTTP status mismatch), `TrafficDialPercentage: 0.0` unintentionally left at zero, or `Enabled: false`.

### 10.3 Functional End-to-End Connectivity & Blue/Green Test
```bash
# Test directly against both Anycast IPs and the DNS name
GA_IP1=$(aws globalaccelerator describe-accelerator --accelerator-arn "$GA_ARN" --region us-west-2 --query "Accelerator.IpSets[0].IpAddresses[0]" --output text)
GA_DNS=$(aws globalaccelerator describe-accelerator --accelerator-arn "$GA_ARN" --region us-west-2 --query "Accelerator.DnsName" --output text)

# Verify TLS SNI & HTTP response via static IP
curl -vk --resolve app.example.com:443:"$GA_IP1" https://app.example.com/health

# Run 20 requests to verify Blue/Green weight distribution (e.g., 90/10 split)
for i in $(seq 1 20); do curl -sk "https://$GA_DNS/version"; echo ""; done | sort | uniq -c
```

---

## 11. Troubleshooting

### Case 1: CLI Commands Fail with `InvalidAction` or Empty Output in `us-east-1`
- **Symptom**: Running `aws globalaccelerator list-accelerators` returns `Could not connect to the endpoint URL` or endpoint errors when default CLI region is `us-east-1`.
- **Diagnosis**: Global Accelerator has no regional control-plane API endpoint in `us-east-1`.
- **Diagnostic Commands**:
  ```bash
  aws configure get region
  aws globalaccelerator list-accelerators --region us-west-2
  ```
- **Root Cause**: Missing `--region us-west-2` flag on Global Accelerator or CloudWatch `AWS/GlobalAccelerator` CLI queries.
- **Fix**: Always specify `--region us-west-2` for `aws globalaccelerator ...` and `aws cloudwatch ... --namespace AWS/GlobalAccelerator`.
- **Verification**: `list-accelerators --region us-west-2` immediately returns your accelerator JSON.

### Case 2: All Endpoints Show `UNHEALTHY` (`503` / Connection Reset on Anycast IPs)
- **Symptom**: Clients connecting to Global Accelerator Anycast IPs time out or receive resets; `describe-endpoint-group` shows `HealthState: UNHEALTHY`.
- **Diagnosis**: Global Accelerator health probes cannot reach the endpoint's configured health-check port/path, or the ALB/EC2 Security Group blocks health-check probes.
- **Diagnostic Commands**:
  ```bash
  aws globalaccelerator describe-endpoint-group --endpoint-group-arn "$EG_EAST_ARN" --region us-west-2
  aws elbv2 describe-target-health --target-group-arn <ALB_TG_ARN> --region us-east-1
  ```
- **Root Cause**: Common causes: (a) Health check configured as `HTTPS /health` while endpoint only responds `200` on `/` or redirects `301` (`HTTPS` health check expects `200`, NOT `301`/`302`!); (b) Endpoint Security Group blocks traffic on health-check port; (c) All backend targets behind the ALB itself are unhealthy.
- **Fix**: Align health-check path/protocol (`--health-check-path /` or `/health` returning `200 OK`), or temporarily switch `--health-check-protocol TCP` to isolate L4 vs L7 failures; ensure Endpoint SG allows inbound traffic on the listener/health-check port.
- **Verification**: Within `30` seconds (`3 x 10s` interval), `HealthState` transitions to `HEALTHY` and `curl` succeeds.

### Case 3: Client Sees Timeout Even Though Backend Target & Health Check Pass (`ClientIPPreservation` + SG Trap)
- **Symptom**: Endpoint shows `HEALTHY` in Global Accelerator, yet client connections from a specific office/partner network time out.
- **Diagnosis**: With `ClientIPPreservationEnabled=true`, the endpoint's Security Group evaluates the **real client source IP**, whereas an outdated SG only allowed VPC CIDR or Global Accelerator Edge IPs (or an upstream NACL rule blocked something? Wait: Client IP Preservation bypasses NACLs, so it is almost always Security Group or OS firewall!).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-security-groups --group-ids <ALB_OR_EC2_SG_ID> --region us-east-1
  ```
- **Root Cause**: Endpoint Security Group restricted inbound TCP `443` to an internal CIDR or old ALB/NAT IP rather than `0.0.0.0/0` (or the actual client public IP).
- **Fix**: Update the endpoint Security Group to allow TCP `443` from the real client CIDR(s) / `0.0.0.0/0` (for public apps).
- **Verification**: `curl -I https://<GA_IP1>` connects and returns `200 OK`; application logs show the visitor's real public IP.

### Case 4: Traffic Still Hits Old Region After Changing Traffic Dial or Disabling Endpoint
- **Symptom**: After dialing `us-east-1` down to `0%`, monitoring shows existing long-lived connections or new connections briefly hitting `us-east-1`.
- **Diagnosis**: Either existing established TCP flows are finishing, OR the `us-west-2` endpoint group is `UNHEALTHY` (when ALL endpoint groups are unhealthy or dialed to zero, Global Accelerator fails open across registered endpoints depending on health state, or no endpoints remain).
- **Diagnostic Commands**:
  ```bash
  aws globalaccelerator describe-endpoint-group --endpoint-group-arn "$EG_EAST_ARN" --region us-west-2
  aws globalaccelerator describe-endpoint-group --endpoint-group-arn "$EG_WEST_ARN" --region us-west-2
  ```
- **Root Cause**: Target Region's endpoints were unhealthy or listener affinity/long-lived HTTP keep-alive connections remained open on Segment 1/2.
- **Fix**: Verify target Endpoint Group (`us-west-2`) reports `HEALTHY` BEFORE dialing `us-east-1` to `0.0`.
- **Verification**: New `curl` requests return headers/content from `us-west-2` immediately.

---

## 12. Cost and Cleanup

### Pricing Dimensions
1. **Hourly Accelerator Fee**: Fixed charge **per hour** (or partial hour) for every Standard or Custom Routing Accelerator provisioned (even when disabled or idle!).
2. **Data Transfer-Premium (DT-Premium) Fee**: Per-GB variable surcharge **on top of standard AWS regional Data Transfer Out (DTO)** rates, calculated based on the direction (client-to-edge vs edge-to-endpoint), user Edge geography, and target AWS Region.

### Cost Optimization & Competition `[CR]` Traps
- **Trap 1 — Idle Accelerators Left Running**: Disabling (`--no-enabled`) does **NOT** stop the hourly charge! Delete unused accelerators immediately after testing.
- **Trap 2 — Using Global Accelerator Instead of CloudFront/Route 53 for Simple Single-Region HTTP**: For standard HTTP/HTTPS web apps in `us-east-1`, CloudFront (free-tier eligible / lower DTO) or Route 53 Alias to ALB (`$0` GA hourly fee) yields a much better Cost Ratio `[CR]`.

### Safe Dependency-Ordered Cleanup
Global Accelerator enforces strict parent-child deletion order: **Disable Accelerator -> Delete Endpoint Groups -> Delete Listeners -> Delete Accelerator**.

```bash
# 1. Disable the Accelerator first (cannot delete while enabled!)
aws globalaccelerator update-accelerator \
  --accelerator-arn "$GA_ARN" \
  --no-enabled \
  --region us-west-2

# Wait until Status is DEPLOYED after disabling
sleep 30

# 2. Delete Endpoint Groups
aws globalaccelerator delete-endpoint-group --endpoint-group-arn "$EG_EAST_ARN" --region us-west-2
aws globalaccelerator delete-endpoint-group --endpoint-group-arn "$EG_WEST_ARN" --region us-west-2

# 3. Delete Listener
aws globalaccelerator delete-listener --listener-arn "$LISTENER_ARN" --region us-west-2

# 4. Delete Accelerator (releases the 2 static Anycast IPs permanently!)
aws globalaccelerator delete-accelerator --accelerator-arn "$GA_ARN" --region us-west-2
```

---

## 13. Competition Quick Notes

- **#1 Gotcha**: Global Accelerator CLI commands (`aws globalaccelerator ...`), CloudWatch metrics (`AWS/GlobalAccelerator`), and Flow Logs S3 bucket **MUST target `us-west-2`**, even when accelerating endpoints in **`us-east-1`**!
- **Route 53 Fixed Zone ID**: Global Accelerator Alias records in Route 53 always use Hosted Zone ID **`Z2BJ6XQ5FK7U4H`**.
- **Blue/Green & Failover Controls**:
  - **Cross-Region Split / Failover**: **`--traffic-dial-percentage`** (`0.0–100.0`) on the **Endpoint Group**.
  - **Intra-Region Split (e.g., 90/10 Blue/Green ALBs)**: **`Weight`** (`0–255`) on each **Endpoint Configuration**.
- **Health Check Strictness**: HTTPS health checks require HTTP **`200`** (a `301`/`302` redirect marks the ALB unhealthy!).
- **Rapid Execution Sequence**: Confirm ALB/NLB healthy in `us-east-1` -> `create-accelerator --region us-west-2` -> `create-listener` -> `create-endpoint-group` (pointing `--endpoint-group-region us-east-1`, `--region us-west-2`) -> Verify `HEALTHY` -> Test Anycast IPs -> Point Route 53 Alias (`Z2BJ6XQ5FK7U4H`).
- **Key CLI One-Liners**:
  ```bash
  aws globalaccelerator list-accelerators --region us-west-2 --query "Accelerators[*].{Name:Name,Status:Status,Enabled:Enabled,IPs:IpSets[0].IpAddresses}" --output table
  aws globalaccelerator describe-endpoint-group --endpoint-group-arn "$EG_EAST_ARN" --region us-west-2
  ```
- **Competition Evaluation Checklist**:
  - [ ] Accelerator status is **`DEPLOYED`** and **`Enabled=true`**
  - [ ] Two static Anycast IPv4 addresses active and mapped via Route 53 Alias (`EvaluateTargetHealth=true`)
  - [ ] All active endpoints show **`HEALTHY`** and **`ClientIPPreservationEnabled=true`**
  - [ ] CloudWatch Alarms configured in **`us-west-2`**; Flow Logs enabled if required
  - [ ] Tags (`Name`, `env`, `owner`) applied to the Accelerator

---

## 14. Official References

- [AWS Global Accelerator Developer Guide (Overview)](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [How AWS Global Accelerator Works & TCP Termination / Client IP Preservation](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-client-ip-preservation.html)
- [Traffic Dials and Endpoint Weights](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html)
- [Monitoring AWS Global Accelerator with CloudWatch (`us-west-2`)](https://docs.aws.amazon.com/global-accelerator/latest/dg/monitoring-global-accelerator.cloudwatch-monitoring.html)
- [AWS CLI `globalaccelerator` Command Reference](https://docs.aws.amazon.com/cli/latest/reference/globalaccelerator/index.html)
