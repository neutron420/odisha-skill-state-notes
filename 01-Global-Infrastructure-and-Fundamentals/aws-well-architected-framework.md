# AWS Well-Architected Framework

## 1. Introduction

The **AWS Well-Architected Framework** is AWS's foundational cloud architecture methodology for designing, evaluating, and operating secure, high-performing, resilient, cost-efficient, and environmentally sustainable systems. It consists of **six architectural pillars** backed by design principles, best-practice questions, and the **AWS Well-Architected Tool** (`aws wellarchitected`), a free AWS service that benchmarks workloads against official AWS lenses and generates prioritized remediation plans.

### Purpose and Real-World Examples
- **Pre-Deployment Design Reviews**: Catch single points of failure (Single-AZ RDS), insecure exposure (`0.0.0.0/0` SSH), and cost leaks (unnecessary NAT Gateways) *before* provisioning production infrastructure.
- **Continuous Workload Auditing**: Track High-Risk Issues (**HRIs**) and Medium-Risk Issues (**MRIs**) across milestones during application modernization or SOC2/ISO audits.
- **Competition & Exam Relevance (Highest Strategic Value)**:
  - **IndiaSkills 2025 District Level Module 1 (`A01`–`A30`)**: Directly categorizes every fundamental question under the Well-Architected pillars (Security, Reliability, Performance Efficiency, Cost Optimization, Operational Excellence, Sustainability).
  - **IndiaSkills 2025 State Level Module 1 (`State-Level-Module-1.pdf`)**: Explicitly mandates applying **all 6 Well-Architected pillars**, logical 4-layer separation (Network, Compute, Data, Application), official AWS service names (`Amazon S3`), official AWS Architecture Icons, and multi-detail diagrams (`SVG`/`PNG`) + layer notes + assumptions across scenarios `S1-01`–`S1-25`.
  - **WorldSkills 2024 Trade 53 (TP53) Marking Scheme (`100.00` Marks)**: The entire automated marking rubric (`WSC2024_53_Cloud_Computing_marking_scheme.xlsx`) is literally organized into **Criteria A through F** matching the **6 Well-Architected Pillars** (`92.00` marks) plus **Criterion G: Work Organization and Management** (`8.00` marks).

### The 6 Pillars Overview

| Pillar | Core Mandate | General Design Principles | Competition Mapping |
|---|---|---|---|
| **1. Operational Excellence** | Run and monitor systems to deliver business value and continuously improve processes | Operations as code, small frequent reversible changes, anticipate failure, learn from operational failures | **WSC2024 Criterion B (22.00 marks)**; State `S1-06`, `S1-11`, `S1-13`, `S1-17`, `S1-25` |
| **2. Security** | Protect data, systems, and assets via risk assessment and defense-in-depth | Strong identity foundation, traceability, security at all layers, automate security, protect data in transit & at rest | **WSC2024 Criterion C (22.00 marks)**; State `S1-02`, `S1-05`, `S1-14`, `S1-15`, `S1-21`, `S1-22` |
| **3. Reliability** | Ensure workloads perform intended functions correctly and recover from failure quickly | Automatically recover from failure, test recovery procedures, scale horizontally, stop guessing capacity | **WSC2024 Criterion D (19.00 marks)**; State `S1-01`, `S1-04`, `S1-09`, `S1-12`, `S1-16`, `S1-18`, `S1-19`, `S1-24` |
| **4. Performance Efficiency** | Use computing resources efficiently to meet requirements as demand changes | Democratize advanced technologies, go global in minutes, use serverless architectures, experiment more often | **WSC2024 Criterion E (11.00 marks)**; State `S1-03`, `S1-08`, `S1-10`, `S1-20`, `S1-23` |
| **5. Cost Optimization** | Run systems to deliver business value at the lowest price point | Cloud financial management, consumption model (`[CR]`), measure efficiency, analyze & attribute spend | **WSC2024 Criterion A (8.00 marks)**; District `A03`, `A10`, `A21` |
| **6. Sustainability** | Minimize environmental impacts of running cloud workloads | Understand impact, establish sustainability goals, maximize utilization, reduce downstream data/storage impact | **WSC2024 Criterion F (10.00 marks)**; State `S1-07`; District `A22`, `A25` |

### When to Use vs. When NOT to Use
- **Use the Framework & AWS Well-Architected Tool when**: designing greenfield architectures (State Module 1), reviewing multi-tier production systems, remediating architectural trade-offs, or systematically chasing every automated WSC2024 mark.
- **Do NOT treat the WA Tool as**: a replacement for automated runtime enforcement (use **AWS Config**, **Security Hub**, and **IAM SCPs** for active guardrails) or live cost telemetry (use **AWS Cost Explorer** and **AWS Pricing Calculator**).

---

## 2. Architecture

The **AWS Well-Architected Tool** operates as a **regional metadata evaluation engine** (`wellarchitected.us-east-1.amazonaws.com`) that organizes workloads, applies official or custom Lenses, integrates optionally with AWS Trusted Advisor & AWS Config signals, and emits point-in-time Milestones and Risk Reports.

