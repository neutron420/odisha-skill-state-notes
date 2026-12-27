# Amazon Route 53 Resolver

## 1. Introduction

**Amazon Route 53 Resolver** is AWS's regional, fully managed DNS resolution engine embedded into every Amazon VPC and extended for hybrid enterprise networks and DNS security filtering. Every VPC automatically receives an implicit **VPC `+2` DNS Resolver** (located at the base VPC CIDR + 2 IPv4 address, such as `10.10.0.2` in `10.10.0.0/16`, and also reachable at link-local `169.254.169.253`). While the implicit `+2` resolver handles internal VPC hostnames, Private Hosted Zones, and public DNS recursion automatically, it cannot be queried directly from an on-premises network over VPN/Direct Connect, nor can it natively forward corporate domains (`corp.local`) to on-premises Active Directory DNS servers.

**Route 53 Resolver** bridges these gaps with four foundational capabilities:
1. **Inbound Endpoints**: Provision Elastic Network Interfaces (ENIs) inside VPC subnets so on-premises DNS forwarders can send queries over VPN/Direct Connect to resolve AWS Private Hosted Zones and Interface VPC Endpoints.
2. **Outbound Endpoints & Forwarding Rules**: Conditionally forward queries for specific on-premises domains (`corp.local`) out of VPCs to on-premises DNS servers—and share those rules across dozens of VPCs and accounts via AWS Resource Access Manager (RAM).
3. **Route 53 Resolver DNS Firewall**: Inspect and filter outbound DNS queries leaving VPCs against custom or AWS-managed threat-intelligence domain lists to stop malware C2 beaconing and DNS exfiltration.
4. **Private Hosted Zone (PHZ) Sharing**: Share internal DNS namespaces across multiple VPCs (same-account or cross-account) or centralize resolution in a DNS Hub VPC.

### Real-World & Competition Use Cases
- **Hybrid Cloud Active Directory / Split DNS**: EC2 instances in AWS resolve `ad.corp.local` via Outbound Endpoint + Forwarding Rule, while on-premises developers resolve `rds-prod.aws.internal` via Inbound Endpoint over AWS Direct Connect or Site-to-Site VPN.
- **Multi-Account Hub-and-Spoke Centralized DNS (`Transit Gateway` Architecture)**: Deploy one pair of Inbound/Outbound Endpoints in a Shared Services Network Hub VPC (`10.0.0.0/16`) and share Forwarding Rules + PHZs to all spoke workload VPCs via AWS RAM instead of paying `$0.125/hr` per ENI in every spoke VPC.
- **Data Exfiltration & Malware C2 Prevention**: Attach DNS Firewall Rule Groups (`AWSManagedDomainsMalwareDomainList`, `AWSManagedDomainsBotnetCommandandControl`, plus explicit allowlists) to every workload VPC.

### Advantages & Disadvantages
- **Advantages**: Eliminates managing brittle BIND/Unbound EC2 DNS forwarder fleets; native Multi-AZ high availability; centralized multi-account rule sharing via AWS RAM; built-in DNS Firewall and Query Logging (`Resolver Query Logs`).
- **Disadvantages**: Each Inbound/Outbound Endpoint requires at least **2 ENIs across 2 Availability Zones** (`~$180/month` per pair of 2-ENI endpoints); DNS Firewall queries inspect VPC outbound DNS only (does not intercept traffic if a workload hardcodes an IP or talks directly to external `8.8.8.8` unless port `53` egress is blocked by Security Groups/NACLs!).

### When to Use vs. When NOT to Use
- **Use Route 53 Resolver** whenever hybrid DNS is needed between AWS VPCs and on-premises networks, when you run a Hub-and-Spoke Transit Gateway DNS architecture, or when you want managed DNS-layer egress filtering (DNS Firewall).
- **Do NOT use Route 53 Resolver Endpoints** if your workloads only communicate within AWS VPCs (simply associate a **Private Hosted Zone** directly with each VPC—no paid Inbound/Outbound endpoints required!), or if you need L4/L7 deep-packet inspection of HTTP/TLS payloads (use [AWS Network Firewall](./aws-network-firewall.md) instead).

---

## 2. Architecture

Route 53 Resolver combines the **implicit VPC `+2` Resolver** (data plane inside every VPC) with regional **Inbound/Outbound ENI Endpoints**, **Forwarding Rules**, **DNS Firewall**, and **Private Hosted Zones**.

```mermaid
flowchart LR
    OnPrem["On-Premises DNS Server (192.168.10.53)"] <-->|"VPN / Direct Connect (TCP/UDP 53)"| TGW["AWS Transit Gateway / VGW"]
    TGW -->|"Inbound Query: *.aws.internal"| InEP["Resolver Inbound Endpoint (2 ENIs: AZ-a / AZ-b)"]
    InEP -->|"Hands query to"| HubRes["Hub VPC+2 Resolver (10.0.0.2)"]
    HubRes -->|"Matches PHZ"| PHZ["Route 53 Private Hosted Zone (aws.internal)"]
    HubRes -->|"Matches Private DNS"| VPCE["PrivateLink Interface Endpoints"]

    SpokeEC2["Workload EC2 in Spoke VPC (10.20.1.10)"] -->|"DNS Query -> 10.20.0.2"| SpokeRes["Spoke VPC+2 Resolver (10.20.0.2)"]
    SpokeRes -->|"1. Evaluates"| DFW["DNS Firewall Rule Group (Block Malware / Alert)"]
    DFW -->|"Allowed Query -> 2. Evaluates"| FwdRule["Forwarding Rule (corp.local -> On-Prem IP)"]
    FwdRule -->|"Routes via Shared Outbound EP"| OutEP["Resolver Outbound Endpoint (2 ENIs in Hub VPC)"]
    OutEP -->|"UDP/TCP 53 via TGW"| OnPrem
    DFW -->|"Default Internet DNS"| PubDNS["Public Authoritative DNS"]
```

