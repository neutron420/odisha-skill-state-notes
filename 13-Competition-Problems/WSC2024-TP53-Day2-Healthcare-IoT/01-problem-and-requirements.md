# WSC2024 TP53 Day 2 (Healthcare IoT & Enterprise Analytics): Problem & Requirements

- **Official Source**: [WSC2024_TP53_day2_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day2_actual_en.pdf)
- **Region**: **`us-east-1`** (Strict)
- **Evaluation Start**: `POST` traffic arrives from the start of the match; comprehensive scoring runs after ~2 hours (`37.00` total CIS marks!).

---

## 1. Mandatory Official Requirements & Hard Prohibitions

### Hard Negative Constraints (Disqualification / Heavy Penalties)
1. **Amazon EKS is PROHIBITED**.
2. **Serverless databases are PROHIBITED** — both **Aurora Serverless** AND **Redshift Serverless** are forbidden! Use Provisioned Aurora & Provisioned Redshift.
3. **SSH is replaced by AWS Systems Manager (SSM)** — Marking Scheme `C2` strictly deducts marks if ANY Security Group allows inbound SSH port `22` or inbound `0.0.0.0/0` on protected resources!
4. **Do NOT modify `stub1.zip` binary** located in `s3://tp53-day2-game-assets-2024`.

### Dual-Workload Ingestion & Processing Specs

#### Stream A: Blood Pressure Monitoring Data
- **Inbound POST Path**: `POST /post_data` with keys including `no`, `systolic`, `diastolic`, etc.
- **Pipeline**:
  1. **Amazon Kinesis Data Streams** (`1` provisioned shard, KMS encrypted) ingests real-time BP events.
  2. **Amazon Kinesis Data Analytics (Managed Apache Flink / SQL)** runs anomaly detection (**Random Cut Forest** algorithm recommended) and is **tagged**.
  3. **Amazon DynamoDB table named `cloudraiser-iot`**:
     - `No` (`String`, **Partition Key**)
     - `Systolic` (`String`), `Diastolic` (`String`), `Score` (`String`)
     - **TTL (Time-to-Live) ENABLED**: Automatically expire records older than **48 hours** (`172800` seconds).
     - Encrypted + Deletion Protection ON.
  4. **Amazon Redshift (Provisioned, NOT Serverless)** stores historical anomaly data for deep analytics.
- **Web Service (`stub1.zip`)**:
  - Download `stub1.zip` from `s3://tp53-day2-game-assets-2024` (back up to your own **versioned, encrypted, lifecycle-enabled S3 bucket**).
  - Run unmodified x86 Amazon Linux 2 binary on **Amazon ECS Fargate** (`>= 2` tasks autoscaling, Container Insights ON, `awslogs` ON) reading `cloudraiser-iot` and serving JSON to end users.
  - Expose behind **ALB (Access Logs ON)** + **CloudFront** + **AWS WAF**; submit URL to Cloud Raiser **Inputs**.

#### Stream B: Enterprise Operation Data
- **Inbound POST Path**: `POST /post_data` with JSON like `{"id": "01", "column": "val1", "value": "456"}`.
- **Database**: **Amazon RDS Aurora (Provisioned, NOT Serverless)** with table columns `id, val1, val2, val3, val4, val5, val6, val7, val8, val9, val10` (all `string`/`VARCHAR`), backup retention **> 7 days** (`14` days for bi-weekly sufficiency + `F2` sustainability mark), **Deletion Protection ON**.
- **Query API**: Construct REST API (`API Gateway + Lambda`, tagged + X-Ray Active Tracing + WAF):
  - `GET http(s)://<API_DOMAIN>/get_value?id=<xxx>`
  - Returns exact JSON: `{"id": "xxx", "val1": "xxx", ..., "val10": "xxx"}`.

---

## 2. Full Day 2 Marking Scheme Mapping (`37.00` Marks)
- **A2 Cost Optimization (`4.00`)**: ECS Fargate (`1.00`), Lambda tagged (`0.50`), ECR Lifecycle Policy (`0.50`), Cost Ratio `0.2 <= [CR] <= 1.0` (`2.00`).
- **B2 Operational Excellence (`7.50`)**: S3 Versioning (`0.50`), VPC tagged (`0.50`), ECR Immutable Tags (`0.50`), GuardDuty tagged (`0.50`), ECR Endpoint (`0.50`), DynamoDB Endpoint (`0.50`), S3 Endpoint (`0.50`), CodePipeline (`0.50`), CodeBuild (`0.50`), DynamoDB used (`0.50`), CodeDeploy (`0.50`), **ALB Access Logs (`1.00`)**, **Kinesis Analytics tagged (`1.00`)**.
- **C2 Security (`7.00`)**: **No SG SSH 22 (`1.00`)**, **No SG `0.0.0.0/0` (`1.00`)**, S3 Encryption (`1.00`), GuardDuty enabled (`1.00`), Kinesis Data Streams encrypted (`1.00`), RDS Deletion Protection (`1.00`), CodePipeline Manual Approval (`0.50`), DynamoDB Deletion Protection (`0.50`).
- **D2 Reliability (`7.00`)**: VPC Flow Logs (`1.00`), CloudWatch Alarm (`1.00`), ECS Container Insights (`1.00`), ECS AutoScaling `Tasks >= 2` (`1.00`), ECS Task Definition logging (`0.50`), ECR Policy (`0.50`), `SRR >= 60/70/80/90%` (`2.00`).
- **E2 Performance (`3.50`)**: CloudFront (`0.50`), ALB (`0.50`), API Gateway X-Ray (`0.50`), Kinesis Analytics (`0.50`), Kinesis Data Stream (`0.50`), Kinesis Shard=`1` (`0.50`), DynamoDB TTL (`0.50`).
- **F2 Sustainability (`6.00`)**: **S3 Lifecycle (`2.00`)**, Application on ECS (`1.00`), RDS Backup > 7d (`1.00`), **GuardDuty Finding Export (`2.00`)**.
- **G2 Leaderboard (`2.00`)**: Rank 1–3 (`2.00`).
