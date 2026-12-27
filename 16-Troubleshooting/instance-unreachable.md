# Troubleshooting: EC2 Instance Unreachable & Failed Status Checks

- **Symptom**: Instance shows `1/2 checks passed` or `0/2 checks passed` in EC2 Console, or web endpoint `http://<PUBLIC_IP>` fails to respond even though instance is `running`.
- **Diagnosis**: Separate **System Status Check** (AWS physical hardware/network host failure) from **Instance Status Check** (OS kernel panic, full root disk, DHCP/network interface config error, or crashed web service).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-instance-status --instance-ids <ID> --include-all-instances --region us-east-1
  aws ec2 get-console-output --instance-id <ID> --latest --region us-east-1
  aws ssm start-session --target <ID> --region us-east-1
  ```
- **Root Cause**:
  1. **System status check failed**: Underlying AWS host hardware degradation.
  2. **Instance status check failed**: Corrupted `/etc/fstab`, full `/` root EBS volume (`100%`), exhausted memory/OOM killer, or broken primary NIC route.
  3. **2/2 passed but HTTP unreachable**: Web daemon (`httpd`/`nginx`/app) bound to `127.0.0.1` instead of `0.0.0.0`, crashed on startup, or SG blocks port `80`/`443`.
- **Fix**:
  - For **System check failure**: Stop and Start the EC2 instance (`aws ec2 stop-instances` -> wait -> `start-instances`, migrating it to healthy underlying hardware! **Note**: non-EIP Public IP will change!).
  - For **Instance check failure / Full Disk**: Inspect `get-console-output` -> connect via SSM/EC2 Serial Console -> clear logs or expand EBS (`aws ec2 modify-volume` + `growpart`/`xfs_growfs`) -> reboot.
  - For **Web app down**: Connect via SSM, run `ss -tulpn` and `sudo systemctl status nginx httpd`, fix bind address `0.0.0.0` and User Data errors, restart daemon.
- **Verification**: `aws ec2 wait instance-status-ok --instance-ids <ID>` returns 0 and `curl -I http://<PUBLIC_IP>` returns `200 OK`.