```mermaid
flowchart TD
    Architect["Solutions Architect / Competitor"] -->|"Define Workload & Answer Reviews"| WAT["AWS Well-Architected Tool (us-east-1)"]

    subgraph Pillars["6 Well-Architected Pillars"]
        OE["Operational Excellence (Criterion B: 22m)"]
        SEC["Security (Criterion C: 22m)"]
        REL["Reliability (Criterion D: 19m)"]
        PERF["Performance Efficiency (Criterion E: 11m)"]
        COST["Cost Optimization (Criterion A: 8m)"]
        SUS["Sustainability (Criterion F: 10m)"]
    end

    WAT -->|"Applies Base Lens + Serverless / Custom Lenses"| Pillars
    TA["AWS Trusted Advisor & AWS Config"] -->|"Automated Best-Practice Checks (Optional Discovery)"| WAT
    WAT -->|"Computes HRIs & MRIs"| PLAN["Improvement Plan & Milestone Snapshots"]
    PLAN -->|"Exports PDF / CSV / JSON"| AUDIT["Competition Architecture & Assumptions Deliverable"]
    WAT -->|"Organizations Consolidated View"| ORG["Management Account / Delegated Admin"]
```

### Competition Architecture Mapping: State-Level Module 1 & WSC2024

#### A. State-Level Module 1 Mandatory Diagramming & Layer Architecture
Per `State-Level-Module-1.pdf`, **before deploying**, every architecture diagram MUST enforce:
1. **Official AWS Architecture Icons Library** using **AWS Architecture Diagram Tool**, **Lucidchart**, **Draw.io (`diagrams.net`)**, or **AWS Console Architecture Designer**.
2. **All 6 Well-Architected Pillars** reflected visually and documented in the **Assumptions** file.
3. **Strict 4-Layer Logical Separation**:
   - **Network Layer**: VPC boundaries, Public/Private Subnets across `>= 2` Availability Zones, Internet Gateway, NAT Gateway, Route Tables, Security Groups, NACLs, VPC Endpoints.
   - **Compute Layer**: Amazon EC2 Auto Scaling, Amazon ECS on Fargate, AWS Lambda, AWS Batch.
   - **Data Layer**: Amazon RDS Multi-AZ / Read Replicas, Amazon Aurora (non-serverless where mandated), Amazon DynamoDB, Amazon S3 (with Versioning/Lifecycle/Encryption), Amazon ElastiCache.
   - **Application / Integration Layer**: Amazon CloudFront + AWS WAF, Application Load Balancer, Amazon API Gateway, Amazon SQS/SNS, Amazon Kinesis, AWS CodePipeline/CodeDeploy.
4. **Strict Labeling & Naming**: Official AWS names ONLY (e.g., **`Amazon S3`**, NEVER `S3 bucket`; **`Amazon EC2`**, NEVER `EC2 server`), labeled with **Service Name**, **Region (`us-east-1`)**, **Environment (`state-level` / `prod`)**, and **Function**.
5. **Four Progressive Diagram Types**:
   - **Conceptual** (Minimal): System purpose and high-level user-to-service interactions.
   - **Logical** (Medium): Service-to-service relationships, queues, caches, and data flows.
   - **Physical** (High): Exact Region (`us-east-1`), AZs (`us-east-1a`, `us-east-1b`), Public/Private Subnets, CIDRs, Security Groups, and Endpoints.
   - **Deployment** (High): CI/CD pipeline (`CodeCommit/GitHub -> CodeBuild -> Manual Approval -> CodeDeploy -> Runtime`), blue/green or rolling behavior.
6. **Required Deliverables**: Architecture diagram in **`SVG` or `PNG`**, **Layer-wise explanation** (`1–2` lines per layer), and **Assumptions document**.

#### B. Complete WSC2024 Marking Scheme Alignment (Criteria A–F = 92.00 Marks + G = 8.00 Marks)

