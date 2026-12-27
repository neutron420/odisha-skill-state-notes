# Amazon VPC Elastic Network Interface (ENI)

## 1. Introduction

An **Elastic Network Interface (ENI)** is a logical, virtual network interface card inside an **Amazon VPC** subnet representing a persistent Layer 2 / Layer 3 network identity. Every ENI carries at least one primary private IPv4 address from its subnet CIDR, an immutable **MAC address**, optional secondary private IPv4s, optional IPv6 addresses, optional 1:1 **Elastic IP (EIP)** mappings, one to five **Security Groups (SGs)**, and a `SourceDestCheck` flag. Beyond attaching virtual NICs to EC2 instances (`eth0`, `eth1`, ...), ENIs form the universal networking substrate for nearly every VPC-connected AWS service—including **AWS Lambda (Hyperplane ENIs)**, **Amazon ECS (`awsvpc` task ENIs)**, **RDS**, **ALB/NLB**, **NAT Gateways**, **EFS Mount Targets**, and **Interface VPC Endpoints**.

### Purpose and Real-World Examples
- **High-Availability Static IP & MAC Preservation**: Moving a secondary ENI (holding a static private IPv4, Elastic IP, Security Groups, and MAC address) from a failed EC2 instance to a healthy standby instance in the **same Availability Zone** within seconds—essential for legacy MAC-licensed enterprise software and hard-coded IP integrations.
- **Dual-Homed Management vs. Data Plane Isolation**: Attaching `eth0` in a private management subnet (`SSM` / admin SG) and `eth1` in a data or DMZ subnet (customer-facing SG) to cleanly separate security boundaries per NIC.
- **Network Appliances & Firewalls**: Attaching multiple ENIs with `SourceDestCheck=false` to virtual firewalls, NAT instances, or GWLB appliances inspecting traffic across subnets.

### Competition & General Use Cases
- **WorldSkills 2024 TP53 Day 1 (VPC-Bound Ingestion Lambda)**: The single ingestion **AWS Lambda** function must bind to **`Data-Ingestion-VPC`** subnets. Under the hood, Lambda creates shared **Hyperplane ENIs** inside those subnets—which get **NO public IPv4**, explaining why DynamoDB VPC Gateway Endpoints or NAT Gateways are mandatory for Lambda to reach DynamoDB (`FeedbackTable`)!
- **WorldSkills 2024 TP53 Day 2 & Day 3 Troubleshooting (`WSC2024 C2`, Day 3 `DependencyViolation`)**: Auditing Security Groups attached directly to every ENI (`no SSH 22`, `no 0.0.0.0/0`), recognizing AWS-managed ENIs (`lambda`, `nat_gateway`, `vpc_endpoint`, `elb`) blocking VPC/subnet deletion, and inspecting VPC Flow Logs per `interface-id`.
- **IndiaSkills 2025 District & State Level (`B21`, `S1-21`)**: Stateful Security Groups enforce traffic rules directly at the **ENI boundary** (unlike stateless NACLs at the subnet boundary).

### Advantages vs. Disadvantages

| Dimension | Advantages | Disadvantages / Operational Constraints |
|---|---|---|
| **Identity Portability** | Secondary ENIs preserve exact **Private IP, MAC address, EIPs, and Security Groups** across EC2 replacement | Strictly **Availability Zone-scoped** (cannot move an ENI from `us-east-1a` to `us-east-1b`) |
| **Granular Security** | **Security Groups attach directly to ENIs**—one EC2 with 2 ENIs can enforce distinct firewall postures per NIC | Multi-ENI instances (`eth0` + `eth1` in the same VPC) suffer Linux **asymmetric routing** unless OS policy-based routing (`ip rule`) is configured! |
| **Zero Extra Cost** | ENIs themselves are completely free (`$0.00/hr`) | Max ENIs and IPs per EC2 depend strictly on instance size (e.g., `t3.micro`: max `2` ENIs x `2` IPs; `m5.large`: max `3` ENIs x `10` IPs) |
| **Serverless Substrate** | Lambda **Hyperplane ENIs** share 1 ENI across thousands of concurrent invocations per `(Subnet, SG)` tuple | Orphaned AWS-managed ENIs (`InterfaceType=lambda`, `ecs`, `nat_gateway`) cause `DependencyViolation` when deleting subnets/SGs/VPCs |

### When to Use vs. When NOT to Use
- **Use a Custom Secondary ENI when**: You must preserve an exact **MAC address** or **static private IPv4** across EC2 replacement, need separate Security Groups/subnets for management vs data traffic, or run network routing/firewall appliances (`SourceDestCheck=false`).
- **Do NOT use Secondary ENIs manually when**:
  - Scaling stateless web apps -> Put instances behind an **Application Load Balancer (ALB)** or **NLB** instead of manually juggling failover ENIs across instances.
  - Only needing a static public IP -> Use an **Elastic IP** on `eth0` or an NLB (unless MAC preservation is also required).
  - Working across Availability Zones -> Use **ALB/NLB + Route 53** because an ENI can never move across AZs!

---

## 2. Architecture

### Primary (`eth0`) vs. Secondary (`eth1`) ENIs & Hyperplane ENIs

