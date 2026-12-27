# AWS Pricing Calculator

## 1. Introduction

**AWS Pricing Calculator** is a pre-deployment cost estimation and workload modeling service available both publicly at `https://calculator.aws` and natively inside the **AWS Billing and Cost Management Console** (`Pricing Calculator`). It allows architects to estimate monthly and 12-month Total Cost of Ownership (TCO) for planned AWS architectures across compute, containers, databases, storage, networking, and data transfer **before** deploying resources. For programmatic pricing lookup, it pairs with the **AWS Price List Query API** (`aws pricing`) hosted in `us-east-1`.

### Purpose and Real-World Examples
- **Cloud CapEx-to-OpEx Financial Modeling (IndiaSkills 2025 District M1 `A03`)**: Instead of purchasing upfront on-premises servers (Capital Expense / CapEx), organizations use AWS Pricing Calculator to model pay-as-you-go Operating Expense (OpEx) aligned with actual elastic scaling decisions (`A03`) and compare On-Demand vs. Compute Savings Plans or Reserved Instances.
- **Network Egress & Replication Cost Planning (IndiaSkills 2025 District M1 `A10`)**: Because data ingress into AWS is generally `$0.00/GB` while **data egress out to the internet or across Regions/AZs incurs per-GB charges**, architects model egress traffic (`Data Transfer Out`), CloudFront caching ratios, and NAT Gateway byte processing beforehand so replication/backups don't blow budgets (`A10`).
- **WorldSkills 2024 TP53 Cost Ratio (`[CR]`) Optimization**: Both Day 1 (`A1`) and Day 2 (`A2`) award **2.00 marks each** (`4.00` total) strictly based on your solution's **Cost Ratio `[CR]`** against the recommended reference deployment:
  - `0.2 <= [CR] <= 1.0`: **Full `2.00` marks**
  - `1.0 < [CR] <= 2.0`: **Half `1.00` mark** (`-1.00`)
  - `2.0 < [CR] <= 3.0`: **Quarter `0.50` marks** (`-1.50`)
  - `[CR] > 3.0`: **`0.00` marks** (`-2.00`)
  - Overprovisioning EC2/RDS/Redshift, deploying redundant NAT Gateways where VPC Endpoints suffice, or sizing ECS Fargate excessively pushes `[CR] > 1.0` and directly loses competition marks.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| **No AWS account required** for public `calculator.aws` estimates; completely free | **Estimates are static assumptions** — does not monitor live running spend (use [AWS Billing and Cost Explorer](./aws-billing-and-cost-explorer.md) for live spend) |
| **Granular component pricing** covering EC2, ECS Fargate, RDS, S3, NAT Gateway, and Data Transfer | **No direct CLI to create `calculator.aws` shareable estimates** — CLI uses `aws pricing` (Price List API) for raw unit rates |
| **In-console Workload & Bill Estimates** can import historical Cost Explorer usage & account discounts (EDP/PPA/Savings Plans) | **Easy to forget hidden charges** (cross-AZ data transfer, NAT Gateway `$0.045/GB`, EBS snapshot storage, ALB LCU charges) if not manually added |
| **Shareable Estimate Links & CSV/JSON Exports** simplify stakeholder review and architecture assumptions docs | **Tiered/burst workloads** require realistic duty-cycle percentages (`hours/day`, `% utilized`) rather than naive 100% assumptions |

### When to Use vs. When NOT to Use
- **Use AWS Pricing Calculator when**: sizing greenfield workloads before `terraform apply` or Console provisioning, comparing Serverless (Lambda/Fargate) vs. EC2/RDS TCO, or validating `[CR] <= 1.0` in competitions.
- **Do NOT use AWS Pricing Calculator when**: you need **actual historical spending, unblended invoice breakdowns, or budget overrun alerts** (use **AWS Cost Explorer**, **AWS Budgets**, and **Cost Anomaly Detection**).

---

## 2. Architecture

AWS Pricing Calculator connects **two complementary estimation paths**—the public/in-console interactive web engine and the programmatic **AWS Price List Query API** (`pricing.us-east-1.amazonaws.com`).

