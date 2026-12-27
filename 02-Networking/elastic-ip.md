# Amazon EC2 Elastic IP Addresses (EIP)

## 1. Introduction

An **Elastic IP address (EIP)** is a static, reachable public IPv4 address allocated to your AWS account in a specific AWS Region (such as `us-east-1`) until you explicitly release it. Unlike a standard auto-assigned EC2 public IPv4 address—which is ephemeral and changes whenever an instance is stopped and started—an Elastic IP stays permanently reserved in your account and can be dynamically remapped across Elastic Network Interfaces (ENIs), EC2 instances, NAT Gateways, or Network Load Balancers.

### Purpose & Real-World / Competition Use Cases
- **Static Whitelisting for Outbound Traffic**: Binding an EIP to a **NAT Gateway** gives partner APIs or external firewalls a single static IPv4 address to allowlist.
- **Static Public Ingress on Layer 4**: Attaching EIPs per Availability Zone to a **Network Load Balancer (NLB)** provides fixed public IPv4 endpoints for non-HTTP protocols (TCP/UDP/TLS), IoT gateways, or clients requiring IP allowlisting instead of DNS CNAME/Alias resolution.
- **Rapid Instance Failover**: Re-associating an EIP from a failed EC2 instance (or standby ENI) to a healthy replacement instance within seconds without waiting for external DNS TTL propagation.
- **Legacy Reverse DNS (PTR) Compliance**: Email servers or financial integrations requiring custom PTR records on an Amazon-owned or BYOIP public IPv4 address.

### Important Billing Change & Service Quota Realities
1. **AWS Public IPv4 Billing Change (`$0.005/hour` for ALL Public IPv4s)**: Historically, AWS charged only for *unattached* (idle) Elastic IPs. Under current AWS pricing, **ALL public IPv4 addresses—whether attached to a running EC2/NAT/NLB or sitting idle/unattached in your account—are billed at `$0.005/hour` (`~$3.65/month` per IP)**! *(Only Bring Your Own IP [BYOIP] addresses and the 750-hour/month 12-month Free Tier allowance for EC2 are exempt.)*
2. **Default Region Quota (5 EIPs/Region)**: AWS enforces a strict default limit of **5 Elastic IPs per Region** per account (`AddressLimitExceeded` error). Competition accounts (AWS Academy / Cloud Raiser / Skill accounts) typically keep this 5-EIP ceiling enforced!

### Advantages & Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| Static IPv4 survives instance Stop/Start and replacement | Strict default **5 EIPs per Region** limit (`AddressLimitExceeded`) |
| Instant programmatic remapping (`associate-address`) across ENIs/EC2s in the same VPC/Region | Costs **`$0.005/hour` (`$3.65/mo`)** whether **attached OR idle** (zero free idle buffer) |
| Supported natively by NAT Gateways and Network Load Balancers (NLBs) | **IPv4 only**—there are no Elastic IPv6 addresses (AWS IPv6 prefixes are already static & globally routable) |
| Supports Bring Your Own IP (BYOIP) pools and VPC IPAM | OS inside EC2 still sees only the **private IP** (`ip addr` does not show the EIP; IGW handles 1:1 NAT) |

### When to Use vs. When NOT to Use
- **Use an Elastic IP when**: You need a **NAT Gateway**, an **NLB with static IPv4s**, a **Bastion/Ingress ENI** requiring a static IP across instance stops, or custom PTR reverse DNS.
- **Do NOT use an Elastic IP when**:
  - Hosting HTTP/HTTPS web apps -> Use an **Application Load Balancer (ALB)** or **Amazon CloudFront** + **Route 53 Alias records** (scales dynamically without single-IP limits).
  - Running backend application servers or databases -> Keep EC2/RDS/ECS in **Private Subnets** with **no public IPs** (`District M2 B05`, `WSC2024 C2`).
  - Connecting over **AWS Systems Manager (SSM) Session Manager** -> Requires zero public IPs and zero inbound SSH ports (`WSC2024 Day 2`).

---

## 2. Architecture

