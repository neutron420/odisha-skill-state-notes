# Amazon CloudWatch Agent (Unified CloudWatch Agent)

## 1. Introduction

The **Amazon CloudWatch Agent** (officially the **Unified CloudWatch Agent**, package `amazon-cloudwatch-agent`) is an AWS-maintained lightweight telemetry daemon installed inside Amazon EC2 instances, on-premises servers, or container hosts to collect **operating-system-level metrics** and **system/application log files** that AWS hypervisors cannot observe from outside the guest OS. It unifies and replaces two deprecated legacy tools: the Perl-based CloudWatch Monitoring Scripts (`mon-put-instance-data.pl`) and the legacy `awslogs` CloudWatch Logs agent.

### Why the AWS Hypervisor Omits Memory and Disk Metrics
Under the AWS Shared Responsibility Model and hypervisor isolation boundary (AWS Nitro System / Xen):
- **What the Hypervisor CAN See (`AWS/EC2` and `AWS/EBS` namespaces)**: The hypervisor schedules physical CPU cores, forwards virtual NIC packets, and executes block-level I/O against EBS storage. Therefore, `CPUUtilization`, `NetworkIn`, `NetworkOut`, `DiskReadOps` (instance store), `VolumeReadBytes` (EBS), and `StatusCheckFailed` are emitted automatically without touching the guest OS.
- **What the Hypervisor CANNOT See**:
  1. **Memory Utilization (`mem_used_percent`)**: The hypervisor assigns a fixed block of physical RAM to the VM, but only the **guest OS kernel** knows which memory pages are actively held by processes (RSS), which are reclaimable Linux page cache/buffers (`MemAvailable` in `/proc/meminfo`), and which are swapped.
  2. **Disk Space Utilization (`disk_used_percent`) & Inodes (`disk_inodes_free`)**: To the hypervisor and EBS control plane, an EBS volume is an opaque array of raw 4 KiB blocks. Only the **guest OS filesystem driver** (`xfs`, `ext4`, `NTFS`) mounts partitions and tracks used vs. free file blocks and inodes (`statvfs` / `df -h`).
- Consequently, **every production and competition architecture requiring Memory or Disk alerts MUST deploy the Unified CloudWatch Agent**.

### Real-World & Competition Use Cases
- **Memory & Disk Capacity Alerting**: Triggering SNS alarms when root filesystem `/` exceeds 85% (`disk_used_percent`) or application memory exceeds 80% (`mem_used_percent`) before out-of-memory (`OOMKiller`) crashes occur.
- **Centralized OS & Web Server Log Shipping**: Streaming `/var/log/messages`, `/var/log/secure`, Apache/Nginx access/error logs, and custom application logs into [CloudWatch Logs](./cloudwatch-logs.md) for search via Logs Insights and Metric Filter alarms.
- **Fleet-Wide Configuration via SSM Parameter Store**: Storing a standardized JSON configuration centrally in AWS Systems Manager (SSM) Parameter Store (`AmazonCloudWatch-linux`) and pushing it across dozens of private EC2 instances without SSH access.
- **Custom Metrics Ingestion (StatsD & collectd)**: Collecting local application StatsD/collectd metrics via UDP without embedding AWS SDK credential logic inside application code.

### Advantages & Disadvantages
- **Advantages**: Single binary for both metrics and logs across Linux and Windows; declarative JSON configuration versioned in SSM Parameter Store; supports high-resolution metrics (`1s`–`60s`); natively forwards custom StatsD/collectd metrics and Prometheus scrape targets; handles log rotation and state tracking (`/var/lib/amazon-cloudwatch-agent/`).
- **Disadvantages**: Emits metrics into the **`CWAgent` custom metrics namespace**, which incurs custom-metric and log-ingestion billing; requires outbound HTTPS (`443`) to regional endpoints (IGW, NAT Gateway, or Interface VPC Endpoints); subtle dimension mismatches (e.g., `fstype` or `path`) frequently cause CloudWatch Alarms to stay stuck in `INSUFFICIENT_DATA`.

### When to Use vs. When NOT to Use
- **Use CloudWatch Agent** on Amazon EC2 instances (including Auto Scaling Groups baked into AMIs), hybrid on-premises servers, or self-managed ECS/EKS EC2 nodes requiring OS memory/disk telemetry and file-based log collection.
- **Do NOT use CloudWatch Agent inside EC2** for metrics already reported free by the hypervisor (`CPUUtilization`, `NetworkIn/Out`) unless sub-minute granularity or OS-level per-core CPU breakdown is specifically required; **do NOT install it inside AWS Fargate or AWS Lambda**, where you have no host OS access (use the native `awslogs` ECS log driver, Container Insights, or CloudWatch Embedded Metric Format instead).

---

## 2. Architecture

The Unified CloudWatch Agent operates as a privileged background daemon (`amazon-cloudwatch-agent`) inside the guest OS, reading kernel virtual filesystems (`/proc/*`, `statvfs`), tailing log files, aggregating samples in memory, and batching encrypted HTTPS requests to CloudWatch endpoints.

```mermaid
flowchart LR
    subgraph GuestOS["EC2 Guest OS (Amazon Linux 2023 / AL2 / Ubuntu / Windows)"]
        Kernel["OS Kernel (/proc/meminfo, statvfs, /proc/stat)"] -->|"10s-60s Poll"| Agent["amazon-cloudwatch-agent Daemon"]
        LogFiles["Log Files (/var/log/messages, nginx, app.log)"] -->|"File Tail + Offset State"| Agent
        LocalApp["App Process (StatsD UDP 8125)"] -->|"Local UDP"| Agent
        ConfigFile["Local TOML + JSON (/opt/aws/amazon-cloudwatch-agent/etc/)"] -->|"Drives Collection"| Agent
    end

    SSM["AWS Systems Manager Parameter Store (JSON Config)"] -->|"amazon-cloudwatch-agent-ctl -a fetch-config"| ConfigFile
    IMDS["EC2 IMDSv2 (169.254.169.254)"] -->|"InstanceId, Tags, IAM Role Creds"| Agent

    Agent -->|"HTTPS 443 (TLS 1.2+) via IGW / NAT / VPC Endpoint"| CWMetrics["CloudWatch Metrics (Namespace: CWAgent)"]
    Agent -->|"HTTPS 443 (TLS 1.2+) via IGW / NAT / VPC Endpoint"| CWLogs["CloudWatch Log Groups & Streams"]
    CWMetrics -->|"Matched Exact Dimensions"| Alarm["CloudWatch Alarms (Mem / Disk)"]
    Alarm -->|"State -> ALARM"| SNS["Amazon SNS Notifications"]
```

