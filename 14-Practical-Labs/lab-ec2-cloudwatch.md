# Practical 4: EC2 + CloudWatch Monitoring & Unified Agent

> **End-to-End Implementation Guide**: Default EC2 hypervisor metrics vs OS-level metrics (Memory & Disk), Basic vs Detailed monitoring, IAM Role for CloudWatch Agent, installing and configuring the Unified CloudWatch Agent via SSM/CLI, collecting Memory/Disk/Application Logs into CloudWatch Log Groups, creating CloudWatch Alarms -> SNS email/chat notifications, building a Dashboard, testing an alarm, and troubleshooting missing metrics/logs.

---

## 1. Architecture & Why Memory & Disk Need the CloudWatch Agent

```mermaid
flowchart LR
    Hypervisor["AWS EC2 Hypervisor (Nitro / Xen)"] -->|"Free 5-min Basic OR 1-min Detailed"| CW_Hyper["CloudWatch AWS/EC2 Namespace (CPU, Network, DiskOps, StatusCheck)"]
    OS["Guest OS (Linux / Windows) + App Logs"] -->|"Unified CloudWatch Agent (CWAgent)"| CW_Custom["CloudWatch CWAgent Namespace (mem_used_percent, disk_used_percent)"]
    OS -->|"Unified CloudWatch Agent"| CW_Logs["CloudWatch Log Groups (/ec2/app/messages, /var/log/httpd)"]
    CW_Hyper & CW_Custom --> Alarm["CloudWatch Alarms (High CPU / Low Disk / 5XX)"]
    Alarm -->|"State -> ALARM"| SNS["Amazon SNS Topic -> Email / Webhook / Chatbot"]
```

### Critical Concept: Why Memory and Disk Usage Are NOT Default EC2 Metrics
- **Hypervisor Boundary (Shared Responsibility)**: The AWS hypervisor sees physical CPU cycles, virtual NIC packets, EBS read/write block IOPS, and host hardware status — so `CPUUtilization`, `NetworkIn/Out`, `StatusCheckFailed`, and EBS volume `VolumeReadOps` are reported natively without OS access.
- **OS Internal Visibility**: AWS **cannot** read inside your guest OS kernel's page tables or filesystem inode tables without an in-guest agent! What the Linux kernel treats as "used RAM" vs "page cache/buffers" and how full `/` or `/var` filesystems are can ONLY be inspected from **inside the OS** via the **CloudWatch Unified Agent**.
- **Basic vs Detailed Monitoring**:
  - **Basic (Free, Default)**: Hypervisor metrics published at **5-minute** intervals.
  - **Detailed (Paid)**: Hypervisor metrics published at **1-minute** intervals (critical when Auto Scaling or alarms must react fast!).

---

## 2. Step-by-Step Implementation (Steps 1–12)

### Step 1–2: Enable Detailed Monitoring (Optional) & Create IAM Role for CloudWatch Agent
```bash
export AWS_REGION="us-east-1"

# Enable Detailed Monitoring (1-min interval) on an existing EC2
aws ec2 monitor-instances --instance-ids <INSTANCE_ID> --region $AWS_REGION

# Create IAM Role with CloudWatchAgentServerPolicy + AmazonSSMManagedInstanceCore
cat > cw-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]
}
EOF
aws iam create-role --role-name EC2CloudWatchAgentRole --assume-role-policy-document file://cw-trust.json
aws iam attach-role-policy --role-name EC2CloudWatchAgentRole --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws iam attach-role-policy --role-name EC2CloudWatchAgentRole --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name EC2CloudWatchAgentProfile
aws iam add-role-to-instance-profile --instance-profile-name EC2CloudWatchAgentProfile --role-name EC2CloudWatchAgentRole

aws ec2 associate-iam-instance-profile --instance-id <INSTANCE_ID> --iam-instance-profile Name=EC2CloudWatchAgentProfile --region $AWS_REGION
```
*(In competition accounts where `LabRole` or `game-ec2-profile` is pre-created, verify `CloudWatchAgentServerPolicy` or equivalent `cloudwatch:PutMetricData`, `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` permissions are present.)*

### Step 3–7: Install & Configure CloudWatch Agent (On EC2 via SSM / SSH)
1. **Install on Amazon Linux 2023 / AL2**:
   ```bash
   sudo dnf install -y amazon-cloudwatch-agent
   # (On Amazon Linux 2: sudo yum install -y amazon-cloudwatch-agent)
   # (On Ubuntu: wget https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb && sudo dpkg -i -E ./amazon-cloudwatch-agent.deb)
   ```
