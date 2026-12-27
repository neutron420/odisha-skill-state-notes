# WSC2024 TP53 Day 2 (Healthcare IoT & Enterprise Analytics): Architecture, Network, IAM & Security

## 1. End-to-End Architecture Diagram

```mermaid
flowchart TB
    Client["Wearables / Enterprise Clients / Evaluator"] -->|"HTTPS POST /post_data & GET /get_value"| WAF["AWS WAF Web ACL"]
    WAF --> CF["Amazon CloudFront"]
    WAF --> APIGW["Amazon API Gateway (Tagged + X-Ray Active)"]

    APIGW -->|"POST /post_data (Blood Pressure)"| IngestLambda["AWS Lambda (Tagged): Route BP to Kinesis & Op to Aurora"]
    APIGW -->|"GET /get_value?id="| QueryLambda["AWS Lambda (Tagged): Query Aurora"]

    IngestLambda -->|"PutRecord (KMS Encrypted)"| KDS["Kinesis Data Streams (1 Shard, Encrypted)"]
    KDS --> KDA["Kinesis Data Analytics (Random Cut Forest, Tagged)"]
    KDA -->|"Real-time Anomalies"| DDB["Amazon DynamoDB: cloudraiser-iot (48h TTL, SSE, DelProt)"]
    KDA -->|"Historical Anomalies (Firehose/S3)"| RS["Amazon Redshift (Provisioned, Non-Serverless)"]

    IngestLambda & QueryLambda -->|"TCP 3306 / 5432 (VPC Private)"| Aurora["Amazon RDS Aurora (Provisioned, Backup > 7d, DelProt)"]

    CF --> ALB["Application Load Balancer (Public Subnets | Access Logs -> S3)"]
    ALB -->|"Target IP (awsvpc)"| ECS["Amazon ECS Fargate (>= 2 Tasks, Container Insights, awslogs)"]
    ECS -->|"Task Role (DynamoDB Endpoint)"| DDB

    subgraph SecNet["Security, Endpoints & Monitoring (us-east-1)"]
        VPCE["VPC Endpoints: S3 Gateway, DynamoDB Gateway, ECR Interface"]
        Flow["VPC Flow Logs"]
        GD["Amazon GuardDuty (Tagged + S3 Finding Export)"]
        CW["CloudWatch Alarms + SNS"]
        CICD["CodePipeline (Approval) -> CodeBuild -> CodeDeploy"]
    end
```

---

## 2. Critical Security & Networking Guardrails (`C2` & `B2` Marks)

1. **Zero SSH (`22`) & Zero Broad `0.0.0.0/0` Inbound Check (`C2` = `2.00` marks!)**:
   - **Never** open port `22` on ANY Security Group (use SSM Session Manager if launching an administrative EC2 jumpbox!).
   - **Beware the `0.0.0.0/0` SG Check**: Do NOT leave `0.0.0.0/0` open on internal EC2, RDS, Redshift, or ECS Security Groups!
     - On `ECS-SG`, allow inbound ONLY from `ALB-SG` on app port.
     - On `Aurora-SG` and `Redshift-SG`, allow inbound ONLY from `Lambda-SG` / `ECS-SG` / `KDA-SG`.
     - If fronting ALB with CloudFront, consider restricting `ALB-SG` inbound HTTP/HTTPS to the AWS Managed Prefix List `com.amazonaws.global.cloudfront.origin-facing` so even `ALB-SG` has zero `0.0.0.0/0` ingress!
2. **Required VPC Endpoints (`B2` = `1.50` marks!)**:
   - **S3 Gateway Endpoint** (`com.amazonaws.us-east-1.s3`) attached to Private Route Tables.
   - **DynamoDB Gateway Endpoint** (`com.amazonaws.us-east-1.dynamodb`) attached to Private Route Tables.
   - **ECR Interface Endpoints** (`com.amazonaws.us-east-1.ecr.api` & `ecr.dkr`, `private-dns-enabled=true`, SG port `443` from VPC CIDR).
3. **VPC Tagging & Flow Logs (`B2` + `D2` = `1.50` marks!)**:
   - Ensure VPC has explicit `Name` / `env` tags AND VPC Flow Logs (`ALL` traffic) active!
4. **Amazon GuardDuty (`B2` + `C2` + `F2` = `3.50` marks total!)**:
   - Enable GuardDuty (`aws guardduty create-detector --enable`).
   - Add tags to the GuardDuty detector (`0.50` marks!).
   - Configure **GuardDuty S3 Finding Export** (`PublishingDestination` pointing to a KMS-encrypted S3 bucket with proper GuardDuty bucket policy — worth **`2.00` full sustainability marks**!).
