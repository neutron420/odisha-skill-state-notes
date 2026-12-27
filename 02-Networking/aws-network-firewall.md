# AWS Network Firewall

## 1. Introduction
**AWS Network Firewall** is a managed, stateful, Layer 3–7 network firewall and intrusion detection/prevention service (IDS/IPS) for Amazon VPCs. Powered behind the scenes by **AWS Gateway Load Balancer (GWLB)** endpoints (`vpce-...` of type `GatewayLoadBalancer`), it inspects north-south (internet ingress/egress), east-west (VPC-to-VPC via Transit Gateway), and hybrid traffic inline without managing virtual firewall EC2 appliances, scaling horizontally up to tens of Gbps automatically.

### Real-World & Competition Examples
- **Centralized Multi-VPC Egress Inspection (`WSC2024 Day 3 Challenge 9` — "Centralize Your Network Egress")**: **ABC Company** operates distributed department VPCs with sensitive workloads. You build a **Centralized Egress Inspection VPC** connected via [AWS Transit Gateway](./aws-transit-gateway.md) where all outbound internet traffic (`0.0.0.0/0`) from every Spoke VPC routes through **AWS Network Firewall** before NAT Gateway / Internet Gateway egress—blocking unauthorized outbound domains/IPs and logging all flows (`2.00 marks` with `0 clues`).
- **TLS SNI & HTTP Host Domain Filtering**: Blocking outbound data exfiltration from compromised private EC2 instances by permitting only `*.amazonaws.com`, `*.ubuntu.com`, or corporate package mirrors (`HTTP_HOST` / `TLS_SNI` allowlists) while dropping all other outbound traffic.
- **Suricata IPS Threat Signatures**: Dropping known malicious payload patterns, C2 beacon user-agents, or anomalous ICMP/port scans inline using Suricata-compatible stateful rules.

### Advantages vs. Disadvantages
| Dimension | Advantages | Disadvantages / Limitations |
|---|---|---|
| **Operations & Scaling** | Fully managed, auto-scales per AZ, zero EC2 patching or HA clustering scripts required. | Hourly endpoint cost (`$0.395/hr` per AZ endpoint = `~$288/mo` per AZ!) + `$0.065/GB` data inspection—expensive if deployed in unused AZs or unused VPCs! |
| **Inspection Depth** | Supports **Stateless 5-tuple** fast filtering + **Stateful Suricata L7 IDS/IPS**, domain allow/deny lists (`HTTP_HOST`, `TLS_SNI`), and TLS inspection. | **Route-table asymmetric routing traps**: misconfigured Public Subnet return routes or missing **TGW Appliance Mode** break stateful inspection immediately! |
| **Visibility** | Emits granular **`ALERT`**, **`FLOW`**, and **`TLS`** logs directly to CloudWatch Logs, S3, or Kinesis Firehose. | Does not inspect intra-subnet traffic directly unless subnet routes are explicitly directed through `vpce-...` (and never intercepts VPC `local` traffic inside the same subnet). |

### When to Use vs. When NOT to Use
- **Use AWS Network Firewall when**:
  - You must inspect and filter outbound/east-west traffic across multiple VPCs via a **Centralized Egress / Inspection VPC** (`WSC2024 Day 3 Challenge 9`), enforce **L7 domain/SNI filtering**, or apply **Suricata IPS rules**.
- **Do NOT use AWS Network Firewall when**:
  - You only need L7 HTTP/HTTPS **inbound web application protection** (OWASP Top 10 / SQLi / XSS) in front of CloudFront/ALB/API Gateway—use **AWS WAF** instead (much cheaper and built for HTTP payloads!).
  - You only need simple L3/L4 port allowlisting inside a VPC—use **Security Groups** and **Network ACLs** (`$0.00`).

---

## 2. Architecture

### Centralized Egress VPC Pattern (`WSC2024 Day 3 Challenge 9`)
In a centralized egress architecture, **Spoke VPCs** have **no Internet Gateways and no NAT Gateways**—all outbound `0.0.0.0/0` traffic goes to Transit Gateway (`tgw-...`), enters the **Centralized Egress VPC**, passes through the **AWS Network Firewall Endpoint (`vpce-...`)**, reaches the **NAT Gateway** in the Public Subnet, and exits via the **Internet Gateway**. On the return path, packets MUST traverse the **exact same AZ Firewall Endpoint** before returning through TGW!

```mermaid
flowchart LR
    subgraph Spoke["Department Spoke VPCs (10.1.0.0/16, 10.2.0.0/16)"]
        App["Private App (10.1.11.10)"]
        SpokeRT["Spoke RT: 0.0.0.0/0 -> tgw-hub"]
    end

    subgraph TGW["Transit Gateway (ApplianceModeSupport=enable on Egress Attach!)"]
        SpokeTGWRT["TGW-Spoke-RT: 0.0.0.0/0 -> Egress-Attach"]
        EgressTGWRT["TGW-Egress-RT: 10.0.0.0/8 -> Spoke-Attaches"]
    end

    subgraph EgressVPC["Centralized Egress Inspection VPC (10.100.0.0/16 - Per AZ)"]
        TGWSub["TGW Subnet: RT 0.0.0.0/0 -> vpce-fw-az"]
        FWSub["Firewall Subnet (GWLB EP vpce-fw-az): RT 0.0.0.0/0 -> nat-az & 10.0.0.0/8 -> tgw-hub"]
        PubSub["Public Subnet (NAT GW + IGW): RT 0.0.0.0/0 -> igw & 10.0.0.0/8 -> vpce-fw-az"]
    end

    Internet["Public Internet"]

    App --> SpokeRT --> SpokeTGWRT -->|"Outbound"| TGWSub
    TGWSub -->|"1. Inspect Outbound"| FWSub
    FWSub -->|"2. SNAT at NAT GW"| PubSub -->|"3. Egress"| Internet
    Internet -->|"4. Return to NAT EIP"| PubSub
    PubSub -->|"5. CRITICAL Return Route -> vpce-fw-az!"| FWSub
    FWSub -->|"6. Stateful Match -> tgw-hub"| EgressTGWRT --> App
```

