# AWS Resource Groups

## 1. Introduction

**AWS Resource Groups** is a logical resource-organization and management service that allows cloud engineers to group, query, inspect, and perform bulk operations across related AWS resources using **resource tags** or **AWS CloudFormation stacks**. Instead of navigating service-by-service across Amazon EC2, Amazon S3, Amazon RDS, AWS Lambda, and Amazon DynamoDB consoles, Resource Groups aggregates matching resources in a single regional view (or across regions via **Tag Editor** and the **Resource Groups Tagging API**).

### Purpose and Real-World Examples
- **Environment & Workload Grouping**: Group every compute, database, network, and storage resource tagged `env=prod` and `app=checkout` so operators can patch EC2 instances or inspect alarms as one unit.
- **Compliance & Cost Hygiene**: Use **Tag Editor** to discover untagged resources (e.g., orphaned EBS volumes or unmonitored Lambda functions) and bulk-apply mandatory tags across up to 500 resources at once.
- **Competition & Exam Use Cases**:
  - **IndiaSkills 2025 State-Level Module 2**: Enforce and audit mandatory tags `env=state-level` and `owner=<competitor-id>` across your `state-static-<competitor-id>` S3 bucket and supporting assets.
  - **WorldSkills 2024 Trade 53 (TP53) Marking Scheme**: Automated CIS checks award points specifically for tagging **API Gateway** (`A1`, `0.50` marks), **AWS Lambda** (`A2`, `0.50` marks), **Amazon DynamoDB** (`B1`, `0.50` marks), **Amazon VPC** (`B2`, `0.50` marks), **Amazon GuardDuty** (`B2`, `0.50` marks), and **Amazon Kinesis Data Analytics** (`B2`, `1.00` mark) — totaling **3.50 automated marks** from tagging alone.

### Advantages vs. Disadvantages

| Advantages | Disadvantages / Limitations |
|---|---|
| **Zero direct service cost** — creating groups and using Tag Editor incurs no charge | **Regional scope for groups** — an AWS Resource Group only displays resources in the Region where the group is created |
| **Dynamic membership** — tag-based queries (`TAG_FILTERS_1_0`) auto-include newly tagged resources | **Not all AWS resource types are supported** by every Resource Groups or Tagging API operation |
| **Bulk operations** — integrates directly with AWS Systems Manager (Run Command, Automation, Fleet Manager) | **No deletion cascade** — deleting a Resource Group only deletes the group definition, never underlying resources (helpful for safety, but requires separate cleanup) |
| **Programmatic discovery** — `resourcegroupstaggingapi` provides a single API (`get-resources`) across services | **Eventual consistency** — newly tagged resources can take a few seconds to a couple of minutes to reflect in queries |

### When to Use vs. When NOT to Use
- **Use AWS Resource Groups & Tag Editor when**: managing multi-service workloads in `us-east-1`, auditing mandatory competition tags, bulk-tagging existing resources, or targeting Systems Manager automation against a specific `env`/`owner` group.
- **Do NOT use AWS Resource Groups when**: you need **account-level billing separation and security blast-radius isolation** (use [AWS Organizations](./aws-organizations.md) and separate [AWS Accounts](./aws-accounts.md)), or when you need **declarative infrastructure provisioning and state management** (use AWS CloudFormation or Terraform).

---

## 2. Architecture

AWS Resource Groups acts as a **control-plane metadata index and query engine** layered over individual AWS service APIs and the **Resource Groups Tagging API**.

```mermaid
flowchart TD
    Engineer["Cloud Engineer / Competition Auditor"] -->|"Console / CLI v2"| RG["AWS Resource Groups Control Plane (us-east-1)"]
    Engineer -->|"Bulk Tag Search & Edit"| TE["Tag Editor (Multi-Region Search)"]
    Engineer -->|"API Queries & Bulk Tagging"| RGT["Resource Groups Tagging API (resourcegroupstaggingapi)"]

    RG -->|"Query Type: TAG_FILTERS_1_0"| RGT
    RG -->|"Query Type: CLOUDFORMATION_STACK_1_0"| CFN["AWS CloudFormation Stack Metadata"]

    RGT -->|"Read / Mutate Tags"| VPC["Amazon VPC & Subnets (Tag: env, owner)"]
    RGT -->|"Read / Mutate Tags"| APIGW["Amazon API Gateway & Lambda"]
    RGT -->|"Read / Mutate Tags"| DDB["Amazon DynamoDB & S3"]
    RGT -->|"Read / Mutate Tags"| SEC["Amazon GuardDuty & Kinesis Analytics"]

    RG -->|"Target Group Members"| SSM["AWS Systems Manager (Run Command / Patch / Automation)"]
    RGT -->|"Feed Tag Metadata"| CE["AWS Billing & Cost Explorer (Cost Allocation Tags)"]
```

### Internal Components and Flow
1. **Group Definition (`aws resource-groups`)**: Stores a group name, ARN, optional group-level tags, and a **Resource Query** (`TAG_FILTERS_1_0` or `CLOUDFORMATION_STACK_1_0`). Groups are **dynamic views**—no resources are physically moved into a container.
2. **Query Engine**:
   - **`TAG_FILTERS_1_0`**: Evaluates `ResourceTypeFilters` (e.g., `["AWS::AllSupported"]` or specific CloudFormation type names like `["AWS::Lambda::Function", "AWS::DynamoDB::Table"]`) combined with `TagFilters` (`Key` + `Values` using logical `AND` across keys and `OR` within values of the same key).
   - **`CLOUDFORMATION_STACK_1_0`**: Dynamically resolves all resources belonging to a specific CloudFormation stack ARN, optionally filtered by resource type.
