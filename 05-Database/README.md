# Category E — Database Services

Complete documentation for managed relational, NoSQL, data warehousing, in-memory caching, and database high-availability/backup components.

## Documents in This Category

1. [Amazon RDS](./amazon-rds.md) — PostgreSQL/MySQL managed DB, deletion protection, config logs, parameter groups
2. [Amazon Aurora](./amazon-aurora.md) — Cluster/Writer/Reader endpoints, Provisioned vs Aurora Serverless v2 (`WSC2024 Day 2` constraint!)
3. [Amazon DynamoDB](./amazon-dynamodb.md) — Partition/Sort keys, hot partitions, On-Demand vs Provisioned, TTL, Deletion Protection, PITR
4. [Amazon Redshift](./amazon-redshift.md) — Provisioned DW clusters vs Serverless, COPY from S3/Kinesis, security & subnet groups
5. [Amazon ElastiCache](./amazon-elasticache.md) — Redis OSS / Valkey vs Memcached, session externalization, cluster mode
6. [Database Subnet Groups](./database-subnet-groups.md) — Multi-AZ private subnet groups, isolation from IGW
7. [RDS Read Replicas](./rds-read-replicas.md) — Offloading analytics & read scaling, monitoring `ReplicaLag`
8. [RDS Multi-AZ](./rds-multi-az.md) — Synchronous standby failover vs Multi-AZ DB Clusters
9. [Database Backups and PITR](./database-backups-and-pitr.md) — Automated snapshots, `>7` day retention rules, Point-in-Time Recovery

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Master README](../README.md)
