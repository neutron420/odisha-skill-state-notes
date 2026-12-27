# Category C — Compute Services

Complete documentation for AWS Compute services covering virtual machines, AMIs, block/ephemeral storage, networking interfaces, autoscaling, serverless functions, batch computing, PaaS, and simplified VPS hosting.

## Documents in This Category

1. [Amazon EC2](./amazon-ec2.md) — Instance families, User Data, IMDSv2, EC2 Instance Connect, SSM access, status checks
2. [Amazon Machine Image (AMI)](./amazon-machine-image.md) — Amazon Linux 2/2023, Ubuntu, golden AMIs, copying & encryption
3. [Amazon EBS](./amazon-ebs.md) — `gp3` vs `gp2` vs `io2`, baseline IOPS, snapshots, encryption at rest, resizing
4. [EC2 Instance Store](./ec2-instance-store.md) — Ephemeral NVMe block volumes, durability warnings on Stop/Terminate
5. [Elastic Network Interface (ENI)](./elastic-network-interface.md) — Primary vs secondary ENIs, Security Group binding, static private IPs
6. [EC2 Auto Scaling](./ec2-auto-scaling.md) — Launch Templates, ASGs, Target Tracking, Warm Pools, ELB health checks
7. [AWS Lambda](./aws-lambda.md) — Event sources, VPC ENI integration, Reserved Concurrency, DLQs, X-Ray tracing
8. [AWS Batch](./aws-batch.md) — Compute Environments, Job Queues, Job Definitions (WSC2024 Day 1 scored!)
9. [AWS Elastic Beanstalk](./aws-elastic-beanstalk.md) — Managed platform environments, `.ebextensions`, rolling/blue-green deploys
10. [Amazon Lightsail](./amazon-lightsail.md) — Fixed-price bundled VPS, containers, databases, VPC peering

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Practical Lab 1 (EC2 Setup)](../14-Practical-Labs/lab-ec2-complete-setup.md) | [Master README](../README.md)