3. **Tag Editor**: A console tool backed by the Resource Groups Tagging API that queries across selected Regions and resource types, identifies untagged or mis-tagged resources, and executes bulk tag additions, updates, or removals (up to 500 resources per batch).
4. **Resource Groups Tagging API (`resourcegroupstaggingapi`)**: A unified endpoint (`tagging.us-east-1.amazonaws.com`) enabling CLI/SDK scripts to query tagged resources (`get-resources`), apply tags (`tag-resources`), remove tags (`untag-resources`), and enumerate all tag keys/values (`get-tag-keys`, `get-tag-values`).

---

## 3. Prerequisites

- **AWS Account & IAM Role Context**:
  - In **IndiaSkills / AWS Academy labs**, operate under `LabRole`. Note that **State-Level Module 2** prohibits modifying IAM beyond `LabRole`; verify whether `resource-groups:*` and `tag:*` are permitted before relying on bulk APIs, and fall back to service-native tagging (`aws s3api put-bucket-tagging`, `aws lambda tag-resource`) if `tag:TagResources` is restricted.
  - In **WorldSkills 2024 TP53**, operate under `HengHaTeamRole`. Inspect its attached policies in IAM first.
- **Default Region**: `us-east-1` (`N. Virginia`) for all Odisha State, IndiaSkills, and WSC2024 workloads.
- **Required IAM Permissions**:
  - Read-only discovery: `AWSResourceGroupsReadOnlyAccess` / `ResourceGroupsandTagEditorReadOnlyAccess` (`resource-groups:Get*`, `resource-groups:List*`, `resource-groups:SearchResources`, `tag:GetResources`, `tag:GetTagKeys`, `tag:GetTagValues`).
  - Full management: `resource-groups:CreateGroup`, `UpdateGroup`, `UpdateGroupQuery`, `DeleteGroup`, `Tag`, `Untag`, `tag:TagResources`, `tag:UntagResources`, **plus** service-specific tag permissions on target services (e.g., `ec2:CreateTags`, `s3:PutBucketTagging`, `lambda:TagResource`, `dynamodb:TagResource`, `apigateway:TagResource`, `guardduty:TagResource`, `kinesisanalytics:TagResource`).
- **Local Tools**: AWS CLI v2 (`aws --version >= 2.x`), `jq` (optional on Linux/macOS) or PowerShell `ConvertFrom-Json` on Windows.

---

## 4. AWS Console: Complete Implementation

### Part A — Creating a Tag-Based Resource Group for Competition Workloads

1. **Navigate to Service**:
   - Sign in to the AWS Management Console and verify the top-right Region selector reads **`US East (N. Virginia) us-east-1`**.
   - In the top search bar, type **`Resource Groups & Tag Editor`** and select it.
2. **Open Group Creation**:
   - In the left navigation pane under **Resource Groups**, choose **Create Resource Group**.
3. **Select Group Type**:
   - Choose **Tag based** (maps to `TAG_FILTERS_1_0`). *(Alternative: **AWS CloudFormation stack based** if all resources were deployed via a single CFN stack.)*
4. **Configure Grouping Criteria**:
   - **Resource types**: Select **`All supported resource types`** (or filter explicitly to `AWS::S3::Bucket`, `AWS::EC2::VPC`, `AWS::Lambda::Function`, `AWS::DynamoDB::Table`, `AWS::ApiGateway::RestApi`, `AWS::GuardDuty::Detector`, `AWS::KinesisAnalyticsV2::Application`). Keeping `All supported resource types` ensures newly deployed services appear automatically.
   - **Tags**:
     - Key: `env` -> Value: `state-level` -> Click **Add** (for IndiaSkills State Module 2) *or* `env` -> `wsc2024` (for TP53).
     - Key: `owner` -> Value: `<competitor-id>` -> Click **Add**.
     - *Note*: Multiple tag keys use **AND** logic—resources must contain every listed tag key to match.
5. **Preview Group Resources**:
   - Click **Preview group resources**. Confirm your expected resources (e.g., `state-static-<competitor-id>`) appear in the preview table.
6. **Specify Group Details & Tags**:
   - **Group name**: `state-level-workload-group` (alphanumeric, `_`, `-`, `.`; max 128 chars; no spaces).
   - **Group description**: `All competition resources tagged env=state-level and owner=<competitor-id> in us-east-1`.
   - **Group tags** (tags on the group metadata object itself): Add `env=state-level` and `owner=<competitor-id>`.
7. **Create and Verify**:
   - Click **Create group**.
   - Open the newly created group under **Saved Resource Groups** and verify the **Group resources** tab lists all expected ARNs and resource types.

### Part B — Using Tag Editor to Find Untagged Competition Resources & Bulk Tag

1. **Open Tag Editor**:
   - In the left navigation pane of **Resource Groups & Tag Editor**, click **Tag Editor**.
