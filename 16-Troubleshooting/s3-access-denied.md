# Troubleshooting: Amazon S3 `403 AccessDenied` & Static Website Errors

- **Symptom**: `aws s3 cp/ls` or HTTP requests to S3 return `403 Forbidden` / `AccessDenied`.
- **Diagnosis**: S3 checks Explicit `Deny` across ALL applicable policies (IAM, Bucket Policy, VPC Endpoint Policy, SCPs) + Block Public Access + Object Ownership + KMS Key permissions.
- **Diagnostic Commands**:
  ```bash
  aws sts get-caller-identity
  aws s3api get-public-access-block --bucket <BUCKET>
  aws s3api get-bucket-policy --bucket <BUCKET>
  aws s3api get-bucket-ownership-controls --bucket <BUCKET>
  aws s3api get-bucket-encryption --bucket <BUCKET>
  aws s3api head-object --bucket <BUCKET> --key <KEY>
  ```
- **Root Causes & Fixes**:
  1. **IAM Resource ARN Missing `/*` vs Bucket ARN**: `s3:ListBucket` acts on `arn:aws:s3:::<BUCKET>` while `GetObject`/`PutObject` act on `arn:aws:s3:::<BUCKET>/*` — include both!
  2. **SSE-KMS Without KMS Grant**: User has `s3:GetObject` but lacks `kms:Decrypt` (or `kms:GenerateDataKey` on upload) on the CMK -> grant KMS permissions in IAM Role AND CMK Key Policy.
  3. **Bucket Policy Denies Non-HTTPS or Non-VPC**: If Bucket Policy checks `aws:SecureTransport: false -> Deny` or `aws:SourceVpce`, use HTTPS or route via the allowed VPC Gateway Endpoint!
  4. **Static Website `403`**: If `index.html` is inside a subfolder (`mywebsite/index.html`) or `BlockPublicPolicy=true`, move objects to bucket root and adjust `BlockPublicPolicy=false` (only when CloudFront OAC is not used).
  5. **Legacy Cross-Account ACL Lockout**: Enable `BucketOwnerEnforced` (`ObjectOwnership`) to eliminate ACL mismatches.
- **Verification**: `aws s3 ls s3://<BUCKET>/` and `aws s3api head-object` succeed (`200 OK`).