### Internal Resolution Evaluation Order (Inside a VPC)
When an instance in a VPC queries `VPC+2` (`.2`):
1. **DNS Firewall Evaluation**: Checks associated Firewall Rule Groups by ascending **Priority** number (`100` before `200`). If matched by a `BLOCK` rule, immediately returns `NXDOMAIN`, `NODATA`, or a custom `OVERRIDE` record—never forwarding the query onward.
2. **Private Hosted Zones & VPC Internal DNS**: Checks EC2 internal names (`ip-10-20-1-10.ec2.internal`), Interface Endpoint Private DNS names (`ssm.us-east-1.amazonaws.com`), and any Private Hosted Zones associated with the VPC.
3. **Resolver Forwarding Rules (Longest/Most-Specific Domain Match)**:
   - Every VPC has an implicit `SYSTEM` rule for `.` (root).
   - If a `FORWARD` rule exists for `corp.local` (or more specific `sub.corp.local`), `sub.corp.local` wins over `corp.local`, which wins over `.`.
   - `SYSTEM` rule overrides can explicitly bypass forwarding for an exempted subdomain (e.g., forward `corp.local`, except keep `cloud.corp.local` resolved locally via AWS!).
4. **Public Recursive Resolution**: Anything not intercepted by Firewall, PHZ, or Forwarding Rules resolves recursively against public internet DNS.

### VPC `+2` Resolver Addresses & DHCP Behavior
- **IPv4**: `<VPC_Base_Network> + 2` (e.g., for `10.10.0.0/16` -> `10.10.0.2`; for `172.31.0.0/16` -> `172.31.0.2`) **AND** link-local `169.254.169.253`.
- **IPv6**: `fd00:ec2::253` (accessible on dual-stack/IPv6 subnets).
- **Important**: Custom DHCP Options Sets pointing `domain-name-servers` to an external IP bypass the `.2` resolver completely, breaking Private Hosted Zones, PrivateLink Private DNS, and DNS Firewall! Keep `AmazonProvidedDNS` in VPC DHCP Options Sets unless intentionally using custom DNS appliances.

---

## 3. Prerequisites

1. **AWS Account & IAM Permissions**:
   - Competition roles (`LabRole` / `HengHaTeamRole`) must permit `route53resolver:*`, `route53:AssociateVPCWithHostedZone`, `route53:CreateVPCAssociationAuthorization`, `ec2:DescribeSubnets`, `ec2:CreateSecurityGroup`, and `ram:*` (if sharing rules cross-account).
2. **Default Region (`us-east-1`)**:
   - Route 53 Resolver Endpoints, Forwarding Rules, and DNS Firewall Rule Groups are **regional resources**—deploy strictly in **`us-east-1`** (`--region us-east-1`).
3. **Dependent Network Infrastructure**:
   - VPC with **`enableDnsSupport=true`** and **`enableDnsHostnames=true`**.
   - **Minimum 2 Subnets in 2 different Availability Zones** (e.g., `us-east-1a` and `us-east-1b`) with available IP addresses for endpoint ENIs.
   - Hybrid connectivity ([AWS Transit Gateway](./aws-transit-gateway.md), [Site-to-Site VPN](./aws-vpn.md), or [Direct Connect](./aws-direct-connect.md)) if connecting to on-premises DNS servers.
   - Dedicated Security Groups for Inbound and Outbound Endpoints.
4. **Local CLI Tools**:
   - AWS CLI v2 (`aws route53resolver`), `dig`, `nslookup`, and SSM Session Manager (`aws ssm start-session`) to test resolution from inside private EC2 instances without SSH.

---

## 4. AWS Console: Complete Implementation

### Task A: Create Inbound & Outbound Resolver Endpoints and Forwarding Rule

1. Open the AWS Console in **`US East (N. Virginia) us-east-1`**, search **`Route 53`**, and select **Route 53**.
2. In the left navigation bar, scroll down to **Resolver** and verify the region is **`us-east-1`**.
3. **Create an Inbound Endpoint** (for On-Premises -> AWS DNS):
   - Click **Inbound endpoints** -> **Create inbound endpoint**.
   - **Endpoint name**: `hub-inbound-dns-ep`.
   - **VPC**: Select your Hub/Shared VPC (`prod-vpc`).
   - **Security group**: Select a dedicated SG (`r53-inbound-ep-sg`) allowing **Inbound UDP `53` and TCP `53` from On-Premises CIDR** (e.g., `192.168.0.0/16`) or peered VPC CIDRs.
   - **Endpoint type**: IPv4.
   - **IP addresses**: Choose **AZ `us-east-1a`** + Subnet 1 (auto-assign or pick static IP like `10.10.11.53`) AND **AZ `us-east-1b`** + Subnet 2 (`10.10.12.53`). *Why*: AWS enforces ≥2 IPs across ≥2 AZs for fault tolerance.
   - **Tags**: `Name=hub-inbound-dns-ep`, `env=production`.
   - Click **Submit**. Wait ~2 minutes until Status transitions from `Creating` to **`Operational`**. Note the 2 assigned IP addresses (`10.10.11.53`, `10.10.12.53`)—give these to your on-premises DNS admin for conditional forwarding of `*.aws.internal`.
4. **Create an Outbound Endpoint** (for AWS -> On-Premises DNS):
   - Left pane -> **Outbound endpoints** -> **Create outbound endpoint**.
   - **Endpoint name**: `hub-outbound-dns-ep`.
   - **VPC**: Select `prod-vpc`.
   - **Security group**: Select `r53-outbound-ep-sg` allowing **Outbound UDP `53` and TCP `53` to On-Premises DNS Server IPs** (Inbound rules can remain empty because Security Groups are stateful!).
   - **IP addresses**: Select Subnet in `us-east-1a` and Subnet in `us-east-1b`.
   - Click **Submit** and wait until **`Operational`**.
5. **Create & Associate a Forwarding Rule**:
   - Left pane -> **Rules** -> **Create rule**.
   - **Name**: `forward-corp-local`.
   - **Rule type**: **Forward**.
   - **Domain name**: `corp.local`. *Why*: Matches `corp.local` and all subdomains (`ad.corp.local`).
   - **VPCs using this rule**: Select `prod-vpc` (and any spoke VPCs in the same account, or share via AWS RAM).
   - **Outbound endpoint**: Select `hub-outbound-dns-ep`.
   - **Target IP addresses**: Add `192.168.10.53` (Port `53`) and `192.168.20.53` (Port `53`).
   - Click **Submit**.

### Task B: Configure Route 53 Resolver DNS Firewall