2. **Define Search Scope**:
   - **Regions**: Select **`us-east-1 (US East N. Virginia)`** (and `Global` only if auditing CloudFront/IAM/Route 53).
   - **Resource types**: Select **`All supported resource types`**, or pick the specific competition-scored services: `AWS::EC2::VPC`, `AWS::ApiGateway::RestApi`, `AWS::Lambda::Function`, `AWS::DynamoDB::Table`, `AWS::GuardDuty::Detector`, `AWS::KinesisAnalyticsV2::Application`, `AWS::S3::Bucket`.
   - **Tags (Optional filter)**: To find *untagged* resources, leave the tag value blank or select `(not tagged)` for key `env`.
3. **Search & Inspect**:
   - Click **Search resources**. Review the **Resource search results** table, paying attention to the **Tags** column (shows count of attached tags).
4. **Bulk Apply Mandatory Tags**:
   - Check the boxes next to every competition resource missing `env` or `owner` (up to 500 at a time).
   - Click **Manage tags of selected resources**.
   - Click **Add tag**:
     - Tag key: `env` | Tag value: `state-level`
     - Tag key: `owner` | Tag value: `<competitor-id>`
   - Click **Review and apply tag changes** -> **Apply changes to all selected**.
   - Verify the green banner confirms `Successfully updated tags for N resources` (inspect any per-resource error if a specific service denies `TagResources` under `LabRole`).

---

## 5. AWS CLI: Complete Implementation

Always verify identity and force `--region us-east-1` before running commands.

### Step 1: Verify CLI Context & Identity
```bash
# Confirm active IAM role (e.g., LabRole or HengHaTeamRole) and account ID
aws sts get-caller-identity --region us-east-1
```
- **Purpose**: Confirms active credentials and captures `<ACCOUNT_ID>` without hardcoding credentials.
- **Expected output**:
```json
{
    "UserId": "AROAEXAMPLEID:competitor-session",
    "Account": "<ACCOUNT_ID>",
    "Arn": "arn:aws:sts::<ACCOUNT_ID>:assumed-role/HengHaTeamRole/competitor-session"
}
```

### Step 2: Create a Tag-Based Resource Group (`TAG_FILTERS_1_0`)
Using a JSON query file avoids shell-escaping bugs across Bash and Windows PowerShell.

Create `rg-query.json`:
```json
{
  "Type": "TAG_FILTERS_1_0",
  "Query": "{\"ResourceTypeFilters\":[\"AWS::AllSupported\"],\"TagFilters\":[{\"Key\":\"env\",\"Values\":[\"state-level\"]},{\"Key\":\"owner\",\"Values\":[\"<COMPETITOR_ID>\"]}]}"
}
```

```bash
aws resource-groups create-group \
  --region us-east-1 \
  --name "state-level-workload-group" \
  --description "Competition resources for env=state-level" \
  --resource-query file://rg-query.json \
  --tags '{"env":"state-level","owner":"<COMPETITOR_ID>"}'
```
- **Parameters**:
  - `--name`: Unique group name (`<GROUP_NAME>` = `state-level-workload-group`).
  - `--resource-query`: Points to `rg-query.json` defining `TAG_FILTERS_1_0` with `AWS::AllSupported` and `TagFilters`.
  - `--tags`: Attaches metadata tags to the Resource Group itself.
- **Expected output**:
```json
{
    "Group": {
        "GroupArn": "arn:aws:resource-groups:us-east-1:<ACCOUNT_ID>:group/state-level-workload-group",
        "Name": "state-level-workload-group",
        "Description": "Competition resources for env=state-level"
    },
    "ResourceQuery": {
        "Type": "TAG_FILTERS_1_0",
        "Query": "{\"ResourceTypeFilters\":[\"AWS::AllSupported\"],\"TagFilters\":[{\"Key\":\"env\",\"Values\":[\"state-level\"]},{\"Key\":\"owner\",\"Values\":[\"<COMPETITOR_ID>\"]}]}"
    },
    "Tags": {
        "env": "state-level",
        "owner": "<COMPETITOR_ID>"
    }
}
```
- **Capture**: Save `Group.GroupArn` as `<GROUP_ARN>` and `Group.Name` as `<GROUP_NAME>`.

### Step 3: Tag Resources via `resourcegroupstaggingapi` & Service-Native Fallback
```bash
# Bulk-tag competition ARNs using the unified Resource Groups Tagging API
aws resourcegroupstaggingapi tag-resources \
  --region us-east-1 \
  --resource-arn-list \
    "arn:aws:ec2:us-east-1:<ACCOUNT_ID>:vpc/<VPC_ID>" \
    "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:<FUNCTION_NAME>" \
    "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/<TABLE_NAME>" \
    "arn:aws:apigateway:us-east-1::/restapis/<REST_API_ID>" \
    "arn:aws:guardduty:us-east-1:<ACCOUNT_ID>:detector/<DETECTOR_ID>" \
    "arn:aws:s3:::<BUCKET_NAME>" \
  --tags env=state-level,owner=<COMPETITOR_ID>
```
- **Parameters**:
  - `--resource-arn-list`: Space-separated list of up to 20 resource ARNs per API call.
  - `--tags`: Key-value map (`Key=Value,...`) applied atomically per resource.
- **Expected output**:
```json
{
    "FailedResourcesMap": {}
}
```
*(Any non-empty `FailedResourcesMap` indicates either an invalid ARN or missing service-native tagging permission.)*

