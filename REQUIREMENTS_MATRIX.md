# Competition Requirements Matrix

Consolidated specification of mandatory rules, exact resource identifiers, schemas, prohibited services, and evaluation gates extracted directly from the official competition PDFs and marking scheme.

---

## 1. IndiaSkills 2025 — State Level Module 1 (Architecture & Diagrams)

Source: [State-Level-Module-1.pdf](./13-Competition-Problems/00-Source-Documents/IndiaSkills-2025/State-Level-Module-1.pdf)

| Requirement Category | Official Specification | Mandatory / Recommended |
|---|---|---|
| **Icon Library** | Official AWS Architecture Icons Library | **Mandatory** |
| **Diagramming Tools** | AWS Architecture Diagram Tool, Lucidchart, Draw.io (`diagrams.net`), or AWS Console Architecture Designer with AWS stencils | **Mandatory** |
| **Framework** | AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) | **Mandatory** |
| **Layer Separation** | Logical separation of **Network**, **Compute**, **Data**, and **Application** layers | **Mandatory** |
| **Service Naming** | Official AWS names (e.g., `Amazon S3`, NOT `S3 bucket`) | **Mandatory** |
| **Labeling** | Service name, Region, Environment, and Function | **Mandatory** |
| **Network Boundaries** | Include VPC boundaries, Public/Private Subnets, Security Groups, and Availability Zones | **Mandatory** |
| **Diagram Types** | Conceptual (Minimal), Logical (Medium), Physical (High — Region/AZs/Subnets), Deployment (High — CI/CD & runtime) | **Mandatory** |
| **Deliverables** | Architecture diagram (`SVG` or `PNG`) + Layer-wise explanation (1–2 lines/layer) + Assumptions document | **Mandatory** |

---

## 2. IndiaSkills 2025 — State Level Module 2 (S3 Static Website)

Source: [State-Level-Module-2.pdf](./13-Competition-Problems/00-Source-Documents/IndiaSkills-2025/State-Level-Module-2.pdf)

| Item | Exact Official Requirement | Notes / Pitfalls |
|---|---|---|
| **Region** | `us-east-1` | Strictly enforced |
| **IAM Restriction** | **No IAM changes beyond provided `LabRole`** | Console/CLI only using existing permissions |
| **Source Package Pieces** | Region: `us-east-1`, Bucket: `public-assets-<org>`, Folder: `mywebsite`, Base: `package`, Type: `.zip` | Reconstruct **path-style URL**: `https://s3.us-east-1.amazonaws.com/public-assets-<org>/mywebsite/package.zip` (or `https://s3.amazonaws.com/...` depending on `<org>` context) |
| **HTML Personalization** | Replace `COMPETITOR_ID_HERE` with actual competitor ID | Verify rendered page HTML source |
| **Target Bucket Name** | `state-static-<competitor-id>` | Exact match required |
| **Static Website Hosting** | Index: `index.html`, Error: `error.html` | Submit public S3 static website endpoint URL |
| **Public Access & Policy** | Configure Block Public Access + Bucket Policy safely for static website hosting | Unblock only policy-based public read (`s3:GetObject`); keep ACLs disabled/blocked |
| **Default Encryption** | `SSE-S3` (AES-256) | Must be enabled on bucket |
| **Versioning** | Enabled | Checked by jury |
| **Lifecycle Rule** | Transition prefix `assets/` to Infrequent Access (`STANDARD_IA`) after `30` days | Checked by jury |
| **Mandatory Tags** | `env=state-level`, `owner=<competitor-id>` | Exact keys and values |
| **Content-Type** | Ensure `.html`, `.css`, images have proper MIME types | Verify via `aws s3 cp` or metadata check |

---

## 3. WorldSkills 2024 TP53 — Global & Cross-Day Rules

Source: [WSC2024_TP53_main_document_actual_en.pdf](./13-Competition-Problems/00-Source-Documents/WSC2024-TP53/WSC2024_TP53_main_document_actual_en.pdf) & [WSC2024_53_Cloud_Computing_marking_scheme.xlsx](./13-Competition-Problems/00-Source-Documents/WSC2024-TP53/WSC2024_53_Cloud_Computing_marking_scheme.xlsx)