### Internal Components & Data Flow
1. **Configuration Layer**: You author a human-readable JSON file (manually or via `/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard`) and store it either locally or centrally in SSM Parameter Store. When `amazon-cloudwatch-agent-ctl -a fetch-config` executes, the translator validates the schema and compiles it into `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.toml` and `common-config.toml`.
2. **Metadata Enrichment (`IMDSv2`)**: The agent queries the EC2 Instance Metadata Service (`169.254.169.254`) using session-based IMDSv2 tokens to retrieve the IAM Instance Profile temporary credentials and metadata dimensions (`InstanceId`, `ImageId`, `InstanceType`, `AutoScalingGroupName`).
3. **Collection Plugins**:
   - **Metrics plugins** sample CPU, memory (`mem`), swap, disk (`disk`), disk I/O (`diskio`), network (`net`), and process stats (`procstat`) at `metrics_collection_interval` (default `60s`; supports `1s`–`60s` high resolution).
   - **Log tailer** tracks inode + byte offsets under `/opt/aws/amazon-cloudwatch-agent/logs/state/` so log lines are neither lost nor duplicated across agent restarts or log rotation (`copytruncate` or `rename`).
4. **Transport Layer**: Batched `PutMetricData` payloads go to `monitoring.us-east-1.amazonaws.com` and `PutLogEvents` payloads go to `logs.us-east-1.amazonaws.com` over TLS 1.2+ (TCP port `443`).

---

## 3. Prerequisites

1. **AWS Region**: **`us-east-1` (`N. Virginia`)** for all CloudWatch metrics, log groups, alarms, and SSM parameters.
2. **IAM Role & Permissions**:
   - Every EC2 instance running the agent MUST have an IAM Instance Profile attached (e.g., `LabRole` / `game-ec2-profile` in competitions, or a custom role).
   - **Required Managed Policy on the EC2 Instance Role**: **`CloudWatchAgentServerPolicy`**, which grants:
     - `cloudwatch:PutMetricData`
     - `ec2:DescribeVolumes`, `ec2:DescribeTags`
     - `logs:PutLogEvents`, `logs:DescribeLogStreams`, `logs:DescribeLogGroups`, `logs:CreateLogStream`, `logs:CreateLogGroup`, `logs:PutRetentionPolicy`
     - `ssm:GetParameter` (required to fetch configurations stored in SSM Parameter Store!)
   - **Additional Policy for SSM Automation**: Attach **`AmazonSSMManagedInstanceCore`** so AWS Systems Manager Run Command can remotely install and configure the agent without SSH.
   - *(Note: `CloudWatchAgentAdminPolicy` is ONLY needed on an admin workstation/EC2 if that instance itself pushes new configs to SSM Parameter Store via `ssm:PutParameter`; never grant admin write access to all fleet servers.)*
3. **Network Connectivity**:
   - Public EC2 instances require an Internet Gateway (`0.0.0.0/0 -> igw-xxx`) and outbound SG port `443`.
   - Private EC2 instances require EITHER a [NAT Gateway](../02-Networking/nat-gateway.md) route OR three [VPC Interface Endpoints](../02-Networking/vpc-endpoints.md):
     - `com.amazonaws.us-east-1.monitoring`
     - `com.amazonaws.us-east-1.logs`
     - `com.amazonaws.us-east-1.ssm` (plus `ec2messages` and `ssmmessages` if using SSM Run Command / Session Manager).
4. **Target OS & Local Tools**:
   - Supported Linux (`Amazon Linux 2023`, `Amazon Linux 2`, `Ubuntu`, `RHEL`) or Windows Server.
   - Local workstation tools: **AWS CLI v2**, `jq`, and `df -Th` / `lsblk` on the EC2 instance to verify actual mounted filesystem types (`xfs` vs `ext4`).

---

## 4. AWS Console: Complete Implementation

### Step 1: Attach IAM Role to EC2 Instance
1. Open the AWS Management Console in **`us-east-1`**, search **`IAM`**, and click **Roles** -> **Create role**.
2. **Trusted entity type**: Select **AWS service** -> Use case: **EC2** -> **Next**.
3. **Add permissions**: Search and check BOTH **`CloudWatchAgentServerPolicy`** and **`AmazonSSMManagedInstanceCore`** -> **Next**.
4. **Role name**: Enter `EC2-CloudWatchAgent-Role` -> **Create role**.
5. Navigate to **EC2** -> **Instances** -> select your target instance -> **Actions** -> **Security** -> **Modify IAM role** -> select `EC2-CloudWatchAgent-Role` -> **Update IAM role**. *(In competition accounts with `LabRole` or `game-ec2-profile`, verify those policies exist and skip creating a new role if IAM creation is restricted.)*