| Feature | Primary ENI (`device-index 0` / `eth0`) | Secondary ENI (`device-index >= 1` / `eth1`, `eth2`) | Lambda Hyperplane ENI (`InterfaceType=lambda`) |
|---|---|---|---|
| **Creation** | Auto-created automatically with every EC2 instance | Created independently (`create-network-interface`) | Auto-created by AWS Lambda Hyperplane control plane |
| **Detachable?** | **NO** — permanently bound to the instance until termination | **YES** — hot-attach/detach (`running` or `stopped`) within same AZ | AWS-managed (`NetworkInterfaceOwnerId = amazon-aws`); cannot be manually detached |
| **MAC & Private IP Preservation** | Destroyed when EC2 terminates | **Preserved** across detach -> attach to replacement EC2! | Managed internally per unique `(Subnet, SG_Set)` tuple |
| **`DeleteOnTermination`** | **`true` by default** (can be set `false`, still cannot detach live) | **`false` by default** (survives EC2 termination for reuse!) | Deleted automatically ~20 min after all matching Lambdas unlink/delete |
| **Security Group Binding** | 1–5 SGs (default quota) per ENI | Independent 1–5 SGs per ENI | Uses the exact Security Group IDs configured on Lambda `--vpc-config` |

### Critical Technical Mechanics
1. **Security Groups Bind to ENIs, Not Instances**: Every Security Group evaluation happens on the **AWS Nitro ENA card** tied to a specific `eni-xxx`. Changing an EC2's Security Group updates its ENI's `Groups` list (`modify-network-interface-attribute`).
2. **AWS Lambda Hyperplane ENI Architecture**:
   - Prior to late 2019, attaching Lambda to a VPC forced AWS to create a fresh ENI per microVM cold start (causing 10–30s delays and subnet CIDR IP exhaustion!).
   - Today, AWS provisions a shared **Hyperplane ENI** once when the Lambda function is first deployed/updated with `VpcConfig`—**only 1 ENI per unique `(SubnetId, SecurityGroupIds)` combination** across your account! Multiple Lambda functions sharing the exact same subnet and SG tuple reuse the *same* Hyperplane ENI via an internal AWS Hyperplane tunnel, scaling to thousands of concurrent executions with zero subnet IP exhaustion and sub-second cold starts.
   - **Important**: Lambda Hyperplane ENIs **never receive a Public IPv4**—outbound internet calls require a **NAT Gateway** in a public subnet, while S3/DynamoDB calls work privately via free **Gateway VPC Endpoints**.
3. **Asymmetric Routing on Multi-ENI Linux Instances**:
   - If you attach `eth0` (`10.10.1.10`) and `eth1` (`10.10.2.10`) to the same EC2, Linux normally sends all outbound traffic via the single default gateway on `eth0`. Inbound packets hitting `eth1` try to reply via `eth0`, failing VPC anti-spoofing (`rp_filter` / asymmetric return drop)!
   - Fix inside Linux (`amazon-ec2-net-utils` handles this automatically on modern AL2/AL2023 AMIs, or configure Linux `ip rule` policy-based routing per interface source IP).

### Elastic Network Interface Architecture (Primary, Secondary & Lambda Hyperplane)

```mermaid
flowchart TD
    subgraph Region["AWS Region (us-east-1) - Subnet 10.10.11.0/24 (us-east-1a)"]
        SG1["Mgmt Security Group (SG-Mgmt)"]
        SG2["Data Security Group (SG-Data)"]
        SGLambda["Lambda Security Group (SG-Lambda)"]

        subgraph PrimaryPath["EC2 Instance A (Active)"]
            ETH0["Primary ENI eth0 (Fixed to EC2 A, DeleteOnTerm=true)"]
        end

        ETH1["Secondary ENI eth1 (Static IP 10.10.11.50 + Fixed MAC + EIP, DeleteOnTerm=false)"]
        EC2B["Replacement EC2 Instance B (Same AZ us-east-1a)"]

        HP["Hyperplane ENI (Shared 1-per Subnet+SG Tuple, InterfaceType=lambda)"]
    end

    LambdaService["AWS Lambda Execution Environments (Hundreds of Concurrent Workers)"]

    SG1 --- ETH0
    SG2 --- ETH1
    ETH1 <-->|"Attach / Failover Detach+Reattach"| EC2B
    SGLambda --- HP
    LambdaService <-->|"Internal AWS Hyperplane Tunnel"| HP
```

---

## 3. Prerequisites

| Requirement | Details & Verification |
|---|---|
| **Default Region & AZ Scope** | `us-east-1`; an ENI is permanently locked to the **exact Subnet and Availability Zone** (`us-east-1a`) where it is created |
| **AWS Account & IAM Role** | `LabRole` (IndiaSkills) or `HengHaTeamRole` (WSC2024) |
| **Required IAM Permissions** | `ec2:CreateNetworkInterface`, `ec2:AttachNetworkInterface`, `ec2:DetachNetworkInterface`, `ec2:ModifyNetworkInterfaceAttribute`, `ec2:DeleteNetworkInterface`, `ec2:DescribeNetworkInterfaces`, `ec2:AssignPrivateIpAddresses`, `ec2:CreateTags` |
| **EC2 ENI Quota Awareness** | Verify target instance type supports >= 2 ENIs before attaching a secondary ENI (`aws ec2 describe-instance-types --instance-types t3.micro --query 'InstanceTypes[0].NetworkInfo'`) |
| **Guest OS Package** | On Amazon Linux 2 / AL2023, `ec2-net-utils` / `amazon-ec2-net-utils` manages multi-ENI DHCP and policy routing tables automatically |
| **Local CLI Tools** | AWS CLI v2 (`aws --version >= 2.15`) |

---

## 4. AWS Console: Complete Implementation

### Part A: Create & Attach a Secondary ENI with Static Private IP & Dedicated Security Group
1. **Verify Region**: Confirm Console top-right shows **US East (N. Virginia) `us-east-1`**.
2. **Open Network Interfaces Console**: Search `EC2` -> in the left navigation menu under **Network & Security**, click **Network Interfaces**.
3. **Create Secondary ENI**: Click **Create network interface**:
   - **Description**: `app-ha-data-eni`
   - **Subnet**: Select your target subnet matching the EC2 instance's AZ (e.g., `prod-private-app-1a` — `10.10.11.0/24` in `us-east-1a`).
   - **Private IPv4 address**: Choose **Custom** and enter an unallocated IP in that subnet (e.g., `10.10.11.50`) — *Why*: Guarantees deterministic static private IP across instance replacements!
   - **Security groups**: Select the dedicated data-plane Security Group (`SG-Data`).
   - **Tags**: `Name = app-ha-data-eni`, `env = prod`, `owner = cloud-team`.
   - Click **Create network interface**. Record the **Network interface ID** (`eni-0...`) and **MAC address**.
