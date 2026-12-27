# Troubleshooting: NAT Gateway Failures (Private Subnet Egress Blocked)

- **Symptom**: Private EC2 instances, ECS tasks, or VPC Lambdas hang/time out running `dnf update`, calling external HTTPS APIs, or reaching AWS services without VPC endpoints.
- **Diagnosis**: Verify NAT Gateway `State` (`available`, NOT `failed`/`pending`), verify WHICH subnet type hosts the NAT Gateway, and inspect BOTH the Private Subnet Route Table and the NAT Subnet's own Route Table & NACL.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values=<VPC_ID>" --region us-east-1
  aws ec2 describe-route-tables --filters "Name=association.subnet-id,Values=<PRIVATE_SUBNET_ID>" --region us-east-1
  ```
- **Root Cause**:
  1. **Classic Fatal Error**: NAT Gateway was created inside a **Private** subnet instead of a **Public** subnet (`0.0.0.0/0 -> igw` missing on the NAT Gateway's own subnet!).
  2. Private subnet Route Table points `0.0.0.0/0 -> igw` directly (fails because private instances lack public IPs!) or lacks `0.0.0.0/0 -> nat-<id>`.
  3. Public Subnet NACL blocks inbound ephemeral ports `1024-65535` returning from the internet to the NAT Gateway.
- **Fix**: Recreate the NAT Gateway inside a true **Public Subnet** with an Elastic IP (`connectivity-type public`), update private route tables (`0.0.0.0/0 -> nat-<id>`), and ensure NACLs permit bidirectional ephemeral return traffic. *(Better yet, add free **S3 & DynamoDB Gateway Endpoints** to bypass NAT costs completely!)*
- **Verification**: From private instance via SSM: `curl -s https://checkip.amazonaws.com` returns the NAT Gateway's Elastic IP!
