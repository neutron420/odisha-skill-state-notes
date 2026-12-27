# Critical End-to-End Practical Labs

Hands-on multi-service implementation labs combining VPC networking, compute, storage, IAM, monitoring, edge delivery, serverless, containers, and Kubernetes.

| Lab | Architecture Flow | File |
|---|---|---|
| **Practical 1** | VPC -> Public Subnet -> IGW -> SG -> Key Pair -> EC2 -> SSH (Windows & Linux) / Instance Connect / SSM | [lab-ec2-complete-setup.md](./lab-ec2-complete-setup.md) |
| **Practical 2** | S3 Bucket -> Block Public Access -> SSE-S3/KMS -> Versioning -> Lifecycle -> Tags -> Bucket Policy -> CORS -> Access Logs | [lab-s3-complete-setup.md](./lab-s3-complete-setup.md) |
| **Practical 3** | EC2 -> IAM Instance Profile -> IAM Role -> STS Identity -> S3 Upload/Download & Denied Test | [lab-ec2-s3-integration.md](./lab-ec2-s3-integration.md) |
| **Practical 4** | EC2 -> IAM CW Agent Role -> CloudWatch Unified Agent -> Memory/Disk/Logs -> Alarms -> SNS -> Dashboard | [lab-ec2-cloudwatch.md](./lab-ec2-cloudwatch.md) |
| **Practical 5** | Private S3 Origin -> Origin Access Control (OAC) -> CloudFront HTTPS -> Cache/Invalidation -> Verification | [lab-s3-cloudfront.md](./lab-s3-cloudfront.md) |
| **Practical 6** | Internet -> Route 53 -> ALB -> EC2 Auto Scaling (Private App) -> RDS Multi-AZ (Private DB) + CloudWatch | [lab-three-tier-architecture.md](./lab-three-tier-architecture.md) |
| **Practical 7** | API Gateway (REST Proxy) -> AWS Lambda -> DynamoDB -> CloudWatch Logs & X-Ray | [lab-serverless-architecture.md](./lab-serverless-architecture.md) |
| **Practical 8** | Docker -> ECR -> ECS Cluster -> Task Definition (Exec + Task Roles) -> Fargate Service -> ALB -> CloudWatch | [lab-container-ecs-fargate.md](./lab-container-ecs-fargate.md) |
| **Bonus Lab 9** | Amazon EKS Cluster -> Managed Node Groups -> `kubectl` Deployment -> Service/Ingress -> EFS & Karpenter | [lab-eks-kubernetes-setup.md](./lab-eks-kubernetes-setup.md) |

> **Wait — note on links**: When viewing inside `14-Practical-Labs/`, use relative links within this folder (`./lab-ec2-s3-integration.md`). Let's verify link paths after writing all labs!
