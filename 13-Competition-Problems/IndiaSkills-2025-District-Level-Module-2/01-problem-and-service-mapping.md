# IndiaSkills 2025 — District Level Module 2: Problem & Service Mapping

- **Official Source PDF**: [District-Level-Module-2.pdf](../00-Source-Documents/IndiaSkills-2025/District-Level-Module-2.pdf)
- **Format**: 30 Case-Study & Production Troubleshooting Questions (`B01`–`B30`)

## Case-Study to AWS Service Mapping

| QID | Scenario Theme | Primary AWS Services | Core Architectural Fix |
|---|---|---|---|
| `B01` | Retail site reads slowing DB (`us-east-1`) | Amazon RDS (Multi-AZ + Read Replica) | Add Read Replica for reads; keep Multi-AZ for writes |
| `B02` | S3 + CloudFront documentation assets blocked | Amazon S3, CloudFront (OAC) | Keep Block Public Access ON; use OAC bucket policy |
| `B03` | Serverless API hot partitions | Amazon DynamoDB | High-cardinality partition keys, batch writes, On-Demand |
| `B04` | Spiky batch upload vs concurrency cap 5 | SQS, AWS Lambda, DLQ | SQS buffering + visibility timeout + reserved concurrency 5 + DLQ |
| `B05` | Patching private EC2 without public IPs | VPC Private Subnets, NAT Gateway | NAT Gateway egress + strict SG + no public IPs |
| `B06` | Noisy operational alerts | CloudWatch Alarms, ALB, SNS | Alarm on ALB 5XX -> SNS -> email/chat + runbook & dashboard links |
| `B07` | Log archive lifecycle trade-offs | Amazon S3 Lifecycle, Glacier | Lower cost vs retrieval latency; plan restore windows |
| `B08` | Diurnal microservice scaling | Amazon ECS, Application Auto Scaling | Target tracking on p95 latency + min/max + Capacity Provider |
| `B09` | Analytics hurting OLTP DB | Amazon RDS Multi-AZ + Read Replica | Route analytics to Replica; keep Multi-AZ + backups + monitor lag |
| `B10` | Media site high S3 origin load | CloudFront + S3 OAC | OAC + Compression + Regional Edge Cache + TTL tuning |
| `B11` | Overlapping VPC Peering CIDRs | VPC, VPC Peering, Route Tables | Re-CIDR one VPC to non-overlapping range + update routes/SGs |
| `B12` | Legacy sticky-session bottleneck | ALB, ElastiCache / DynamoDB | Externalize sessions; keep ALB stateless |
| `B13` | Nightly cleanup Lambda overruns | EventBridge Schedule, Lambda | EventBridge Schedule + metrics/alarms + idempotent incremental steps |
| `B14` | Tightening encryption key access | AWS KMS (CMK) | Strict Key Policy + key rotation + least-privilege `kms:Decrypt` |
| `B15` | S3 data exfiltration prevention | S3 Gateway Endpoint, Bucket Policy | S3 VPC Gateway Endpoint + Bucket Policy denying non-VPC paths |
| `B16` | SQS duplicate & poison messages | Amazon SQS + DLQ | Idempotent consumers (dedupe keys) + DLQ + redrive |
| `B17` | Near real-time product KPIs from logs | CloudWatch Logs Subscriptions, Lambda | Log subscription -> Lambda aggregation/sampling -> custom metrics/alarms |
| `B18` | Gradual A/B traffic shift | Route 53 Weighted / ALB Weighted | Small initial weight + health checks + fast rollback |
| `B19` | Flapping EC2 behind ALB | ALB Target Group | Deregister unhealthy target, capture diagnostics, fix, re-register |
| `B20` | Unreliable 5 GB mobile uploads | Amazon S3 Multipart Upload | Multipart upload with presigned part URLs + checksums + resume |
| `B21` | Intermittent VPC connectivity | Security Groups + Network ACLs | Stateful SGs (instance) + Stateless NACLs (subnet); inspect both |
| `B22` | Tamper-evident audit trail | AWS CloudTrail | Log File Validation + centralized security account + integrity checks |
| `B23` | Variable DB workload spikes (`us-east-1`) | Amazon Aurora Serverless v2 | Autoscaling ACU min/max ranges + monitor scaling & queries |
| `B24` | Resilience vs account compromise/region loss | S3 Cross-Region Replication (CRR) | Replicate to separate backup account & region + Ownership Override |
| `B25` | Backend overload protection | Amazon API Gateway | Usage plans, API keys, method throttling & burst limits |
| `B26` | Mitigating SQLi without false positives | AWS WAF | Managed Rule Groups + custom rules + logging + false-positive tuning |
| `B27` | Intermittent broken user journeys | CloudWatch Synthetics Canaries, X-Ray | Scheduled Canaries (screenshots + HAR) + failure alerts + trace links |
| `B28` | Storage latency spikes within budget | Amazon EBS `gp3` | Provision baseline IOPS/throughput on `gp3` instead of `gp2` burst dependence |
| `B29` | Analytics reading tiny subsets of S3 | Amazon S3 Select / Athena | Server-side column/row filtering reducing scan & egress cost |
| `B30` | Many small VPCs each paying for NAT | Centralized NAT / Shared Services VPC | Centralize NAT in Shared Services VPC across AZs via TGW |

## Next Document
- [02 — Complete Answer Key, Fixes & CLI Verification (B01–B30)](./02-answers-and-solutions.md)