### Step 2: Store the Agent Configuration in SSM Parameter Store
1. In the top search bar, search **`Systems Manager`** -> left menu under **Application Management**, click **Parameter Store** -> **Create parameter**.
2. Configure fields:
   - **Name**: `AmazonCloudWatch-linux-standard` *(Using the `AmazonCloudWatch-` prefix follows AWS best practice and works cleanly with `CloudWatchAgentServerPolicy`)*
   - **Tier**: **Standard** (*Why*: Config JSONs under 4 KB are free in Standard tier; choose `Intelligent-Tiering` only if >4 KB or required by marking scheme).
   - **Type**: **String** (*Why*: CloudWatch Agent config contains non-secret collection definitions and is read natively by `AmazonCloudWatch-ManageAgent`).
   - **Data type**: `text`
   - **Value**: Paste the JSON configuration:
     ```json
     {
       "agent": {
         "metrics_collection_interval": 60,
         "run_as_user": "root"
       },
       "logs": {
         "logs_collected": {
           "files": {
             "collect_list": [
               {
                 "file_path": "/var/log/messages",
                 "log_group_name": "/ec2/prod/system",
                 "log_stream_name": "{instance_id}/messages",
                 "retention_in_days": 30
               },
               {
                 "file_path": "/var/log/nginx/error.log",
                 "log_group_name": "/ec2/prod/nginx",
                 "log_stream_name": "{instance_id}/nginx-error",
                 "retention_in_days": 30
               }
             ]
           }
         }
       },
       "metrics": {
         "namespace": "CWAgent",
         "append_dimensions": {
           "InstanceId": "${aws:InstanceId}"
         },
         "metrics_collected": {
           "mem": {
             "measurement": ["mem_used_percent"],
             "metrics_collection_interval": 60
           },
           "disk": {
             "measurement": ["used_percent"],
             "metrics_collection_interval": 60,
             "resources": ["/"]
           }
         }
       }
     }
     ```
   - **Tags**: `env=production`, `owner=<competitor-id>`.
3. Click **Create parameter**.

### Step 3: Install and Start the CloudWatch Agent via SSM Run Command (Zero SSH)
1. In **Systems Manager**, left menu -> **Node Management** -> **Run Command** -> **Run command**.
2. **Command document**: Select **`AWS-ConfigureAWSPackage`**.
   - **Action**: `Install`
   - **Name**: `AmazonCloudWatchAgent` (*Exact case-sensitive package name*)
   - **Version**: Leave empty for `latest`.
3. **Target selection**: Choose **Specify instance tags** (`env=production`) or **Choose instances manually** -> select your EC2 instance -> click **Run** and wait until Status = `Success`.
4. Click **Run command** a second time to apply the SSM Parameter Store config:
   - **Command document**: Select **`AmazonCloudWatch-ManageAgent`**.
   - **Action**: `configure`
   - **Mode**: `ec2`
   - **Optional Configuration Source**: `ssm`
   - **Optional Configuration Location**: `AmazonCloudWatch-linux-standard`
   - **Optional Restart**: `yes`
5. Select the same target EC2 instance and click **Run**. Confirm **Status** = `Success`.

### Step 4: Verify Metrics and Create Exact-Dimension Alarms in CloudWatch Console
1. Search **`CloudWatch`** -> left menu **Metrics** -> **All metrics**.
2. Wait `1`–`2` minutes, then click the **`CWAgent`** custom namespace.
3. Click **`InstanceId`** for `mem_used_percent`, and click **`InstanceId, fstype, path`** (or exact displayed dimension group) for `disk_used_percent`.
   - *Why check exact dimension groups first?* Creating an alarm directly from the graphed metric guarantees your alarm dimensions (`path=/`, `fstype=xfs`, `device=nvme0n1p1`, `InstanceId=i-xxx`) match the emitted metric 100%, preventing `INSUFFICIENT_DATA`.
4. Check the box next to `mem_used_percent`, switch to **Graphed metrics** tab, and click the bell icon (**Create alarm**):
   - **Statistic**: `Average`, **Period**: `1 minute`.
   - **Threshold type**: `Static` -> **Greater** than `80`.
   - **Additional configuration**: Datapoints to alarm `2 out of 2`; Missing data treatment: **Treat missing data as missing** (or `notBreaching` if ASG terminates instances).
   - **Notification**: Select existing [SNS Topic](./sns-notifications.md) -> Name `EC2-High-Memory-<INSTANCE_ID>` -> **Create alarm**.

---

## 5. AWS CLI: Complete Implementation

Set your region and base variables cleanly in Bash/Linux (or PowerShell equivalents):

```bash
export AWS_REGION="us-east-1"
export ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
export INSTANCE_ID="<YOUR_EC2_INSTANCE_ID>"
export PARAM_NAME="AmazonCloudWatch-linux-standard"
```

### 1. Create IAM Role, Attach `CloudWatchAgentServerPolicy`, and Bind Instance Profile
*(Skip if using pre-provisioned `LabRole` or `game-ec2-profile`.)*

```bash
cat > ec2-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role \
  --role-name EC2-CloudWatchAgent-Role \
  --assume-role-policy-document file://ec2-trust.json

aws iam attach-role-policy \
  --role-name EC2-CloudWatchAgent-Role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy

aws iam attach-role-policy \
  --role-name EC2-CloudWatchAgent-Role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

aws iam create-instance-profile --instance-profile-name EC2-CloudWatchAgent-Profile
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2-CloudWatchAgent-Profile \
  --role-name EC2-CloudWatchAgent-Role

# Wait ~10s for IAM propagation before associating
sleep 10
aws ec2 associate-iam-instance-profile \
  --instance-id "$INSTANCE_ID" \
  --iam-instance-profile Name=EC2-CloudWatchAgent-Profile \
  --region "$AWS_REGION"
```
- **What it does**: Grants the EC2 instance IMDSv2 credentials authorized to write CloudWatch Metrics/Logs, read SSM parameters, and execute SSM Run Commands.
- **Expected output**: JSON containing `AssociationId` and `"State": "associating"`. Capture `<INSTANCE_ID>`.