### Why Both Symmetries Are Mandatory (Asymmetric Routing Prevention)
1. **Per-AZ Route Tables Inside Egress VPC**: Never share one route table across AZ-a and AZ-b for TGW/Firewall/Public subnets! AZ-a's TGW subnet MUST route `0.0.0.0/0 -> vpce-fw-az1a`, AZ-a's Firewall subnet MUST route `0.0.0.0/0 -> nat-az1a`, and AZ-a's Public subnet MUST route `<Spoke_Supernet> -> vpce-fw-az1a`!
2. **Public Subnet Return Route (`<Spoke_Supernet> -> vpce-fw-az`)**: Because NAT Gateway performs SNAT outbound (`10.1.11.10 -> <NAT_EIP>`) and DNAT inbound (`<NAT_EIP> -> 10.1.11.10`), the NAT Gateway sits in the Public Subnet and looks up `10.1.11.10` in the **Public Subnet's Route Table**. Without an explicit route `<Spoke_CIDR> -> vpce-fw-az`, packets bypass the firewall or hit `0.0.0.0/0 -> igw` and drop!
3. **TGW Appliance Mode (`ApplianceModeSupport=enable`)**: Without Appliance Mode, a cross-AZ flow (e.g., Spoke AZ-b -> Egress AZ-a -> NAT -> return via Egress AZ-b) breaks stateful inspection because AZ-b's firewall endpoint has never seen the TCP `SYN` packet!

### Rule Engine Evaluation Order
1. **Stateless Engine (First Gate)**: Evaluates individual packets by 5-tuple (Source/Dest IP, Port, Protocol) in priority order (`1`, `2`, ...). Actions:
   - `aws:pass` (allow immediately, **skips** stateful inspection!)
   - `aws:drop` (drop immediately)
   - `aws:forward_to_sfe` (hand packet to the **Stateful Firewall Engine** — *most common default action!*)
2. **Stateful Engine (Suricata IPS)**: Evaluates flows (`5-tuple`, `HTTP_HOST`, `TLS_SNI`, Suricata rules) using either:
   - **`DEFAULT_ACTION_ORDER`**: Runs `pass` rules first, then `drop`/`reject`, then `alert`.
   - **`STRICT_ORDER`** *(Recommended for predictability!)*: Evaluates stateful rule groups strictly by numeric priority order (`1..N`) and rules inside each group in top-to-bottom order.

---

## 3. Prerequisites
- **AWS Account & Role**: `us-east-1` (`LabRole`, `HengHaTeamRole`, or IAM network security admin).
- **Required IAM Permissions**:
  - `network-firewall:CreateRuleGroup`, `CreateFirewallPolicy`, `CreateFirewall`, `UpdateLoggingConfiguration`, `DescribeFirewall`, `DeleteFirewall`
  - `ec2:CreateVpc`, `CreateSubnet`, `CreateRouteTable`, `CreateRoute`, `ReplaceRoute`, `CreateNatGateway`, `CreateInternetGateway`, `CreateTransitGateway*`
  - `logs:CreateLogGroup`, `logs:CreateLogDelivery` (or `s3:PutBucketPolicy` for Firewall S3 logs).
- **Dependent AWS Resources**:
  - **Centralized Egress VPC** (e.g., `10.100.0.0/16`) with **3 dedicated subnet tiers per AZ**: TGW subnets (`/28`), Firewall subnets (`/28`), Public NAT/IGW subnets (`/24`).
  - **Internet Gateway** attached to Egress VPC + **NAT Gateway(s)** in Public Subnet(s).
  - **Transit Gateway** with `ApplianceModeSupport=enable` on the Egress VPC attachment.
- **Local Tools**: AWS CLI v2, `jq`, SSM Session Manager plugin (for testing inside Spoke VPCs).

---

## 4. AWS Console: Complete Implementation

### Step 1: Create a Stateful Rule Group (Domain Allowlist + Suricata IPS)
1. Open the AWS Console in **US East (N. Virginia) `us-east-1`**.
2. Search **VPC** -> scroll down the left sidebar to **Network Firewall** -> click **Network Firewall rule groups** -> **Create Network Firewall rule group**.
3. Configure:
   - **Rule group type**: **Stateful rule group**.
   - **Name**: `egress-domain-allowlist-rg`.
   - **Capacity**: `100` *(Static ceiling assigned at creation—cannot be changed later! Reserve headroom).*
   - **Stateful rule group options**: Choose **Domain list** *(or **Suricata compatible rule string** for custom L7/IP/port rules)*.
   - **Rule evaluation order**: Select **Strict** *(Recommended: matches `STRICT_ORDER` policies).*
   - **Domain name source**: Enter allowed domains, e.g., `.amazonaws.com`, `.amazon.com`, `.ubuntu.com` (leading dot matches subdomains!).
   - **Protocols**: Check **HTTP** and **TLS** (`SNI`).
   - **Action**: **Allow** *(generates Suricata allow rules for listed domains; combine with a `Drop established` / `Alert` strict rule or `Strict` default drop policy!)*.
4. Click **Create stateful rule group**.

