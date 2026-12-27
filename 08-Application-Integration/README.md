# Category H — Application Integration Services

Complete documentation for API management, message queues, pub/sub notifications, event buses/schedulers, workflow orchestration, and real-time streaming analytics.

## Documents in This Category

1. [Amazon API Gateway](./amazon-api-gateway.md) — REST vs HTTP APIs, `AWS_PROXY`, Usage Plans & Throttling (`S1-25`), X-Ray Active Tracing & Tags (`WSC2024`)
2. [Amazon SQS](./amazon-sqs.md) — Standard vs FIFO, Visibility Timeout (`>= 6x` Lambda), DLQ & Redrive (`S1-04`, `S1-16`), Long Polling
3. [Amazon SNS](./amazon-sns.md) — Pub/Sub topics, fan-out to SQS/Lambda, filter policies, KMS encryption
4. [Amazon EventBridge](./amazon-eventbridge.md) — Event buses, EventBridge Scheduler (`WSC2024 Day 1 B1`), cron/rate patterns, DLQs
5. [AWS Step Functions](./aws-step-functions.md) — Standard vs Express state machines, ASL, retries/catch, Service Integrations
6. [Amazon Kinesis (Overview)](./amazon-kinesis.md) — Real-time streaming architecture across Streams, Firehose, and Managed Flink
7. [Kinesis Data Streams](./kinesis-data-streams.md) — Shards, Partition Keys, KMS encryption, Provisioned vs On-Demand (`WSC2024 Day 2` 1-shard)
8. [Kinesis Data Firehose](./kinesis-data-firehose.md) — Zero-ops buffered delivery to S3, Redshift, and OpenSearch
9. [Kinesis Data Analytics (Managed Flink / RCF)](./kinesis-data-analytics.md) — Real-time anomaly detection with Random Cut Forest (`WSC2024 Day 2`)

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Master README](../README.md)