| Criterion (Pillar) | Day 1 Checks (UnicornTech) | Day 2 Checks (Healthcare IoT) | Day 3 Checks | Total |
|---|---|---|---|---:|
| **A: Cost Optimization** | S3 Lifecycle (`0.5`), API GW tag (`0.5`), AWS Batch (`1.0`), Cost Ratio `0.2<=[CR]<=1.0` (`2.0`) | ECS Fargate (`1.0`), Lambda tag (`0.5`), ECR Lifecycle (`0.5`), Cost Ratio `0.2<=[CR]<=1.0` (`2.0`) | — | **8.00** |
| **B: Operational Excellence** | EventBridge Scheduler (`0.5`), AWS Batch success (`1.0`), S3 Versioning (`0.5`), VPC Peering (`1.0`), DDB Deletion Protection (`0.5`) & Tags (`0.5`), ECR Immutable Tags (`0.5`) & Endpoint (`0.5`), CodePipeline (`0.5`), CodeDeploy (`0.5`), DDB created (`0.5`) | S3 Versioning (`0.5`), VPC tag (`0.5`), ECR Immutable Tags (`0.5`), GuardDuty tag (`0.5`), ECR/DDB/S3 Endpoints (`1.5`), CodePipeline/CodeBuild/CodeDeploy (`1.5`), DDB created (`0.5`), ALB Access Logs (`1.0`), Kinesis Analytics tag (`1.0`) | Challenges 1–4 (`2.0` each with 0 clues) | **22.00** |
| **C: Security** | DynamoDB Encryption (`1.0`) & Deletion Protection (`0.5`), S3 Encryption (`1.0`), AWS WAF (`2.0`), ECR Resource Policy (`1.0`), RDS Deletion Protection (`1.0`), CodePipeline Manual Approval (`0.5`) | No SG Inbound SSH 22 (`1.0`), No SG Inbound `0.0.0.0/0` (`1.0`), S3 Encryption (`1.0`), GuardDuty enabled (`1.0`), Kinesis Stream Encryption (`1.0`), RDS Deletion Protection (`1.0`), CodePipeline Manual Approval (`0.5`), DDB Deletion Protection (`0.5`) | Challenges 5–7 (`6.0`) + Quest Task 3 (`2.0`) | **22.00** |
| **D: Reliability** | DynamoDB Backup (`1.0`) & Deletion Protection (`1.0`), VPC Flow Logs (`1.0`), RDS Config Logs (`1.0`), Success Response Rate `SRR >= 60/70/80/90%` (`2.0`) | VPC Flow Logs (`1.0`), CloudWatch Alarm (`1.0`), ECS Container Insights (`1.0`), ECS AutoScaling `Tasks >= 2` (`1.0`), ECS Task Definition logging (`0.5`), ECR Resource Policy (`0.5`), `SRR >= 60/70/80/90%` (`2.0`) | Challenges 8–10 (`6.0`) | **19.00** |
| **E: Performance Efficiency** | DynamoDB Capacity Mode (`0.5`), API GW X-Ray Active Tracing (`0.5`), ECS Service (`0.5`) | CloudFront (`0.5`), ALB (`0.5`), API GW X-Ray (`0.5`), Kinesis Analytics (`0.5`), Kinesis Data Stream (`0.5`) & Shard=1 (`0.5`), DynamoDB TTL `48h` (`0.5`) | Challenges 11–12 (`4.0`) + Quest Task 2 (`2.0`) | **11.00** |
| **F: Sustainability** | SSM Parameter Store **Intelligent-Tiering** (`1.0`), RDS Backup Retention `> 7` days (`1.0`) | S3 Lifecycle (`2.0`), ECS Fargate (`1.0`), RDS Backup Retention `> 7` days (`1.0`), **GuardDuty Finding Export** enabled (`2.0`) | Quest Task 1 (`2.0`) | **10.00** |

---

## 3. Prerequisites

- **AWS Account & IAM Role**: Access to `LabRole` or `HengHaTeamRole` (or Administrator/Architect IAM role) in **`us-east-1`**.
- **Required IAM Permissions for AWS Well-Architected Tool**:
  - `WellArchitectedConsoleFullAccess` (or `wellarchitected:CreateWorkload`, `GetWorkload`, `UpdateWorkload`, `DeleteWorkload`, `ListWorkloads`, `ListLenses`, `GetLensReview`, `UpdateAnswer`, `CreateMilestone`, `GetLensReviewReport`, `TagResource`).
  - Optional Trusted Advisor integration requires `trustedadvisor:Describe*` and `support:DescribeTrustedAdvisorChecks` (note: Business/Enterprise Support unlocks full Trusted Advisor checks; free accounts get core security checks).
- **Diagramming Tools (for State Module 1)**: Draw.io (`diagrams.net`) desktop/offline or web with **AWS 2024/2025 Icon Set**, Lucidchart, or AWS Console Architecture Designer.
- **CLI Tools**: AWS CLI v2 (`aws --version >= 2.x`).

---

## 4. AWS Console: Complete Implementation

### Part A — Creating and Reviewing a Workload in AWS Well-Architected Tool

1. **Open AWS Well-Architected Tool**:
   - Sign in to the AWS Management Console and verify Region is **`US East (N. Virginia) us-east-1`**.
   - Search **`AWS Well-Architected Tool`** in the top search bar and open it.
2. **Define Workload**:
   - Click **Define workload**.
   - **Workload name**: `state-level-web-architecture` (or `wsc2024-day2-healthcare-iot`).
   - **Description**: `Multi-tier competition workload implementing all 6 Well-Architected pillars in us-east-1`.
   - **Review owner**: `<competitor-id>@competition.local`.
   - **Environment**: Choose **Production** (ensures production-grade HA/Security expectations are evaluated rather than skipped).
   - **Regions**: Select **AWS Regions** -> **`us-east-1`**.
   - **Account IDs** *(optional)*: Enter current `<ACCOUNT_ID>` (enables optional AWS Trusted Advisor & AppRegistry integration).
   - **Architectural design** *(optional)*: Paste design link or note `4-layer SVG diagram attached`.
   - **Tags**: Add `env=state-level` and `owner=<competitor-id>`.
   - Click **Next**.
3. **Select Lenses**:
   - **AWS Well-Architected Framework** is pre-selected (`wellarchitected`).
   - Optionally check **Serverless Applications Lens** (if using API Gateway + Lambda + DynamoDB) or **Container Build Lens** (for ECS Fargate).
   - Click **Define workload**.
