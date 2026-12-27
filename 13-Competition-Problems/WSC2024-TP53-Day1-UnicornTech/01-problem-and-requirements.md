# WSC2024 TP53 Day 1 (UnicornTech): Problem, Requirements & Service Mapping

- **Official Source**: [WSC2024_TP53_day1_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day1_actual_en.pdf)
- **Region**: **`us-east-1`** (Strict)
- **Scenario**: UnicornTech receives anomalous alphanumeric equipment information codes every **2 minutes** via HTTP POST and must ingest, preprocess, extract, and store them across 3 stages without single points of failure.

---

## 1. Official Requirements vs Recommended Marking-Scheme Enhancements

### A. Mandatory Official Requirements (From Day 1 PDF)
1. **Preserve Pre-Existing VPCs**: `Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`.
   - **Prohibition**: Do **NOT** create new VPCs and do **NOT** modify existing Internet Gateways.
2. **Stage 1 (Data Ingestion)**:
   - Secure RESTful API (API Gateway) receiving POSTs every 2 minutes.
   - **Mandatory**: **Single Lambda function** bound inside **`Data-Ingestion-VPC`**.
   - Store raw ingested codes in DynamoDB table **`FeedbackTable`** (Partition Key: `id` String, Sort Key: `message` String).
3. **Stage 2 (Data Preprocessing)**:
   - Download game assets from `s3://tp53-day1-game-assets-2024` (`DataProcessingAPP`, `DataExtractionAPP`, `config.ini`). **Do NOT modify or delete source bucket contents!**
   - Modify `config.ini` and run **unmodified** pre-compiled binary `DataProcessingAPP` (x86 / Amazon Linux 2 / Docker) inside **`Data-Processing-VPC`**.
   - Read from DynamoDB `FeedbackTable`, write preprocessed data to **Amazon RDS PostgreSQL** (**Serverless DB prohibited!**).
   - Create PostgreSQL table **`DataProcessingAPP`**:
     ```sql
     CREATE TABLE IF NOT EXISTS DataProcessingAPP (
         id SERIAL PRIMARY KEY,
         message VARCHAR(255)
     );
     ```
   - Bi-weekly backups sufficient (note Marking Scheme F1 requires **> 7 days**, so configure **14 days**!).
4. **Stage 3 (Data Extraction & Storage)**:
   - Run unmodified `DataExtractionAPP` inside **`Data-Extraction-VPC`**.
   - Read from RDS `DataProcessingAPP` table and store final processed codes in **AWS Systems Manager Parameter Store**.
5. **Preconfigured IAM Roles Available**: `game-ec2-profile`, `game-ec2-role`, `game-cloudwatch-event-role`, `game-lambda-role`, `game-ecs-role`, `game-ecs-execution-role`, `game-scheduler-role`, `game-codedeploy-role`, `game-codepipeline-role`.
6. **Zero Cheating**: Do NOT alter binaries or manually insert/edit rows in DynamoDB/RDS/Parameter Store.

### B. Recommended & High-Value Marking-Scheme Features (From `CIS Marking Scheme Import` Day 1)
To capture all **29.00 Day 1 marks**, ALSO configure:
- **Cost & Storage**: Copy assets to your own **S3 bucket** with **Versioning**, **SSE Encryption**, and **Lifecycle Configuration**; keep Cost Ratio `0.2 <= [CR] <= 1.0`.
- **Networking**: **VPC Peering** connecting the 3 VPCs (`Data-Ingestion-VPC`, `Data-Processing-VPC`, `Data-Extraction-VPC`), **VPC Flow Logs**, **ECR VPC Interface Endpoint** (plus S3/DynamoDB Gateway Endpoints).
- **Security**: **AWS WAF** on API Gateway, **DynamoDB Encryption + Deletion Protection + Backup + Tags**, **RDS Deletion Protection + CloudWatch Logs export + >7-day backups**, **ECR Resource Policy + Immutable Tags**.
- **Automation & CI/CD**: **EventBridge Scheduler**, **AWS Batch** (running `DataProcessingAPP`/`DataExtractionAPP` or ECS Fargate), **CodePipeline** with **Manual Approval** stage + **CodeDeploy** for Lambda/app updates.
- **Observability & Sustainability**: **API Gateway Tagged + Active X-Ray Tracing**, **ECS Service**, **SSM Parameter Store Intelligent-Tiering**.

---

## 2. Service Inventory Mapping

| Stage / Function | Official Service | Key Resource / Config |
|---|---|---|
| API Perimeter | API Gateway + AWS WAF | Regional REST API + Tags + Active X-Ray + WAF Web ACL |
| Ingest Compute | AWS Lambda | Single function attached to `Data-Ingestion-VPC` private subnets |
| Ingest DB | Amazon DynamoDB | `FeedbackTable` (`id` S PK, `message` S SK) |
| Inter-VPC Network | VPC Peering + VPC Endpoints + Flow Logs | Links Ingestion <-> Processing <-> Extraction VPCs |
| Processing & Extraction Compute | Amazon ECS / AWS Batch / EC2 (AL2 x86) | Runs unmodified `DataProcessingAPP` & `DataExtractionAPP` + `config.ini` |
| Relational DB | Amazon RDS PostgreSQL (Non-Serverless) | Table `DataProcessingAPP`, 14-day backup, Deletion Protection, Logs |
| Output Store | SSM Parameter Store | Intelligent-Tiering enabled |
| Scheduling & CI/CD | EventBridge Scheduler + CodePipeline + CodeDeploy | Scheduled trigger + Manual Approval CI/CD |