**Competition Safety — Service-Native Tagging Commands (for services where `resourcegroupstaggingapi` may fail or require specific parameters)**:
```bash
# API Gateway REST API (WSC2024 A1: 0.50 marks)
aws apigateway tag-resource --region us-east-1 \
  --resource-arn "arn:aws:apigateway:us-east-1::/restapis/<REST_API_ID>" \
  --tags env=wsc2024,owner=<COMPETITOR_ID>

# AWS Lambda Function (WSC2024 A2: 0.50 marks)
aws lambda tag-resource --region us-east-1 \
  --resource "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:<FUNCTION_NAME>" \
  --tags env=wsc2024,owner=<COMPETITOR_ID>

# Amazon DynamoDB Table (WSC2024 B1: 0.50 marks)
aws dynamodb tag-resource --region us-east-1 \
  --resource-arn "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/<TABLE_NAME>" \
  --tags Key=env,Value=wsc2024 Key=owner,Value=<COMPETITOR_ID>

# Amazon VPC (WSC2024 B2: 0.50 marks)
aws ec2 create-tags --region us-east-1 \
  --resources <VPC_ID> \
  --tags Key=Name,Value=<VPC_NAME> Key=env,Value=wsc2024 Key=owner,Value=<COMPETITOR_ID>

# Amazon GuardDuty Detector (WSC2024 B2: 0.50 marks)
aws guardduty tag-resource --region us-east-1 \
  --resource-arn "arn:aws:guardduty:us-east-1:<ACCOUNT_ID>:detector/<DETECTOR_ID>" \
  --tags env=wsc2024,owner=<COMPETITOR_ID>

# Amazon Kinesis Data Analytics Application (WSC2024 B2: 1.00 mark)
aws kinesisanalyticsv2 tag-resource --region us-east-1 \
  --resource-arn "arn:aws:kinesisanalytics:us-east-1:<ACCOUNT_ID>:application/<KDA_APP_NAME>" \
  --tags Key=env,Value=wsc2024 Key=owner,Value=<COMPETITOR_ID>
```

### Step 4: Query & Verify Resources (`resource-groups` & `resourcegroupstaggingapi`)
```bash
# 1. List resources currently matching the saved Resource Group
aws resource-groups list-group-resources \
  --region us-east-1 \
  --group "state-level-workload-group" \
  --output table

# 2. Query directly across services via Resource Groups Tagging API
aws resourcegroupstaggingapi get-resources \
  --region us-east-1 \
  --tag-filters "Key=env,Values=state-level" "Key=owner,Values=<COMPETITOR_ID>" \
  --query "ResourceTagMappingList[*].{ARN:ResourceARN,Tags:Tags}" \
  --output table

# 3. Enumerate all existing tag keys and values in the account/region
aws resourcegroupstaggingapi get-tag-keys --region us-east-1
aws resourcegroupstaggingapi get-tag-values --region us-east-1 --key "env"
```
- **Expected output (`get-resources`)**:
```text
------------------------------------------------------------------------------------------------
|                                         GetResources                                         |
+----------------------------------------------------------------------+-----------------------+
|                                  ARN                                 |         Tags          |
+----------------------------------------------------------------------+-----------------------+
|  arn:aws:s3:::state-static-<competitor-id>                           | env=state-level, ...  |
|  arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/FeedbackTable         | env=state-level, ...  |
+----------------------------------------------------------------------+-----------------------+
```

### Step 5: Modify Group Query or Untag Resources
```bash
# Update group query to narrow down to compute + storage only
cat << 'EOF' > rg-query-updated.json
{
  "Type": "TAG_FILTERS_1_0",
  "Query": "{\"ResourceTypeFilters\":[\"AWS::S3::Bucket\",\"AWS::Lambda::Function\",\"AWS::DynamoDB::Table\"],\"TagFilters\":[{\"Key\":\"env\",\"Values\":[\"state-level\"]}]}"
}
EOF

aws resource-groups update-group-query \
  --region us-east-1 \
  --group "state-level-workload-group" \
  --resource-query file://rg-query-updated.json

# Remove a specific tag key from resources
aws resourcegroupstaggingapi untag-resources \
  --region us-east-1 \
  --resource-arn-list "arn:aws:s3:::<BUCKET_NAME>" \
  --tag-keys "temp-tag"
```

### Step 6: Cleanup (Delete Group Only — Safe!)
```bash
aws resource-groups delete-group \
  --region us-east-1 \
  --group "state-level-workload-group"
```
- **Purpose**: Deletes the Resource Group metadata definition (`<GROUP_NAME>`). Underlying tagged resources (S3 buckets, VPCs, DynamoDB tables) remain untouched.

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

**Operational Model**: AWS Resource Groups and the Resource Groups Tagging API are **100% AWS-managed serverless control-plane services**. There are **no underlying EC2 instances, containers, or virtual appliances to start, stop, or reboot**.