4. **Conduct Pillar-by-Pillar Review**:
   - On the workload details page, click **Start reviewing -> AWS Well-Architected Framework**.
   - Step through the **6 pillars** on the left sidebar (**Operational Excellence**, **Security**, **Reliability**, **Performance Efficiency**, **Cost Optimization**, **Sustainability**).
   - For each question (e.g., `SEC 01: How do you securely operate your workload?`, `REL 09: How do you back up data?`, `SUS 04: How do you take advantage of data characteristics to reduce storage requirements?`):
     - Check every best practice implemented in your AWS deployment (e.g., IAM Roles instead of static keys, KMS encryption, RDS `> 7` days backup, S3 Lifecycle, VPC Endpoints).
     - Record concrete AWS resource IDs/ARNs in the **Notes** field for audit traceability.
     - Click **Next**.
5. **Save a Milestone & Generate Report**:
   - On the workload overview tab, click **Save milestone** -> Name it `Baseline-Review-v1` -> **Save**.
   - Review the **High Risk Issues (HRIs)** and **Medium Risk Issues (MRIs)** counts in the **Improvement plan** tab.
   - Click **Generate report** (downloads a full PDF containing every pillar score, unanswered risks, and notes—ideal evidence for State Module 1 Assumptions!).

---

## 5. AWS CLI: Complete Implementation

### Step 1: Verify Available Lenses & Region Context
```bash
# Confirm identity and list available Well-Architected lenses in us-east-1
aws sts get-caller-identity --region us-east-1
aws wellarchitected list-lenses --region us-east-1 --output table
```
- **Purpose**: Confirms access to `wellarchitected` API and retrieves exact `LensAlias` identifiers (`wellarchitected`, `serverless`, `containers`, etc.).
- **Expected output**:
```text
----------------------------------------------------------------------------
|                                ListLenses                                |
+------------------+-------------------------------------+-----------------+
|    LensAlias     |              LensName               |   LensStatus    |
+------------------+-------------------------------------+-----------------+
|  wellarchitected |  AWS Well-Architected Framework     |  CURRENT        |
|  serverless      |  Serverless Applications Lens       |  CURRENT        |
+------------------+-------------------------------------+-----------------+
```

### Step 2: Create a Workload
```bash
aws wellarchitected create-workload \
  --region us-east-1 \
  --workload-name "state-level-web-architecture" \
  --description "Odisha State & WSC2024 6-pillar architecture review" \
  --environment "PRODUCTION" \
  --review-owner "<COMPETITOR_ID>" \
  --aws-regions "us-east-1" \
  --lenses "wellarchitected" \
  --tags '{"env":"state-level","owner":"<COMPETITOR_ID>"}'
```
- **Parameters**:
  - `--environment`: `PRODUCTION` or `PREPRODUCTION`.
  - `--aws-regions`: Target deployment region (`us-east-1`).
  - `--lenses`: Space-separated lens aliases (`wellarchitected`).
  - `--tags`: Competition-standard `env` and `owner` tags.
- **Expected output**:
```json
{
    "WorkloadId": "a1b2c3d4e5f678901234567890abcdef",
    "WorkloadArn": "arn:aws:wellarchitected:us-east-1:<ACCOUNT_ID>:workload/a1b2c3d4e5f678901234567890abcdef"
}
```
- **Capture**: Save `WorkloadId` (`32`-char hex string) as `<WORKLOAD_ID>` and `WorkloadArn` as `<WORKLOAD_ARN>`.

### Step 3: Inspect Lens Questions & Record Answers
```bash
# 1. List questions and current risk state for the Security pillar
aws wellarchitected list-answers \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --lens-alias "wellarchitected" \
  --pillar-id "security" \
  --query "AnswerSummaries[*].{QID:QuestionId,Title:QuestionTitle,Risk:Risk}" \
  --output table

# 2. Get full choice IDs for a specific question (e.g., data at rest protection)
aws wellarchitected get-answer \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --lens-alias "wellarchitected" \
  --question-id "data-protection-at-rest" \
  --query "Answer.Choices[*].{ChoiceId:ChoiceId,Title:Title}" \
  --output table
```
- **Parameters**:
  - `--pillar-id`: Valid IDs are `operationalExcellence`, `security`, `reliability`, `performance`, `costOptimization`, `sustainability`.
  - `--question-id`: Exact question identifier retrieved from `list-answers`.

```bash
# 3. Update answer with selected best-practice ChoiceIds and audit notes
aws wellarchitected update-answer \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --lens-alias "wellarchitected" \
  --question-id "data-protection-at-rest" \
  --selected-choices "sec_data_at_rest_key_mgmt" "sec_data_at_rest_encrypt" "sec_data_at_rest_access" \
  --notes "S3 SSE-S3/SSE-KMS enabled, DynamoDB KMS encryption enabled, RDS encrypted, Block Public Access enforced."
```
- **Expected output**: JSON returning the updated `Answer` object with recalculated `Risk` (`NONE`, `LOW`, `MEDIUM`, or `HIGH`).

