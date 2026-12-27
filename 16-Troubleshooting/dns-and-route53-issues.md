# Troubleshooting: DNS & Route 53 Resolution Issues

- **Symptom**: `NXDOMAIN`, `SERVFAIL`, internal private hostnames (`rds`, `efs`, `vpce`, Private Hosted Zone records) fail to resolve inside VPC, or public domain fails to route to CloudFront/ALB.
- **Diagnosis**: Verify VPC DNS flags (`enableDnsSupport` + `enableDnsHostnames`), Private Hosted Zone VPC association, Route 53 Health Check status, and domain Registrar NS delegation.
- **Diagnostic Commands**:
  ```bash
  aws ec2 describe-vpc-attribute --vpc-id <VPC_ID> --attribute enableDnsHostnames --region us-east-1
  aws ec2 describe-vpc-attribute --vpc-id <VPC_ID> --attribute enableDnsSupport --region us-east-1
  aws route53 list-hosted-zones
  aws route53 list-resource-record-sets --hosted-zone-id <ZONE_ID>
  aws route53 get-health-check-status --health-check-id <HC_ID>
  # From EC2 / local terminal:
  dig +trace <DOMAIN>
  nslookup <PRIVATE_HOST> 169.254.169.253
  ```
- **Root Causes & Fixes**:
  1. **Private DNS Fails Inside VPC**: `enableDnsHostnames` is `false` (remember CLI `create-vpc` defaults it to `false`!) or Private Hosted Zone is not associated with that VPC (`associate-vpc-with-hosted-zone`).
  2. **Interface Endpoint Resolves to Public IP Instead of Private IP**: `PrivateDnsEnabled` is `false` on the VPC Endpoint OR `enableDnsHostnames` is `false` on the VPC.
  3. **Cross-VPC EFS Mount DNS Fails (`WSC2024 Day 3 Challenge 8`)**: `<fs-id>.efs.us-east-1.amazonaws.com` only resolves locally inside the VPC containing the Mount Target -> mount using the EFS Mount Target's **private IP** or a shared Private Hosted Zone!
  4. **Public Domain Returns `SERVFAIL` / Old IP**: Registrar NS records don't match Route 53 Hosted Zone's 4 NS records, or Failover/Weighted Health Check marked target `Unhealthy` (check Health Check port/path!).
- **Verification**: `dig <DOMAIN>` returns expected Alias IP / private `10.x.x.x` IP and `EvaluateTargetHealth` passes.