### 2. Store Unified Agent Config JSON in SSM Parameter Store
```bash
cat > cw-agent-config.json << 'EOF'
{
  "agent": {
    "metrics_collection_interval": 60,
    "run_as_user": "root"
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/messages",
            "log_group_name": "/ec2/prod/system",
            "log_stream_name": "{instance_id}/messages",
            "retention_in_days": 30
          }
        ]
      }
    }
  },
  "metrics": {
    "namespace": "CWAgent",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": ["used_percent"],
        "metrics_collection_interval": 60,
        "resources": ["/"],
        "drop_device": true
      }
    }
  }
}
EOF

aws ssm put-parameter \
  --name "$PARAM_NAME" \
  --type "String" \
  --value file://cw-agent-config.json \
  --overwrite \
  --tags Key=env,Value=production \
  --region "$AWS_REGION"
```
- **Key parameters**:
  - `--name`: Parameter identifier fetched later by `ssm:$PARAM_NAME`.
  - `"drop_device": true`: Prevents attaching volatile block device names (`nvme0n1p1` vs `xvda1`) as extra dimensions on `disk_used_percent`, keeping alarms portable across instance types!
  - `"retention_in_days": 30`: Sets log retention automatically when the agent creates the log group (prevents infinite log storage cost).
- **Expected output**: `{"Version": 1, "Tier": "Standard"}`. Capture `<PARAM_NAME>`.

### 3. Install & Start Agent Remotely via SSM Run Command (or Direct OS CLI)

**Method A — Remote Fleet Install via AWS SSM Run Command (Recommended, Zero SSH):**
```bash
# Install amazon-cloudwatch-agent package
CMD_ID_INSTALL=$(aws ssm send-command \
  --document-name "AWS-ConfigureAWSPackage" \
  --targets "Key=InstanceIds,Values=${INSTANCE_ID}" \
  --parameters '{"action":["Install"],"name":["AmazonCloudWatchAgent"]}' \
  --region "$AWS_REGION" \
  --query 'Command.CommandId' --output text)

aws ssm wait command-executed --command-id "$CMD_ID_INSTALL" --instance-id "$INSTANCE_ID" --region "$AWS_REGION"

# Fetch config from SSM Parameter Store and start daemon
CMD_ID_CFG=$(aws ssm send-command \
  --document-name "AmazonCloudWatch-ManageAgent" \
  --targets "Key=InstanceIds,Values=${INSTANCE_ID}" \
  --parameters "{\"action\":[\"configure\"],\"mode\":[\"ec2\"],\"optionalConfigurationSource\":[\"ssm\"],\"optionalConfigurationLocation\":[\"${PARAM_NAME}\"],\"optionalRestart\":[\"yes\"]}" \
  --region "$AWS_REGION" \
  --query 'Command.CommandId' --output text)

aws ssm wait command-executed --command-id "$CMD_ID_CFG" --instance-id "$INSTANCE_ID" --region "$AWS_REGION"
```
- **Expected output**: Exits cleanly with code `0` after `wait command-executed` confirms `Success`.

**Method B — Direct Shell Execution on EC2 (SSM Session Manager):**
```bash
# Amazon Linux 2023 / AL2
sudo dnf install -y amazon-cloudwatch-agent || sudo yum install -y amazon-cloudwatch-agent

# Fetch config from SSM Parameter Store (-c ssm:<name>) and start (-s)
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c ssm:AmazonCloudWatch-linux-standard

# Verify daemon status
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```
- **Expected output**:
  ```json
  {
    "status": "running",
    "starttime": "2026-12-27T07:45:12+0000",
    "configstatus": "configured",
    "version": "1.300049.1"
  }
  ```

### 4. Verify Emitted Metric Dimensions & Create Alarms
```bash
# Inspect EXACT dimensions emitted before creating any disk alarm!
aws cloudwatch list-metrics \
  --namespace "CWAgent" \
  --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
  --region "$AWS_REGION"
```
- **Expected output**:
  ```json
  {
    "Metrics": [
      {
        "Namespace": "CWAgent",
        "MetricName": "mem_used_percent",
        "Dimensions": [{"Name": "InstanceId", "Value": "i-0abc123456789def0"}]
      },
      {
        "Namespace": "CWAgent",
        "MetricName": "disk_used_percent",
        "Dimensions": [
          {"Name": "path", "Value": "/"},
          {"Name": "InstanceId", "Value": "i-0abc123456789def0"},
          {"Name": "fstype", "Value": "xfs"}
        ]
      }
    ]
  }
  ```

```bash
export SNS_TOPIC_ARN="arn:aws:sns:us-east-1:${ACCOUNT_ID}:ops-critical-alerts"

# Create Memory Alarm (>80% for 2 consecutive 60s periods)
aws cloudwatch put-metric-alarm \
  --alarm-name "EC2-High-Memory-${INSTANCE_ID}" \
  --alarm-description "Memory exceeded 80%. Runbook: https://wiki.internal/runbooks/ec2-oom" \
  --namespace "CWAgent" \
  --metric-name "mem_used_percent" \
  --statistic "Average" \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator "GreaterThanThreshold" \
  --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
  --alarm-actions "$SNS_TOPIC_ARN" \
  --ok-actions "$SNS_TOPIC_ARN" \
  --region "$AWS_REGION"

# Create Disk Alarm matching exact fstype (e.g., xfs on AL2023/AL2 or ext4 on Ubuntu)
aws cloudwatch put-metric-alarm \
  --alarm-name "EC2-High-Disk-${INSTANCE_ID}" \
  --alarm-description "Root disk exceeded 85%. Runbook: https://wiki.internal/runbooks/disk-full" \
  --namespace "CWAgent" \
  --metric-name "disk_used_percent" \
  --statistic "Average" \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 85 \
  --comparison-operator "GreaterThanThreshold" \
  --dimensions Name=InstanceId,Value="$INSTANCE_ID" Name=path,Value=/ Name=fstype,Value=xfs \
  --alarm-actions "$SNS_TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 5. Modify, Stop, and Cleanup
```bash
# Append an extra configuration snippet without overwriting existing config
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a append-config -m ec2 -s -c file:/tmp/extra-app-logs.json

