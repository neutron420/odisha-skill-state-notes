# Troubleshooting: Kinesis, KMS & AWS Glue Streaming ETL Failures

- **Symptom**: `boto3 -> Kinesis Data Streams -> Glue Streaming Job (+ S3 mapping) -> S3 output` fails with `AccessDeniedException`, `KMSAccessDeniedException`, job timeout, or zero rows written to target S3 (`WSC2024 Day 3 Challenge 12`).
- **Diagnosis**: Inspect Glue Job Run error logs (`/aws-glue/jobs/error`, `/aws-glue/jobs/output`), Glue Job IAM Role + KMS Key Policies, Glue Connection VPC networking, and S3 bucket policies.
- **Diagnostic Commands**:
  ```bash
  aws glue get-job-runs --job-name <JOB_NAME> --max-results 5 --region us-east-1
  aws logs tail /aws-glue/jobs/error --since 30m --region us-east-1
  aws kinesis describe-stream-summary --stream-name <STREAM> --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **`KMSAccessDeniedException` / `AccessDeniedException` on Kinesis or S3**: When Kinesis Stream or S3 buckets use a **KMS CMK**, BOTH the **Glue IAM Role** AND the **CMK Key Policy** must grant `kms:Decrypt`, `kms:DescribeKey`, and `kms:GenerateDataKey`!
  2. **Glue Connection VPC Networking Failure**: Glue jobs inside a VPC require a **self-referencing Security Group rule** (Allow ALL inbound from the SAME SG ID!) AND **S3 Gateway Endpoint** (+ `kinesis-streams` Interface Endpoint or NAT Gateway) in the Glue subnet!
  3. **Glue IAM Role Missing Kinesis / S3 Permissions**: Verify `kinesis:DescribeStream*`, `GetRecords`, `GetShardIterator`, `ListShards`, `s3:GetObject` on mapping bucket, and `s3:PutObject` on output & checkpoint buckets.
  4. **Silent Schema / Lookup Join Drop**: Mapping file path, column case mismatch, or wrong `startingPosition` (`TRIM_HORIZON` vs `LATEST`) dropping records.
- **Verification**: Glue job run stays `RUNNING` with increasing processed microbatches and enriched Parquet/JSON files land in destination S3 bucket.
