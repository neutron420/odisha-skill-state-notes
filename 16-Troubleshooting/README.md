# AWS Troubleshooting Handbook

> Rapid diagnostic playbooks formatted strictly as **`Symptom -> Diagnosis -> Diagnostic Commands -> Root Cause -> Fix -> Verification`** for timed competitions and production incident response.

## Playbook Index

| # | Incident / Failure Scenario | Playbook |
|---|---|---|
| **00** | Systematic Layer-by-Layer Troubleshooting Methodology | [00-troubleshooting-methodology.md](./00-troubleshooting-methodology.md) |
| **01** | EC2 SSH Connection Failure (Timeout & `Permission denied`) | [ec2-ssh-connection-failure.md](./ec2-ssh-connection-failure.md) |
| **02** | EC2 Instance Unreachable (`1/2` / `0/2` Status Checks / HTTP Down) | [instance-unreachable.md](./instance-unreachable.md) |
| **03** | Incorrect Security Group Rules (Stateful / SG-to-SG / Zero-`0.0.0.0/0`) | [security-group-misconfiguration.md](./security-group-misconfiguration.md) |
| **04** | Incorrect Route Table & Missing Internet Gateway | [route-table-and-igw-failures.md](./route-table-and-igw-failures.md) |
| **05** | NAT Gateway Failure (Private Subnet Egress Blocked) | [nat-gateway-failures.md](./nat-gateway-failures.md) |
| **06** | Amazon S3 `403 AccessDenied` & Static Site Errors | [s3-access-denied.md](./s3-access-denied.md) |
| **07** | IAM Permission Errors (Explicit Deny, Trust Policy, `PassRole`, KMS) | [iam-permission-errors.md](./iam-permission-errors.md) |
| **08** | EC2–S3 Integration Failure (Missing Profile, IMDSv2, Credential Override) | [ec2-s3-integration-failure.md](./ec2-s3-integration-failure.md) |
| **09** | CloudWatch Missing Metrics & CloudWatch Agent Errors | [cloudwatch-missing-metrics-and-agent.md](./cloudwatch-missing-metrics-and-agent.md) |
| **10** | CloudFront `403`, `404`, and Stale Cache Issues | [cloudfront-403-404-and-cache.md](./cloudfront-403-404-and-cache.md) |
| **11** | Amazon RDS Connection Timeout & Authentication Failures | [rds-connection-timeout.md](./rds-connection-timeout.md) |
| **12** | AWS Lambda Timeout & VPC ENI Connectivity Trap | [lambda-timeout-and-vpc.md](./lambda-timeout-and-vpc.md) |
| **13** | Amazon API Gateway Integration Failure (`500`, `502`, `403`, CORS) | [api-gateway-integration-failure.md](./api-gateway-integration-failure.md) |
| **14** | Amazon ECS Task Stopped (`CannotPullContainerError`, Exit Code, Unhealthy) | [ecs-task-stopped.md](./ecs-task-stopped.md) |
| **15** | Amazon EKS Node `NotReady` & Unreachable Service | [eks-node-not-ready.md](./eks-node-not-ready.md) |
| **16** | AWS CodePipeline & CodeDeploy Failures | [codepipeline-and-codedeploy-failures.md](./codepipeline-and-codedeploy-failures.md) |
| **17** | DNS & Route 53 Resolution Issues | [dns-and-route53-issues.md](./dns-and-route53-issues.md) |
| **18** | Kinesis, KMS & AWS Glue Streaming ETL Failures | [kinesis-glue-etl-failures.md](./kinesis-glue-etl-failures.md) |
| **19** | Transit Gateway, Peering & AWS Network Firewall Asymmetric Routing | [transit-gateway-and-firewall-failures.md](./transit-gateway-and-firewall-failures.md) |