| Lifecycle Stage | Action | State & Behavior |
|---|---|---|
| **1. Implicit Activation** | Always available | Tag Editor and `resourcegroupstaggingapi` are active by default in every AWS Region (`us-east-1` included); no opt-in toggle is required. |
| **2. Create** | `create-group` | Creates a persisted group configuration (`GroupArn`, `ResourceQuery`, optional `Configuration` for Service/Host groups). Immediately ready (`ACTIVE` implicitly). |
| **3. Dynamic Evaluation** | Automatic | Group membership is dynamically computed whenever queried (`list-group-resources` or viewed in Console/SSM). Adding/removing tags on resources automatically adds/removes them from tag-based groups. |
| **4. Modify / Update** | `update-group`, `update-group-query`, `tag`, `untag` | Updates description, query filters, or group tags immediately without downtime. |
| **5. Start / Stop / Restart** | **N/A** | Not applicable to Resource Groups itself. However, you can target EC2 instances *inside* a Resource Group using Systems Manager Automation (`AWS-StopEC2Instance` / `AWS-StartEC2Instance`). |
| **6. Delete** | `delete-group` | Permanently removes the Resource Group object. **Does NOT delete any grouped AWS resources.** |

---

## 7. Service-to-Service Integration

```mermaid
flowchart LR
    RG["AWS Resource Groups (TAG_FILTERS_1_0)"] -->|"Target Dynamic Membership"| SSM["AWS Systems Manager (Run Command / Patch Manager / Fleet Manager)"]
    SSM -->|"Execute Patch / Diagnostic Script"| EC2["Tagged Amazon EC2 Fleet (env=wsc2024)"]
    CFN["AWS CloudFormation Stack"] -->|"CLOUDFORMATION_STACK_1_0"| RG
    RGT["Resource Groups Tagging API"] -->|"User-Defined Tag Keys (env, owner)"| CUR["AWS Billing & Cost Explorer (Cost Allocation Tags)"]
    ORG["AWS Organizations Tag Policies"] -->|"Enforce Allowed Tag Keys & Values"| RGT
```

### Integration 1: AWS Resource Groups -> AWS Systems Manager (Operational Patching & Diagnostics)
- **Source**: AWS Resource Groups (`state-level-workload-group` matching `env=wsc2024`).
- **Destination**: AWS Systems Manager (Run Command, Maintenance Windows, Patch Manager).
- **Purpose**: Execute SSM commands or patch baselines automatically across all EC2 instances matching a tag-based Resource Group without maintaining static Instance ID lists.
- **Prerequisites**: EC2 instances running SSM Agent with `AmazonSSMManagedInstanceCore` attached to their Instance Profile (`game-ec2-profile` or `LabRole`).
- **IAM Permissions**: Operator needs `ssm:SendCommand`, `resource-groups:ListGroupResources`, and `tag:GetResources`.
- **Network Connectivity / Ports**: Outbound **TCP 443** from EC2 instances to `ssm.us-east-1.amazonaws.com` (via NAT Gateway or SSM Interface VPC Endpoints). No SSH port 22 needed!
- **Console Steps**: Open **Systems Manager -> Run Command -> Run a command** -> Choose `AWS-RunShellScript` -> Under **Target selection**, select **Choose a resource group** -> Pick `state-level-workload-group` -> Filter resource type `AWS::EC2::Instance` -> **Run**.
- **CLI Commands**:
  ```bash
  aws ssm send-command --region us-east-1 \
    --targets "Key=resource-groups:Name,Values=state-level-workload-group" \
    --document-name "AWS-RunShellScript" \
    --parameters 'commands=["df -h","systemctl status codedeploy-agent || true"]'
  ```
- **Testing & Troubleshooting**: Check `aws ssm list-command-invocations --command-id <CMD_ID> --details`. If `0` targets match, verify the Resource Group is in `us-east-1` and EC2 instances are `Online` in **Fleet Manager**.

### Integration 2: AWS Resource Groups / Tagging API -> AWS Billing and Cost Explorer
- **Source**: Tags standardized via Tag Editor and `resourcegroupstaggingapi` (`env=state-level`, `owner=<competitor-id>`).
- **Destination**: [AWS Billing and Cost Explorer](./aws-billing-and-cost-explorer.md) (`Cost Allocation Tags`).
- **Purpose**: Enables per-environment and per-team cost breakdown (**District M1 `A21`**) and Cost Ratio (`[CR]`) tracking across competition resources.
- **Prerequisites**: Tags must be applied on resources AND explicitly **Activated** in Billing & Cost Management -> Cost Allocation Tags.
- **Security Configuration**: Restrict `ce:UpdateCostAllocationTagsStatus` to finance/admin roles while enforcing mandatory tags via IAM/Tag Policies.
- **CLI Commands**:
  ```bash
  # Activate tag keys for cost reporting after applying them via Tag Editor
  aws ce update-cost-allocation-tags-status --region us-east-1 \
    --cost-allocation-tags-status \
      TagKey=env,Status=Active \
      TagKey=owner,Status=Active
  ```
- **Testing**: Run `aws ce get-cost-and-usage` grouped by `TAG:env` after 24 hours; verify untagged resources appear under `NoTagKey` and remediate via Tag Editor.

### Integration 3: AWS CloudFormation -> AWS Resource Groups (`CLOUDFORMATION_STACK_1_0`)
- **Source**: Deployed AWS CloudFormation Stack (`<STACK_NAME>`).
- **Destination**: AWS Resource Group backed by stack query.
- **Purpose**: Automatically tracks all resources provisioned by an IaC stack—even resource types or resources where manual tags weren't propagated—for quick inspection and audit readiness.
- **CLI Commands**:
  ```bash
  cat << 'EOF' > cfn-query.json
  {
    "Type": "CLOUDFORMATION_STACK_1_0",
    "Query": "{\"ResourceTypeFilters\":[\"AWS::AllSupported\"],\"StackIdentifier\":\"arn:aws:cloudformation:us-east-1:<ACCOUNT_ID>:stack/<STACK_NAME>/<STACK_UUID>\"}"
  }
  EOF

  aws resource-groups create-group --region us-east-1 \
    --name "cfn-stack-group" \
    --resource-query file://cfn-query.json
  ```

