# IndiaSkills 2025 — State Level Module 1: Complete Solutions, Layer Explanations & Assumptions (`S1-01`–`S1-25`)

> Verified word-for-word against [State-Level-Module-1.pdf](../00-Source-Documents/IndiaSkills-2025/State-Level-Module-1.pdf). In all 25 questions (`S1-01` through `S1-25`), **Option A** states the correct Goal + Remediation Steps.

---

## 1. Complete Answer Key & Goal Summary (`S1-01`–`S1-25`)

| QID | Diagram Description | Answer | Goal | Concrete Remediation Steps | Pillar |
|---|---|---|---|---|---|
| **S1-01** | `ALB -> EC2 ASG -> RDS Multi-AZ (us-east-1)` | **A** | Protect OLTP writes | Add RDS Read Replica, route read queries to replica, monitor `ReplicaLag`, preserve Multi-AZ for primary | Reliability |
| **S1-02** | `S3 static site fails due to Block Public Access` | **A** | Serve safely | Keep Block Public Access ON, configure CloudFront + OAC, add OAC bucket policy, invalidate cache, verify index loads | Security |
| **S1-03** | `API Gateway proxy -> Lambda -> DynamoDB single-table` | **A** | Rebalance writes | Redesign partition key for high cardinality, use `BatchWriteItem`, On-Demand capacity, monitor adaptive capacity | Performance Efficiency |
| **S1-04** | `S3 -> SQS -> Lambda (reserved concurrency 5)` | **A** | Smooth bursts | Tune SQS visibility timeout (`>= 6x` Lambda timeout), attach DLQ redrive, retain reserved concurrency 5, alarm on `ApproximateAgeOfOldestMessage` | Reliability |
| **S1-05** | `VPC private subnets with NAT for egress` | **A** | Secure egress | Route `0.0.0.0/0` via NAT Gateway, restrict SG egress, zero public IPs, document maintenance/change windows | Security |
| **S1-06** | `CloudWatch alarm on ALB 5XX -> SNS` | **A** | Actionable alerts | Alarm on 5XX rate, attach runbook links, deduplicate via SNS, route to chat & email | Operational Excellence |
| **S1-07** | `S3 lifecycle 30->Glacier, expire 365` | **A** | Lower cost | Transition after 30 days, document restore SLA, select retrieval tier (Expedited/Standard/Bulk), expire at 365 days | Sustainability |
| **S1-08** | `ECS on EC2 with capacity provider` | **A** | Steady latency | Target-tracking autoscaling on p95 latency with min/max bounds; ECS Capacity Provider balances EC2 cluster capacity | Performance Efficiency |
| **S1-09** | `RDS Multi-AZ + read replica` | **A** | Protect primary | Route analytics reads to replica, monitor replica lag, keep Multi-AZ on primary, throttle analytics if lag climbs | Reliability |
| **S1-10** | `CloudFront + S3 with OAC` | **A** | Raise hit rate | Enable CloudFront compression, tune cache behaviors & TTLs, keep OAC, warm critical URLs | Performance Efficiency |
| **S1-11** | `VPC peering with overlapping CIDRs` | **A** | Non-overlap | Redesign conflicting CIDR(s), migrate subnets, update route tables & SGs, validate connectivity via tests | Operational Excellence |
| **S1-12** | `Sticky sessions vs external session store` | **A** | Decouple state | Externalize sessions (ElastiCache Redis/DynamoDB), disable ALB stickiness, verify failover with rolling restarts | Reliability |
| **S1-13** | `EventBridge schedule -> Lambda cleanup` | **A** | Predictable runs | Use idempotent incremental chunks, emit detailed metrics/alarms, bound duration, configure retries with exponential backoff | Operational Excellence |
| **S1-14** | `KMS CMK with rotation and key policy` | **A** | Least privilege | Restrict `kms:Decrypt` strictly to required roles, enable annual rotation, log usage in CloudTrail, audit policy grants | Security |
| **S1-15** | `S3 access via VPC gateway endpoint` | **A** | Private paths | Add S3 Gateway Endpoint, restrict bucket policy to `aws:SourceVpc`/`SourceVpce`, explicitly deny non-VPC access, monitor usage | Security |
| **S1-16** | `SQS with idempotent consumers + DLQ` | **A** | Exactly-once effects | Enforce consumer deduplication keys, process before `DeleteMessage`, configure DLQ redrive policy, alarm on DLQ depth | Reliability |
| **S1-17** | `Logs subscription -> metrics Lambda` | **A** | Near real time | Subscribe CloudWatch Logs to Lambda, aggregate & sample prudently, publish custom metrics/EMF, alarm on thresholds | Operational Excellence |
| **S1-18** | `Route 53 weighted routing between ALBs` | **A** | Safe rollout | Start small weight (`5-10%`) on new ALB, attach Route 53 health checks, monitor KPIs, rollback rapidly on regressions | Reliability |
| **S1-19** | `Two EC2 large instances behind ALB` | **A** | Isolate fast | Drain unhealthy target (`deregister-targets`), capture logs/metrics, fix root cause, re-register only after health checks stabilize | Reliability |
| **S1-20** | `Multipart upload via presigned URLs` | **A** | Reliable uploads | Initiate S3 Multipart Upload, issue presigned part URLs, enforce checksums, resume failed parts, complete & verify integrity | Performance Efficiency |
| **S1-21** | `Security groups and NACLs` | **A** | Correct layers | Use stateful SGs per ENI/instance and stateless NACLs per subnet; inspect both layers when debugging intermittent drops | Security |
| **S1-22** | `CloudTrail org trail with integrity validation` | **A** | Tamper-evidence | Enable Organization-wide CloudTrail + log file validation + centralized Audit S3 bucket + alert on integrity failures | Security |
| **S1-23** | `Aurora Serverless v2 autoscaling` | **A** | Elastic capacity | Set min/max ACU range, monitor `ServerlessDatabaseCapacity` scaling events, tune connection pool/timeouts for bursts | Performance Efficiency |
| **S1-24** | `Cross-account S3 replication us-east-1` | **A** | Stronger resilience | Enable CRR to isolated backup account & second region, enable Versioning on both buckets + Ownership Override | Reliability |
| **S1-25** | `API Gateway throttling and usage plans` | **A** | Protect backend | Create Usage Plans + API Keys, configure method rate/burst limits, communicate quotas to API consumers | Operational Excellence |

