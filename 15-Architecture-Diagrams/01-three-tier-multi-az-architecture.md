# 01 — Three-Tier Multi-AZ Web Architecture Diagrams

> Compliant with **IndiaSkills 2025 State Level Module 1** diagramming standards: Official AWS service names, logical layer separation, Region/VPC/AZ/Subnet/SG boundaries, and traffic protocol labels.
> Editable Draw.io file: [three-tier-aws.drawio](./three-tier-aws.drawio)

---

## Physical & Logical Architecture Diagram

```mermaid
flowchart TB
    Users["Internet Clients"] -->|"HTTPS TCP 443"| R53["Amazon Route 53 (Alias A | us-east-1)"]
    R53 -->|"Static Assets"| CF["Amazon CloudFront + AWS WAF"]
    CF -->|"OAC SigV4 (HTTPS 443)"| S3Static["Amazon S3 (Static Assets | Block Public Access ON | SSE-S3)"]
    R53 -->|"Dynamic Web Requests"| IGW["Internet Gateway"]

    subgraph Cloud["AWS Cloud | Region: us-east-1 | Prod"]
        subgraph VPC["Amazon VPC (10.10.0.0/16) | Flow Logs Enabled"]
            IGW --> ALB["Application Load Balancer (ALB-SG: Inbound 443/80)"]
            subgraph AZ1["Availability Zone: us-east-1a"]
                Pub1["Public Subnet (10.10.1.0/24)"]
                NAT1["NAT Gateway (AZ-a)"]
                App1["Private App Subnet (10.10.11.0/24) | Amazon EC2 ASG (App-SG: 8080 from ALB-SG)"]
                DB1["Private DB Subnet (10.10.21.0/24) | Amazon RDS Primary (DB-SG: 5432 from App-SG)"]
            end
            subgraph AZ2["Availability Zone: us-east-1b"]
                Pub2["Public Subnet (10.10.2.0/24)"]
                NAT2["NAT Gateway (AZ-b)"]
                App2["Private App Subnet (10.10.12.0/24) | Amazon EC2 ASG (App-SG: 8080 from ALB-SG)"]
                DB2["Private DB Subnet (10.10.22.0/24) | Amazon RDS Multi-AZ Standby"]
            end
            ALB -->|"HTTP 8080"| App1 & App2
            App1 & App2 -->|"PostgreSQL TCP 5432"| DB1
            DB1 -.->|"Sync Block Replication"| DB2
            App1 -->|"0.0.0.0/0 Egress"| NAT1 --> IGW
            App2 -->|"0.0.0.0/0 Egress"| NAT2 --> IGW
        end
        App1 & App2 -->|"Gateway Endpoint (443)"| S3Logs["Amazon S3 (ALB Access Logs & Backups)"]
    end
```

---

## Layer-Wise Explanation (State-Level Deliverable Format)
- **Edge & Security Layer**: **Amazon Route 53** resolves client DNS to **Amazon CloudFront** + **AWS WAF** for static content and **Application Load Balancer** for dynamic traffic over TLS 1.2+.
- **Network Layer**: Multi-AZ **Amazon VPC** (`10.10.0.0/16`, `us-east-1`) isolates Public (ALB, NAT Gateway), Private App (EC2 Auto Scaling), and Private DB (RDS) subnets with chained **Security Groups** (`ALB-SG -> App-SG -> DB-SG`).
- **Compute Layer**: **Amazon EC2 Auto Scaling** across `us-east-1a` and `us-east-1b` scales stateless instances based on ALB request count/CPU, accessing OS patches securely via **NAT Gateway** and management via **AWS Systems Manager**.
- **Data Layer**: **Amazon RDS** PostgreSQL runs Multi-AZ synchronous standby for zero-SPOF failover (`backup_retention >= 14` days, encrypted, deletion protected), while private **Amazon S3** uses Origin Access Control (OAC) and Gateway Endpoints.
