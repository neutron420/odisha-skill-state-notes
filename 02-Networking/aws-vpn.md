# AWS VPN (Site-to-Site VPN & Client VPN)

## 1. Introduction

**AWS VPN** provides managed, encrypted private connectivity into Amazon VPCs and AWS Transit Gateways over the public internet using two distinct services:

1. **AWS Site-to-Site VPN**: Establishes encrypted **IPsec** tunnels between your **on-premises data center or branch router** (represented by a **Customer Gateway [CGW]**) and AWS (**Virtual Private Gateway [VGW]** for a single VPC, or **AWS Transit Gateway [TGW]** for multi-VPC hub-and-spoke networks). Every Site-to-Site VPN provisions **two independent redundant IPsec tunnels** across separate AWS Availability Zones for high availability.
2. **AWS Client VPN**: A fully managed **OpenVPN-based TLS remote-access service** enabling individual remote engineers and laptops (Windows, macOS, Linux, iOS, Android) to securely access AWS VPCs and connected on-premises resources using **Mutual TLS certificates**, **Active Directory**, or **SAML 2.0 SSO (IAM Identity Center / Okta / Azure AD)** without maintaining self-hosted OpenVPN/WireGuard bastions.

### Real-World & Competition Use Cases
- **Hybrid Cloud / Rapid On-Premises Onboarding**: Connecting a corporate headquarters firewall (Palo Alto, Cisco ASA/ISR, Fortinet, strongSwan, pfSense) to AWS within 5 minutes while waiting months for fiber circuits.
- **Direct Connect Encrypted Backup**: Running Site-to-Site VPN over the internet (or over a Direct Connect Public VIF) as an encrypted failover path if an [AWS Direct Connect](./aws-direct-connect.md) link goes down.
- **Zero-Bastion Remote Administration**: Granting developers private access to RDS databases, internal EKS APIs, and EC2 apps via **AWS Client VPN** without opening public SSH (`22`) or RDP (`3389`) ports.
- **Competition Scenarios (IndiaSkills / WSC2024)**: Troubleshooting broken Site-to-Site VPN tunnels (mismatched IKEv2/PSK/BGP ASN/Route Propagation), or provisioning a TGW VPN attachment with dynamic BGP and CloudWatch tunnel-state alarms.

### Site-to-Site VPN vs. Client VPN vs. Direct Connect

| Feature | AWS Site-to-Site VPN | AWS Client VPN | AWS Direct Connect |
| :--- | :--- | :--- | :--- |
| **Use Case** | Network-to-network (Office/DC <-> AWS) | User device-to-network (Laptop <-> AWS) | Dedicated private fiber (DC <-> AWS) |
| **Protocol / Encryption** | IPsec (`IKEv1`/`IKEv2`, ESP, NAT-T `UDP 4500`) | TLS / OpenVPN (`TCP 443` or `UDP 443`) | Layer 1/2 fiber (optional **MACsec** / IPsec over VIF) |
| **Routing** | Dynamic **BGP** or Static routes | Static Client VPN Route Table + **Authorization Rules** | Dynamic **BGP** (Private / Public / Transit VIFs) |
| **Bandwidth Limit** | Up to **1.25 Gbps** per IPsec tunnel (scalable via **TGW ECMP** across multiple tunnels) | Scales automatically per connected client sessions | **50 Mbps – 100 Gbps+** dedicated/hosted links |
| **Acceleration Option** | **Global Accelerator** integration (requires **TGW** attachment) | Not applicable (connects to regional endpoint ENIs) | Physical private fiber (lowest predictable latency) |

### When to Use vs. When NOT to Use
- **Use AWS Site-to-Site VPN when**: You need fast, low-cost, encrypted site-to-site hybrid connectivity (<1.25 Gbps per tunnel or multi-tunnel ECMP over TGW) or an encrypted failover link for Direct Connect.
- **Use AWS Client VPN when**: Remote employees need authenticated, audited, group-authorized private access into VPCs without public bastion hosts.
- **Do NOT use AWS VPN when**: You require guaranteed low-jitter 10–100 Gbps throughput without public internet variability -> use **[AWS Direct Connect](./aws-direct-connect.md)**. For simple single-instance CLI administration, **[AWS Systems Manager Session Manager](../06-IAM-and-Security/aws-systems-manager.md)** requires zero VPN endpoint hourly fees.

---

## 2. Architecture

### A. AWS Site-to-Site VPN Architecture
1. **AWS Gateway Target**:
   - **Virtual Private Gateway (VGW)**: Attached to **1 VPC** only (active/passive tunnel failover; max 1.25 Gbps total; supports VPC **Route Propagation**).
   - **AWS Transit Gateway (TGW)**: Scales across thousands of VPCs, supports **ECMP (Equal-Cost Multi-Path)** across active BGP tunnels to aggregate >1.25 Gbps bandwidth, and unlocks **Accelerated Site-to-Site VPN** (routes user IPsec UDP `4500` packets onto the AWS Global Accelerator backbone at the nearest Edge POP).
2. **Customer Gateway (CGW)**: Logical AWS representation of your on-premises router's **public static IPv4** (or NAT device public IP) and **BGP ASN** (e.g., `65000`).
3. **Dual IPsec Tunnels**: AWS terminates Tunnel 1 and Tunnel 2 in two separate AZs, each with its own AWS public endpoint IP, `/30` inside link-local APIPA IPv4 CIDR (`169.254.x.x/30`), and Pre-Shared Key (PSK) or ACM Private CA certificate.
4. **Protocol Details**:
   - **IKE Phase 1**: Negotiates SA using **IKEv2** (recommended) or IKEv1 over **UDP `500`** (switches to **UDP `4500`** if **NAT-T** detects a NAT device).
   - **IPsec Phase 2**: Encrypts payloads using **ESP (IP Protocol `50`)** or **UDP `4500`** when NAT-T is active.
   - **BGP Peering**: Runs inside the encrypted tunnel over the `169.254.x.x/30` inside IPs (TCP `179`) to advertise VPC CIDRs and learn on-premises CIDRs dynamically.