4. **Attach Secondary ENI to Running/Stopped EC2**:
   - Select `app-ha-data-eni` -> click **Actions** -> **Attach**.
   - **Instance**: Choose your EC2 instance in `us-east-1a`.
   - **Network card index**: Keep `0` (unless multi-card bare metal / `6n` high-network instances).
   - Click **Attach**.
5. **Verify `DeleteOnTermination` & `Source/dest. check`**:
   - Select the ENI -> **Actions** -> **Change termination behavior** -> verify **Delete on termination** is **unchecked** (`false`, preserving the ENI if EC2 terminates!).
   - *(Only if deploying a NAT instance / virtual router / firewall appliance)*: **Actions** -> **Change source/dest. check** -> uncheck **Enable**. (Keep **Enabled** on normal app servers!)
6. **Failover Simulation (Move ENI to Replacement EC2)**:
   - Select `app-ha-data-eni` -> **Actions** -> **Detach** (check Force detach only if original EC2 is dead/unresponsive) -> wait 5 seconds -> **Actions** -> **Attach** to the healthy standby EC2 in `us-east-1a` -> exact Private IP (`10.10.11.50`), MAC address, EIP, and SGs transfer instantly!

---

## 5. AWS CLI: Complete Implementation

### Step 0: Set Region & Check EC2 Instance Max ENI Limits
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION

# Confirm maximum ENIs and private IPs per ENI supported by your EC2 instance type
aws ec2 describe-instance-types \
  --instance-types t3.micro t3.small m6i.large \
  --region $AWS_REGION \
  --query "InstanceTypes[*].{Type:InstanceType,MaxENIs:NetworkInfo.MaximumNetworkInterfaces,IPsPerENI:NetworkInfo.Ipv4AddressesPerInterface,EnaSupport:NetworkInfo.EnaSupport}" \
  --output table
```
- **What it does**: Prevents `AttachmentLimitExceeded` by verifying ENI slot limits per instance family.
- **Expected output**:
```text
-------------------------------------------------------------
|                   DescribeInstanceTypes                   |
+-------------+-----------+------------+--------------------+
| EnaSupport  | IPsPerENI | MaxENIs    |       Type         |
+-------------+-----------+------------+--------------------+
| required    | 2         | 2          | t3.micro           |
| required    | 4         | 3          | t3.small           |
| required    | 10        | 3          | m6i.large          |
+-------------+-----------+------------+--------------------+
```

### Step 1: Create a Secondary ENI with Static Private IP & Atomic Tags
```bash
SEC_ENI_ID=$(aws ec2 create-network-interface \
  --subnet-id "$PRIV_SUB_1A_ID" \
  --description "HA Data Plane ENI with static IP and MAC" \
  --private-ip-address 10.10.11.50 \
  --groups "$DATA_SG_ID" \
  --tag-specifications 'ResourceType=network-interface,Tags=[{Key=Name,Value=app-ha-data-eni},{Key=env,Value=prod},{Key=owner,Value=cloud-team}]' \
  --region $AWS_REGION \
  --query 'NetworkInterface.NetworkInterfaceId' \
  --output text)

aws ec2 describe-network-interfaces \
  --network-interface-ids "$SEC_ENI_ID" \
  --region $AWS_REGION \
  --query 'NetworkInterfaces[0].{Id:NetworkInterfaceId,Status:Status,IP:PrivateIpAddress,MAC:MacAddress,AZ:AvailabilityZone}'
```
- **What it does**: Provisions a standalone ENI in `$PRIV_SUB_1A_ID` pinning static IP `10.10.11.50`, binding `$DATA_SG_ID`, and assigning a permanent MAC address.
- **Captured variable**: `$SEC_ENI_ID` (e.g., `eni-0abc1234def567890`).
- **Expected output**:
```json
{
    "Id": "eni-0abc1234def567890",
    "Status": "available",
    "IP": "10.10.11.50",
    "MAC": "0e:1a:2b:3c:4d:5e",
    "AZ": "us-east-1a"
}
```

### Step 2: Attach Secondary ENI to EC2 Instance (`device-index 1`)
```bash
ENI_ATTACH_ID=$(aws ec2 attach-network-interface \
  --network-interface-id "$SEC_ENI_ID" \
  --instance-id "$EC2_A_ID" \
  --device-index 1 \
  --region $AWS_REGION \
  --query 'AttachmentId' \
  --output text)

echo "Attached SEC_ENI_ID=$SEC_ENI_ID with AttachmentId=$ENI_ATTACH_ID"
```
- **What it does**: Hot-attaches the secondary ENI as `device-index 1` (`eth1` / `ens6`) onto `$EC2_A_ID` (`us-east-1a`).
- **Captured variable**: `$ENI_ATTACH_ID` (e.g., `eni-attach-0123456789abcdef0`).

### Step 3: Modify ENI Security Groups, Assign Secondary IP, or Toggle `SourceDestCheck`
```bash
# 1. Update Security Groups bound directly to the ENI
aws ec2 modify-network-interface-attribute \
  --network-interface-id "$SEC_ENI_ID" \
  --groups "$DATA_SG_ID" "$MONITORING_SG_ID" \
  --region $AWS_REGION

