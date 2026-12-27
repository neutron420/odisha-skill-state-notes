# IndiaSkills 2025 — District Level Module 2: Complete Answers & Solutions (`B01`–`B30`)

> Verified word-for-word against [District-Level-Module-2.pdf](../00-Source-Documents/IndiaSkills-2025/District-Level-Module-2.pdf). Notice the **1-to-1 architectural overlap** with State Level Module 1 (`S1-01`–`S1-25`)!

---

## Quick Answer Key

| QID | Answer | QID | Answer | QID | Answer |
|---|---|---|---|---|---|
| **B01** | **C** | **B11** | **B** | **B21** | **A** |
| **B02** | **A** | **B12** | **D** | **B22** | **D** |
| **B03** | **D** | **B13** | **C** | **B23** | **B** |
| **B04** | **B** | **B14** | **D** | **B24** | **B** |
| **B05** | **D** | **B15** | **D** | **B25** | **A** |
| **B06** | **C** | **B16** | **C** | **B26** | **A** |
| **B07** | **B** | **B17** | **C** | **B27** | **A** |
| **B08** | **C** | **B18** | **D** | **B28** | **D** |
| **B09** | **A** | **B19** | **D** | **B29** | **A** |
| **B10** | **D** | **B20** | **C** | **B30** | **C** |

---

## Detailed Solutions & CLI Implementation Commands