### B. AWS Client VPN Architecture
1. **Client VPN Endpoint**: Regional TLS termination service configured with a non-overlapping **Client CIDR Block** (between `/22` and `/12`, e.g., `172.16.0.0/22`).
2. **Authentication**: Mutual TLS (`certificate-authentication`), Managed AD / AD Connector (`directory-service-authentication`), or SAML 2.0 (`federated-authentication`).
3. **Target Network Associations**: Associating VPC subnet(s) provisions **Client VPN ENIs** inside those subnets (transitioning the endpoint from `pending-associate` to `available`). Traffic entering the VPC undergoes **Source NAT (SNAT)** to the Client VPN ENI's private IP—meaning VPC workloads see traffic arriving from the Client VPN ENI subnet IP!
4. **Authorization Rules & Route Table**:
   - **Authorization Rules** act as stateful Layer 3 allowlists specifying which CIDR block (`10.0.0.0/16`) which AD/SSO group (or all users) may reach.
   - **Client VPN Route Table** directs client traffic toward associated target subnets (or onward via VPC Peering / TGW / IGW if `0.0.0.0/0` full-tunnel is enabled).

### Architecture Diagram (Site-to-Site VPN + Client VPN Hybrid Topology)

```mermaid
flowchart LR
    OnPrem["On-Prem Firewall / CGW (BGP ASN 65000)"] -->|"Tunnel 1: IPsec + BGP (169.254.10.0/30)"| TGW["AWS Transit Gateway (ASN 64512)"]
    OnPrem -->|"Tunnel 2: IPsec + BGP (169.254.10.4/30)"| TGW
    TGW <-->|"TGW Attachment"| VPC["Production VPC (10.10.0.0/16)"]
    Laptop["Remote Engineer (OpenVPN / AWS Client)"] -->|"TLS UDP/TCP 443 (Mutual TLS / SSO)"| CVPN["AWS Client VPN Endpoint (172.16.0.0/22)"]
    CVPN -->|"SNAT via Client VPN ENI + Auth Rule"| VPC
    VPC -->|"10.10.11.0/24"| App["Private App / RDS Tiers"]
```

---

## 3. Prerequisites

1. **AWS Region**: **`us-east-1`** (`N. Virginia`).
2. **IAM Role / Permissions**:
   - Inspect `LabRole` / `HengHaTeamRole` permissions before launching.
   - Required permissions:
     - Site-to-Site VPN: `ec2:CreateCustomerGateway`, `CreateVpnGateway`, `AttachVpnGateway`, `CreateVpnConnection`, `EnableVgwRoutePropagation`, `ModifyVpnTunnelOptions`, `CreateTransitGateway`
     - Client VPN: `ec2:CreateClientVpnEndpoint`, `AssociateClientVpnTargetNetwork`, `AuthorizeClientVpnIngress`, `CreateClientVpnRoute`, `ExportClientVpnClientConfiguration`, `acm:ImportCertificate`, `logs:CreateLogGroup`
3. **Network & Certificate Prerequisites**:
   - **Non-overlapping CIDRs**: On-premises CIDR (e.g., `192.168.0.0/16`), VPC CIDR (`10.10.0.0/16`), and Client VPN CIDR (`172.16.0.0/22`, size `/22` to `/12`) **must NOT overlap**.
   - **Site-to-Site**: Public static IPv4 of the on-premises firewall/CGW (and local BGP ASN if dynamic routing is used; AWS default VGW/TGW ASN is `64512`). On-premises perimeter firewall must allow **UDP `500`**, **UDP `4500`**, and **IP Protocol `50` (ESP)** to AWS tunnel endpoints.
   - **Client VPN**: Server TLS certificate in **AWS Certificate Manager (ACM)** in `us-east-1` (plus root CA / client cert imported into ACM if using Mutual TLS, or AWS IAM Identity Center / SAML metadata if using SSO).
4. **Local CLI Tools**: AWS CLI v2, `openssl` / `easy-rsa` (for generating mutual TLS test certificates), and AWS VPN Client / OpenVPN client for live testing.

---

## 4. AWS Console: Complete Implementation

