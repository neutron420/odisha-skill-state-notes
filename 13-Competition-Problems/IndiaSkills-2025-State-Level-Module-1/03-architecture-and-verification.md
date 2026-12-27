# IndiaSkills 2025 — State Level Module 1: Architecture Diagrams & Verification

> Reference architecture blueprint combining the core patterns tested across `S1-01`–`S1-25`, adhering strictly to official AWS service names, VPC/AZ/subnet boundaries, and Well-Architected separation. *(See also editable `.drawio` templates in [15-Architecture-Diagrams](../../15-Architecture-Diagrams/).)*

---

## 1. Master Reference Physical & Logical Architecture Diagram

```mermaid
flowchart TB
    Users["Internet Clients"] -->|"HTTPS 443"| R53["Amazon Route 53 (Weighted / Alias)"]
    R53 --> WAF["AWS WAF (Managed SQLi & Rate Rules)"]
    WAF --> CF["Amazon CloudFront (OAC + Compression + Edge Cache)"]
    CF -->|"OAC Signed REST"| S3Web["Amazon S3 (Static Assets | Block Public Access ON | SSE-S3)"]
    WAF -->|"Dynamic API / Web"| ALB

    subgraph Region["AWS Region: us-east-1 | Prod Environment"]
        subgraph VPC["Amazon VPC (10.10.0.0/16) | VPC Flow Logs ON"]
            IGW["Internet Gateway"]
            subgraph AZ1["Availability Zone: us-east-1a"]
                Pub1["Public Subnet (10.10.1.0/24) | NAT GW + ALB"]
                App1["Private App Subnet (10.10.11.0/24) | App-SG"]
                DB1["Private DB Subnet (10.10.21.0/24) | DB-SG"]
            end
            subgraph AZ2["Availability Zone: us-east-1b"]
                Pub2["Public Subnet (10.10.2.0/24) | ALB"]
                App2["Private App Subnet (10.10.12.0/24) | App-SG"]
                DB2["Private DB Subnet (10.10.22.0/24) | DB-SG"]
            end
            ALB["Application Load Balancer (ALB-SG: 443/80)"]
            IGW --> ALB
            ALB --> App1 & App2
            App1 & App2 -->|"TCP 5432"| DB1["Amazon RDS Primary (Multi-AZ)"]
            DB1 -.->|"Sync Standby"| DB2["Amazon RDS Standby"]
            App1 & App2 -->|"Read Analytics"| DBRep["Amazon RDS Read Replica"]
            App1 & App2 -->|"Gateway Endpoint"| S3Web
        end
        APIGW["Amazon API Gateway (Usage Plans + X-Ray)"] -->|"Proxy"| Lambda["AWS Lambda"]
        Lambda --> DDB["Amazon DynamoDB (KMS + On-Demand)"]
        S3Web --> SQS["Amazon SQS + DLQ"] --> Lambda
    end

    CW["Amazon CloudWatch (Metrics, Logs, Alarms) + AWS CloudTrail"] -.->|"Alerts + Runbooks"| SNS["Amazon SNS"]
```

---

## 2. State-Level Diagram Verification Checklist (Before Exporting SVG/PNG)

- [ ] **Official Service Names Used Everywhere**: `Amazon S3`, `Amazon EC2`, `Amazon VPC`, `Amazon RDS`, `Amazon DynamoDB`, `Amazon CloudFront`, `AWS Lambda`, `Application Load Balancer`, `Amazon CloudWatch`.
- [ ] **Official AWS Icons Used**: Loaded from `Draw.io` -> *More Shapes* -> *Networking -> AWS* (latest AWS Architecture Icons).
- [ ] **Every Component Labeled**: Service Name + Region (`us-east-1`) + Environment (`Prod`) + Function (e.g., `OLTP Primary DB`).
- [ ] **Boundaries Explicitly Drawn**: AWS Cloud box -> Region (`us-east-1`) -> Amazon VPC (`CIDR`) -> Availability Zones -> Public vs Private Subnets -> Security Groups.
- [ ] **Traffic Arrows Labeled**: Protocol + Port (`HTTPS 443`, `TCP 5432`, `OAC SigV4`, `SQS Poll`) and direction shown cleanly.
- [ ] **Deliverables Packaged**:
  1. `architecture-diagram.svg` (and `.png` high-DPI + `.drawio` source)
  2. `layer-explanation.md` (1–2 concise lines per layer)
  3. `assumptions.md` (Region, CIDRs, HA, Security/Encryption, Backup retention)
