# WSC2024 TP53 Day 3 — Challenges 5–8 (Disrupted 5-VPC Network, DevOps CI, EKS, ECS+EFS)

- **Official Source**: [WSC2024_TP53_day3_actual_en.pdf](../00-Source-Documents/WSC2024-TP53/WSC2024_TP53_day3_actual_en.pdf)
- **Region**: **`us-east-1`**

---

## Challenge 5: Rebuild Your Application in a Disrupted Network
- **Inventory**: `RDS`, `TGW` (5 preserved VPCs after simulated breach deleted resources & broke connectivity)

### Diagnostic & Recovery Playbook
1. **Inventory All 5 Preserved VPCs, Subnets, Route Tables, EC2s & RDS**:
   ```bash
   aws ec2 describe-vpcs --region us-east-1 --query "Vpcs[*].{VpcId:VpcId,Cidr:CidrBlock,Name:Tags[?Key=='Name']|[0].Value}" --output table
   aws ec2 describe-transit-gateways --region us-east-1
   aws rds describe-db-instances --region us-east-1
   aws ec2 describe-route-tables --region us-east-1 --query "RouteTables[*].{RT:RouteTableId,Vpc:VpcId,Routes:Routes[*].{Dest:DestinationCidrBlock,State:State,Target:GatewayId||NatGatewayId||TransitGatewayId}}"
   ```
2. **Recreate Transit Gateway & Attach All 5 VPCs**:
   - Create TGW, attach each of the 5 VPCs (Wait for `available`), verify TGW Route Table propagation includes all 5 VPC CIDRs.
3. **Fix Blackhole Routes & Add TGW Routes in All 5 VPCs**:
   - Delete any `blackhole` routes left over from deleted TGW/IGW/NAT/Peering resources.
   - Add routes in each VPC's subnet route tables to reach peer VPC CIDRs (or `10.0.0.0/8` supernet) via `tgw-<id>`.
4. **Restore RDS / Application Tier**:
   - Check if RDS exists or needs restore from snapshot / creation inside private DB subnets, verify DB Security Group allows app VPC CIDRs on TCP `3306`/`5432`, and verify app config points to RDS endpoint.

---

## Challenge 6: DevOps Mobile Development
- **Inventory**: `IAM`, `CodePipeline`
- **Requirement**: Fix automated build + unit testing + compiled code & logs upload to centralized S3 bucket.

### Diagnostic & Fix Sequence
1. **Inspect CodePipeline & CodeBuild Failures**:
   ```bash
   aws codepipeline get-pipeline-state --name <MOBILE_PIPELINE> --region us-east-1
   aws codebuild list-builds-for-project --project-name <BUILD_PROJECT> --region us-east-1
   ```
2. **Common Failure Points**:
   - **IAM Permissions**: CodePipeline role lacks `codebuild:StartBuild` or `s3:GetObject`/`PutObject` on artifact bucket; CodeBuild service role lacks `s3:PutObject` to centralized log/artifact S3 bucket, `logs:PutLogEvents`, or KMS `GenerateDataKey`.
   - **`buildspec.yml` Errors**: Missing unit test command or `artifacts.files` mismatch; wrong destination S3 path for compiled binary/logs.
   - **S3 Bucket Policy**: Check if centralized destination S3 bucket denies CodeBuild role or lacks cross-prefix permission.

---

## Challenge 7: EKS Troubleshooting (`NotReady` Node + Inaccessible `2048` Game)
- **Inventory**: `EKS`, `EC2`