# Stop agent locally (or via SSM AmazonCloudWatch-ManageAgent action=stop)
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a stop

# Cleanup AWS resources
aws cloudwatch delete-alarms --alarm-names "EC2-High-Memory-${INSTANCE_ID}" "EC2-High-Disk-${INSTANCE_ID}" --region "$AWS_REGION"
aws ssm delete-parameter --name "$PARAM_NAME" --region "$AWS_REGION"
aws logs delete-log-group --log-group-name "/ec2/prod/system" --region "$AWS_REGION"
```

---

## 6. Start / Stop / Enable / Disable / Restart Lifecycle

Unlike serverless CloudWatch Alarms or EventBridge, the Unified CloudWatch Agent combines **control-plane configuration** (SSM Parameter Store) with a **host-managed OS systemd service** (`amazon-cloudwatch-agent.service` on Linux, `AmazonCloudWatchAgent` service on Windows).

| Lifecycle Stage | Action / Trigger | Technical Effect |
|---|---|---|
| **Install** | `dnf install amazon-cloudwatch-agent` or `AWS-ConfigureAWSPackage` | Installs binaries in `/opt/aws/amazon-cloudwatch-agent/` without starting telemetry |
| **Configure & Start** | `amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c ssm:<name>` | Translates JSON -> `.toml`, writes state, enables systemd autostart on boot, and starts daemon |
| **Append Config** | `amazon-cloudwatch-agent-ctl -a append-config -m ec2 -s -c ...` | Merges additional log files/metrics (stored in `/etc/amazon-cloudwatch-agent.d/`) and restarts |
| **Restart** | `systemctl restart amazon-cloudwatch-agent` or SSM `optionalRestart=yes` | Reloads compiled `.toml` configuration; preserves log file byte offsets |
| **Stop / Disable** | `amazon-cloudwatch-agent-ctl -a stop` or `systemctl disable --now amazon-cloudwatch-agent` | Stops metric/log emission; **within ~5–15 minutes, matching CloudWatch Alarms enter `INSUFFICIENT_DATA`** |
| **EC2 Stop vs Terminate** | Stop EC2 instance (`stop-instances`) vs Terminate | Stopped EC2 stops emitting `CWAgent` metrics (no custom-metric cost while stopped, though CloudWatch Alarms remain billed unless deleted); Terminated EC2 requires cleaning up per-instance alarms |
| **Remove** | `amazon-cloudwatch-agent-ctl -a stop` -> `dnf remove -y amazon-cloudwatch-agent` | Uninstalls agent cleanly from host OS |

---

## 7. Service-to-Service Integration

```mermaid
flowchart TB
    subgraph PrivateSubnet["Private Subnet (No Public IP / Zero Internet Exposure)"]
        EC2["EC2 App Server (IMDSv2 + CloudWatchAgentServerPolicy)"]
    end

    subgraph VPCEndpoints["VPC Interface Endpoints (SG Port 443)"]
        VPCE_SSM["SSM Endpoint (ssm + ssmmessages)"]
        VPCE_CW["CloudWatch Monitoring Endpoint"]
        VPCE_Logs["CloudWatch Logs Endpoint"]
    end

    EC2 <-->|"Fetch JSON Config / Run Command"| VPCE_SSM
    EC2 -->|"PutMetricData (CWAgent)"| VPCE_CW
    EC2 -->|"PutLogEvents (/ec2/prod/*)"| VPCE_Logs

    VPCE_SSM --> SSM["SSM Parameter Store (AmazonCloudWatch-linux)"]
    VPCE_CW --> CWMetrics["CloudWatch Metrics & Alarms"]
    VPCE_Logs --> CWLogs["CloudWatch Logs (KMS Encrypted, 30d Retention)"]
    CWLogs -->|"Subscription Filter / Metric Filter"| Lambda["Logs Insights & Alert Enrichment"]
    CWMetrics -->|"State -> ALARM"| SNS["SNS Topic -> Email / Chatbot"]