```mermaid
flowchart TD
    Architect["Solutions Architect / Competitor"] -->|"Interactive Modeling"| WEB["Public AWS Pricing Calculator (calculator.aws)"]
    Architect -->|"Account-Specific Discounts & History"| CON["In-Console Pricing Calculator (Billing & Cost Management)"]
    Architect -->|"Automated Rate Extraction"| CLI["AWS CLI v2 (aws pricing --region us-east-1)"]

    WEB -->|"Queries Catalog Rates"| PL["AWS Price List Catalog Engine"]
    CON -->|"Queries Account Rate Card + Usage"| CE["AWS Cost Explorer Historical Usage"]
    CLI -->|"describe-services / get-products"| PL

    subgraph CostDrivers["Competition Workload Cost Drivers (us-east-1)"]
        EC2["Amazon EC2 + EBS gp3"]
        ECS["Amazon ECS on Fargate (vCPU + RAM)"]
        RDS["Amazon RDS / Aurora (Instance + Multi-AZ + Storage)"]
        S3["Amazon S3 (Storage + Requests + Lifecycle)"]
        NAT["NAT Gateway ($0.045/hr + $0.045/GB)"]
        EGRESS["Data Transfer Out ($0.09/GB Internet / $0.01/GB Cross-AZ)"]
    end

    WEB -->|"Sums Monthly & 12-Month TCO"| CostDrivers
    WEB -->|"Generates"| OUT["Shareable URL + CSV / JSON Export"]
    CLI -->|"Feeds Right-Sizing Formula"| CR["WSC2024 Cost Ratio Check (0.2 <= CR <= 1.0)"]
```

### Internal Mechanics & Pricing Dimensions
1. **Service Offer Catalog**: AWS publishes machine-readable SKU rate cards per Region (`US East (N. Virginia)` = `us-east-1`) containing `OnDemand`, `Reserved`, and usage-tier dimensions (`Hrs`, `GB-Mo`, `Requests`, `LCU-Hrs`, `DataTransfer-Out-Bytes`).
2. **Public Calculator (`calculator.aws`)**: Stateless client-assisted estimator that creates an encrypted shareable estimate snapshot stored by AWS (`calculator.aws/#/estimate?id=...`) without requiring IAM credentials.
3. **In-Console Pricing Calculator**: Available inside **AWS Billing and Cost Management**, supporting **Workload Estimates** (new architectures) and **Bill Estimates** (modeling how Savings Plans, RIs, or usage changes impact your actual upcoming AWS invoice).
4. **Price List Query API (`aws pricing`)**: Programmatic endpoint hosted in **`us-east-1`** and **`ap-south-1`** (`api.pricing.us-east-1.amazonaws.com`) exposing raw SKU JSON records for automated cost calculation scripts.

---

## 3. Prerequisites

- **For Public `calculator.aws`**: Any modern browser; no AWS account or IAM permissions required.
- **For In-Console Pricing Calculator**:
  - Valid AWS account (`us-east-1` billing console).
  - IAM permissions: `bcm-pricing-calculator:*` (or `AWSPricingCalculatorFullAccess` / `ReadOnlyAccess`) plus `ce:GetCostAndUsage` if importing Cost Explorer baseline usage.
- **For AWS CLI v2 `aws pricing`**:
  - AWS CLI v2 configured with valid credentials (`LabRole`, `HengHaTeamRole`, or IAM role with `pricing:DescribeServices`, `pricing:GetAttributeValues`, `pricing:GetProducts`).
  - **Mandatory Endpoint Region**: Always pass **`--region us-east-1`** (or `ap-south-1`); calling `aws pricing` against other regions fails with endpoint resolution errors!
- **Workload Inputs Ready**: Instance counts, vCPU/RAM targets, daily runtime hours, RDS engine/AZ count, S3 storage GB + lifecycle tiering, NAT Gateway hours/GB, and estimated monthly outbound egress GB (`A10`).

---

## 4. AWS Console: Complete Implementation

### Estimating a Competition-Compliant Multi-Tier Architecture (`us-east-1`)

1. **Launch AWS Pricing Calculator**:
   - Open `https://calculator.aws` (or in AWS Console search **`Billing and Cost Management`** -> left sidebar **`Pricing Calculator`**).
   - Click **Create estimate**.
2. **Select Region**:
   - Under **Location type**, select **Region** -> **`US East (N. Virginia) us-east-1`**. *(Why: `us-east-1` typically offers the lowest On-Demand rates and is strictly mandated for Odisha State & WSC2024 competitions.)*
3. **Add Service 1 — Amazon EC2 (Right-Sized App / Bastion Replacement Check)**:
   - Search **`Amazon EC2`** -> Click **Configure**.
   - **Tenancy**: `Shared Instances`.
   - **Operating System**: `Linux`.
   - **Workloads**: Choose `Constant usage`, **Number of instances**: `1` (or `2` across AZs if HA web tier).
   - **Instance type**: Select **`t3.micro`** (`2 vCPU, 1 GiB`) or **`t3.small`** (`2 vCPU, 2 GiB`) — **avoid `m5.2xlarge` unless CPU/RAM metrics justify it** (`[CR] <= 1.0`).
   - **Pricing strategy**: `On-Demand` (realistic for short-lived competition/dev stacks; check `Compute Savings Plans` for 1-yr steady-state production).
   - **Amazon EBS**: `General Purpose SSD (gp3)`, `20 GB`, default `3,000` IOPS / `125` MB/s (free baseline on `gp3`!).
   - Click **Save and add service**.
