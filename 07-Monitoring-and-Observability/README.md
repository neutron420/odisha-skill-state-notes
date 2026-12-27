# Category G — Monitoring & Observability

Complete documentation for CloudWatch telemetry, logs, alarms, dashboards, synthetic canaries, Unified CloudWatch Agent, EventBridge integration, X-Ray distributed tracing, and SNS alerting.

## Documents in This Category

1. [Amazon CloudWatch](./amazon-cloudwatch.md) — Core observability platform, namespaces, dimensions, retention
2. [CloudWatch Metrics](./cloudwatch-metrics.md) — Basic (5m) vs Detailed (1m), Custom Metrics, Embedded Metric Format (EMF)
3. [CloudWatch Logs](./cloudwatch-logs.md) — Log Groups, Metric Filters, Logs Insights, Subscription Filters -> Lambda
4. [CloudWatch Alarms](./cloudwatch-alarms.md) — Metric & Composite alarms, ALB 5XX / DLQ depth / ReplicaLag alerts with runbooks
5. [CloudWatch Dashboards](./cloudwatch-dashboards.md) — Unified dashboards & CloudWatch Synthetics Canaries (screenshots/HAR)
6. [CloudWatch Agent](./cloudwatch-agent.md) — Collecting OS Memory, Disk, and system/app logs via SSM & JSON configs
7. [CloudWatch Events / EventBridge](./cloudwatch-events-and-eventbridge.md) — Event-driven rules & schedules (legacy CW Events -> EventBridge)
8. [AWS X-Ray](./aws-x-ray.md) — Distributed request tracing across API Gateway, Lambda, ECS, and DynamoDB
9. [SNS Notifications](./sns-notifications.md) — Actionable incident alert routing to email, AWS Chatbot (Slack/Teams), and Lambda

---

**Also See**: [VPC Flow Logs](../02-Networking/vpc-flow-logs.md) | [AWS CloudTrail](../06-IAM-and-Security/aws-cloudtrail.md) | [Practical Lab 4 (EC2 + CloudWatch)](../14-Practical-Labs/lab-ec2-cloudwatch.md)
