# 03 — Containers & Multi-VPC Centralized Egress Firewall Diagrams

> Editable Draw.io file for Centralized Egress Firewall: [central-egress-firewall.drawio](./central-egress-firewall.drawio)

## Pattern A: Cross-VPC ECS Fargate Sharing Amazon EFS (`WSC2024 Day 3 Challenge 8`)

```mermaid
flowchart LR
    ALB["Application Load Balancer (Public Subnets | Access Logs)"] -->|"Target IP (awsvpc)"| ECS1["Amazon ECS Fargate (VPC 1 | Platform 1.4.0)"]
    ALB -->|"Target IP"| ECS2["Amazon ECS Fargate (VPC 2)"]
    subgraph VPC1["VPC 1 (10.1.0.0/16)"]
        ECS1
    end
    subgraph VPC2["VPC 2 (10.2.0.0/16)"]
        ECS2 -->|"Local NFS TCP 2049"| EFS["Amazon EFS (EFS-SG: Allow TCP 2049 from VPC1 CIDR & VPC2 CIDR)"]
    end
    ECS1 -->|"VPC Peering / Transit Gateway + Mount Target IP (TCP 2049 TLS)"| EFS
    ECR["Amazon ECR (Immutable Tags + Endpoint)"] -.->|"Image Pull"| ECS1 & ECS2
```

## Pattern B: Transit Gateway + Centralized Egress Inspection (`WSC2024 Day 3 Challenge 9`)

```mermaid
flowchart LR
    SpokeA["Spoke VPC A (0.0.0.0/0 -> TGW)"] --> TGW["AWS Transit Gateway (Appliance Mode ENABLED)"]
    SpokeB["Spoke VPC B (0.0.0.0/0 -> TGW)"] --> TGW
    subgraph EgressVPC["Central Egress VPC (10.99.0.0/16)"]
        TGW -->|"TGW Attachment"| TGWSub["TGW Subnet (0.0.0.0/0 -> Firewall VPCE)"]
        TGWSub -->|"Inspection"| FWSub["Firewall Subnet (AWS Network Firewall | 0.0.0.0/0 -> NAT | Spokes -> TGW)"]
        FWSub -->|"SNAT"| PubSub["Public Subnet (NAT GW -> IGW | Return Spokes -> Firewall VPCE)"]
    end
    PubSub --> IGW["Internet Gateway"]
```
