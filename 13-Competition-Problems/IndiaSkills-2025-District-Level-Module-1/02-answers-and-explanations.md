# IndiaSkills 2025 — District Level Module 1: Complete Answers & Explanations (`A01`–`A30`)

> Every answer verified word-for-word against [District-Level-Module-1.pdf](../00-Source-Documents/IndiaSkills-2025/District-Level-Module-1.pdf).

---

## Quick Answer Key

| QID | Answer | QID | Answer | QID | Answer |
|---|---|---|---|---|---|
| **A01** | **A** | **A11** | **C** | **A21** | **A** |
| **A02** | **C** | **A12** | **B** | **A22** | **C** |
| **A03** | **C** | **A13** | **D** | **A23** | **C** |
| **A04** | **D** | **A14** | **A** | **A24** | **A** |
| **A05** | **B** | **A15** | **A** | **A25** | **A** |
| **A06** | **C** | **A16** | **B** | **A26** | **A** |
| **A07** | **B** | **A17** | **C** | **A27** | **B** |
| **A08** | **C** | **A18** | **D** | **A28** | **B** |
| **A09** | **D** | **A19** | **C** | **A29** | **A** |
| **A10** | **A** | **A20** | **B** | **A30** | **A** |

---

## Detailed Question-by-Question Analysis

### Security (`A01`, `A17`, `A18`, `A19`, `A20`, `A26`)

- **A01 — Shared Responsibility Model -> Answer: `A`**
  - *Correct*: Provider (AWS) secures security **of** the cloud (physical datacenters, hardware, virtualization hypervisor, global network); customer secures security **in** the cloud (data encryption, IAM identities, OS/service configs, apps, Security Groups/NACLs).
  - *Why others fail*: Auditors do not define security boundaries (`B`); AWS never owns customer code/IAM permissions (`C`); customers never manage physical hardware (`D`).

- **A17 — Least Privilege Principle -> Answer: `C`**
  - *Correct*: Grant only the minimum permissions required for a role/service to do its job, strictly shrinking the blast radius if credentials leak or a service is misconfigured.
  - *Why others fail*: Long-lived root credentials (`A`), annual-only reviews (`B`), and broad admin permissions (`D`) maximize compromise impact.

- **A18 — Encryption at Rest vs In Transit -> Answer: `D`**
  - *Correct*: Sensitive data requires **defense in depth**: encrypt **at rest** (EBS, S3 SSE, RDS, DynamoDB KMS) to prevent storage theft AND **in transit** (TLS 1.2+/HTTPS) to stop network eavesdropping/MITM.

- **A19 — Centralized Key Management Service (AWS KMS) -> Answer: `C`**
  - *Correct*: Centralized KMS provides automated key rotation, CloudTrail auditing of every `Encrypt`/`Decrypt` call, and strict Key Policy/IAM boundary control without storing raw keys in app code.

- **A20 — Identity Federation & SSO -> Answer: `B`**
  - *Correct*: Federating corporate IdPs (IAM Identity Center / SAML 2.0 / OIDC) gives centralized onboarding/offboarding, short-lived STS tokens, MFA enforcement, and eliminates static IAM User password/key sprawl.

- **A26 — Multi-Account Isolation -> Answer: `A`**
  - *Correct*: AWS Organizations separates Dev/Test/Prod/Security/Log Archive into isolated AWS accounts so compromises stay contained, budgets stay cleanly separated, and Service Control Policies (SCPs) enforce account-wide guardrails.

---

### Reliability (`A02`, `A06`, `A07`, `A08`, `A16`)

- **A02 — Regions & Availability Zones -> Answer: `C`**
  - *Correct*: Regions provide geographic/compliance/latency boundaries; AZs inside a Region are physically separated datacenters with independent power/cooling connected by ultra-low-latency private fiber (<1–2 ms) for synchronous/near-sync Multi-AZ HA.

- **A06 — High Availability Across Failure Domains -> Answer: `C`**
  - *Correct*: Eliminating single points of failure (SPOFs) via multi-AZ deployment, load balancers, and redundant replicas isolates localized power/rack/AZ outages.

- **A07 — Fault Tolerance vs High Availability -> Answer: `B`**
  - *Correct*: Fault tolerance keeps critical systems operating *through* component failures without interruption using active redundancy and graceful degradation (e.g., serving cached/read-only responses if a non-critical dependency drops).

- **A08 — Stateless Services for Horizontal Scaling -> Answer: `C`**
  - *Correct*: Keeping session/user state outside containers/EC2 (in ElastiCache Redis or DynamoDB) allows an ALB to route requests to any instance and ASG/ECS to add or terminate nodes cleanly at any time.

- **A16 — RTO & RPO in Disaster Recovery -> Answer: `B`**
  - *Correct*: **RTO (Recovery Time Objective)** = maximum tolerable downtime (drives Active-Active/Warm Standby vs Backup & Restore); **RPO (Recovery Point Objective)** = maximum tolerable data loss window (drives synchronous replication vs snapshots/PITR interval).

