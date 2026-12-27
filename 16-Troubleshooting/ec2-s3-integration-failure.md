# Troubleshooting: EC2–S3 Integration Failure

- **Symptom**: Running `aws s3 ls s3://<BUCKET>` on EC2 returns `Unable to locate credentials`, `AccessDenied`, or hangs indefinitely.
- **Diagnosis**: Verify IAM Instance Profile attachment on EC2, check for stale `~/.aws/credentials` or `AWS_*` env overrides, check IMDSv2 hop limit (especially inside Docker!), and check VPC S3 Gateway Endpoint / NAT egress.
- **Diagnostic Commands**:
  ```bash
  # On EC2:
  aws sts get-caller-identity
  env | grep -i aws
  ls -la ~/.aws/
  TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
  curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
  # From operator CLI:
  aws ec2 describe-iam-instance-profile-associations --filters Name=instance-id,Values=<EC2_ID> --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **No Instance Profile attached** -> `aws ec2 associate-iam-instance-profile` (attach `EC2S3Role` / `game-ec2-profile`).
  2. **Stale static credentials override IMDS**: Remove `~/.aws/credentials` and `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY`.
  3. **Docker container inside EC2 hits `Unable to locate credentials`**: IMDSv2 default `HttpPutResponseHopLimit=1` blocks bridged containers -> raise hop limit to `2`: `aws ec2 modify-instance-metadata-options --instance-id <ID> --http-put-response-hop-limit 2`.
  4. **Hang in Private Subnet**: Missing NAT Gateway and S3 Gateway Endpoint -> add S3 Gateway Endpoint to subnet Route Table.
- **Verification**: `aws sts get-caller-identity` returns `assumed-role/<ROLE>/<INSTANCE_ID>` and `aws s3 cp` succeeds.