| Parameter | Official Specification |
|---|---|
| **Region** | `us-east-1` (all days) |
| **Account Role** | `HengHaTeamRole` (inspect IAM permissions first) |
| **Scoring Dashboard** | Cloud Raiser (`ScoreEvents`, `Scoreboard`, `Inputs`) |
| **Cost Penalty Rule** | Cost Ratio `[CR]` target: `0.2 <= [CR] <= 1.0` for full 2.00 marks/day |
| **Binary Integrity** | Pre-compiled binaries (`DataProcessingAPP`, `DataExtractionAPP`, `stub1.zip`) MUST remain unmodified |
| **Manual Data Tampering** | Manually editing DB rows or Parameter Store values causes heavy point deductions |

---

## 4. WorldSkills 2024 TP53 — Day 1 (UnicornTech Batch Anomaly Pipeline)

Source: [WSC2024_TP53_day1_actual_en.pdf](./13-Competition-Problems/00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day1_actual_en.pdf)

| Component | Exact Official Specification |
|---|---|
| **Pre-existing VPCs (Do NOT create new VPCs or modify IGWs)** | `Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC` (exact names preserved) |
| **Preconfigured IAM Roles** | `game-ec2-profile`, `game-ec2-role`, `game-cloudwatch-event-role`, `game-lambda-role`, `game-ecs-role`, `game-ecs-execution-role`, `game-scheduler-role`, `game-codedeploy-role`, `game-codepipeline-role` |
| **Stage 1: Ingestion** | Secure RESTful API (API Gateway + WAF + X-Ray) -> **Single Lambda function bound to `Data-Ingestion-VPC`** -> DynamoDB (`FeedbackTable`) |
| **DynamoDB Table** | Name: `FeedbackTable` \| Partition Key: `id` (`String`) \| Sort Key: `message` (`String`) \| Encrypted + Deletion Protection + Backup + Tags |
| **Stage 2: Preprocessing** | `DataProcessingAPP` (x86 / Amazon Linux 2 / Docker) in `Data-Processing-VPC` -> **PostgreSQL RDS (non-serverless)** |
| **PostgreSQL Table SQL** | `CREATE TABLE IF NOT EXISTS DataProcessingAPP (id SERIAL PRIMARY KEY, message VARCHAR(255));` |
| **RDS Backups & Retention** | Bi-weekly sufficient; **Marking Scheme F1 requires retention > 7 days** (use `14` days) + Deletion Protection + RDS logs |
| **Stage 3: Extraction** | `DataExtractionAPP` in `Data-Extraction-VPC` -> **SSM Parameter Store** (enable **Intelligent-Tiering** for F1 sustainability mark!) |
| **Source Assets S3** | `s3://tp53-day1-game-assets-2024` (`DataProcessingAPP`, `DataExtractionAPP`, `config.ini` — do NOT modify/delete source bucket; copy to own versioned/encrypted/lifecycle S3 bucket) |
| **Networking & Ops** | VPC Peering, VPC Flow Logs, ECR (immutable tags + resource policy + VPC endpoint), EventBridge Scheduler, AWS Batch, CodePipeline (with Manual Approval) + CodeDeploy |
| **Traffic Cadence** | Automated abnormal code POSTs sent every `2 minutes` |

---

## 5. WorldSkills 2024 TP53 — Day 2 (Blood Pressure IoT & Enterprise Analytics)

Source: [WSC2024_TP53_day2_actual_en.pdf](./13-Competition-Problems/00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day2_actual_en.pdf)

