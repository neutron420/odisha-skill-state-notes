# 04 — WSC2024 Day 1 & Day 2 Reference Topologies

## Day 1 — UnicornTech 3-VPC Anomaly Processing Pipeline

```mermaid
flowchart LR
    Ingest["POST (Every 2 Mins)"] --> WAF1["AWS WAF"] --> API1["API Gateway (X-Ray)"] --> Lam1["Single Lambda (Data-Ingestion-VPC)"]
    Lam1 -->|"DynamoDB Endpoint"| DDB1["DynamoDB: FeedbackTable"]
    DDB1 --> Proc["DataProcessingAPP (Data-Processing-VPC | Batch/ECS)"]
    Proc -->|"TCP 5432"| RDS1["RDS PostgreSQL: DataProcessingAPP (Non-Serverless)"]
    RDS1 --> Ext["DataExtractionAPP (Data-Extraction-VPC | Batch/ECS)"]
    Ext --> SSM1["SSM Parameter Store (Intelligent-Tiering)"]
```

## Day 2 — Healthcare Blood Pressure IoT & Enterprise Analytics (`NO EKS, NO Serverless DB, NO SSH`)

```mermaid
flowchart LR
    Post["POST /post_data"] --> API2["API Gateway + WAF + X-Ray"]
    API2 -->|"BP Data"| KDS["Kinesis Data Streams (1 Shard, KMS)"]
    KDS --> KDA["Kinesis Data Analytics (Random Cut Forest)"]
    KDA --> DDB2["DynamoDB: cloudraiser-iot (48h TTL)"]
    KDA --> RS["Provisioned Redshift"]
    API2 -->|"Enterprise Data"| Aurora["Provisioned Aurora (id, val1..val10)"]
    Get["GET /get_value?id="] --> API2 --> Aurora
    Web["Web Users"] --> CF2["CloudFront + WAF"] --> ALB2["ALB (Access Logs)"] --> ECS2["ECS Fargate (stub1.zip, >=2 tasks)"] --> DDB2
```
