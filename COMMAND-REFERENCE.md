# AWS Command Library (`COMMAND-REFERENCE.md`)

> Complete copy-pasteable AWS CLI v2, SSH, Docker, `kubectl`, and Terraform command library organized by service. Every command includes **Purpose**, **Key Parameters**, **Example**, **Expected Output**, **Verification**, and **Common Error**.

---

## 1. AWS CLI Configuration & STS

### Configure Profile & Region (`us-east-1`)
- **Purpose**: Set default region (`us-east-1`) and output format (`json`/`table`).
- **Parameters**: `region`, `output`.
- **Example**:
  ```bash
  aws configure set region us-east-1
  aws configure set output json
  ```
- **Verification**: `aws configure list` (confirm `region` shows `us-east-1`).
- **Common Error**: Running commands without `--region us-east-1` hits wrong region if `~/.aws/config` defaults elsewhere.

### Verify Active Identity (`sts get-caller-identity`)
- **Purpose**: Confirm which AWS Account, IAM User, or Assumed Role (`LabRole`, `HengHaTeamRole`, EC2 Instance Profile) is executing CLI calls.
- **Example**: `aws sts get-caller-identity`
- **Expected Output**: `{"UserId": "AROA...:session", "Account": "123456789012", "Arn": "arn:aws:sts::123456789012:assumed-role/..."}`
- **Common Error**: `Unable to locate credentials` -> missing IAM Instance Profile or expired SSO/session token.

---

## 2. Amazon VPC & Networking

### List VPCs, Subnets & Route Tables
- **Purpose**: Rapidly audit pre-existing competition VPC topology before creating resources.
- **Example**:
  ```bash
  aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,Name:Tags[?Key=='Name']|[0].Value}" --output table
  aws ec2 describe-subnets --region us-east-1 --query "Subnets[*].{Id:SubnetId,Vpc:VpcId,Cidr:CidrBlock,AZ:AvailabilityZone,Name:Tags[?Key=='Name']|[0].Value}" --output table
  aws ec2 describe-route-tables --region us-east-1 --output table
  ```
- **Expected Output**: Formatted table of `VpcId`, `Cidr`, `Name`.
- **Common Error**: Missing `--region us-east-1` hides competition VPCs.

### Create VPC + Enable DNS Hostnames
- **Purpose**: Create isolated VPC and enable private DNS resolution (required for Interface Endpoints, EFS, RDS).
- **Parameters**: `--cidr-block` (RFC 1918 `/16`–`/28`), `--enable-dns-hostnames`.
- **Example**:
  ```bash
  VPC_ID=$(aws ec2 create-vpc --cidr-block 10.10.0.0/16 --region us-east-1 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=app-vpc}]' --query 'Vpc.VpcId' --output text)
  aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}' --region us-east-1
  ```
- **Verification**: `aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames` (`true`).
- **Common Error**: Forgetting `enableDnsHostnames` via CLI (`false` by default!) breaks Interface VPC Endpoints.

### Create VPC Peering, Transit Gateway & Gateway Endpoints
- **Purpose**: Establish private inter-VPC and AWS-backbone connectivity.
- **Example**:
  ```bash
  # Peering
  PCX_ID=$(aws ec2 create-vpc-peering-connection --vpc-id <VPC_A> --peer-vpc-id <VPC_B> --region us-east-1 --query 'VpcPeeringConnection.VpcPeeringConnectionId' --output text)
  aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX_ID --region us-east-1
  # S3 & DynamoDB Gateway Endpoints (Free!)
  aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.us-east-1.s3 --route-table-ids <PRIV_RT_ID> --region us-east-1
  aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --service-name com.amazonaws.us-east-1.dynamodb --route-table-ids <PRIV_RT_ID> --region us-east-1
  ```
- **Verification**: `aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids $PCX_ID` (`Status.Code: active`).
- **Common Error**: Peering works only when CIDRs do NOT overlap AND **both** VPC Route Tables add routes!

### Check Security Groups for Prohibited `22` / `0.0.0.0/0`
- **Purpose**: Audit SGs before competition scoring (`WSC2024 Day 2 C2`).
- **Example**:
  ```bash
  aws ec2 describe-security-groups --filters "Name=ip-permission.from-port,Values=22" --region us-east-1 --query "SecurityGroups[*].{Id:GroupId,Name:GroupName}"
  ```
- **Verification**: Empty list `[]` for restricted environments.

---

## 3. Amazon EC2 & SSH / SSM