1. In Route 53 left pane under **DNS Firewall** -> **Rule groups** -> **Create rule group**.
2. **Name**: `prod-dns-firewall-rg` -> Click **Next**.
3. **Add rules** -> **Add rule**:
   - **Rule 1 (Block Known Malware & C2)**:
     - **Name**: `block-aws-managed-threats`
     - **Domain list**: Choose **AWS managed domain lists** -> select `AWSManagedDomainsMalwareDomainList` (repeat as Rule 2 for `AWSManagedDomainsBotnetCommandandControl`).
     - **Action**: **BLOCK**, **Response**: **`NODATA`** (or `NXDOMAIN` / `OVERRIDE` to sinkhole domain).
     - **Priority**: `100`.
   - **Rule 2 (Custom Blocked Exfiltration Domain)**:
     - Create a custom domain list (`blocked-domains.txt`, e.g., `*.bad-c2.example`), set Action **BLOCK** (`NXDOMAIN`), Priority `150`.
   - *(Optional Strict Allowlist Pattern)*: Add Priority `200` `ALLOW` approved domains, and Priority `300` `ALERT` or `BLOCK` on `*` (wildcard) if building a walled-garden VPC!
4. Click **Next** -> **Review and create rule group**.
5. Open the created Rule Group -> **Associated VPCs** tab -> **Associate VPC** -> Select target VPC(s), **Priority**: `101` *(Note: AWS reserves priorities `0–100` for future/system use or check exact UI range—set `101`+)*.
6. Check **VPCs** under DNS Firewall -> click your VPC -> **Edit fail open**: Set **Disabled (Fail Closed)** for strict security compliance or **Enabled (Fail Open)** for availability priority.

### Task C: Share a Private Hosted Zone Across Accounts

1. In **Source Account (Account A)** holding `corp.internal` PHZ:
   - Open AWS CloudShell / CLI (Console UI does not expose cross-account PHZ authorization directly—must authorize via CLI/API!).
2. In **Destination Account (Account B)** holding `spoke-vpc`:
   - Accept association via CLI (`associate-vpc-with-hosted-zone`) or Route 53 Resolver PHZ sharing.

---

## 5. AWS CLI: Complete Implementation

All commands explicitly target **`--region us-east-1`**.

```bash
export AWS_REGION="us-east-1"
VPC_ID="<HUB_VPC_ID>"
SUBNET_A="<PRIVATE_SUBNET_A_ID>"
SUBNET_B="<PRIVATE_SUBNET_B_ID>"
```

### Step 1: Create Security Groups for Inbound & Outbound Endpoints

```bash
# Inbound Endpoint SG: allow DNS TCP/UDP 53 from On-Prem CIDR
SG_INBOUND=$(aws ec2 create-security-group \
  --group-name r53-inbound-ep-sg \
  --description "Allow on-prem DNS queries to Route 53 Inbound Endpoint" \
  --vpc-id "$VPC_ID" --region $AWS_REGION \
  --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG_INBOUND" --protocol udp --port 53 --cidr 192.168.0.0/16 --region $AWS_REGION
aws ec2 authorize-security-group-ingress --group-id "$SG_INBOUND" --protocol tcp --port 53 --cidr 192.168.0.0/16 --region $AWS_REGION

# Outbound Endpoint SG: stateful egress to On-Prem DNS servers
SG_OUTBOUND=$(aws ec2 create-security-group \
  --group-name r53-outbound-ep-sg \
  --description "Allow Route 53 Outbound Endpoint DNS queries to on-prem" \
  --vpc-id "$VPC_ID" --region $AWS_REGION \
  --query 'GroupId' --output text)
# Default egress allows all outbound; optionally tighten egress strictly to UDP/TCP 53 -> 192.168.10.53/32
```

### Step 2: Create Inbound and Outbound Resolver Endpoints

```bash
# 2A. Create Inbound Resolver Endpoint (2 AZs mandatory)
INBOUND_EP_ID=$(aws route53resolver create-resolver-endpoint \
  --creator-request-id "in-ep-$(date +%s)" \
  --name "hub-inbound-dns-ep" \
  --security-group-ids "$SG_INBOUND" \
  --direction INBOUND \
  --ip-addresses SubnetId="$SUBNET_A" SubnetId="$SUBNET_B" \
  --tags Key=Name,Value=hub-inbound-dns-ep Key=env,Value=competition \
  --region $AWS_REGION \
  --query 'ResolverEndpoint.Id' --output text)
echo "INBOUND_EP_ID=$INBOUND_EP_ID"

# 2B. Create Outbound Resolver Endpoint (2 AZs mandatory)
OUTBOUND_EP_ID=$(aws route53resolver create-resolver-endpoint \
  --creator-request-id "out-ep-$(date +%s)" \
  --name "hub-outbound-dns-ep" \
  --security-group-ids "$SG_OUTBOUND" \
  --direction OUTBOUND \
  --ip-addresses SubnetId="$SUBNET_A" SubnetId="$SUBNET_B" \
  --tags Key=Name,Value=hub-outbound-dns-ep Key=env,Value=competition \
  --region $AWS_REGION \
  --query 'ResolverEndpoint.Id' --output text)
echo "OUTBOUND_EP_ID=$OUTBOUND_EP_ID"
```
- **Parameters**:
  - `--creator-request-id`: Unique idempotency token preventing duplicate endpoints on retry.
  - `--direction`: `INBOUND` (receives queries into VPC) or `OUTBOUND` (sends queries out of VPC).
  - `--ip-addresses`: Minimum 2 Subnet IDs in distinct AZs (can optionally include `Ip=<STATIC_IP>`).
- **Expected Output**: Returns endpoint IDs like `rslvr-in-0123456789abcdef0` and `rslvr-out-0123456789abcdef0`. Wait until `Status == "OPERATIONAL"`:
```bash
aws route53resolver get-resolver-endpoint --resolver-endpoint-id "$INBOUND_EP_ID" --region $AWS_REGION --query 'ResolverEndpoint.Status'
aws route53resolver list-resolver-endpoint-ip-addresses --resolver-endpoint-id "$INBOUND_EP_ID" --region $AWS_REGION --output table
```