# 2. Assign an additional secondary private IPv4 address (for multi-SSL/multi-service binding)
aws ec2 assign-private-ip-addresses \
  --network-interface-id "$SEC_ENI_ID" \
  --private-ip-addresses 10.10.11.51 \
  --region $AWS_REGION

# 3. Disable Source/Destination check ONLY if EC2 acts as a NAT instance, router, or firewall!
# aws ec2 modify-network-interface-attribute --network-interface-id "$SEC_ENI_ID" --no-source-dest-check --region $AWS_REGION
```
- **What it does**: Demonstrates live ENI Security Group updates (replaces the full SG list—always pass ALL desired SGs!) and multi-IP binding.

### Step 4: Live Failover — Move ENI (Preserving IP & MAC) to Replacement EC2 Instance B
```bash
# 1. Detach from Instance A
aws ec2 detach-network-interface --attachment-id "$ENI_ATTACH_ID" --region $AWS_REGION

# Wait until status returns to 'available'
aws ec2 wait network-interface-available --network-interface-ids "$SEC_ENI_ID" --region $AWS_REGION

# 2. Attach to Replacement Instance B in the SAME AZ (us-east-1a)
NEW_ATTACH_ID=$(aws ec2 attach-network-interface \
  --network-interface-id "$SEC_ENI_ID" \
  --instance-id "$EC2_B_ID" \
  --device-index 1 \
  --region $AWS_REGION \
  --query 'AttachmentId' \
  --output text)

echo "Failover complete! MAC & IP 10.10.11.50 active on $EC2_B_ID ($NEW_ATTACH_ID)"
```
- **What it does**: Transfers static private IPs (`10.10.11.50`, `10.10.11.51`), MAC address (`0e:1a:2b:3c:4d:5e`), EIPs, and SGs cleanly from Instance A to Instance B in seconds.

### Step 5: Inspect Lambda Hyperplane ENIs & Safe Cleanup
```bash
# Audit all Lambda Hyperplane ENIs in your VPC (useful for Day 3 VPC deletion errors!)
aws ec2 describe-network-interfaces \
  --filters "Name=vpc-id,Values=$VPC_ID" "Name=interface-type,Values=lambda" \
  --region $AWS_REGION \
  --query "NetworkInterfaces[*].{ID:NetworkInterfaceId,Subnet:SubnetId,SGs:Groups[*].GroupId,Desc:Description,Status:Status}" \
  --output table

# Clean up secondary ENI (detach first, wait 'available', then delete)
aws ec2 detach-network-interface --attachment-id "$NEW_ATTACH_ID" --region $AWS_REGION
aws ec2 wait network-interface-available --network-interface-ids "$SEC_ENI_ID" --region $AWS_REGION
aws ec2 delete-network-interface --network-interface-id "$SEC_ENI_ID" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**An ENI is a logical virtual network object inside a VPC subnet rather than an active compute process.** Standalone secondary ENIs exist continuously (`available` or `in-use`), while primary ENIs follow their parent EC2 instance's lifecycle:

| Lifecycle Action / Event | Primary ENI (`eth0` / `device-index 0`) | Secondary ENI (`eth1` / `device-index >= 1`) | AWS-Managed ENI (`lambda`, `nat_gateway`, `alb`) |
|---|---|---|---|
| **Create (`create-network-interface`)** | Auto-created at `run-instances` | `available` (unattached, static IP + MAC locked immediately) | Auto-created by AWS service Hyperplane/control plane |
| **Attach (`attach-network-interface`)** | Locked to instance permanently | `available` -> `attaching` -> `in-use` (same AZ only) | Managed internally by AWS service |
| **EC2 Stop / Start / Reboot** | Remains `in-use`; Private IP, MAC, and EIP survive; auto-assigned Public IP **released on Stop**! | Remains `in-use`; Private IP, MAC, and EIP survive | Independent of individual EC2 instances |
| **Detach (`detach-network-interface`)** | **Cannot detach** primary `eth0` from an EC2! | `in-use` -> `detaching` -> `available` (can reattach to another EC2 in same AZ) | Cannot manually detach via `detach-network-interface` (throws `AuthFailure`) |
| **EC2 Terminate** | **Auto-deleted** (`DeleteOnTermination=true` default) | **Detaches & survives (`available`)** (`DeleteOnTermination=false` default) | Persists until parent Lambda/NAT/ALB/Endpoint is deleted or unlinked |
| **Delete (`delete-network-interface`)** | Deleted automatically on EC2 termination | Must be `available` (detached) first; permanently releases Private IPs & MAC | Auto-cleaned by AWS (~20 mins for Lambda Hyperplane after unlinking!) |

---

## 7. Service-to-Service Integration

### Integration 1: AWS Lambda (VPC-Bound) -> Hyperplane ENI -> Private VPC Resources (WSC2024 Day 1!)
- **Source / Destination**: AWS Lambda (`Data-Ingestion-VPC`) -> Shared Hyperplane ENI -> DynamoDB (`FeedbackTable`) / RDS PostgreSQL / Private ALB.
- **Purpose**: Gives serverless Lambda functions private network access inside a VPC without sacrificing millisecond scaling or exhausting subnet CIDRs.
- **Prerequisites**:
  - Lambda Execution Role (`game-lambda-role` / `AWSLambdaVPCAccessExecutionRole`) MUST allow: `ec2:CreateNetworkInterface`, `ec2:DescribeNetworkInterfaces`, `ec2:DeleteNetworkInterface`, `ec2:AssignPrivateIpAddresses`, `ec2:UnassignPrivateIpAddresses`!
  - Private subnets (across >= 2 AZs) + Security Group (`Lambda-SG`).