### Launch Hardened EC2 (Latest AL2023 AMI + IMDSv2 + Encrypted `gp3`)
- **Purpose**: Launch an EC2 instance using SSM public parameter AMI lookup.
- **Example**:
  ```bash
  AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --region us-east-1 --query 'Parameter.Value' --output text)
  INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t3.micro --subnet-id <SUBNET_ID> --security-group-ids <SG_ID> --iam-instance-profile Name=<PROFILE> --metadata-options "HttpTokens=required,HttpEndpoint=enabled" --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":8,"VolumeType":"gp3","Encrypted":true}}]' --region us-east-1 --query 'Instances[0].InstanceId' --output text)
  ```
- **Verification**: `aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID --region us-east-1`.
- **Common Error**: `InvalidParameterValue` when `--iam-instance-profile` receives Role name instead of Instance Profile name.

### Start, Stop, Reboot, Terminate & Connect (SSH & SSM)
- **Example**:
  ```bash
  # Lifecycle
  aws ec2 stop-instances --instance-ids $INSTANCE_ID --region us-east-1
  aws ec2 start-instances --instance-ids $INSTANCE_ID --region us-east-1
  aws ec2 reboot-instances --instance-ids $INSTANCE_ID --region us-east-1
  aws ec2 terminate-instances --instance-ids $INSTANCE_ID --region us-east-1

  # Linux/macOS SSH
  chmod 400 my-key.pem
  ssh -i my-key.pem ec2-user@<PUBLIC_IP>

  # SSM Session Manager (Zero port 22!)
  aws ssm start-session --target $INSTANCE_ID --region us-east-1
  ```
- **Windows PowerShell Key Lock**:
  ```powershell
  icacls .\my-key.pem /inheritance:r
  icacls .\my-key.pem /grant:r "$($env:USERNAME):(R)"
  ssh -i .\my-key.pem ec2-user@<PUBLIC_IP>
  ```
- **Common Error**: `Permission denied (publickey)` -> wrong Linux user (`ec2-user` vs `ubuntu`) or wrong `.pem` file.

---

## 4. Amazon S3

### Create Hardened Bucket, Versioning, Encryption, Lifecycle & Tags
- **Example**:
  ```bash
  aws s3api create-bucket --bucket <BUCKET> --region us-east-1
  aws s3api put-public-access-block --bucket <BUCKET> --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
  aws s3api put-bucket-encryption --bucket <BUCKET> --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
  aws s3api put-bucket-versioning --bucket <BUCKET> --versioning-configuration Status=Enabled
  aws s3api put-bucket-tagging --bucket <BUCKET> --tagging 'TagSet=[{Key=env,Value=state-level},{Key=owner,Value=<ID>}]'
  ```
- **Upload / Sync / Presigned URL**:
  ```bash
  aws s3 cp file.txt s3://<BUCKET>/path/file.txt
  aws s3 sync ./dist s3://<BUCKET>/ --delete
  aws s3 presign s3://<BUCKET>/path/file.txt --expires-in 3600
  ```
- **Verification**: `aws s3api get-bucket-encryption --bucket <BUCKET>` and `aws s3 ls s3://<BUCKET> --recursive`.
- **Common Error**: `BucketAlreadyExists` (bucket names are globally unique across ALL AWS accounts!) or `BucketNotEmpty` on delete when versions/delete markers exist.

---

## 5. IAM & Security

### Create Policy, Role & Instance Profile
- **Example**:
  ```bash
  aws iam create-role --role-name AppRole --assume-role-policy-document file://trust.json
  aws iam attach-role-policy --role-name AppRole --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
  aws iam create-instance-profile --instance-profile-name AppProfile
  aws iam add-role-to-instance-profile --instance-profile-name AppProfile --role-name AppRole
  ```
- **Verification**: `aws iam list-attached-role-policies --role-name AppRole`.
- **Common Error**: `EntityAlreadyExists` or forgetting `iam:PassRole` when passing roles to Lambda/EC2/ECS.

---

## 6. CloudWatch & SNS

### Create Log Group, Alarm, Set Test State & Tail Logs
- **Example**:
  ```bash
  aws logs create-log-group --log-group-name /app/prod --region us-east-1
  aws logs put-retention-policy --log-group-name /app/prod --retention-in-days 14 --region us-east-1
  aws logs tail /app/prod --follow --region us-east-1
  aws cloudwatch put-metric-alarm --alarm-name HighALB5XX --metric-name HTTPCode_ELB_5XX_Count --namespace AWS/ApplicationELB --statistic Sum --period 60 --evaluation-periods 2 --threshold 5 --comparison-operator GreaterThanThreshold --dimensions Name=LoadBalancer,Value=<ALB_SUFFIX> --alarm-actions <SNS_ARN> --region us-east-1
  aws cloudwatch set-alarm-state --alarm-name HighALB5XX --state-value ALARM --state-reason "Drill" --region us-east-1
  ```