### Step 2: Create a Firewall Policy
1. In the VPC left sidebar under **Network Firewall**, click **Firewall policies** -> **Create firewall policy**.
2. Configure:
   - **Name**: `central-egress-policy`.
   - **Stateless default actions -> How to handle packets that don't match stateless rules**: Select **Forward to stateful rule groups** (`aws:forward_to_sfe`) for both full packets and fragmented packets. *(Why: Guarantees all traffic passes into the stateful L7/Suricata engine!)*
   - **Stateful rule order**: Select **Strict** (`STRICT_ORDER`).
   - **Default actions (Strict order)**: Check **Drop established** (or **Drop all** depending on strictness—`Drop established` drops non-allowed established flows once 3-way handshake completes so L7 SNI/HTTP Host can still be inspected during the handshake!).
   - **Stateful rule groups**: Click **Add rule groups -> Add unmanaged rule groups** -> attach `egress-domain-allowlist-rg` (priority `10`).
3. Click **Create firewall policy**.

### Step 3: Create the AWS Network Firewall
1. Click **Firewalls -> Create firewall**.
2. Configure:
   - **Name**: `central-egress-fw`.
   - **VPC**: Select **Centralized Egress VPC** (`10.100.0.0/16`).
   - **Availability Zones & Subnets**: Select **each AZ** (`us-east-1a`, `us-east-1b`) and choose the dedicated **Firewall Subnets** (`10.100.11.0/28`, `10.100.12.0/28`)—NEVER pick the Public NAT subnet or TGW subnet!
   - **Firewall policy**: Associate existing policy -> select `central-egress-policy`.
   - **Delete protection**: **Checked** *(Recommended for production/competition reliability)*.
   - **Tags**: `Name = central-egress-fw`, `env = wsc2024`.
3. Click **Create firewall** (takes **3–5 minutes** to provision GWLB endpoints).
4. Once **Status = Ready**, click **Firewall details** -> note each AZ's generated **Endpoint ID (`vpce-...`)**!

### Step 4: Configure Firewall Logging (`ALERT` + `FLOW`)
1. Open `central-egress-fw` -> **Firewall details** tab -> **Logging -> Edit**.
2. Enable **Flow logs** AND **Alert logs** -> select **CloudWatch log group** (e.g., `/aws/network-firewall/flow` and `/aws/network-firewall/alert`) or **S3** -> **Save**.

### Step 5: Wire Symmetric Egress VPC Route Tables & TGW Appliance Mode
1. **Per-AZ TGW Subnet Route Tables** (`Egress-TGW-RT-1a` / `-1b`):
   - `0.0.0.0/0` -> **Gateway Load Balancer Endpoint** -> `vpce-<fw-az1a>` (in `1a` RT) and `vpce-<fw-az1b>` (in `1b` RT).
2. **Per-AZ Firewall Subnet Route Tables** (`Egress-FW-RT-1a` / `-1b`):
   - `0.0.0.0/0` -> **NAT Gateway** -> `nat-<az1a>` (in `1a` RT) and `nat-<az1b>` (in `1b` RT).
   - `<Spoke_Supernet>` (e.g., `10.0.0.0/8` or individual Spoke CIDRs `10.1.0.0/16`, `10.2.0.0/16`) -> **Transit Gateway** -> `tgw-...`.
3. **Per-AZ Public Subnet Route Tables** (`Egress-Pub-RT-1a` / `-1b`):
   - `0.0.0.0/0` -> **Internet Gateway** -> `igw-...`.
   - **`<Spoke_Supernet>` (`10.1.0.0/16`, `10.2.0.0/16`) -> Gateway Load Balancer Endpoint -> `vpce-<fw-az1a>` / `vpce-<fw-az1b>`** *(CRITICAL return route!)*.
4. **TGW Attachment**: Open **Transit gateway attachments** -> select Egress VPC attachment -> **Actions -> Modify** -> ensure **Appliance mode support = Enabled**.

---

## 5. AWS CLI: Complete Implementation

### Set Region Context
```bash
export AWS_REGION="us-east-1"
aws sts get-caller-identity --region $AWS_REGION
```

### 1. Create a Stateful Suricata Rule Group (`STRICT_ORDER` Allowlist + Explicit Drop)
Create `suricata-egress.json`:
```json
{
  "StatefulRuleOptions": {
    "RuleOrder": "STRICT_ORDER"
  },
  "RulesSource": {
    "RulesString": "pass tls any any -> any any (tls.sni; content:\".amazonaws.com\"; endswith; msg:\"Allow AWS TLS SNI\"; sid:1001; rev:1;)\npass http any any -> any any (http.host; content:\".amazonaws.com\"; endswith; msg:\"Allow AWS HTTP\"; sid:1002; rev:1;)\npass icmp any any -> any any (msg:\"Allow diagnostic ICMP\"; sid:1003; rev:1;)\ndrop tcp any any -> any any (msg:\"Drop unauthorized outbound TCP\"; sid:1999; rev:1;)\n"
  }
}
```
```bash
RG_STATEFUL_ARN=$(aws network-firewall create-rule-group \
  --rule-group-name central-egress-suricata-rg \
  --type STATEFUL \
  --capacity 100 \
  --rule-group file://suricata-egress.json \
  --tags Key=Name,Value=central-egress-suricata-rg Key=env,Value=wsc2024 \
  --region $AWS_REGION \
  --query 'RuleGroupResponse.RuleGroupArn' --output text)

echo "Stateful Rule Group ARN: $RG_STATEFUL_ARN"
```
- **What it does**: Creates a Suricata stateful rule group using `STRICT_ORDER` that inspects TLS SNI / HTTP Host headers and drops unauthorized outbound TCP flows.
- **Note**: In `STRICT_ORDER`, Suricata rules execute in exact order (`pass` first, `drop` fallback, or use `alert` + `drop established` at the policy level so TLS ClientHello/ServerHello completes before SNI inspection drops unauthorized domains!).