- **Network Connectivity**: Lambda Hyperplane ENIs **never receive public IPs**. Route DynamoDB/S3 calls via **VPC Gateway Endpoints (`$0`)** or outbound internet APIs via a **NAT Gateway**.
- **CLI Commands**:
```bash
aws lambda update-function-configuration \
  --function-name ingest-feedback-fn \
  --vpc-config SubnetIds="$INGEST_SUB_A,$INGEST_SUB_B",SecurityGroupIds="$LAMBDA_SG_ID" \
  --region us-east-1
```
- **Troubleshooting**: If Lambda hangs timing out calling DynamoDB/Secrets Manager inside the VPC -> you placed Lambda in a VPC without adding a **DynamoDB/S3 Gateway Endpoint** or **NAT Gateway**! If deleting a VPC fails with `DependencyViolation` -> inspect `interface-type=lambda` ENIs; remove VPC config (`--vpc-config SubnetIds=[],SecurityGroupIds=[]`) on the Lambda first and wait for AWS to reap the Hyperplane ENI!

### Integration 2: Amazon ECS (`awsvpc` Task Mode) -> Dedicated Task ENIs -> Security Groups per Microservice
- **Source / Destination**: ECS Fargate Task / EC2 `awsvpc` Task -> Dedicated Task ENI -> ALB & RDS (`WSC2024 Day 2`).
- **Purpose**: Grants every individual ECS task/pod its own private IPv4 address and dedicated **Security Group**, enabling true least-privilege isolation (e.g., `RDS-SG` allows port `5432` strictly from `ECS-Task-SG`) and ALB `target-type=ip` registration.
- **Scale Limits**: On EC2 launch type, standard instances limit ENIs (`t3.micro` = 2 ENIs -> only 1 task unless **ENI Trunking** is enabled!). **AWS Fargate** provisions dedicated Hyperplane/task ENIs per task automatically without EC2 ENI limits!

### Integration 3: Elastic Network Interface <-> Security Groups & VPC Flow Logs
- **Source / Destination**: ENI (`eni-*`) -> Security Group Rules + VPC Flow Logs (`interface-id` telemetry).
- **Purpose**: Every packet entering or leaving an ENI is evaluated by its attached Security Group(s) and recorded in **VPC Flow Logs** tagged with the exact `interface-id` (`eni-0...`), allowing pinpoint packet-level audit per workload NIC.

### Service-to-Service Integration Architecture

```mermaid
flowchart LR
    Lambda["AWS Lambda (game-lambda-role)"]
    ECS["ECS Fargate Tasks (awsvpc Mode)"]
    ENI_HP["Shared Hyperplane ENI (Subnet + Lambda-SG)"]
    ENI_ECS["Dedicated Task ENI (Subnet + ECS-SG)"]
    VPCE["DynamoDB / S3 Gateway Endpoint"]
    RDS["Amazon RDS PostgreSQL (RDS-SG: Allow Lambda/ECS SG Only)"]
    FL["VPC Flow Logs (Per-ENI ACCEPT/REJECT Telemetry)"]

    Lambda -->|"1 ENI per Subnet+SG Tuple"| ENI_HP
    ECS -->|"1 ENI per Fargate Task"| ENI_ECS
    ENI_HP -->|"TCP 443 Private Backbone"| VPCE
    ENI_ECS -->|"TCP 5432 Least-Privilege SG Ref"| RDS
    ENI_HP -.->|"Hyperplane Out-of-Band Capture"| FL
    ENI_ECS -.->|"Hyperplane Out-of-Band Capture"| FL
```

---

## 8. Security and Encryption

- **Security Groups as Stateful ENI Firewalls**:
  - Because Security Groups bind directly to ENIs, follow strict **SG-to-SG referencing** rather than broad CIDRs (e.g., `App-ENI-SG` permits port `8080` strictly from `ALB-ENI-SG`; `RDS-ENI-SG` permits `5432` strictly from `App-ENI-SG`).
  - Remember: changing an ENI's Security Group takes effect dynamically within seconds without rebooting the EC2 instance!
- **`SourceDestCheck` Integrity**:
  - Leave `SourceDestCheck=true` (enabled) on all regular compute ENIs so AWS Nitro blocks IP spoofing (an ENI can only send/receive packets matching its own assigned IP addresses). Disable (`--no-source-dest-check`) **strictly** on dedicated NAT instances, virtual firewalls, or transit routers.
- **Encryption in Transit & At Rest**:
  - ENIs are network interfaces (they do not store data at rest), but traffic flowing between Nitro ENIs inside a VPC (`c5`, `m5`, `t3`, `c6i`, `m6i`, `m7g`) is automatically hardware-encrypted in transit by AWS Nitro!
  - Layer TLS 1.2/1.3 (`HTTPS`, `sslmode=require`) at the application/load-balancer level for end-to-end zero-trust encryption.
- **IAM & Policy Guardrails**:
  - Restrict `ec2:AttachNetworkInterface`, `ec2:ModifyNetworkInterfaceAttribute`, and `ec2:DisableSourceDestCheck` (actually `--no-source-dest-check`) in IAM policies so rogue identities cannot bypass Security Groups by swapping an unhardened SG onto a production ENI!
  - Remember: **Lambda Execution Roles** for VPC-bound Lambdas MUST carry `ec2:CreateNetworkInterface`, `ec2:DescribeNetworkInterfaces`, `ec2:DeleteNetworkInterface` (included in `AWSLambdaVPCAccessExecutionRole`), otherwise Lambda creation/invocation fails!