- **Common Error**: Wrong dimension value (ALB metric dimension uses `app/<name>/<id>`, NOT full ARN!).

---

## 7. CloudFront & WAF

### Create Invalidation & Check Deployment Status
- **Example**:
  ```bash
  aws cloudfront list-distributions --query "DistributionList.Items[*].{Id:Id,Domain:DomainName,Status:Status}"
  aws cloudfront create-invalidation --distribution-id <DIST_ID> --paths "/*"
  ```
- **Common Error**: Updating S3 HTML and immediately testing CloudFront without invalidating returns stale `X-Cache: Hit from cloudfront`.

---

## 8. Amazon RDS & DynamoDB

### Inspect RDS Backups, Deletion Protection & Multi-AZ
- **Example**:
  ```bash
  aws rds describe-db-instances --region us-east-1 --query "DBInstances[*].{Id:DBInstanceIdentifier,Status:DBInstanceStatus,BackupDays:BackupRetentionPeriod,DelProt:DeletionProtection,MultiAZ:MultiAZ}" --output table
  aws rds stop-db-instance --db-instance-identifier <DB_ID> --region us-east-1
  aws rds start-db-instance --db-instance-identifier <DB_ID> --region us-east-1
  ```
- **Common Error**: `InvalidDBInstanceState: Cannot delete protected DB` -> must disable `--no-deletion-protection` before `delete-db-instance`.

### DynamoDB Table, TTL & Backup Verification
- **Example**:
  ```bash
  aws dynamodb describe-table --table-name <TABLE> --region us-east-1 --query "Table.{Status:TableStatus,DelProt:DeletionProtectionEnabled,SSE:SSEDescription}"
  aws dynamodb update-time-to-live --table-name cloudraiser-iot --time-to-live-specification "Enabled=true,AttributeName=ttl" --region us-east-1
  aws dynamodb create-backup --table-name FeedbackTable --backup-name feedback-manual-snap --region us-east-1
  ```

---

## 9. Lambda, API Gateway, ECS, EKS & Route 53

### Lambda Invoke & Log Tail
```bash
aws lambda invoke --function-name <FN> --payload '{"test":true}' response.json --region us-east-1 && cat response.json
aws lambda add-permission --function-name <FN> --statement-id apigw --action lambda:InvokeFunction --principal apigateway.amazonaws.com --source-arn "arn:aws:execute-api:us-east-1:<ACCT>:<API_ID>/*/*" --region us-east-1
```

### ECS Fargate & ECR Quick Diagnostics
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ACCT>.dkr.ecr.us-east-1.amazonaws.com
aws ecs describe-services --cluster <CLUSTER> --services <SVC> --region us-east-1 --query "services[0].events[0:5]"
aws ecs list-tasks --cluster <CLUSTER> --desired-status STOPPED --region us-east-1
```

### EKS & `kubectl` Quick Diagnostics
```bash
aws eks update-kubeconfig --name <CLUSTER> --region us-east-1
kubectl get nodes -o wide
kubectl describe node <NODE>
kubectl get pods -A
kubectl logs -n kube-system -l k8s-app=aws-node --tail=50
```

### Route 53 Record Check
```bash
aws route53 list-hosted-zones
aws route53 list-resource-record-sets --hosted-zone-id <ZONE_ID>
```

---

## 10. CloudFormation & CodePipeline / CodeDeploy

```bash
# CloudFormation Stack Status & Failure Events
aws cloudformation describe-stacks --stack-name <STACK> --region us-east-1
aws cloudformation describe-stack-events --stack-name <STACK> --region us-east-1 --query "StackEvents[?ResourceStatus=='CREATE_FAILED'].{LogicalId:LogicalResourceId,Reason:ResourceStatusReason}"

# CodePipeline & CodeDeploy Status
aws codepipeline get-pipeline-state --name <PIPELINE> --region us-east-1
aws codepipeline start-pipeline-execution --name <PIPELINE> --region us-east-1
aws deploy list-deployments --application-name <APP> --deployment-group-name <DG> --region us-east-1
```
