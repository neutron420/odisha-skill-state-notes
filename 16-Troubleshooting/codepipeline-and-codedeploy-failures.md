# Troubleshooting: AWS CodePipeline & CodeDeploy Failures

- **Symptom**: CodePipeline fails at Source, Build (`CodeBuild`), or Deploy (`CodeDeploy` / `CloudFormation`), or CodeDeploy hangs `InProgress` before failing with `HealthCheck` / `LifecycleEvent` timeout.
- **Diagnosis**: Inspect failed CodePipeline action error details, view CodeBuild build logs in CloudWatch (`/aws/codebuild/<PROJECT>`), and inspect CodeDeploy deployment instance events + `/var/log/aws/codedeploy-agent/codedeploy-agent.log` on target EC2 via SSM.
- **Diagnostic Commands**:
  ```bash
  aws codepipeline get-pipeline-state --name <PIPELINE> --region us-east-1
  aws codebuild batch-get-builds --ids <BUILD_ID> --region us-east-1
  aws deploy get-deployment --deployment-id <DEP_ID> --region us-east-1
  aws deploy list-deployment-instances --deployment-id <DEP_ID> --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **S3 Source Stage Error**: Bucket lacks **Versioning** (mandatory for S3 CodePipeline sources!) or KMS permissions on Artifact Bucket.
  2. **CodeBuild Fails (`buildspec.yml` / IAM)**: Missing `buildspec.yml` path, Docker build lacking privileged mode, or CodeBuild Role missing `ecr:GetAuthorizationToken`, `s3:PutObject`, `kms:GenerateDataKey`.
  3. **CodeDeploy Fails Immediately (`No instances found` / `AccessDenied`)**: EC2 tags don't match Deployment Group `ec2-tag-filters`, OR CodeDeploy Service Role lacks `AWSCodeDeployRole` / ECS permissions, OR EC2 Instance Profile lacks `s3:GetObject` on CodePipeline Artifact Bucket!
  4. **CodeDeploy Hangs on `BeforeInstall` / `ApplicationStart`**: `codedeploy-agent` stopped on EC2 (`sudo systemctl restart codedeploy-agent`), OR invalid YAML indentation / missing `appspec.yml` at archive root, OR hook script hung waiting on background process without redirecting `> /dev/null 2>&1 &`.
- **Verification**: `get-pipeline-state` shows all stages `Succeeded` and `get-deployment` returns `status: Succeeded`.
