# Category J — DevOps & CI/CD

Complete documentation for AWS-native CI/CD services, Infrastructure as Code (CloudFormation, AWS CDK, Terraform), and Systems Manager automation.

## Documents in This Category

1. [AWS CodeBuild](./aws-codebuild.md) — `buildspec.yml`, Docker builds in privileged mode, ECR push, artifact & log uploads (`WSC2024 Day 2 & Day 3`)
2. [AWS CodeDeploy](./aws-codedeploy.md) — `appspec.yml`, EC2/ASG vs ECS Blue-Green vs Lambda, `codedeploy-agent` (`WSC2024 Day 1/2/3`)
3. [AWS CodePipeline](./aws-codepipeline.md) — Source -> Build -> **Manual Approval** (`WSC2024 C1/C2`) -> Deploy, artifact S3 versioning & KMS
4. [AWS CodeArtifact](./aws-codeartifact.md) — Private npm/pip/Maven domains & upstream caching
5. [AWS CloudFormation](./aws-cloudformation.md) — YAML/JSON templates, Change Sets, Drift Detection, Rollbacks, StackSets (`District M1 A12`)
6. [AWS CDK](./aws-cdk.md) — L1/L2/L3 Constructs, `cdk bootstrap` / `synth` / `deploy`, TypeScript & Python IaC
7. [AWS Systems Manager (DevOps Automation)](./aws-systems-manager-devops.md) — Automation Runbooks, Run Command, State Manager, Parameter Store integration
8. [Terraform on AWS](./terraform-on-aws.md) — HCL providers, S3 + DynamoDB State Locking, modules, `plan`/`apply`, drift management

---

**Back to**: [Service Index](../SERVICE-INDEX.md) | [Master README](../README.md)