| Component | Exact Official Specification |
|---|---|
| **Prohibited Services** | **EKS prohibited** \| **Serverless Aurora prohibited** \| **Serverless Redshift prohibited** \| **SSH replaced by SSM Session Manager** |
| **Ingest Endpoints** | `POST /post_data` (both Blood Pressure JSON `{no, systolic, diastolic, ...}` and Enterprise Operation JSON `{id, column, value, ...}`) |
| **Blood Pressure Stream** | Amazon Kinesis Data Streams (`1` provisioned shard, encrypted) -> Kinesis Data Analytics (Random Cut Forest, tagged) -> DynamoDB (`cloudraiser-iot`) + Amazon Redshift (provisioned) |
| **DynamoDB Table** | Name: `cloudraiser-iot` \| Partition Key: `No` (`String`) \| Attributes: `Systolic` (`String`), `Diastolic` (`String`), `Score` (`String`) \| **TTL enabled (`> 48 hours` expired)** \| Encrypted + Deletion Protection |
| **Web Service (Blood Pressure)** | Source binary `stub1.zip` in `s3://tp53-day2-game-assets-2024` (copy to versioned/encrypted/lifecycle S3 bucket) -> **Amazon ECS on Fargate** (recommended for A2/F2 marks) behind ALB (Access Logs enabled) + CloudFront + WAF |
| **ECS Compliance Checks** | Fargate launch type, Container Insights ON, Task Definition logging ON, AutoScaling `Tasks >= 2`, ECR immutable tags + lifecycle + policy + VPC Endpoint |
| **Enterprise DB & API** | Amazon RDS Aurora (provisioned, backup retention `> 7` days, deletion protection ON); columns `id, val1..val10` (`string`); `GET /get_value?id=<id>` returns JSON `{id, val1..val10}` |
| **Security & Endpoints** | **NO SG inbound SSH (22)**, **NO SG inbound `0.0.0.0/0`** on protected resources; GuardDuty enabled + tagged + Finding Export ON; S3, DynamoDB, ECR VPC Endpoints; VPC Flow Logs; VPC Tags |
| **CI/CD** | CodeBuild + CodeDeploy + CodePipeline with Manual Approval stage |

---

## 6. WorldSkills 2024 TP53 — Day 3 (12 Troubleshooting Challenges + Security Chaos Quest)

Source: [WSC2024_TP53_day3_actual_en.pdf](./13-Competition-Problems/00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day3_actual_en.pdf)

| # | Challenge / Module Name | Service Inventory | Core Engineering Task |
|---|---|---|---|
| **1** | Deploying serverless applications with AWS CodePipeline | CodePipeline | Debug/fix CI/CD pipeline deploying a serverless app |
| **2** | Build a self-service RESTful API to save your time | API Gateway, Lambda, DynamoDB | Create/fix serverless CRUD API over employee DynamoDB table |
| **3** | CodeDeploy Grand Battle | CodeDeploy, CodePipeline, EC2 Web Server | Rebuild deleted CodeDeploy & CodePipeline cleanly to publish to web server |
| **4** | Upgrade Peering Connections | VPC, Transit Gateway | Migrate intra-region VPC Peering to secure Transit Gateway (`Aegis Corp` / `Ninja Operations`) |
| **5** | Rebuild Your Application in a Disrupted Network | RDS, Transit Gateway (5 preserved VPCs) | Restore multi-VPC connectivity via TGW and reconnect disrupted RDS/app tier |
| **6** | DevOps Mobile Development | IAM, CodePipeline | Fix automated CI build/test/artifact upload pipeline & IAM permissions |
| **7** | EKS Troubleshooting | EKS, EC2 | Diagnose `NotReady` EKS worker node + restore inaccessible `2048` game service |
| **8** | ECS Troubleshooting | ECS, EC2, ELB (2 VPCs + EFS) | Connect ECS workloads across 2 isolated VPCs to shared Amazon EFS filesystem |
| **9** | Centralize Your Network Egress | VPC, AWS Network Firewall, Transit Gateway | Build centralized egress inspection VPC using TGW + AWS Network Firewall |
| **10** | Complete API Functions Using Lambda | Lambda | Implement Happy Cup 4-team football tournament ranking/points calculation logic |
| **11** | EKS Scaling | EKS (Karpenter) | Deploy & tune Karpenter node autoscaling for bursty e-commerce workloads |
| **12** | Data Analytics | Kinesis, KMS, Glue, S3 | Repair broken real-time ETL pipeline (`boto3` -> Kinesis -> Glue Streaming + S3 mapping -> S3 output) |
| **Quest** | Module 2: Security Chaos | EC2, Security, CloudWatch Logs & Alarms | Secure EC2 POC web application, harden security posture, enable full logging + availability alarms |