```

### Integration 1: EC2 + SSM Parameter Store + SSM Run Command
- **Purpose**: Zero-touch, repeatable fleet deployment without SSH keys or bastion hosts.
- **Prerequisites**: `AmazonSSMManagedInstanceCore` + `CloudWatchAgentServerPolicy` on EC2 IAM role; SSM Parameter created in `us-east-1`.
- **Network**: TCP `443` outbound from EC2 to SSM and CloudWatch endpoints (via NAT Gateway or VPC Endpoints).
- **Testing**: Execute `aws ssm get-command-invocation --command-id "$CMD_ID_CFG" --instance-id "$INSTANCE_ID"` and verify `"Status": "Success"`.
- **Troubleshooting**: If instance does not appear in SSM Fleet Manager, check `amazon-ssm-agent` status and verify outbound TCP `443` + IAM role attachment.

### Integration 2: CloudWatch Agent + CloudWatch Logs + Metric Filters / Insights
- **Purpose**: Consolidate OS security logs (`/var/log/secure`), Apache/Nginx logs, and JSON application logs into CloudWatch Logs with automatic retention and metric extraction (`B17` / `S1-17` patterns).
- **Configuration**: Define `log_group_name`, `log_stream_name` (use `{instance_id}` placeholder so nodes never collide), `timestamp_format` (for multiline Java/Python stack traces use `multi_line_start_pattern`), and `retention_in_days`.
- **Testing**: Append a test line (`logger "CWAGENT_VERIFY_OK"`) on the EC2 host and run `aws logs tail /ec2/prod/system --since 5m --region us-east-1`.

### Integration 3: Private VPC Subnets + Interface VPC Endpoints (Zero NAT Cost / Air-Gapped)
- **Purpose**: Ship metrics and logs privately across the AWS backbone without traversing a NAT Gateway or public internet.
- **Prerequisites**: VPC with `enableDnsSupport=true` and `enableDnsHostnames=true`. Create Interface Endpoints for `monitoring`, `logs`, and `ssm` with Private DNS enabled and Security Group allowing TCP `443` from the EC2 Security Group.
- **Verification**: On the EC2 host, run `dig +short monitoring.us-east-1.amazonaws.com` — it MUST resolve to a private VPC subnet IP (`10.x.x.x`), NOT a public IP!

---

## 8. Security and Encryption

- **Encryption in Transit**: All CloudWatch Agent API calls (`PutMetricData`, `PutLogEvents`, `GetParameter`) strictly enforce **TLS 1.2+ over HTTPS (443)**. Disabling TLS verification is unsupported and insecure.
- **Encryption at Rest**:
  - **SSM Parameter Store**: While standard agent configs (`String`) contain non-sensitive paths, if you store custom collector configs as `SecureString` encrypted with a Customer Managed KMS Key (`CMK`), grant the EC2 IAM Role `kms:Decrypt` on that KMS key.
  - **CloudWatch Log Groups**: By default encrypted with AWS-owned keys. For strict compliance, create Log Groups beforehand (or associate afterward) with a **Customer Managed KMS Key** (`--kms-key-id`). **CRITICAL**: The KMS Key Policy MUST include the regional service principal `logs.us-east-1.amazonaws.com` with `kms:Encrypt*`, `kms:Decrypt*`, `kms:ReEncrypt*`, `kms:GenerateDataKey*`, and `kms:Describe*` conditioned on `kms:EncryptionContext:aws:logs:arn`!
- **IAM Least Privilege**:
  - Never attach `AdministratorAccess` or `CloudWatchFullAccess` to EC2 instances. Use `CloudWatchAgentServerPolicy`, or further constrain `cloudwatch:PutMetricData` using condition `"StringEquals": {"cloudwatch:namespace": "CWAgent"}`.
- **OS Privilege Hygiene (`run_as_user`)**:
  - Running as `"root"` is convenient for reading `/var/log/messages` or `/var/log/secure`, whereas `"cwagent"` provides OS least privilege (requires adding `cwagent` user to log-owning groups like `adm` or `nginx` and setting directory permissions).
- **IMDSv2 Compatibility**:
  - Enforce **IMDSv2 (`HttpTokens: required`)** on EC2 instances. The modern CloudWatch Agent natively supports IMDSv2; if running inside Docker on EC2, set `HttpPutResponseHopLimit: 2` so the container bridge hop can reach IMDSv2.

### Security Checklist
- **[Mandatory]** Attach `CloudWatchAgentServerPolicy` via an IAM Instance Profile (`LabRole` / `EC2-CloudWatchAgent-Role`) — never embed static `AWS_ACCESS_KEY_ID` inside `/root/.aws/credentials`.
- **[Mandatory]** Allow only outbound TCP `443` for CloudWatch/SSM telemetry; never open inbound firewall/SG ports for the CloudWatch Agent.
- **[Recommended]** Encrypt sensitive CloudWatch Log Groups with a KMS CMK and enforce `retention_in_days` (e.g., `30` or `90` days).
- **[Recommended]** Use VPC Interface Endpoints (`monitoring`, `logs`, `ssm`) for private subnets to prevent traffic traversing the internet and eliminate NAT data processing charges.
- **[Recommended]** Enforce IMDSv2 (`HttpTokens=required`) on all EC2 hosts.
- **[Optional]** Run the daemon as `"cwagent"` instead of `"root"` with filesystem ACLs (`setfacl -m u:cwagent:rx /var/log/nginx`) on hardened production hosts.
- **[Competition-Specific]** In `us-east-1`, verify `LabRole` / `game-ec2-profile` permissions before attempting to create custom IAM roles; set explicit `retention_in_days` to preserve Cost Ratio `[CR]`.

---

## 9. Monitoring

- **Agent Health Self-Monitoring**:
  - Agent internal logs live at `/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log` (Linux) or `C:\ProgramData\Amazon\AmazonCloudWatchAgent\Logs\amazon-cloudwatch-agent.log` (Windows).
  - You can monitor the agent process itself using the `procstat` plugin (`"pattern": "amazon-cloudwatch-agent"`) or CloudWatch Logs metrics (`AWS/Logs`: `IncomingLogEvents`, `IncomingBytes`).
- **Unified EC2 Dashboard Widgets**:
  - Combine hypervisor metrics (`AWS/EC2`: `CPUUtilization`, `NetworkIn`, `NetworkOut`, `StatusCheckFailed`) with agent OS metrics (`CWAgent`: `mem_used_percent`, `disk_used_percent`) and a Logs Insights widget showing recent `ERROR` lines from `/ec2/prod/system`.
- **CloudTrail Auditing**:
  - CloudTrail records control-plane actions (`ssm:PutParameter`, `ssm:SendCommand`, `logs:CreateLogGroup`, `logs:PutRetentionPolicy`, `cloudwatch:PutMetricAlarm`). High-volume data-plane `PutMetricData` calls are not written to CloudTrail management events.

---

## 10. Verification

Run these checks end-to-end after deployment:

1. **Daemon Running & Configured (On EC2)**:
   ```bash
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
   ```
   - **Pass Indicator**: `"status": "running"` and `"configstatus": "configured"`.
2. **Metrics Emitted with Exact Dimensions (From Workstation / CLI)**:
   ```bash
   aws cloudwatch list-metrics --namespace CWAgent \
     --dimensions Name=InstanceId,Value="$INSTANCE_ID" --region us-east-1
   ```
   - **Pass Indicator**: Both `mem_used_percent` and `disk_used_percent` appear with exact expected dimensions (`InstanceId`, `path`, `fstype`).
3. **Datapoints Arriving Continuously**:
   ```bash
   aws cloudwatch get-metric-statistics \
     --namespace CWAgent --metric-name mem_used_percent \
     --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
     --start-time "$(date -u -d '10 minutes ago' +%Y-%m-%dT%H:%M:%SZ)" \
     --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
     --period 60 --statistics Average --region us-east-1
   ```
   - **Pass Indicator**: `Datapoints` array contains non-empty numeric `Average` values every `60` seconds.
4. **Logs Flowing**:
   ```bash
   aws logs describe-log-streams --log-group-name "/ec2/prod/system" --region us-east-1
   ```
   - **Pass Indicator**: Log stream `<INSTANCE_ID>/messages` exists with a recent `lastEventTimestamp`.
5. **Alarm State Transitioned Out of `INSUFFICIENT_DATA`**:
   ```bash
   aws cloudwatch describe-alarms --alarm-names "EC2-High-Memory-${INSTANCE_ID}" "EC2-High-Disk-${INSTANCE_ID}" \
     --query 'MetricAlarms[*].{Name:AlarmName,State:StateValue,Reason:StateReason}' --region us-east-1
   ```
   - **Pass Indicator**: `State` is `OK` (or `ALARM` if breaching) — **NEVER `INSUFFICIENT_DATA`** after 3–5 minutes!

---

## 11. Troubleshooting

### Issue 1: Disk Alarm Stuck in `INSUFFICIENT_DATA` (`fstype` / `path` / `device` Dimension Mismatch)
- **Symptom**: `disk_used_percent` graphs properly in the CloudWatch Console, **but** your CLI/Terraform-created CloudWatch Alarm stays permanently in `INSUFFICIENT_DATA` (`"Insufficient Data: 2 datapoints were unknown"`).
- **Diagnosis**: CloudWatch treats ANY difference in dimension key-value pairs as a **completely distinct metric series**. By default, `disk_used_percent` emits **`InstanceId` + `path` + `fstype` + `device`** (and possibly `ImageId`, `InstanceType`, `AutoScalingGroupName` if included in `append_dimensions` by the config wizard!). If your alarm specifies `fstype=ext4` when Amazon Linux 2023/AL2 uses **`xfs`**, or omits `device=nvme0n1p1` / `ImageId` that the agent actually sent, the alarm queries an empty series.
- **Diagnostic Commands**:
  ```bash
  # 1. Check actual filesystem type on EC2
  df -Th /
  # 2. List the EXACT dimension array emitted to CloudWatch
  aws cloudwatch list-metrics --namespace CWAgent --metric-name disk_used_percent \
    --dimensions Name=InstanceId,Value="$INSTANCE_ID" --region us-east-1
  ```
- **Root Cause**: Mismatch between the dimensions attached by the agent JSON (`append_dimensions` / `drop_device` / OS `fstype`) and the `--dimensions` supplied to `put-metric-alarm`.
- **Fix**: Either update your alarm `--dimensions` to match **100% of the keys and exact values** returned by `list-metrics`, OR configure `"drop_device": true` and keep `"append_dimensions": {"InstanceId": "${aws:InstanceId}"}` minimal in `cw-agent-config.json` and re-fetch config.
- **Verification**: Wait `2`–`3` minutes and run `aws cloudwatch describe-alarms`; verify `StateValue` changes from `INSUFFICIENT_DATA` to `OK`.

### Issue 2: `AccessDeniedException` or `NoCredentialProviders` in Agent Log
- **Symptom**: Agent starts briefly or logs `AccessDenied: User: arn:aws:sts::...:assumed-role/... is not authorized to perform: cloudwatch:PutMetricData` (or `ssm:GetParameter` fails during `fetch-config`).
- **Diagnosis**: EC2 instance lacks an IAM Instance Profile with `CloudWatchAgentServerPolicy`, or a container running the agent hits IMDSv2 hop limit = `1`.
- **Diagnostic Commands**:
  ```bash
  sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
  aws ec2 describe-instances --instance-ids "$INSTANCE_ID" --query 'Reservations[0].Instances[0].IamInstanceProfile' --region us-east-1
  ```
- **Root Cause**: Missing IAM role/policy or IMDSv2 token retrieval blocked.
- **Fix**: Attach IAM role with `CloudWatchAgentServerPolicy`; if containerized on EC2, run `aws ec2 modify-instance-metadata-options --instance-id "$INSTANCE_ID" --http-put-response-hop-limit 2`.
- **Verification**: Re-run `amazon-cloudwatch-agent-ctl -a fetch-config` and verify zero `AccessDenied` entries in `amazon-cloudwatch-agent.log`.

### Issue 3: Log Files Not Appearing in CloudWatch Logs (`permission denied`)
- **Symptom**: `CWAgent` metrics appear normally, **but** `/var/log/messages` or `/var/log/secure` never creates a Log Stream.
- **Diagnosis**: Agent was configured with `"run_as_user": "cwagent"` instead of `"root"`, and the unprivileged `cwagent` user lacks read permission on root-owned `/var/log/messages`.
- **Diagnostic Commands**:
  ```bash
  sudo grep -i "permission denied" /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
  ls -la /var/log/messages
  ```
- **Root Cause**: Linux file mode `0600 root:root` blocks non-root `cwagent` daemon from reading file.
- **Fix**: Either set `"run_as_user": "root"` in `agent` block of SSM parameter config and re-run `fetch-config`, or grant POSIX ACL read access (`sudo setfacl -m u:cwagent:r /var/log/messages`).
- **Verification**: Run `aws logs describe-log-streams --log-group-name /ec2/prod/system` and confirm new stream timestamps advance.

### Issue 4: Agent Hangs / Connection Timeout in Private Subnet
- **Symptom**: `fetch-config` hangs or `amazon-cloudwatch-agent.log` logs `RequestError: send request failed caused by: Post "https://monitoring.us-east-1.amazonaws.com/": i/o timeout`.
- **Diagnosis**: Private EC2 instance has no outbound path to AWS public API endpoints.
- **Diagnostic Commands**:
  ```bash
  curl -Iv --connect-timeout 5 https://monitoring.us-east-1.amazonaws.com
  aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<SUBNET_ID> --region us-east-1
  ```
- **Root Cause**: Private subnet route table lacks `0.0.0.0/0 -> nat-xxx` AND lacks Interface VPC Endpoints (`monitoring`, `logs`, `ssm`), or Security Group blocks outbound TCP `443`.
- **Fix**: Add NAT Gateway route OR deploy Interface VPC Endpoints (`monitoring`, `logs`, `ssm`) with SG allowing TCP `443` from the EC2 Security Group.
- **Verification**: Re-test `curl -Iv https://monitoring.us-east-1.amazonaws.com` (TLS handshake succeeds) and verify `CWAgent` metrics populate.