---

## 8. Security and Encryption

### Encryption Model
- **Encryption in Transit**: All AWS Resource Groups (`resource-groups.us-east-1.amazonaws.com`) and Resource Groups Tagging API (`tagging.us-east-1.amazonaws.com`) API calls strictly enforce **HTTPS/TLS 1.2+** via AWS Signature Version 4 (`SigV4`). Plain HTTP requests are rejected.
- **Encryption at Rest**: Group metadata, query JSON definitions, and group tags are stored within AWS-managed regional control-plane storage encrypted at rest using AWS-managed encryption keys. Resource Groups does **not** store application payloads or customer object data—never place secrets, passwords, API keys, or PII inside tag keys or values!
- **Tag Sensitivity Warning**: Tag values appear in plain text across AWS Billing reports, CloudTrail event logs, Resource Groups console views, and `Describe*` APIs. Treat all tags as **non-secret metadata**.

### IAM, ABAC, and Governance Policies
1. **Least-Privilege IAM Policy for Tag Auditing (Read-Only)**:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "ResourceGroupsAndTagReadOnly",
         "Effect": "Allow",
         "Action": [
           "resource-groups:Get*",
           "resource-groups:List*",
           "resource-groups:SearchResources",
           "tag:GetResources",
           "tag:GetTagKeys",
           "tag:GetTagValues"
         ],
         "Resource": "*"
       }
     ]
   }
   ```
2. **Attribute-Based Access Control (ABAC) Condition**: Prevent developers from launching or modifying resources unless `env` and `owner` tags are supplied and match the principal's tag:
   ```json
   {
     "Sid": "EnforceMandatoryOwnerTag",
     "Effect": "Deny",
     "Action": ["ec2:RunInstances", "s3:CreateBucket"],
     "Resource": "*",
     "Condition": {
       "StringNotEquals": {
         "aws:RequestTag/env": ["state-level", "wsc2024"]
       }
     }
   }
   ```
3. **AWS Organizations Tag Policies**: Enforce exact casing (`env` vs `ENV` vs `Env`) and allowed value enums (`state-level`, `dev`, `prod`) organization-wide from the Management Account.

### Security Checklist
- **[Mandatory]** Never store passwords, secrets, tokens, or PII inside resource tag keys or values (tags are readable by any user with `tag:GetResources` and logged in CloudTrail/CUR).
- **[Mandatory]** Always enforce HTTPS (`SigV4`) for CLI/SDK calls; never downgrade TLS endpoints.
- **[Recommended]** Restrict `resource-groups:CreateGroup`, `DeleteGroup`, `tag:TagResources`, and `tag:UntagResources` using least-privilege IAM policies or ABAC (`aws:ResourceTag/owner`).
- **[Recommended]** Enable AWS CloudTrail management event logging to audit tag tampering (`TagResources`, `UntagResources`, `CreateGroup`, `DeleteGroup`).
- **[Recommended]** Use AWS Organizations Tag Policies or AWS Config (`required-tags` managed rule) to detect non-compliant untagged resources automatically.
- **[Competition-Specific]** In **State-Level Module 2**, apply exact tag keys/values `env=state-level` and `owner=<competitor-id>` without modifying `LabRole` IAM policies.
- **[Competition-Specific]** In **WSC2024 TP53**, verify tags exist on all scored services: **API Gateway**, **Lambda**, **DynamoDB**, **VPC**, **GuardDuty**, **Kinesis Data Analytics**, and **S3** (`3.50` total marks in `A1`, `A2`, `B1`, `B2`).

---

## 9. Monitoring

- **AWS CloudTrail Auditing**: Every Resource Groups and Tagging API mutating call (`CreateGroup`, `UpdateGroup`, `UpdateGroupQuery`, `DeleteGroup`, `TagResources`, `UntagResources`) is automatically logged to CloudTrail management events in `us-east-1`. Search CloudTrail Event History by `Event source = resource-groups.amazonaws.com` or `tagging.amazonaws.com`.
- **AWS Config Compliance Tracking**: Use the AWS Config managed rule **`required-tags`** (parameters: `tag1Key=env`, `tag1Value=state-level`, `tag2Key=owner`) to continuously evaluate compliance across EC2, S3, RDS, DynamoDB, and VPCs, triggering **Amazon SNS** alerts or **CloudWatch Alarms** on `NON_COMPLIANT` counts.
- **Compliance Export via Tagging API (`GetComplianceSummary`)**: Track non-compliant resources when AWS Organizations Tag Policies are enabled:
  ```bash
  aws resourcegroupstaggingapi get-compliance-summary \
    --region us-east-1 \
    --group-by TARGET_ID RESOURCE_TYPE
  ```
- **CloudWatch Metrics**: Resource Groups itself does not emit execution metrics (such as CPU/latency), because it is a metadata control-plane directory. Monitor health via CloudTrail API error counts (`AccessDenied`, `ThrottlingException`) using CloudWatch Logs Metric Filters.

---

## 10. Verification

Run these end-to-end checks before final submission in any competition:

1. **Console Verification**:
   - Open **Resource Groups & Tag Editor -> Saved Resource Groups -> `state-level-workload-group`**.
   - Verify the **Group resources** count matches every deployed resource in `us-east-1`.
2. **CLI Verification (All Mandatory Competition Tags)**:
   ```bash
   # Verify every resource matching env=state-level and owner=<COMPETITOR_ID>
   aws resourcegroupstaggingapi get-resources --region us-east-1 \
     --tag-filters "Key=env,Values=state-level" "Key=owner,Values=<COMPETITOR_ID>" \
     --query "ResourceTagMappingList[*].[ResourceARN,Tags]" \
     --output json

   # Verify specific WSC2024 scored services individually
   aws apigateway get-tags --region us-east-1 --resource-arn "arn:aws:apigateway:us-east-1::/restapis/<REST_API_ID>"
   aws lambda list-tags --region us-east-1 --resource "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:<FUNCTION_NAME>"
   aws dynamodb list-tags-of-resource --region us-east-1 --resource-arn "arn:aws:dynamodb:us-east-1:<ACCOUNT_ID>:table/<TABLE_NAME>"
   aws ec2 describe-tags --region us-east-1 --filters "Name=resource-id,Values=<VPC_ID>"
   aws guardduty list-tags-for-resource --region us-east-1 --resource-arn "arn:aws:guardduty:us-east-1:<ACCOUNT_ID>:detector/<DETECTOR_ID>"
   aws kinesisanalyticsv2 list-tags-for-resource --region us-east-1 --resource-arn "arn:aws:kinesisanalytics:us-east-1:<ACCOUNT_ID>:application/<KDA_APP_NAME>"
   aws s3api get-bucket-tagging --bucket "<BUCKET_NAME>"
   ```
- **Expected Healthy Output**: Each command returns HTTP 200 JSON containing the exact required `Key` and `Value` pairs.
- **Failure Indicators**:
  - Empty `ResourceTagMappingList: []` -> Tags missing, wrong Region (`!= us-east-1`), or case mismatch (`Env` instead of `env`).
  - `NoSuchTagSet` (S3) -> Bucket has zero tags; run `aws s3api put-bucket-tagging`.

---

## 11. Troubleshooting

### Case 1: Newly Deployed Resource Missing from Resource Group or `get-resources`
- **Symptom**: You tagged a CloudFront distribution or S3 bucket, but `aws resource-groups list-group-resources` in `us-east-1` shows `0` results or omits the resource.
- **Diagnosis**: Wrong Region selected for global resources, tag key/value case mismatch, or unsupported resource type filter.
- **Diagnostic Commands**:
  ```bash
  aws resource-groups get-group-query --region us-east-1 --group "state-level-workload-group"
  aws resourcegroupstaggingapi get-tag-keys --region us-east-1
  ```
- **Root Cause**: Tags are **case-sensitive** (`Env` != `env`), or global services like CloudFront (`AWS::CloudFront::Distribution`) must be queried via Tag Editor with **Global** selected (or `us-east-1` API explicitly supporting CloudFront ARNs), or `ResourceTypeFilters` excluded that service type.
- **Fix**: Standardize exact lowercase keys (`env`, `owner`) and set `ResourceTypeFilters` to `["AWS::AllSupported"]` via `update-group-query`.
- **Verification**: Re-run `aws resource-groups list-group-resources --region us-east-1 --group "state-level-workload-group"`.

### Case 2: `AccessDeniedException` or Non-Empty `FailedResourcesMap` in Tag Editor / `tag-resources`
- **Symptom**: Tag Editor shows partial failure or `tag-resources` returns an error inside `FailedResourcesMap` for S3, DynamoDB, or GuardDuty.
- **Diagnosis**: `tag:TagResources` alone is NOT enough—AWS requires the caller to hold the **service-native tagging permission** for every resource type in the batch!
- **Diagnostic Commands**:
  ```bash
  aws sts get-caller-identity --region us-east-1
  aws iam get-role-policy --role-name HengHaTeamRole --policy-name <POLICY_NAME>
  ```
- **Root Cause**: Caller holds `tag:TagResources` but lacks e.g. `s3:PutBucketTagging`, `guardduty:TagResource`, or `ec2:CreateTags`—or in State Module 2, `LabRole` restricts `tag:*` while allowing native `s3:PutBucketTagging`.
- **Fix**: Apply tags using the service-native Console tab (**Properties -> Tags**) or native CLI command (`aws s3api put-bucket-tagging`, `aws guardduty tag-resource`), or add the missing service tag permission if IAM modification is allowed.
- **Verification**: Run `aws s3api get-bucket-tagging --bucket <BUCKET_NAME>` and confirm tags appear.

### Case 3: `BadRequestException` When Creating Group via CLI (`TAG_FILTERS_1_0`)
- **Symptom**: `aws resource-groups create-group` fails with `An error occurred (BadRequestException) when calling the CreateGroup operation: Query is not valid JSON`.
- **Diagnosis**: Malformed inner escaped JSON string inside `"Query": "..."`, especially common in Windows PowerShell 5.1 quote parsing.
- **Diagnostic Commands**:
  ```powershell
  Get-Content .\rg-query.json | ConvertFrom-Json
  ```
- **Root Cause**: In `TAG_FILTERS_1_0`, `"Query"` is a **stringified JSON document** nested inside the outer JSON object, not a raw JSON sub-object. Inline PowerShell quotes often strip backslashes.
- **Fix**: Always place the payload in a UTF-8 file (`rg-query.json`) with `"Query": "{\"ResourceTypeFilters\":...}"` and pass `--resource-query file://rg-query.json`.
- **Verification**: Command returns `GroupArn` and `ResourceQuery` cleanly.