### 2. Create Firewall Policy Forwarding Stateless Traffic to Stateful Engine
Create `fw-policy.json` (replace `<RG_STATEFUL_ARN>`):
```json
{
  "StatelessDefaultActions": ["aws:forward_to_sfe"],
  "StatelessFragmentDefaultActions": ["aws:forward_to_sfe"],
  "StatefulEngineOptions": {
    "RuleOrder": "STRICT_ORDER",
    "StreamExceptionPolicy": "DROP"
  },
  "StatefulDefaultActions": ["aws:alert_established"],
  "StatefulRuleGroupReferences": [
    {
      "Priority": 10,
      "ResourceArn": "<RG_STATEFUL_ARN>"
    }
  ]
}
```
```bash
sed "s|<RG_STATEFUL_ARN>|$RG_STATEFUL_ARN|g" fw-policy.json > fw-policy-final.json

FW_POLICY_ARN=$(aws network-firewall create-firewall-policy \
  --firewall-policy-name central-egress-policy \
  --firewall-policy file://fw-policy-final.json \
  --tags Key=Name,Value=central-egress-policy \
  --region $AWS_REGION \
  --query 'FirewallPolicyResponse.FirewallPolicyArn' --output text)

echo "Firewall Policy ARN: $FW_POLICY_ARN"
```
- **Parameters**:
  - `StatelessDefaultActions: ["aws:forward_to_sfe"]`: Sends every packet to the Stateful Firewall Engine.
  - `StreamExceptionPolicy: "DROP"`: Drops packets belonging to mid-stream/asymmetric flows that missed TCP handshake (forces strict symmetric safety).

### 3. Deploy AWS Network Firewall into Dedicated Firewall Subnets & Wait Until Ready
```bash
FW_ARN=$(aws network-firewall create-firewall \
  --firewall-name central-egress-fw \
  --firewall-policy-arn $FW_POLICY_ARN \
  --vpc-id $EGRESS_VPC_ID \
  --subnet-mappings SubnetId=$FW_SUBNET_A SubnetId=$FW_SUBNET_B \
  --delete-protection \
  --tags Key=Name,Value=central-egress-fw Key=env,Value=wsc2024 \
  --region $AWS_REGION \
  --query 'Firewall.FirewallArn' --output text)

echo "Provisioning Firewall (3-5 mins): $FW_ARN"
while [ "$(aws network-firewall describe-firewall --firewall-arn $FW_ARN --region $AWS_REGION --query 'FirewallStatus.Status' --output text)" != "READY" ]; do
  sleep 15
done

# Extract exact per-AZ GWLB Endpoint IDs (vpce-...)!
FW_VPCE_A=$(aws network-firewall describe-firewall --firewall-arn $FW_ARN --region $AWS_REGION \
  --query "FirewallStatus.SyncStates.\`us-east-1a\`.Attachment.EndpointId" --output text)
FW_VPCE_B=$(aws network-firewall describe-firewall --firewall-arn $FW_ARN --region $AWS_REGION \
  --query "FirewallStatus.SyncStates.\`us-east-1b\`.Attachment.EndpointId" --output text)

echo "FW Endpoint AZ-1a: $FW_VPCE_A | AZ-1b: $FW_VPCE_B"
```
- **Captured Variables**: `<FW_ARN>`, `<FW_VPCE_A>`, `<FW_VPCE_B>` (`vpce-...`).

### 4. Program Symmetric Routes in Egress VPC & Enable TGW Appliance Mode
```bash
# 1. Ensure TGW Egress Attachment uses Appliance Mode!
aws ec2 modify-transit-gateway-vpc-attachment \
  --transit-gateway-attachment-id $EGRESS_TGW_ATTACH_ID \
  --options ApplianceModeSupport=enable --region $AWS_REGION

# 2. TGW Subnets -> Firewall Endpoints (per AZ)
aws ec2 create-route --route-table-id $EGRESS_TGW_RT_A --destination-cidr-block 0.0.0.0/0 --vpc-endpoint-id $FW_VPCE_A --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_TGW_RT_B --destination-cidr-block 0.0.0.0/0 --vpc-endpoint-id $FW_VPCE_B --region $AWS_REGION

# 3. Firewall Subnets -> NAT Gateways (outbound) AND Spoke CIDRs -> TGW (return)
aws ec2 create-route --route-table-id $EGRESS_FW_RT_A --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_A --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_FW_RT_B --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_B --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_FW_RT_A --destination-cidr-block $SPOKE_CIDR_1 --transit-gateway-id $TGW_ID --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_FW_RT_B --destination-cidr-block $SPOKE_CIDR_1 --transit-gateway-id $TGW_ID --region $AWS_REGION

# 4. Public Subnets -> IGW (outbound) AND CRITICAL RETURN ROUTE: Spoke CIDRs -> Firewall Endpoints!
aws ec2 create-route --route-table-id $EGRESS_PUB_RT_A --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_PUB_RT_B --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_PUB_RT_A --destination-cidr-block $SPOKE_CIDR_1 --vpc-endpoint-id $FW_VPCE_A --region $AWS_REGION
aws ec2 create-route --route-table-id $EGRESS_PUB_RT_B --destination-cidr-block $SPOKE_CIDR_1 --vpc-endpoint-id $FW_VPCE_B --region $AWS_REGION
```