### Step 4: Create a Milestone & Review Risk Summary
```bash
# Capture point-in-time Milestone snapshot
aws wellarchitected create-milestone \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --milestone-name "Competition-Freeze-v1"

# Inspect HRI/MRI risk counts across all 6 pillars
aws wellarchitected get-lens-review \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --lens-alias "wellarchitected" \
  --query "LensReview.{UpdatedAt:UpdatedAt,RiskCounts:RiskCounts,PillarSummaries:PillarReviewSummaries[*].{Pillar:PillarName,Risks:RiskCounts}}" \
  --output json
```
- **Expected output**:
```json
{
    "UpdatedAt": "2026-12-27T08:00:00+00:00",
    "RiskCounts": {
        "UNANSWERED": 45,
        "HIGH": 2,
        "MEDIUM": 4,
        "NONE": 6,
        "NOT_APPLICABLE": 0
    }
}
```

### Step 5: Export PDF Report & Cleanup
```bash
# Generate base64 PDF report of the Well-Architected Lens Review
aws wellarchitected get-lens-review-report \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --lens-alias "wellarchitected" \
  --query "LensReviewReport.Base64String" \
  --output text | base64 --decode > wa-review-report.pdf

# Delete workload when finished with lab/sandbox
aws wellarchitected delete-workload \
  --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --client-request-token "$(uuidgen 2>/dev/null || powershell -Command '[guid]::NewGuid().ToString()')"
```
- **Note**: `delete-workload` requires a unique `--client-request-token` idempotency UUID and deletes ONLY the WA Tool review record—never any AWS infrastructure.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: The **AWS Well-Architected Tool** is a **serverless AWS-managed review & governance control-plane service**. There are **no compute instances, databases, or containers to start, stop, or reboot**.

| Lifecycle Stage | Mechanism | Operational Behavior |
|---|---|---|
| **1. Activate / Enable** | `create-workload` (Console or CLI) | Creates a workload review container in `us-east-1`. Optional Trusted Advisor / AWS Config discovery is enabled at account/organization settings level (`update-global-settings`). |
| **2. Review & Answer** | `update-answer`, `update-lens-review` | Evaluates selected choices per question and dynamically recalculates **HRIs** (`HIGH`), **MRIs** (`MEDIUM`), and **NONE** risks across all 6 pillars. |
| **3. Milestone Snapshot** | `create-milestone` | Freezes an immutable historical snapshot (`MilestoneNumber: 1, 2, ...`) so teams can track risk reduction across iterations. |
| **4. Lens Upgrade** | `upgrade-lens-review` | Migrates an existing workload review to newer AWS Well-Architected Framework question versions without losing compatible answers. |
| **5. Start / Stop / Restart** | **N/A** | Not applicable to the WA Tool itself; lifecycle improvements apply to the *reviewed* workloads (e.g., EC2/ECS/RDS). |
| **6. Delete** | `delete-workload` | Permanently removes the workload review metadata, milestones, and notes. Idempotent via `ClientRequestToken`. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    WAT["AWS Well-Architected Tool"] -->|"Automated Resource Findings"| TA["AWS Trusted Advisor"]
    WAT -->|"Tag & Application Metadata"| APP["AWS Service Catalog AppRegistry"]
    IAC["AWS CloudFormation / CDK / Terraform"] -->|"Implements 6-Pillar Guardrails"| INFRA["Target VPC / ECS / RDS / S3 Workload"]
    INFRA -->|"Evaluated Against Best Practices"| WAT
    CW["Amazon CloudWatch & CloudTrail"] -->|"Telemetry & Audit Evidence"| OE_REL["Operational Excellence & Reliability Proofs"]
    ORG["AWS Organizations"] -->|"Consolidated Cross-Account Risk Reports"| WAT
