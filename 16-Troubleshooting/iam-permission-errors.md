# Troubleshooting: IAM Permission Errors

- **Symptom**: `Client.UnauthorizedOperation`, `AccessDeniedException`, or `User is not authorized to perform: iam:PassRole`.
- **Diagnosis**: Trace the AWS policy evaluation chain: Explicit `Deny` -> Organizations SCP -> Resource-based policy -> IAM Permission Boundary -> Session Policy -> Identity-based policy.
- **Diagnostic Commands**:
  ```bash
  aws sts get-caller-identity
  aws iam list-attached-role-policies --role-name <ROLE>
  aws iam list-role-policies --role-name <ROLE>
  aws iam get-role --role-name <ROLE> --query 'Role.AssumeRolePolicyDocument'
  aws iam simulate-principal-policy --policy-source-arn <ROLE_ARN> --action-names <SERVICE:ACTION> --resource-arns <RESOURCE_ARN>
  ```
- **Root Causes & Fixes**:
  1. **Missing `iam:PassRole`**: Caller launching EC2/Lambda/ECS/Glue/CodePipeline with an existing role (`game-lambda-role`, `LabRole`) lacks `iam:PassRole` on that role's ARN -> grant `iam:PassRole` scoped to the exact role ARN.
  2. **Broken Trust Policy**: Service (`ecs-tasks.amazonaws.com` vs `ec2.amazonaws.com` vs `scheduler.amazonaws.com`) cannot assume role -> fix `Principal.Service` in Trust Policy.
  3. **Region-Scoped Competition Restriction (`HengHaTeamRole` / `LabRole`)**: Running commands outside `us-east-1` triggers implicit/explicit deny -> always pass `--region us-east-1`.
  4. **KMS Key Policy Missing Principal**: IAM policy allows `kms:*` but Customer Managed CMK Key Policy omits `Enable IAM User Permissions` or explicit role grant -> update CMK Key Policy.
- **Verification**: `simulate-principal-policy` returns `allowed` and target CLI action executes without `AccessDenied`.