### 5. Enable `FLOW` and `ALERT` Logging to CloudWatch Logs
```bash
aws logs create-log-group --log-group-name /aws/network-firewall/flow --region $AWS_REGION
aws logs create-log-group --log-group-name /aws/network-firewall/alert --region $AWS_REGION

# Note: update-logging-configuration adds/removes one log destination per call when building incrementally!
aws network-firewall update-logging-configuration --firewall-arn $FW_ARN --region $AWS_REGION \
  --logging-configuration '{"LogDestinationConfigs":[{"LogType":"FLOW","LogDestinationType":"CloudWatchLogs","LogDestination":{"logGroup":"/aws/network-firewall/flow"}}]}'

aws network-firewall update-logging-configuration --firewall-arn $FW_ARN --region $AWS_REGION \
  --logging-configuration '{"LogDestinationConfigs":[{"LogType":"FLOW","LogDestinationType":"CloudWatchLogs","LogDestination":{"logGroup":"/aws/network-firewall/flow"}},{"LogType":"ALERT","LogDestinationType":"CloudWatchLogs","LogDestination":{"logGroup":"/aws/network-firewall/alert"}}]}'
```
- **Why two calls?** AWS Network Firewall `update-logging-configuration` replaces the full list, and adding >1 config at once from an empty state is rejected by the API (`InvalidRequestException: You can only add or remove one LogDestinationConfig at a time`)—so add `FLOW` first, then pass `[FLOW, ALERT]` on the second call!

### 6. Cleanup (Dependency Order)
```bash
# 1. Remove route table references pointing to $FW_VPCE_A / $FW_VPCE_B first!
aws ec2 delete-route --route-table-id $EGRESS_TGW_RT_A --destination-cidr-block 0.0.0.0/0 --region $AWS_REGION
aws ec2 delete-route --route-table-id $EGRESS_PUB_RT_A --destination-cidr-block $SPOKE_CIDR_1 --region $AWS_REGION
# (Repeat for AZ-B)

# 2. Disable delete protection and delete firewall
aws network-firewall update-firewall-delete-protection --firewall-arn $FW_ARN --no-delete-protection --region $AWS_REGION
aws network-firewall delete-firewall --firewall-arn $FW_ARN --region $AWS_REGION
# Wait until deleted before deleting Firewall Policy and Rule Groups:
aws network-firewall delete-firewall-policy --firewall-policy-arn $FW_POLICY_ARN --region $AWS_REGION
aws network-firewall delete-rule-group --rule-group-arn $RG_STATEFUL_ARN --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle
AWS Network Firewall is a **continuously running managed inspection appliance**—you **cannot pause or stop** billing via a "Stop" state while endpoints remain attached.

| Lifecycle State | Trigger | Operational Impact |
|---|---|---|
| `PROVISIONING` | `create-firewall` or adding new AZ subnets | Takes ~3–5 minutes to spin up GWLB endpoints (`vpce-...`) in each Firewall Subnet. |
| `READY` | Provisioning and policy sync complete (`SyncStates` = `IN_SYNC`) | Actively inspects all routed traffic; policy/rule updates apply dynamically via `UpdateToken` without dropping healthy endpoints. |
| `DELETING` | `delete-firewall` (only after `--no-delete-protection` AND removing VPC route references? *Note: AWS blocks deletion or leaves blackholes if routes remain—always remove routes cleanly first!*). | Tears down GWLB endpoints and stops hourly `$0.395/hr/AZ` charges. |

**Bypass / Disable Inspection Temporarily**: To bypass inspection during emergency debugging without deleting the firewall, temporarily replace `0.0.0.0/0` in the TGW Subnet RT (`vpce-fw` -> `nat-gw`) and Public Subnet RT (`<Spoke_CIDR>` -> `tgw`), OR temporarily attach a `pass` rule in the policy. Never leave bypass active in production/competition scoring!

---

## 7. Service-to-Service Integration

```mermaid
flowchart TB
    subgraph DeptA["Dept VPC A (10.1.0.0/16)"]
        InstA["App Instance"]
    end
    subgraph DeptB["Dept VPC B (10.2.0.0/16)"]
        InstB["Batch Worker"]
    end

    TGW["Transit Gateway (ApplianceMode=enable)"]

    subgraph Egress["Centralized Egress VPC (10.100.0.0/16)"]
        ANF["AWS Network Firewall (L7 Domain & Suricata IPS)"]
        NAT["NAT Gateway + IGW"]
    end

    CW["CloudWatch Logs (FLOW + ALERT Logs) & Security Alarms"]

    InstA -->|"Outbound 0.0.0.0/0"| TGW
    InstB -->|"East-West or Outbound"| TGW
    TGW -->|"Symmetric 5-Tuple Pinning"| ANF
    ANF -->|"Allowed Domains Only"| NAT -->|"Internet"| Ext["External HTTPS APIs"]
    ANF -->|"Dropped Packets & Alerts"| CW
