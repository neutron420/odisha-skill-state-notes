# WSC2024 TP53 Day 3 — Challenges 1–4 (CI/CD, Serverless API, CodeDeploy, Peering -> TGW)

- **Official Source**: [WSC2024_TP53_day3_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day3_actual_en.pdf)
- **Region**: **`us-east-1`**
- **Scoring Rule**: `2.00` marks per challenge when solved with **0 clues** (`-0.50` per clue used!).

---

## Challenge 1: Deploying Serverless Applications with AWS CodePipeline
- **Inventory**: `CodePipeline`

### Common Root Causes & Diagnostic Sequence (0-Clue Approach)
1. **Inspect Pipeline Execution**:
   ```bash
   aws codepipeline list-pipelines --region us-east-1
   aws codepipeline get-pipeline-state --name <PIPELINE_NAME> --region us-east-1
   ```
2. **Check Typical Breakpoints in Serverless Pipelines**:
   - **Source Stage**: S3 bucket/Git repo path, branch mismatch, or S3 versioning disabled (`CodePipeline` requires versioning on S3 source buckets!).
   - **Build Stage (`CodeBuild`)**: Missing `buildspec.yml` commands (`sam build`, `aws cloudformation package`), CodeBuild IAM role missing `s3:PutObject`, `lambda:*`, `kms:GenerateDataKey`, or `cloudformation:*`.
   - **Deploy Stage (`CloudFormation` / `Lambda`)**: CloudFormation role missing `CAPABILITY_IAM` / `CAPABILITY_NAMED_IAM`, invalid template path (`template-export.yml`), or Lambda function name mismatch.
   - **Manual Inspection Fix**: Check failed stage `errorDetails` -> examine CodeBuild logs in CloudWatch Logs (`/aws/codebuild/<PROJECT>`) -> fix IAM role / artifact bucket / `buildspec.yml` -> **Release change**.

---

## Challenge 2: Build a Self-Service RESTful API to Save Your Time
- **Inventory**: `API Gateway`, `Lambda`, `DynamoDB`

### Solution Blueprint (Employee Data Read & Update)
1. **Inspect Existing DynamoDB Table**:
   ```bash
   aws dynamodb list-tables --region us-east-1
   aws dynamodb describe-table --table-name <EMPLOYEE_TABLE> --region us-east-1
   aws dynamodb scan --table-name <EMPLOYEE_TABLE> --max-items 5 --region us-east-1
   ```
2. **Lambda Execution Role**: Verify IAM role attached to Lambda allows `dynamodb:GetItem`, `PutItem`, `UpdateItem`, `Scan`/`Query` on the table ARN + `AWSLambdaBasicExecutionRole`.
3. **Lambda Handler (`AWS_PROXY` Compliant)**:
   - Parse `event["httpMethod"]`, `pathParameters` (e.g., `/employees/{id}`), `queryStringParameters`, and `json.loads(event["body"])`.
   - Return strictly `{"statusCode": 200, "headers": {"Content-Type": "application/json"}, "body": json.dumps(result)}`.
4. **API Gateway**:
   - Create/verify methods (`GET`, `POST`/`PUT`) with **Lambda Proxy Integration**.
   - Ensure `aws lambda add-permission` grants `apigateway.amazonaws.com` `lambda:InvokeFunction` for the API Gateway `source-arn`.
   - **Deploy API** to stage (e.g., `prod`) — CLI/Console edits don't go live until a new Deployment is created!
5. **Verify**: Test `curl -s` for both `GET` and `PUT`/`POST` and confirm DynamoDB items actually update!

---

## Challenge 3: CodeDeploy Grand Battle
- **Inventory**: Single EC2 Web Server (address in output properties), `CodeDeploy`, `CodePipeline`
- **Problem**: Someone deleted `CodeDeploy` application/deployment group and `CodePipeline`.