4. **Add Service 2 — Amazon ECS on AWS Fargate (WSC2024 Day 2 Target)**:
   - Search **`AWS Fargate`** -> Click **Configure**.
   - **Platform**: `Linux/x86_64`.
   - **Number of tasks**: `2` (`Tasks >= 2` required by WSC2024 `D2` AutoScaling!).
   - **Average duration**: `24 hours/day` (`730 hours/month` for continuous web service; or exact hours for scheduled batch).
   - **vCPU**: `0.25 vCPU` (or `0.5 vCPU`) | **Memory**: `0.5 GB` (or `1 GB`).
   - **Ephemeral storage**: `20 GB` (first `20 GB` per task is included free!).
   - Click **Save and add service**.
5. **Add Service 3 — Amazon RDS for PostgreSQL (Non-Serverless)**:
   - Search **`Amazon RDS for PostgreSQL`** -> Click **Configure**.
   - **Number of nodes**: `1`.
   - **Instance**: **`db.t3.micro`** (`2 vCPU, 1 GiB`) or **`db.t4g.micro`**.
   - **Deployment option**: `Single-AZ` (for lowest `[CR]` when Multi-AZ isn't required) or `Multi-AZ` (when production HA is specified in `S1-01`).
   - **Storage**: `gp3`, `20 GB`.
   - **Additional backup storage**: Keep within `20 GB` (AWS includes backup storage up to 100% of provisioned DB storage free; set retention `14` days for `F1`/`F2`).
   - Click **Save and add service**.
6. **Add Service 4 — Amazon S3 (With 30-Day Lifecycle Optimization)**:
   - Search **`Amazon S3`** -> Click **Configure**.
   - **S3 Standard storage**: `10 GB` per month.
   - **PUT/COPY/POST/LIST requests**: `10,000` | **GET/SELECT requests**: `100,000`.
   - Also add **S3 Standard-Infrequent Access** (`50 GB`) to model the **30-day lifecycle transition** (`assets/` -> `STANDARD_IA`, cutting cold storage cost ~46%!).
   - Click **Save and add service**.
7. **Add Service 5 — Amazon VPC NAT Gateway & Data Transfer (Egress Trap Check!)**:
   - Search **`Amazon Virtual Private Cloud (Amazon VPC)`** -> Click **Configure**.
   - **Number of NAT Gateways**: `1` (or `0` if using purely public subnets / VPC Endpoints!) — notice **each NAT Gateway costs `$0.045/hr` (~`$32.85/mo`) BEFORE processing a single byte!**
   - **Data processed per NAT Gateway**: `10 GB` (`$0.045/GB`). Notice adding **S3 & DynamoDB Gateway Endpoints (`$0.00`)** zeroes out NAT GB processing fees for S3/DDB traffic!
   - Search **`Data Transfer`** -> Click **Configure**:
     - **Inbound Data Transfer**: Internet (`0.00/GB`).
     - **Outbound Data Transfer (Egress, District M1 `A10`)**: Enter expected monthly GB (e.g., `200 GB` to `Internet` vs `Amazon CloudFront`, where CloudFront has `1 TB` free tier/month vs direct EC2/S3 `100 GB` free tier then `$0.09/GB`).
     - **Intra-Region Data Transfer**: Enter cross-AZ traffic GB (`$0.01/GB` in each direction = `$0.02/GB` round-trip across AZs!).
   - Click **View summary**.
8. **Review & Export**:
   - Click **Export -> CSV** or **Share** to generate a persistent link for documentation and architecture sign-off.

---

## 5. AWS CLI: Complete Implementation

Because `calculator.aws` estimates are constructed in the Web/Console UI, the **AWS CLI v2 `aws pricing`** namespace (`Price List Query API`) is used to fetch authoritative SKU rates in `us-east-1`, compare instance families programmatically, and prevent `[CR] > 1.0` overprovisioning.

### Step 1: Verify Available Service Codes & Attributes (`us-east-1` Required)
```bash
# 1. Confirm CLI identity and list AWS pricing service codes
aws sts get-caller-identity --region us-east-1

aws pricing describe-services \
  --region us-east-1 \
  --query "Services[*].ServiceCode" \
  --output table
```
- **Parameters**:
  - `--region us-east-1`: **Mandatory** (Price List API is only available in `us-east-1` and `ap-south-1`).
- **Expected output**: Table listing `AmazonEC2`, `AmazonECS`, `AmazonRDS`, `AmazonS3`, `AmazonVPC`, `AWSLambda`, etc.

```bash
# 2. Inspect valid filter attributes for AmazonEC2
aws pricing describe-services \
  --region us-east-1 \
  --service-code "AmazonEC2" \
  --query "Services[0].AttributeNames" \
  --output json
```
- **Capture**: Confirm exact attribute names (`location`, `instanceType`, `operatingSystem`, `tenancy`, `preInstalledSw`, `capacitystatus`, `productFamily`).

### Step 2: Query On-Demand EC2 & NAT Gateway Rates in `US East (N. Virginia)`
```bash
# Query t3.micro Linux Shared On-Demand hourly rate in us-east-1
aws pricing get-products \
  --region us-east-1 \
  --service-code "AmazonEC2" \
  --filters \
    "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" \
    "Type=TERM_MATCH,Field=instanceType,Value=t3.micro" \
    "Type=TERM_MATCH,Field=operatingSystem,Value=Linux" \
    "Type=TERM_MATCH,Field=tenancy,Value=Shared" \
    "Type=TERM_MATCH,Field=preInstalledSw,Value=NA" \
    "Type=TERM_MATCH,Field=capacitystatus,Value=Used" \
  --format-version "aws_v1" \
  --max-items 1 \
  --output json
```
- **Parameters**:
  - `--service-code "AmazonEC2"`: Target EC2 catalog (includes EBS and NAT Gateway SKUs too!).
  - `--filters`: Exact `TERM_MATCH` key-value pairs; note **`location`** must be the human-readable string `"US East (N. Virginia)"`, NOT `"us-east-1"`.
  - `--format-version "aws_v1"`: Standard JSON price schema.
- **Expected output (excerpt inside `PriceList[0]` JSON string)**:
  - Shows `"pricePerUnit": {"USD": "0.0104000000"}` (`$0.0104/hr` ≈ `$7.59/month` for `t3.micro` vs `$0.384/hr` ≈ `$280.32/month` for `m5.2xlarge` — a **37x** Cost Ratio impact!).

```bash
# Query NAT Gateway hourly and per-GB processing price in us-east-1
aws pricing get-products \
  --region us-east-1 \
  --service-code "AmazonEC2" \
  --filters \
    "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" \
    "Type=TERM_MATCH,Field=productFamily,Value=NAT Gateway" \
  --output json
```
- **Expected rates inside `PriceList`**:
  - `NatGateway-Hours`: `$0.045/hour` (`$32.85/month` per NAT Gateway).
  - `NatGateway-Bytes`: `$0.045/GB` processed.

### Step 3: Query ECS Fargate, RDS PostgreSQL, and S3 Unit Prices
```bash
# 1. Amazon ECS Fargate vCPU & Memory rates in us-east-1
aws pricing get-products \
  --region us-east-1 \
  --service-code "AmazonECS" \
  --filters \
    "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" \
  --max-items 5 \
  --output json

# 2. Amazon RDS PostgreSQL db.t3.micro Single-AZ rate in us-east-1
aws pricing get-products \
  --region us-east-1 \
  --service-code "AmazonRDS" \
  --filters \
    "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" \
    "Type=TERM_MATCH,Field=databaseEngine,Value=PostgreSQL" \
    "Type=TERM_MATCH,Field=instanceType,Value=db.t3.micro" \
    "Type=TERM_MATCH,Field=deploymentOption,Value=Single-AZ" \
  --max-items 1 \
  --output json

# 3. Amazon S3 Storage rates (Standard vs Standard-IA) in us-east-1
aws pricing get-products \
  --region us-east-1 \
  --service-code "AmazonS3" \
  --filters \
    "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" \
    "Type=TERM_MATCH,Field=productFamily,Value=Storage" \
  --max-items 5 \
  --output json
```
- **Capture**: Parse `PriceList[]` JSON strings to inspect `terms.OnDemand.*.priceDimensions.*.pricePerUnit.USD` and `unit` (`Hrs`, `GB-Mo`, `vCPU-Hours`, `GB-Hours`).

### Step 4: Parse Hourly Prices Cleanly in PowerShell (Offline-Ready Cost Ratio Helper)
```powershell
# Extract exact USD On-Demand rate for t3.micro vs m5.xlarge in PowerShell
foreach ($itype in @("t3.micro", "t3.small", "m5.large", "m5.xlarge")) {
  $raw = aws pricing get-products --region us-east-1 --service-code AmazonEC2 `
    --filters "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" `
              "Type=TERM_MATCH,Field=instanceType,Value=$itype" `
              "Type=TERM_MATCH,Field=operatingSystem,Value=Linux" `
              "Type=TERM_MATCH,Field=tenancy,Value=Shared" `
              "Type=TERM_MATCH,Field=preInstalledSw,Value=NA" `
              "Type=TERM_MATCH,Field=capacitystatus,Value=Used" `
    --max-items 1 --output json | ConvertFrom-Json
  $sku = $raw.PriceList[0] | ConvertFrom-Json
  $term = ($sku.terms.OnDemand.PSObject.Properties | Select-Object -First 1).Value
  $dim = ($term.priceDimensions.PSObject.Properties | Select-Object -First 1).Value
  [PSCustomObject]@{
    InstanceType = $itype
    HourlyUSD    = [decimal]$dim.pricePerUnit.USD
    Monthly730h  = [math]::Round(([decimal]$dim.pricePerUnit.USD * 730), 2)
  }
} | Format-Table -AutoSize
```

### Step 5: Query Egress Data Transfer Prices (`AWSDataTransfer`)
```bash
# Query Internet Outbound Data Transfer (Egress) pricing from us-east-1
aws pricing get-products \
  --region us-east-1 \
  --service-code "AWSDataTransfer" \
  --filters \
    "Type=TERM_MATCH,Field=fromLocation,Value=US East (N. Virginia)" \
    "Type=TERM_MATCH,Field=transferType,Value=AWS Outbound" \
  --max-items 3 \
  --output json