### Step 3: Create & Associate a Resolver Forwarding Rule (+ Cross-Account RAM Share)

```bash
# 3A. Create Forwarding Rule for corp.local -> On-Prem DNS IPs
RULE_ID=$(aws route53resolver create-resolver-rule \
  --creator-request-id "fwd-corp-$(date +%s)" \
  --name "forward-corp-local" \
  --rule-type FORWARD \
  --domain-name "corp.local" \
  --resolver-endpoint-id "$OUTBOUND_EP_ID" \
  --target-ips Ip=192.168.10.53,Port=53 Ip=192.168.20.53,Port=53 \
  --tags Key=Name,Value=forward-corp-local \
  --region $AWS_REGION \
  --query 'ResolverRule.Id' --output text)
echo "RULE_ID=$RULE_ID"

# 3B. Associate Forwarding Rule with Hub/Spoke VPCs
ASSOC_RULE_ID=$(aws route53resolver associate-resolver-rule \
  --resolver-rule-id "$RULE_ID" \
  --vpc-id "$VPC_ID" \
  --name "assoc-hub-vpc" \
  --region $AWS_REGION \
  --query 'ResolverRuleAssociation.Id' --output text)

# 3C. Optional: Share Rule across AWS Accounts using AWS RAM
RULE_ARN=$(aws route53resolver get-resolver-rule --resolver-rule-id "$RULE_ID" --region $AWS_REGION --query 'ResolverRule.Arn' --output text)
aws ram create-resource-share \
  --name "shared-dns-rules" \
  --resource-arns "$RULE_ARN" \
  --principals "<SPOKE_ACCOUNT_ID>" \
  --region $AWS_REGION
```

### Step 4: Create & Associate Route 53 Resolver DNS Firewall

```bash
# 4A. Create Empty DNS Firewall Rule Group
FW_RG_ID=$(aws route53resolver create-firewall-rule-group \
  --creator-request-id "fw-rg-$(date +%s)" \
  --name "prod-dns-firewall-rg" \
  --tags Key=Name,Value=prod-dns-firewall-rg Key=env,Value=competition \
  --region $AWS_REGION \
  --query 'FirewallRuleGroup.Id' --output text)
echo "FW_RG_ID=$FW_RG_ID"

# 4B. Create a Custom Blocked Domain List
DOMAIN_LIST_ID=$(aws route53resolver create-firewall-domain-list \
  --creator-request-id "dl-$(date +%s)" \
  --name "custom-blocked-domains" \
  --region $AWS_REGION \
  --query 'FirewallDomainList.Id' --output text)

aws route53resolver update-firewall-domains \
  --firewall-domain-list-id "$DOMAIN_LIST_ID" \
  --operation ADD \
  --domains "malicious-c2.example" "*.exfil-test.example" \
  --region $AWS_REGION

# 4C. Add Block Rule for Custom List + AWS Managed Malware List
# First look up AWS Managed Malware Domain List ID
MALWARE_LIST_ID=$(aws route53resolver list-firewall-domain-lists --region $AWS_REGION \
  --query "FirewallDomainLists[?Name=='AWSManagedDomainsMalwareDomainList'].Id | [0]" --output text)

aws route53resolver create-firewall-rule \
  --creator-request-id "fw-r1-$(date +%s)" \
  --firewall-rule-group-id "$FW_RG_ID" \
  --firewall-domain-list-id "$MALWARE_LIST_ID" \
  --priority 100 \
  --action BLOCK \
  --block-response NXDOMAIN \
  --name "block-aws-malware" \
  --region $AWS_REGION

aws route53resolver create-firewall-rule \
  --creator-request-id "fw-r2-$(date +%s)" \
  --firewall-rule-group-id "$FW_RG_ID" \
  --firewall-domain-list-id "$DOMAIN_LIST_ID" \
  --priority 150 \
  --action BLOCK \
  --block-response NODATA \
  --name "block-custom-domains" \
  --region $AWS_REGION

# 4D. Associate DNS Firewall Rule Group to VPC (Priority > 100; 1-100 reserved)
FW_ASSOC_ID=$(aws route53resolver associate-firewall-rule-group \
  --creator-request-id "fw-assoc-$(date +%s)" \
  --firewall-rule-group-id "$FW_RG_ID" \
  --vpc-id "$VPC_ID" \
  --priority 105 \
  --name "prod-vpc-dns-fw" \
  --mutation-protection DISABLED \
  --region $AWS_REGION \
  --query 'FirewallRuleGroupAssociation.Id' --output text)
```

### Step 5: Cross-Account Private Hosted Zone Sharing

```bash
# Run in Account A (Owner of Private Hosted Zone): Authorize Account B's VPC
aws route53 create-vpc-association-authorization \
  --hosted-zone-id "<PRIV_ZONE_ID>" \
  --vpc VPCRegion=us-east-1,VPCId="<ACCOUNT_B_VPC_ID>"

# Run in Account B (Owner of Spoke VPC): Complete Association
aws route53 associate-vpc-with-hosted-zone \
  --hosted-zone-id "<PRIV_ZONE_ID>" \
  --vpc VPCRegion=us-east-1,VPCId="<ACCOUNT_B_VPC_ID>"

# Optional Hygiene in Account A: Clean up authorization token once associated
aws route53 delete-vpc-association-authorization \
  --hosted-zone-id "<PRIV_ZONE_ID>" \
  --vpc VPCRegion=us-east-1,VPCId="<ACCOUNT_B_VPC_ID>"
```

### Step 6: Modify & Cleanup Commands