### Part A: Diagnose & Fix `NotReady` Worker Node
```bash
aws eks list-clusters --region us-east-1
aws eks update-kubeconfig --name <CLUSTER_NAME> --region us-east-1
kubectl get nodes -o wide
kubectl describe node <NOTREADY_NODE>
kubectl get pods -n kube-system -o wide
```
Check these 4 root causes immediately:
1. **Node IAM Role (`EksNodeRole`)**: Must have **`AmazonEKSWorkerNodePolicy`**, **`AmazonEKS_CNI_Policy`**, and **`AmazonEC2ContainerRegistryReadOnly`**. Attach any missing policy -> restart `aws-node` pod (`kubectl rollout restart ds aws-node -n kube-system`).
2. **Security Group / NACL**: Worker Node SG must allow inbound/outbound TCP `443` and `10250` with the EKS Cluster Security Group, AND **all traffic self-referencing (`Node-SG -> Node-SG`)**!
3. **Subnet IP Exhaustion or Missing NAT/Endpoints**: Verify subnet has `AvailableIpAddressCount > 10` and `0.0.0.0/0 -> nat` (or EKS/EC2/ECR/STS endpoints).
4. **EC2 `kubelet` / `containerd` Service Stopped**: Connect via SSM Session Manager (`aws ssm start-session`) -> run `sudo systemctl restart containerd kubelet`.

### Part B: Restore Inaccessible `2048` Game App
```bash
kubectl get all -A
kubectl get ingress -A
kubectl describe svc -A
kubectl describe ingress -A
```
Check these 4 breakpoints:
1. **Pod Status**: `ImagePullBackOff` (ECR auth / NAT missing), `CrashLoopBackOff` (`kubectl logs <pod>`), or `Pending` (fixed once node is `Ready`!).
2. **Service Selector / Port Mismatch**: Verify `Service.spec.selector` matches `Deployment.spec.template.metadata.labels`, and `targetPort` matches `containerPort` (often `80`).
3. **Ingress / Load Balancer Controller**: Check if `aws-load-balancer-controller` is running in `kube-system`, subnet tags (`kubernetes.io/role/elb = 1`) exist, and ALB Target Group targets show `healthy`!
4. **ALB / Node Security Group**: Ensure ALB SG allows inbound `80`/`443` from `0.0.0.0/0` and Node SG allows NodePort / Pod port from ALB SG!

---

## Challenge 8: ECS Troubleshooting (Cross-VPC ECS + Shared Amazon EFS)
- **Inventory**: `ECS`, `EC2`, `ELB` (2 isolated VPCs sharing one EFS filesystem)

### Architecture Diagram
```mermaid
flowchart LR
    subgraph VPC1["VPC 1"]
        ECS1["ECS Tasks (VPC 1 Subnets | SG-1)"]
    end
    subgraph VPC2["VPC 2"]
        ECS2["ECS Tasks (VPC 2 Subnets | SG-2)"]
        EFS["Amazon EFS Mount Targets (TCP 2049 | EFS-SG)"]
    end
    ECS1 -->|"VPC Peering / TGW + Mount by IP"| EFS
    ECS2 -->|"Local VPC NFSv4 (TCP 2049)"| EFS
```

### Root Causes & Fixes for Cross-VPC ECS -> EFS
1. **Inter-VPC Connectivity**: VPC-1 and VPC-2 must be linked via **VPC Peering** (or **Transit Gateway**) with **both** route tables updated!
2. **CRITICAL Cross-VPC DNS Trap**: ECS in VPC-1 CANNOT resolve `<fs-id>.efs.us-east-1.amazonaws.com` to VPC-2's EFS Mount Target IP automatically!
   - **Fix**: Either pass the EFS Mount Target's **private IP address** (or mount via custom Route 53 Private Hosted Zone shared across both VPCs) or check EFS mount configuration in Task Definition (`efsVolumeConfiguration` + `transitEncryption: ENABLED`).
3. **EFS Security Group (`EFS-SG`)**: Must allow inbound **TCP `2049` (NFS)** from **BOTH** `VPC-1 CIDR` (cross-VPC!) and `SG-2` / `VPC-2 CIDR`!
4. **ECS Platform Version & IAM**: Fargate EFS requires **Platform Version `1.4.0` (`LATEST`)**; Task Role / EFS Policy must allow `elasticfilesystem:ClientMount` + `ClientWrite` if IAM auth is enabled.
5. **ALB Target Group & Subnets**: Verify ECS service subnets, target group health check, and ALB listener routing!