```

### Step 6: Cleanup
`aws pricing` performs **read-only catalog queries**—it creates zero persistent AWS resources, so no resource deletion is required. Delete local temporary `.csv`/`.json` estimate exports when finished.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: AWS Pricing Calculator and the AWS Price List Query API are **stateless planning and catalog tools** (not deployed runtime services with instances or billing meters).

| Lifecycle Stage | Action | Behavior & Operational Notes |
|---|---|---|
| **1. Access / Enable** | Open `calculator.aws` or Billing Console (`Pricing Calculator`) | Public web tool works immediately. In-console Pricing Calculator requires IAM Billing access enabled on the account. |
| **2. Configure & Model** | Add services, regions (`us-east-1`), sizing, utilization `%`, and Data Transfer | Captures unit assumptions and calculates monthly + 12-month costs dynamically. |
| **3. Share / Export** | Generate Share Link / CSV / JSON | Public estimates produce an immutable URL snapshot (`calculator.aws/#/estimate?id=...`). Editing creates a new snapshot URL rather than mutating the original shared link. |
| **4. Re-Estimate (Optimize)** | Clone & right-size (`t3.small` -> `t3.micro`, add S3 Lifecycle, replace NAT egress with VPC Endpoints) | Validates whether optimized architecture achieves target `[CR] <= 1.0`. |
| **5. Start / Stop / Restart** | **N/A** | No servers or agents run. Cost savings come from applying start/stop schedules or right-sizing on the *modeled* EC2/RDS/ECS resources. |
| **6. Retire / Delete** | Delete in-console estimate or discard share URL | In-console Workload/Bill Estimates can be deleted from the Pricing Calculator dashboard; public share links incur `$0.00` and simply age out or remain unused. |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    CALC["AWS Pricing Calculator (Pre-Deploy)"] -->|"Target Monthly Budget"| BUD["AWS Budgets (Threshold Alerts)"]
    CE["AWS Cost Explorer (Historical Usage)"] -->|"Import Baseline Usage + Rate Card"| CON_CALC["In-Console Pricing Calculator (Bill Estimate)"]
    CALC -->|"Identifies High NAT / Egress Costs"| VPCE["VPC Gateway Endpoints (S3 / DynamoDB = $0.00/GB)"]
    CALC -->|"Models Edge Caching Savings"| CF["Amazon CloudFront (1 TB Free Outbound + Lower Egress)"]
    CALC -->|"Models Cold Storage Savings"| S3LC["S3 Lifecycle (Standard -> Standard-IA 30d)"]