```bash
# Update Forwarding Rule Target IPs
aws route53resolver update-resolver-rule \
  --resolver-rule-id "$RULE_ID" \
  --config '{"Name":"forward-corp-local","TargetIps":[{"Ip":"192.168.10.53","Port":53},{"Ip":"192.168.30.53","Port":53}],"ResolverEndpointId":"'$OUTBOUND_EP_ID'"}' \
  --region $AWS_REGION

# Cleanup (Dependency order)
aws route53resolver disassociate-firewall-rule-group --firewall-rule-group-id "$FW_RG_ID" --vpc-id "$VPC_ID" --region $AWS_REGION
aws route53resolver delete-firewall-rule --firewall-rule-group-id "$FW_RG_ID" --firewall-domain-list-id "$MALWARE_LIST_ID" --region $AWS_REGION
aws route53resolver delete-firewall-rule --firewall-rule-group-id "$FW_RG_ID" --firewall-domain-list-id "$DOMAIN_LIST_ID" --region $AWS_REGION
aws route53resolver delete-firewall-domain-list --firewall-domain-list-id "$DOMAIN_LIST_ID" --region $AWS_REGION
aws route53resolver delete-firewall-rule-group --firewall-rule-group-id "$FW_RG_ID" --region $AWS_REGION
aws route53resolver disassociate-resolver-rule --resolver-rule-id "$RULE_ID" --vpc-id "$VPC_ID" --region $AWS_REGION
aws route53resolver delete-resolver-rule --resolver-rule-id "$RULE_ID" --region $AWS_REGION
aws route53resolver delete-resolver-endpoint --resolver-endpoint-id "$INBOUND_EP_ID" --region $AWS_REGION
aws route53resolver delete-resolver-endpoint --resolver-endpoint-id "$OUTBOUND_EP_ID" --region $AWS_REGION
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

- **VPC `+2` Resolver**: Always running implicitly whenever a VPC exists; controlled solely via VPC attributes `enableDnsSupport` (`true`/`false`) and `enableDnsHostnames` (`true`/`false`). There is no start/stop toggle.
- **Inbound & Outbound Endpoints**: Provision persistent managed ENIs inside your subnets (`CREATING` -> `OPERATIONAL` -> `UPDATING` -> `DELETING`). **Important**: Endpoints **cannot be "stopped"** to pause hourly billing—you must **delete** the endpoint (`delete-resolver-endpoint`) when idle.
- **Forwarding Rules & DNS Firewall Associations**:
  - Rules are active the instant `associate-resolver-rule` / `associate-firewall-rule-group` reaches `COMPLETE`.
  - If `MutationProtection` is set to `ENABLED` on a Firewall Rule Group association, spoke account admins cannot disassociate or alter priority (`DISABLED` must be set first by the managing/RAM owner).
  - **Fail-Open vs. Fail-Closed (`update-firewall-config`)**: Controls behavior if DNS Firewall service experiences an internal outage (`ENABLED` = allow queries uninspected for uptime; `DISABLED` = drop queries for zero-trust security).

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    OnPrem["On-Premises Corporate Network"] <-->|"IPsec VPN / Direct Connect"| TGW["AWS Transit Gateway"]
    TGW -->|"Inbound TCP/UDP 53"| InEP["Inbound Endpoint (Hub VPC)"]
    InEP -->|"Resolves"| PHZ["Private Hosted Zone + PrivateLink"]
    Spoke["Spoke VPC Workloads"] -->|"Query to VPC+2 (.2)"| SpokeRes["Spoke VPC+2 Resolver"]
    SpokeRes -->|"Inspects"| DFW["DNS Firewall"]
    SpokeRes -->|"Logs All Queries"| QLogs["Resolver Query Logs -> CloudWatch / S3"]
    SpokeRes -->|"Shared RAM Forwarding Rule"| OutEP["Outbound Endpoint (Hub VPC)"]
    OutEP -->|"Forward TCP/UDP 53"| TGW
```

### Integration 1: Route 53 Resolver + AWS Transit Gateway (Centralized Hub-and-Spoke Hybrid DNS)
- **Source -> Destination**: Spoke VPC workloads + On-Premises DNS <-> Shared Hub VPC Inbound/Outbound Endpoints via [AWS Transit Gateway](./aws-transit-gateway.md).
- **Purpose**: Eliminate paying `$180+/month` per spoke VPC by placing **one** Inbound + Outbound Endpoint pair in the Network Hub VPC, sharing Forwarding Rules to all spoke accounts via **AWS RAM**, and associating all Private Hosted Zones with the Hub VPC (or directly with spoke VPCs).
- **Prerequisites**: Hub VPC and Spoke VPCs attached to TGW (`Available`); TGW Route Tables route `10.0.0.0/8` and on-prem `192.168.0.0/16` cleanly; non-overlapping CIDRs.
- **Network / Ports**: UDP and TCP port `53` between Hub Outbound Endpoint ENIs -> TGW -> VPN/DX -> On-Prem DNS, and On-Prem DNS -> VPN/DX -> TGW -> Hub Inbound Endpoint ENIs. *(Note: Spoke VPCs do NOT need direct TGW routing to Hub Inbound Endpoint to use shared Forwarding Rules—AWS routes shared Outbound rule evaluation internally on the AWS control plane from Spoke `.2` directly through Hub Outbound Endpoint ENIs!)*
- **Troubleshooting**: If shared forwarding rules fail, confirm the Rule Association status is `COMPLETE` on the Spoke VPC and check the Hub Outbound Endpoint SG allows outbound `53` to on-prem IPs.

### Integration 2: Route 53 Resolver + Interface VPC Endpoints (PrivateLink Private DNS)
- **Source -> Destination**: VPC `+2` Resolver / Inbound Endpoint -> [VPC Endpoints (PrivateLink)](./vpc-endpoints.md).
- **Purpose**: Resolve AWS service endpoints (`ssm.us-east-1.amazonaws.com`, `secretsmanager.us-east-1.amazonaws.com`, `execute-api`) to private VPC ENI IPs (`10.x.x.x`) both from inside AWS and optionally from on-premises via Inbound Endpoints!
- **Prerequisites**: VPC `enableDnsSupport=true` and `enableDnsHostnames=true`; Interface Endpoint `private-dns-enabled=true`.
- **Network / Ports**: TCP `443` from workloads to Interface Endpoint ENI Security Group.
- **Verification**: From EC2 inside VPC, `dig +short ssm.us-east-1.amazonaws.com` returns private subnet IPs (`10.x.x.x`), NOT public AWS IPs.

