# Troubleshooting: Security Group Misconfiguration

- **Symptom**: Application traffic (`ALB -> EC2/ECS`, `EC2/Lambda -> RDS`, `VPC Endpoint`) times out silently despite valid route tables, OR competition security audit fails due to `0.0.0.0/0` / port `22`.
- **Diagnosis**: Security Groups are **stateful** and **allow-only** (default deny all inbound; default allow all outbound). Check both source SG outbound AND destination SG inbound rules! Notice also that **cross-VPC SG-ID references work ONLY over same-region VPC Peering — NEVER over Transit Gateway!**
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-security-groups --group-ids <SG_ID> --region us-east-1
  # Audit for forbidden open SSH or 0.0.0.0/0 rules (WSC2024 C2 check!)
  aws ec2 describe-security-groups --filters "Name=ip-permission.from-port,Values=22" --region us-east-1
  aws ec2 describe-security-groups --filters "Name=ip-permission.cidr,Values=0.0.0.0/0" --region us-east-1
  ```
- **Root Cause**:
  1. Target SG missing inbound from `ALB-SG` (or referenced `App-SG` across a Transit Gateway where CIDR is required!).
  2. Custom SG deleted the default `0.0.0.0/0` outbound rule, blocking HTTPS (`443`) to S3/SSM/ECR or DB (`5432`).
  3. Open `0.0.0.0/0` inbound on SSH (`22`) or internal tier triggering WSC2024 security penalty.
- **Fix**: Chain SGs (`ALB-SG -> App-SG -> DB-SG`), use remote VPC **CIDR** across Transit Gateway links, replace `0.0.0.0/0` on ALB behind CloudFront with Managed Prefix List `com.amazonaws.global.cloudfront.origin-facing`, and remove SSH port `22` in favor of SSM Session Manager.
- **Verification**: Re-run `describe-security-groups` audit (zero port `22` / unintended `0.0.0.0/0`) and verify TCP handshake via `nc -zv <TARGET_IP> <PORT>`.