```

### Integration 1: AWS Pricing Calculator + Amazon VPC Endpoints & CloudFront (Eliminating Egress & NAT Traps)
- **Source**: Cost driver modeling in AWS Pricing Calculator (`NAT Gateway` + `Data Transfer Out`).
- **Destination**: [VPC Endpoints](../02-Networking/vpc-endpoints.md) (`com.amazonaws.us-east-1.s3` & `.dynamodb`) and Amazon CloudFront.
- **Purpose**: **District M1 `A10`** and **WSC2024 `[CR]`** highlight that routing S3/DynamoDB traffic via a NAT Gateway costs `$0.045/GB` plus `$0.045/hr`, and serving heavy media straight from S3/EC2 costs `$0.09/GB` egress. Modeling alternatives in Pricing Calculator proves **S3/DynamoDB Gateway Endpoints cost `$0.00/hr` and `$0.00/GB`**, and CloudFront includes `1 TB/month` free internet data transfer out!
- **Network Connectivity / Ports**: TCP `443` via Private Subnet Route Table prefix lists (`pl-xxxx -> vpce-xxxx`) instead of `0.0.0.0/0 -> nat-xxxx`.
- **Verification**: Compare Pricing Calculator **NAT Gateway GB processed** before and after placing S3/DynamoDB Gateway Endpoints on private route tables.

### Integration 2: AWS Cost Explorer -> In-Console AWS Pricing Calculator (Workload & Bill Estimation)
- **Source**: Historical 30-day usage in [AWS Cost Explorer](./aws-billing-and-cost-explorer.md).
- **Destination**: In-Console Pricing Calculator **Bill Estimate** / **Workload Estimate**.
- **Purpose**: Avoids guesswork by importing real account utilization, Reserved Instances, and Savings Plans coverage to model what an upcoming architecture change (e.g., migrating EC2 to ECS Fargate) will cost on the actual bill.
- **Prerequisites**: Cost Explorer enabled (wait up to 24 hours after initial account activation); IAM permissions `bcm-pricing-calculator:*` and `ce:GetCostAndUsage`.
- **Console Steps**: Open **Billing and Cost Management -> Pricing Calculator -> Bill estimates -> Create bill estimate** -> Choose **Import historical usage** -> Add planned workload modifications -> **Calculate**.

### Integration 3: AWS Pricing Calculator -> AWS Budgets (Cost Guardrail Enforcement)
- **Source**: Finalized Pricing Calculator monthly USD estimate (`$X/month`).
- **Destination**: **AWS Budgets** (`aws budgets create-budget`).
- **Purpose**: Turns a static pre-deployment estimate into a live automated alarm when actual or forecasted monthly spend exceeds `80%` or `100%` of the estimated `$X`.
- **Testing**: Trigger a test SNS notification or compare Cost Explorer month-to-date spend against the budget threshold derived from the Pricing Calculator CSV.

---

## 8. Security and Encryption

### Data Security & Confidentiality
- **Encryption in Transit**: Both `https://calculator.aws` and `https://api.pricing.us-east-1.amazonaws.com` strictly enforce **HTTPS (TLS 1.2+)**.
- **Public Shareable Links Caution**: Public estimates created at `calculator.aws` generate **unauthenticated shareable URLs** (`calculator.aws/#/estimate?id=<hash>`). Anyone holding the URL can read the estimate title, notes, and service quantities!
- **In-Console Pricing Calculator Privacy**: Estimates created inside **Billing and Cost Management -> Pricing Calculator** stay scoped to your AWS account, encrypted at rest with AWS-managed encryption, and protected by IAM policies (`bcm-pricing-calculator:*`) and AWS Organizations account boundaries.
- **IAM Least Privilege**: Grant read-only price lookup (`pricing:DescribeServices`, `pricing:GetAttributeValues`, `pricing:GetProducts`) broadly to engineers so they right-size early, while restricting billing-rate-card / Bill Estimate visibility (`bcm-pricing-calculator:*`) to authorized FinOps/team leads (note that negotiated Enterprise Discount Programs [EDP] reveal confidential contract rates).