### How Elastic IP Translation Works (1:1 Stateless NAT at the IGW)
An Elastic IP is **never directly configured on the guest OS network interface** inside an EC2 instance. Instead:
1. You allocate an EIP from the Amazon regional public IPv4 pool (or BYOIP/IPAM pool) in `us-east-1`, receiving an **Allocation ID** (`eipalloc-xxx`).
2. You associate that `eipalloc-xxx` with a target **ENI** (`eni-xxx`), **EC2 primary private IP**, **NAT Gateway**, or **NLB subnet mapping**, generating an **Association ID** (`eipassoc-xxx`).
3. When traffic leaves the VPC through the **Internet Gateway (IGW)**, the IGW performs stateless **1:1 NAT**, translating the ENI's private IPv4 (`10.10.1.20`) into the EIP (`198.51.100.25`) on egress, and translating `198.51.100.25` back to `10.10.1.20` on ingress.

```mermaid
flowchart LR
    Client["External Internet Client"] <-->|"Dst: 198.51.100.25:443"| IGW["Internet Gateway (1:1 Stateless NAT Mapping)"]

    subgraph VPC["Amazon VPC (10.10.0.0/16 - us-east-1)"]
        IGW <-->|"198.51.100.25 <-> 10.10.1.10"| NAT["NAT Gateway ENI (Public Subnet 10.10.1.0/24)"]
        IGW <-->|"198.51.100.30 <-> 10.10.1.50"| NLB["NLB Node ENI (Public Subnet 10.10.1.0/24)"]
        IGW <-->|"198.51.100.40 <-> 10.10.1.80"| EC2["Public EC2 ENI (Guest OS sees 10.10.1.80 only)"]
        NAT <-->|"Private Egress"| PrivEC2["Private App EC2 (10.10.11.25 - No Public IP)"]
    end
```