- **B01 -> `C`** (*RDS Read Replicas + Multi-AZ*): Create an async RDS Read Replica (`aws rds create-db-instance-read-replica`) for read scaling while keeping Multi-AZ synchronous standby on the primary for write durability/HA.
- **B02 -> `A`** (*S3 Block Public Access + CloudFront*): Keep S3 **Block Public Access ON** (`BlockPublicPolicy=true`) and serve privately via CloudFront Origin Access Control (OAC) bucket policy (`cloudfront.amazonaws.com`), or use website hosting only where CloudFront is not used. Never disable BPA globally (`B`).
- **B03 -> `D`** (*DynamoDB Hot Partitions*): Increase partition key cardinality (e.g., composite key + random suffix/sharding), use `BatchWriteItem`, and leverage On-Demand (`PAY_PER_REQUEST`) + Adaptive Capacity.
- **B04 -> `B`** (*SQS Back-Pressure + Lambda Concurrency 5 + DLQ*): Insert SQS between S3/producers and Lambda; set Lambda `--reserved-concurrent-executions 5`, set SQS Visibility Timeout `>= 6 * Lambda Timeout`, and attach a DLQ (`maxReceiveCount`) with redrive.
- **B05 -> `D`** (*Private Subnet Patching via NAT*): Keep private instances strictly without public IPs; route `0.0.0.0/0 -> nat-<id>` in private route tables and restrict SGs to required egress (HTTPS `443`/repo ports). Even better in AWS: use **SSM Patch Manager** + VPC Endpoints.
- **B06 -> `C`** (*Actionable ALB 5XX Alarms*): Alarm on `HTTPCode_ELB_5XX_Count` (or 5XX rate) -> SNS topic -> email/AWS Chatbot (Slack/Teams), embedding dashboard & runbook URLs directly in `AlarmDescription`.
- **B07 -> `B`** (*S3 Lifecycle Trade-Offs*): Transitioning old logs to Glacier Flexible/Deep Archive drastically cuts monthly GB cost, at the trade-off of minutes-to-hours restore latency (`aws s3api restore-object`).
- **B08 -> `C`** (*Diurnal Latency Autoscaling*): Configure Application Auto Scaling Target Tracking on p95 request latency (or ALB `TargetResponseTime`) with min/max bounds and ECS Capacity Provider balancing cluster instances.
- **B09 -> `A`** (*Isolating Analytics from OLTP*): Point BI/analytics queries at the RDS Read Replica, preserve Multi-AZ + automated backups (`>7` days), and set a CloudWatch alarm on `ReplicaLag`.
- **B10 -> `D`** (*CloudFront + OAC + Compression + Regional Edge Cache*): Enable CloudFront `Compress=true`, OAC to private S3, Regional Edge Caches, and long TTLs via `CachingOptimized` policy.
- **B11 -> `B`** (*Resolving Overlapping Peering CIDRs*): VPC Peering cannot route overlapping CIDRs. Recreate/re-CIDR one VPC to a non-overlapping block, update Route Tables and Security Groups.
- **B12 -> `D`** (*Externalizing Session State*): Store HTTP sessions in ElastiCache Redis or DynamoDB instead of local disk/ALB sticky cookies so autoscaling and rolling replacement cause zero logouts.
- **B13 -> `C`** (*Reliable Nightly Scheduled Jobs*): Trigger via EventBridge Scheduler, emit custom CloudWatch metrics/alarms on duration/errors, and break work into idempotent, bounded chunks.
- **B14 -> `D`** (*KMS CMK Least Privilege*): Restrict `kms:Decrypt` in the Key Policy + IAM policies strictly to the needed workload roles, enable automatic annual key rotation (`aws kms enable-key-rotation`), and audit via CloudTrail.
- **B15 -> `D`** (*Preventing S3 Data Exfiltration*): Deploy an S3 VPC Gateway Endpoint (`com.amazonaws.us-east-1.s3`) and attach a Bucket Policy explicitly denying any `s3:*` request where `"aws:SourceVpce" != "<VPCE_ID>"` (or `"aws:SourceVpc" != "<VPC_ID>"`).
- **B16 -> `C`** (*SQS Idempotency + DLQ*): Consumers store/check a deduplication/idempotency key (e.g., in DynamoDB), delete the SQS message ONLY *after* successful processing, and send persistent failures (`maxReceiveCount`) to a DLQ with redrive capability.
- **B17 -> `C`** (*Near Real-Time KPIs from Logs*): Attach a CloudWatch Logs Subscription Filter (`aws logs put-subscription-filter`) to stream matching log events to Lambda, which aggregates/samples and emits CloudWatch custom metrics/EMF with threshold alarms.
- **B18 -> `D`** (*Gradual Canary / A-B Rollout*): Use Route 53 Weighted Routing (or ALB Weighted Target Groups) starting with a small weight (e.g., `5%`) + health checks + KPI monitoring before shifting `100%`.
- **B19 -> `D`** (*Handling Flapping ALB Target*): Deregister (`aws elbv2 deregister-targets`) to stop user impact while connection draining completes, pull logs/metrics from the isolated node, fix root cause, and re-register once healthy.
- **B20 -> `C`** (*Large 5 GB Mobile Uploads*): Never proxy 5 GB through app server RAM! App generates **presigned URLs for S3 Multipart Upload parts** so mobile clients upload parts directly to S3 in parallel, resuming failed parts with SHA-256/MD5 checksum verification.
- **B21 -> `A`** (*SGs vs NACLs Troubleshooting*): Use stateful Security Groups at the instance ENI level and stateless NACLs (remembering ephemeral `1024-65535`!) at the subnet boundary; inspect **both** (plus VPC Flow Logs) when debugging intermittent drops.
- **B22 -> `D`** (*Tamper-Evident CloudTrail*): Enable CloudTrail `--enable-log-file-validation` (SHA-256 digest chain), deliver logs to a centralized Audit/Security AWS account bucket (with Object Lock/MFA Delete), and validate with `aws cloudtrail validate-logs`.
- **B23 -> `B`** (*Variable Spikes on Aurora*): Use **Aurora Serverless v2** with well-tuned `MinCapacity`/`MaxCapacity` ACUs (e.g., `0.5`–`16` ACUs) and monitor `ServerlessDatabaseCapacity` & `ACUUtilization`. *(Note: remember WSC2024 Day 2 prohibits serverless Aurora/RDS—follow specific contest constraints!)*
- **B24 -> `B`** (*Cross-Account Cross-Region S3 Backup*): Enable S3 Cross-Region Replication (CRR) to a **separate backup AWS account** in another Region with **Replica Ownership Override** (`AccessControlTranslation: Owner=Destination`) + Versioning ON so even root/admin compromise in the primary account cannot delete replicated backups!
- **B25 -> `A`** (*API Gateway Throttling*): Create API Keys + **Usage Plans** (`rateLimit`, `burstLimit`, monthly `quota`) to shield backends and enforce fair tenant limits.
- **B26 -> `A`** (*AWS WAF SQLi Mitigation*): Attach AWS Managed Rules (`AWSManagedRulesSQLiRuleSet`, `AWSManagedRulesCommonRuleSet`), start new custom rules in **Count** mode with WAF logging enabled to spot false positives, tune exclusions, then switch to **Block**.
- **B27 -> `A`** (*CloudWatch Synthetics Canaries*): Schedule headless-browser Synthetics Canaries capturing screenshots + HAR files, alerting on failure with linked X-Ray traces.
- **B28 -> `D`** (*Predictable EBS IOPS Within Budget*): Migrate from `gp2` (whose baseline IOPS scales only with GB and exhausts burst credits) to **`gp3`** (`3,000` IOPS + `125 MB/s` baseline included free, independently scalable up to `16,000` IOPS / `1,000 MB/s`).
- **B29 -> `A`** (*S3 Select Cost/Latency Reduction*): Filter CSV/JSON/Parquet columns and rows server-side inside S3 before transmitting over the network (Note: for large-scale SQL analytics across buckets, also evaluate Amazon Athena over columnar Parquet!).
- **B30 -> `C`** (*Centralized NAT Gateway*): Replace redundant per-VPC NAT Gateways across dozens of small spoke VPCs with a **Shared Services / Egress VPC** connected via Transit Gateway, keeping at least 1 NAT Gateway per active AZ for resilience while eliminating idle per-VPC NAT hourly costs.