### Part A — AWS Site-to-Site VPN (TGW or VGW with Dynamic BGP)
1. Confirm top-right region is **`us-east-1`**. Search **`VPC`** -> open **VPC Dashboard**.
2. **Create Customer Gateway**:
   - Left menu under **Virtual private network (VPN)** -> **Customer gateways** -> **Create customer gateway**.
   - **Name tag**: `hq-firewall-cgw`.
   - **BGP ASN**: `65000` (must match your on-prem router's BGP ASN).
   - **IP address**: Enter your on-premises router's **public static IPv4** (e.g., `203.0.113.10`).
   - **Certificate ARN**: Leave blank for Pre-Shared Key (PSK) auth, or select ACM Private CA cert for certificate auth.
   - Click **Create customer gateway**.
3. **Create Virtual Private Gateway (skip if attaching to Transit Gateway)**:
   - Left menu -> **Virtual private gateways** -> **Create virtual private gateway**.
   - **Name tag**: `prod-vgw`.
   - **ASN**: **`Amazon default ASN`** (`64512`) or custom private ASN (`64512–65534`).
   - Click **Create virtual private gateway** -> select `prod-vgw` -> **Actions -> Attach to VPC** -> select `prod-vpc` -> **Attach to VPC**.
   - **CRITICAL**: Open **Route tables** -> select your Private Route Table(s) -> **Route propagation** tab -> **Edit route propagation** -> check **Enable** for `prod-vgw` -> **Save**. (Without this, BGP routes learned by VGW never enter VPC route tables!).
4. **Create Site-to-Site VPN Connection**:
   - Left menu -> **Site-to-Site VPN connections** -> **Create VPN connection**.
   - **Name tag**: `hq-to-aws-vpn`.
   - **Target gateway type**: Select **`Transit gateway`** (recommended for ECMP/Acceleration/multi-VPC) or **`Virtual private gateway`** (`prod-vgw`).
   - **Customer gateway ID**: Select `hq-firewall-cgw`.
   - **Routing options**: Select **`Dynamic (requires BGP)`** (or `Static` if on-prem router lacks BGP, then enter static on-prem CIDRs).
   - **Enable acceleration**: Check only if attached to **Transit Gateway** and low-latency edge entry via Global Accelerator is required (adds hourly/data cost).
   - Expand **Tunnel 1 options** & **Tunnel 2 options**:
     - Leave **Inside IPv4 CIDR** blank for auto-assigned `169.254.x.x/30` or specify custom `169.254.x.x/30` ranges.
     - Under **Startup action**, choose **`Start`** (AWS initiates IKE) or `Add` (on-prem initiates).
     - Restrict **IKE version** to **`ikev2`** and **Phase 1/Phase 2 encryption** to **`AES256`** / **`SHA2-256`** / **DH Group `14`+**.
     - Enable **Tunnel activity logging** -> select CloudWatch Log Group `/aws/vpn/s2s-logs`.
   - Click **Create VPN connection**.
5. Once **State** becomes **`Available`**, click **Download configuration** -> select your firewall vendor (Cisco, Palo Alto, Fortinet, strongSwan, Generic) to obtain both tunnel public IPs, inside BGP `169.254.x.x` IPs, and Pre-Shared Keys.

### Part B — AWS Client VPN (Mutual TLS + Split-Tunnel)
1. *(Prerequisite)* Ensure Server Certificate ARN (and Root/Client Certificate ARN) is present in **ACM (`us-east-1`)**.
2. In **VPC** left menu under **Virtual private network (VPN)** -> **Client VPN endpoints** -> **Create Client VPN endpoint**.
3. Configure **Details**:
   - **Name tag**: `prod-remote-client-vpn`.
   - **Client IPv4 CIDR**: `172.16.0.0/22` (must be `/22` to `/12`, non-overlapping with VPC `10.10.0.0/16`).
   - **Server certificate ARN**: Select the ACM server cert (`vpn.internal.example.com`).
   - **Authentication options**: Check **Use mutual authentication** -> select **Client certificate ARN** (or check **Use user-based authentication -> Federated authentication** and select your IAM SAML Provider for SSO).
   - **Connection logging**: Check **Yes** -> select CloudWatch Log Group `/aws/vpn/clientvpn-logs`.
   - **Transport protocol**: **`UDP`** (best performance; choose `TCP` `443` only if strict corporate firewalls block UDP `443`).
   - **Split-tunnel**: **Checked** (recommended so only AWS/corporate routes traverse VPN while general web traffic stays local; uncheck only if forcing all laptop internet traffic through AWS VPC NAT/Firewall).
   - **VPC ID** & **Security group IDs**: Select `prod-vpc` and a dedicated `ClientVPN-ENI-SG` (allows outbound to `App-SG`/`DB-SG`; inbound needs no public rules because VPN runs on UDP/TCP `443` managed outer listener).
   - **Tags**: `Name=prod-remote-client-vpn`, `env=prod`, `owner=team`.
4. Click **Create Client VPN endpoint**. Status is initially **`Pending-associate`**.
5. **Associate Target Network(s)**:
   - Open the endpoint -> **Target network associations** tab -> **Associate target network** -> select `prod-vpc` and **Private Subnet AZ-a** (repeat for **AZ-b** for Multi-AZ HA). Wait ~3–5 minutes until status transitions to **`Available`**.
6. **Add Authorization Rule**:
   - Open **Authorization rules** tab -> **Add authorization rule** -> **Destination network to enable access**: `10.10.0.0/16` (or `0.0.0.0/0` for full tunnel) -> **Grant access to**: **Allow access to all users** (for Mutual TLS) or specific AD/SSO Group SID -> **Add authorization rule**.
7. **Configure Route Table (for Peered/TGW/Internet destinations)**:
   - **Route table** tab automatically contains `10.10.0.0/16` via the associated subnet. Click **Create route** only if clients also need access to `192.168.0.0/16` (on-prem via TGW/VGW) or `0.0.0.0/0` (internet).
8. Click **Download client configuration** to export the `.ovpn` profile.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Environment Context
```bash
export AWS_REGION="us-east-1"
aws configure set region us-east-1
```

### 5.2 AWS Site-to-Site VPN (TGW Attachment + IKEv2 + CloudWatch Logs)
```bash
# 1. Create CloudWatch Log Group for VPN Tunnel Logs
aws logs create-log-group --log-group-name /aws/vpn/s2s-logs --region "$AWS_REGION"
S2S_LOG_ARN="arn:aws:logs:us-east-1:<ACCOUNT_ID>:log-group:/aws/vpn/s2s-logs"

# 2. Create Customer Gateway representing on-prem router
CGW_ID=$(aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip 203.0.113.10 \
  --bgp-asn 65000 \
  --tag-specifications "ResourceType=customer-gateway,Tags=[{Key=Name,Value=hq-firewall-cgw},{Key=env,Value=prod}]" \
  --region "$AWS_REGION" \
  --query "CustomerGateway.CustomerGatewayId" --output text)
echo "CGW_ID=$CGW_ID"

# 3. Create Site-to-Site VPN attached to Transit Gateway (or replace --transit-gateway-id with --vpn-gateway-id <VGW_ID>)
VPN_ID=$(aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id "$CGW_ID" \
  --transit-gateway-id <TGW_ID> \
  --options '{
    "StaticRoutesOnly": false,
    "EnableAcceleration": false,
    "TunnelOptions": [
      {
        "TunnelInsideCidr": "169.254.10.0/30",
        "IKEVersions": [{"Value": "ikev2"}],
        "LogOptions": {"CloudWatchLogOptions": {"LogEnabled": true, "LogGroupArn": "'"$S2S_LOG_ARN"'"}}
      },
      {
        "TunnelInsideCidr": "169.254.10.4/30",
        "IKEVersions": [{"Value": "ikev2"}],
        "LogOptions": {"CloudWatchLogOptions": {"LogEnabled": true, "LogGroupArn": "'"$S2S_LOG_ARN"'"}}
      }
    ]
  }' \
  --tag-specifications "ResourceType=vpn-connection,Tags=[{Key=Name,Value=hq-to-aws-vpn},{Key=env,Value=prod}]" \
  --region "$AWS_REGION" \
  --query "VpnConnection.VpnConnectionId" --output text)
echo "VPN_ID=$VPN_ID"
```
- **What it does**: Creates a CGW and provisions a dual-tunnel IPsec VPN attached to `<TGW_ID>` using BGP (`StaticRoutesOnly=false`), IKEv2 on both tunnels, and tunnel logging to CloudWatch.
- **Expected output**: `CGW_ID=cgw-0abc...`, `VPN_ID=vpn-0def...`.
- *(If using a VGW instead of TGW, enable VPC route propagation)*:
  ```bash
  aws ec2 enable-vgw-route-propagation --route-table-id <PRIVATE_RT_ID> --gateway-id <VGW_ID> --region "$AWS_REGION"
  ```

Inspect Tunnel IPs and Status:
```bash
aws ec2 describe-vpn-connections \
  --vpn-connection-ids "$VPN_ID" \
  --query "VpnConnections[0].{State:State,Tunnels:VgwTelemetry[*].{OutsideIP:OutsideIpAddress,Status:Status,Reason:StatusMessage,Routes:AcceptedRouteCount}}" \
  --region "$AWS_REGION"
```

### 5.3 AWS Client VPN (Mutual TLS + Split-Tunnel + Associations + Authorization)
```bash
# 1. Create CloudWatch Log Group & Stream for Client VPN Connection Logs
aws logs create-log-group --log-group-name /aws/vpn/clientvpn-logs --region "$AWS_REGION"
aws logs create-log-stream --log-group-name /aws/vpn/clientvpn-logs --log-stream-name connections --region "$AWS_REGION"

# 2. Create Client VPN Endpoint
CVPN_ID=$(aws ec2 create-client-vpn-endpoint \
  --client-cidr-block 172.16.0.0/22 \
  --server-certificate-arn arn:aws:acm:us-east-1:<ACCOUNT_ID>:certificate/<SERVER_CERT_ID> \
  --authentication-options Type=certificate-authentication,MutualAuthentication="{ClientRootCertificateChainArn=arn:aws:acm:us-east-1:<ACCOUNT_ID>:certificate/<CLIENT_CA_CERT_ID>}" \
  --connection-log-options Enabled=true,CloudWatchLogGroup=/aws/vpn/clientvpn-logs,CloudWatchLogStream=connections \
  --transport-protocol udp \
  --vpn-port 443 \
  --split-tunnel \
  --vpc-id <VPC_ID> \
  --security-group-ids <CVPN_ENI_SG_ID> \
  --tag-specifications "ResourceType=client-vpn-endpoint,Tags=[{Key=Name,Value=prod-remote-client-vpn},{Key=env,Value=prod}]" \
  --region "$AWS_REGION" \
  --query "ClientVpnEndpointId" --output text)
echo "CVPN_ID=$CVPN_ID"
```
- **What it does**: Creates a Mutual-TLS split-tunnel Client VPN endpoint on `UDP 443` with CloudWatch connection logging.
- **Key parameters**:
  - `--client-cidr-block 172.16.0.0/22`: IP pool leased to connecting user devices.
  - `--split-tunnel`: Pushes only authorized routes rather than capturing `0.0.0.0/0`.
  - `--vpn-port 443`: Allowed values `443` (recommended) or `1194`.
- **Capture**: `$CVPN_ID` (`cvpn-endpoint-0123...`).

Associate target subnets across 2 AZs, authorize access, and export `.ovpn` client config:
```bash
# 3. Associate Private Subnets across 2 AZs (moves status from pending-associate -> available)
ASSOC_A=$(aws ec2 associate-client-vpn-target-network --client-vpn-endpoint-id "$CVPN_ID" --subnet-id <PRIV_SUBNET_A> --region "$AWS_REGION" --query "AssociationId" --output text)
ASSOC_B=$(aws ec2 associate-client-vpn-target-network --client-vpn-endpoint-id "$CVPN_ID" --subnet-id <PRIV_SUBNET_B> --region "$AWS_REGION" --query "AssociationId" --output text)

# 4. Authorize access to the VPC CIDR
aws ec2 authorize-client-vpn-ingress \
  --client-vpn-endpoint-id "$CVPN_ID" \
  --target-network-cidr 10.10.0.0/16 \
  --authorize-all-groups \
  --description "Allow VPN clients to access Prod VPC" \
  --region "$AWS_REGION"

# 5. Add extra route if clients need to reach a peered/on-prem CIDR (e.g. 10.20.0.0/16) via Subnet A
aws ec2 create-client-vpn-route \
  --client-vpn-endpoint-id "$CVPN_ID" \
  --destination-cidr-block 10.20.0.0/16 \
  --target-vpc-subnet-id <PRIV_SUBNET_A> \
  --description "Route to Spoke VPC via TGW/Peering" \
  --region "$AWS_REGION"

# 6. Export .ovpn client configuration template
aws ec2 export-client-vpn-client-configuration \
  --client-vpn-endpoint-id "$CVPN_ID" \
  --region "$AWS_REGION" \
  --output text > client-config.ovpn
```
*(Remember: For Mutual TLS, append the client's `<cert>...</cert>` and `<key>...</key>` blocks inside `client-config.ovpn` before distributing to the endpoint user!)*

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: Both AWS Site-to-Site VPN and AWS Client VPN are **AWS-managed continuously active control/data-plane gateways**—neither offers an EC2-like "Stop/Start" button to pause hourly billing while keeping the connection allocated. However, individual connections, tunnels, target associations, and client sessions follow well-defined lifecycle transitions.

### A. Site-to-Site VPN Lifecycle
```text
VPN Connection States:
  pending --> available (tunnels provisioned; ready for IKE negotiation)
  deleting --> deleted

Individual Tunnel States (VgwTelemetry):
  DOWN <--> UP (IKE Phase 1 + IPsec Phase 2 SA established; BGP ESTABLISHED if dynamic)
```
- **Modify / Restart Tunnels (`modify-vpn-tunnel-options` / `modify-vpn-connection`)**: Modifying tunnel PSK, IKE version, or migrating from VGW to TGW briefly resets the affected tunnel (`DOWN` -> `UP`), while the **second tunnel continues carrying traffic** if HA is configured on the CGW!
- **Disable / Pause**: You cannot "stop" billing on a Site-to-Site VPN without deleting it; to temporarily sever traffic without deletion, revoke VPC Route Propagation or update the CGW/TGW route table.

### B. Client VPN Lifecycle
```text
Endpoint States:
  pending-associate (no subnets attached; clients CANNOT connect)
     |-- associate-client-vpn-target-network --> associating --> available (clients connect)
     |-- disassociate-client-vpn-target-network (all subnets) --> pending-associate
  deleting --> deleted
```
- **Temporarily Disable User Access**: Either disassociate target networks (`pending-associate`, which also stops per-association ENI hourly charges while keeping endpoint config—though endpoint existence itself has no separate hourly charge beyond associations!), revoke authorization rules (`revoke-client-vpn-ingress`), import a **Certificate Revocation List (CRL)** (`import-client-vpn-client-certificate-revocation-list`), or terminate an active session immediately (`terminate-client-vpn-connections`).

---

## 7. Service-to-Service Integration

### Integration 1: Site-to-Site VPN + AWS Transit Gateway (ECMP + Accelerated VPN)
- **Source / Destination**: On-Premises CGW(s) <-> **[AWS Transit Gateway](./aws-transit-gateway.md)** <-> Multiple Spoke VPCs (`10.10.0.0/16`, `10.20.0.0/16`).
- **Purpose**: Aggregates throughput **beyond 1.25 Gbps** by enabling **TGW ECMP** across multiple dynamic BGP VPN tunnels, AND optionally enables **Accelerated Site-to-Site VPN** (Global Accelerator edge ingress) to avoid public internet jitter.
- **Prerequisites**: BGP dynamic routing (`StaticRoutesOnly=false`), identical AS-PATH / MED / BGP prefixes advertised across tunnels for ECMP hashing, TGW `vpn-ecmp-support=enable` (enabled by default).
- **Testing & Troubleshooting**: Verify `AcceptedRouteCount > 0` on both tunnels in `describe-vpn-connections` AND check TGW Route Table propagation entries (`search-transit-gateway-routes`).

### Integration 2: Client VPN + Route 53 Resolver / Private Hosted Zones
- **Source / Destination**: Remote Client Laptop -> AWS Client VPN (`172.16.0.0/22`) -> VPC DNS Resolver (`10.10.0.2` / `VPC_BASE+2`) -> Private Hosted Zone (`db.internal.corp`).
- **Purpose**: Lets remote developers resolve private internal DNS names (`rds.prod.internal`) natively once connected to Client VPN without hardcoding private IP addresses.
- **Configuration**: Pass `--dns-servers 10.10.0.2` (VPC `.2` resolver IP) on `create-client-vpn-endpoint` / `modify-client-vpn-endpoint`, and ensure VPC has `enableDnsSupport=true` and `enableDnsHostnames=true`.
- **Testing & Troubleshooting**: Connect via AWS VPN Client and run `nslookup db.internal.corp`; verify it queries `10.10.0.2` and resolves to `10.10.21.x`.

### Integration 3: Client VPN + AWS IAM Identity Center / SAML 2.0 SSO
- **Source / Destination**: Remote User Browser + AWS VPN Client -> SAML IdP (IAM Identity Center / Okta) -> Client VPN Endpoint (`TCP/UDP 443`).
- **Purpose**: Eliminates static client certificate distribution/revocation management by enforcing corporate MFA, short-lived SSO sessions, and **group-based authorization rules** (`--access-group-id`).
- **Prerequisites**: Two IAM SAML Identity Providers (`aws-client-vpn` and optional `self-service-portal`), `federated-authentication` configured with `--self-service-saml-provider-arn` if portal downloads are desired.

### Integration Architecture Diagram

```mermaid
flowchart LR
    CGW["On-Premises Data Center (ECMP BGP)"] -->|"Accelerated UDP 4500 via GA POP"| TGW["AWS Transit Gateway (ECMP Enabled)"]
    TGW -->|"Static/Propagated Routes"| ProdVPC["Prod VPC (10.10.0.0/16)"]
    TGW -->|"Static/Propagated Routes"| SharedVPC["Shared Services VPC (10.20.0.0/16)"]
    User["Remote Developer (SAML SSO / Mutual TLS)"] -->|"UDP 443 + DNS 10.10.0.2"| CVPN["Client VPN Endpoint"]
    CVPN -->|"Target Assoc ENI (SNAT)"| ProdVPC
    ProdVPC -->|"Private DNS Query"| R53R["VPC Resolver (.2) + Private Hosted Zone"]
```

---

## 8. Security and Encryption

### Encryption in Transit & At Rest
- **Site-to-Site VPN IPsec Cryptography**:
  - **Enforce IKEv2 ONLY** (`"IKEVersions": [{"Value": "ikev2"}]`)—disable legacy IKEv1 unless a legacy peer hardware requires it.
  - **Restrict Phase 1 & Phase 2 Ciphers**: Explicitly restrict encryption to **`AES256`** / **`AES256-GCM-16`**, integrity to **`SHA2-256`** / **`SHA2-512`** (avoid `SHA1`!), and Diffie-Hellman groups to **Group `14` (`2048-bit`), `19`, `20`, or `21`** (avoid DH Group `2`!).
  - **Pre-Shared Key (PSK) Hygiene**: Store PSKs securely in **AWS Secrets Manager** (or use **ACM Private CA certificate authentication** for Site-to-Site VPN so no PSKs exist!).
- **Client VPN Encryption**:
  - Uses TLS 1.2+ control channel + AES-256-GCM data channel over OpenVPN (`UDP`/`TCP 443`).
  - **Client Certificate Revocation**: Always maintain and import a **CRL (`import-client-vpn-client-certificate-revocation-list`)** whenever using Mutual TLS so compromised laptops can be revoked instantly.
- **Logs Encryption at Rest**: Encrypt `/aws/vpn/s2s-logs` and `/aws/vpn/clientvpn-logs` CloudWatch Log Groups using a **Customer-Managed KMS Key (CMK)**.

### Network Isolation & Access Controls
- **Client VPN Security Group (`ClientVPN-ENI-SG`)**: Controls outbound traffic from Client VPN ENIs into the VPC. Restrict workload SGs (e.g., `DB-SG`, `App-SG`) so they accept traffic from `ClientVPN-ENI-SG` ONLY on explicit required ports (`5432`, `443`, `22` only if explicitly needed internally).
- **Client VPN Authorization Rules (Least Privilege)**: Grant access **per department/group** (`--access-group-id`) and **per target subnet CIDR** (`/24`), rather than `--authorize-all-groups` on `0.0.0.0/0`.
- **Site-to-Site VPN NAT-T Security**: Ensure on-premises firewall locks down UDP `500`/`4500` and ESP (`50`) strictly to AWS's **two assigned Tunnel Outside IP addresses** (never `0.0.0.0/0`!).

### Security Checklist
- **[Mandatory]** Enforce **IKEv2**, **AES256**, **SHA2-256+**, and **DH Group 14+** on both Site-to-Site VPN tunnels (disable `SHA1`, `DES`, `DH Group 2`).
- **[Mandatory]** Enable **both redundant IPsec tunnels** across separate AWS endpoints/AZs for HA; configure BGP or dual static failovers on CGW.
- **[Mandatory]** Enable **Client VPN Connection Logging** and **Site-to-Site Tunnel Activity Logs** to KMS-encrypted CloudWatch Log Groups.
- **[Recommended]** Use **SAML 2.0 SSO + MFA** (or Mutual TLS + active **CRL**) for Client VPN, scoped via granular **Authorization Rules** by AD/SSO group.
- **[Recommended]** Configure **VPC Flow Logs** on VPCs attached to VGW/TGW/Client VPN to audit every hybrid packet `ACCEPT`/`REJECT`.
- **[Optional]** Enable **Accelerated Site-to-Site VPN** (on TGW) when internet path jitter degrades VoIP/database replication over IPsec.
- **[Competition-Specific]** Tag `CustomerGateway`, `VpnGateway`/`TransitGateway`, `VpnConnection`, and `ClientVpnEndpoint` (`Name`, `env`, `owner`), verify `us-east-1`, and avoid overlapping CIDRs (`10.x` vs `192.168.x` vs `172.16.x`).

---

## 9. Monitoring

### Amazon CloudWatch Metrics

#### 1. Site-to-Site VPN (`AWS/VPN` Namespace)
| Metric | Values / Units | Diagnostic Meaning |
| :--- | :--- | :--- |
| **`TunnelState`** | `0` (DOWN), `1` (UP / BGP ESTABLISHED) | Tunnel & BGP availability (`< 1` indicates outage or partial tunnel drop; fractional averages mean intermittent flapping) |
| **`TunnelDataIn`** | Bytes (`Sum`) | Post-decryption bytes entering AWS from CGW |
| **`TunnelDataOut`** | Bytes (`Sum`) | Pre-encryption bytes leaving AWS toward CGW |

#### 2. Client VPN (`AWS/ClientVPN` Namespace — 5-minute granularity)
| Metric | Units | Diagnostic Meaning |
| :--- | :--- | :--- |
| **`ActiveConnectionsCount`** | Count | Concurrent connected user devices on the endpoint |
| **`AuthenticationFailures`** | Count | Spike indicates expired certs, revoked CRL, or brute-force/SSO login errors |
| **`IngressBytes` / `EgressBytes`** | Bytes | Client traffic volume in/out of the Client VPN endpoint |
| **`ClientCertificateExpiration`** | Days | Days remaining until client/CRL cert expires (alarm `< 30` days!) |

### CloudWatch Alarms & SNS Notifications
```bash
SNS_ARN=$(aws sns create-topic --name vpn-alerts --region us-east-1 --query "TopicArn" --output text)

# Alarm if BOTH or ANY Site-to-Site VPN tunnel drops (Threshold < 1 using Minimum on VpnId)
aws cloudwatch put-metric-alarm \
  --alarm-name "S2S-VPN-Tunnel-Down" \
  --namespace "AWS/VPN" \
  --metric-name "TunnelState" \
  --dimensions Name=VpnId,Value="$VPN_ID" \
  --statistic Minimum \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions "$SNS_ARN" \
  --region us-east-1
```

### Logging & Auditing
- **Site-to-Site Tunnel Logs** (`/aws/vpn/s2s-logs`): Records IKE Phase 1/2 SA negotiation failures, proposal mismatches, DPD (Dead Peer Detection) timeouts, and BGP state transitions.
- **Client VPN Connection Logs** (`/aws/vpn/clientvpn-logs`): Records `connection-attempt-status` (`succeeded`/`failed`), user identity, client IP, ingress/egress bytes, and disconnect reasons.
- **AWS CloudTrail**: Audits `CreateVpnConnection`, `ModifyVpnTunnelOptions`, `CreateClientVpnEndpoint`, `AuthorizeClientVpnIngress`, `TerminateClientVpnConnections`.

---

## 10. Verification

### 10.1 Console Verification
1. **Site-to-Site VPN**: **VPC -> Site-to-Site VPN connections -> Tunnel details** tab -> **BOTH Tunnel 1 and Tunnel 2** show **Status: `UP`**, **Details: `2 BGP ROUTES`** (or expected route count).
2. **Client VPN**: **VPC -> Client VPN endpoints** -> **Status: `Available`**, **Target network associations** = `Associated` across 2 AZs, **Authorization rules** = `Active`, **Route table** = `Active`.

### 10.2 CLI Verification Commands
```bash
# 1. Verify Site-to-Site VPN tunnel status and BGP accepted routes
aws ec2 describe-vpn-connections \
  --vpn-connection-ids "$VPN_ID" \
  --query "VpnConnections[0].VgwTelemetry[*].{OutsideIP:OutsideIpAddress,Status:Status,Msg:StatusMessage,AcceptedRoutes:AcceptedRouteCount}" \
  --output table --region us-east-1

# 2. Verify VGW Route Propagation or TGW VPN Attachment
aws ec2 describe-route-tables --route-table-ids <PRIVATE_RT_ID> --query "RouteTables[0].PropagatingVgws" --region us-east-1
# OR for TGW:
aws ec2 describe-transit-gateway-attachments --filters "Name=resource-id,Values=$VPN_ID" --region us-east-1

# 3. Verify Client VPN Endpoint, Target Associations, Auth Rules, and Active Sessions
aws ec2 describe-client-vpn-endpoints --client-vpn-endpoint-ids "$CVPN_ID" --query "ClientVpnEndpoints[0].{State:Status.Code,Dns:DnsName,Cidr:ClientCidrBlock}" --region us-east-1
aws ec2 describe-client-vpn-target-networks --client-vpn-endpoint-id "$CVPN_ID" --region us-east-1
aws ec2 describe-client-vpn-authorization-rules --client-vpn-endpoint-id "$CVPN_ID" --region us-east-1
aws ec2 describe-client-vpn-connections --client-vpn-endpoint-id "$CVPN_ID" --region us-east-1
```

### 10.3 Functional End-to-End Connectivity Test
- **Site-to-Site**: From an on-prem host (`192.168.10.50`), ping/curl a private EC2 (`10.10.11.20`), and vice versa from EC2 via SSM Session Manager: `nc -zv 192.168.10.50 443`.
- **Client VPN**: Connect using AWS VPN Client with the `.ovpn` file -> run `ipconfig`/`ifconfig` to verify an IP from `172.16.0.0/22` is assigned -> run `curl -I http://10.10.11.20:8080/health` and `nslookup db.internal.corp`.

---

## 11. Troubleshooting

### Case 1: Site-to-Site VPN Tunnel Stuck `DOWN` (`IPsec SA` / `Phase 1` Failure)
- **Symptom**: `VgwTelemetry` shows `Status: DOWN` (`IPSEC IS DOWN`).
- **Diagnosis**: Mismatched PSK, IKE version (`ikev1` vs `ikev2`), encryption/DH group proposals, CGW public IP behind NAT without NAT-T, or on-prem firewall blocking `UDP 500`/`4500`/ESP (`50`).
- **Diagnostic Commands**:
  ```bash
  aws logs tail /aws/vpn/s2s-logs --since 30m --region us-east-1
  aws ec2 describe-vpn-connections --vpn-connection-ids "$VPN_ID" --query "VpnConnections[0].Options.TunnelOptions" --region us-east-1
  ```
- **Root Cause**: Tunnel activity logs show `NO_PROPOSAL_CHOSEN` (cipher/IKE mismatch) or `INVALID_ID_INFORMATION` (CGW behind NAT sending private IP as IKE ID instead of public IP).
- **Fix**: Match `IKEv2`, `AES256`, `SHA2-256`, `DH Group 14`, and PSK identically on CGW and AWS (`modify-vpn-tunnel-options`), and verify NAT-T `UDP 4500` is permitted on the on-prem edge firewall.
- **Verification**: Tunnel transitions to `UP` in `describe-vpn-connections` and `TunnelState = 1` in CloudWatch.

### Case 2: Site-to-Site Tunnel is `UP`, Yet Zero Traffic Passes (`0 BGP ROUTES` / Missing VPC Route)
- **Symptom**: IPsec tunnel shows `UP`, but packets from on-prem never reach private EC2s.
- **Diagnosis**: Either BGP peering over `169.254.x.x/30` failed (`AcceptedRouteCount: 0`), VGW **Route Propagation** is disabled on the VPC subnet Route Table, or Security Groups block the on-prem CIDR.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpn-connections --vpn-connection-ids "$VPN_ID" --query "VpnConnections[0].VgwTelemetry[*].{Status:Status,Routes:AcceptedRouteCount}" --region us-east-1
  aws ec2 describe-route-tables --route-table-ids <PRIVATE_RT_ID> --region us-east-1
  ```
- **Root Cause**: `PropagatingVgws` empty on the VPC Route Table (or TGW Route Table lacks propagation from the VPN attachment!), or CGW BGP neighbor IP (`169.254.10.1`) wasn't configured / CGW exceeded **100-prefix BGP limit** on VGW (VGW drops the BGP session if >100 prefixes are advertised—summarize routes or upgrade to TGW which accepts 1,000!).
- **Fix**: Run `enable-vgw-route-propagation` (or configure TGW route propagation), summarize on-prem BGP advertisements under 100 routes for VGW, and add on-prem CIDR (`192.168.0.0/16`) to EC2 Security Group inbound rules.
- **Verification**: `AcceptedRouteCount >= 1`, `192.168.0.0/16 -> vgw-...` appears in VPC Route Table, and `nc -zv` succeeds.

### Case 3: Client VPN Connects Successfully, Yet Cannot Reach Any VPC Resource
- **Symptom**: Laptop VPN client shows `Connected` and receives a `172.16.0.x` IP, yet `curl`/`ping` to `10.10.11.20` times out.
- **Diagnosis**: Missing **Authorization Rule** (`authorize-client-vpn-ingress`), missing **Client VPN Route** (for peered/TGW subnets), OR target EC2 Security Group doesn't permit traffic from `ClientVPN-ENI-SG` (remember SNAT!).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-client-vpn-authorization-rules --client-vpn-endpoint-id "$CVPN_ID" --region us-east-1
  aws ec2 describe-client-vpn-routes --client-vpn-endpoint-id "$CVPN_ID" --region us-east-1
  ```
- **Root Cause**: Administrator associated the target network (`10.10.0.0/16`), forgot to add an Authorization Rule for `10.10.0.0/16` (default denies all traffic!), OR forgot to allow `ClientVPN-ENI-SG` in the target EC2/RDS Security Group.
- **Fix**: Run `authorize-client-vpn-ingress` for `10.10.0.0/16` and allow `ClientVPN-ENI-SG` in target Security Groups.
- **Verification**: `describe-client-vpn-authorization-rules` shows `Status.Code: active` and client `curl` reaches `10.10.11.20`.

### Case 4: Client VPN Endpoint Stuck in `pending-associate` or Fails to Connect (`TLS Handshake Error`)
- **Symptom**: Users cannot connect to `*.clientvpn.us-east-1.amazonaws.com` or endpoint shows `pending-associate`.
- **Diagnosis**: No target subnet is associated yet, or Mutual TLS client certificate wasn't signed by the Root CA uploaded to ACM, or client `.ovpn` lacks `<cert>`/`<key>` tags.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-client-vpn-endpoints --client-vpn-endpoint-ids "$CVPN_ID" --region us-east-1
  aws logs tail /aws/vpn/clientvpn-logs --since 15m --region us-east-1
  ```
- **Root Cause**: Missing `associate-client-vpn-target-network` step, or wrong `ClientRootCertificateChainArn` / missing embedded client cert in `.ovpn`.
- **Fix**: Associate at least one VPC subnet (2 for HA) and embed matching signed client cert/key inside `.ovpn`.
- **Verification**: Endpoint status reaches `available` and `/aws/vpn/clientvpn-logs` logs `connection-attempt-status: succeeded`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
1. **Site-to-Site VPN**: Charged **per VPN connection-hour** (e.g., `~$0.05/hr`) + standard AWS Data Transfer Out (DTO) per GB (plus **Transit Gateway attachment hourly + per-GB fees** if attached to TGW, and **Global Accelerator hourly + DT-Premium** fees if Acceleration is enabled).
2. **Client VPN**: Charged **per Target Network Association per hour** (e.g., `~$0.10/hr` per associated subnet—so 2 AZ subnets = `2 x $0.10/hr`!) + **per active client connection-hour** (e.g., `~$0.05/hr` per connected user) + standard DTO.

### Cost Optimization & Competition `[CR]` Traps
- **Trap 1 — Leaving Client VPN Subnets Associated 24/7**: Each associated subnet costs `~$73/month` (`2 AZs = ~$146/month`) even with zero connected users! In non-production/competition sandboxes, disassociate or delete Client VPN endpoints when idle, or use **SSM Session Manager** (`$0`) for single-operator CLI tasks.
- **Trap 2 — Enabling Accelerated Site-to-Site VPN Unnecessarily**: Only enable Acceleration on TGW VPNs when latency/jitter across distant continents justifies Global Accelerator charges.

### Safe Dependency-Ordered Cleanup
```bash
# --- Cleanup Site-to-Site VPN ---
aws ec2 delete-vpn-connection --vpn-connection-id "$VPN_ID" --region us-east-1
aws ec2 delete-customer-gateway --customer-gateway-id "$CGW_ID" --region us-east-1

# --- Cleanup Client VPN (Disassociate subnets -> Delete Endpoint) ---
aws ec2 disassociate-client-vpn-target-network --client-vpn-endpoint-id "$CVPN_ID" --association-id "$ASSOC_A" --region us-east-1
aws ec2 disassociate-client-vpn-target-network --client-vpn-endpoint-id "$CVPN_ID" --association-id "$ASSOC_B" --region us-east-1
# Wait until associations detach (~1-2 min), then delete endpoint:
aws ec2 delete-client-vpn-endpoint --client-vpn-endpoint-id "$CVPN_ID" --region us-east-1
```

---

## 13. Competition Quick Notes

- **Site-to-Site Golden Rules**:
  - Always configure **2 tunnels** (`Tunnel 1` + `Tunnel 2`) with **`IKEv2`** and **`169.254.x.x/30`** inside CIDRs.
  - **VGW limit**: Max **1.25 Gbps**, single VPC, max **100 BGP routes** advertised from on-prem; **MUST enable Route Propagation** on VPC Route Tables!
  - **TGW advantage**: Multi-VPC routing, **ECMP** for `>1.25 Gbps`, **1,000 BGP routes**, and **Accelerated VPN**.
- **Client VPN Golden Rules**:
  - Client CIDR must be **`/22` to `/12`** and **non-overlapping** with VPC CIDR.
  - Endpoint stays **`pending-associate`** until you associate a VPC subnet; remember **Client VPN performs SNAT** to the associated subnet ENI IP!
  - Even after connecting, **Authorization Rules** are mandatory (`authorize-client-vpn-ingress`) or ALL traffic is silently dropped.
- **Key CLI One-Liners**:
  ```bash
  aws ec2 describe-vpn-connections --query "VpnConnections[*].{Id:VpnConnectionId,State:State,Tunnels:VgwTelemetry[*].Status}" --output table --region us-east-1
  aws ec2 describe-client-vpn-endpoints --query "ClientVpnEndpoints[*].{Id:ClientVpnEndpointId,Status:Status.Code,Cidr:ClientCidrBlock}" --output table --region us-east-1
  ```
- **Competition Evaluation Checklist**:
  - [ ] Deployed in **`us-east-1`** with non-overlapping CIDRs
  - [ ] Site-to-Site uses **IKEv2 / AES256 / SHA2-256** and **Route Propagation** enabled
  - [ ] Client VPN uses **Split-Tunnel**, **TLS 1.2+**, **Authorization Rules**, and **CloudWatch Connection Logs**
  - [ ] CloudWatch Alarm configured for `TunnelState < 1` (`AWS/VPN`)

---

## 14. Official References

- [AWS Site-to-Site VPN User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
- [AWS Site-to-Site VPN Tunnel Options & Acceleration](https://docs.aws.amazon.com/vpn/latest/s2svpn/SetUpVPNConnections.html)
- [Monitoring Site-to-Site VPN (`AWS/VPN`)](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-cloudwatch-vpn.html)
- [AWS Client VPN Administrator Guide](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)
- [Client VPN Authorization Rules, Routes, and Logs](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-with-rules.html)
- [AWS CLI `ec2` VPN Commands (`create-vpn-connection` / `create-client-vpn-endpoint`)](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpn-connection.html)