### VPC Domain vs. Retired EC2-Classic
All modern Elastic IPs are allocated in `--domain vpc`. Legacy `standard` (EC2-Classic) EIPs were retired by AWS in 2022–2023. Always pass `--domain vpc` explicitly in scripts for clarity.

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region** | `us-east-1` (`N. Virginia`) — EIPs are **Region-scoped**; an EIP in `us-east-1` cannot be moved to `us-west-2` |
| **IAM Permissions** | `LabRole` / `HengHaTeamRole` or policy permitting `ec2:AllocateAddress`, `ec2:AssociateAddress`, `ec2:DisassociateAddress`, `ec2:ReleaseAddress`, `ec2:DescribeAddresses`, `ec2:CreateTags` |
| **Dependent VPC Resources** | Target VPC with attached **Internet Gateway (`igw-xxx`)**, a **Public Subnet** (`0.0.0.0/0 -> igw-xxx`), and an existing EC2 instance / ENI / NAT Gateway / NLB |
| **EIP Region Limit** | Verify `< 5` EIPs currently allocated in `us-east-1` (`aws ec2 describe-addresses --region us-east-1 \| length`) |
| **Local Tooling** | AWS CLI v2 (`aws --version`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Allocate an Elastic IP Address
1. Open the AWS Management Console and verify the region in the top-right corner is **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** (or **EC2**) in the top console search bar -> open **EC2** or **VPC**.
3. In the left navigation menu under **Network & Security** (EC2) or **Virtual private cloud** (VPC), click **Elastic IPs**.
4. Click **Allocate Elastic IP address**.
5. Configure the allocation options:
   - **Network border group**: Keep `us-east-1` (required unless deploying to AWS Local Zones or Wavelength).
   - **Public IPv4 address pool**: Select **Amazon's pool of IPv4 addresses** (or your BYOIP/IPAM pool if configured).
   - **Tags**: Click **Add new tag** -> `Key = Name`, `Value = prod-nat-eip-1a` (plus `env = prod`).
6. Click **Allocate**. Copy the generated **Allocation ID** (`eipalloc-...`) and **Allocated IPv4 address**.

### Part B: Associate the Elastic IP to an EC2 Instance or ENI
1. Select the newly created Elastic IP checkbox in the **Elastic IPs** table.
2. Click **Actions** -> **Associate Elastic IP address**.
3. Configure association fields:
   - **Resource type**: Choose **Instance** (attaches to the instance's primary ENI `eth0`) or **Network interface** (recommended for multi-ENI setups or deterministic failover!).
   - **Instance / Network interface**: Select the target running/stopped EC2 instance or ENI (`eni-xxx`) inside a Public Subnet.
   - **Private IP address**: Choose the target private IPv4 address (especially critical if the ENI has multiple private IPs).
   - **Reassociation**: Check **Allow this Elastic IP address to be reassociated** if you want the command/action to forcibly steal the EIP from an existing instance during failover; leave unchecked to prevent accidental downtime.
4. Click **Associate**.
5. *(For NAT Gateway or NLB)*: You do **not** use `Actions -> Associate` on the EIP screen—instead, select the `eipalloc-xxx` during **Create NAT Gateway** or **Create Load Balancer (Network Load Balancer)** mapping configuration!

### Part C: Disassociate & Release (Stop Billing)
1. Select the EIP -> **Actions** -> **Disassociate Elastic IP address** -> confirm. *(Wait if attached to a NAT Gateway or NLB—you must delete the NAT Gateway or NLB first!)*
2. Select the now-unassociated EIP -> **Actions** -> **Release Elastic IP addresses** -> confirm **Release**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Setup Region & Check Current EIP Quota Usage

```bash
export AWS_REGION="us-east-1"

# Check how many of your 5 default regional EIPs are currently allocated
aws ec2 describe-addresses \
  --region $AWS_REGION \
  --query 'Addresses[*].{AllocationId:AllocationId,PublicIp:PublicIp,AssociationId:AssociationId,InstanceId:InstanceId,NatGatewayId:NatGatewayId,Name:Tags[?Key==`Name`]|[0].Value}' \
  --output table
```
**What it does**: Lists every EIP allocated in `us-east-1`, showing whether it is bound to an instance, NAT Gateway, ENI, or sitting idle.
**Expected output snippet**:
```text
-----------------------------------------------------------------------------------------------------
|                                         DescribeAddresses                                         |
+--------------------------+----------------+---------------------------+-------------+-------------+
|       AllocationId       |    PublicIp    |       AssociationId       | InstanceId  |    Name     |
+--------------------------+----------------+---------------------------+-------------+-------------+
|  eipalloc-0111222333444  |  198.51.100.12 |  eipassoc-0aaabbbccc111   |  None       |  nat-eip-1a |
+--------------------------+----------------+---------------------------+-------------+-------------+
```

### 5.2 Allocate a VPC Elastic IP

```bash
EIP_ALLOC_ID=$(aws ec2 allocate-address \
  --domain vpc \
  --region $AWS_REGION \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=web-bastion-eip},{Key=env,Value=prod}]' \
  --query 'AllocationId' \
  --output text)

EIP_PUBLIC_IP=$(aws ec2 describe-addresses \
  --allocation-ids $EIP_ALLOC_ID \
  --region $AWS_REGION \
  --query 'Addresses[0].PublicIp' \
  --output text)

echo "Captured EIP_ALLOC_ID=$EIP_ALLOC_ID | EIP_PUBLIC_IP=$EIP_PUBLIC_IP"
```
**What it does**: Allocates a new VPC Elastic IP (`--domain vpc`), applies tags atomically, and captures both `AllocationId` (`eipalloc-...`) and the assigned `PublicIp`.
**Expected output snippet**:
```text
Captured EIP_ALLOC_ID=eipalloc-0987654321fedcba0 | EIP_PUBLIC_IP=203.0.113.75
```

### 5.3 Associate EIP with an EC2 Instance (or Specific ENI)

```bash
# Option A: Associate directly to a single-ENI EC2 instance
EIP_ASSOC_ID=$(aws ec2 associate-address \
  --instance-id $EC2_INSTANCE_ID \
  --allocation-id $EIP_ALLOC_ID \
  --no-allow-reassociation \
  --region $AWS_REGION \
  --query 'AssociationId' \
  --output text)

echo "Captured EIP_ASSOC_ID=$EIP_ASSOC_ID"

# Option B: Associate to a specific ENI + secondary private IP (safe failover pattern)
# aws ec2 associate-address --network-interface-id $ENI_ID --private-ip-address 10.10.1.50 --allocation-id $EIP_ALLOC_ID --allow-reassociation --region $AWS_REGION
```
**What it does**: Binds `$EIP_ALLOC_ID` to `$EC2_INSTANCE_ID` (or `$ENI_ID`).
- `--no-allow-reassociation`: Prevents accidentally hijacking an EIP currently serving another live instance (use `--allow-reassociation` during automated failover scripts!).
**Expected output snippet**:
```text
Captured EIP_ASSOC_ID=eipassoc-0abcdef1234567890
```

### 5.4 Associate EIP to a Network Load Balancer (NLB) or NAT Gateway

```bash
# Attach static EIP to a Public Network Load Balancer at creation time
NLB_ARN=$(aws elbv2 create-load-balancer \
  --name prod-public-nlb \
  --type network \
  --scheme internet-facing \
  --subnet-mappings SubnetId=$PUB_SUB_A,AllocationId=$EIP_ALLOC_ID \
  --region $AWS_REGION \
  --query 'LoadBalancers[0].LoadBalancerArn' \
  --output text)

# Or attach EIP to a Zonal Public NAT Gateway at creation time
# NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_SUB_A --allocation-id $EIP_ALLOC_ID --region $AWS_REGION --query 'NatGateway.NatGatewayId' --output text)
```
**What it does**: Maps the static `$EIP_ALLOC_ID` directly to the NLB node in `$PUB_SUB_A` so clients connect to a permanent IPv4 address (`203.0.113.75`).

### 5.5 Verify, Disassociate, and Release (Cleanup)

```bash
# 1. Verify current association details
aws ec2 describe-addresses --allocation-ids $EIP_ALLOC_ID --region $AWS_REGION

# 2. Disassociate EIP from EC2/ENI (Note: For NLB/NAT GW, delete the NLB/NAT GW first!)
aws ec2 disassociate-address \
  --association-id $EIP_ASSOC_ID \
  --region $AWS_REGION

# 3. Release EIP back to Amazon's pool (CRITICAL to stop $0.005/hr billing!)
aws ec2 release-address \
  --allocation-id $EIP_ALLOC_ID \
  --region $AWS_REGION
```
**Expected output on `describe-addresses`**:
```json
{
    "Addresses": [
        {
            "PublicIp": "203.0.113.75",
            "AllocationId": "eipalloc-0987654321fedcba0",
            "Domain": "vpc",
            "NetworkBorderGroup": "us-east-1",
            "PublicIpv4Pool": "amazon"
        }
    ]
}
```
*(After `release-address`, the command returns exit code `0` with no JSON body; querying `$EIP_ALLOC_ID` afterward returns `InvalidAllocationID.NotFound`.)*

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

An Elastic IP is a **regional control-plane IPv4 reservation**, not a compute process—there is **no Start, Stop, or Reboot** state on an EIP itself.

| State / Phase | Behavior & Billing Impact | CLI / Console Action |
|---|---|---|
| **Unallocated** | Address resides in Amazon's pool; no cost, not owned by your account. | N/A |
| **Allocated (Unassociated)** | Reserved exclusively to your account (`eipalloc-xxx`). **Bills `$0.005/hr`**. Counts toward your **5-EIP regional quota**. | `allocate-address --domain vpc` |
| **Associated (Bound to Running/Stopped Resource)** | Mapped 1:1 to an ENI, EC2 instance, NAT GW, or NLB (`eipassoc-xxx`). **Still bills `$0.005/hr`**! Survives EC2 `stop` and `start` intact. | `associate-address` / NAT / NLB creation |
| **Disassociated** | Detached from resource; remains reserved in your account and **continues billing `$0.005/hr`**. | `disassociate-address` (or delete NAT/NLB) |
| **Released** | Permanently returned to Amazon's pool (`InvalidAllocationID.NotFound`). **Billing stops immediately** and quota frees up. *(Re-allocating later assigns a DIFFERENT random IP, though AWS offers limited short-window recovery via `allocate-address --address` if unassigned.)* | `release-address` |

**EC2 Stop/Start Trap**: When you **stop and start** an EC2 instance that only had an **auto-assigned public IP**, its public IP changes to a new address. When you stop and start an EC2 instance with an **Elastic IP**, the EIP remains attached and unchanged! *(However, if you terminate the EC2 instance, the EIP automatically disassociates and stays idle in your account until you release it!)*

---

## 7. Service-to-Service Integration

### Integration 1: Elastic IP + Network Load Balancer (Static Layer-4 Ingress)
- **Source -> Destination**: External TCP/TLS Clients -> Static EIPs on **NLB** -> Private Target EC2 / ECS Fargate tasks.
- **Purpose**: Gives clients fixed IPv4 addresses per AZ for firewall allowlisting while preserving client source IP (`NLB` pass-through) and distributing load across private targets.
- **Prerequisites**: Public Subnets in `>= 2` AZs, one allocated EIP (`--domain vpc`) per AZ, Target Group health checks configured.
- **Network Connectivity & Security**: NLB targets' Security Groups must allow ingress from client IPs (if NLB preserves client IP) or from NLB private IPs / VPC CIDR (if IP preservation disabled), plus NLB health checks.
- **Testing**: `dig +short <NLB_DNS>` returns exact allocated EIP(s); `nc -zv <EIP_PUBLIC_IP> 443` succeeds.

### Integration 2: Elastic IP + NAT Gateway (Deterministic Outbound Egress Identity)
- **Source -> Destination**: Private Subnet EC2 / VPC Lambda -> Zonal NAT Gateway -> Static EIP -> External Partner API.
- **Purpose**: Ensures external SaaS/banking partners with strict IP allowlists always see the exact same outbound IPv4 address(es) from your VPC.
- **Prerequisites**: Public Subnet with IGW route, EIP allocated before or during NAT Gateway creation.

### Integration 3: Elastic IP + Secondary ENI for High-Speed EC2 Failover
- **Source -> Destination**: External Traffic -> Elastic IP -> Portable Secondary ENI (`eth1`) -> Active EC2 Instance (remapped to Standby EC2 on failure).
- **Purpose**: Decouples public IP identity from EC2 instance lifecycle; `associate-address --allow-reassociation` shifts traffic to a healthy instance within 1–3 seconds.

```mermaid
flowchart LR
    Internet["External Partner / Client"] -->|"Static Allowlisted IP: 203.0.113.75"| IGW["Internet Gateway (us-east-1)"]

    subgraph VPC["Amazon VPC (10.10.0.0/16)"]
        IGW -->|"NLB Ingress (Port 443)"| NLB["Network Load Balancer (Public Subnet 10.10.1.0/24)"]
        NLB -->|"Target Group"| AppEC2["Private App Targets (10.10.11.0/24)"]
        AppEC2 -->|"Outbound 0.0.0.0/0"| NAT["NAT Gateway (Static Egress EIP 198.51.100.44)"]
        NAT -->|"SNAT Egress"| IGW
    end
```

---

## 8. Security and Encryption

### Security Architecture & Attack Surface
- **Encryption in Transit**: An Elastic IP only performs Layer-3 IP translation at the IGW; it provides **zero encryption** by itself. All traffic exposed via an EIP **must** be encrypted at the application or transport layer (**TLS 1.2 / 1.3** on NLB/ALB/EC2) or wrapped in IPsec (for Site-to-Site VPN).
- **Direct Public Exposure Risk**: Associating an EIP directly to an EC2 instance immediately exposes that ENI to automated internet scanners! Any EC2 holding an EIP **must** have a strict **Security Group** (NEVER `0.0.0.0/0` on port `22`, `3389`, or database ports—prefer **SSM Session Manager** without any EIP!).
- **DDoS Protection**: All Elastic IPs attached to EC2, NLB, and NAT Gateways receive automatic **AWS Shield Standard** L3/L4 SYN-flood protection; for critical static EIPs on NLBs or EC2s, attach **AWS Shield Advanced** or route HTTP(S) behind **CloudFront + AWS WAF** instead of raw EIPs.
- **Unauthorized EIP Hijacking Prevention**: Restrict `ec2:AssociateAddress` and `ec2:DisassociateAddress` via IAM least privilege; avoid granting `--allow-reassociation` broadly to developer roles.

### Security Checklist
- **[Mandatory]** Never attach an Elastic IP to backend application EC2 instances, RDS databases, or worker nodes—keep them in Private Subnets.
- **[Mandatory]** Never open inbound SSH (`22`) or RDP (`3389`) from `0.0.0.0/0` on any Security Group attached to an ENI with an Elastic IP (`WSC2024 C2`).
- **[Mandatory]** Enforce TLS 1.2+ on all public endpoints behind an EIP (NLB TLS listener with ACM certificate or application-level HTTPS).
- **[Recommended]** Prefer **NLB / ALB / CloudFront** over assigning EIPs directly to EC2 instances so infrastructure remains scalable and shielded.
- **[Recommended]** Enable **Amazon VPC IP Address Manager (IPAM) Public IP Insights** and **VPC Flow Logs** to audit every public IPv4 address and its inbound/outbound flows.
- **[Optional]** Use **AWS Config managed rule `eip-attached`** to alert on unattached EIPs burning `$0.005/hr`.
- **[Competition-Specific]** Check existing EIP count before provisioning NAT Gateways so you do not hit the **5 EIPs/Region** ceiling, and never attach an EIP to an EC2 instance solely for SSH (use **SSM Session Manager**!).

---

## 9. Monitoring

### Auditing, Visibility, and Alerts
Elastic IPs themselves do not emit a separate `AWS/EIP` CloudWatch metric namespace; instead, monitoring relies on **VPC IPAM Public IP Insights**, **VPC Flow Logs**, **AWS Config**, and **AWS CloudTrail**:

1. **Public IP Insights (VPC IPAM — Free Feature)**: Tracks every public IPv4 address in your account/region (EIPs, auto-assigned IPs, NAT GW EIPs, ELB IPs), categorized by attached vs. unattached status and public IP cost impact.
2. **AWS CloudTrail Control-Plane Auditing**: Tracks who allocated, associated, or released an EIP (`AllocateAddress`, `AssociateAddress`, `DisassociateAddress`, `ReleaseAddress`).
3. **AWS Config Compliance**: `eip-attached` rule detects orphaned EIPs left behind after instance termination.
4. **VPC Flow Logs**: Records all `ACCEPT`/`REJECT` flows targeting the ENI (`interface-id`) bound to an EIP.

```bash
# Audit EIP control-plane events via CloudTrail in us-east-1
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssociateAddress \
  --max-results 10 \
  --region us-east-1

# List all unassociated (orphaned) EIPs wasting $0.005/hr and quota
aws ec2 describe-addresses \
  --region us-east-1 \
  --query "Addresses[?AssociationId==null].{AllocationId:AllocationId,PublicIp:PublicIp,Name:Tags[?Key=='Name']|[0].Value}" \
  --output table
```

---

## 10. Verification

### Console Checks
1. **EC2 / VPC -> Elastic IPs**: Confirm **Allocation ID** (`eipalloc-xxx`), **Allocated IPv4 address**, **Association ID** (`eipassoc-xxx`), and **Associated instance / network interface / NAT gateway** are populated.
2. **EC2 -> Instances -> Networking tab**: Confirm **Public IPv4 address** matches your EIP and **Auto-assign public IP** is overridden by the EIP.

### CLI & Functional Connectivity Tests

```bash
# 1. Verify EIP allocation, association, and target subnet route to IGW
aws ec2 describe-addresses --allocation-ids $EIP_ALLOC_ID --region us-east-1 \
  --query 'Addresses[0].{PublicIp:PublicIp,PrivateIp:PrivateIpAddress,ENI:NetworkInterfaceId,Instance:InstanceId,NatGW:NatGatewayId,AssocId:AssociationId}'

# 2. Verify traffic reaches the endpoint from an external host (for NLB / Web EC2)
curl -I --max-time 5 https://$EIP_PUBLIC_IP
```
**Expected Output**:
- `describe-addresses` shows non-null `AssocId` and expected `ENI` / `Instance` / `NatGW`.
- If `AssocId` is `null`, the EIP is unattached and unreachable (failure indicator).
- For NAT GW EIPs, running `curl -s https://checkip.amazonaws.com` from a private instance must return `$EIP_PUBLIC_IP`.

---

## 11. Troubleshooting

### Case 1: `AddressLimitExceeded: The maximum number of addresses has been reached`
- **Symptom**: `allocate-address` or Console NAT Gateway creation fails with `AddressLimitExceeded`.
- **Diagnosis**: Check total allocated EIPs in `us-east-1` (default limit is **5 per Region**).
- **Diagnostic Commands**:
```bash
aws ec2 describe-addresses --region us-east-1 --query 'length(Addresses)'
aws ec2 describe-addresses --region us-east-1 --query 'Addresses[*].{ID:AllocationId,IP:PublicIp,Assoc:AssociationId,Nat:NatGatewayId}' --output table
```
- **Root Cause**: Account already holds 5 allocated EIPs (often orphaned unassociated EIPs from deleted EC2s or previous NAT Gateways).
- **Fix**: Release any unassociated EIPs (`aws ec2 release-address --allocation-id <ID> --region us-east-1`), or request a Service Quota increase in AWS Service Quotas -> Amazon VPC -> `EC2-VPC Elastic IPs` (`L-0263D0A3`) if legitimate production scale demands > 5.
- **Verification**: Re-run `aws ec2 describe-addresses --region us-east-1 --query 'length(Addresses)'` and confirm `< 5`, then re-run `allocate-address`.

### Case 2: `InvalidAllocationID.NotFound` or `Resource.AlreadyAssociated` on Associate
- **Symptom**: `associate-address` fails saying the EIP is already associated or allocation ID is invalid.
- **Diagnosis**: Inspect the EIP's current association state and check you are targeting the correct region (`us-east-1`).
- **Diagnostic Commands**:
```bash
aws ec2 describe-addresses --allocation-ids $EIP_ALLOC_ID --region us-east-1
```
- **Root Cause**: Either the EIP is already bound to another live ENI/NAT/NLB (and `--no-allow-reassociation` blocked stealing it), or you switched regions.
- **Fix**: Verify the EIP is safe to move; if intentional failover, pass `--allow-reassociation` (only for EC2/ENI; NAT/NLB EIPs cannot be stolen while attached).
- **Verification**: Confirm `AssociationId` updates to the new target ENI.

### Case 3: EIP Attached to EC2 Instance, Yet Traffic Times Out from the Internet
- **Symptom**: `describe-addresses` shows `AssociationId` bound to an EC2 instance, yet external `curl` / TCP checks hang.
- **Diagnosis**: Inspect the subnet's Route Table, NACL, and Security Group.
- **Diagnostic Commands**:
```bash
SUB_ID=$(aws ec2 describe-instances --instance-ids $EC2_INSTANCE_ID --region us-east-1 --query 'Reservations[0].Instances[0].SubnetId' --output text)
aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=$SUB_ID" --region us-east-1 --query 'RouteTables[0].Routes'
```
- **Root Cause**: Associating an EIP does **not** make a private subnet public! If the subnet's Route Table lacks `0.0.0.0/0 -> igw-xxx` (or lacks an IGW on the VPC), inbound/return packets at the EIP cannot route to/from the internet.
- **Fix**: Ensure the instance resides in a **Public Subnet** with `0.0.0.0/0 -> igw-xxx`, NACL allows inbound port + outbound `1024-65535`, and SG allows inbound port.
- **Verification**: Run `curl -I http://$EIP_PUBLIC_IP` (or verify NLB health check passes).

### Case 4: `AuthFailure` / Cannot Release EIP Bound to NAT Gateway or NLB
- **Symptom**: `aws ec2 release-address` fails with `InvalidIPAddress.InUse: Address ... is in use` or `AuthFailure` on `disassociate-address`.
- **Diagnosis**: Check whether `NatGatewayId` or an NLB requester-managed ENI (`InterfaceOwnerId = amazon-elb`) owns the association.
- **Diagnostic Commands**:
```bash
aws ec2 describe-addresses --allocation-ids $EIP_ALLOC_ID --region us-east-1
```
- **Root Cause**: AWS-managed requester ENIs (NAT Gateway, Network Load Balancer) lock the EIP association—you cannot manually disassociate an EIP from a running NAT GW or NLB.
- **Fix**: Delete the parent NAT Gateway (`delete-nat-gateway` and `wait nat-gateway-deleted`) or NLB (`delete-load-balancer`), wait ~60s for the ENI to vanish, then execute `release-address`.
- **Verification**: `describe-addresses` shows `AssociationId` is gone, and `release-address` exits `0`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **All Public IPv4 Addresses (Attached AND Unattached)**: **`$0.005 per IP per hour`** (`~$3.65/month` or `$43.80/year` per EIP).
- **Remapping / Association Changes**: `$0.00` (free to associate/disassociate/reassociate EIPs across instances).
- **BYOIP Exemption**: Public IPv4 addresses you own and advertise via AWS Bring Your Own IP (BYOIP) are **`$0.00/hour`**.
- **EC2 Free Tier Note**: New AWS accounts (< 12 months) receive 750 hours/month of free EC2 public IPv4 usage, which does **not** exempt NAT Gateway or NLB EIPs.

### Cost Optimization & Cleanup Traps
1. **Terminating EC2 Does NOT Release Your EIP**: Terminating an EC2 instance leaves its Elastic IP unassociated and charging **`$0.005/hour`** indefinitely.
2. **Adopt IPv6 Where Possible**: IPv6 addresses assigned from AWS VPC IPv6 pools incur **`$0.00/hour`**.
3. **Never Assign Public IPs to Private Workloads**: Disable `MapPublicIpOnLaunch` on private subnets and route outbound traffic through shared NAT Gateways or VPC Endpoints.

### Safe Cleanup Script (Audit & Release Unused EIPs)

```bash
# Find and release ALL unassociated Elastic IPs in us-east-1 (CAUTION: verify before running in shared accounts!)
for ALLOC_ID in $(aws ec2 describe-addresses --region us-east-1 --query "Addresses[?AssociationId==null].AllocationId" --output text); do
  echo "Releasing idle EIP: $ALLOC_ID"
  aws ec2 release-address --allocation-id "$ALLOC_ID" --region us-east-1
done
```

---

## 13. Competition Quick Notes

- **Region Check**: Always allocate in **`us-east-1`**; an EIP in another region cannot attach to `us-east-1` resources.
- **5-EIP Regional Limit Trap**: Competition accounts (AWS Academy / WSC2024) are capped at **5 EIPs**. If you create 2 NAT Gateways (2 EIPs) + 2 NLB EIPs + 1 Bastion EIP = 5/5 exhausted! Use **SSM Session Manager** instead of Bastion EIPs and share NAT Gateways prudently.
- **Cost Ratio `[CR]` Protection (`WSC2024 Day 1/2`)**: Clean up any unused or orphaned EIPs immediately (`$0.005/hr` adds up across multi-day runs and wastes quota).
- **Zero-EIP Backend Rule**: Backend EC2 instances, RDS instances, and ECS Fargate tasks must have **NO public IPs** and **NO EIPs** (`District M2 B05`, `State M1 S1-05`, `WSC2024 C2`).
- **Rapid One-Liner Check**:
```bash
aws ec2 describe-addresses --region us-east-1 --query "Addresses[*].{ID:AllocationId,IP:PublicIp,Instance:InstanceId,NAT:NatGatewayId,ENI:NetworkInterfaceId}" --output table
```

---

## 14. Official References

- [Amazon EC2 Elastic IP Addresses Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)
- [AWS CLI v2 `allocate-address` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/allocate-address.html)
- [AWS CLI v2 `associate-address` Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/associate-address.html)
- [AWS Public IPv4 Address Pricing Announcement & Details](https://aws.amazon.com/vpc/pricing/)
- [Amazon VPC Quotas (Elastic IPs per Region)](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