### Security Checklist
- **[Mandatory]** Attach least-privilege Security Groups to every ENI with **zero** `0.0.0.0/0` inbound TCP `22` rules (`WSC2024 C2`).
- **[Mandatory]** Keep `SourceDestCheck=true` enabled on all standard EC2 ENIs to prevent IP spoofing unless operating an explicit firewall/NAT appliance.
- **[Mandatory]** Enable **VPC Flow Logs (`ALL`)** so every ENI's accepted and rejected flows are logged for security auditing.
- **[Recommended]** Use dedicated secondary ENIs on separate subnets/SGs whenever compliance requires isolating management-plane traffic (`eth0`) from data-plane traffic (`eth1`).
- **[Recommended]** Set `DeleteOnTermination=false` on failover secondary ENIs so terminating an EC2 does not destroy the reserved MAC address and static private IP.
- **[Optional]** Restrict `ec2:ModifyNetworkInterfaceAttribute` via IAM permissions boundaries or SCPs to prevent unauthorized Security Group swaps on live ENIs.
- **[Competition-Specific]** Audit every ENI in `us-east-1` (`aws ec2 describe-network-interfaces`) during **WSC2024 Day 2** to confirm zero ENIs reference an SG with port `22` or unauthorized `0.0.0.0/0` ingress (`C2`: 2.00 marks!), and inspect Lambda `Hyperplane` ENIs (`interface-type=lambda`) before troubleshooting `DependencyViolation` on Day 3!

---

## 9. Monitoring

- **VPC Flow Logs (Primary Per-ENI Visibility)**:
  - Every Flow Log record contains the exact **`interface-id`** (`eni-0abc123...`), `srcaddr`, `dstaddr`, `srcport`, `dstport`, `packets`, `bytes`, and `action` (`ACCEPT` / `REJECT`).
  - CloudWatch Logs Insights query filtering a specific failing ENI:
    ```text
    fields @timestamp, interfaceId, srcAddr, dstAddr, dstPort, action
    | filter interfaceId = "eni-0abc1234def567890" and action = "REJECT"
    | sort @timestamp desc
    | limit 25
    ```
- **EC2 / ENA Driver Metrics (`ethtool -S eth0` inside Linux + CloudWatch Agent)**:
  - On Nitro instances, monitor **ENA hardware limits** (`bw_in_allowance_exceeded`, `bw_out_allowance_exceeded`, `pps_allowance_exceeded`, `conntrack_allowance_exceeded`, `linklocal_allowance_exceeded`)!
  - Why: Small EC2 instances (`t3.micro`) can drop packets silently when **packets-per-second (PPS)** or **conntrack connection-tracking** limits on the ENI's ENA driver are exceeded—even while CPU sits at 20%!
- **CloudWatch Alarms & SNS**:
  - Alarm on VPC Flow Log metric filter spikes (`REJECT` counts) or CloudWatch Agent ENA allowance drops -> notify via **Amazon SNS**.
- **AWS CloudTrail Auditing**:
  - Logs `CreateNetworkInterface`, `AttachNetworkInterface`, `DetachNetworkInterface`, `ModifyNetworkInterfaceAttribute` (alerts on Security Group swaps or `SourceDestCheck=false`), and `DeleteNetworkInterface`.

---

## 10. Verification

### AWS Console Verification
1. Open **EC2 -> Network & Security -> Network Interfaces** in `us-east-1`:
   - Confirm **Status** = `in-use` (attached to expected EC2 / Lambda / ECS / NAT) or `available` (standby secondary ENI).
   - Verify **Private IPv4 addresses**, **MAC address**, **Security groups**, **Subnet ID**, and **Source/dest. check** (`Enabled` for compute, `Disabled` only for routers/firewalls).
   - Open **Details** tab -> verify **Delete on instance termination** (`False` for failover secondary ENIs, `True` for primary `eth0`).
2. On the attached EC2 instance (**Details / Networking** tabs) -> confirm both `eth0` and `eth1` private IPs and SGs show cleanly.

### AWS CLI & Functional Verification Commands
```bash
# 1. Inspect secondary ENI details (status, MAC, private/public IPs, SGs, DeleteOnTermination)
aws ec2 describe-network-interfaces \
  --network-interface-ids "$SEC_ENI_ID" \
  --region us-east-1 \
  --query 'NetworkInterfaces[0].{Id:NetworkInterfaceId,Status:Status,Type:InterfaceType,PrivIP:PrivateIpAddress,SecIPs:PrivateIpAddresses[*].PrivateIpAddress,MAC:MacAddress,SGs:Groups[*].GroupId,SrcDstCheck:SourceDestCheck,Attach:Attachment.{Instance:InstanceId,Idx:DeviceIndex,DelOnTerm:DeleteOnTermination}}'

# 2. Audit ALL ENIs in a VPC by requester/interface type (find hidden Lambda/ALB/NAT ENIs!)
aws ec2 describe-network-interfaces \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --region us-east-1 \
  --query "NetworkInterfaces[*].{ID:NetworkInterfaceId,Type:InterfaceType,Status:Status,PrivIP:PrivateIpAddress,Subnet:SubnetId,Desc:Description}" \
  --output table

# 3. Functional Linux OS verification via SSM Session Manager:
ip addr show
ip route show
ip rule show
ethtool -S eth0 | grep allowance_exceeded
```
- **Healthy Expected Output**:
  - `Status: "in-use"`, `PrivIP: "10.10.11.50"`, `DelOnTerm: false` on failover secondary ENI.
  - Inside Linux, `ip addr show` shows both `eth0` and `eth1` UP with expected subnet private IPs, and all `ethtool -S` `allowance_exceeded` counters equal `0`.
- **Failure Indicators**:
  - `eth1` shows `DOWN` or missing IP -> OS network manager/`amazon-ec2-net-utils` didn't initialize DHCP on secondary NIC.
  - `conntrack_allowance_exceeded > 0` -> Instance Security Group connection-tracking table saturated (upgrade instance family/size!).

---

## 11. Troubleshooting