---

### Performance Efficiency (`A04`, `A05`, `A09`, `A14`, `A15`, `A29`)

- **A04 — Elasticity During Traffic Spikes -> Answer: `D`**
  - *Correct*: Elasticity automatically scales compute capacity out when promo spikes hit and scales back in when traffic normalizes, paying only for needed resources.

- **A05 — Vertical vs Horizontal Scaling -> Answer: `B`**
  - *Correct*: Vertical scaling = bigger machine (more vCPU/RAM on one node, e.g., `t3.small` -> `t3.xlarge`); Horizontal scaling = more nodes behind an ELB/ALB.

- **A09 — Object Storage vs Block Storage -> Answer: `D`**
  - *Correct*: Object storage (Amazon S3) manages immutable objects/files + rich metadata over HTTP/HTTPS APIs; Block storage (Amazon EBS) provides raw low-latency attachable volumes for OS filesystems and transactional DBs.

- **A14 — Caching for Read-Heavy Workloads -> Answer: `A`**
  - *Correct*: In-memory caches (ElastiCache Redis/Valkey, DAX, CloudFront Edge) serve repeated reads in sub-milliseconds/low latency and shield backend databases from read exhaustion.

- **A15 — Metric-Driven Autoscaling -> Answer: `A`**
  - *Correct*: Target-tracking / step scaling policies trigger automatically from CloudWatch metrics (CPU, ALB RequestCountPerTarget, SQS QueueDepth).

- **A29 — Edge Content Delivery (CloudFront) -> Answer: `A`**
  - *Correct*: Caching static/dynamic content at Edge POPs physically closer to global users cuts network RTT and offloads origin servers.

---

### Cost Optimization & Sustainability (`A03`, `A10`, `A21`, `A22`, `A25`)

- **A03 — CapEx to OpEx Shift -> Answer: `C`**
  - *Correct*: Replaces large upfront server CAPEX purchases with pay-as-you-go OPEX consumption matched to real demand.

- **A10 — Network Egress Costs -> Answer: `A`**
  - *Correct*: Cloud ingress is generally free, while data transfer out (internet egress and cross-region transfer) incurs per-GB charges—driving CDN caching, compression, and VPC Endpoint placement.

- **A21 — Tags & Cost Allocation Reports -> Answer: `A`**
  - *Correct*: Consistent tagging (`env`, `owner`, `project`) activates Cost Allocation Reports and AWS Budgets per team/workload.

- **A22 — Controlling Cost for Variable Workloads (Right-Sizing) -> Answer: `C`**
  - *Correct*: Continuously monitor CloudWatch CPU/Memory/IOPS utilization and right-size EC2/RDS/EBS/S3 tiers (e.g., Compute Optimizer, `gp3`, S3 Intelligent-Tiering).

- **A25 — Explicit Data Lifecycle Policies -> Answer: `A`**
  - *Correct*: Automating retention, transition (Standard -> IA -> Glacier), and expiration enforces compliance, controls storage carbon footprint/cost, and avoids retaining risky stale data forever.

---

### Operational Excellence & Work Organization (`A11`, `A12`, `A13`, `A23`, `A24`, `A27`, `A28`, `A30`)

- **A11 — Managed Services Value -> Answer: `C`**
  - *Correct*: Managed services (RDS, Lambda, Fargate, DynamoDB) offload OS patching, hardware failover, backups, and undifferentiated heavy lifting.

- **A12 — Infrastructure as Code (CloudFormation / CDK / Terraform) -> Answer: `B`**
  - *Correct*: Declarative version-controlled templates prevent configuration drift and enable repeatable environment rebuilds.

- **A13 — Observability vs Traditional Monitoring -> Answer: `D`**
  - *Correct*: Monitoring alerts on *known* thresholds/metrics; Observability correlates metrics, structured logs, and distributed traces (X-Ray) to diagnose *unknown* failure modes in distributed microservices.

- **A23 — Serverless Functions (AWS Lambda) -> Answer: `C`**
  - *Correct*: Eliminates idle server costs and OS patching for bursty/intermittent event-driven backend workloads.

- **A24 — Containers vs Virtual Machines -> Answer: `A`**
  - *Correct*: Containers share the host Linux kernel (millisecond/second startup, lightweight); VMs virtualize full hardware + guest OS via hypervisor (stronger kernel isolation, slower boot).

- **A27 — CIDR Planning -> Answer: `B`**
  - *Correct*: Non-overlapping CIDR ranges across VPCs are mandatory before VPC Peering or Transit Gateway connections; overlapping CIDRs cause unroutable routing conflicts.

- **A28 — Continuous Compliance & Assurance -> Answer: `B`**
  - *Correct*: Mapping controls continuously (AWS Config + CloudTrail + Audit Manager) automates evidence gathering instead of manual ad-hoc screenshots.

- **A30 — Change Management Discipline -> Answer: `A`**
  - *Correct*: Code reviews, CI/CD approval gates, staged/canary rollouts, and tested rollback plans protect production stability.
