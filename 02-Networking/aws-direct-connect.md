# AWS Direct Connect

## 1. Introduction

**AWS Direct Connect (DX)** establishes a **dedicated private physical fiber network connection** between your on-premises data center, colocation facility, or corporate WAN and an **AWS Direct Connect Location** (Edge Router cage), completely bypassing the public internet. Over a single physical Ethernet circuit using **802.1Q VLAN tagging**, Direct Connect partitions traffic into logical **Virtual Interfaces (VIFs)** paired with **Border Gateway Protocol (BGP)** sessions to reach private VPCs (via Virtual Private Gateway or Transit Gateway) and public AWS services (S3, DynamoDB, CloudWatch, public EC2 endpoints) with consistent low latency, predictable throughput, and significantly reduced AWS Data Transfer Out (DTO) costs.

### Connection Models: Dedicated vs. Hosted

| Attribute | Dedicated Connection | Hosted Connection (via AWS Direct Connect Partner) |
| :--- | :--- | :--- |
| **Port Speeds** | **1 Gbps, 10 Gbps, 100 Gbps** (and 400 Gbps in select locations) | **50 Mbps – 10 Gbps** (or 25 Gbps via select partners) |
| **Provisioning** | Ordered directly in AWS Console; AWS issues **LOA-CFA** for physical cross-connect inside the DX colocation facility | Provisioned by an **AWS Direct Connect Partner** onto your AWS account; you **accept** the hosted connection |
| **VIF Limit per Connection** | Up to **51 VIFs** total (max **4 Transit VIFs** + up to 50 Private/Public VIFs within the 51 total) | **Strictly 1 VIF** per Hosted Connection (Private, Public, OR Transit) |
| **LAG Support** | Yes — combine up to 4 identical-speed Dedicated connections into one Link Aggregation Group (LACP) | **No** (customer-managed LAGs are not supported on Hosted Connections) |
| **MACsec Encryption (802.1AE)** | **Supported** on eligible **10 Gbps** and **100 Gbps** Dedicated connections and LAGs | **Not supported** on Hosted Connections (use IPsec VPN over Public/Private VIF for encryption) |

### Real-World & Competition Use Cases
- **High-Bandwidth Hybrid Enterprise Core**: Transferring terabytes daily between on-premises SAP/ERP/Oracle/HPC clusters and AWS VPCs (`us-east-1`) at 10–100 Gbps without internet jitter.
- **Global Multi-Region Hub Routing via Direct Connect Gateway**: Connecting one physical Direct Connect circuit in Virginia (`us-east-1` colocation) to VPCs across `us-east-1`, `us-west-2`, and `eu-west-1` via a global **Direct Connect Gateway (DXGW)** and **Transit Gateway (TGW)**.
- **Direct Private-Line Access to Amazon S3 / Glacier**: Pushing petabytes of backup/analytics data to S3 over a **Public VIF** at lower Direct Connect DTO rates (`~$0.02/GB` in `us-east-1` vs `~$0.09/GB` internet DTO).
- **Competition / Architecture Design Scenarios**: Architecting High/Maximum Resiliency hybrid topologies combining **MACsec Layer 2 encryption** + **Site-to-Site VPN automated failover** + **Direct Connect Gateway** routing policies.

### When to Use vs. When NOT to Use
- **Use AWS Direct Connect when**: You require **dedicated 1–100 Gbps bandwidth**, predictable sub-millisecond/low-jitter hybrid latency, heavy S3/EFS/FSx data ingestion (where lower DX DTO pays for the port), or regulatory isolation from the public internet.
- **Do NOT use AWS Direct Connect when**:
  - You need hybrid connectivity **within minutes/hours** (physical LOA-CFA cross-connects take weeks/months; Hosted Connections still require partner circuit lead time) -> use **[AWS Site-to-Site VPN](./aws-vpn.md)** immediately, then add Direct Connect later.
  - You need end-to-end **Layer 3 encryption** without hardware MACsec or IPsec overlay appliances (raw Direct Connect fiber is **not encrypted by default**!).
  - You are building in a temporary AWS Academy / competition sandbox account (`LabRole`) without physical colocation hardware (never order real physical circuits in sandbox environments—only configure logical DXGWs/VIFs if simulated or tested in labs!).

---

## 2. Architecture

### Core Components & Virtual Interface (VIF) Types
1. **Direct Connect Location & Port**: AWS-managed colocation cage where your router (or partner carrier) terminates single-mode optical fiber (`1000BASE-LX`, `10GBASE-LR`, or `100GBASE-LR4`) into an AWS Direct Connect endpoint router.
2. **802.1Q Virtual Interfaces (VIFs)**:
   - **Private VIF**: Uses private RFC 1918 peering (`169.254.x.x/30` or private BGP peer IPs) to connect directly to **one VGW** (single VPC) OR to a **Direct Connect Gateway** (up to 20 VGWs across any AWS Regions). Supports **MTU `1500` or `9001` (Jumbo frames)**.
   - **Public VIF**: Peers using publicly routable IPv4/IPv6 `/30` or `/31` addresses (owned by you or assigned by AWS) to receive BGP advertisements for **all AWS Public IP prefixes** (S3, DynamoDB, ECR, CloudWatch, Site-to-Site VPN endpoints). Filtered using **BGP Communities** (`7224:9100` local DX region, `7224:9200` continent, `7224:9300` global).
   - **Transit VIF**: Connects strictly to a **Direct Connect Gateway** associated with **AWS Transit Gateways** (up to 6 TGWs across Regions—enabling multi-VPC hub-and-spoke access over 1 VIF). Supports **MTU `1500` or `8500` (Jumbo frames)**.
3. **Direct Connect Gateway (DXGW) — Global Construct**:
   - Bridges Direct Connect VIFs in any DX location to VGWs or TGWs in **any commercial AWS Region** across the AWS backbone.
   - **Strict Mutual Exclusion Rule**: A single DXGW supports **EITHER** Private VIFs + VGWs **OR** Transit VIFs + TGWs—**never both simultaneously**!
   - **Non-Transitive Between AWS Gateways**: Two VPCs attached to the same DXGW via separate VGWs/TGWs **cannot route VPC-to-VPC traffic through the DXGW** (on-prem <-> VPC only; use TGW for VPC-to-VPC).
