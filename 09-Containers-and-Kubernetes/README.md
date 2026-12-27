# Category I — Containers & Kubernetes

Complete documentation for Docker, Amazon ECR, Amazon ECS (Clusters, Task Definitions, Services, Fargate), Amazon EKS (Clusters, Node Groups, Kubernetes, Karpenter), and shared EFS persistence across VPCs.

## Documents in This Category

1. [Docker](./docker.md) — Dockerfiles, multi-stage builds, `--platform linux/amd64` vs `arm64`, non-root containers, healthchecks
2. [Amazon ECR](./amazon-ecr.md) — Immutable image tags, Lifecycle Policies, Resource Policies, KMS/AES256, VPC Interface Endpoints (`WSC2024` marks!)
3. [Amazon ECS](./amazon-ecs.md) — ECS architecture, Capacity Providers (`State M1 S1-08`), Container Insights (`WSC2024 D2`)
4. [ECS Clusters](./ecs-clusters.md) — Fargate, EC2 Capacity Providers, CloudWatch Container Insights configuration
5. [ECS Task Definitions](./ecs-task-definitions.md) — `awsvpc` mode, **Task Execution Role vs Task Role**, `awslogs`, EFS volumes, Secrets Manager injection
6. [ECS Services](./ecs-services.md) — Rolling vs Blue-Green deployments, ALB Target Type `ip`, Application Auto Scaling (`Tasks >= 2`)
7. [ECS Fargate](./ecs-fargate.md) — Serverless container compute, vCPU/Memory sizing, Private Subnet + ECR/S3 endpoints (`WSC2024 Day 2`)
8. [Amazon EKS](./amazon-eks.md) — EKS Control Plane, IAM Access Entries / Pod Identity, VPC CNI, ALB Controller (**Note: prohibited in WSC2024 Day 2; tested in Day 3!**)
9. [EKS Clusters & Node Groups](./eks-clusters-and-node-groups.md) — Managed Node Groups, required 3 IAM node policies, `NotReady` prevention
10. [Kubernetes Fundamentals](./kubernetes-fundamentals.md) — Pods, Deployments, Services, Ingress, `kubectl` diagnostics (`2048` game & `NotReady` triage)
11. [Karpenter](./karpenter.md) — High-speed Kubernetes node autoscaling (`NodePool`, `EC2NodeClass`, Consolidation, `WSC2024 Day 3 Challenge 11`)
12. [EFS Integration with ECS & EKS](./efs-integration-with-ecs-eks.md) — Shared POSIX storage, Access Points, Cross-VPC EFS mount (`WSC2024 Day 3 Challenge 8`), EFS CSI Driver

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Practical Lab 8 (ECS)](../14-Practical-Labs/lab-container-ecs-fargate.md) | [Practical Lab 9 (EKS)](../14-Practical-Labs/lab-eks-kubernetes-setup.md)