```

### Integration 1: AWS Well-Architected Tool + AWS Trusted Advisor (Automated Risk Signal Discovery)
- **Source**: AWS Trusted Advisor (`checks` across Security, Cost, Fault Tolerance, Performance).
- **Destination**: AWS Well-Architected Tool Workload Review (`Resource` tab inside questions).
- **Purpose**: Automatically surfaces live account evidence (e.g., S3 open buckets, unencrypted EBS, underutilized EC2s, missing Multi-AZ) directly next to WA Tool best-practice questions.
- **Prerequisites**: Trusted Advisor discovery must be enabled in WA Tool **Settings**, and the Workload's **Account IDs** or **AppRegistry Application** must be mapped.
- **IAM Permissions**: `wellarchitected:UpdateGlobalSettings`, `trustedadvisor:DescribeChecks`, `trustedadvisor:DescribeCheckSummaries`, `support:DescribeTrustedAdvisorChecks`.
- **Console Steps**: Open **Well-Architected Tool -> Settings -> Trusted Advisor** -> Toggle **Enabled** -> Open Workload -> Choose **Properties -> Account IDs** -> Add `<ACCOUNT_ID>` -> Open any question to view **Trusted Advisor checks** status.
- **CLI Commands**:
  ```bash
  aws wellarchitected update-global-settings --region us-east-1 \
    --discovery-integration-status "ENABLED"
  ```
- **Troubleshooting**: If checks fail to populate, verify the account is not blocking `support:*` / `trustedadvisor:*` and check whether a Business/Enterprise Support plan is required for advanced checks.

### Integration 2: Well-Architected Framework -> IaC & Diagramming Toolchain (State Module 1 + WSC2024)
- **Source**: Architectural design decisions validated across all 6 pillars (diagrammed in Draw.io / AWS Console Architecture Designer).
- **Destination**: Deployed AWS stack (CloudFormation / CLI / Terraform).
- **Purpose**: Translates diagram layers (**Network**, **Compute**, **Data**, **Application**) into verified WSC2024 scoring properties:
  - **Network Layer** -> Non-overlapping CIDRs, Public/Private Subnets across `>= 2` AZs, VPC Flow Logs, S3/DynamoDB/ECR VPC Endpoints, NO `0.0.0.0/0` SSH (`22`).
  - **Compute Layer** -> ECS Fargate (`Tasks >= 2`, Container Insights, `awslogs`), VPC-bound Lambda with tags, AWS Batch for heavy jobs.
  - **Data Layer** -> S3 Versioning + SSE-S3/SSE-KMS + Lifecycle `30d -> STANDARD_IA`; RDS non-serverless + Deletion Protection + Backup Retention `14` days + Config logs; DynamoDB Encryption + Deletion Protection + Backup + `48h` TTL; SSM Parameter Store `Intelligent-Tiering`.
  - **Application/CI-CD Layer** -> CloudFront + WAF + ALB (Access Logs) + API Gateway (Active X-Ray + Tags) + CodePipeline (with Manual Approval stage) + GuardDuty (Enabled + Tagged + Finding Export).

### Integration 3: AWS Well-Architected Tool + AWS Organizations (Consolidated Governance)
- **Source**: Multiple workload reviews across Dev, Staging, and Prod accounts.
- **Destination**: Organization Management Account or Delegated Administrator WA Tool dashboard.
- **Purpose**: Aggregates HRIs/MRIs across accounts without manual spreadsheet tracking.
- **CLI Commands**:
  ```bash
  aws wellarchitected update-global-settings --region us-east-1 \
    --organization-sharing-status "ENABLED"
  ```

---

## 8. Security and Encryption

### Encryption & Data Protection
- **Encryption in Transit**: All AWS Well-Architected Tool Console sessions and `aws wellarchitected` CLI/API calls strictly enforce **HTTPS (TLS 1.2+)** authenticated via AWS SigV4.
- **Encryption at Rest**: Workload definitions, notes, custom lenses, and milestone reports are encrypted at rest by AWS. You can optionally enforce a **Customer-Managed AWS KMS Key (CMK)** on custom lenses or report exports stored in S3, and WA Tool supports KMS CMK configuration (`kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`).
- **Sensitive Data Hygiene**: Never paste database passwords, private SSH keys, or raw AWS access keys inside WA Tool `Notes` or `Description` fields—only reference resource ARNs/IDs and architectural decisions.

### IAM & Access Control
- Apply least privilege: grant engineers read-only access (`wellarchitected:Get*`, `List*`) for reviewing standards, and restrict `CreateWorkload`, `DeleteWorkload`, and `CreateLensShare` to designated architects.
- **Shared Responsibility Alignment (District M1 `A01`)**:
  - **AWS secures OF the cloud**: Physical data centers, hypervisors, network fabric, managed control planes.
  - **Customer secures IN the cloud**: IAM least privilege (`A17`), encryption at rest & in transit (`A18`), KMS centralized key rotation & key policies (`A19`), Identity Federation/SSO (`A20`), multi-account blast radius separation (`A26`), Security Groups + NACLs (`S1-21`), and CloudTrail org trail with integrity validation (`S1-22`).

### Security Checklist
- **[Mandatory]** Enforce encryption at rest (SSE-S3/KMS on S3, KMS on DynamoDB/EBS/RDS/Kinesis) AND encryption in transit (TLS 1.2+/HTTPS on CloudFront/ALB/API Gateway).
- **[Mandatory]** Never allow inbound SSH (port `22`) or unrestricted `0.0.0.0/0` on backend/database Security Groups; use **AWS Systems Manager Session Manager** instead.
- **[Mandatory]** Never disable S3 Block Public Access when serving via CloudFront—use **Origin Access Control (OAC)** (`S1-02`).
- **[Recommended]** Enable **Deletion Protection** on all stateful databases (Amazon RDS, Aurora, DynamoDB) and **S3 Versioning** on all artifact/asset buckets.
- **[Recommended]** Enable **Amazon GuardDuty** with S3 Finding Export + **AWS CloudTrail** log file integrity validation + **VPC Flow Logs**.
- **[Optional]** Enable AWS Trusted Advisor integration and KMS customer-managed key encryption for Well-Architected Tool review artifacts.
- **[Competition-Specific]** Include a **Manual Approval** stage in AWS CodePipeline (`0.50` marks/day in WSC2024 `C1`/`C2`) and attach **AWS WAF** in front of public APIs/ALBs (`2.00` marks in `C1`).

---

## 9. Monitoring

- **Well-Architected Tool Risk Tracking**: Monitor **HRI** (`HIGH` risk) and **MRI** (`MEDIUM` risk) trends across milestones (`list-milestones`, `get-milestone`). Every production workload should target **0 unresolved Security & Reliability HRIs**.
- **AWS CloudTrail Auditing**: Every `wellarchitected` control-plane action (`CreateWorkload`, `UpdateAnswer`, `CreateMilestone`, `DeleteWorkload`, `CreateLensShare`) is recorded in CloudTrail (`Event source = wellarchitected.amazonaws.com`).
- **Workload-Level Observability Mandates (District M1 `A13`, State `S1-06`, `S1-13`, `S1-17`, WSC2024)**:
  - **Metrics**: Amazon CloudWatch Metrics (`5XX` rate, RDS `ReplicaLag`, SQS `ApproximateAgeOfOldestMessage`, ECS `MemoryUtilization`/`CPUUtilization`).
  - **Logs**: VPC Flow Logs (`ALL`), ALB Access Logs, RDS Config/Audit Logs, ECS `awslogs` Task Definition logs, CloudWatch Container Insights.
  - **Tracing**: **AWS X-Ray Active Tracing** enabled on Amazon API Gateway and AWS Lambda (`E1`/`E2`).
  - **Actionable Alerts**: CloudWatch Alarms routed to **Amazon SNS** with runbook links, clear thresholds, and deduplication (`S1-06`).

---

## 10. Verification

1. **AWS Well-Architected Tool CLI Verification**:
   ```bash
   # Verify workload exists and check HRI/MRI risk breakdown
   aws wellarchitected list-workloads --region us-east-1 --output table
   aws wellarchitected get-lens-review --region us-east-1 \
     --workload-id "<WORKLOAD_ID>" \
     --lens-alias "wellarchitected" \
     --query "LensReview.RiskCounts"
   ```
2. **State-Level Module 1 Diagram Deliverable Pre-Submit Check**:
   - File format is **`SVG` or `PNG`** (high-resolution, crisp text).
   - Uses **official AWS Architecture Icons** (no generic squares/rectangles for AWS services).
   - Uses **official AWS service names** (`Amazon S3`, `Amazon EC2`, `Amazon RDS`, `Amazon VPC`, `AWS Lambda`).
   - Clearly separates **Network**, **Compute**, **Data**, and **Application** layers.
   - Displays **VPC**, **Public/Private Subnets**, **Security Groups**, **Availability Zones**, **Region (`us-east-1`)**, and **Environment**.
   - Accompanied by **Layer-wise explanation** (`1–2` lines per layer) and **Assumptions document**.
3. **WSC2024 All-6-Pillar Automated Readiness Check**:
   - Run the rapid verification commands in [COMPETITION_QUICK_REVISION.md](../COMPETITION_QUICK_REVISION.md) to verify S3/DDB/RDS/ECR/ECS/GuardDuty/VPC/WAF/CodePipeline flags before clock expiry.

---

## 11. Troubleshooting

### Case 1: High Number of Unanswered / False-Positive HRIs in WA Tool
- **Symptom**: `get-lens-review` shows `HIGH: 18` immediately after creating a workload.
- **Diagnosis**: Unanswered questions default to `UNANSWERED`, and selecting partial choices triggers default `HIGH` risks if mandatory security/reliability choices are unchecked.
- **Diagnostic Commands**:
  ```bash
  aws wellarchitected list-answers --region us-east-1 \
    --workload-id "<WORKLOAD_ID>" --lens-alias "wellarchitected" \
    --query "AnswerSummaries[?Risk=='HIGH'].{QID:QuestionId,Title:QuestionTitle}" --output table
  ```
- **Root Cause**: Incomplete review or missing best-practice selections (or question genuinely doesn't apply—e.g., edge caching for internal batch job).
- **Fix**: Review each `HIGH` question via `get-answer`, either implement the missing AWS control or mark genuinely irrelevant questions with `--is-applicable false --reason "NOT_APPLICABLE"`.
- **Verification**: Re-run `get-lens-review` and confirm `HIGH` count decreases to `0`.

### Case 2: State-Level Module 1 Diagram Loses Points Despite Valid Technical Design
- **Symptom**: Architecture solves the problem technically, but evaluators deduct formatting/specification marks.
- **Diagnosis**: Violated `State-Level-Module-1.pdf` explicit visual rules.
- **Root Cause**: Used generic names (`S3 bucket` instead of `Amazon S3`), omitted Region/Environment labels, missed Security Groups or Public/Private Subnet boundaries, or forgot the separate Layer-wise Explanation / Assumptions file.
- **Fix**: Audit the diagram against the 8-item instruction checklist in Section 2A before exporting `SVG`/`PNG`.
- **Verification**: Confirm every component box displays `Official AWS Name | Region | Environment | Function`.

### Case 3: WSC2024 Sustainability (`F1`/`F2`) & Cost (`A1`/`A2`) Marks Lost Despite Functional App
- **Symptom**: Cloud Raiser SRR is `100%`, yet Criterion A and Criterion F scores are low.
- **Diagnosis**: Ignored automated Well-Architected configuration checks unrelated to HTTP endpoint functionality.
- **Diagnostic Commands**:
  ```bash
  aws ssm describe-parameters --region us-east-1 --query "Parameters[*].{Name:Name,Tier:Tier}" --output table
  aws rds describe-db-instances --region us-east-1 --query "DBInstances[*].{ID:DBInstanceIdentifier,Retention:BackupRetentionPeriod}" --output table
  aws guardduty get-detector --region us-east-1 --detector-id "<DETECTOR_ID>" --query "{Status:Status,Tags:Tags}"
  ```
- **Root Cause**: RDS retention left at `7` days (needs `> 7`, e.g., `14`), SSM Parameter Store left at `Standard` instead of `Intelligent-Tiering`, S3/ECR lifecycle rules omitted, GuardDuty Finding Export disabled, or overprovisioned compute pushed `[CR] > 1.0`.
- **Fix**: Set RDS retention to `14` days, enable `Intelligent-Tiering` on Parameter Store, configure S3/ECR lifecycle policies, enable GuardDuty Finding Export to S3, and right-size compute.
- **Verification**: Re-check ScoreEvents in Cloud Raiser after automated polling cycle.

---

## 12. Cost and Cleanup

### Pricing Model
- **AWS Well-Architected Tool**: **$0.00** (Completely free—unlimited workloads, lenses, milestones, and PDF report exports).
- **Cost Value**: Using the framework saves substantial indirect spend by eliminating overprovisioning (`[CR] <= 1.0`), enforcing S3/ECR lifecycle policies, replacing expensive NAT Gateway data-processing charges with free S3/DynamoDB Gateway Endpoints, and enabling SSM Parameter Store Intelligent-Tiering.

### Cleanup
```bash
# Delete temporary WA Tool review workload (does NOT affect deployed infrastructure)
aws wellarchitected delete-workload --region us-east-1 \
  --workload-id "<WORKLOAD_ID>" \
  --client-request-token "$(powershell -Command '[guid]::NewGuid().ToString()')"