4. **High Availability & Encrypted Backup**:
   - Direct Connect alone does **not** guarantee physical link diversity unless you deploy across **>= 2 DX Locations** (High/Maximum Resiliency).
   - Combining **MACsec (802.1AE)** for L2 fiber confidentiality + a **Site-to-Site IPsec VPN backup** (with longer AS-PATH / lower BGP Local Preference so DX is active and VPN takes over automatically on fiber cut) yields resilient encrypted hybrid networking.

### Architecture Diagram (Direct Connect + DXGW + TGW + MACsec + VPN Backup)

```mermaid
flowchart LR
    OnPrem["On-Prem Data Center Router (BGP ASN 65000)"] -->|"1. 10/100G Fiber + MACsec (802.1AE)"| DXLoc["AWS Direct Connect Location (us-east-1)"]
    DXLoc -->|"2a. Transit VIF (MTU 8500 + BGP)"| DXGW["Direct Connect Gateway (Global ASN 64512)"]
    DXLoc -->|"2b. Public VIF (AWS Public Prefixes)"| S3["Amazon S3 / Public AWS Services"]
    DXGW -->|"3. DXGW Association (Allowed Prefixes)"| TGW["AWS Transit Gateway (us-east-1 / us-west-2)"]
    TGW -->|"4. TGW VPC Attachments"| VPCs["Prod & Shared VPCs (10.10.0.0/16, 10.20.0.0/16)"]
    OnPrem -.->|"5. Failover IPsec Backup (Worse BGP AS-PATH)"| VPN["AWS Site-to-Site VPN -> TGW"]
```

---

## 3. Prerequisites

1. **AWS Region & Global Control Plane**:
   - Direct Connect locations map to home AWS Regions (e.g., Ashburn/Equinix DC11 -> **`us-east-1`**).
   - **Direct Connect Gateway** is a **global** resource (accessible from any region, though commonly created in `us-east-1`).
2. **Account / Role Context**:
   - **WARNING for Sandbox / Competition Accounts (`LabRole` / `HengHaTeamRole`)**: Ordering a Dedicated Connection triggers binding physical port billing (`$0.30/hr` for 1G, `$2.25/hr` for 10G, `$22.50/hr` for 100G) and generates real colocation LOA-CFA paperwork—most AWS Academy/competition IAM roles explicitly deny `directconnect:CreateConnection` unless testing logical DXGW/VIF configs or reading existing partner labs!
   - Required IAM permissions: `directconnect:*` (`CreateConnection`, `CreateDirectConnectGateway`, `CreateDirectConnectGatewayAssociation`, `CreatePrivateVirtualInterface`, `CreateTransitVirtualInterface`, `CreatePublicVirtualInterface`, `AssociateMacSecKey`), `ec2:DescribeTransitGateways`, `secretsmanager:GetSecretValue` (for MACsec CKN/CAK).
3. **Physical / Routing Prerequisites**:
   - Colocation presence in an AWS Direct Connect location (or APN Hosted Partner circuit).
   - Customer Router supporting **BGP-4 (4-byte or 2-byte ASN)**, **802.1Q VLANs**, **BFD (Bidirectional Forwarding Detection)** (for sub-second failover), and **IEEE 802.1AE MACsec** (if enabling L2 encryption on 10G/100G Dedicated ports).
   - Non-overlapping VPC CIDRs and explicit **Allowed Prefixes** planned for DXGW-to-TGW associations (you must whitelist VPC CIDRs advertised toward on-prem, max 200 prefixes per TGW association!).

---

## 4. AWS Console: Complete Implementation

> Below is the full Console workflow for provisioning a Dedicated MACsec-capable Connection (or accepting a Hosted Connection), building a **Direct Connect Gateway**, attaching a **Transit VIF** to **Transit Gateway**, and configuring **MACsec + VPN Failover**.

### Phase A — Provision Dedicated Connection (or Accept Hosted Connection)
1. Confirm region **`us-east-1`** in the AWS Console -> search **`Direct Connect`** -> open **AWS Direct Connect**.
2. **For Dedicated Connection**:
   - Left menu -> **Connections** -> **Create connection**.
   - Select **Classic** (or **Resiliency Wizard** for High/Maximum multi-location resilience).
   - **Connection name**: `dc-ashburn-10g-pri`.
   - **Location**: Select `Equinix DC11, Ashburn, VA` (`us-east-1`).
   - **Port speed**: **`10 Gbps`** (or `100 Gbps`).
   - **Enable MACsec**: Check **Request MACsec-capable port** (required at creation time if you intend to enable 802.1AE MACsec!).
   - **Tags**: `Name=dc-ashburn-10g-pri`, `env=prod`.
   - Click **Create connection** -> download the **LOA-CFA** PDF once status moves from `Ordering` -> `Requested` -> `Pending`, and hand it to your colocation provider to patch the fiber cross-connect. Once physical light levels match, status becomes **`Available`**.
3. **For Hosted Connection**:
   - Go to **Connections** -> select the partner-provisioned connection in `Ordering` state -> click **Accept**.

### Phase B — Configure MACsec Encryption (10G/100G Dedicated Only)
1. Open `dc-ashburn-10g-pri` -> **MACsec** tab -> **Associate MACsec key**.
2. Enter your pre-agreed **Connection Key Name (CKN)** (64-hex-character string, e.g., matching `macsec` keychain on your Cisco/Juniper/Arista router) and **Connectivity Association Key (CAK)** (64-hex-character AES-256 key—or reference an existing **AWS Secrets Manager** secret ARN holding the CKN/CAK).
3. Click **Associate**.
4. *(Optional Enforcement)* On **Connection details**, set **MACsec Encryption Mode** from `Should encrypt` (graceful transition) to **`Must encrypt`** once the peer router's MKA session shows `Up` (prevents any unencrypted frames from crossing the port!).