### Rebuild Sequence (Step-by-Step)
1. **Inspect the Existing Web Server EC2 Instance First**:
   ```bash
   aws ec2 describe-instances --region us-east-1 --query "Reservations[*].Instances[*].{Id:InstanceId,Tags:Tags,Profile:IamInstanceProfile.Arn,PublicIP:PublicIpAddress}"
   ```
   - **Check Tags** (e.g., `Name=WebServer`, `env=prod`) — your CodeDeploy Deployment Group will filter instances by these exact tags!
   - **Check EC2 IAM Instance Profile**: Must allow `s3:GetObject` on CodePipeline artifact bucket & source bucket!
   - **Check `codedeploy-agent` via SSM**: Ensure `codedeploy-agent` is installed & running (`sudo systemctl status codedeploy-agent`); restart it if IAM profile changed!
2. **Verify Source Bundle (`appspec.yml`)**: Locate source repository/S3 bucket -> verify `appspec.yml` exists at root with valid `os: linux`, `files`, and `hooks` (`BeforeInstall`, `AfterInstall`, `ApplicationStart`, `ValidateService`).
3. **Recreate CodeDeploy Application & Deployment Group**:
   ```bash
   aws deploy create-application --application-name GrandBattleApp --compute-platform Server --region us-east-1
   aws deploy create-deployment-group \
     --application-name GrandBattleApp \
     --deployment-group-name WebServerDG \
     --service-role-arn <CODEDEPLOY_SERVICE_ROLE_ARN> \
     --ec2-tag-filters Key=<TAG_KEY>,Value=<TAG_VALUE>,Type=KEY_AND_VALUE \
     --deployment-config-name CodeDeployDefault.AllAtOnce \
     --region us-east-1
   ```
4. **Recreate CodePipeline**: Source (S3/CodeCommit) -> (Optional Build if needed) -> Deploy (`AWS CodeDeploy` pointing to `GrandBattleApp` / `WebServerDG`).
5. **Verify**: Trigger pipeline -> check `aws deploy get-deployment` = `Succeeded` -> `curl http://<WEB_SERVER_IP>` returns new release!

---

## Challenge 4: Upgrade Peering Connections (Aegis Corp / Ninja Operations)
- **Inventory**: `VPC`, `Transit Gateway`
- **Problem**: Regulated client Aegis Corp currently uses intra-region VPC Peering with partner Ninja Operations and needs to migrate to **AWS Transit Gateway** cleanly with strict security controls.

### Architecture & Migration Sequence
```mermaid
flowchart LR
    NinjaVPC["Ninja Operations VPC"] <-->|"TGW Attachment (Dedicated /28 Subnets)"| TGW["AWS Transit Gateway"]
    TGW <-->|"TGW Attachment (Dedicated /28 Subnets)"| AegisVPC["Aegis Corp VPC"]
    TGW -.->|"Future Spoke Growth"| FutureVPC["Future Aegis VPCs"]
```

1. **Audit Existing Peering & CIDRs**:
   ```bash
   aws ec2 describe-vpc-peering-connections --region us-east-1
   aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[*].{Id:VpcId,Cidr:CidrBlock,Name:Tags[?Key=='Name']|[0].Value}"
   ```
2. **Create Transit Gateway** (`create-transit-gateway --options AmazonSideAsn=64512,AutoAcceptSharedAttachments=enable,DefaultRouteTableAssociation=enable,DefaultRouteTablePropagation=enable`).
3. **Create TGW VPC Attachments** across existing VPCs (use dedicated or appropriate subnets in each AZ; wait until `state=available`).
4. **Update VPC Route Tables (Cutover Carefully!)**:
   - Replace `pcx-<id>` routes with `tgw-<id>` routes (`aws ec2 replace-route --route-table-id <RT_ID> --destination-cidr-block <PEER_CIDR> --transit-gateway-id <TGW_ID>`).
   - Verify **Security Groups** allow only required management ports/protocols between the remote VPC CIDR (remember: cross-VPC SG ID referencing does NOT work over Transit Gateway — must use remote VPC **CIDR**!).
   - Verify **Network ACLs** allow traffic between CIDRs + ephemeral ports (`1024-65535`).
5. **Clean Up Old VPC Peering**: Delete `pcx-<id>` ONLY after verifying private connectivity over TGW (`aws ec2 delete-vpc-peering-connection`).
