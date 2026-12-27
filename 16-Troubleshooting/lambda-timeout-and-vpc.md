# Troubleshooting: AWS Lambda Timeout & VPC Connectivity Trap

- **Symptom**: Lambda invocation fails after 3s/15s with `Task timed out after X.XX seconds` or hangs calling DynamoDB, S3, Secrets Manager, or external APIs.
- **Diagnosis**: Check whether Lambda is attached to a **VPC**! VPC-attached Lambda ENIs **never get public IPv4 addresses**, even if placed inside a Public Subnet!
- **Diagnostic Commands**:
  ```bash
  aws lambda get-function-configuration --function-name <FN> --region us-east-1 \
    --query "{Timeout:Timeout,Memory:MemorySize,VpcConfig:VpcConfig,Role:Role}"
  aws logs tail /aws/lambda/<FN> --since 15m --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **VPC Lambda in Public Subnet (or Private Subnet without NAT/Endpoints)**: Cannot reach DynamoDB, S3, Secrets Manager, or internet -> move Lambda into **Private Subnets**, add **S3 & DynamoDB Gateway Endpoints** + required **Interface Endpoints** (`secretsmanager`, `ssm`), and route `0.0.0.0/0 -> NAT Gateway` if calling external internet APIs!
  2. **Lambda SG blocks outbound `443` or `5432`**: Allow outbound to VPC endpoints / NAT / DB-SG.
  3. **Cold start + tight 3-second default timeout**: Increase `--timeout` (e.g., `15`–`30`s) and `--memory-size` (raises CPU proportionally!).
  4. **Infinite loop (`S3 PutObject -> Lambda -> PutObject` to SAME bucket/prefix!)**: Immediately set `--reserved-concurrent-executions 0` to throttle runaway invocations and filter S3 trigger by prefix/suffix!
- **Verification**: `aws lambda invoke` finishes well under `Timeout` and CloudWatch `Duration` / `Errors` metrics stay healthy.