### Integration 3: Route 53 Resolver Query Logging -> CloudWatch Logs / S3
- **Source -> Destination**: VPC `+2` Resolver -> [CloudWatch Logs](../07-Monitoring-and-Observability/cloudwatch-logs.md) or [Amazon S3](../04-Storage/amazon-s3.md).
- **Purpose**: Capture every internal, private, firewall-blocked, and external DNS query made inside every VPC (`srcaddr`, `query_name`, `query_type`, `rcode`, `firewall_rule_action`) for SOC threat hunting and troubleshooting.
- **CLI**:
```bash
QLOG_ID=$(aws route53resolver create-resolver-query-log-config \
  --name "vpc-dns-query-logs" \
  --destination-arn "<CLOUDWATCH_LOG_GROUP_ARN_OR_S3_ARN>" \
  --creator-request-id "qlog-$(date +%s)" \
  --region $AWS_REGION \
  --query 'ResolverQueryLogConfig.Id' --output text)

aws route53resolver associate-resolver-query-log-config \
  --resolver-query-log-config-id "$QLOG_ID" \
  --resource-id "$VPC_ID" \
  --region $AWS_REGION
```

---

## 8. Security and Encryption

- **Preventing DNS Firewall Bypass (`Port 53` Hardening)**:
  - **Critical Security Gap**: Route 53 Resolver DNS Firewall ONLY inspects queries sent to the **VPC `+2` Resolver** (`10.x.0.2` / `169.254.169.253`). If a compromised EC2 instance sends DNS packets directly to `8.8.8.8:53`, it bypasses DNS Firewall completely unless blocked!
  - **Fix**: Block outbound UDP/TCP `53` in your workload Security Groups / Network ACLs (or AWS Network Firewall) to `0.0.0.0/0` — traffic to the VPC `+2` Resolver bypasses Security Group egress filtering on internal AWS link, or explicitly allow UDP/TCP `53` **only** to `<VPC_CIDR_BASE+2>/32` and `169.254.169.253/32`!
- **Inbound Endpoint Security Group Hardening**:
  - Restrict Inbound Endpoint SG ingress UDP/TCP `53` **strictly** to known on-premises DNS forwarder `/32` IPs or corporate RFC1918 CIDRs—never `0.0.0.0/0` (even though Inbound Endpoints sit in private subnets, defense-in-depth requires strict SG sourcing).
- **DNS Firewall Mutation Protection & Fail-Closed**:
  - Set `--mutation-protection ENABLED` on DNS Firewall VPC associations when deploying centralized governance via AWS RAM/Organizations so spoke teams cannot unlink DNS Firewall.
- **Encryption at Rest & In Transit**:
  - Resolver Query Logs exported to S3 or CloudWatch Logs should use SSE-KMS or SSE-S3 encryption.
  - Client-to-Inbound-Endpoint queries support **DNS over HTTPS (DoH)** (`--protocols DoH` / `Do53,DoH`) for encrypted hybrid DNS transit where VPN is unavailable or double-encryption is mandated.

### Security Checklist
- **[Mandatory]** Keep VPC DHCP Options pointing to `AmazonProvidedDNS` (`VPC+2`) unless intentionally replacing VPC DNS; never bypass `.2` unintentionally.
- **[Mandatory]** Restrict Inbound Endpoint Security Groups to corporate DNS CIDRs / specific DNS server `/32` IPs (never `0.0.0.0/0`).
- **[Mandatory]** Prevent DNS Firewall bypass by blocking direct outbound UDP/TCP `53` (`0.0.0.0/0`) in NACLs or Network Firewall so workloads cannot query external `8.8.8.8`/`1.1.1.1`.
- **[Recommended]** Associate AWS Managed Threat Lists (`AWSManagedDomainsMalwareDomainList` & `AWSManagedDomainsBotnetCommandandControl`) via DNS Firewall to every workload VPC.
- **[Recommended]** Enable Route 53 Resolver Query Logging (`create-resolver-query-log-config`) to CloudWatch Logs or encrypted S3.
- **[Optional]** Enable `--protocols DoH` on Inbound/Outbound Endpoints if encrypted DNS transport is required.
- **[Competition-Specific]** Check existing VPC attributes (`enableDnsSupport`, `enableDnsHostnames`) and verify whether spoke/peered VPCs already share a Private Hosted Zone before spinning up expensive Inbound/Outbound endpoints (`Cost Ratio [CR]` optimization!).

---

## 9. Monitoring

### Key CloudWatch Metrics (`Namespace: AWS/Route53Resolver`, Region: `us-east-1`)
| Metric | Dimension | Meaning / Alert Trigger |
|---|---|---|
| `InboundQueryVolume` | `EndpointId` | Number of DNS queries received by Inbound Endpoint ENIs. Sudden drops indicate VPN/DX tunnel loss or on-prem forwarder outage. |
| `OutboundQueryVolume` | `EndpointId` | Queries sent from Outbound Endpoint ENIs to on-prem targets. Watch for spikes or sudden zero drops. |
| `FirewallQueryVolume` | `VpcId` | Total VPC DNS queries evaluated by DNS Firewall. |
| `FirewallBlockedQueryVolume` | `VpcId` | Queries blocked by DNS Firewall. **Alarm if `> 0`** (or sudden spike) -> alerts SOC of malware/C2 beaconing! |
| `FirewallAlertQueryVolume` | `VpcId` | Queries matching `ALERT` rules (dry-run / audit mode before flipping to `BLOCK`). |

### Query Logs, Dashboards & CloudTrail
- **Resolver Query Logs Insights**: Query CloudWatch Logs with Logs Insights to quickly spot top blocked domains:
  ```text
  fields @timestamp, srcaddr, query_name, rcode, firewall_rule_action, firewall_rule_group_id
  | filter firewall_rule_action = "BLOCK"
  | stats count() as blocks by srcaddr, query_name
  | sort blocks desc
  ```
- **CloudTrail Events**: Audit `CreateResolverEndpoint`, `CreateResolverRule`, `AssociateFirewallRuleGroup`, `UpdateFirewallConfig`, `AssociateVPCWithHostedZone` in `us-east-1`.

---

## 10. Verification

### Console Checks
1. **Route 53 -> Resolver -> Inbound/Outbound endpoints**: Both endpoints display green **`Operational`** status and show ≥2 healthy IPs across 2 AZs.
2. **Route 53 -> Resolver -> Rules**: `forward-corp-local` shows `Complete` association with target VPC(s) and valid target IPs.
3. **DNS Firewall -> Rule groups -> Associated VPCs**: Shows `COMPLETE` status.

