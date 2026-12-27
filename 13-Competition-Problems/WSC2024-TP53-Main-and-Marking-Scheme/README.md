# WorldSkills 2024 — Trade 53 (Cloud Computing): Main Rules & Marking Scheme

- **Source Documents**:
  - [WSC2024_TP53_main_document_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_main_document_actual_en.pdf)
  - [WSC2024_statement_TP_validation_53_Lee.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_statement_TP_validation_53_Lee.pdf)
  - [WSC2024_53_Cloud_Computing_marking_scheme.xlsx](../00-Source-Documents/WSC2024-TP53/WSC2024_53_Cloud_Computing_marking_scheme.xlsx)

---

## 1. Platform & Environment Mechanics (Cloud Raiser)

1. **AWS Console Access**: Launched directly from the Cloud Raiser Personal Event Dashboard (**AWS Console** button). Temporary AWS accounts are wiped/closed after each competition day.
2. **Region Mandate**: **`us-east-1` (`N. Virginia`)** across ALL 3 days (`C1`, `C2`, `C3`). Permissions can fail in other regions!
3. **IAM Role (`HengHaTeamRole`)**: Inspect `HengHaTeamRole` in IAM before deploying anything so you know exact permission boundaries and resource limits.
4. **Score Events & Scoreboard**:
   - Real-time scoring evaluates latency/throughput (e.g., *"You served a unicorn in 0.508333 seconds"* = 30 pts vs 4.02s = 20 pts) and infrastructure checks.
   - Check the **Reason** column on **Score Events** frequently to catch point deductions immediately!
5. **Inputs Box**: Submit public IPs, ALB DNS names, S3 URLs, or API Gateway endpoints in the Cloud Raiser `Inputs` panel and click **Update**!
6. **Day 3 Clues Penalty Rule**: Every troubleshooting challenge gives optional clues (`Clue1`, `Clue2`, `Clue3`). Each clue clicked deducts **0.50 CIS marks** (out of 2.00 per challenge = **24.00 marks total** across Challenges 1–12!).
7. **Day 3 Quest Module**: Combines Well-Architecting + Troubleshooting (`Security Chaos`); all tasks visible simultaneously and completable in any order.

---

## 2. Exact 100.00-Mark CIS Rubric Breakdown

### Day 1 — `29.00` Marks Total
| Sub-Criterion | Automated Check / Requirement | Marks |
|---|---|---:|
| **A1** | S3 Lifecycle Configuration set (`0.50`), API Gateway tagged (`0.50`), AWS Batch used (`1.00`), Cost Ratio `[CR]` `0.2..1.0` (`2.00`) | **4.00** |
| **B1** | EventBridge Scheduler (`0.50`), AWS Batch executed (`1.00`), S3 Versioning (`0.50`), VPC Peering (`1.00`), DynamoDB Deletion Protection (`0.50`), ECR Immutable Tags (`0.50`), DynamoDB Tags (`0.50`), CodePipeline (`0.50`), ECR Endpoint (`0.50`), DynamoDB used (`0.50`), CodeDeploy (`0.50`) | **6.50** |
| **C1** | DynamoDB encrypted (`1.00`), S3 encryption (`1.00`), WAF configured (`2.00`), ECR Resource Policies (`1.00`), RDS Deletion Protection (`1.00`), CodePipeline Manual Approval (`0.50`), DynamoDB Deletion Protection (`0.50`) | **7.00** |
| **D1** | DynamoDB backed up (`1.00`), VPC Flow Logs (`1.00`), RDS config logs (`1.00`), DynamoDB Deletion Protection (`1.00`), Success Response Rate `SRR >= 60/70/80/90%` (`4 x 0.50 = 2.00`) | **6.00** |
| **E1** | DynamoDB Capacity Mode configured (`0.50`), API Gateway Active X-Ray Tracing (`0.50`), ECS Service used (`0.50`) | **1.50** |
| **F1** | SSM Parameter Store **Intelligent-Tiering** (`1.00`), RDS backup retention **> 7 days** (`1.00`) | **2.00** |
| **G1** | Cloud Raiser Leaderboard Rank (`1-3` = 2.00, `4-6` = 1.00, `7-10` = 0.50) | **2.00** |

### Day 2 — `37.00` Marks Total
| Sub-Criterion | Automated Check / Requirement | Marks |
|---|---|---:|
| **A2** | ECS uses Fargate (`1.00`), Lambda tagged (`0.50`), ECR Lifecycle Policy (`0.50`), Cost Ratio `[CR]` `0.2..1.0` (`2.00`) | **4.00** |
| **B2** | S3 Versioning (`0.50`), VPC tagged (`0.50`), ECR Immutable Tags (`0.50`), GuardDuty tagged (`0.50`), ECR Endpoint (`0.50`), DynamoDB Endpoint (`0.50`), S3 Endpoint (`0.50`), CodePipeline (`0.50`), CodeBuild (`0.50`), DynamoDB used (`0.50`), CodeDeploy (`0.50`), **ALB Access Logs (`1.00`)**, **Kinesis Analytics tagged (`1.00`)** | **7.50** |
| **C2** | **No SG inbound SSH `22` (`1.00`)**, **No SG inbound `0.0.0.0/0` (`1.00`)**, S3 Encryption (`1.00`), GuardDuty enabled (`1.00`), Kinesis Data Streams encrypted (`1.00`), RDS Deletion Protection (`1.00`), CodePipeline Approval (`0.50`), DynamoDB Deletion Protection (`0.50`) | **7.00** |
| **D2** | VPC Flow Logs (`1.00`), CloudWatch Alarm (`1.00`), ECS Container Insights (`1.00`), ECS AutoScaling `Tasks >= 2` (`1.00`), ECS Task Definition logging (`0.50`), ECR Policy (`0.50`), `SRR >= 60/70/80/90%` (`2.00`) | **7.00** |
| **E2** | CloudFront in use (`0.50`), ALB in use (`0.50`), API Gateway X-Ray (`0.50`), Kinesis Analytics (`0.50`), Kinesis Data Stream (`0.50`), Kinesis provisioned shard = `1` (`0.50`), **DynamoDB TTL enabled (`0.50`)** | **3.50** |
| **F2** | **S3 Lifecycle (`2.00`)**, Application on ECS (`1.00`), RDS Backup retention `> 7` days (`1.00`), **GuardDuty Finding Export (`2.00`)** | **6.00** |
| **G2** | Cloud Raiser Leaderboard Rank (`1-3` = 2.00) | **2.00** |

### Day 3 — `34.00` Marks Total
| Sub-Criterion | Automated Check / Requirement | Marks |
|---|---|---:|
| **B3** | Troubleshooting Challenges 1–4 (`0 clues = 2.00 each`) | **8.00** |
| **C3** | Troubleshooting Challenges 5–7 (`2.00 each`) + **Cloud Questing Task 3 (`2.00`)** | **8.00** |
| **D3** | Troubleshooting Challenges 8–10 (`2.00 each`) | **6.00** |
| **E3** | Troubleshooting Challenges 11–12 (`2.00 each`) + **Cloud Questing Task 2 (`2.00`)** | **6.00** |
| **F3** | **Cloud Questing Task 1 (`2.00`)** | **2.00** |
| **G3 & G4** | Leaderboard Rank (Troubleshooting `2.00` + Cloud Questing `2.00`) | **4.00** |