### Security Checklist
- **[Mandatory]** Never put internal IP addresses, account IDs, secrets, credentials, or sensitive business project names inside **public `calculator.aws` shareable estimate names or notes**.
- **[Mandatory]** Always connect over **HTTPS** (`https://calculator.aws` and `--region us-east-1` TLS CLI calls).
- **[Recommended]** Use the **In-Console Pricing Calculator** (rather than public `calculator.aws`) when modeling sensitive production workloads or private account discounts.
- **[Recommended]** Restrict `bcm-pricing-calculator:*` permissions using IAM least privilege and audit API access via **AWS CloudTrail**.
- **[Optional]** Export estimate CSV/JSON artifacts into an **encrypted (`SSE-S3`/`SSE-KMS`) private S3 bucket** with **Block Public Access ON** for architecture governance archives.
- **[Competition-Specific]** Never assume a cheaper estimate justifies disabling security controls—**S3 Encryption, DynamoDB Encryption, RDS Deletion Protection, WAF, and GuardDuty** are all explicitly scored in WSC2024 Criteria `C` and `F` (`22+` marks) and cost almost nothing (`$0`–`$2`). Optimize `[CR]` by right-sizing **compute/NAT/Redshift**, NOT by deleting security!

---

## 9. Monitoring

Because AWS Pricing Calculator is a pre-deployment estimator, monitoring shifts from the estimator itself to **tracking modeled assumptions against live reality**:
- **Baseline Variance Tracking**: Compare Pricing Calculator's monthly estimate (split by `EC2`, `ECS`, `RDS`, `S3`, `NAT Gateway`, `Data Transfer`) weekly against **AWS Cost Explorer** actuals.
- **CloudTrail Auditing**: In-console Pricing Calculator actions (`bcm-pricing-calculator:*`) are logged in **AWS CloudTrail** under `Event source = bcm-pricing-calculator.amazonaws.com`.
- **Key Metrics to Watch After Deployment**:
  - **EC2/ECS CPU & Memory Utilization** (CloudWatch): If average CPU `< 10%` over hours, you overprovisioned (`[CR] > 1.0`) — downsize!
  - **NAT Gateway `BytesOutToDestination` / `BytesInFromSource`** (CloudWatch `AWS/NATGateway`): High GB counts signal missing S3/DynamoDB Gateway Endpoints or chatty external pulls.
  - **S3 `BucketSizeBytes` by `StorageType`** (CloudWatch `AWS/S3`): Confirms lifecycle policies actually shifted objects out of `Standard` into `StandardIA`.

---

## 10. Verification