### CLI & Functional Verification Commands
```bash
# 1. Verify Endpoint Status & Assigned ENI IPs
aws route53resolver list-resolver-endpoints --region us-east-1 \
  --query "ResolverEndpoints[*].{Id:Id,Name:Name,Direction:Direction,Status:Status,IpCount:IpAddressCount}" --output table

aws route53resolver list-resolver-endpoint-ip-addresses --resolver-endpoint-id "$INBOUND_EP_ID" --region us-east-1 --output table

# 2. Verify Forwarding Rules & VPC Associations
aws route53resolver list-resolver-rule-associations --region us-east-1 \
  --query "ResolverRuleAssociations[*].{RuleId:ResolverRuleId,VpcId:VPCId,Status:Status}" --output table

# 3. Verify DNS Firewall Associations & Fail-Open Status
aws route53resolver list-firewall-rule-group-associations --region us-east-1 --output table
aws route53resolver get-firewall-config --resource-id "$VPC_ID" --region us-east-1

# 4. Live Test from Inside VPC (via SSM Session Manager)
# Verify VPC+2 resolver answers PHZ record and forwards corp.local
dig @10.10.0.2 db-primary.aws.internal +short
dig @10.10.0.2 ad.corp.local +short

# 5. Live Test DNS Firewall Block (should return NXDOMAIN or empty NODATA)
dig @10.10.0.2 malicious-c2.example
```

### Expected vs. Failure Indicators
- **Success**: Endpoints `OPERATIONAL`; PHZ returns `10.x.x.x`; forwarded domain returns `192.168.x.x`; blocked domain returns `NXDOMAIN` or `NOERROR` with 0 answers (`NODATA`) and writes an event into Resolver Query Logs.
- **Failure**: Endpoints stuck in `ACTION_NEEDED` (subnet out of IPs or deleted subnet), forwarded query times out (`connection timed out; no servers could be reached`), or Private Hosted Zone fails across VPC peering.

---

## 11. Troubleshooting

### Issue 1: Forwarded Queries (`corp.local`) Time Out from EC2 in VPC
- **Symptom**: `dig ad.corp.local` hangs for 10+ seconds and returns `SERVFAIL` or `connection timed out`.
- **Diagnosis**: Outbound Endpoint cannot reach the on-premises DNS IP over port `53`, or the Forwarding Rule is not associated with the EC2 instance's VPC.
- **Diagnostic Commands**:
  ```bash
  aws route53resolver list-resolver-rule-associations --filters Name=VPCId,Values="$VPC_ID" --region us-east-1
  aws ec2 describe-security-groups --group-ids "$SG_OUTBOUND" --region us-east-1
  aws ec2 describe-route-tables --filters Name=association.subnet-id,Values="$SUBNET_A" --region us-east-1
  ```
- **Root Cause**: Missing route for `192.168.0.0/16 -> tgw-xxx` (or `vgw-xxx`) in the Outbound Endpoint's subnet route table, on-prem firewall blocking UDP/TCP `53` from the Outbound Endpoint ENI IPs, or missing return route on-prem back to the Hub VPC CIDR.
- **Fix**: Add `192.168.0.0/16` route in the Outbound Endpoint's subnet route table, allow UDP/TCP `53` in both directions (Outbound EP SG & on-prem firewall), and ensure Forwarding Rule is associated with the querying VPC.
- **Verification**: `dig @10.10.0.2 ad.corp.local` responds in `< 50 ms` with `NOERROR`.

### Issue 2: On-Premises Servers Cannot Resolve AWS Private Hosted Zone via Inbound Endpoint
- **Symptom**: On-prem DNS forwarder times out querying Inbound Endpoint IP (`10.10.11.53`).
- **Diagnosis**: Inbound Endpoint SG rejects UDP/TCP `53`, subnet NACL blocks ephemeral `1024-65535` outbound responses, or the Private Hosted Zone is NOT associated with the Hub VPC where the Inbound Endpoint lives!
- **Diagnostic Commands**:
  ```bash
  aws route53 get-hosted-zone --id "$PRIV_ZONE_ID" --query 'VPCs'
  aws ec2 describe-security-groups --group-ids "$SG_INBOUND" --region us-east-1
  aws ec2 describe-network-acls --filters Name=association.subnet-id,Values="$SUBNET_A" --region us-east-1
  ```
- **Root Cause**: Either the PHZ wasn't associated with the Hub VPC containing the Inbound Endpoint, or NACL/SG blocked port `53` / ephemeral return ports.
- **Fix**: Associate the PHZ with the Hub VPC (`associate-vpc-with-hosted-zone`), open Inbound UDP/TCP `53` on Inbound EP SG from on-prem CIDR, and verify NACL allows UDP/TCP `53` inbound + `1024-65535` outbound.
- **Verification**: From on-prem (or simulated peer), `dig @10.10.11.53 db.aws.internal` returns private IP.

### Issue 3: Private Hosted Zone Resolution Fails Across VPC Peering / Cross-Account
- **Symptom**: Workloads in `Spoke-VPC` cannot resolve `db.corp.internal` hosted in `Hub-VPC`, even though VPC Peering is `active`.
- **Diagnosis**: VPC Peering allows IP packet routing, NOT automatic Private Hosted Zone sharing—the PHZ must be explicitly associated with `Spoke-VPC`!
- **Diagnostic Commands**:
  ```bash
  aws route53 list-hosted-zones-by-vpc --vpc-id "<SPOKE_VPC_ID>" --vpc-region us-east-1
  ```
- **Root Cause**: `Spoke-VPC` was never authorized/associated with the PHZ, or `Spoke-VPC` has `enableDnsHostnames=false`.
- **Fix**: Enable `enableDnsSupport` and `enableDnsHostnames` on `Spoke-VPC`, run `create-vpc-association-authorization` (if cross-account), and run `associate-vpc-with-hosted-zone` for `Spoke-VPC`.
- **Verification**: `list-hosted-zones-by-vpc` includes `corp.internal` and `dig db.corp.internal` succeeds inside `Spoke-VPC`.