### Case 4: CloudFormation Stack Update Overwrites Manual Tags
- **Symptom**: Tags applied manually in Tag Editor disappear after a CloudFormation stack update.
- **Diagnosis**: CloudFormation treats stack-level and resource-level template tags as authoritative.
- **Diagnostic Commands**:
  ```bash
  aws cloudformation describe-stacks --region us-east-1 --stack-name <STACK_NAME> --query "Stacks[0].Tags"
  ```
- **Root Cause**: Stack drift remediation or template update overwrote manual tags on managed resources.
- **Fix**: Define `env` and `owner` inside the CloudFormation template `Tags` properties or pass `--tags Key=env,Value=state-level` during `aws cloudformation deploy`.
- **Verification**: Check `get-resources` after `UPDATE_COMPLETE` to confirm tags persist.

---

## 12. Cost and Cleanup

### Pricing Model
- **AWS Resource Groups**: **$0.00** (Free — no charge for creating, querying, or deleting groups).
- **Tag Editor**: **$0.00** (Free).
- **Resource Groups Tagging API**: **$0.00** (Subject to standard API rate throttling, no per-call billing).
- **Cost Traps**: Resource Groups itself has **no billing traps**, *but* forgetting to tag ephemeral resources hides orphan costs (e.g., idle NAT Gateways, unattached EBS volumes) from Cost Explorer reports and can skew your WSC2024 **Cost Ratio (`[CR]`)**.