---

## 2. Standard Deliverable Templates (Ready to Adapt in State Exam)

### A. Layer-Wise Architecture Explanation Template (`1–2` Lines per Layer)
- **Edge & DNS Layer**: **Amazon Route 53** resolves custom domains via Alias records to **Amazon CloudFront** (protected by **AWS WAF**) for HTTPS termination, edge caching, and DDoS shielding.
- **Network Layer**: Isolated **Amazon VPC** (`us-east-1`) partitioned across two Availability Zones into Public Subnets (ALB, NAT Gateway) and Private Subnets (Application & Database tiers), inspected via **VPC Flow Logs** and segmented by chained **Security Groups** and **Network ACLs**.
- **Compute & Application Layer**: **Application Load Balancer** distributes HTTPS/HTTP requests across stateless **Amazon EC2 Auto Scaling** (or **Amazon ECS** on Fargate) containers in Private Subnets, using **AWS Lambda** for asynchronous event-driven tasks.
- **Data & Storage Layer**: **Amazon RDS** (Multi-AZ primary + Read Replica) handles relational OLTP/analytics in isolated Private DB Subnets, while **Amazon DynamoDB** stores high-throughput NoSQL state and private **Amazon S3** (SSE encrypted, OAC-protected) serves static/media assets.
- **Security, Identity & Observability Layer**: **AWS IAM** roles (zero static keys) and **AWS KMS** CMKs enforce least-privilege access and encryption, while **Amazon CloudWatch**, **AWS X-Ray**, **AWS CloudTrail**, and **Amazon SNS** deliver telemetry, tracing, audit logs, and runbook-linked alerts.

### B. Standard Assumptions Document Template
1. **Region**: All primary resources are deployed in **`us-east-1` (`N. Virginia`)** unless secondary DR Region (`us-west-2` or `us-east-2`) is explicitly specified for Cross-Region Replication.
2. **High Availability**: Minimum **2 Availability Zones** (`us-east-1a`, `us-east-1b`) for all compute, load-balancing, and relational database tiers.
3. **Network Addressing**: Non-overlapping RFC 1918 CIDR (`10.0.0.0/16`) subdivided into `/24` Public, Private-App, and Private-DB subnets leaving room for future VPC Peering / Transit Gateway growth.
4. **Access & Credentials**: No SSH port `22` exposed to `0.0.0.0/0`; operator access uses **AWS Systems Manager Session Manager** and workloads authenticate solely via **IAM Roles**.
5. **Data Protection**: Encryption at rest (`SSE-S3`/`SSE-KMS`) and TLS 1.2+ in transit are mandatory; automated RDS backups (`>= 14` days) and S3 Versioning are enabled by default.