```

---

## 13. Competition Quick Notes

- **6 Pillars Mnemonic (`O-S-R-P-C-S`)**: **O**perational Excellence, **S**ecurity, **R**eliability, **P**erformance Efficiency, **C**ost Optimization, **S**ustainability.
- **State Module 1 Non-Negotiables**:
  1. Official AWS Architecture Icons (`Draw.io` / `Lucidchart` / `AWS Diagram Tool` / `Console Designer`).
  2. Official Names (`Amazon S3`, NOT `S3 bucket`).
  3. 4 Layers separated (**Network**, **Compute**, **Data**, **Application**).
  4. Show **VPC**, **AZs**, **Public/Private Subnets**, **Security Groups**, **Region**, **Environment**, **Function**.
  5. Export **`SVG` or `PNG`** + **Layer-wise explanation (`1–2` lines/layer)** + **Assumptions document**.
- **WSC2024 Criteria A–F Quick Memory Map**:
  - **A (Cost, 8m)**: S3/ECR Lifecycle, API GW & Lambda tags, AWS Batch, ECS Fargate, `[CR] <= 1.0`.
  - **B (Ops, 22m)**: Tags (`VPC`, `DDB`, `GuardDuty`, `Kinesis Analytics`), S3 Versioning, ECR Immutable + Endpoint, S3/DDB Endpoints, EventBridge Scheduler, CodePipeline/Build/Deploy, ALB Logs.
  - **C (Sec, 22m)**: Encryption (`S3`, `DDB`, `Kinesis`), Deletion Protection (`RDS`, `DDB`), WAF, ECR Policy, Manual Approval, GuardDuty, NO SSH 22 & NO `0.0.0.0/0` SG inbound.
  - **D (Rel, 19m)**: VPC Flow Logs, RDS Logs, DDB Backup + Deletion Protection, CW Alarm, ECS Container Insights + `awslogs` + ASG `>= 2` tasks, `SRR >= 90%`.
  - **E (Perf, 11m)**: API GW X-Ray, CloudFront, ALB, Kinesis Stream (`1` shard) + Analytics, DDB Capacity Mode + `48h` TTL.
  - **F (Sus, 10m)**: SSM Parameter Store `Intelligent-Tiering`, RDS Retention `> 7` days (`14`), S3 Lifecycle, ECS Fargate, GuardDuty Finding Export.

---

## 14. Official References

- [AWS Well-Architected Framework Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Well-Architected Tool User Guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html)
- [AWS Well-Architected Tool API Reference](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/Welcome.html)
- [AWS CLI v2 Reference — `wellarchitected`](https://docs.aws.amazon.com/cli/latest/reference/wellarchitected/index.html)
- [AWS Architecture Icons Official Library](https://aws.amazon.com/architecture/icons/)
- Related Handbook Guides: [AWS Pricing Calculator](./aws-pricing-calculator.md) | [AWS Billing and Cost Explorer](./aws-billing-and-cost-explorer.md) | [Competition Analysis & Strategy](../13-Competition-Problems/00-Competition-Analysis-and-Strategy.md)