### Case 1: `DependencyViolation` When Deleting a Subnet, Security Group, or VPC Because of Hidden Lambda ENIs
- **Symptom**: `aws ec2 delete-subnet` or `delete-security-group` fails with `The subnet/group has dependencies and cannot be deleted`, even though zero EC2 instances or NAT Gateways exist.
- **Diagnosis**: A VPC-connected **AWS Lambda** function (or stopped ECS task / forgotten Interface VPC Endpoint) still holds a **Hyperplane ENI (`InterfaceType=lambda`)** bound to that subnet and Security Group.
- **Diagnostic Commands**:
```bash
aws ec2 describe-network-interfaces \
  --filters "Name=subnet-id,Values=$SUBNET_ID" \
  --region us-east-1 \
  --query "NetworkInterfaces[*].{ID:NetworkInterfaceId,Type:InterfaceType,Owner:OwnerId,Status:Status,Desc:Description,SGs:Groups[*].GroupId}" \
  --output table
```
- **Root Cause**: Lambda Hyperplane ENI remains `in-use` until every Lambda function version/alias referencing that `(Subnet, SG)` tuple removes its VPC config or is deleted (AWS then reaps the Hyperplane ENI asynchronously within ~5–20 minutes).
- **Fix**: Identify matching Lambda functions (`aws lambda list-functions --query "Functions[?VpcConfig.SubnetIds!=null]"`) -> update them (`--vpc-config SubnetIds=[],SecurityGroupIds=[]`) or delete unused functions -> wait for `describe-network-interfaces` to return empty -> retry `delete-subnet` / `delete-security-group`.
- **Verification**: Subnet and Security Group delete cleanly with exit code `0`.

### Case 2: Secondary ENI (`eth1`) Ping / TCP Traffic Connects Inbound But Never Replies (Asymmetric Routing)
- **Symptom**: Traffic sent to primary `eth0` works, and `tcpdump -i eth1` shows inbound SYN packets arriving on `eth1`, yet clients connecting to `eth1`'s IP/EIP time out!
- **Diagnosis**: Linux kernel sends reply SYN-ACK packets out of `eth0`'s default gateway instead of `eth1`, or reverse-path filtering (`rp_filter`) drops packets due to asymmetric routing.
- **Diagnostic Commands**:
```bash
# Inside EC2 SSM shell:
ip addr show
ip route show table all
sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.eth1.rp_filter
```
- **Root Cause**: Two NICs in the same subnet/VPC share one main routing table (`default via <GW> dev eth0`) unless policy-based routing rules direct traffic sourced from `eth1`'s IP back out `eth1` (or `amazon-ec2-net-utils` is missing on older custom Linux builds).
- **Fix**: On AL2/AL2023 ensure `amazon-ec2-net-utils` (`ec2-net-utils`) is installed and `systemctl restart systemd-networkd` (or configure `ip rule add from <ETH1_IP>/32 table 100` + `ip route add default via <SUBNET_GW> dev eth1 table 100` + set `rp_filter=2` loose mode).
- **Verification**: `curl --interface eth1 https://checkip.amazonaws.com` and inbound TCP tests to `eth1` succeed deterministically.

### Case 3: `InsufficientFreeAddressesInSubnet` When Attaching ENIs or Scaling Lambda / ECS Tasks
- **Symptom**: Launching EC2, scaling ECS `awsvpc` tasks, or attaching secondary ENIs fails with `Not enough free IP addresses in subnet`.
- **Diagnosis**: Small `/28` or `/27` subnet exhausted available IPs (`5` IPs in every AWS subnet are reserved by AWS: `.0`, `.1`, `.2`, `.3`, and `.255`!).
- **Diagnostic Commands**:
```bash
aws ec2 describe-subnets --subnet-ids "$SUBNET_ID" --region us-east-1 --query 'Subnets[0].{Cidr:CidrBlock,AvailableIPs:AvailableIpAddressCount}'
aws ec2 describe-network-interfaces --filters "Name=subnet-id,Values=$SUBNET_ID" --query 'length(NetworkInterfaces)' --region us-east-1
```
- **Root Cause**: AWS reserves 5 IPs per subnet, and `awsvpc` ECS tasks / secondary IPs / ALB nodes consume 1+ IP per ENI. (Note: Lambda **Hyperplane ENIs** prevent this for Lambda by sharing 1 ENI per `(Subnet, SG)` tuple!)
- **Fix**: Create a larger private subnet (`/24` = 251 usable IPs) in the same AZ (adding a secondary VPC CIDR if needed) and migrate workloads/ECS services into the larger subnet.
- **Verification**: `AvailableIpAddressCount` shows ample capacity and new ENIs/tasks attach immediately.

### Case 4: `AttachmentLimitExceeded` When Attaching a Secondary ENI to `t3.micro`
- **Symptom**: `aws ec2 attach-network-interface` fails with `Instance 'i-xxx' already has maximum number of network interfaces attached`.
- **Diagnosis**: `t3.micro` allows at most **2 ENIs** total (`eth0` + `eth1`); attempting to attach a 3rd ENI fails.
- **Diagnostic Commands**:
```bash
aws ec2 describe-instances --instance-ids "$EC2_A_ID" --region us-east-1 --query 'Reservations[0].Instances[0].{Type:InstanceType,AttachedENIs:length(NetworkInterfaces)}'
aws ec2 describe-instance-types --instance-types t3.micro --region us-east-1 --query 'InstanceTypes[0].NetworkInfo.MaximumNetworkInterfaces'
```
- **Root Cause**: Attempting to attach more ENIs than the EC2 instance size supports (`2` on `t3.micro`, `3` on `t3.small`/`m6i.large`, `4` on `m6i.xlarge`, `8` on `m6i.4xlarge`).
- **Fix**: Either bind multiple **secondary private IPs** onto an existing ENI (`assign-private-ip-addresses`) instead of adding another ENI, OR Stop -> resize instance to a larger size (`t3.small` = 3 ENIs) -> Start.
- **Verification**: `attach-network-interface` returns `AttachmentId` cleanly.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Billing Traps
- **ENI Base Cost**: **`$0.00/hour`** for creating, holding, or attaching Elastic Network Interfaces!
- **Secondary Private IPv4s**: **`$0.00/hour`** (internal RFC 1918 VPC addresses are free).
- **Hidden Billing Traps Associated with ENIs**:
  1. **Elastic IPs on ENIs**: Any Elastic IP (`eipalloc-*`) bound to an ENI (OR left unattached in your account!) costs **`$0.005/hour` (`~$3.65/mo`)** under current AWS Public IPv4 pricing!
  2. **Interface VPC Endpoint ENIs (`PrivateLink`)**: While the ENI primitive itself is free, an Interface Endpoint bills **`~$0.01/hour` per AZ ENI** + `$0.01/GB` processed.
  3. **NAT Gateway ENIs**: Billed via the parent NAT Gateway (`~$0.045/hour` + `$0.045/GB`).