1. **Estimate Completeness Verification (Console / CSV Export)**:
   - Open your Pricing Calculator **Summary** view and confirm ALL 6 architectural layers are represented:
     1. Compute (`EC2` / `Lambda` / `ECS Fargate`)
     2. Database (`RDS` / `DynamoDB`)
     3. Storage (`S3` + `EBS`)
     4. Networking (`NAT Gateway` + `ALB` + `VPC Endpoints`)
     5. Data Transfer (`Internet Egress` + `Cross-AZ Transfer`)
     6. Security/Observability (`CloudWatch Logs`, `WAF`, `GuardDuty`)
   - Verify **Region** on every line item says **`US East (N. Virginia)`**.
2. **CLI Verification (`aws pricing` Endpoint & SKU Check)**:
   ```bash
   # Verify live Price List API connectivity in us-east-1
   aws pricing describe-services --region us-east-1 --service-code "AmazonECS" --output json
   ```
   - **Expected Output**: JSON containing `"ServiceCode": "AmazonECS"` and `"AttributeNames": [...]`.
   - **Failure Indicator**: `EndpointConnectionError` if `--region` is omitted or set to an unsupported pricing API region (like `us-west-2` or `eu-west-1`).

---

## 11. Troubleshooting

### Case 1: WSC2024 Cost Ratio `[CR] > 1.0` Penalty Despite Minimal EC2 Count
- **Symptom**: Cloud Raiser ScoreEvents deduct `1.00` or `2.00` marks on Cost Ratio (`[CR] > 1.0` or `> 3.0`), even though you only launched 1–2 EC2 instances.
- **Diagnosis**: Hidden hourly/fixed-cost infrastructure (NAT Gateways per AZ, oversized RDS/Redshift nodes, provisioned Kinesis shards > 1, idle ALBs, or oversized Fargate vCPU/RAM) inflated hourly burn relative to the reference baseline.
- **Diagnostic Commands**:
  ```bash
  # Audit high-cost running resources in us-east-1 immediately
  aws ec2 describe-nat-gateways --region us-east-1 --filter "Name=state,Values=available" --query "NatGateways[*].{Id:NatGatewayId,Subnet:SubnetId}" --output table
  aws rds describe-db-instances --region us-east-1 --query "DBInstances[*].{ID:DBInstanceIdentifier,Class:DBInstanceClass,MultiAZ:MultiAZ}" --output table
  aws redshift describe-clusters --region us-east-1 --query "Clusters[*].{ID:ClusterIdentifier,NodeType:NodeType,Nodes:NumberOfNodes}" --output table
  aws ecs list-tasks --region us-east-1 --cluster <CLUSTER_NAME>
  ```
- **Root Cause**: E.g., deployed 3 NAT Gateways (`$98.55/mo`), `db.m5.large` instead of `db.t3.micro`, or `dc2.large` multi-node Redshift instead of single-node when traffic didn't need it.
- **Fix**: Replace NAT Gateways for S3/DDB/ECR with VPC Endpoints (or consolidate to 1 NAT GW if egress is needed), right-size RDS/EC2 to `t3.micro`/`t3.small`, keep Kinesis Data Stream at `1` shard (`E2`), and right-size ECS Fargate tasks (`0.25–0.5 vCPU`).
- **Verification**: Recalculate hourly burn via `aws pricing` and confirm Cloud Raiser Cost Ratio returns `0.2 <= [CR] <= 1.0`.

### Case 2: `aws pricing get-products` Fails with `EndpointConnectionError`
- **Symptom**: Running `aws pricing get-products --region eu-west-1` or omitting `--region` hangs or fails to connect.
- **Diagnosis**: AWS Price List Query API is only deployed in **`us-east-1`** and **`ap-south-1`**.
- **Diagnostic Commands**:
  ```bash
  aws configure get region
  ```
- **Root Cause**: Local CLI profile defaults to a Region where `api.pricing.<region>.amazonaws.com` does not exist.
- **Fix**: Always specify `--region us-east-1` on `aws pricing` commands (and pass `--filters "Type=TERM_MATCH,Field=location,Value=..."` for whichever target deployment Region you want to price!).
- **Verification**: `aws pricing describe-services --region us-east-1 --max-items 1` returns HTTP 200 JSON immediately.

### Case 3: `aws pricing get-products` Returns Empty `"PriceList": []`
- **Symptom**: Command succeeds with exit code `0`, but `"PriceList": []` is empty.
- **Diagnosis**: One or more `--filters` attribute values do not match AWS's exact catalog string.
- **Diagnostic Commands**:
  ```bash
  # Discover exact valid values for the 'location' or 'deploymentOption' attribute
  aws pricing get-attribute-values --region us-east-1 \
    --service-code "AmazonRDS" --attribute-name "location" --max-items 25
  ```
- **Root Cause**: Passed `"Value=us-east-1"` instead of `"Value=US East (N. Virginia)"`, or omitted `preInstalledSw=NA` / `capacitystatus=Used` on EC2 queries (which returns multiple irrelevant SKUs or misses exact match).
- **Fix**: Use `get-attribute-values` to fetch exact strings (`"US East (N. Virginia)"`, `"PostgreSQL"`, `"Single-AZ"`).
- **Verification**: `PriceList` returns non-empty JSON SKU record(s).

