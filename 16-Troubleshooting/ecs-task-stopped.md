# Troubleshooting: Amazon ECS Task Stopped

- **Symptom**: ECS Service Desired Count stays `2`, Running Count stays `0` or fluctuates, and tasks repeatedly transition to `STOPPED`.
- **Diagnosis**: Inspect `StoppedReason`, container `ExitCode`, and `Reason` on stopped tasks, plus ECS Service Events and CloudWatch Logs (`awslogs` stream).
- **Diagnostic Commands**:
  ```bash
  aws ecs describe-services --cluster <CLUSTER> --services <SVC> --region us-east-1 --query "services[0].events[0:10]"
  STOPPED=$(aws ecs list-tasks --cluster <CLUSTER> --desired-status STOPPED --region us-east-1 --query "taskArns[0]" --output text)
  aws ecs describe-tasks --cluster <CLUSTER> --tasks $STOPPED --region us-east-1 --query "tasks[0].{StopCode:stopCode,Reason:stoppedReason,Containers:containers[*].{Name:name,Exit:exitCode,Reason:reason}}"
  ```
- **Root Causes & Fixes**:
  1. **`CannotPullContainerError` / Timeout**: Fargate task in Private Subnet without `assignPublicIp=ENABLED` lacks NAT Gateway OR lacks **all 3** ECR endpoints (`ecr.api`, `ecr.dkr` Interface + **`s3` Gateway Endpoint**!).
  2. **`ResourceInitializationError` (Secrets / Logs)**: Task Execution Role missing `AmazonECSTaskExecutionRolePolicy` or `secretsmanager:GetSecretValue` / `kms:Decrypt`, OR CloudWatch Log Group does not exist.
  3. **`exec user process caused: exec format error` (`ExitCode 1`)**: Container image built on ARM64 (`M1/M2/M3 Mac`) deployed to x86_64 Fargate/AL2 -> rebuild with `docker build --platform linux/amd64`.
  4. **ALB Health Check Deregistration Loop**: Container SG missing inbound app port from `ALB-SG`, Target Group created with `--target-type instance` instead of `ip` for `awsvpc`, or `healthCheckGracePeriodSeconds` too short.
  5. **EFS Mount Timeout (`WSC2024 Day 3 Challenge 8`)**: EFS SG missing TCP `2049` from ECS SG/VPC CIDR, or Fargate Platform Version `< 1.4.0`.
- **Verification**: `describe-services` shows `runningCount == desiredCount`, `events` show steady state, and ALB Target Health shows `healthy`.
