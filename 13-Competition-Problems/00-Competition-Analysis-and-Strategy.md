# Phase 1 Competition Analysis & Strategic Breakdown

> Complete extraction and architectural analysis of all official **IndiaSkills 2025 (District & State Level)** and **WorldSkills 2024 Trade 53 (Cloud Computing)** source documents stored in [00-Source-Documents](./00-Source-Documents/).

---

## 1. Competition Ecosystem Overview

| Competition Level | Source Files | Format | Core Focus |
|---|---|---|---|
| **IndiaSkills 2025 — District Level Module 1** | [District-Level-Module-1.pdf](./00-Source-Documents/IndiaSkills-2025/District-Level-Module-1.pdf) | 30 Scenario MCQs (`A01`–`A30`) | Well-Architected fundamentals, Shared Responsibility, Regions/AZs, Elasticity, Storage types, Observability, Least Privilege, KMS, Federation, CIDR, Containers vs VMs |
| **IndiaSkills 2025 — District Level Module 2** | [District-Level-Module-2.pdf](./00-Source-Documents/IndiaSkills-2025/District-Level-Module-2.pdf) | 30 Case-Study MCQs (`B01`–`B30`) | Production troubleshooting & architecture fixes across RDS, S3+CloudFront, DynamoDB, SQS+Lambda, NAT Gateway, ALB+SNS, ECS, VPC Peering, KMS, VPC Endpoints, CloudTrail, Aurora Serverless v2, WAF, Canaries, EBS `gp3` |
| **IndiaSkills 2025 — State Level Module 1** | [State-Level-Module-1.pdf](./00-Source-Documents/IndiaSkills-2025/State-Level-Module-1.pdf) | 25 Diagram/Scenario Questions (`S1-01`–`S1-25`) + Diagram Deliverables | Official AWS Architecture Icons (Draw.io/Lucidchart/AWS Diagram Tool), Conceptual/Logical/Physical/Deployment diagrams, SVG/PNG + layer-wise notes + assumptions |
| **IndiaSkills 2025 — State Level Module 2** | [State-Level-Module-2.pdf](./00-Source-Documents/IndiaSkills-2025/State-Level-Module-2.pdf) | Hands-On Practical Build | S3 path-style URL reconstruction, archive download/personalization (`COMPETITOR_ID_HERE`), static website hosting (`state-static-<competitor-id>`), BPA + bucket policy, SSE-S3, versioning, 30-day IA lifecycle on `assets/`, mandatory tags, `us-east-1`, no IAM edits beyond `LabRole` |
| **WorldSkills 2024 — TP53 Main & Marking Scheme** | [WSC2024_TP53_main_document_actual_en.pdf](./00-Source-Documents/WSC2024-TP53/WSC2024_TP53_main_document_actual_en.pdf), [WSC2024_53_Cloud_Computing_marking_scheme.xlsx](./00-Source-Documents/WSC2024-TP53/WSC2024_53_Cloud_Computing_marking_scheme.xlsx) | 3-Day Competition Guide + 100-Mark CIS Rubric | Cloud Raiser / ScoreEvents platform, `HengHaTeamRole`, `us-east-1`, Cost Ratio scoring, Success Response Rate (SRR), Clue deductions, Leaderboard ranking points |
| **WorldSkills 2024 — Day 1 (UnicornTech)** | [WSC2024_TP53_day1_actual_en.pdf](./00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day1_actual_en.pdf) | Live AWS Architecture Build | 3-stage anomaly batch pipeline across 3 pre-existing VPCs (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`): API Gateway + VPC Lambda + DynamoDB (`FeedbackTable`) + RDS PostgreSQL (`DataProcessingAPP`, no serverless) + Binaries (`DataProcessingAPP`, `DataExtractionAPP`) + SSM Parameter Store + CodePipeline/CodeDeploy |
| **WorldSkills 2024 — Day 2 (Healthcare & Enterprise Analytics)** | [WSC2024_TP53_day2_actual_en.pdf](./00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day2_actual_en.pdf) | Live AWS Architecture Build | Dual-path `POST /post_data` + `GET /get_value?id=`: Kinesis Data Streams + Kinesis Data Analytics (Random Cut Forest) + DynamoDB (`cloudraiser-iot`, 48h TTL) + Redshift (no serverless) + RDS Aurora (no serverless) + ECS Fargate (`stub1.zip`) + ALB logs + CloudFront + WAF + GuardDuty + SSM (no SSH, no EKS) + CodePipeline/CodeDeploy |
| **WorldSkills 2024 — Day 3 (Troubleshooting & Quest)** | [WSC2024_TP53_day3_actual_en.pdf](./00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day3_actual_en.pdf) | 12 Troubleshooting Challenges + 1 Security Chaos Quest | CodePipeline serverless, Self-Service API Gateway+Lambda+DynamoDB, CodeDeploy Grand Battle, Peering->Transit Gateway upgrade, Disrupted 5-VPC Network+RDS+TGW, DevOps Mobile CI+IAM, EKS `NotReady`+2048 Game, Cross-VPC ECS+EFS, Centralized Egress VPC+Network Firewall+TGW, Football Tournament Lambda, EKS Karpenter Scaling, Kinesis+Glue Streaming+KMS+S3 ETL, Security Chaos EC2 POC |

---

## 2. WorldSkills 2024 Marking Scheme Deep Analysis (100.00 Marks Total)

Extracted directly from `WSC2024_53_Cloud_Computing_marking_scheme.xlsx` (100% Measurement-based `M` checks — zero subjective judgement points!).

### Weight Distribution by Criterion

| Criterion | Name | Day 1 | Day 2 | Day 3 | Total Marks |
|---|---|---:|---:|---:|---:|
| **A** | Cost Optimization | 4.00 | 4.00 | 0.00 | **8.00** |
| **B** | Operational Excellence | 6.50 | 7.50 | 8.00 | **22.00** |
| **C** | Security | 7.00 | 7.00 | 8.00 | **22.00** |
| **D** | Reliability | 6.00 | 7.00 | 6.00 | **19.00** |
| **E** | Performance Efficiency | 1.50 | 3.50 | 6.00 | **11.00** |
| **F** | Sustainability | 2.00 | 6.00 | 2.00 | **10.00** |
| **G** | Work Organization & Management | 2.00 | 2.00 | 4.00 | **8.00** |
| **Total** | | **29.00** | **37.00** | **34.00** | **100.00** |

### Exact Mathematical Scoring Formulas (Sheet 2 `Calculations`)

1. **Cost Ratio (`[CR]`) — 2.00 marks on Day 1 + 2.00 marks on Day 2**:
   - `0.2 <= [CR] <= 1.0`: **Full 2.00 marks**
   - `1.0 < [CR] <= 2.0`: **Half 1.00 mark** (`-1.00`)
   - `2.0 < [CR] <= 3.0`: **Quarter 0.50 marks** (`-1.50`)
   - `[CR] > 3.0`: **0.00 marks** (`-2.00`)
   - *Takeaway*: Never overprovision EC2/RDS/Redshift/ECS or leave unused NAT Gateways/ALBs/idle resources running!

2. **Success Response Rate (`SRR`) — 2.00 marks on Day 1 + 2.00 marks on Day 2** (cumulative 0.50 thresholds):
   - `SRR >= 60%` (+0.50), `>= 70%` (+0.50), `>= 80%` (+0.50), `>= 90%` (+0.50) = **2.00 marks total per day**.

3. **Day 3 Troubleshooting Clues (`Challenges 1–12`, 2.00 marks each = 24.00 marks!)**:
   - `0 clues used`: **2.00 marks**
   - `1 clue used`: **1.50 marks** (`-0.50`)
   - `2 clues used`: **1.00 mark** (`-1.00`)
   - `3 clues used`: **0.50 marks** (`-1.50`)
   - `>3 clues or no attempt`: **0.00 marks**
   - *Takeaway*: Mastering troubleshooting CLI checks in advance saves up to **24 marks** on Day 3!

4. **Cloud Raiser Leaderboard Ranking (`G1–G4`, 2.00 marks each = 8.00 marks)**:
   - Rank `1–3`: **2.00 marks**
   - Rank `4–6`: **1.00 mark**
   - Rank `7–10`: **0.50 marks**
   - Rank `11+`: **0.00 marks**

### High-Value Automated Config Checks ("Easy Marks" You Must Never Miss!)

From rows 31–157 of `CIS Marking Scheme Import`, these exact AWS resource properties are checked automatically:
- **S3**: Bucket Versioning enabled, Default Encryption enabled, Lifecycle Configuration enabled, VPC Gateway Endpoint configured.
- **DynamoDB**: Table created, Encryption enabled, Deletion Protection enabled, Tags attached, Backup enabled, Capacity Mode set (On-demand/Provisioned), TTL enabled (`48h` on Day 2 `cloudraiser-iot`).
- **RDS / Aurora**: Deletion Protection enabled, Backup retention period **> 7 days** (note: Day 1/2 PDFs mention "bi-weekly backups are sufficient" — set retention `>= 14` days!), RDS Config/Audit logs enabled, **NO serverless RDS/Aurora/Redshift**.
- **ECR**: Image tag immutability enabled (`IMMUTABLE`), Lifecycle policy enabled, ECR Resource Policy configured, ECR VPC Interface Endpoint configured.
- **ECS**: Running on Fargate (Day 2), Container Insights enabled, Task Definition logging (`awslogs`) enabled, AutoScaling Policy with `Tasks >= 2` (min capacity >= 2).
- **Networking & Security**: VPC tagged, VPC Flow Logs enabled, VPC Peering (Day 1) / VPC Endpoints (S3, DynamoDB, ECR), Security Groups have **NO inbound SSH (port 22)** and **NO `0.0.0.0/0` inbound** on restricted backend SGs (Day 2 check), ALB Access Logs enabled, AWS WAF configured, Amazon GuardDuty enabled + tagged + Finding Export enabled.
- **API Gateway & Kinesis**: API Gateway tagged, API Gateway Active X-Ray Tracing enabled, Kinesis Data Stream provisioned shard = 1, Kinesis Data Streams encryption enabled, Kinesis Data Analytics used & tagged.
- **CI/CD & Automation**: EventBridge Scheduler configured (Day 1), AWS Batch used & executed successfully (Day 1), CodeBuild + CodeDeploy + CodePipeline created & executed **with a Manual Approval stage**, SSM Parameter Store Intelligent-Tiering enabled (Day 1 sustainability mark!), Lambda tagged.

---

## 3. Critical Rules & Pitfalls Across All Papers

1. **Always deploy in `us-east-1`** unless explicitly instructed otherwise (`State Level Module 2`, `WSC2024 Day 1/2/3`, `District Module 2 B01/B23`).
2. **Never modify pre-compiled binaries** (`DataProcessingAPP`, `DataExtractionAPP`, `stub1.zip`) — causes disqualification.
3. **Never manually insert/edit competition answer records** in DynamoDB/RDS/Parameter Store — triggers major point deductions.
4. **Never violate VPC rules**: On WSC2024 Day 1, keep exact VPC names (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`), do NOT create extra VPCs, and do NOT modify existing Internet Gateways.
5. **Observe negative constraints**:
   - State Module 2: *No IAM changes beyond provided `LabRole`*.
   - WSC2024 Day 1: *Single Lambda bound to `Data-Ingestion-VPC`*; *No serverless RDS*.
   - WSC2024 Day 2: *No serverless Aurora*; *No serverless Redshift*; *No EKS*; *Use SSM Session Manager instead of SSH*.
6. **S3 Static Hosting vs CloudFront OAC Distinction**:
   - In **State Module 2**, the prompt explicitly tests **S3 Static Website Hosting** (`http://<bucket>.s3-website-us-east-1.amazonaws.com`), which requires disabling Block Public Access for bucket policies while keeping ACL restrictions and using a narrow `s3:GetObject` bucket policy + explicit `Content-Type` headers.
   - In **State Module 1 (`S1-02`, `S1-10`) & District Module 2 (`B02`, `B10`)**, the architecture is **S3 + CloudFront**, which MUST keep **Block Public Access ON** and grant access exclusively via **Origin Access Control (OAC)** on the S3 REST endpoint!
