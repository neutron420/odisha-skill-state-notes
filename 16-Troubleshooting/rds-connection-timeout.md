# Troubleshooting: Amazon RDS Connection Timeout & Authentication Failures

- **Symptom**: EC2, ECS, or Lambda times out connecting to `<db>.rds.amazonaws.com:5432` (or `3306`), or throws `password authentication failed` / `SSL required`.
- **Diagnosis**: Verify DB status (`available`), VPC/Subnet isolation, DB Security Group inbound rule, NACL ephemeral/DB ports, and parameter group SSL settings.
- **Diagnostic Commands**:
  ```bash
  aws rds describe-db-instances --db-instance-identifier <DB_ID> --region us-east-1 \
    --query "DBInstances[0].{Status:DBInstanceStatus,Endpoint:Endpoint.Address,Port:Endpoint.Port,Public:PubliclyAccessible,SGs:VpcSecurityGroups[*].VpcSecurityGroupId,Subnets:DBSubnetGroup.Subnets[*].SubnetIdentifier}"
  # From App EC2/Bastion via SSM:
  nc -zv <RDS_ENDPOINT> 5432
  ```
- **Root Causes & Fixes**:
  1. **Connection Timed Out**: `DB-SG` lacks inbound TCP `5432`/`3306` from `App-SG` (or cross-VPC Peering/TGW CIDR!), OR missing Peering/TGW route table entries (`WSC2024 Day 1 / Day 3 Challenge 5`).
  2. **Could Not Resolve Host**: `enableDnsSupport` or `enableDnsHostnames` disabled on VPC -> enable both!
  3. **Public Access Attempted on Private DB**: `PubliclyAccessible=false` blocks direct laptop connections -> connect via SSM port-forwarding (`AWS-StartPortForwardingSessionToRemoteHost`) or App instance inside VPC.
  4. **SSL/TLS Handshake Error**: `rds.force_ssl=1` requires client SSL mode (`sslmode=require` with AWS RDS CA bundle).
- **Verification**: `nc -zv <RDS_ENDPOINT> 5432` returns `succeeded!` and `psql`/`mysql` query executes cleanly.