```

### Integration 1: Centralized Egress VPC with Transit Gateway (`WSC2024 Day 3 Challenge 9` — ABC Company)
- **Source -> Destination**: Multiple Department Spoke VPCs -> Transit Gateway -> Centralized Egress VPC (`TGW Subnet` -> `Firewall Subnet` -> `Public NAT/IGW Subnet`) -> Public Internet.
- **Purpose**: Enforce unified outbound L3–L7 inspection across all department VPCs without buying NAT Gateways or firewalls inside every department VPC.
- **Exact Routing & Appliance Checklist**:
  1. Spoke VPC private route tables: `0.0.0.0/0 -> tgw-<id>`.
  2. TGW Route Tables: `TGW-Spoke-RT` (`0.0.0.0/0 -> Egress-Attach`) & `TGW-Egress-RT` (propagates all Spoke VPC CIDRs).
  3. TGW Egress Attachment: **`ApplianceModeSupport=enable`**.
  4. Egress VPC per-AZ TGW Subnet RT: `0.0.0.0/0 -> vpce-<fw-az>`.
  5. Egress VPC per-AZ Firewall Subnet RT: `0.0.0.0/0 -> nat-<az>` AND `<Spoke_CIDRs> -> tgw-<id>`.
  6. Egress VPC per-AZ Public Subnet RT: `0.0.0.0/0 -> igw-<id>` AND **`<Spoke_CIDRs> -> vpce-<fw-az>`**.
- **Testing**: From a private instance inside Spoke VPC A via SSM Session Manager:
  - `curl -I https://aws.amazon.com` -> Allowed (`HTTP 200`, logged in `FLOW` logs).
  - `curl -I https://example.com` (if blocked by domain allowlist) -> Blocked/Timed out, logged immediately in **`ALERT`** logs!

### Integration 2: East-West Inspection Between Spoke VPCs via TGW
- **Source -> Destination**: `Dept-VPC-A` -> `TGW` -> `Inspection VPC (Firewall)` -> `TGW` -> `Dept-VPC-B`.
- **Difference vs Egress**: Instead of routing `0.0.0.0/0 -> nat-<az>` in the Firewall Subnet RT, route `<Spoke_Supernet (10.0.0.0/8)> -> tgw-<id>`, and in `TGW-Spoke-RT` route `10.0.0.0/8 -> Inspection-Attach` (`TGW-Inspection-RT` propagates all Spoke CIDRs). Requires `ApplianceModeSupport=enable`!

### Integration 3: DNS Firewall + Network Firewall Defense-in-Depth
- **Source -> Destination**: VPC workloads -> [Route 53 Resolver DNS Firewall](./route-53-resolver.md) -> Network Firewall.
- **Purpose**: Block malicious domain resolution at DNS query time (Port 53) *and* inspect TLS SNI / HTTP Host / IP traffic at the firewall perimeter (stopping hardcoded IP bypasses!).

---

## 8. Security and Encryption
- **TLS SNI Inspection vs. Full TLS Decryption**: By default, AWS Network Firewall inspects **TLS Server Name Indication (SNI)** in the unencrypted ClientHello header without decrypting payloads. For deep inspection of HTTPS paths/headers inside encrypted TLS streams, attach an **AWS Certificate Manager (ACM) / ACM Private CA TLS inspection configuration** (`--tls-inspection-configuration-arn`).
- **KMS Encryption of Rule Groups, Policies & Logs**: All Firewall policies, rule groups, and CloudWatch/S3 log destinations support **Customer-Managed KMS Keys (`--encryption-configuration Type=CUSTOMER_KMS,KeyId=...`)** for strict financial/compliance audits.
- **Change Protection Flags**: Enable `--delete-protection`, `--firewall-policy-change-protection`, and `--subnet-change-protection` in production so compromised IAM admins cannot silently bypass firewall policies.
- **Rule Ordering Precision**: Prefer **`STRICT_ORDER`** over `DEFAULT_ACTION_ORDER` and use `StreamExceptionPolicy = DROP` so out-of-state/asymmetric packets are never silently forwarded uninspected!

### Security Checklist
- **[Mandatory]** Enable **`ApplianceModeSupport=enable`** on the Egress VPC's TGW attachment and configure the **Public Subnet return route** (`<Spoke_CIDR> -> vpce-fw-az`) to prevent asymmetric bypass!
- **[Mandatory]** Set `StatelessDefaultActions` and `StatelessFragmentDefaultActions` to **`aws:forward_to_sfe`** when L7/stateful inspection is active (avoiding accidental `aws:pass` bypass of fragmented packets!).
- **[Mandatory]** Enable **`ALERT` and `FLOW` logging** to CloudWatch Logs or encrypted S3 (`SSE-KMS` / `SSE-S3`).
- **[Recommended]** Use **`STRICT_ORDER`** stateful evaluation + `StreamExceptionPolicy=DROP` for deterministic policy behavior.
- **[Recommended]** Enable **Delete Protection** and **Firewall Policy Change Protection** on production firewalls.
- **[Optional]** Attach an **ACM Private CA TLS Inspection Configuration** when deep L7 URL/payload inspection inside TLS is mandated.
- **[Competition-Specific]** In **`WSC2024 Day 3 Challenge 9`**, verify **every** department Spoke VPC routes `0.0.0.0/0 -> tgw`, has no stray local IGW/NAT bypasses, and passes allowed traffic while dropping unauthorized egress!

---

## 9. Monitoring
AWS Network Firewall emits CloudWatch metrics under the **`AWS/NetworkFirewall`** namespace alongside **`FLOW`**, **`ALERT`**, and **`TLS`** logs.

| Metric / Log | Namespace / Destination | What It Detects |
|---|---|---|
| **`Packets` / `PassedPackets` / `DroppedPackets` / `RejectedPackets`** | `AWS/NetworkFirewall` | Shows real-time pass vs drop volume across `Engine=Stateless` vs `Engine=Stateful`. |
| **`StreamExceptions`** | `AWS/NetworkFirewall` | **CRITICAL**: Spikes indicate **asymmetric routing** (packets hitting a firewall AZ that never saw the initial TCP SYN—check `ApplianceModeSupport` and Public Subnet return routes!). |
| **`ALERT` Logs** | CloudWatch `/aws/network-firewall/alert` | Logs every dropped/alerted connection with `src_ip`, `dest_ip`, `dest_port`, `http.hostname` / `tls.sni`, `alert.signature`, and `alert.action=blocked`! |
| **`FLOW` Logs** | CloudWatch `/aws/network-firewall/flow` | 5-tuple session metadata (`pkts_toserver`, `pkts_toclient`) proving whether return packets actually crossed back through the firewall! |
| **CloudTrail** | `UpdateFirewallPolicy`, `UpdateRuleGroup`, `DeleteFirewall` | Audits unauthorized rule tampering. |

