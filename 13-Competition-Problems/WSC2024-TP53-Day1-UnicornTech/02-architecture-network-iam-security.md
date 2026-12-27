# WSC2024 TP53 Day 1 (UnicornTech): Architecture, Networking, IAM & Encryption

## 1. End-to-End Architecture & Traffic Flow Diagram

```mermaid
flowchart TB
    Generator["Cloud Raiser Scorer (POST every 2 mins)"] -->|"HTTPS 443"| WAF["AWS WAF Web ACL"]
    WAF --> APIGW["Amazon API Gateway (Tagged + X-Ray Tracing)"]
    APIGW -->|"AWS_PROXY"| Lambda["Single AWS Lambda (Inside Data-Ingestion-VPC)"]

    subgraph VPC1["Data-Ingestion-VPC (Pre-existing | Flow Logs ON)"]
        Lambda -->|"DynamoDB Gateway Endpoint"| DDB["Amazon DynamoDB: FeedbackTable (SSE + DelProt + Backup)"]
    end

    subgraph VPC2["Data-Processing-VPC (Pre-existing | Flow Logs ON)"]
        ProcApp["DataProcessingAPP (ECS/Batch/EC2 x86 AL2)"] -->|"TCP 5432"| RDS["Amazon RDS PostgreSQL (Non-Serverless | 14d Backup | DelProt)"]
    end

    subgraph VPC3["Data-Extraction-VPC (Pre-existing | Flow Logs ON)"]
        ExtApp["DataExtractionAPP (ECS/Batch/EC2 x86 AL2)"] -->|"HTTPS 443"| SSM["SSM Parameter Store (Intelligent-Tiering)"]
    end

    VPC1 <-->|"VPC Peering + Route Tables"| VPC2
    VPC2 <-->|"VPC Peering + Route Tables"| VPC3
    VPC1 <-->|"VPC Peering"| VPC3
    ProcApp -.->|"Reads FeedbackTable"| DDB
    ExtApp -.->|"Reads DataProcessingAPP (TCP 5432)"| RDS

    ECR["Amazon ECR (Immutable Tags + Resource Policy + Endpoint)"] -.->|"Images"| ProcApp & ExtApp
    S3["Private S3 Backup Bucket (Versioning + SSE + Lifecycle)"] -.->|"config.ini & Assets"| ProcApp & ExtApp
    CP["CodePipeline (Manual Approval) -> CodeDeploy"] -.->|"Updates"| Lambda
```

---

## 2. Network Design & Peering Connectivity Rules

1. **Inspect Existing VPC CIDRs First**: Before creating peering connections, confirm `Data-Ingestion-VPC`, `Data-Processing-VPC`, and `Data-Extraction-VPC` CIDRs do not overlap!
2. **Remember Peering Is Non-Transitive**:
   - Create Peering `pcx-ingest-proc` (`Data-Ingestion-VPC` <-> `Data-Processing-VPC`) and `pcx-proc-extract` (`Data-Processing-VPC` <-> `Data-Extraction-VPC`), plus `pcx-ingest-extract` if needed.
   - Update **BOTH** sides' Route Tables for every peering link!
3. **VPC Endpoints**:
   - Attach **DynamoDB Gateway Endpoint** & **S3 Gateway Endpoint** to `Data-Ingestion-VPC` and `Data-Processing-VPC` route tables so Lambda & compute don't fail or burn NAT bandwidth.
   - Create **ECR Interface Endpoints (`ecr.api`, `ecr.dkr`)** inside `Data-Processing-VPC` / `Data-Extraction-VPC` (with SG inbound `443` from VPC CIDRs and `private-dns-enabled=true`) — directly scored in `B1` (`0.50` marks)!
4. **Security Groups (Least Privilege)**:
   - `Lambda-SG`: Outbound `443` (DynamoDB/CloudWatch/X-Ray).
   - `ProcApp-SG`: Outbound `443` (DynamoDB/S3/ECR/SSM) & `5432` to `RDS-SG`.
   - `RDS-SG`: Inbound TCP `5432` ONLY from `ProcApp-SG` and `ExtApp-SG` (or their VPC CIDRs if cross-VPC!).
   - `ExtApp-SG`: Outbound `5432` to `RDS-SG` + `443` to SSM Parameter Store.
5. **VPC Flow Logs**: Enable `ALL` traffic Flow Logs on ALL 3 VPCs -> CloudWatch Logs group (scored in `D1` = `1.00` mark!).

---

## 3. Preconfigured IAM Roles Mapping

| Preconfigured Role / Profile | Assigned To | Key Purpose |
|---|---|---|
| `game-lambda-role` | Single Ingestion Lambda | VPC ENI access + DynamoDB `FeedbackTable` write + X-Ray + CW Logs |
| `game-ec2-profile` / `game-ec2-role` | EC2 / Batch Compute (if EC2 used) | S3 assets read, DynamoDB read, SSM Parameter Store write, CW Logs |
| `game-ecs-execution-role` | ECS / Fargate Task Execution | Pull images from ECR, write container logs to CloudWatch |
| `game-ecs-role` | ECS / Fargate Task Role (App runtime) | DynamoDB read, SSM Parameter Store write (`ssm:PutParameter`) |
| `game-scheduler-role` | EventBridge Scheduler | Invoke Batch / ECS RunTask / Lambda on schedule |
| `game-cloudwatch-event-role` | EventBridge Rules | Trigger target compute tasks |
| `game-codepipeline-role` & `game-codedeploy-role` | CodePipeline & CodeDeploy | Automate Lambda/app deployments with Manual Approval stage |

---

## 4. Mandatory Encryption & Security Controls
- **DynamoDB (`FeedbackTable`)**: Server-side encryption enabled (`SSE` KMS/AWS-owned) + **Deletion Protection ON** + **On-Demand Backup / PITR**.
- **Amazon RDS (PostgreSQL)**: `--storage-encrypted`, `--deletion-protection`, `--no-publicly-accessible`, `--backup-retention-period 14`, `--enable-cloudwatch-logs-exports '["postgresql","upgrade"]'`.
- **Amazon S3 (Personal Redundancy Bucket)**: `BucketOwnerEnforced`, Block Public Access `ALL TRUE`, Default Encryption `SSE-S3`, **Versioning Enabled**, **Lifecycle Policy** (e.g., `STANDARD_IA` at 30 days).
- **Amazon ECR**: `IMMUTABLE` tags + Resource Policy restricting access to account/VPC/ECS roles + KMS/AES256 encryption.
- **API Gateway**: Attached **AWS WAF** Web ACL (Managed Rules + Rate Limiting) + **X-Ray Active Tracing**.