### Case 4: Real AWS Bill Exceeds Pricing Calculator Estimate by >30%
- **Symptom**: Month-end Cost Explorer shows major overages under `EC2-Other` and `AWS Data Transfer`.
- **Diagnosis**: Estimate modeled compute hours but omitted **NAT Gateway data processing** (`$0.045/GB`), **Data Transfer Out** (`$0.09/GB`), and **Cross-AZ transfer** (`$0.02/GB` round-trip).
- **Fix**: Add explicit **Amazon VPC** (NAT GW hours + GB) and **Data Transfer** service blocks in Pricing Calculator, and deploy **VPC Gateway Endpoints** for S3/DynamoDB + **CloudFront** for internet caching.

---

## 12. Cost and Cleanup

### Pricing Model
- **AWS Pricing Calculator (`calculator.aws` & In-Console)**: **$0.00** (Free).
- **AWS Price List Query API (`aws pricing`)**: **$0.00** (Free; subject to API throttling limits).

### Quick Competition Cost Reference (`us-east-1` On-Demand Baseline)

| Resource | Typical Overprovisioned Trap | Right-Sized Competition Choice | Approximate Monthly Savings |
|---|---|---|---:|
| **NAT Gateway** | 2–3 NAT Gateways + S3/ECR pull traffic | 0–1 NAT GW + **Free S3/DDB Gateway Endpoints** | **`$33–$100+/mo`** |
| **Amazon EC2** | `m5.xlarge` (`$0.192/hr` = `$140/mo`) | `t3.micro` / `t3.small` (`$7.60–$15.20/mo`) | **`~$125/mo`** |
| **Amazon RDS PostgreSQL** | `db.m5.large` (`$0.178/hr` = `$130/mo`) | `db.t3.micro` (`$0.018/hr` ≈ `$13/mo`) | **`~$117/mo`** |
| **Amazon ECS Fargate** | `2 vCPU / 4 GB` × 2 tasks (`~$146/mo`) | `0.25 vCPU / 0.5 GB` × 2 tasks (`~$18/mo`) | **`~$128/mo`** |
| **Egress (`A10`)** | Direct EC2/S3 egress (`$0.09/GB` after 100 GB) | **Amazon CloudFront** (`1 TB/mo` free + cache hit) | **`$0.09/GB` avoided** |

### Cleanup
- Public `calculator.aws` requires zero cleanup.
- In-Console Pricing Calculator: Navigate to **Billing and Cost Management -> Pricing Calculator -> Workload estimates / Bill estimates** -> Select unused test estimate -> **Actions -> Delete**.

---

## 13. Competition Quick Notes

- **District M1 `A03`**: Cloud shifts **CapEx** (upfront hardware) -> **OpEx** (pay-as-you-go aligned with usage & scaling).
- **District M1 `A10`**: **Ingress is free; Egress incurs charges** — always model Data Transfer Out for replication, backups, and user delivery!
- **WSC2024 `[CR]` Survival Formula**: Keep **`0.2 <= [CR] <= 1.0`** (`2.00` marks on Day 1 + `2.00` marks on Day 2):
  1. Never run idle EC2/NAT Gateways/ALBs.
  2. Never use `m5`/`c5`/`r5` large instances where `t3.micro`/`t3.small` or `db.t3.micro` handles the `2-minute` / periodic load cleanly.
  3. Use **1 provisioned Kinesis shard** (exact WSC2024 Day 2 `E2` rule!).
  4. Use **S3 & DynamoDB Gateway Endpoints** (`$0.00`) to avoid NAT Gateway per-GB fees.
  5. Use **S3 Lifecycle (`30d -> STANDARD_IA`)** and **ECR Lifecycle** to prune storage costs automatically.
  6. Never drop below `0.2` `[CR]` by omitting required resources (e.g., running 0 ECS tasks or deleting RDS).

---

## 14. Official References

- [AWS Pricing Calculator (Web Tool)](https://calculator.aws)
- [AWS Pricing Calculator User Guide](https://docs.aws.amazon.com/pricingcalculator/latest/userguide/what-is-pricing-calculator.html)
- [Generating Estimates with In-Console Pricing Calculator](https://docs.aws.amazon.com/awsbillingandcostmanagement/latest/userguide/pricing-calculator.html)
- [AWS Price List Query API Reference](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/using-price-list-query-api.html)
- [AWS CLI v2 Reference — `pricing`](https://docs.aws.amazon.com/cli/latest/reference/pricing/index.html)
- Related Handbook Guides: [AWS Billing and Cost Explorer](./aws-billing-and-cost-explorer.md) | [AWS Well-Architected Framework](./aws-well-architected-framework.md) | [NAT Gateway](../02-Networking/nat-gateway.md)