---

## 12. Cost and Cleanup

### Pricing Dimensions & Cost Traps
- **Custom Metrics (`CWAgent` namespace)**: First 10 custom metrics are included in AWS Free Tier; beyond that, **$0.30 per metric/month** (first 10,000 metrics).
  - **CRITICAL COST TRAP**: Each **unique combination of dimensions** counts as a separate custom metric! If `append_dimensions` includes `ImageId`, `InstanceType`, `device`, AND `AutoScalingGroupName`, an ASG cycling 20 ephemeral EC2 instances generates dozens of distinct billed metric time-series! Strip unnecessary dimensions (`drop_device: true`, omit `ImageId`/`InstanceType` unless strictly needed).
- **CloudWatch Logs**: **$0.50 per GB ingested** + **$0.03 per GB/month archived**. Always configure `"retention_in_days"` (e.g., `7`–`30` days) so debug logs do not accumulate forever.
- **API Requests**: `PutMetricData` calls cost **$0.01 per 1,000 requests** (agent batches up to 20 metrics per request; increasing `metrics_collection_interval` from `10s` to `60s` cuts API calls by 6x!).
- **SSM Parameter Store**: Standard tier parameters (<= 4 KB) are **FREE**; Advanced / Intelligent-Tiering parameters cost **$0.05/parameter/month**.

