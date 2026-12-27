# AWS Architecture Diagrams Library

> Visual diagrams adhering to **IndiaSkills 2025 State Level Module 1** requirements: official AWS service names, logical separation (Edge/Network/Compute/Data/Security), VPC/AZ/Public-Private Subnet boundaries, Security Groups, ports/protocols, and bidirectional traffic explanations.

---

## How to Open & Export Editable `.drawio` Diagrams (`SVG` / `PNG`)
1. Open [diagrams.net](https://app.diagrams.net/) (or offline Draw.io Desktop).
2. Click **File -> Open from -> Device** and open any `.drawio` file in this directory.
3. Click **File -> Export as -> SVG** or **PNG** (use 200% zoom for crisp competition submissions!).
4. Verify official AWS Architecture Icons (*More Shapes -> Networking -> AWS*).

---

## Diagram Catalog

| Diagram | Format | Architecture Covered |
|---|---|---|
| [01 — Three-Tier Multi-AZ Web Architecture](./01-three-tier-multi-az-architecture.md) & [three-tier-aws.drawio](./three-tier-aws.drawio) | Mermaid + Draw.io XML | Route 53 -> CloudFront/WAF -> ALB -> EC2 ASG (Private App) -> RDS Multi-AZ + Read Replica + NAT + S3 |
| [02 — Serverless & Event-Driven Architecture](./02-serverless-and-event-driven.md) | Mermaid | API Gateway -> VPC Lambda -> DynamoDB + S3 -> SQS + DLQ -> Lambda |
| [03 — Container & Hybrid Multi-VPC Networking](./03-containers-and-multi-vpc-networking.md) & [central-egress-firewall.drawio](./central-egress-firewall.drawio) | Mermaid + Draw.io XML | ECR -> ECS Fargate + Shared Cross-VPC EFS; Transit Gateway + Central Egress VPC + AWS Network Firewall |
| [04 — WSC2024 Day 1 & Day 2 Reference Topologies](./04-wsc2024-day1-day2-topologies.md) | Mermaid | UnicornTech 3-VPC Pipeline (`DataProcessingAPP`/`DataExtractionAPP`) & Day 2 Kinesis+RCF+Aurora+ECS |
| [05 — Troubleshooting Decision Trees](./05-troubleshooting-decision-trees.md) | Mermaid | EC2 Unreachable/SSH, S3/CloudFront `403`, Lambda VPC Timeout, EKS `NotReady`, Glue ETL |
