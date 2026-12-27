# AWS Cloud Computing Documentation & Odisha Skill Competition Handbook

> Complete offline-ready AWS engineering textbook, AWS Console & CLI v2 implementation handbook, networking connection guide, troubleshooting playbook, and solved competition archive for **Odisha State-Level / IndiaSkills 2025 & WorldSkills Trade 53 (Cloud Computing)**.

---

## Quick Navigation

### Core Master Indexes
| Document | Purpose |
|---|---|
| [SERVICE-INDEX.md](./SERVICE-INDEX.md) | Complete categorized AWS Service Inventory (Categories A–L) with links & status |
| [COMPETITION-INDEX.md](./COMPETITION-INDEX.md) | All District, State, and WorldSkills 2024 problem sets, source PDFs, and solved runbooks |
| [REQUIREMENTS_MATRIX.md](./REQUIREMENTS_MATRIX.md) | Exact rules, naming constraints, schemas, prohibited services, and marking criteria |
| [COMPETITION_QUICK_REVISION.md](./COMPETITION_QUICK_REVISION.md) | Rapid timed-exam checklists, scoring levers, and last-minute verification commands |
| [COMMAND-REFERENCE.md](./COMMAND-REFERENCE.md) | Complete AWS CLI v2, SSH, SSM, Docker, and `kubectl` command library |
| [CONNECTION-MATRIX.md](./CONNECTION-MATRIX.md) | Service-to-service integration matrix (Ports, Protocols, Routes, IAM, Security) |
| [ROADMAP.md](./ROADMAP.md) | 13-Phase execution plan & structured competition study path |
| [PROGRESS.md](./PROGRESS.md) | Live service-by-service 10-pillar completeness matrix & audit status |

---

## Knowledge Base Structure

### AWS Service Categories (Categories A–L)
- [01 — Global Infrastructure & Fundamentals](./01-Global-Infrastructure-and-Fundamentals/) *(Regions, AZs, Edge, Accounts, Orgs, Well-Architected, Cost)*
- [02 — Networking (Highest Priority)](./02-Networking/) *(Start with [00-networking-connection-handbook.md](./02-Networking/00-networking-connection-handbook.md))*
- [03 — Compute](./03-Compute/) *(EC2, AMI, EBS, Instance Store, ENI, ASG, Lambda, Batch, Beanstalk, Lightsail)*
- [04 — Storage](./04-Storage/) *(S3, Storage Classes, Versioning, Lifecycle, Replication, Policies, Encryption, Static Hosting, EFS, FSx, Backup)*
- [05 — Database](./05-Database/) *(RDS, Aurora, DynamoDB, Redshift, ElastiCache, Subnet Groups, Multi-AZ, Read Replicas, PITR)*
- [06 — IAM & Security](./06-IAM-and-Security/) *(IAM, KMS, Secrets Manager, Systems Manager, ACM, WAF, Shield, GuardDuty, Security Hub, CloudTrail, Config, Inspector)*
- [07 — Monitoring & Observability](./07-Monitoring-and-Observability/) *(CloudWatch Metrics/Logs/Alarms/Dashboards/Agent, EventBridge, X-Ray, SNS)*
- [08 — Application Integration](./08-Application-Integration/) *(API Gateway, SQS, SNS, EventBridge, Step Functions, Kinesis Streams/Firehose/Analytics)*
- [09 — Containers & Kubernetes](./09-Containers-and-Kubernetes/) *(Docker, ECR, ECS, Fargate, EKS, Kubernetes, Karpenter, EFS Integration)*
- [10 — DevOps & CI/CD](./10-DevOps-and-CI-CD/) *(CodeBuild, CodeDeploy, CodePipeline, CodeArtifact, CloudFormation, CDK, SSM, Terraform)*
- [11 — Data Analytics](./11-Data-Analytics/) *(Glue, Glue Crawlers/Catalog/Streaming, Athena, EMR, Redshift, ETL Pipelines)*
- [12 — Other Important Services](./12-Other-Important-Services/) *(CloudFront, Amplify, App Runner, Control Tower, Service Catalog, Migration Hub, DMS, DRS)*

### Hands-On Labs, Competition Solutions, Diagrams & Troubleshooting
- [13 — Competition Problems & Solutions](./13-Competition-Problems/) *(Start with [00-Competition-Analysis-and-Strategy.md](./13-Competition-Problems/00-Competition-Analysis-and-Strategy.md))*
- [14 — Critical End-to-End Practical Labs](./14-Practical-Labs/) *(EC2+SSH, S3, EC2+S3, EC2+CloudWatch, S3+CloudFront OAC, 3-Tier, Serverless, ECS Fargate, EKS)*
- [15 — Architecture Diagrams (Mermaid + Draw.io)](./15-Architecture-Diagrams/) *(Official AWS iconography, subnet/AZ boundaries, State-Level deliverables)*
- [16 — Troubleshooting Handbook](./16-Troubleshooting/) *(Symptom -> Diagnosis -> Commands -> Root Cause -> Fix -> Verification)*

---

## Mandatory Security & Competition Rules Summary

1. **Default Region**: Always use `us-east-1` unless a paper explicitly specifies otherwise.
2. **Never Hardcode Access Keys**: Always use IAM Roles + Instance Profiles (`LabRole`, `HengHaTeamRole`, `game-ec2-role`, etc.) on AWS compute; verify with `aws sts get-caller-identity`.
3. **Never Disable Security to "Fix" Errors**: Never turn off S3 Block Public Access for CloudFront origins (use OAC), never disable encryption, and avoid opening `0.0.0.0/0` inbound on SSH/database ports.
4. **SSM Over SSH**: Prefer AWS Systems Manager Session Manager (`aws ssm start-session`) when SSH port 22 inbound is restricted or scored negatively (e.g., WSC2024 Day 2).
5. **Obsidian & GitHub Compatible**: Every link uses standard relative Markdown paths (`./folder/file.md`). You can open this entire repository directly as an **Obsidian Vault** or browse it on **GitHub**.