2. **Create CloudWatch Log Group first (with 30-day retention to control costs)**:
   ```bash
   aws logs create-log-group --log-group-name /odisha-lab/ec2/webapp --region $AWS_REGION
   aws logs put-retention-policy --log-group-name /odisha-lab/ec2/webapp --retention-in-days 30 --region $AWS_REGION
   ```
3. **Create `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`** (collects Memory, Disk `/`, CPU, and `/var/log/messages` + `/var/log/httpd/access_log`):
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
               "log_group_name": "/odisha-lab/ec2/webapp",
               "log_stream_name": "{instance_id}/messages"
             },
             {
               "file_path": "/var/log/httpd/access_log",
               "log_group_name": "/odisha-lab/ec2/webapp",
               "log_stream_name": "{instance_id}/httpd-access"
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
         },
         "cpu": {
           "measurement": ["cpu_usage_idle", "cpu_usage_user", "cpu_usage_system"],
           "metrics_collection_interval": 60,
           "totalcpu": true
         }
       }
     }
   }
   ```
4. **Start & Enable CloudWatch Agent**:
   ```bash
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
     -a fetch-config -m ec2 -s \
     -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json

   # Verify agent service status
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
   ```

### Step 8–11: Create SNS Topic, CloudWatch Alarm, and Dashboard
```bash
# 1. Create SNS Topic & Email Subscription (Remember to click Confirm Subscription in email!)
TOPIC_ARN=$(aws sns create-topic --name ec2-ops-alerts --region $AWS_REGION --query 'TopicArn' --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint ops-team@example.com --region $AWS_REGION

# 2. Create Alarm on High CPU (>75% for 2 consecutive 1-min periods)
aws cloudwatch put-metric-alarm \
  --alarm-name "EC2-High-CPU-<INSTANCE_ID>" \
  --alarm-description "Trigger when CPU > 75% for 2 mins. Runbook: check top/ps via SSM." \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 75 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=InstanceId,Value=<INSTANCE_ID> \
  --alarm-actions $TOPIC_ARN \
  --ok-actions $TOPIC_ARN \
  --region $AWS_REGION

# 3. Create Alarm on Disk Usage (>85% via CWAgent namespace)
aws cloudwatch put-metric-alarm \
  --alarm-name "EC2-High-Disk-<INSTANCE_ID>" \
  --metric-name disk_used_percent \
  --namespace CWAgent \
  --statistic Average \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 85 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=InstanceId,Value=<INSTANCE_ID> Name=path,Value=/ Name=fstype,Value=xfs \
  --alarm-actions $TOPIC_ARN \
  --region $AWS_REGION
```
*(Console Dashboard: CloudWatch -> **Dashboards** -> **Create dashboard** -> `EC2-Health-Dashboard` -> Add Line widget for `AWS/EC2 CPUUtilization`, `CWAgent mem_used_percent`, `CWAgent disk_used_percent`, and a Logs table widget querying `/odisha-lab/ec2/webapp`.)*

### Step 12: Test Alarm & Verify
1. Force alarm state immediately via CLI without spiking CPU:
   ```bash
   aws cloudwatch set-alarm-state --alarm-name "EC2-High-CPU-<INSTANCE_ID>" \
     --state-value ALARM --state-reason "Testing SNS notification pipeline" --region $AWS_REGION
   ```
2. Or generate real CPU load inside EC2: `yes > /dev/null &` (kill afterwards with `killall yes`).
3. Verify `CWAgent` metrics exist:
   ```bash
   aws cloudwatch list-metrics --namespace CWAgent --dimensions Name=InstanceId,Value=<INSTANCE_ID> --region $AWS_REGION
   ```

---

## 3. Troubleshooting Missing Metrics & Logs (Step 13)
| Symptom | Root Cause | Diagnostic Command | Fix |
|---|---|---|---|
| `CWAgent` namespace missing in CloudWatch | Agent stopped, no IAM `cloudwatch:PutMetricData`, or private subnet lacks `monitoring` endpoint/NAT | `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status` & `/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log` | Attach `CloudWatchAgentServerPolicy`; verify `443` egress to `monitoring.us-east-1.amazonaws.com` |
| Disk Alarm stays in `INSUFFICIENT_DATA` | Missing exact dimensions (`path`, `device`, `fstype` like `xfs` vs `ext4`)! | `aws cloudwatch list-metrics --namespace CWAgent --metric-name disk_used_percent` | Copy **exact dimensions** printed by `list-metrics` into `put-metric-alarm`! |
| Log stream missing | Log file path doesn't exist yet OR `cwagent` user lacks read permission | `ls -l /var/log/httpd/access_log` | Ensure `"run_as_user": "root"` (or grant `adm` group ACL) and confirm target log file exists |