### Phase C — Create Direct Connect Gateway & Associate Transit Gateway
1. Left menu -> **Direct Connect gateways** -> **Create Direct Connect gateway**.
2. **Name**: `global-prod-dxgw`.
3. **Amazon side ASN**: **`64512`** (must **differ** from your Transit Gateway's ASN, e.g., TGW uses `64513`, and your on-prem router uses `65000`!).
4. Click **Create Direct Connect gateway**.
5. Open `global-prod-dxgw` -> **Gateway associations** tab -> **Associate gateway**:
   - **Gateway**: Select your **Transit Gateway** (`tgw-...` in `us-east-1`).
   - **Allowed prefixes**: Enter all AWS VPC CIDR supernets to advertise to on-premises (e.g., `10.10.0.0/16`, `10.20.0.0/16`). **CRITICAL**: Without allowed prefixes, on-premises receives **zero** VPC routes!
   - Click **Associate gateway** (wait 5–15 minutes for `Associating` -> `Associated`).

### Phase D — Create Transit VIF (or Private/Public VIF)
1. Left menu -> **Virtual interfaces** -> **Create virtual interface**.
2. **Type**: Select **`Transit`** (choose `Private` for direct VGW/VGW-DXGW, or `Public` for S3/AWS public IP prefixes).
3. **Virtual interface name**: `prod-transit-vif`.
4. **Connection**: Select `dc-ashburn-10g-pri` (or your LAG).
5. **Gateway type**: **`Direct Connect gateway`** -> select `global-prod-dxgw`.
6. **VLAN**: Enter unused 802.1Q VLAN ID (`100`–`4094`, e.g., **`200`**) matching your on-premises router subinterface.
7. **BGP ASN**: **`65000`** (your on-premises router ASN).
8. Expand **Additional settings**:
   - **Your router peer IP** / **Amazon router peer IP**: Leave blank for AWS auto-assigned `/30` `169.254.x.x` link-local IPs (or specify custom `/30`).
   - **BGP authentication key (MD5)**: Enter strong MD5 secret matching your router BGP neighbor config.
   - **MTU**: Select **`8500 (jumbo)`** (for Transit VIF; Private VIF supports **`9001`**).
   - **SiteLink**: Enable if routing directly between two remote Direct Connect locations globally over the AWS backbone without traversing an AWS Region.
9. Click **Create virtual interface**.
10. Click **Download router configuration** -> configure BGP + BFD + MD5 + MACsec on your on-premises router until **BGP Status** changes to **`Up`**.

---

## 5. AWS CLI: Complete Implementation

### 5.1 Environment & Context
```bash
export AWS_REGION="us-east-1"
aws configure set region us-east-1
```

### 5.2 Create Direct Connect Connection (or LAG) & Associate MACsec Key
> **Cost Note**: Execute `create-connection` **only** when provisioning real production circuits! In tests, skip to Step 5.3 using an existing `<DX_CON_ID>`.

```bash
# Optional: View available DX locations & MACsec support in us-east-1
aws directconnect describe-locations --region "$AWS_REGION" --query "locations[?region=='us-east-1']"

# Provision a 10 Gbps MACsec-capable Dedicated Connection
DX_CON_ID=$(aws directconnect create-connection \
  --location EqDC2 \
  --bandwidth 10Gbps \
  --connection-name dc-ashburn-10g-pri \
  --request-mac-sec \
  --tags key=Name,value=dc-ashburn-10g-pri key=env,value=prod \
  --region "$AWS_REGION" \
  --query "connectionId" --output text)
echo "DX_CON_ID=$DX_CON_ID"

# Associate 256-bit MACsec CKN & CAK keys (64 hex chars each; stored via Secrets Manager in prod)
aws directconnect associate-mac-sec-key \
  --connection-id "$DX_CON_ID" \
  --ckn "<64_HEX_CHAR_CKN>" \
  --cak "<64_HEX_CHAR_CAK>" \
  --region "$AWS_REGION"

# Enforce strict encryption (drops unencrypted frames) once MKA peer is active
aws directconnect update-connection \
  --connection-id "$DX_CON_ID" \
  --encryption-mode must_encrypt \
  --region "$AWS_REGION"
```
- **What it does**: Creates a 10 Gbps MACsec-capable Dedicated connection, binds the CKN/CAK key pair for 802.1AE encryption, and enforces `must_encrypt`.
- **Key parameters**: `--request-mac-sec` reserves a MACsec-capable hardware port; `--encryption-mode` accepts `no_encrypt`, `should_encrypt`, or `must_encrypt`.

### 5.3 Create Direct Connect Gateway & Associate Transit Gateway
```bash
# 1. Create Direct Connect Gateway (ASN 64512; must differ from TGW ASN e.g. 64513)
DXGW_ID=$(aws directconnect create-direct-connect-gateway \
  --direct-connect-gateway-name global-prod-dxgw \
  --amazon-side-asn 64512 \
  --region "$AWS_REGION" \
  --query "directConnectGateway.directConnectGatewayId" --output text)
echo "DXGW_ID=$DXGW_ID"

# 2. Associate Transit Gateway with explicit Allowed Prefixes (mandatory for TGW route advertisement!)
ASSOC_ID=$(aws directconnect create-direct-connect-gateway-association \
  --direct-connect-gateway-id "$DXGW_ID" \
  --gateway-id <TGW_ID> \
  --add-allowed-prefixes-to-direct-connect-gateway cidr=10.10.0.0/16 cidr=10.20.0.0/16 \
  --region "$AWS_REGION" \
  --query "directConnectGatewayAssociation.associationId" --output text)
echo "ASSOC_ID=$ASSOC_ID"
```
- **What it does**: Creates a global DXGW and links it to `<TGW_ID>`, advertising `10.10.0.0/16` and `10.20.0.0/16` toward on-premises.
- **Expected output**: `DXGW_ID=dxgw-...`, `ASSOC_ID=...`.

### 5.4 Create Virtual Interfaces (Transit VIF, Private VIF, Public VIF)
```bash
# Option A: Create a Transit VIF (links Dedicated Connection -> DXGW -> Transit Gateways, MTU 8500)
TVIF_ID=$(aws directconnect create-transit-virtual-interface \
  --connection-id "$DX_CON_ID" \
  --new-transit-virtual-interface '{
    "virtualInterfaceName": "prod-transit-vif",
    "vlan": 200,
    "asn": 65000,
    "mtu": 8500,
    "authKey": "<STRONG_BGP_MD5_SECRET>",
    "amazonAddress": "169.254.100.1/30",
    "customerAddress": "169.254.100.2/30",
    "directConnectGatewayId": "'"$DXGW_ID"'",
    "enableSiteLink": false
  }' \
  --region "$AWS_REGION" \
  --query "virtualInterface.virtualInterfaceId" --output text)
echo "TVIF_ID=$TVIF_ID"

# Option B: Create a Private VIF (links directly to a VGW or VGW-backed DXGW, MTU 9001)
PVIF_ID=$(aws directconnect create-private-virtual-interface \
  --connection-id "$DX_CON_ID" \
  --new-private-virtual-interface '{
    "virtualInterfaceName": "legacy-private-vif",
    "vlan": 100,
    "asn": 65000,
    "mtu": 9001,
    "authKey": "<STRONG_BGP_MD5_SECRET>",
    "virtualGatewayId": "<VGW_ID>"
  }' \
  --region "$AWS_REGION" \
  --query "virtualInterface.virtualInterfaceId" --output text)

# Option C: Create a Public VIF (direct private-line access to S3 / DynamoDB / AWS Public IPs)
PUBVIF_ID=$(aws directconnect create-public-virtual-interface \
  --connection-id "$DX_CON_ID" \
  --new-public-virtual-interface '{
    "virtualInterfaceName": "aws-public-s3-vif",
    "vlan": 300,
    "asn": 65000,
    "amazonAddress": "198.51.100.1/30",
    "customerAddress": "198.51.100.2/30",
    "routeFilterPrefixes": [{"cidr": "198.51.100.0/29"}]
  }' \
  --region "$AWS_REGION" \
  --query "virtualInterface.virtualInterfaceId" --output text)
```
- **What it does**: Creates the requested VLAN-tagged BGP Virtual Interface(s) and captures `$TVIF_ID` / `$PVIF_ID` / `$PUBVIF_ID`.
- **Key parameters**:
  - `mtu: 8500` for Transit VIF vs `mtu: 9001` for Private VIF.
  - `authKey`: BGP MD5 authentication key protecting BGP session hijacking.
  - `routeFilterPrefixes`: Mandatory public CIDR(s) owned by you for Public VIFs.

### 5.5 Verification & Modification Commands
```bash
# Inspect Connections, MACsec Key State, DXGW Associations, and VIF BGP Status
aws directconnect describe-connections --connection-id "$DX_CON_ID" --region "$AWS_REGION"
aws directconnect describe-direct-connect-gateway-associations --direct-connect-gateway-id "$DXGW_ID" --region "$AWS_REGION"
aws directconnect describe-virtual-interfaces --virtual-interface-id "$TVIF_ID" --region "$AWS_REGION"

# Update Allowed Prefixes on DXGW-to-TGW Association dynamically
aws directconnect update-direct-connect-gateway-association \
  --association-id "$ASSOC_ID" \
  --add-allowed-prefixes-to-direct-connect-gateway cidr=10.30.0.0/16 \
  --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: AWS Direct Connect provisions **dedicated physical optical ports, colocation cross-connects, and virtual BGP circuits**—there is **NO "Stop/Pause" button** to halt port-hour charges while reserving fiber! Port-hour billing runs continuously from the moment the physical port becomes `available` (or `90 days` after LOA-CFA issuance if cross-connect isn't completed) until the connection is deleted.

```text
Physical Connection States:
  ordering --> requested --> pending (LOA-CFA issued; awaiting cross-connect) --> available (light detected, active)
                                                                                 |-- down (fiber/optic cut)
  deleting --> deleted

Virtual Interface (VIF) States:
  confirming (if hosted VIF) --> pending --> available (VLAN & BGP UP/DOWN monitored via bgpPeers)
  deleting --> deleted

DXGW Association States:
  associating (5-15 min global propagation) --> associated --> updating --> disassociating --> disassociated
```

### Lifecycle Operations Summary
- **Create & Activate**: Dedicated ports require cross-connect installation; Hosted Connections require `confirm-connection` (or `confirm-private-virtual-interface` / `confirm-transit-virtual-interface` for Hosted VIFs).
- **Maintenance / Failover Testing (`start-bgp-failover-test`)**: Direct Connect provides a built-in **Resiliency Toolkit Failover Test** (`aws directconnect start-bgp-failover-test`) that gracefully brings down BGP on one VIF for a set duration (`1–4320` minutes) to verify automatic failover to a redundant DX circuit or **Site-to-Site VPN backup** without physically unplugging fiber!
- **Rotate MACsec Keys**: MACsec CKN/CAK pairs cannot be edited in place; associate a **second** key (`associate-mac-sec-key`) with your router while traffic runs on the primary key (hitless MKA key rollover), verify `associated` status, then disassociate the old key (`disassociate-mac-sec-key`).
- **Delete**: Must delete all Virtual Interfaces -> disassociate DXGW Associations -> delete Direct Connect Gateway -> delete LAG/Connection (terminates cross-connect).

---

## 7. Service-to-Service Integration

### Integration 1: Direct Connect + Transit Gateway + Direct Connect Gateway (Multi-Region Hub)
- **Source / Destination**: On-Premises Core -> Transit VIF (`MTU 8500`) -> Direct Connect Gateway (`ASN 64512`) -> **[AWS Transit Gateway](./aws-transit-gateway.md)** (`ASN 64513`) -> Spoke VPCs (`us-east-1`, `us-west-2`).
- **Purpose**: Consolidates dozens/hundreds of VPCs across multiple Regions behind a single Transit VIF rather than creating 50 separate Private VIFs.
- **Prerequisites**: Distinct BGP ASNs (`On-Prem 65000` != `DXGW 64512` != `TGW 64513`), explicit `add-allowed-prefixes-to-direct-connect-gateway` configured, and **TGW Route Table Propagation** enabled for the DXGW attachment!
- **Testing & Troubleshooting**: Run `aws ec2 search-transit-gateway-routes` on the TGW Route Table to verify on-prem CIDRs (`192.168.0.0/16`) appear as `propagated` via the DXGW attachment.

### Integration 2: Direct Connect + Site-to-Site VPN (High-Availability Encrypted Failover)
- **Source / Destination**: On-Premises Edge -> Primary: Direct Connect Private/Transit VIF -> TGW; Backup: **[AWS Site-to-Site VPN](./aws-vpn.md)** -> TGW.
- **Purpose**: If a backhoe cuts the single physical DX fiber or the DX location suffers maintenance, BGP automatically converges within seconds onto the encrypted Site-to-Site IPsec VPN tunnels!
- **Routing Preference Mechanism (CRITICAL)**: AWS routing engine naturally prefers **Direct Connect BGP routes over VPN BGP routes** when identical prefixes (`192.168.0.0/16`) are learned—HOWEVER, to guarantee symmetric active/standby routing from on-prem -> AWS too, **AS-PATH prepend** (`65000 65000 65000`) or lower **Local Preference** on your on-premises router's VPN BGP neighbor so outbound on-prem traffic also prefers Direct Connect over VPN!
- **Variant (IPsec Over Public VIF)**: For sensitive data where MACsec isn't available (e.g., Hosted Connections), terminate the Site-to-Site VPN tunnels' outer public IPs **over a Direct Connect Public VIF**—delivering both **private fiber latency** AND **end-to-end AES-256 IPsec encryption**!

### Integration 3: Direct Connect + Route 53 Resolver (Hybrid Private DNS)
- **Source / Destination**: On-Premises DNS Server <-> Direct Connect Private/Transit VIF <-> **[Route 53 Resolver](./route-53-resolver.md)** Inbound/Outbound Endpoints (`10.10.x.x`).
- **Purpose**: Resolves private AWS RDS/ALB/Internal Private Hosted Zone names from on-prem (`app.aws.internal`) and corporate AD domains (`corp.local`) from inside AWS VPCs over the private fiber link.
- **Security**: Restrict Route 53 Resolver Inbound Endpoint SG to allow **TCP/UDP `53`** strictly from on-premises DNS server IPs (`192.168.1.10/32`, `192.168.1.11/32`).

### Integration Architecture Diagram

```mermaid
flowchart LR
    OnPrem["On-Prem Core Router (192.168.0.0/16, ASN 65000)"] -->|"Primary: 10G Fiber + MACsec + Transit VIF"| DXGW["Direct Connect Gateway (ASN 64512)"]
    OnPrem -.->|"Backup: Site-to-Site IPsec VPN (AS-Path Prepend)"| TGW["AWS Transit Gateway (ASN 64513)"]
    DXGW -->|"Allowed Prefixes: 10.0.0.0/8"| TGW
    TGW -->|"10.10.0.0/16"| VPC1["Prod VPC (Route 53 Inbound Endpoint)"]
    TGW -->|"10.20.0.0/16"| VPC2["Data VPC (Private RDS / EC2)"]
    OnPrem -->|"Public VIF (BGP Communities)"| S3["Amazon S3 (Private Line Access)"]
```

---

## 8. Security and Encryption

### Encryption in Transit (CRITICAL Reality Check)
> **Raw AWS Direct Connect traffic is NOT encrypted in transit!** While physically isolated from the public internet inside private optical fiber and AWS backbone links, packets traverse carrier cages and cross-connects unencrypted unless you explicitly enable Layer 2 or Layer 3 encryption.

1. **Layer 2 Encryption — IEEE 802.1AE MACsec (`10G`/`100G` Dedicated & LAGs)**:
   - Hardware-rate line-speed AES-GCM-256 encryption between your border router and the AWS Direct Connect edge router (zero CPU penalty).
   - Uses **CKN (Connection Key Name)** and **CAK (Connectivity Association Key)** negotiated via **MACsec Key Agreement (MKA)**.
   - Store CKN/CAK securely inside **AWS Secrets Manager** (encrypted with a **Customer-Managed KMS Key**) rather than plain scripts, and associate via `--secret-arn`!
   - Enforce **`encryption-mode = must_encrypt`** after testing so unencrypted frames are dropped immediately.
2. **Layer 3 End-to-End Encryption — IPsec Over Direct Connect Public VIF (or Private VIF)**:
   - When using Hosted Connections, `1G` ports, or compliance mandates requiring **end-to-end encryption all the way into VPC/TGW** (not just hop-by-hop to the AWS cage), run **AWS Site-to-Site VPN over a Direct Connect Public VIF** (using BGP community `7224:9100` to peer with AWS VPN regional public IPs over DX) OR deploy Transit Gateway Connect/IPsec appliances.
3. **Application Layer Encryption**: Always enforce **TLS 1.2/1.3** for HTTP, PostgreSQL/MySQL (`rds.force_ssl=1`), and S3 (`aws:SecureTransport=true`) even over Direct Connect!

### BGP & Control-Plane Security
- **BGP MD5 Authentication (`authKey`)**: Always configure a unique MD5 password on every Private, Public, and Transit VIF BGP session to prevent unauthorized BGP session hijacking.
- **Prefix Filtering & Max Prefix Limits**: Configure strict inbound/outbound BGP prefix filters on your on-premises router AND **Allowed Prefixes** on DXGW-TGW associations; note AWS caps BGP advertised prefixes at **100 routes per Private VIF** (VGW), **200 prefixes from AWS per TGW DXGW association**, and **20 prefixes from on-prem to TGW** (summarize into `/16` supernets!).
- **Secrets Manager & IAM**: Restrict `directconnect:*` and `secretsmanager:GetSecretValue` to dedicated Network Admin IAM roles with MFA required.

### Security Checklist
- **[Mandatory]** Never treat unencrypted Direct Connect fiber as encrypted—enable **MACsec (`must_encrypt`)** on `10G`/`100G` Dedicated connections AND/OR **TLS 1.2+ / IPsec VPN over Public VIF**.
- **[Mandatory]** Configure **BGP MD5 Authentication (`authKey`)** on every Virtual Interface.
- **[Mandatory]** Configure an **AWS Site-to-Site VPN backup** (or dual-location DX High/Maximum Resiliency) so a single fiber cut never causes an outage.
- **[Recommended]** Store MACsec CKN/CAK keys in **AWS Secrets Manager (KMS-encrypted)** and rotate them hitlessly with dual-key association.
- **[Recommended]** Apply strict BGP prefix summarization (stay well below VGW `100`-route and TGW `20`-route limits) and enable **BFD** (`300ms x 3`) for sub-second link failure detection.
- **[Optional]** Enable **Jumbo Frames** (`MTU 9001` on Private VIF; `MTU 8500` on Transit VIF) for bulk storage/DB migrations.
- **[Competition-Specific]** Never trigger paid `create-connection` physical port orders inside restricted sandbox accounts unless explicitly directed; verify `us-east-1`, tag resources, and validate DXGW mutual exclusion rules (`Private+VGW` vs `Transit+TGW`).

---

## 9. Monitoring

### Amazon CloudWatch Metrics (`AWS/DX` Namespace)
Direct Connect publishes metrics to CloudWatch in the **connection's associated home AWS Region (`us-east-1`)** at 5-minute (or 1-minute enhanced) intervals:

| Metric Name | Unit / Value | Key Dimensions | Diagnostic Meaning |
| :--- | :--- | :--- | :--- |
| **`ConnectionState`** | `1` (Up) / `0` (Down) | `ConnectionId` | Physical Layer 1/2 link up/down status (works for both Dedicated & Hosted!) |
| **`ConnectionBpsEgress` / `Ingress`** | Bits/Sec (`Average`) | `ConnectionId` | Total physical port bandwidth utilization (watch for >80% saturation) |
| **`ConnectionLightLevelTx` / `Rx`** | dBm | `ConnectionId`, `OpticalLaneNumber` | Optical transceiver transmit/receive light power (low dBm = dirty/bent/failing fiber!) |
| **`ConnectionEncryptionState`** | `1` (Encrypted) / `0` (Unencrypted) | `ConnectionId` | Confirms MACsec 802.1AE encryption is actively protecting the link |
| **`VirtualInterfaceBpsEgress` / `Ingress`** | Bits/Sec | `VirtualInterfaceId` | Per-VIF traffic rate isolating noisy VLANs/applications |
| **`VirtualInterfacePpsEgress` / `Ingress`** | Packets/Sec | `VirtualInterfaceId` | Packet rate (spot microbursts or PPS limits) |
| **`ConnectionErrorCount`** | Count | `ConnectionId` | Physical CRC/frame errors indicating bad optic or patch cable |

### CloudWatch Alarms & Resiliency Monitoring
```bash
SNS_ARN=$(aws sns create-topic --name dx-alerts --region us-east-1 --query "TopicArn" --output text)

# 1. Alarm immediately if physical Direct Connect link goes down
aws cloudwatch put-metric-alarm \
  --alarm-name "DX-Physical-Link-Down" \
  --namespace "AWS/DX" \
  --metric-name "ConnectionState" \
  --dimensions Name=ConnectionId,Value="$DX_CON_ID" \
  --statistic Minimum \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions "$SNS_ARN" \
  --region us-east-1

# 2. Alarm if MACsec encryption drops on a 10G/100G connection
aws cloudwatch put-metric-alarm \
  --alarm-name "DX-MACsec-Unencrypted" \
  --namespace "AWS/DX" \
  --metric-name "ConnectionEncryptionState" \
  --dimensions Name=ConnectionId,Value="$DX_CON_ID" \
  --statistic Minimum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions "$SNS_ARN" \
  --region us-east-1
```

### AWS Health & CloudTrail Auditing
- **AWS Health Dashboard / EventBridge**: Subscribe to `AWS_DIRECTCONNECT_MAINTENANCE_SCHEDULED` and `AWS_DIRECTCONNECT_OPERATIONAL_NOTIFICATION` events via Amazon EventBridge so planned fiber/router maintenance triggers proactive BGP draining onto your backup link.
- **AWS CloudTrail**: Audits `CreateConnection`, `AllocateHostedConnection`, `CreatePrivateVirtualInterface`, `AssociateMacSecKey`, `CreateDirectConnectGatewayAssociation`, and `StartBgpFailoverTest`.

---

## 10. Verification

### 10.1 Console Verification
1. **Direct Connect -> Connections**: Connection state = **`Available`**, **MACsec status** = `Encrypted` (`must_encrypt`), **Optical Light Level** within nominal vendor range (typically `-1 dBm` to `-9 dBm`).
2. **Direct Connect -> Virtual interfaces -> `prod-transit-vif`**: **State** = **`Available`**, **BGP status** = **`Up`**, **MTU** = `8500`.
3. **Direct Connect -> Direct Connect gateways -> `global-prod-dxgw`**: **Gateway associations** = **`Associated`**, **Allowed prefixes** includes `10.10.0.0/16`, `10.20.0.0/16`.

### 10.2 CLI Verification Commands
```bash
# 1. Verify Physical Link & MACsec State
aws directconnect describe-connections \
  --connection-id "$DX_CON_ID" \
  --query "connections[0].{State:connectionState,Bandwidth:bandwidth,MacSec:macSecCapable,EncryptionMode:encryptionMode,PortStatus:portEncryptionStatus}" \
  --region us-east-1

# 2. Verify Virtual Interface State & BGP Peering Status
aws directconnect describe-virtual-interfaces \
  --virtual-interface-id "$TVIF_ID" \
  --query "virtualInterfaces[0].{State:virtualInterfaceState,VLAN:vlan,MTU:mtu,BGP:bgpPeers[*].{ASN:asn,Status:bgpStatus,AmazonIP:amazonAddress,CustIP:customerAddress}}" \
  --region us-east-1

# 3. Verify Direct Connect Gateway Association & Allowed Prefixes
aws directconnect describe-direct-connect-gateway-associations \
  --direct-connect-gateway-id "$DXGW_ID" \
  --query "directConnectGatewayAssociations[*].{Gateway:associatedGateway.id,State:associationState,Prefixes:allowedPrefixesToDirectConnectGateway}" \
  --region us-east-1

# 4. Run Automated BGP Failover Test (e.g., 5 minutes = 5) to prove VPN backup works
aws directconnect start-bgp-failover-test \
  --virtual-interface-id "$TVIF_ID" \
  --test-duration-in-minutes 5 \
  --region us-east-1
```
- **Healthy Output Indicator**: `connectionState: "available"`, `portEncryptionStatus: "Encryption Up"`, `bgpStatus: "up"`, `associationState: "associated"`.
- **Failure Indicator**: `bgpStatus: "down"`, `connectionState: "down"`, `associationState: "associating"` stuck or missing `allowedPrefixesToDirectConnectGateway`.

---

## 11. Troubleshooting

### Case 1: Physical Port is `down` or `ConnectionLightLevelRx` Out of Range
- **Symptom**: `ConnectionState = 0` (`down`), BGP never comes up after cross-connect completion.
- **Diagnosis**: Single-mode fiber polarity reversed (TX/RX swapped), wrong optic type (e.g., multi-mode `SR` instead of single-mode `10GBASE-LR` / `1000BASE-LX`), or dirty patch cord in the colocation Meet-Me Room.
- **Diagnostic Commands**:
  ```bash
  aws directconnect describe-connections --connection-id "$DX_CON_ID" --region us-east-1
  aws cloudwatch get-metric-statistics --namespace "AWS/DX" --metric-name "ConnectionLightLevelRx" --dimensions Name=ConnectionId,Value="$DX_CON_ID" --start-time "$(date -u -d '30 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" --period 300 --statistics Average --region us-east-1
  ```
- **Root Cause**: RX optical light level reads `-40 dBm` (no light) due to swapped TX/RX fiber pair or carrier patch mismatch.
- **Fix**: Open colocation remote-hands ticket to roll/swap TX-RX fiber polarity and verify single-mode `1310nm` LR/LX transceiver compliance; disable `auto-negotiation` if required on 1G ports? Wait—AWS Direct Connect **requires `1000BASE-LX` (1G) / `10GBASE-LR` (10G) with speed/duplex auto-negotiation disabled** (1G/10G fixed full duplex? Actually let's be precise: AWS 1G ports use auto-negotiation disabled or enabled depending on hardware—AWS docs specify `1000BASE-LX` / `10GBASE-LR` with auto-negotiation off on 10G and check LOA-CFA specs!).
- **Verification**: `ConnectionLightLevelRx` rises to `-2` to `-8 dBm` and `ConnectionState` becomes `1` (`available`).

### Case 2: Physical Connection is `available`, Yet BGP Status Stays `down`
- **Symptom**: `ConnectionState = 1`, light levels healthy, `bgpPeers[0].bgpStatus: "down"`.
- **Diagnosis**: 802.1Q VLAN tag mismatch, wrong `/30` peer IP, BGP MD5 `authKey` mismatch, MACsec `must_encrypt` mismatch (router sending unencrypted frames while AWS requires MACsec!), or customer firewall blocking TCP `179`.
- **Diagnostic Commands**:
  ```bash
  aws directconnect describe-virtual-interfaces --virtual-interface-id "$TVIF_ID" --region us-east-1
  aws directconnect describe-connections --connection-id "$DX_CON_ID" --query "connections[0].{EncMode:encryptionMode,PortEnc:portEncryptionStatus}" --region us-east-1
  ```
- **Root Cause**: Subinterface on customer router missing `encapsulation dot1Q 200`, mismatched MD5 key, or MACsec MKA session down while `encryptionMode=must_encrypt`.
- **Fix**: Match VLAN ID (`200`), peer IPs (`169.254.100.1`/`2`), ASN (`65000`), and MD5 `authKey`; verify MACsec MKA status (`show macsec summary`) or temporarily set `should_encrypt` to isolate L2 MACsec vs L3 BGP.
- **Verification**: `bgpStatus` becomes `"up"` within 30 seconds.

### Case 3: BGP is `up`, Yet Zero VPC Routes Appear On-Premises (or >20 On-Prem Prefixes Dropped)
- **Symptom**: BGP session `ESTABLISHED`, yet on-prem router learns 0 AWS routes—OR AWS drops on-prem routes!
- **Diagnosis**: Two classic limits/configs:
  1. Missing **Allowed Prefixes** on the DXGW-to-TGW association (or missing TGW Route Table propagation!).
  2. Exceeded AWS BGP prefix limits: **max `100` prefixes** from on-prem on a Private VIF (VGW drops the BGP session!), or **max `20` prefixes** from on-prem on a Transit VIF -> TGW!
- **Diagnostic Commands**:
  ```bash
  aws directconnect describe-direct-connect-gateway-associations --direct-connect-gateway-id "$DXGW_ID" --region us-east-1
  aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id <TGW_RT_ID> --filters "Name=type,Values=propagated" --region us-east-1
  ```
- **Root Cause**: On-prem advertised 35 individual `/24` subnets over a Transit VIF (exceeding the 20-route limit, causing TGW to reject routes), OR `allowedPrefixesToDirectConnectGateway` was empty.
- **Fix**: Summarize on-prem advertisements into supernets (`192.168.0.0/16`) under the 20/100 limit, add `10.10.0.0/16` to DXGW Allowed Prefixes, and enable TGW Route Table propagation from the DXGW attachment.
- **Verification**: On-prem `show bgp ipv4 unicast` shows `10.10.0.0/16` and `search-transit-gateway-routes` shows `192.168.0.0/16`.

### Case 4: `DirectConnectException` Attempting to Mix Private VIF and Transit VIF on Same DXGW
- **Symptom**: `create-direct-connect-gateway-association` fails with error stating DXGW cannot mix VGW and Transit Gateway associations.
- **Diagnosis**: A single Direct Connect Gateway is strictly mutually exclusive between VGW/Private VIFs and TGW/Transit VIFs.
- **Diagnostic Commands**:
  ```bash
  aws directconnect describe-direct-connect-gateway-associations --direct-connect-gateway-id "$DXGW_ID" --region us-east-1
  ```
- **Root Cause**: Attempting to attach a TGW to a DXGW that already has a VGW (or Private VIF) attached.
- **Fix**: Create a **second dedicated Direct Connect Gateway** for the Transit Gateway + Transit VIF (you can run both Private VIFs and Transit VIFs simultaneously on the same Dedicated physical connection—up to 4 Transit VIFs + Private/Public VIFs!).
- **Verification**: Separate `dxgw-tgw` associates cleanly with `<TGW_ID>`.

---

## 12. Cost and Cleanup

### Pricing Dimensions (`us-east-1`)
1. **Port Hours**: Fixed hourly fee based on Dedicated/Hosted bandwidth (`1 Gbps ~$0.30/hr`, `10 Gbps ~$2.25/hr`, `100 Gbps ~$22.50/hr` for Dedicated; Partner prices vary for Hosted). Billed 24/7 regardless of traffic volume!
2. **Data Transfer Out (DTO)**: Significantly discounted compared to internet DTO (`~$0.02/GB` in `us-east-1` vs `~$0.09/GB` internet DTO). **Data Transfer IN (to AWS)** is `$0.00/GB`.
3. **SiteLink Add-on**: Hourly port add-on + per-GB fee only if Direct Connect SiteLink is enabled for global DX-to-DX routing.
4. *(Note: Direct Connect Gateway itself has `$0` hourly fee, though Transit Gateway attachments incur TGW hourly + per-GB processing charges!)*

### Cost Optimization & Competition `[CR]` Traps
- **Trap 1 — Ordering 10G Dedicated When a 500M/1G Hosted Connection Suffices**: Unless you need >1 VIF, MACsec, or LAG, a Hosted Connection avoids dedicated port waste at lower bandwidths.
- **Trap 2 — Orphaned Connections After Migration**: Deleting VIFs stops traffic, NOT port-hour billing! You **must delete the physical Connection / Hosted Connection** to stop hourly port charges.

### Safe Dependency-Ordered Cleanup
```bash
# 1. Delete Virtual Interfaces first
aws directconnect delete-virtual-interface --virtual-interface-id "$TVIF_ID" --region us-east-1

# 2. Disassociate Direct Connect Gateway from TGW/VGW (wait for disassociated state ~5-10 min)
aws directconnect delete-direct-connect-gateway-association --association-id "$ASSOC_ID" --region us-east-1

# 3. Delete Direct Connect Gateway
aws directconnect delete-direct-connect-gateway --direct-connect-gateway-id "$DXGW_ID" --region us-east-1

# 4. Disassociate MACsec key (if any) and Delete Physical Connection (STOPS PORT BILLING!)
aws directconnect disassociate-mac-sec-key --connection-id "$DX_CON_ID" --secret-arn "<SECRET_ARN>" --region us-east-1
aws directconnect delete-connection --connection-id "$DX_CON_ID" --region us-east-1
```

---

## 13. Competition Quick Notes

- **Three VIFs Cheat Sheet**:
  - **Private VIF** -> `VGW` or `VGW-DXGW` | **MTU `1500` / `9001`** | Max `100` BGP routes from on-prem.
  - **Public VIF** -> AWS Public IPs (`S3`, `DynamoDB`, `VPN` endpoints) | **BGP Communities** (`7224:9100/9200/9300`).
  - **Transit VIF** -> `TGW-DXGW` ONLY (up to `6` TGWs) | **MTU `1500` / `8500`** | Max `4` Transit VIFs per Dedicated port; max `20` BGP routes from on-prem!
- **Top 4 Exam/Architecture Rules**:
  1. **DX is NOT encrypted by default** — use **MACsec (802.1AE)** on `10G`/`100G` Dedicated connections OR **IPsec VPN over Public VIF** for L3 end-to-end encryption!
  2. **DXGW Mutual Exclusion** — A DXGW handles **either** Private+VGW **or** Transit+TGW, **never both**!
  3. **DXGW Allowed Prefixes** — You MUST specify VPC CIDRs in `add-allowed-prefixes-to-direct-connect-gateway` or on-prem learns zero routes from TGW.
  4. **AWS Prefers DX over VPN automatically** — When running VPN backup alongside DX, configure BGP AS-PATH prepend on your on-prem router's VPN peer so return traffic stays symmetric!
- **Key CLI One-Liners**:
  ```bash
  aws directconnect describe-connections --query "connections[*].{ID:connectionId,Name:connectionName,State:connectionState,BW:bandwidth,Enc:encryptionMode}" --output table --region us-east-1
  aws directconnect describe-virtual-interfaces --query "virtualInterfaces[*].{ID:virtualInterfaceId,Type:virtualInterfaceType,State:virtualInterfaceState,VLAN:vlan,MTU:mtu}" --output table --region us-east-1
  ```
- **Competition Evaluation Checklist**:
  - [ ] Home Region **`us-east-1`** verified
  - [ ] Distinct ASNs used (`On-Prem` != `DXGW` != `TGW`)
  - [ ] **Allowed Prefixes** populated on DXGW-TGW association and TGW Route Table propagation enabled
  - [ ] **BGP MD5 (`authKey`)**, **MACsec** (`10G`/`100G` Dedicated), and **Site-to-Site VPN failover** configured
  - [ ] CloudWatch Alarms active for **`ConnectionState < 1`** and **`ConnectionEncryptionState < 1`**

---

## 14. Official References

- [AWS Direct Connect User Guide](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)
- [Direct Connect Virtual Interfaces & Routing Policies](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html)
- [Direct Connect Gateways & Transit Gateway Associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways-intro.html)
- [MAC Security (MACsec) for AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/mac-sec.html)
- [Monitoring AWS Direct Connect with CloudWatch (`AWS/DX`)](https://docs.aws.amazon.com/directconnect/latest/UserGuide/monitoring-cloudwatch.html)
- [AWS Direct Connect Quotas & Limits](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)
- [AWS CLI `directconnect` Command Reference](https://docs.aws.amazon.com/cli/latest/reference/directconnect/index.html)
