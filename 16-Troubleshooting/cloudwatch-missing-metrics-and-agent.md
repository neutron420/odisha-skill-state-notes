# Troubleshooting: CloudWatch Missing Metrics & CloudWatch Agent Errors

- **Symptom**: Memory (`mem_used_percent`), Disk (`disk_used_percent`), or EC2 log groups do not appear in CloudWatch, or Alarms stay stuck in `INSUFFICIENT_DATA`.
- **Diagnosis**: Remember default EC2 metrics never include RAM/Disk. Inspect CloudWatch Agent status, IAM Instance Profile (`CloudWatchAgentServerPolicy`), outbound TCP `443` reachability, and exact metric Dimensions!
- **Diagnostic Commands**:
  ```bash
  # On EC2:
  sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
  sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
  # From CLI:
  aws cloudwatch list-metrics --namespace CWAgent --dimensions Name=InstanceId,Value=<ID> --region us-east-1
  aws cloudwatch describe-alarms --alarm-names <ALARM_NAME> --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **`INSUFFICIENT_DATA` on Disk / ALB Alarm**: Dimension mismatch! CloudWatch requires **every** dimension emitted by the metric (e.g., `disk_used_percent` emits `InstanceId`, `path`, `device`, `fstype` like `xfs`; ALB metrics require `LoadBalancer` suffix `app/<name>/<id>`, NOT full ARN!). Copy exact dimensions from `aws cloudwatch list-metrics`.
  2. **Agent `AccessDenied`**: Instance role lacks `CloudWatchAgentServerPolicy` -> attach policy and restart agent.
  3. **Timeout in Private Subnet**: Missing NAT or `monitoring` / `logs` Interface VPC Endpoints -> attach endpoints or NAT.
  4. **Log file missing**: Verify target file path exists and `"run_as_user": "root"` (or read permissions) in `amazon-cloudwatch-agent.json`.
- **Verification**: `list-metrics --namespace CWAgent` shows live datapoints and `describe-alarms` transitions from `INSUFFICIENT_DATA` to `OK` (or `ALARM` on test).
