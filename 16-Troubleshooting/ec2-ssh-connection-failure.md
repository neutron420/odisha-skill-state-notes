# Troubleshooting: EC2 SSH Connection Failure

## Scenario A: `Connection timed out` (TCP Port 22 Never Reaches `sshd`)
- **Symptom**: `ssh -i key.pem ec2-user@<PUBLIC_IP>` hangs for ~30–60s then prints `ssh: connect to host <PUBLIC_IP> port 22: Connection timed out`.
- **Diagnosis**: Verify instance state, Public IP presence, Security Group, Route Table `0.0.0.0/0 -> igw`, NACL inbound `22` + outbound `1024-65535`, and local ISP port-22 blocking.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-instances --instance-ids <ID> --region us-east-1 --query "Reservations[0].Instances[0].{State:State.Name,PubIP:PublicIpAddress,Subnet:SubnetId,SGs:SecurityGroups[*].GroupId}"
  aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=<SUBNET_ID>" --region us-east-1
  aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=<SUBNET_ID>" --region us-east-1
  curl -s https://checkip.amazonaws.com
  ```
- **Root Cause**: Instance in private subnet (no IGW route), SG missing `<MY_IP>/32` on TCP `22` (or IP rotated after Wi-Fi reconnect), NACL missing outbound ephemeral `1024-65535`, or Public IP changed after `stop/start`.
- **Fix**: Prefer **SSM Session Manager** (`aws ssm start-session --target <ID>`) in restricted environments; otherwise ensure Public Subnet RT points `0.0.0.0/0 -> igw`, SG allows `<MY_IP>/32` TCP `22`, and NACL allows inbound `22` + outbound `1024-65535`.
- **Verification**: `Test-NetConnection <PUBLIC_IP> -Port 22` (PowerShell) or `nc -zv <PUBLIC_IP> 22` succeeds with `TcpTestSucceeded : True`.

## Scenario B: `Permission denied (publickey)`
- **Symptom**: TCP connects immediately, then prints `ec2-user@<PUBLIC_IP>: Permission denied (publickey,gssapi-keyex,gssapi-with-mic)`.
- **Diagnosis**: Compare local `.pem` key fingerprint with EC2 `KeyName`, verify Linux username for AMI OS (`ec2-user` vs `ubuntu`), and verify local file permissions (`Permissions are too open` on Windows/Linux).
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-instances --instance-ids <ID> --query "Reservations[0].Instances[0].{Key:KeyName,Platform:PlatformDetails}" --region us-east-1
  ssh-keygen -yf my-key.pem
  ssh -vvv -i my-key.pem ec2-user@<PUBLIC_IP>
  ```
- **Root Cause**: Wrong SSH user (`root` instead of `ec2-user` or `ubuntu`), mismatched `.pem` file, or overly permissive private key file ACL (`UNPROTECTED PRIVATE KEY FILE!`).
- **Fix**:
  - Windows PowerShell: `icacls my-key.pem /inheritance:r` then `icacls my-key.pem /grant:r "$($env:USERNAME):(R)"` (and remove `SYSTEM`/`Administrators` if listed).
  - Linux/macOS: `chmod 400 my-key.pem`.
  - Use `ec2-user` (Amazon Linux) or `ubuntu` (Ubuntu), or push an ephemeral key via `aws ec2-instance-connect send-ssh-public-key`.
- **Verification**: `ssh -i my-key.pem ec2-user@<PUBLIC_IP> "whoami && hostname"` succeeds cleanly.