### Cost Optimization Best Practices
- Clean up orphaned `available` (detached) secondary ENIs holding Elastic IPs (`disassociate-address` + `release-address` + `delete-network-interface`).
- Leverage **Lambda Hyperplane ENI sharing** by reusing the same private subnets and Security Groups across Lambda functions where security boundaries match, minimizing Interface/IP footprint.
- Prefer **Gateway Endpoints (`$0`)** for S3 and DynamoDB instead of NAT Gateways (`$0.045/hr`) for VPC-bound Lambda/EC2 ENIs.

### Safe Dependency-Ordered Cleanup Script
```bash
export AWS_REGION="us-east-1"

# 1. List orphaned detached ('available') ENIs in us-east-1
aws ec2 describe-network-interfaces --filters "Name=status,Values=available" --region $AWS_REGION \
  --query "NetworkInterfaces[*].{ID:NetworkInterfaceId,IP:PrivateIpAddress,EIP:Association.AllocationId,Name:Tags[?Key=='Name']|[0].Value}" --output table

# 2. Disassociate any Elastic IP first, detach if in-use, then delete ENI
# aws ec2 disassociate-address --association-id "$EIP_ASSOC_ID" --region $AWS_REGION
# aws ec2 release-address --allocation-id "$EIP_ALLOC_ID" --region $AWS_REGION
# aws ec2 detach-network-interface --attachment-id "$ENI_ATTACH_ID" --region $AWS_REGION
# aws ec2 wait network-interface-available --network-interface-ids "$SEC_ENI_ID" --region $AWS_REGION
aws ec2 delete-network-interface --network-interface-id "$SEC_ENI_ID" --region $AWS_REGION
```

---

## 13. Competition Quick Notes

- **Security Groups Attach to ENIs (Not Instances Directly!)**: When auditing `WSC2024 C2` ("No SSH `22`", "No `0.0.0.0/0`"), inspect **ALL ENIs** via `describe-network-interfaces`—a forgotten secondary ENI or Lambda/ALB ENI carrying a permissive SG still triggers automated deductions!
- **Lambda in VPC = Hyperplane ENI = NO Public IP**: In **WSC2024 Day 1**, binding the single ingestion Lambda to `Data-Ingestion-VPC` drops its public internet access immediately. Always attach a **DynamoDB VPC Gateway Endpoint** to the Lambda subnets' Route Table so `FeedbackTable` writes succeed over the private AWS backbone!
- **Primary `eth0` vs Secondary `eth1` Rule**:
  - Cannot detach `eth0` (`device-index 0`).
  - Secondary ENI preserves **MAC address + static Private IPv4 + EIP + SGs** across EC2 replacement in the **same AZ** (`DeleteOnTermination=false` by default).
- **`SourceDestCheck` Trap**: Leave `true` for normal EC2/Lambda ENIs; disable (`--no-source-dest-check`) **only** for NAT instances, routers, or firewall appliances!
- **60-Second Rapid CLI Verification One-Liner**:
```bash
aws ec2 describe-network-interfaces --region us-east-1 --query "NetworkInterfaces[*].{ID:NetworkInterfaceId,Type:InterfaceType,Status:Status,PrivIP:PrivateIpAddress,PubIP:Association.PublicIp,MAC:MacAddress,SGs:Groups[*].GroupName,Instance:Attachment.InstanceId}" --output table
```
- **Pre-Submission Checklist**:
  - [ ] All ENIs placed in `us-east-1` inside intentional private/public subnets
  - [ ] Zero ENIs attached to Security Groups allowing inbound TCP `22` or unauthorized `0.0.0.0/0` (`WSC2024 C2`)
  - [ ] VPC-bound Lambda ENIs (`InterfaceType=lambda`) sit in private subnets with **S3/DynamoDB Gateway Endpoints** or **NAT Gateway** routing
  - [ ] Any failover secondary ENIs have `DeleteOnTermination=false` and explicit tags (`Name`, `env`, `owner`)
  - [ ] Zero orphaned `available` ENIs holding billed Elastic IPs (`Cost Ratio [CR] <= 1.0`)

---

## 14. Official References

- [Elastic network interfaces (ENIs) — Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html)
- [VPC networking for AWS Lambda (Hyperplane ENIs)](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [Network interface limits per EC2 instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#AvailableIpPerENI)
- [Monitor ENA network performance metrics on EC2 Linux](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-network-performance-ena.html)
- [AWS CLI v2 `create-network-interface` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-network-interface.html)
- [AWS CLI v2 `attach-network-interface` Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/attach-network-interface.html)

---
**Related Docs**: [Amazon EC2](./amazon-ec2.md) | [Amazon EBS](./amazon-ebs.md) | [Security Groups](../02-Networking/security-groups.md) | [Elastic IP](../02-Networking/elastic-ip.md) | [VPC Endpoints](../02-Networking/vpc-endpoints.md)