---

## 10. Verification

### 1. Console Checks
1. **VPC -> Network Firewall -> Firewalls**: Status = **Ready**; **Firewall status** shows every AZ subnet endpoint **In sync** with `vpce-...` Endpoint IDs.
2. **VPC -> Route tables**: Verify all 3 Egress VPC route table tiers (`TGW`, `Firewall`, `Public`) per AZ match Section 2 without any `blackhole` routes.
3. **VPC -> Transit gateway attachments**: Egress VPC attachment shows **Appliance mode support = Enabled**.

### 2. CLI Verification Commands
```bash
# 1. Confirm Firewall is READY and all AZ endpoints are IN_SYNC
aws network-firewall describe-firewall --firewall-name central-egress-fw --region $AWS_REGION \
  --query '{Status:FirewallStatus.Status,ConfigSync:FirewallStatus.ConfigurationSyncStateSummary,Endpoints:FirewallStatus.SyncStates}'

# 2. Verify logging is active for both FLOW and ALERT
aws network-firewall describe-logging-configuration --firewall-name central-egress-fw --region $AWS_REGION

# 3. Verify TGW Egress Attachment has ApplianceModeSupport == enable
aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids $EGRESS_TGW_ATTACH_ID \
  --region $AWS_REGION --query 'TransitGatewayVpcAttachments[0].Options.ApplianceModeSupport'
```

### 3. Live Functional Tests (From Spoke VPC Instance via SSM)
```bash
# Allowed domain test (should succeed + appear in FLOW logs)
curl -I --max-time 5 https://aws.amazon.com

# Blocked domain test (should time out / reset + appear in ALERT logs!)
curl -I --max-time 5 https://example.org

# Tail recent ALERT logs in CloudWatch Logs
aws logs filter-log-events --log-group-name /aws/network-firewall/alert --limit 5 --region $AWS_REGION \
  --query 'events[].message'
```

---

## 11. Troubleshooting

### Scenario 1: ALL Outbound Spoke Traffic Times Out (Even Allowed Domains!)
- **Symptom**: Spoke instance runs `curl -I https://aws.amazon.com`, connection hangs, and `FLOW` logs show outbound `pkts_toserver > 0` with `pkts_toclient == 0` (or `StreamExceptions` rising).
- **Diagnosis**: Missing **Public Subnet Return Route** (`<Spoke_CIDR> -> vpce-fw-az`) OR **NAT Gateway** placed in wrong subnet / missing `0.0.0.0/0 -> igw`, OR `ApplianceModeSupport=disable` on TGW Egress attachment.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-route-tables --route-table-ids $EGRESS_PUB_RT_A $EGRESS_FW_RT_A $EGRESS_TGW_RT_A \
    --region us-east-1 --query 'RouteTables[].{RT:RouteTableId,Routes:Routes[].{Dst:DestinationCidrBlock,GW:GatewayId,NAT:NatGatewayId,TGW:TransitGatewayId}}'
  ```
- **Root Cause**: NAT Gateway translates incoming reply packets back to the Spoke VPC IP (`10.1.11.10`) inside the Public Subnet. If the Public Subnet Route Table lacks `10.1.0.0/16 -> vpce-fw-az`, packets never return through the Firewall Endpoint (or go out to `0.0.0.0/0 -> igw` and drop!).
- **Fix**: Add `<Spoke_CIDRs> -> $FW_VPCE_A` in `$EGRESS_PUB_RT_A` (and `$FW_VPCE_B` in `$EGRESS_PUB_RT_B`), ensure `$EGRESS_FW_RT_A` has `<Spoke_CIDRs> -> $TGW_ID` + `0.0.0.0/0 -> $NAT_A`, and enable `ApplianceModeSupport=enable` on the TGW attachment.
- **Verification**: `curl -I https://aws.amazon.com` returns `HTTP/2 200`, and `FLOW` logs show bidirectional `pkts_toserver` + `pkts_toclient`.

### Scenario 2: Firewall Allows Everything — Domain Block Rule Ignored!
- **Symptom**: Disallowed sites like `example.org` still succeed from Spoke VPCs without generating `ALERT` drops.
- **Diagnosis**: Either `StatelessDefaultActions` is set to `aws:pass` instead of `aws:forward_to_sfe` (bypassing stateful engine!), OR `DEFAULT_ACTION_ORDER` lacks a `drop` rule / `STRICT_ORDER` defaults to `alert_established` instead of `drop_established`, OR Spoke VPC still has an old direct local NAT Gateway / IGW route (`0.0.0.0/0 -> nat-local`) bypassing TGW!
- **Diagnostic Commands**:
  ```bash
  aws network-firewall describe-firewall-policy --firewall-policy-arn $FW_POLICY_ARN --region us-east-1 \
    --query 'FirewallPolicy.{StatelessDef:StatelessDefaultActions,StatefulDef:StatefulDefaultActions,Order:StatefulEngineOptions}'
  ```