### Safe Dependency-Ordered Cleanup
Deleting a Resource Group does **not** delete any resources inside it—use the Resource Group as an inventory checklist to delete underlying costly resources in dependency order:
```bash
# 1. List all resources belonging to your temporary/test group BEFORE deleting anything
aws resource-groups list-group-resources --region us-east-1 --group "state-level-workload-group" --output table

# 2. Delete underlying compute/network/storage resources in dependency order (ALB -> ECS/EC2 -> NAT GW -> RDS -> S3)
# (Execute service-specific deletion commands as required after grading)

# 3. Finally delete the Resource Group metadata itself
aws resource-groups delete-group --region us-east-1 --group "state-level-workload-group"
```

---

## 13. Competition Quick Notes

- **Tag Keys Are Case-Sensitive**: `env=state-level` and `owner=<competitor-id>` must match exact lowercase spelling (`State-Level-Module-2.pdf`).
- **WSC2024 Free 3.50 Tagging Marks**: Before final freeze on Day 1 and Day 2, verify tags exist on **every single one** of these scored services:
  1. **API Gateway** (`A1`: 0.50 marks)
  2. **AWS Lambda** (`A2`: 0.50 marks)
  3. **Amazon DynamoDB** (`B1`: 0.50 marks)
  4. **Amazon VPC** (`B2`: 0.50 marks)
  5. **Amazon GuardDuty** (`B2`: 0.50 marks)
  6. **Amazon Kinesis Data Analytics** (`B2`: 1.00 mark)
- **Fastest 30-Second Audit One-Liner**:
  ```bash
  aws resourcegroupstaggingapi get-resources --region us-east-1 --query "ResourceTagMappingList[*].{ARN:ResourceARN,Tags:Tags}" --output table
  ```
- **Region Mandate**: Always create Resource Groups and query tags in **`us-east-1`**.
- **Evaluation Checklist**:
  - [ ] All competition resources carry `env` and `owner` (plus `Name`) tags.
  - [ ] API Gateway, Lambda, DynamoDB, VPC, GuardDuty, Kinesis Analytics, and S3 all return non-empty tag lists via CLI.
  - [ ] Resource Group `state-level-workload-group` resolves all expected resources in `us-east-1`.
  - [ ] Zero secrets or PII stored inside tag values.

---

## 14. Official References

- [AWS Resource Groups and Tag Editor User Guide](https://docs.aws.amazon.com/ARG/latest/userguide/)
- [Working with Tag Editor](https://docs.aws.amazon.com/ARG/latest/userguide/tag-editor.html)
- [Resource Groups Tagging API Reference](https://docs.aws.amazon.com/resourcegroupstagging/latest/APIReference/overview.html)
- [AWS CLI v2 Reference — `resource-groups`](https://docs.aws.amazon.com/cli/latest/reference/resource-groups/index.html)
- [AWS CLI v2 Reference — `resourcegroupstaggingapi`](https://docs.aws.amazon.com/cli/latest/reference/resourcegroupstaggingapi/index.html)
- [Tagging AWS Resources Best Practices](https://docs.aws.amazon.com/tag-editor/latest/userguide/best-practices-and-strats.html)
- Related Handbook Guides: [AWS Organizations](./aws-organizations.md) | [AWS Billing and Cost Explorer](./aws-billing-and-cost-explorer.md) | [Competition Requirements Matrix](../REQUIREMENTS_MATRIX.md)