### Dependency-Ordered Cleanup
```bash
# 1. Delete CloudWatch Alarms
aws cloudwatch delete-alarms \
  --alarm-names "EC2-High-Memory-${INSTANCE_ID}" "EC2-High-Disk-${INSTANCE_ID}" \
  --region us-east-1

# 2. Stop Agent on EC2 (via SSM or SSH)
aws ssm send-command \
  --document-name "AmazonCloudWatch-ManageAgent" \
  --targets "Key=InstanceIds,Values=${INSTANCE_ID}" \
  --parameters '{"action":["stop"],"mode":["ec2"]}' \
  --region us-east-1

# 3. Delete SSM Parameter and Log Groups
aws ssm delete-parameter --name "$PARAM_NAME" --region us-east-1
aws logs delete-log-group --log-group-name "/ec2/prod/system" --region us-east-1

# 4. (Only if created by you) Detach & Delete IAM Profile / Role
aws iam remove-role-from-instance-profile --instance-profile-name EC2-CloudWatchAgent-Profile --role-name EC2-CloudWatchAgent-Role
aws iam delete-instance-profile --instance-profile-name EC2-CloudWatchAgent-Profile
aws iam detach-role-policy --role-name EC2-CloudWatchAgent-Role --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws iam detach-role-policy --role-name EC2-CloudWatchAgent-Role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name EC2-CloudWatchAgent-Role
```

---

## 13. Competition Quick Notes

- **Rapid Execution Order (`us-east-1`)**:
  1. Check EC2 IAM role (`LabRole` / `game-ec2-profile`) -> ensure `CloudWatchAgentServerPolicy`.
  2. Check OS root filesystem (`df -Th /`) -> note `xfs` (AL2023/AL2) vs `ext4` (Ubuntu).
  3. Put lean JSON config into SSM Parameter Store (`AmazonCloudWatch-linux-standard`) keeping `"append_dimensions": {"InstanceId": "${aws:InstanceId}"}` and `"drop_device": true` + `"retention_in_days": 30`.
  4. Run `AWS-ConfigureAWSPackage` (`AmazonCloudWatchAgent`) -> `AmazonCloudWatch-ManageAgent` (`configure`, `ssm`).
  5. **ALWAYS run `aws cloudwatch list-metrics --namespace CWAgent`** BEFORE writing `put-metric-alarm` so your dimensions match 100%!
- **Common Exam Mistakes**:
  - Assuming `CPUUtilization` requires the CloudWatch Agent (it does NOT) or assuming `mem_used_percent` is a default EC2 metric (it IS NOT — requires agent!).
  - Hardcoding `fstype=ext4` on Amazon Linux (`xfs`), leaving disk alarms permanently in `INSUFFICIENT_DATA`.
  - Leaving `"ImageId"` and `"InstanceType"` inside `append_dimensions` without passing them in `put-metric-alarm --dimensions`.
  - Forgetting `retention_in_days` on log groups or leaving 1-second collection intervals running unnecessarily (hurts WSC2024 Cost Ratio `[CR]`).
- **One-Liner Verification Check**:
  ```bash
  aws cloudwatch list-metrics --namespace CWAgent --dimensions Name=InstanceId,Value=<INSTANCE_ID> --region us-east-1 --output table
  ```

---

## 14. Official References

- [Collecting Metrics and Logs from Amazon EC2 Instances with the CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [Manually Create or Edit the CloudWatch Agent Configuration File](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
- [Installing the CloudWatch Agent Using AWS Systems Manager](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance-fleet.html)
- [Troubleshooting the CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/troubleshooting-CloudWatch-Agent.html)
- [Related Handbook Guides: Practical Lab 4 — EC2 + CloudWatch](../14-Practical-Labs/lab-ec2-cloudwatch.md) | [SNS Notifications](./sns-notifications.md)
