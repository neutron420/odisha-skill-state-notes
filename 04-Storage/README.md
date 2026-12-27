# Category D — Storage Services

Complete documentation for Amazon S3 object storage classes, protection features, static hosting, shared POSIX file systems (EFS/FSx), and centralized backup governance (AWS Backup).

## Documents in This Category

1. [Amazon S3 (Core)](./amazon-s3.md) — Buckets, keys, BucketOwnerEnforced, Multipart Presigned Uploads, S3 Select, CORS, Access Logs
2. [S3 Standard](./s3-standard.md) — Low-latency general-purpose object storage (99.999999999% durability)
3. [S3 Intelligent-Tiering](./s3-intelligent-tiering.md) — Automated cost tiering with zero retrieval fees
4. [S3 Standard-IA & One Zone-IA](./s3-standard-ia-and-one-zone-ia.md) — Infrequent access trade-offs, 30-day minimum, retrieval charges
5. [S3 Glacier & Deep Archive](./s3-glacier-and-deep-archive.md) — Instant, Flexible, and Deep Archive restore tiers & 90/180-day minimums
6. [S3 Versioning](./s3-versioning.md) — Version IDs, Delete Markers, restoring deleted objects, MFA Delete
7. [S3 Lifecycle](./s3-lifecycle.md) — Transitions, expirations, noncurrent version cleanup, incomplete multipart aborts
8. [S3 Replication](./s3-replication.md) — Cross-Region (CRR) & Same-Region (SRR), cross-account Ownership Override, RTC
9. [S3 Bucket Policies & Block Public Access](./s3-bucket-policies.md) — Resource policies, BPA precedence, `aws:SourceVpce`, TLS enforcement
10. [S3 Encryption](./s3-encryption.md) — `SSE-S3`, `SSE-KMS`, S3 Bucket Keys, `SSE-C`, TLS in transit
11. [S3 Static Website Hosting](./s3-static-website-hosting.md) — Website endpoints vs REST+CloudFront OAC origins, State Level Module 2 guide
12. [Amazon EFS](./amazon-efs.md) — Elastic NFSv4 POSIX file system, Multi-AZ mount targets, cross-VPC access, Access Points
13. [Amazon FSx](./amazon-fsx.md) — FSx for Windows, Lustre, NetApp ONTAP, and OpenZFS
14. [AWS Backup](./aws-backup.md) — Centralized backup plans, KMS-encrypted vaults, DynamoDB/RDS/EBS/EFS restore workflows

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Practical Lab 2 (S3 Setup)](../14-Practical-Labs/lab-s3-complete-setup.md) | [Master README](../README.md)