### Issue 4: DNS Firewall Fails to Block Malicious Domain
- **Symptom**: Instance successfully resolves `malicious-c2.example` despite DNS Firewall association.
- **Diagnosis**: Instance `/etc/resolv.conf` points to `8.8.8.8` instead of `10.x.0.2` (bypassing VPC resolver), OR an earlier `ALLOW` rule with lower priority number (`50`) matched before the `BLOCK` rule (`100`).
- **Diagnostic Commands**:
  ```bash
  # Check /etc/resolv.conf on instance via SSM, and inspect Firewall rules sorted by priority
  aws route53resolver list-firewall-rules --firewall-rule-group-id "$FW_RG_ID" --region us-east-1 --output table
  ```
- **Root Cause**: Workload sent DNS directly to an external public resolver (`8.8.8.8`) or rule priority conflict.
- **Fix**: Enforce `/etc/resolv.conf` uses `10.x.0.2` (`AmazonProvidedDNS` DHCP option), block outbound port `53` to `0.0.0.0/0` in NACLs/Network Firewall, and adjust rule priorities so explicit `BLOCK` evaluates before broad `ALLOW`.
- **Verification**: Resolver Query Logs record `"firewall_rule_action": "BLOCK"` and `dig malicious-c2.example` returns `NXDOMAIN`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
- **VPC `+2` Resolver & Private Hosted Zone Associations**: **$0.00** (queries to Private Hosted Zones still follow standard Route 53 query pricing, `$0.40/million`, unless Alias to AWS services).
- **Inbound & Outbound Resolver Endpoints**: **`$0.125` per ENI per hour** (`~$90/month` per ENI; minimum 2 ENIs per endpoint = **`~$180/month`** per Inbound or Outbound endpoint, **`~$360/month`** for a pair!).
- **DNS Queries through Endpoints**: `$0.40` per million queries (first 1B/month).
- **DNS Firewall**: `$0.0006` per domain name per rule group/month (for custom lists) + `$0.60` per million queries inspected (`$0.40` after 1B).
- **Resolver Query Logs**: Standard CloudWatch Logs ingestion/storage (`$0.50/GB`) or S3 storage.

### Cost Traps & Optimization
- **Trap 1 — Endpoint Sprawl**: Creating Inbound/Outbound endpoints in every spoke VPC wastes `~$360/month × N VPCs`. **Always centralize** in 1 Shared Hub VPC and share Forwarding Rules via AWS RAM!
- **Trap 2 — Paying for Endpoints When You Only Need AWS-to-AWS Private DNS**: You do **NOT** need Inbound/Outbound endpoints for cross-VPC or cross-account AWS DNS! Simply associate the **Private Hosted Zone** directly with each VPC for **$0/hour**.
- **Trap 3 — Competition Cost Ratio `[CR]` Penalty**: Never leave idle Resolver Endpoints running in labs/competitions if hybrid on-prem DNS isn't required.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Disassociate and delete DNS Firewall artifacts
aws route53resolver disassociate-firewall-rule-group --firewall-rule-group-id "$FW_RG_ID" --vpc-id "$VPC_ID" --region us-east-1
aws route53resolver delete-firewall-rule --firewall-rule-group-id "$FW_RG_ID" --firewall-domain-list-id "$MALWARE_LIST_ID" --region us-east-1
aws route53resolver delete-firewall-rule --firewall-rule-group-id "$FW_RG_ID" --firewall-domain-list-id "$DOMAIN_LIST_ID" --region us-east-1
aws route53resolver delete-firewall-domain-list --firewall-domain-list-id "$DOMAIN_LIST_ID" --region us-east-1
aws route53resolver delete-firewall-rule-group --firewall-rule-group-id "$FW_RG_ID" --region us-east-1

# 2. Disassociate and delete Forwarding Rules (unshare RAM first if shared)
aws route53resolver disassociate-resolver-rule --resolver-rule-id "$RULE_ID" --vpc-id "$VPC_ID" --region us-east-1
aws route53resolver delete-resolver-rule --resolver-rule-id "$RULE_ID" --region us-east-1

# 3. Delete Inbound and Outbound Endpoints (immediately stops $0.125/hr/ENI charges)
aws route53resolver delete-resolver-endpoint --resolver-endpoint-id "$INBOUND_EP_ID" --region us-east-1
aws route53resolver delete-resolver-endpoint --resolver-endpoint-id "$OUTBOUND_EP_ID" --region us-east-1
```

---

## 13. Competition Quick Notes

- **VPC `+2` Math**: In VPC `10.10.0.0/16`, DNS is at **`10.10.0.2`** (and link-local **`169.254.169.253`**). Remember: `.0` = network, `.1` = VPC router, `.2` = AWS DNS, `.3` = reserved, `.255` = broadcast.
- **Inbound vs. Outbound Direction Memory Trick**:
  - **Inbound** = DNS queries coming **IN** to AWS from on-premises.
  - **Outbound** = DNS queries going **OUT** of AWS to on-premises.
- **PHZ vs. Resolver Endpoints Rule**:
  - AWS VPC <-> AWS VPC (same or different accounts): Use **Private Hosted Zone VPC Association** (Free!).
  - AWS VPC <-> On-Premises DNS: Use **Route 53 Resolver Inbound/Outbound Endpoints + Forwarding Rules**.
- **DNS Firewall Rule Priority**: Priorities `1–100` are reserved for AWS/special associations when attaching Rule Groups to VPCs—start VPC associations at `101+`. Remember to block direct outbound port `53` to `0.0.0.0/0` so apps can't bypass DNS Firewall via `8.8.8.8`.
- **Rapid CLI One-Liners**:
  ```bash
  aws route53resolver list-resolver-endpoints --region us-east-1 --output table
  aws route53resolver list-resolver-rules --region us-east-1 --output table
  aws route53resolver list-firewall-rule-group-associations --region us-east-1 --output table
  ```

---

## 14. Official References

- [Getting Started with Route 53 VPC Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-getting-started.html)
- [Forwarding Inbound DNS Queries to Your VPCs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries.html)
- [Forwarding Outbound DNS Queries to Your Network](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-outbound-queries.html)
- [Route 53 Resolver DNS Firewall](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html)
- [Associating an Amazon VPC and a Private Hosted Zone Across Different Accounts](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs-different-accounts.html)
- [AWS CLI v2 Route 53 Resolver Reference](https://docs.aws.amazon.com/cli/latest/reference/route53resolver/index.html)