- **Root Cause**: `aws:pass` in Stateless rules completely skips the Stateful Suricata engine, OR Spoke subnet route table never pointed `0.0.0.0/0` to TGW.
- **Fix**: Set `StatelessDefaultActions` and `StatelessFragmentDefaultActions` to `["aws:forward_to_sfe"]`, add explicit `drop tcp` / `aws:drop_established` in your `STRICT_ORDER` policy, and confirm Spoke VPC route tables point `0.0.0.0/0 -> $TGW_ID`.
- **Verification**: `curl -I https://example.org` fails/times out and `/aws/network-firewall/alert` records the blocked event.

### Scenario 3: TLS Domain Allowlist Drops Legitimate HTTPS Traffic on Handshake
- **Symptom**: Policy uses `STRICT_ORDER` with `drop tcp` rule at top or `aws:drop_all` default action, causing `curl https://aws.amazon.com` to fail during TCP handshake before TLS SNI is even sent!
- **Diagnosis**: Firewall drops the initial `SYN` / `SYN-ACK` packets before `ClientHello` (which carries `tls.sni`) arrives!
- **Diagnostic Commands**: Check `ALERT` logs—dropped packets show `proto: TCP` at `SYN` stage with no `tls.sni` field.
- **Root Cause**: L7 fields (`tls.sni`, `http.host`) do not exist in the TCP 3-way handshake! If a `drop tcp` rule or `aws:drop_all` runs on `SYN`, the connection never reaches the TLS `ClientHello` packet.
- **Fix**: Use **`aws:drop_established`** as the `StatefulDefaultActions` (which lets the 3-way TCP handshake establish, inspects the first `ClientHello`/`HTTP` packet against your `pass tls` / `pass http` allowlist, and immediately drops any flow once established if it didn't match a `pass` rule!), OR write `alert` + `drop` Suricata rules carefully using `flow:established,to_server;` on the fallback drop rule!
- **Verification**: `curl -I https://aws.amazon.com` completes TLS handshake and succeeds, while `curl -I https://unauthorized.com` drops right after `ClientHello`.

### Scenario 4: `update-logging-configuration` Fails with `InvalidRequestException`
- **Symptom**: CLI command passing both `FLOW` and `ALERT` simultaneously fails on a newly created firewall.
- **Diagnosis**: Network Firewall API enforces adding/removing **at most one** `LogDestinationConfig` per `update-logging-configuration` API call.
- **Fix**: Call `update-logging-configuration` once with `[FLOW]`, then call it a second time with `[FLOW, ALERT]` (preserving the existing entry in the array!).
- **Verification**: `describe-logging-configuration` displays both `FLOW` and `ALERT` active.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
| Component | Pricing (`us-east-1`) | Cost Trap |
|---|---|---|
| **Network Firewall Endpoint** | **$0.395/hour per AZ endpoint** (`~$288/month` per AZ!) | **Massive Cost Trap**: Deploying across 3 AZs = `~$865/month` idle! In cost-sensitive builds (`Day 1/2`), never create Network Firewall unless explicitly requested; in `Challenge 9`, deploy only in the AZs needed! |
| **Traffic Processing** | **$0.065/GB** inspected | Combined with NAT Gateway (`$0.045/GB`) + TGW (`$0.02/GB`), egress costs add up—still use **S3 & DynamoDB Gateway Endpoints** directly in Spoke VPCs so S3/DDB traffic bypasses TGW + Network Firewall + NAT completely! |

### Safe Dependency-Ordered Cleanup
1. Remove `vpce-fw-...` routes from Egress TGW & Public Subnet Route Tables (`delete-route`).
2. Disable Delete Protection (`update-firewall-delete-protection --no-delete-protection`) and delete Firewall (`delete-firewall`).
3. Wait until `delete-firewall` finishes (~3 mins), then delete Firewall Policy (`delete-firewall-policy`) and Rule Groups (`delete-rule-group`).

---

## 13. Competition Quick Notes
- **WSC2024 Day 3 Challenge 9 (`Centralize Your Network Egress` — ABC Company)**:
  - **Architecture**: Spoke VPCs -> **Transit Gateway** -> **Centralized Egress VPC** (`TGW Subnets` -> **AWS Network Firewall** `Firewall Subnets` -> **NAT Gateway / IGW** `Public Subnets`).
  - **Two Mandatory Anti-Asymmetry Fixes**:
    1. **`ApplianceModeSupport=enable`** on the Egress VPC's TGW Attachment!
    2. **Public Subnet Return Route**: `<Spoke_CIDRs> -> vpce-<fw-endpoint-in-that-AZ>` inside every Public Subnet Route Table!
  - **Rule Tip**: Always set Stateless default actions to **`aws:forward_to_sfe`**, use **`STRICT_ORDER`** with **`aws:drop_established`** (NOT `drop_all` if filtering by TLS SNI/HTTP Host!), and enable **`FLOW` + `ALERT` logging**.
- **Zero-Clue Verification Sequence**: `describe-firewall` (`READY` + `IN_SYNC`) -> `describe-transit-gateway-vpc-attachments` (`ApplianceModeSupport=enable`) -> verify all 3 Egress route tables per AZ -> test allowed vs blocked domains via SSM + inspect `ALERT` logs!

---

## 14. Official References
- [AWS Network Firewall Developer Guide](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)
- [Centralized Inspection & Egress VPC Architecture with Transit Gateway](https://docs.aws.amazon.com/network-firewall/latest/developerguide/arch-igw-ngw.html)
- [Stateless vs. Stateful (Suricata) Rule Groups & Evaluation Order](https://docs.aws.amazon.com/network-firewall/latest/developerguide/rule-groups.html)
- [AWS CLI Reference — `network-firewall`](https://docs.aws.amazon.com/cli/latest/reference/network-firewall/index.html)
- [Logging Network Traffic from AWS Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/logging.html)
