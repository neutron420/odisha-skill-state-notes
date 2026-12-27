# 02 — Serverless & Event-Driven Architecture Diagrams

## Pattern A: API Gateway -> VPC Lambda -> DynamoDB

```mermaid
flowchart LR
    Client["Client"] -->|"HTTPS 443"| WAF["AWS WAF Web ACL"]
    WAF --> APIGW["Amazon API Gateway (REST Proxy + Usage Plans + X-Ray)"]
    APIGW -->|"Invoke (Resource Policy)"| Lambda["AWS Lambda (Inside Private Subnets | Execution Role)"]
    subgraph VPC["Amazon VPC (us-east-1)"]
        PrivSub["Private Subnets (1a & 1b)"] --> Lambda
        Lambda -->|"HTTPS 443 (Prefix List Route)"| DDBEP["DynamoDB VPC Gateway Endpoint"]
    end
    DDBEP --> DDB["Amazon DynamoDB (KMS + Deletion Protection + PITR)"]
    Lambda -.->|"Traces & Logs"| CW["Amazon CloudWatch + AWS X-Ray"]
```

## Pattern B: S3 -> SQS + DLQ -> Concurrency-Capped Lambda (`State M1 S1-04` / `S1-16`)

```mermaid
flowchart LR
    S3["Amazon S3 (ObjectCreated Event)"] -->|"SendMessage"| SQS["Amazon SQS Standard Queue (VisibilityTimeout >= 6x Lambda)"]
    SQS -->|"Event Source Mapping (BatchSize)"| Lambda["AWS Lambda (Reserved Concurrency = 5 + Idempotency Keys)"]
    Lambda -->|"Success -> DeleteMessage"| Done["Processed Sink (DynamoDB / S3)"]
    SQS -->|"After maxReceiveCount Retries"| DLQ["Dead-Letter Queue (DLQ)"]
    DLQ -->|"ApproximateNumberOfMessagesVisible > 0"| Alarm["CloudWatch Alarm -> Amazon SNS"]
```
